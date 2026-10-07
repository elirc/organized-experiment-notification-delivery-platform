# Domain Model

```mermaid
erDiagram
  User ||--o| UserPreference : has
  User ||--o{ NotificationBatch : creates
  User ||--o{ Notification : receives
  User ||--o{ AuditLog : acts_in
  User ||--o{ RateLimitWindow : accumulates
  NotificationTemplate ||--o{ NotificationBatch : referenced_by
  NotificationBatch ||--o{ Notification : contains
  Notification ||--o{ NotificationDelivery : fans_out_to
  NotificationDelivery ||--o{ DeliveryAttempt : records
```

## Entities

### `User`

- Schema/model: `prisma/schema.prisma` — `model User`
- Primary service owner: `src/services/authService.ts` for login/session shaping and `src/services/notificationService.ts` for recipient workflow decisions

### `UserPreference`

- Schema/model: `prisma/schema.prisma` — `model UserPreference`
- Primary service owner: `src/services/preferenceService.ts` via `getMyPreferences()` and `updateMyPreferences()`

### `NotificationTemplate`

- Schema/model: `prisma/schema.prisma` — `model NotificationTemplate`
- Primary service owner: `src/services/notificationService.ts` via `getNotificationComposerData()` and `createNotificationBatchForSession()`

### `NotificationBatch`

- Schema/model: `prisma/schema.prisma` — `model NotificationBatch`
- Primary service owner: `src/services/notificationService.ts` via `createNotificationBatchForSession()`

### `Notification`

- Schema/model: `prisma/schema.prisma` — `model Notification`
- Primary service owner: `src/services/notificationService.ts` via `listNotificationsForSession()`, `getNotificationDetailForSession()`, and `markNotificationOpenedForSession()`

### `NotificationDelivery`

- Schema/model: `prisma/schema.prisma` — `model NotificationDelivery`
- Primary service owner: `src/services/workerService.ts` via `processDueDeliveries()`

### `DeliveryAttempt`

- Schema/model: `prisma/schema.prisma` — `model DeliveryAttempt`
- Primary service owner: `src/services/workerService.ts` via `processDueDeliveries()` and repository helper `createDeliveryAttempt()`

### `RateLimitWindow`

- Schema/model: `prisma/schema.prisma` — `model RateLimitWindow`
- Primary service owner: `src/services/workerService.ts` via `reserveRateLimitSlot()` in `src/repositories/rateLimitRepository.ts`

### `AuditLog`

- Schema/model: `prisma/schema.prisma` — `model AuditLog`
- Primary service owner: `src/repositories/auditLogRepository.ts`, invoked from `src/services/notificationService.ts` and `src/services/preferenceService.ts`

## Relationship notes

- One `NotificationBatch` creates many `Notification` rows so batch-level monitoring is distinct from recipient-level delivery state.
- One `Notification` fans out into many `NotificationDelivery` rows so each channel can retry, fail, or open independently.
- `DeliveryAttempt` exists because retryable systems need historical evidence, not just a final status field.
- `RateLimitWindow` is separate from delivery rows because rate limiting is a per-user/per-channel aggregate concern, not a property of one delivery.
- Correction to the diagram: `User ||--o{ RateLimitWindow` is conceptual only. `RateLimitWindow.userId` (`schema.prisma:177`) has no `@relation` and no foreign key, so window rows survive user deletion and can reference ids that do not exist.

## Field-level notes (verified against `prisma/schema.prisma`)

### UserPreference (`schema.prisma:74-84`)
- Defaults: `emailOptIn true`, `smsOptIn false`, `pushOptIn true` (lines 77-79). `quietHoursStart` and `quietHoursEnd` are nullable hours 0-23. Zod requires both or neither and rejects `start == end` (`preferenceSchemas.ts:17-35`).
- There is no time-zone column. Quiet hours are evaluated with `Date.getHours()` in the server's local zone (`rendering.ts:60`), and resume times use `setHours()` in the same zone (`notificationService.ts:46-55`). An extracted `node --test` check confirmed the overnight 22→6 window and the resume-time rollover in process-local time.
- If the row is missing, `isChannelOptedIn()` treats every channel as opted in (`rendering.ts:37-39`). That contradicts the schema default of `smsOptIn false`.

### NotificationBatch (`schema.prisma:98-115`)
- `status` starts at `QUEUED` (line 103) and changes only through `refreshNotificationAndBatchState()` (`notificationService.ts:57-71`). That function runs after a worker outcome or an open. It never runs at creation.
- `metadata` stores `{ source: "dashboard", templateId }` (`notificationService.ts:124-127`).
- `recipientCount` is the count of resolved recipients (line 121). Because recipient ids must all resolve (lines 107-109), it equals the deduplicated requested count. Duplicate ids in the request fail that check, so the batch is rejected with 404 "One or more recipients were not found." `findMany({ id: { in } })` (`userRepository.ts:27-39`) returns each user once.

### Notification (`schema.prisma:117-132`)
- `personalizedData` holds the merged template values (`notificationService.ts:133-143`).
- `status` defaults to `QUEUED` (line 122). A notification whose deliveries are **all** `SKIPPED` at creation stays `QUEUED` forever, because no recompute runs for it and the worker never claims `SKIPPED` rows. If a recompute did run, `deriveNotificationStatus()` would return `COMPLETED` for all-SKIPPED (*run*: `node --test`).

### NotificationDelivery (`schema.prisma:134-160`)
- `@@unique([notificationId, channel])` (line 157). `createNotificationBatchSchema` does not deduplicate `channels` (`notificationSchemas.ts:25`), so `channels: ["EMAIL", "EMAIL"]` hits this constraint inside the transaction. The whole batch rolls back, and `withRouteErrorHandling()` returns a generic 500 (`api-errors.ts:47-54`), not a 400.
- `attemptCount` and `maxAttempts` (lines 144-145): see `docs/architecture/README.md`, gap 2. `attemptCount` only moves on SENT or FAILED.
- `availableAt` (line 146) is the scheduling key. It is set from `scheduledFor`, now, or the quiet-hours resume time at creation, and from retry or rate-limit times on deferral.
- `lockedAt` and `lockedBy` (lines 150-151) are written on claim and cleared on every outcome. The outcome writes do **not** check `lockedBy = workerId`. Ownership is assumed, not verified.
- `providerMessageId` (line 141) is random per send (`channels.ts:42-46`). It is not an idempotency key, so a duplicate send gets a new id and cannot be detected downstream.

### DeliveryAttempt (`schema.prisma:162-173`)
- One row per processing outcome. `attemptNumber` is `delivery.attemptCount + 1` (`workerService.ts:53`, `80`, `117`). Because deferrals do not increment `attemptCount`, repeated retries all write `attemptNumber: 1`.
- `responsePayload` stores the provider result (message id and preview) on success (`workerService.ts:82`).

### RateLimitWindow (`schema.prisma:175-186`)
- `windowStart` is the top of the UTC hour (`rateLimitRepository.ts:13-25`). Windows are fixed, not sliding, so up to two full windows' worth of sends can land around the hour boundary. *(run)*: `12:59:59Z` and `13:00:00Z` fall into different windows.
- `@@unique([userId, channel, windowStart])` (line 184) is the `ON CONFLICT` target. The extra `@@index` on the same columns (line 185) duplicates the unique index.
- Rows are never deleted. There is no cleanup job.

### AuditLog (`schema.prisma:188-199`)
- Written on batch creation (inside the transaction, `notificationService.ts:222-235`), on open (outside any transaction, lines 310-318), and on preference update (outside any transaction, `preferenceService.ts:57-63`).
- Not written: worker outcomes, logins, or failed authorization attempts.
- `payload` for a preference update is the full validated input (`preferenceService.ts:62`). That is fine here, because the input contains no secrets.

## Exercises
- **Goal:** Predict notification status for mixed delivery states. **Check** *(run)*: `[SENT, SKIPPED]` → COMPLETED. `[FAILED, SKIPPED]` → FAILED. `[SENT, RETRYING]` → QUEUED. `[RATE_LIMITED]` → QUEUED. `[FAILED, PROCESSING]` → PROCESSING.
- **Goal:** Predict batch status. **Check** *(run)*: `[PARTIAL_FAILURE, FAILED]` → QUEUED, because a batch is `PARTIAL_FAILURE` only when at least one sibling is `COMPLETED` (`notificationRepository.ts:273-281`). Explain why that rule misreports this batch.

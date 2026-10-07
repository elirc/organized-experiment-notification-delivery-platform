# Load-Bearing Files

## src/services/notificationService.ts
- What it does: Owns batch creation, notification reads, open tracking, and aggregate recomputation.
- What calls it: `src/app/api/notifications/route.ts`, `src/app/api/notifications/[id]/route.ts`, `src/app/api/notifications/[id]/open/route.ts`.
- What it calls: `src/repositories/notificationRepository.ts`, `src/repositories/deliveryRepository.ts`, `src/repositories/userRepository.ts`, `src/repositories/templateRepository.ts`, `src/repositories/auditLogRepository.ts`, `src/lib/notifications/rendering.ts`.
- What would break or become insecure if this file were wrong: You could create partial batches, leak other users' notifications, or allow invalid state transitions like opening failed deliveries.
- What a junior engineer would likely miswrite here: Doing notification writes outside a transaction or moving ownership checks into the UI.

## src/services/workerService.ts
- What it does: Claims queued deliveries, applies rate limits, sends via channel adapters, schedules retries, and records final failures.
- What calls it: `src/workers/notificationWorker.ts`.
- What it calls: `src/repositories/deliveryRepository.ts`, `src/repositories/rateLimitRepository.ts`, `src/lib/notifications/channels.ts`, `src/services/notificationService.ts`.
- What would break or become insecure if this file were wrong: Deliveries could be duplicated, retried forever, or marked successful without a persisted attempt trail. All three are possible today. Duplicates happen when a write after the send fails inside the `try` (lines 65-91). Endless retries happen because of the `attemptCount` bug (lines 94-95 together with `deliveryRepository.ts:115-132`). The attempt trail is wrong when `createDeliveryAttempt()` fails after `markDeliverySent()`: the successful send gets no `SENT` attempt row, and the catch records a `FAILED` attempt in its place (lines 115-120).
- What a junior engineer would likely miswrite here: Treating retry, rate-limit deferral, and permanent failure as one generic catch block.

## src/repositories/deliveryRepository.ts
- What it does: Implements the queue-table claim/update operations and delivery status persistence.
- What calls it: `src/services/workerService.ts`, `src/services/notificationService.ts`, `src/repositories/dashboardRepository.ts`.
- What it calls: Prisma and Postgres SQL through `src/lib/db.ts`.
- What would break or become insecure if this file were wrong: Concurrent workers could pick the same delivery or stale processing rows could never recover. The first risk is handled (`FOR UPDATE SKIP LOCKED`, line 31). The second is the current behaviour: `PROCESSING` is not in the claimable status list (lines 22-26). Also, `markDeliveryDeferred()` (lines 115-132) does not increment `attemptCount`, which is why retries never exhaust.
- What a junior engineer would likely miswrite here: Splitting claim and status update into separate operations.

## src/repositories/notificationRepository.ts
- What it does: Owns notification reads/writes, batch reads/writes, and aggregate status derivation.
- What calls it: `src/services/notificationService.ts`, `src/repositories/dashboardRepository.ts`.
- What it calls: Prisma through `src/lib/db.ts`.
- What would break or become insecure if this file were wrong: Viewer users could see someone else’s data or batch/notification status could drift from delivery reality. Verified detail: `findNotificationDetail()` returns the full recipient row, including `passwordHash` (lines 108-112), while `listNotificationsForActor()` in the same file correctly narrows the recipient to `id`, `name`, and `email` (lines 74-80). The `status` filter is cast without validation (line 71), so `?status=bogus` reaches Prisma as an invalid enum value. That error is not an `ApiError` or a `ZodError`, so it surfaces as a generic 500 (`api-errors.ts:47-54`).
- What a junior engineer would likely miswrite here: Applying ownership checks in service code only and forgetting to scope the actual query.

## src/lib/auth/session.ts
- What it does: Signs session cookies, verifies them on requests, and turns missing auth into API errors.
- What calls it: `src/app/api/auth/login/route.ts`, `src/app/api/auth/me/route.ts`, and protected API routes under `src/app/api/`.
- What it calls: `src/lib/env.ts`, `jose`, `src/lib/auth/permissions.ts`, `src/lib/http/api-errors.ts`.
- What would break or become insecure if this file were wrong: Attackers could forge sessions or protected routes could accidentally run without an authenticated user.
- What a junior engineer would likely miswrite here: Trusting client-provided role data instead of signed server-generated cookies.

## src/lib/auth/permissions.ts
- What it does: Defines the RBAC matrix and the helper every permission check flows through.
- What calls it: `src/lib/auth/session.ts`, `src/services/notificationService.ts`, `src/services/monitoringService.ts`.
- What it calls: `src/lib/http/api-errors.ts`.
- What would break or become insecure if this file were wrong: Role enforcement would become inconsistent across routes.
- What a junior engineer would likely miswrite here: Adding a new route-specific role check without updating the central permission model.

## src/repositories/rateLimitRepository.ts
- What it does: Atomically *counts* per-user/per-channel sends with a Postgres upsert. Correction: it does not currently *enforce* the limit. The capped `CASE` (lines 49-52) combined with `allowed = sentCount <= limit` (line 61) admits every call (see `docs/architecture/README.md`, gap 1).
- What calls it: `src/services/workerService.ts`.
- What it calls: Prisma raw SQL through `src/lib/db.ts`.
- What would break or become insecure if this file were wrong: Bursts would leak through under concurrent workers and the delivery platform would violate its own throttling guarantees.
- What a junior engineer would likely miswrite here: Reading the current count first and incrementing in a second statement.

## prisma/schema.prisma
- What it does: Defines the durable entities, relationships, enums, and queue metadata.
- What calls it: Prisma Client generation via `npx prisma generate`; consumed indirectly by all repository files and by `prisma/seed.ts`.
- What it calls: Nothing at runtime; it is the schema source of truth.
- What would break or become insecure if this file were wrong: The app could not model retries, delivery history, or state isolation correctly.
- What a junior engineer would likely miswrite here: Keeping only one notification row without per-channel delivery fan-out or attempt history.

## src/lib/notifications/rendering.ts
- What it does: Template interpolation, opt-in lookup, quiet-hours evaluation, and channel target resolution (lines 16-82).
- What calls it: `notificationService.ts` at enqueue time. `workerService.ts` imports only `resolveChannelTarget` from it (line 11).
- What it calls: Nothing external.
- What would break or become insecure if this file were wrong: Users would be messaged on channels they opted out of, or during quiet hours. Today, a user with **no** preference row is treated as opted in to every channel (lines 37-39), which contradicts the schema and API default of `smsOptIn: false`.
- What a junior engineer would likely miswrite here: Using server-local `getHours()` (line 60) for a per-user setting without storing the user's time zone.

## src/lib/http/api-errors.ts
- What it does: `withRouteErrorHandling()` (lines 17-56) maps `ApiError` to its status, `ZodError` to 400, and anything else to a logged 500.
- What calls it: Every route under `src/app/api/` except `auth/logout`. `auth/me` uses it only for the logged-in branch.
- What would break if this file were wrong: Error shapes would diverge across routes. It is correct today. It uses `await callback()` (line 21), so rejections from async route bodies are caught. Without the `await`, they would escape the `try`.
- Gap: Prisma errors, such as unique violations from duplicate `channels` or invalid enum values from `?status=`, all become an opaque 500 rather than a 400 or 409.

## Findings index
| Finding | Evidence | Verified how |
| --- | --- | --- |
| Rate limit never denies | `rateLimitRepository.ts:49-61` | read, plus SQL modelled with `node --test` |
| Retries never exhaust | `workerService.ts:94-95`, `deliveryRepository.ts:115-132` | read, plus simulated with `node --test` |
| Stuck `PROCESSING` never reclaimed | `deliveryRepository.ts:22-28` | read |
| Duplicate send after post-send DB error | `workerService.ts:65-113` | read |
| Opt-out and quiet hours not re-checked by worker | `workerService.ts:34-129` | read |
| No-row opt-in default disagrees with UI and schema | `rendering.ts:37-39` vs `preferenceService.ts:33-40` | read |
| `passwordHash` in detail and dashboard responses | `notificationRepository.ts:108-112`, `deliveryRepository.ts:197-203` | read |
| User directory sent to VIEWERs | `src/app/api/notifications/route.ts:26-34` | read |
| OPERATOR/ADMIN can open any notification | `notificationService.ts:292-296` | read |
| JWT role trusted for 7 days, no revocation | `session.ts:36`, `85-98` | read |
| Cookie lacks `Secure` | `session.ts:101` | read |
| Duplicate `channels` → 500 | `notificationSchemas.ts:25`, `schema.prisma:157` | read |
| All-`SKIPPED` notification stays `QUEUED` | `notificationService.ts:169-199` (no rollup) | read, plus rollup logic run with `node --test` |

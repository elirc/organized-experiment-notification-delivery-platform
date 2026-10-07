# Architecture Overview

This project is a notification delivery platform built as a single TypeScript application with a separate background worker process. The web app owns auth, CRUD-style operational APIs, and dashboards. The worker in `src/workers/notificationWorker.ts` owns async delivery, retry scheduling, and rate-limit enforcement.

## Top-level folders

- `src/app/`
  Example files: `src/app/api/notifications/route.ts`, `src/app/notifications/page.tsx`
  This is the Next.js app router layer. Route handlers stay thin and hand off to services after calling `requireApiSession()` and Zod schemas.

- `src/services/`
  Example files: `src/services/notificationService.ts`, `src/services/workerService.ts`
  This is the business-logic layer. It owns workflows like batch creation, open tracking, aggregate status recomputation, and delivery retries.

- `src/repositories/`
  Example files: `src/repositories/notificationRepository.ts`, `src/repositories/deliveryRepository.ts`
  This is the database boundary. Prisma queries and queue-claim SQL live here so service code does not embed query details.

- `src/lib/`
  Example files: `src/lib/auth/session.ts`, `src/lib/validation/notificationSchemas.ts`, `src/lib/notifications/rendering.ts`
  Shared infrastructure lives here: auth/session parsing, RBAC helpers, validation schemas, template rendering, provider simulation, and DB setup.

- `src/components/` and `src/hooks/`
  Example files: `src/components/forms/notification-batch-form.tsx`, `src/hooks/useNotifications.ts`
  This is the client-side UI layer. Hooks talk to REST endpoints. React components stay presentation-focused and avoid owning backend rules.

- `prisma/`
  Example files: `prisma/schema.prisma`, `prisma/seed.ts`
  This folder defines the durable domain model and local seed data used by the app.

- `docs/`
  Example files: `docs/architecture/request-lifecycle.md`, `docs/learning/flow-traces.md`
  These docs trace the real code paths and load-bearing decisions in the generated codebase.

## Why this structure matters

The design pushes decisions downward in a deliberate order:

1. Route handlers in `src/app/api/*` authenticate and validate.
2. Services in `src/services/*` apply business rules.
3. Repositories in `src/repositories/*` own all Prisma access.
4. The worker in `src/workers/notificationWorker.ts` runs async delivery outside the request lifecycle.

That separation is what makes the queue, retries, status transitions, and auth boundaries reviewable instead of implicit.

## The delivery state machine as implemented

`NotificationDelivery.status` (`prisma/schema.prisma:41-50`) moves like this. Each arrow names the function and line that writes it.

```
create batch ──► QUEUED   (notificationService.ts:208-218)
             └─► SKIPPED  (opted out: notificationService.ts:169-183; no target: 185-199)  [terminal]

QUEUED / RETRYING / RATE_LIMITED ──claim──► PROCESSING   (deliveryRepository.ts:17-42)

PROCESSING ──send ok──────────────► SENT        (markDeliverySent, deliveryRepository.ts:93-113)
PROCESSING ──4xx ApiError or
              attempts exhausted──► FAILED      (markDeliveryFailed, deliveryRepository.ts:134-153)  [terminal]
PROCESSING ──other error──────────► RETRYING    (markDeliveryDeferred, deliveryRepository.ts:115-132)
PROCESSING ──limit hit────────────► RATE_LIMITED (markDeliveryDeferred; unreachable today, see gap 1)

SENT ──user opens──► OPENED   (markDeliveryOpened, deliveryRepository.ts:155-168, guarded by status = SENT)
```

There is no arrow out of `PROCESSING` other than the worker's own outcome writes. A worker that dies mid-delivery leaves the row there permanently (gap 3).

## Verified gaps

Each item was checked by reading the cited lines. Items marked *(run)* were also reproduced as dependency-free `node --test` checks on extracted logic. See `docs/learning/testing-rationale.md` for the full list and results.

1. **The per-user/channel rate limit never rejects.** *(run, as a model of the SQL)* The upsert's `CASE` only increments while `sentCount < limit` and otherwise leaves it unchanged (`src/repositories/rateLimitRepository.ts:49-52`). Then `allowed` is computed as `sentCount <= limit` (line 61). Once the window is full, `sentCount` stays equal to `limit`, so `allowed` stays `true`. The modelled check sent 20 EMAIL deliveries against the limit of 5 (`getChannelLimit`, line 70) and admitted all 20. The `RATE_LIMITED` branch in `workerService.ts:43-63` is unreachable. The upsert itself *is* atomic. The decision built on top of it is wrong.
2. **Transient failures retry forever, every minute.** *(run)* `markDeliveryDeferred()` does not touch `attemptCount` (`deliveryRepository.ts:121-130`). Only `markDeliverySent()` and `markDeliveryFailed()` increment it (lines 104-106, 146-148). On every retry, `nextAttemptCount` is therefore `0 + 1 = 1` (`workerService.ts:94`), `exhausted` is `1 >= 3`, which is false (line 95), and the delay is `getRetryDelayMinutes(1)`, which is 1 minute (lines 22-25). The 5- and 15-minute branches and `MAX_ATTEMPTS_EXCEEDED` are unreachable. Every `DeliveryAttempt` row for that delivery gets `attemptNumber: 1`.
3. **The lease is never used for recovery.** `claimDueDeliveries()` filters `status IN (QUEUED, RETRYING, RATE_LIMITED)` (`deliveryRepository.ts:22-26`) *and* `lockedAt IS NULL OR lockedAt < staleBefore` (line 28). Every status write that leaves `PROCESSING` also clears `lockedAt` (lines 107-108, 128-129, 149-150). So the lease condition only ever sees `NULL`, and a row stuck in `PROCESSING` can never match the status filter. `countStaleProcessingDeliveries()` (lines 179-190) reports these rows on the admin dashboard, but nothing reclaims them.
4. **A post-send database error can cause a duplicate send.** The `try` block in `processSingleDelivery()` covers the provider call *and* the follow-up writes: `markDeliverySent` (`workerService.ts:73-76`), `createDeliveryAttempt` (78-83), and `recomputeNotificationState` (85). If either of the last two throws after `markDeliverySent` has committed, the `catch` (lines 91-113) treats it as a send failure and overwrites `SENT` with `RETRYING`. The worker then sends the message again.
5. **Preferences and quiet hours are only checked at enqueue time.** `isChannelOptedIn()` and `isWithinQuietHours()` are called only in `createNotificationBatchForSession()` (`notificationService.ts:167`, `201`). The worker never calls them. A user who opts out after a batch is queued still receives it. Retries and deferrals can land inside quiet hours.
6. **Opt-in defaults disagree.** For a user with no `UserPreference` row, `isChannelOptedIn()` returns `true` for every channel, SMS included (`rendering.ts:37-39`). The preferences API shows that same user `smsOptIn: false` (`preferenceService.ts:33-40`), and the schema default is also `false` (`schema.prisma:78`). The user sees "SMS off" and still gets SMS. The seed creates a preference row for every seeded user (`prisma/seed.ts:76-89`), so the mismatch only appears for users created any other way.
7. **The detail endpoint leaks credential material.** `findNotificationDetail()` uses `recipient: { include: { preferences: true } }` (`notificationRepository.ts:108-112`). A Prisma `include` returns every scalar on `User`, including `passwordHash`, `phoneNumber`, and `pushToken` (`schema.prisma:61-65`). `getNotificationDetailForSession()` returns this object unchanged (`notificationService.ts:275-277`), and `GET /api/notifications/[id]` serializes it. A VIEWER receives their own bcrypt hash. ADMIN and OPERATOR receive any recipient's hash. The admin dashboard has the same problem through `listRecentFailedDeliveries()` (`deliveryRepository.ts:197-203`, `recipient: true`).
8. **Every authenticated role receives the full user directory.** `GET /api/notifications` always returns `composer` (`src/app/api/notifications/route.ts:26-34`), which includes `listRecipientDirectory()`: every user's id, name, email, and role (`userRepository.ts:41-51`). The UI hides the composer from VIEWERs (`src/app/notifications/page.tsx:36-37`), but the API does not.

## Where the guarantees hold
- **Claiming is atomic.** One `UPDATE ... WHERE id IN (SELECT ... FOR UPDATE SKIP LOCKED)` (`deliveryRepository.ts:17-42`). Two workers cannot claim the same row.
- **Batch creation is all-or-nothing.** The batch, its notifications, its deliveries, and the audit row are written inside one `prisma.$transaction` (`notificationService.ts:116-238`).
- **VIEWER list and detail reads are scoped.** List: `notificationRepository.ts:66-70`. Detail and open: `notificationService.ts:269-273`, `292-296`.
- **The admin dashboard rejects non-admins.** The check is server-side (`monitoringService.ts:13`), and a test covers it (`tests/admin-dashboard-auth.test.ts`).

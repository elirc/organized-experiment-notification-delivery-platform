# Guided Reading Path

## Step 1 — src/app/api/notifications/route.ts
**Why read this:** It shows the house style for request handlers in this codebase.
**What to look for:** `requireApiSession()` and `createNotificationBatchSchema.parse()` happen before service calls.
**What to trace:** Called by `src/hooks/useNotifications.ts`; calls `src/services/notificationService.ts`.
**What a junior would likely miss:** The route never talks to Prisma directly.

## Step 2 — src/lib/auth/session.ts
**Why read this:** This file explains how auth enters the backend.
**What to look for:** `getSessionFromRequest()` parses cookies and `requireApiSession()` turns missing auth into `401`.
**What to trace:** Called by `src/app/api/auth/me/route.ts`, `src/app/api/notifications/route.ts`, and `src/app/api/admin/dashboard/route.ts`; calls `src/lib/auth/permissions.ts`.
**What a junior would likely miss:** Signed server cookies are the trust boundary, not client state.

## Step 3 — src/lib/auth/permissions.ts
**Why read this:** It centralizes RBAC in one reviewable matrix.
**What to look for:** `rolePermissions`, `can()`, and `requireAction()`.
**What to trace:** Called by `src/lib/auth/session.ts`, `src/services/notificationService.ts`, and `src/services/monitoringService.ts`; calls `src/lib/http/api-errors.ts`.
**What a junior would likely miss:** Repeating role checks inline is a maintenance and security smell.

## Step 4 — src/lib/validation/notificationSchemas.ts
**Why read this:** It shows the API boundary for the most complex write in the app.
**What to look for:** The `superRefine()` block that enforces template/body and email subject rules.
**What to trace:** Called by `src/app/api/notifications/route.ts`; calls only Zod.
**What a junior would likely miss:** Cross-field rules belong here, not buried in a service after partial writes have started.

## Step 5 — src/services/notificationService.ts
**Why read this:** This is the main business-logic orchestrator.
**What to look for:** `createNotificationBatchForSession()`, `markNotificationOpenedForSession()`, and `refreshNotificationAndBatchState()`.
**What to trace:** Called by `src/app/api/notifications/route.ts` and `src/app/api/notifications/[id]/open/route.ts`; calls repositories, template utilities, and audit logging.
**What a junior would likely miss:** The transaction boundary wraps the entire batch fan-out.

## Step 6 — src/repositories/notificationRepository.ts
**Why read this:** It shows how aggregate status and ownership scoping are encoded at the database layer.
**What to look for:** `listNotificationsForActor()`, `deriveNotificationStatus()`, and `deriveBatchStatus()`.
**What to trace:** Called by `src/services/notificationService.ts` and `src/services/monitoringService.ts`; calls Prisma.
**What a junior would likely miss:** Ownership filtering belongs inside the repository query, not only in the caller.

## Step 7 — src/repositories/deliveryRepository.ts
**Why read this:** This file is the durable queue implementation.
**What to look for:** `claimDueDeliveries()` and the `FOR UPDATE SKIP LOCKED` claim statement. Compare the status list (lines 22-26) with the stale-lock predicate (line 28), and ask which rows could ever satisfy the second.
**What to trace:** Called by `src/services/workerService.ts` and `src/services/notificationService.ts`; calls Prisma and Postgres SQL.
**What a junior would likely miss:** Claiming work and marking it `PROCESSING` must be atomic. The lease predicate is dead code, because no claimable status ever carries a non-null `lockedAt`.

## Step 8 — src/repositories/rateLimitRepository.ts
**Why read this:** It demonstrates a safe atomic rate-limit increment, and an unsafe decision built on top of it.
**What to look for:** `reserveRateLimitSlot()` and the `ON CONFLICT ... DO UPDATE` statement (lines 43-56). Then read line 61 carefully. The `CASE` stops incrementing at `limit`, and `allowed` is `sentCount <= limit`, so the function never denies.
**What to trace:** Called by `src/services/workerService.ts`; calls Prisma raw SQL.
**What a junior would likely miss:** Read-then-write rate limits leak under concurrent workers. A senior would also miss line 61 unless they run the boundary case: what is returned on the (limit+1)th call?

## Step 9 — src/services/workerService.ts
**Why read this:** This file is the async reliability layer.
**What to look for:** `processDueDeliveries()` and `processSingleDelivery()`. Note which repository functions increment `attemptCount` and which do not (`deliveryRepository.ts:104-106` and `146-148` do; `115-132` does not). Note also what the `try` at lines 65-91 wraps.
**What to trace:** Called by `src/workers/notificationWorker.ts`; calls `src/repositories/deliveryRepository.ts`, `src/repositories/rateLimitRepository.ts`, and `src/lib/notifications/channels.ts`.
**What a junior would likely miss:** Retry scheduling, final failure, and rate-limit deferral are different states. The retry state is never left today except through success or a permanent error.

## Step 10 — src/workers/notificationWorker.ts
**Why read this:** It shows how async work is kept out of the request lifecycle.
**What to look for:** The polling loop and how it calls `processDueDeliveries()`.
**What to trace:** Called by `npm run worker`; calls `src/services/workerService.ts`.
**What a junior would likely miss:** HTTP handlers are not a reliable place to finish background delivery.

## Step 11 — src/services/preferenceService.ts
**Why read this:** It shows a smaller service that still logs writes and validates ownership.
**What to look for:** `getMyPreferences()` and `updateMyPreferences()`.
**What to trace:** Called by `src/app/api/preferences/route.ts`; calls `src/repositories/preferenceRepository.ts`, `src/repositories/userRepository.ts`, and `src/repositories/auditLogRepository.ts`.
**What a junior would likely miss:** Preference writes are compliance-relevant, not just UI settings.

## Step 12 — prisma/schema.prisma
**Why read this:** It is the durable model behind all the workflows.
**What to look for:** Separate `Notification`, `NotificationDelivery`, and `DeliveryAttempt` models plus queue lock fields on `NotificationDelivery`.
**What to trace:** Used by every repository through Prisma Client and by `prisma/seed.ts`.
**What a junior would likely miss:** Retryable systems need attempt history and lease metadata in the schema, not just status enums. The schema having the fields is not the same as the code using them correctly. See Steps 7-9.

## Exercise ladder

Each rung has a **Goal** and a **Check**. Rungs marked *(run)* were executed during the doc review as dependency-free `node --test` checks. The logic was copied into a scratch `.mjs` file, and SQL was modelled in plain JS where needed. The Vitest suite in `tests/` was **not** run, because no dependencies are installed in this checkout and installing was out of scope. Results are listed in `docs/learning/testing-rationale.md`.

### Rung 1: Trace
- **Goal:** List every write in `createNotificationBatchForSession()` and whether it is inside the transaction. **Check:** batch (`notificationService.ts:117`), notification (`139`), delivery (`170`, `186`, or `208`), and audit (`222`). All four are inside the `$transaction` callback that spans lines 116-238.
- **Goal:** List every write in `markNotificationOpenedForSession()` and whether it is transactional. **Check:** `markDeliveryOpened` (306), `updateNotificationOpenedAt` (307), the two updates in `refreshNotificationAndBatchState` (308), and the audit (310). None of them is in a transaction. A crash between 306 and 307 leaves deliveries `OPENED` while the notification has no `openedAt`.

### Rung 2: Pure logic
- **Goal:** Predict rollups. **Check** *(run)*: `[SKIPPED, SKIPPED]` → COMPLETED. `[SENT, RETRYING]` → QUEUED. Batch `[PARTIAL_FAILURE]` → QUEUED.
- **Goal:** Predict quiet hours. **Check** *(run)*: window 22→6. Local 23:30 → quiet, resumes the next day at 06:00. Local 05:00 → quiet, resumes the same day at 06:00. Local 06:30 → not quiet.
- **Goal:** Predict rendering. **Check** *(run)*: an unknown `{{code}}` renders as an empty string. A batch default named `recipientName` overrides the real name.

### Rung 3: Queue semantics
- **Goal:** Show the limiter never denies. **Check** *(run, SQL modelled in JS)*: 20 sequential reservations against a limit of 5 → 20 allowed, and the stored count is 5.
- **Goal:** Show retries never exhaust. **Check** *(run)*: 10 simulated transient failures → status still `RETRYING`, every attempt numbered 1, every delay 1 minute.
- **Goal:** Show a crashed row is never reclaimed. **Check:** By reading only: list the statuses in `deliveryRepository.ts:22-26`, then list the statuses a row can hold while `lockedAt` is non-null. There is only one, `PROCESSING` (set at line 35), and it is not in the first list.

### Rung 4: Fix and prove
- **Goal:** Fix the limiter decision. **Check:** Rewrite line 61 (or the SQL `WHERE` clause) so that the (limit+1)th call returns `allowed: false`, then re-run the modelled check expecting 5 of 20.
- **Goal:** Make retries finite. **Check:** Add `attemptCount: { increment: 1 }` to the `RETRYING` deferral path, then re-run the retry simulation expecting `FAILED` on the 3rd attempt with delays 1 and 5.
- **Goal:** Close the duplicate-send window. **Check:** Restructure `workerService.ts:65-128` so that only `sendViaChannel()` is inside the classifying `try`. Write down what should happen when `createDeliveryAttempt()` fails after a successful send.

### Rung 5: Isolation
- **Goal:** Remove the `passwordHash` leak. **Check:** Replace the `include` at `notificationRepository.ts:108-112` with a `select`. Confirm that the response no longer has `recipient.passwordHash` and that the open flow still works.
- **Goal:** Stop shipping the directory to VIEWERs. **Check:** Gate the `composer` field in `src/app/api/notifications/route.ts:26-34` on `notifications:create`.

## Honesty cap on these docs
This expansion was requested at 5-7x the original word count. It was stopped where verifiable material ran out, at roughly 2.2x (about 5,700 → 12,600 words across the README and ten docs). The application logic lives in about a dozen files: five services, eight repositories, and the rendering, channel, session, and permission helpers. Every trace, line number, and finding above was read from those files, and every *(run)* label corresponds to a check that was actually executed. Going further would have meant repeating these paths or adding generic queueing material that this code does not demonstrate. When you edit a file, re-verify the line references that point into it.

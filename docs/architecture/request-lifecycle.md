# Request Lifecycle

Request: Operator creates a notification batch
1. `src/app/api/notifications/route.ts` — `POST()` reads the cookie with `requireApiSession(request, "notifications:create")` and validates the body with `createNotificationBatchSchema.parse()`.
2. `src/services/notificationService.ts` — `createNotificationBatchForSession()` checks template/channel rules, loads recipients, and starts a transaction.
3. `src/repositories/userRepository.ts` — `findRecipientsByIds()` resolves the requested recipients with preferences included.
4. `src/repositories/templateRepository.ts` — `findTemplateById()` loads the selected template when one is provided.
5. `src/lib/notifications/rendering.ts` — `buildMessageValues()`, `renderTemplate()`, `isChannelOptedIn()`, and `isWithinQuietHours()` shape each delivery candidate.
6. `src/repositories/notificationRepository.ts` — `createNotificationBatch()` and `createNotification()` persist the batch and recipient-level notifications.
7. `src/repositories/deliveryRepository.ts` — `createNotificationDelivery()` creates one delivery row per recipient/channel with `QUEUED` or `SKIPPED`.
8. `src/repositories/auditLogRepository.ts` — `createAuditLog()` records the batch creation event.
9. Returns `200` with `{ batch }`.

Request: Viewer loads their notification history
1. `src/app/api/notifications/route.ts` — `GET()` verifies auth with `requireApiSession(request, "notifications:view:own")` and parses query params with `notificationQuerySchema`.
2. `src/services/notificationService.ts` — `listNotificationsForSession()` decides whether the actor should be scoped to self.
3. `src/repositories/notificationRepository.ts` — `listNotificationsForActor()` applies the ownership filter in the Prisma query.
4. `src/services/notificationService.ts` — `getNotificationComposerData()` also loads templates and recipients for operator/admin UI state. Correction: the route calls it unconditionally (`src/app/api/notifications/route.ts:26-29`), so a VIEWER also receives every user's id, name, email, and role. Only the page hides the composer (`src/app/notifications/page.tsx:36-37`).
5. `src/repositories/templateRepository.ts` — `listTemplates()` loads available templates.
6. `src/repositories/userRepository.ts` — `listRecipientDirectory()` loads recipient choices.
7. Returns `200` with `{ notifications, composer }`.

Request: Admin loads the monitoring dashboard
1. `src/app/api/admin/dashboard/route.ts` — `GET()` verifies the session with `requireApiSession(request)`.
2. `src/services/monitoringService.ts` — `getAdminDashboard()` calls `requireAction(session.role, "dashboard:view:admin")`.
3. `src/repositories/dashboardRepository.ts` — `getDashboardSnapshot()` fans out to metric queries.
4. `src/repositories/deliveryRepository.ts` — `countDeliveriesByStatus()`, `countStaleProcessingDeliveries()`, and `listRecentFailedDeliveries()` read queue health.
5. `src/repositories/notificationRepository.ts` — `countBatchesByStatus()` and `listRecentBatches()` read batch-level rollups.
6. Returns `200` with `{ deliveryCounts, batchCounts, staleProcessingCount, recentFailures, recentBatches }`.

Request: Viewer marks a sent notification as opened
1. `src/app/api/notifications/[id]/open/route.ts` — `POST()` verifies auth with `requireApiSession(request, "notifications:open:own")`.
2. `src/services/notificationService.ts` — `markNotificationOpenedForSession()` loads the notification, checks ownership, and rejects invalid transitions when no delivery is in `SENT`.
3. `src/repositories/notificationRepository.ts` — `findNotificationDetail()` returns the notification plus delivery state.
4. `src/repositories/deliveryRepository.ts` — `markDeliveryOpened()` transitions sent deliveries to `OPENED`.
5. `src/repositories/notificationRepository.ts` — `updateNotificationOpenedAt()`, `getDeliveryStatusesForNotification()`, `updateNotificationStatus()`, `getNotificationStatusesForBatch()`, and `updateBatchStatus()` recompute aggregates.
6. `src/repositories/auditLogRepository.ts` — `createAuditLog()` records the engagement event.
7. Returns `200` with `{ opened: true }`.

Request: Operator tries to load the admin dashboard and is rejected
1. `src/app/api/admin/dashboard/route.ts` — `GET()` verifies the session and forwards the request to the monitoring service.
2. `src/services/monitoringService.ts` — `getAdminDashboard()` calls `requireAction(session.role, "dashboard:view:admin")`.
3. `src/lib/auth/permissions.ts` — `requireAction()` throws `ApiError(403, ...)`.
4. `src/lib/http/api-errors.ts` — `withRouteErrorHandling()` catches the `ApiError` and serializes the failure.
5. Returns `403` with `{ error: "You do not have permission to perform this action." }`.

## Background lifecycle: one worker tick

The worker has no HTTP request. Its "request" is one loop iteration in `src/workers/notificationWorker.ts:20-31`.

1. `notificationWorker.ts:21` — `processDueDeliveries(env.WORKER_ID, 10)`.
2. `deliveryRepository.ts:13-42` — the claim CTE selects up to 10 rows that are in `QUEUED`, `RETRYING`, or `RATE_LIMITED`, are due (`availableAt <= NOW()`), and are unlocked or stale-locked. It uses `FOR UPDATE SKIP LOCKED` and flips them to `PROCESSING` with `lockedAt = NOW()` and `lockedBy = workerId`.
3. `deliveryRepository.ts:48-72` — re-reads the claimed rows with `notification`, `batch`, `recipient`, and `recipient.preferences`, then re-sorts them into claim order. The sort uses `findIndex` inside the comparator, which is O(n² log n). That is negligible at `limit = 10`.
4. `workerService.ts:143-146` — processes rows **sequentially**.
5. Per row (`workerService.ts:34-129`):
   - Resolve the destination from the *current* user row (line 36). A phone number removed after enqueue becomes a permanent 422 failure (`channels.ts:30-32`).
   - Reserve a rate-limit slot (lines 37-41). The slot is consumed *before* the send and is not refunded on failure. Today the reservation never denies anyway (README gap 1).
   - Send (lines 66-71). The simulated provider fails permanently if the body contains `[[permanent-failure]]` and transiently if it contains `[[transient-failure]]` (`channels.ts:34-40`).
   - Persist the outcome, write the attempt row, and recompute the notification and batch rollups (lines 73-85 or 97-122).
6. `notificationWorker.ts:30` — sleep 1 s if anything was claimed, otherwise 5 s.

Failure behaviour of the tick:
- An exception *outside* the per-row `try` ends the loop. That includes claim SQL errors, `reserveRateLimitSlot()` errors, and errors in the rate-limited branch at lines 43-63. The rejection propagates to `main().catch` (`notificationWorker.ts:34-37`), which calls `process.exit(1)`. The other rows from the same claim stay `PROCESSING` and are never reclaimed (README gap 3).
- Inside the `try`, any exception, including a database error *after* a successful send, is classified as a send failure (README gap 4).

## Debugging scenarios grounded in these paths

1. **"A delivery has said PROCESSING for hours."** Check `lockedBy` and `lockedAt` on the row. The dashboard's `staleProcessingCount` (`deliveryRepository.ts:179-190`) will include it. Cause: the worker died or threw mid-row. The claim query will never pick it up again, because `PROCESSING` is not in its status list (`deliveryRepository.ts:22-26`). Recovery is manual: `UPDATE "NotificationDelivery" SET status = 'RETRYING', "lockedAt" = NULL, "lockedBy" = NULL WHERE id = ...`. Before you do that, check `DeliveryAttempt` and the provider for evidence that the message was already sent.
2. **"Messages with `[[transient-failure]]` keep generating attempts every minute."** Expected with today's code. `attemptCount` stays 0, so every retry is scheduled +1 minute and `maxAttempts` never triggers (README gap 2). Look for many `DeliveryAttempt` rows with `attemptNumber = 1` and `result = FAILED` for one `deliveryId`.
3. **"A user received a message after opting out."** Compare `UserPreference.updatedAt` with `NotificationDelivery.createdAt`. If the opt-out came after the batch was created, the delivery was already `QUEUED`, and the worker does not re-check preferences (README gap 5).
4. **"A user got 7 emails in one hour; the limit is 5."** Inspect `RateLimitWindow` for that `(userId, EMAIL, windowStart)`. `sentCount` will read 5 (capped), while `DeliveryAttempt` shows more `SENT` rows. That confirms gap 1. If the attempts straddle the top of the hour, the fixed UTC window explains up to 10 per rolling hour even with a correct limiter.
5. **"Batch shows QUEUED but all its deliveries are SKIPPED."** Expected: no rollup runs for all-skipped notifications (see `docs/architecture/domain-model.md`, Notification).
6. **"Creating a batch with the same channel twice returns 500."** This is the `@@unique([notificationId, channel])` violation inside the batch transaction. The Zod schema does not reject duplicate channels.
7. **"Quiet hours look shifted by several hours."** The local time zone of the web process that created the batch, not the user's, decides `isWithinQuietHours()` (`rendering.ts:60`) and the resume time (`notificationService.ts:46-55`). The worker never evaluates quiet hours. Nothing in the repo sets `TZ`, so the result depends on the host.

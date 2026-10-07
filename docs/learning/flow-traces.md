# Flow Traces

## Flow: Create notification batch
1. `src/components/forms/notification-batch-form.tsx` — submit handler builds a `CreateBatchPayload`.
2. `src/hooks/useNotifications.ts` — `createBatch.mutationFn` fires `POST /api/notifications`.
3. `src/app/api/notifications/route.ts` — `POST()` verifies auth and parses `createNotificationBatchSchema`.
4. `src/lib/auth/session.ts` — `requireApiSession()` validates the signed cookie and the `notifications:create` permission.
5. `src/lib/validation/notificationSchemas.ts` — `createNotificationBatchSchema.parse()` validates body shape and cross-field rules.
6. `src/services/notificationService.ts` — `createNotificationBatchForSession()` loads recipients/templates, opens a transaction, renders content, and decides `QUEUED` vs `SKIPPED`.
7. `src/repositories/userRepository.ts` — `findRecipientsByIds()` loads recipients with preferences.
8. `src/repositories/templateRepository.ts` — `findTemplateById()` loads the selected template.
9. `src/repositories/notificationRepository.ts` — `createNotificationBatch()` and `createNotification()` persist batch and notification rows.
10. `src/repositories/deliveryRepository.ts` — `createNotificationDelivery()` persists one delivery row per requested channel.
11. `src/repositories/auditLogRepository.ts` — `createAuditLog()` records `notifications.batch_created`.
12. Returns `{ batch }`.

## Flow: Reject non-admin dashboard access
1. `src/hooks/useAdminDashboard.ts` — query fires `GET /api/admin/dashboard`.
2. `src/app/api/admin/dashboard/route.ts` — `GET()` authenticates the caller.
3. `src/lib/auth/session.ts` — `requireApiSession()` verifies the session cookie.
4. `src/services/monitoringService.ts` — `getAdminDashboard()` calls `requireAction(session.role, "dashboard:view:admin")`.
5. `src/lib/auth/permissions.ts` — `requireAction()` throws `ApiError(403, ...)`.
6. `src/lib/http/api-errors.ts` — `withRouteErrorHandling()` converts the thrown error into a JSON `403`.
7. Returns `{ error }`.

## Flow: Open tracking on a sent notification
1. `src/app/notifications/page.tsx` — "Mark as opened" button calls `notifications.markOpened.mutate(notification.id)`.
2. `src/hooks/useNotifications.ts` — `markOpened.mutationFn` fires `POST /api/notifications/[id]/open`.
3. `src/app/api/notifications/[id]/open/route.ts` — `POST()` authenticates the caller.
4. `src/services/notificationService.ts` — `markNotificationOpenedForSession()` loads the notification, checks ownership, and validates that at least one delivery is `SENT`.
5. `src/repositories/notificationRepository.ts` — `findNotificationDetail()` loads the notification and delivery state.
6. `src/repositories/deliveryRepository.ts` — `markDeliveryOpened()` transitions sent deliveries to `OPENED`.
7. `src/repositories/notificationRepository.ts` — `updateNotificationOpenedAt()`, `getDeliveryStatusesForNotification()`, `updateNotificationStatus()`, `getNotificationStatusesForBatch()`, and `updateBatchStatus()` recompute aggregates.
8. `src/repositories/auditLogRepository.ts` — `createAuditLog()` records `notifications.opened`.
9. Returns `{ opened: true }`.

## Flow: Async worker sends a queued delivery
1. `src/workers/notificationWorker.ts` — the polling loop calls `processDueDeliveries(env.WORKER_ID, 10)`.
2. `src/services/workerService.ts` — `processDueDeliveries()` claims due deliveries.
3. `src/repositories/deliveryRepository.ts` — `claimDueDeliveries()` atomically leases rows with `FOR UPDATE SKIP LOCKED`.
4. `src/services/workerService.ts` — `processSingleDelivery()` resolves the recipient target and rate-limit requirements.
5. `src/repositories/rateLimitRepository.ts` — `reserveRateLimitSlot()` atomically increments the current window or returns a defer time. (Correction: the defer branch is unreachable today. `allowed` is `sentCount <= limit`, and the capped `sentCount` never exceeds `limit`, per `rateLimitRepository.ts:49-61`.)
6. `src/lib/notifications/channels.ts` — `sendViaChannel()` simulates provider success, permanent rejection, or transient failure.
7. `src/repositories/deliveryRepository.ts` — `markDeliverySent()` or `markDeliveryDeferred()` or `markDeliveryFailed()` persists the outcome.
8. `src/repositories/deliveryRepository.ts` — `createDeliveryAttempt()` stores delivery history.
9. `src/services/notificationService.ts` — `recomputeNotificationState()` refreshes notification and batch rollups.
10. Returns `{ claimed, results }`.

## Flow: Data isolation on notification detail
1. `src/app/api/notifications/[id]/route.ts` — `GET()` authenticates the caller.
2. `src/services/notificationService.ts` — `getNotificationDetailForSession()` loads the detail record.
3. `src/repositories/notificationRepository.ts` — `findNotificationDetail()` returns the notification with recipient ownership.
4. `src/services/notificationService.ts` — `getNotificationDetailForSession()` compares `notification.recipientUserId` against `session.userId` when the actor lacks `notifications:view:any`.
5. `src/lib/http/api-errors.ts` — `withRouteErrorHandling()` serializes the `404` if the notification belongs to someone else.
6. Returns either `{ notification }` or a `404` ownership rejection. Note: on success, `notification.recipient` is the full `User` row, including `passwordHash` (`notificationRepository.ts:108-112`). No client hook calls this endpoint today. The route's header comment names `src/hooks/useNotificationDetail.ts`, which does not exist. The endpoint is still reachable directly.

## Flow: Batch creation, line by line, for one recipient with quiet hours
Input: OPERATOR session. Channels `["PUSH"]`, no template, body `"Hi {{recipientName}}"`, recipient `customer.two@example.com`. That user's seed preferences are quiet hours 22→6, push opted in (`prisma/seed.ts:74-89`), and push token `push-customer-2` (`prisma/seed.ts:69`).
1. `route.ts:40` — `requireApiSession(request, "notifications:create")` passes for OPERATOR (`permissions.ts:28-34`).
2. `route.ts:41` — Zod parse. `superRefine` passes: a body is present, and no subject is needed for PUSH (`notificationSchemas.ts:39-54`).
3. `notificationService.ts:89` — the same permission is re-checked.
4. `notificationService.ts:91-96` — skipped, because there is no template.
5. `notificationService.ts:102-109` — the recipient resolves (1 of 1).
6. `notificationService.ts:116` — transaction opens. The batch is created (lines 117-130) and the notification is created with `personalizedData = { recipientName: "Taylor Customer" }` (lines 133-146).
7. `notificationService.ts:149-151` — `requestedTime = now` (no `scheduledFor`).
8. `notificationService.ts:161-164` — body renders to `"Hi Taylor Customer"`. The subject is `null`, because the channel is not EMAIL (lines 153-159).
9. `notificationService.ts:166-167` — target `push-customer-2`, opted in.
10. `notificationService.ts:201-206` — if the web server's local hour is 22-23 or 0-5, `availableAt` becomes the next 06:00 local. Otherwise it is `now`.
11. `notificationService.ts:208-218` — the delivery is created as `QUEUED`.
12. `notificationService.ts:222-235` — the audit row is written. The transaction commits.
13. Returns `{ batch }` with status 200 (`api-errors.ts:21-25`).

Variant: the same request with `channels: ["SMS"]`. This user is index 4 in the seed's user list, so the seed set `smsOptIn: false` (`prisma/seed.ts:82`), and the user also has `phoneNumber: null` (`prisma/seed.ts:68`). The opt-out check runs first (`notificationService.ts:169-183`), so the delivery is created `SKIPPED` with "Recipient has opted out of this channel." The missing-destination branch (lines 185-199) is never reached for this user. The notification stays `QUEUED` permanently, because no rollup runs.

## Flow: Worker retry of a transient failure (current behaviour)
Input: a `QUEUED` EMAIL delivery whose `renderedBody` contains `[[transient-failure]]`.
1. Tick 1: claimed → `PROCESSING` (`deliveryRepository.ts:17-42`). `reserveRateLimitSlot()` allows it (`workerService.ts:37-41`). `sendViaChannel()` throws `Error("Temporary provider outage.")` (`channels.ts:38-40`).
2. `workerService.ts:93-95`: `isPermanentFailure = false`, `nextAttemptCount = 0 + 1 = 1`, `exhausted = 1 >= 3 = false`.
3. `workerService.ts:104-112`: `retryAt = now + 1 min`, `markDeliveryDeferred(RETRYING)`. `attemptCount` stays 0.
4. `workerService.ts:115-120`: a `DeliveryAttempt` is written with `attemptNumber: 1, result: FAILED`.
5. `workerService.ts:122`: the rollup runs. The notification status is computed from `[RETRYING]` → `QUEUED`.
6. Tick N (≥ 1 minute later): the row matches the claim filter again (`RETRYING`, due). Steps 1-5 repeat identically, indefinitely.
Expected behaviour per the code's own intent (`getRetryDelayMinutes`, lines 22-32): delays of 1, 5, then 15 minutes, followed by `FAILED / MAX_ATTEMPTS_EXCEEDED` on the third attempt. Fix: increment `attemptCount` in `markDeliveryDeferred()`, at least for `RETRYING`.

## Flow: Duplicate send after a post-send database error
1. `workerService.ts:66-71`: the provider accepts the message.
2. `workerService.ts:73-76`: `markDeliverySent()` commits `SENT`.
3. `workerService.ts:78-83`: `createDeliveryAttempt()` throws, for example because the connection dropped.
4. `workerService.ts:91-113`: the `catch` classifies this as transient and calls `markDeliveryDeferred(RETRYING)`. This overwrites `SENT`.
5. A later tick claims the row again and sends a second time, with a new random `providerMessageId`.
Mitigation: move the post-send writes out of the classification `try`, or make the send idempotent with a stable key such as the delivery id.

## Flow: Preference update
1. `src/hooks/usePreferences.ts` → `PUT /api/preferences`.
2. `src/app/api/preferences/route.ts:24-25` — session plus `preferenceUpdateSchema.parse()`, which requires both quiet-hour fields or neither, and not equal.
3. `preferenceService.ts:47-53` — verifies that the user still exists. Needed because the JWT could outlive the user.
4. `preferenceRepository.ts:31-38` — upserts by `userId`.
5. `preferenceService.ts:57-63` — audit row `preferences.updated`.
6. Effect on already-queued deliveries: **none**. Only future batches read the new values.

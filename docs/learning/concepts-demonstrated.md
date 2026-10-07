# Concepts Demonstrated

## Service layer
Where to look: `src/services/notificationService.ts` — `createNotificationBatchForSession()` owns the workflow and keeps route handlers thin.
Also see: `src/services/preferenceService.ts` for a smaller service with the same layering pattern.
Risk if wrong: Business rules leak into route files and become inconsistent across endpoints.

## Repository pattern
Where to look: `src/repositories/notificationRepository.ts` — `listNotificationsForActor()` and `findNotificationDetail()` own the query shapes.
Also see: `src/repositories/deliveryRepository.ts` for queue-table queries and raw SQL claiming.
Risk if wrong: Prisma access spreads across services and ownership filters get missed.

## Zod validation boundary
Where to look: `src/lib/validation/notificationSchemas.ts` — `createNotificationBatchSchema` validates complex write input before service code runs.
Also see: `src/lib/validation/preferenceSchemas.ts` for cross-field validation using `superRefine()`.
Risk if wrong: Invalid requests can create partial queue state or impossible scheduling inputs.

## Auth/session flow
Where to look: `src/lib/auth/session.ts` — `createSessionToken()`, `getSessionFromRequest()`, and `requireApiSession()` define the trusted session path.
Also see: `src/app/api/auth/login/route.ts` for where the signed cookie is issued.
Risk if wrong: Callers can impersonate other users or protected routes can run without a verified session.
As implemented: The JWT is verified with `jose` on every request (`session.ts:40-60`), and a token missing any of `userId`, `role`, `email`, or `name` is rejected (lines 47-49). It is stateless, with a 7-day expiry (line 36) and no revocation. The role claim is authoritative until the token expires. The cookie lacks `Secure` (line 101).

## Role-based access control
Where to look: `src/lib/auth/permissions.ts` — `rolePermissions` and `requireAction()` define every role check.
Also see: `src/services/monitoringService.ts` for an admin-only example.
Risk if wrong: One missed route can become a privilege escalation path.

## Ownership-based data isolation
Where to look: `src/repositories/notificationRepository.ts` — `listNotificationsForActor()` scopes viewer queries to `recipientUserId`.
Also see: `src/services/notificationService.ts` — `getNotificationDetailForSession()` rejects cross-user detail fetches.
Risk if wrong: Users can read or mutate another user's notification history.
As implemented: Row-level isolation holds for VIEWERs. Field-level isolation does not. The detail response includes the recipient's `passwordHash`, `phoneNumber`, and `pushToken` (`notificationRepository.ts:108-112`), and the list endpoint ships the whole user directory to every role (`src/app/api/notifications/route.ts:26-29`). OPERATOR and ADMIN can mutate (open) any user's notification (`notificationService.ts:292-296`).

## Status and state transitions
Where to look: `src/services/notificationService.ts` — `markNotificationOpenedForSession()` enforces that only sent deliveries can transition to opened.
Also see: `src/repositories/notificationRepository.ts` — `deriveNotificationStatus()` and `deriveBatchStatus()` roll up child state into parent state.
Risk if wrong: Dashboards and downstream workflows will trust invalid state.

## Background job design
Where to look: `src/services/workerService.ts` — `processDueDeliveries()` and `processSingleDelivery()` implement async processing outside the web request.
Also see: `src/workers/notificationWorker.ts` for the separate worker loop and `src/repositories/deliveryRepository.ts` for row claiming.
Risk if wrong: Deliveries can be lost, duplicated, or retried incorrectly.
As implemented, all three risks are present:
- **Lost.** A worker crash leaves rows in `PROCESSING` permanently (see "Atomic queue claiming").
- **Duplicated.** The `try` at `workerService.ts:65-91` wraps the provider call *and* three database writes. A failure in `createDeliveryAttempt()` or `recomputeNotificationState()` after `markDeliverySent()` has committed is caught as a send failure, and the row is set back to `RETRYING` (lines 103-113). The worker then sends again.
- **Retried incorrectly.** *(run)* Deferred retries never increment `attemptCount`, so transient failures retry every minute forever (`workerService.ts:94-95`, `deliveryRepository.ts:115-132`).

Error classification: `ApiError` with a 4xx status is permanent. Everything else is transient (`workerService.ts:93`). Missing destinations and `[[permanent-failure]]` bodies raise 422 (`channels.ts:30-36`). `[[transient-failure]]` raises a plain `Error` (`channels.ts:38-40`).

## Aggregate rollups (derived status)
Where to look: `notificationRepository.ts:217-287` (`deriveNotificationStatus`, `deriveBatchStatus`) and `notificationService.ts:57-71` (`refreshNotificationAndBatchState`).
How it works here: Parent status is recomputed from children after each worker outcome and each open. `SKIPPED` appears in both the "completed" and "failed" lists (lines 222-230). Because the all-completed check runs first, all-`SKIPPED` becomes `COMPLETED`. `RETRYING` and `RATE_LIMITED` are not named anywhere, so they fall through to `QUEUED`. All of this was confirmed with `node --test` on the extracted functions.
Gap: the recompute is read-then-write with no transaction and no lock. Two workers finishing two deliveries of the same notification can each compute from a snapshot that is missing the other's result. The last writer wins, and the stored status can be stale until the next recompute.

## Template rendering and personalization
Where to look: `src/lib/notifications/rendering.ts:14-31`.
How it works here: `{{ token }}` placeholders are replaced from a merged map: `recipientName` first, then batch defaults, then per-recipient values (lines 26-30). Because of that order, a default named `recipientName` overrides the real name. Missing tokens render as an empty string (line 18), which is a deliberate choice per the SENIOR NOTE. The check *(run)* confirmed both behaviours. Rendering happens once, at enqueue (`notificationService.ts:153-164`). Later template edits do not affect queued deliveries.

## Atomic queue claiming
Where to look: `src/repositories/deliveryRepository.ts` — `claimDueDeliveries()` uses one SQL statement with `FOR UPDATE SKIP LOCKED`.
Also see: `prisma/schema.prisma` — `NotificationDelivery.lockedAt` and `lockedBy` fields support lease tracking.
Risk if wrong: Multiple workers can process the same delivery at once.
As implemented: Claiming is genuinely atomic. The CTE locks candidate rows with `FOR UPDATE SKIP LOCKED` (`deliveryRepository.ts:31`), and the outer `UPDATE` flips them to `PROCESSING` in the same statement (lines 33-40). Lease *recovery* is not implemented, though. Rows stuck in `PROCESSING` are excluded by the status filter (lines 22-26), so `lockedAt < staleBefore` (line 28) never rescues them. The result is at-most-once on crash (the message is lost, not duplicated), plus the duplicate-send path described under "Background job design".

## Per-user/channel rate limiting
Where to look: `src/repositories/rateLimitRepository.ts` — `reserveRateLimitSlot()` uses an atomic upsert.
Also see: `src/services/workerService.ts` for how rate-limit failures become deferred queue state.
Risk if wrong: The platform will burst over its own throttling guarantees under concurrency.
As implemented: The *atomic upsert* part is a good pattern. `INSERT ... ON CONFLICT ("userId","channel","windowStart") DO UPDATE SET "sentCount" = CASE WHEN "sentCount" < limit THEN "sentCount" + 1 ELSE "sentCount" END RETURNING "sentCount"` (`rateLimitRepository.ts:43-56`) is one statement, so concurrent workers cannot both observe room. The *decision* on top of it is wrong. `allowed = sentCount <= limit` (line 61) is true even when the `CASE` declined to increment, because the capped value equals `limit`. A JS model of the statement, run under `node --test`, admitted 20 of 20 EMAIL sends against a limit of 5. Two fixes work: let the counter go past the limit and compare `sentCount <= limit`, or use `DO UPDATE ... WHERE "sentCount" < limit` and treat "no row returned" as denied. With the second fix, the existing `rows[0]?.sentCount ?? input.limit` fallback (line 58) would also need to change, because today it treats "no row" as allowed.
Window shape: fixed one-hour UTC buckets (`rateLimitRepository.ts:13-31`), not sliding. A user can receive up to 2× the limit across an hour boundary even with the decision fixed.

## Audit logging
Where to look: `src/repositories/auditLogRepository.ts` — `createAuditLog()` records durable action history.
Also see: `src/services/notificationService.ts` and `src/services/preferenceService.ts` for where business actions emit logs.
Risk if wrong: Operators lose a trustworthy trail for security and operational review.

## Multi-tenancy exclusion
Where to look: `docs/architecture/auth-and-permissions.md` — the "Why multi-tenancy is not included" section explains the deliberate single-tenant choice and the files that would change later.
Also see: `src/repositories/notificationRepository.ts` for the current user-scoped isolation boundary.
Risk if wrong: Teams may assume tenant isolation exists when the current implementation only provides user/role isolation.

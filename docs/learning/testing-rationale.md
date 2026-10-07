# Testing Rationale

## `tests/admin-dashboard-auth.test.ts` — rejects an operator session with 403

This is worth a test because admin dashboards are a classic place where teams accidentally rely on hidden navigation instead of real server-side authorization. The failure mode here is silent privilege escalation: an operator or viewer can hit the route directly and read operational data the UI never intended to show them.

A more thorough production suite would add:
- A positive test for `ADMIN`
- A `401` case for no session
- An integration test that exercises the actual client page plus route

## `tests/notification-schema.test.ts` — rejects an email batch without a subject when no template is provided

This is worth a test because invalid message shape should die at the validation boundary, not after the service has already started creating batch or delivery records. The failure mode here is partially defined queued work that only fails much later in the worker.

A more thorough production suite would add:
- More schema rejection cases for template/channel mismatches and oversized recipient lists
- Contract tests covering every supported channel combination
- Snapshot tests for validation payload shape if the frontend depends on it

## `tests/notification-open-transition.test.ts` — rejects opening a notification that has never been sent

This is worth a test because state transitions are where systems quietly lose integrity. If `FAILED` or `QUEUED` deliveries could move to `OPENED`, dashboards and downstream analytics would become untrustworthy.

A more thorough production suite would add:
- An idempotency test for already-opened notifications
- A positive test proving `SENT -> OPENED` works and recomputes aggregate state
- Route-level coverage for the endpoint in addition to the service-level transition test

## `tests/notification-data-isolation.test.ts` — does not return another viewer's notification detail

This is worth a test because list scoping alone is not enough. Attackers and curious users guess IDs and hit detail endpoints directly. The failure mode here is a direct data leak even if the list page looked correct.

A more thorough production suite would add:
- A list-endpoint scoping test against real seeded data
- Mutation tests proving one viewer cannot open another viewer's notification
- Integration coverage once tenant or organization scope is introduced in the future

## What the four tests actually exercise

| Test | Real code under test | Mocked | Gap it leaves |
| --- | --- | --- | --- |
| `admin-dashboard-auth.test.ts` | real route, real `jose` signing, real `requireAction()` | nothing. The 403 is thrown before any DB call (`monitoringService.ts:13`) | no positive ADMIN case. That case would need a database |
| `notification-schema.test.ts` | `createNotificationBatchSchema` | nothing | duplicate `channels` and duplicate recipient ids are accepted, which leads to a 500 and a 404 later |
| `notification-open-transition.test.ts` | `markNotificationOpenedForSession()` | all repositories (`tests/notification-open-transition.test.ts:4-35`) | the OPERATOR "open anyone's" path; the non-transactional multi-write |
| `notification-data-isolation.test.ts` | `getNotificationDetailForSession()` | all repositories (`tests/notification-data-isolation.test.ts:4-35`) | the mocked detail object has no `recipient`, so the `passwordHash` field leak cannot show up in this test |

`tests/setup.ts` supplies a default `DATABASE_URL` and `SESSION_SECRET` (lines 1-6), so `src/lib/env.ts` parses successfully at import. No test opens a database connection.

Nothing under `tests/` touches `workerService.ts`, `deliveryRepository.ts`, `rateLimitRepository.ts`, `rendering.ts`, or the rollup functions. Every verified queue defect lives in those files.

## Checks run during the doc review

The Vitest suite was **not** run, because no dependencies are installed in this checkout and installing was out of scope. Instead, the pure logic was copied into a scratch `.mjs` file and run with `node --test` on Node 22.16.0, with no packages. All 10 checks passed. "Passed" means the asserted behaviour, including the defects, was confirmed.

| # | Check | Source under test | Result |
| --- | --- | --- | --- |
| 1 | 20 reservations against limit 5 → all 20 allowed, stored count 5 | `rateLimitRepository.ts:43-63` (SQL modelled in JS) | pass (defect confirmed) |
| 2 | `12:59:59Z` and `13:00:00Z` land in different windows; `nextWindow` = top of next UTC hour | `rateLimitRepository.ts:13-31` | pass |
| 3 | 10 transient failures → still `RETRYING`, every `attemptNumber` 1, every delay 1 min | `workerService.ts:22-32`, `91-113` + `deliveryRepository.ts:115-132` | pass (defect confirmed) |
| 4 | `[SKIPPED,SKIPPED]` → COMPLETED; `[FAILED,SKIPPED]` → FAILED; `[SENT,SKIPPED]` → COMPLETED | `notificationRepository.ts:217-258` | pass |
| 5 | `[SENT,RETRYING]`, `[RATE_LIMITED]`, `[FAILED,RETRYING]` → QUEUED; `[FAILED,PROCESSING]` → PROCESSING | same | pass |
| 6 | Batch `[PARTIAL_FAILURE,FAILED]` and `[PARTIAL_FAILURE]` → QUEUED; `[COMPLETED,PARTIAL_FAILURE]` → PARTIAL_FAILURE | `notificationRepository.ts:260-287` | pass |
| 7 | Unknown placeholder → `""`; default `recipientName` overrides the real name | `rendering.ts:16-31` | pass |
| 8 | Quiet hours 22→6 at local 23, 5 → quiet; at 6, 12 → not quiet | `rendering.ts:51-67` | pass |
| 9 | Resume time: 23:30 → next day 06:00; 05:00 → same day 06:00 | `notificationService.ts:46-55` | pass |
| 10 | Cookie parser keeps `=` in values, first duplicate wins, null header → null | `session.ts:62-73` | pass |

Check 1 models the Postgres statement in JavaScript. It shows the arithmetic consequence of the `CASE` plus `<=`, but it was not executed against Postgres. Check 3 simulates the repository writes; it does not call Prisma.

## Tests worth adding, in priority order
1. **Rate-limit decision.** Against a real Postgres, call `reserveRateLimitSlot()` `limit + 1` times and assert that the last call returns `allowed: false`. This fails today.
2. **Retry exhaustion.** With `sendViaChannel` mocked to throw a plain `Error`, run `processDueDeliveries()` three times (advancing `availableAt`) and assert `FAILED / MAX_ATTEMPTS_EXCEEDED`. This fails today.
3. **Stale-lease recovery.** Insert a `PROCESSING` row with `lockedAt` 10 minutes old and assert that `claimDueDeliveries()` returns it. This fails today.
4. **Field exposure.** Call `GET /api/notifications/[id]` as the recipient and assert that `recipient.passwordHash` is absent. This fails today.
5. **Composer gating.** As a VIEWER, call `GET /api/notifications` and assert that there is no `composer` key. This fails today.
6. **Duplicate-send guard.** Mock `createDeliveryAttempt` to throw after a successful send, and assert that the delivery stays `SENT`. This fails today.
7. **Rollup unit tests.** Turn checks 4-6 into Vitest cases, because `deriveNotificationStatus()` and `deriveBatchStatus()` are pure and exported.

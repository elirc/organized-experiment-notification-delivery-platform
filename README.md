# Notification Delivery Platform

Production-style Next.js application for sending queued notifications over email, SMS, and push with retry logic, delivery history, user preferences, rate limiting, and an admin monitoring surface.

## Stack

- Next.js 16 + React + TypeScript
- PostgreSQL + Prisma 7
- Tailwind CSS
- Zod validation
- TanStack Query
- REST route handlers
- Dedicated Node worker in `src/workers/notificationWorker.ts`

## Run Locally

1. Create a `.env` file. (No `.env.example` is committed in this repo.) The variables come from `src/lib/env.ts:3-7`:
   - `DATABASE_URL` (required, no default)
   - `SESSION_SECRET` (required, minimum 16 characters, no default)
   - `WORKER_ID` (optional, defaults to `local-worker-1`)

   Both the web app and the worker parse this schema at import time. A missing variable crashes the process on start.
2. Start PostgreSQL and point `DATABASE_URL` at it.
3. Run `npm install`.
4. Run `npx prisma generate`.
5. Run `npm run db:push`.
6. Run `npm run db:seed`.
7. In one terminal run `npm run dev`.
8. In another terminal run `npm run worker`.

Seeded credentials live on the home page in `src/app/page.tsx`.

## Docs

- Architecture: `docs/architecture/*`
- Learning guides: `docs/learning/*`

## Known gaps (verified in code; details in the docs)

The feature list above describes intent. A line-by-line review found these differences between what the docs and comments claim and what the code does. Each is explained in `docs/architecture/README.md`, under "Verified gaps".

- **Rate limiting never rejects.** `reserveRateLimitSlot()` caps `sentCount` at the limit and then admits whenever `sentCount <= limit` (`src/repositories/rateLimitRepository.ts:49-61`).
- **Transient failures retry forever.** The retry path never increments `attemptCount` (`src/repositories/deliveryRepository.ts:115-132`), so `maxAttempts` is never reached (`src/services/workerService.ts:94-95`).
- **Crashed deliveries are never recovered.** The claim query only selects `QUEUED`/`RETRYING`/`RATE_LIMITED` rows (`deliveryRepository.ts:22-26`), so a row left in `PROCESSING` is never picked up again, despite the lease timeout.
- **The notification detail API returns the recipient's password hash.** `findNotificationDetail()` includes the full `recipient` row (`src/repositories/notificationRepository.ts:108-112`).
- **Preferences are checked only when a batch is created**, not when the worker sends (`src/services/workerService.ts:34-129` never reads opt-ins or quiet hours).

The four Vitest files under `tests/` were not run during the doc review, because no dependencies are installed in this checkout. Dependency-free `node --test` checks of the pure logic were run instead. See `docs/learning/testing-rationale.md`.

# Auth And Permissions

## Session flow

- Login input is validated in `src/lib/validation/authSchemas.ts` inside `loginSchema`.
- Credentials are checked in `src/services/authService.ts` inside `loginWithPassword()`.
- The signed cookie is created in `src/lib/auth/session.ts` inside `createSessionToken()` and written by `src/app/api/auth/login/route.ts` in `POST()`.
- Later API requests are authenticated in `src/lib/auth/session.ts` inside `getSessionFromRequest()` and `requireApiSession()`.
- The client bootstraps current-user state from `src/app/api/auth/me/route.ts` in `GET()` and `src/hooks/useSession.ts`.

## RBAC enforcement

- The permission matrix lives in `src/lib/auth/permissions.ts` in `rolePermissions`.
- Most role checks go through `requireAction()` in `src/lib/auth/permissions.ts`. Exceptions: the detail and open paths call `can()` directly (`notificationService.ts:269`, `292`), and `listNotificationsForActor()` compares `actorRole === UserRole.VIEWER` inline (`notificationRepository.ts:66`). The inline comparison bypasses the permission matrix. A new role that should be self-scoped would see every notification unless that line is also updated.
- Admin dashboard access is enforced in `src/services/monitoringService.ts` inside `getAdminDashboard()`, which is called by `src/app/api/admin/dashboard/route.ts`.
- Notification creation is enforced in `src/services/notificationService.ts` inside `createNotificationBatchForSession()`, which is called by `src/app/api/notifications/route.ts` in `POST()`.
- Preference management is enforced in `src/app/api/preferences/route.ts` through `requireApiSession(request, "preferences:manage:own")`.

## Roles

- `ADMIN`
  Allowed by `src/lib/auth/permissions.ts`: create notifications, view any notification, open own notifications, manage own preferences, view admin dashboard.

- `OPERATOR`
  Allowed by `src/lib/auth/permissions.ts`: create notifications, view any notification, open own notifications, manage own preferences.
  Not allowed: `dashboard:view:admin`.

- `VIEWER`
  Allowed by `src/lib/auth/permissions.ts`: view own notifications, open own notifications, manage own preferences.
  Not allowed: create batches or view the admin dashboard.

## Ownership and data isolation

- List scoping is enforced in `src/repositories/notificationRepository.ts` inside `listNotificationsForActor()`. The repository itself applies `recipientUserId` filtering when the actor is a `VIEWER` or when the caller explicitly requests `mine=true`.
- Detail scoping is enforced in `src/services/notificationService.ts` inside `getNotificationDetailForSession()`. For a VIEWER, even a guessed notification ID returns `404` when `recipientUserId !== session.userId`. ADMIN and OPERATOR hold `notifications:view:any` and skip this check (`notificationService.ts:269-273`).
- Open tracking uses the same ownership boundary in `src/services/notificationService.ts` inside `markNotificationOpenedForSession()`. The action is named `notifications:open:own`, but because the ownership check is skipped for `view:any` roles (`notificationService.ts:292-296`), an OPERATOR or ADMIN can mark **any** user's notification as opened. That writes `OPENED` engagement data the recipient never generated. The audit row records the actor (`notificationService.ts:310-318`), which is the only trace of this.
- **What the detail response contains.** It is not only ownership-scoped data. The `recipient` object is the full `User` row, including `passwordHash` (`notificationRepository.ts:108-112`). See `docs/architecture/README.md`, gap 7.

## Why multi-tenancy is not included

This codebase is single-tenant with explicit auth and role-based permissions. The product requirements did not require tenant-aware isolation, and the learning goal here is queue reliability plus backend layering, not organization scoping.

To add multi-tenancy later, these files would need to change:

- `prisma/schema.prisma`
  Add `Tenant` or `Organization` plus `tenantId` on tenant-owned models.

- `src/lib/auth/session.ts`
  Include `tenantId` in the signed session payload.

- `src/repositories/notificationRepository.ts`, `src/repositories/deliveryRepository.ts`, `src/repositories/preferenceRepository.ts`
  Add tenant filters to every tenant-owned query.

- `src/lib/auth/permissions.ts`
  Separate platform permissions from org-scoped permissions.

- `src/services/notificationService.ts`
  Pass tenant context into every batch, notification, and delivery write.

## Session token details as implemented

- **Format.** An HS256 JWT signed with `SESSION_SECRET` through `jose` (`src/lib/auth/session.ts:27-38`). The claims are `userId`, `email`, `name`, and `role`, plus `iat` and `exp` (7 days, line 36).
- **Cookie attributes.** `HttpOnly; SameSite=Lax; Path=/; Max-Age=604800` (`session.ts:100-102`). There is **no `Secure` attribute** in any environment, so the cookie is also sent over plain HTTP.
- **The role is trusted from the token for its whole lifetime.** `requireApiSession()` authorizes with `session.role` from the verified JWT (`session.ts:85-98`) and never reloads the user. Demoting an ADMIN, or deleting a user, has no effect on existing tokens for up to 7 days. Only `/api/auth/me` touches the database, and it returns 404 for a deleted user (`authService.ts:34-39`). The other routes keep working.
- **Logout is client-side only.** `clearSessionCookie()` (`session.ts:104-106`) expires the cookie in the browser. A copied token remains valid until `exp`.
- **Cookie parsing.** `readCookieValue()` (`session.ts:62-73`) takes the *first* cookie whose name matches and keeps any `=` inside the value. Both behaviours were confirmed with an extracted `node --test` check.
- **Secret strength.** `SESSION_SECRET` is required and has no default (`src/lib/env.ts:5`). The minimum length is 16 characters, which is short for an HMAC key, though it is enforced.
- **Login.** The email is lower-cased and trimmed by Zod (`authSchemas.ts:11`). For unknown emails, `loginWithPassword()` returns the same message as for a wrong password, but it skips `bcrypt.compare` (`authService.ts:16-24`). The two cases therefore take measurably different time, even though the SENIOR NOTE at line 15 calls the endpoint enumeration-safe.

## Role matrix (verified against `src/lib/auth/permissions.ts:19-40`)

| Action | ADMIN | OPERATOR | VIEWER | Enforced at |
| --- | --- | --- | --- | --- |
| `notifications:create` | yes | yes | no | `route.ts:40` (POST) and `notificationService.ts:89` |
| `notifications:view:any` | yes | yes | no | `notificationService.ts:269`, `292` via `can()`; list scoping uses the inline VIEWER check instead |
| `notifications:view:own` | yes | yes | yes | `src/app/api/notifications/route.ts:21`, `[id]/route.ts:16` |
| `notifications:open:own` | yes | yes | yes | `[id]/open/route.ts:16`, `notificationService.ts:284` |
| `preferences:manage:own` | yes | yes | yes | `src/app/api/preferences/route.ts:17`, `24` |
| `dashboard:view:admin` | yes | no | no | `monitoringService.ts:13` (the route at `admin/dashboard/route.ts:13` checks only that a session exists) |

## Data isolation audit

| Surface | Scoped? | Evidence |
| --- | --- | --- |
| `GET /api/notifications` list | VIEWER: own rows only. OPERATOR/ADMIN: all rows unless `mine=true` | `notificationRepository.ts:66-70` |
| `GET /api/notifications` `composer` | **No.** Every role gets all users' email and role | `route.ts:26-34`, `userRepository.ts:41-51` |
| `GET /api/notifications/[id]` | Ownership yes (VIEWER). Field exposure **no**: `passwordHash` included | `notificationService.ts:269-277`, `notificationRepository.ts:108-112` |
| `POST /api/notifications/[id]/open` | VIEWER: own only. OPERATOR/ADMIN: any | `notificationService.ts:292-296` |
| `GET/PUT /api/preferences` | Own row only. The user id comes from the session, never from the request | `preferenceService.ts:17-21`, `47-55` |
| `GET /api/admin/dashboard` | ADMIN only. Recent failures include full recipient rows | `monitoringService.ts:13`, `deliveryRepository.ts:197-203` |

## Exercises

- **Goal:** Prove the role is never re-read. **Check:** Search `src/lib/auth/session.ts` and `src/app/api/` for a database lookup between `verifySessionToken()` and `requireAction()`. There is none. Compare this with how `/api/auth/me` calls `getCurrentUserProfile()`.
- **Goal:** Close the `passwordHash` leak with the smallest change. **Check:** Replace the `include` at `notificationRepository.ts:108-112` with a `select` listing only the fields the UI needs. Confirm that `markNotificationOpenedForSession()` still has what it reads: `recipientUserId`, `deliveries[].status`, `deliveries[].id`, and `batchId`.
- **Goal:** Make `open` respect "own". **Check:** Decide whether `notificationService.ts:292-296` should drop the `canViewAny` bypass. Then write the test that a VIEWER-style check would need: an OPERATOR opening another user's notification gets 404.
- **Goal:** Stop the directory leak. **Check:** Gate `getNotificationComposerData()` behind `can(session.role, "notifications:create")` in `route.ts:26-29`. A VIEWER response should then have no `composer` key.

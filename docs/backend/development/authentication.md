---
title: "AskAide AI - Authentication"
description: "How backend authentication works: JWT token structure, login and refresh flows, protected routes, RBAC role guards, and password security."
sidebar_position: 370
---

# AskAide AI - Authentication

**Last Updated:** 2026-12-29

---

## Authentication Strategy

**Primary Method:** JWT (access + refresh token pair), sent as an `Authorization: Bearer` header and also set as httpOnly cookies
**Secondary Method:** Google OAuth  
**OTP:** Email verification via OTP (one shared OTP model)  
**Email confirmation:** a soft check at signup, by a single-use link (see Email Verification)

---

## Token Structure

### Access Token
- **Type:** JWT
- **Expiry:** 2 hours
- **Payload:**
  ```json
  {
    "id": "ObjectId",
    "email": "user@example.com",
    "accountType": "Student",
    "iat": 1704384000,
    "exp": 1704391200
  }
  ```

### Refresh Token
- **Type:** JWT
- **Expiry:** 30 days (`REFRESH_TOKEN_EXPIRY`, default `30d`)
- **Usage:** Single-use. Each `/refresh` call claims the token and revokes it in one atomic database update, then issues a new pair. A second request with the same token (even one sent at the same moment) gets `401 REFRESH_TOKEN_REVOKED`
- **Rotation grace:** a retry of an already-rotated token 2 to 60 seconds after it was revoked gets a fresh pair, so a response lost to a network drop does not log the user out. The window is `REFRESH_GRACE_COOLDOWN_MS` (2 s) to `REFRESH_GRACE_MS` (60 s). Under 2 seconds the request is treated as a race and refused; after 60 seconds it is treated as a replay
- **Max active:** 10 per user (`MAX_REFRESH_TOKENS`, multi-device support). The oldest is revoked when a new one would exceed the limit
- **Storage:** SHA-256 hashed in MongoDB; a TTL index removes records after `expiresAt`

### Auth Cookies

Login, Google sign-in, signup, demo sign-in and refresh also set the tokens as httpOnly cookies (`src/shared/utils/authCookies.js`). The JSON body is unchanged, so a client that keeps its tokens in storage works as before.

| Cookie | Holds | Path | Lifetime |
|--------|-------|------|----------|
| `aa_at` | Access token | `/` | Until the token expires |
| `aa_rt` | Refresh token | `/api/v1/authenticate` (sent only to refresh and logout) | Until the token expires |

- Both are `httpOnly`. `Secure` is on in production (or when `COOKIE_SECURE=true`, or when SameSite is `none`).
- `COOKIE_SAMESITE` sets SameSite (`lax` by default, `strict` or `none`); `COOKIE_DOMAIN` is optional (for example a parent domain shared by the app and the API).
- `/refresh` and `/logout` take the refresh token from the body first, else from `aa_rt`; with neither, refresh answers `400 MISSING_REFRESH_TOKEN`. Logout revokes the token and clears both cookies.
- The cookies are meant for an API served on the app's own site. A browser does not send cookies set by an API on a different registrable domain (and never on a public suffix such as a shared hosting domain) from the app's origin, so until the API is on the app's own site the frontend keeps sending the `Authorization` header and the cookies are inert.

### CSRF Origin Check

A browser attaches cookies to a request that another site triggers, but never attaches our `Authorization` header. So the `csrfOrigin` middleware (mounted after `cookie-parser`) refuses a state-changing request (anything but `GET`, `HEAD` or `OPTIONS`) that carries an auth cookie and no `Authorization` header, unless its `Origin` (else `Referer`) is on the allowlist, with `403 CSRF_ORIGIN`. The allowlist is the same one CORS uses: `CORS_ORIGINS` (comma-separated) plus `FRONTEND_URL`, plus the Vite dev origins outside production. Requests with a bearer header, and requests with no auth cookie, are not affected.

---

## Authentication Flows

### Email/Password Login

```
1. Client sends POST /api/v1/authenticate/login
   Body: { userName, password }
           │
           ▼
2. Server validates credentials
   - Find user by email or userName
   - Compare password hash (bcrypt)
           │
           ▼
3. Generate token pair
   - accessToken (2h) + refreshToken (30d)
           │
           ▼
4. Return tokens to client
   { success: true, user: {...}, tokens: { accessToken, refreshToken, expiresIn } }
           │
           ▼
5. Client stores token
   - the web app keeps both tokens in localStorage
   - (the same tokens are also set as httpOnly cookies, see Auth Cookies)
           │
           ▼
6. Client includes token in requests
   Authorization: Bearer <accessToken>
```

### Token Refresh

```
1. Client detects 401 on accessToken expiry
           │
           ▼
2. Client sends POST /api/v1/authenticate/refresh
   Body: { refreshToken }
           │
           ▼
3. Server verifies & rotates:
   - Claim the hashed refreshToken in one atomic update
     (match: not revoked → set revoked); no match → 401
   - If the claimed token has expired → 401
   - Issue new accessToken + new refreshToken
           │
           ▼
4. Return new token pair (same shape as login)
```

### Google OAuth

```
1. Client sends POST /api/v1/authenticate/google
   Body: { idToken, referralCode?, accountType?, acquisition? }
           │
           ▼
2. Server verifies with Google
   - Finds user by googleId
   - OR links by matching email
   - OR auto-creates an account: a Teacher if accountType is
     'Teacher', otherwise a Student. A Google signup is created
     with emailVerified: true (Google already checked the address)
           │
           ▼
3. For a new account only: store acquisition details and credit
   the account to the owner of referralCode (never fails the login)
           │
           ▼
4. Return { user, tokens, isNewUser, referral } — same shape as login
```

### Signup

```
POST /api/v1/authenticate/signup
Body: { userName, email, password, confirmPassword, name,
        accountType?, contactNumber?, referralCode?, acquisition? }
- accountType: Student (default) or Teacher (Teachers can sign up
  on their own and create class join links). Any other value gets
  400. Principals are created by an admin and
  linked to a school; parents come through the parent module
- New accounts are created with approved: true and emailVerified: false
- A confirmation link is emailed in the background (see Email Verification);
  a mail failure never fails the signup
- A valid referralCode credits the new account to its inviter;
  a bad or stale code is ignored and never fails the signup
- Returns { user, tokens, referral } (auto-login)
```

### Demo School Sign-In

```
POST /api/v1/demo/login
Body: { role?: 'principal' | 'teacher' | 'parent' | 'student' }   (default 'principal')
- Public and passwordless: no credentials are needed. Limited to 20 requests per hour per IP
- Returns the same { user, tokens } shape as login, for an account of the public demo school
- Demo accounts cannot change their profile, email or password (403 DEMO_READ_ONLY)
- 503 DEMO_REBUILDING / DEMO_NOT_READY while the nightly rebuild is running
```

### Password Slips (School Logins)

Parent and student logins issued on a printed slip use a generated 8-character password. A slip's state is `new` (no slip yet), `not-used` (no sign-in since the latest slip) or `using`. An account that has signed in but never had a slip counts as `using`: printing a section never resets its password. Printing a section skips accounts that are `using`, and the reset itself is a conditional update, so an account that signs in between the read and the write is left alone. A new slip password ends every open session of that account. Renewing one account always replaces the password, even if it is used.

### Password Change

```
POST /api/v1/authenticate/changepassword
Body: { oldPassword, newPassword, confirmPassword }
- Revokes ALL refresh tokens → forces re-login on all devices
```

### Email Verification

Two separate mechanisms exist.

**OTP** (a code mailed on request):

```
POST /api/v1/authenticate/verify-email
Body: { email, otp }    (OTP TTL: 5 min)
```

There is one OTP model (`src/shared/models/otp.model.js`). Its `createdAt` defaults per document, so the 5-minute expiry counts from each code's own creation time. OTP mail logs never carry the address.

**Confirmation link at signup** (soft: nothing is blocked until it is clicked):

```
(signup)                    emailVerified: false, link mailed (valid 7 days)
POST /api/v1/authenticate/verify-email-link
Body: { token }             token = 64 hex characters from the mailed
                            /verify-email/:token link
  → { verified: true }      works signed in or not; 400 VERIFY_LINK_INVALID
                            when expired or already used
POST /api/v1/authenticate/resend-verification      (signed in)
  → { sent: true } or { alreadyVerified: true }    3 per hour per IP
```

- Only the SHA-256 hash of the token is stored (`emailVerifyTokenHash`, with `emailVerifyExpires`); the token is single use.
- `emailVerified` is `false` after an email signup until the link is clicked, `true` for Google signups and after a confirmed email change. Accounts created before 2026-11-19, and imported accounts, have no value and are never asked to confirm.
- Nothing is gated on it yet.

### Changing the Login Email

```
POST /api/v1/profile/email/request-change   Body: { email }
  - Emails a 6-digit code to the NEW address; the account is unchanged
POST /api/v1/profile/email/confirm-change   Body: { code }
  - Switches the login email and tells the old address
```

- Code: SHA-256 hash only, expires after 10 minutes, 5 wrong tries, re-send once a minute
- A confirmed change sets `emailVerified` to `true`
- Both routes: 10 requests per 15 minutes per IP
- The new address is re-checked for uniqueness (case-insensitive) at confirm time
- Google sign-in matches by Google ID, so it keeps working after the change

---

### Quick account at Buy (Board Sprint)

`POST /board-sprint/quick-account` creates a Student from an email address alone and signs it in, so a guest can pay without a signup form. The account gets a welcome email with a 7-day set-password link; using a reset link also confirms the email. It never signs in to an existing account (`409 EMAIL_TAKEN`).

### Deleted accounts

`DELETE /profile/delete` marks the account deleted, revokes its refresh tokens and push subscriptions, and frees its email and username. Refresh refuses a deleted user. Personal data is erased after 30 days.

---

## Protected Routes

### Middleware: `src/shared/middleware/auth.js`

JWT is accepted from either of, in this order:
- **Header:** `Authorization: Bearer <token>` (what the frontend uses today)
- **Cookie:** `aa_at=<jwt>`, the httpOnly access cookie set at sign-in (`cookie-parser` is mounted, so `req.cookies` is populated). A state-changing request signed in by this cookie alone must pass the CSRF origin check above

On success, `auth` also records the user as active today: one `useractivitydays` row per user per IST day plus `User.lastActiveAt`. The write happens at most once per user every 15 minutes, is not awaited, and a failure never fails the request. `optionalAuth` (used by public routes such as challenge play) does not record activity.

### Available Role Guards (all also allow `SuperAdmin`)

| Guard | Required `accountType` |
|-------|----------------------|
| `auth` (bare) | Any authenticated user |
| `isStudent` | `Student` |
| `isTeacher` | `Teacher` |
| `isPrincipal` | `Principal` |
| `isParent` | `Parent` |
| `isTeacherOrPrincipal` | `Teacher` or `Principal` |
| `isNormalUser` | `NormalUser` |

`isSuperAdmin` admits only `SuperAdmin`.

### Ownership Guards and Helpers

A role alone doesn't give access to another user's records. These checks tie a request to the caller:

| Guard / helper | Behaviour | Used on |
|----------------|-----------|---------|
| `isSelfOrSuperAdmin(param)` | Continues only when `req.params[param]` is the caller's own id, or the caller is a `SuperAdmin`. Otherwise `403` with `code: "NOT_YOUR_DATA"` | `/teacher-dashboard/:teacherId/...`; `/streaks/:userId` and `use-freeze`; `/daily-challenge/:userId`, `complete` and `history`; `/progress/user/:userId`; `/user-answers/user/:userId`; `/badges/:userId`; `/session-feedback/nps/check/:userId` |
| `principalSchoolScope` | Runs after `isPrincipal`. Sets `req.schoolScope` to the principal's school; a `SuperAdmin` gets no limit. A principal with no school linked gets `403` with `code: "NO_SCHOOL"` | Principal routes for teachers (`/teacher`), school update (`PUT /school/:id`) and section writes (`/sections`) |
| `canAccessUser(reqUser, ownerId)` (`src/shared/utils/access.js`) | `true` for the owner or a `SuperAdmin` | Sessions (`/sessions/user/:userId`, `/sessions/last-incomplete/:userId`, a single session, ending one, share cards) |

Teachers, principals and parents see students only through their own dashboards (`/teacher-dashboard`, `/principal`, `/parent-dashboard`), which check the teacher–student, school or parent–child link.

---

## Role-Based Access Control (RBAC)

### Available Roles
| Role | Description | Access Level |
|------|-------------|--------------|
| `SuperAdmin` | System administrator | Full access |
| `Principal` | School principal | Their own school only |
| `Teacher` | Teacher | Their own dashboard and assigned students |
| `Student` | Student | Personal data only |
| `Parent` | Parent/guardian | Child's data only |

---

## Password Security

### Hashing
- **Algorithm:** bcrypt
- **Salt Rounds:** 10

### Password Requirements
- Minimum 8 characters
- Must include at least one letter and one number (any other characters allowed)

### Password Field Behavior
- `password` has `select: false` — must use `.select('+password')` to read
- `email` has `unique: true` — signing up with a taken address returns `400 EMAIL_TAKEN`

---

## API Endpoints

All under `/api/v1/authenticate/`:

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/login` | POST | Rate-limited | `{ userName, password }` → `{ user, tokens }` |
| `/signup` | POST | Rate-limited | `{ userName, email, password, confirmPassword, name, accountType?, referralCode?, acquisition? }` → `{ user, tokens, referral }` |
| `/google` | POST | Rate-limited | `{ idToken, referralCode?, accountType?, acquisition? }` → `{ user, tokens, isNewUser, referral }` |
| `/sendotp` | POST | Rate-limited | `{ email }` → mails an OTP |
| `/refresh` | POST | None | `{ refreshToken }` (or the `aa_rt` cookie) → new token pair, also set as cookies (each refresh token works once, with a 2 to 60 second retry grace) |
| `/logout` | POST | None | `{ refreshToken }` (or the `aa_rt` cookie) → revoke token and clear the cookies |
| `/changepassword` | POST | auth | Password change (revokes all refresh tokens) |
| `/reset-password-token` | POST | Rate-limited | Send reset email |
| `/reset-password` | POST | Rate-limited | `{ token, password, confirmPassword }` — revokes all refresh tokens |
| `/verify-email` | POST | Rate-limited | `{ email, otp }` — OTP TTL: 5 min |
| `/verify-email-link` | POST | Rate-limited | `{ token }` → `{ verified: true }`; `400 VERIFY_LINK_INVALID` when expired or used |
| `/resend-verification` | POST | auth, 3/hour per IP | New confirmation link → `{ sent: true }` or `{ alreadyVerified: true }` |

---

## Security Best Practices

1. **Never log tokens** — Exclude from API logger
2. **Use HTTPS** in production
3. **Short access token expiry** (2h) with single-use, rotating refresh tokens
4. **Password change/reset revokes all sessions**
5. **Rate limiting:** login 10 req/15min, signup 10 req/hour, plus a global 500 requests per 5 minutes per IP. The global limiter skips only Swagger UI and `/ping`, and skips loopback addresses only when `NODE_ENV=development`: elsewhere a loopback `req.ip` can mean an untrusted proxy hop, which would exempt every request.
6. **Operator-key stripping:** every body, query and params object is stripped of keys starting with `$` before it reaches a controller (`sanitizeMongo`), so `{ "email": { "$ne": null } }` cannot turn a lookup into "match anything". Dotted keys are kept.
7. **Origin allowlist:** CORS answers only origins on the allowlist, with credentials; the `Content-Disposition` header is exposed so CSV downloads keep the server's file name.
8. **Cookie sign-in** is origin-checked (see CSRF Origin Check)

---


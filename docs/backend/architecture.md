---
title: "Backend Architecture"
description: "How the Express backend is organized: request lifecycle, middleware chain, the module pattern, the shared layer, and background jobs."
sidebar_position: 300
---

# Backend Architecture

## Request Lifecycle

```
Request → helmet → rateLimiter (500 req/5min, skip /api-docs /ping; localhost only in development)
  → cors (explicit origin allowlist, credentials:true)
  → compression (level 6, threshold 10KB)
  → apiLogger (Winston, custom — not morgan)
  → bodyParser (json, cookie-parser, CSRF origin check, urlencoded, text)
  → sanitizeMongo (strips $-operator keys)
  → Auth middleware (JWT) → Role guard → Joi validator
  → Controller → Service → Mongoose → MongoDB
  → Response (sendSuccess wrapper)
```

## Middleware Chain

| Middleware | File | Purpose |
|------------|------|---------|
| Auth | `src/shared/middleware/auth.js` | JWT verification, user extraction, daily-active record (`useractivitydays`, not awaited) |
| Role Guards | `src/shared/middleware/auth.js` | `isStudent`, `isTeacher`, `isPrincipal`, `isParent`, `isNormalUser`, `isTeacherOrPrincipal` |
| Validation | `src/shared/middleware/validate.js` | Joi schema validation |
| Error Handler | `src/shared/middleware/errorHandler.js` | Global error handler + 404 handler |
| Logger | `src/shared/middleware/apiLogger.middleware.js` | Winston-based request logging |

All role guards also allow `SuperAdmin`.

## Module Pattern

Every feature module at `src/modules/<name>/` follows this structure:
```
src/modules/<name>/
├── controllers/    # Request handling, response formatting
├── services/       # Business logic
├── validators/     # Joi validation schemas
├── routes/         # Route definitions + middleware wiring
├── models/         # Mongoose schemas
├── tests/          # Jest test files
└── index.js        # Barrel export (routes)
```

## Shared Layer

| Path | Contents |
|------|----------|
| `src/shared/models/` | User, Profile, OTP, UserActivityDay models |
| `src/shared/utils/` | `sendSuccess()`, `AppError`, Winston logger, mail, Google Sheets, `cache.js` (Redis when `REDIS_URL` is set, else in-process LRU), `csv.js`, `academicYear.js`, `transaction.js`, WhatsApp, validation helpers, `ensureIndexes.js` (builds schema indexes at startup), `activityTracker.js` (daily-active rows) |
| `src/shared/middleware/` | Auth, logger, error handler, Joi validation, CSRF origin check, input sanitiser, daily quota |
| `src/shared/jobs/` | keep-alive cron (the badge and notification schedulers live in their modules' `jobs/` folders) |

## Key Design Decisions

- **ESM modules**: `"type": "module"` in package.json
- **Testing**: `jest.unstable_mockModule` for ESM-compatible mocking
- **PDF generation**: Puppeteer-core + `@sparticuz/chromium` (not standard puppeteer)
- **AI calls via HTTP**: `fetch` requests to the AI Service (FastAPI), mostly through `proxyAiService` / `fetchWithTimeout`
- **Indexes**: built explicitly with `createIndexes()` for every model after the database connects (Mongoose's automatic build does not run under the `secondaryPreferred` read preference)
- **Response format**: All success responses use `sendSuccess(res, message, data, statusCode)`
- **Error handling**: `AppError` class → global `errorHandler` → JSON error response

## Background Jobs

Started by side-effect imports at the top of `index.js`:
| Job | File | Schedule | Purpose |
|-----|------|----------|---------|
| Keep-alive | `src/shared/jobs/keepAlive.js` | Every 14 min (Render only) | Prevent Render cold start; pings `RENDER_EXTERNAL_URL` |
| Badge check | `src/modules/supporting/jobs/achievementScheduler.js` | Daily, `35 11 * * *` (server time) | Badge safety net |
| Daily notifications | `src/modules/notification/jobs/notificationScheduler.js` | Daily, 5 pm and 7 pm IST | 5 pm: gift reminders for invited friends, teacher class-report and certificate notices. 7 pm: comeback nudges for students who have gone quiet |
| Absence alerts | `src/modules/attendance/jobs/absenceAlertScheduler.js` | Every 5 min, 07:00 to 21:55 IST | Send due absence messages to parents in the app |
| Account erasure | `src/modules/user/jobs/accountPurgeScheduler.js` | Daily, 03:00 IST | Erase accounts deleted more than 30 days ago |
| Payment reconcile | `src/modules/board-sprint/jobs/purchaseReconcile.js` | Every 10 min | Settle open Board Sprint orders with the payment gateway |
| Demo school rebuild | `src/modules/demo/jobs/demoScheduler.js` | Daily, 02:00 IST | Wipe and rebuild the public demo school |

## Swagger API Docs

Available at `GET /api-docs` in development. Annotations are JSDoc comments on route files. Config at `config/swagger.config.js`.

---
title: "Backend Troubleshooting Guide"
description: "Fixes for common backend problems: server startup, API errors, database connectivity, AI integration, testing, and environment issues."
sidebar_position: 420
---

# Backend Troubleshooting Guide

Common issues and solutions when working with the AskAideAI backend.

## Server Startup Issues

### Server crashes on start
**Symptoms:** Process exits immediately with error
**Solutions:**
1. Check MongoDB is running: `mongosh --eval "db.version()"`
2. Verify `DATABASE_URL` in `.env` is correct
3. Check `PORT` is not in use
4. Look for syntax errors in startup logs

### MongoDB connection fails
**Symptoms:** `MongooseServerSelectionError`, connection timeout
**Solutions:**
1. Verify `DATABASE_URL` format: `mongodb://host:port/dbname`
2. Check network access (IP whitelist for Atlas)
3. Ensure MongoDB service is running
4. For Atlas: check user credentials and cluster status

## API Issues

### All routes return 404
**Symptoms:** Every request returns `{"success":false,"message":"Route not found"}`
**Solutions:**
1. Check `routes/v1/index.js` for missing route mounts
2. Verify the route file exports a valid router
3. Ensure route paths match what the frontend calls

### Rate limiting blocks requests
**Symptoms:** 429 Too Many Requests
**Solutions:**
1. Global rate limit is 500 req/5min (configurable in `index.js`); login is stricter at 10 req/15min
2. Check if you're hitting the limit during testing
3. Loopback requests (`localhost`) skip the global rate limiter only when `NODE_ENV=development` (and never the login limiter). In any other environment, including when `NODE_ENV` is unset, the limiter applies. Swagger UI and `/ping` are always skipped
4. Per-route limits are separate: feedback is 10 an hour per signed-in user and 5 an hour per IP for guests, confirmation emails 3 an hour per IP, demo sign-in 20 an hour per IP

### JWT authentication fails
**Symptoms:** 401 Unauthorized on protected routes
**Solutions:**
1. Check token expiration — access tokens are short-lived by design; refresh to get a new one
2. Ensure the token is being sent: the `Authorization: Bearer <token>` header, or the httpOnly `aa_at` cookie set at sign-in (the header wins when both are present)
3. `JWT_SECRET` is backend-only — the frontend never holds it. If you run more than one backend instance, they must share the same `JWT_SECRET`, and it must not change between restarts or every issued token stops verifying

### 403 `CSRF_ORIGIN` on a POST, PUT, PATCH or DELETE
**Symptoms:** a state-changing request fails with "This request came from a page we do not trust"
**Solutions:**
1. The request carried an auth cookie (`aa_at` or `aa_rt`) but no `Authorization` header, and its `Origin` (or `Referer`) is not on the allowlist. Add the app's origin to `CORS_ORIGINS` (comma-separated) or set `FRONTEND_URL`; outside production the Vite dev origins are allowed automatically
2. A client that sends `Authorization: Bearer <token>` is never checked this way

### Browser cannot read the file name of a CSV download
**Symptoms:** the fee ledger or UDISE+ student list saves as a generic name
**Solutions:**
1. The server sends `Content-Disposition`, and CORS exposes it (`exposedHeaders`). Check that the request's origin is on the CORS allowlist, otherwise the browser hides the header

### Token refresh returns 401 `REFRESH_TOKEN_REVOKED`
**Symptoms:** `/authenticate/refresh` fails although the refresh token has not expired
**Solutions:**
1. Each refresh token works once. A second refresh with the same token (for example from two browser tabs at the same moment) is rejected by design
2. Make sure the client sends only one refresh at a time and stores the new refresh token from every successful response

## Database Issues

### Mongoose validation errors
**Symptoms:** 400 with validation error messages
**Solutions:**
1. Check required fields in the request body
2. Verify field types match the schema
3. Look for enum constraints on string fields

### Startup log says some indexes could not be built
**Symptoms:** `Some MongoDB indexes could not be built` in the log, and a unique rule not enforced
**Solutions:**
1. A new unique index cannot build while duplicate rows exist. The one-answer-per-question-per-session index on `useranswers` needs the duplicates removed first: run `node src/modules/progress/scripts/dedupeUserAnswers.js` (a dry run that only prints what it would delete), then again with `--apply`
2. Partial indexes must use `$type`, never `$ne` (MongoDB rejects `$ne` in a partial filter)

### Fee reconcile or refund fails with a transaction error
**Symptoms:** `Transaction numbers are only allowed on a replica set member` or similar
**Solutions:**
1. Reconcile and refund run in a MongoDB transaction, which needs a replica set (Atlas is one). A standalone local `mongod` must be started as a single-node replica set
2. The helper forces the read preference to `primary` itself; do not wrap these calls in your own `secondaryPreferred` read

### Duplicate key errors
**Symptoms:** 409 with E11000 error
**Solutions:**
1. Check unique index constraints on the collection
2. User email must be unique
3. Clear duplicate data from the database

### Slow queries
**Solutions:**
1. Check if indexes exist: the server builds them at startup, so look for `Some MongoDB indexes could not be built` in the startup log, or run `db.collection.getIndexes()`
2. Use `.explain()` to analyze query performance
3. Add `.lean()` for read-only queries
4. Avoid N+1 queries by using `.populate()` or aggregation

## AI Integration Issues

### AI Service returns connection refused
**Symptoms:** Backend cannot reach AI Service endpoints
**Solutions:**
1. Verify AI Service is running on port 8000
2. Check `AI_ENDPOINT` in `.env` (should be `http://localhost:8000`)
3. Verify network connectivity between services

### Question generation timeouts
**Symptoms:** Question generation requests hang or time out (the AI call is cut off after about 4 minutes)
**Solutions:**
1. Check AI Service logs for LLM errors
2. Verify `AI_ENDPOINT` is set to the AI service base URL (no `/v1` suffix) and `AI_SERVICE_API_KEY` matches
3. Check if LLM provider API key is valid
4. Reduce `QUESTION_BATCH_SIZE` (questions per run, default 30)

### A practice selection says "We couldn't make questions for this selection right now"
**Symptoms:** `status: "failed"` with that message and no new questions
**Solutions:**
1. The selection (chapter, type, difficulty) failed 3 times in a row, so the server stopped retrying for 6 hours. A successful run resets the counter; ask the student to try another chapter or difficulty
2. `GET /questions/coverage` shows `generating`, the number of jobs running now. A job stuck in `processing` is restarted by the next poll about 90 seconds after its last heartbeat, and can be claimed again after 30 minutes
3. In bulk generation, a chapter reported `skipped: 'backed-off'` failed 3 times in the last 6 hours

### 429 `AI_DAILY_LIMIT`
**Symptoms:** AI insights or teacher AI generation answer 429 with a "today's limit" message
**Solutions:**
1. Each user has a daily number of fresh AI insights (`AI_INSIGHTS_DAILY_LIMIT` 20, teachers `AI_TEACHER_INSIGHTS_DAILY_LIMIT` 30) and teachers a daily number of AI generations (`AI_AGENT_DAILY_LIMIT` 40, SuperAdmin exempt). All reset at midnight IST; raise the env value to change a limit
2. Insights past the limit return the last insight again when there is one. The `X-Insight-Cache` header shows `hit`, `miss` or `stale`
3. Without `REDIS_URL` the counters and cache live in each server process, so a restart resets them

### Document upload fails
**Symptoms:** PDF upload returns errors
**Solutions:**
1. Check the file is no larger than 50 MB
2. Verify PDF is not password-protected or corrupted
3. Check AI Service upload endpoint is reachable
4. Look for FormData parsing errors in multer

## School Operations Issues

### 403 `NOT_SECTION_TEACHER` when marking attendance or entering marks
**Solutions:**
1. The section has a class teacher, and the caller is not that teacher or the principal. Day attendance is theirs alone; period attendance also admits teachers in the published timetable for the section and the day's substitute; marks also admit the subject's timetabled teacher. The message names who can
2. To open a section again, a principal clears its class teacher (`PUT /sections/:id` with `classTeacherId: null`) while no timetable lists teachers for it

### 400 `WRONG_CLASS` when generating bills
**Solutions:**
1. A fee structure bills only students of its own class. The message names the student and both classes; a student with no section cannot be billed on a class structure until they are on a class list

### Year-end promotion refuses to run
**Solutions:**
1. `409 ALREADY_PROMOTED`: undo the earlier run first (allowed for 30 days)
2. `409 PLAN_CHANGED`: the class lists changed since the preview; reload and check again (nothing was written)
3. A preview blocker `MISSING_CLASS` means the next class is not set up for the school

### Demo school sign-in says it is being prepared
**Symptoms:** `503 DEMO_NOT_READY`
**Solutions:**
1. The demo is rebuilt nightly at 02:00 IST and on demand. `GET /demo/status` (SuperAdmin) shows `rebuilding`, `incomplete` (half-built) and `lastFailure` with its next retry. A failed rebuild is retried 3 and 10 minutes later; a half-built demo is rebuilt by the next sign-in or the next start-up. `lastFailure` is kept in memory per server instance

## Testing Issues

### Jest fails with ESM import errors
**Solutions:**
1. Use `NODE_OPTIONS=--experimental-vm-modules` flag
2. Mock ESM modules with `jest.unstable_mockModule`
3. Import modules dynamically after mocking
4. See existing tests in `src/modules/*/tests/` for examples

### Mocking Mongoose models
**Solutions:**
1. Mock the model file path directly
2. Use `jest.unstable_mockModule` before the dynamic import
3. Return a mock object with the methods your service calls

## Environment Issues

### Environment variables not loading
**Solutions:**
1. `.env` file must be in project root
2. `dotenv` is loaded in `config/server.config.js`
3. Restart the server after changing `.env`
4. Check for typos in variable names

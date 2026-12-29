---
title: "Backend — Low-Level Design"
description: "Low-level design of the backend: scope, code structure, request pipeline, module and data design, and cross-cutting auth and error handling."
sidebar_position: 310
---

# Backend — Low-Level Design

> **Verified against:** `Backend` @ `bf8e7df` (main), 2026-09-26; updated for changes through `9934c80`, 2026-10-10, and for Board Sprint, account deletion and the new background jobs through `68918d9`, 2026-12-28. See also: [System HLD](../reference/hld.md), [Architecture](./architecture.md), [Database Schema](./reference/database-schema.md).

All paths in this document are relative to the Backend repository root. Numbers (timeouts, limits, defaults) are taken from the code at the commit above.

## 1. Scope and responsibilities

The Backend is the only server the browser talks to. The Frontend never calls the AI Service directly.

| Responsibility | What the Backend does | Main location |
|---|---|---|
| Identity | Email/password and Google ID-token login, JWT access tokens and single-use refresh tokens, OTP email verification, password reset, verified email change, daily-active tracking | `src/modules/auth/`, `src/modules/user/`, `src/shared/utils/activityTracker.js` |
| Authorization | Role guards (`SuperAdmin`, `Principal`, `Teacher`, `Parent`, `Student`, `NormalUser`) and per-resource ownership checks | `src/shared/middleware/auth.js`, `src/shared/utils/access.js` |
| System of record | MongoDB (Mongoose) for curriculum, question bank, practice sessions, answers, mastery, quizzes, schools, school operations (fees, attendance, timetable, notices, gradebook), purchases, relationships, feedback, campaigns | `src/modules/*/models/`, `src/shared/models/` |
| AI orchestration | Calls `AI_ENDPOINT` + `/v1/...` with `x-api-key` for PDF ingestion, question generation, learning insights, the teacher AI assistant and SuperAdmin live LLM switching | `content.service.js`, `questions.service.js`, `topicProgress.controller.js`, `ai-assistant.service.js`, `llmSystem.service.js` |
| Question supply | Keeps a per-chapter question bank topped up (on-demand generation, prefetch, yield-based "content complete" detection) | `src/modules/questions/services/questions.service.js` |
| Learning analytics | Topic mastery scoring, streaks, badges, dashboards for students, teachers, parents, principals and SuperAdmin | `src/modules/progress/`, `teacher/`, `parent/`, `principal/`, `supporting/` |
| Growth and notifications | Invite codes and two-sided rewards, challenge-a-friend links, teacher class join links, in-app notification bell | `src/modules/referral/`, `challenge/`, `teacher/`, `notification/` |
| Document rendering | Headless Chromium (`puppeteer-core` + `@sparticuz/chromium`) for question-paper PDFs, session share-card PNGs, AI-assistant PDF export (at most 2 renders at a time per instance) | `questionPaper.service.js`, `shareCard.service.js`, `ai-assistant.service.js` |
| Email | Transactional (OTP, reset, password change, email change), activity emails (challenge plays, referral rewards) and broadcast campaigns over the Brevo HTTPS API when `BREVO_API_KEY` is set, otherwise SendGrid | `src/shared/utils/mailSender.js`, `src/modules/campaign/` |
| Background work | In-process cron jobs, fire-and-forget generation tasks, per-user progress updates, campaign sends | `index.js`, `src/shared/jobs/`, `src/modules/*/jobs/` |

Out of scope for the Backend: embeddings, vector search, LLM calls and conversation storage for the AI assistant (AI Service); UI and client-side orchestration (Frontend). Uploaded chapter PDFs are **not stored** by the Backend: they are held in memory and forwarded to the AI Service.

## 2. Tech stack and runtime

| Concern | Package (declared range in `package.json`) | Notes |
|---|---|---|
| Language / modules | Node.js, ESM (`"type": "module"`) | No `engines` field. Code uses global `fetch`, `FormData`, `Blob`, `AbortSignal.timeout`, `Readable.fromWeb`, so Node 18+ is required in practice |
| HTTP framework | `express` ^4.21.2 | Default body-size limits (no `limit` passed to `express.json()`) |
| Database | `mongoose` ^8.13.2 | MongoDB only. `prisma` ^6.4.1 is a devDependency but unused (no schema) |
| Auth | `jsonwebtoken` ^9.0.2, `bcrypt` ^5.1.1, `google-auth-library` ^10.9.0 | bcrypt cost factor 10 |
| Validation | `joi` ^18.0.2 | Via `validate(schema)` middleware |
| Security middleware | `helmet` ^8.1.0, `cors` ^2.8.5, `express-rate-limit` ^7.5.1 | Rate-limit store is the default in-memory store |
| Uploads | `multer` ^2.0.2 | `memoryStorage`, PDF only, 50 MB |
| Compression | `compression` ^1.8.1 | Level 6, threshold 10 KB |
| Phone push | `web-push` ^3.6.7 | VAPID |
| Cache | `ioredis` ^5.11.1 | Optional, when `REDIS_URL` is set |
| Scheduling | `node-cron` ^4.2.0 | In-process |
| Logging | `winston` ^3.19.0, `winston-daily-rotate-file` ^5.0.0, `winston-loki` ^6.1.4 | Loki transport optional |
| Email | `@sendgrid/mail` ^8.1.6 | HTTPS API (no SMTP) |
| Google APIs | `googleapis` ^150.0.1 | Sheets append for the feedback mirror |
| PDF / images | `puppeteer-core` ^24.41.0, `@sparticuz/chromium` ^133.0.0 | No bundled browser; `postinstall` only echoes a note |
| API docs | `swagger-jsdoc` ^6.2.8, `swagger-ui-express` ^5.0.1 | Served at `/api-docs` in development only |
| Misc | `node-fetch` ^3.3.2 (keep-alive job only), `express-list-endpoints` ^7.1.1, `dotenv` ^16.5.0 | `otp-generator` and `jsdom` are declared but not imported |
| Tooling | `jest` ^30.2.0, `eslint` ^9.39.2 (flat config), `nodemon` ^3.0.3 | |

**Process model**

- One Node process, one event loop: `npm start` runs `node index.js`, `npm run dev` runs `nodemon index.js`. There is no `cluster`, `worker_threads` or PM2 configuration in the repo.
- Headless Chromium is launched as a child process for each PDF/PNG render and closed afterwards (no browser pool).
- Background work (cron, question generation, campaign sends, post-session progress updates) runs in the same process as request handling.
- `app.set('trust proxy', 1)` (`index.js`) so `req.ip` is the client IP behind one reverse proxy.
- Startup (`index.js`): exit if `JWT_SECRET` or `DATABASE_URL` is missing, `app.listen(PORT)`, then inside the listen callback `DBConnection()` (`config/db.config.js`: `maxPoolSize: 50`, `minPoolSize: 10`, `readPreference: 'secondaryPreferred'`, exits on failure), then `ensureIndexes()` in the background (`src/shared/utils/ensureIndexes.js`: `createIndexes()` for every registered model, because Mongoose's automatic index build does not run under `secondaryPreferred`; never drops indexes, logs per-model failures), then pre-warm the study-configuration cache and a fire-and-forget `GET ${AI_ENDPOINT}/ping` (30 s timeout) to wake the AI Service.
- Shutdown (`index.js`): on `SIGTERM`/`SIGINT`, flush buffered API logs (`flushApiLogs`), `server.close()`, and force `process.exit(0)` after 10 s.
- Deployment hints in code comments: Render (proxy IP handling, SIGTERM on deploy, free-tier sleep, blocked SMTP ports) and Grafana Cloud Loki for logs. No Procfile, Dockerfile or `render.yaml` exists in the repo.

## 3. Code structure

```text
Backend/
├── index.js                    # app bootstrap: global middleware, /ping /health /api-docs, startup, shutdown
├── config/
│   ├── server.config.js        # PORT, ATLAS_DB_URL (from DATABASE_URL), NODE_ENV
│   ├── db.config.js            # mongoose.connect (pool 10-50, secondaryPreferred)
│   └── swagger.config.js       # OpenAPI 3.0 spec built from JSDoc in route files
├── routes/
│   ├── index.js                # /api  -> /v1
│   └── v1/index.js             # mounts all module routers (53 mounts)
├── src/
│   ├── modules/<name>/         # feature modules
│   │   ├── routes/             # express.Router + middleware chain + Swagger JSDoc
│   │   ├── controllers/        # thin HTTP handlers (asyncHandler)
│   │   ├── services/           # business logic, singleton class instances
│   │   ├── models/             # Mongoose schemas owned by the module
│   │   ├── validators/         # Joi schemas (not every module)
│   │   ├── tests/              # Jest service, controller and route tests (not every module)
│   │   ├── jobs/               # node-cron jobs (supporting, notification, attendance, demo, user, board-sprint)
│   │   └── index.js            # barrel re-exporting routers/services
│   └── shared/
│       ├── middleware/         # auth, errorHandler, validate, apiLogger, csrfOrigin, sanitizeMongo, rateLimitSkip, dailyQuota
│       ├── models/             # User, Profile, OTP, UserActivityDay
│       ├── utils/              # logger, mailSender, requestContext, apiLogBuffer, access, cache, ensureIndexes, activityTracker, ...
│       ├── jobs/               # keepAlive.js
│       └── templates/email/    # OTP, email confirmation, quick-account welcome, password reset, password update, email change, notification, campaign
├── edu-platform-tester/        # standalone TypeScript/Playwright test agent, own package.json, not loaded by the server
└── eslint.config.js
```

| Folder | Responsibility |
|---|---|
| `index.js` | Global middleware order, health endpoints, Swagger UI, 404 and error handlers, index build and startup warm-ups, graceful shutdown. Side-effect imports start the cron jobs (11) |
| `config/` | Env loading (`dotenv`), Mongo connection, Swagger spec |
| `routes/v1/index.js` | Single place where every module router is mounted under `/api/v1` |
| `src/modules/*` | Feature modules (see section 5) |
| `src/shared/middleware/` | `auth`, `optionalAuth`, role guards, `validate`, `apiLogger`, `AppError`, `asyncHandler`, `errorHandler`, `notFoundHandler` |
| `src/shared/utils/` | `logger.js` (Winston), `mailSender.js` (Brevo or SendGrid), `requestContext.js` (AsyncLocalStorage, `correlationHeaders`, `fetchWithTimeout`, `proxyAiService`), `apiLogBuffer.js`, `access.js` (`canAccessUser`), `responseHandler.js` (`sendSuccess`, `sendError`), `unsubscribeToken.js`, `googleSheets.js`, `cache.js` (Redis, see 6.5), `transaction.js`, `browserRenderLimit.js`, `ensureIndexes.js` (startup index build), `activityTracker.js` (daily-active rows) |
| `src/shared/models/` | Cross-cutting `User`, `Profile`, `OTP`, `UserActivityDay` |

**Module pattern** (`routes → controllers → services → models`):

1. The route file declares the chain, for example `router.post('/create-with-pdf', auth, isTeacher, upload.single('pdf'), chapterController.createChapterWithPdf)` (`src/modules/content/routes/chapter.routes.js`).
2. The controller is wrapped in `asyncHandler` so rejected promises reach `errorHandler`, extracts params, calls one service method and responds with `sendSuccess(res, message, data, statusCode, pagination)`.
3. The service is a class exported as a singleton. It throws a module-specific error class (for example `QuestionsError`) carrying `statusCode` and `code`, which `errorHandler` turns into JSON.
4. Models are plain Mongoose schemas. Services import models across module boundaries directly (there is no repository layer).

Deviations worth knowing: `quiz.controller.js` uses manual `try/catch` instead of `asyncHandler`; `topicProgress.controller.js` contains business logic (`calculateChapterProgress`, `getSubjectProgressData`) that the teacher, parent and principal dashboard services import; a few places use dynamic `import()` to avoid circular imports (`topicProgress.controller.js` → `progress.service.js`, `questionPaper.service.js` → its models).

## 4. Request pipeline

Global middleware is registered in `index.js` in this order; route-level middleware is declared per route file.

```mermaid
flowchart TD
    REQ["Incoming request"] --> TP["trust proxy = 1 (app setting)"]
    TP --> HEL["helmet() security headers"]
    HEL --> RL{"Global rate limiter 500 req per 5 min per IP"}
    RL -- "over limit" --> R429["429 response"]
    RL -- "ok or skipped" --> CORS["cors: explicit origin allowlist, credentials true"]
    CORS --> CMP["compression level 6, threshold 10 KB"]
    CMP --> LOG["apiLogger: correlation ID, AsyncLocalStorage context, request and response logging"]
    LOG --> BODY["express.json, cookie-parser, csrfOrigin, express.urlencoded, express.text, sanitizeMongo"]
    BODY --> ROOT{"Root route?"}
    ROOT -- "/ping, /, /health" --> HEALTH["Health handlers"]
    ROOT -- "/api-docs" --> SW["Swagger UI"]
    ROOT -- "/api/v1/..." --> MOD["Module router"]
    MOD --> RRL["Route limiter (some routes)"]
    RRL --> AUTH["auth or optionalAuth (JWT)"]
    AUTH --> ROLE["Role guard (isTeacher, isSuperAdmin, ...)"]
    ROLE --> VAL["validate(Joi) or multer (some routes)"]
    VAL --> CTRL["Controller via asyncHandler"]
    CTRL --> SVC["Service"]
    SVC --> DB[("MongoDB via Mongoose")]
    SVC --> AIS["AI Service (some flows)"]
    ROOT -- "no match" --> NF["notFoundHandler"]
    NF --> EH["errorHandler JSON envelope"]
    CTRL -- "thrown error" --> EH
```

| # | Stage | File | Behaviour |
|---|---|---|---|
| 1 | Proxy trust | `index.js` | `trust proxy` = 1 so rate limiting keys on the real client IP |
| 2 | Security headers | `index.js` | `helmet()` with defaults |
| 3 | Global rate limit | `index.js` | 5-minute window, 500 requests per IP, `draft-8` `RateLimit` header, no legacy headers. Skipped for paths starting with `/api-docs` and for `/ping`; loopback IPs are skipped only when `NODE_ENV=development` (`rateLimitSkip.js`) |
| 4 | CORS | `index.js`, `src/shared/utils/corsAllowlist.js` | Explicit allowlist: `CORS_ORIGINS` (comma-separated) plus `FRONTEND_URL`, plus the Vite dev origins outside production. A request with no `Origin` header (curl, server to server) is allowed as before. `credentials: true`; `Content-Disposition` is exposed so CSV downloads keep their file name |
| 5 | Compression | `index.js` | Responses above 10 KB, level 6 |
| 6 | API logger | `src/shared/middleware/apiLogger.middleware.js` | Reuses `x-correlation-id` or generates `req_<timestamp>_<hex>`, echoes it as a response header, seeds AsyncLocalStorage, logs start and finish, queues `ApiLog` documents (see 10.4). Excluded paths: `/api/v1/logs`, `/ping`, `/api-docs`, `/health`, `/robots.txt`, `/favicon.ico`, `/sitemap.xml`, `/.well-known` |
| 7 | Body parsing, cookies, CSRF check, input sanitising | `index.js` | JSON; `cookie-parser`; `csrfOrigin` (a state-changing request signed in by cookie only must come from an allowed `Origin` or `Referer`, else `403 CSRF_ORIGIN`); URL-encoded (`extended: true`); text; then `sanitizeMongo`, which deletes every key starting with `$` from body, query and params and logs the removed paths (never the values). Dotted keys are kept |
| 8 | Root routes | `index.js` | `GET /ping` liveness, `GET /` platform probe, `GET /health` (Mongo `readyState`, 503 when not connected), `/api-docs` Swagger UI (development only) |
| 9 | Module router | `routes/v1/index.js` | See section 7 |
| 10 | Route limiter | module route files | Auth, profile email change, feedback, inline-feedback, admin LLM, demo sign-in, Board Sprint, question-paper, public challenge and class-join routes only (see 10.5) |
| 11 | Authentication | `src/shared/middleware/auth.js` | `auth` rejects with 401, and on success records the user's daily activity (not awaited, see 10.2); `optionalAuth` attaches `req.user` when a valid token exists and never rejects |
| 12 | Role guard | `src/shared/middleware/auth.js` | Checks `req.user.accountType`; every guard except `isSuperAdmin` also admits `SuperAdmin`. Some routers apply `router.use(auth, guard)` for all routes; a few routes use inline SuperAdmin checks |
| 13 | Validation | `src/shared/middleware/validate.js` | Joi on `body`, `params`, `query` with `abortEarly: false`, `allowUnknown: true`, `stripUnknown: true` (unknown body keys never reach handlers). About 150 of about 365 route definitions use it; the rest validate inside controllers or services |
| 14 | Controller / service | module folders | `asyncHandler` forwards rejections to `errorHandler` |
| 15 | 404 and errors | `src/shared/middleware/errorHandler.js` | `notFoundHandler` raises `AppError(404, 'NOT_FOUND')`; `errorHandler` logs and responds (see 10.3) |

## 5. Module design

Twenty-eight modules live under `src/modules/`. Base paths are relative to `/api/v1`.

### 5.1 auth

| Aspect | Detail |
|---|---|
| Responsibility | Signup (students and teachers only), login, Google login, token refresh and logout, OTP send/verify, email confirmation link, change password, reset password |
| Base path | `/authenticate` |
| Key functions | `auth.service.js`: `signup`, `login`, `loginWithGoogle`, `generateAccessToken`, `generateRefreshToken`, `storeRefreshToken`, `rotateTokens`, `revokeRefreshToken`, `revokeAllUserTokens`, `changePassword`, `generateResetToken`, `resetPassword`, `sendOTP`, `verifyOTP`, `quickSignup`, `verifyEmailLink`, `resendVerification`, `_acquisition` (first-touch attribution), `_attributeReferral` |
| Models owned | `RefreshToken` (the `OTP` model lives in `src/shared/models/`) |
| Collaborators | `User`, `Profile` (shared), `referral.service.js` (`attributeSignup` for email signups and new Google accounts; failures are logged and never fail the signup), `mailSender`, email templates |
| Notes | Joi validators in `validators/auth.validator.js`; route limiters on login, Google, signup, OTP, email confirmation and reset (10.5). `rotateTokens` claims the refresh token with one atomic `findOneAndUpdate` on `revoked: false`, so a refresh token cannot be rotated twice at the same moment; a retry shortly after a rotation is still accepted, so a lost response does not sign the user out. Google login creates a `Teacher` when `accountType: 'Teacher'` is sent, otherwise a `Student` |

### 5.2 user

| Aspect | Detail |
|---|---|
| Responsibility | Own profile (details, update, name, verified email change, display picture, delete account), public profile, school-managed student accounts |
| Base paths | `/profile`, `/student` |
| Key functions | `user.service.js`: `updateProfile`, `updateName`, `requestEmailChange`, `confirmEmailChange`, `deleteAccount`, `getUserDetails`, `updateDisplayPicture`, `createStudent`, `createStudentsBulk`, `getPublicProfile`, `getAllStudents`, `updateStudent`, `deleteStudent` |
| Models owned | `EmailChangeRequest` (one pending change per user, TTL at `expiresAt`) |
| Collaborators | `User`, `Profile`, `TeacherStudent`, `mailSender`, `emailChange.js` template |
| Notes | Email change: a 6-digit code from `crypto.randomInt` is emailed to the new address and stored only as a SHA-256 hash; 10-minute expiry, 5 wrong tries, re-send once a minute, and 10 requests per 15 minutes per IP on both routes. The new address is compared case-insensitively and re-checked for uniqueness at confirm time, then the old address is told. Display picture accepts a URL/object from the client; the Cloudinary upload call is commented out in `profile.controller.js` |

### 5.3 content

| Aspect | Detail |
|---|---|
| Responsibility | Class, subject, chapter, topic hierarchy; chapter PDF ingestion via the AI Service; chapter deletion; RAG status check; study hierarchy for the practice picker |
| Base paths | `/classes`, `/subjects`, `/chapters`, `/topic`, `/study` |
| Key functions | `content.service.js`: `getAllStudyData` (aggregation, in-memory cached), `getStudyConfiguration`, `getChaptersByClassAndSubject` (computes `isStartable`), `createChapter`, `createChapterWithPdf`, `_processChapterWithAI`, `_processTopicsFromAI`, `deleteChapters`, `checkRagStatus`, `createTopic`, `createTopicMapping` |
| Models owned | `Class`, `Subject`, `Chapter`, `Topic`, `ChapterTopics` |
| Collaborators | AI Service (`/v1/upload-document`, `/v1/delete-document`, `/v1/search-document`), `questions.service.js` (`prewarmChapter`) |
| Notes | A chapter is **startable** when it has at least one `ChapterTopics` row and `ragIndexed === true` |

### 5.4 questions

| Aspect | Detail |
|---|---|
| Responsibility | Question bank CRUD and reads, session batches with background AI generation, public "try now" batch, SEO chapter preview by slugs, admin-triggered generation, per-chapter counts |
| Base path | `/questions` |
| Key functions | `questions.service.js`: `getQuestionsBatch`, `_handleNoQuestions`, `_maybePrefetch`, `prewarmChapter`, `generateForChapter`, `_claimGenerationJob`, `_startBackgroundGeneration`, `_generateQuestionsBackground`, `_persistBatch`, `_dedupeNewQuestions`, `_callAIService`, `getPublicQuestionsBatch`, `getPublicChapterPreview`, `countByChapters` |
| Models owned | `Question`, `QuestionGenerationJob` |
| Collaborators | Content models, `UserAnswer` (answered-question exclusion), AI Service `/v1/generate-questions` |
| Notes | See flow 8.3 for the job state machine and tuning variables. The practice and free-trial batches shuffle question order and each question's options (Fisher-Yates). `getPublicChapterPreview` matches DB chapter names to the SEO slug after dropping a Social Studies strand prefix (`Geography:`, `History:`, `Economics:`, `Political Science:`, `Civics:`) and a leading number, and pools questions from every chapter that matches (duplicate uploads) |

### 5.5 progress

| Aspect | Detail |
|---|---|
| Responsibility | Practice sessions, answer batches, topic mastery, dashboard aggregate, streaks and freezes, daily challenge, session reactions and NPS, badges, share cards, AI learning insights proxy |
| Base paths | `/sessions`, `/user-answers`, `/topic-progress`, `/progress`, `/streaks`, `/daily-challenge`, `/session-feedback`, `/badges` |
| Key functions | `progress.service.js`: `createSession`, `endSession`, `submitAnswerBatch`, `_syncSessionTotals`, `_queueProgressUpdate`, `applyAnswersToProgress`, `calculateAndUpdateProgress`, `updateTopicProgress`, `calculateMasteryScore`, `getProgress`, `getLastIncompleteSession`, `getMasterySummary`. `topicProgress.controller.js`: `calculateChapterProgress`, `getSubjectProgressData`, AI insight handlers. `streak.service.js`: `recordPractice`, `useStreakFreeze`, `addBonusFreezes`, `getStreakData`. `badge.service.js`: 21 badge definitions, `checkAndAwardBadges`, `getUserBadges`. `dailyChallenge.service.js`, `sessionFeedback.service.js`, `shareCard.service.js` (Chromium PNG) |
| Models owned | `Session`, `UserAnswer`, `StudentTopicProgress`, `Streak`, `DailyChallenge`, `SessionFeedback` |
| Collaborators | `Question`, `ChapterTopics`, `Chapter`, `User`, `Profile` (badges stored in `Profile.achievements`), `Achievement`, `Referral`, `Challenge`, `ChallengeAttempt` (social badges), `referral.service.js` (`checkActivation` after each answer batch), `notification.service.js` (new badges), AI Service `/v1/ai-insights/*` |
| Notes | Topic-progress routes take the user from the JWT (`req.user.id`), not from a URL parameter. Routes keyed by `/:userId` (streak and `use-freeze`, daily challenge with `complete` and `history`, `/progress/user`, `/user-answers/user`, badges, NPS check) pass `isSelfOrSuperAdmin('userId')`; session reads, ending a session and share cards use `canAccessUser` (owner or SuperAdmin). Mastery summary and daily challenge read the topic's `title`. Night Owl and Early Bird read the session hour in `Asia/Kolkata`. Streak freezes: one weekly freeze (`total`/`used`, reset on Monday) plus earned `bonus` freezes that never reset and are spent after the weekly one |

### 5.6 question-paper

| Aspect | Detail |
|---|---|
| Responsibility | Teacher exam-paper generation (exact counts per type by `typeCounts`, or a difficulty mix), the teacher's edited paper (`PUT /:paperId`, `items` + printed `header`), history, preview, PDF render, delete; public lead-magnet generator with network rate limits; ready counts per question type; one-question Swap |
| Base path | `/question-paper` |
| Key functions | `questionPaper.service.js`: `generatePaper` (marks follow the question type), `generatePublicPaper` (max 30 questions, `typeCounts` trimmed fill-ins first, stores a `Lead`, returns `questions` + `notes`; the browser builds the PDF), `countByType` (`/public/availability`; written types count `live` rows only), `findReplacement` (Swap), `updatePaper` (server recomputes `totalMarks` and `questionIds` from `items`), `renderPDF` (Chromium), `getPaperPreview`, `getPaperHistory`, `deletePaper` |
| Models owned | `QuestionPaper`, `PaperQuestion` (the `paperquestions` collection), `Lead` |
| Collaborators | `Question` (the practice bank; `mcq`/`fillblanks` only), content models |
| Notes | Written types (`assertion`, `short2`, `short3`, `long5`, `case`) come only from `paperquestions` and only when `status: 'live'`; they are never topped up from another type and never reach students or practice/quizzes/SEO. Does not call the AI Service (the written questions are produced offline by ai-service `scripts/generate_paper_questions.py`) |

### 5.7 teacher

| Aspect | Detail |
|---|---|
| Responsibility | Teacher accounts (created by principals or self-signup), teacher-student-subject assignments, teacher analytics dashboards, class join links with milestones |
| Base paths | `/teacher`, `/teacher-students`, `/teacher-classes`, `/teacher-dashboard` |
| Key functions | `teacher.service.js`: `createTeacher`, `getAllTeachers`, `updateTeacher`, `deleteTeacher`, `createTeacherStudentBulk` (also `$addToSet`s the class onto each student's `User.class`), `getTeacherStudents`. `teacherDashboard.service.js`: `getMyAssignments`, `getSubjectDashboard`, `getStudentsList`, `getChapterAnalytics`, `getStudentProgress`, `getWeakTopics`, `getActivityFeed`. `teacherClass.service.js`: `create`, `getPublic`, `join`, `listMine`, `setActive`, `getReport`, `getCertificate`, `_ensureSchool`, `_ensureSection` |
| Models owned | `TeacherStudent` (`joinedVia` set for class-link joins), `TeacherClass` |
| Collaborators | `User`, `School`, `Section`, content models, `UserAnswer`, `StudentTopicProgress`, `Session`, `getSubjectProgressData`, `notification.service.js` |
| Notes | `/teacher-dashboard/:teacherId/...` passes `isSelfOrSuperAdmin('teacherId')`: a teacher opens only their own dashboard. `/teacher` routes pass `principalSchoolScope`, so a principal creates, lists, updates and deletes only their own school's teachers (another school's teacher is a 404). Class links (flow 8.10): joining creates an ordinary `TeacherStudent` row, so the dashboards need no changes. A teacher without a school gets a private `School` with `kind: 'independent'` on the first link. The class report unlocks at 10 students who practised after joining (`CLASS_REPORT_AT`), the certificate at 25 across all links (`CERTIFICATE_AT`) |

### 5.8 quiz

| Aspect | Detail |
|---|---|
| Responsibility | Teacher-authored quizzes (draft, publish, close, clone, soft delete), question management, analytics; student availability, attempts, server-side grading, history |
| Base path | `/quiz` |
| Key functions | `quiz.service.js`: `createQuiz` (requires a matching `TeacherStudent` row), `updateQuiz`, `deleteQuiz`, `publishQuiz`, `closeQuiz`, `cloneQuiz`, `addQuestionsToQuiz`, `removeQuestionFromQuiz`, `reorderQuestions`, `getQuizById`, `getStudentAvailableQuizzes`, `startQuizAttempt`, `submitAnswer`, `submitQuiz`, `getAttemptResult`, `getAttempt`, `getInProgressAttempt`, `shouldShowAnswers`, `getStudentQuizHistory`, `getQuizAnalytics`, `getQuestionAnalysis`, `searchQuestionsForQuiz` |
| Models owned | `Quiz`, `QuizQuestion`, `QuizAttempt`, `QuizAnswer` |
| Collaborators | `TeacherStudent`, `Question`, content models |
| Notes | Routes use `auth` only; ownership (`createdBy`) and attempt ownership are enforced in the controller or service. `GET /quiz/:quizId` (the full quiz, custom answers included) needs the quiz's teacher or a SuperAdmin. `startQuizAttempt` needs a `TeacherStudent` row for the quiz's teacher, class and subject (the same rule as the student's quiz list), returns the attempt in progress if there is one, and shuffles with the attempt id as seed so the order is stable. The student aggregations cast ids to `ObjectId` |

### 5.9 school

- **Responsibility:** school and section CRUD. **Base paths:** `/school`, `/sections`. **Models owned:** `School` (unique `schoolCode`; `kind` is `school` or `independent`, the latter created for a self-signed-up teacher with `ownerTeacherId`), `Section`. **Collaborators:** `Class`.
- **Key functions** (`school.service.js`): `createSchool`, `updateSchool`, `getAllSchools`, `getSchoolById`, `createSection`, `bulkCreateSections`, `getSectionsBySchool`, `getSectionsBySchoolAndClass`, `updateSection`, `deleteSection`.
- **Principal scope:** `PUT /school/:id` and the section writes pass `principalSchoolScope`. A principal edits only their own school (`403 NOT_YOUR_SCHOOL` otherwise); new sections always go into it, and another school's section is a 404 on update or delete. SuperAdmin has no limit.

### 5.10 principal

| Aspect | Detail |
|---|---|
| Responsibility | School-scoped dashboards for principals; principal account CRUD for SuperAdmin |
| Base paths | `/principal` (dashboards, `isPrincipal`), `/principals` (accounts, `isSuperAdmin`) |
| Key functions | `principalDashboard.service.js`: `resolveSchool` (from the principal's `User.schoolId`, 400 `NO_SCHOOL` if unset), `getOverview`, `getClassPerformance`, `getSubjectPerformance`, `getTeachers`, `getStudentsList`, `getStudentDetail`. `principalAccount.service.js`: `createPrincipal`, `getAllPrincipals`, `updatePrincipal`, `deletePrincipal` |
| Models owned | None |
| Collaborators | `TeacherStudent`, `User`, `School`, `Section`, `StudentTopicProgress`, `Session`, `Streak`, `getSubjectProgressData` |

### 5.11 parent

| Aspect | Detail |
|---|---|
| Responsibility | Parent-child links (created by teachers/principals, unlinked by parents), parent dashboards |
| Base paths | `/parent-students`, `/parent-dashboard` |
| Key functions | `parent.service.js`: `createParentStudentBulk` (optionally creates parent accounts), `getParentStudents`, `unlinkParentStudent`, `verifyParentChildLink`. `parentDashboard.service.js`: `_validateParentChildLink`, `getMyChildren`, `getChildOverview`, `getChildSubjectProgress`, `getChildWeakTopics`, `getChildActivity` |
| Models owned | `ParentStudent` |
| Collaborators | `User`, `Session`, `StudentTopicProgress`, `progress.service.js`, `getSubjectProgressData` |
| Notes | Dashboard routes take the parent from the JWT (`req.user.id`); the validators check only the ids in the path (`childId`, `subjectId`), and the service checks the `ParentStudent` link |

### 5.12 supporting (including SuperAdmin admin metrics and AI System)

| Aspect | Detail |
|---|---|
| Responsibility | Leaderboards, public stats, API log inspection, public feedback inbox with admin triage, SuperAdmin overview dashboards, user approval toggle and question-job retries, SuperAdmin live LLM control (AI System tab), daily achievement scheduler |
| Base paths | `/leaderboard`, `/feedback`, `/logs`, `/stats`, `/admin/metrics`, `/admin/system/llm` |
| Key functions | `supporting.service.js`: `getGlobalLeaderboard` (top 10 by distinct correct questions answered since Monday 00:00 IST, with first names) and `getSubjectLeaderboard` (top 10, all-time), `submitFeedback` (honeypot, DB write, Sheets mirror), `listFeedback`, `updateFeedback`, `getLogs`, `getLogStats`, `deleteAllLogs`, `getPublicStats`. `adminMetrics.service.js`: `getOverview`, `getUserMetrics`, `getNewUsers`, `getUserDetail`, `updateUserApproval`, `getContentMetrics`, `getQuestionJobMetrics`, `getEngagementMetrics`, `getFeedbackInsights`. `llmSystem.service.js`: `getStatus`, `listModels`, `testModel`, `activateModel`, `resetToEnvDefault`, `setFeatureModel`, `resetFeatureModel` (proxies to the AI Service `/v1/admin/llm/*`, see 9) |
| Models owned | `ApiLog`, `Feedback`, `Achievement` |
| Collaborators | Almost every other module's models (read-only aggregations), `googleSheets.js`, `badge.service.js` |
| Notes | Admin metrics run aggregations on every request (`services/adminMetrics/`). Time ranges are clamped to 7, 30 or 90 days, series spans to 366 days. The LLM routes store nothing in the Backend: the live choice and its history live in the AI Service (MongoDB `llm_settings`); the Backend validates input (`llmSystem.validator.js`: known provider, model id pattern) and sends the SuperAdmin's email as `requested_by` |

### 5.13 ai-assistant

| Aspect | Detail |
|---|---|
| Responsibility | Teacher AI content generation proxy (JSON and SSE stream), clarification continuation, teacher classes, task list, health, conversation history proxy, PDF export of a generation |
| Base path | `/ai-assistant` (all routes `auth, isTeacher`) |
| Key functions | `ai-assistant.service.js`: `processAgentRequest`, `streamAgentRequest`, `createConversation`, `listConversations`, `getConversationMessages`, `addConversationMessage`, `deleteConversation`, `getTeacherClasses`, `getAvailableTasks`, `checkHealth`, `getGeneration`, `exportPDF` (Chromium) |
| Models owned | None (conversation state lives in the AI Service) |
| Collaborators | AI Service `/v1/ai-agent*`, `/v1/conversations*` |
| Notes | `streamRequest` sets `Content-Type: text/event-stream`, flushes headers and pipes `Readable.fromWeb(response.body)` to the client (`ai-assistant.controller.js`) |

### 5.14 feedback (inline reactions, behavioral prompts, suggestion board with moderation)

| Aspect | Detail |
|---|---|
| Responsibility | Per-feature thumbs up/down, behavioral signal scoring to decide when to prompt for feedback, public suggestion board with upvotes and SuperAdmin moderation |
| Base paths | `/inline-feedback`, `/behavioral-prompt`, `/suggestions` |
| Key functions | `inlineFeedback.service.js`: `submitReaction` (upsert per user and feature), `getFeatureSentiment`, `getAllFeatureSentiment`. `behavioralSignals.service.js`: `getSignalScore`, `shouldPromptFeedback` (prompt threshold 30, 24 h behavioral cooldown, 30-day NPS cooldown), `getUserTrend`. `suggestion.service.js`: `createSuggestion`, `toggleUpvote`, `getSuggestions`, `getMySuggestions`, `adminRespond`, `setHidden`, `getRecentlyShipped`, `getUserImpact` |
| Models owned | `InlineFeedback`, `Suggestion`, `SuggestionUpvote` |
| Collaborators | `Session`, `UserAnswer`, `Streak`, `SessionFeedback` |
| Notes | Suggestion statuses: `under_review`, `planned`, `in_progress`, `shipped`, `declined`. Hidden suggestions are excluded from lists unless the caller is SuperAdmin and passes `includeHidden=true` |

### 5.15 goal

- **Responsibility:** per-user daily question goal. **Base path:** `/goals`. **Models owned:** `Goal`.
- **Key functions** (`goal.service.js`): `getGoal`, `setDailyGoal` (5 to 200, default 20), `recordProgress` (no callers at this commit, see 13).

### 5.16 referral

| Aspect | Detail |
|---|---|
| Responsibility | One invite code per user, signup attribution (invite link or challenge), two-sided rewards once the friend has practised, practice-paper credits |
| Base path | `/referral` (all routes `auth`) |
| Key functions | `referral.service.js`: `getOrCreateReferral`, `attributeSignup`, `redeemReferral` (legacy API, same rules), `checkActivation`, `countAnswers`, `getReferralData`, `redeemPracticePaper`, `_notifyReferrer` (email), `_notifyGift` (bell) |
| Models owned | `Referral` (code, `referrals[]` with `source`, `challengeId`, `joinedAt`, `activatedAt`, `rewardClaimed`; `paperCredits`, `papersUsed`, `totalRewards`) |
| Collaborators | `User`, `UserAnswer`, `ChallengeAttempt`, `Chapter`, `streak.service.js` (`addBonusFreezes`), `questionPaper.service.js` (`generatePaper`), `notification.service.js`, `mailSender` |
| Notes | Codes are 6 random characters from an alphabet without 0/O/1/I. See flow 8.8 for attribution and activation. Constants: `ACTIVATION_ANSWERS` 3, `MONTHLY_REWARD_CAP` 10, `NEW_ACCOUNT_WINDOW_MS` 24 h. A practice paper is 20 questions (8 easy, 8 medium, 4 hard) with an answer key; the credit is refunded if the paper cannot be generated |

### 5.17 challenge

| Aspect | Detail |
|---|---|
| Responsibility | Challenge-a-friend links made from a finished session: public play without login, server-side scoring, guest claim after signup, results and scoreboard, owner emails |
| Base path | `/challenges` (create, mine, claim and review need `auth`; view and play use `optionalAuth` with IP limiters) |
| Key functions | `challenge.service.js`: `createFromSession`, `getPublic`, `submitAttempt`, `claimAttempt`, `getReview`, `listMine`, `_leaderboard`, `_creditOwner`, `_giftStatus`, `_notifyOwner` |
| Models owned | `Challenge` (unique `code` and `sessionId`, frozen `questionIds`, `ownerScore`, `total`, `attemptsCount`), `ChallengeAttempt` (`answers[]`, `score`, `outcome` won/lost/tie, `claimTokenHash` with `select: false`) |
| Collaborators | `Session`, `UserAnswer`, `Question`, content models, `User`, `referral.service.js`, `notification.service.js`, `mailSender` |
| Notes | See flow 8.9. Uses the first answer per question from the session, multiple-choice only, 3 to 10 questions (`MIN_QUESTIONS`, `MAX_QUESTIONS`). The public payload never contains correct answers. Owner emails stop after 10 plays (`MAX_OWNER_EMAILS`) |

### 5.18 notification

| Aspect | Detail |
|---|---|
| Responsibility | In-app notification bell: record events, list, unread count, mark read; phone push; daily reminder, milestone and comeback jobs |
| Base path | `/notifications` (all routes `auth`, any role) |
| Key functions | `notification.service.js`: `notify` (fire-and-forget, never throws, retries once on a duplicate-key race), `list` (cursor on `lastAt`, page size 20, max 50), `unreadCount`, `markRead`, `toPublic` (words the row from `FORMAT`). `jobs/notificationScheduler.js`: `sendGiftReminders`, `sendTeacherMilestones`, `runDailyNotifications`, `sendComebackNudges`; `push.service.js` |
| Models owned | `Notification`, `PushSubscription` |
| Collaborators | Called by `challenge.service.js`, `referral.service.js`, `badge.service.js`, `teacherClass.service.js`; the job reads `Referral`, `TeacherClass` and `User` |
| Notes | Grouping: one row per user, `type`, `groupKey` and IST day (`day` is `"once"` for one-time events), with `count` and up to 5 latest first names in `actors`. `seen: true` stores the row already read. Types: `challenge_played`, `friend_joined`, `gift_unlocked`, `gift_reminder`, `badge_earned`, `class_joined`, `class_milestone`, `streak_reminder`, `homework_reminder`, `announcement`, `feedback_resolved`, `child_absent`, `child_absent_corrected`. Push is capped at 3 automatic alerts per device per day. Rows expire 60 days after `lastAt`. Email notifications are separate and unchanged |

### 5.19 campaign

| Aspect | Detail |
|---|---|
| Responsibility | SuperAdmin email campaigns (draft, edit, send, delete) and one-click unsubscribe |
| Base path | `/campaign` (`/unsubscribe` public; everything else `auth, isSuperAdmin`) |
| Key functions | `campaign.service.js`: `createCampaign`, `listCampaigns`, `getCampaignById`, `updateCampaign`, `sendCampaign` (batches of 50, 300 ms pause), `unsubscribeByToken`, `deleteCampaign` |
| Models owned | `Campaign` |
| Collaborators | `User`, `mailSender`, `unsubscribeToken.js`, `campaignTemplate.js` |

### 5.20 board-sprint

| Aspect | Detail |
|---|---|
| Responsibility | Board paper answers, purchases, parent pay links, interest and pack requests |
| Base path | `/board-sprint` (free papers, guest buy, pay links and webhooks are public) |
| Key parts | `services/purchase/` (checkout, gateway adapter, settle, webhook, reconcile, parent pay, receipt), `razorpay.client.js`, `cashfree.client.js` |
| Models owned | `BoardSprintPurchase`, `BoardSprintPayLink`, `BoardSprintOpen`, `BoardSprintInterest`, `BoardSprintRequest` |
| Collaborators | `User`, `auth.service.js` (quick account), `mailSender` |

### 5.21 School operations, announcement and demo

School-operation routes need `auth`, a role guard and `principalSchoolScope`, so each caller stays inside one school (SuperAdmin excepted). Fee and promotion writes that touch several documents run in MongoDB transactions (`src/shared/utils/transaction.js`).

| Module | Base path | Responsibility | Models owned |
|---|---|---|---|
| `fees` | `/fees` | Fee heads and structures, bills, counter and parent-claimed payments, concessions, refunds, receipts, ledger export | `FeeHeadMaster`, `FeeStructure`, `FeeInvoice`, `FeePayment`, `FeeSettings`, `FeeAudit` |
| `attendance` | `/attendance` | Day and period registers, staff attendance, absence alerts | `AttendanceDay`, `AttendancePeriod`, `StaffAttendance`, `AbsenteeEvent`, `SchoolSettings` |
| `timetable` | `/timetable` | Timetable versions and slots, free teachers, substitutions | `TimetableVersion`, `TimetableSlot`, `Substitution` |
| `notice` | `/notices` | School, class and section notices with parent read counts | `Notice`, `NoticeRead` |
| `gradebook` | `/gradebook` | Exam plans, mark sheets, report cards | `ExamPlan`, `MarkSheet`, `ReportCard` |
| `onboarding` | `/school/import-students`, `/school/students/*`, `/tc/*`, `/parent-logins`, `/student-logins`, `/promotion/*` | Bulk import, student records, transfer certificates, login slips, year-end promotion with undo | `TcCertificate`, `TcCounter`, `PromotionRun`, `StudentYear`, `StudentRecordAudit` |
| `announcement` | `/announcements` (SuperAdmin) | Messages written to users' notification bells | `Announcement` |
| `demo` | `/demo` | Public demo school sign-in and nightly rebuild | None |

## 6. Data design

### 6.1 Overview

- One MongoDB database accessed through Mongoose; 74 distinct models: `User`, `Profile`, `OTP`, `UserActivityDay` in `src/shared/models/` plus the "Models owned" listed per module in section 5. Full field lists: [Database Schema](./reference/database-schema.md).
- Schema indexes are built at startup by `ensureIndexes()` (2), not by Mongoose's `autoIndex`, which does nothing under the `secondaryPreferred` read preference.
- Reads use `readPreference: 'secondaryPreferred'` (`config/db.config.js`), so reads may be served by replicas and can lag writes when a replica set is used.
- Consistency mostly relies on unique indexes and atomic single-document updates; fee collection, reconciliation, refunds and year-end promotion (and its undo) use transactions.

### 6.2 Entity relationships

Identity and organisation:

```mermaid
erDiagram
    User ||--|| Profile : "additionalDetails"
    User ||--o{ RefreshToken : "owns"
    School ||--o{ User : "schoolId"
    School ||--o{ Section : "has"
    User ||--o{ TeacherStudent : "as teacher or student"
    User ||--o{ ParentStudent : "as parent or student"
    Section ||--o{ TeacherStudent : "section_id"
    User {
        ObjectId id PK
        string userName UK
        string email UK
        string accountType
        string provider
        boolean approved
        ObjectId schoolId FK
        array classRefs "field is class"
    }
    RefreshToken {
        ObjectId userId FK
        string token "SHA-256 of JWT"
        date expiresAt "TTL"
        boolean revoked
    }
    TeacherStudent {
        ObjectId teacher_id FK
        ObjectId student_id FK
        ObjectId class_id FK
        ObjectId subject_id FK "field is _subject_id"
        ObjectId school_id FK
        ObjectId joinedVia FK "TeacherClass, class-link joins"
    }
    ParentStudent {
        ObjectId parent_id FK
        ObjectId student_id FK
        ObjectId school_id FK
        string relationship
    }
```

Growth loop, class links and notifications:

```mermaid
erDiagram
    User ||--o| Referral : "owns one code"
    Referral ||--o{ ReferralEntry : "referrals array"
    User ||--o{ Challenge : "ownerId"
    Session ||--o| Challenge : "one per session"
    Challenge ||--o{ ChallengeAttempt : "challengeId"
    User ||--o{ ChallengeAttempt : "userId, null for guests"
    User ||--o{ TeacherClass : "teacherId"
    TeacherClass ||--o{ TeacherStudent : "joinedVia"
    School ||--o{ TeacherClass : "schoolId"
    User ||--o{ Notification : "userId"
    User ||--o{ UserActivityDay : "one per IST day"
    Referral {
        ObjectId userId FK "unique"
        string referralCode UK
        number paperCredits
        number papersUsed
    }
    ReferralEntry {
        ObjectId referredUserId FK
        string source "link or challenge"
        date joinedAt
        date activatedAt "null until 3 answers"
        boolean rewardClaimed
    }
    Challenge {
        string code UK
        ObjectId ownerId FK
        ObjectId sessionId FK "unique"
        array questionIds
        number ownerScore
        number attemptsCount
    }
    ChallengeAttempt {
        ObjectId challengeId FK
        ObjectId userId FK
        number score
        string outcome "won, lost or tie"
        string claimTokenHash "SHA-256"
    }
    TeacherClass {
        string code UK
        ObjectId teacherId FK
        ObjectId classId FK
        ObjectId subjectId FK
        ObjectId sectionId FK
        boolean active
        number joinsCount
    }
    Notification {
        ObjectId userId FK
        string type
        string groupKey
        string day "IST date or once"
        number count
        date readAt
        date lastAt "TTL 60 days"
    }
    UserActivityDay {
        ObjectId userId FK
        string day "IST YYYY-MM-DD"
        date firstSeenAt
        date lastSeenAt
    }
```

`ReferralEntry` is an embedded array element of `Referral`, not a collection.

Curriculum, question bank and practice:

```mermaid
erDiagram
    ClassModel ||--o{ Subject : "classId"
    Subject ||--o{ Chapter : "subjectId"
    Chapter ||--o{ ChapterTopics : "chapterId"
    Topic ||--o{ ChapterTopics : "topicId"
    Chapter ||--o{ Question : "chapterId"
    Chapter ||--o{ QuestionGenerationJob : "one per type and difficulty"
    Session ||--o{ UserAnswer : "sessionId"
    Question ||--o{ UserAnswer : "questionId"
    Topic ||--o{ StudentTopicProgress : "topicId"
    Chapter ||--o{ StudentTopicProgress : "chapterId"
    Chapter {
        ObjectId id PK
        ObjectId classId FK
        ObjectId subjectId FK
        number order
        boolean ragIndexed
        boolean hidden
    }
    Question {
        ObjectId id PK
        ObjectId chapterId FK
        string questionType
        string difficulty
        string normalizedText "SHA-256"
        array topicIds "Topic refs"
    }
    QuestionGenerationJob {
        ObjectId chapterId FK
        string questionType
        string difficulty
        string status
        boolean contentComplete
        number lowYieldStreak
    }
    Session {
        ObjectId id PK
        ObjectId userId FK
        ObjectId classId FK
        string subject "free text"
        string chapter "free text"
        date endedAt
    }
    UserAnswer {
        ObjectId userId FK
        ObjectId sessionId FK
        ObjectId questionId FK
        boolean isCorrect
        number timeSpent
    }
    StudentTopicProgress {
        ObjectId userId FK
        ObjectId topicId FK
        ObjectId chapterId FK
        number masteryScore
        string masteryState
        array distinctQuestionIds
    }
```

`ClassModel` is the `Class` model; `Class` is a reserved word in Mermaid ER diagrams.

Quizzes:

```mermaid
erDiagram
    Quiz ||--o{ QuizQuestion : "quizId"
    Quiz ||--o{ QuizAttempt : "quizId"
    QuizAttempt ||--o{ QuizAnswer : "quizAttemptId"
    QuizQuestion ||--o{ QuizAnswer : "quizQuestionId"
    Quiz {
        ObjectId id PK
        ObjectId createdBy FK
        ObjectId classId FK
        ObjectId subjectId FK
        string status
        number totalMarks
        boolean isDeleted
    }
    QuizQuestion {
        ObjectId quizId FK
        ObjectId questionId FK "null when custom"
        number marks
        boolean isCustom
    }
    QuizAttempt {
        ObjectId studentId FK
        ObjectId quizId FK
        number attemptNumber
        string status
        number percentage
    }
    QuizAnswer {
        ObjectId quizAttemptId FK
        ObjectId quizQuestionId FK
        boolean isCorrect
        number marksObtained
    }
```

### 6.3 Indexes that matter

| Collection | Index | Why it matters |
|---|---|---|
| `Question` | unique `(chapterId, questionType, normalizedText)` with `partialFilterExpression` on string `normalizedText` | DB-level dedupe of AI output; `insertMany(ordered: false)` tolerates collisions (`question.model.js`, `questions.service.js`) |
| `Question` | `(chapterId, questionType, difficulty)`, `(chapterId, questionType, difficulty, createdAt)`, `(chapterId, createdAt)` | Batch selection and counts |
| `QuestionGenerationJob` | unique `(chapterId, questionType, difficulty)` | Makes the atomic job claim race-safe: a concurrent upsert fails with 11000 and loses the claim |
| `StudentTopicProgress` | unique `(userId, topicId, chapterId)` | One mastery row per student, topic and chapter |
| `UserAnswer` | `(userId, sessionId, createdAt)`, `(userId, subjectId, chapterId)` | Session review, answered-question exclusion, dashboard aggregations |
| `Session` | `(userId, endedAt, createdAt)` and four other `userId` indexes | Last incomplete session, history |
| `RefreshToken` | TTL on `expiresAt` (`expireAfterSeconds: 0`), `(userId, revoked)` | Auto-expiry and active-token counting |
| `OTP` | TTL 300 s on `createdAt` | OTPs expire after 5 minutes |
| `ApiLog` | TTL 30 days on `createdAt`; `(endpoint, createdAt)`, `(userId, createdAt)`, `correlationId` | Bounded log retention, log search |
| `Chapter`, `Subject` | unique `(name, subjectId, classId)`, unique `(name, classId)` | Re-uploading a chapter by name reuses the existing document |
| `ChapterTopics` | unique `(chapterId, topicId, classId, subjectId, order)` | Includes `order`, so it does not by itself prevent a duplicate chapter-topic pair; ingestion upserts on `(chapterId, topicId)` |
| `TeacherStudent` | unique `(teacher_id, student_id, class_id, _subject_id, school_id)` | Assignment identity; used for quiz access and dashboards |
| `QuizAttempt` | unique `(studentId, quizId, attemptNumber)` | Attempt numbering |
| `Referral` | unique `userId`, unique `referralCode`, `referrals.referredUserId` | One code per user; "who referred this user?" runs after every answer batch until activation |
| `Challenge`, `ChallengeAttempt` | unique `code`, unique `sessionId`, `ownerId`; attempts `(challengeId, score desc, createdAt)`, `(userId, challengeId)` | One challenge per session (a double tap returns the same one); scoreboard order; "already played" check |
| `TeacherClass` | unique `code`, `teacherId`, `(teacherId, classId, subjectId, sectionId)`; `TeacherStudent.joinedVia` | Join lookups, link reuse, per-link stats |
| `Notification` | unique `(userId, type, groupKey, day)`, `(userId, lastAt desc)`, `(userId, readAt)`, TTL 60 days on `lastAt` | The unique key makes grouping an atomic upsert; list and unread count; bounded retention |
| `UserActivityDay` | unique `(userId, day)`, `(day, accountType)` | One row per user per IST day |
| `EmailChangeRequest` | unique `userId`, TTL on `expiresAt` | One pending email change per user; expires after 10 minutes |
| Others | unique `SuggestionUpvote(suggestionId, userId)`, `DailyChallenge(userId, date)`, `Streak.userId`, `Goal.userId`; sparse unique `InlineFeedback(userId, feature)`, `SessionFeedback(userId, sessionId)` | One row per user per concern |

All of these are built by `ensureIndexes()` at startup. It only creates missing indexes and never drops one.

### 6.4 Source of truth vs derived data

| Data | Kind | Maintained by |
|---|---|---|
| `User`, `Profile`, `School`, `Section`, `TeacherStudent`, `ParentStudent` | Source of truth | CRUD endpoints |
| `Class`, `Subject`, `Chapter`, `Topic`, `ChapterTopics` | Source of truth; topics and mappings are created from AI `topic_keys` at ingestion | `content.service.js` |
| `Chapter.ragIndexed` | Mirror of AI-side index state (set true on a 2xx upload response, never reset) | `_processChapterWithAI` |
| `Question` | Source of truth once persisted (AI-generated or teacher-created) | `questions.service.js` |
| `QuestionGenerationJob` | Control state for generation | `questions.service.js` |
| `Session`, `UserAnswer` | Source of truth for practice; session score and totals are re-synced from saved answers after each batch and at session end | `progress.service.js` |
| `StudentTopicProgress` | Derived, incremental (not recomputed from scratch) from each newly saved `UserAnswer` batch plus `Question.topicIds` | `applyAnswersToProgress` via `_queueProgressUpdate` |
| `Streak` | Derived from answer saves and session-end events (dates in IST); `streakFreezes.bonus` from referral rewards | `streak.service.js` |
| `Profile.achievements` | Derived from `Session`, `Challenge`, `ChallengeAttempt` and `Referral` data by badge checks | `badge.service.js`, daily scheduler |
| `Referral.referrals[].activatedAt`, `paperCredits` | Derived from the friend's answer count (practice plus answered challenge questions) | `referralService.checkActivation` |
| `Challenge`, `ChallengeAttempt` | Source of truth for challenges; `Challenge.attemptsCount` is a counter (`$inc`) | `challenge.service.js` |
| `TeacherClass.joinsCount` | Counter mirroring class-link `TeacherStudent` rows (`$inc`) | `teacherClass.service.js` |
| `Notification` | Derived event log for the bell, worded at read time | `notification.service.js` |
| `DailyChallenge` | Generated snapshot per user per IST date | `dailyChallenge.service.js` |
| `Quiz.totalQuestions`, `Quiz.totalMarks` | Denormalised from `QuizQuestion` | `quiz.service.js` |
| `QuizAttempt` score fields | Derived from `QuizAnswer` at submit | `submitQuiz` |
| `Suggestion.upvoteCount` | Counter mirroring `SuggestionUpvote` rows (`$inc`) | `toggleUpvote` |
| `User.class` | Partially synced from `TeacherStudent` bulk inserts and class-link joins | `createTeacherStudentBulk`, `teacherClassService.join` |
| `User.lastLoginAt`, `User.loginCount`, `ApiLog` | Telemetry | `recordLogin`, `apiLogBuffer.js` |
| `UserActivityDay`, `User.lastActiveAt` | Telemetry: one row per signed-in user per IST day, written from the `auth` middleware (throttled to once per user per 15 minutes) | `activityTracker.js` |
| `User.acquisition` | First-touch attribution sent with signup (`source`: referral, challenge, class or organic; `ref`; UTM fields; landing path) | `auth.service.js` |
| `Feedback` | Source of truth; a Google Sheet row is a best-effort mirror | `supporting.service.js` |
| Vectors, embeddings, AI conversations | Owned by the AI Service; the Backend stores only `ragIndexed` and proxies conversation calls | AI Service |

### 6.5 Caching

| Cache | Scope | TTL | Invalidation | File |
|---|---|---|---|---|
| Study hierarchy (`getAllStudyData`) | In-process `Map`, per instance | 5 min | None on content changes (entries expire by age) | `src/modules/content/services/content.service.js` |
| Dashboard progress (`getProgress`) | No-op cache in `progress.service.js` (reads always miss) | n/a | n/a | `progress.service.js` |
| AI insights (student chapter and subject) | `cache.js` | Until the student's progress there changes, at most 1 day | The key carries the latest `StudentTopicProgress.updatedAt`; the last insight is also kept 7 days as a fallback past the daily limit | `aiInsights.service.js` |
| AI insights (teacher class) | `cache.js` | 3 h | None | `aiInsights.service.js` |
| Leaderboards (weekly and per subject) | `cache.js` | 120 s (`LEADERBOARD_CACHE_SEC`) | None | `supporting.service.js` |
| Daily counters (AI insights, teacher AI generations) | `cache.js` (`cacheIncr`) | Until the next IST midnight | None | `aiInsights.service.js`, `dailyQuota.js` |
| Admin metrics | None (pass-through `withCache`) | n/a | n/a | `adminMetrics.service.js` |
| Share-card PNG | Client/CDN via `Cache-Control: public, max-age=86400` | 1 day | n/a | `sessions.controller.js` |

`src/shared/utils/cache.js` is the shared cache (`cacheGet`, `cacheSet`, `cacheIncr`, `cacheWrap`). With `REDIS_URL` set it uses Redis through `ioredis` (shared by every instance and surviving restarts, keys prefixed `askaide:`); otherwise, or while Redis is down, it uses an in-process LRU with TTLs (`CACHE_MAX_KEYS`, default 5000, per instance). It never throws: a failure counts as a miss and the caller computes the value, and `cacheWrap` shares one in-flight computation per key. Without `REDIS_URL` the daily counters therefore reset on a restart and are per instance. The per-user progress dashboard cache in `progress.service.js` stays a no-op.

### 6.6 Data lifecycle

- TTL expiry: `OTP` (5 min), `RefreshToken` (at `expiresAt`), `EmailChangeRequest` (at `expiresAt`, 10 min after the request), `ApiLog` (30 days), `Notification` (60 days after `lastAt`).
- Deleting chapters removes `Chapter` and `ChapterTopics` rows and asks the AI Service to delete vectors; `Question`, `QuestionGenerationJob` and `StudentTopicProgress` rows for those chapters are not deleted (`deleteChapters`).
- Deleting an account is a soft delete (`user.service.js` `deleteAccount`); a daily job erases personal data 30 days later (`accountPurge.service.js`) and keeps payment and school records.
- Draft quizzes are hard-deleted with their `QuizQuestion` rows; closed quizzes, and published quizzes whose deadline has passed (or with force), are soft-deleted (`isDeleted`, `deletedAt`).

## 7. API design

Conventions:

- Base path `/api/v1` (`routes/index.js`, `routes/v1/index.js`); JSON request and response bodies except multipart PDF upload, PDF/PNG downloads and the SSE stream.
- Authentication: `Authorization: Bearer <accessToken>`.
- Success envelope: `{ success: true, message, data }` plus optional `pagination` (`responseHandler.js`). Auth endpoints return `tokens` and `user` at the top level instead of `data`.
- Error envelopes: see 10.3.
- Full endpoint reference: [API Reference](../reference/api-reference.md). Swagger UI: `GET /api-docs`.

| Base path | Module | Auth / roles | Purpose |
|---|---|---|---|
| `/authenticate` | auth | Public with route limiters; `changepassword` needs `auth` | Signup, login, Google, refresh, logout, OTP, password flows |
| `/profile` | user | `auth`; `GET /public/:userId` public; email-change routes 10 per 15 min | Own profile, name, study class, verified email change, picture, delete account |
| `/student` | user | `auth` + `isTeacherOrPrincipal` | School-managed student accounts |
| `/classes`, `/subjects` | content | `auth` | Curriculum lists |
| `/chapters` | content | `GET /class/:classId/subject/:subjectId` public; create, `create-with-pdf`, delete need `isSuperAdmin`; `check-rag-status` needs `auth` | Chapters and PDF ingestion |
| `/topic` | content | `auth`; create and mapping need `isTeacher` | Topics and chapter mapping |
| `/study` | content | `/configuration` public (cached); `/filter` needs `auth` | Practice picker hierarchy |
| `/questions` | questions | `auth` for reads and batches; create, `generate/chapter/:id`, `coverage`, `counts` need `isTeacher`; `generate/missing` needs `isSuperAdmin`; `public-batch` and `public-preview` public | Question bank and generation |
| `/sessions` | progress | `auth`; reads, end and share cards need the owner or SuperAdmin (`canAccessUser`); `DELETE /` SuperAdmin (inline check) | Practice sessions, share card |
| `/user-answers` | progress | `auth`; `GET /user/:userId` also `isSelfOrSuperAdmin` | Answer batches and history |
| `/topic-progress` | progress | `auth`; `teacher/class-insights` needs `isTeacher` | Chapter/subject mastery, AI insights |
| `/progress` | progress | `auth` + `isSelfOrSuperAdmin` | Dashboard aggregate |
| `/streaks`, `/daily-challenge`, `/badges`, `/session-feedback` | progress | `auth`; routes keyed by `/:userId` also `isSelfOrSuperAdmin` | Engagement features |
| `/teacher` | teacher | `auth` + `isPrincipal` + `principalSchoolScope` | Teacher accounts |
| `/teacher-students` | teacher | `auth` + `isTeacherOrPrincipal` | Assignments |
| `/teacher-classes` | teacher | `GET /join/:code` public (120 per 10 min); `POST /join/:code` needs `auth` (students only, checked in the service); everything else `auth` + `isTeacher` | Class join links, report, certificate |
| `/teacher-dashboard` | teacher | `auth` + `isTeacher` + `isSelfOrSuperAdmin('teacherId')` (router level) | Teacher analytics |
| `/parent-students` | parent | Bulk and list: `isTeacherOrPrincipal`; unlink: `isParent` | Parent links |
| `/parent-dashboard` | parent | `auth` + `isParent` (router level) | Child analytics |
| `/principal` | principal | `auth` + `isPrincipal` (router level) | School dashboards |
| `/principals` | principal | `auth` + `isSuperAdmin` (router level) | Principal accounts |
| `/quiz` | quiz | `auth`; ownership and assignment checks in service; homework status, reminder and deadline routes also `isTeacher` | Quizzes and attempts |
| `/school`, `/sections` | school | `auth`; writes need `isPrincipal`; school updates and section writes also `principalSchoolScope` | Schools and sections |
| `/leaderboard` | supporting | `auth` | Top 10 of this week (global, first names); top 10 all-time per subject |
| `/feedback` | supporting | `POST /` public (limiter + `optionalAuth`); `/admin*` needs `isSuperAdmin` | Feedback inbox |
| `/logs` | supporting | `auth` + SuperAdmin (inline check) | API log search, stats, purge |
| `/stats` | supporting | Public | Public counters |
| `/admin/metrics` | supporting | `auth` + `isSuperAdmin` (router level) | SuperAdmin dashboards, user approval toggle |
| `/admin/system/llm` | supporting | `auth` + `isSuperAdmin` (router level); `POST /test` 10 per minute, `POST /active` and `/reset` 5 per 10 min, `POST /features/:feature[/reset]` 20 per 10 min | Live LLM status, model list, test, switch, reset to env default, per-feature model and temperature |
| `/referral` | referral | `auth` | Invite code and summary, legacy redeem, practice-paper credit |
| `/challenges` | challenge | `GET /:code` and `POST /:code/attempts` public with `optionalAuth` (120 and 20 per 10 min); create, `mine`, claim and review need `auth` | Challenge-a-friend links |
| `/notifications` | notification | `auth` | Notification bell: list, unread count, mark read, push subscribe |
| `/fees`, `/attendance`, `/timetable`, `/notices`, `/gradebook`, onboarding paths | school operations | `auth` + `isPrincipal` or `isTeacherOrPrincipal` + `principalSchoolScope` | See 5.21 |
| `/announcements` | announcement | `auth` + `isSuperAdmin` | Announcements |
| `/demo` | demo | `POST /login` public (limited); `status`, `rebuild` SuperAdmin | Demo school |
| `/board-sprint` | board-sprint | Mixed: papers, interest, quick account, pay links and webhooks public; orders need `auth`; `admin/*` SuperAdmin | Board paper packs |
| `/goals` | goal | `auth` | Daily goal |
| `/question-paper` | question-paper | `auth`; `POST /public/generate` public (20 / hour per network), `/public/swap` + `/public/availability` public (150 / hour per network, shared limit) | Papers, PDFs, availability counts |
| `/ai-assistant` | ai-assistant | `auth` + `isTeacher` | AI agent proxy, SSE, conversations, PDF export |
| `/inline-feedback` | feedback | `auth` (POST limited to 10 per minute); sentiment reads need `isTeacherOrPrincipal` or `isSuperAdmin` | Feature reactions |
| `/behavioral-prompt` | feedback | `auth` | Feedback prompt gating |
| `/suggestions` | feedback | `auth`; `respond`, `hide`, `unhide` need `isSuperAdmin` | Suggestion board and moderation |
| `/campaign` | campaign | `/unsubscribe` public (GET and POST); rest `auth` + `isSuperAdmin` | Email campaigns |

Root endpoints outside `/api`: `GET /ping`, `GET /`, `GET /health`, `/api-docs`.

## 8. Key flows

### 8.1 Signup, login, OTP, JWT and refresh

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as MongoDB
    participant SG as Email provider
    FE->>BE: POST /authenticate/sendotp (email)
    BE->>DB: OTP.create (6-digit code)
    DB-->>BE: pre-save hook runs
    BE->>SG: send verification email (awaited)
    BE-->>FE: 200 OTP sent
    FE->>BE: POST /authenticate/verify-email (email, otp)
    BE->>DB: latest OTP for email (TTL 5 min)
    BE-->>FE: 200 verified or 400
    FE->>BE: POST /authenticate/signup (registerLimiter, Joi)
    BE->>DB: check userName and email unique
    BE->>DB: Profile.create then User.create with acquisition (bcrypt cost 10)
    BE-)SG: email confirmation link (the account works before it is clicked)
    BE->>DB: RefreshToken.create (SHA-256 of token)
    opt referralCode present
        BE->>DB: attributeSignup: push friend onto inviter's Referral (no reward yet)
    end
    BE-->>FE: 201 tokens, user and referral
    FE->>BE: POST /authenticate/login (loginLimiter, userName or email)
    BE->>DB: find user with password, bcrypt.compare
    BE->>DB: revoke oldest token if 10 active, store new refresh token
    BE->>DB: set lastLoginAt, increment loginCount
    BE-->>FE: 200 accessToken, refreshToken, expiresIn
```

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as MongoDB
    FE->>BE: GET /api/v1/... with Bearer access token
    BE->>BE: jwt.verify with JWT_SECRET
    alt token missing, expired or invalid
        BE-->>FE: 401 error noToken, tokenExpired or tokenInvalid
    else valid
        BE->>BE: req.user = id, email, accountType
        BE-)DB: recordActivity: upsert UserActivityDay, set lastActiveAt (throttled, not awaited)
        BE-->>FE: handler response
    end
    FE->>BE: POST /authenticate/refresh (refreshToken)
    BE->>BE: jwt.verify refresh token
    BE->>DB: findOneAndUpdate hashed token where revoked is false, set revoked (atomic claim)
    alt no match (missing or already used)
        BE-->>FE: 401 REFRESH_TOKEN_REVOKED
    else claimed record has expired
        BE-->>FE: 401 REFRESH_TOKEN_EXPIRED
    end
    BE->>DB: store new hashed refresh token
    BE-->>FE: 200 new accessToken and refreshToken
    FE->>BE: POST /authenticate/logout (refreshToken)
    BE->>DB: revoke matching record
    BE-->>FE: 200 (access token stays valid until it expires)
```

| Item | Value | Source |
|---|---|---|
| Access token lifetime | `ACCESS_TOKEN_EXPIRY`, default `2h` | `auth.service.js` |
| Refresh token lifetime | `REFRESH_TOKEN_EXPIRY`, default `30d` (parsed for `expiresAt` from `Nd`, `Nh`, `Nm`, `Ns`) | `auth.service.js` |
| Claims | `id`, `email`, `accountType` (both tokens signed with `JWT_SECRET`) | `auth.service.js` |
| Active refresh tokens per user | `MAX_REFRESH_TOKENS`, default 10; oldest revoked when exceeded | `storeRefreshToken` |
| Revoke all | On password change and on password reset | `revokeAllUserTokens` |
| Password reset token | 20 random bytes (hex), SHA-256 stored in `User.token`, expires after 5 min, link `FRONTEND_URL/update-password/<token>` | `generateResetToken` |
| Refresh reuse | The claim and the revoke are one atomic update, so two refreshes sent in the same millisecond cannot both succeed. A short grace window (`REFRESH_GRACE_MS`) accepts a retry of a token rotated moments earlier | `rotateTokens` |
| Google login | `verifyIdToken` against any of `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_ID_ANDROID`, `GOOGLE_CLIENT_ID_IOS`; match by `googleId`, else link by email, else create a `Teacher` (when `accountType: 'Teacher'` is sent) or a `Student` with `provider: 'google'`. A new account also stores `acquisition` and is credited to `referralCode`'s owner. Response adds `isNewUser` and `referral` | `loginWithGoogle` |
| Self-signup roles | `Student` (default) or `Teacher` only, checked by Joi and again in `signup` (`INVALID_ACCOUNT_TYPE`, 400). New accounts get `approved: true` | `auth.validator.js`, `auth.service.js` |
| Password policy | 8 to 128 characters with at least one letter and one number (signup, reset and change) | `auth.validator.js` |

### 8.2 Chapter PDF upload and AI ingestion

```mermaid
sequenceDiagram
    autonumber
    participant FE as Admin UI
    participant BE as Backend
    participant DB as MongoDB
    participant AI as AI Service
    FE->>BE: POST /chapters/create-with-pdf (multipart pdf, chapter_name, class_id, subject_id, chapter_id)
    BE->>BE: auth, isSuperAdmin, multer memoryStorage (PDF only, 50 MB)
    alt chapter_id matches a chapter
        BE->>DB: load chapter, class, subject
    else create or reuse by name
        BE->>DB: find Class and Subject (404 if missing)
        BE->>DB: find Chapter by name, class, subject or insert with next order
    end
    BE->>AI: POST /v1/upload-document FormData (file, chapter, class, subject ids and names), x-api-key, 120 s timeout
    alt 2xx
        BE->>DB: Chapter.ragIndexed = true
        alt response.is_reuploaded
            BE->>BE: skip topic processing
        else topic_keys present
            loop each topic key
                BE->>DB: upsert Topic by slug (topic-slug plus class-slug) unless is_exist with id
                BE->>DB: upsert ChapterTopics (chapterId, topicId) with order
            end
        end
        BE-)BE: questionsService.prewarmChapter (only if QUESTION_PREWARM_ON_UPLOAD is true)
        BE-->>FE: 201 Chapter processed and AI processing initiated
    else non-2xx or network error
        BE-->>FE: 201 Chapter processed but AI processing failed or AI service unavailable
    end
```

- The chapter document is persisted before the AI call; on AI failure it stays with `ragIndexed: false` and is therefore not startable.
- The study-hierarchy cache is not invalidated by uploads; `isStartable` in `/study/configuration` can lag by up to 5 minutes.
- Deletion (`DELETE /chapters`): verifies chapters belong to the class and subject, calls `POST /v1/delete-document` for each in parallel (30 s default timeout, failures only logged), then deletes `ChapterTopics` and `Chapter` rows regardless.
- RAG status (`POST /chapters/check-rag-status`): calls `POST /v1/search-document` sequentially per chapter (30 s each) and reports `found` per chapter.

### 8.3 Question generation, prefetch and "content complete"

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as MongoDB
    participant AI as AI Service
    FE->>BE: GET /questions/batch/chapter/C/type/T/difficulty/D/session/S?limit=10
    BE->>DB: distinct questionId answered in session S
    BE->>DB: all unanswered Questions for C, T, D
    alt unanswered questions exist
        BE->>BE: shuffle and take limit
        opt remaining after batch is at most QUESTION_PREFETCH_AHEAD
            BE-)BE: _maybePrefetch (claim job, start background generation)
        end
        BE-->>FE: 200 data with questions
    else none left
        BE->>DB: count ChapterTopics (none means status failed)
        BE->>DB: read QuestionGenerationJob for C, T, D
        alt job processing and fresh
            BE-->>FE: status generating
        else job contentComplete
            BE-->>FE: status mastered
        else claim succeeds (atomic upsert where status is not processing)
            BE-)AI: background run starts
            BE-->>FE: status generating
        end
    end
    Note over BE,AI: Background run, same process
    BE->>AI: POST /v1/generate-questions n=5, max_retries=1 (4 min timeout)
    BE->>DB: dedupe on normalized text, insertMany ordered false
    BE->>AI: POST /v1/generate-questions n=25 (full AI retry budget)
    BE->>DB: dedupe and insert
    BE->>DB: update job status, lowYieldStreak, contentComplete
    FE->>BE: poll the batch endpoint until questions or a terminal status
```

`QuestionGenerationJob` states (one document per chapter, question type and difficulty):

| From | Event | To |
|---|---|---|
| none / `completed` / `failed` | `_claimGenerationJob` wins (`findOneAndUpdate` with `status != processing` or `updatedAt` older than 30 min, upsert) | `processing` (`stage: starting`, then `writing` and `saving`; a heartbeat is written every 30 s while it runs) |
| `processing` | Both tiers finish, at least one question returned | `completed` (with `lowYieldStreak`, `contentComplete`) |
| `processing` | AI returned zero questions across both tiers | `failed` ("AI returned no questions"), not counted towards mastery |
| `processing` | Exception (timeout, non-2xx, no topics, no questions exist) | `failed` with `errorMessage`; each failure adds 1 to `failedAttempts`, a success resets it to 0 |
| `processing`, no heartbeat for 90 s (or, with no heartbeat, `updatedAt` older than 5 min) | Poll arrives | Restarted in place (guarded by the `updatedAt` read) |
| `failed` for more than 2 min (6 h once `failedAttempts` is 3 or more) | Poll arrives | `processing` (auto-recovery); before that the poll returns `failed` |
| any | `contentComplete` is true | Poll returns `mastered`; no more generation |

`contentComplete` becomes true when the selection's total question count reaches `QUESTION_HARD_CAP`, or when `lowYieldStreak` reaches `QUESTION_LOW_YIELD_LIMIT`, where a run is low-yield if it inserted fewer than `QUESTION_MIN_NEW_PER_RUN` new questions. The 4-minute AI timeout is deliberately below the 5-minute stale threshold (used for jobs with no heartbeat) so a hung call fails before a duplicate restart can start (`_callAIService`). The `retry` query flag is passed into `_handleNoQuestions` but not read there; recovery relies on the cooldown.

| Variable | Default | Effect |
|---|---|---|
| `QUESTION_PREFETCH_AHEAD` | 10 | Prefetch when this many or fewer unanswered questions remain after the batch |
| `QUESTION_MIN_NEW_PER_RUN` | 3 | A run adding fewer new questions is low-yield |
| `QUESTION_LOW_YIELD_LIMIT` | 2 | Consecutive low-yield runs before `contentComplete` |
| `QUESTION_HARD_CAP` | 300 | Absolute cap per chapter, type and difficulty |
| `QUESTION_FIRST_BATCH_SIZE` | 5 | Tier-1 size |
| `QUESTION_BATCH_SIZE` | 30 | Total per run (tier 2 is the remainder) |
| `QUESTION_FIRST_BATCH_MAX_RETRIES` | 1 | Sent as `max_retries` for tier 1 |
| `QUESTION_PREWARM_ON_UPLOAD` | `false` | Pre-generate after ingestion |
| `QUESTION_PREWARM_TYPES` | `mcq` | Types to pre-warm |
| `QUESTION_PREWARM_DIFFICULTIES` | `Easy,Medium,Hard` | Difficulties to pre-warm |

Other triggers: `POST /questions/generate/missing` (SuperAdmin, fills gaps in coverage), admin retry of failed jobs, `POST /questions/generate/chapter/:chapterId` (teacher/admin, not env-gated, `mcq` for all three difficulties, 409 `NO_TOPICS` without topics) and `prewarmChapter` after upload.

### 8.4 Study session: start, answer, end, topic progress

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as MongoDB
    FE->>BE: POST /sessions (classId, subject, chapter, chapterId, questionType, difficulty)
    BE->>DB: user.class check for school-affiliated students (403)
    BE->>DB: ChapterTopics count (400 CHAPTER_NOT_STARTABLE)
    BE->>DB: Session.create with userId from JWT (an empty question bank does not block)
    BE-->>FE: 201 session
    loop practice
        FE->>BE: GET /questions/batch/... (flow 8.3, starts on-demand generation if the bank is empty)
        FE->>BE: POST /user-answers/batch (1 to 10 answers)
        BE->>DB: UserAnswer.insertMany
        BE->>DB: re-sync Session score and totals from saved answers
        BE-->>FE: 201
        BE-)DB: per-user queue: applyAnswersToProgress (new answers only)
        BE-)DB: streak recordPractice (IST date)
        BE-)DB: referralService.checkActivation (flow 8.8)
    end
    FE->>BE: PATCH /sessions/:id/end (score, totalquestions)
    BE->>DB: ownership check, set endedAt, score and totals from saved answers (client numbers only if none were saved)
    BE-->>FE: 200 session
    BE-)DB: setImmediate streak recordPractice (IST date)
    opt client requests badges
        FE->>BE: POST /badges/check
        BE->>DB: evaluate 21 badge rules, append to Profile.achievements
        BE-)DB: one badge_earned notification per new badge, stored as read
    end
```

Progress is applied as answers are saved, not at session end, so a session left by closing the tab still counts. Updates for one user run one at a time through an in-process queue (`_queueProgressUpdate`), so two batches saved close together cannot overwrite each other. `endSession` does not recompute progress, which would count answers twice.

`applyAnswersToProgress` groups the new answers by every topic in `Question.topicIds` and updates one `StudentTopicProgress` per (subject, chapter, topic):

| Step | Rule | Source |
|---|---|---|
| Counters | Increment total and per-difficulty attempts and correct counts; unknown difficulty counts as medium | `updateTopicProgress` |
| Evidence | `distinctQuestionIds` set of answered questions | `updateTopicProgress` |
| Score | Weighted accuracy over attempted tiers only (easy 0.25, medium 0.35, hard 0.40, renormalised); multiplied by 0.9 if average time exceeds 60 s; rounded to 2 decimals | `calculateMasteryScore` |
| State | `score < 0.4` WEAK, `score < 0.6` LEARNING, `score < 0.8` PRACTICING, otherwise MASTERED | `getMasteryState` |
| Evidence gate | PRACTICING and MASTERED are capped to LEARNING until distinct questions reach the smaller of `MASTERY_MIN_EVIDENCE` (default 8) and the topic's available questions | `getMasteryStateGated` |
| Chapter view | Average topic score: `score < 0.4` WEAK, `score < 0.6` NEEDS_REVISION, `score < 0.8` GOOD, otherwise STRONG; coverage = attempted topics / chapter topics | `topicProgress.controller.js` |

### 8.5 Quiz lifecycle and attempt

```mermaid
sequenceDiagram
    autonumber
    participant T as Teacher UI
    participant S as Student UI
    participant BE as Backend
    participant DB as MongoDB
    T->>BE: POST /quiz (title, classId, subjectId, settings)
    BE->>DB: TeacherStudent match for teacher, class, subject (403 otherwise)
    BE->>DB: Quiz.create status draft
    T->>BE: POST /quiz/:quizId/questions (bank or custom)
    T->>BE: POST /quiz/:quizId/publish
    BE->>DB: require at least one question and no past deadline, status published
    S->>BE: GET /quiz/student/available
    BE->>DB: TeacherStudent assignments, published quizzes, attempt stats
    S->>BE: POST /quiz/:quizId/start
    BE->>DB: TeacherStudent match for quiz teacher, class, subject (403 otherwise)
    BE->>DB: return attempt in progress, or check published, deadline, attempts left and create one
    BE-->>S: attempt with saved answers, questions without answers (seeded shuffle), quiz
    S->>BE: POST /quiz/attempt/:attemptId/answer
    BE->>DB: owner and in_progress check, time limit check
    BE->>DB: grade against stored correct answer, upsert QuizAnswer
    S->>BE: POST /quiz/attempt/:attemptId/submit
    BE->>DB: sum marks, percentage, passed, status completed
    S->>BE: GET /quiz/attempt/:attemptId/result
    BE-->>S: answers shown per showAnswersAfter policy, canRetry
```

Quiz settings defaults (`createQuiz`): `allowedAttempts` 1, `passingPercentage` 50, `showAnswersAfter` `immediately` (other values `submission`, `deadline`, `never`), optional `timeLimit` in minutes and `deadline`. Unlike practice, quiz answers are graded on the server.

### 8.6 AI insights proxy

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant AI as AI Service
    FE->>BE: GET /topic-progress/ai-insights/chapter/:chapterId
    BE->>BE: auth, userId from JWT
    BE->>AI: GET /v1/ai-insights/chapter?chapter_id and user_id, x-api-key, x-correlation-id
    alt 2xx within 30 s
        AI-->>BE: insights JSON
        BE-->>FE: 200 success, data is the AI payload
    else timeout
        BE-->>FE: 504 AI_TIMEOUT
    else unreachable or non-2xx
        BE-->>FE: 502 AI_SERVICE_ERROR with AI detail
    end
```

The subject variant calls `/v1/ai-insights/subject` with `subject_id`; the teacher variant (`/topic-progress/teacher/class-insights?subjectId=`) calls `/v1/ai-insights/teacher/class` with `teacher_id`. All three use `proxyAiService` (`src/shared/utils/requestContext.js`).

### 8.7 Feedback submission and moderation

Public feedback inbox:

```mermaid
sequenceDiagram
    autonumber
    participant U as Visitor or user
    participant A as SuperAdmin UI
    participant BE as Backend
    participant DB as MongoDB
    participant GS as Google Sheets
    U->>BE: POST /feedback (name, email, feedback, source, context, website)
    BE->>BE: feedbackLimiter 5 per hour, optionalAuth
    alt honeypot website field filled
        BE-->>U: 200 success (nothing stored)
    else valid
        BE->>DB: Feedback.create status new (fields truncated)
        BE->>GS: append row (failure only logged)
        BE-->>U: 200 success
    end
    A->>BE: GET /feedback/admin?status and source
    BE-->>A: items, status counts, pagination
    A->>BE: PATCH /feedback/admin/:id (status, adminNote)
    BE->>DB: set status, adminNote, handledBy, handledAt
```

Suggestion board:

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant A as SuperAdmin UI
    participant BE as Backend
    participant DB as MongoDB
    U->>BE: POST /suggestions (title, description, category)
    BE->>DB: Suggestion.create status under_review
    U->>BE: POST /suggestions/:id/upvote
    BE->>DB: toggle SuggestionUpvote row, inc or dec upvoteCount
    U->>BE: GET /suggestions (hidden excluded)
    A->>BE: PUT /suggestions/:id/respond (status, response)
    BE->>DB: set status, adminResponse, adminRespondedAt
    A->>BE: PUT /suggestions/:id/hide or unhide
    BE->>DB: set isHidden
    A->>BE: GET /suggestions?includeHidden=true
    BE-->>A: list including hidden items
```

Related: `POST /inline-feedback` upserts one reaction per user and feature (10 per minute limiter); `GET /behavioral-prompt/check` decides whether to show a prompt; session reactions and NPS go to `/session-feedback` (NPS shown at the 5th session and every 20 sessions after, `sessionFeedback.service.js`).

### 8.8 Referral attribution and activation

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as MongoDB
    FE->>BE: POST /authenticate/signup or /google with referralCode (or a challenge claim)
    BE->>DB: find Referral by code, reject self, accounts older than 24 h and already-referred users
    BE->>DB: push entry (source link or challenge, joinedAt, activatedAt null)
    BE-)DB: friend_joined notification for the inviter
    loop each saved answer batch, challenge play or claim, referral screen load
        BE->>DB: pending entry for this friend? (activatedAt null)
        BE->>DB: countAnswers = UserAnswer count + answered ChallengeAttempt questions
        alt at least 3
            BE->>DB: count inviter's rewarded friends this calendar month
            BE->>DB: atomic set activatedAt (only the first request wins), rewardClaimed = under cap
            BE->>DB: friend: +1 paperCredits, +1 streakFreezes.bonus
            opt inviter under the monthly cap of 10
                BE->>DB: inviter: +1 paperCredits, +1 totalRewards, +1 streakFreezes.bonus
                BE-)BE: email the inviter
            end
            BE-)DB: gift_unlocked notifications (friend, and inviter when rewarded)
        end
    end
    FE->>BE: POST /referral/rewards/practice-paper (chapterId)
    BE->>DB: atomic papersUsed + 1 where papersUsed is below paperCredits
    BE->>BE: questionPaperService.generatePaper (20 questions, answer key)
    BE-->>FE: 201 paper, or refund the credit and return the error
```

| Rule | Value | Source |
|---|---|---|
| Answers to activate | 3 (practice answers plus non-empty answers in challenges played on the account) | `ACTIVATION_ANSWERS`, `countAnswers` |
| Attribution window | Account created less than 24 h ago; one referrer per user, first wins | `NEW_ACCOUNT_WINDOW_MS`, `attributeSignup` |
| Monthly cap | 10 rewarded friends per referrer per calendar month (UTC); the friend is rewarded either way | `MONTHLY_REWARD_CAP` |
| Self-healing | Opening the referral screen re-checks the user and up to 5 of their friends who joined in the last 14 days, then returns fresh credit counts | `getReferralData` |
| Reminder | One `gift_reminder` notification per friend still short of 3 answers, 20 h to 7 days after joining (5 pm IST job) | `notificationScheduler.js` |
| Milestone badges | Squad Starter, Squad Leader, Class Captain at 1, 3, 5 activated friends | `badge.service.js` |

### 8.9 Challenge a friend: create, play, claim

```mermaid
sequenceDiagram
    autonumber
    participant O as Owner
    participant G as Friend (guest)
    participant BE as Backend
    participant DB as MongoDB
    O->>BE: POST /challenges (sessionId)
    BE->>DB: session owned by caller, first answer per question, MCQ only, 3 to 10
    BE->>DB: Challenge.create with random code (unique sessionId: a double tap returns the same one)
    BE-->>O: 201 code and share link /c/CODE
    G->>BE: GET /challenges/CODE (optionalAuth, 120 per 10 min)
    BE-->>G: questions without answers, options shuffled, top 5 scoreboard
    G->>BE: POST /challenges/CODE/attempts (answers, name) (20 per 10 min)
    BE->>DB: grade against Question.correctAnswer, outcome vs ownerScore
    BE->>DB: ChallengeAttempt.create with SHA-256 of a random claim token
    BE->>DB: Challenge.attemptsCount + 1
    BE-)O: email (first 10 plays only) and challenge_played notification
    BE-->>G: 201 score, rank, outcome, claimToken
    G->>BE: signs up, then POST /challenges/attempts/ID/claim (claimToken)
    BE->>DB: verify token hash, set userId, unset claimTokenHash
    BE->>DB: attributeSignup to the owner (source challenge), then checkActivation
    BE-->>G: code, claimed, referral, gift progress
```

- A signed-in player is linked at once (no claim token) and keeps the first score if they play again. The owner cannot play their own challenge.
- `GET /challenges/:code/review` returns answers and explanations only to the owner or to someone who has played.
- Badges: Challenger (someone played your challenge), Challenge Champion (you beat an owner's score).

### 8.10 Teacher class join link

```mermaid
sequenceDiagram
    autonumber
    participant T as Teacher
    participant S as Student
    participant BE as Backend
    participant DB as MongoDB
    T->>BE: POST /teacher-classes (classId, subjectId, sectionName, expectedStudents)
    opt teacher has no schoolId
        BE->>DB: School.create kind independent, set teacher schoolId
    end
    BE->>DB: upsert Section by name (if given), reuse the active link or create one with a random code
    BE-->>T: 201 link /join/CODE
    S->>BE: GET /teacher-classes/join/CODE (public)
    BE-->>S: teacher, class, subject, joined count (no student names)
    S->>BE: POST /teacher-classes/join/CODE (auth, students only)
    BE->>DB: TeacherStudent.create with joinedVia, joinsCount + 1
    BE->>DB: add the class to the student's User.class (student schoolId stays unset)
    BE-)T: class_joined notification
    T->>BE: GET /teacher-classes/mine
    BE->>DB: per link: joined, practised after joining, active this week
    BE-->>T: links, totals, milestones (report at 10, certificate at 25)
```

A link that is turned off (`PATCH /teacher-classes/:id` with `active: false`) answers joins with 410. The daily 5 pm IST job sends each teacher a one-time `class_milestone` notification when a report or the certificate unlocks.

### 8.11 Notification bell

| Step | Behaviour | Source |
|---|---|---|
| Write | `notify(userId, { type, groupKey, actor, data, link, once, seen })` upserts on `(userId, type, groupKey, day)`: `$inc count`, keep the last 5 actor first names, replace `data`, `link`, `lastAt`, and mark unread (or read when `seen`). `once` events use `day: "once"` and `$setOnInsert`, so they are stored a single time | `notification.service.js` |
| Race | A duplicate-key error from two first writes retries once as an update | `notify` |
| Read | `GET /notifications` sorts by `lastAt` desc and pages with `before=<nextCursor>`; each row is worded from its type, count, actors and `data` | `list`, `toPublic` |
| Mark read | `POST /notifications/read` with `ids` or `all: true`; returns the new unread count | `markRead` |
| Expiry | TTL index removes rows 60 days after `lastAt` | `notification.model.js` |

## 9. Integration with AI Service

All calls go to `process.env.AI_ENDPOINT` + `/v1/...`. `correlationHeaders()` (`src/shared/utils/requestContext.js`) adds `x-correlation-id` from AsyncLocalStorage and `x-api-key` from `AI_SERVICE_API_KEY` when set. `proxyAiService()` wraps `fetchWithTimeout` (default 30 s) and maps errors: abort to `AppError(504, 'AI_TIMEOUT')`, network failure to `502 AI_SERVICE_ERROR`, non-2xx to `502` with the AI `detail` or `message`. No outbound call has an automatic retry in the Backend; the only retry setting is `max_retries` forwarded to the AI Service for tier-1 generation.

| Backend file | Endpoint | Headers via `correlationHeaders` | Timeout | Failure handling |
|---|---|---|---|---|
| `index.js` | `GET /ping` (root, not `/v1`) | No | 30 s | Fire-and-forget warm-up, warning logged |
| `content.service.js` `_processChapterWithAI` | `POST /v1/upload-document` (multipart) | Yes | 120 s | Non-blocking: 201 with a failure message, `ragIndexed` unchanged |
| `content.service.js` `deleteChapters` | `POST /v1/delete-document` | Yes | 30 s | Non-blocking: logged, Mongo deletes proceed |
| `content.service.js` `checkRagStatus` | `POST /v1/search-document` | Yes | 30 s per chapter, sequential | Per-chapter `status: 'error'` in the result |
| `questions.service.js` `_callAIService` | `POST /v1/generate-questions` | Yes | 4 min (AbortController) | Background: job marked `failed`; client sees `generating` or `failed` on poll |
| `topicProgress.controller.js` | `GET /v1/ai-insights/chapter`, `/subject`, `/teacher/class` | Yes | 30 s (`proxyAiService`) | Blocking: 502 or 504 to the client |
| `ai-assistant.service.js` `processAgentRequest` | `POST /v1/ai-agent` | Yes | 10 min | Blocking: 502, 504 or 500 |
| `ai-assistant.service.js` `streamAgentRequest` | `POST /v1/ai-agent/stream` | Yes | 10 min until response headers, none after | Blocking until headers, then piped as SSE |
| `ai-assistant.service.js` `getAvailableTasks` | `GET /v1/ai-agent/tasks` | Yes | 30 s (`fetchWithTimeout` default) | Blocking: 500 |
| `ai-assistant.service.js` `checkHealth` | `GET /v1/ai-agent/health` | Yes | 30 s (`fetchWithTimeout` default) | Returns `unhealthy` instead of throwing |
| `ai-assistant.service.js` `getTeacherClasses` | `GET /v1/ai-agent/classes` | Yes | 30 s (`fetchWithTimeout` default) | Blocking error |
| `ai-assistant.service.js` `getGeneration` (used by `exportPDF`) | `GET /v1/ai-agent/generation/:id` | Yes | 30 s (`fetchWithTimeout` default) | 404 `GENERATION_NOT_FOUND` on non-2xx |
| `ai-assistant.service.js` conversations | `POST/GET /v1/conversations`, `GET/POST /v1/conversations/:id/messages`, `DELETE /v1/conversations/:id` | Yes | None | Blocking: 502 or 503 |
| `llmSystem.service.js` `getStatus`, `listModels`, `resetToEnvDefault`, `resetFeatureModel` | `GET /v1/admin/llm/status`, `GET /v1/admin/llm/models`, `POST /v1/admin/llm/reset`, `POST /v1/admin/llm/features/{feature}/reset` | Yes | 20 s, 30 s, 20 s, 20 s | Blocking. Own `callAi` wrapper, not `proxyAiService`: AI `400`/`404`/`409`/`503`/`504` pass through with the AI `detail`; other non-2xx become 502 |
| `llmSystem.service.js` `testModel`, `activateModel`, `setFeatureModel` | `POST /v1/admin/llm/test`, `POST /v1/admin/llm/active`, `POST /v1/admin/llm/features/{feature}` | Yes | 100 s, 110 s, 110 s (above the AI Service's 90 s `LLM_TEST_TIMEOUT`) | Same as above; `activated: false` comes back as 200 (nothing switched) |

Request/response contracts are documented in `shared-contracts` and in [Integration](../reference/integration.md).

## 10. Cross-cutting concerns

### 10.1 Configuration

Environment is loaded with `dotenv` (`config/server.config.js` and several modules). Names only; defaults are code defaults.

| Variable | Meaning | Read in |
|---|---|---|
| `PORT` | HTTP port (default 4000) | `config/server.config.js` |
| `DATABASE_URL` | MongoDB connection string (exported as `ATLAS_DB_URL`) | `config/server.config.js` |
| `NODE_ENV` | Environment; `development` enables the route-count log and debug log level, `test` disables file and Loki transports | `index.js`, `logger.js` |
| `JWT_SECRET` | Signs access and refresh JWTs and unsubscribe HMACs | `auth.js`, `auth.service.js`, `unsubscribeToken.js` |
| `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_EXPIRY`, `MAX_REFRESH_TOKENS` | Token lifetimes (2h, 30d) and active refresh-token cap (10); a deployment may override all three via env | `auth.service.js` |
| `REFRESH_GRACE_MS`, `REFRESH_GRACE_COOLDOWN_MS` | Window in which a retried refresh is accepted | `auth.service.js` |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_ID_ANDROID`, `GOOGLE_CLIENT_ID_IOS` | Accepted Google ID-token audiences | `auth.service.js` |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Phone push (web push). Push is off unless all three are set. Never rotate the keys: subscribed phones are tied to the public key | `push.service.js` |
| `AI_ENDPOINT` | AI Service base URL (no path) | content, questions, progress, ai-assistant, supporting (`llmSystem.service.js`), `index.js` |
| `AI_SERVICE_API_KEY` | Sent as `x-api-key` | `requestContext.js` |
| `BREVO_API_KEY`, `SENDGRID_API_KEY`, `EMAIL` | Mail goes through Brevo when its key is set, otherwise SendGrid; `EMAIL` is the verified sender | `mailSender.js` |
| `PAYMENT_GATEWAY`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `CASHFREE_APP_ID`, `CASHFREE_SECRET_KEY`, `CASHFREE_ENV` | Board Sprint payment gateway | `board-sprint/services/` |
| `BOARD_SPRINT_ON_SALE`, `BOARD_SPRINT_QUICK_BUY` | Selling switch; `off` disables buying with just an email | `board-sprint`, `auth.service.js` |
| `FRONTEND_URL` | Base for password-reset links (default local dev URL) and for invite links, challenge links and email buttons (default: the production site) | `auth.service.js`, `referral.service.js`, `challenge.service.js` |
| `BACKEND_URL` | Unsubscribe-link base | `unsubscribeToken.js` |
| `RENDER_EXTERNAL_URL` | Set by the host; keep-alive target (no keep-alive without it) and unsubscribe-link fallback | `keepAlive.js`, `unsubscribeToken.js` |
| `QUESTION_*` (10 variables) | Question-generation tuning (table in 8.3) | `questions.service.js` |
| `MASTERY_MIN_EVIDENCE` | Distinct-question evidence gate (default 8) | `progress.service.js` |
| `LOG_LEVEL` | Overrides the Winston level | `logger.js` |
| `LOKI_HOST`, `LOKI_USERNAME`, `LOKI_PASSWORD`, `LOKI_BATCHING`, `LOKI_BATCH_INTERVAL` | Optional Grafana Loki shipping (off unless `LOKI_HOST` is set; batching off by default, interval 5 s) | `logger.js` |
| `API_LOG_FLUSH_INTERVAL_MS`, `API_LOG_FLUSH_THRESHOLD`, `API_LOG_MAX_BUFFER` | ApiLog buffer tuning (2000 ms, 50, 1000) | `apiLogBuffer.js` |
| `API_LOG_SLOW_MS`, `API_LOG_SAMPLE_RATE` | Slow-request threshold (1000 ms) and sampling rate (1.0) for persisted logs | `apiLogger.middleware.js` |
| `REDIS_URL` | Redis for `cache.js` (shared cache, daily counters); an in-process LRU is used when unset | `cache.js` |
| `CACHE_MAX_KEYS`, `LEADERBOARD_CACHE_SEC` | In-process cache size (default 5000) and leaderboard cache seconds (default 120) | `cache.js`, `supporting.service.js` |
| `AI_INSIGHTS_DAILY_LIMIT`, `AI_TEACHER_INSIGHTS_DAILY_LIMIT`, `AI_AGENT_DAILY_LIMIT` | Daily per-user limits: fresh AI insights (default 20), teacher class insights (default 30) and teacher AI generations (default 40). Reset at midnight IST | `aiInsights.service.js`, `dailyQuota.js` |
| `COOKIE_SAMESITE`, `COOKIE_SECURE`, `COOKIE_DOMAIN` | Auth cookie options (`lax` by default; `Secure` in production; optional domain) | `authCookies.js` |
| `CORS_ORIGINS` | Extra allowed browser origins, comma-separated | `corsAllowlist.js` |
| `MAX_STUDENT_LIST` | Cap on `GET /student/get-all` (default 5000) | `user.service.js` |

`.env.example` also lists variables no code reads (`CLOUD_NAME`, `API_KEY`, `API_SECRET`, `MONGODB_URL`, `GOOGLE_CLIENT_SECRET`; `FOLDER_NAME` appears only in commented-out code).

### 10.2 Authentication and authorization

| Mechanism | Behaviour | File |
|---|---|---|
| Token transport | `Authorization: Bearer` first, else the httpOnly `aa_at` cookie (`cookie-parser` is mounted; login, Google sign-in, signup, demo sign-in and refresh set `aa_at` and `aa_rt`; logout clears them). `/refresh` and `/logout` take the body token first, else `aa_rt`. A state-changing request signed in by cookie only is origin-checked (`csrfOrigin`) | `src/shared/middleware/auth.js`, `csrfOrigin.js`, `src/shared/utils/authCookies.js` |
| `auth` | 401 with `error: noToken`, `tokenExpired` or `tokenInvalid`; sets `req.user` to the decoded claims, then calls `recordActivity` (upsert today's `UserActivityDay`, set `User.lastActiveAt`; at most once per user per 15 min, always on the first request of a new IST day; not awaited; a failure is logged and retried on the next request) | `auth.js`, `src/shared/utils/activityTracker.js` |
| `optionalAuth` | Attaches `req.user` when a valid token is present; never rejects | `auth.js` |
| Role guards | `isStudent`, `isTeacher`, `isPrincipal`, `isParent`, `isNormalUser`, `isTeacherOrPrincipal` (all also admit `SuperAdmin`), `isSuperAdmin` (only `SuperAdmin`); 403 on mismatch | `auth.js` |
| `isSelfOrSuperAdmin(param)` | Continues only when `req.params[param]` is the caller's own id, or the caller is a SuperAdmin; otherwise 403 with `code: 'NOT_YOUR_DATA'`. Used on `/teacher-dashboard/:teacherId` and the progress routes keyed by `/:userId` | `auth.js` |
| `principalSchoolScope` | After `isPrincipal`: sets `req.schoolScope` to the principal's `User.schoolId` (`null` for SuperAdmin, meaning no limit); a principal with no school gets 403 `NO_SCHOOL`. The teacher, school-update and section-write handlers keep the principal inside that school | `auth.js` |
| Ownership helper | `canAccessUser(reqUser, ownerId)`: the owner, or a SuperAdmin. Teachers, principals and parents see students through their own dashboards, which check the teacher–student, school or parent–child link | `src/shared/utils/access.js` |
| Ownership checks | The guards above, plus per-controller or per-service checks (for example sessions, share cards, quiz ownership and attempts, parent-child links, principal dashboards) | module controllers and services |

| Role | Created by | Typical scope |
|---|---|---|
| `SuperAdmin` | Not creatable through the API | Admin metrics, logs, feedback inbox, suggestions moderation, campaigns, principal accounts, live LLM selection |
| `Principal` | SuperAdmin via `/principals` (linked to a school) | School dashboards; teacher accounts, school details and sections of their own school |
| `Teacher` | Self-signup (email or Google) or principal via `/teacher` | Content upload, question generation, quizzes, papers, AI assistant, teacher dashboards, class join links |
| `Parent` | Teacher/principal via `/parent-students/bulk` (with `createParentsIfNotExist`) | Parent dashboard for linked children |
| `Student` | Self-signup, Google login, or teacher/principal via `/student/create` | Practice, quizzes, progress, challenges, joining class links |
| `NormalUser` | Enum value only (signup accepts only `Student` and `Teacher`) | Guard exists (`isNormalUser`) |

The `approved` flag is changed by `PATCH /admin/metrics/users/:id/approval`; see [Authentication](./development/authentication.md).

### 10.3 Errors and response envelope

| Situation | Status | Body |
|---|---|---|
| Success | 200/201 | `{ success: true, message, data, pagination? }` |
| Auth endpoints success | 200/201 | `{ success: true, message, tokens, user? }` |
| Thrown error (any class with `statusCode`) | `err.statusCode` or 500 | `{ success: false, message, code }` |
| Joi validation failure | 400 | `{ success: false, message: 'Validation failed', error: { errors: [ { field, message } ] } }` |
| `auth` failure | 401 | `{ success: false, message, error: 'noToken' or 'tokenExpired' or 'tokenInvalid' }` |
| Role guard failure | 403 | `{ success: false, message }` |
| Route limiter | 429 | `{ success: false, message }` (global limiter uses the library default body) |
| Unknown route | 404 | `{ success: false, message: 'Route not found: ...', code: 'NOT_FOUND' }` |

`errorHandler` (`src/shared/middleware/errorHandler.js`) also maps Mongoose `ValidationError` to 400 `VALIDATION_ERROR`, `CastError` to 400 `INVALID_ID`, duplicate key 11000 to 409 `DUPLICATE_KEY`, and JWT errors to 401. Module error classes: `AppError` (shared, `isOperational`), `AIAssistantError` (extends `AppError`), and `AuthError`, `CampaignError`, `ChallengeError`, `ContentError`, `GoalError`, `ParentError`, `ParentDashboardError`, `PrincipalAccountError`, `PrincipalDashboardError`, `ProgressError`, `ShareCardError`, `QuestionPaperError`, `QuestionsError`, `QuizError`, `ReferralError`, `SchoolError`, `SupportingError`, `TeacherClassError`, `TeacherError`, `TeacherDashboardError`, `UserError` and the school-module errors such as `FeeError` or `OnboardingError` (each extends `Error` with `statusCode` and `code`). The quiz controller builds its own error responses. See also [Error Handling](./development/error-handling.md).

### 10.4 Logging and observability

| Component | Behaviour | File |
|---|---|---|
| Winston levels | `error`, `warn`, `info`, `http`, `debug`; default `debug` in development, `http` elsewhere, `LOG_LEVEL` overrides | `src/shared/utils/logger.js` |
| Transports | Console always; outside `test`: daily-rotated files under `logs/` (error 14 days, combined 14 days, http 7 days, gzip) plus `exceptions.log` and `rejections.log` handlers | `logger.js` |
| Loki | When `LOKI_HOST` is set: labels `service=backend` and `env`; metadata coerced to strings; per-line push unless `LOKI_BATCHING=true`; 10 s push timeout | `logger.js` |
| Correlation ID | `x-correlation-id` accepted or generated, returned as a response header, stored in AsyncLocalStorage and forwarded to the AI Service | `apiLogger.middleware.js`, `requestContext.js` |
| Request logs | Start line at `http`, completion at `info` (success) or `warn` (status 400+) with duration and status | `apiLogger.middleware.js` |
| Persisted API logs | Candidates: non-GET requests and any error; errors and requests slower than `API_LOG_SLOW_MS` always kept; others sampled by `API_LOG_SAMPLE_RATE`. Bodies masked for keys containing `password`, `token`, `secret`, `authorization`, `apiKey`, `otp`, `creditCard`, `email`, `contactnumber`, `phone`, `name` and truncated above 5 KB | `apiLogger.middleware.js` |
| Log buffer | In-memory, `insertMany(ordered: false)` every 2 s or at 50 entries; bounded at 1000 (oldest dropped, drop count logged); drained on shutdown | `src/shared/utils/apiLogBuffer.js` |
| Health | `GET /ping` (static), `GET /health` (Mongo `readyState`, 200 healthy or 503 degraded) | `index.js` |
| API docs | Swagger UI at `/api-docs` (development only) from JSDoc in route files | `config/swagger.config.js` |

### 10.5 Rate limiting

All limiters use `express-rate-limit` with the default in-memory store, keyed by client IP (the feedback limiter keys a signed-in user by account).

| Limiter | Window | Limit | Applies to | File |
|---|---|---|---|---|
| Global | 5 min | 500 | Every request except `/api-docs*` and `/ping` (and loopback IPs, only when `NODE_ENV=development`) | `index.js` |
| `loginLimiter` | 15 min | 10 | `POST /authenticate/login`, `POST /authenticate/google` | `auth.routes.js` |
| `registerLimiter` | 60 min | 10 | `POST /authenticate/signup` | `auth.routes.js` |
| `resetLimiter` | 15 min | 5 | `POST /authenticate/reset-password-token`, `POST /authenticate/reset-password` | `auth.routes.js` |
| `otpLimiter` | 15 min | 5 | `POST /authenticate/sendotp` | `auth.routes.js` |
| `verifyLimiter` | 15 min | 10 | `POST /authenticate/verify-email`, `/verify-email-link` | `auth.routes.js` |
| `feedbackLimiter` | 60 min | 10 per signed-in user, 5 per IP for guests | `POST /feedback` (after `optionalAuth`, which tells the limiter who is asking) | `supporting/routes/feedback.routes.js`, `supporting/feedbackLimit.js` |
| `resendVerifyLimiter` | 60 min | 3 | `POST /authenticate/resend-verification` | `auth.routes.js` |
| `reactionLimiter` | 1 min | 10 | `POST /inline-feedback` (after `auth`) | `feedback/routes/inlineFeedback.routes.js` |
| `testLimiter` | 1 min | 10 | `POST /admin/system/llm/test` (after `auth` + `isSuperAdmin`) | `supporting/routes/llmSystem.routes.js` |
| `switchLimiter` | 10 min | 5 | `POST /admin/system/llm/active`, `POST /admin/system/llm/reset` | `supporting/routes/llmSystem.routes.js` |
| `featureLimiter` | 10 min | 20 | `POST /admin/system/llm/features/:feature`, `POST /admin/system/llm/features/:feature/reset` | `supporting/routes/llmSystem.routes.js` |
| `emailChangeLimiter` | 15 min | 10 | `POST /profile/email/request-change`, `POST /profile/email/confirm-change` (after `auth`) | `user/routes/profile.routes.js` |
| `viewLimiter` | 10 min | 120 | `GET /challenges/:code` | `challenge/routes/challenge.routes.js` |
| `playLimiter` | 10 min | 20 | `POST /challenges/:code/attempts` | `challenge/routes/challenge.routes.js` |
| `joinViewLimiter` | 10 min | 120 | `GET /teacher-classes/join/:code` | `teacher/routes/teacherClass.routes.js` |
| `demoLoginLimiter` | 60 min | 20 | `POST /demo/login` | `demo/routes/demo.routes.js` |
| `publicPaperLimiter` | 60 min | 20 | `POST /question-paper/public/generate` | `question-paper/routes/questionPaper.routes.js` |
| `swapLimiter` | 60 min | 150 | `/question-paper` swap and public availability routes | `question-paper/routes/questionPaper.routes.js` |
| `orderLimiter`, `payLinkLimiter`, `quickAccountLimiter`, `interestLimiter` | 10, 10, 60, 10 min | 15, 20, 10, 30 | Board Sprint orders, pay links, quick account, interest and requests | `board-sprint/routes/boardSprint.routes.js` |

### 10.6 Email

- `mailSender(email, title, body, options)` sends from `EMAIL` with optional custom headers over HTTPS: through Brevo (10 s timeout) when `BREVO_API_KEY` is set, otherwise through `@sendgrid/mail` (`src/shared/utils/mailSender.js`). SMTP is not used.
- Transactional mail: OTP (sent in the `OTP` pre-save hook, awaited, so a send failure fails `/sendotp`), password reset link (awaited), password-change confirmation (fire-and-forget), email-change code to the new address and a notice to the old one.
- Activity mail (skipped for users with `emailOptOut`): the challenge owner for each of the first 10 plays, and the inviter when a friend's referral gift unlocks. Both use `notificationTemplate.js`; failures are only logged.
- Broadcast mail: campaigns (5.19) exclude users with `active: false` or `emailOptOut: true`, send in batches of 50 with `Promise.allSettled` and a 300 ms pause, and add `List-Unsubscribe` and `List-Unsubscribe-Post: List-Unsubscribe=One-Click` headers.
- Unsubscribe tokens are stateless: `base64url(userId).base64url(HMAC-SHA256(userId, JWT_SECRET))`, verified with `timingSafeEqual`, no expiry (`src/shared/utils/unsubscribeToken.js`).
- Templates: `src/shared/templates/email/` (`emailVerificationTemplate.js`, `emailVerifyLink.js`, `quickAccountWelcome.js`, `passwordReset.js`, `passwordUpdate.js`, `emailChange.js`, `notificationTemplate.js`, `campaignTemplate.js`).

### 10.7 Security measures

| Measure | Detail |
|---|---|
| Headers | `helmet()` defaults |
| CORS and cookies | Explicit origin allowlist with credentials. The server sets httpOnly auth cookies (`aa_at`, `aa_rt`) alongside the JSON tokens; cookie-only state changes need an allowed `Origin` or `Referer` (`403 CSRF_ORIGIN`). The cookies only reach the API from the app's origin when the API is on the app's own site |
| Operator injection | `sanitizeMongo` strips `$`-prefixed keys from body, query and params |
| School data scope | `GET /school` and `GET /school/:id` return only the caller's school unless SuperAdmin; another school's id is a 404 |
| Passwords | bcrypt cost 10; `password` field `select: false` on `User` |
| Stored tokens | Refresh tokens, password-reset tokens, email-change codes and challenge claim tokens stored as SHA-256 hashes |
| Token revocation | Single-use refresh tokens (atomic claim on rotation); revoke-all on password change or reset |
| Input validation | Joi on auth, profile, content, questions, teacher, parent, principal, challenge, notification and admin LLM routes ; regex inputs escaped in log search (`escapeRegex`) |
| Public play and join pages | Challenge questions are served without answers and scored on the server; class join pages show no student names; both are IP rate limited |
| Uploads | PDF MIME filter and 50 MB limit, memory storage, never written to disk |
| Log hygiene | Sensitive keys masked, bodies truncated, ApiLog TTL 30 days |
| Spam controls | Honeypot field and a limiter on public feedback (10 an hour per signed-in user, 5 an hour per IP for guests); referral rewards only after 3 answers, only for accounts under 24 h old, capped at 10 per referrer per month; challenge owner emails capped at 10 |
| AI Service auth | Shared `x-api-key` on calls built with `correlationHeaders()` |

### 10.8 Server-side rendering (PDF/PNG)

`puppeteer.launch` with `@sparticuz/chromium` args, executable path and headless mode, `page.setContent(html)` then `page.pdf` (A4) or a screenshot, browser closed in `finally`. Used by `questionPaper.service.js` `renderPDF`, `shareCard.service.js` `generateShareImage` and `ai-assistant.service.js` `exportPDF`.

## 11. Background jobs and scheduling

| Job | Trigger | Defined in | What it does |
|---|---|---|---|
| Achievement sweep | `node-cron` `35 11 * * *` (server local time, no `timezone` option) | `src/modules/supporting/jobs/achievementScheduler.js` | Loads every user ID and runs `badgeService.checkAndAwardBadges` sequentially as a safety net for `POST /badges/check` |
| Daily notifications | `node-cron` `0 17 * * *` and `0 19 * * *` with `timezone: 'Asia/Kolkata'` (5 pm and 7 pm IST) | `src/modules/notification/jobs/notificationScheduler.js` | `sendGiftReminders`: one `gift_reminder` per invited friend who joined 20 h to 7 days ago and is still short of 3 answers (settles the gift instead if they already qualify). `sendTeacherMilestones`: one-time `class_milestone` notifications for unlocked class reports and certificates. At 7 pm, `sendComebackNudges` sends `streak_reminder` to students quiet for 1, 3 or 7 days |
| Keep-alive | `node-cron` `*/14 * * * *` | `src/shared/jobs/keepAlive.js` | `GET` the Backend's own `/ping` via `node-fetch` so the host does not idle (only when `RENDER_EXTERNAL_URL` is set); results ignored |
| Absence alerts | `node-cron`, every 5 minutes, 07:00 to 21:55 IST | `src/modules/attendance/jobs/absenceAlertScheduler.js` | Sends due parent alerts in the app, each claimed once |
| Account erasure | `node-cron` `0 3 * * *` IST | `src/modules/user/jobs/accountPurgeScheduler.js` | Erases accounts deleted more than 30 days ago |
| Board Sprint reconcile | `node-cron` `*/10 * * * *` | `src/modules/board-sprint/jobs/purchaseReconcile.js` | Settles open orders with the gateway and retries receipt emails |
| Demo school rebuild | `node-cron` `0 2 * * *` IST, and at startup if the demo is missing | `src/modules/demo/jobs/demoScheduler.js` | Rebuilds the public demo school |
| Question generation | Poll with an empty pool, prefetch threshold, admin trigger, or upload pre-warm | `questions.service.js` | Fire-and-forget promise per (chapter, type, difficulty) job; state in `QuestionGenerationJob` |
| Post-answer updates | After each `POST /user-answers/batch` | `progress.service.js` `_queueProgressUpdate` | Per-user promise chain: `applyAnswersToProgress`, `streakService.recordPractice`, `referralService.checkActivation` |
| Post-session update | `setImmediate` after `PATCH /sessions/:id/end` | `progress.service.js` | `streakService.recordPractice` |
| Notifications, owner emails | Fire-and-forget calls from challenge, referral, badge and class-link code | `notification.service.js`, `challenge.service.js`, `referral.service.js` | Never awaited by the request; failures are logged |
| Activity tracking | Every request that passes `auth` (throttled) | `src/shared/utils/activityTracker.js` | Upsert `UserActivityDay`, set `User.lastActiveAt`; throttle state is an in-memory map (capped at 50,000 users, then cleared) |
| Campaign send | `POST /campaign/:id/send` returns immediately | `campaign.controller.js`, `campaign.service.js` | Batched email sends, status `sending` then `sent` or `failed` |
| ApiLog flush | 2 s timer (unref'd) or 50 buffered entries; also on SIGTERM/SIGINT | `src/shared/utils/apiLogBuffer.js` | `ApiLog.insertMany` |
| Startup work | After `app.listen` and the DB connection | `index.js` | `ensureIndexes()` (background), study-hierarchy cache pre-warm, AI Service `/ping` |

The cron jobs start through side-effect imports at the top of `index.js`. There is no job queue or distributed lock; every running instance schedules its own copy.

## 12. Testing

| Item | Detail |
|---|---|
| Framework | Jest 30 in native ESM mode (`NODE_OPTIONS=--experimental-vm-modules`); no Jest config file at the repo root (defaults) |
| Layout | `src/modules/<module>/tests/*.test.js` and `src/shared/tests/`: 88 test files covering 26 of the 28 modules plus the shared layer |
| Route tests | The `*.routes.test.js` files and `userDataRoutes.test.js` mount the real router on a bare Express app listening on a random port, sign test JWTs and call it with `fetch`; controllers or services are mocked |
| No tests | `feedback`, `goal` |
| Mocking | `jest.unstable_mockModule` declared before `await import()` of the service; Mongoose models mocked by module path; `logger.js` disables file and Loki transports when `NODE_ENV=test` |
| Commands | `npm test` (all), `NODE_OPTIONS=--experimental-vm-modules npx jest path/to/file.test.js` (single file), `npm run lint`, `npm run lint:fix` |
| CI | GitHub Actions (`.github/workflows/ci.yml`): tests on pushes and pull requests to `main` and weekly; lint runs but does not block |
| Other | `edu-platform-tester/` is a separate TypeScript/Playwright project with its own `package.json` and Jest config |

More detail: [Testing](./development/testing.md).

## 13. Design constraints and known limitations

Runtime and scaling:

1. Single-process design. Background generation, campaign sends, queued post-answer progress updates and fire-and-forget notifications are in-memory promises; a restart loses them. Generation recovers through the heartbeat-based restart (a job with no heartbeat for 90 seconds is restarted by the next poll; 5 minutes for a job with none), the 30-minute takeover of a `processing` job, and the failed-job cooldown (2 minutes, then 6 hours after 3 failures in a row); a missed referral activation is settled later by the next answer, the referral screen or the daily job; campaigns stay in `sending` and cannot be re-sent through the API (`sendCampaign` rejects `sending`).
2. Per-instance in-memory state: rate-limit counters, the study-hierarchy cache, the shared cache when `REDIS_URL` is unset (leaderboards, AI insights, daily counters), the ApiLog buffer, the per-user progress queue and the activity-tracker throttle map. Running more than one instance would multiply effective rate limits, let caches diverge, allow concurrent progress updates for one user, and run each cron job once per instance (one-time notifications are deduplicated by their unique index; the badge sweep is not).
3. The global rate limiter is registered before `cors`, so a global 429 carries no CORS headers and browsers report it as a CORS failure (`index.js`).
4. `DBConnection()` runs inside the `app.listen` callback, so the port accepts traffic before MongoDB is connected; Mongoose buffers queries until then.
5. Graceful shutdown flushes API logs and closes the HTTP server but does not close the Mongo connection or wait for background tasks (10 s failsafe exit).
6. Each PDF/PNG render launches its own Chromium instance; there is no browser pool, only a limit of 2 concurrent renders.
7. Admin metrics run full aggregations on every request; the leaderboards are cached for 2 minutes (6.5).
8. Time zones are mixed: the badge sweep cron uses server local time while the notification cron is pinned to IST; streaks, daily challenges, activity days, notification grouping, the weekly leaderboard and the time-of-day badges use IST; the referral monthly cap uses UTC calendar months; the student dashboard's "today" stats use the IST day (`progress.service.js`).

Data integrity:

9. Leaderboards and mastery are derived from stored practice answers; quiz answers are graded on the server.
10. `StudentTopicProgress` is updated incrementally from each saved answer batch rather than recomputed, so it depends on each batch being applied exactly once (a restart between the save and the queued update loses that update).
11. `Session` stores `subject` and `chapter` as strings; the `chapterId` sent at creation is used for validation but not persisted, and `getLastIncompleteSession` selects `subjectId`/`chapterId` fields that are not in the schema.
12. `UserAnswer.difficulty` is lowercase (`easy`, `medium`, `hard`) while `Question`, `Session` and `QuestionGenerationJob` use capitalised values.
13. Chapter and account deletion do not cascade (6.6).
14. Question dedupe is exact after normalisation (lowercase, alphanumerics only); semantic near-duplicates are not detected.
15. Study-hierarchy cache entries are not invalidated on upload or delete (up to 5 minutes stale).

Defects present at this commit:

16. `goalService.recordProgress` has no callers, so `Goal.currentProgress` is never advanced on the server.
17. The `retry` query parameter of the batch endpoint is not used by `_handleNoQuestions`.

Integration and tooling:

18. No AI call is retried by the Backend.
19. `supporting.service.js` imports `googleSheets.js`, which loads its Google credentials synchronously at import time; the process cannot start without them.
20. Profile pictures are not uploaded anywhere (Cloudinary call commented out).
21. `npm test` uses POSIX inline environment syntax and needs a POSIX shell (Git Bash, WSL) on Windows.
22. `scripts/` is gitignored, so seed and maintenance scripts referenced in repo docs may not exist in a given checkout.
23. Joi validation does not cover every route; the rest rely on controller and service checks.

## 14. Related docs

- [System HLD](../reference/hld.md)
- [Backend Architecture](./architecture.md)
- [Database Schema](./reference/database-schema.md) (full field lists)
- [System Design Overview](./reference/system-design.md)
- [Module Reference](./development/module-reference.md)
- [API Reference](../reference/api-reference.md)
- [Integration (Backend and AI Service)](../reference/integration.md)
- [Authentication](./development/authentication.md)
- [Error Handling](./development/error-handling.md)
- [Testing](./development/testing.md)
- [Deployment](./development/deployment.md)

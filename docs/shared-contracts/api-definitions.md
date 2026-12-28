---
title: AskAide AI Platform — API Contracts
description: Canonical API contracts for the Backend and AI Service — endpoint catalog, auth model, token rules, and the shared response envelope.
sidebar_position: 560
---

# AskAide AI Platform — API Contracts

## Base URLs

| Environment | Backend (Express) | AI Service (FastAPI) |
|-------------|------------------|----------------------|
| **Local Development** | `http://localhost:4000/api/v1` | `http://localhost:8000/v1` |
| **Production** | `https://backend-6752.onrender.com/api/v1` (the frontend's `vite.config.ts` fallback; confirm the live URL with the team) | `https://ai-service.askaide.ai/v1` |

AI Service health/ops probes (`/ping`, `/health*`, `/metrics`) sit at the host root, outside `/v1`.

## Authentication

All protected endpoints require JWT token in **one** of:
- Cookie: `token=<jwt>`
- Header: `Authorization: Bearer <token>`
- Body: `{ token: "<jwt>" }`

### Role Guards

| Guard | Required `accountType` |
|-------|----------------------|
| `auth` (bare) | Any authenticated user |
| `isStudent` | `Student` |
| `isTeacher` | `Teacher` |
| `isPrincipal` | `Principal` |
| `isParent` | `Parent` |
| `isTeacherOrPrincipal` | `Teacher` or `Principal` |
| `isNormalUser` | `NormalUser` |

All role guards also allow `SuperAdmin`.

## Common Response Format

### Success
```json
{ "success": true, "message": "Success message", "data": { ... } }
```

### Error
```json
{ "success": false, "message": "Error message", "error": "..." }
```

### Validation Error
```json
{ "success": false, "message": "Validation failed", "error": { "errors": [{ "field": "name", "message": "Required" }] } }
```

## Authentication Methods

| Service | Method | Header |
|---------|--------|--------|
| **Backend** | JWT (Bearer token) | `Authorization: Bearer <jwt>` or Cookie `token=<jwt>` |
| **AI Service** | API Key | `x-api-key: <shared-secret>` |
| **AI Service** (skip) | Public | `/ping`, `/health`, `/health/live`, `/health/ready`, `/docs`, `/redoc` |

**Cookies (SEC-13, SEC-7).** Login, Google login, signup, demo login and `/authenticate/refresh` also set httpOnly cookies `aa_at` (access, path `/`) and `aa_rt` (refresh, path `/api/v1/authenticate`); `/authenticate/logout` clears them. The JSON body still carries `tokens`. Auth reads `Authorization: Bearer` first, else `aa_at`; `/authenticate/refresh` and `/logout` read `body.refreshToken` first, else `aa_rt` (`400 MISSING_REFRESH_TOKEN` if neither). A POST/PUT/PATCH/DELETE that has an auth cookie and no Authorization header must come from an allowed Origin/Referer, else `403 CSRF_ORIGIN`.

## Rate Limiting

| Scope | Limit |
|-------|-------|
| Backend Global | 500 req / 5 min per IP |
| Backend Login (`/login`, `/google`) | 10 req / 15 min |
| Backend Signup | 10 req / hour |
| Backend Password reset | 5 req / 15 min |
| AI Service | 200 req / 60s per IP (skip: `/ping`, `/health`) |

---

## 1. Backend API Endpoints (Express + MongoDB)

### 1.1 Authentication (`/api/v1/authenticate`)

| Method | Path | Auth | Body / Notes |
|--------|------|------|-------------|
| POST | `/login` | loginLimiter | `{ userName, password }` → `{ user, tokens: { accessToken, refreshToken, expiresIn } }` |
| POST | `/signup` | registerLimiter | `{ userName, name, email, password, confirmPassword, accountType?: 'Student' \| 'Teacher' (default `'Student'`), contactNumber?, referralCode?, acquisition?: UserAcquisition }` → `{ user, tokens, referral: ReferralAttribution \| null }`. `user.emailVerified` is `false` and a confirm link is emailed (AUTH-1; a mail failure never fails signup). Any other `accountType` → `400`; Principals are created by an admin, parents through the parent module. A bad/stale `referralCode` never fails signup; it just comes back `attributed: false`. |
| POST | `/google` | loginLimiter | `{ idToken, referralCode?, acquisition?: UserAcquisition, accountType?: 'Student' \| 'Teacher' }` (Google ID token) → `{ user, tokens, isNewUser, referral: ReferralAttribution \| null }`. Verifies the token with Google, then **finds by googleId**, else **links by email**, else **auto-creates a `Student`**. `referralCode`/`acquisition` are used only when this call creates the account. |
| POST | `/refresh` | none | `{ refreshToken }` → `{ tokens: { accessToken, refreshToken, expiresIn } }` |
| POST | `/logout` | none | `{ refreshToken }` → revokes token |
| POST | `/changepassword` | auth | `{ oldPassword, newPassword, confirmPassword }` — revokes all refresh tokens |
| POST | `/reset-password-token` | resetLimiter | `{ email }` |
| POST | `/reset-password` | resetLimiter | `{ token, password, confirmPassword }` — revokes all refresh tokens |
| POST | `/verify-email` | none | `{ email, otp }` — OTP TTL: 5 min |
| POST | `/verify-email-link` | verifyLimiter | AUTH-1: `{ token }` (64 hex, from the signup email's `/verify-email/:token` link; single use, 7 days) → `{ verified: true }`; `400 VERIFY_LINK_INVALID` when expired or already used |
| POST | `/resend-verification` | auth, 3/hour | AUTH-1: new link to the signed-in user → `{ sent: true }`, or `{ alreadyVerified: true }` unless `user.emailVerified === false` |

**Token model:**
- `accessToken`: short-lived JWT (2h expiry), sent as `Authorization: Bearer` header
- `refreshToken`: long-lived JWT (30d expiry), stored hashed in MongoDB, used only to get new access tokens
- Token rotation: each `/refresh` call invalidates the old refresh token and issues a new one
- Max 10 active refresh tokens per user (multi-device support)
- Password change/reset revokes all refresh tokens, forcing re-login on all devices

### 1.2 Profile (`/api/v1/profile`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/details` | auth | Current user profile (includes `studyClass` for students without a school once they have practised) |
| PUT | `/update` | auth | Update fields |
| PUT | `/name` | auth | `{ name }` (2–100 chars) → `{ name }`. No verification |
| PUT | `/study-class` | auth, blockDemo | `{ classId }` (Class 6–12) → `{ saved, studyClass: UserStudyClass \| null }`. The class picked in the first-run wizard. Students without a school only (else `403 NOT_ALLOWED`); `400 INVALID_CLASS` for Nursery–5 or an unknown id. Saved (`source: 'wizard'`) only while the account has no `studyClass`; otherwise `saved: false` and nothing changes. The first practice session replaces it. |
| POST | `/email/request-change` | auth | `{ email }` → `{ newEmail, expiresInMinutes: 10 }`. Emails a 6-digit code to the NEW address; account unchanged. 400 same email · 409 taken · 429 within 60 s of last code · 502 send failed |
| POST | `/email/confirm-change` | auth | `{ code }` (6 digits) → `{ email }`. Switches the login email and notifies the old address. 400 wrong (with tries left) / expired · 409 taken meanwhile · 429 after 5 wrong codes |
| DELETE | `/delete` | auth | Delete account |
| PUT | `/display-picture` | auth | Multipart upload |
| DELETE | `/display-picture` | auth | Remove photo |
| GET | `/public/:userId` | none | Public profile view |

### 1.3 Content - Classes (`/api/v1/classes`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/` | auth | Practice classes only (6th–12th) by default. `?schoolOnly=include` also returns the school-only classes Nursery, LKG, UKG, 1st–5th (grades −2..5, `schoolOnly: true`) — for school setup screens (SuperAdmin → Sections). Sorted by grade. |

School-only classes (Nursery–5th) exist for the school office (sections, student import, fees, attendance, timetable, gradebook/report cards, TC, parent School card) and never appear in practice: `/study/configuration`, `/study/filter`, the public chapter preview, teacher join links (`400 SCHOOL_ONLY_CLASS`) and chapter upload (`400 SCHOOL_ONLY_CLASS`). Student import accepts `Nursery`/`Nur`, `LKG`/`L.K.G.`/`Lower KG`, `UKG`/`U.K.G.`/`Upper KG`, Roman `I`–`XII` and `1`–`12`; plain `KG` is ambiguous and is reported as a failed row.

### 1.4 Content - Subjects (`/api/v1/subjects`)

| Method | Path | Auth |
|--------|------|------|
| GET | `/` | auth |
| GET | `/class/:classId` | auth |

### 1.5 Content - Chapters (`/api/v1/chapters`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| POST | `/` | auth, isTeacher | Create chapter |
| POST | `/create-with-pdf` | auth, isTeacher | Multipart: pdf + metadata — auto-triggers AI RAG upload |
| POST | `/check-rag-status` | auth | Body: `{ classId, subjectId, chapterIds }` — checks if AI has RAG data |
| GET | `/class/:classId/subject/:subjectId` | none | Chapters with topics |
| DELETE | `/` | auth, isTeacher | Body: `{ classId, subjectId, chapterIds }` — also calls AI Service `/v1/delete-document` |

### 1.6 Content - Topics (`/api/v1/topic`)

| Method | Path | Auth |
|--------|------|------|
| POST | `/` | auth, isTeacher |
| GET | `/get-topics-by-chapter/:chapterId` | auth |
| POST | `/create-topic-mapping` | auth, isTeacher |

### 1.7 Study (`/api/v1/study`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/configuration` | none | Optional `?classIds=`. Each chapter in the returned class→subject→chapter tree carries `isStartable: boolean` (true only once the chapter has topics AND has finished RAG indexing) — clients must not let the user start a chapter where this is `false`. |
| GET | `/filter` | auth | |

### 1.8 Questions (`/api/v1/questions`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| POST | `/` | auth, isTeacher | Create question |
| GET | `/chapter/:chapterId` | auth | All questions for chapter |
| GET | `/chapter/:chapterId/type/:questionType` | auth | Filtered by type |
| GET | `/chapter/:chapterId/type/:questionType/difficulty/:difficulty` | auth | Filtered by type + difficulty |
| GET | `/batch/chapter/:chapterId/type/:questionType/difficulty/:difficulty/session/:sessionId` | auth | Batched — calls AI if not enough in DB; see response details below |
| GET | `/public-batch/chapter/:chapterId` | none | Public (Try Now) |

**Batch response** (`GET /batch/…`) — wrapped in standard `ApiResponse` envelope:
```json
{
  "success": true,
  "message": "Questions batch fetched successfully",
  "data": {
    "data": [ /* Question[] */ ],
    "status": "generating"   // "generating" | "failed" | "mastered"
  }
}
```

| `status` value | Meaning |
|-------|---------|
| `generating` | A job is in flight or will start; client should poll again (no blocking). |
| `failed` | The last generation attempt errored; client may retry with `?retry=true`. |
| `mastered` | The selection is content-complete (endless practice exhausted); terminal — celebrate and offer next chapter. |

### 1.9 Sessions (`/api/v1/sessions`)

| Method | Path | Notes |
|--------|------|-------|
| POST | `/` | Create session. For a Student without a school it then updates `user.studyClass` in the background (the class practised most in their last 10 sessions; a failure never fails the session). |
| DELETE | `/` | Admin |
| GET | `/user/:userId` | A user's sessions, newest first, paginated. Optional `period=today`, `week` or `month` (IST calendar days: today; the last 7 days incl. today; the last 30) and `answered=1` (drop zero-question sessions); `pagination.totalItems` counts the same filtered rows. |
| PATCH | `/:id/end` | End with score |
| GET | `/:id` | Get session |
| GET | `/last-incomplete/:userId` | Resume |

### 1.10 User Answers (`/api/v1/user-answers`)

| Method | Path | Notes |
|--------|------|-------|
| POST | `/batch` | Submit all answers |
| GET | `/session/:sessionId` | Get answers |
| GET | `/user/:userId` | User's answers |

### 1.11 Topic Progress (`/api/v1/topic-progress`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/progress/chapter/:chapterId` | `auth` | userId from JWT. Response includes `isStartable: boolean` (topics exist AND RAG-indexed) for the requested chapter. |
| GET | `/progress/subject/:subjectId` | `auth` | userId from JWT. Each entry in `data.chapters[]` includes `isStartable: boolean` — the frontend gates the "Start Learning" CTA (`ChapterList.jsx`, `StudyConfig.jsx`) on this flag the same way it already gates chapter selection on `/study/configuration`'s `isStartable`. |
| GET | `/ai-insights/chapter/:chapterId` | `auth` | Proxies to AI Service `/v1/ai-insights/chapter`. **Cached** until the student's progress in that chapter changes (max 1 day); header `X-Insight-Cache: hit \| miss \| stale`. Daily fresh-insight limit per user (`AI_INSIGHTS_DAILY_LIMIT`, default 20, shared with subject): past it the last insight is returned (`stale`), or `429 AI_DAILY_LIMIT` |
| GET | `/ai-insights/subject/:subjectId` | `auth` | Proxies to AI Service `/v1/ai-insights/subject`; cached and limited like chapter |
| GET | `/mastery-summary` | `auth` | userId from JWT |
| GET | `/teacher/class-insights` | `auth` + `isTeacher` | teacherId from JWT. Cached 3 h per teacher + subject; daily limit `AI_TEACHER_INSIGHTS_DAILY_LIMIT` (default 30), `429 AI_DAILY_LIMIT` |

### 1.12 Progress Dashboard (`/api/v1/progress`)

| Method | Path |
|--------|------|
| GET | `/user/:userId` |

### 1.13 Streaks (`/api/v1/streaks`)

| Method | Path |
|--------|------|
| GET | `/:userId` |
| POST | `/:userId/use-freeze` |

### 1.14 Daily Challenge (`/api/v1/daily-challenge`)

| Method | Path | Notes |
|--------|------|-------|
| GET | `/:userId` | Today's challenge (generated on first call; MCQs only). Correct answers hidden until completed. |
| POST | `/:userId/complete` | `{ answers: [{ questionId, selectedOption, timeSpent? }] }`. **Scored on the server** against the challenge's own questions (a client `isCorrect` is ignored); one answer per question, others dropped. 400 `NO_VALID_ANSWERS`, 404 `NO_DAILY_CHALLENGE`. Completing twice returns the first result. |
| GET | `/:userId/history` | |

### 1.15 Session Feedback (`/api/v1/session-feedback`)

| Method | Path | Notes |
|--------|------|-------|
| POST | `/reaction` | `{ userId, sessionId, reaction, comment? }` |
| POST | `/nps` | NPS score (0-10) |
| GET | `/nps/check/:userId` | Check eligibility |
| GET | `/stats` | |
| GET | `/nps/stats` | |

### 1.16 Inline Feedback (`/api/v1/inline-feedback`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| POST | `/` | Auth | `{ feature, reaction, context? }` — rate-limited 10/min |
| GET | `/sentiment/:feature` | Teacher/Principal | |
| GET | `/sentiment` | SuperAdmin | All features |

### 1.17 Behavioral Prompt (`/api/v1/behavioral-prompt`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/check` | Auth | Returns `{ shouldPrompt, signalScore, reason }` |
| POST | `/dismiss` | Auth | Records prompt dismissal |
| GET | `/trend/:userId` | Auth | Satisfaction trend |

### 1.18 Suggestions / Feature Requests (`/api/v1/suggestions`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| POST | `/` | Auth | `{ title, description, category }` |
| POST | `/:id/upvote` | Auth | Toggle upvote |
| GET | `/` | Auth | Paginated, filterable by `?status=&category=`. `?includeHidden=true` returns moderated (hidden) suggestions too — honoured for SuperAdmin only, silently ignored for everyone else. `isHidden` is stripped from the response unless `includeHidden` applied. |
| GET | `/mine` | Auth | User's own suggestions |
| GET | `/recently-shipped` | Auth | Last 30 days — includes `upvotedByMe`, `submittedByMe` flags |
| GET | `/user-impact` | Auth | Returns `{ suggestionsShipped, upvotesShipped }` |
| PUT | `/:id/respond` | SuperAdmin | `{ status, response? }` — `status` must be a valid `SuggestionStatus` |
| PUT | `/:id/hide` | SuperAdmin | Soft delete — sets `isHidden: true`, removing it from the public board |
| PUT | `/:id/unhide` | SuperAdmin | Restores a hidden suggestion (`isHidden: false`) |

### 1.19 Badges (`/api/v1/badges`)

| Method | Path |
|--------|------|
| GET | `/:userId` |
| POST | `/check` |

### 1.20 Quiz (`/api/v1/quiz`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| GET | `/questions/search` | auth | Question bank search. Query: `classId` and `subjectId` required; `chapterIds` (comma-separated) optional, none = every chapter of the subject |
| GET | `/student/available` | auth | |
| GET | `/student/history` | auth | |
| POST | `/:quizId/start` | auth | |
| POST | `/attempt/:attemptId/answer` | auth | |
| POST | `/attempt/:attemptId/submit` | auth | |
| GET | `/attempt/:attemptId/result` | auth | |
| GET | `/teacher/:teacherId` | auth, owner or SuperAdmin | `TeacherQuizList` `{ quizzes, counts, pagination }`. Each row has `effectiveStatus` (a published quiz past its deadline reads `closed`; nothing is stored). `?status=` filters on the effective status, and `counts` `{ total, draft, published, closed }` is for the whole list (ignores the status filter and the page). |
| POST | `/` | auth | Create |
| GET | `/:quizId` | auth | |
| PUT | `/:quizId` | auth | |
| DELETE | `/:quizId` | auth | |
| POST | `/:quizId/publish` | auth | |
| POST | `/:quizId/close` | auth | |
| POST | `/:quizId/clone` | auth | |
| GET | `/:quizId/analytics` | auth | |
| GET | `/:quizId/students` | auth + `isTeacher`, quiz owner only (else `403 ACCESS_DENIED`) | Homework status: `QuizStudentsResponse` — every student the quiz is for (same roster as `analytics.totalStudentsAssigned`, minus students who left school), each `done` / `in_progress` / `not_done` / `never_logged_in`, best score, `tooFast` hint, `remindedAt`, and `parentPhone` for students who are not done. Standard `{ success, message, data }` envelope |
| POST | `/:quizId/remind` | auth + `isTeacher`, owner only; empty body | `QuizRemindResult` `{ reminded, alreadyReminded }`. One `homework_reminder` in-app notification per `not_done` / `in_progress` student (`once` per student per quiz, so a second tap adds nothing). `400 QUIZ_NOT_AVAILABLE` unless published, `400 DEADLINE_PASSED`. A demo-school teacher gets the counts and nothing is written |
| PATCH | `/:quizId/deadline` | auth + `isTeacher`, owner only; body `{ deadline }` (ISO) | `QuizDeadlineResult` `{ quizId, deadline }`. Published quiz with a deadline only; the new deadline must be in the future and later than the current one (`400 NO_DEADLINE` / `DEADLINE_IN_PAST` / `DEADLINE_NOT_LATER`); one atomic update, `409 CONFLICT` if the quiz changed meanwhile. Late attempts are never accepted (answers can be revealed at the deadline), so extending is how a teacher gives more time |
| POST | `/:quizId/questions` | auth | Add question |
| DELETE | `/:quizId/questions/:questionId` | auth | |
| PUT | `/:quizId/questions/reorder` | auth | |

### 1.21 Question Paper (`/api/v1/question-paper`)

| Method | Path | Auth |
|--------|------|------|
| POST | `/` | auth |
| POST | `/public/generate` | none (lead magnet), 20 / hour per network |
| POST | `/public/swap` | none, 150 / hour per network |
| POST | `/swap` | auth, 150 / hour per network |
| POST | `/public/availability` | none, shares the swap limit |
| GET | `/history` | auth |
| GET | `/:paperId/preview` | auth, owner or SuperAdmin (404 otherwise) |
| GET | `/:paperId/pdf` | auth, owner or SuperAdmin (404 otherwise) |
| PUT | `/:paperId` | auth, owner or SuperAdmin |
| DELETE | `/:paperId` | auth |

- `/public/generate` accepts `config.typeCounts` (`PublicPaperTypeCounts`, max 30 questions) and returns the paper with `questions` (in paper order) and `notes` (shortfall messages). Old clients may still send `totalQuestions` + `difficultyMix` (capped at 30). The PDF/Word files are built in the browser; the server no longer renders a PDF for free papers.
- `/swap` and `/public/swap` take a `PaperSwapRequest` and return one question of the same type from the same chapters (same difficulty first), or 404 `NO_MORE_QUESTIONS`.
- `PUT /:paperId` takes a `QuestionPaperUpdateRequest`; the server recomputes `totalMarks` and `questionIds` from `items`.
- Written question types (`assertion`, `short2`, `short3`, `long5`, `case`, 2026-10-18) come from MongoDB `paperquestions` (`PaperQuestion`), never from the student practice bank, and only once a person has set them `live`. `typeCounts` may ask for them; they are never topped up from another type. `/public/availability` (`{ chapterIds }` → `PaperAvailability`) tells the generator which written types the chosen chapters have. They are written offline per chapter by ai-service `scripts/generate_paper_questions.py` (writer model + a different checker model), not through any HTTP endpoint.

### 1.22 Teacher (`/api/v1/teacher`)

| Method | Path | Auth |
|--------|------|------|
| POST | `/` | auth, isPrincipal |
| GET | `/get-all` | auth, isPrincipal |

### 1.23 Teacher-Students (`/api/v1/teacher-students`)

| Method | Path | Auth |
|--------|------|------|
| POST | `/bulk` | auth, isTeacherOrPrincipal |
| GET | `/` | auth, isTeacherOrPrincipal |

### 1.24 Teacher Dashboard (`/api/v1/teacher-dashboard`)

All require `auth, isTeacher` (applied at router level).

| Method | Path |
|--------|------|
| GET | `/:teacherId/my-assignments` | Optional `includeLinks=1` also lists the classes of the teacher's active class join links (0 students until someone joins), for teachers with no admin assignment. |
| GET | `/:teacherId/subject/:subjectId/dashboard` |
| GET | `/:teacherId/subject/:subjectId/students` |
| GET | `/:teacherId/subject/:subjectId/chapter/:chapterId/analytics` |
| GET | `/:teacherId/student/:studentId/subject/:subjectId/progress` |
| GET | `/:teacherId/subject/:subjectId/weak-topics` |
| GET | `/:teacherId/subject/:subjectId/activity` |

### 1.25 School (`/api/v1/school`)

| Method | Path |
|--------|------|
| POST | `/` |
| GET | `/` |
| GET | `/:id` |
| PUT | `/:id` |
| PATCH | `/:id/academic` — `{ currentAcademicYear?: "2026-27" \| null, mediums?: Medium[] }` (Principal own school / SuperAdmin) → `School`. `400 BAD_ACADEMIC_YEAR` / `BAD_MEDIUM` / `MISSING_FIELDS`, `403 NOT_YOUR_SCHOOL`. SCH-16 |

**Academic year (SCH-16):** every school-ops `academicYear` (fee structures, invoices, exam plans, timetable versions, TCs, and the `?academicYear=` list filters) is two consecutive years. Any of `2026-27`, `2026–27`, `2026/27`, `2026-2027` is accepted and stored as `2026-27`; anything else → 400 "academicYear must be two consecutive years, like 2026-27".

### 1.26 Sections (`/api/v1/sections`)

| Method | Path |
|--------|------|
| POST | `/` |
| POST | `/bulk` |
| GET | `/school/:schoolId` |
| GET | `/school/:schoolId/class/:classId` |
| GET | `/:sectionId` |
| PUT | `/:sectionId` — `{ name?, isActive?, medium?: Medium \| null, classTeacherId?: string \| null }` (`400 BAD_MEDIUM`, `400 NOT_A_SCHOOL_TEACHER`) |

**Who writes a section's attendance and marks (SCH-13):** Principal/SuperAdmin always; the section's class teacher always. `POST /attendance/days/mark`: once a class teacher is set, only they. `POST /attendance/periods/mark`: also a teacher in the section's live (published) timetable, or that day's substitute. `POST /gradebook/marks`: also the teacher timetabled for that subject in that section. A section with no class teacher and nothing timetabled stays open to every teacher of the school. Refusal → `403 NOT_SECTION_TEACHER` with a message naming who can.
| DELETE | `/:sectionId` |

### 1.27 Student (`/api/v1/student`)

| Method | Path |
|--------|------|
| POST | `/create` |
| GET | `/get-all` |

### 1.28 Other

| Module | Path | Endpoints |
|--------|------|-----------|
| Leaderboard | `/api/v1/leaderboard` | `GET /` → top 10 of **this week** (from Monday 00:00 IST) `{ userId, name (first name), totalScore, totalQuestions, accuracy }[]`, `GET /subject/:subjectId` (all-time) |
| Feedback | `/api/v1/feedback` | `POST /` (public, optional auth; 10 an hour per signed-in user, 5 an hour per IP for guests) body `{ name, email?, feedback, source?: public_link\|in_app\|question_report, category?: wrong_question\|app_problem\|hard_to_understand\|idea, context?: { path, questionId, sessionId, version, device, error } (short strings; `device` is a summary like "Android Chrome 126, 390x844", `error` a message only, no stack), replyNumber?: 10-digit mobile (stored for Teacher and Principal accounts only, ignored for others; 400 `INVALID_PHONE` if malformed), website? (honeypot) }`; `GET /admin` (`?status=&source=&category=&page=&limit=`), `PATCH /admin/:id` body `{ status?: new\|in_progress\|resolved\|archived, adminNote?, notify?: { message?: ≤300 chars, link?: AskAide path starting with / } }` (`notify` only with `status: 'resolved'`; tells the sender in their bell, and on their phone if they turned alerts on, that the report was fixed: one `feedback_resolved` notification per report, sent at most once, only to the account stored on the report; a report with no account is not notified. `400 NOTIFY_NEEDS_RESOLVED` / `MESSAGE_TOO_LONG` / `INVALID_LINK`, nothing saved on those. Response is the report plus `notified: boolean`, and `notifiedAt` once sent), `DELETE /admin/:id` (permanent; 400 bad id, 404 not found) (admin routes SuperAdmin) |
| API Logs | `/api/v1/logs` | `GET /`, `DELETE /`, `GET /stats` |
| Stats | `/api/v1/stats` | `GET /public` |
| Admin Metrics | `/api/v1/admin/metrics` | `GET /overview` (now also `demoSchools`), `GET /users`, `GET /content`, `GET /engagement`, `GET /question-jobs` (each `recentFailures[]` row has `_id`, `failedAttempts`), `POST /question-jobs/:id/retry` (409 `JOB_NOT_RETRYABLE` + reason if running / not failed / chapter has no topics), `POST /question-jobs/retry-failed` body `{limit<=10}` → `{started, skipped, remainingFailed}`, `GET /new-users`, `GET /feedback-insights` (all SuperAdmin) |
| AI System (LLM) | `/api/v1/admin/system/llm` | `GET /status` → `LlmStatus`, `GET /models?provider=&freeOnly=` → `LlmModelList`, `POST /test` `LlmTestRequest` → `LlmTestResult`, `POST /active` `{ provider, model }` → `LlmSwitchResult` (switches the live model instantly if the checks pass), `POST /reset` → `LlmSwitchResult` (back to env default), `POST /features/:feature` `{ provider?, model?, temperature? }` → `LlmFeatureSwitchResult` (gives one feature its own model and/or temperature if the checks pass), `POST /features/:feature/reset` → `LlmFeatureSwitchResult` (feature follows the live model again) (all SuperAdmin; `/test` 10/min, `/active`+`/reset` 5 per 10 min, `/features/*` 20 per 10 min; proxies the ai-service `/v1/admin/llm/*`) |
| Referral | `/api/v1/referral` | `GET /my-code` (auth) → `ReferralSummary`, `POST /redeem/:code` (auth; new accounts only, same rules as signup), `POST /rewards/practice-paper` `{ chapterId }` (auth) → `PracticePaperRedeemResult` (201; spends one credit, `400 NO_CREDITS` when none; credit refunded if the paper can't be made). Rewards are given when the referred friend has answered **3** questions, not at signup: both sides get +1 `paperCredits` and +1 `streakFreezes.bonus`; max 10 rewarded friends per referrer per month. |
| Teacher class links | `/api/v1/teacher-classes` | `POST /` `{ classId, subjectId, sectionName?, expectedStudents? }` (isTeacher) → `ClassLinkSummary` (201; reuses the active link for the same class/subject/section; a teacher with no school gets a private `kind: 'independent'` School first), `GET /mine` (isTeacher) → `MyClassLinks`, `PATCH /:id` `{ active }` (isTeacher, own links), `GET /:id/report` (isTeacher) → `ClassReport` (`403 REPORT_LOCKED` below 10 practised), `GET /certificate` (isTeacher) → `TeacherCertificate` (`403 CERTIFICATE_LOCKED` below 25 practised), `GET /join/:code` (public, 120/10 min) → `ClassLinkPublic`, `POST /join/:code` (auth, students only else `403 ONLY_STUDENTS`; `410 LINK_INACTIVE`) → `ClassJoinResult`. Joining creates a normal `TeacherStudent` row (`joinedVia` = the link) so the student appears in every `/teacher-dashboard` view; the student's `schoolId` is left unset so their practice stays unrestricted. |
| Challenges | `/api/v1/challenges` | `POST /` `{ sessionId }` (auth) → `ChallengeSummary` (201; one per session, needs ≥3 MCQ answers else `400 NOT_ENOUGH_QUESTIONS`), `GET /mine` (auth) → `MyChallenge[]`, `GET /:code` (public, optional auth, 120/10 min) → `PublicChallenge` (no answers), `POST /:code/attempts` `{ name?, answers: { questionId, selected }[] }` (public, optional auth, 20/10 min) → `ChallengeAttemptResult` (201; scored server-side; guests get a single-use `claimToken`; owner → `400 OWN_CHALLENGE`), `POST /attempts/:attemptId/claim` `{ claimToken }` (auth) → `ChallengeClaimResult` (links a guest play to the account and credits the owner as referrer if the account is new; the play's answers count towards the referral gift, so `gift` can come back already unlocked), `GET /:code/review` (auth; owner or a player, else `403 PLAY_FIRST`) → `ChallengeReview` |
| Notifications | `/api/v1/notifications` | All auth, any role. `GET /` `?before=<nextCursor>&limit=` (≤50, default 20) → `NotificationList` (newest first by `lastAt`), `GET /unread-count` → `{ unread }` (the bell polls this every 60 s while the tab is visible), `POST /read` `{ ids }` or `{ all: true }` → `NotificationReadResult`. Rows are written by the backend on challenge plays, referral joins/gifts, badges, class-link joins, a teacher's homework reminder (`homework_reminder`, `POST /quiz/:quizId/remind`), SuperAdmin announcements (`announcement`, below), a SuperAdmin marking a student's report resolved (`feedback_resolved`, `PATCH /feedback/admin/:id`) a child marked absent / half-day in the day register (`child_absent`, to each linked parent; `child_absent_corrected` when the register is fixed after it went out; both push with priority: not counted in the daily cap, still not at night) and a daily 5 pm IST job (gift reminders, teacher milestones); one-time events never repeat; rows expire 60 days after their last event. **Phone push:** `GET /push/key` → `PushKeyResult` (`publicKey` null = push off: VAPID env vars unset), `POST /push/subscribe` `PushSubscribeRequest` → `{ subscribed: true }` (endpoint must be a browser push service, else `400 BAD_PUSH_ENDPOINT`; the same device moves to the account that subscribes last; at most 10 devices per account), `POST /push/unsubscribe` `{ endpoint }` → `{ removed }` (the frontend calls it on logout). A brand-new bell row of any type except `badge_earned` also pushes `PushPayload` to the user's devices: at most 3 a day per device, none 9:30 pm–7 am IST; devices answering 404/410 are deleted. |
| Announcements | `/api/v1/announcements` | All `auth` + `isSuperAdmin`. Puts a SuperAdmin message into the bell of every active, non-demo user with the chosen roles (optionally one school), **or of named users only** (`userIds`, 1–50; exactly one of `roles` / `userIds`, a blank list never falls back to a role send); users see it as a bell row (`announcement`, icon 📢) and the toast next time the app is open; devices with phone alerts on also get a push right after the send (not capped, not held for quiet hours; `AdminAnnouncement.pushedCount` records how many; withdrawing can't recall a shown push). `POST /audience` `AnnouncementAudienceRequest` → `{ count }`. `POST /users/lookup` `{ emails }` → `AnnouncementLookupResult` (unknown/inactive/demo emails come back in `missing`); `GET /users/search?q=` → `AnnouncementUserSearch` (picker, top 8). `POST /` `SendAnnouncementRequest` → `AdminAnnouncement` (201): one bell row per user (groupKey = announcement id, written 1000 per batch); `status: 'failed'` with a partial `sentCount` if it stopped partway; the same `requestId` twice → `409 DUPLICATE_ANNOUNCEMENT`. `link` must be an in-app path (single leading `/`). `GET /` `?page=&limit=` (≤50) → `AnnouncementList` (newest first, with `readCount`). `DELETE /:id` → `AnnouncementWithdrawResult`: deletes its bell rows everywhere and keeps the record as `withdrawn`; `409 ALREADY_WITHDRAWN`, `409 STILL_SENDING` (for 10 min after a send starts). |
| Goals | `/api/v1/goals` | `GET /` (auth), `PUT /` (auth) |

### 1.29 Health

| Method | Path |
|--------|------|
| GET | `/ping` |

### 1.30 AI Assistant (`/api/v1/ai-assistant`)

| Method | Path | Auth | Notes |
|--------|------|------|-------|
| POST | `/` | auth, isTeacher | Process AI agent request — returns `generationId` in response |
| POST | `/continue` | auth, isTeacher | Continue clarification session — returns `generationId` in response |
| GET | `/classes` | auth, isTeacher | Get teacher's accessible classes |
| GET | `/tasks` | auth, isTeacher | Get available AI tasks |
| GET | `/health` | auth, isTeacher | Check AI service health |
| GET | `/export/:generationId` | auth, isTeacher | Download generation content as PDF blob |

**Response envelope** (POST `/`, POST `/continue`):
```json
{
  "success": true,
  "message": "Content generated successfully",
  "data": {
    "needsClarification": false,
    "content": { "questions": [...], "paper": {...}, ... },
    "metadata": { "task_type": "quiz", "difficulty_used": "Medium", ... },
    "taskType": "quiz",
    "generationId": "abc123def456"
  }
}
```

**A message that isn't a request** ("thanks", abuse, gibberish, off-topic) is answered before any chapter lookup, with no content, session or form — HTTP 200, the reply in `message`:
```json
{ "success": true, "message": "You're welcome! …", "data": { "needsClarification": false, "replyOnly": true, "messageKind": "thanks" } }
```
The AI service sends `{ success: false, needs_clarification: false, reply_only: true, message_kind, ai_message, error }` (`error` repeats `ai_message` for older callers); `/v1/ai-agent/stream` streams the same text as `chunk`s.

---

## 2. AI Service Endpoints (FastAPI + Qdrant)

Host: `http://localhost:8000` (dev) / `https://ai-service.askaide.ai` (prod)
Auth: All endpoints require `x-api-key` header (except `/ping`, `/health`, `/health/live`, `/health/ready`, `/docs`, `/redoc`)

**Versioning:** all business endpoints are served under the `/v1` prefix. There are **no unversioned mirrors** — an unversioned business path returns `404`. Only the health/ops endpoints in the second table below are unversioned. New endpoints go under `/v1`.

### 2.1 Versioned Endpoints (`/v1`)

| Method | Path | Request | Response | Notes |
|--------|------|---------|----------|-------|
| POST | `/v1/upload-document` | Multipart: `file` + `class_id`, `chapter_id`, `subject_id` | `202` + `UploadStatusResponse` | Async — returns immediately; poll `/v1/upload-status/{task_id}` for result. Max file: 10 MB |
| GET | `/v1/upload-status/{task_id}` | Path param | `UploadStatusResponse` | Poll upload task status; `status` is `queued`, `processing`, `completed`, or `failed` |
| POST | `/v1/delete-document` | `{ class_id, chapter_id, subject_id }` | `DocumentDeleteResponse` | Removes from Qdrant |
| POST | `/v1/search-document` | `{ class_id, chapter_id, subject_id }` | `DocumentSearchResponse` | Check existence |
| POST | `/v1/search-documents/batch` | `[{ class_id, subject_id, chapter_id }]` | `BatchDocumentSearchResponse` — `{ results: [{ found, metadata }] }` | Batch check multiple chapters |
| POST | `/v1/query` | `{ query, class_id, subject_id, chapter_ids, stream? }` | `QueryResponse` | RAG semantic search |
| POST | `/v1/generate-questions` | `{ class_id, subject_id, chapter_id, topics, n, type, is_distinct?, difficulty?, max_retries? }` | `GenerateQuestionsResponse` | AI question gen (`max_retries` caps LLM attempts for latency-sensitive first-batch calls) |
| POST | `/v1/regenerate-topics` | `{ class_id, subject_id, chapter_id }` | `202` + `{ task_id }` | Async topic regeneration from Qdrant chunks |
| POST | `/v1/sync-chapter-topics` | `{ chapter_id }` | `SyncChapterTopicsResponse` | Sync Qdrant→MongoDB topics |
| GET | `/v1/ai-insights/chapter` | Query: `chapter_id`, `user_id` | `{ insight: string }` | Student progress analysis |
| GET | `/v1/ai-insights/subject` | Query: `subject_id`, `user_id` | `{ insight: string }` | Subject-level analysis |
| GET | `/v1/ai-insights/teacher/class` | Query: `class_id`, `teacher_id` | `AITeacherClassInsightResponse` | Teacher class-level analysis |
| POST | `/v1/ai-agent` | `{ teacher_id, prompt, responses?, session_id?, class_id?, subject_id?, chapter_id? }` | `AgentResponse` (contains `generation_id`) | AI content generation (quiz, paper, notes, etc.) |
| POST | `/v1/ai-agent/stream` | `{ teacher_id, prompt, responses?, session_id?, class_id?, subject_id?, chapter_id? }` | SSE stream | Streaming version (SSE, token-by-token) |
| POST | `/v1/ai-agent/modify` | `{ teacher_id, generation_id, difficulty?, num_questions?, question_type?, sections?, duration_minutes? }` | `AgentResponse` | Modify existing generation — re-executes with merged params |
| GET | `/v1/ai-agent/chapters` | Query: `teacher_id`, `subject_id?` | `{ chapters: [...] }` | Teacher's chapters with topics, RAG status, class/subject info |
| GET | `/v1/ai-agent/classes` | Query: `teacher_id` | `{ classes: [] }` | Teacher's accessible classes |
| GET | `/v1/ai-agent/tasks` | — | `{ tasks: [] }` | Available AI tasks |
| GET | `/v1/ai-agent/history` | Query: `teacher_id`, `limit?`, `offset?` | `{ generations: [...] }` | Past generations, newest first |
| GET | `/v1/ai-agent/generation/{generation_id}` | Path param | `{ generation: { ... } }` | Single generation by ID |
| GET | `/v1/ai-agent/health` | — | `{ status: "healthy" }` | AI Agent health (requires `x-api-key` — it is versioned, not a public probe) |
| POST | `/v1/conversations` | `{ user_id, title? }` | `{ conversation_id }` | Create conversation |
| GET | `/v1/conversations` | Query: `user_id`, `limit?` | `{ conversations: [] }` | List conversations |
| GET | `/v1/conversations/{id}/messages` | Query: `user_id` | `{ messages: [] }` | Get messages |
| POST | `/v1/conversations/{id}/messages` | Query: `user_id`, `role`, `content` | `{ message: {...} }` | Add message |
| DELETE | `/v1/conversations/{id}` | Query: `user_id` | `{ deleted: true }` | Delete conversation |
| POST | `/v1/teacher/create-quiz` | `TeacherQuizRequest` — `{ teacher_id, prompt }` | `TeacherQuizResponse` | Legacy quiz entry point; delegates to the AI Agent internally |
| GET | `/v1/teacher/classes` | Query: `teacher_id` | `{ success, classes: [] }` | Legacy — prefer `/v1/ai-agent/classes` |
| GET | `/v1/admin/llm/status` | — | `LlmStatus` | Live provider/model and where it came from (`database` / `env`), env default, recent switches, start time, commit, per-provider key configured flag (never the key) |
| POST | `/v1/admin/llm/test` | `LlmTestRequest` — `{ provider?, model?, temperature?, feature? }` | `LlmTestResult` | Plain / JSON / question checks; empty body tests the live model (with `feature`: what that feature runs now); `temperature` runs the checks at that temperature. `400` unknown provider or key not configured, `504` past `LLM_TEST_TIMEOUT` (90s). Never changes anything |
| POST | `/v1/admin/llm/active` | `LlmActivateRequest` — `{ provider, model, requested_by? }` | `LlmSwitchResult` | Re-runs the 3 checks on the candidate; only if all pass: save to MongoDB `llm_settings` (scoped per deployment) → swap the live client in memory. Instant, no restart; in-flight calls finish on the old model. `activated: false` = failed checks, nothing changed. `409` switch already running, `503` can't save |
| POST | `/v1/admin/llm/reset` | `{ requested_by? }` | `LlmSwitchResult` | Delete the saved choice; go back to `LLM_PROVIDER` + its model env var. Features with their own model keep it |
| POST | `/v1/admin/llm/features/{feature}` | `LlmFeatureRequest` — `{ provider?, model?, temperature?, requested_by? }` | `LlmFeatureSwitchResult` | Give one feature (`LlmFeatureKey`) its own model and/or temperature. provider+model together, or only a temperature to stay on the live model. Runs the 3 checks on exactly that combination; only if all pass: save to `llm_settings` (`_id = feature:<scope>:<feature>`) → swap instantly. `404` unknown feature, `400` bad combination, `409` switch running, `503` can't save |
| POST | `/v1/admin/llm/features/{feature}/reset` | `{ requested_by? }` | `LlmFeatureSwitchResult` | Delete the feature's saved choice; it follows the live model at the provider's default temperature |
| GET | `/v1/admin/llm/models` | Query: `provider?`, `free_only?` (default true, OpenRouter only) | `LlmModelList` | Live provider listing cached 10 min; curated fallback when a key is missing or listing fails (`502` only if OpenRouter's public catalogue is down) |

### 2.2 Unversioned Health & Ops Endpoints

These sit on the app root, not the `/v1` router, so probes survive future version bumps.

| Method | Path | Request | Response | Notes |
|--------|------|---------|----------|-------|
| GET | `/` | — | service info | Root |
| GET | `/ping` | — | `{ status: "alive" }` | Health ping |
| GET | `/health` | — | `{ status: "healthy" }` | Full health check |
| GET | `/health/live` | — | `{ status: "alive" }` | Liveness probe |
| GET | `/health/ready` | — | `{ status: "ready" }` | Readiness probe |
| GET | `/metrics` | — | service metrics | Service metrics |

### AI Service Data Flow

```
Backend → POST /v1/upload-document (multipart)
   → Parse document (PDF/TXT/DOCX)
   → Chunk → LLM summarize → Extract topics
   → Chunk (512 words) → Embed → Store in Qdrant
   → Return { success, metadata, topics, summary }

Backend → POST /v1/generate-questions
   → Fetch topics from MongoDB
   → Search Qdrant by topic filter
   → Build LLM context → Generate questions
   → Return { questions[], count }

Backend → GET /v1/ai-insights/{chapter,subject}
   → Fetch StudentTopicProgress from MongoDB
   → Aggregate by chapter/topic
   → LLM analyzes → Return insight string
```

**Daily AI limits (COST-1).** `POST /ai-assistant`, `/ai-assistant/continue` and `/ai-assistant/stream` count against a per-teacher daily cap (`AI_AGENT_DAILY_LIMIT`, default 40; SuperAdmin exempt). Responses carry `X-Daily-Limit` / `X-Daily-Remaining`; over the cap → `429 { success: false, code: 'AI_DAILY_LIMIT', message }`. All daily limits reset at midnight IST. Counters and the insight cache live in Redis when the backend has `REDIS_URL`, otherwise in process memory (per instance).

## Error Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request / Validation Error |
| 401 | Unauthorized (no token / invalid token / wrong role) |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict (duplicate) |
| 429 | Too Many Requests (rate limited) |
| 500 | Internal Server Error |
| 504 | AI Service Timeout (> 600s) |

## Versioning

URL path: `/api/v1/`. Breaking changes → `/api/v2/`.

## Webhook Events

| Event | Trigger |
|-------|---------|
| `user.created` | Account registered |
| `user.updated` | Profile updated |
| `content.completed` | Chapter/lesson completed |
| `quiz.submitted` | Quiz attempt submitted |
| `document.processed` | AI RAG ingestion done |
| `fee.paid` | Fee payment recorded (invoice PAID/PARTIAL) |

## Fees Module (school fee collection)

Base: `/api/v1/fees`. All require JWT. Masters/structures/settings/concession/cancel/refund = `isPrincipal`. Generate/list/record/reconcile = `isTeacherOrPrincipal`. Principals are scoped to their own `schoolId` via `principalSchoolScope` (SuperAdmin unrestricted). Money in requests/responses is **rupees** (human); DB stores **paise**.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/fees/heads` | `{ schoolId, name, amount, type? }` Principal only | `FeeHeadMaster` |
| GET | `/fees/heads?schoolId=` | query (auto-scoped to own school) | `{ heads: FeeHeadMaster[] }` |
| PATCH | `/fees/heads/:id` | `{ name?, amount?, type? }` future structures only | `FeeHeadMaster` |
| POST | `/fees/heads/:id/retire` | `{ reason }` soft-delete, old structures keep working | `FeeHeadMaster` |
| POST | `/fees/structures` | `{ schoolId, academicYear, classId, name, headIds[]?, inlineHeads[]?, installments?, dueDates?, lateFinePerDay? }` creates DRAFT. **`classId` required** (400 `CLASS_REQUIRED`, 404 `CLASS_NOT_FOUND`) — SCH-10 | `FeeStructure` |
| POST | `/fees/structures/:id/publish` | `{ reason? }` DRAFT→PUBLISHED | `FeeStructure` |
| GET | `/fees/structures?schoolId=&academicYear=&status=` | query | `{ structures: FeeStructure[] }` |
| POST | `/fees/invoices/generate` | `{ schoolId, structureId, studentIds[], dueDate?, installmentNo?, allInstallments? }` idempotent; `allInstallments: true` bills every instalment at once, each with its own due date (bill the year ahead); first success locks structure. `installmentNo` > structure's instalments → `400 BAD_INSTALLMENT`; non-students / other schools → `403 NOT_YOUR_STUDENT`; students who left (TC) → `400 STUDENT_LEFT`; a student whose section is in another class than the structure's (or has no section) → `400 WRONG_CLASS` (SCH-10; class-less legacy/demo structures skip this) | `{ invoices: FeeInvoice[], skipped: {studentId,reason}[] }` |
| GET | `/fees/invoices?schoolId=&status=&studentId=` | query, paginated `page/limit` | `{ invoices, pagination }`; each invoice also carries `studentName`, `admissionNo`, `classSection` (blank when the student record is gone) so the fee counter can show who it is for |
| GET | `/fees/defaulters?schoolId=&academicYear=` | query | `{ defaulters: FeeInvoice[], total }`; rows carry `studentName`, `admissionNo`, `classSection` like `/fees/invoices` |
| GET | `/fees/dues/check?schoolId=&studentId=` | query (TC-block check) | `{ hasDues, openInvoices }` |
| PATCH | `/fees/invoices/:id/concession` | `{ concession, reason }` Principal only, audit-written | `FeeInvoice` |
| POST | `/fees/invoices/:id/cancel` | `{ reason }` Principal only, unpaid only | `FeeInvoice` |
| POST | `/fees/payments` | `{ invoiceId, amount, mode, transactionRef?, clientRequestId?, notes? }` cash/bank settle now (atomic: only if that much is still due, else 400 `OVERPAYMENT`), gateway→PENDING. Same `clientRequestId` or same UTR on the same bill → `200 duplicate:true` with the first receipt; a UTR already used on another bill → `409 REF_USED_ELSEWHERE`; another school's invoice → `403 NOT_YOUR_SCHOOL` before any write | `{ payment, invoice, duplicate }` |
| GET | `/fees/payments/pending?schoolId=` | Teacher/Principal (scoped; every pending payment of the school, not only the caller's). Oldest first, max 200 | `{ items: FeePendingPayment[] }` — the day book's "Pending UPI" list: parents' "I've paid" claims (`source: 'parent'`) and office "UPI (confirm later)" receipts, for Confirm / Reject after checking the bank |
| POST | `/fees/payments/:id/reconcile` | `{ success, gatewayRef?, reason? }` — `reason` (3–300) required when `success: false` (reject; `400 REASON_REQUIRED`), stored as `rejectReason` and shown to the parent. Records `settledBy`/`settledAt`; confirming a parent claim makes the confirming staff member its `receivedBy` (counts in their day book). PENDING→SUCCESS/FAILED, claimed atomically (a retry → `400 ALREADY_SETTLED`); money beyond the due is kept in `amountPaidPaise` (due stays 0) | `{ payment, invoice }` |
| POST | `/fees/payments/:id/refund` | `{ reason }` Principal only, new REFUND row; once per payment (`400 ALREADY_REFUNDED`) | `{ refund, invoice }` |
| GET | `/fees/collections?schoolId=&from=&to=&receivedBy=&page=&limit=` | Teacher/Principal (scoped; a Teacher always sees only what they collected). IST day range, max 1 year; `limit` ≤ 5000 for print/export | `{ from, to, rows: [{_id,receiptNo,at,status,mode,transactionRef,amountPaise (refund negative),months,source (office\|parent),student:{name,admissionNo,classSection},receivedByName}], pagination, totals: { byMode:{cash,upi,bank,online}, collectedPaise, refundsPaise, netPaise, receipts, pending:{paise,count} }, byCashier: [{id,name,collectedPaise,refundedPaise,netPaise,receipts}] }` — the day book; pending UPI is listed but not counted |
| GET | `/fees/collections/export?schoolId=&from=&to=` | Principal/SuperAdmin only. Same range rules as the day book | A `text/csv` download (UTF-8 with BOM, CRLF): one row per payment — date and time (IST), receipt no, status, mode, UTR, amount in INR (refund negative), months covered, entered by, student, admission no, class-section, received by. Cells starting `= + - @` are prefixed with `'`. File name `fee-ledger_<from>_to_<to>.csv` |
| GET | `/fees/students/:studentId/bills?schoolId=` | Teacher/Principal (scoped). Open bills oldest due first, late fines refreshed | `{ bills: (FeeInvoice & { label, structureName, installments, advanceDiscountPct })[] }` |
| POST | `/fees/payments/collect` | `{ schoolId?, studentId, invoiceIds[] \| amount, mode, transactionRef?, clientRequestId?, notes?, expectedTotalPaise?, preview? }` — one payment, one receipt for several bills (advance / multi-month). `invoiceIds` = those bills in full; `amount` = spread oldest-first (last may be part-paid; more than all open bills → `400 MORE_THAN_DUE`). Advance discount: when every remaining bill of a structure is paid together, its `advanceDiscountPct` comes off the bills not yet due (stored as concession, audited). All bills change together or none (`409 BILLS_CHANGED`, also when the total differs from `expectedTotalPaise`). `preview: true` returns only the plan | preview: `{ plan: { allocations: [{invoiceId,label,dueDate,duePaise,discountPaise,payPaise,partial}], discountPaise, totalPaise } }`; record: `{ payment: FeePayment, plan, duplicate }` |
| PATCH | `/fees/structures/:id/advance-discount` | `{ advanceDiscountPct (0–50), reason }` Principal, audited `DISCOUNT_RULE` | `FeeStructure` |
| GET | `/fees/receipts/:receiptNo?schoolId=` | params (`schoolId` for SuperAdmin — numbers are unique per school) | `{ payment: FeePayment, invoice: FeeInvoice, print: { docType: 'RECEIPT'\|'PENDING'\|'REFUND'\|'FAILED', school, student, structure: {name,academicYear,installments,heads[]}, installmentNo, amountPaise, amountWords, mode, transactionRef, receivedByName, date, balanceDuePaise, invoiceStatus, refundOf, refundReason, items: [{label,dueDate,amountPaise,discountPaise}] \| null, discountPaise } }` (`items` = one row per bill for a multi-month payment) — feeds the printable receipt (`/print/receipt/:receiptNo`) |
| GET | `/fees/settings?schoolId=` | query | `FeeSettings` |
| PUT | `/fees/settings` | `{ schoolId, receiptPrefix?, upiId?, upiPayeeName?, gatewayProvider?, gatewayKeyRef?, lateFinePerDay? }` Principal only. `upiId` = the school's own UPI ID, trimmed + lowercased, must match `^[a-zA-Z0-9.\-_]{2,256}@[a-zA-Z]{2,64}$` (max 60; `400`), `''` removes it (parents then see "pay at the school office"); `upiPayeeName` ≤ 50, `''` = school name | `FeeSettings` |

## Attendance Module (day/period registers, staff, absentee outbox)

Base: `/api/v1/attendance`. All require JWT. Settings/regularize/bulk-audit = `isPrincipal`. Mark/list/reports = `isTeacherOrPrincipal`. Principals scoped to own `schoolId` via `principalSchoolScope` (SuperAdmin unrestricted). Dates are IST-midnight; future dates rejected; holidays/non-working days blocked (Principal `force` override).

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/attendance/roster?schoolId=&sectionId=` | Teacher/Principal (scoped). Students of the section who have not left, by name | `{ section: {_id,name,displayName,classId}, students: [{_id,name,admissionNo}] }` |
| POST | `/attendance/days/mark` | `{ schoolId, sectionId, date?, entries[{studentId,status}], reason?, force? }` whole-list upsert. Entries must be this section's students, once each, not left (`NOT_IN_SECTION` / `DUPLICATE_STUDENT` / `STUDENT_LEFT`). Teachers: today or a missed register ≤ 2 days back (`403 TOO_OLD`), never a locked day | `AttendanceDay` |
| GET | `/attendance/days?schoolId=&sectionId=&date=` | query (period overlay applied) | `{ day, periods }` |
| GET | `/attendance/school-day?schoolId=&date=` | query | `{ date, sections, totals, rows }` |
| GET | `/attendance/audit/bulk-present` | Principal only (proxy-marking flags) | `{ flagged: {sectionId,streak}[] }` |
| POST | `/attendance/periods/mark` | `{ schoolId, sectionId, date?, periodNo, subjectId?, teacherId?, entries[], reason? }` flag-gated; same entry, working-day and lock rules as the day register (Principal post-lock edit needs `reason`) | `{ dayId, period }` |
| GET | `/attendance/monthly?schoolId=&sectionId=&studentId=&year=&month=` | query, computed on read (half=0.5, leave excluded) | `{ workingDays, present, absent, half, leave, pct }` |
| GET | `/attendance/absentees?schoolId=&date=` | query (parent-call list) | `{ date, count, absentees }` |
| GET | `/attendance/absentee-alerts?schoolId=&date=` | query (Teacher/Principal, scoped; SCH-5) | `AbsenteeAlertList` `{ date, pending, summary: { inApp, whatsapp, toSend, held, corrected }, alerts: [{ _id, studentId, studentName, sectionId, section, kind: 'ABSENT'\|'HALFDAY', status, sentAt, channel: 'app'\|'whatsapp'\|null, appParents, pushDevices, autoAttemptedAt, held, correctedAt, correctedTo, phone (10-digit parent mobile or null), messageHi (Devanagari), messageEn }] }` — the day register queues one message per absent/half-day child, naming the child. **Auto alert:** a scheduler (every 5 min) sends today's PENDING, not-held rows ≥ 15 min old once to every parent account linked to the child (`ParentStudent`, same school): a `child_absent` bell row + phone push (not counted in the 3/day push cap; nothing sent 9:30 pm–7 am, rows stay PENDING). Reached ≥ 1 parent → `SENT`, `channel: 'app'`; none → stays PENDING (`appParents: 0`) and the screen opens `wa.me/91<phone>?text=…` (no paid messaging). Re-saving the register with the child PRESENT/LEAVE deletes a PENDING row, sends `child_absent_corrected` after an app send, or only sets `correctedAt` after a WhatsApp send (the office tells the parent). A save with more than half the section ABSENT/HALFDAY (≥ 4 entries) creates `held` rows |
| POST | `/attendance/absentee-alerts/:id/sent` | `{ schoolId? }` (Teacher/Principal, scoped) | `{ _id, status: 'SENT', sentAt }` — PENDING → SENT with `channel: 'whatsapp'`; a repeat is harmless; another school's id `404 ALERT_NOT_FOUND` |
| POST | `/attendance/absentee-alerts/held` | `HeldAlertsRequest` `{ schoolId, sectionId, date?, action: 'release'\|'discard' }` (Teacher/Principal, scoped; section must be in the school, else `404 NOT_YOUR_SECTION`) | `release` → `{ released, sent, waiting }`: un-holds the section's held rows for the day and sends today's to the app at once (past days / quiet hours: `waiting`, left for the office); `discard` → `{ discarded }`: deletes them, nobody is told |
| POST | `/attendance/staff/mark` | `{ schoolId, staffId, date?, status?, leaveType? }` **Principal only**; `staffId` must be a Teacher/Principal of the school (`400 NOT_STAFF`) | `StaffAttendance` |
| GET | `/attendance/staff/day?schoolId=&date=` | query | `{ date, count, rows }` |
| POST | `/attendance/staff/:id/regularize` | `{ status?, leaveType?, reason }` Principal only | `StaffAttendance` |
| GET | `/attendance/settings?schoolId=` | query | `SchoolSettings` |
| PUT | `/attendance/settings` | `{ schoolId, periodTracking?, workingDays?, holidays? }` Principal only | `SchoolSettings` |

## Onboarding Module (bulk import + transfer certificates)

Import: `POST /school/import-students` (Principal own-school / SuperAdmin). Body `{ schoolId, rows[{admissionNo,name,className,sectionName,parentPhone?, ...StudentRecordInput}] }` max 500 rows; per-row validate, auto-create missing sections, idempotent on `schoolId+admissionNo`. Optional record columns (`dateOfBirth, gender, fatherName, motherName, guardianName, category, nationality, admissionDate, admissionClass, pen, apaar, address`) go to `User.studentRecord`: dates read **day first** (`12/03/2014`, `12-03-2014`, `12.03.2014`, `12 Mar 2014`, ISO `2014-03-12`); impossible dates, a future DOB or an age \< 2 / > 25, a PEN that is not 11 digits (a 12-digit one is refused as Aadhaar-like), an APAAR that is not 12 digits, an APAAR already used in the school, or an unknown category/gender fail the row with the reason. **Re-import never overwrites**: an existing student only gets blank record fields filled (one conditional pipeline update) → `updated[{row, admissionNo, studentId, filled, kept, sectionLinked}]` (`kept` = sheet differed from a saved value, which stayed), audited as `StudentRecordAudit` `IMPORT`; nothing to fill → `skipped`. Response `ImportResult { created, updated, skipped, failed, total }`. **Aadhaar is never stored** (no field; unknown keys are refused). Student logins minted as `adm<schoolcode><admissionNo>` with random bcrypt password + dicebear avatar; parent phone → `Profile.contactNumber`.

TC: `POST /tc/request` (Teacher/Principal, scoped) body `{ schoolId, studentId, academicYear?, reason, override? }`. Lifecycle: a **Teacher's** request becomes `PENDING` (no TC number; `tcNo` = `PENDING-<rowId>`) and waits for the principal → `201 { tc: PENDING, pending: true }`; a **Principal's / SuperAdmin's** request issues at once → `201 { tc: ISSUED }` with atomic `tcNo` (`TC26-000123`). One PENDING per student (unique partial index): a repeat request returns the waiting one (`200 { duplicate: true, pending: true }`), and a repeat when an ISSUED TC exists returns it (`duplicate: true`). Dues: the server sums ALL open dues across years (late fines brought up to date first). **RTE Act s.5(3): Classes 1–8 (class `grade <= 8`, from `User.sectionId → Section.classId → Class.grade`) are never blocked for dues** — the TC issues, the dues stay on the fee record and the row carries `rteDues: true` + `duesSnapshotPaise`. Classes 9–12 with dues and no Principal override (SCH-14, 2026-11-19: a student with **no known class** is treated as RTE-protected — not blocked — since nothing shows they are in Classes 9–12) = `409 { tc: BLOCKED, duesPaise }` (paper-trail row `BLOCKED-<rowId>`); a Teacher sending `override: true` while dues are open gets `403 OVERRIDE_PRINCIPAL_ONLY`; Principal override writes `FeeAudit TC_OVERRIDE`. Decisions (Principal own school / SuperAdmin with `schoolId`, `isPrincipal` guard): `POST /tc/:tcId/approve` `{ schoolId?, override? }` PENDING → ISSUED (the TC number is assigned only now; dues re-checked: `409 DUES_OPEN` for Classes 9–12 without override), `POST /tc/:tcId/reject` `{ schoolId?, reason }` PENDING → REJECTED, `POST /tc/:tcId/cancel` `{ schoolId?, reason }` ISSUED → CANCELLED (undo: the row and its number stay — never reused — and `leftSchoolAt` is cleared so the student is back on attendance/billing; prints stamped CANCELLED). Wrong state `409 NOT_PENDING` / `NOT_ISSUED`, other school's row `404 TC_NOT_FOUND`; each records `approvedBy/At`, `rejectedBy/At/rejectReason`, `cancelledBy/At/cancelReason`. An ISSUED TC sets the student's `leftSchoolAt`: they leave the class list and can no longer be marked present (from the TC day) or billed; marks and the final report card still work; their login stays. `GET /tc/:studentId` lists history; `GET /tc?status=` lists the school's queue.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/school/import-students` | `{ schoolId, rows[] }` max 500 | `ImportResult` |
| GET | `/school/students/export?schoolId=` | Principal/SuperAdmin only | A `text/csv` download laid out for the UDISE+ census: every student still at the school (a TC takes them off), ordered by class, section, name — admission no, PEN, APAAR, name, gender, DOB (DD/MM/YYYY), class, section, father, mother, guardian, parent phone, category, nationality, admission date, class at admission, address. Blank = not entered; no Aadhaar |
| GET | `/school/students/:studentId/record?schoolId=` | query (Teacher/Principal of the school, scoped) | `StudentRecordResponse { studentId, name, admissionNo, record: StudentRecord, years[], history[] }` (`years` = finished school years from the SCH-8 promotion, oldest first) — `404 NOT_YOUR_STUDENT` for another school |
| PATCH | `/school/students/:studentId/record` | `{ schoolId?, ...StudentRecordInput }` — at least one field; only fields sent change, `''` clears (Principal+ only) | `StudentRecordUpdateResult { record, changes[] }` — same rules as the import (`400 INVALID_RECORD` with the reasons), `409 APAAR_IN_USE`; an edit may overwrite and writes one `StudentRecordAudit` `EDIT` row (field, old → new, actor) |
| POST | `/tc/request` | `{ schoolId, studentId, academicYear?, reason, override? }` | `{ tc, duplicate?, pending?, blocked?, duesPaise?, rte?, advancePaidPaise? }` — `advancePaidPaise`: fees already paid for bills due after today (the principal decides a refund) |
| GET | `/tc?schoolId=&status=` | query; `status` comma list, default `PENDING,ISSUED` (Teacher/Principal, scoped) | `{ items: (TcCertificate & { studentName, admissionNo })[] }` — newest first, max 100 |
| POST | `/tc/:tcId/approve` | `{ schoolId?, override? }` (Principal+) | `{ tc, duesPaise, rte, advancePaidPaise }` — `409 DUES_OPEN` / `NOT_PENDING` / `ALREADY_ISSUED` |
| POST | `/tc/:tcId/reject` | `{ schoolId?, reason }` (Principal+) | `{ tc }` (REJECTED) |
| POST | `/tc/:tcId/cancel` | `{ schoolId?, reason }` (Principal+) | `{ tc }` (CANCELLED; `leftSchoolAt` cleared) |
| GET | `/tc/:studentId?schoolId=` | query | `{ certificates: TcCertificate[], print: { school, student: PrintStudentLine, attendance: {workingDays,present} } }` — printable TC / dues slip (`/print/tc/:studentId`); `student` carries the school record + `dateOfBirthInWords` (the report card's `print.student` too; the fee receipt's does not) |

**Year-end promotion (SCH-8)** — Principal (own school) / SuperAdmin with `schoolId`. The whole school moves up one class in one transaction: every student on a class list (not left) goes to the next class, **same section name** (9th-A → 10th-A; a missing target section is created, copying the source's `medium`/`maxStrength`, no class teacher); students in the school's **highest class with a section** pass out (`leftSchoolAt` set, like a TC: off attendance and billing, history stays); students in `keepBack` stay where they are. Each student gets a `StudentYear` row for the finished year; `School.currentAcademicYear` becomes the next year; `User.class` follows the new class. Attendance, marks and fee records of the old year are untouched.

| Method | Route | Body / Query | Response |
|--------|-------|--------------|----------|
| GET | `/promotion/preview?schoolId=&fromYear=` | `fromYear` defaults to the school's year | `PromotionPreview { schoolYear, fromYear, toYear, alreadyDone: PromotionRunSummary \| null, lastRun: PromotionRunSummary \| null, blockers: [{ code, message }], studentCount, sections: [{ sectionId, label, outcome: 'PROMOTE' \| 'PASS_OUT' \| 'UNKNOWN', target: { sectionId \| null, label, create } \| null, students: [{ _id, name, admissionNo }] }] }` — blockers: `MISSING_CLASS` (next class not set up), `UNKNOWN_CLASS` |
| POST | `/promotion/run` | `{ schoolId?, fromYear?, keepBack?: studentId[], expectedStudents? }` | `201 { run: PromotionRunSummary, schoolYear }`; `409 ALREADY_PROMOTED` (undo first), `409 LATER_YEAR_PROMOTED`, `409 PLAN_CHANGED` (class lists changed since the preview: `expectedStudents` differs, or a student moved mid-run — nothing written), `400 NOT_ON_PLAN` / `NO_STUDENTS` / a blocker code, `400 BAD_ACADEMIC_YEAR` |
| POST | `/promotion/:runId/undo` | `{ schoolId? }` | `{ undone, skipped, removedSections, schoolYear }` — puts students back from their `StudentYear` rows (a student moved again since is skipped), removes created sections nothing uses yet (no students, attendance or timetable), deletes the year rows, restores the school year. Only the latest run, within 30 days: `409 UNDO_TOO_LATE` / `ALREADY_UNDONE` / `LATER_YEAR_PROMOTED`, `404 RUN_NOT_FOUND` |
| GET | `/school/students/:studentId/years?schoolId=` | Teacher/Principal of the school | `{ years: [{ academicYear, section, outcome: 'PROMOTED' \| 'DETAINED' \| 'PASSED_OUT', decidedAt }] }` |

`PromotionRunSummary = { _id, fromYear, toYear, status: 'DONE' | 'UNDONE', counts: { promoted, detained, passedOut }, createdSections, runAt, undoUntil, canUndo, undoneAt }`. One live run per school and year (unique partial index); one `StudentYear` per student per year (unique).

Parent logins on printed password slips (Principal own-school / SuperAdmin with `schoolId`; no email, no SMS). A family = the school's students (on a class list, not left) who share the parent phone from the import, so brothers and sisters in any section share one login. A phone on more than 4 children (an office number), or no phone, gives each child a login of its own. Login ID = the 10-digit phone, else `<schoolcode>-<admissionNo>` (lower-case letters and digits; `<schoolcode>-<phone>` or a `-2` suffix if taken). Password = 8 characters without look-alikes, stored hashed — **the response that sets it is the only readable copy**. Parent accounts: `accountType: 'Parent'`, `schoolId`, `loginSlipAt`, linked to each child by `ParentStudent`; in the demo school they are `isDemo` and wiped nightly. A new password ends all the parent's sessions (refresh tokens revoked). `POST /authenticate/login` accepts the slip ID as typed (`+91 98765 43210`, `098765-43210`, capitals) for slip accounts only.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/parent-logins?sectionId=&schoolId=` | query | `{ school: {name, code}, section: {_id, name}, counts: { families, new, 'not-used', using }, families: ParentLoginFamily[] }` |
| POST | `/parent-logins` | `{ sectionId, schoolId? }` | `201 { school, section, made, renewed, skipped: [{ key, reason: 'using' \| 'busy', children: string[] }], slips: ParentLoginSlip[] }` — families with no login get one; families who have not logged in since their last slip get a new password (conditional update, so one who logs in meanwhile is not reset); families using it are skipped |
| POST | `/parent-logins/renew` | `{ studentId, schoolId? }` | `201 { school, slips: [ParentLoginSlip] }` — lost slip: a new password for that student's family even if they use it. `404 STUDENT_NOT_FOUND` (not on a class list), `409 SLIP_BUSY` (changed by someone else at the same moment) |

Student logins on printed password slips (same guards, password rules, `loginSlipAt` and `using` rule as parent logins). Only imported students (with an `admissionNo`) who are on a class list and have not left (`leftSchoolAt` unset), in a section whose class has `grade >= 6` (no practice below Class 6). Login ID = the student's existing username from the import, `adm<schoolcode><admissionNo>` (lower-case letters and digits); `POST /authenticate/login` accepts it in any case. A new password ends all the student's sessions (refresh tokens revoked). Students keep their login after a TC.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/student-logins?sectionId=&schoolId=` | query | `{ school: {name, code}, section: {_id, name, grade}, allowed: boolean, counts: { students, new, 'not-used', using, notImported }, students: StudentLoginRow[] }` — `allowed: false` (and no students) below Class 6; `notImported` = students of the section without an admission no. (no slip) |
| POST | `/student-logins` | `{ sectionId, schoolId? }` | `201 { school, section, made, renewed, skipped: [{ studentId, name, reason: 'using' \| 'busy' }], slips: StudentLoginSlip[] }` — students using their slip are skipped; the rest get a new password (conditional update). `400 CLASS_NOT_ON_ASKAIDE` below Class 6 |
| POST | `/student-logins/renew` | `{ studentId, schoolId? }` | `201 { school, section, slips: [StudentLoginSlip] }` — lost slip: a new password even if they use it. `404 STUDENT_NOT_FOUND` (not on a class list / left), `400 NOT_IMPORTED`, `400 CLASS_NOT_ON_ASKAIDE`, `409 SLIP_BUSY` |

Parent: the child's school (`/parent-dashboard`, `auth` + `isParent`, read-only). Every route checks a `ParentStudent` link for this parent and child (else `403 FORBIDDEN`) and reads only from the link's school. Shown on `/parent` under the practice stats; receipts and report cards open in `/print/receipt/:no?child=` and `/print/report-card/:planId/:childId?child=` (parent copy only).

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/parent-dashboard/child/:childId/school?month=YYYY-MM` | IST month, default this month | `ParentChildSchool` — `{ onRoster: false, child }` for a practice-only child (not on a class list). `fees.upi` = `{ pa, pn, am, tn }` for `upi://pay?pa=…&pn=…&am=…&cu=INR&tn=…` only when the school set a UPI ID and something is due now (else `null`); `fees.upiClaim` = the open parent claim or one rejected in the last 14 days (with `reason`), else `null`. Includes `homework: ParentChildHomework` — quizzes the child's teachers set with a deadline from Monday (IST) to 7 days ahead (`done` / `in_progress` / `not_done` / `upcoming`, % when done, max 10, nearest deadline first; sections respected; never questions or answers) |
| POST | `/parent-dashboard/child/:childId/fees/upi-claim` | `{ utr }` — exactly 12 digits (else `400`). "I've paid" after paying the school's own UPI ID (no gateway): records a **PENDING** `upi-link` payment (`source: 'parent'`) for everything due now (`fees.dueNowPaise`), allocated to the oldest open bills first, each in full, no advance discount; never counted until the office confirms it (`POST /fees/payments/:id/reconcile`). School = the link's school, never the body. `400 UPI_NOT_SET` (school has no UPI ID), `400 NOTHING_DUE`, `400 NOT_ON_ROSTER`, `409 CLAIM_PENDING` (one open claim per child until the office acts), `409 UTR_USED` ("This UTR was already used" — UTRs are unique per school, including rejected ones); the same UTR resent while pending → `200 duplicate: true` | `201 { claim: { _id, status: 'PENDING', amountPaise, utr, at }, duplicate }` |
| GET | `/parent-dashboard/child/:childId/receipts/:receiptNo` | — | `{ print }` (same print shape as `GET /fees/receipts/:receiptNo`; the payment row is not sent). `404` if the receipt is another child's |
| GET | `/parent-dashboard/child/:childId/report-cards/:planId` | — | published card + `print`, same as `GET /gradebook/cards`. `404 CARD_NOT_FOUND` until published; `print.provisional` until the plan is locked |

## Notices Module (school notices for parents)

Plain-text notices (title ≤ 120, text ≤ 1000) for the whole school (Principal / SuperAdmin only), one class (`classId`, a class with a section in the school) or one section. Teachers post to a class or section (`403 TEACHER_SCOPE` for whole school). The author or the Principal can edit (sets `editedAt`, shown as "edited") or delete (seen rows go too); the audience cannot change. Parents get them on the School card (`ParentChildSchool.notices`, last 60 days, school + child's class + section, with `read`); the card marks shown ones seen. Staff see `seen` of `parents` = parent logins linked to a child in the audience. Sharing is a client-side `https://wa.me/?text=` link (no API). Demo school: four seeded notices, wiped nightly.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/notices?schoolId=&page=&limit=` | Teacher/Principal (own school) / SuperAdmin | `{ items: (Notice & { seen, parents })[], pagination }` newest first |
| POST | `/notices` | `{ schoolId?, title, body, scope: 'school' \| 'class' \| 'section', classId?, sectionId?, lastDate? }` | `201 Notice`. `404 SECTION_NOT_FOUND` / `CLASS_NOT_IN_SCHOOL` |
| PATCH | `/notices/:id` | `{ schoolId?, title?, body?, lastDate? }` | `Notice` — `404 NOTICE_NOT_FOUND` if missing or another teacher's |
| DELETE | `/notices/:id?schoolId=` | — | `{ deleted: true }` |
| POST | `/parent-dashboard/notices/read` | Parent: `{ noticeIds }` (≤ 50) | `{ marked }` — only notices of a school where the parent has a child |

## Timetable Module (weekly grid versions + daily substitutions)

Grid setup (versions/slots) = SuperAdmin/Principal scoped; published grids frozen (new term = new version). Substitutions = Principal+ with reason; planning horizon today + tomorrow. Teacher day-view forced to own id server-side for Teachers.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/timetable/versions` | `{ schoolId, academicYear, term?, effectiveFrom }` creates DRAFT | `TimetableVersion` |
| POST | `/timetable/versions/:id/publish` | `{ schoolId? }` (SuperAdmin may omit it: the version's own school is used) | `TimetableVersion` |
| GET | `/timetable/versions?schoolId=&academicYear=` | query | `{ versions }` |
| POST | `/timetable/slots` | `{ versionId, schoolId, slots[{sectionId,weekday,periodNo,subjectId,teacherId,room?}] }` DRAFT only, per-row double-book report | `{ saved, failed, total }` |
| GET | `/timetable/week?schoolId=&sectionId=&versionId?&date?` | query. Default = the grid in force on `date` (today): latest PUBLISHED whose `effectiveFrom` ≤ that day, so next year's grid published early does not replace this term's. Slot subjects must belong to the section's class (`SUBJECT_NOT_IN_CLASS`) | `{ version, slots }` |
| GET | `/timetable/teacher-day?schoolId=&teacherId?&date=` | query (teachers forced to self) | `{ date, weekday, own, substitutionsCovering, ownCoveredByOthers }` |
| GET | `/timetable/free-teachers?schoolId=&weekday=&periodNo=&date=&subjectId?` | query, same-subject first | `{ date, free: [{teacher,sameSubject,load}] }` |
| POST | `/timetable/substitutions` | `{ schoolId, sectionId, date, periodNo, subjectId, absentTeacherId, substituteTeacherId, reason }` slot-holder + free checks | `Substitution` |
| POST | `/timetable/substitutions/:id/cancel` | `{ reason }` | `Substitution` |
| GET | `/timetable/substitutions?schoolId=&date=` | query (morning board) | `{ date, count, rows }` |

## Gradebook Module (exam plans, mark sheets, report cards)

Base: `/api/v1/gradebook`. Plans = Principal/SuperAdmin (scoped); marks = Teacher/Principal; cards = Principal publishes, staff view. SuperAdmin may omit `schoolId` on publish/lock (the plan's own school is used).

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/gradebook/plans` | `{ schoolId, academicYear, name, exams[{key,name,maxMarks,weightage}] }` weightage sums to 100, unique keys; DRAFT | `ExamPlan` |
| POST | `/gradebook/plans/:id/publish` | `{ schoolId? }` DRAFT→PUBLISHED (marks accepted) | `ExamPlan` |
| POST | `/gradebook/plans/:id/lock` | `{ schoolId? }` freezes the plan: teachers can no longer write any sheet, including new ones (`403 SHEET_LOCKED`); Principal edits need `reason` | `ExamPlan` |
| GET | `/gradebook/plans?schoolId=&academicYear=` | query | `ExamPlan[]` |
| POST | `/gradebook/marks` | `{ planId, schoolId, sectionId, subjectId, examKey, entries[{studentId,marks?,absent?}], reason? }` entries **merge** by student (re-entering one mark keeps the rest); per-cell range check (`failed[]`); subject must belong to the section's class (`SUBJECT_NOT_IN_CLASS`); students must be in the section (`NOT_IN_SECTION`) — students who left may still get marks | `{ sheet, failed, total }` |
| GET | `/gradebook/marks?planId=&schoolId=&sectionId=&subjectId=&examKey=` | query | `{ planStatus, maxMarks, sheet }` |
| POST | `/gradebook/cards/publish` | `{ planId, schoolId, sectionId, studentId, remark?, reason? }` Principal. Subject % = Σ(obtained/max × weight) / Σ(weight) over exams entered for the student (absent = 0; not entered = left out, `counted:false`); subjects with no entry are left off; `weightedPct` = average of subject %. No marks → `400 NO_MARKS`; re-publish needs `reason` (`409 CARD_EXISTS`) | `ReportCard` |
| GET | `/gradebook/cards?planId=&schoolId=&studentId=` | query | `ReportCard & { print: { school, student, plan: {name,academicYear,status,exams}, provisional } }` — `provisional` until the plan is LOCKED; printable card at `/print/report-card/:planId/:studentId` |
| GET | `/gradebook/class-totals?planId=&schoolId=&sectionId=` | query | `{ students: [{studentId,obtained,max,exams,pct}] }` |

Printable documents share two shapes: `school = { name, code, address, phone, email, board }` (letterhead) and `student = { _id, name, admissionNo, className, sectionName, classSection, leftSchoolAt }`. Amounts in words use Indian numbering (lakh/crore).

## Principal — Today at my school

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/principal/today?schoolId=` | Principal (own school) / SuperAdmin (`schoolId` required). Counts only, computed on open | `{ school, date, asOf, attendance: { workingDay, holiday, enrolled, sectionsTotal, sectionsMarked, notMarked[], present, absent, halfDay, leave, presentPct }, fees: { today: { cashPaise, upiPaise, bankPaise, onlinePaise, refundPaise, receipts, netPaise }, monthPaise, openDuePaise, studentsWithDues, overduePaise, overdueStudents, pendingUpi: {paise,count} }, staff: { total, marked, onLeaveOrAbsent, substitutions }, tc: { issued, blocked, cancelled, rejected, pending } }` (TC rows requested this calendar month; `issued` includes ones later cancelled; `pending` = all requests waiting for the principal) |

## Demo school (public "Try the demo")

Saraswati Vidya Mandir (Demo), school code `DEMO-SVM`, `isDemo: true`: 420 students in Classes 6–10, fees with advance payers and defaulters, 45 days of attendance, timetable, Term-1 marks and report cards, TCs. Rebuilt from scratch every night at 02:00 IST (and on start-up when it is missing or half-built). A failed rebuild is retried twice, 3 and 10 minutes later. Half-built = the school row exists but has no sections (the wipe died partway); a demo login then starts a rebuild and answers `503 DEMO_NOT_READY`. Demo accounts are excluded from SuperAdmin metrics, public stats, email campaigns, badges and activity tracking, and get `403 DEMO_READ_ONLY` on name/email/password/photo changes and on creating teachers or parents.

| Method | Route | Body / Query | Response |
|--------|-------|--------------|----------|
| POST | `/demo/login` | `{ role: 'principal' \| 'teacher' \| 'parent' \| 'student' }` — public, 20/hour per IP (parent = a parent of a 9th-A child and a 7th-A sibling, with a slip login; student = a 9th-A student with weeks of practice history — practises from the existing question bank, never triggers AI generation) | Same shape as `/authenticate/login`: `{ success, tokens: { accessToken, refreshToken, expiresIn }, user }` (user.isDemo = true). `503 DEMO_NOT_READY` / `DEMO_REBUILDING` while it is being built |
| GET | `/demo/status` | SuperAdmin | `{ ready, rebuilding, incomplete, lastFailure: { at, reason, error, attempt, retryAt \| null } \| null, school: { name, builtAt } \| null }` — `incomplete` = half-built; `lastFailure` is cleared by the next successful rebuild and is per server instance (lost on restart) |
| POST | `/demo/rebuild` | SuperAdmin — wipes and rebuilds in the background | `202 { started, message }` |

## Board Sprint (step-marked answers for CBSE Class 10 board papers)

The paper list and the free papers are public (no login); the other papers need a Board Sprint purchase. Content is exported by the ai-service tool (`python -m tools.board_sprint export`) into the backend's `src/modules/board-sprint/data/`, and only for papers whose every item passed the independent check. The list is cached for an hour (`public, max-age=3600`); a paper is `no-cache` (revalidated by ETag) so a signed-in user's first open always reaches the server, which records it in `BoardSprintOpen` (`userId, paperId, free, firstOpenedAt`; the refund rule in Terms §8).

| Method | Path | Returns |
|---|---|---|
| GET | `/api/v1/board-sprint/papers` | `{ items: [{ id, title, subject: 'maths'\|'science'\|'social-science'\|'english'\|'physics'\|'chemistry', year, totalMarks, questionCount, questionPaper, free, product: 'pack'\|'maths-basic'\|'social-science'\|'english'\|'c12-physics'\|'c12-chemistry'\|'c12-maths' }] }`, newest year first. Class 12 papers have ids `c12-…` (Class 12 Maths also has `subject: 'maths'`; tell the classes apart by the id). Free: the 2023 Class 10 Maths Standard, Science, Maths Basic, Social Science and English papers and the 2023 Class 12 Physics, Chemistry and Maths papers |
| GET | `/api/v1/board-sprint/papers/:paperId` | `{ id, title, subject, year, code, questionPaper, totalMarks, builtAt, questions }` for a free paper, or a paid paper when the signed-in user has a `PAID`, unexpired purchase **of that paper's product** in this gateway env (Maths Basic papers need `maths-basic`, Social Science papers `social-science`, English papers `english`, Class 12 papers `c12-physics` / `c12-chemistry` / `c12-maths`; Maths Standard and Science need `pack`). Otherwise `403 PAPER_LOCKED` (no content sent), `404 PAPER_NOT_FOUND`, `400` for a malformed id (ids match `^c1[02]-[a-z0-9-]{4,40}$`). Fails closed: if recording the open fails on a paid paper, the request fails |
| POST | `/api/v1/board-sprint/interest` | Demand test before the pack is on sale. Body `{ kind: 'seen'\|'want'\|'notify', source: 'list'\|'locked'\|'free-paper', paperId?, visitorId }`. `seen`/`want` need `visitorId` (a random id the browser keeps, `^[A-Za-z0-9-]{8,64}$`) and count once per browser; `notify` needs login (`401 LOGIN_REQUIRED`) and counts once per user. → `{ kind, counted, onList? }`. Rate limited (30 per 10 min per IP) |
| GET | `/api/v1/board-sprint/interest/me` | Login. → `{ onList }` |
| DELETE | `/api/v1/board-sprint/interest/notify` | Login. Leaves the notify list. → `{ onList: false }` |
| GET | `/api/v1/board-sprint/admin/interest` | SuperAdmin. → `{ totals: { seen, want, notify }, bySource: [{ source, seen, want, notify }], daily: [{ date (IST YYYY-MM-DD), seen, want, notify }] (last 14 days), opens: [{ paperId, users }] }` |
| GET | `/api/v1/board-sprint/access/me` | Login, `no-store`. Re-checks the user's open order with Cashfree first. → `{ owned (the Class 10 full pack), products: { pack: bool, 'maths-basic': bool, 'social-science': bool, english: bool, 'c12-physics': bool, 'c12-chemistry': bool, 'c12-maths': bool }, validTill: '31 May 2027' (display text), onSale }` |
| POST | `/api/v1/board-sprint/quick-account` | No login (a guest's Buy, 2026-12-16). Body `{ email, referralCode?, acquisition? }` (email trimmed + lowercased, max 254; anything else in the body is dropped, so no role or password). Makes a **Student** from the email alone (random password nobody sees, `emailVerified: false`, `signupVia: 'board-sprint'`, name taken from the email) and signs it in; mails a 7-day link to `/update-password/<token>` (using it also confirms the email). Never signs in to an existing account: an email that exists in any letter case → `409 EMAIL_TAKEN` (the card offers Log in). → `201 { tokens: { accessToken, refreshToken }, user, referral }` + the auth cookies, `no-store`; the buy card then calls `POST /orders` as usual. `403 NOT_ON_SALE` (same rule as `/orders`), `403 QUICK_BUY_OFF` (env `BOARD_SPRINT_QUICK_BUY=off`; the card falls back to `/signup`), `400` bad email. Rate limited to 10 an hour per IP |
| POST | `/api/v1/board-sprint/orders` | Login. Body `{ phone, product? }` (phone `^[6-9]\d{9}$`, sent to the gateway only, never stored; product `'pack'` (the default), `'maths-basic'`, `'social-science'`, `'english'`, `'c12-physics'`, `'c12-chemistry'` or `'c12-maths'`). Creates an order for that product at its server-set price, or reuses the open one if it is for the same product and gateway (Cashfree: under 12 min old); an open order for another product is closed first. `409 ALREADY_OWNED` means that product is owned. → `201`, Cashfree: `{ gateway:'cashfree', orderId, paymentSessionId, mode, product, resumed }`; Razorpay (default when its keys are set): `{ gateway:'razorpay', orderId, razorpayOrderId, keyId, amount (paise), currency, mode, product, resumed, prefill }`. `400` for an unknown product. `403 NOT_ON_SALE`, `409 ALREADY_OWNED`, `409 PAYMENT_IN_PROGRESS` (an attempt is still at the bank), `409 ORDER_IN_PROGRESS` (double tap), `502 PAYMENT_GATEWAY_ERROR\|PAYMENT_GATEWAY_DOWN`, `503 PAYMENTS_OFF`. Rate limited to 15 per 10 min per user |
| GET | `/api/v1/board-sprint/orders/:orderId` | Login, own orders only (`404 ORDER_NOT_FOUND`), `no-store`. Asks Cashfree, settles the row. → `{ orderId, product, status: 'PENDING'\|'PAID'\|'FAILED'\|'REFUNDED', lastAttempt (gateway payment status or null), owned (this order's product) }`. `orderId` matches `^bs_[a-f0-9]{24}_[a-z0-9]{6,12}$` |
| POST | `/api/v1/board-sprint/razorpay/verify` | Login, own orders only. Body `{ razorpay_order_id, razorpay_payment_id, razorpay_signature }` (all required; signature is 64 hex). `400 BAD_SIGNATURE` if HMAC-SHA256(`order_id\|payment_id`, key secret) does not match (nothing is marked paid); otherwise the server asks Razorpay and settles. → `{ orderId, product, status, lastAttempt, owned }`; `404 ORDER_NOT_FOUND` for another user's order |
| POST | `/api/v1/board-sprint/razorpay/webhook` | Razorpay only (no login). Verified by `x-razorpay-signature` = hex HMAC-SHA256(raw body, `RAZORPAY_WEBHOOK_SECRET`), else `401 BAD_SIGNATURE`. Events re-checked with Razorpay; answers 200 at once |
| POST | `/api/v1/board-sprint/webhook` | Cashfree only (no login). Verified by `x-webhook-signature` = base64(HMAC-SHA256(`x-webhook-timestamp` + raw body, secret)), else `401 BAD_SIGNATURE`. The body is never trusted: the order is re-read from Cashfree. Payment events settle the order; `REFUND_STATUS_WEBHOOK` closes access once refunds cover every successful payment; disputes are logged; order ids that are not ours are ignored. Answers at once (`{ type, received: true }`) and does the work right after, because Cashfree retries slow answers; a failed run is caught by the reconcile job |
| GET | `/api/v1/board-sprint/admin/sales` | SuperAdmin. → `{ env, onSale, totals: { PENDING, PAID, FAILED, REFUNDED }, revenue, products: [{ product, paid, revenue }], problems: [{ orderId, product, status, problem, amount, successPayments, createdAt, paidAt }] (last 50), recent: [{ orderId, product, status, paymentMethod, amount, paidAt, refundedAt }] (last 20) }`. No emails or phones |
| POST | `/api/v1/board-sprint/pay-links` | "Ask a parent to pay". Login (the student). Body `{ product? }` (`'pack'` default, `'maths-basic'`, `'social-science'`, `'english'`, `'c12-physics'`, `'c12-chemistry'` or `'c12-maths'`). → `201 { code (22 chars, base64url, 128 random bits), url: '<site>/board-sprint/pay/<code>', expiresAt }`. One live link per student and product (asking again returns it); links last 7 days (TTL). `403 NOT_ON_SALE`, `409 ALREADY_OWNED`, `409 PARENT_PAY_UNAVAILABLE` (Razorpay only: Cashfree's hosted page returns to a login-only page). Rate limited like `/orders` |
| GET | `/api/v1/board-sprint/pay-links/:code` | No login (the payer). → `{ firstName, product, price (the product's, in rupees), validTill: '31 May 2027', owned (that product), onSale, available }`. Only the student's first name; never their email. `404 PAY_LINK_NOT_FOUND` (wrong or expired), `400` for a malformed code. Rate limited (20 per 10 min per code + IP) |
| POST | `/api/v1/board-sprint/pay-links/:code/orders` | No login. Body `{ phone }` (the payer's, `^[6-9]\d{9}$`). Runs `POST /orders` as the link's student, for the link's product: same one-open-order rule (a student's open Razorpay order is reused, `resumed: true`), same errors. The Razorpay `prefill` carries only `{ contact }` (no student email). The row gets `via: 'parent-link'`; the receipt goes to the student's email |
| POST | `/api/v1/board-sprint/pay-links/:code/razorpay/verify` | No login. Same body and checks as `/razorpay/verify`, limited to the link's student's orders (`404 ORDER_NOT_FOUND` otherwise). → `{ orderId, status, lastAttempt, owned, firstName }` |
| GET | `/api/v1/board-sprint/pay-links/:code/orders/:orderId` | No login, `no-store`. Same as `GET /orders/:orderId` for the link's student. → `{ orderId, status, lastAttempt, owned, firstName }` |
| POST | `/api/v1/board-sprint/requests` | "I want this" for packs not made yet (Class 12 past-paper pages). Body `{ product: 'c12-<subject slug>' (^c12-[a-z][a-z0-9-]{1,40}$), kind: 'want'\|'notify', visitorId }`. `want` needs `visitorId` and counts once per browser per product; `notify` needs login (`401 LOGIN_REQUIRED`), once per user per product. → `{ product, kind, counted, onList? }`. Same rate limit as `/interest` |
| GET | `/api/v1/board-sprint/requests/me` | Login, `no-store`. → `{ products }` the user asked to be emailed about |
| GET | `/api/v1/board-sprint/admin/requests` | SuperAdmin. → `{ products: [{ product, want, notify }] }`, most wanted first |

**Purchases (`BoardSprintPurchase`)**: `{ userId, orderId, product? ('pack'\|'maths-basic'\|'social-science'\|'english'\|'c12-physics'\|'c12-chemistry'\|'c12-maths'; none on rows from before 2026-12-12 = 'pack'), gateway ('cashfree'\|'razorpay'), cfOrderId, rzpOrderId, rzpPaymentId, env, amount (the product's price), currency: 'INR', status, validTill (2027-05-31 23:59 IST), paidAt, cfPaymentId, paymentMethod, successPayments, lastAttempt, problem?, checkedAt, refundedAt, receiptSentAt, receiptTries, via? ('parent-link': paid from a parent link) }`. At most one `PENDING` order per user and env (partial unique index). Only Cashfree saying the order is `PAID`, with every successful payment exactly the row's amount in INR, makes a row `PAID`; a `FAILED` row that later succeeds still counts (`LATE_SUCCESS`). `problem` flags rows for a person: `DUPLICATE_PAYMENT` (more than one successful payment on one order), `DUPLICATE_PURCHASE` (a second paid order for the same user and product), `AMOUNT_MISMATCH`, `LATE_SUCCESS`, `CREATE_FAILED`. A reconcile job settles open orders every 10 minutes and retries failed receipt emails (up to 5 tries). Env: `CASHFREE_APP_ID`, `CASHFREE_SECRET_KEY`, `CASHFREE_ENV=sandbox|production`, `BOARD_SPRINT_ON_SALE=true` (sells only with production keys; `sandbox` sells on sandbox keys, local testing only) (the frontend's `VITE_BOARD_SPRINT_ON_SALE` shows the Buy button).

**Parent links (`BoardSprintPayLink`)**: `{ code (unique), userId, expiresAt (TTL index, 7 days), createdAt }`. **Requests (`BoardSprintRequest`)**: `{ product, kind: 'want'|'notify', visitorId?, userId?, createdAt }`; unique per product + kind + visitorId (`want`) and per product + kind + userId (`notify`). Kept apart from `BoardSprintInterest` so that collection's unique indexes did not change.

`questions[]`: `{ number, section, marks, stem, pages[], parts[], answerAny? }`; `answerAny` (English: grammar, "any four of five", "any two of three") = the student answers any N parts and only the best N part scores count, so the question's marks are N × a part's marks; `parts[]`: `{ label (case-study sub-question or null), marks, choices[] }`; `choices[]` (the OR alternatives, else one): `{ id, label, text, options (A–D or null), hasFigure, figureNote, chapter, solution: { steps: [{ text, earns, marks, pool? }], pools?, final, needsDiagram, diagram } }`. `pools` (Social Science "any N points" answers): `[{ id, marks, label }]`; a step with `pool` belongs to that pool, and the part's score is the fixed steps' marks plus, per pool, the ticked steps' marks capped at the pool's `marks` (all capped at the part's marks). A pool may end with the step "Another correct point from the chapter that is not listed above" where CBSE accepts any other relevant point. A student answers one choice per part, so a part's marks count once; parts add up to `totalMarks`. Text holds LaTeX in `$...$` / `$$...$$`. `pages` are page numbers of the hosted question-paper PDF (`questionPaper#page=N` shows a figure).

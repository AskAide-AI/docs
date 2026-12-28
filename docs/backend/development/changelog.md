---
title: "AskAide AI - Changelog"
description: "Chronological changelog for the backend: what changed in each release, from the first version to the latest unreleased work."
sidebar_position: 430
---

# AskAide AI - Changelog

All notable changes to this project are documented in this file.

---

## [Unreleased]

### Added
- **Board Sprint** (2026-12-07 to 2026-12-18) — new `/board-sprint` module: free 2023 papers with step-marked answers, per-subject packs for Class 10 and 12, Razorpay checkout (Cashfree kept dormant), parent pay links, pack requests, and buying with only an email address. Prices are on the [pricing page](https://askaide.in/pricing).
- **Automatic absence alerts** (2026-12-14) — parents linked to a child now get the absent or half-day alert in the app 15 minutes after the register is saved, with corrections and a hold when more than half a section is marked away.
- **Announcements to named users** (2026-12-11) — up to 50 recipients by email or name.
- **Resolved feedback notice** (2026-12-12) — a SuperAdmin can tell the sender their report was fixed.
- **Study class** (2026-12-13) — `studyClass` is saved for students without a school; `PUT /profile/study-class`.
- **Admin metrics** (2026-12-07 to 2026-12-10) — failed question jobs can be retried (one, or the latest few staggered), demo school count, and more engagement, feedback and user detail metrics.
- **Feedback type, context, reply number and delete** (2026-12-04) — `POST /feedback` takes an optional `category` (`wrong_question`, `app_problem`, `hard_to_understand`, `idea`; an unknown value is stored as empty) and short `context` strings: `path`, `questionId`, `sessionId`, `version`, `device` (a summary such as "Android Chrome 126, 390x844", never a raw user agent) and `error` (a message only, no stack). `replyNumber` (a 10-digit mobile) is stored for Teacher and Principal accounts only and dropped for everyone else; a malformed one is `400 INVALID_PHONE`. The limit is now 10 an hour per signed-in user and 5 an hour per IP for guests (a class on one school network no longer shares one IP bucket). The admin inbox filters on `?category=`, the Google Sheet mirror puts the type in front of the text, and SuperAdmin can delete a message permanently with `DELETE /feedback/admin/:id` (`400` for a bad id, `404` when not found).
- **Teacher quiz list status and counts** (2026-12-04) — `GET /quiz/teacher/:teacherId` rows carry `effectiveStatus`: a published quiz past its deadline reads `closed` (nothing is written; the stored status stays `published`). `?status=` filters on it, and the response has `counts` `{ total, draft, published, closed }` for the whole list. `GET /quiz/questions/search` no longer requires `chapterIds`: none means every chapter of the subject, and a subject with no chapters returns an empty list.
- **Fees: student names on invoice rows** (2026-12-04) — `GET /fees/invoices` and `GET /fees/defaulters` rows carry `studentName`, `admissionNo` and `classSection`, so the fee counter shows names instead of ids.
- **Fee ledger and UDISE+ student list CSV** (2026-11-20) — `GET /fees/collections/export` (principal or SuperAdmin) downloads the payment ledger for an IST date range, one row per payment with refunds negative. `GET /school/students/export` downloads the school's current students (a TC takes a student off) in UDISE+ census order, with blank cells for anything not entered and no Aadhaar column. Both use one CSV helper: UTF-8 with a byte-order mark so Excel shows Hindi names correctly, CRLF line ends, and a leading apostrophe on any text cell starting with `=`, `+`, `-` or `@` so a name cannot run as a formula. CORS exposes `Content-Disposition` (2026-11-23) so the browser keeps the server's file name.
- **Year-end promotion with history and undo** (2026-11-19) — `GET /promotion/preview`, `POST /promotion/run` and `POST /promotion/:runId/undo` (principal of the school, or SuperAdmin with `schoolId`), and `GET /school/students/:studentId/years`. The whole school moves up one class in one database transaction: each student goes to the next class in the same section name (a missing section is created), students in the highest class pass out (marked as left, like a TC), and chosen students are kept back. Each student gets a `StudentYear` row for the finished year, the school's current year moves on, and one `PromotionRun` per school and year can be live (`409 ALREADY_PROMOTED`). `409 PLAN_CHANGED` means the class lists changed since the preview and nothing was written. The last run can be undone for 30 days (`409 UNDO_TOO_LATE`, `ALREADY_UNDONE`). New models `PromotionRun` and `StudentYear`.
- **Class teachers; attendance and marks follow the section's teachers** (2026-11-19) — a section can name a class teacher (`classTeacherId` on `PUT /sections/:id`, a teacher or principal of the same school, else `400 NOT_A_SCHOOL_TEACHER`). Once set, only they or the principal mark the day's attendance. Period attendance also admits a teacher in the section's published timetable or that day's substitute, and marks also admit the teacher the live timetable gives that subject. A section with no class teacher and nothing timetabled stays open to every teacher. A refused write returns `403 NOT_SECTION_TEACHER` naming who can.
- **Academic year master and medium of instruction** (2026-11-19) — fee structures, invoices, exam plans, timetable versions and TCs accept an academic year in any common spelling (`2026-27`, `2026–27`, `2026/27`, `2026-2027`) and store `2026-27`; two years that are not consecutive are refused. A school gets `currentAcademicYear` (`null` means the calendar default, with the year starting in April, India time) and `mediums` from the UDISE+ list, set with `PATCH /school/:id/academic` (principal of the school or SuperAdmin; `400 BAD_ACADEMIC_YEAR`, `BAD_MEDIUM`, `MISSING_FIELDS`). A section takes an optional `medium`.
- **Absence messages in Devanagari, office alert list and mark-sent** (2026-11-19) — the queued Hindi message is now real Devanagari and names the child. `GET /attendance/absentee-alerts` lists the day's messages with the parent's normalised number and both texts; `POST /attendance/absentee-alerts/:id/sent` marks one sent (`AbsenteeEvent.sentAt`, `sentBy`). The office sends from its own phone through a `wa.me` link, so there is no paid messaging.
- **Soft email confirmation** (2026-11-19) — an email signup gets `emailVerified: false` and a 7-day single-use link, mailed in the background (a mail failure never fails the signup; only the SHA-256 hash of the token is stored). `POST /authenticate/verify-email-link` confirms it and `POST /authenticate/resend-verification` (signed in, 3 an hour per IP) sends a new one. Nothing is gated on it yet. Google signups and a confirmed email change set `true`; older and imported accounts have no value.
- **httpOnly auth cookies and CSRF origin check** (2026-11-19) — `cookie-parser` is mounted (the cookie branch of `auth` was dead code before). Login, Google sign-in, signup, demo sign-in and refresh also set `aa_at` (access, path `/`) and `aa_rt` (refresh, path `/api/v1/authenticate`) as httpOnly cookies, with `Secure` in production, `COOKIE_SAMESITE` (default `lax`) and an optional `COOKIE_DOMAIN`; logout clears them. `auth` takes the `Authorization` header first, else `aa_at`; `/refresh` and `/logout` take the body token first, else `aa_rt` (`400 MISSING_REFRESH_TOKEN` with neither). A state-changing request signed in by cookie only must come from an allowed `Origin` or `Referer` (the CORS allowlist), else `403 CSRF_ORIGIN`. The JSON body still carries the tokens, and the cookies only reach the API from the app's origin when the API is on the app's own site, so the frontend keeps using the header until then.
- **AI insights cache and daily limits** (2026-11-19) — a shared cache (`src/shared/utils/cache.js`): Redis when `REDIS_URL` is set, otherwise an in-process LRU (`CACHE_MAX_KEYS`, default 5000); it never throws and shares one in-flight computation per key. A student's chapter or subject insight is cached until their progress there changes (at most a day), a teacher's class insight for 3 hours, and `X-Insight-Cache` says `hit`, `miss` or `stale`. Each user has a daily number of fresh insights (`AI_INSIGHTS_DAILY_LIMIT` 20, teachers `AI_TEACHER_INSIGHTS_DAILY_LIMIT` 30); past it they get their last insight again, or `429 AI_DAILY_LIMIT`. A `dailyQuota` middleware caps teacher AI generations (`POST /ai-assistant`, `/continue`, `/stream`; `AI_AGENT_DAILY_LIMIT` 40, SuperAdmin exempt) and sends `X-Daily-Limit` and `X-Daily-Remaining`. Limits reset at midnight IST. Adds `ioredis`.
- **Study history filters on the server** (2026-11-19) — `GET /sessions/user/:userId` takes `period=today|week|month` (IST calendar days: today, the last 7 days including today, the last 30) and `answered=1` (drop sessions with no answers). `pagination.totalItems` counts the same filtered rows.
- **Class-link classes in my-assignments** (2026-11-19) — `GET /teacher-dashboard/:teacherId/my-assignments?includeLinks=1` also lists the classes of the teacher's active class join links, with 0 students until someone joins, so a teacher who signed up alone can pick a class for the paper generator.
- **Question generation job stage** (2026-11-19) — the poll response carries `stage` (`starting`, `writing`, `saving`) while the status is `generating`, so the practice screen can say more than a spinner.
- **Student address** (2026-11-19) — an optional home address (one line, up to 300 characters, line breaks become commas) on the student record, through import and the edit form, printed on the TC and included in the UDISE+ list.
- **Demo status fields** (2026-11-19) — `GET /demo/status` adds `incomplete` (half-built) and `lastFailure` (`at`, `reason`, `error`, `attempt`, `retryAt`), which the next successful rebuild clears.
- **Phone push notifications** (2026-11-18) — web push, off until `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` and `VAPID_SUBJECT` are all set (generate once, never rotate: subscribed phones are tied to the public key). New `PushSubscription` model (one row per device: `endpoint` unique, `keys`, `userAgent`, and `day` / `sentToday` / `lastSentAt` for the daily cap) and three routes under `/notifications/push`: `GET /key` (`{ publicKey }`, `null` when push is off), `POST /subscribe` (the endpoint must be a known browser push service, otherwise `400 BAD_PUSH_ENDPOINT`; a device moves to the account that subscribes last; at most 10 devices per account) and `POST /unsubscribe` (`{ removed }`). A brand-new bell row pushes (not a folded or already-read row, and never `badge_earned`), at most 3 automatic pushes per device per India day and none from 9:30 pm to 7 am IST. A `404` or `410` from the push service deletes the device. Announcements push to every subscribed device of their recipients right after the send, in the background, 20 at a time, without the daily cap or quiet hours; `Announcement.pushedCount` records how many devices were reached (`null` while pushing, or when push is off). Withdrawing cannot recall a push already shown.
- **SuperAdmin announcements** (2026-11-18) — new `announcement` module at `/announcements` (SuperAdmin only). `POST /announcements/audience` counts who a message would reach, `POST /announcements` writes one `announcement` bell row per active, non-demo user of the chosen roles (optionally one school), `GET /announcements` lists them with read counts, and `DELETE /announcements/:id` withdraws one (bell rows deleted, record kept as `withdrawn`). A unique `requestId` per Send click means a repeat returns `409 DUPLICATE_ANNOUNCEMENT`. The link must be an in-app path. Phone push for announcements followed the same day (see below). The notification list gains the `announcement` type.
- **School-only classes** (2026-10-30) — Nursery, LKG, UKG and 1st to 5th exist as classes with `schoolOnly: true`, for sections, import, fees, attendance, timetable, gradebook, TCs and the parent School card. Practice screens never show them. `GET /classes` returns practice classes only unless `?schoolOnly=include`. `npm run seed:school-classes` creates them with their basic subjects.
- **Parents pay fees by UPI** (2026-10-30) — a principal saves the school's own UPI ID and payee name in fee settings. A parent pays in their UPI app and sends the 12-digit UTR with `POST /parent-dashboard/child/:childId/fees/upi-claim`, which records a PENDING payment (`source: 'parent'`). Staff see claims at `GET /fees/payments/pending` and confirm or reject (with a reason the parent sees) through `/fees/payments/:id/reconcile`. One open claim per child; a UTR can be used once per school. No gateway, no per-payment fees.
- **Login slips for students** (2026-10-30) — `GET /student-logins`, `POST /student-logins` and `POST /student-logins/renew`, working like parent logins. Only imported students of Class 6 and above get a slip. A section batch skips students who already use their login.
- **Student records** (2026-10-29) — optional date of birth, gender, parents' or guardian's names, category, nationality, first admission date and class, PEN and APAAR ID, saved on the student and printed on the TC and report card. Set through optional import columns or `PATCH /school/students/:studentId/record` (principal); `GET` reads it with its history. A re-import only fills blank fields. Every change is logged. Aadhaar numbers are never stored.
- **TC approval, cancel and the Classes 1 to 8 rule** (2026-10-29) — a teacher's TC request is `PENDING` until the principal approves (`POST /tc/:tcId/approve`) or rejects it (`/reject`, with a reason). An issued TC can be cancelled (`/cancel`, with a reason): the number is never reused and the student returns to the class list. `GET /tc` lists the school's queue. Classes 1 to 8 are never blocked for dues (Right to Education Act); the TC is issued and the dues stay on the fee record.
- **Written questions for printed papers** (2026-10-19) — papers can carry assertion-reason, 2/3/5-mark and case-based questions from the new `paperquestions` collection (`PaperQuestion` model), kept apart from the student practice bank so practice, quizzes and SEO pages never see them. Only `live` questions (set by a person) are picked. Marks follow the type (1/1/1/2/3/5/4). New `POST /question-paper/public/availability` returns the ready count per type for chosen chapters (written types count live questions only; shares the swap rate limit). Papers save marking schemes and case-study parts; teachers can add their own written questions (`PUT /:paperId` recomputes `totalMarks` and `questionIds` from `items`).
- **Homework loop** (2026-10-18) — a quiz set as homework shows each assigned student as done, in progress, not done or never logged in, with the best score and a "very fast, check" hint (`GET /quiz/:quizId/students`, the quiz's teacher only). `POST /quiz/:quizId/remind` sends one `homework_reminder` bell notification per student who has not finished, once per quiz. `PATCH /quiz/:quizId/deadline` only moves a published quiz's deadline later. The parent School card lists this IST week's homework and the next 7 days (never questions or answers).
- **Parent view of the child's school** (2026-10-11) — `GET /parent-dashboard/child/:childId/school` (optional `?month=YYYY-MM`) returns the child's attendance for the month, fees due, overdue and next bill with receipts, published report cards (provisional until the plan is locked) and school notices. Receipt and report-card print data is at `/child/:childId/receipts/:receiptNo` and `/child/:childId/report-cards/:planId`. Read-only, and only through the parent's link to the child.
- **School notices** (2026-10-11) — new `notice` module at `/notices`. A principal posts to the whole school, a class or a section; a teacher posts to a class or section. Authors and principals can edit (marked as edited) or delete. Parents see the last 60 days of their child's notices and mark them seen with `POST /parent-dashboard/notices/read`. Staff see "seen by X of Y".
- **Parent logins on password slips** (2026-10-11) — `GET /parent-logins` lists a section's families, `POST /parent-logins` issues logins for a section and `POST /parent-logins/renew` renews one student's family. Children who share a parent phone get one login. The login ID is the 10-digit mobile number, or `<school code>-<admission no>` without one. The 8-character password is returned once, for the printed slip. A reprint renews only families who have not logged in since their last slip.
- **School fee collection** (2026-10-11) — new `fees` module at `/fees`, with amounts stored in paise and returned in rupees. Fee heads, structures with instalments and due dates, invoice generation (including "all instalments" to bill the year ahead), defaulters, concessions and cancellations. One payment can settle several bills with one receipt (`POST /fees/payments/collect`), and a principal can give an advance-payment discount of 0 to 50% per structure. Cash and bank transfers settle at once; UPI and online stay pending until reconciled. A refund is a new row that points at the original payment, and a payment can be refunded once. The day book is `GET /fees/collections`.
- **Principal "Today at my school"** (2026-10-11) — `GET /principal/today` returns counts only: attendance (present %, sections not yet marked), fees collected today, this month and overdue, pending UPI, staff away and substitutions, and TCs issued this month.
- **Attendance registers** (2026-10-11) — new `attendance` module at `/attendance`. Daily registers per section (`PRESENT`, `ABSENT`, `HALFDAY`, `LEAVE`), optional period registers, staff attendance with leave types, and day locks. A teacher can still submit a register up to 2 days back; after a lock only the principal can edit, with a reason. Absences are recorded as `AbsenteeEvent` rows for absence messages, but no job sends them yet.
- **Timetable and substitutions** (2026-10-11) — new `timetable` module at `/timetable`. A principal publishes a weekly grid version that takes effect from its start date, with clash checks for teachers and sections. Substitutions cover an absent teacher's periods, and a free-teacher list helps the principal pick a cover.
- **Gradebook** (2026-10-11) — new `gradebook` module at `/gradebook`. Exam plans (DRAFT, PUBLISHED, LOCKED) with weighted exams, mark sheets per section, subject and exam (an absent student is left out of averages), and published report cards with a weighted percentage, a grade and attendance %. A published report card is a fixed snapshot, and the school publishes no class ranks.
- **Bulk student import and transfer certificates** (2026-10-11) — `POST /school/import-students` takes up to 500 rows per call, with admission numbers unique per school. `POST /tc/request` issues a transfer certificate and `GET /tc/:studentId` reads it. A student with open dues gets a `BLOCKED` record unless the principal overrides it with a reason. An issued TC marks the student as having left, so no new attendance or fee bills are created.
- **Public demo school** (2026-10-11, practice data 2026-10-13) — a public school with passwordless sign-in. `POST /demo/login` takes `role` (`principal` by default, `teacher`, `parent` or `student`) and returns the normal login shape, limited to 20 requests per hour per IP. The school is rebuilt every night at 02:00 IST (`demoScheduler.js`) with seeded students, fees, registers, marks, practice activity and streaks. `GET /demo/status` and `POST /demo/rebuild` are for SuperAdmin. Demo accounts cannot change their profile or password, or create teachers or link parents to children (`403 DEMO_READ_ONLY`). Demo rows are left out of metrics, leaderboards and public stats.
- **Question coverage and bulk fill-gaps** (2026-10-11) — `GET /questions/coverage` (Teacher or SuperAdmin, optional `classId`) gives per-chapter coverage counts. `POST /questions/generate/missing` (SuperAdmin, `classId` and `limit` 1 to 10, default 3) starts generation for chapters without questions, a few at a time. It uses the same race-safe claim as on-demand generation, and chapters without topics are reported and not started.
- **Evening streak nudge** (2026-10-11) — students who practised in the last 7 days but not today get one `streak_reminder` bell row in the 5 pm IST job. The text says the streak is at risk if it is still live, and invites them back otherwise. Students quiet for longer than a week get nothing.
- **In-app notifications** (2026-10-10) — new `notification` module with `GET /notifications`, `GET /notifications/unread-count` and `POST /notifications/read`. Events are grouped per user, type, target and IST day, and rows expire 60 days after their last event. Written on challenge plays, referral joins, referral gifts (both sides), badges and class-link joins. A daily job at 5 pm IST (`notificationScheduler.js`) sends gift reminders and teacher milestone notices.
- **Teacher class join links** (2026-10-10) — `teacher` module, routes at `/teacher-classes`. A teacher creates a `/join/:code` link per class + subject (+ section); a student who joins gets a normal `TeacherStudent` row (`joinedVia`). A self-signed-up teacher gets a private `independent` school on the first link. Class report unlocks at 10 students who practised after joining, Champion Teacher certificate at 25. Google signup accepts `accountType: 'Teacher'` when it creates the account.
- **Challenge a friend** (2026-10-10) — new `challenge` module, routes at `/challenges`. A finished session becomes a `/c/:code` link; friends play the same multiple-choice questions without logging in, scored on the server. Guests get a single-use claim token that links the attempt to the account they sign up with. The owner is emailed for the first 10 plays. New badges: Challenger, Challenge Champion, Squad Starter, Squad Leader, Class Captain.
- **Referral rewards after activation** (2026-10-10) — email and Google signup both credit a new account (under 24 hours old) to its inviter, from an invite link or a challenge. Both sides get one practice-paper credit and one bonus streak freeze once the friend has answered 10 questions; practice answers and answered challenge questions both count. At most 10 rewarded friends per referrer per month. New `POST /referral/rewards/practice-paper` spends a credit. Opening the referral screen re-checks recently joined friends and returns fresh credit counts. Signup stores first-touch `acquisition` details on the user.
- **Daily-active tracking** (2026-10-07) — the `auth` middleware records one `useractivitydays` row per user per IST day and sets `User.lastActiveAt`. Writes are throttled to once per user every 15 minutes, are not awaited, and never fail the request.
- **Profile name and email change** (2026-10-04) — `PUT /profile/name`, `POST /profile/email/request-change` and `POST /profile/email/confirm-change`. The email changes only after the 6-digit code sent to the new address is entered; the code expires after 10 minutes and allows 5 tries. Both email routes are limited to 10 requests per 15 minutes per IP.
- **Public question preview + chapter counts** (2026-07-12) — question module now exposes a public preview endpoint and per-chapter question counts consumed by the admin Chapter Management screen.
- **Admin "Generate Questions" trigger** (2026-07-12) — admins can trigger question generation for a chapter on demand from the admin UI.
- **`correctAnswer` in `getPublicQuestionsBatch`** (2026-07-10) — the public questions batch response now includes `correctAnswer` (tests updated accordingly).

### Fixed
- **Hindi and Sanskrit questions** (2026-12-07) — the duplicate check kept only Latin letters, so these questions were dropped.
- **Campaign failures** (2026-12-07) — the failure reason is now saved.
- **Each question text served once per session** (2026-12-04) — older generation runs left the same question stored under different ids, so one question could appear 2 to 4 times in a session. The batch endpoint now skips stems already answered in the session and repeats inside the batch. No database change.
- **"Today" in the student dashboard is the IST day** (2026-12-04) — it used the server's UTC day, so a student answering at 2 am or 11 pm IST saw the wrong day's totals.
- **Typed fill-in answers marked loosely** (2026-11-24) — a fill-in-the-blank answer was compared with `===`, so a different capital letter or an extra space was wrong. It now ignores letter case, spaces, a hyphen between two letters, a trailing full stop and subscript digits (`CO₂` equals `CO2`); letters and digits still have to match, and multiple choice stays exact.
- **Printing login slips no longer resets students already using the app** (2026-11-24) — an account that has signed in but never had a slip counts as already using its login, so a section print leaves its password alone. The reset itself is conditional on the account still never having signed in.
- **Saving a school keeps its letterhead fields** (2026-11-19) — `PUT /school/:id` wrote only the name and code, so address, board, phone, email and website could not be corrected. It now updates the fields sent; address and board cannot be blanked.
- **Reconcile and refund commit in one transaction** (2026-11-19) — both used to flip the payment first and move the bills one by one, so a crash midway left a settled receipt with only some bills moved and nothing could repair it. The payment write and every bill update now commit together (new `withTransaction` helper, which forces the read preference to primary). Audit rows are written after the commit.
- **A fee structure bills only students of its class** (2026-11-19) — a Class 9 structure could be billed to a Class 10 student. Structures now require a class (`400 CLASS_REQUIRED`, `404 CLASS_NOT_FOUND`) and bill generation refuses a student in another class or with no section (`400 WRONG_CLASS`, naming both classes). Structures saved before this rule are still billable.
- **TC for a student with no known class** (2026-11-19) — such a student is no longer dues-blocked: nothing shows the child is in Classes 9 to 12, so the Right to Education "issue forthwith" rule wins, the TC is issued and the dues stay on the fee record (`rteDues: true`).
- **Daily challenge scored on the server, atomically** (2026-11-19) — completion counted the client's `isCorrect`, so any score could be posted, and saved with read-modify-save. It now scores against the challenge's own questions (one answer each, trimmed, case-insensitive), completes with one guarded update, and returns the first result on a repeat. New challenges draw multiple-choice questions only, and today's challenge carries `questionType`.
- **Replayed answer batches are saved once** (2026-11-19) — the app replays queued offline batches word for word, and `POST /user-answers/batch` inserted them again, inflating session totals, topic attempts, streak days and referral gift progress. Answers already saved (same session and question) are dropped before insert, duplicate-key races are tolerated, and only the new rows count towards progress. A unique `{ sessionId, questionId }` index backs this up; a database that already holds duplicates removes them first with `src/modules/progress/scripts/dedupeUserAnswers.js` (a dry run unless `--apply`).
- **Security hardening** (2026-11-19) — request input is stripped of MongoDB operator keys (`$ne`, `$where` and so on) in body, query and params before it reaches a controller, so `{ "email": { "$ne": null } }` cannot turn a lookup into "match anything" (dotted keys are kept; removed paths are logged, never values). `GET /school` and `GET /school/:id` return only the caller's own school unless SuperAdmin, and another school's id is a `404`. The global rate limiter skips loopback IPs only when `NODE_ENV=development`: elsewhere a loopback `req.ip` can mean an untrusted proxy hop that would exempt every request, including when `NODE_ENV` is unset.
- **One OTP model** (2026-11-19) — two copies existed, and the auth-module copy defaulted `createdAt` once at load, so with the 5-minute expiry an OTP created more than about 5 minutes after boot could be swept almost at once. The auth module now uses the shared model, whose `createdAt` defaults per document, and OTP mail logs no longer carry the address.
- **Demo rebuild retries and repair** (2026-11-19) — a rebuild that died halfway (a network error mid-wipe) left sections and fee structures gone but the school row in place, so the start-up check never fired and the public demo stayed broken. A failed rebuild is now retried twice, 3 and 10 minutes later; a school with no sections counts as broken, and both the start-up check and a demo sign-in rebuild it (the sign-in answers `503 DEMO_NOT_READY`).
- **Question generation recovery and retry cap** (2026-11-19) — a failed job used to restart every 2 minutes while a student polled, forever. Consecutive failures are counted (`failedAttempts`); after 3 the retry waits 6 hours and the student sees a friendly message, and any success resets the count. A running job writes a heartbeat every 30 seconds, so a dead one is restarted by the next poll after 90 seconds instead of 5 minutes (jobs without a heartbeat keep the 5-minute rule). Bulk generation can take over a job left `processing` for 30 minutes, skips chapters that failed 3 times in the last 6 hours, and `GET /questions/coverage` reports `generating`, the number of jobs running.
- **Public preview matches more chapters** (2026-11-19) — the slug match also handles the singular strand prefix ("ECONOMIC: 3. MONEY AND CREDIT") and a leading "The" ("10. The Human Eye and the Colourful World"), so those chapters' public pages find their questions.
- **Public chapter order** (2026-11-02) — public pages list chapters in NCERT order, by the number at the start of the chapter name.
- **Login for an unknown identifier** (2026-11-02) — an identifier that matches no account now gets the same `401` response as a wrong password, so logins cannot be used to find out which accounts exist.
- **Challenge double submit** (2026-11-02) — a signed-in player who submits the same challenge twice at once gets the first result back instead of a second attempt. A student can have only one `ISSUED` TC.
- **Teachers and principals stay inside their own school** (2026-10-29) — the parent-student and teacher-student linking routes and `POST /student/create` now use the caller's school, and every student or teacher id must belong to it.
- **Quiz sets for some sections** (2026-10-18) — a quiz set for certain sections is visible and startable only to students with a `TeacherStudent` row in those sections, not to the whole class.
- **Parent overview class name** (2026-10-13) — each child shows their real class, not "Class 1".
- **Refresh tokens no longer log users out by mistake** (2026-10-11) — retrying the same refresh token 2 to 60 seconds after it was rotated returns a fresh pair, which covers responses lost to network drops. Under 2 seconds it is still treated as a race and refused, and a token is still single-use.
- **Fee payments under double clicks and races** (2026-10-11) — a repeated "record payment" submit returns the first receipt, invoice money changes are one atomic update, a UTR already used on another bill is refused (`409`), and record, reconcile and refund check the caller's school before writing.
- **Parent school card on non-school days** (2026-10-11) — Sundays and holidays read as "no school today", not "not marked".
- **Keep-alive pings this service** (2026-10-11) — the 14-minute ping uses `RENDER_EXTERNAL_URL` and runs only on Render. Unsubscribe links use `BACKEND_URL`, then `RENDER_EXTERNAL_URL`, then localhost, with no hard-coded production URL.
- **Quiz attempts** (2026-10-10) — `POST /quiz/:quizId/start` starts an attempt or returns the one in progress as `{ attempt, questions, quiz }`, with the saved answers in `attempt.answers` and no answers in the questions; shuffled questions keep one order per attempt. The student quiz list shows published quizzes with a working `canAttempt`, `GET /quiz/student/history` pages correctly, teacher analytics include the per-question analysis, and the result carries `attempt.canRetry`.
- **Parent dashboard child routes** (2026-10-10) — the validators check only the ids in the path (`childId`, `subjectId`); the parent comes from the token.
- **Topic names** (2026-10-10) — the mastery summary and the daily challenge show the topic's title.
- **Failure bodies** (2026-10-10) — `use-freeze` and daily-challenge `complete` failures return `success: false`.
- **Leaderboard ranks this week** (2026-10-10) — `GET /leaderboard` now ranks answers from Monday 00:00 IST and returns each student's first name.
- **Public question preview matches more chapters** (2026-10-05) — the slug match ignores a Social Studies strand prefix ("Geography: ") and pools questions from duplicate chapters with the same name.
- **Night Owl / Early Bird badges use IST** (2026-10-05) — the session hour is now read in `Asia/Kolkata`, not UTC.
- **Refresh tokens are single-use** (2026-10-04) — `/authenticate/refresh` claims and revokes the token in one atomic update, so two refreshes sent at the same moment cannot both get new tokens. A failed referral during signup no longer breaks the signup.
- **Schema indexes built at startup** (2026-10-04) — after connecting, the server calls `createIndexes()` for every model in the background. Mongoose's automatic index build does not run under the `secondaryPreferred` read preference, so TTL and unique indexes (for example on refresh tokens and question-generation jobs) were missing. Duplicate index declarations on refresh tokens, goals and referrals were removed.
- **Study configuration ignores bad class IDs** (2026-10-04) — blank or invalid `classIds` no longer cause a 500.

### Changed
- **Account deletion** (2026-12-08) — `DELETE /profile/delete` is now a soft delete; personal data is erased after 30 days.
- **Email** (2026-12-08) — mail goes through Brevo when `BREVO_API_KEY` is set.
- **Fill-in-the-blank marking** (2026-12-12) — a few listed synonyms are accepted.
- **AI assistant replies** (2026-12-16) — a message that is not a content request returns `200` with `replyOnly` and `messageKind`.
- **Comeback nudge replaces the daily streak push** (2026-12-04) — the 5 pm streak nudge (up to 7 pings in a row) is replaced by one `streak_reminder` at 7 pm IST on day 1, 3 and 7 since a student's last signed-in visit, and nothing after day 7. Any visit resets the count, so a returning student is never pinged. Students who signed up and never practised are included. The text depends on the case (first session, a live streak ending, a plain comeback), names the last chapter practised and, for Class 10 and 12, shows the days left to the board exams. The 5 pm job keeps gift and teacher reminders only.
- **Leaderboards cached for 2 minutes, with indexes** (2026-11-19) — the weekly and subject leaderboards are computed once per window (`LEADERBOARD_CACHE_SEC`, default 120) and `UserAnswer` gains indexes on `{ createdAt }` and `{ subjectId, userId, questionId }`. `GET /student/get-all` is newest first, capped at `MAX_STUDENT_LIST` (default 5000) and returns plain objects, and the principal dashboards read only the progress fields they use.
- **Backend CI** (2026-11-19) — a GitHub Actions workflow runs the Jest suite on every push and pull request to `main` and every Monday at 09:00 IST. Lint runs but does not block yet.
- **Referral gift unlocks at 3 answers** (2026-10-11) — both people get the practice-paper credit and the bonus streak freeze once the friend has answered 3 questions (was 10). The share text says 3 too.
- **Refresh token lifetime and limit** (2026-10-11) — refresh tokens last 30 days (was 7) and each user keeps up to 10 active ones (was 5), revoking the oldest first. Governed by `REFRESH_TOKEN_EXPIRY` and `MAX_REFRESH_TOKENS`, with the rotation grace set by `REFRESH_GRACE_MS` (default 60 s) and `REFRESH_GRACE_COOLDOWN_MS` (default 2 s).
- **Own-data routes** (2026-10-10) — new `isSelfOrSuperAdmin(param)` guard: `/teacher-dashboard/:teacherId/...` and the progress routes keyed by `/:userId` (streaks and `use-freeze`, daily challenge, `/progress/user`, `/user-answers/user`, badges, NPS check) serve only that user or a SuperAdmin (`403 NOT_YOUR_DATA`). `canAccessUser` (sessions, share cards) means own records or SuperAdmin; teachers, parents and principals see students through their dashboards.
- **Principal school scope** (2026-10-10) — new `principalSchoolScope` middleware keeps a principal's `/teacher`, `PUT /school/:id` and section writes inside their own school (`403 NO_SCHOOL` without one; `403 NOT_YOUR_SCHOOL` for another school; 404 for another school's teacher or section). SuperAdmin has no limit.
- **Quiz access** (2026-10-10) — `GET /quiz/:quizId` needs the quiz's teacher or a SuperAdmin; `GET /quiz/teacher/:teacherId` also admits SuperAdmin.
- **Public profile stats** (2026-10-10) — `GET /profile/public/:userId` includes a student's `streak` and `stats` (`questionsAnswered`, `accuracy`, `subjectsCount`).
- **Password rule relaxed** (2026-10-04) — 8 to 128 characters with at least one letter and one number. Applies to signup, reset and change.
- **Answer options shuffled** (2026-10-04) — the practice and free-trial batches shuffle each question's options as well as the question order.
- **Registration rate limit raised 3 → 10 req/hour** (2026-07-14) — `registerLimiter` in `src/modules/auth/routes/auth.routes.js`. The old 3/hour was too tight for classroom onboarding and shared-IP schools; the message copy is unchanged.
- **Login rate limit raised 5 → 10 req/15min** (2026-07-05) — `loginLimiter` in the same file; still returns the server message verbatim on 429.

---

## [v1.1.0] - 2026-05-04

### Performance Optimizations
- **Database Query Optimization**: Comprehensive performance improvements across all modules
  - Added missing database indexes for improved query performance (Question, UserAnswer, Session, QuizAnswer models)
  - Added `.lean()` to 25+ read-only queries to reduce memory overhead
  - Fixed N+1 query in `getQuestionAnalysis()` using aggregation (90% faster)
  - Used projection to limit fields in 15+ queries (15-20% improvement)
  - Optimized batch operations for delete (80% faster)
  - Combined `getProgress()` aggregations using `$facet` (60-70% faster)
  - Optimized `getStudentAvailableQuizzes()` with single aggregation (50-60% faster)

### Caching Layer
- **Redis Caching Implementation**: Added caching layer with graceful degradation
  - Created `src/shared/utils/cache.js` with full Redis support
  - Added caching to `getProgress()` with 5-minute TTL
  - Added cache invalidation on data changes
  - Implemented cache mock for testing environments
  - Cache gracefully degrades without Redis server

### Performance Impact
- Dashboard load: 60-70% faster (~2-3s → ~500-800ms)
- Quiz availability: 50-60% faster (~500ms → ~200-250ms)
- Question analysis: 90% faster (~1-2s → ~100-200ms)
- Question batch: 40-50% faster (~200ms → ~100-120ms)
- Cached requests: 95% faster (~500ms → ~25ms)
- Overall throughput: 100% increase (~500 req/s → ~1000 req/s)

### Database Metrics
- Index hit ratio: 70% → 95%
- Average query time: 80ms → 40ms
- Slow queries (>100ms): 15% → 5%
- Cache hit rate: 0% → ~60% (with Redis)

### Scripts
- Added `scripts/createIndexes.js` for database index creation

---

## [v1.0.0] - 2026-04-19

### Added
- **Public Question Paper Generation**: New lead generation module with WhatsApp delivery.
- **WhatsApp Utility**: Mock utility for PDF delivery via WhatsApp (`src/shared/utils/whatsapp.js`).
- **Support for Leads**: New `Lead` model for tracking prospective users from public paper generation.
- **Teacher Dashboard Activity**: New endpoints for tracking student activity feeds.
- **Support for Feedback**: Integrated feedback collection system.

### Changed
- Comprehensive documentation overhaul across all modules.
- Refined Teacher Dashboard analytics for better performance.
- Updated `readme.md` with new API sections and models.

---

## [v1.2.0] - 2026-06-29

### Added
- **Health Check Endpoint**: `GET /health` — deep health check reporting server and database connectivity. Excluded from rate limiting. Returns 200 (healthy) or 503 (degraded).
- **`fetchWithTimeout` utility**: Wraps `fetch` with `AbortController` timeout (default 30s). Cleans up timer in `.finally()`.
- **`proxyAiService` utility**: Calls `fetchWithTimeout`, parses AI Service error responses, throws `AppError` with status 502 (AI_SERVICE_ERROR) or 504 (AI_TIMEOUT).

### Changed
- **AI Service calls**: `content.service.js` now uses `fetchWithTimeout` with 120s timeout for document uploads; `topicProgress.controller.js` uses `proxyAiService` for AI insights.
- **AI Assistant error responses**: Changed from `sendSuccess(res, errorMessage, {...}, 400)` to `sendError(res, errorMessage, 400, {...})`. Response shape is now `{ success: false, message: "...", error: "..." }` instead of `{ success: true, data: { error: "..." } }`.
- **Logging level**: Successful request logs changed from `logger.http(...)` to `logger.info(...)` for reliable Loki shipping.
- **Password policy**: Minimum length increased from 6 to 8 characters. New complexity requirement: must include uppercase, lowercase, number, and special character.
- **User model**: `email` field is now `unique: true` (duplicate registration returns 409). `password` field has `select: false` — queries must use `.select('+password')` to access the password field.

### Security
- Password field excluded from default query results (`select: false`).
- AI Service proxy errors no longer leak internal details (generic error messages forwarded).

---

## [Unreleased]

### Added
- **Chapter `hidden` field** — `chapter.model.js` now has `hidden: Boolean, default: false` to mark test/internal chapters without deleting them; all user-facing queries filter with `hidden: { $ne: true }`
- **Referral code on signup** — `auth.service.js` now accepts `referralCode`, calls `referralService.redeemReferral()` after user creation (non-blocking); `auth.validator.js` accepts optional `referralCode` string; `auth.controller.js` passes it through
- Comprehensive backend documentation system (14 files)
- Chapter bulk deletion API: `DELETE /api/v1/chapters`
- Chapter RAG status API: `POST /api/v1/chapters/check-rag-status`
- Question paper APIs documented in backend docs (`/api/v1/question-paper/*`)
- **Non-blocking question generation polling**: New `/batch/...` endpoint returns immediately with questions + `generating`/`failed`/`mastered` status; AI runs fire-and-forget via `_startBackgroundGeneration`
- **Yield-based mastery detection**: Consecutive low-yield runs (`lowYieldStreak` >= `LOW_YIELD_LIMIT`) mark chapter as mastered — stops further generation
- **Context rotation**: AI Service randomly samples from `CANDIDATE_POOL` for diverse question content
- **Dedup on insert**: `_dedupeNewQuestions()` prevents duplicate questions across re-generation runs
- **Failed-job auto-recovery**: Stale `generating` jobs auto-reset after 2 min cooldown and retry
- **Prefetch**: Background generation triggers when remaining pool ≤ `QUESTION_PREFETCH_AHEAD`
- **Structured logging** for generation lifecycle (job creation, AI call, dedup, mastery decisions)

### Changed
- **Signup returns tokens** — `auth.service.js` `signup()` now generates access + refresh tokens and returns them (enables auto-login; matches login response shape)
- **Content queries filter hidden chapters** — `content.service.js` aggregates now include `hidden: { $ne: true }` pipeline stage; `isStartable` computed from `ragIndexed && topics.length > 0`
- Chapter and study responses now include `isStartable` flag based on chapter topic availability
- Chapter PDF ingestion now uses `AI_ENDPOINT` and calls `${AI_ENDPOINT}/v1/upload-document`

### Documentation
- Updated `API-DOCUMENTATION.md` with chapter lifecycle and question paper endpoints
- Updated `SETUP.md` environment variables to match runtime configuration
- Updated `FEATURES.md` with chapter lifecycle and question paper capabilities
- Updated architecture, feature, PM overview, and setup docs for on-demand polling generation

### Testing
- Updated test suite: 48 tests across all modules (question generation, batch endpoint, dedup, mastery detection)

---

## [v0.9.7] - 2026-01-19

### Added
- **Quiz Module**: Complete async quiz system
  - Quiz CRUD operations (create, read, update, delete)
  - Quiz lifecycle management (draft → published → closed)
  - Question bank integration with search functionality
  - Custom question support for quizzes
  - Student quiz attempts with configurable settings (time limit, allowed attempts, shuffling)
  - Auto-grading for MCQ and fill-in-blanks
  - Quiz analytics with performance insights (completion rates, question analysis, top/struggling students)
  - Quiz cloning for reuse

### Models Added
- `Quiz` - Core quiz configuration and settings
- `QuizQuestion` - Quiz-question links with ordering and marks
- `QuizAttempt` - Student attempt tracking
- `QuizAnswer` - Individual answer records

---

## [v0.9.6] - 2026-01-11

### Added
- **Joi Validation Middleware**: Centralized input validation layer
  - `src/shared/middleware/validate.js` - Reusable validation middleware
  - `src/modules/auth/validators/auth.validator.js` - Schemas for all auth endpoints
  - All 6 auth routes now use Joi validation (login, signup, changePassword, verifyEmail, resetPassword, resetPasswordToken)

### Fixed
- **DB Config**: Fixed silent failure on connection error - now throws and fails fast
- **DB Config**: Removed development-only restriction - now connects in all environments
- **HTTP Status Codes**: Fixed `403→400` for validation errors in signup
- **HTTP Status Codes**: Fixed `401→400` for password mismatch errors
- **N+1 Queries**: Optimized `getSubjectDashboard` with bulk queries (Topic, Chapter lookups)
- **N+1 Queries**: Optimized `getChapterAnalytics` with bulk User lookups
- **N+1 Queries**: Optimized `getWeakTopics` with bulk Topic, Chapter lookups

### Security
- **Secure Cookies**: Added `secure`, `sameSite: 'strict'` options to login cookie
- **Configurable Expiry**: Cookie expiry now configurable via `COOKIE_EXPIRE_DAYS` env var

### Refactor
- **Magic Numbers**: Extracted `MASTERY_CONFIG` constants in `topicProgress.controller.js`
- **Magic Numbers**: Extracted `TEACHER_DASHBOARD_CONFIG` in `teacherDashboard.controller.js`
- **Controller Cleanup**: Removed redundant manual validation from auth controllers (handled by Joi middleware)

---

## [v0.9.5] - 2026-01-10
 
 ### Refactor
 - **DDM Migration Complete**: Removed root `controllers` and `models` folders. All logic moved to `src/modules` (Domain-Driven Modules).
 - **Legacy Cleanup**: Moved legacy controllers to `legacy_backup` folder.
 - **Progress Module**: Fully implemented `topicProgress.controller.js` within DDM structure, removing dependencies on legacy code.
 
 ### Documentation
 - **Swagger Coverage**: Added Swagger documentation for all 13 endpoints in `progress` module (Sessions, User Answers, Topic Progress).
 - **Architecture**: Updated architecture docs to reflect DDM structure.
 
 ---
 
 ## [v0.9.1] - 2026-01-07

### Optimization
- **Student School Affiliation**: Optimized `createTeacherStudentBulk` to automatically sync `class_id` to the Student's `class` list, reducing database queries on hot paths.

### Documentation
- Updated `API-DOCUMENTATION.md` to reflect correct Teacher-Student bulk endpoints and added Student/Teacher management APIs.

### Refactor
- **Student Progress**: Unified `getStudentProgress` logic in Teacher Dashboard to use shared `getSubjectProgressData` service, ensuring consistent data across student and teacher views.

### Fixes
- **Teacher Dashboard**: `getSubjectDashboard` now uses an adaptive threshold for weak topics (20% of class or min 1 student) for more relevant insights.

---

## [v0.9.0] - 2026-01-06

### Added
- **Teacher Dashboard**: Complete subject-centric dashboard for teachers
  - `GET /api/v1/teacher-dashboard/:teacherId/my-assignments` - Assigned subjects & classes
  - `GET /api/v1/teacher-dashboard/:teacherId/subject/:subjectId/dashboard` - Subject overview
  - `GET /api/v1/teacher-dashboard/:teacherId/subject/:subjectId/students` - Students list with progress
  - `GET /api/v1/teacher-dashboard/:teacherId/subject/:subjectId/chapter/:chapterId/analytics` - Chapter analytics
  - `GET /api/v1/teacher-dashboard/:teacherId/student/:studentId/subject/:subjectId/progress` - Individual student progress
  - `GET /api/v1/teacher-dashboard/:teacherId/subject/:subjectId/weak-topics` - Weak topics report
  - `GET /api/v1/teacher-dashboard/:teacherId/subject/:subjectId/activity` - Activity feed

### Fixed
- ChapterTopics query now correctly uses `find()` with `topicId` field instead of `findOne()` with non-existent `topics` array
- Topic field selection updated to use `title` instead of `name` across all functions
- `getSubjectDashboard`: Fixed chapter topics retrieval for progress calculation
- `getStudentProgress`: Fixed chapter topics and weak topics population
- `getWeakTopics`: Removed hardcoded test IDs, now uses dynamic `teacherId` and `subjectId` params

---

## [v0.8.0] - 2026-01-04

### Added
- Documentation audit and consolidation
- Backend system design documentation

### Changed
- Updated `Backend_Overview_for_PM.md` with current feature status

---

## [v0.7.0] - 2026-01-03

### Added
- **Section Management**: New `Section` model for class organization (9th-A, 9th-B)
- **Teacher-Student Relationships**: `TeacherStudent` model with section awareness
- **Bulk Upload Script**: `bulkUploadChapters.js` for batch PDF uploads
- Section CRUD APIs (`/api/v1/sections`)

### Fixed
- Subject coverage calculation now correctly aggregates across all chapters

---

## [v0.6.0] - 2025-12-21

### Added
- **Topic Mastery System**: Complete implementation
  - `StudentTopicProgress` model with difficulty-weighted scoring
  - `topicId` field in `UserAnswer` model
  - Mastery states: WEAK, LEARNING, PRACTICING, MASTERED
- **Progress APIs**:
  - `GET /api/v1/student-progress/progress/:userId/chapter/:chapterId`
  - `GET /api/v1/student-progress/progress/:userId/subject/:subjectId`
- **AI Insights APIs**:
  - `GET /api/v1/student-progress/chapter/:chapterId/ai-insights`
  - `GET /api/v1/student-progress/subject/:subjectId/ai-insights`
- Coverage vs Mastery separation in progress calculations

### Changed
- Progress calculation now uses difficulty weighting (Easy: 25%, Medium: 35%, Hard: 40%)

---

## [v0.5.0] - 2025-12-20

### Added
- Topic model for granular content structure
- ChapterTopics junction model for chapter-topic relationships
- Chapter topics API showing upload/RAG processing status

---

## [v0.4.0] - 2024-03-01

### Added
- School management system
- OTP-based authentication option
- Password reset via email

---

## [v0.3.0] - 2024-02-15

### Added
- Leaderboard system with class and global rankings
- Achievement model for student badges

---

## [v0.2.0] - 2024-02-01

### Added
- AI question generation from chapter PDFs
- QuestionGenerationJob model for tracking AI tasks
- Background question generation processing
- Retry logic for failed AI generation

### Changed
- Question model now supports topics

---

## [v0.1.0] - 2024-01-20

### Added
- Initial project setup
- Express.js server with MongoDB
- User model with role-based access (Admin, Teacher, Student, Principal, Parent)
- JWT authentication
- Class, Subject, Chapter models with hierarchical structure
- Question model (MCQ, Fill-in-blanks)
- Session model for practice tracking
- UserAnswer model for response recording
- Basic CRUD APIs for all models
- Rate limiting
- API logging middleware

---

## API Surface History

A focused, month-by-month view of changes to the **public API surface** (the release notes above track the full project; this section tracks endpoints only).

### 2026

**October 2026 — Added**
- `GET /notifications`, `GET /notifications/unread-count`, `POST /notifications/read` — In-app notification bell
- `POST /teacher-classes`, `GET /teacher-classes/mine`, `GET /teacher-classes/certificate`, `GET|POST /teacher-classes/join/:code`, `PATCH /teacher-classes/:id`, `GET /teacher-classes/:id/report` — Teacher class join links
- `POST /challenges`, `GET /challenges/mine`, `GET /challenges/:code`, `POST /challenges/:code/attempts`, `POST /challenges/attempts/:attemptId/claim`, `GET /challenges/:code/review` — Challenge a friend
- `POST /referral/rewards/practice-paper` — Spend a referral practice-paper credit
- `PUT /profile/name`, `POST /profile/email/request-change`, `POST /profile/email/confirm-change` — Name and verified email change
- `POST /admin/system/llm/features/:feature`, `POST /admin/system/llm/features/:feature/reset` — Per-feature model choice (SuperAdmin)

**October 2026 — Changed**
- `POST /authenticate/signup` — Accepts `acquisition`; returns `referral`
- `POST /authenticate/google` — Accepts `referralCode`, `accountType` (`Student` or `Teacher`) and `acquisition`; returns `isNewUser` and `referral`
- `POST /authenticate/refresh` — Refresh tokens are single-use (atomic claim)
- `GET /referral/my-code` — Returns rewards, milestones, friends list and `referredBy`
- `GET /leaderboard` — Ranks this week (from Monday 00:00 IST) and returns first names
- `GET /streaks/:userId` — `streakFreezes` includes earned `bonus` freezes

**June 2026 — Added**
- `GET /topic-progress/ai-insights/teacher/class` — Teacher class-level aggregated insight
- `POST /ai-assistant/continue` — Follow-up clarifications for AI content generation

**May 2026 — Added**
- `GET /progress/dashboard/:userId` — Optimized dashboard progress query (replaces N+1 pattern)
- `POST /leaderboard` — Leaderboard with class-level filtering

**May 2026 — Changed**
- `GET /questions/batch/:chapterId/:type/:difficulty/:session` — Added yield-based mastery; returns `status: "mastered"` when chapter is exhausted
- Redis caching layer added for frequently accessed data

**April 2026 — Added**
- `POST /quiz/:quizId` — Teacher quiz CRUD (create, update, delete)
- `POST /quiz/:quizId/questions` — Add questions to quiz
- `POST /quiz/attempt/:attemptId/submit` — Submit quiz attempt
- `POST /ai-assistant/*` — Teacher AI content generation endpoints
- `POST /question-paper` — Question paper generation and preview
- `POST /goals` — Student daily goal management
- `POST /referral/*` — Referral code system
- `POST /parent-dashboard/*` — Parent dashboard endpoints
- `GET /parent-students/*` — Parent-student linking

**March 2026 — Added**
- `POST /badges/check` — Real-time badge achievement check
- `POST /daily-challenge/:userId` — Daily challenge system
- `POST /session-feedback` — Session feedback collection
- `GET /streaks/:userId` — Streak tracking
- `GET /teacher-dashboard/:teacherId/*` — Teacher dashboard endpoints

**February 2026 — Added**
- `GET /topic-progress/ai-insights/chapter` — Chapter AI insights (proxied to AI Service)
- `GET /topic-progress/ai-insights/subject` — Subject AI insights (proxied to AI Service)

**January 2026 — Added**
- Section management CRUD
- Teacher-student linking with section filtering
- Bulk student/teacher upload

### 2025

**Initial Release (December 2025) — Core**
- Auth: login, signup, OTP verification, password reset
- Content: classes, subjects, chapters CRUD
- Study: sessions, questions batch, user answers
- Progress: topic progress tracking
- Admin: school / teacher / student management
- Chapter PDF upload with AI processing
- Swagger API docs at `GET /api-docs`

---

*Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)*

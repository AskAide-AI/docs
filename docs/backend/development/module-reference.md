---
title: "Backend Module Reference"
description: "Reference for every backend module: what each module owns, its routes and services, and the business rules it enforces for every role."
sidebar_position: 360
---

# Backend Module Reference

There are 28 module folders. All follow `src/modules/<name>/` with `controllers`, `services`, `validators`, `routes`, `models` and `tests` subfolders (not every module has all of them). Paths below are relative to `/api/v1`.

## Auth Module

**Path:** `src/modules/auth/`
**Purpose:** Authentication, authorization, token management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/authenticate/login` | POST | Rate-limited | `{ userName, password }` → `{ user, tokens }` |
| `/authenticate/signup` | POST | Rate-limited | `{ userName, email, password, confirmPassword, name, accountType?, referralCode?, acquisition? }` → `{ user, tokens, referral }`. `accountType` is `Student` (default) or `Teacher`; any other value gets `400` |
| `/authenticate/google` | POST | Rate-limited | `{ idToken, referralCode?, accountType?, acquisition? }` → `{ user, tokens, isNewUser, referral }`. `accountType` (`Student` or `Teacher`) is used only when this login creates the account |
| `/authenticate/refresh` | POST | - | Token refresh; the token comes from the body or the `aa_rt` cookie (each refresh token works once, with a 2 to 60 second retry grace) |
| `/authenticate/logout` | POST | - | Revoke refresh token (body or `aa_rt` cookie) and clear the auth cookies |
| `/authenticate/changepassword` | POST | auth | Password change |
| `/authenticate/sendotp` | POST | Rate-limited | Send an OTP to an email |
| `/authenticate/reset-password-token` | POST | Rate-limited | Send reset email |
| `/authenticate/reset-password` | POST | Rate-limited | Reset with token |
| `/authenticate/verify-email` | POST | Rate-limited | OTP verification |
| `/authenticate/verify-email-link` | POST | Rate-limited | `{ token }` from the signup email's link → `{ verified: true }`; `400 VERIFY_LINK_INVALID` when expired or used |
| `/authenticate/resend-verification` | POST | auth, 3 per hour per IP | New confirmation link for the signed-in user → `{ sent: true }` or `{ alreadyVerified: true }` |

**Auth cookies and CSRF:** `cookie-parser` is mounted. Login, Google sign-in, signup, demo sign-in and refresh also set httpOnly cookies `aa_at` (access, path `/`) and `aa_rt` (refresh, path `/api/v1/authenticate`); the JSON body still carries the tokens. `auth` reads the `Authorization: Bearer` header first, else `aa_at`. `csrfOrigin` refuses a state-changing request that has an auth cookie and no `Authorization` header unless its `Origin` or `Referer` is on the CORS allowlist (`403 CSRF_ORIGIN`). Details are on the authentication page.

**Soft email confirmation:** an email signup gets `emailVerified: false` and a 7-day single-use link (only its SHA-256 hash is stored). The mail is sent in the background and a mail failure never fails the signup. Nothing is blocked until it is confirmed. Google signups and a confirmed email change set `emailVerified: true`; older and imported accounts have no value.

**Token model:** accessToken (2h) + refreshToken (30d, `REFRESH_TOKEN_EXPIRY`). Each refresh token is single-use: `/refresh` claims and revokes it in one atomic step, so two refreshes sent at the same moment cannot both succeed. A retry of an already-rotated token 2 to 60 seconds after rotation gets a fresh pair (`REFRESH_GRACE_COOLDOWN_MS`, `REFRESH_GRACE_MS`), so a lost response does not log the user out. Max 10 active refresh tokens per user (`MAX_REFRESH_TOKENS`); the oldest is revoked first.

**Demo sign-in:** `POST /demo/login` (see Demo School below) is the only passwordless login; it is not under `/authenticate`.

**Signup attribution:** a valid `referralCode` credits the new account to its inviter (see Referral below). A bad or stale code never fails the signup. `acquisition` stores first-touch details (`source`, `ref`, UTM fields, landing path) on the user.

**Activity:** every request that passes `auth` records one daily-active row per user per IST day (`useractivitydays`) and updates `User.lastActiveAt`. Writes happen at most once per user every 15 minutes, are not awaited, and never fail the request.

## User Module

**Path:** `src/modules/user/`
**Purpose:** Own profile and school-managed student accounts

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/profile/details` | GET | auth | Own user and profile |
| `/profile/update` | PUT | auth | Update profile details |
| `/profile/study-class` | PUT | auth | `{ classId }` (Class 6 to 12): saves `studyClass` for a student without a school, only while none is saved |
| `/profile/delete` | DELETE | auth | Soft delete; personal data is erased after 30 days (demo and SuperAdmin accounts: `403 ACCOUNT_PROTECTED`) |
| `/profile/name` | PUT | auth | `{ name }` (2–100 characters). Demo accounts get `403 DEMO_READ_ONLY` |
| `/profile/email/request-change` | POST | auth, 10 per 15 min per IP | `{ email }` → emails a 6-digit code to the **new** address. The account is unchanged until the code is entered |
| `/profile/email/confirm-change` | POST | auth, 10 per 15 min per IP | `{ code }` → switches the login email and tells the old address |
| `/profile/display-picture` | PUT/DELETE | auth | Set or remove the picture |
| `/profile/public/:userId` | GET | none | Public profile: `_id`, `name`, `image`, `accountType`, `createdAt`; for a Student also `streak` (`currentStreak`, `longestStreak`) and `stats` (`questionsAnswered`, `accuracy`, `subjectsCount`) |
| `/student/create`, `/student/get-all`, `/student/:id` | POST/GET/PUT/DELETE | teacher or principal | School-managed student accounts. `get-all` returns the newest first, at most `MAX_STUDENT_LIST` (default 5000) rows, as plain objects |

**Email change rules:** one pending request per user (`EmailChangeRequest`, expires after 10 minutes). The code is stored only as a SHA-256 hash, allows 5 wrong tries, and can be re-sent once a minute. The new address is compared case-insensitively and re-checked for uniqueness when the code is confirmed. Google sign-in matches by Google ID, so it keeps working after an email change.

## Content Module

**Path:** `src/modules/content/`
**Purpose:** Class, subject, chapter, topic management + PDF upload

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/classes` | GET | auth | List practice classes (6th to 12th). `?schoolOnly=include` also returns the school-only classes (Nursery, LKG, UKG, 1st to 5th) for school setup screens |
| `/subjects` | GET | auth | List subjects |
| `/subjects/class/:classId` | GET | auth | Subjects by class |
| `/chapters` | POST | SuperAdmin | Create chapter |
| `/chapters/create-with-pdf` | POST | SuperAdmin | Multipart PDF + metadata — triggers AI RAG |
| `/chapters/check-rag-status` | POST | auth | Check AI RAG data existence |
| `/chapters/class/:classId/subject/:subjectId` | GET | none | Chapters with topics |
| `/chapters` | DELETE | SuperAdmin | Delete chapters (also calls AI delete-document) |
| `/topic` | POST | teacher | Create topic |
| `/topic/get-topics-by-chapter/:chapterId` | GET | auth | Topics by chapter |
| `/topic/create-topic-mapping` | POST | teacher | Link topics to a chapter |
| `/study/configuration` | GET | none | Class, subject and chapter hierarchy for the study screens |
| `/study/filter` | GET | auth | Study configuration |

## Questions Module

**Path:** `src/modules/questions/`
**Purpose:** Question CRUD, batch fetching, AI generation trigger

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/questions` | POST | teacher | Create question |
| `/questions/chapter/:chapterId` | GET | auth | All questions for chapter |
| `/questions/batch/chapter/:chapterId/type/:questionType/difficulty/:difficulty/session/:sessionId` | GET | auth | Batched — calls AI if insufficient |
| `/questions/public-batch/chapter/:chapterId` | GET | none | Public (Try Now) |
| `/questions/public-preview/class/:classSlug/subject/:subjectSlug/chapter/:chapterSlug` | GET | none | Public SEO preview by slug (incl. explanations). Matching ignores a leading number ("3. "), a Social Studies strand prefix ("Geography: " or the singular "ECONOMIC: ") and a leading "The" on both sides (so "10. The Human Eye and the Colourful World" matches `human-eye-and-the-colourful-world`), and pools questions from every chapter that matches the slug |
| `/questions/generate/chapter/:chapterId` | POST | teacher | Admin fire-and-forget generation trigger |
| `/questions/counts` | POST | teacher | Batch question counts for admin chapter list |
| `/questions/coverage` | GET | teacher or SuperAdmin | Per-chapter coverage counts; optional `classId` |
| `/questions/generate/missing` | POST | SuperAdmin | Bulk fill-gaps: `?classId=&limit=` (1 to 10, default 3). Starts generation for chapters without questions, a few per call; topic-less chapters are reported, not started, and so are chapters whose generation failed 3 times in the last 6 hours (`skipped: 'backed-off'`). A job left `processing` for 30 minutes can be claimed again. `/questions/coverage` also returns `generating`, the number of jobs running now |

**Batch response statuses:**
- `generating` — AI job in flight; poll again. The response also carries `stage` (`starting`, `writing` or `saving`)
- `failed` — last attempt errored; retry with `?retry=true`. The server retries on its own after 2 minutes, and after 3 failures in a row only after 6 hours
- `mastered` — content exhausted; offer next chapter

The practice and free-trial batches shuffle both the question order and each question's answer options. Answers are checked by text, so option position does not matter. Each question text is served once per session, even when the bank stores the same question under two ids. A running job writes a heartbeat every 30 seconds; a job with no heartbeat for 90 seconds is treated as dead and restarted by the next poll.

## Quiz Module

**Path:** `src/modules/quiz/`
**Purpose:** Full quiz lifecycle management

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/quiz` | POST | auth | Create quiz |
| `/quiz/:quizId` | GET/PUT/DELETE | auth | CRUD. `GET` (full quiz, custom answers included) needs the quiz's teacher or a SuperAdmin |
| `/quiz/:quizId/publish` | POST | auth | Publish |
| `/quiz/:quizId/close` | POST | auth | Close |
| `/quiz/:quizId/clone` | POST | auth | Clone |
| `/quiz/:quizId/analytics` | GET | auth | Analytics, with per-question analysis |
| `/quiz/teacher/:teacherId` | GET | auth | The teacher's own quizzes (or any, for a SuperAdmin). Rows carry `effectiveStatus` (a published quiz past its deadline reads `closed`; nothing is stored); `?status=` filters on it; the response also has `counts` `{ total, draft, published, closed }` for the whole list |
| `/quiz/:quizId/questions` | POST | auth | Add question |
| `/quiz/:quizId/questions/:questionId` | DELETE | auth | Remove question |
| `/quiz/:quizId/questions/reorder` | PUT | auth | Reorder |
| `/quiz/questions/search` | GET | auth | Question bank search (`classId` and `subjectId` required; `chapterIds` optional, and none means every chapter of the subject) |
| `/quiz/student/available` | GET | auth | Available quizzes |
| `/quiz/student/history` | GET | auth | Completed attempts, newest first (`page`, `limit` up to 50) |
| `/quiz/:quizId/start` | POST | auth | Start an attempt or resume the one in progress → `{ attempt, questions, quiz }`. Needs a teacher–student link for the quiz's teacher, class and subject |
| `/quiz/attempt/:attemptId/answer` | POST | auth | Submit answer. Fill-in answers match ignoring case, spaces and `CO₂` = `CO2`; multiple choice is exact |
| `/quiz/attempt/:attemptId/submit` | POST | auth | Submit attempt |
| `/quiz/attempt/:attemptId/result` | GET | auth | Attempt result, with `attempt.canRetry` |
| `/quiz/attempt/:attemptId` | GET | auth | An in-progress attempt, without correct answers |
| `/quiz/:quizId/in-progress` | GET | auth | The student's in-progress attempt for a quiz |

**Homework (teacher, the quiz's own teacher only; SuperAdmin is not exempt from the owner check):**

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/quiz/:quizId/students` | GET | teacher | Every assigned student as `done`, `in_progress`, `not_done` or `never_logged_in`, with best score, a `tooFast` hint, `remindedAt`, and the parent's phone for students not done. Students are limited to the quiz's sections when it has any |
| `/quiz/:quizId/remind` | POST | teacher | No body. One `homework_reminder` notification per student not done, once per student per quiz. Demo teachers get the counts and nothing is written |
| `/quiz/:quizId/deadline` | PATCH | teacher | `{ deadline }` (ISO date). Published quizzes only, later than the current deadline and in the future. `409 CONFLICT` if the quiz changed meanwhile. Late attempts stay blocked |

Quiz sets with `sectionIds` are visible and startable only to students with a `TeacherStudent` row in those sections.

## Progress Module

**Path:** `src/modules/progress/`
**Purpose:** Topic progress tracking, AI insights, streaks, badges

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/topic-progress/progress/chapter/:chapterId` | GET | Chapter progress (signed-in user) |
| `/topic-progress/progress/subject/:subjectId` | GET | Subject progress (signed-in user) |
| `/topic-progress/ai-insights/{chapter,subject}/:id` | GET | AI learning insights (cached; daily limit per user) |
| `/topic-progress/teacher/class-insights?subjectId=` | GET | AI class insights (Teacher; cached 3 hours; daily limit) |
| `/topic-progress/mastery-summary` | GET | Mastery overview (signed-in user) |
| `/progress/user/:userId` | GET | Progress dashboard |
| `/streaks/:userId` | GET | Streak data |
| `/streaks/:userId/use-freeze` | POST | Use streak freeze |
| `/daily-challenge/:userId` | GET | Today's daily challenge |
| `/daily-challenge/:userId/complete`, `/daily-challenge/:userId/history` | POST, GET | Complete today's challenge (scored on the server, once); recent challenges |
| `/badges/:userId` | GET | User badges |
| `/badges/check` | POST | Trigger badge check |
| `/session-feedback/reaction` | POST | Session reaction |
| `/session-feedback/nps` | POST | NPS score |
| `/session-feedback/nps/check/:userId` | GET | Whether to show the NPS survey |

**Own data only:** every route above with `:userId` in the path, plus `/user-answers/user/:userId`, serves only the signed-in user or a SuperAdmin (`isSelfOrSuperAdmin`); anyone else gets `403` with `code: "NOT_YOUR_DATA"`. `/sessions/user/:userId` and `/sessions/last-incomplete/:userId` apply the same rule through `canAccessUser` (`403`). Teachers, parents and principals see a student's progress through their own dashboards.

**AI insights cache and limit.** `aiInsights.service.js` caches a student's chapter or subject insight until their progress there changes (the key carries the latest `StudentTopicProgress.updatedAt`) and for at most a day, and a teacher's class insight for 3 hours. Each user also gets a daily number of fresh insights (`AI_INSIGHTS_DAILY_LIMIT`, default 20; teachers `AI_TEACHER_INSIGHTS_DAILY_LIMIT`, default 30). Past it the last insight is returned again (`X-Insight-Cache: stale`), or `429 AI_DAILY_LIMIT` when there is none. The cache is shared Redis when `REDIS_URL` is set, otherwise an in-process LRU (`CACHE_MAX_KEYS`, default 5000); a cache failure counts as a miss and never fails a request. Limits reset at midnight IST. The leaderboards use the same cache for 2 minutes (`LEADERBOARD_CACHE_SEC`).

**After each saved answer batch** (`POST /user-answers/batch`), one answer per question per session is kept: answers already saved (the app replays queued offline batches word for word) are dropped before insert, a unique `{ sessionId, questionId }` index backs this up, and only the new rows count towards topic progress, streaks and referral progress. Then the service updates the session totals, applies the new answers to topic progress, records today's practice for the streak, and checks whether a referred friend has now reached 3 answers (see Referral).

**Study history:** `GET /sessions/user/:userId` takes optional `period=today|week|month` (India calendar days: today, the last 7 days including today, the last 30) and `answered=1` (drop sessions with no answers). The filter runs on the server, so the page and `pagination.totalItems` agree. The student dashboard's "today" is the IST day, not the server's UTC day.

**Streak freezes:** one free freeze per week (`streakFreezes.total` / `used`, reset on Monday) plus earned bonus freezes (`streakFreezes.bonus`, from referral rewards). Bonus freezes never reset and are spent after the weekly one.

**Badges:** 21 badge rules (`badge.service.js`). Night Owl (midnight–5 AM) and Early Bird (5–7 AM) are judged in IST. Social badges: Challenger (a friend played your challenge), Challenge Champion (beat a friend's score), and Squad Starter / Squad Leader / Class Captain (1 / 3 / 5 invited friends practising). Each new badge also appears in the notification bell; badges found by `POST /badges/check` are stored as already read, because the result screen shows them.

## Referral Module

**Path:** `src/modules/referral/`
**Purpose:** Invite codes, signup attribution, two-sided rewards

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/referral/my-code` | GET | auth | Code, invite link, share text, friends list, rewards, milestones, and `referredBy` (who invited you and your progress to the gift) |
| `/referral/redeem/:code` | POST | auth | Apply a code after signup (new accounts only, same rules as signup) |
| `/referral/rewards/practice-paper` | POST | auth | `{ chapterId }` → spends one credit on a 20-question practice paper (8 easy, 8 medium, 4 hard, with answer key) (201). The credit is refunded if the paper cannot be made |

**Rules:**
- Codes are 6 random characters without look-alikes (no 0/O/1/I).
- A new account is credited to an inviter at signup (email or Google) through an invite link (`?ref=`) or a challenge it played. Only accounts less than 24 hours old can be credited, a user cannot refer themselves, and each user has one referrer (the first one wins).
- No reward at signup. When the friend has answered **3 questions** (practice answers plus answered questions in challenges played on their account), both sides get one practice-paper credit and one bonus streak freeze, exactly once.
- The check runs after every saved answer batch, when a challenge is played or claimed while signed in, and when the referral screen loads (it re-checks the user and up to 5 friends who joined in the last 14 days).
- A referrer is rewarded for at most 10 friends per calendar month. Over the cap, the friend still gets their gift.
- The referrer gets an email and a bell notification when a friend activates. Both sides see a bell notification for the gift.

## Challenge Module

**Path:** `src/modules/challenge/`
**Purpose:** Challenge-a-friend links (`/c/:code`) built from a finished practice session

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/challenges` | POST | auth | `{ sessionId }` → challenge summary with share link (201). One challenge per session; needs at least 3 multiple-choice answers, uses up to 10 |
| `/challenges/mine` | GET | auth | Your last 20 challenges with the top players |
| `/challenges/:code` | GET | optional auth, 120 per 10 min per IP | Public play page: questions **without** answers (options shuffled), top 5 scoreboard, and whether you are the owner or have already played |
| `/challenges/:code/attempts` | POST | optional auth, 20 per 10 min per IP | `{ answers, name? }` → scored on the server (201). Guests get a single-use `claimToken`; signed-in players are linked at once |
| `/challenges/attempts/:attemptId/claim` | POST | auth | `{ claimToken }` → links a guest attempt to the account the guest just signed up with |
| `/challenges/:code/review` | GET | auth | Answers, explanations and scoreboard, for the owner or a player who has played |

**Rules:** the owner cannot play their own challenge, and a signed-in player keeps their first score. Only the claim token's SHA-256 hash is stored. A brand-new account that plays or claims a challenge is credited to the owner as a referral (`source: 'challenge'`), and the response carries a `gift` block with the player's progress towards the referral gift. The owner is emailed for the first 10 plays only, and every play also goes to the owner's notification bell.

## Notification Module

**Path:** `src/modules/notification/`
**Purpose:** The in-app notification bell, and phone push notifications (web push) for the same events

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/notifications` | GET | auth | `?before=<cursor>&limit=` (max 50, default 20) → `{ items, hasMore, nextCursor, unread }`, newest first |
| `/notifications/unread-count` | GET | auth | `{ unread }` |
| `/notifications/read` | POST | auth | `{ ids }` (up to 100) or `{ all: true }` → `{ updated, unread }` |
| `/notifications/push/key` | GET | auth | `{ publicKey }`: the key a browser needs to turn on phone alerts. `publicKey` is `null` when push is off on this server |
| `/notifications/push/subscribe` | POST | auth | The browser's push subscription (`{ endpoint, keys: { p256dh, auth } }`) → `{ subscribed: true }`. `400 BAD_PUSH_ENDPOINT` if the endpoint is not a known browser push service |
| `/notifications/push/unsubscribe` | POST | auth | `{ endpoint }` → `{ removed }`. Turns off alerts for one of the user's devices |

**How it works:** other services call `notificationService.notify()`, which never throws. Events with the same type and target (`groupKey`) on the same IST day fold into one row with a count and the latest first names, so ten plays of one challenge read as one row ("Name and 9 others played your challenge"). One-time events (badges, milestones, gift reminders) are stored once. Text is worded when the list is read.

**Types:** `challenge_played`, `friend_joined`, `gift_unlocked`, `gift_reminder`, `badge_earned`, `class_joined`, `class_milestone`, `streak_reminder`, `homework_reminder`, `announcement` (written by the Announcement module below), `feedback_resolved`, `child_absent`, `child_absent_corrected`. The two attendance types skip the daily push limit but keep quiet hours.

**Retention:** a row is removed 60 days after its last event (TTL index on `lastAt`).

**Phone push (web push):** `push.service.js` sends a notification to every phone or browser (a "device") that turned on alerts. One `PushSubscription` row is stored per device.
- **Off by default:** push works only when `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` and `VAPID_SUBJECT` are all set. If any is missing, `GET /push/key` returns `{ publicKey: null }`, nothing is sent, and the bell works as before. Set the keys once and never change them: every phone that turned alerts on is tied to the public key.
- **Devices:** the endpoint must be a known browser push service (Google, Apple, Mozilla or Microsoft), otherwise `400 BAD_PUSH_ENDPOINT`. A device belongs to one account: if another account turns alerts on from the same device, it moves to that account. An account keeps at most 10 devices; turning on an 11th drops the oldest.
- **Which bell rows push:** a brand-new bell row pushes to the user's devices. A row that is folded into an existing one (for example the 2nd play of the same challenge that day) or stored as already read does not push. `badge_earned` never pushes, because the badge is already on screen. Everything else in **Types** except `announcement` pushes. Announcements push from their own module below.
- **Limits:** at most 3 automatic pushes per device per India (IST) day, and none from 9:30 pm to 7 am IST. A push that is skipped is still in the bell.
- **Clean-up:** if the push service says a device is gone (`404` or `410`), the device is deleted. A push that fails for any other reason is logged and dropped; it never breaks the event behind it.
- **What the phone shows:** the same title and text as the bell row, and tapping it opens the row's in-app link.

**Daily jobs** (`notificationScheduler.js`):
- 5 pm IST: one gift reminder to each invited friend who joined 20 hours to 7 days ago and is still short of 3 answers, and a one-time notice to teachers when a class report or the certificate unlocks.
- 7 pm IST: the student comeback nudge (`streak_reminder`). A student whose last signed-in visit (`User.lastActiveAt`) was exactly 1, 3 or 7 IST days ago gets one row, and nothing after day 7. Any signed-in visit resets the count, so a student who returned is never pinged. The kind is `first` (never answered a question), `at-risk` (day 1 with a live streak) or `comeback`; the text names the last chapter practised and, for Class 10 and 12, the days left to the board exams (the start date is a constant in the job, updated once a year). This replaced the daily 5 pm streak nudge. Demo and inactive accounts are skipped.

## Announcement Module

**Path:** `src/modules/announcement/`
**Purpose:** A SuperAdmin writes one short message and it appears in the notification bell of every user in the chosen roles (optionally one school). Mounted at `/announcements`. Every route sits behind `auth, isSuperAdmin`.

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/announcements/audience` | POST | SuperAdmin | `{ roles, schoolId? }` → `{ count }`: how many users the message would reach |
| `/announcements/users/lookup` | POST | SuperAdmin | `{ emails }` → the matching users and the addresses not found |
| `/announcements/users/search` | GET | SuperAdmin | `?q=` → up to 8 users, for picking recipients |
| `/announcements` | POST | SuperAdmin | Send. Body `{ title, body, link?, roles or userIds, schoolId?, requestId }` → `201` with the announcement record |
| `/announcements` | GET | SuperAdmin | `?page=&limit=` (max 50): sent announcements, newest first, each with a `readCount` |
| `/announcements/:id` | DELETE | SuperAdmin | Withdraw: removes the bell rows and keeps the record as `withdrawn` |

**Rules:**
- `roles` are one or more of `Student`, `Teacher`, `Principal`, `Parent`, `NormalUser`, `SuperAdmin`. The audience is every active, non-demo account with one of those roles, limited to one school when `schoolId` is set.
- Instead of `roles`, `userIds` (1 to 50) sends to named users only. Exactly one of the two is given, and an empty list never falls back to a role send.
- `title` is 1 to 80 characters and `body` is 1 to 300. `link` is optional and must be an in-app path with a single leading `/` (for example `/study`); links to other sites are refused.
- `requestId` (8 to 64 letters, digits or dashes) is one id per Send click and is unique. Sending the same `requestId` again returns `409 DUPLICATE_ANNOUNCEMENT`, so a double click or a retry cannot send two copies.
- Sending writes one `announcement` notification row per user, in batches of 1000. The announcement's `status` goes `sending` to `sent`, or to `failed` with a partial `sentCount` if it stopped partway. People who sign up later do not receive it.
- Withdrawing deletes the bell rows everywhere and sets the record to `withdrawn`. Withdrawing twice returns `409 ALREADY_WITHDRAWN`; withdrawing while a send started in the last 10 minutes is still running returns `409 STILL_SENDING`.
- Users see the message in the bell, and as a toast the next time the app is open. Devices with phone alerts on also get a push.
- **Phone push for announcements:** right after the send reply, in the background, the message is pushed to every subscribed device of the users whose bell got it, 20 devices at a time. It is not counted in the 3-a-day limit and is not held for quiet hours. The number of devices reached is saved on the announcement as `pushedCount`. It is `null` while the push is still going, or when push is off on the server. A push failure never fails the send. If the server restarts mid-push, the bell rows are already written and only the remaining phone alerts are lost.
- Withdrawing removes the bell rows but cannot recall a push that was already shown.

## Board Sprint Module

**Path:** `src/modules/board-sprint/`
**Purpose:** Step-marked answers to CBSE board papers, and their purchase. Mounted at `/board-sprint`.

| Area | Endpoints | Auth |
|------|-----------|------|
| Papers | `GET /papers`, `GET /papers/:paperId` | public for free papers; a paid paper needs a purchase of its pack (`403 PAPER_LOCKED`) |
| Access and orders | `GET /access/me`, `POST /orders`, `GET /orders/:orderId`, `POST /razorpay/verify` | auth |
| Guest buy | `POST /quick-account` | public, rate limited |
| Parent pay | `POST /pay-links` (student); `GET /pay-links/:code` and its `orders` and `razorpay/verify` routes (payer) | auth to create, public to pay |
| Webhooks | `POST /razorpay/webhook`, `POST /webhook` (Cashfree) | gateway signature |
| Interest and requests | `POST /interest`, `POST /requests`, `GET /interest/me`, `GET /requests/me`, `DELETE /interest/notify` | public to count; auth to be notified |
| Admin | `GET /admin/sales`, `GET /admin/interest`, `GET /admin/requests` | SuperAdmin |

Paper content is JSON in the module's `data/` folder, exported by an offline tool in the AI Service repository. Access, orders and pay links are per pack. Selling is off unless `BOARD_SPRINT_ON_SALE` is set and the gateway uses live keys.

## Other Modules

### School (`src/modules/school/`)
`POST/GET /`, `GET/PUT /:id`, `PATCH /:id/academic` — School CRUD. A principal may `PUT` or `PATCH` only their own school (`403 NOT_YOUR_SCHOOL` otherwise). `GET /` and `GET /:id` are scoped to the caller: a SuperAdmin reads every school, anyone else only their own, and another school's id is a `404` (a user with no school gets an empty list). `PUT` saves name, code, address, board, phone, email and website (only the fields sent change; address and board cannot be blanked), which is what the letterhead on receipts, TCs and report cards reads. `PATCH /:id/academic` takes `{ currentAcademicYear?: "2026-27" | null, mediums?: string[] }`: the year every school screen opens on (`null` returns to the calendar default, with the year starting in April, India time) and the school's medium(s) of instruction from the UDISE+ list (English, Hindi and the scheduled languages, plus Other); `400 BAD_ACADEMIC_YEAR`, `BAD_MEDIUM` or `MISSING_FIELDS` otherwise.

**One spelling for an academic year.** Fee structures, invoices, exam plans, timetable versions and TCs take the year in any common form (`2026-27`, `2026–27`, `2026/27`, `2026 - 2027`, `2026-2027`) and store `2026-27`; the `?academicYear=` list filters accept the same forms. Anything that is not two consecutive years is refused with "academicYear must be two consecutive years, like 2026-27". The helper is `src/shared/utils/academicYear.js`.

### Sections (`src/modules/school/`, mounted at `/sections`)
`POST /`, `POST /bulk`, `GET /school/:schoolId`, `GET /school/:schoolId/class/:classId`, `GET /:sectionId`, `PUT/DELETE /:sectionId`. For a principal, new sections always go into their own school, and another school's section is a 404 on `PUT`/`DELETE`. `PUT` also takes `medium` (from the UDISE+ list, or `null` for the school's own) and `classTeacherId` (a teacher or principal of the section's school, or `null`; otherwise `400 NOT_A_SCHOOL_TEACHER`).

**Who may write a section's attendance and marks** (`sectionTeacher.service.js`, checked after the school scope): the principal and SuperAdmin always; the section's class teacher always. Once a class teacher is set, day attendance is theirs and the principal's alone. Period attendance also admits a teacher timetabled for the section in the live (published) timetable, or the day's assigned substitute. Marks for a subject also admit the teacher the live timetable gives that subject in that section. A section with no class teacher and nothing timetabled stays open to every teacher of the school, so a school that has not set this up is not locked out. A refused write returns `403 NOT_SECTION_TEACHER` with a message naming who can.

### Teacher (`src/modules/teacher/`)
`POST /` (one or an array), `GET /get-all`, `PUT/DELETE /:id` — Teacher CRUD (Principal only). A principal works only within their own school: new teachers always get that school, the list shows only its teachers, and another school's teacher is a 404. A principal with no school linked gets `403 NO_SCHOOL`. SuperAdmin has no limit

### Teacher Class Links (`src/modules/teacher/`, mounted at `/teacher-classes`)
A teacher makes a `/join/:code` link per class + subject (+ optional section) and shares it with the class. A student who joins gets an ordinary `TeacherStudent` row (`joinedVia` = the link), so every teacher dashboard view shows them with no extra setup.

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/` | POST | teacher | `{ classId, subjectId, sectionName?, expectedStudents? }` → link (201). Reuses the active link for the same class, subject and section |
| `/mine` | GET | teacher | Per link: joined, practised after joining, active this week, report unlocked; totals and milestones |
| `/certificate` | GET | teacher | Champion Teacher certificate data (403 until 25 students practised) |
| `/join/:code` | GET | none, 120 per 10 min per IP | Public join page data (no student names) |
| `/join/:code` | POST | auth | Join as a student. 410 when the link is turned off, 403 for non-student accounts. Joining twice is harmless |
| `/:id` | PATCH | teacher | `{ active }` — turn a link on or off |
| `/:id/report` | GET | teacher | Per-student class report (403 until 10 students practised) |

**Rules:** a teacher who signed up alone has no school, so the first link creates a private school (`kind: 'independent'`) and sets the teacher's `schoolId`. The student's `schoolId` is left unset, so their practice is not limited to one school's classes. Rewards count students who practised **after** joining: the class report unlocks at 10, the certificate at 25 (across all the teacher's links). Each join goes to the teacher's notification bell.

### Teacher Dashboard (`src/modules/teacher/`, mounted at `/teacher-dashboard`)
All require `auth, isTeacher`, and `:teacherId` must be the caller's own id (`isSelfOrSuperAdmin('teacherId')`; a SuperAdmin may use any). Otherwise `403` with `code: "NOT_YOUR_DATA"`:
- `/:teacherId/my-assignments` (`?includeLinks=1` also lists the classes of the teacher's active class join links, with 0 students until someone joins, for teachers with no admin assignment)
- `/:teacherId/subject/:subjectId/dashboard`
- `/:teacherId/subject/:subjectId/students`
- `/:teacherId/subject/:subjectId/chapter/:chapterId/analytics`
- `/:teacherId/student/:studentId/subject/:subjectId/progress`
- `/:teacherId/subject/:subjectId/weak-topics`
- `/:teacherId/subject/:subjectId/activity`

### Question Paper (`src/modules/question-paper/`)
`POST /`, `POST /public/generate` (20 / hour per network), `POST /public/swap` and `POST /swap` (150 / hour per network, shared), `POST /public/availability` (shares the swap limit), `GET /history`, `GET /:paperId/preview` (owner or SuperAdmin), `GET /:paperId/pdf` (owner or SuperAdmin), `PUT /:paperId` (owner or SuperAdmin), `DELETE /:paperId`

### AI Assistant (`src/modules/ai-assistant/`)
All require `auth, isTeacher`. The three generation routes (`POST /`, `POST /continue`, `POST /stream`) also count against a per-teacher daily cap (`AI_AGENT_DAILY_LIMIT`, default 40, SuperAdmin exempt, resets at midnight IST): past it they answer `429 AI_DAILY_LIMIT`, and each response carries `X-Daily-Limit` and `X-Daily-Remaining`.
- `POST /` — process AI request → returns `generationId`
- `POST /continue` — continue clarification → returns `generationId`
- `GET /classes` — teacher's classes
- `GET /tasks` — available AI tasks
- `GET /health` — AI service health
- `GET /export/:generationId` — download as PDF
- `POST /stream` — the same generation, streamed
- `POST /conversations`, `GET /conversations` — create and list chat conversations
- `GET /conversations/:conversationId/messages`, `POST /conversations/:conversationId/messages`, `DELETE /conversations/:conversationId` — read, add to and delete a conversation

### School Operations

The school modules below all sit behind `auth`, `isPrincipal` or `isTeacherOrPrincipal`, and `principalSchoolScope`, so a principal only reaches their own school (SuperAdmin has no limit). Money is stored in paise and returned in rupees.

#### Fees (`src/modules/fees/`, mounted at `/fees`)
Principal writes; teachers and principals read and record payments. Models: `FeeHeadMaster`, `FeeStructure`, `FeeInvoice`, `FeePayment`, `FeeSettings`, `FeeAudit`.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/heads` | GET, POST | read: staff, write: principal | Fee heads (price list) |
| `/heads/:id` | PATCH | principal | Edit a head |
| `/heads/:id/retire` | POST | principal | Retire a head (kept for history) |
| `/structures` | GET, POST | read: staff, write: principal | Fee structures with lines, instalments and due dates. Every structure belongs to one class: a create without `classId` is `400 CLASS_REQUIRED` and an unknown class `404 CLASS_NOT_FOUND` |
| `/structures/:id/publish` | POST | principal | Publish a structure |
| `/structures/:id/advance-discount` | PATCH | principal | Advance-payment discount, 0 to 50%, with a reason |
| `/invoices/generate` | POST | staff | Generate bills for a structure (`allInstallments` bills the whole year ahead). A student whose section is in another class, or who has no section, is refused with `400 WRONG_CLASS` naming both classes (structures saved before classes were required are still billable to anyone) |
| `/invoices` | GET | staff | List bills; each row carries `studentName`, `admissionNo` and `classSection` |
| `/defaulters` | GET | staff | Overdue bills, with the same three student fields |
| `/dues/check` | GET | staff | A student's open dues (the TC step checks this) |
| `/invoices/:id/concession` | PATCH | principal | Lower the amount due, never below what is paid |
| `/invoices/:id/cancel` | POST | principal | Cancel a bill with a reason |
| `/students/:studentId/bills` | GET | staff | A student's open bills, oldest due first |
| `/payments/collect` | POST | staff | One payment for several bills, one receipt (`clientRequestId` makes a resend return the first receipt) |
| `/payments` | POST | staff | Record a payment on one bill |
| `/payments/pending` | GET | staff | PENDING payments waiting for the office, including parents' UPI claims |
| `/payments/:id/reconcile` | POST | staff | PENDING UPI or online payment to SUCCESS or FAILED (a reject needs a reason, which the parent sees). The payment row and every bill it pays commit in one transaction |
| `/payments/:id/refund` | POST | principal | Refund: a new REFUND row; a payment can be refunded once. The refund row and every bill it reverses commit in one transaction |
| `/receipts/:receiptNo` | GET | staff | Receipt print data |
| `/collections` | GET | staff | Day book for an IST date range; teachers see only their own collections |
| `/collections/export` | GET | principal | The same ledger for the range as a CSV download (`fee-ledger_<from>_to_<to>.csv`): date and time (IST), receipt no, status, mode, UTR, amount in rupees (a refund is negative), months covered, entered by, student, admission no, class-section, received by |
| `/settings` | GET, PUT | read: staff, write: principal | Receipt prefix, the school's UPI ID and the name parents see in their UPI app, late fine per day |

Late fines accrue per full IST day past the due date, until the bill is paid, unless a principal waives them with a concession.

**Transactions.** Reconcile and refund use the shared `withTransaction` helper (`src/shared/utils/transaction.js`): the payment write and every bill update pass one session and commit together or not at all. It forces the read preference to `primary` (the connection default, `secondaryPreferred`, is rejected inside a transaction), retries on transient errors, and needs a replica set (Atlas is one). Audit rows are written after the commit.

**CSV exports.** Both CSV downloads (the fee ledger here, the UDISE+ student list below) use `src/shared/utils/csv.js`: UTF-8 with a byte-order mark so Excel shows Hindi names correctly, CRLF line ends, quoting where needed, and a leading apostrophe on any text cell that starts with `=`, `+`, `-` or `@`, so a name or note cannot run as a formula when the sheet opens. The file name comes from the `Content-Disposition` header, which CORS exposes to the browser (`exposedHeaders`).

**Parents paying by UPI.** There is no payment gateway and no per-payment fee. A principal saves the school's own UPI ID (and the name parents see) under fee settings. The parent's School card then shows a UPI payment block for what is due now. After paying in their UPI app, the parent sends the 12-digit UTR with "I've paid". That creates one PENDING payment (`source: 'parent'`) for the bills due now, oldest first. It does not count as paid until staff check the bank and confirm it from `/fees/payments/pending`; a reject needs a reason, which the parent sees. A child can have only one open claim, and a UTR can be used once per school (rejected ones included).

#### Attendance (`src/modules/attendance/`, mounted at `/attendance`)
Models: `AttendanceDay`, `AttendancePeriod`, `StaffAttendance`, `AbsenteeEvent`, `SchoolSettings`.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/roster` | GET | staff | Students in a section for the register |
| `/days/mark` | POST | staff | Mark a section's day register (`DRAFT`, `SUBMITTED`, `LOCKED`) |
| `/absentee-alerts/held` | POST | staff | `{ schoolId, sectionId, date?, action: release or discard }` |
| `/days` | GET | staff | One day's register |
| `/school-day` | GET | staff | Every section's register for a day, optional status filter |
| `/periods/mark` | POST | staff | Period register (only when period tracking is on) |
| `/monthly`, `/absentees` | GET | staff | Monthly percentages; absentees for a day |
| `/absentee-alerts` | GET | staff | `?schoolId=&date=` → `{ date, pending, summary, alerts }`: the day's parent messages, each with the child's name, section, `kind` (`ABSENT` or `HALFDAY`), `status`, `sentAt`, channel, held and corrected fields, the parent's 10-digit mobile (or `null`), and the texts `messageHi` (Devanagari) and `messageEn` |
| `/absentee-alerts/:id/sent` | POST | staff | PENDING to SENT (a repeat is harmless); another school's id is `404 ALERT_NOT_FOUND` |
| `/audit/bulk-present` | GET | principal | Flags sections whose registers are almost always all-present (a sign of bulk marking) |
| `/staff/mark`, `/staff/day`, `/staff/:id/regularize` | POST, GET, POST | principal (write), staff (read) | Staff attendance; `PRESENT`, `ABSENT`, `HALFDAY`, `LEAVE`, `HOLIDAY`, with `CL`, `SL`, `EL`, `LWP` leave types |
| `/settings` | GET, PUT | read: staff, write: principal | Period tracking, working weekdays, holidays |

A teacher can submit a register up to 2 days back; older ones need the principal. Once locked, only the principal can edit, with a reason of at least 5 characters. Marking a child absent or half day in the day register queues one `AbsenteeEvent` (`PENDING`) with a Hindi message in Devanagari and an English one, both naming the child. About 15 minutes later a job that runs every 5 minutes sends the alert in the app (bell and phone push) to every parent account linked to the child, never between 9:30 pm and 7 am IST. A child with no parent in the app stays `PENDING`: the office reads the list from `/absentee-alerts`, sends each message from its own phone through a `wa.me` link built from the parent's number, and marks it sent (there is no paid messaging). Correcting the register to present or leave cancels an unsent alert, or sends parents a correction if it already went out in the app. If more than half a section is marked away (at least 4 students), the alerts are held until a teacher or the principal releases or discards them. Only the day register queues these. Writing a register follows the section-teacher rule above (`403 NOT_SECTION_TEACHER`).

#### Timetable (`src/modules/timetable/`, mounted at `/timetable`)
Models: `TimetableVersion`, `TimetableSlot`, `Substitution`.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/versions` | GET, POST | read: staff, write: principal | Weekly grid versions (`DRAFT` or `PUBLISHED`) |
| `/versions/:id/publish` | POST | principal | Publish a version |
| `/slots` | POST | principal | Set slots on a draft version (teacher and section clashes refused) |
| `/week` | GET | staff | The grid in force on a date, or by `versionId` |
| `/teacher-day` | GET | staff | One teacher's periods for a day |
| `/free-teachers` | GET | staff | Teachers free in a weekday and period; same subject first, then the lightest load that day |
| `/substitutions` | GET, POST | read: staff, write: principal | Cover an absent teacher's period |
| `/substitutions/:id/cancel` | POST | principal | Cancel a substitution |

#### Notices (`src/modules/notice/`, mounted at `/notices`)
Model: `Notice`, `NoticeRead`. A principal posts to `school`, `class` or `section` scope; a teacher to `class` or `section`. Only the author or a principal can edit (the notice is marked edited) or delete; a teacher cannot change another teacher's notice.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/` | GET | staff | Paged list (`schoolId`, `page`, `limit` up to 50) with `seen` and `parents` counts ("seen by X of Y") |
| `/` | POST | staff | `{ schoolId, title, body, scope, classId?, sectionId?, lastDate? }` |
| `/:id` | PATCH | author or principal | Edit title, body or last date |
| `/:id` | DELETE | author or principal | Delete |

Parents read notices through the School card (see Parent School View below).

#### Gradebook (`src/modules/gradebook/`, mounted at `/gradebook`)
Models: `ExamPlan`, `MarkSheet`, `ReportCard`.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/plans` | GET, POST | read: staff, write: principal | Exam plans with weighted exams (`DRAFT` to `PUBLISHED` to `LOCKED`) |
| `/plans/:id/publish`, `/plans/:id/lock` | POST | principal | Publish, or lock all sheets and cards |
| `/marks` | GET, POST | read: staff; write: staff, narrowed by the section-teacher rule (see Sections) | Mark sheet for a section, subject and exam; `absent` students are left out of averages. A refused write is `403 NOT_SECTION_TEACHER` |
| `/cards/publish` | POST | principal | Publish one student's report card (weighted %, grade, attendance %); republishing needs a reason |
| `/cards` | GET | staff | Report cards |
| `/class-totals` | GET | staff | Class totals for a section and plan |

Report cards are immutable snapshots. Weighted % and grade are computed on publish, and no class ranks are published.

#### Onboarding: Import, Student Records, Transfer Certificates, Logins
Models: `TcCertificate`, `TcCounter`, `StudentRecordAudit`, `PromotionRun`, `StudentYear`. The routes mount at `/school/import-students`, `/school/students/*`, `/tc/*`, `/parent-logins`, `/student-logins` and `/promotion/*`.

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/school/import-students` | POST | principal | Bulk student import, up to 500 rows; admission numbers are unique per school. Optional record columns are saved as the student's record; a re-import only fills blank fields |
| `/school/students/export` | GET | principal | The school's current students as a UDISE+ CSV (see below) |
| `/school/students/:studentId/record` | GET | staff | A student's school record and its change history |
| `/school/students/:studentId/record` | PATCH | principal | Correct the record; every change is logged old to new |
| `/tc/request` | POST | staff | A teacher's request waits for the principal (`PENDING`, no TC number). A principal's request issues at once. Open dues block Classes 9 to 12 (`BLOCKED`) unless a principal overrides with a reason; Classes 1 to 8 are never blocked for dues, and neither is a student whose class is unknown (no section, or a class that cannot be graded) |
| `/tc` | GET | staff | The school's TC list, filtered by `?status=` |
| `/tc/:studentId` | GET | staff | The student's TC history |
| `/tc/:tcId/approve` | POST | principal | `PENDING` to `ISSUED`; the TC number is assigned now |
| `/tc/:tcId/reject` | POST | principal | `PENDING` to `REJECTED`, with a reason |
| `/tc/:tcId/cancel` | POST | principal | `ISSUED` to `CANCELLED`, with a reason; the student is back on the class list |
| `/promotion/preview` | GET | principal | What a year-end promotion would do (see Year-end promotion below) |
| `/promotion/run` | POST | principal | Run it; `{ keepBack?, expectedStudents? }` |
| `/promotion/:runId/undo` | POST | principal | Undo the last run, within 30 days |
| `/school/students/:studentId/years` | GET | staff | The student's finished years with the outcome of each |
| `/parent-logins` | GET, POST | principal | List a section's families; issue logins on a printed password slip (one per family, password shown once) |
| `/parent-logins/renew` | POST | principal | New slip for one student's family; ends that family's sessions |
| `/student-logins` | GET, POST | principal | List a section's students and their login state; issue logins on a printed password slip (Class 6 and above, imported students only; password shown once) |
| `/student-logins/renew` | POST | principal | New slip for one student, even one who already uses their login |

**Student records.** Optional fields saved on the student: date of birth, gender, father's, mother's and guardian's names, category, nationality, date and class of first admission, PEN (11 digits), APAAR ID (12 digits) and home address (one line, up to 300 characters; line breaks become commas). The TC and report card print them. Dates are read day first. AskAide never stores Aadhaar numbers: there is no field for it, and a 12-digit PEN is refused. An APAAR ID can be used by one student per school.

**Transfer certificate steps.** A teacher's request is `PENDING` and has no TC number until the principal approves it. An issued TC takes the student off the class list; cancelling it (the number is never reused) brings them back. A cancelled TC prints stamped CANCELLED.

**Student login slips.** A student's login ID is built from the school code and admission number. Slips are only made for students of Class 6 and above, because practice starts at Class 6. Passwords are stored only as hashes, so they can be printed only in the response that set them. A section batch skips students who already use their login. A student who has signed in before but never had a slip counts as already using their login, so a section print does not reset their password; the reset is a conditional update, so a student who signs in between the read and the write is left alone.

**UDISE+ student list.** `GET /school/students/export` (principal or SuperAdmin) returns one CSV row per student still at the school (a TC takes them off), ordered by class, section and name: admission no, PEN, APAAR ID, name, gender, date of birth (DD/MM/YYYY), class, section, father's, mother's and guardian's names, parent phone, social category, nationality, date of admission, class at admission and address. Anything the school never entered stays blank; nothing is invented, and there is no Aadhaar column.

**Year-end promotion** (`promotion.service.js`). The whole school moves up one class in one step, planned from the state before any move so 9th-A to 10th-A and 10th-A to passed out do not collide. Every student on a class list goes to the next class in the same section name; a missing target section is created with the source section's medium and strength and no class teacher. Students in the school's highest class with a section pass out (`leftSchoolAt` set, like a TC: off attendance and billing, history kept). `keepBack` students stay where they are (`DETAINED`). Each student gets one `StudentYear` row for the finished year (class, section label, outcome, and what the run changed so undo can restore it), `School.currentAcademicYear` moves to the next year, and everything commits in one transaction: if a student moved during the run, nothing is written (`409 PLAN_CHANGED`). A unique partial index allows one live `PromotionRun` per school and year (`409 ALREADY_PROMOTED`; `409 LATER_YEAR_PROMOTED` when a later year was promoted). The preview lists blockers (`MISSING_CLASS`: the next class is not set up; `UNKNOWN_CLASS`). Undo works for the latest run for 30 days (`409 UNDO_TOO_LATE`, `409 ALREADY_UNDONE`): it puts students back from their year rows, skips anyone moved since, removes sections the run created that nothing uses, deletes the year rows and restores the school year. Old attendance, marks and fee records are never touched.

#### Demo School (`src/modules/demo/`, mounted at `/demo`)
A public, read-only-ish school for trying the product. Its accounts and school carry `isDemo: true`. The school is rebuilt every night at 02:00 IST by `demoScheduler.js` and can be rebuilt on demand.

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/demo/login` | POST | none, 20 per hour per IP | `{ role?: 'principal' \| 'teacher' \| 'parent' \| 'student' }` → `{ user, tokens }`, no password |
| `/demo/status` | GET | SuperAdmin | `{ ready, rebuilding, incomplete, lastFailure, school }`. `incomplete` means half-built (the school exists but has no sections); `lastFailure` (`at`, `reason`, `error`, `attempt`, `retryAt`) is cleared by the next successful rebuild and is kept per server instance (lost on restart) |
| `/demo/rebuild` | POST | SuperAdmin | Rebuild now (`202`, runs in the background) |

**Rebuild resilience.** A rebuild wipes the old demo first, so a failure halfway leaves it half-empty. A failed rebuild is retried twice, 3 and 10 minutes later, then waits for the next nightly run. A demo with no school, or a school with no sections, counts as broken: the start-up check rebuilds it, and a demo sign-in that finds it broken starts a rebuild and answers `503 DEMO_NOT_READY` instead of signing into empty data.

Demo accounts are blocked from account and profile changes and from creating teachers or linking parents to children (`403 DEMO_READ_ONLY`). Demo users are excluded from admin metrics, leaderboards, public stats, feedback stats and comeback nudges.

#### Parent Dashboard (`/parent-dashboard`)
All routes sit behind `auth, isParent`; every `:childId` must be a linked child:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/children` | GET | The signed-in parent's linked children |
| `/child/:childId/overview` | GET | One child's overview (progress, streaks, recent activity) |
| `/child/:childId/subject/:subjectId/progress` | GET | Subject-level progress for the child |
| `/child/:childId/subject/:subjectId/weak-topics` | GET | The child's weak topics in the subject |
| `/child/:childId/activity` | GET | The child's activity feed |
| `/child/:childId/school` | GET | School view (see below). Optional `?month=YYYY-MM` |
| `/child/:childId/receipts/:receiptNo` | GET | A fee receipt for printing |
| `/child/:childId/report-cards/:planId` | GET | A published report card for printing |
| `/child/:childId/fees/upi-claim` | POST | Parent's "I've paid" claim after paying the school's own UPI ID. Body `{ utr }` (12 digits). Records a PENDING payment that counts only after the office confirms it |
| `/notices/read` | POST | Mark notices seen (`noticeIds`, 1 to 50) |

**School view** (`/child/:childId/school`) returns the child's school name, section and attendance for the month (with today's status and `schoolToday` respecting working days and holidays), fees (due by today, overdue, next bill, receipts), published report cards, notices from the last 60 days with read flags, and the homework this IST week and the next 7 days.

#### Parent–Student Links (`/parent-students`)
Staff manage who counts as a child's parent; a parent can unlink themselves:

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/bulk` | POST | teacher or principal (own school) | Link parents to students; `parentEmails` auto-creates parent accounts. Demo schools are blocked |
| `/` | GET | teacher or principal (own school) | List links with filters |
| `/unlink/:studentId` | DELETE | parent | The signed-in parent unlinks themselves from a student |

#### Principal Dashboards (`/principal`)
All routes sit behind `auth, isPrincipal`; the school is resolved from the signed-in user inside the service, so a principal only ever sees their own school:

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/today` | GET | Counts only, computed by aggregation: attendance (present %, sections not marked), fees collected today, this month and overdue, pending UPI, staff away and substitutions, and TCs issued this month |
| `/overview` | GET | School-wide overview numbers |
| `/classes` | GET | Class-level performance |
| `/subjects` | GET | Subject-level performance |
| `/teachers` | GET | Teacher-level performance |
| `/students` | GET | Filterable student list |
| `/student/:studentId` | GET | One student's detail view |

#### Principal Accounts (`/principals`)
SuperAdmin-only CRUD for principal accounts (admin panel): `POST /` (create, with school), `GET /get-all`, `PUT /:id`, `DELETE /:id`.

#### Campaigns (`/campaign`, SuperAdmin)
Email campaign management (Brevo or SendGrid; sends are batched 300 ms apart to stay under the API rate limit):

| Endpoint | Method | Who | Description |
|----------|--------|-----|-------------|
| `/unsubscribe` | GET, POST | none (public) | RFC 8058 one-click unsubscribe — registered before the auth guard, because it is opened from an email client with no session |
| `/` | POST, GET | SuperAdmin | Create a campaign draft; list campaigns (paginated) |
| `/:id` | GET, PUT, DELETE | SuperAdmin | Read, edit, delete a draft |
| `/:id/send` | POST | SuperAdmin | Send the campaign |

A failed campaign records its most common failure reason.

Every campaign excludes users who have unsubscribed; transactional mail (OTP, password reset and similar) is still sent.

### Misc
| Module | Endpoints |
|--------|-----------|
| Leaderboard | `GET /` (top 10 of this week, from Monday 00:00 IST, with first names), `GET /subject/:subjectId` (all-time); each board is cached for 2 minutes |
| Feedback | `POST /` (public, signed-in optional) and, for SuperAdmin, `GET /admin`, `PATCH /admin/:id`, `DELETE /admin/:id` (see below) |
| Goals | `GET /`, `PUT /` |
| Stats | `GET /public` |
| Student | `POST /create`, `GET /get-all` |
| Admin metrics (SuperAdmin, `/admin/metrics`) | `GET /overview`, `/users`, `/new-users`, `/users/:id/detail`, `/content`, `/question-jobs`, `/engagement`, `/feedback-insights`; `PATCH /users/:id/approval`; `POST /question-jobs/retry-failed`, `/question-jobs/:id/retry` |
| AI System (SuperAdmin, `/admin/system/llm`) | `GET /status`, `/models`; `POST /test`, `/active`, `/reset`, `/features/:feature`, `/features/:feature/reset` |
| Inline feedback (`/inline-feedback`) | `POST /` (reaction), `GET /sentiment/:feature` (teacher or principal), `GET /sentiment` (SuperAdmin) |
| Behavioral prompt (`/behavioral-prompt`) | `GET /check`, `POST /dismiss`, `GET /trend/:userId` |
| Suggestions (`/suggestions`) | `POST /`, `GET /`, `GET /mine`, `GET /recently-shipped`, `GET /user-impact`, `POST /:id/upvote`; `PUT /:id/respond`, `/:id/hide`, `/:id/unhide` (SuperAdmin) |

**Feedback rules.** `PATCH /admin/:id` with `status: resolved` may carry `notify: { message?, link? }` to tell the sender once. `POST /feedback` takes `{ name, email?, feedback, source?, category?, context?, replyNumber?, website? }`. `category` is one of `wrong_question`, `app_problem`, `hard_to_understand`, `idea` (an unknown value is stored as empty). `context` holds short strings only: `path`, `questionId`, `sessionId`, `version`, `device` (a summary such as "Android Chrome 126, 390x844", never a raw user agent or IP) and `error` (a message only, no stack); each is cut to its limit. `replyNumber` (a 10-digit mobile, `+91` and spaces accepted) is stored only when the sender is signed in as a Teacher or Principal; for anyone else it is dropped without an error so an edited client cannot store a child's number, and a malformed number from a teacher or principal is `400 INVALID_PHONE`. The limit is 10 an hour per signed-in user and 5 an hour per IP for guests (optional auth runs before the limiter so it knows who is asking). The Google Sheet mirror gets the type in front of the text. The admin inbox filters on `status`, `source` and `category`; `DELETE /admin/:id` removes a message permanently (`400` for a bad id, `404` when not found).

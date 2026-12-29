---
title: "Features"
description: "Catalog of shipped frontend features: authentication, the AI study experience, progress analytics, sharing and referrals, and dashboards."
sidebar_position: 70
---

# Features

> Complete list of all user-facing features in the AskAideAI frontend application.
> Last Updated: December 29, 2026

---

## Authentication & User Management

### Login
**Status:** ✅ Completed
**Description:** Users can log in with email or username and password, or with Google, using JWT authentication. The 2-hour access token is refreshed automatically, once at a time across all open tabs (a Web Lock), so two tabs never log each other out. On session expiry, the system stores `auth:sessionExpired` + `auth:returnTo` flags in sessionStorage, redirects to `/login`, and shows a toast: "Your session expired. Please sign in again to continue." After login, the user is returned to their original destination. **Keep me signed in** is real: unchecked, the sign-in ends when the browser is closed (the app notes a last-seen time every 30 seconds and drops the saved sign-in at the next start if it is older than 3 minutes); checked, nothing changes. Google's sign-in script is loaded only on the screens that show a Google button (login, signup, join, challenge), not for every visitor. With the `VITE_AUTH_COOKIES=true` flag the tokens stay in the backend's httpOnly cookies and the browser keeps only a placeholder; the flag is off by default and is meant for when the API is served from the app's own site. A Pixel Buddy mascot on this screen explains a failed sign-in and offers the next step (see Pixel Buddy below).
**Pages:** /login
**Components:** 
- `Login.jsx`
- `FitGoogleLogin.jsx` (sizes Google's button to its container)
- `buddy/buddy.js`, `buddy/friendlyError.js` (Pixel Buddy)
**API Dependencies:** 
- POST `/authenticate/login`
- POST `/authenticate/google`
- POST `/authenticate/refresh`
**Added:** Initial release. Keep me signed in and the cookie flag added November 2026.

---

### Pixel Buddy (Login)
**Status:** ✅ Completed
**Description:** A small green pixel robot (the open-source Pixel Buddy, MIT, vendored in `src/buddy/vendor/`) greets visitors on the sign-in screen. When a sign-in fails it explains the problem in plain English and offers the next step as a button: **Reset password** or **Create an account**. The inline error box stays as it was. The buddy is skipped for users who prefer reduced motion. It only appears on screens listed in `BUDDY_ROUTES` (`src/buddy/config.js`), which is `/login` only, so it never shows on teacher, principal, admin, parent or School Ops screens. `VITE_BUDDY_ENABLED=false` turns it off everywhere.
**Pages:** /login
**Components:**
- `buddy/BuddyHost.jsx` (mounted once in `App.jsx`, shows or hides the buddy by route)
- `buddy/buddy.js` (`buddy.say()`, a no-op on screens that are not enabled)
- `buddy/friendlyError.js` (API errors to short student-friendly lines)
- `buddy/config.js`, `buddy/vendor/pixelbuddy.js`
**API Dependencies:** None
**Added:** October 2026

---

### User Registration
**Status:** ✅ Completed
**Description:** New users sign up with name, email and password, or with Google, and are signed in straight away. The password needs 8+ characters with at least one letter and one number. `/signup?role=teacher` creates a free teacher account (email or Google) that lands on `/teacher`. A friend's invite code and UTM tags from the first visit are sent with both email and Google signup. A new email signup gets a link by email: `/verify-email/:token` shows "Email confirmed" (or why the link did not work), and until then app pages show a slim banner with **Resend email** and a close button. Nothing is blocked while the banner shows, and older or imported accounts never see it.
**Pages:** /signup, /verify-email/:token
**Components:** 
- `Signup.jsx`
- `FitGoogleLogin.jsx`
- `auth/ConfirmEmail.jsx`, `auth/EmailVerifyBanner.jsx`
**API Dependencies:** 
- POST `/authenticate/signup`
- POST `/authenticate/google`
- POST `/authenticate/verify-email-link`, POST `/authenticate/resend-verification`
**Added:** Initial release. Teacher self-signup added October 2026. Email confirmation added November 2026.

---

### Password Recovery
**Status:** ✅ Completed
**Description:** Users can reset their password via email link
**Pages:** /forgot-password, /update-password/:id
**Components:** 
- `ForgotPassword.jsx`
- `UpdatePassword.jsx`
**API Dependencies:** 
- POST `/authenticate/reset-password-token`
- POST `/authenticate/reset-password`
**Added:** Initial release

---

### Profile Management
**Status:** ✅ Completed
**Description:** Users can view and update their profile information. The name has an inline **Edit**. The email has a **Change** flow: enter the new address, get a 6-digit code there, and enter it to switch. The email only changes once the code is confirmed. Errors from the server (tries left, expired code, address already taken) are shown, with a 60-second resend countdown.
**Pages:** /profile
**Components:** 
- `Profile.jsx`
- `profile/NameEditor.jsx`
- `profile/EmailChanger.jsx`
**API Dependencies:** 
- GET `/profile/details`
- PUT `/profile/name`
- POST `/profile/email/request-change`
- POST `/profile/email/confirm-change`
**Added:** Initial release. Name edit and email change added October 2026.

---

## AI-Powered Study Experience

### Study Configuration
**Status:** ✅ Completed
**Description:** Users select class, subject, chapter, question type, and difficulty before starting a practice session. Can also be pre-populated from the Progress page ("Start Learning" button navigates here with class/subject/chapter pre-selected), from a class the student just joined, or from a challenge's chapter. A visitor who tried a chapter on `/try` and then signed up gets their first session on that same chapter (remembered for a day, used once). The class dropdown shows all 7 classes (6th–12th) without an inner scroll. The last committed class, subject and chapter are remembered per user in the browser (`utils/studyLastConfig.js`), so a returning student confirms the chapter and starts. New sessions default to Easy difficulty.
**Pages:** /study
**Components:** 
- `Home.jsx`
- `StudyConfig.jsx`
**API Dependencies:** 
- GET `/study/configuration?classIds=`
**Added:** Initial release

---

### Question Practice
**Status:** ✅ Completed
**Description:** AI-generated questions with real-time feedback and explanations. Each answer is saved the moment it is given, so leaving mid-session loses nothing. There is no "leave session?" warning on tab or app switches; in-app navigation still asks to confirm. A session the student leaves without pressing End Session is still ended (a `keepalive` request when the tab closes). The practice tour starts after the first answer, not over the first question, and leaves the page undimmed so answers stay clickable.

- **Marking:** multiple choice is compared exactly. A typed fill-in-the-blank answer ignores letter case, spaces, a hyphen between two letters, a trailing full stop and subscript or superscript digits, so `Oxygen` matches `oxygen` and `CO₂` matches `CO2`; other digits and a minus sign still have to match. The answer box turns off auto-capitalise, auto-correct and spell check.
- **After each answer:** a right answer moves on after 1.5 seconds. A wrong answer shows an answer panel with the verdict and the full explanation, and waits for **Next**. **Report** sits under the question and reports the question that was on screen when it was tapped.
- **10-answer pause:** after every 10th answer the screen pauses with "10 done. You got N of 10 right. Continue or finish?" instead of the counter rolling on from question 10 of 10 to 11 of 20. A student's first session also gets a "5 done!" finish line, which gives way to the pause at 10.
- **History:** each answered question is one line (a wrong one keeps the right answer) and never appears twice. Explanations show `*italic*` and `**bold**` as emphasis, and options never show a stray `A.` to `D.` letter.
- **While questions are written:** the screen says what the server is doing: "Getting your questions ready...", "Writing new questions from your chapter..." or "Almost there, saving your questions...".
- **Phones:** the header wraps and shrinks, the picker needs no inner scroll, and **Start Learning** is pinned above the bottom bar.
**Pages:** /study
**Components:** 
- `QuestionPractice.jsx`
- `CurrentQuestion.jsx`
- `Sidebar.jsx`
- `UserAnswers.jsx`
**API Dependencies:** 
- GET `/questions/batch/chapter/:chapterId/type/:type/difficulty/:difficulty/session/:sessionId`
- POST `/sessions` (start session)
- PATCH `/sessions/:id/end` (end session)
- POST `/user-answers/batch` (one answer per call)
**Polling Mechanism:** When questions are being generated, the frontend polls the question batch endpoint every 5 seconds (up to 60 polls). The response includes a `status` field with possible values:
  - `generating` — AI is still generating questions, retry later
  - `mastered` — all topics are mastered; no questions returned (positive terminal state)
  - `failed` — AI generation failed after retries; show error to user

  While `generating`, the response can also carry a `stage` (`starting`, `writing`, `saving`) that the screen shows as the progress line above.
**Added:** Initial release. Marking, 10-answer pause and progress stages added November to December 2026.

---

### Session Results
**Status:** ✅ Completed
**Description:** Users can view session summary with correct/incorrect answers. The results come first: a new badge is its own card shown after them (confetti only from 50% correct), and the results are a real dialog that Esc closes like **Back to Dashboard** while a tap outside does nothing. A **Weak topics** card names the topics under 50% correct in that session (worst first, up to three) and **Practise these** starts a session on the same chapter; with no weak topic a plain **Practise again** takes its place. **Practise** is the large primary action and the rating sits on one line right under it. When the student leaves the results, the 0 to 10 "would you recommend AskAide to a classmate" survey may open (a dialog with 44 px score cells, an optional comment and **Not now**), never on top of the score. After a session with at least one answer, a small card can ask whether to turn on phone alerts so a skipped day gets a 7 pm reminder (not for demo accounts, at most three asks, a week apart). After a session of 3 or more answers, **Challenge on WhatsApp** (and a copy-link button) sits in the card's pinned footer, so it is on screen without scrolling on any phone. A student's first finished session shows a short first-session hero above the score, once per user; it praises the real score and points at tomorrow's streak.
**Pages:** /study
**Components:** 
- `SessionResultModal.jsx`
- `BadgeUnlockToast.jsx`
- `ChallengeShareCard.jsx`
- `UserAnswers.jsx`
**API Dependencies:**
- Session data held by the study screen
- POST `/badges/check`
- POST `/challenges`
**Added:** Initial release

---

## Progress Tracking & Analytics

### Subject Progress
**Status:** ✅ Completed
**Description:** Overview of learning progress across all subjects with coverage and mastery metrics
**Pages:** /progress
**Components:** 
- `Progress.jsx`
- `SubjectSummary.jsx`
**API Dependencies:** 
- GET `/topic-progress/progress/subject/:subjectId`
**Added:** December 2025

---

### Chapter Progress
**Status:** ✅ Completed
**Description:** Detailed chapter-level breakdown with topic mastery visualization
**Pages:** /progress
**Components:** 
- `ChapterList.jsx`
- `ChapterDetailView.jsx`
**API Dependencies:** 
- GET `/topic-progress/progress/subject/:subjectId` (the signed-in user's progress; chapters and topics are inside it)
**Added:** December 2025

---

### AI Insights
**Status:** ✅ Completed
**Description:** AI-generated learning recommendations per chapter/subject. Each ends with a **Practise** button. When the day's AI limit is used up, the panel shows the server's message, which says when it resets, instead of "Failed to load. Please try again." Topic rows in the chapter view are buttons that start that chapter's practice.
**Pages:** /progress (modal/panel)
**Components:** 
- `ChapterDetailView.jsx`, `SubjectSummary.jsx` (render AI insights in Markdown)
**API Dependencies:** 
- GET `/topic-progress/ai-insights/chapter/:chapterId`
- GET `/topic-progress/ai-insights/subject/:subjectId`
**Added:** December 2025

---

## Sharing, Referral & Notifications

### Challenge a Friend
**Status:** ✅ Completed
**Description:** After a practice session of 3 or more answers, a student sends the same questions to friends on WhatsApp. Friends open `/c/:code` and play without logging in, then see whether they beat the sender and the scoreboard. Signing in shows the right answers with explanations and puts their score on the scoreboard; a guest's play is claimed to their new account after sign-in. A friend's challenge answers count towards the referral gift.
**Pages:** /study (result card), /c/:code, /c/:code/results
**Components:**
- `common/ChallengeShareCard.jsx`
- `pages/ChallengePlay.jsx`
- `pages/ChallengeResults.jsx`
- `common/ChallengeGiftNote.jsx`
**API Dependencies:**
- POST `/challenges`, GET `/challenges/mine`
- GET `/challenges/:code`, POST `/challenges/:code/attempts`
- POST `/challenges/attempts/:attemptId/claim`, GET `/challenges/:code/review`
**Added:** October 2026

---

### Refer & Earn
**Status:** ✅ Completed
**Description:** The Refer & Earn page gives each student an invite link and message. When a friend joins and answers 3 questions on a new account, both get a gift: a free practice paper and a streak shield. Students redeem a practice paper for any chapter (PDF), see their squad badges, the friends who joined and their status, and the challenges they sent. Every share button adds the student's `?ref=` code to links to our own site.
**Pages:** /referral
**Components:**
- `pages/ReferralPage.jsx`
- `common/ReferralCard.jsx` (dashboard)
- `hooks/useReferralCode.js`
**API Dependencies:**
- GET `/referral/my-code`
- POST `/referral/redeem/:code`
- POST `/referral/rewards/practice-paper`
**Added:** Rebuilt October 2026

---

### Invite Attribution
**Status:** ✅ Completed
**Description:** The first visit's `?ref=` invite code and UTM tags are remembered for 30 days (`utils/acquisition.js`) and sent with both email and Google signup, so a friend who browses first and signs up later is still credited. Signed-in visitors are not recorded.
**Pages:** All public pages, /signup
**Components:**
- `utils/acquisition.js`
- `utils/pendingChallenge.js` (pending challenge claim and pending class join, `postAuthPath()`)
**Added:** October 2026

---

### In-App Notifications
**Status:** ✅ Completed
**Description:** Signed-in users get a notification bell. It shows an unread count and opens one panel: a top sheet on phones, a popover beside the bell on desktop. Opening the panel marks everything read. Tapping a notification goes where it points. A toast shows the newest unread notification once, also when news arrives while the app is open, but stays quiet during practice (`/study`) and quizzes. Examples: a friend played your challenge, a friend joined with your invite, a gift unlocked, a badge earned, students joined your class link, or an announcement from the AskAide team (shown with a megaphone icon, and it opens the page the sender linked to, if any).
**Where the bell is:** the desktop sidebar on app pages, the top Navbar on public pages, beside the dashboard greeting on phones, a count on the BottomNav **Menu** tab, and a **Notifications** row in the mobile menu.
**Phone alerts:** at the top of the panel, an **Alerts on this phone** switch turns on web push for this browser (see Phone Alerts below).
**Pages:** All pages for signed-in users
**Components:**
- `notifications/NotificationBell.jsx`
- `notifications/NotificationCenter.jsx`
- `notifications/NotificationToaster.jsx`
- `notifications/PushToggle.jsx`
- `hooks/useNotifications.js` (one shared store; unread count polled every 60 s while the tab is visible)
**API Dependencies:**
- GET `/notifications`, GET `/notifications/unread-count`
- POST `/notifications/read`
**Added:** October 2026

---

### Phone Alerts (Web Push)
**Status:** ✅ Completed
**Description:** Users can get the bell's news as a notification on their phone's lock screen, even when AskAide is closed. An **Alerts on this phone** switch sits at the top of the notification panel, with a one-line hint underneath ("At most 3 a day, never at night" when on). Turning it on asks the browser for permission, subscribes the device and registers it with the server. Turning it off removes the device. The switch is hidden where the browser cannot do push. If the user blocked notifications, the switch is disabled and the hint says to allow them in the browser's site settings. On an iPhone or iPad outside the installed app, the panel shows the steps to tap **Share**, then **Add to Home Screen**, and open AskAide from there (iOS 16.4 or newer), instead of the switch. Logging out turns alerts off for that device, so a shared phone does not keep alerting the last account. If the browser holds a subscription made by a different account, it is dropped when the next account opens the panel. When a push arrives, the service worker shows its title and text; tapping it focuses an open AskAide tab or opens a new one at the linked in-app page (links are always AskAide paths). Push works only on a production build, because the service worker is off in `npm run dev`. If the server has no web push keys, turning the switch on shows "Phone alerts aren't ready yet".
**Pages:** All pages for signed-in users (the switch is in the notification panel)
**Components:**
- `notifications/PushToggle.jsx`
- `utils/push.js` (browser permission, subscribe and unsubscribe)
- `public/push-sw.js` (loaded into the Workbox service worker through `importScripts`)
**API Dependencies:**
- GET `/notifications/push/key`
- POST `/notifications/push/subscribe`, POST `/notifications/push/unsubscribe`
**Added:** November 18, 2026

---

## Admin Panel

### School Management
**Status:** ✅ Completed
**Description:** SuperAdmin can create, view and update schools
**Pages:** /admin
**Components:** 
- `AdminDashboard.jsx`
- `SchoolManagement.jsx`
**API Dependencies:** 
- GET/POST `/school`, PUT `/school/:id`
**Added:** Initial release

---

### Teacher Management
**Status:** ✅ Completed
**Description:** Create one or many teachers at once, assign to schools, edit and delete
**Pages:** /admin
**Components:** 
- `TeacherManagement.jsx`
**API Dependencies:** 
- GET `/teacher/get-all`, POST `/teacher` (takes a list)
- PUT and DELETE `/teacher/:id`
**Added:** Initial release

---

### Student Management
**Status:** ✅ Completed
**Description:** Create one or many students at once, edit and delete
**Pages:** /admin
**Components:** 
- `StudentManagement.jsx`
**API Dependencies:** 
- GET `/student/get-all`, POST `/student/create` (takes a list)
- PUT and DELETE `/student/:id`
**Added:** Initial release

---

### Section Management
**Status:** ✅ Completed
**Description:** Manage class sections (e.g., "9th - A") for schools
**Pages:** /admin
**Components:** 
- `SectionManagement.jsx`
**API Dependencies:** 
- `/sections` (list by school or class, create, bulk create, update, delete)
**Added:** January 2026

---

### Teacher-Student Linking
**Status:** ✅ Completed
**Description:** Assign teachers to students with section filtering
**Pages:** /admin
**Components:** 
- `LinkManagement.jsx`
**API Dependencies:** 
- POST `/teacher-students/bulk`
**Added:** Initial release

---

### Chapter PDF Upload
**Status:** ✅ Completed
**Description:** Upload chapter PDFs for AI processing and topic extraction. Chapter management shows a coverage line for the selected class (covered, ready, need PDF) and a **Generate next 3 empty** button, which starts question generation for up to three chapters that have no questions yet. Run it, wait for questions to land, then run it again.
**Pages:** /admin
**Components:** 
- `ChapterUpload.jsx`
- `admin/ChapterManagement.jsx` (coverage line and fill-gaps button)
**API Dependencies:** 
- POST `/chapters/create-with-pdf`
- GET `/questions/coverage`
- POST `/questions/generate/missing`
**Added:** Initial release (coverage and fill-gaps: October 2026)

---

### Relation View
**Status:** ✅ Completed
**Description:** List the teacher-student links of a school
**Pages:** /admin
**Components:** 
- `RelationView.jsx`
**API Dependencies:** 
- GET `/teacher-students`
**Added:** Initial release

---

### Chapter-Topic View
**Status:** ✅ Completed
**Description:** View AI-processed chapters with extracted topics
**Pages:** /admin
**Components:** 
- `ChapterTopicView.jsx`
**API Dependencies:** 
- GET `/study/configuration`, GET `/chapters/class/:classId/subject/:subjectId`
- POST `/chapters/check-rag-status`
**Added:** Initial release

---

### Announcements
**Status:** ✅ Completed
**Description:** A SuperAdmin writes a short message and puts it in the notification bell of every user in the chosen groups. The form has a **Title** (up to 80 characters), a **Message** (up to 300), an optional **Open this page when tapped** link (an AskAide page such as `/study`; outside links are refused), **Send to** group buttons (Students, Teachers, Parents, Principals, Normal users, Super admins for testing) and a **School** picker (default: all schools). Instead of groups, a message can go to specific people: paste their email addresses or search by name or email. A live line says **Goes to N users**, a preview shows how the bell row will look, and a note warns if some of the same people got an announcement in the last 24 hours. **Review and send** opens a confirm dialog. Each confirmation carries one request id, so a retry cannot send twice. The **Sent** list shows each announcement with its status (Sending, Sent, Stopped, Withdrawn), how many users it reached, how many have read it and, once the phone alerts are sent, how many phones it reached ("pushed to N phones"). The confirm dialog notes that phones with alerts on also get it as a push straight away, and shows a warning when it is night in India (9:30 pm to 7 am IST), because announcements are not held back for quiet hours. **Withdraw** removes it from every bell, including for people who already read it, but cannot take back a phone alert that was already shown. Users see it in the bell and as a toast the next time they open the app, and on their phone if alerts are on.
**Pages:** /admin (Announcements tab)
**Components:**
- `admin/AnnouncementsPanel.jsx`
**API Dependencies:**
- POST `/announcements/audience`, POST `/announcements`
- GET `/announcements`, DELETE `/announcements/:id`
**Added:** November 18, 2026

---

### Feedback Inbox
**Status:** ✅ Completed
**Description:** The **Feedback** tab lists the reports sent from the feedback form and the Report buttons. Each card shows the type (Wrong answer / question, App not working, Hard to understand, Idea), the page or question it came from, the device and app build, and any error message that was attached. Status filters carry their own counts so the backlog is visible, a message can be moved between statuses, and when the sender left a WhatsApp number (Teachers and Principals only) there is a **Reply on WhatsApp** link. **Delete** removes a message after a confirm dialog. Resolving a report that came from a signed-in user opens a box with an editable message, an optional in-app link and a tick to notify them; the card then shows **Student notified**.
**Pages:** /admin (Feedback tab)
**Components:**
- `admin/FeedbackCenter.jsx`, `admin/FeedbackInbox.jsx`
**API Dependencies:**
- GET `/feedback/admin`, PATCH and DELETE `/feedback/admin/:id`
**Added:** Inbox September 2026; type, device and delete December 2026

---

### AI System (Live LLM Switching)
**Status:** ✅ Completed
**Description:** SuperAdmin sees which LLM provider/model every AI feature is using (and whether it came from the admin panel or the env default), tests any provider + model with plain / JSON / MCQ checks side by side with the live one, and makes a passing model live instantly — no restart or redeploy. Also switch back, reset to env default, and change history. Only providers whose API key is set on the AI Service can be used; keys are never shown.
**Pages:** /admin (AI System tab)
**Components:**
- `admin/system/AiSystemSettings.jsx`
**API Dependencies:**
- GET `/admin/system/llm/status`, GET `/admin/system/llm/models`
- POST `/admin/system/llm/test`, POST `/admin/system/llm/active`, POST `/admin/system/llm/reset`
**Added:** October 2026

---

## Role-Based Dashboards

### Board Papers Shortcut
**Status:** ✅ Completed
**Description:** Class 10, Class 12 and not-yet-known students see **Board papers** in the sidebar and phone Menu, opening their class's past-paper page. The class comes from the school class, or for students without a school from the class saved on the account (from recent practice or the first-run wizard). The same class drives the board countdown card.
**Components:**
- `hooks/useBoardClass.js`, `utils/boardClass.js`
**Added:** December 2026

---

### Student Dashboard
**Status:** ✅ Shipped (live data)
**Description:** Personalized dashboard with streaks, badges, and activity. Today's and Weekly Activity read the student's real session stats, and the lifetime numbers are labelled **All time**. The daily challenge is the one main button (**Start Practicing** shows only when there is no challenge): **Start Challenge** plays today's questions in a popup, completes the challenge on the server and shows the score with right answers and explanations. Class 10 and 12 students also see a **board exam countdown** ("Science board exam in 80 days. Today: 10 questions from Ch 3") with a **Start** button; the dates come from CBSE's 2027 date sheet and the card hides once that class's exams are over. The tour runs once per user, counted when it starts, with a real **Skip** button and a **Help** button (feedback, take the tour again). DailyGoalCard includes `minHeight: 104px` on skeleton and loaded states to prevent CLS (layout shift). Onboarding overlay has a persistent escape hatch (X button + Escape key) so it never traps the user.
**Pages:** /dashboard
**Components:** 
- `Dashboard.jsx`
- `DailyGoalCard.jsx`
- `OnboardingOverlay.jsx`
- `FirstRunGate.jsx`
- `DailyChallengePlayer.jsx`, `BoardCountdownCard.jsx`
**API Dependencies:** 
- GET `/progress/user/:userId` (dashboard stats), GET `/streaks/:userId` (streak), sessions by user, badges (all live)
**Added:** Initial release
**Notes:** Streaks and badges are served by the backend; the dashboard loads real data with loading, error and retry states

#### First-Run Onboarding (`FirstRunGate`)
The welcome wizard decision is owned by `FirstRunGate.jsx`, mounted **app-level** in `App.jsx` for any authenticated, non-public route — not by the dashboard. This fires the wizard wherever a new student first lands (signup drops students on `/study`, not `/dashboard`). Behavior:
- **Student-only** — staff roles (Teacher/Principal/Parent/SuperAdmin) never see the practice wizard; a missing `accountType` is treated as `Student`.
- **localStorage flag + history fallback** — if `onboarding_<userId>` is unset, it confirms the student has no session history via `studyApi.fetchSessionsByUserId` before showing, so a returning user with cleared storage (new device/cleared cache) isn't re-onboarded; a network failure falls back to showing (the escape hatch makes a false positive harmless).
- **Selection carried into study** — on completion, `OnboardingOverlay` navigates to `/study` with `location.state.preselectConfig` (class/subject/chapter + `mcq`/`Easy` defaults), so the student doesn't re-pick everything. If the student tried a chapter of the same subject on `/try`, that chapter is used instead; a student who arrived from a previous-year paper starts on that paper's subject, on Easy, with a hint on the first question.
- **Greets by first name** — the wizard uses the student's real first name, not the auto-generated username.
- **Tour de-confliction** — the dashboard tour now auto-starts only for established users (question count > 0); the study config tour is suppressed when arriving with a preselected config or while onboarding is still pending, so no tour renders behind the modal.

---

### Parent Dashboard
**Status:** ✅ Completed
**Description:** Parent oversight of a child's practice. For a child on a school class list, a **School card** sits under the practice view: today's attendance, this month's register, fees due, overdue and next with receipts, published report cards, notices from school and **Homework this week**. The card is read-only; fee disputes go to the school office. Notices count as seen when the card loads. A child who is not on a school roster shows no card.
**Pages:** /parent
**Components:** 
- `ParentDashboard.jsx`
- `ChildSchoolCard.jsx` (School card)
**API Dependencies:** 
- GET `/parent-dashboard/children` and the child progress endpoints
- GET `/parent-dashboard/child/:childId/school` (optional `?month=YYYY-MM`)
- POST `/parent-dashboard/notices/read`
**Added:** Initial release (School card: October 2026)

---

### Teacher Dashboard
**Status:** ✅ Completed
**Description:** Class analytics and student performance tracking
**Pages:** /teacher
**Components:** 
- `TeacherDashboard.jsx`
**API Dependencies:** 
- GET `/teacher-dashboard/:teacherId/my-assignments` and the subject analytics endpoints
**Added:** Initial release

---

### Teacher Class Links
**Status:** ✅ Completed
**Description:** Teachers bring students in with a class link. On `/teacher/classes` they create a link for a class and subject (optional section and class size), share it to WhatsApp, copy it, or download a QR code for the projector. Each link shows how many students joined, practised, and were active this week. Links can be turned off. A printable class progress report unlocks once enough students practise, and a printable "Champion Teacher" certificate once enough students practise across all links. A teacher with no students yet sees a "Create your class link" welcome card on `/teacher`.
**Pages:** /teacher/classes, /teacher/classes/:id/report, /teacher/certificate, /join/:code
**Components:**
- `teacher/TeacherClassLinks.jsx`
- `teacher/TeacherClassReport.jsx`
- `teacher/TeacherCertificate.jsx`
- `teacher/PrintSheet.jsx`
- `pages/JoinClass.jsx`
**API Dependencies:**
- POST `/teacher-classes`, GET `/teacher-classes/mine`, PATCH `/teacher-classes/:id`
- GET `/teacher-classes/:id/report`, GET `/teacher-classes/certificate`
- GET `/teacher-classes/join/:code`, POST `/teacher-classes/join/:code`
**Added:** October 2026

#### Join Page (`/join/:code`)
Students open the teacher's link and join in one tap. A guest signs up with Google or email and is joined automatically on return. After joining, the student can start practice with the class and subject already picked.

---

### Teacher Quiz Management
**Status:** ✅ Completed
**Description:** Teachers can create, edit, publish, and analyze quizzes. Includes question bank search and custom question creation. Uses custom DatePicker + time dropdown for deadline selection, custom Dropdown for all select fields (class, subject, show answers after), custom RangeSlider for passing percentage, and branded ConfirmDialog for delete/publish actions.
**Pages:** /teacher/quizzes, /teacher/quiz/new, /teacher/quiz/:quizId/edit
**Components:** 
- `TeacherQuizList.jsx`
- `QuizForm.jsx`
- `QuizQuestionManager.jsx`
- `QuizAnalytics.jsx`
- `QuizCard.jsx`
**API Dependencies:** 
- GET `/quiz/teacher/:teacherId`
- POST `/quiz`
- PUT `/quiz/:quizId`
- POST `/quiz/:quizId/publish`
- POST `/quiz/:quizId/close`
- GET `/quiz/:quizId/analytics`
**Added:** January 2026

---

### Homework Status
**Status:** ✅ Completed
**Description:** Teachers see who has done a quiz (homework) and act on it. The **Who has done it** panel on the quiz analytics page lists every student the quiz is for, as Done, In progress, Not done or Never logged in (never signed in), with the time of the last reminder. Per student, a teacher can send a reminder, open a prepared WhatsApp message to the parent, or give more time (move the deadline). Only the quiz owner can load it. Parents see the same homework in **Homework this week** on the School card, with Done (and score), In progress, Not done or To do, and "N of M done".
**Pages:** /teacher/quiz/:quizId/analytics, /parent
**Components:**
- `teacher/quiz/QuizStudentsPanel.jsx`
- `teacher/quiz/QuizAnalytics.jsx`
- `dashboard/ChildSchoolCard.jsx` (parent view)
**API Dependencies:**
- GET `/quiz/:quizId/students`
- POST `/quiz/:quizId/remind`
- PATCH `/quiz/:quizId/deadline`
- GET `/parent-dashboard/child/:childId/school` (parent view)
**Added:** October 2026

---

### Teacher Question Paper Generator
**Status:** ✅ Completed
**Description:** Teachers and SuperAdmins generate papers from the chapter question banks — exact counts per type (MCQ, fill-in, assertion-reason, 2/3/5-mark, case-based; availability counts shown per type) or a difficulty mix — then edit them in a shared paper editor that looks like a hand-made school paper (exam header, CBSE-style auto instructions, sections A/B with continuous numbering, Set A + Set B, swap / edit / delete / move / add own question, autosave) and download the PDF (print-safe embedded fonts: √, π, ∠, H₂O), the editable Word file and a separate answer key with value points. Written questions come from a separate reviewed store and never reach students.
**Pages:** /question-paper, /question-paper/preview/:paperId, /question-paper/history, /free-paper-generator (public)
**Components:** 
- `PublicPaperGenerator.jsx`
- `QuestionPaperGenerator.jsx`
- `QuestionPaperPreview.jsx` (uses the same editor)
- `QuestionPaperHistory.jsx`
- `question-paper/paper/`: `PaperEditor.jsx`, `paperModel.js`, `paperPdf.js`, `paperDocx.js`, `paperStorage.js` (guest drafts kept on the device)
**API Dependencies:** 
- POST `/question-paper`
- POST `/question-paper/public/generate`
- POST `/question-paper/public/availability`
- POST `/question-paper/swap` / `/public/swap`
- PUT `/question-paper/:paperId`
- GET `/question-paper/history`
- GET `/question-paper/:paperId/preview`
- DELETE `/question-paper/:paperId`
**Added:** April 2026 · Updated October 2026 (paper editor, written types, availability, Set A/B)

---

### Student Quiz Experience
**Status:** ✅ Completed
**Description:** Students can view available quizzes, take timed attempts, submit answers, and view detailed results with explanations. Includes offline answer safety net — answers that fail to save are queued in localStorage (`pendingQuizAnswers:<attemptId>`) and retried on reconnect + before final submit. Reloading the quiz page resumes the attempt with its saved answers and the same question order. When another attempt is allowed, **Try Again** on the result page starts a new attempt and opens it. The quiz list header and the result page link to the quiz history.
**Pages:** /quizzes, /quiz/:quizId/attempt/:attemptId, /quiz/result/:attemptId, /quiz/history
**Components:** 
- `StudentQuizList.jsx`
- `QuizAttempt.jsx`
- `QuizResult.jsx`
- `QuizHistory.jsx`
**API Dependencies:** 
- GET `/quiz/student/available`
- POST `/quiz/:quizId/start`
- POST `/quiz/attempt/:attemptId/answer`
- POST `/quiz/attempt/:attemptId/submit`
- GET `/quiz/attempt/:attemptId/result`
- GET `/quiz/student/history`
**Added:** January 2026

---

## School Ops

Screens for running a school, at `/school-ops/*`. They appear in the **SCHOOL OPS** group of the nav for SuperAdmin, Principal and Teacher. Each job is one tabbed screen, and the tabs shown depend on the account. The server enforces roles; the UI only hides what a role cannot use.

### School Ops Screens
**Status:** ✅ Completed
**Description:** One job per screen, each with its own tabs:

| Screen | Tabs (role) |
|--------|-------------|
| Fees `/school-ops/fees` | Collect, Billing, Receipts (all three roles); Setup (Principal and SuperAdmin); Settings (Principal and SuperAdmin: the school's UPI ID, school year and medium) |
| Day book `/school-ops/collections` | Every receipt in a date range, with totals by mode and cashier; CSV download and print; **Download fee ledger (all cashiers)** for Principal and SuperAdmin. Also the **Pending UPI** list of parents' "I've paid" claims to confirm or reject |
| Attendance `/school-ops/attendance` | Mark, Day view, Staff, Parent messages (all three roles); Class teachers (Principal and SuperAdmin) |
| Timetable `/school-ops/timetable` | Today, Cover (Principal and SuperAdmin); Setup (Principal and SuperAdmin) |
| Gradebook `/school-ops/gradebook` | Enter marks; Plans (Principal and SuperAdmin); Report cards (Principal and SuperAdmin) |
| TC `/school-ops/tc` | Request (Teacher and Principal); approve, reject, cancel and dues-block override (Principal and SuperAdmin); student record (see Transfer Certificates and Student Records below) |
| Notices `/school-ops/notices` | All three roles (see School Notices below) |
| Logins `/school-ops/logins` | Principal and SuperAdmin: **Parents** (index) and **Students** printed slips (see below). `/school-ops/parents` redirects here |
| Promotion `/school-ops/promotion` | Principal and SuperAdmin: year-end promotion (see below) |
| Import `/school-ops/import` | Principal and SuperAdmin: Excel (.xlsx) or CSV of students, up to 500 rows, previewed before import; **Download student list (CSV)** for UDISE+. The demo-school rebuild stays SuperAdmin-only |

Collect can take an advance or several months in one payment: the server spreads it oldest-first and applies the principal's advance discount when every remaining month of a fee is paid. One receipt is issued for the whole payment. Pickers choose the school, class, section and student from lists, not pasted IDs.
School-only classes: Nursery, LKG, UKG and Classes 1 to 5 appear in the school pickers and the SuperAdmin Sections screen (the class list is requested with `?schoolOnly=include`), but never in practice. A school student whose classes are all school-only who opens Study sees "Practice starts from Class 6".
**Pages:** /school-ops/fees, /school-ops/collections, /school-ops/attendance, /school-ops/timetable, /school-ops/gradebook, /school-ops/tc, /school-ops/notices, /school-ops/logins, /school-ops/promotion, /school-ops/import
**Components:**
- `school-ops/fees/*` (FeesLayout, CollectPanel, BillingPanel, ReceiptsPanel, SetupPanel), `school-ops/CollectSection.jsx`
- `school-ops/attendance/*` (AttendanceLayout, MarkPanel, DayPanel, StaffPanel, AlertsPanel, ClassTeachersPanel)
- `school-ops/timetable/*` (TimetableLayout, TodayPanel, CoverPanel, SetupPanel)
- `school-ops/gradebook/*` (GradebookLayout, EntryPanel, PlansPanel, CardsPanel)
- `school-ops/fees/SettingsPanel.jsx` (the school's UPI ID and payee name), `school-ops/SchoolYearCard.jsx` (school year and medium), `school-ops/fees/PendingUpiPanel.jsx`, `school-ops/PromotionPanel.jsx`
- `school-ops/CollectionsPanel.jsx`, `school-ops/TcPanel.jsx`, `school-ops/StudentRecordForm.jsx`, `school-ops/ImportPanel.jsx`, `school-ops/importParse.js` (reads .xlsx and CSV)
- `school-ops/shared.jsx` (`useOpsRole()`: `canSetup` and `canApprove` are both Principal and SuperAdmin), `school-ops/pickers.jsx`
**API Dependencies:**
- `/fees/*` (heads, structures, invoices, payments, collect, receipts, defaulters, collections)
- `/attendance/*` (days, school-day, monthly, absentees, staff, settings)
- `/timetable/*`, `/gradebook/*`
- `/tc/request`, `/tc`, `/tc/:studentId`, `/tc/:tcId/approve|reject|cancel`, `/school/students/:studentId/record`, `/school/import-students`
- GET `/fees/payments/pending`, `/fees/settings` (PUT to save)
- GET `/fees/collections/export` (fee ledger CSV), GET `/school/students/export` (UDISE+ student list CSV)
- GET `/attendance/absentee-alerts`, POST `/attendance/absentee-alerts/:id/sent`
- PATCH `/school/:schoolId/academic` (school year and medium)
- GET `/promotion/preview`, POST `/promotion/run`, POST `/promotion/:runId/undo`
- `/notices`, `/parent-logins`
**Added:** October 2026

---

### Principal Today
**Status:** ✅ Completed
**Description:** The principal's first screen at `/principal` is "Today at my school": attendance, fee collection, staff and transfer certificates for the day, at a glance. Each card links to the School Ops page that acts on it (registers and absentees, defaulters and collect, staff register, substitutions, day book). Counts only, computed when the screen opens. On a day with no school it says so.
**Pages:** /principal
**Components:**
- `principal/PrincipalToday.jsx`
- `principal/shared.jsx` (PrincipalTabs: Today, Overview, Classes, Subjects, Teachers, Students)
**API Dependencies:**
- GET `/principal/today` (optional `schoolId`)
**Added:** October 2026

---

### School Year and Medium
**Status:** ✅ Completed
**Description:** Every School Ops screen opens on the school's current academic year. The old free-text year boxes are now one picker offering last, current and next year; it opens on the year the Principal chose, or on the calendar year (from 1 April) when none is set. A **School year & medium** card under Fees → Settings (Principal and SuperAdmin) sets that year and the school's medium or media of instruction. When the school runs more than one medium, each section can say which one it is, because UDISE+ asks per section. Choosing the calendar year stores no override, so it moves on by itself next April. A fee structure also has a class, chosen from the school's sections; Billing warns and disables **Generate** when the section picked is in another class.
**Pages:** /school-ops/fees (Settings tab, and the year picker on every School Ops screen)
**Components:**
- `school-ops/SchoolYearCard.jsx`, `school-ops/pickers.jsx` (`YearSelect`), `utils/academicYear.js`
**Added:** November 2026

---

### Year-End Promotion
**Status:** ✅ Completed
**Description:** At `/school-ops/promotion` the Principal moves the whole school up a class in one step: each section goes to the next class (9-A to 10-A, a new section is made if needed) and the top class passes out and leaves the class lists. The screen shows the school year change (for example 2026-27 to 2027-28) and each section's outcome, with **Keep someone back** to tick who repeats the year, and a confirm dialog with the counts (students moving up, staying, passing out). Attendance, marks and fee records of the old year stay as they are. **Undo promotion** is offered for 30 days and puts everyone back, including students who had passed out. The student record lists the school years a student has been through. The server works out and enforces every move; the screen only previews and confirms.
**Pages:** /school-ops/promotion
**Components:**
- `school-ops/PromotionPanel.jsx`, `school-ops/StudentRecordForm.jsx`
**API Dependencies:**
- GET `/promotion/preview`, POST `/promotion/run`, POST `/promotion/:runId/undo`
**Added:** November 2026

---

### Parent Messages and Class Teachers (Attendance)
**Status:** ✅ Completed
**Description:** Two more Attendance tabs. **Parent messages** lists, for a chosen day, one message per absent or half-day child from the day register. The office taps **WhatsApp (हिंदी)** or **WhatsApp (English)**, WhatsApp opens with the text already written, the office presses send from its own phone and then taps **Mark sent**. The WhatsApp step is not an automatic or paid messaging service, and a child with no valid phone number on file says so. **Class teachers** (Principal and SuperAdmin) has one picker per section; "Not set" keeps the section open to every teacher, and the server can refuse changes from other teachers (shown as an error message). Since mid-December the app also sends the absence alert to linked parents by itself: each row shows **Reached in app**, the WhatsApp buttons for rows still to send, **Held: confirm** or **Corrected**, and a summary line counts them. When more than half a class is marked absent the alerts are held until the office sends or discards them. Reopening a submitted day on the Mark screen now loads the saved statuses, so fixing one child cannot flip the others back to Present.
**Pages:** /school-ops/attendance/alerts, /school-ops/attendance/class-teachers
**Components:**
- `school-ops/attendance/AlertsPanel.jsx`, `school-ops/attendance/ClassTeachersPanel.jsx`
**API Dependencies:**
- GET `/attendance/absentee-alerts`, POST `/attendance/absentee-alerts/:id/sent`
**Added:** November 2026

---

### Transfer Certificates and Student Records
**Status:** ✅ Completed
**Description:** At `/school-ops/tc` a teacher or principal picks a student and requests a transfer certificate (TC) with a reason of at least 5 characters. A teacher's request shows **Waiting for principal** and has no number. The principal sees a school list of pending requests with **Approve** and **Reject**, and of issued TCs with **Print** and **Cancel TC**. Reject and cancel ask for a reason. A student with a TC is off the class list, so the school list is where an issued TC is found to cancel. For Classes 9 to 12, approval blocked by open dues offers the audited dues override. Classes 1 to 8 are never held back for dues (Right to Education Act): the TC prints as valid and notes that the dues stay on the fee record. A cancelled TC prints stamped CANCELLED, and a pending request prints nothing. The principal's **Edit details** form changes the student's school record (teachers can see it): date of birth, parents' or guardian's names, category, nationality, first admission date and class, PEN (11 digits) and APAAR ID (12 digits), and a home address (up to 300 letters; also an import column). The dates and parents' names print on the TC and the report card (father's and mother's names, or the guardian's when neither is entered), and the report-cards tab has a **Student details** button for the Principal. The Import screen's **Download student list (CSV)** puts every current student in the columns UDISE+ asks for (admission no, PEN, APAAR, name, gender, date of birth, class, section, parents, category, address; students given a TC are left out), and the Day book's **Download fee ledger** gives the payments for a date range. There is no Aadhaar field: AskAide never stores it. Principal Today shows the pending and cancelled TC counts.
**Pages:** /school-ops/tc, /print/tc/:studentId
**Components:**
- `school-ops/TcPanel.jsx`, `school-ops/StudentRecordForm.jsx`
- `school-ops/print/TcPrint.jsx`
**API Dependencies:**
- POST `/tc/request`, GET `/tc`, GET `/tc/:studentId`
- POST `/tc/:tcId/approve`, `/tc/:tcId/reject`, `/tc/:tcId/cancel`
- GET and PATCH `/school/students/:studentId/record`
**Added:** October 2026

---

### Printable School Documents
**Status:** ✅ Completed
**Description:** Fee receipt, report card, transfer certificate, day book and parent and student login slips open in their own tab as A4 pages with no app chrome. Colours are black on white, for cheap printers. Print links come from School Ops and from the parent's School card (receipts and report cards).
**Pages:** /print/receipt/:receiptNo, /print/report-card/:planId/:studentId, /print/tc/:studentId, /print/day-book, /print/parent-slips, /print/student-slips
**Components:**
- `school-ops/print/PrintShell.jsx`, `ReceiptPrint.jsx`, `ReportCardPrint.jsx`, `TcPrint.jsx`, `DayBookPrint.jsx`, `ParentSlipsPrint.jsx`, `StudentSlipsPrint.jsx`, `printLinks.js`
**API Dependencies:** The same endpoints as the screens above (receipt lookup, report cards, TC, collections, parent logins)
**Added:** October 2026

---

### Parent Logins and Password Slips
**Status:** ✅ Completed
**Description:** A principal gives each family a login for the parent portal, with no email or SMS. Brothers and sisters on one family share one login (same phone in the import). The screen lists each section's families with a status: No login yet, Slip given (not used yet), or Using AskAide. **Make slips** creates the logins for a section and opens printable slips, eight to an A4 page, to cut out and send home. **New slip** gives a family a new password. A password exists only in the response that set it: the slip page keeps it for that tab's history entry, and nothing stores it readable.
**Pages:** /school-ops/logins (Parents tab, the default), /print/parent-slips
**Components:**
- `school-ops/logins/LoginsLayout.jsx`, `school-ops/ParentLoginsPanel.jsx`
- `school-ops/print/ParentSlipsPrint.jsx`
**API Dependencies:**
- GET `/parent-logins?schoolId&sectionId`
- POST `/parent-logins` (`{ schoolId, sectionId }`), POST `/parent-logins/renew` (`{ schoolId, studentId }`)
**Added:** October 2026

---

### Student Login Slips
**Status:** ✅ Completed
**Description:** The **Students** tab of **Logins** (`/school-ops/logins/students`) gives students their own printed slip, with no email or SMS. Pick a section: it lists each student with a status (No slip yet, Slip given and not used yet, or using). **Print N slips** makes logins for students who have none or have not used their slip yet, and opens printable slips. **New slip** gives one student a new password, even if they use it. Only students added by the school import, in Class 6 and above, get a slip, because practice starts at Class 6; a lower class shows a note instead. A password exists only in the response that set it.
**Pages:** /school-ops/logins/students, /print/student-slips
**Components:**
- `school-ops/StudentLoginsPanel.jsx`
- `school-ops/print/StudentSlipsPrint.jsx`
**API Dependencies:**
- GET `/student-logins?schoolId&sectionId`
- POST `/student-logins` (`{ schoolId, sectionId }`), POST `/student-logins/renew` (`{ schoolId, studentId }`)
**Added:** October 2026

---

### Pay School Fees by UPI (Parent)
**Status:** ✅ Completed
**Description:** When the school has saved its own UPI ID (Fees → Settings, with an optional payee name), the parent's School card shows what is due now with a **Pay by UPI** button, a QR code and a **Copy UPI ID** button. There is no payment gateway. After paying in their UPI app the parent types the 12-digit UTR and sends it as "I've paid". The claim shows as waiting; the school office checks its bank and confirms it in **Day book → Pending UPI**, and only then does it count as paid. A rejected claim shows the office's reason to the parent. Without a UPI ID the card says to pay at the school office.
**Pages:** /parent, /school-ops/collections, /school-ops/fees/settings
**Components:**
- `dashboard/UpiPayBlock.jsx`, `dashboard/ChildSchoolCard.jsx`
- `school-ops/fees/SettingsPanel.jsx`, `school-ops/fees/PendingUpiPanel.jsx`
**API Dependencies:**
- POST `/parent-dashboard/child/:childId/fees/upi-claim` (`{ utr }`)
- GET `/fees/payments/pending`, POST `/fees/payments/:id/reconcile`
- GET and PUT `/fees/settings`
**Added:** October 2026

---

### School Notices
**Status:** ✅ Completed
**Description:** Staff post notices to parents at `/school-ops/notices`, for the whole school, one class or one section, and can edit or delete them. Parents see them on the School card on `/parent`, with a **New** badge until their next visit. A staff member can share a notice to a class parents' WhatsApp group; the text carries the notice itself, so it reads without opening AskAide.
**Pages:** /school-ops/notices, /parent
**Components:**
- `school-ops/NoticesPanel.jsx`
- `dashboard/ChildSchoolCard.jsx` (parent view)
**API Dependencies:**
- GET `/notices?schoolId&page`, POST `/notices`, PATCH `/notices/:id`, DELETE `/notices/:id`
- POST `/parent-dashboard/notices/read`
**Added:** October 2026

---

## Board Exam Resources

### Sample Papers, Syllabus and Date Sheet
**Status:** ✅ Completed
**Description:** Public, prerendered pages for Class 10 and 12 students. **Sample papers** (`/cbse-sample-papers/`): CBSE's own 2026-27 sample question paper and marking scheme for the subjects that have past-paper pages. **Syllabus** (`/cbse-syllabus/`): unit-wise marks, chapters and paper pattern from CBSE's curriculum, including what is not in the board exam. **Date sheet** (`/cbse-date-sheet/`): every paper of CBSE's 2027 date sheet, with search by name or subject code and **My date sheet**, where a student picks subjects and sees the days left and the gap before each paper (kept in the browser only). Past-paper, sample-paper, syllabus and date-sheet pages link to each other. Class 10 Maths Standard and Science past-paper pages also list chapters by average marks in the 2023 to 2026 papers, with a link that opens the Free Paper Generator with the class and subject chosen.
**Pages:** /cbse-sample-papers/, /cbse-syllabus/, /cbse-date-sheet/
**Components:**
- `pages/SamplePaperPage.jsx`, `pages/SyllabusPage.jsx`, `pages/DateSheetPage.jsx`
**Added:** December 2026

---

### Board Sprint
**Status:** ✅ Completed
**Description:** CBSE board papers with step-by-step model answers that the student marks for themselves. Each question shows the steps and the marks each one earns; the student ticks the steps they wrote, and the ticks stay on that device. Figures link to every page of the paper they are printed on, and "answer any N" questions count only the best N. Packs cover Class 10 (Maths Standard with Science, Maths Basic, Social Science, English) and twelve Class 12 subjects. The 2023 paper of each subject is free; later years are paid (see [askaide.in/pricing](https://askaide.in/pricing/) and the site's Terms). The model answers are AskAide's, following CBSE's marking scheme; AskAide is not affiliated with CBSE.
- **Finding it:** free-paper cards on the past-paper pages, a card on the session result screen (after a Class 10 or 12 session of at least 5 answers and a score of 50% or more, not more than once in 3 days), a row on the board countdown card, and a sidebar and Menu entry for owners
- **Free paper:** opens with one example question and its answer shown
- **Buying:** a signed-in student enters a mobile number; a guest enters email and mobile, gets an account without a separate signup page, and pays in the Razorpay checkout. The server verifies the payment before anything unlocks. `VITE_BOARD_SPRINT_ON_SALE` switches the buy card on
- **Ask a parent to pay:** the student shares a link on WhatsApp; the parent pays on `/board-sprint/pay/:code` without signing in
**Pages:** /board-sprint, /board-sprint/:paperId, /board-sprint/paid, /board-sprint/pay/:code
**Components:**
- `pages/BoardSprintPage.jsx`, `board-sprint/*`, `data/boardSprint.static.js`
**API Dependencies:**
- `/board-sprint/*`: papers, access, orders and payment verification, quick account, pay links, interest and requests
**Added:** December 2026

---

### Public Information Pages and Ads
**Status:** ✅ Completed
**Description:** `/contact`, `/editorial-policy` (how content is made, reviewed and where AI is used), `/updates` (dated changes) and `/delete-account` (how to delete an account, in the app or by email, and what is erased) are public and footer-linked. Past-paper subject pages can show Google AdSense units to guests only, with non-personalised ads in fixed sizes; a slot with no configured ad unit, or an unfilled or blocked ad, takes no space.
**Pages:** /contact, /editorial-policy, /updates, /delete-account
**Components:**
- `pages/info/*`, `ads/AdSlot.jsx`
**Added:** December 2026

---

## User Experience

### Landing Page
**Status:** ✅ Completed
**Description:** Landing page with a tappable Class 10 sample question as the hero (static, so it prerenders), a feature showcase that claims only what ships, one habit-loop section and CTAs. The live student and answer counters are reserved from first paint (invisible until real numbers arrive, in fixed-width tabular digits), so they no longer push the hero around on load. Bands run edge to edge, class and subject links are one row of chips per class (the full link text stays for crawlers), and the phone page is about a quarter shorter than before. "Start practising free" is the single start label on public buttons, and the mobile "Start free" bar waits until the hero has scrolled past. The Schools and Parents cards list the real school features, with a "Running a school?" strip to For Schools.
**Pages:** /
**Components:** 
- `LandingPage.jsx`
**Added:** December 2025

---

### About, Pricing and How It Works Pages
**Status:** ✅ Completed
**Description:** Plain company pages for visitors, search engines and AI answer engines. About covers what AskAide is and what it covers (CBSE / NCERT). How It Works explains how questions are generated from the NCERT chapter and checked, including the honest limits. The Pricing page is linked from the navbar, the mobile menu and the landing page. All three are prerendered and in the sitemap.
**Pages:** /about, /pricing, /how-it-works
**Components:**
- `pages/info/AboutPage.jsx`
- `pages/info/PricingPage.jsx`
- `pages/info/HowItWorksPage.jsx`
- `pages/info/InfoLayout.jsx`
**Added:** October 2026

---

### Trust Page
**Status:** ✅ Completed
**Description:** A public page at `/trust` for schools. It lists the safeguards that are true today (such as school-scoped records, role-based access, teacher-published quizzes and papers, reviewed paper questions, encryption and hashed passwords), states the honest limits, and answers common questions, with the line "AI drafts. Your teachers decide." It is linked from the landing page, For Schools and the info-page footers.
**Pages:** /trust
**Components:**
- `pages/info/TrustPage.jsx`
**Added:** October 2026

---

### Demo School
**Status:** ✅ Completed
**Description:** **See a live demo school** on For Schools opens a public demo school with real-looking data. It signs the visitor in without a password as the demo Principal, Class Teacher, Parent or Student, through a rate-limited endpoint. Each opens its home: Principal `/principal`, Class Teacher `/school-ops/attendance`, Parent `/parent`, Student `/dashboard`. A banner on every app page says the school resets every night, with a **Leave demo** button. The first-run wizard is skipped. The school is rebuilt every night at 2 am IST and its activity is never counted in metrics. SuperAdmin can rebuild it on demand from the Import screen.
**Pages:** /for-schools, all app pages while signed in to the demo
**Components:**
- `pages/ForSchools.jsx` (demo buttons)
- `common/DemoBanner.jsx`
- `school-ops/DemoSchoolCard.jsx` (SuperAdmin)
**API Dependencies:**
- POST `/demo/login` (`{ role }`: principal, teacher, parent or student)
- GET `/demo/status`, POST `/demo/rebuild` (SuperAdmin)
**Added:** October 2026

---

### For Schools Page
**Status:** ✅ Completed
**Description:** The public page for schools leads with running the school: "Your whole school, on one phone", with two clear asks (the live demo school and booking a demo). It then shows what the app replaces (registers crossed out), "A day at your school" in eight moments that each jump to their module, and a five-jobs explorer (fees, attendance, timetable and cover, results/TC/year-end, parent app). Each job has the pain it removes, the real features, a small mock-up and a **Try it** button that opens the demo school as the right role on that exact screen. FAQs cover WhatsApp to parents, UPI fees and language. The copy claims only what ships: WhatsApp is one tap from the school's own phone (not automatic), UPI fees go to the school's own UPI ID with the office confirming the payment reference (no payment gateway), and the screens are in English. The page also carries the click-to-play launch video; its player hides the browser's Download, playback speed and picture-in-picture buttons and blocks the right-click menu (the file itself stays at a public address, so this removes only the easy buttons).
**Pages:** /for-schools
**Components:**
- `pages/ForSchools.jsx`, `common/LaunchVideo.jsx`
**API Dependencies:**
- POST `/demo/login` (optional target path)
**Added:** October 2026; school-management rewrite December 2026

---

### CBSE Previous-Year Papers
**Status:** ✅ Completed
**Description:** A public section for students who search for board papers: `/cbse-previous-year-question-papers/` with a page for Class 10, a page for Class 12 and one page per subject (20 subjects). Each subject page lists the official CBSE paper for 2022 to 2026 as a PDF (the first set CBSE publishes, with a link to CBSE's zip of every set), CBSE's marking scheme for the same set beside it (no button when no matching scheme exists, so a wrong set can never mark a right answer wrong), a "Finished a paper?" practice line and **Send these papers to your class group**. The 2022 papers are the Term 2 exam, which covered about half the syllabus. Pages are prerendered and in the sitemap. The hosted PDFs carry a short AskAide strip on page 1 and a last page linking to the quick check; both say they are added by AskAide, not CBSE.
**Pages:** /cbse-previous-year-question-papers/ (and `class-10`, `class-12`, `class-10/<subject>`)
**Components:**
- `pages/PyqPage.jsx`, `pages/PyqShareButton.jsx`, `pages/PyqReturnCard.jsx`
**Added:** November 27, 2026 (marking schemes December 2, 2026)

---

### Quick Check (No Login)
**Status:** ✅ Completed
**Description:** `/try?check=1` asks ten questions from five chapters of one subject, with no account. A guest who comes back from a previous-year paper of that subject (20 seconds to 2 hours later) is offered it by a closable "Done with the paper?" card, once per visit and not for 7 days after it is closed; signed-in users never see it. The result scores each chapter and names the weakest, offers Google sign-in, and saves the weakest chapter so the new account's first session opens on it. The plain `/try` no longer promises to "save progress" because sign-up never did. If fewer than five questions can be found it falls back to the normal three-question try.
**Pages:** /try
**Components:**
- `pages/TryNow.jsx`, `pages/PyqReturnCard.jsx`, `utils/quickCheck.js`, `utils/pyqReturnCard.js`
**API Dependencies:**
- The public three-question endpoint, called for several chapters
**Added:** December 3, 2026

---

### Free Question Paper Generator (Lead Magnet)
**Status:** ✅ Completed
**Description:** Publicly accessible endpoint for generating free question papers to capturing lead information (email/WhatsApp). It is named **Free Paper Generator** in the footer, menu and links. The chapter list shows "Loading chapters" with a retry, every missing field is shown at once with a red border, and the teacher's Paper Title prints under the exam name on the sheet, PDF and Word file.
**Pages:** /free-paper-generator
**Components:** 
- `PublicPaperGenerator.jsx`
**API Dependencies:** 
- POST `/question-paper/public/generate`
**Added:** April 2026

---

### Settings
**Status:** ✅ Completed
**Description:** User preferences and app settings. The Appearance grid offers three themes: Light, Dark and **Notebook** (blue pen on white paper, with faint ruled lines and a red margin line behind the page and handwritten headings). Printed papers, certificates and school documents keep the same fonts and colours in every theme. The one-tap theme toggle in the navbar and sidebar goes Light, Dark, Notebook.
**Pages:** /settings
**Components:** 
- `Settings.jsx`
**Added:** Initial release

---

### Feedback Form
**Status:** ✅ Completed
**Description:** Users can report a problem or send an idea. The form has four type chips (Wrong answer / question, App not working, Hard to understand, Idea) and a message box; the page, question, app version and device are filled in automatically as a short summary, signed-in users are not asked for a name, and Teachers and Principals can leave an optional WhatsApp number for a reply. An empty message shows "Write a few words so we can fix it." and the form ends on a thank-you card that stays. It opens as a dialog from **Help & feedback** in the phone Menu, from **Report** next to a practice question, and from **Report this problem** on the 404 page, the crash screen, the practice error state, the dashboard load error and a failed AI reply (chat or AI Generator), with the page address and the error message attached (never a stack trace). The SuperAdmin reads them in the Feedback Inbox.
**Pages:** /feedback, and the dialog on app pages
**Components:** 
- `FeedbackForm.jsx`
- `feedback/FeedbackModal.jsx`, `feedback/ReportProblemButton.jsx`
**API Dependencies:** 
- POST `/feedback`
**Added:** Initial release

---

### Product Analytics (Clarity)
**Status:** ✅ Completed (when `VITE_CLARITY_PROJECT_ID` is set)
**Description:** Microsoft Clarity records sessions. Each session is tied to the signed-in account id only (never a name or email) and tagged with role, whether it is a demo, school, theme, app version and, for guests, where they came from. Funnel steps that a page address cannot show are sent as named events: signup started and onboarding finished or skipped, the first, fifth and tenth answer, how a practice session ended, class link and quiz actions for teachers, free paper generator steps, the previous-year paper actions, the quick check and the survey. Every failure (an API error, an error toast, a crash, a failed generation, a forced logout, going offline) is sent once per page view as a `fail_<area>_<kind>` event and upgrades that recording. Chat messages, conversation titles, the class leaderboard and the profile are masked in recordings.
**Pages:** All pages
**Components:**
- `utils/clarity.js`
**Added:** December 2026

---

### Error Boundary
**Status:** ✅ Completed
**Description:** Catch-all error boundary with two recovery options: "Try again" (retries in-place) and "Go to dashboard" (navigates to `/dashboard`), plus **Report this problem**, which opens the feedback form with the page address and the error message attached.
**Pages:** All pages
**Components:**
- `ErrorBoundary.jsx`
**Added:** Initial release

---

### 404 Page
**Status:** ✅ Completed
**Description:** Catch-all route for undefined paths. Shows a compass icon with contextual links — dashboard if logged in, home if not. Uses `<SEOHead noindex={true} />`.
**Pages:** `*` (catch-all)
**Components:**
- `NotFound.jsx`
**Added:** June 2026

---

### Offline Detection
**Status:** ✅ Completed
**Description:** App detects and displays network status. During practice, going offline pauses the session timer and coming back resumes it. Tab and app switches no longer open a "leave session?" dialog (answers are saved as they are given), and there is no native "leave site?" prompt on close.
**Pages:** All pages (App.jsx)
**Components:** 
- `App.jsx` (online/offline event listeners)
- `useSessionEvents.js` (online/offline handling and in-app navigation guard during a session)
**Added:** Initial release

---

### Legal Pages
**Status:** ✅ Completed
**Description:** Privacy policy and terms of service
**Pages:** /privacy-policy, /terms-of-service
**Components:** 
- `LegalPolicy.jsx`
- `TermsOfService.jsx`
**Added:** Initial release

---

*Document maintained by AskAideAI Development Team*

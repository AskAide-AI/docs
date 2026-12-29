---
title: "Pages and Routes"
description: "Every route in the SPA: public, protected, and role-protected paths, route guards, and how lazy loading maps pages to URLs."
sidebar_position: 120
---

# Pages and Routes

> Complete reference of all pages and routing in the AskAideAI frontend.
> Last Updated: December 29, 2026

---

## Route Overview

| Path | Component | Auth | Roles | Description |
|------|-----------|------|-------|-------------|
| `/` | LandingPage | Public | All | Marketing landing page |
| `/free-paper-generator` | PublicPaperGenerator | Public | All | Free paper generation (Lead magnet) |
| `/login` | Login | Public | All | User login |
| `/signup` | Signup | Public | All | User registration. `?role=teacher` creates a Teacher account. |
| `/verify-email/:token` | ConfirmEmail | Public | All | Confirm the email address from the signup email (`noindex`) |
| `/forgot-password` | ForgotPassword | Public | All | Request password reset |
| `/update-password/:id` | UpdatePassword | Public | All | Reset password with token |
| `/try` | TryNow | Public | All | Try before signup; `?check=1` is the no-login chapter check |
| `/about` | AboutPage | Public | All | What AskAide is and what it covers |
| `/pricing` | PricingPage | Public | All | Pricing page |
| `/how-it-works` | HowItWorksPage | Public | All | How questions are made and checked |
| `/blog` | BlogPage | Public | All | Blog listing |
| `/blog/:slug` | BlogPost | Public | All | Individual blog post |
| `/student/:userId` | StudentPublicProfile | Public | All | Shareable student profile |
| `/cbse-previous-year-question-papers`, `/…/:classSlug`, `/…/:classSlug/:subjectSlug` | PyqPage | Public | All | CBSE previous-year papers: index, class (10, 12) and subject pages |
| `/cbse-sample-papers`, `/…/:classSlug`, `/…/:classSlug/:subjectSlug` | SamplePaperPage | Public | All | CBSE 2026-27 sample papers and marking schemes |
| `/cbse-syllabus`, `/…/:classSlug`, `/…/:classSlug/:subjectSlug` | SyllabusPage | Public | All | CBSE syllabus with unit-wise marks, Class 10 and 12 |
| `/cbse-date-sheet`, `/…/:classSlug` | DateSheetPage | Public | All | CBSE 2027 date sheet with "My date sheet" |
| `/board-sprint`, `/board-sprint/:paperId` | BoardSprintPage | Public | All | Board papers with step-marked answers; `/board-sprint/paid` is the payment result. Paid paper pages are `noindex` |
| `/board-sprint/pay/:code` | ParentPayPage | Public | All | A parent pays from a link the student shared (`noindex`) |
| `/contact`, `/editorial-policy`, `/updates`, `/delete-account` | Info pages | Public | All | Contact, editorial and AI review policy, dated updates, account deletion |
| `/class/:classId` | SeoClassHubPage | Public | All | SEO class hub (subjects of one class) |
| `/class/:classId/subject/:subjectId` | SeoSubjectPage | Public | All | SEO subject landing page |
| `/class/:classId/subject/:subjectId/chapter/:chapterId` | SeoChapterPage | Public | All | SEO chapter landing page |
| `/c/:code` | ChallengePlay | Public | All | Play a friend's challenge without logging in |
| `/c/:code/results` | ChallengeResults | Protected | All | Challenge answers and full scoreboard |
| `/join/:code` | JoinClass | Public | All | Join a teacher's class from a class link |
| `/for-schools` | ForSchools | Public | All | Marketing page for schools: the school-management side (fees, attendance, timetable, results, TC, parent app) and the live demo school (sign in as demo principal, teacher, parent or student) |
| `/referral` | ReferralPage | Protected | All | Refer & Earn: invite link, gifts, friends, challenges |
| `/study` | Home | Protected | All | Study session interface |
| `/dashboard` | Dashboard | Protected | All | Student dashboard |
| `/profile` | Profile | Protected | All | Profile: edit name, change email with a code |
| `/settings` | Settings | Protected | All | App settings |
| `/progress` | Progress | Protected | All | Learning progress view |
| `/suggestions` | SuggestionBoard | Protected | All | Feature suggestion board |
| `/whats-new` | WhatsNew | Protected | All | Product updates |
| `/quizzes` | StudentQuizList | Protected | All | Student quiz listing |
| `/quiz/:quizId/attempt/:attemptId` | QuizAttempt | Protected | All | Take quiz |
| `/quiz/result/:attemptId` | QuizResult | Protected | All | Quiz result view |
| `/quiz/history` | QuizHistory | Protected | All | Past quiz attempts |
| `/question-paper` | QuestionPaperGenerator | Protected | SuperAdmin, Teacher | Teacher paper generation |
| `/question-paper/preview/:paperId` | QuestionPaperPreview | Protected | SuperAdmin, Teacher | View paper and PDF download |
| `/question-paper/history` | QuestionPaperHistory | Protected | SuperAdmin, Teacher | Generation history |
| `/parent/*` | ParentDashboard | Protected | SuperAdmin, Parent | Parent oversight, School card (attendance, fees, notices, homework) |
| `/teacher/*` | TeacherDashboard | Protected | SuperAdmin, Teacher | Teacher analytics, class links, AI generator, quizzes, homework status |
| `/principal/*` | PrincipalDashboard | Protected | SuperAdmin, Principal | Today at my school (index), then school-scoped analytics |
| `/school-ops/fees`, `/school-ops/collections`, `/school-ops/attendance`, `/school-ops/timetable`, `/school-ops/gradebook`, `/school-ops/tc`, `/school-ops/notices` | School Ops screens | Protected | SuperAdmin, Principal, Teacher | One job per tabbed screen; tabs depend on role |
| `/school-ops/promotion` | PromotionPanel | Protected | SuperAdmin, Principal | Year-end promotion: move the whole school up a class, with undo |
| `/school-ops/logins` | LoginsLayout | Protected | SuperAdmin, Principal | Printed login slips: parent logins (index) and student logins (`students`) |
| `/school-ops/parents` | (redirect) | — | — | Redirects to `/school-ops/logins` (kept for old links) |
| `/school-ops/import` | ImportPanel | Protected | SuperAdmin, Principal | Bulk student import (Excel .xlsx or CSV), student list download for UDISE+; demo school rebuild (SuperAdmin only) |
| `/print/receipt/:receiptNo`, `/print/report-card/:planId/:studentId`, `/print/tc/:studentId`, `/print/day-book` | Print pages (A4, no app chrome) | Protected | SuperAdmin, Principal, Teacher (receipt and report card also Parent) | Printable school documents |
| `/print/parent-slips`, `/print/student-slips` | ParentSlipsPrint, StudentSlipsPrint | Protected | SuperAdmin, Principal | Printable parent and student login slips |
| `/admin` | AdminDashboard | Protected | SuperAdmin | Admin panel |
| `/feedback` | FeedbackForm | Public | All | User feedback form |
| `/privacy-policy` | LegalPolicy | Public | All | Privacy policy |
| `/terms-of-service` | TermsOfService | Public | All | Terms of service |
| `/trust` | TrustPage | Public | All | Trust page: data safety and school assurances |
| `/ui-kit` | UiKit | DEV: public / prod: SuperAdmin | Component gallery — open on the dev server, SuperAdmin-only in production |
| `*` | NotFound | Public | All | 404 catch-all — compass icon + contextual links |

Public marketing URLs end in a trailing slash (`/about/`, `/blog/<slug>/`, `/class/.../`). A small script in `index.html` sends the slash-less form to the slash form before the app loads, so it doesn't index as a copy of the home page. App routes (`/study`, `/dashboard`, …) are left alone.

### Tab titles

Signed-in pages set their own browser tab title, `<Page> | AskAide` (for example `Study | AskAide`, `Refer & Earn | AskAide`), and are marked `noindex`. `App.jsx` picks the title from the first matching path prefix in `APP_TITLES`. Before this, the tab kept the last public page's title (such as "Create Account" during practice).

---

## Public Routes

### / (Landing Page)
**Component:** `src/components/pages/LandingPage.jsx`
**Description:** Marketing landing page with product overview, features, and CTAs
**Authentication:** Public
**API Calls:** GET `/stats/public` (live counters)
**Features:**
- Hero with a tappable sample question
- Feature showcase and launch video
- Live student and answer counts
- FAQ
- Call-to-action buttons

---

### /free-paper-generator
**Component:** `src/components/pages/PublicPaperGenerator.jsx`
**Description:** Free paper generation to capture leads
**Authentication:** Public
**API Calls:**
- POST `/question-paper/public/generate`
- POST `/question-paper/public/availability`, POST `/question-paper/public/swap`
**Features:**
- Form to generate custom paper
- Capture lead information (name, school, WhatsApp/Email)
- Swap, edit or add questions, then download as PDF or Word, with a separate answer key

---

### /login
**Component:** `src/components/auth/Login.jsx`
**Description:** User login with email or username and password
**Authentication:** Public (redirects to /dashboard if already logged in)
**API Calls:** 
- POST `/authenticate/login`
- POST `/authenticate/google` (when Google sign-in is configured)
**Features:**
- Email-or-username and password form
- Google sign-in button (`FitGoogleLogin`, sized to its container so it never spills off a small phone; it mounts Google's script provider itself, so only the screens that show a Google button download it)
- **Keep me signed in** checkbox: checked (default), the sign-in lasts as before; unchecked, it ends when the browser is closed
- "Forgot password" link
- Link to signup, plus "Teacher? Create a free teacher account" (`/signup?role=teacher`)
- Pixel Buddy mascot (`src/buddy/`) explains a failed sign-in and offers the next step (Reset password, Create an account). It runs on this screen only (`BUDDY_ROUTES`); `VITE_BUDDY_ENABLED=false` turns it off
- After sign-in, a pending class join (`/join/:code`) or a guest's challenge play (`/c/:code/results`) wins over the usual role landing

---

### /signup
**Component:** `src/components/auth/Signup.jsx`
**Description:** New user registration. `?role=teacher` switches the page to a teacher account (heading, newsletter copy, no referral code field) and creates a `Teacher` user.
**Authentication:** Public
**API Calls:** 
- POST `/authenticate/signup`
- POST `/authenticate/google` (sends `accountType: 'Teacher'` on the teacher page)
**Features:**
- Name, email, password form, and an optional referral code (students only)
- Password checklist: 8+ characters with at least one letter and one number
- Google sign-in button (`FitGoogleLogin`)
- Reads `?ref=` and the remembered invite code and UTM tags (`utils/acquisition.js`) and sends them with both email and Google signup
- Shows the live student count (no hardcoded number)
- Link to switch between the student and teacher sign-up
- Teachers land on `/teacher`, students on `/study`

---


### /verify-email/:token
**Component:** `src/components/auth/ConfirmEmail.jsx` (and the `EmailVerifyBanner.jsx` bar)
**Description:** The page the link in the signup email opens. Works signed in or not; the account was usable before this anyway.
**Authentication:** Public, `noindex`
**URL Parameters:**
- `token`: the single-use token from the email link
**API Calls:**
- POST `/authenticate/verify-email-link` (once, even in React StrictMode)
- POST `/authenticate/resend-verification` (the banner's **Resend email**)
**Features:**
- Shows "Confirming your email…", then "Email confirmed" with a button to the dashboard (signed in) or login, or "This link didn't work" with the server's reason
- **Banner:** while the stored profile has `emailVerified === false`, app pages show a slim bar "Please confirm your email — we sent a link to …" with **Resend email** and a close button that hides it for the tab session. Nothing is blocked. Older and imported accounts have no value and never see it

---

### /forgot-password
**Component:** `src/components/auth/ForgotPassword.jsx`
**Description:** Request password reset email
**Authentication:** Public
**API Calls:**
- POST `/authenticate/reset-password-token`
**Features:**
- Email input
- Success message with email instructions

---

### /update-password/:id
**Component:** `src/components/auth/UpdatePassword.jsx`
**Description:** Set new password using reset token
**Authentication:** Public
**URL Parameters:**
- `id`: Reset token from email link
**API Calls:**
- POST `/authenticate/reset-password`
**Features:**
- New password input
- Confirm password input, with a match check
- Show/hide password

---

### /feedback
**Component:** `src/components/pages/FeedbackForm.jsx`
**Description:** User feedback submission form
**Authentication:** Public
**API Calls:**
- POST `/feedback`
**Features:**
- Four type chips: Wrong answer / question, App not working, Hard to understand, Idea
- Page, question, app version and device are added automatically (a short summary, never a raw user agent or a stack trace); signed-in users are not asked for a name; Teachers and Principals can leave an optional WhatsApp number
- An empty message shows "Write a few words so we can fix it." next to the box; the thank-you card stays on screen
- The same form opens as a dialog from **Help & feedback** in the phone Menu, from **Report** on practice screens and from **Report this problem** on the 404 page and crash screen

---

### /privacy-policy
**Component:** `src/components/pages/LegalPolicy.jsx`
**Description:** Privacy policy document
**Authentication:** Public
**Features:** Static content

---

### /terms-of-service
**Component:** `src/components/pages/TermsOfService.jsx`
**Description:** Terms of service document
**Authentication:** Public
**Features:** Static content

---

## Protected Routes

### /study
**Component:** `src/components/study/Home.jsx`
**Description:** Main study interface with question practice
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- GET `/study/configuration` (classes with subjects and chapters)
- GET `/questions/batch/chapter/:chapterId/type/:type/difficulty/:difficulty/session/:sessionId`
- POST `/sessions`
- PATCH `/sessions/:id/end`
- POST `/user-answers/batch` (one answer per call, sent the moment it is given)
- POST `/challenges` (Challenge a friend, from the result card)
- GET `/session-feedback/nps/check/:userId` (the recommendation survey)
**Features:**
- Study configuration panel
- Question display
- Answer submission
- Session management
- Results dialog: opens before any badge, lists weak topics (under 50% correct in the session) with **Practise these**, Esc closes it like **Back to Dashboard** and a tap outside does nothing
- A pause after every 10th answer ("10 done. Continue or finish?")
- A wrong answer shows its full explanation and waits for **Next**; right answers move on after 1.5 s
- While new questions are written, the screen says what stage the server is at (getting ready, writing, saving)
- A 0 to 10 "would you recommend" survey, asked when the student leaves the results
- Fill-in-the-blank answers are marked ignoring case, spaces and subscript digits (`CO₂` = `CO2`)
- Opens on the chapter a visitor tried on `/try`, once, after they sign up (see below)
- No "leave session?" prompt on tab or app switches; in-app navigation still asks to confirm

**First session after `/try`:** `/try` saves the chosen class, subject and chapter for 24 hours (`utils/tryChoice.js`). After signup, the onboarding wizard uses that chapter when the subject matches; otherwise the study picker opens pre-filled with it. The choice is used once, then cleared. The practice tour now starts after the first answer, so it doesn't cover the first question.

**Leaving a session:** answers are saved as they are given, so leaving loses nothing. If the student leaves without pressing End Session, the session is still ended: on in-app navigation by a normal request, and when the tab closes by a `keepalive` request on `pagehide`.

---

### /dashboard
**Component:** `src/components/dashboard/Dashboard.jsx`
**Description:** Student dashboard with overview and quick actions
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- GET `/progress/user/:userId` - Dashboard stats
- GET `/sessions/user/:userId` - Session list
- GET `/study/configuration` - Classes/subjects (board countdown card)
- GET `/sessions/last-incomplete/:userId` - Resume last session
- GET `/streaks/:userId` - Streak data
- GET `/daily-challenge/:userId` - Daily challenge
- GET `/badges/:userId` - Badge data
- GET `/goals` - Daily goal
- GET `/leaderboard` - Weekly leaderboard
- GET `/topic-progress/mastery-summary` - Mastery overview
**Features:**
- Welcome message
- Notification bell beside the greeting on phones (app pages have no top bar there)
- Quick stats (streak, badges)
- Continue session banner (the whole banner resumes, not only its button)
- Daily goal card (the "N left" count links to practice)
- Daily challenge card: **Start Challenge** plays today's questions in a popup and completes the challenge
- Board exam countdown card for Class 10 and 12 students (days to the board paper, with today's chapter questions one tap away)
- Today's and Weekly Activity read the real session stats; the lifetime numbers are labelled **All time**
- Labelled **Help** button: send feedback or report a problem, or take the tour again (the tour runs once per user)
- Weekly leaderboard (top 10, resets every Monday)
- Quick action buttons
- Progress summary

---

### /profile
**Component:** `src/components/pages/Profile.jsx`
**Description:** User profile view and edit
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- GET `/profile/details`
- PUT `/profile/name` (`NameEditor`)
- POST `/profile/email/request-change`, POST `/profile/email/confirm-change` (`EmailChanger`)
**Features:**
- Name with an inline **Edit** (2–100 characters)
- Email with a **Change** flow: enter the new address, get a 6-digit code there, enter it to switch. The email only changes once the code is confirmed. Server errors (tries left, expired code, address taken) are shown as sent, with a 60-second resend countdown.
- Streak, study stats, badges and referral card

---

### /settings
**Component:** `src/components/pages/Settings.jsx`
**Description:** Application settings and preferences
**Authentication:** Protected (ProtectedRoute)
**Features:**
- Account summary with a link to the profile
- Theme: Light, Dark or Notebook
- Sound effects on/off
- Sign out

---

### /progress
**Component:** `src/components/pages/Progress.jsx`
**Description:** Learning progress tracking
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- GET `/topic-progress/progress/subject/:subjectId`
- GET `/topic-progress/ai-insights/chapter/:chapterId`
- GET `/topic-progress/ai-insights/subject/:subjectId`
**Features:**
- Subject progress cards
- Chapter breakdown
- Topic-level progress
- AI insights panel

---

## Role-Protected Routes

### /parent/*
**Component:** `src/components/dashboard/ParentDashboard.jsx`
**Description:** Parent oversight dashboard
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Parent
**API Calls:**
- `GET /parent-dashboard/children` - Linked children overview
- `GET /parent-dashboard/child/:studentId/overview` - Child progress
- `GET /parent-dashboard/child/:studentId/subject/:subjectId/progress` - Subject progress
- `GET /parent-dashboard/child/:studentId/subject/:subjectId/weak-topics` - Weak topics
- `GET /parent-dashboard/child/:studentId/school` - School card (attendance, fees, receipts, report cards, notices, homework)
- `POST /parent-dashboard/notices/read` - Marks notices as seen
**Features:**
- Child's grades overview
- Activity summary
- Progress alerts
- Weak topic identification
- School card for a child on a school class list: today's attendance, the month's register (prev/next month), fees due/overdue/next with receipts, report cards (print), notices from school ("New" until the next visit), and "Homework this week". Renders nothing for a child who is not on a school roster

---

### /teacher/*
**Component:** `src/components/dashboard/TeacherDashboard.jsx` (nested routes)
**Description:** Teacher analytics dashboard, class links, AI generator and quizzes
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Teacher
**Nested routes:**

| Path | Component |
|------|-----------|
| `/teacher` | `TeacherSubjectSelector` (home; empty state starts the class-link flow) |
| `/teacher/subject/:subjectId` (+ `/students`, `/student/:studentId`, `/chapter/:chapterId`, `/weak-topics`, `/activity`) | Subject analytics screens |
| `/teacher/classes` | `TeacherClassLinks` |
| `/teacher/classes/:id/report` | `TeacherClassReport` (printable) |
| `/teacher/certificate` | `TeacherCertificate` (printable) |
| `/teacher/ai-generator` | `TeacherAIGenerator` |
| `/teacher/quizzes`, `/teacher/quiz/new`, `/teacher/quiz/:quizId` (+ `/edit`, `/questions`, `/analytics`) | Quiz authoring. `/analytics` includes the "Who has done it" homework panel (`QuizStudentsPanel`) |

**API Calls:**
- `GET /teacher-dashboard/:teacherId/my-assignments` - Assigned subjects/classes
- `GET /teacher-dashboard/:teacherId/subject/:subjectId/dashboard` - Subject overview
- `GET /teacher-dashboard/:teacherId/subject/:subjectId/students` - Student list with progress
- `GET /teacher-dashboard/:teacherId/subject/:subjectId/chapter/:chapterId/analytics` - Chapter analytics
- `GET /teacher-dashboard/:teacherId/subject/:subjectId/weak-topics` - Weak topics report
- `GET /teacher-dashboard/:teacherId/subject/:subjectId/activity` - Activity feed
- `POST /teacher-classes`, `GET /teacher-classes/mine`, `PATCH /teacher-classes/:id` - Class links
- `GET /teacher-classes/:id/report`, `GET /teacher-classes/certificate` - Report and certificate
**Features:**
- Class overview
- Student performance list
- Topic difficulty analysis
- Weak topic identification
- Activity feed
- "Invite students" button and, for a teacher with no students yet, a "Create your class link" welcome card

#### /teacher/classes (class links)
- Create a class link for a class and subject, with an optional section name and expected number of students
- Share it to WhatsApp, copy it, or download a QR code for the projector (`qrcode.react`)
- Per link: "N of M joined · N practised · N active this week", with a progress bar when the class size is set
- Turn a link off or on
- The class progress report unlocks once enough students practise; the "Champion Teacher" certificate shows progress across all links and opens at `/teacher/certificate` when earned

---

### /principal/*
**Component:** `src/components/dashboard/PrincipalDashboard.jsx` (nested, lazy-loaded screens)
**Description:** School-scoped analytics for principals
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Principal
**Nested routes:** index (Today: "Today at my school", attendance, fees, staff and TCs for the day), `overview`, `classes`, `subjects`, `teachers`, `students`, `student/:studentId`
**API Calls:** `/principal/*` (`principal.api.js`), including `GET /principal/today`

---

### /school-ops/*
**Component:** `src/components/school-ops/` (one screen per job, with tabs)
**Description:** School operations: fees and receipts, day book, attendance, timetable, gradebook, transfer certificates, notices, parent logins and bulk import
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Principal, Teacher (`/school-ops/logins`, `/school-ops/promotion` and `/school-ops/import`: SuperAdmin, Principal; `/school-ops/parents` is a redirect to `/school-ops/logins`)
**Nested routes:**

| Path | Tabs (index first) |
|------|--------------------|
| `/school-ops/fees` | Collect (index), `billing`, `setup` (Principal+), `receipts`, `settings` (Principal+: UPI ID, **School year & medium**) |
| `/school-ops/attendance` | Mark (index), `day`, `staff`, `alerts` (Parent messages), `class-teachers` (Principal+) |
| `/school-ops/timetable` | Today (index), `cover` (Principal), `setup` (Principal+) |
| `/school-ops/gradebook` | Enter marks (index), `plans` (Principal+), `cards` (Principal) |
| `/school-ops/collections` | Day book (with **Download fee ledger** for Principal+) |
| `/school-ops/tc` | Transfer certificates: request, approve, reject, cancel, student record |
| `/school-ops/notices` | Notices |
| `/school-ops/logins` | Parent logins (index), `students` |
| `/school-ops/promotion` | Year-end promotion (Principal+) |
| `/school-ops/import` | Bulk import of an Excel (.xlsx) or CSV file; **Download student list (CSV)** for UDISE+ (Principal+) |

**Features:**
- The nav shows a tab only when the role can use it (`useOpsRole()` in `school-ops/shared.jsx`); the server still enforces roles
- Pickers choose school, class, section and student from lists
- Advance and several-month payments in one receipt
- Notices for the whole school, a class or a section
- Principals set up their own school: fee structures, timetable, gradebook plans and import show for a Principal as well as SuperAdmin ("Principal+" above)
- **Pickers:** the academic year is chosen from last, current and next year and opens on the school's current year (set under Fees → Settings → **School year & medium**, together with the medium of instruction, per section when there is more than one)
- **Parent messages:** the day register queues one message per absent or half-day child; the office opens WhatsApp with the text ready (Hindi or English), sends it from its own phone and taps **Mark sent**
- **Class teachers:** the Principal picks one teacher per section; "Not set" leaves it open to every teacher
- **Year-end promotion:** previews the move (each section to the next class, the top class passes out), lets the Principal tick who repeats the year, runs it in one step and can undo it for 30 days
- Student record: address, parents' names (printed on the report card), PEN and APAAR; the Import screen downloads every current student as a CSV in the UDISE+ columns
- Parent login slips: one login per family, printed eight to a page; student login slips (Class 6 and above) at `/school-ops/logins/students`

---

### /print/*
**Component:** `src/components/school-ops/print/` (A4 pages, opened in their own tab)
**Description:** Printable school documents. App chrome is not rendered on `/print/*` (`isPrintRoute` in `App.jsx`)
**Authentication:** Protected (RoleProtectedRoute)
**Routes:** `/print/receipt/:receiptNo`, `/print/report-card/:planId/:studentId` (also Parent), `/print/tc/:studentId`, `/print/day-book` (SuperAdmin, Principal, Teacher), `/print/parent-slips` and `/print/student-slips` (SuperAdmin, Principal)

---

### /question-paper
**Component:** `src/components/question-paper/QuestionPaperGenerator.jsx`
**Description:** Teacher paper generation interface
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Teacher
**API Calls:** POST `/question-paper`
**Features:**
- Selection of subject, class, chapters, difficulties
- Customize question count and details 
- Dynamic generation of test papers

---

### /question-paper/preview/:paperId
**Component:** `src/components/question-paper/QuestionPaperPreview.jsx`
**Description:** View generated paper and download PDF
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Teacher
**API Calls:** GET `/question-paper/:paperId/preview`, PUT `/question-paper/:paperId` (autosave)
**Features:**
- Edit the paper (swap, edit, delete, move or add questions)
- Download as PDF or Word, with a separate answer key

---

### /question-paper/history
**Component:** `src/components/question-paper/QuestionPaperHistory.jsx`
**Description:** History of generated question papers
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin, Teacher
**API Calls:** GET `/question-paper/history`, DELETE `/question-paper/:paperId`, GET `/question-paper/:paperId/pdf`
**Features:**
- List all generated papers
- Delete previously generated papers

---

### /admin
**Component:** `src/components/dashboard/AdminDashboard.jsx`
**Description:** SuperAdmin control panel
**Authentication:** Protected (RoleProtectedRoute)
**Allowed Roles:** SuperAdmin only
**API Calls:** Multiple admin APIs
**Features:**
- Tabbed interface for admin modules
- Overview (platform metrics and users)
- School Management
- Teacher Management
- Principal Management
- Student Management
- Section Management
- Link Management
- Chapter Upload
- Chapter Management (generate questions, delete)
- Campaigns (email campaigns)
- Relation View
- Chapter-Topic View
- Announcements — send a short message into the notification bell of the chosen roles or school, with a live audience count, a bell preview, a send history with read counts and a withdraw button (`/announcements`)
- AI System — view, test and switch the live LLM instantly (`/admin/system/llm/*`)
- Feedback — the inbox of reports from the feedback form: type, page, device and app version, status filters with counts, a WhatsApp reply link when the sender left a number, and a **Delete** button with a confirm dialog (`/feedback/admin`)

---

### /quizzes
**Component:** `src/components/student/quiz/StudentQuizList.jsx`
**Description:** Student's available quizzes
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- `GET /quiz/student/available` - Available quizzes
- `POST /quiz/:quizId/start` - Start an attempt
**Features:**
- Available quizzes list (published quizzes from the student's teachers)
- **Start Quiz**, **Resume Quiz**, **Results** and **Retry**, or **View Results** per quiz, from `attemptInfo`
- **History** button in the header, linking to `/quiz/history`
- Quiz status indicators

---

### /quiz/:quizId/attempt/:attemptId
**Component:** `src/components/student/quiz/QuizAttempt.jsx`
**Description:** Take a quiz (in-progress attempt)
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- `POST /quiz/:quizId/start` - Load the attempt (resumes the one in progress, with saved answers and the same question order)
- `POST /quiz/attempt/:attemptId/answer` - Submit answer
- `POST /quiz/attempt/:attemptId/submit` - Submit quiz
**Features:**
- Question display with navigation
- Timer (if time limit set)
- Auto-save answers
- Submit quiz with results

---

### /quiz/result/:attemptId
**Component:** `src/components/student/quiz/QuizResult.jsx`
**Description:** Quiz attempt result with detailed breakdown
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- `GET /quiz/attempt/:attemptId/result` - Result
- `POST /quiz/:quizId/start` - Try Again
**Features:**
- Score and percentage
- Correct/incorrect breakdown
- Question-level review
- Pass/fail status
- **Try Again** when `attempt.canRetry` is `true`: starts a new attempt and opens it
- **More Quizzes** and **Quiz History** buttons

---

### /quiz/history
**Component:** `src/components/student/quiz/QuizHistory.jsx`
**Description:** Past quiz attempts history
**Authentication:** Protected (ProtectedRoute)
**API Calls:** `GET /quiz/student/history`
**Features:**
- Attempt list with dates
- Search by quiz title, with paging

---

## New Public Routes

### /try
**Component:** `src/components/pages/TryNow.jsx`
**Description:** Try-before-signup experience
**Authentication:** Public
**Features:**
- Sample study session demo
- Limited question preview
- Remembers the chosen chapter for a day, so the first real session after signup opens on it
- **Quick check** (`/try?class=…&subject=…&check=1`): ten questions from five chapters of one subject, no login. The result scores each chapter and names the weakest ones, offers Google sign-in, and saves the weakest chapter so the new account's first session opens on it. Reached from the "Done with the paper?" card on a previous-year paper page and from the link on the last page of the hosted PDFs. If fewer than five questions can be found it falls back to the normal three-question try

---

### /about, /pricing, /how-it-works
**Components:** `src/components/pages/info/AboutPage.jsx`, `PricingPage.jsx`, `HowItWorksPage.jsx` (shared `InfoLayout.jsx`)
**Description:** Plain "company" pages for search and AI engines
**Authentication:** Public
**Features:**
- **About:** what AskAide is, what it covers (CBSE / NCERT), and how to get in touch
- **Pricing:** the pricing page (linked from the navbar, the mobile menu and the landing page)
- **How it works:** how questions are generated from the NCERT chapter and checked, including the honest limits
- Rendered as static markup, prerendered, and listed in the sitemap
- Linked from the landing page footer and from each other's footers

---

### /c/:code (Challenge a friend)
**Component:** `src/components/pages/ChallengePlay.jsx`
**Description:** A friend opens a classmate's challenge from WhatsApp and plays the same questions without logging in
**Authentication:** Public, `noindex`. App chrome (onboarding, AI assistant, guest CTA bar) stays out of the way.
**API Calls:**
- GET `/challenges/:code`
- POST `/challenges/:code/attempts`
**Features:**
- Intro with the sender's score; a guest types a first name
- One question at a time, no right/wrong reveal (the answers are the reason to sign in)
- Result: won, lost or tie against the sender, plus the scoreboard
- "Join free to see the right answers" with Google or email sign-up. A guest's play is saved with a claim token and claimed after sign-in.
- Explains that the friend's challenge answers count towards the referral gift
- Share the challenge onwards on WhatsApp

---

### /c/:code/results
**Component:** `src/components/pages/ChallengeResults.jsx`
**Description:** Answers with explanations and the full scoreboard for a challenge
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- POST `/challenges/attempts/:attemptId/claim` (a guest's play, after sign-in)
- GET `/challenges/:code/review`
**Features:**
- Claims a pending guest play, then shows the review
- Shows the referral gift as unlocked when the challenge answers reached the goal
- "Practise this chapter" opens `/study` on the challenge's chapter (a brand-new student goes through onboarding first, which picks it up)
- Share the challenge on WhatsApp

---

### /join/:code (Join a class)
**Component:** `src/components/pages/JoinClass.jsx`
**Description:** Students join their teacher's class from a class link
**Authentication:** Public, `noindex`
**API Calls:**
- GET `/teacher-classes/join/:code` (public class info)
- POST `/teacher-classes/join/:code` (signed-in student)
**Features:**
- Shows the class and teacher, or "Hmm, no class here" for a bad or turned-off link
- A signed-in student joins in one tap, then can start practice with the class and subject pre-selected
- A guest signs up with Google or email; the join is stored as pending and done automatically on return (it wins over a pending challenge)

---

### /blog
**Component:** `src/components/blog/BlogPage.jsx`
**Description:** Blog listing with educational content
**Authentication:** Public
**Features:**
- Blog post cards
- Category labels
- SEO meta tags

---

### /blog/:slug
**Component:** `src/components/blog/BlogPost.jsx`
**Description:** Individual blog post
**Authentication:** Public
**Features:**
- Full article rendering
- Breadcrumb navigation
- SEO schema (ArticleSchema)

---
### /referral

**Component:** `src/components/pages/ReferralPage.jsx`
**Description:** Refer & Earn: invite friends, track the gift, and redeem rewards
**Authentication:** Protected (ProtectedRoute)
**API Calls:**
- GET `/referral/my-code`
- GET `/challenges/mine`
- POST `/referral/rewards/practice-paper`
**Features:**
- Invite link and a copyable invite message
- The gift both people get when a friend answers enough questions on a new account: a free practice paper and a streak shield
- "Your gifts": redeem a practice paper for any chapter (downloads a PDF)
- Squad badges
- Friends who joined, with their status
- Challenges you sent

Every share button adds the signed-in student's `?ref=` code to links to our own site (`hooks/useReferralCode.js`).

---

### /student/:userId
**Component:** `src/components/pages/StudentPublicProfile.jsx`
**Description:** Shareable student achievement profile
**Authentication:** Public
**API Calls:** `GET /profile/public/:userId` (the only call; it returns the streak and stats too, so signed-out visitors see real numbers)
**Features:**
- Current and best streak, questions practised, accuracy and subjects
- Share button

---

### CBSE previous-year papers
**Component:** `src/components/pages/PyqPage.jsx` (one component for all three levels)
**Routes:** `/cbse-previous-year-question-papers/` (index), `/cbse-previous-year-question-papers/class-10/` and `class-12/`, and `/cbse-previous-year-question-papers/class-10/maths-standard/` style subject pages (20 subjects across the two classes)
**Description:** Free official CBSE board papers, 2022 to 2026, for students who search for them. A subject page lists one paper per year as a PDF (the first set CBSE publishes) with a link to CBSE's zip of every set, and **Answers · marking scheme** beside it when CBSE has published a matching scheme for the same set. A subject with no matching scheme shows no button.
**Authentication:** Public, prerendered (23 pages, all in the sitemap)
**Features:**
- The whole paper row is one tap target that opens the PDF in a new tab; the marking scheme and zip links sit above it
- "Finished a paper? Practise the chapters where you lost marks, free" under the list, linking to that subject's chapter pages (or `/try` for Hindi, which has no chapter practice yet)
- **Send these papers to your class group**: the share sheet on phones, a WhatsApp link on desktop
- **"Done with the paper?" card:** once a guest comes back from a paper of that subject (20 seconds to 2 hours later), a closable card offers the no-login quick check on `/try`. Once per visit, hidden for 7 days after it is closed, never for signed-in users or subjects without practice. It is added after the page loads, so the prerendered HTML does not change
- The PDFs are hosted files in `public/papers/`. Each carries a short AskAide strip above page 1 and a last "Finished this paper?" page with a link to the quick check; both say they are added by AskAide, not CBSE. The service worker never answers a PDF address with the app
- Visitor actions (PDF opened, marking scheme opened, practice clicked, card shown, quick check started and finished) go to Clarity, with no personal data

---

### /class/:classId
**Component:** `src/components/pages/SeoClassHubPage.jsx`
**Description:** SEO class hub listing the subjects of one class
**Authentication:** Public
**Features:**
- Subject cards linking to each subject page
- "Page Not Found" state for an unknown class

---

### /class/:classId/subject/:subjectId
**Component:** `src/components/pages/SeoSubjectPage.jsx`
**Description:** SEO-optimized subject landing page
**Authentication:** Public
**Features:**
- Subject overview
- Chapter listing
- SEO structured data (CourseSchema)

---

### /class/:classId/subject/:subjectId/chapter/:chapterId
**Component:** `src/components/pages/SeoChapterPage.jsx`
**Description:** SEO-optimized chapter landing page
**Authentication:** Public
**Features:**
- Chapter details
- Real practice questions from the build-time snapshot, straight after the hero; the generic feature cards come after them under their own heading
- SEO structured data
- `noindex, follow` when the chapter has no snapshot questions yet
- Old chapter URLs built from raw names (for example a slug with a leading number) redirect to the current chapter URL
- The page is keyed on the class/subject/chapter URL, so moving to another chapter remounts it with fresh state

---

### `*` (404 Catch-All)
**Component:** `src/components/pages/NotFound.jsx`
**Description:** Catch-all route for undefined paths. Shows a compass icon with "404 — page not found" and contextual links back to dashboard (if logged in) or home (if not). Uses `<SEOHead noindex={true} />` to prevent search indexing.
**Authentication:** Public
**Features:**
- Compass icon with 404 message
- Contextual navigation based on auth state
- Also shown for unknown paths under `/teacher` and `/principal`; the hosting answers unknown URLs with a real 404 status
- noindex SEO meta tag

---

## Route Guards

### ProtectedRoute
**Location:** `/src/components/auth/ProtectedRoute.jsx`
- Checks if user is authenticated (token in localStorage)
- Redirects to `/login` if not authenticated
- Renders children if authenticated

### RoleProtectedRoute
**Location:** `/src/components/auth/RoleProtectedRoute.jsx`
- Extends ProtectedRoute functionality
- Shows a spinner while the profile loads
- Checks if user role is in `allowedRoles` array. A missing account type counts as `Student`, the same rule the nav uses, so a link and its route can never disagree
- Shows an error toast and redirects to `/` if role not allowed
- Renders children if role is allowed

---

## Navigation Behavior

### Navbar Visibility
- Hidden on `/login` and `/signup` pages
- On desktop app pages (`/study`, `/dashboard`, `/teacher`, …) the `AppSidebar` replaces the Navbar
- Visible on public pages

### Notification Bell
Signed-in users get one notification panel, opened from several places:
- Desktop app pages: the bell in `AppSidebar`
- Public pages: the bell in the `Navbar`
- Phones: the bell beside the dashboard greeting, the unread count on the BottomNav **Menu** tab, and a **Notifications** row in the mobile menu

### Mobile Navigation
- `BottomNav` shown on mobile for app pages
- `MobileMenu` slide-out for additional options: public links such as Pricing and For Schools for guests, a Notifications row for signed-in users, the theme toggle and sign out

### Scroll Behavior
- `ScrollToTop` component scrolls to top on route change

---

*Document maintained by AskAideAI Development Team*

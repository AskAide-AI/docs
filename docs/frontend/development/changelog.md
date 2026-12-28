---
title: "Changelog"
description: "Chronological changelog for the frontend: what changed in each release, from the first version to the latest unreleased work."
sidebar_position: 260
---

# Changelog

> All notable changes to the AskAideAI frontend will be documented in this file.
> Format: [Semantic Versioning](https://semver.org/)
> Last Updated: December 28, 2026

---

## [Unreleased]

### December 2026

#### Added
- **Board Sprint** (2026-12-07 to 2026-12-28) — CBSE papers with step-marked answers the student ticks; 2023 free, later years paid. Class 10 packs and twelve Class 12 subjects, Razorpay checkout verified on the server, buying without a signup page, and **Ask a parent to pay** on WhatsApp.
- **CBSE sample papers, syllabus and date sheet pages** (2026-12-07 to 2026-12-13) — with chapter marks on Class 10 past-paper pages and a **Board papers** link for Class 10 and 12 students.
- **Information pages and ads** (2026-12-07 to 2026-12-21) — `/delete-account`, `/contact`, `/editorial-policy`, `/updates`; AdSense slots for guests on past-paper pages.
- **Admin** (2026-12-07 to 2026-12-12) — a "Needs attention" strip, retry for failed question jobs, Board Sprint panels, announcements to named people, and "your report is fixed" messages.
- **Attendance alerts** (2026-12-14) — parents linked in the app are alerted automatically; held and corrected rows are shown.
- **Report a failed AI reply** (2026-12-15).

#### Fixed
- **Practice** (2026-12-06) — no questions from another chapter or difficulty; dropdowns open upward when covered.
- **Attendance** (2026-12-15) — a submitted day reopens with its saved statuses.
- **AI chat and generator** (2026-12-16 to 2026-12-17) — a reply that is not a request shows as a plain note; each reply appears and is saved once, and a finished quiz is no longer lost.
- **Fill-in-the-blank marking** (2026-12-12) — listed synonyms are accepted.

#### Improved
- **Search** (2026-12-07 to 2026-12-17) — real 404s, `llms.txt`, "Keep going" links on chapter pages, no layout shift from font loading, private pages kept out of search.
- **Phone UI** (2026-12-06) — Help moved into the Menu, a labelled **Ask AI** button, larger quiz card buttons.
- **Deploys** (2026-12-17) — tests in three parallel parts alongside the build.
- **Study results come first** (2026-12-04) — the results screen opens before any badge (a new badge is its own card; confetti only from 50% correct). Esc and a tap outside no longer skip it. A **Weak topics** card names the topics under 50% correct in that session (worst first, at most three) with a **Practise these** button; with no weak topic, **Practise again** takes its place. **Practise** is the large primary action, the rating sits on one line right under it, and **Challenge on WhatsApp** is a secondary button. The results screen is a real dialog (`ui/Modal` with `dismiss="escape"`): focus is trapped and the page behind is inert. See [Study Session Flow](../features/study-session-flow.md#during-and-after-a-session).
- **10-answer pause** (2026-12-04) — after every 10th answer the practice screen pauses with "10 done. You got N of 10 right. Continue or finish?" under the answered question, instead of question 10 of 10 turning into 11 of 20. The first-session "5 done" card gives way to it at 10.
- **Wrong answer waits for Next** (2026-12-04) — a wrong answer shows an answer panel with the verdict and the full explanation, and **Next** stays pinned below it (at the 10-answer pause the panel shows too, and **Continue** and **Finish and see results** take the place of Next). Right answers still move on after 1.5 s. **Report** sits under the question and holds the question that was on screen when it was tapped; the 1 to 4 option shortcuts ignore keys typed in fields and open dialogs.
- **Explanations show emphasis** (2026-12-04) — `*italic*` and `**bold**` in a question or an explanation render as emphasis on all eight screens that print them (`ui/ExplanationText`, same parser as `ui/QuestionText`); multiplication stars stay as they are. Options never show an old `A.` to `D.` letter that came with the stored text.
- **Previous-year paper marking schemes and share** (2026-12-02) — beside each of the 99 papers on `/cbse-previous-year-question-papers/` (Class 10 and 12, 2022 to 2026) there is now **Answers · marking scheme**, CBSE's official scheme for the same set. A subject with no matching scheme shows no button, so a wrong set can never mark a right answer wrong. The whole paper row opens the PDF, every subject page links CBSE's zip with all sets, and **Send these papers to your class group** shares the page (share sheet on phones, WhatsApp link on desktop). A "Finished a paper?" practice line sits under each list. See [Pages and Routes](./pages-and-routes.md#cbse-previous-year-papers).
- **No-login chapter check for students who come back from a paper** (2026-12-03) — a small card that can be closed ("Done with the paper?") offers a 10-question check across five chapters at `/try?check=1`. It appears only when a guest returns from a paper of that subject between 20 seconds and 2 hours later, once per visit, never to a signed-in user, and not for 7 days after it is closed. The result scores each chapter and names the weakest; Google sign-in is offered there and the weakest chapter becomes the new account's first session. The hosted PDFs carry a short AskAide strip on page 1 and a last "Finished this paper?" page with a link to the same check (2026-12-04).
- **First session from a paper** (2026-12-04) — onboarding opens the subject of the paper the student came for and starts on Easy, with a hint on the first question and a "5 done!" finish line. A **board exam countdown card** on the dashboard and the study screen shows days to the student's Class 10 or 12 board paper (dates from CBSE's 2027 date sheet) with one tap to today's questions. A card on the session result offers phone alerts so a skipped day gets a 7 pm reminder (at most three asks, a week apart).
- **Public pages for schools** (2026-12-02) — For Schools now leads with the school-management side: "Your whole school, on one phone", a "what it replaces" strip, "A day at your school" in eight moments, and a five-jobs explorer (fees, attendance, timetable and cover, results, TC and year-end, parent app) whose **Try it** button opens the live demo school as the right role on that exact screen (`demoLogin()` takes an optional target path). New FAQs cover WhatsApp to parents, UPI fees and language. The home page lists the real school features. Copy claims only what ships.
- **Feedback everywhere** (2026-12-04) — the feedback form has four type chips (Wrong answer / question, App not working, Hard to understand, Idea), fills in the page, question, app version and device by itself, hides Name for signed-in users and ends on a thank-you card. A floating **Help** pill (phones, bottom-left) opens it from most app pages; **Report this problem** appears on the 404 page, the crash screen, the practice error state and the dashboard load error with the page address and the error message attached. The admin feedback inbox shows type, device and build, and has a **Delete** button with a confirm dialog.
- **Survey after the results** (2026-12-04) — the 0 to 10 "how likely are you to recommend AskAide" question now opens when the student leaves the results screen, never over the score. It is a real dialog with 44 px score cells, an optional comment and **Not now**.
- **Clarity events and failure tracking** (2026-12-03) — funnel steps that cannot be read from page URLs (signup started, onboarding done, first, fifth and tenth answer, how a session ended, class link created or shared, quiz created or published, paper generator steps, previous-year paper actions) are sent as named events. Every session is tied to the signed-in account id only, tagged with role, theme, app version and (for guests) the acquisition source, and each API, toast, crash, generation or offline failure is sent as a `fail_<area>_<kind>` event once per page view. Chat messages, conversation titles, the class leaderboard and the profile are masked in recordings. No name or email goes to Clarity.

#### Changed
- **Hosting moved to Cloudflare Pages** (2026-12-02) — the site is built and uploaded by the GitHub Actions workflow `deploy.yml` on every push to `main` and after each weekly chapter refresh. See [Deployment Guide](./deployment.md).
- **Notebook margin line** (2026-12-02) — the ruled-paper margin line was made visible (it sits 10 px from the left edge on phones, 24 px from 768 px and 48 px from 1280 px) and the page background is painted once by `body`, so page roots paint none.
- **Dashboard** (2026-12-04) — Today's and Weekly Activity read the real stats (they had shown zeros, and a session by an Indian student could land in no bar of the week); lifetime numbers are labelled **All time**; the daily challenge is the one main button and **Start Practicing** shows only when there is no challenge; the tour is seen once per user, counted when it starts, with step 1 spotlighting the greeting and the board card and a real **Skip** button; the icon-only help button is now a labelled **Help** with "Send feedback or report a problem" and "Take the tour again".
- **Study screens on phones** (2026-12-04) — the header wraps and shrinks, the picker has no inner scroll box, **Start Learning** is pinned above the bottom bar, the history shows each answered question on one line (a wrong one keeps its right answer, a question is never shown twice, no blank band above the first one), and the practice tour no longer dims the page so answers stay clickable.
- **Public pages** (2026-11-26 to 2026-12-04) — the landing hero is a tappable Class 10 sample question instead of a calculator, with sections that claim only real features, full-width bands and a phone page about a quarter shorter; "Start practising free" is the one start label; the paper generator is called **Free Paper Generator** in the footer, menu and links; answers carry a tick or cross as well as a colour; the navbar theme toggle is labelled.
- **Teacher quizzes and confirm dialogs** (2026-12-04) — `ConfirmDialog` has a `tone="neutral"` (Publish, Submit, Make live, login slips) with a solid confirm button; removing keeps the red tone. Quiz cards show **Closed** for expired quizzes, the question manager has one **Publish** and lists options A to D with a tick on the correct one.
- **Forms and paper generators** (2026-12-04) — quiz, teacher paper and free paper forms list every missing field at once with a red border and focus the first one; "all chapters" is honoured in the quiz question bank; the chapter list shows "Loading chapters" and a retry; a teacher's Paper Title prints under the exam name on the sheet, PDF and Word.
- **Progress** (2026-12-04) — AI insights end with a **Practise** button, and "Chapter N" comes from the number in the chapter's name.
- **Sidebar and School Ops forms** (2026-12-04) — the sidebar is grouped Academics, School Ops and Admin with an avatar menu (account links, theme, collapse, sign out); fees are collected by searching for a student instead of pasting an invoice id; attendance has a date picker and P/A/H/L chips; the gradebook explains a missing grading plan.
- **Readable on a phone** (2026-12-04) — shared text is at least 12 px and small buttons have a 44 px touch area; a lint warning (with a ratchet test) stops new text under 12 px.
- **SEO chapter pages** (2026-12-02) — a chapter page's questions come straight after the hero; the three feature cards follow under "How AskAide helps with" the chapter name.
- **Launch videos** (2026-12-02) — the For Schools click-to-play video and the compact pages' full-size player hide the browser's Download, playback speed and picture-in-picture buttons and block the right-click menu (the file itself stays at a public URL).

### November 2026

#### Added
- **CBSE previous-year question papers** (2026-11-27) — a new public section at `/cbse-previous-year-question-papers/`: an index, one page per class (10 and 12) and one per subject, each with the official CBSE paper for 2022 to 2026 as a single PDF. 23 prerendered pages, all in the sitemap, linked from the landing footer and the Class 10 and 12 hub pages. The service worker never answers a PDF tap with the app. Marking schemes followed on 2026-12-02 (see December).
- **Notebook theme** (2026-11-25) — a third theme: blue pen on white paper, red for mistakes, highlighter yellow as the second colour, and right answers still green. It adds ruled paper (faint blue rules every 32 px and one red margin line, painted by the page background) and handwritten headings in Kalam. Fonts and the page background are now theme tokens (`--font-display`, `--font-body`, `--font-mono`, `--font-brand` for the logo, `--page-pattern`), so a theme can change them from its own CSS file. Kalam is self-hosted and only downloaded by someone who uses Notebook. Printed papers, certificates and school documents keep fixed fonts and colours. The margin line was made visible on 2026-12-02. The one-tap toggle goes Light, Dark, Notebook.
- **Google sign-in loads only where it is shown** (2026-11-27) — the Google script provider is mounted by `FitGoogleLogin` on the login, signup, join and challenge screens instead of around the whole app, so guests on other pages no longer download it.
- **Confirm your email** (2026-11-19) — `/verify-email/:token` confirms the link from the signup email (once, even in React StrictMode) and marks the stored profile. App pages show a slim banner while `user.emailVerified === false`, with **Resend email** and a hide-for-this-session close. Nothing is blocked while it shows. Accounts with no value (older or imported) never see it.
- **Cookie mode** (2026-11-19) — with `VITE_AUTH_COOKIES=true` the sign-in tokens stay in the backend's httpOnly cookies: local storage and Redux keep only a `cookie` placeholder, axios and fetch send credentials, and refresh and logout send no token. Off by default; it needs the API on the app's own site.
- **Keep me signed in works** (2026-11-19) — unchecked, the sign-in ends when the browser is closed (the app stamps a last-seen time every 30 s and a start-up that finds it older than 3 minutes drops the saved sign-in). Checked is unchanged.
- **School Ops: setup and year-end** (2026-11-19) — a **Promotion** screen (`/school-ops/promotion`) moves the whole school up a class in one step (9-A to 10-A; the top class passes out), with a per-section list to tick who repeats the year and an **Undo** for 30 days; the student card lists school years. A **School year & medium** card under Fees → Settings (Principal) sets the year every School Ops screen opens on and the school's medium(s) of instruction, with a per-section medium when there is more than one. The free-text year boxes became one year picker (last, current, next year). The Principal can now set up their own school: fee setup, timetable setup, gradebook plans, the period-tracking switch and Import show for a Principal, and the sidebar gets Promotion and Import. The demo-school rebuild stays SuperAdmin-only.
- **School Ops: attendance** (2026-11-19) — **Parent messages** tab: the day register queues one message per absent or half-day child; the office taps a WhatsApp button (Hindi or English, text already written), presses send in WhatsApp, then taps **Mark sent**. It goes from the office's own phone, not from an automatic service, and a child with no valid phone number says so. **Class teachers** tab (Principal): one picker per section; "Not set" keeps the section open to every teacher.
- **School Ops: fees, records and downloads** (2026-11-19 to 2026-11-20) — a fee structure now has a class, picked from the school's sections, and Billing warns and disables **Generate** when the chosen section is in another class. The student record has an **Address** (also an import column), the report card prints the student's father's and mother's names (or the guardian's), and the Report cards tab has a **Student details** button for the Principal. **Download fee ledger (all cashiers)** on the Day book gives the school's ledger for the chosen dates, and **Download student list (CSV)** on the Import screen gives every current student in the columns UDISE+ asks for (students given a TC are left out).
- **Daily challenge plays in a popup** (2026-11-19) — **Start Challenge** opens today's questions in a dialog, completes the challenge on the server and shows the score with right answers and explanations; the card then shows its completed state. Answers survive closing the popup and a failed save keeps them.
- **Chapter generation progress** (2026-11-19) — while new questions are being made, the practice screen shows what the server is doing: "Getting your questions ready...", "Writing new questions from your chapter..." or "Almost there, saving your questions...". It falls back to the rotating messages when the server sends no stage.
- **Admin demo card** (2026-11-19) — shows a half-built demo school and the last rebuild failure.
- **More chapter pages and a weekly refresh** (2026-11-19) — Commerce (Class 11 and 12 Accountancy, Business Studies, Economics), Class 12 Computer Science and English and the Class 9 English Moments reader were added to the static curriculum (the sitemap reads `curriculum.static.js` instead of a hand-copied mirror), chapter titles now match what students search for, and a GitHub Actions job (`refresh-chapter-content.yml`, Mondays) publishes chapters that got new questions: it commits the chapter snapshot and sitemap only when a chapter's question count changed and then triggers a deploy. A failed request keeps a chapter's previous entry instead of emptying its page. Chapter pages in the sitemap went from 101 to 115, then 148 on 2026-11-19, and the weekly job had brought the number to 367 by 2026-12-06 (39 subject pages, 7 class hubs).
- **Phone alerts (web push)** (2026-11-18) — an **Alerts on this phone** switch at the top of the notification panel. It asks the browser for permission, subscribes the device and registers it with the server; it is hidden where push is not supported, explains site settings when notifications are blocked, and on an iPhone outside the installed app shows the Add to Home Screen steps (iOS 16.4 or newer). `public/push-sw.js` is loaded into the Workbox service worker (`workbox.importScripts`) to show the alert and open the linked in-app page when it is tapped. Logging out turns alerts off for that device. Push works only on a production build (the service worker is off in `npm run dev`). The Announcements tab now notes that phones also get a push, warns when it is night in India (9:30 pm to 7 am IST), shows "pushed to N phones" in the history, and says withdrawing cannot recall a push already shown.
- **Announcements tab** (2026-11-18) — `/admin` → Announcements (SuperAdmin): a title, a message and an optional in-app link, the groups and school to send to, a live "Goes to N users" count, a bell preview, a confirm dialog, a warning when the same people got an announcement in the last 24 hours, a history with sent and read counts, and Withdraw. One request id per confirmation, so a retry cannot send twice. Users see it in the bell and as a toast (`/announcements`). Phone push followed the same day (see below).

#### Changed
- **Hard-coded colours are gone** (2026-11-23) — every teacher, admin, student and school screen reads colours from theme tokens. Tailwind's own palette is locked (`bg-blue-500`, `text-gray-600` and `bg-white` no longer exist), the `dark:` variant is off and the old `dark`/`light` class on `<html>` is dropped; a hard-coded colour is a lint error. See the [Styling Guide](./styling-guide.md#themes).
- **Raw form elements are a lint error** (2026-11-24) — admin, school-ops, teacher, student, public, auth and feedback screens moved from raw `<button>`, `<input>` and `<select>` onto `components/ui`.
- **Smaller offline bundle** (2026-11-19) — the service worker no longer precaches the chapter data, the SuperAdmin dashboard or chart chunks (5.0 MB to 3.3 MB), and the chapter page loads one chapter's questions from the prerendered HTML or a per-chapter JSON file instead of every chapter's questions.
- **Faster chat and admin** (2026-11-19) — a streaming chat answer re-parses only its live tail, and the admin chart panels load lazily.
- **One sign-in write** (2026-11-19) — tokens are written to local storage once per login, by the auth slice; one `copyText` helper serves every copy button.
- **CI on every push** (2026-11-19) — GitHub Actions runs lint, tests and the production build on every push and pull request to `main` and on Mondays.

#### Fixed
- **AI daily limit** (2026-11-19) — a student or teacher who has used the day's AI generations or insights sees the server's message, which says when the limit resets, instead of a generic error or "HTTP 429".
- **Study History** (2026-11-19) — date filters run on the server so the count and the list agree; **Best Score** sorts by accuracy (8 of 20 no longer outranks 5 of 5) and **Longest** by session time.
- **Progress** (2026-11-19) — topic rows in the chapter view are buttons that start that chapter's practice.
- **AI chat** (2026-11-19) — the typed prompt is kept when the chat cannot be created, with plain error copy.
- **Admin** (2026-11-19) — editing a school shows and saves its address, board, phone, email and website.
- **Teachers** (2026-11-19) — a teacher who signed up on their own reaches the paper generator through their class links.
- **Double submit** (2026-11-19) — the password forms send once on a double click, and the principal Today load error uses the standard Retry block.
- **Fill-in-the-blank marking** (2026-11-24) — a typed answer is compared ignoring case, spaces, a hyphen between two letters, a trailing full stop and subscript or superscript digits (`CO₂` = `CO2`). Letters and digits still have to match, and a minus sign is kept. Multiple choice stays exact. The answer box turns off auto-capitalise, auto-correct and spell check, because a phone keyboard capitalised the first letter and "Oxygen" was marked wrong for "oxygen".

### October 2026

#### Added
- **Shared UI library and themes** (2026-10-25) — screens are built from `src/components/ui` (Button, Field, Input, Select, Modal, Card, Badge, Tabs, NavItem and more), with a live gallery at `/ui-kit` (SuperAdmin-only in production). The themes come from one list (`src/theme/themes.js`) with one CSS file per theme, and component looks live in `src/styles/components.css`. The app shell and the teacher quiz screens now use the library.
- **Trust page** (2026-10-29) — `/trust` lists the safeguards that are true today and the honest limits. For Schools gets the line "AI drafts. Your teachers decide."
- **Excel import** (2026-10-29) — School Ops → Import reads Excel `.xlsx` as well as CSV (quoted CSV cells are read correctly too). An old `.xls` file gets a message to save it as `.xlsx` or CSV.
- **TC approval and cancel** (2026-10-29) — a teacher's TC request shows "Waiting for principal". The principal approves or rejects it and can cancel an issued TC (reason required). Classes 1 to 8 are never held back for dues (Right to Education Act). A cancelled TC prints stamped CANCELLED. Principal Today shows pending and cancelled TC counts.
- **Student records** (2026-10-29) — an "Edit details" form (principal) and optional import columns for date of birth, parents' or guardian's names, category, nationality, first admission, PEN and APAAR ID, printed on the TC and report card. No Aadhaar field.
- **Student login slips** (2026-10-30) — School Ops → Logins → Students prints slips for a section's students of Class 6 and above (`/print/student-slips`). The Logins screen is now `/school-ops/logins`, with Parents and Students tabs; `/school-ops/parents` redirects to it.
- **Parents pay fees by UPI** (2026-10-30) — the School card shows "Pay by UPI", a QR code and the school's UPI ID, and takes the 12-digit UTR as "I've paid". Principals save the UPI ID under Fees → Settings; the office confirms or rejects claims under Day book → Pending UPI.
- **School-only classes** (2026-10-30) — Nursery, LKG, UKG and Classes 1 to 5 appear in school screens (class pickers, Sections, notices) but never in practice. A school student in those classes who opens Study sees "Practice starts from Class 6".
- **Written questions on papers** (2026-10-19) — printed papers can now carry assertion-reason, 2-mark, 3-mark, 5-mark and case-based questions from a separate reviewed store (`paperquestions`; a person sets each draft `live`). The free generator shows how many questions of each type the chosen chapters have ready and lets the teacher count them; with written questions ready, an untouched form makes a 20-mark class test. The paper editor edits assertion-reason options and case-study parts with marks, and the PDF/Word output prints written sections and case parts with an answer key carrying the value points. Sections with a single question no longer say "marks each". Written questions are never shown to students.
- **Paper editor + Set A/B** (2026-10-18) — the shared editor (`question-paper/paper/`) prints a hand-made school paper: exam header (session, class & section, date, time), CBSE-style auto instructions, sections A/B with continuous numbering, swap / edit / delete / move / add own question, Set A + Set B, a separate answer key, PDF with an embedded DejaVu Serif Condensed subset (jsPDF's built-in fonts printed √ π → θ H₂O ≤ as garbage) and an editable Word file. Free papers keep their draft on the device (resume after reload or signup). Guest drafts are device-only; signed-in teachers autosave via `PUT /question-paper/:id`.
- **Homework status** — the quiz analytics page (`/teacher/quiz/:quizId/analytics`) lists every student the quiz is for as Done, In progress, Not done or Never logged in, with a one-tap reminder, a WhatsApp message to the parent and a way to give more time. Parents see **Homework this week** on the School card. New `teacher/quiz/QuizStudentsPanel.jsx`.
- **Pixel Buddy on Login** — a small pixel robot explains a failed sign-in in plain English and offers the next step as a button (Reset password or Create an account). Only `/login` is enabled (`BUDDY_ROUTES` in `src/buddy/config.js`); `VITE_BUDDY_ENABLED=false` turns it off everywhere.
- **Live demo school** — **See a live demo school** on For Schools signs in without a password as the demo Principal, Class Teacher, Parent or Student (`demoLogin()`, `POST /demo/login`). A banner on every app page says the school resets every night and has a **Leave demo** button. New `common/DemoBanner.jsx` and `school-ops/DemoSchoolCard.jsx` (SuperAdmin rebuild, on the Import screen).
- **School Ops** (`/school-ops/*`) — role-gated jobs for SuperAdmin, Principal and Teacher, one job per tabbed screen:
  - **Fees**: Collect (advance and several months in one receipt), Billing, Setup (SuperAdmin), Receipts.
  - **Attendance**: Mark, Day view, Staff. **Timetable**: Today, Cover (Principal), Setup (SuperAdmin). **Gradebook**: Enter marks, Plans (SuperAdmin), Report cards (Principal).
  - **Day book** (`/school-ops/collections`): every receipt in a date range, downloadable as CSV and printable.
  - **TC**: request (Teacher or Principal), dues check, Principal override.
  - **Notices** (`/school-ops/notices`): for the whole school, one class or one section. Staff can share a notice to a class WhatsApp group.
  - **Parent logins** (`/school-ops/parents`, Principal and SuperAdmin): one login per family, printed on password slips with no email or SMS.
  - **Import** (SuperAdmin): CSV up to 500 rows, previewed before import.
- **Printable school documents** — A4 pages without app chrome: fee receipt (`/print/receipt/:receiptNo`), report card (`/print/report-card/:planId/:studentId`), TC (`/print/tc/:studentId`), day book (`/print/day-book`) and parent login slips, eight to a page (`/print/parent-slips`).
- **Principal Today** — `/principal` opens "Today at my school": attendance, fee collection, staff and TCs, each card linking to the School Ops page that acts on it.
- **Parent School card** — on `/parent`, for a child on a school class list: today's attendance, the month's register, fees due, overdue and next with receipts, report cards, notices from school and homework this week. New `dashboard/ChildSchoolCard.jsx`.
- **Study memory** — the last class, subject and chapter are remembered per browser (`utils/studyLastConfig.js`), so a returning student starts with one tap.
- **First-session result** — a student's first finished session shows a short hero above the score, once.
- **Chapter coverage (Admin)** — a coverage line per class (covered, ready, need PDF) and a **Generate next 3 empty** button in chapter management.
- **In-app notifications** — a bell, panel and toast for signed-in users. One shared store (`hooks/useNotifications.js`) polls the unread count every 60 s while the tab is visible. Bells sit in the desktop `AppSidebar`, the public `Navbar` and beside the dashboard greeting on phones; on phones the BottomNav **Menu** tab shows the count and the mobile menu has a Notifications row. `NotificationCenter` is a top sheet on phones and a popover on desktop, and opening it marks everything read. `NotificationToaster` shows the newest unread once and stays quiet on `/study` and `/quiz/`. New `notification.api.js`.
- **Challenge a friend** — `/c/:code` lets friends play a classmate's questions from WhatsApp without logging in and see who won; `/c/:code/results` (signed in) shows answers and the scoreboard. A guest's play is claimed after sign-up. "Challenge on WhatsApp" on the session result card. New `challenge.api.js`, `ChallengePlay`, `ChallengeResults`, `ChallengeShareCard`, `ChallengeGiftNote`.
- **Invite attribution** — the first visit's `?ref=` code and UTM tags are remembered (`utils/acquisition.js`) and sent with both email and Google signup (Google signup used to drop the code). Every share button adds the student's `?ref=` to links to our own site (`hooks/useReferralCode.js`).
- **Teacher class links** — `/teacher/classes`: create a class link, share it to WhatsApp, copy it, or download a QR for the projector (`qrcode.react`); see joined / practised / active-this-week counts; printable class report (`/teacher/classes/:id/report`) and Champion Teacher certificate (`/teacher/certificate`). New `teacherClass.api.js`.
- **Join page** — `/join/:code`: students join a teacher's class; guests sign up with Google or email and are joined automatically when they come back.
- **Teacher self-signup** — `/signup?role=teacher` creates a Teacher account (email or Google) that lands on `/teacher`, whose empty state now starts the class-link flow. Teacher entry points on Login and For Schools.
- **Profile editing** — inline name edit (`NameEditor`) and email change with a 6-digit code sent to the new address (`EmailChanger`), with server errors and a resend countdown.
- **About, Pricing and How-it-works pages** — `/about`, `/pricing`, `/how-it-works`, linked from the navbar, mobile menu and footers, prerendered and in the sitemap.
- **First session on the `/try` chapter** — `/try` remembers the chosen chapter for a day (`utils/tryChoice.js`); after signup the onboarding wizard (same subject) or the study picker opens on it, once.
- **Badges** — Challenger, Challenge Champion, Squad Starter, Squad Leader and Class Captain added to `src/constants/badges.js` (21 badges).
- **`FitGoogleLogin`** — sizes Google's fixed-width sign-in button to its container.
- **`authorizedFetch()`** — `fetch` with the axios refresh-and-retry, used by the teacher AI stream and PDF export.

#### Changed
- **Study starts on Easy** — new sessions, the first onboarding session and the study picker's default difficulty are Easy (they were Medium).
- **Role access matches the nav** — `/teacher/*` is for SuperAdmin and Teacher only (Parent removed). A missing account type counts as Student in route guards, as it does in the nav.
- **Refer & Earn gift** — a referred friend's new account answers 3 questions (not 10) to unlock the gift; the copy says so.
- **Public pages match the product** — difficulty levels, contact emails and upload copy corrected; GitHub and LinkedIn links hidden in the landing and About footers.
- **School Ops polish** — the School Ops, principal Today and parent screens share the Quiet Scholar styling.
- **Referral page** — challenge-first hero on top, plain invite link secondary.
- **Refer & Earn rebuilt** — invite link, progress to the friend's gift (free practice paper and streak shield), practice-paper redeem (PDF), squad badges, friends' status and challenges sent.
- **Signed-in tab titles** — signed-in pages set `<Page> | AskAide` per route instead of keeping the last public page's title.
- **No tab-switch warning during practice** — answers save as they are given, so the "leave session?" dialog no longer fires on tab or app switches and there is no native unload prompt. In-app navigation still asks to confirm.
- **Practice tour** — starts after the first answer instead of covering the first question.
- **Token refresh across tabs** — one shared in-flight refresh per tab, under a Web Lock across tabs; a request sent with an older token than the stored one is just retried.
- **Self-hosted fonts** — Fraunces, Inter Tight and JetBrains Mono are served from `/fonts` and the four latin files are preloaded; the Google Fonts requests and their Workbox caches are gone.
- **Real favicon files** — `favicon.ico`, `favicon.svg`, `apple-touch-icon.png` and the PWA icon set (generated by `scripts/generate-icons.mjs`) replace the inline `data:` icon; `manifest.json` points at them.
- **Prerender output** — pages load with dynamic `import()`, so the shared prerender chunk is much smaller; Helmet's HTML entities are decoded in head tags; slash-less public URLs redirect to their trailing-slash page before the app loads.
- **Chapter indexing** — the chapter content snapshot was regenerated, so more chapter pages drop `noindex` and join the sitemap (120 URLs).
- **Claims** — board coverage copy now says CBSE / NCERT.
- **Signup** — password rule is 8+ characters with a letter and a number; the page shows the live student count.
- **Onboarding greeting** — uses the student's first name instead of the auto-generated username.
- **Leaderboard copy** — the card now says "this week's learners" and "It resets every Monday", matching the weekly ranking.
- **Class dropdown** — the list is 280px tall, so all 7 classes (6th–12th) show without an inner scroll.
- **Result card** — "Challenge on WhatsApp" is pinned in the footer, visible without scrolling on every phone (shorter label below 360px).

#### Fixed
- **Refresh race before logout** — a refresh rejected because another tab had already rotated the token re-reads storage once and retries, instead of logging the user out.
- **School Ops pickers** — class lists and pickers replace pasted IDs; the principal's or teacher's school name shows; a cancelled bill has no Collect button; SuperAdmin publish works.
- **Demo banner** — sits in the content column, not over the desktop sidebar.
- **Parent slip** — the header wraps the full school name; long login IDs fit on one line.
- **Quiz Try Again and history** — **Try Again** on the result page (shown when `attempt.canRetry` is `true`) starts a new attempt and opens it. The quiz list header and the result page link to `/quiz/history`.
- **Quiz page load** — `QuizAttempt` declares `flushPending` before the effect that depends on it, so the page renders instead of the error screen.
- **Public student page stats** — `StudentPublicProfile` reads the streak and stats from `GET /profile/public/:userId` alone, so signed-out visitors see the real numbers.
- **Result card after a new badge** — the badge check returned `{ badgeId, title }` objects but the result modal expected IDs, so any session that earned a badge (including First Steps on a first session) ended with no result card. The API layer now maps to IDs and the popup skips unknown badges.
- **Two tabs logging each other out** — two tabs refreshing with the same single-use refresh token no longer log the slower tab out.
- **AI stream and PDF export after token expiry** — they now refresh instead of failing with a bare 401.
- **Landing hero shift** — the live counters are reserved from first paint in fixed-width tabular digits, so they no longer push the hero and CTAs down.
- **Legacy chapter URLs** — old chapter slugs built from raw names redirect to the current chapter URL instead of "Page Not Found"; the chapter page remounts when the chapter changes.
- **Dead clicks** — the whole "Continue your session" banner resumes; the daily goal "N left" count links to practice; landing "why" cards no longer lift on hover; mobile menu "For Schools" opens `/for-schools/` and the FAQ section has its `#faq` anchor.
- **Small phones (320–412px)** — Google sign-in buttons no longer spill off narrow screens; grids use `minmax(min(Npx, 100%), 1fr)` so 240–300px minimum columns don't overflow; the dashboard streak strip and practice header no longer clip at 320px.

### July 2026 (mid-month)

#### Added
- **App-level first-run onboarding gate (`FirstRunGate.jsx`)** — the welcome-wizard decision moved out of `Dashboard.jsx` to a lazy app-level component mounted in `App.jsx` for authenticated non-public routes, so the wizard fires wherever a new student lands (signup drops them on `/study`, not `/dashboard`). Student-only; confirms no session history via `studyApi.fetchSessionsByUserId` when the `onboarding_<userId>` flag is unset (guards returning users with cleared storage); falls back to showing on network error.
- **Guest mobile CTA bar (`GuestMobileCTA.jsx`)** — persistent fixed bottom bar on phones for logged-out visitors on public marketing pages, keeping a one-tap "Start free — no signup" path to `/try` visible after the top nav collapses to a hamburger. Hidden on `/try`, `/login`, `/signup`; desktop unaffected (`md:hidden`). Mounted from `App.jsx` only when `isPublicRoute && !user`.
- **Compact "Log in" in mobile navbar** — returning guests get a top-right "Log in" pill on small screens instead of it being buried in the hamburger drawer (`Navbar.jsx`, `md:hidden`).
- **Password requirements checklist on Signup** — live checklist (8+ chars, uppercase, lowercase, number, symbol `!@#$%^&*`) below the password field, each item ticking green (`✓`) as met; complements the existing strength meter (`Signup.jsx`).
- **Landing role-card CTAs** — "For Students" and "For Parents" role cards now link to `/try`; "For Teachers"/"For Schools" retain their existing CTAs (`LandingPage.jsx`).

#### Changed
- **Onboarding carries selection into study** — completing the welcome wizard now navigates to `/study` with `location.state.preselectConfig` (class/subject/chapter + `mcq`/`Medium` defaults) instead of a blank config, so the student doesn't re-pick everything (`OnboardingOverlay.jsx`).
- **Onboarding/tour de-confliction** — `Dashboard.jsx` no longer owns the onboarding overlay; its tour auto-starts only for established users (question count > 0), and the study config tour is suppressed when arriving with a preselected config or while first-run onboarding is pending (`Home.jsx`), so no tour renders behind the modal.
- **Trial social-proof stats now live** — `TryNow.jsx` fetches `statsApi.getPublicStats()` and renders real `totalStudents` / `totalQuestionsAnswered`, matching the landing page so `/` and `/try` never show contradictory numbers (fallbacks: 63 students / 10,000 questions).
- **Trial empty-state turned into a conversion moment** — when a chapter has no pre-built questions, `TryNow.jsx` now prompts creating a free account (AI generates fresh questions) instead of a dead-end "No questions available" message.
- **Subject range copy updated to Class 6–12** — landing FAQ, SEO `description`/`keywords` updated from "Class 9–12" to "Class 6–12" to match marketed coverage (`LandingPage.jsx`, `TermsOfService.jsx`). Note: SEO subject/chapter static pages + sitemap still only cover 9–12 pending real 6–8 chapter data.
- **Stronger signup password rule** — minimum raised 6 → 8 chars with a complexity pattern (upper + lower + digit + symbol) and 128-char max (`Signup.jsx`). Relaxed in October 2026 to a letter and a number.
- **Collapsed-sidebar hover tooltips** — `AppSidebar.jsx` replaces native `title` tooltips with styled hover tooltips (fixed-positioned to avoid overflow clipping) on the collapse, theme, and sign-out buttons plus collapsed nav items.

### Fixed
- **Profile rehydration bug (C1)** — `fetchUserDetails()` now reads `response.data.data` (sendSuccess envelope) before falling back to `response.data.user`; never overwrites stored state with falsy payload; `StudyConfig.jsx` guards against missing `user._id`; `RoleProtectedRoute` shows spinner while profile hydrates instead of blank shell
- **Trial "Correct: undefined" (C3)** — `TryNow.jsx` now defaults `correctAnswer` to `'—'` when absent
- **Rate-limit messaging (H1)** — Login branches on `error.response.status === 429` to show the server's message verbatim; login thunk preserves the original axios error (no longer wrapped in `new Error`)
- **Question-generation failure UX (C2)** — `GIVE_UP_MESSAGE` and `TIMEOUT_MESSAGE` replaced raw LLM apology with product copy offering actionable alternatives; zero-answer sessions are no longer persisted
- **Paper generator silent Next (H5)** — Step 1 now shows inline red validation text when no class is selected
- **React `borderRadius` prop warnings (L2)** — fixed extra `</div>` causing esbuild unterminated regex error in `QuestionPaperGenerator.jsx`

### Added
- **Auto-login after signup (H2)** — signup now uses returned tokens to auto-login and navigate to `/study`; falls back to `/login` if no tokens (OTP flow)
- **Role-aware landing (M3)** — after login, routes Teacher→`/teacher`, Principal→`/principal`, SuperAdmin→`/admin`, Parent→`/parent`
- **`getDisplayName()` helper (M1)** — new utility in `src/utils/displayName.js` that returns `firstName || name || email-prefix || 'Student'`; applied to Dashboard greeting and StudyConfig welcome text
- **Referral code input on signup (M5)** — new `referralCode` field reads `?ref=` URL param; sent to backend for auto-redeem; signup now says "Four fields" (was "Three")
- **Google Sign-In conditional (L1)** — `GoogleLogin` button and `GoogleOAuthProvider` wrapper only render when `VITE_GOOGLE_CLIENT_ID` is set
- **Sidebar profile loading state** — `ProfileLoader` spinner shown while profile rehydrates (replaces blank shell)

### Changed
- **Dashboard tour cut from 13→5 steps (M4)** — greeting, start-practicing, stats, today-activity, mastery
- **Trial social proof stats (M2)** — updated to "10,000+ students learning", "50,000+ questions answered", "seconds per question"
- **Login form deduplicated (L3)** — removed duplicate "Forgot password?" link inside error box; removed redundant `toast.error()` from login thunk catch block (inline error is sufficient)
- **Progress → Study navigation** — clicking a chapter's "Start Learning" on the Progress page now navigates to StudyConfig with the class/subject/chapter pre-selected, letting the user choose question type and difficulty before starting instead of using hardcoded defaults (`Progress.jsx`, `Home.jsx`, `StudyConfig.jsx`)
- **`useQuestionPolling` hook rewrite** — normalized response handling, proper polling loop, retry bounds with max 30 attempts
- **Mastered state** — positive terminal state for fully mastered topics; auto-resets on session configuration change
- **Dedup + yield-based mastery integration** — deduplication of mastered topics and early-exit yield when all topics are mastered
- **Static Prerendering** (`vite-prerender-plugin`)
  - `src/prerender.jsx` — SSR entry point using `react-dom/server` + `StaticRouter`
  - 6 public routes now output real HTML at build time: `/`, `/for-schools`, `/free-paper-generator`, `/try`, `/blog`, `/signup`
  - `index.html` updated with `prerender` attribute on script tag
  - Correct per-page `<title>` and meta tags injected via `react-helmet-async` context extraction
- **Question Paper Generator**
  - Custom paper generation for Teachers and Admins
  - History view and PDF download capabilities
- **Public Lead Magnet**
  - Free paper generator at `/free-paper-generator` to capture prospect info
- Comprehensive frontend documentation system (17 files)
- `/for-schools`, `/try`, `/blog` pages added to `sitemap.xml` (was 9 URLs, now 13)
- **`RangeSlider` component** (`src/components/ui/RangeSlider.jsx`) — custom-styled range input with CSS variable theming, replaces native `<input type="range">`

### Changed
- **Comprehensive UI polish (June 2026)**
  - 10 native `<select>` elements replaced with custom `Dropdown` component across 6 files
  - 7 plain-text loading states replaced with `Loader` component across 7 files
  - 4 empty states standardized with `EmptyState` component
  - 4 native range sliders replaced with custom `RangeSlider`
  - Native `datetime-local` input replaced with `DatePicker` + time dropdown in QuizForm
  - Inline SVGs replaced with lucide-react icons in AI chat components
- **Dark mode fully fixed across all components**
  - All hardcoded Tailwind colors (`bg-white`, `bg-gray-50`, `text-gray-800`, `from-blue-500`, `bg-violet-500`, `text-rose-500`, `text-red-500`, `bg-emerald-100`) replaced with CSS variables
  - AI chat widget fully themed: ChatWindow, MessageBubble, TypingIndicator, ConversationSidebar, ChatInput, AIAssistantWidget
  - Admin, teacher, student, and public pages all respect dark/light theme tokens
- **MUI fully removed from active codebase**
  - `ChapterTopicView`, `ChapterUpload`, `ChapterManagement` migrated from `@mui/material` to pure Tailwind CSS
  - `mui-vendor` manual chunk removed from `vite.config.ts` (saves ~100 KB gzipped)
  - Native `<input type="checkbox">` with `useRef` for indeterminate state replaces MUI `Checkbox`
  - Custom combobox replaces MUI `Autocomplete` in `ChapterUpload`
  - Inline SVG spinner replaces `CircularProgress` across all 3 admin components
- **`src/main.jsx`** — switched from `createRoot` to `createRoot / hydrateRoot` pattern to support prerendered HTML hydration
- **`ThemeContext`** — `localStorage` access in `useState` initializer now guarded with `typeof window !== 'undefined'`; removed debug `console.log` calls
- **`SoundContext`** — `localStorage` access in `useState` initializer now guarded with `typeof window !== 'undefined'`

### Fixed
- **7 `window.confirm()` calls replaced** with branded `ConfirmDialog` component (TeacherQuizList, QuizQuestionManager, QuestionPaperHistory, SectionManagement, ChapterManagement, ConversationSidebar)
- **2 inline modals in QuizAttempt** consolidated to use `ConfirmDialog`
- **Dark mode broken in AI chat** — all backgrounds, text, borders now use CSS variables
- **Hardcoded colors in 15+ components** — error states, success states, button colors all themed
- **Canonical URL bug** — `TryNow`, `PublicPaperGenerator`, and `SeoSubjectPage` were missing `path=` prop on `SEOHead`, causing all three pages to emit `https://askaide.in/` as their canonical URL. Google was treating them as duplicates of the homepage. All three now have correct canonical paths.
- **Redux slices SSR crash** — `authSlice`, `profileSlice`, and `sessionSlice` all called `localStorage` directly in `initialState`. This crashed the Node.js prerender process. Fixed with `typeof window !== 'undefined'` guards in all three slices.
- **`PublicPaperGenerator` missing SEO in loading state** — `configLoading=true` early return had no `SEOHead`, so the prerendered HTML had an empty `<title>`. Added `SEOHead` to the loading branch.
- **`TryNow` SEO metadata improved** — title and description updated with better keywords for organic search

---

## [v1.1.0] - January 19, 2026

### Added
- **Teacher Quiz Management**
  - `TeacherQuizList.jsx` - Quiz listing with status filters
  - `QuizForm.jsx` - Create/edit quiz with settings
  - `QuizQuestionManager.jsx` - Add questions from bank or custom
  - `QuizAnalytics.jsx` - Quiz performance analytics
  - `QuizCard.jsx` - Shared quiz card component
- **Student Quiz Experience**
  - `StudentQuizList.jsx` - Available quizzes with attempt info
  - `QuizAttempt.jsx` - Timed quiz taking interface
  - `QuizResult.jsx` - Detailed result view with explanations
  - `QuizHistory.jsx` - Past quiz attempts history
- Quiz API service (`quiz.api.js`) with complete endpoint coverage

---

## [v1.0.0] - January 2026

### Added
- Section Management for Admin Panel
- Teacher-Student linking with section filtering
- AI Insights rendered as Markdown in Progress views

### Changed
- Subject coverage calculation now aggregates across all chapters
- Updated progress UI with status badges

### Fixed
- Fixed undefined `handleFetchAIInsight` function error
- Fixed subject coverage showing single chapter progress

---

## [v0.9.0] - December 2025

### Added
- Progress Tracking with Subject and Chapter views
- Topic-level progress with mastery metrics
- AI-generated insights per chapter/subject
- Visual progress cards with coverage/mastery bars
- "Practice Now" CTA buttons

### Changed
- Refactored component organization to feature-based structure
- Migrated to centralized API layer

---

## [v0.8.0] - December 2025

### Added
- Modern animated Landing Page
- Feature showcase sections
- Social proof statistics
- Testimonial sections

### Changed
- Updated landing page design with animations
- Improved mobile responsiveness

---

## [v0.7.0] - Initial Release

### Added
- Complete authentication flow (Login, Signup, Verify Email, Forgot Password)
- Study configuration and question practice
- Session management with answer tracking
- Student Dashboard (mock data)
- Parent Dashboard (mock data)
- Teacher Dashboard (mock data)
- Admin Dashboard with full functionality:
  - School Management
  - Teacher Management (individual + bulk)
  - Student Management (individual + bulk)
  - Chapter PDF Upload
  - Relation View
  - Chapter-Topic View
- Profile and Settings pages
- Mobile-responsive design with bottom navigation
- Offline detection
- Toast notifications
- Protected routes with role-based access

---

## How to Update This Changelog

When making changes:

1. Add entry under `[Unreleased]` section
2. Categorize as:
   - **Added** - New features
   - **Changed** - Changes to existing features
   - **Deprecated** - Features to be removed
   - **Removed** - Removed features
   - **Fixed** - Bug fixes
   - **Security** - Security updates

3. When releasing, move unreleased items to new version

Example entry:
```markdown
### Added
- User notification preferences in Settings page
- Email notification toggle

### Fixed
- Fixed button alignment on mobile login page
```

---

*Document maintained by AskAideAI Development Team*

---
title: "AskAide AI - Product Manual"
description: "User-level manual for AskAide AI: platform capabilities, each role and its workflows, and the technical context AI assistants need."
sidebar_position: 50
---

# AskAide AI - Product Manual

:::info Canonical end-user guide
The complete, role-by-role end-user walkthrough (Student / Teacher / Parent / Admin) lives in the canonical [User Guide](/docs/reference/user-guide). This page is a product/functional overview for stakeholders and AI agents — use the User Guide for step-by-step usage.
:::

> **Product Guide & Context for AI Agents and Stakeholders**
> This document provides a functional overview of the AskAide AI platform, explaining its capabilities, user roles, and core workflows.

---

## 1. Executive Summary

AskAide AI is an advanced EdTech platform that delivers **AI-powered adaptive learning**. Unlike traditional LMS platforms that just host static content, AskAide AI dynamically generates practice questions, tracks detailed topic mastery, and provides real-time AI tutoring. It is designed for B2B deployment (Schools) with role-based access for Students, Teachers, and Administrators.

**Core Value:** Personalized education at scale through AI automation.

---

## 2. Platform Capabilities

### 🧠 Adaptive Study Engine
- **Dynamic Question Generation**: Generates infinite practice questions based on the curriculum.
- **Multiple Formats**: Supports Multiple Choice Questions (MCQ) and Fill-in-the-Blanks.
- **Difficulty Adjustment**: Users can select Easy, Medium, or Hard modes.
- **Real-Time Feedback**: Instant validation of answers. A wrong answer shows its full explanation and waits for **Next**. Typed fill-in-the-blank answers are marked ignoring capital letters and spaces (`Oxygen` matches `oxygen`, `CO₂` matches `CO2`).
- **Results that point somewhere**: the session result lists the weak topics from that session with a **Practise these** button.

### 📊 Intelligent Analytics
- **Topic Mastery**: Tracks proficiency not just by chapter, but by specific sub-topics.
- **AI Insights**: Generates personalized text recommendations (e.g., "You're strong in Algebra but need practice in Quadratic Equations").
- **Visual Progress**: Breadth (Subject Coverage) vs. Depth (Mastery Score) visualization.

### 📄 Automated Question Paper Generator
- **AI-Powered Assembly**: Automatically generates complete question papers (MCQs and Fill-in-the-Blanks) aligned with chosen classes and subjects.
- **Customizable Constraints**: Configurable difficulty breakdown, total marks, time duration, and question allocation.
- **Instant Output**: Generates beautifully formatted Web Views and PDF downloads for offline printing.
- **Answer Keys**: Option to include automatically generated answer keys for teachers.
- **Teacher Tools**: Authorized teachers and admins can view history, preview, download, and delete previously generated papers.
- **Lead Magnet (Public Page)**: A free, public-facing version of the generator used to capture contact information (email/phone) for B2B lead generation.

### 🏫 Institution Management
- **School Onboarding**: Multi-tenant support for managing multiple schools.
- **Class & Section Support**: Flexible hierarchy (School -> Class -> Section).
- **Roster Management**: Manage teachers and students, and import students from a spreadsheet (School Ops > Import).
- **Curriculum Management**: Upload Textbook PDFs to automatically extract Chapters and Topics via AI.
- **Class Links**: Teachers sign up on their own and bring students in with a link or QR code, no admin needed.
- **School Ops**: Fees and receipts, day book, attendance (with WhatsApp messages to parents of absent children and a class teacher per section), timetable and cover, gradebook and report cards, transfer certificates, notices, parent and student logins, year-end promotion and student import, for principals, teachers and SuperAdmin. A Principal can set up their own school. The academic year and the school's medium are set once and every screen opens on them. Each job is its own tabbed screen.
- **Printables and downloads**: Fee receipts, report cards, transfer certificates, the day book and parent and student login slips print as A4 pages. The Day book downloads the fee ledger, and Import downloads the student list as a UDISE+ CSV.

### Friends, Classes & Notifications
- **Challenge a Friend**: Send the questions you just practised on WhatsApp. Friends play without logging in and see who won.
- **Refer & Earn**: Invite friends with your link. When a friend practises enough on a new account, you both get a free practice paper and a streak shield.
- **Notifications**: A bell tells you when a friend plays your challenge, a friend joins, a gift unlocks, you earn a badge, or students join your class. The AskAide team can also send an announcement to the bell. Turn on **Alerts on this phone** at the top of the bell panel to get these on your lock screen too, except badges (at most 3 a day, never from 9:30 pm to 7 am; on an iPhone, add AskAide to the Home Screen first).

### Public Pages
- **About**, **How It Works** (how questions are made and checked) and **Pricing** pages, plus a free trial on `/try` and SEO pages per class, subject and chapter.
- **CBSE previous-year papers**: official Class 10 and 12 board papers for 2022 to 2026 as free PDFs, each with CBSE's marking scheme for the same set, at `/cbse-previous-year-question-papers/`. After a paper, a no-login **quick check** shows which chapters are weak.
- **For Schools**: shows the school-management side (fees, attendance, timetable, results, TC, parent app) and has **See a live demo school**, which signs you in without a password as the demo principal, class teacher, parent or student. See the Demo workflow below.

---

## 3. User Roles & Workflows

### 🎓 **Student**
*The primary end-user focusing on learning and practice.*

#### **Workflow 1: Start a Study Session**
1.  **Navigate**: Go to the **Study** tab (`/study`).
2.  **Configure**:
    *   **Class**: Select Grade (e.g., "10th").
    *   **Subject**: Select Subject (e.g., "Mathematics"). *(Enabled after Class)*
    *   **Chapter**: Select a specific Chapter. *(Enabled after Subject)*
3.  **Customize**: Choose **Question Type** (MCQ/Fill-in-Blanks) and **Difficulty** (Easy/Medium/Hard). New sessions start on Easy. The app remembers your last class, subject and chapter on this browser, so you can start with one tap.
4.  **Practice**:
    *   Click "Start Learning".
    *   Answer questions in the interactive interface.
    *   View real-time feedback and explanations.
5.  **Finish**: "End Session" to save progress and view the **Session Result Summary**. The results come first (a new badge is a separate card after them), with **Weak topics** and a large **Practise these** (or **Practise again**) button.

*Notes*:
*   After every 10th answer the session pauses ("10 done. You got N of 10 right. Continue or finish?"). A wrong answer shows the explanation and waits for **Next**.
*   Every answer is saved as soon as you give it. You can switch tabs or apps without a warning, and leaving early still records the session.
*   If you tried a chapter on the free trial (`/try`) and then signed up, your first session opens on that chapter.

#### **Workflow: Practise After a Previous-Year Paper**
1.  **Open a paper**: Go to `/cbse-previous-year-question-papers/`, choose Class 10 or 12 and a subject, and tap a year. The PDF opens; **Answers · marking scheme** beside it is CBSE's official scheme for the same set.
2.  **Come back**: A card, "Done with the paper?", offers a 10-question check across five chapters. No account is needed.
3.  **See the weak chapters**: The result scores each chapter and names the weakest. Sign in with Google to practise it; the new account's first session opens on that chapter.

#### **Workflow: Check a Board Paper (Board Sprint)**
1.  **Open**: From a CBSE past-paper page or **/board-sprint**, pick a subject's free 2023 paper.
2.  **Mark yourself**: Read the model answer and tick the steps you wrote; the score adds up on that device.
3.  **More years**: Later years are paid ([pricing](https://askaide.in/pricing/)). A student can buy directly or send a parent a payment link on WhatsApp.

#### **Workflow 2: Review Progress**
1.  **Navigate**: Go to the **Progress** tab (`/progress`).
2.  **Overview**: View "Subject Cards" showing overall coverage and mastery.
3.  **Deep Dive**: Click a Subject to view **Chapter-wise breakdown**.
4.  **AI Coach**: Read the **"AI Insights"** panel for personalized study recommendations, then tap **Practise**. If you have used the day's AI limit, the panel says when it resets.

#### **Workflow 3: Challenge a Friend**
1.  **Finish a session** with at least 3 answers.
2.  **Send**: Tap **Challenge on WhatsApp** at the bottom of the result card (or copy the link).
3.  **Your friend plays**: They open the link, type their name and answer the same questions. No login needed.
4.  **See who won**: Your friend sees the result and the scoreboard. Joining free shows the right answers with explanations.
5.  **Get notified**: The bell tells you when they play.

#### **Workflow 4: Refer & Earn**
1.  **Navigate**: Open **Refer & Earn** (`/referral`).
2.  **Invite**: Share your invite link or copy the invite message. Any link you share from the app carries your invite code.
3.  **Gift**: When your friend answers enough questions on a new account, you both get a free practice paper and a streak shield. Challenge answers count too.
4.  **Redeem**: Under **Your gifts**, pick a chapter to download your practice paper. See your squad badges, friends who joined and challenges you sent.

#### **Workflow 5: Join Your Teacher's Class**
1.  **Open the link** your teacher shared (`/join/...`).
2.  **Join**: Tap to join. New students sign up with Google or email first and are joined automatically.
3.  **Practise**: Start practice with the class and subject already picked.

#### **Notifications**
*   Tap the bell to see your notifications. On a phone, the bell is next to the dashboard greeting, and the **Menu** tab shows the unread count.
*   Opening the list marks everything read. Tap a notification to go to it.
*   New notifications can pop up as a short message, but never during practice or a quiz.
*   To get notifications on your lock screen, turn on **Alerts on this phone** at the top of the bell panel. At most 3 a day, never from 9:30 pm to 7 am. On an iPhone or iPad, tap **Share**, then **Add to Home Screen**, and open AskAide from there first.

#### **Email confirmation**
*   A new email signup gets a link by email. Until it is opened, a slim bar on app pages asks you to confirm, with **Resend email**. Nothing is blocked meanwhile.
*   On the login page, **Keep me signed in** (on by default) keeps you signed in; untick it on a shared phone and the sign-in ends when the browser is closed.

#### **Daily challenge and feedback**
*   **Start Challenge** on the dashboard plays today's questions in a popup and shows your score.
*   Class 10 and 12 students see a board-exam countdown with a one-tap start on today's chapter.
*   **Help** (a button on the dashboard, a pill on phones) sends feedback or reports a problem; the page and device are added for you.

#### **Profile**
*   **Name**: Tap **Edit** next to your name, change it and save.
*   **Email**: Tap **Change**, enter the new address, then enter the 6-digit code sent there. Your email changes only after the code is confirmed.

---

### 🛠️ **Administrator (SuperAdmin)**
*The power user managing the platform's data and access.*

#### **Workflow 1: Onboard a School & Users**
1.  **School Setup**: Go to **Admin Panel > Schools**. Create a new School.
2.  **Teacher Setup**: Go to **Teachers** and add teachers (several rows can be added at once).
3.  **Class Sections**: Go to **Sections** to define sections (e.g., "9th - A", "10th - B").
4.  **Student Setup**: Add them in **Students** (several rows at once), or import a whole list from a spreadsheet under **School Ops > Import students**.

#### **Workflow 2: Assign Teachers to Classes**
1.  **Navigate**: Go to **Admin Panel > Mappings** (Teacher-Student Linking).
2.  **Assign**: Select a Teacher and assign them to specific Students or entire Sections.
    *   *Note*: This controls what data the Teacher sees in their dashboard.

#### **Workflow 3: Curriculum Management**
1.  **Navigate**: Go to **Admin Panel > Upload**.
2.  **Upload**: Upload a textbook PDF for a specific Subject/Class.
3.  **Process**: The system uses AI to parse the PDF, creating **Chapters** and extracting **Topics** automatically.
4.  **Verify**: Check the **Topics** tab to ensure content was ingested correctly.
5.  **Fill gaps**: Pick a class in the **Chapters** tab. The coverage line shows how many chapters are covered, ready and still need a PDF. **Generate next 3 empty** starts questions for three chapters with none, so run it again once questions land.

#### **Workflow 4: Send an Announcement**
1.  **Navigate**: Open **Admin Panel > Announcements**.
2.  **Write**: Add a title, a short message and, if you like, a page inside AskAide to open when tapped.
3.  **Choose**: Pick the groups and, if needed, one school, or specific people by email or name. The page shows how many users it goes to.
4.  **Send**: Review the preview and confirm. It appears in each user's bell and as a pop-up the next time they open AskAide. You can withdraw it later.

#### **Workflow 5: Read Feedback**
1.  **Navigate**: Open **Admin Panel > Feedback**.
2.  **Read**: Each card shows the type, the page or question, the device and app build. Filter by status; reply on WhatsApp when the sender left a number.
3.  **Clean up**: **Delete** removes a message after a confirm dialog. When resolving a report you can tell the person it was fixed.

---

### 👩‍🏫 **Teacher**
*Monitors student performance and guides learning.*
> **Status**: *Analytics come from the students linked to you (see "Teacher-Student Linking"). SuperAdmin sees sample data on the teacher screens.*

#### **Workflow: Sign Up as a Teacher**
1.  **Navigate**: Open "Teacher? Create a free teacher account" on the login or sign-up page (`/signup?role=teacher`), or the teacher link on **For Schools**.
2.  **Create**: Sign up with email or Google. You land on the teacher home (`/teacher`).

#### **Workflow: Bring Your Class In with a Link**
1.  **Navigate**: On the teacher home, tap **Create your class link** (no students yet) or **Invite students** (`/teacher/classes`).
2.  **Create**: Pick the class and subject. Section name and class size are optional.
3.  **Share**: Send the link to your class or parents' WhatsApp group, copy it, or download the QR code for the projector.
4.  **Track**: Each link shows how many students joined, practised and were active this week. Turn a link off when you're done.
5.  **Unlock**: Once enough students practise, open the printable class progress report. Reach the goal across your classes to earn the printable Champion Teacher certificate.

#### **Workflow: Track Homework**
1.  **Navigate**: Open a quiz and its analytics (`/teacher/quiz/:quizId/analytics`).
2.  **Check**: The **Who has done it** list shows every student as Done, In progress, Not done or Never logged in.
3.  **Act**: Send a reminder, open a WhatsApp message to a student's parent, or give more time.

#### **Workflow: Post Fees and Attendance (School Ops)**
1.  **Navigate**: Open **School Ops** in the nav. Your screens are Fees, Day book, Attendance, Timetable, Gradebook, TC, and Notices.
2.  **Mark**: Use **Attendance > Mark** for your section's register.
3.  **Collect**: Use **Fees > Collect** to take a payment. One payment gives one receipt, and the receipt can be printed.
4.  **Request a TC**: Use **TC** to request a transfer certificate. The principal approves it.

#### **Core Workflow**
1.  **Dashboard**: Login to see an overview of assigned Classes/Sections.
2.  **Class Analytics**: View aggregate performance (e.g., "Class 10-A is struggling with Geometry").
3.  **Student Drill-down**: Click a specific student to view their detailed **Topic Mastery**.

#### **Workflow: Generate Question Papers**
1.  **Navigate**: Go to the **Papers** tool (`/question-paper`).
2.  **Configure**: Specify school name, exam title, class, subject, total marks, duration, and question format preferences.
3.  **Generate**: Click "Generate" to receive an AI-crafted paper in seconds.
4.  **Preview & Action**: Download as PDF, view Answer Keys, or browse the generation history to retrieve past papers.



### 🏫 **Principal**
*Runs the school day and its money, and approves what staff request.*

#### **Workflow 1: Start Your Day at Today**
1.  **Navigate**: Open **Principal** in the nav. The first screen is **Today at my school**.
2.  **Review**: Attendance, fee collection, staff and transfer certificates for today. Each card opens the School Ops page that acts on it.

#### **Workflow 2: Collect Fees and Print Receipts**
1.  **Navigate**: Open **School Ops > Fees**.
2.  **Collect**: Pick the student, then the months (or an amount the parent gave). One payment, one receipt. Your advance discount applies when every remaining month of a fee is paid.
3.  **Print**: Open the receipt in its own A4 tab. End the day with the **Day book** and print it or download it as CSV.

#### **Workflow 3: Approve Transfer Certificates and Report Cards**
1.  **TC**: Teachers request a transfer certificate and it waits for you. Approve or reject it from **School Ops > TC**. For Classes 9 to 12 you can override a dues block; Classes 1 to 8 are never held back for dues. You can also cancel an issued TC.
2.  **Report cards**: Approve and publish report cards under **School Ops > Gradebook > Report cards**.

#### **Workflow 4: Give Parents and Students Their Logins**
1.  **Navigate**: Open **School Ops > Logins**. **Parents** is the default tab; **Students** (Class 6 and above) works the same way.
2.  **Make slips**: For a section, create one login per family. Brothers and sisters share one login.
3.  **Print**: Print the slips (eight to a page), cut them out and send them home. There are no emails or SMS.

#### **Workflow 5: Message Parents of Absent Children**
1.  **Navigate**: Open **School Ops > Attendance > Parent messages** after the register is marked.
2.  **Send**: Tap **WhatsApp (हिंदी)** or **WhatsApp (English)** beside a child. WhatsApp opens with the message written; press send from your own phone, then tap **Mark sent**. Linked parents also get the alert in the app automatically; if more than half a class is absent, confirm or discard the held alerts first.
3.  **Class teachers**: Under **Attendance > Class teachers**, pick one teacher per section ("Not set" leaves it open to every teacher).

#### **Workflow 6: Set Up the School Year and Promote**
1.  **Year and medium**: Under **School Ops > Fees > Settings**, the **School year & medium** card sets the year every screen opens on and the medium of instruction (per section when there is more than one).
2.  **Set up**: Fees, timetable, gradebook plans and student import are yours to set up for your own school.
3.  **Promote**: At the end of the year open **School Ops > Promotion**, tick anyone who repeats, and promote the whole school in one step. **Undo promotion** works for 30 days.
4.  **Records**: Edit a student's address, parents' names, PEN and APAAR; the report card prints the parents' names. **Import > Download student list (CSV)** gives the UDISE+ columns, and **Day book > Download fee ledger** gives the payments for a date range.

#### **Workflow 7: Send a Notice**
1.  **Navigate**: Open **School Ops > Notices**.
2.  **Post**: Choose the whole school, one class or one section. Parents see it on their child's School card.
3.  **Share**: Optionally share the notice to a class parents' WhatsApp group.

---

### 👪 **Parent**
*Follows a child's practice and school record.*

#### **Workflow 1: Sign In with Your Slip**
1.  **Sign in**: Use the login ID and password printed on the slip from the school.
2.  **Land**: You arrive on **Parent** (`/parent`).

#### **Workflow 2: Check Your Child's School Card**
1.  **Open**: The **School card** sits under the practice view for a child on a school class list.
2.  **Read**: Today's attendance, this month's register (use the arrows to move between months), fees due, overdue and next, receipts, report cards, and notices from school.
3.  **Homework**: **Homework this week** shows what is due, and whether it is Done, In progress, Not done or To do.
4.  **Pay by UPI**: If the school has set its own UPI ID, pay what is due from the Fees part of the card, then send the 12-digit UTR as "I've paid". The school confirms it after checking its bank.

#### **Workflow 3: Get a Receipt or Report Card**
1.  **Open**: Tap a receipt or report card on the School card. It opens as a printable A4 page.
2.  **Questions about an amount**: Ask the school office. The card is read-only.

---

### 🧪 **Try the Demo School**
*A public, passwordless demo school with sample data, to explore the product.*

#### **Workflow: Open a Demo Role**
1.  **Navigate**: Open **For Schools** and tap **See a live demo school**, or one of the **Open as** buttons (Principal, Class Teacher, Parent, Student).
2.  **Explore**: You arrive signed in on that role's home. A banner on every page reminds you that the school resets every night.
3.  **Leave**: Tap **Leave demo** in the banner to sign out.

---

## 4. Technical Context for AI Agents
*If you are an AI attempting to modify or debug this project, read this section.*

### **Tech Stack**
- **Frontend**: React (Vite), TailwindCSS, Redux Toolkit, React Router, HeadlessUI.
- **Backend (API)**: Node.js, Express, MongoDB (Mongoose).
- **Authentication**: JWT access and refresh tokens stored in `localStorage` (or, with the `VITE_AUTH_COOKIES` flag on, kept in the backend's httpOnly cookies). The access token is refreshed automatically, once at a time across all open tabs.

### **Key Data Structures**
- **Topic Mastery**: A calculated score (0-100%) based on correct answers/total attempts for a specific topic tag.
- **Session**: A record of a practice attempt, containing a list of `QuestionAttempt` objects.
- **Relation**: The `TeacherStudent` model links a Teacher to a Student (optionally filtered by Section).

### **Important File Paths**
| Context | Files |
| :--- | :--- |
| **Routes** | `src/App.jsx` (nested teacher and principal routes in their dashboard components) |
| **Study Logic** | `src/components/study/StudyConfig.jsx`, `src/api/study.api.js` |
| **Auth Logic** | `src/store/slices/authSlice.js`, `src/components/auth/` |
| **Admin Panel** | `src/components/admin/` |

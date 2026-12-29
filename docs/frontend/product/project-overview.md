---
title: "AskAideAI - Project Overview"
description: "Project overview of the frontend: technology stack, architecture, key features, API integration patterns, and the current state."
sidebar_position: 90
---

# AskAideAI - Project Overview

> **EdTech Platform for AI-Powered Adaptive Learning**
> Last Updated: December 6, 2026

---

## 1. Introduction

AskAideAI is a **MERN stack** (MongoDB, Express, React, Node.js) based EdTech platform designed to revolutionize how students practice and learn. The platform leverages AI-powered question generation, and comprehensive analytics to deliver personalized education at scale.

### 🎯 Core Value Proposition
- **AI-Powered Practice**: Dynamically generated questions based on curriculum and student level
- **Practice at your level**: The student picks Easy, Medium or Hard (difficulty does not yet adjust itself)
- **Comprehensive Analytics**: Detailed progress tracking for students, parents, and teachers
- **School Integration**: B2B model supporting multiple schools with centralized management

---

## 2. Technology Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React (Vite)** | UI Framework with fast HMR |
| **TailwindCSS** | Utility-first styling, with CSS variables for themes |
| **HeadlessUI** | Accessible dropdowns (Listbox) |
| **Redux Toolkit** | Centralized state management |
| **React Router DOM** | Client-side routing |
| **Axios** | HTTP client with interceptors |
| **React Hook Form** | Form handling and validation (`register` rules) |
| **Lucide React** | Icon library |
| **react-hot-toast** | Toast notifications |

### Backend (Inferred)
| Technology | Purpose |
|------------|---------|
| **Node.js + Express** | API server |
| **MongoDB (Mongoose)** | Database with ODM |
| **JWT + Bcrypt** | Authentication & password hashing |
| **Transactional email** | Sign-up confirmation, password reset and email-change codes |
| **External AI Service** | Question generation & insights |

---

## 3. Project Architecture

### Directory Structure
```
src/
├── api/                    # Centralized API layer
│   ├── axios.js           # Shared axios instance with interceptors
│   ├── endpoints.js       # API endpoint constants
│   ├── auth.api.js        # Authentication operations
│   ├── study.api.js       # Study/session operations
│   ├── admin.api.js       # Admin panel operations
│   ├── challenge.api.js   # Challenge a friend
│   ├── referral.api.js    # Refer & Earn
│   ├── teacherClass.api.js # Teacher class links
│   ├── notification.api.js # Notification bell
│   ├── boardSprint.api.js # Board Sprint papers and payment
│   ├── ...                # 21 *.api.js modules in all
│   └── index.js           # Barrel export
│
├── components/
│   ├── auth/              # Authentication components
│   │   ├── Login.jsx
│   │   ├── Signup.jsx
│   │   ├── FitGoogleLogin.jsx
│   │   ├── ConfirmEmail.jsx / EmailVerifyBanner.jsx
│   │   ├── ForgotPassword.jsx
│   │   ├── UpdatePassword.jsx
│   │   ├── ProtectedRoute.jsx
│   │   └── RoleProtectedRoute.jsx
│   │
│   ├── study/             # Core practice experience
│   │   ├── Home.jsx       # Main study interface
│   │   ├── StudyConfig.jsx
│   │   ├── QuestionPractice.jsx
│   │   ├── CurrentQuestion.jsx
│   │   ├── Sidebar.jsx
│   │   ├── SessionResultModal.jsx
│   │   └── UserAnswers.jsx
│   │
│   ├── dashboard/         # Role-based dashboards
│   │   ├── Dashboard.jsx           # Student dashboard
│   │   ├── ParentDashboard.jsx
│   │   ├── TeacherDashboard.jsx
│   │   ├── PrincipalDashboard.jsx
│   │   └── AdminDashboard.jsx      # Super admin panel
│   │
│   ├── admin/             # Admin panel modules
│   │   ├── SchoolManagement.jsx
│   │   ├── TeacherManagement.jsx
│   │   ├── StudentManagement.jsx
│   │   ├── LinkManagement.jsx
│   │   ├── ChapterUpload.jsx
│   │   ├── RelationView.jsx
│   │   └── ChapterTopicView.jsx
│   │
│   ├── progress/          # Progress tracking views
│   │   ├── SubjectSummary.jsx
│   │   ├── ChapterList.jsx
│   │   └── ChapterDetailView.jsx
│   │
│   ├── pages/             # Route pages
│   │   ├── LandingPage.jsx
│   │   ├── Profile.jsx
│   │   ├── Settings.jsx
│   │   ├── Progress.jsx
│   │   ├── ReferralPage.jsx
│   │   ├── ChallengePlay.jsx / ChallengeResults.jsx
│   │   ├── JoinClass.jsx
│   │   ├── info/          # About, Pricing, How it works
│   │   ├── PyqPage.jsx    # CBSE previous-year papers (index, class, subject)
│   │   └── FeedbackForm.jsx
│   │
│   ├── board-sprint/      # Board Sprint answers, buy card, parent pay
│   ├── teacher/           # Teacher analytics, class links, AI generator, quizzes
│   ├── school-ops/        # Fees, attendance, timetable, gradebook, TC, notices, logins, promotion, import, print pages
│   ├── ui/                # Shared components (Button, Field, Modal, Tabs, ...)
│   ├── notifications/     # NotificationBell, NotificationCenter, NotificationToaster
│   ├── profile/           # NameEditor, EmailChanger
│   │
│   ├── layout/            # Layout components
│   │   ├── Navbar.jsx
│   │   ├── AppSidebar.jsx
│   │   ├── MobileMenu.jsx
│   │   └── BottomNav.jsx
│   │
│   └── common/            # Shared components
│       └── (reusable UI components)
│
├── store/                 # Redux store
│   └── slices/
│       ├── authSlice.js
│       ├── profileSlice.js
│       ├── sessionSlice.js
│       └── aiAgentSlice.js
│
├── hooks/                 # Custom React hooks (incl. useNotifications)
├── contexts/              # React contexts (Theme, Sound)
├── constants/             # App constants (badges, fonts)
├── utils/                 # Helpers (analytics, attribution, tryChoice, ...)
├── styles/                # tokens.css, components.css, themes/ (light, dark, notebook)
└── __tests__/             # Vitest files (177)
```

---

## 4. Key Features

### A. Authentication & User Management ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Email/Password Login | ✅ Done | Standard authentication with JWT; token refreshed once across tabs |
| Google Sign-In | ✅ Done | Login and sign-up with Google |
| Keep me signed in | ✅ Done | Unchecked, the sign-in ends when the browser closes |
| User Registration | ✅ Done | Sign up and get signed in straight away |
| Teacher Self-Signup | ✅ Done | `/signup?role=teacher` creates a teacher account |
| Forgot Password | ✅ Done | Email-based password reset |
| Profile Management | ✅ Done | Edit name, change email with a 6-digit code, display picture |
| Role-Based Access | ✅ Done | Student, Parent, Teacher, Principal, SuperAdmin |

### B. AI-Powered Study Experience ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Study Configuration | ✅ Done | Select Class, Subject, Chapter, Type, Difficulty |
| Dynamic Question Fetching | ✅ Done | Batch-based question loading |
| AI Question Generation | ✅ Done | Fallback to AI service when needed |
| Retry Logic | ✅ Done | Automatic retries on AI failures |
| Real-time Answer Feedback | ✅ Done | Correct/Incorrect with explanations |
| Session Management | ✅ Done | Full session lifecycle tracking |
| Answer Persistence | ✅ Done | Each answer saved as soon as it is given |
| First Session from `/try` | ✅ Done | Opens on the chapter the visitor tried before signing up |
| Session History | ✅ Done | View past sessions with answers |

### C. Progress Tracking & Analytics ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Subject Progress | ✅ Done | Coverage & mastery metrics per subject |
| Chapter Progress | ✅ Done | Detailed chapter-level breakdown |
| Topic Progress | ✅ Done | Granular topic-wise tracking |
| AI Insights | ✅ Done | AI-generated recommendations per subject/chapter |
| Visual Progress Cards | ✅ Done | Beautiful UI with status badges |
| CTA Integration | ✅ Done | "Practice Now" / "Start Practicing" buttons |

### D. Admin Panel ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| School Management | ✅ Done | CRUD operations for schools |
| Teacher Management | ✅ Done | Individual + bulk teacher creation |
| Student Management | ✅ Done | Individual + bulk student creation |
| Teacher-Student Linking | ✅ Done | Assign teachers to students |
| Chapter PDF Upload | ✅ Done | Upload PDFs for AI processing |
| Relation View | ✅ Done | Visualize school relationships |
| Chapter-Topic View | ✅ Done | See AI-processed chapters & topics |

### E. Role-Based Dashboards ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Student Dashboard | ✅ Done | Gamification elements (streaks, badges) |
| Parent Dashboard | ✅ Done | Student oversight (grades, activities) |
| Teacher Dashboard | ✅ Done | Class analytics & student performance |
| Teacher Class Links | ✅ Done | Class link, WhatsApp share, QR code, join counts, printable report and certificate |
| Principal Dashboard | ✅ Done | School-scoped analytics |
| Admin Dashboard | ✅ Done | Full admin panel with all modules |

### F. Landing Page & Marketing ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Modern Landing Page | ✅ Done | Responsive, animated, conversion-focused |
| Feature Showcase | ✅ Done | AI, Analytics, School features highlighted |
| CTAs | ✅ Done | Trial, Demo, Sign Up flows |
| Social Proof | ✅ Done | Live statistics and trust elements |
| Company Pages | ✅ Done | About, Pricing, How it works |
| Exam Pages | ✅ Done | CBSE previous-year papers, sample papers, syllabus, date sheet, Board Sprint |

### G. User Experience ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Mobile Responsive | ✅ Done | Mobile-first design with bottom nav |
| Offline Detection | ✅ Done | Network status awareness |
| Loading States | ✅ Done | Shimmer loaders, spinners |
| Toast Notifications | ✅ Done | User feedback on actions |
| Settings Page | ✅ Done | App preferences |
| In-App Notifications | ✅ Done | Bell, panel and toast for signed-in users |
| Feedback Form | ✅ Done | User feedback collection |

### H. Quizzes & Assessments ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Quiz Management | ✅ Done | Teacher creation, reordering, and publishing |
| Quiz Attempts | ✅ Done | Time-limited student assessments |
| Results & Analytics | ✅ Done | Auto-grading and detailed results history |

### I. Lead Generation ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Public Paper Gen | ✅ Done | Free paper generation for leads |

### J. Sharing & Referral ✅ **Implemented**

| Feature | Status | Description |
|---------|--------|-------------|
| Challenge a Friend | ✅ Done | Same questions on WhatsApp, played without login, with a scoreboard |
| Refer & Earn | ✅ Done | Invite link; both people get a practice paper and a streak shield |
| Invite Attribution | ✅ Done | First-visit invite code and UTM tags sent with email and Google signup |

---

## 5. API Integration

### Unified API Layer (src/api/)
All API calls now flow through a centralized axios instance with:
- ✅ **Auth Interceptors**: Automatic token injection and refresh (one refresh at a time across tabs)
- ✅ **`authorizedFetch()`**: the same refresh for raw `fetch` calls (AI streaming, PDF download)
- ✅ **Base URL Config**: Uses `import.meta.env.VITE_API_URL`
- ✅ **Timeout Handling**: 30-second request timeout

### Key API Endpoints
| Module | Endpoint Pattern | Description |
|--------|------------------|-------------|
| Auth | `/authenticate/*` | Login, signup, Google, refresh, password reset |
| Study | `/study/configuration` | Get classes, subjects |
| Questions | `/questions/batch/chapter/:id/...` | Fetch question batches |
| Sessions | `/sessions` | Start, end, manage sessions |
| Progress | `/progress/user/:userId` | User progress data |
| Topic Progress | `/topic-progress/...` | Subject/chapter progress |
| AI Insights | `/topic-progress/ai-insights/...` | AI recommendations |
| Chapters | `/chapters/...` | Chapter CRUD with topics |
| Admin | `/school`, `/teacher`, `/student` | Admin operations |
| Challenges | `/challenges/*` | Challenge a friend |
| Referral | `/referral/*` | Refer & Earn |
| Teacher Classes | `/teacher-classes/*` | Class links and join page |
| Notifications | `/notifications/*` | Notification bell |

---

## 6. Current State Summary

### ✅ Completed (Production Ready)
1. Full authentication flow with email confirmation (a soft check that blocks nothing)
2. AI-powered question practice with retry logic
3. Comprehensive progress tracking with AI insights
4. Complete admin panel for school management
5. Modern, animated landing page
6. Feature-based component organization
7. Unified API layer with proper error handling

### ⚠️ Needs Improvement
1. SuperAdmin preview of teacher analytics still renders mock data (`src/mocks/teacherData.js`)
2. TypeScript migration (files are .jsx, not .tsx)
3. More comprehensive test coverage (177 Vitest files and 1,985 tests today, run in CI on every push)

### 📊 Technical Debt Addressed
- ✅ Env vars now use `import.meta.env` (Vite compatible)
- ✅ API layer consolidated into `src/api/`
- ✅ Components organized by feature
- ✅ Redux used for auth, profile, session state

---

## 7. User Roles & Permissions

| Role | Access Level | Key Features |
|------|--------------|--------------|
| **Student** | Default | Study, Progress, Dashboard, Profile |
| **Parent** | Elevated | + Parent Dashboard (student oversight) |
| **Teacher** | Elevated | + Teacher Dashboard (class analytics, class links, AI generator, quizzes, question papers) |
| **Principal** | Elevated | + Principal Dashboard (school-scoped analytics) and School Ops, including setting up their own school |
| **SuperAdmin** | Full | + Admin Panel (full system management) |

---

## 8. Deployment & Environment

### Environment Variables
```env
VITE_API_URL=http://localhost:4000/api/v1
```
Production is served from Cloudflare Pages and deployed by a GitHub Actions workflow; see the [Deployment Guide](../development/deployment.md).

### Build Commands
```bash
npm run dev      # Development server
npm run build    # Production build
npm run preview  # Preview production build
```

---

*Document maintained by AskAideAI Product Team*

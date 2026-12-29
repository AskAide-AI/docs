---
title: "Component Library"
description: "Tour of the reusable component library: UI primitives, notification, profile, and layout components, and how to share and compose them."
sidebar_position: 130
---

# Component Library

> Complete reference of all reusable components in the AskAideAI frontend.
> Last Updated: December 29, 2026

---

## Shared UI Library (`src/components/ui`)

New screens are built from one shared set of primitives, imported from `src/components/ui` (for example `import { Button, Field, Input, Select, Modal } from '../ui'`), instead of raw `<button>`, `<input>`, `<select>` or `<textarea>` elements with inline styles. Lint reports the raw elements as an error everywhere outside `components/ui`.

| Component | Use |
|-----------|-----|
| `Button`, `IconButton` | Buttons (`variant`, `size`, `loading`, `pressed` for toggle chips) |
| `Field`, `Input`, `Textarea`, `Select`, `NativeSelect`, `Checkbox`, `Radio`, `Switch`, `RangeSlider` | Form controls. `Field` adds the label, hint and error |
| `Modal` | Dialogs. `common/ConfirmDialog` and `ui/Dropdown` are thin wrappers over `Modal` and `Select`. See the props below |
| `Card`, `Badge`, `Tabs`, `Text`, `Spinner` | Layout and text |
| `NavItem` | Sidebar rows, menu rows, bottom tabs and navbar links (real links that still respect the leave-session guard) |
| `ChoiceCard`, `StepButton` | Answer options and question-grid squares. `ChoiceCard` can show a `correct` or `wrong` state with a tick or cross and a hidden label, so an answer never relies on colour alone |
| `QuestionText`, `ExplanationText` | Print a question or an answer explanation with `*italic*` and `**bold**` shown as emphasis (plain text in, React elements out, multiplication stars untouched, never HTML). Use `ExplanationText` for every explanation |

**`Modal` props worth knowing:** `title` is required (it is the dialog's accessible name); `size` (`sm` to `xl`); `dismiss` is `'all'` (default: Esc and a tap outside close it), `'escape'` (Esc only; a tap outside is ignored, used for the session results) or `'none'` (only its own buttons and the X); `titleHidden` keeps the title as the accessible name without drawing a heading row; `closeSize` (`'md'` draws a 44 px X); `bodyClassName` and `footerClassName` for layout. Focus stays trapped inside and the page behind is inert in every mode. On phones it is a bottom sheet.

A live gallery of every component and state is at `/ui-kit` (open on the dev server, SuperAdmin-only in production). The look of each component lives in one file, `src/styles/components.css`, as tokens a theme can override.

---

## UI Components

### Dropdown Component

**Location:** `/src/components/ui/Dropdown.jsx`

**Purpose:** Reusable dropdown/select component for form inputs. Built on the HeadlessUI Listbox. The open list is capped at 280px, tall enough to show all 7 classes (6th–12th) without an inner scroll.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| options | Array | Yes | - | Array of options `{value, label}` |
| value | any | Yes | - | Currently selected value |
| onChange | function | Yes | - | Receives the chosen option's key (`keyExtractor(option)`) |
| displayValue | function | No | name or label | Text shown for an option |
| keyExtractor | function | No | id or value | Key of an option |
| placeholder | string | No | 'Select an option' | Placeholder text |
| disabled | boolean | No | false | Disable the dropdown |
| label | string | No | undefined | Label text above dropdown |
| error | string | No | undefined | Error message to display |

**Usage Example:**
```jsx
import { Dropdown } from '@/components/ui/Dropdown';

<Dropdown
  label="Select Class"
  options={[
    { value: '9', label: '9th Grade' },
    { value: '10', label: '10th Grade' },
  ]}
  value={selectedClass}
  onChange={setSelectedClass}
  placeholder="Choose a class"
/>
```

**Used In** (among others):
- `TeacherManagement.jsx`
- `StudentManagement.jsx`
- `SectionManagement.jsx`
- `LinkManagement.jsx`
- `StudyConfig.jsx`
- `AdminOverview.jsx` (class & subject filters)
- `StudentQuizList.jsx` (status filter)
- `QuizForm.jsx` (class, subject, show answers after)
- `TeacherQuizList.jsx` (status filter)
- `QuestionBankSelector.jsx` (difficulty & type filters)
- `CustomQuestionForm.jsx` (question type & difficulty)
- `TeacherClassLinks.jsx` (class and subject for a new class link)

---

### DatePicker Component

**Location:** `/src/components/admin/overview/DatePicker.jsx`

**Purpose:** Custom date picker that replaces the native browser `<input type="date">`. Styled with theme CSS variables.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| value | string | Yes | - | Selected date as 'YYYY-MM-DD' |
| onChange | function | Yes | - | Handler receiving new 'YYYY-MM-DD' string |
| min | string | No | undefined | Minimum selectable date ('YYYY-MM-DD') |
| max | string | No | undefined | Maximum selectable date ('YYYY-MM-DD') |

**Usage Example:**
```jsx
import DatePicker from '@/components/admin/overview/DatePicker';

<DatePicker
  value={selectedDate}
  onChange={setSelectedDate}
  min="2024-01-01"
  max="2026-12-31"
/>
```

**Used In:**
- `AdminOverview.jsx` (date range filters)
- `QuizForm.jsx` (quiz deadline date selection)

---

### RangeSlider Component

**Location:** `/src/components/ui/RangeSlider.jsx`

**Purpose:** Custom-styled range input that replaces the native `<input type="range">`. Uses CSS variables for theming, shows current value.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| min | number | No | 0 | Minimum value |
| max | number | No | 100 | Maximum value |
| value | number | Yes | - | Current value |
| onChange | function | Yes | - | Handler receiving new number |
| step | number | No | 1 | Step increment |
| label | string | No | undefined | Label text above slider |
| className | string | No | '' | Additional CSS classes |

**Usage Example:**
```jsx
import RangeSlider from '@/components/ui/RangeSlider';

<RangeSlider
  label="Passing Percentage"
  min={0}
  max={100}
  value={passingPercentage}
  onChange={setPassingPercentage}
/>
```

**Used In:**
- `QuizForm.jsx` (passing percentage)

---

### ConfirmDialog Component

**Location:** `/src/components/common/ConfirmDialog.jsx`

**Purpose:** Reusable, accessible confirmation modal. Replaces `window.confirm()`. Features: focus trap, Escape key, backdrop click, screen reader support.

**Button hierarchy:** With the default `tone="danger"`, the SAFE action (cancel) is the solid accent-colored PRIMARY button and the destructive action (confirm) is a quiet red outline button. With `tone="neutral"` (Publish, Submit, Make live, login slips) the confirm button is the solid primary one and Cancel is the quiet one.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| isOpen | boolean | Yes | - | Whether dialog is visible |
| title | string | No | 'Are you sure?' | Dialog title |
| message | string | Yes | - | Confirmation message |
| confirmLabel | string | No | 'Confirm' | Destructive action label |
| cancelLabel | string | No | 'Cancel' | Safe action label |
| tone | `'danger'` \| `'neutral'` | No | 'danger' | Which button is the solid one (see above) |
| onConfirm | function | Yes | - | Called when destructive action clicked |
| onCancel | function | Yes | - | Called when dismissed |

**Usage Example:**
```jsx
import ConfirmDialog from '@/components/common/ConfirmDialog';

const [showDialog, setShowDialog] = useState(false);

// Trigger
<onClick={() => setShowDialog(true)} />

// Render
<ConfirmDialog
  isOpen={showDialog}
  title="Delete Quiz"
  message="Are you sure? This cannot be undone."
  confirmLabel="Delete"
  cancelLabel="Cancel"
  onConfirm={() => { handleDelete(); setShowDialog(false); }}
  onCancel={() => setShowDialog(false)}
/>
```

**Used In** (among others):
- `TeacherQuizList.jsx` (delete quiz)
- `QuizQuestionManager.jsx` (remove question, publish quiz)
- `QuestionPaperHistory.jsx` (delete paper)
- `SectionManagement.jsx` (delete section)
- `ChapterManagement.jsx` (delete chapters)
- `QuizAttempt.jsx` (submit quiz, leave quiz)
- `ConversationSidebar.jsx` (delete conversation)

---

### Loader Component

**Location:** `/src/components/common/Loader.jsx`

**Purpose:** Branded loading spinner with glow effect. Replaces plain-text "Loading..." messages.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| message | string | No | 'Just a moment...' | Text below spinner |

**Usage Example:**
```jsx
import Loader from '@/components/common/Loader';

if (loading) return <Loader message="Loading profile..." />;
```

**Used In:**
- `Profile.jsx`, `StudentPublicProfile.jsx`, `ReferralPage.jsx`
- `ParentDashboard.jsx`
- `QuestionPaperHistory.jsx`, `QuestionPaperGenerator.jsx`, `QuestionPaperPreview.jsx`

---

### EmptyState Component

**Location:** `/src/components/teacher/shared/EmptyState.jsx`

**Purpose:** Friendly empty states with icons, titles, descriptions, and optional action buttons.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| type | string | No | 'subjects' | Preset type: subjects, students, chapters, activity, weakTopics |
| title | string | No | (from type) | Override title |
| description | string | No | (from type) | Override description |
| actionLabel | string | No | (from type) | Button text |
| onAction | function | No | undefined | Button click handler |
| className | string | No | '' | Additional CSS classes |

**Usage Example:**
```jsx
import EmptyState from '@/components/teacher/shared/EmptyState';

{items.length === 0 && (
  <EmptyState
    type="students"
    title="No Teachers Found"
    description="No teachers match your current filters."
  />
)}
```

**Used In:**
- `TeacherQuizList.jsx`, `TeacherStudentsList.jsx`, `TeacherWeakTopicsReport.jsx`
- `TeacherSubjectDashboard.jsx`, `TeacherActivityFeed.jsx`
- `TeacherManagement.jsx`, `StudentManagement.jsx`, `PrincipalManagement.jsx`, `QuestionJobsMetrics.jsx`, `RelationView.jsx`, `StudentQuizList.jsx`

---

## Sharing Components

### ChallengeShareCard

**Location:** `/src/components/common/ChallengeShareCard.jsx`

**Purpose:** "Challenge a friend" for a finished practice session. Creates the challenge on tap and opens WhatsApp with its message, or copies the link.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| sessionId | string | Yes | - | The finished session |
| questionCount | number | No | 0 | Answers in the session. Renders nothing below 3 (`canChallenge()`). |
| variant | `'card'` \| `'footer'` | No | `'card'` | `footer` is the compact form pinned to the bottom of the session result card |

**Features:**
- `POST /challenges`, then `wa.me` with the returned share text
- Copy-link button with a "copied" state
- Footer variant: 48px-tall buttons, shorter "Challenge a friend" label and no caption below 360px

**Used In:**
- `SessionResultModal.jsx` (`variant="footer"`)

---

### ChallengeGiftNote

**Location:** `/src/components/common/ChallengeGiftNote.jsx`

**Purpose:** Tells a friend who came in through a challenge where they stand on the way to the referral gift.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| gift | object | No | - | `{ from, unlocked, justUnlocked, answered, goal }` from the challenge response. Renders nothing when absent. |

**Used In:**
- `ChallengePlay.jsx`, `ChallengeResults.jsx`

---

### BadgeUnlockToast

**Location:** `/src/components/common/BadgeUnlockToast.jsx`

**Purpose:** Full-screen badge popup shown before the session result card, one badge at a time.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| badgeId | string | Yes | - | ID from `src/constants/badges.js` |
| onDismiss | function | Yes | - | Shows the next badge, or the result card after the last |
| userId | string | No | - | Current user |

A badge ID it doesn't know is skipped, so the result card behind it still opens. `src/constants/badges.js` defines 21 badges, including Challenger, Challenge Champion, Squad Starter, Squad Leader and Class Captain.

---

## Notification Components

All three read one shared store, `src/hooks/useNotifications.js` (see [State Management](./state-management.md)).

### NotificationBell

**Location:** `/src/components/notifications/NotificationBell.jsx`

**Purpose:** Bell icon button with the unread count. Opens the one `NotificationCenter`.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| className | string | No | '' | Extra classes (e.g. `md:hidden` on the dashboard) |
| style | object | No | - | Extra inline styles |

The file also exports `UnreadBadge` (the red count, or a dot with `dot`) and `bellLabel(count)` for the accessible name ("Notifications, 3 unread").

**Used In:**
- `Navbar.jsx` (signed-in users on public pages)
- `Dashboard.jsx` (beside the greeting, phones only)
- `AppSidebar.jsx`, `BottomNav.jsx`, `MobileMenu.jsx` use `UnreadBadge` / `bellLabel` with their own buttons

---

### NotificationCenter

**Location:** `/src/components/notifications/NotificationCenter.jsx`

**Purpose:** The notification panel. Mounted once in `App.jsx` for signed-in users.

**Props:** None (open state comes from the shared store)

**Features:**
- Top sheet on phones; popover beside the bell on desktop
- Opening it loads the latest notifications and marks them all read
- Tap a row to go to its link; "Show older" for the next page
- Empty state ("Nothing yet"), error state with "Try again"
- `role="dialog"`, `aria-modal`, Escape closes, focus moves to the panel

---

### NotificationToaster

**Location:** `/src/components/notifications/NotificationToaster.jsx`

**Purpose:** Pops the newest unread notification as a toast, once. Mounted once in `App.jsx`.

**Props:** None

**Features:**
- Toasts when the app opens with news waiting and when news arrives on the next poll
- "+N more in your notifications" when several are new
- Quiet on `/study` and `/quiz/` (practice and quizzes); the toast waits until the student leaves
- Remembers the last toasted time in `localStorage` (`askaide:notifToastAt`)

---

## Profile Components

### NameEditor

**Location:** `/src/components/profile/NameEditor.jsx`

**Purpose:** Inline **Edit** for the display name (`PUT /profile/name`). 2–100 characters.

**Props:** `name` (string, current name)

---

### EmailChanger

**Location:** `/src/components/profile/EmailChanger.jsx`

**Purpose:** Two-step email change: request a 6-digit code to the new address, then confirm it.

**Props:** `email` (string, current email)

**Features:**
- Refuses the current email and invalid addresses before sending
- Shows the server's message (tries left, expired, taken)
- 60-second resend countdown and "Use a different email"

**Used In:** `Profile.jsx`

---

## Common Components

### ScrollToTop

**Location:** `/src/components/common/ScrollToTop.jsx`

**Purpose:** Scrolls to top of page on route change

**Props:** None

**Usage:**
```jsx
import ScrollToTop from '@/components/common/ScrollToTop';

// In App.jsx
<ScrollToTop />
<Routes>...</Routes>
```

---

## Layout Components

### Navbar

**Location:** `/src/components/layout/Navbar.jsx`

**Purpose:** Top navigation bar for desktop with logo, links, and user menu

**Props:** None (uses Redux for auth state)

**Features:**
- Logo with link to home
- Signed in: the learn links (Study, Dashboard, Progress, Quizzes by role). Visitors: Free Papers, For Schools, Pricing, Blog
- Notification bell for signed-in users
- **Account** dropdown: account links, role tools and Sign out
- Theme toggle
- Compact top-right "Log in" pill for logged-out visitors on mobile (`md:hidden`) — desktop shows the full Sign in / Try a session block
- Hidden on login/signup and print pages

---

### AppSidebar

**Location:** `/src/components/layout/AppSidebar.jsx`

**Purpose:** Desktop sidebar on signed-in app pages (replaces the Navbar there)

**Features:**
- Role-based nav items from `src/config/navItems.js`
- **Notifications** button with the unread count (a dot when collapsed)
- Collapse toggle (remembered in `localStorage`), theme toggle, sign out

---

### GuestMobileCTA

**Location:** `/src/components/layout/GuestMobileCTA.jsx`

**Purpose:** Persistent bottom call-to-action bar for logged-out visitors on mobile, keeping a one-tap path to the no-signup trial (`/try`) on screen after the top nav collapses to a hamburger.

**Props:** None (reads route via `useLocation`)

**Features:**
- Fixed to viewport bottom, mobile only (`md:hidden`); respects `env(safe-area-inset-bottom)`
- Single full-width "Start free — no signup →" CTA to `/try`
- Auto-hides on `/try`, `/login`, `/signup`
- Mounted from `App.jsx` only when `isPublicRoute && !user`, and not on challenge (`/c/:code`) or class join (`/join/:code`) pages

---

### BottomNav

**Location:** `/src/components/layout/BottomNav.jsx`

**Purpose:** Bottom navigation bar for mobile devices

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| onOpenMenu | function | No | - | Handler to open mobile menu |

**Features:**
- Signed in: Study, the role's primary page, Dashboard, Progress, Menu. Guests: Home, Try, Blog, Login, Menu.
- Active state indication
- Menu button for additional options; for signed-in users it shows the unread notification count

---

### MobileMenu

**Location:** `/src/components/layout/MobileMenu.jsx`

**Purpose:** Slide-out menu for mobile navigation

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| isOpen | boolean | Yes | - | Whether menu is visible |
| onClose | function | Yes | - | Handler to close menu |

**Features:**
- Drawer that slides in from the left over a dimmed backdrop
- Role-based navigation links (public links for visitors) and theme toggle
- **Notifications** row with the unread count (signed-in users); opens the notification panel as a sheet
- Logout button

---

## Auth Components

### FitGoogleLogin

**Location:** `/src/components/auth/FitGoogleLogin.jsx`

**Purpose:** Wraps `GoogleLogin` from `@react-oauth/google` and mounts Google's `GoogleOAuthProvider` itself, so Google's sign-in script (about 277 KB) is downloaded only on the screens that show a Google button, not around the whole app. It renders nothing when `VITE_GOOGLE_CLIENT_ID` is not set. Google's button takes a fixed pixel width, so a hard-coded 320 or 380 spills off small phones. This measures its container (with a `ResizeObserver`) and passes that width, clamped to Google's 200–400 range.

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| maxWidth | number | No | 380 | Widest the button may get |
| ...props | - | - | - | Passed to `GoogleLogin` (`onSuccess`, `onError`, `text`, …) |

**Used In:** `Login.jsx`, `Signup.jsx`, `JoinClass.jsx`, `ChallengePlay.jsx`, `TryNow.jsx` (quick-check result), `board-sprint/BuyCard.jsx`

---

### ConfirmEmail and EmailVerifyBanner

**Location:** `/src/components/auth/ConfirmEmail.jsx`, `/src/components/auth/EmailVerifyBanner.jsx`

**Purpose:** `ConfirmEmail` is the `/verify-email/:token` page: it confirms the link once (even under React StrictMode) and shows "Email confirmed" or why the link failed. `EmailVerifyBanner` is a slim bar shown by `App.jsx` on app pages while `user.emailVerified === false`, with **Resend email** and a close button that hides it for the tab session. Nothing is blocked while it shows.

---

### ProtectedRoute

**Location:** `/src/components/auth/ProtectedRoute.jsx`

**Purpose:** Wrapper that redirects unauthenticated users to login

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| children | ReactNode | Yes | - | Protected page content |

**Usage:**
```jsx
<Route 
  path='/dashboard' 
  element={<ProtectedRoute><Dashboard /></ProtectedRoute>} 
/>
```

---

### RoleProtectedRoute

**Location:** `/src/components/auth/RoleProtectedRoute.jsx`

**Purpose:** Wrapper that restricts access based on user role

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| children | ReactNode | Yes | - | Protected page content |
| allowedRoles | string[] | Yes | - | Array of roles allowed to access |

**Usage:**
```jsx
<Route 
  path='/admin' 
  element={
    <RoleProtectedRoute allowedRoles={['SuperAdmin']}>
      <AdminDashboard />
    </RoleProtectedRoute>
  } 
/>
```

---

## Progress Components

### SubjectSummary

**Location:** `/src/components/progress/SubjectSummary.jsx`

**Purpose:** Card displaying subject-level progress with coverage and mastery

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| data | object | Yes | - | Subject coverage, mastery and chapter breakdown |
| onPractice | function | No | - | Starts practice from the AI insight |

**Features:**
- Subject coverage and mastery figures
- Breakdown of chapters by status (not started, weak, needs revision and so on)
- AI insight on demand

---

### ChapterList

**Location:** `/src/components/progress/ChapterList.jsx`

**Purpose:** List of chapters within a subject with progress indicators

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| chapters | array | Yes | - | Array of chapter progress data |
| onChapterClick | function | No | - | Handler when chapter is clicked |
| onStartSession | function | No | - | Starts practice on a chapter |

---

### ChapterDetailView

**Location:** `/src/components/progress/ChapterDetailView.jsx`

**Purpose:** Detailed view of chapter progress with topic breakdown and AI insights

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| chapter | object | Yes | - | Chapter data with topics |
| onClose | function | No | - | Closes the view |
| onStartSession | function | No | - | Starts practice on the chapter |
| onTopicClick | function | No | - | Overrides what tapping a topic does |

**Features:**
- Coverage and mastery metrics
- Topic list with individual progress
- AI insights (rendered as Markdown)
- "Focus Practice" button

---

## Study Components

### StudyConfig

**Location:** `/src/components/study/StudyConfig.jsx`

**Purpose:** Configuration panel for starting a study session

**Props:** `onStartSession` (function), `initialConfig` (object, optional pre-selection)

**Features:**
- Class selector
- Subject selector
- Chapter selector
- Question type selector (Multiple Choice, Fill in Blanks)
- Difficulty selector
- Start session button

---

### SessionResultModal

**Location:** `/src/components/study/SessionResultModal.jsx`

**Purpose:** Modal displayed at end of study session with summary

**Props:**
| Prop | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| isOpen | boolean | Yes | - | Whether modal is visible |
| onClose | function | Yes | - | Handler to close modal |
| score, totalQuestions | number | Yes | - | Session result |
| onHome | function | Yes | - | **Back to Dashboard** |
| sessionData | object | No | - | The finished session |
| userId | string | No | - | Current user |
| onFeedbackSubmit | function | No | - | Saves the session rating |
| weakTopics, onPractiseWeak | array, function | No | `[]`, - | Weak-topics card and practise button |

**Features:**
- The results are a real dialog (`Modal` with `dismiss="escape"`) and open first; new badges (`BadgeUnlockToast`) are shown one at a time after them. Esc does what **Back to Dashboard** does, a tap outside does nothing
- **Weak topics** card: topics under 50% correct in the session (worst first, up to three, named from the chapter's topics) with a **Practise these** button; with none, a plain **Practise again**. Props `weakTopics` and `onPractiseWeak`
- **Practise** is the large primary action; the session rating is one line right under it
- Total questions answered
- Correct/incorrect count
- Accuracy percentage
- Pinned footer that stays on screen on every phone size: **Challenge on WhatsApp** (`ChallengeShareCard variant="footer"`, sessions with 3+ answers) above the primary action

---

## Feedback Components

### FeedbackModal and ReportProblemButton

**Location:** `/src/components/feedback/FeedbackModal.jsx`, `/src/components/feedback/ReportProblemButton.jsx`

**Purpose:** One feedback dialog (`FeedbackModal`, built on `ui/Modal`) shared by every entry point. On phones it opens from **Help & feedback** in the Menu. `ReportProblemButton` opens the same form from the 404 page, the crash screen, the practice error state and the dashboard load error, with the page address and the error message (never a stack trace) attached. `utils/feedbackContext.js` adds the page, question, app version and a short device summary automatically.

---

## Public Section Components

### PyqPage, PyqShareButton and PyqReturnCard

**Location:** `/src/components/pages/PyqPage.jsx`, `PyqShareButton.jsx`, `PyqReturnCard.jsx`

**Purpose:** The CBSE previous-year papers section. `PyqPage` renders the index, class and subject levels from `data/pyq.static.js` and the generated paper lists. `PyqShareButton` is **Send these papers to your class group** (share sheet on phones, WhatsApp link on desktop). `PyqReturnCard` is the closable "Done with the paper?" card; the rules for when it shows live in `utils/pyqReturnCard.js` and it renders nothing on the server, so prerendered HTML is unchanged.

---

## Teacher Components

### TeacherClassLinks

**Location:** `/src/components/teacher/TeacherClassLinks.jsx` (route `/teacher/classes`)

**Purpose:** Create and manage class join links

**Features:**
- New link form: class, subject, optional section and class size
- Per link: WhatsApp share, copy, QR download for the projector (`qrcode.react`), joined / practised / active-this-week counts, on/off toggle
- Class report button (unlocks at a practising-students milestone) and Champion Teacher certificate progress

---

### TeacherClassReport and TeacherCertificate

**Location:** `/src/components/teacher/TeacherClassReport.jsx`, `/src/components/teacher/TeacherCertificate.jsx`, shared `/src/components/teacher/PrintSheet.jsx`

**Purpose:** Printable class progress report (`/teacher/classes/:id/report`) and certificate (`/teacher/certificate`)

---

## Admin Components

### SchoolManagement

**Location:** `/src/components/admin/SchoolManagement.jsx`

**Purpose:** CRUD interface for managing schools

**Features:**
- School list, with demo schools hidden unless shown
- Create school form
- Edit school form

---

### TeacherManagement

**Location:** `/src/components/admin/TeacherManagement.jsx`

**Purpose:** Manage teachers with individual and bulk creation

**Features:**
- Teacher list by school
- Create one or many teachers at once (add rows)
- Edit and delete
- School assignment

---

### StudentManagement

**Location:** `/src/components/admin/StudentManagement.jsx`

**Purpose:** Manage students with individual and bulk creation

**Features:**
- Student list by school
- Create one or many students at once (add rows)
- Edit and delete

---

### SectionManagement

**Location:** `/src/components/admin/SectionManagement.jsx`

**Purpose:** Manage class sections (e.g., "9th - A")

**Features:**
- Section list by school/class
- Create section form
- Edit/delete sections

---

### LinkManagement

**Location:** `/src/components/admin/LinkManagement.jsx`

**Purpose:** Assign teachers to students with section filtering

**Features:**
- Create teacher-student mappings
- Section filter and student search
- Bulk assignment (existing links are listed in Relation View)

---

### ChapterUpload

**Location:** `/src/components/admin/ChapterUpload.jsx`

**Purpose:** Upload PDFs for AI processing

**Features:**
- File drag and drop
- Chapter metadata form
- Upload progress indicator
- AI processing status

---

### ChapterTopicView

**Location:** `/src/components/admin/ChapterTopicView.jsx`

**Purpose:** View AI-extracted chapters and topics

**Features:**
- Chapter list with topic count
- Linked topic names per chapter
- **Check RAG** status per chapter

---

*Document maintained by AskAideAI Development Team*

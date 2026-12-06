---
title: "AskAide AI - Testing"
description: "How the backend is tested: the Jest stack, test structure, running tests with ESM support, the mocking pattern, and coverage by module."
sidebar_position: 390
---

# AskAide AI - Testing

**Last Updated:** 2026-12-06

---

## Current Status

> ✅ **Tests are implemented.** 71 test files exist: 63 across 23 of the 27 modules and 8 for shared code in `src/shared/tests/` (academic year helper, cache, cookie auth and CSRF check, CSV, daily quota, the OTP model, rate-limit skip, operator-key stripping). The modules covered are announcement, attendance, auth, challenge, content, demo, fees, gradebook, notice, notification, onboarding, parent, principal, progress, question-paper, questions, quiz, referral, school, supporting, teacher, timetable and user. Most test a service with mocked models; a few test a controller or mount a real router (see [Route Tests](#route-tests)).

**Continuous integration.** A GitHub Actions workflow runs `npm test` on Node 22 on every push and pull request to `main`, and every Monday at 09:00 IST (so dependency breakage shows up without a push). It needs no database or API keys. `npm run lint` also runs but does not block: it still reports unused-variable errors. CI does not gate the deploy.

---

## Testing Stack

| Tool | Purpose |
|------|---------|
| **Jest** | Test runner and assertion library |
| **jest.unstable_mockModule** | ESM-compatible module mocking |

Mongoose models are mocked using `jest.unstable_mockModule` (not `mongodb-memory-server`).

---

## Test Structure

Tests live alongside their modules in `src/modules/*/tests/`:

```
Backend/
└── src/
    └── modules/
        ├── auth/tests/auth.service.test.js
        ├── auth/tests/activityTracker.test.js
        ├── auth/tests/refreshRotation.test.js
        ├── challenge/tests/challenge.service.test.js
        ├── content/tests/content.service.test.js
        ├── notification/tests/notification.service.test.js
        ├── parent/tests/parentDashboard.routes.test.js
        ├── principal/tests/principalAccount.service.test.js
        ├── principal/tests/principalDashboard.service.test.js
        ├── progress/tests/progress.service.test.js
        ├── progress/tests/userDataRoutes.test.js
        ├── question-paper/tests/questionPaper.service.test.js
        ├── questions/tests/questions.service.test.js
        ├── quiz/tests/quiz.controller.test.js
        ├── quiz/tests/quiz.service.test.js
        ├── referral/tests/referral.service.test.js
        ├── school/tests/school.service.test.js
        ├── supporting/tests/llmSystem.service.test.js
        ├── supporting/tests/llmSystem.validator.test.js
        ├── supporting/tests/supporting.service.test.js
        ├── teacher/tests/principalScope.routes.test.js
        ├── teacher/tests/teacher.service.test.js
        ├── teacher/tests/teacherClass.service.test.js
        ├── teacher/tests/teacherDashboard.routes.test.js
        └── user/tests/user.service.test.js
```

---

## Running Tests

### package.json Scripts
```json
{
  "scripts": {
    "test": "NODE_OPTIONS=--experimental-vm-modules jest"
  }
}
```

### Commands
```bash
# Run all tests
npm test

# Run a single test file
NODE_OPTIONS=--experimental-vm-modules npx jest src/modules/auth/tests/auth.service.test.js
```

---

## Testing Pattern

### ESM + MockModule Pattern

All tests use `jest.unstable_mockModule` for ESM-compatible mocking:

```javascript
import { jest } from '@jest/globals';

// Mock the Mongoose models BEFORE the dynamic import
const mockQuiz = { findById: jest.fn() };
const mockTeacherStudent = { findOne: jest.fn() };
jest.unstable_mockModule('../models/index.js', () => ({
  Quiz: mockQuiz,
  QuizQuestion: {},
  QuizAttempt: {},
  QuizAnswer: {},
  // ... other methods and models
}));
jest.unstable_mockModule('../../teacher/models/index.js', () => ({
  TeacherStudent: mockTeacherStudent,
}));

// Dynamic import after mocking
const { default: quizService } = await import('../services/quiz.service.js');

describe('Quiz Service', () => {
  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('refuses a student who is not assigned to the quiz', async () => {
    mockQuiz.findById.mockResolvedValue({ _id: 'quiz1', createdBy: 'teacher1', status: 'published', settings: {} });
    mockTeacherStudent.findOne.mockResolvedValue(null);
    await expect(quizService.startQuizAttempt('student1', 'quiz1'))
      .rejects.toMatchObject({ statusCode: 403, code: 'ACCESS_DENIED' });
  });
});
```

---

## Test Coverage by Module

| Module | Test File | Key Coverage |
|--------|-----------|-------------|
| Auth | `auth.service.test.js` | Login, signup, OTP, JWT |
| Auth | `refreshRotation.test.js` | Single-use refresh tokens (atomic claim) |
| Auth | `activityTracker.test.js` | Daily-active rows, IST day, write throttling |
| User | `user.service.test.js` | User CRUD, profile management, name change, email change codes |
| Content | `content.service.test.js` | Chapters CRUD, PDF upload |
| Questions | `questions.service.test.js` | Question retrieval, AI generation, option shuffling, public preview matching |
| Progress | `progress.service.test.js` | Mastery scoring, topic progress, mastery summary topic names |
| Progress | `userDataRoutes.test.js` | Routes keyed by `/:userId` serve only that user or a SuperAdmin (`NOT_YOUR_DATA`); `use-freeze` and daily-challenge `complete` failures return `success: false`; `canAccessUser` |
| Quiz | `quiz.service.test.js` | Quiz CRUD, starting and resuming attempts, stable shuffle, grading, `canRetry`, student quiz list, history, per-question analysis |
| Quiz | `quiz.controller.test.js` | Only the quiz's teacher or a SuperAdmin reads the full quiz; teacher quiz list access |
| Teacher | `teacher.service.test.js` | Teacher-student relationships |
| Teacher | `teacherClass.service.test.js` | Class join links, independent schools, report and certificate unlocks |
| Teacher | `teacherDashboard.routes.test.js` | A teacher opens only their own dashboard; SuperAdmin opens any |
| Teacher | `principalScope.routes.test.js` | Principal teacher, school and section routes stay inside the principal's school; `NO_SCHOOL`; SuperAdmin unlimited |
| Parent | `parentDashboard.routes.test.js` | Child routes validate only the ids in the path; the parent comes from the token |
| School | `school.service.test.js` | School/section management |
| Principal | `principalAccount.service.test.js`, `principalDashboard.service.test.js` | Principal accounts, school-scoped dashboards |
| Supporting | `supporting.service.test.js` | Achievements, API logs |
| Supporting | `llmSystem.service.test.js`, `llmSystem.validator.test.js` | AI System proxy and input validation |
| Question Paper | `questionPaper.service.test.js` | Paper generation, PDF export |
| Referral | `referral.service.test.js` | Signup attribution, activation at 3 answers, monthly cap, practice-paper credits |
| Challenge | `challenge.service.test.js` | Create from session, server-side scoring, claim tokens, referral credit |
| Notification | `notification.service.test.js` | Grouping per day, one-time events, list, unread count, mark read |
| Notification | `notificationScheduler.test.js` | Day 1, 3 and 7 comeback nudges (first, at-risk, comeback), returning students skipped |
| Auth | `shared/tests/cookieAuth.test.js` | httpOnly cookies set and cleared, refresh and logout from the cookie, `CSRF_ORIGIN` check |
| Auth | `auth.service.test.js`, `shared/tests/otpModel.test.js` | Soft email confirmation link (single use, expiry, resend), one OTP model with a per-document `createdAt` |
| Shared | `sanitizeMongo.test.js`, `rateLimitSkip.test.js` | `$` keys stripped from body, query and params; loopback skips the limiter only in development |
| Shared | `cache.test.js`, `dailyQuota.test.js`, `aiInsights.service.test.js` | Cache fallback and single in-flight computation, daily limits, AI insight cache and `AI_DAILY_LIMIT` |
| Shared | `academicYear.test.js`, `csv.test.js` | One spelling for an academic year, CSV escaping and formula guard |
| Fees | `fees.service.test.js` | Class-scoped structures (`WRONG_CLASS`), transactional reconcile and refund, ledger CSV, student fields on invoice rows |
| Attendance | `attendance.service.test.js` | Registers, locks, absence messages in both languages, mark-sent |
| School | `sectionTeacher.service.test.js`, `school.service.test.js` | Who may write attendance and marks, school scoping, saving the letterhead fields, academic year and medium |
| Onboarding | `promotion.service.test.js`, `promotion.routes.test.js` | Year-end promotion, keep back, pass out, undo, `PLAN_CHANGED` |
| Onboarding | `studentExport.service.test.js`, `studentLogin.service.test.js` | UDISE+ CSV, slip status for accounts that signed in without a slip |
| Demo | `demoRebuild.test.js` | Rebuild retries, half-built demo repair, `/demo/status` fields |
| Questions | `bulkGenerate.test.js` | Bulk generation takes over dead jobs, skips repeat failures |
| Progress | `dailyChallenge.service.test.js` | Server-side scoring, atomic completion, repeat returns the first result |
| Supporting | `feedbackLimit.test.js`, `supporting.service.test.js` | Feedback type, context and reply number, per-user rate limit, delete, leaderboard cache |

---

## Route Tests

`parentDashboard.routes.test.js`, `userDataRoutes.test.js`, `teacherDashboard.routes.test.js` and `principalScope.routes.test.js` check the role and ownership guards end to end through the real router. Each mounts the router on a bare Express app listening on a random port, signs test JWTs with a test `JWT_SECRET`, and calls it with `fetch`; the controllers or services behind it are mocked. There is no supertest dependency.

---

## Known Gaps

- No integration tests across modules or against a real database
- No coverage thresholds configured
- Tests use mocked DB — no `mongodb-memory-server` in-memory integration tests

**Modules without tests:** `ai-assistant`, `campaign`, `feedback`, `goal` (23/27 modules = 85% have tests).

---

## Recommended Coverage Expansion

### Phase 1 (Next Sprint)
1. **ai-assistant** — content generation calls, clarify flow, error handling
2. **goal** — CRUD operations and daily reset logic

### Phase 2
1. **parent** — dashboard data aggregation (the routes are covered; the service is not)
2. **campaign** and **feedback** — campaign sends, unsubscribe tokens, suggestion moderation

### Phase 3
1. Integration tests for cross-module flows (auth → study → progress)
2. AI Service call mocking for deterministic tests

### Coverage Targets

| Metric | Current | Target |
|--------|---------|--------|
| Modules with tests | 23/27 (85%) | 27/27 (100%) |
| Service method coverage | ~40% | 70%+ |
| Controller coverage | 1 controller, 4 route files | 50%+ |
| Integration tests | 0 | 3 critical flows |

### What to Test
- **Service layer (primary):** business logic, edge cases (missing data, invalid IDs), error handling, mocked AI Service calls
- **Controller layer:** Joi request validation, role-guard enforcement, `sendSuccess()` response format
- **Skip:** Mongoose internals, third-party APIs (mock them), DB performance

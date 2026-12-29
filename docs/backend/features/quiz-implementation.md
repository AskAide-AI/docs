---
title: "Quiz Mode - Implementation Plan"
description: "How quiz mode is implemented: design decisions, database models, backend routes, response structures, and the implementation order."
sidebar_position: 330
---

# Quiz Mode - Implementation Plan

> **Target:** K-12 Teachers | **Priority:** Async-first (Live mode Phase 2) | **Student Access:** Mobile-first
> **Created:** 2026-01-12 | **Status:** ✅ Completed (2026-01-19)

---

## Overview

Building an async-first quiz mode for the Teacher Dashboard with:
- Questions from the existing question bank, or typed by the teacher as custom questions
- Mobile-first student experience
- Flexible question bank integration

---

## Key Design Decisions

1. **Question Source Options:** Each quiz question is either a reference to the question bank or a custom question written by the teacher (the quiz module itself does not call the AI)
2. **Quiz Types:** MCQ + Fill-in-blanks (matching existing Question model)
3. **Access Control:** Using existing `TeacherStudent` model - teachers can only assign quizzes to their assigned students
4. **Scoring:** Auto-grading for objective questions only (no subjective answers in Phase 1)
5. **Fill-in-the-blank marking is forgiving, multiple-choice is exact:** see "Answer marking" below

> **Note:** Phase 2 (Live Quiz Mode) is intentionally excluded from this plan. It will require WebSocket integration and real-time leaderboards.

---

## Answer marking

Marking happens on the server.

**Quiz answers** (`POST /api/v1/quiz/attempt/:attemptId/answer`):

- A multiple-choice answer is correct only when it equals the stored correct option exactly.
- A typed fill-in-the-blank answer is compared with `sameAnswer()` (`src/shared/utils/sameAnswer.js`), which ignores letter case (phone keyboards capitalise the first letter), spaces, a hyphen between two letters (`sodium-chloride`), and a trailing full stop. It turns subscript and superscript digits into plain ones, so `CO₂` equals `CO2`. Letters and digits still have to match, and a minus sign is kept, so `2` is not `3` and `-3` is not `3`. An empty answer is never correct. The frontend carries an identical copy of this function so the practice screen and the server agree.

**Daily challenge** (`POST /api/v1/daily-challenge/:userId/complete`):

- The score is computed on the server from the challenge's own questions. A client-sent `isCorrect` is ignored, so nobody can post a perfect score.
- One answer per challenge question is kept (the first one); answers to other questions are dropped; a blank answer is not counted; at least one valid answer is needed (`400 NO_VALID_ANSWERS`). Answers are compared trimmed, with inner spaces collapsed, ignoring case.
- The challenge is completed with one guarded update (`completed: false` in the filter), so a double tap or a retry cannot complete it twice or overwrite the first result: the repeat returns the first result.
- A new challenge draws multiple-choice questions only, because the challenge player shows tap-to-answer options. Today's challenge carries each question's `questionType`.

---

## Database Models

### Quiz Module (New Module)

New module at `src/modules/quiz/` following the existing DDM pattern.

---

### quiz.model.js

```javascript
// Quiz Schema Structure
{
  _id: ObjectId,
  title: String,                    // "Chapter 3 Weekly Test"
  description: String,              // Optional description
  
  // Creator & Access
  createdBy: ObjectId (ref: User),  // Teacher who created
  classId: ObjectId (ref: Class),
  sectionIds: [ObjectId],           // Optional: specific sections
  subjectId: ObjectId (ref: Subject),
  chapterIds: [ObjectId],           // Which chapters this covers
  
  // Configuration
  settings: {
    timeLimit: Number,              // Minutes (null = no limit)
    shuffleQuestions: Boolean,
    shuffleOptions: Boolean,
    showAnswersAfter: String,       // 'immediately', 'submission', 'deadline', 'never'
    allowedAttempts: Number,        // 1 = single attempt, null = unlimited
    passingPercentage: Number,      // e.g., 60
    deadline: Date,                 // Optional deadline
  },
  
  // Status
  status: String,                   // 'draft', 'published', 'closed'
  publishedAt: Date,
  closedAt: Date,
  
  // Stats (denormalized for performance)
  totalQuestions: Number,
  totalMarks: Number,
  
  isDeleted: Boolean,               // Soft delete
  deletedAt: Date,
  
  timestamps: true
}
```

---

### quizQuestion.model.js

```javascript
// QuizQuestion Schema - Links quiz to questions with ordering & marks
{
  _id: ObjectId,
  quizId: ObjectId (ref: Quiz),
  questionId: ObjectId (ref: Question),  // Reference to existing question bank
  order: Number,                          // Display order
  marks: Number,                          // Points for this question (default: 1)
  
  // Optional: Custom question (not from bank)
  isCustom: Boolean,
  customQuestion: {
    questionText: String,
    options: [String],
    correctAnswer: String,
    explanation: String,
    questionType: String,
    difficulty: String
  }
}
```

---

### quizAttempt.model.js

```javascript
// QuizAttempt Schema - Student's attempt at a quiz
{
  _id: ObjectId,
  quizId: ObjectId (ref: Quiz),
  studentId: ObjectId (ref: User),
  attemptNumber: Number,                  // 1st, 2nd attempt etc.
  
  // Timing
  startedAt: Date,
  submittedAt: Date,
  timeSpent: Number,                      // Seconds
  
  // Results
  status: String,                         // 'in_progress', 'completed', 'abandoned'
  totalQuestions: Number,
  totalAnswers: Number,
  totalCorrectAnswers: Number,
  score: Number,                          // Total marks obtained
  percentage: Number,                     // Calculated percentage
  passed: Boolean,                        // Based on passingPercentage
  
  timestamps: true
}
```

---

### quizAnswer.model.js

```javascript
// QuizAnswer Schema - Individual question answers
{
  _id: ObjectId,
  quizAttemptId: ObjectId (ref: QuizAttempt),
  quizQuestionId: ObjectId (ref: QuizQuestion),
  
  selectedAnswer: String,                 // Student's answer
  isCorrect: Boolean,
  marksObtained: Number,
  answeredAt: Date,
  timeTaken: Number                       // Seconds for this question
}
```

---

## Backend Routes

### Teacher Quiz Routes (`quiz.routes.js`)

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | `POST` | `/api/v1/quiz` | Create new quiz (draft) |
| 2 | `GET` | `/api/v1/quiz/:quizId` | Get quiz details |
| 3 | `PUT` | `/api/v1/quiz/:quizId` | Update quiz |
| 4 | `DELETE` | `/api/v1/quiz/:quizId` | Delete quiz: a draft is removed; a closed or past-deadline quiz is soft-deleted; an open published quiz needs `?forceDelete=true` |
| 5 | `GET` | `/api/v1/quiz/teacher/:teacherId` | List teacher's quizzes (each row has `effectiveStatus`; the response has `counts`) |
| 6 | `POST` | `/api/v1/quiz/:quizId/publish` | Publish quiz |
| 7 | `POST` | `/api/v1/quiz/:quizId/close` | Close quiz |
| 8 | `POST` | `/api/v1/quiz/:quizId/clone` | Duplicate quiz |
| 9 | `POST` | `/api/v1/quiz/:quizId/questions` | Add questions to quiz |
| 10 | `DELETE` | `/api/v1/quiz/:quizId/questions/:questionId` | Remove question |
| 11 | `PUT` | `/api/v1/quiz/:quizId/questions/reorder` | Reorder questions |
| 12 | `GET` | `/api/v1/quiz/:quizId/analytics` | Get quiz analytics |
| 13 | `GET` | `/api/v1/quiz/questions/search` | Search the question bank |
| 14 | `GET` | `/api/v1/quiz/:quizId/students` | Homework status per student |
| 15 | `POST` | `/api/v1/quiz/:quizId/remind` | Remind students who have not finished |
| 16 | `PATCH` | `/api/v1/quiz/:quizId/deadline` | Move a published deadline later |

---

### Student Quiz Routes (`quiz.routes.js`)

| # | Method | Endpoint | Description |
|---|--------|----------|-------------|
| 1 | `GET` | `/api/v1/quiz/student/available` | List available quizzes for student |
| 2 | `POST` | `/api/v1/quiz/:quizId/start` | Start quiz attempt |
| 3 | `POST` | `/api/v1/quiz/attempt/:attemptId/answer` | Submit answer |
| 4 | `POST` | `/api/v1/quiz/attempt/:attemptId/submit` | Submit entire quiz |
| 5 | `GET` | `/api/v1/quiz/attempt/:attemptId/result` | Get attempt result |
| 6 | `GET` | `/api/v1/quiz/student/history` | Get quiz history |
| 7 | `GET` | `/api/v1/quiz/attempt/:attemptId` | Get an in-progress attempt |
| 8 | `GET` | `/api/v1/quiz/:quizId/in-progress` | Find the student's in-progress attempt for a quiz |

---

## API Response Structures

### Create Quiz Response
```json
{
  "success": true,
  "data": {
    "quiz": {
      "_id": "quiz123",
      "title": "Weekly Math Test",
      "status": "draft",
      "totalQuestions": 0,
      "totalMarks": 0,
      "settings": { ... }
    }
  }
}
```

### Teacher Quiz List Response

`GET /api/v1/quiz/teacher/:teacherId` returns `{ quizzes, counts, pagination }`. A published quiz whose deadline has passed is closed for students, so its row reads `effectiveStatus: "closed"` while the stored `status` stays `published` until the teacher acts (nothing is written). The `?status=` filter (`draft`, `published`, `closed`) follows the effective status. `counts` is `{ total, draft, published, closed }` for the whole list: it ignores the status filter and the page.

```json
{
  "success": true,
  "data": {
    "quizzes": [{ "_id": "...", "title": "...", "status": "published", "effectiveStatus": "closed" }],
    "counts": { "total": 12, "draft": 2, "published": 6, "closed": 4 },
    "pagination": { "page": 1, "limit": 10, "total": 12, "pages": 2 }
  }
}
```

### Quiz Analytics Response

`passRate` and `correctPercentage` are percentages (0 to 100).

```json
{
  "success": true,
  "data": {
    "quiz": { "_id": "...", "title": "...", "totalMarks": 20, "totalQuestions": 20, "status": "published" },
    "overview": {
      "totalStudentsAssigned": 67,
      "totalAttempts": 52,
      "completedAttempts": 48,
      "inProgressAttempts": 4,
      "avgScore": 72,
      "passRate": 85,
      "avgTimeSpent": 1200
    },
    "questionAnalysis": [
      {
        "questionId": "q1",
        "order": 1,
        "marks": 1,
        "totalAttempts": 48,
        "correctPercentage": 65,
        "avgTimeSpent": 45,
        "optionDistribution": { }
      }
    ],
    "topPerformers": [...],
    "strugglingStudents": [...]
  }
}
```

---

## Module Layout

```
src/modules/quiz/
├── controllers/   quiz.controller.js, quizHomework.controller.js
├── models/        quiz, quizQuestion, quizAttempt, quizAnswer
├── routes/        quiz.routes.js
├── services/      quiz.service.js, quizHomework.service.js, homeworkStatus.js
├── validators/    quizHomework.validator.js
├── tests/
└── index.js
```

---

## Out of Scope (Phase 2 - Future)

| Feature | Reason |
|---------|--------|
| Live Quiz Mode | Requires WebSocket infrastructure |
| Real-time Leaderboard | Depends on Live Quiz |
| Subjective Questions | Requires manual grading workflow |
| Parent quiz notifications | Parents see homework status on the School card instead |
| Proctoring | Complex browser security features |

---

## Decisions Taken

1. **Grading:** each quiz question has its own `marks` (default 1).
2. **Retakes:** `allowedAttempts` sets the limit; every attempt is kept, and lists show the best percentage.
3. **Partial Credit:** none; a typed fill-in answer is matched ignoring case, spaces and `CO₂` = `CO2` (see "Answer marking").
4. **Showing answers:** set per quiz with `showAnswersAfter`. `immediately` and `submission` show the correct answers on the result, `deadline` only after the deadline, `never` not at all.

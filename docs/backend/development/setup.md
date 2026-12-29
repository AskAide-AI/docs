---
title: "AskAide AI — EdTech Backend"
description: "Set up the AskAide AI backend locally: prerequisites, MongoDB and environment setup, database initialization, and the commands to run it."
sidebar_position: 350
---

# AskAide AI — EdTech Backend

:::info Full-stack setup lives in Getting Started
For the end-to-end local setup (infrastructure + Backend + AI Service + Frontend), follow the canonical [Getting Started](/docs/reference/getting-started) guide. This page covers **backend-specific** details only.
:::

Welcome to the AskAide AI Backend repository! This project provides a comprehensive EdTech platform for students, teachers, and schools, featuring AI-powered question generation, mastery-based progress tracking, automated quiz management, and teacher analytics.

## Engineering Standards

The backend is built against codified engineering standards — module scaffolding, security, testing conventions, database patterns and deployment ops — kept in the team's own repositories. Every module follows the same `controllers / services / validators / routes / models / tests` layout described below.

## Question API Reference

This section outlines the Question and Session API endpoints available in the application.

### Models

### Question Model
```javascript
{
  chapterId: ObjectId,        // Reference to Chapter model
  questionText: String,     // Required
  options: [String],        // For MCQ questions
  correctAnswer: String,    // Required
  explanation: String,      // Required
  questionType: String,     // Required, enum: ['mcq', 'fillblanks']
  difficulty: String,       // Required, enum: ['Easy', 'Medium', 'Hard']
  normalizedText: String,   // Required, hash used to spot duplicates
  topicIds: [ObjectId],     // Topics the question covers
  createdAt: Date          // Auto-generated
}
```

### Session Model
```javascript
{
  userId: ObjectId,         // Reference to User model
  classId: ObjectId,        // Reference to Class model
  subject: String,          // Required
  chapter: String,          // Required
  questionType: String,     // Required, enum: ['mcq', 'fillblanks']
  difficulty: String,       // Required, enum: ['Easy', 'Medium', 'Hard']
  score: Number,            // Default: 0
  totalquestions: Number,         // Default: 0
  totalcorrectquestions: Number,  // Default: 0
  createdAt: Date,          // Auto-generated
  endedAt: Date             // Optional, set when session ends
}
```

### Class Model
```javascript
{
  grade: Number,            // Required, unique
  name: String,             // Required: 'Nursery', 'LKG', 'UKG', '1st' ... '12th'
  schoolOnly: Boolean,      // Nursery to 5th: school office only, hidden from practice
  isActive: Boolean         // Default: true
}
```

### Subject Model
```javascript
{
  name: String,             // Required, enum of subject names
  code: String,             // Required, auto-generated from name
  classId: ObjectId,        // Reference to Class model
  schoolOnly: Boolean,      // Default: false
  isActive: Boolean         // Default: true
}
```

### Chapter Model
```javascript
{
  name: String,             // Required
  subjectId: ObjectId,      // Reference to Subject model
  classId: ObjectId,        // Reference to Class model
  order: Number,            // Required, for ordering chapters
  description: String,
  hidden: Boolean,          // Default: false
  ragIndexed: Boolean,      // Default: false, true once the PDF is ingested
  isActive: Boolean         // Default: true
}
```

### API Endpoints

### Study Configuration API

#### Get Study Configuration
- **URL**: `/api/v1/study/configuration`
- **Method**: GET
- **Description**: Returns the practice classes (6th to 12th) with their subjects and chapters (public)
- **Response**: 
  ```json
  {
    "success": true,
    "data": [
      {
        "_id": "class_id",
        "name": "6th",
        "grade": 6,
        "subjects": [
          {
            "_id": "subject_id",
            "name": "Mathematics",
            "code": "MAT",
            "chapters": [ { "_id": "...", "name": "...", "order": 1, "isStartable": true } ]
          }
        ]
      }
    ]
  }
  ```

### Chapters API

#### Get Chapters by Class and Subject
- **URL**: `/api/v1/chapters/class/:classId/subject/:subjectId`
- **Method**: GET
- **Description**: Returns all active chapters for a specific class and subject
- **Parameters**: 
  - `classId`: ID of the class
  - `subjectId`: ID of the subject
- **Response**: 
  ```json
  {
    "success": true,
    "data": [
      {
        "_id": "chapter_id",
        "name": "Chapter Name",
        "order": 1
      }
    ]
  }
  ```

### Class APIs

#### Get All Classes
- **URL**: `/api/v1/classes`
- **Method**: GET
- **Description**: Returns the practice classes (6th to 12th) sorted by grade; `?schoolOnly=include` adds Nursery to 5th. Requires sign-in
- **Response**: 
  ```json
  {
    "success": true,
    "data": [
      { "_id": "...", "grade": 6, "name": "6th", "isActive": true },
      { "_id": "...", "grade": 7, "name": "7th", "isActive": true },
      ...
    ]
  }
  ```

### Subject APIs

#### Get All Subjects
- **URL**: `/api/v1/subjects`
- **Method**: GET
- **Description**: Returns all active practice subjects with class information. Requires sign-in, like Get Subjects by Class
- **Response**: 
  ```json
  {
    "success": true,
    "data": [
      { 
        "_id": "...", 
        "name": "Mathematics", 
        "code": "MAT", 
        "classId": { "_id": "...", "name": "6th", "grade": 6 },
        "isActive": true 
      },
      ...
    ]
  }
  ```

#### Get Subjects by Class
- **URL**: `/api/v1/subjects/class/:classId`
- **Method**: GET
- **Description**: Returns all active subjects for a specific class
- **Parameters**: `classId` (in URL)
- **Response**: 
  ```json
  {
    "success": true,
    "data": [
      { "_id": "...", "name": "Mathematics", "code": "MAT", "classId": "...", "isActive": true },
      { "_id": "...", "name": "English", "code": "ENG", "classId": "...", "isActive": true },
      ...
    ]
  }
  ```

### Question APIs

#### Create Question
- **URL**: `/api/v1/questions`
- **Method**: POST
- **Description**: Create a new question (teacher)
- **Request Body**:
  ```json
  {
    "chapterId": "chapter_id",
    "questionText": "What is 2+2?",
    "options": ["3", "4", "5", "6"],
    "correctAnswer": "4",
    "explanation": "Basic addition",
    "questionType": "mcq",
    "difficulty": "Easy"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "...",
      "chapterId": "...",
      "questionText": "What is 2+2?",
      "options": ["3", "4", "5", "6"],
      "correctAnswer": "4",
      "explanation": "Basic addition",
      "questionType": "mcq",
      "difficulty": "Easy",
      "createdAt": "2024-04-15T12:00:00.000Z"
    }
  }
  ```

#### Get Questions by Chapter
- **URL**: `/api/v1/questions/chapter/:chapterId`
- **Method**: GET
- **Description**: Get all questions for a specific chapter
- **Parameters**: `chapterId` (in URL)
- **Response**:
  ```json
  {
    "success": true,
    "data": [
      {
        "_id": "...",
        "questionText": "What is 2+2?",
        "options": ["3", "4", "5", "6"],
        "correctAnswer": "4",
        "explanation": "Basic addition",
        "questionType": "mcq",
        "difficulty": "Easy"
      },
      ...
    ]
  }
  ```

#### Get Questions by Chapter and Type
- **URL**: `/api/v1/questions/chapter/:chapterId/type/:questionType`
- **Method**: GET
- **Description**: Get questions filtered by chapter and question type
- **Parameters**: 
  - `chapterId` (in URL)
  - `questionType` (in URL, enum: ['mcq', 'fillblanks'])
- **Response**: Same as Get Questions by Chapter

#### Get Questions by Chapter, Type, and Difficulty
- **URL**: `/api/v1/questions/chapter/:chapterId/type/:questionType/difficulty/:difficulty`
- **Method**: GET
- **Description**: Get questions filtered by chapter, type, and difficulty
- **Parameters**: 
  - `chapterId` (in URL)
  - `questionType` (in URL, enum: ['mcq', 'fillblanks'])
  - `difficulty` (in URL, enum: ['Easy', 'Medium', 'Hard'])
- **Response**: Same as Get Questions by Chapter

#### Batch Questions (On-Demand Generation)
- **URL**: `/api/v1/questions/batch/chapter/:chapterId/type/:questionType/difficulty/:difficulty/session/:sessionId`
- **Method**: GET
- **Description**: Non-blocking status check for on-demand question generation. Returns existing questions + `generating`/`failed`/`mastered` status. AI generation runs fire-and-forget in the background.
- **Query Params**: `?retry=true&limit=10`
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "data": [ ...questions... ],
      "status": "generating"
    }
  }
  ```

### Session APIs

#### Create Session
- **URL**: `/api/v1/sessions`
- **Method**: POST
- **Description**: Create a new practice session for the signed-in user (the owner comes from the token)
- **Request Body**:
  ```json
  {
    "classId": "class_id",
    "subject": "Mathematics",
    "chapter": "Algebra",
    "chapterId": "chapter_id",
    "questionType": "mcq",
    "difficulty": "Medium"
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "...",
      "userId": "...",
      "classId": "...",
      "subject": "Mathematics",
      "chapter": "Algebra",
      "questionType": "mcq",
      "difficulty": "Medium",
      "score": 0,
      "createdAt": "2024-04-15T12:00:00.000Z"
    }
  }
  ```

#### Get Session by ID
- **URL**: `/api/v1/sessions/:id`
- **Method**: GET
- **Description**: Get a specific session by ID
- **Parameters**: `id` (in URL)
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "...",
      "userId": "...",
      "classId": "...",
      "subject": "Mathematics",
      "chapter": "Algebra",
      "questionType": "mcq",
      "difficulty": "Medium",
      "score": 0,
      "createdAt": "2024-04-15T12:00:00.000Z",
      "endedAt": null
    }
  }
  ```

#### End Session
- **URL**: `/api/v1/sessions/:id/end`
- **Method**: PATCH
- **Description**: End a session. The score comes from the saved answers; the numbers in the body are used only when no answer reached the server
- **Parameters**: `id` (in URL)
- **Request Body**:
  ```json
  {
    "score": 17,
    "totalquestions": 20
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "_id": "...",
      "score": 17,
      "endedAt": "2024-04-15T12:30:00.000Z"
    }
  }
  ```

#### Get User's Sessions
- **URL**: `/api/v1/sessions/user/:userId`
- **Method**: GET
- **Description**: The user's sessions, newest first. Only the user themself or a SuperAdmin
- **Query Params**: `page`, `limit` (default 20), `period=today|week|month`, `answered=1`
- **Parameters**: `userId` (in URL)
- **Response**:
  ```json
  {
    "success": true,
    "data": [
      {
        "_id": "...",
        "classId": "...",
        "subject": "Mathematics",
        "chapter": "Algebra",
        "questionType": "mcq",
        "difficulty": "Medium",
        "score": 85,
        "createdAt": "2024-04-15T12:00:00.000Z",
        "endedAt": "2024-04-15T12:30:00.000Z"
      },
      ...
    ]
  }
  ```

### Student Progress APIs

Progress is updated by `POST /api/v1/user-answers/batch` as answers are saved; there is no separate recalculation endpoint. The user comes from the token.

#### Get Chapter Progress
- **URL**: `/api/v1/topic-progress/progress/chapter/:chapterId`
- **Method**: GET
- **Description**: Get detailed topic mastery breakdown for a chapter
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "chapterId": "...",
      "totalTopics": 8,
      "coverage": { "attempted": 6, "unattempted": 2, "percentage": 75 },
      "mastery": { "averageScore": 0.68, "status": "..." },
      "topicBreakdown": { "unattempted": 2, "weak": 1, "learning": 1, "practicing": 1, "mastered": 3 },
      "topics": [
        { "topicId": "...", "topicName": "Topic Name", "state": "MASTERED", "masteryScore": 0.85 }
      ],
      "isStartable": true
    }
  }
  ```

#### Get Subject Progress
- **URL**: `/api/v1/topic-progress/progress/subject/:subjectId`
- **Method**: GET
- **Description**: Get aggregated progress across all chapters in a subject
- **Response**:
  ```json
  {
    "success": true,
    "data": {
      "subjectId": "...",
      "subjectCoverage": 60,
      "subjectMastery": 0.55,
      "chaptersStarted": 3,
      "totalChapters": 10,
      "chapters": [
        { "chapterId": "...", "name": "Chapter 1", "status": "NOT_STARTED", "coveragePercentage": 0, "masteryScore": 0 }
      ]
    }
  }
  ```

### AI Insights APIs

#### Get Chapter AI Insights
- **URL**: `/api/v1/topic-progress/ai-insights/chapter/:chapterId`
- **Method**: GET
- **Description**: Get AI-powered learning recommendations for a chapter (cached, with a daily limit)

#### Get Subject AI Insights
- **URL**: `/api/v1/topic-progress/ai-insights/subject/:subjectId`
- **Method**: GET
- **Description**: Get AI-powered learning recommendations for a subject

### Section Management APIs

#### Create Section
- **URL**: `/api/v1/sections`
- **Method**: POST
- **Description**: Create a new class section (e.g., "9th-A"). For a principal, `schoolId` is always their own school
- **Request Body**:
  ```json
  {
    "name": "A",
    "schoolId": "school_id",
    "classId": "class_id"
  }
  ```

#### Get Sections by School and Class
- **URL**: `/api/v1/sections/school/:schoolId/class/:classId`
- **Method**: GET
- **Description**: Get all sections for a specific school and class

### Teacher-Student APIs

#### Assign Students to Teacher
- **URL**: `/api/v1/teacher-students/bulk`
- **Method**: POST
- **Description**: Link students to teachers (teacher or principal)
- **Request Body** (an array):
  ```json
  [
    {
      "teacher_id": "...",
      "student_id": "...",
      "class_id": "...",
      "_subject_id": "...",
      "school_id": "...",
      "section_id": "..."
    }
  ]
  ```

#### List Teacher-Student Links
- **URL**: `/api/v1/teacher-students`
- **Method**: GET
- **Description**: List the links, with filters

### Question Paper APIs

#### Generate Question Paper
- **URL**: `/api/v1/question-paper`
- **Method**: POST
- **Description**: Auto-generate a question paper based on criteria
- **Request Body**:
  ```json
  {
    "title": "Mid-Term Exam",
    "classId": "class_id",
    "subjectId": "subject_id",
    "chapterIds": ["chapter_id_1", "chapter_id_2"],
    "config": {
      "totalQuestions": 20,
      "difficultyMix": { "easy": 8, "medium": 8, "hard": 4 },
      "questionTypes": ["mcq", "fillblanks"],
      "includeAnswerKey": true
    },
    "duration": 60,
    "schoolName": "Delhi Public School",
    "examName": "Term 1 Examination",
    "instructions": ["All questions are compulsory"]
  }
  ```

`difficultyMix` holds question counts that must add up to `totalQuestions`; `config.typeCounts` (a count per question type) can be sent instead.

#### Public Paper Generation (Lead Magnet)
- **URL**: `/api/v1/question-paper/public/generate`
- **Method**: POST
- **Description**: Generate a free paper for a prospective lead. The browser builds the PDF or Word file.
- **Request Body**:
  ```json
  {
    "leadParams": {
      "name": "John Doe",
      "schoolName": "Greenwood High",
      "contactInfo": "9876543210"
    },
    "paperParams": {
      "classId": "...",
      "subjectId": "...",
      "chapterIds": ["..."],
      "config": { "typeCounts": { "mcq": 10, "fillblanks": 5 } }
    }
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "message": "Question paper generated...",
    "data": { "_id": "paper_id", "totalMarks": 50, ... }
  }
  ```

#### Get Paper Preview
- **URL**: `/api/v1/question-paper/:paperId/preview`
- **Method**: GET
- **Description**: Get paper details with full question content for preview
- **Parameters**: `paperId` (in URL)

#### Download PDF
- **URL**: `/api/v1/question-paper/:paperId/pdf`
- **Method**: GET
- **Description**: Download the generated question paper as a PDF file
- **Parameters**: `paperId` (in URL)
- **Response**: PDF File Blob

#### Get Paper History
- **URL**: `/api/v1/question-paper/history`
- **Method**: GET
- **Description**: Get all papers generated by the logged-in teacher
- **Query Params**: `page`, `limit`, `classId`, `subjectId`
- **Response**:
  ```json
  {
    "success": true,
    "data": [ { "_id": "...", "title": "..." } ],
    "pagination": { "total": 20, "page": 1, "limit": 10, "totalPages": 2 }
  }
  ```

#### Delete Paper
- **URL**: `/api/v1/question-paper/:paperId`
- **Method**: DELETE
- **Description**: Soft delete a question paper

### Quiz APIs

#### Create Quiz (Teacher)
- **URL**: `/api/v1/quiz`
- **Method**: POST
- **Description**: Create a new quiz in draft status.
- **Request Body**:
  ```json
  {
    "title": "Algebra Weekly Quiz",
    "classId": "...",
    "subjectId": "...",
    "settings": {
      "timeLimit": 30,
      "allowedAttempts": 1
    }
  }
  ```

#### Start Quiz (Student)
- **URL**: `/api/v1/quiz/:quizId/start`
- **Method**: POST
- **Description**: Start an attempt for a published quiz, or resume the one in progress. Returns `{ attempt, questions, quiz }`; questions never include answers.

#### Submit Answer
- **URL**: `/api/v1/quiz/attempt/:attemptId/answer`
- **Method**: POST
- **Request Body**: `{ "quizQuestionId": "...", "selectedAnswer": "..." }`

### Teacher Dashboard APIs

`:teacherId` is always the signed-in teacher's own id (a SuperAdmin may use any); other ids get `403 NOT_YOUR_DATA`.

#### Get Subject Overview
- **URL**: `/api/v1/teacher-dashboard/:teacherId/subject/:subjectId/dashboard`
- **Method**: GET
- **Description**: Returns chapter-wise progress, weak topics, and class activity.

#### Get Student Activity
- **URL**: `/api/v1/teacher-dashboard/:teacherId/subject/:subjectId/activity`
- **Method**: GET

### Supporting APIs

#### Get Leaderboard
- **URL**: `/api/v1/leaderboard` (this week) and `/api/v1/leaderboard/subject/:subjectId` (all-time, one subject)
- **Method**: GET
- **Description**: Top 10 students by distinct correct answers. The main board counts answers from Monday 00:00 IST and returns `{ userId, name (first name), totalScore, totalQuestions, accuracy }`.

#### Submit Feedback
- **URL**: `/api/v1/feedback`
- **Method**: POST
- **Request Body**: `{ "name": "...", "feedback": "...", "category": "idea" }` (public; see the module reference for all fields)

#### AI System (SuperAdmin)
- **URL**: `/api/v1/admin/system/llm/{status,models,test,active,reset,features/:feature}`
- **Methods**: `GET /status`, `GET /models?provider=&freeOnly=`, `POST /test` `{ provider?, model?, temperature?, feature? }`, `POST /active` `{ provider, model }`, `POST /reset`, `POST /features/:feature` `{ provider?, model?, temperature? }`, `POST /features/:feature/reset`
- **Description**: Shows, tests and switches the AI Service's live LLM (instant, no restart), and sets a model per AI feature. Proxies the AI Service `/v1/admin/llm/*`. See [API Reference](../../reference/api-reference.md#20-ai-system-llm).

### Profile APIs

#### Change Name
- **URL**: `/api/v1/profile/name`
- **Method**: PUT
- **Request Body**: `{ "name": "..." }` (2–100 characters)

#### Change Email
- **URL**: `/api/v1/profile/email/request-change`, then `/api/v1/profile/email/confirm-change`
- **Method**: POST
- **Request Body**: `{ "email": "new@example.com" }`, then `{ "code": "123456" }`
- **Description**: The code is sent to the new address and expires after 10 minutes. The email changes only when the code is confirmed. Limited to 10 requests per 15 minutes per IP.

### Referral APIs

#### Get My Referral Summary
- **URL**: `/api/v1/referral/my-code`
- **Method**: GET
- **Description**: Invite code and link, friends who joined, rewards (practice-paper credits), milestones, and who referred you.

#### Redeem a Practice Paper
- **URL**: `/api/v1/referral/rewards/practice-paper`
- **Method**: POST
- **Request Body**: `{ "chapterId": "..." }`
- **Description**: Spends one credit on a 20-question paper with an answer key. Credits are earned when an invited friend answers 3 questions (both sides get one).

### Challenge APIs

#### Create a Challenge
- **URL**: `/api/v1/challenges`
- **Method**: POST
- **Request Body**: `{ "sessionId": "..." }`
- **Description**: Turns a finished session (at least 3 multiple-choice answers) into a share link `/c/:code`.

#### Play a Challenge
- **URL**: `/api/v1/challenges/:code` (GET), `/api/v1/challenges/:code/attempts` (POST)
- **Request Body**: `{ "answers": [{ "questionId": "...", "selected": "..." }], "name": "..." }`
- **Description**: No login needed. Questions come without answers; the play is scored on the server. Guests receive a `claimToken` to link the play after signing up (`POST /api/v1/challenges/attempts/:attemptId/claim`).

### Teacher Class Link APIs

#### Create a Class Link
- **URL**: `/api/v1/teacher-classes`
- **Method**: POST
- **Request Body**: `{ "classId": "...", "subjectId": "...", "sectionName": "B", "expectedStudents": 35 }`
- **Description**: Returns a `/join/:code` link. Students join with `POST /api/v1/teacher-classes/join/:code`; the teacher sees progress at `GET /api/v1/teacher-classes/mine`.

### Notification APIs

#### List Notifications
- **URL**: `/api/v1/notifications`
- **Method**: GET
- **Query Params**: `before` (cursor from the previous page), `limit` (max 50, default 20)

#### Unread Count / Mark Read
- **URL**: `/api/v1/notifications/unread-count` (GET), `/api/v1/notifications/read` (POST)
- **Request Body** (mark read): `{ "ids": ["..."] }` or `{ "all": true }`

### New Models (Added)

### StudentTopicProgress Model
```javascript
{
  userId: ObjectId,           // Reference to User
  subjectId: ObjectId,        // Reference to Subject
  chapterId: ObjectId,        // Reference to Chapter
  topicId: ObjectId,          // Reference to Topic
  totalAttempts: Number,      // Total questions attempted
  easyAttempts: Number,       // Easy questions attempted
  mediumAttempts: Number,     // Medium questions attempted
  hardAttempts: Number,       // Hard questions attempted
  easyCorrect: Number,        // Easy correct answers
  mediumCorrect: Number,      // Medium correct answers
  hardCorrect: Number,        // Hard correct answers
  avgTimeSpent: Number,       // Average time in seconds
  lastPracticedAt: Date,      // Last practice timestamp
  masteryScore: Number,       // 0.0 - 1.0 (weighted score)
  masteryState: String        // enum: ['WEAK', 'LEARNING', 'PRACTICING', 'MASTERED']
}
```

### QuestionPaper Model
```javascript
{
  createdBy: ObjectId,        // Reference to User (Teacher)
  title: String,              // Paper Title
  classId: ObjectId,          // Reference to Class
  subjectId: ObjectId,        // Reference to Subject
  chapterIds: [ObjectId],     // Selected Chapters
  config: {
    totalQuestions: Number,
    difficultyMix: {
      easy: Number,
      medium: Number,
      hard: Number
    },
    questionTypes: [String],  // ['mcq', 'fillblanks']
    includeAnswerKey: Boolean
  },
  questionIds: [ObjectId],    // Specific selected questions
  header: Object,             // Session, class-section, exam date
  items: [Object],            // The teacher's edited paper, in print order
  totalMarks: Number,
  duration: Number,           // in minutes
  schoolName: String,
  examName: String,
  instructions: [String],
  status: String,             // 'generated', 'failed'
  isDeleted: Boolean
}
```

### Section Model
```javascript
{
  name: String,               // Section name (e.g., "A", "B")
  schoolId: ObjectId,         // Reference to School
  classId: ObjectId,          // Reference to Class
  displayName: String,
  medium: String,             // null = the school's medium
  classTeacherId: ObjectId,
  maxStrength: Number,        // Default: 40
  currentStrength: Number,
  isActive: Boolean           // Default: true
}
```

### ChapterTopics Model
```javascript
{
  chapterId: ObjectId,        // Reference to Chapter
  topicId: ObjectId,          // Reference to Topic
  classId: ObjectId,
  subjectId: ObjectId,
  order: Number
}
```

### Quiz Model
```javascript
{
  createdBy: ObjectId,
  title: String,
  status: String,             // 'draft', 'published', 'closed'
  settings: {
    timeLimit: Number,
    allowedAttempts: Number,
    passingPercentage: Number
  }
}
```

### Lead Model
```javascript
{
  name: String,
  schoolName: String,
  contactInfo: String,
  paperId: ObjectId,
  source: String              // Default: 'public_paper_generator'
}
```

## Setup and Development

### Prerequisites
- Node.js 22 (the version CI uses)
- MongoDB
- npm

### Installation
1. Clone the repository
2. Install dependencies:
```bash
npm install
```

### Key Environment Variables

| Variable | Description |
|---|---|
| `DATABASE_URL` | MongoDB connection string. Required: the server exits without it |
| `PORT` | Server port (default 4000) |
| `BREVO_API_KEY` or `SENDGRID_API_KEY`, `EMAIL` | Email sending and the "from" address; Brevo is used when its key is set |
| `AI_ENDPOINT` | AI Service base URL (e.g. `http://localhost:8000`) — paths appended in code |
| `AI_SERVICE_API_KEY` | Shared secret sent as the `x-api-key` header on every AI Service call |
| `FRONTEND_URL` | Frontend base URL used in email and share links (password reset, invite links, challenge links) |
| `GOOGLE_CLIENT_ID` | Google OAuth Web client ID |
| `GOOGLE_CLIENT_ID_ANDROID` | Google OAuth Android client ID |
| `GOOGLE_CLIENT_ID_IOS` | Google OAuth iOS client ID |
| `JWT_SECRET` | Secret for signing JWT tokens. Required: the server exits without it |
| `CORS_ORIGINS` | Extra allowed browser origins, comma-separated, added to `FRONTEND_URL` (and the Vite dev origins outside production) |
| `COOKIE_SAMESITE`, `COOKIE_SECURE`, `COOKIE_DOMAIN` | Options for the `aa_at` and `aa_rt` auth cookies. Defaults: `lax`, `Secure` in production, no domain |
| `REDIS_URL` | Optional. Shared cache and daily counters through Redis; an in-process LRU is used when unset (`CACHE_MAX_KEYS`, default 5000) |
| `AI_INSIGHTS_DAILY_LIMIT`, `AI_TEACHER_INSIGHTS_DAILY_LIMIT`, `AI_AGENT_DAILY_LIMIT` | Daily AI limits per user: fresh insights (default 20), teacher class insights (30) and teacher generations (40). Reset at midnight IST |
| `LEADERBOARD_CACHE_SEC`, `MAX_STUDENT_LIST` | Leaderboard cache window (default 120 seconds) and the cap on `GET /student/get-all` (default 5000) |
| `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` | Phone push notifications (web push). Optional: if any of the three is missing, push stays off and the bell works as before. Generate the key pair once with `npx web-push generate-vapid-keys`, and **never change it**: every phone that turned alerts on is tied to the public key, so a new key silently stops them all. `VAPID_SUBJECT` is a contact address such as `mailto:` plus a support email |

### Question Generation Configuration
The following environment variables control the non-blocking question generation pipeline:

| Variable | Default | Description |
|---|---|---|
| `QUESTION_PREFETCH_AHEAD` | `10` | Warm next batch when this many questions remain |
| `QUESTION_FIRST_BATCH_SIZE` | `5` | Small fast first batch so the poller serves questions in one cycle |
| `QUESTION_BATCH_SIZE` | `30` | Total pool per generation run (first + remainder) |
| `QUESTION_FIRST_BATCH_MAX_RETRIES` | `1` | LLM attempts for first batch (1 = no retry, avoids time-to-first-question delay) |
| `QUESTION_MIN_NEW_PER_RUN` | `3` | Minimum new questions per AI run to avoid low-yield flag |
| `QUESTION_LOW_YIELD_LIMIT` | `2` | Consecutive low-yield runs before marking chapter as mastered |
| `QUESTION_HARD_CAP` | `300` | Absolute ceiling — total questions per chapter-selection before forced mastery |
| `QUESTION_PREWARM_ON_UPLOAD` | `false` | Set to `true` to pre-warm question pool on chapter PDF upload |
| `QUESTION_PREWARM_TYPES` | `mcq` | CSV of question types to pre-warm |
| `QUESTION_PREWARM_DIFFICULTIES` | `Easy,Medium,Hard` | CSV of difficulties to pre-warm |

### Development
Run the server in development mode with auto-reload:
```bash
npm run dev
```

Run the server in production mode:
```bash
npm start
```

## Curriculum Data

Classes 6–12, subjects and chapters are seeded into the database by local seed scripts under `scripts/`. That directory is **not tracked in git** (gitignored), so a fresh checkout may not contain the scripts; ask the team for the current seed set if you need to rebuild a local database from scratch. The deployed environment already has the full curriculum. The school-only classes (Nursery to 5th) come from the tracked script `npm run seed:school-classes`.

## Notes

- Content models (class, subject, chapter, section) carry an `isActive` flag
- All timestamps are in ISO format
- All IDs are MongoDB ObjectIds
- Error responses follow the format:
  ```json
  {
    "success": false,
    "message": "Error message",
    "code": "MACHINE_READABLE_CODE"
  }
  ```

## Error Handling

All endpoints include proper error handling for:
- Missing required fields
- Invalid field values
- Database errors
- Invalid ObjectId formats
- Not found resources

## Example Usage

### Get Easy MCQ Questions for a Chapter
```http
GET /api/v1/questions/chapter/65f1a2b3c4d5e6f7a8b9c0d1/type/mcq/difficulty/Easy
```

### Get Hard Fill-in-the-Blank Questions for a Chapter
```http
GET /api/v1/questions/chapter/65f1a2b3c4d5e6f7a8b9c0d1/type/fillblanks/difficulty/Hard
```


---
title: "AskAide AI - Database Schema"
description: "The Mongoose schema reference: core models, question and answer models, progress tracking, relationships, and supporting models."
sidebar_position: 450
---

# AskAide AI - Database Schema

**Last Updated:** 2026-12-29  
**Database:** MongoDB with Mongoose ODM (74 registered models)

---

## Entity Relationship Overview

```
School (1) ──→ (N) Section ──→ Class
                      │
                      ↓
User ──→ Role (student/teacher/principal/parent/admin)
  │
  ├──→ School (optional)
  ├──→ Class (for students)
  └──→ TeacherStudent (linking)

Class (1) ──→ (N) Subject (1) ──→ (N) Chapter (N) ←──→ (M) Topic
                                          │
                                          ↓
                                    Question ──→ Topic
                                          │
                                          ↓
                                    UserAnswer ──→ StudentTopicProgress

User ──→ Referral (one code) ──→ referrals[] (invited friends)
User ──→ Challenge (from one Session) ──→ (N) ChallengeAttempt
User (teacher) ──→ TeacherClass (join link) ──→ (N) TeacherStudent (joinedVia)
User ──→ (N) Notification, (N) UserActivityDay
School ──→ (N) FeeStructure, FeeInvoice, FeePayment, AttendanceDay, TimetableVersion, MarkSheet, ReportCard, Notice, TcCertificate, PromotionRun
Student ──→ (N) StudentYear (one per finished school year)
Section ──→ classTeacherId ──→ User (teacher)
```

---

## Core Models

### User
**File:** `src/shared/models/user.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| _id | ObjectId | PRIMARY KEY | Auto-generated |
| userName | String | UNIQUE, REQUIRED | Login name |
| email | String | UNIQUE, REQUIRED | User email (can be changed after verifying a code) |
| password | String | REQUIRED for `provider: 'email'`, `select: false` | bcrypt hashed |
| provider | String | ENUM, DEFAULT: email | email, google |
| googleId | String | INDEX, SPARSE | Google account ID |
| accountType | String | REQUIRED, ENUM | SuperAdmin, Principal, Parent, Teacher, Student, NormalUser |
| name | String | REQUIRED | Display name |
| active | Boolean | DEFAULT: true | Account active flag |
| approved | Boolean | DEFAULT: true | Set to `true` at signup; SuperAdmin can toggle it from `/admin` |
| emailVerified | Boolean | no default | `false` after an email signup until the confirmation link is clicked; `true` for Google signups and after a confirmed email change. Accounts created before 2026-11-19, and imported ones, have no value and are never asked |
| emailVerifyTokenHash | String | `select: false`, sparse index | SHA-256 of the single-use confirmation token (the token itself is only in the email) |
| emailVerifyExpires | Date | `select: false` | The link works until this time (7 days after it is sent) |
| emailOptOut | Boolean | DEFAULT: false | Opted out of emails |
| additionalDetails | ObjectId | REF: Profile, REQUIRED | Profile document |
| image | String | REQUIRED | Profile image URL |
| token, resetPasswordExpires | String, Date | | Hashed password-reset token and its expiry |
| emailOptOutAt | Date | | When the user opted out of emails |
| class | [ObjectId] | REF: Class | Classes the student can practise |
| subject | [ObjectId] | REF: Subject | Subjects |
| schoolId | ObjectId | REF: School | For institutional users and teachers with class links |
| admissionNo | String | MAX: 30, DEFAULT: null | School admission number, set for school-imported students. Unique per school (partial index on `schoolId` + `admissionNo`) |
| sectionId | ObjectId | REF: Section | Class list the student is on (attendance, marks and billing check entries against it) |
| leftSchoolAt | Date | DEFAULT: null | Set when a TC is issued (cleared if the principal cancels it); the student keeps their history but gets no new attendance or fee bills |
| studentRecord | Object | OPTIONAL | School record printed on the TC and report card: `dateOfBirth`, `gender` (Male, Female, Other), `fatherName`, `motherName`, `guardianName`, `category` (General, SC, ST, OBC, EWS), `nationality`, `admissionDate`, `admissionClass`, `pen` (11 digits), `apaar` (12 digits), `address` (MAX 300, one line). There is deliberately no Aadhaar field |
| loginSlipAt | Date | DEFAULT: null | Set for a parent or student login issued on a printed password slip; only these accounts accept the loose slip ID. With `lastLoginAt` it gives the slip state: `new`, `not-used` (no sign-in since the slip) or `using`; an account that has signed in but has no slip counts as `using` |
| isDemo | Boolean | DEFAULT: false | Account of the public demo school. Rebuilt nightly, never emailed, excluded from metrics, cannot change its identity |
| lastLoginAt | Date | | Last login |
| loginCount | Number | DEFAULT: 0 | Logins |
| studyClass | Object | OPTIONAL | Class practised by a student without a school: `classId`, `grade`, `updatedAt`, `source` (`sessions` or `wizard`) |
| deletedAt, purgedAt | Date | | Set when the account is deleted, and when its personal data is erased 30 days later |
| deletedOriginal | Object | | Original email, user name and Google id, kept until erasure so the account can be restored |
| signupVia | String | ENUM | `board-sprint` for accounts made at Buy from an email alone |
| lastActiveAt | Date | | Last signed-in request (updated at most every 15 minutes) |
| acquisition | Object | | First-touch attribution: `source` (referral, challenge, class, organic), `ref`, `utmSource`, `utmMedium`, `utmCampaign`, `landingPath`, `firstSeenAt` |
| createdAt | Date | AUTO | Timestamp |
| updatedAt | Date | AUTO | Timestamp |

**Indexes:** `userName` (unique), `email` (unique), `googleId` (sparse), `{ schoolId, admissionNo }` (unique, partial), `{ sectionId, accountType }` (partial), `{ schoolId, studentRecord.apaar }` (unique, partial: one APAAR ID per school)

---

### Profile
**File:** `src/shared/models/profile.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| gender | String | DEFAULT: null | Gender |
| dateOfBirth | Date | DEFAULT: null | Date of birth |
| about | String | DEFAULT: null | About text |
| contactNumber | String | DEFAULT: null | Phone number |
| achievements | [Object] | | Earned badges: `id`, `title`, `description`, `earnedDate`, `icon` |

The user points to its profile through `User.additionalDetails`; a profile holds no user id.

---

### School
**File:** `src/modules/school/models/school.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolName | String | REQUIRED | School name |
| schoolCode | String | REQUIRED, UNIQUE | School code |
| address, phone, email, website, board | String | | Contact and board details (the letterhead on receipts, TCs and report cards). Saved by `PUT /school/:id` |
| currentAcademicYear | String | DEFAULT: null, MATCH `YYYY-YY` | The year every school screen opens on (for example `2026-27`). `null` means the calendar default, with the year starting in April (India time). Moved on by a year-end promotion and restored by its undo |
| mediums | [String] | ENUM (UDISE+ list), DEFAULT: [] | Medium or media of instruction: English, Hindi, Assamese, Bengali, Bodo, Gujarati, Kannada, Kashmiri, Konkani, Malayalam, Manipuri, Marathi, Nepali, Odia, Punjabi, Sanskrit, Sindhi, Tamil, Telugu, Urdu, Other |
| isDemo | Boolean | DEFAULT: false | The public demo school (rebuilt nightly, excluded from metrics) |
| kind | String | ENUM, DEFAULT: school | `school`, or `independent` for the private school created for a self-signed-up teacher's first class link |
| ownerTeacherId | ObjectId | REF: User | Teacher who owns an `independent` school |
| createdAt | Date | DEFAULT: now | Timestamp |

---

### Section
**File:** `src/modules/school/models/section.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| name | String | REQUIRED, uppercase | Section name (A, B, C) |
| displayName | String | | Label such as `9th - A`, filled in on save |
| maxStrength, currentStrength | Number | DEFAULT: 40, 0 | Capacity and head count |
| schoolId | ObjectId | REF: School, REQUIRED | School reference |
| classId | ObjectId | REF: Class, REQUIRED | Class reference |
| medium | String | ENUM (same list as `School.mediums`) or null, DEFAULT: null | Medium of instruction for this section; null means the school's own |
| classTeacherId | ObjectId | REF: User, DEFAULT: null | The class teacher (a teacher or principal of the same school). Once set, only they and the principal mark the day's attendance; marks also admit the subject's timetabled teacher |
| isActive | Boolean | DEFAULT: true | Soft delete flag |

**Indexes:** `{ schoolId, classId, name }` (unique compound)

---

### Class
**File:** `src/modules/content/models/class.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| grade | Number | REQUIRED, UNIQUE, MIN: -2, MAX: 12 | Numeric grade: Nursery is -2, LKG -1, UKG 0 |
| name | String | REQUIRED, ENUM, UNIQUE | Nursery, LKG, UKG, 1st to 12th. Must match the grade |
| schoolOnly | Boolean | DEFAULT: false | Set from the grade: true for Nursery to 5th. School-only classes are used by the school office and hidden from every practice screen |
| isActive | Boolean | DEFAULT: true | Soft delete flag |

---

### Subject
**File:** `src/modules/content/models/subject.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| name | String | REQUIRED, ENUM | Mathematics, Physics, Chemistry, Science, Biology, English, Hindi, Social Studies, Computer Science, Economics, Business Studies, Accountancy, EVS, Computer, General Knowledge, Drawing |
| code | String | REQUIRED, uppercase | Short code; defaults to the first three letters of the name |
| classId | ObjectId | REF: Class, REQUIRED | Class reference |
| isActive | Boolean | DEFAULT: true | Soft delete flag |
| schoolOnly | Boolean | DEFAULT: false | Used by the school office only |

**Indexes:** `{ name, classId }` (unique), `{ classId, isActive, name }`

---

### Chapter
**File:** `src/modules/content/models/chapter.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| name | String | REQUIRED | Chapter name |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject reference |
| classId | ObjectId | REF: Class, REQUIRED | Class reference |
| description | String | | Description |
| order | Number | REQUIRED | Display order |
| isActive | Boolean | DEFAULT: true | Soft delete flag |
| hidden | Boolean | DEFAULT: false | Test/internal content, filtered out with `hidden: { $ne: true }` |
| ragIndexed | Boolean | DEFAULT: false | Whether the chapter PDF has been ingested into the AI service's vector store (the PDF itself is not stored) |
| createdAt | Date | DEFAULT: now | Timestamp |

**Indexes:** `{ name, subjectId, classId }` (unique), `{ subjectId, isActive, order }`

---

### Topic
**File:** `src/modules/content/models/topic.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| title | String | REQUIRED | Topic title |
| slug | String | REQUIRED | Slug built from the topic and class |
| description | String | | Topic description |
| keywords | [String] | | Keywords |
| status | String | ENUM, DEFAULT: active | active, inactive |
| createdAt, updatedAt | Date | AUTO | Timestamps |

---

### ChapterTopics
**File:** `src/modules/content/models/chapterTopics.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter reference |
| topicId | ObjectId | REF: Topic, REQUIRED | Topic reference |
| classId | ObjectId | REF: Class, REQUIRED | Class reference |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject reference |
| order | Number | REQUIRED | Position of the topic |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Purpose:** Many-to-many junction table. **Indexes:** `{ chapterId, topicId, classId, subjectId, order }` (unique)

---

## Question & Answer Models

### Question
**File:** `src/modules/questions/models/question.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter reference |
| topicIds | [ObjectId] | REF: Topic | Topics the question covers |
| questionText | String | REQUIRED | Question content |
| normalizedText | String | REQUIRED | SHA-256 of the normalised question text, set on save and used to drop duplicates |
| options | [String] | | MCQ options |
| correctAnswer | String | REQUIRED | Correct answer |
| explanation | String | REQUIRED | Answer explanation |
| questionType | String | REQUIRED, ENUM | mcq, fillblanks |
| difficulty | String | REQUIRED, ENUM | Easy, Medium, Hard |
| createdAt | Date | DEFAULT: now | Timestamp |

---

### QuestionGenerationJob
**File:** `src/modules/questions/models/questionGenerationJob.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter reference |
| questionType | String | REQUIRED | mcq, fillblanks |
| difficulty | String | REQUIRED | Normalised difficulty |
| status | String | ENUM, DEFAULT: processing | processing, completed, failed |
| stage | String | ENUM, DEFAULT: starting | What a `processing` run is doing: starting, writing (the AI call), saving. Returned in the poll response |
| errorMessage | String | | Error message if failed |
| contentComplete | Boolean | DEFAULT: false | The selection is tapped out (yield-based mastery) |
| lowYieldStreak | Number | DEFAULT: 0 | Consecutive runs that added too few new questions |
| failedAttempts | Number | DEFAULT: 0 | Consecutive failed runs. At 3 the auto-retry waits 6 hours instead of 2 minutes; any successful run resets it |
| lastHeartbeat | Date | DEFAULT: null | Written every 30 s by the process running the job. No beat for 90 s means the process died and the job is restarted. Missing on jobs started before heartbeats existed |
| createdAt, updatedAt | Date | AUTO | A `processing` job whose `updatedAt` is over 30 minutes old can be claimed again |

**Indexes:** `{ chapterId, questionType, difficulty }` (unique): at most one job per selection, which makes the atomic claim race-safe

---

### Session
**File:** `src/modules/progress/models/session.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | User reference |
| classId | ObjectId | REF: Class, REQUIRED | Class reference |
| subject | String | REQUIRED | Subject name |
| chapter | String | REQUIRED | Chapter name |
| questionType | String | REQUIRED, ENUM | mcq, fillblanks |
| difficulty | String | REQUIRED, ENUM | Easy, Medium, Hard |
| score | Number | DEFAULT: 0 | Final score |
| totalquestions | Number | DEFAULT: 0 | Questions answered |
| totalcorrectquestions | Number | DEFAULT: 0 | Correct answers |
| createdAt | Date | DEFAULT: now | Start time |
| endedAt | Date | | Session end time |

---

### UserAnswer
**File:** `src/modules/progress/models/userAnswer.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | User reference |
| sessionId | ObjectId | REF: Session, REQUIRED | Session reference |
| questionId | ObjectId | REF: Question, REQUIRED | Question reference |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject reference |
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter reference |
| selectedOption | String | REQUIRED | Chosen option |
| selectedAnswer | String | REQUIRED | Chosen answer |
| isCorrect | Boolean | REQUIRED | Correctness flag |
| timeSpent | Number | REQUIRED | Seconds taken |
| difficulty | String | REQUIRED, ENUM | easy, medium, hard (lowercase) |
| batchNumber | Number | REQUIRED | Batch within the session |
| sessionSequence | Number | REQUIRED | Position within the session |
| createdAt, updatedAt | Date | AUTO | Timestamps |

Topics are not stored on the answer; topic progress reads `Question.topicIds`.

---

## Progress Tracking

### StudentTopicProgress
**File:** `src/modules/progress/models/studentTopicProgress.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | User reference |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject reference |
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter reference |
| topicId | ObjectId | REF: Topic, REQUIRED | Topic reference |
| totalAttempts | Number | DEFAULT: 0 | Total questions attempted |
| easyAttempts | Number | DEFAULT: 0 | Easy questions attempted |
| mediumAttempts | Number | DEFAULT: 0 | Medium questions attempted |
| hardAttempts | Number | DEFAULT: 0 | Hard questions attempted |
| easyCorrect | Number | DEFAULT: 0 | Easy correct answers |
| mediumCorrect | Number | DEFAULT: 0 | Medium correct answers |
| hardCorrect | Number | DEFAULT: 0 | Hard correct answers |
| avgTimeSpent | Number | | Average time in seconds |
| distinctQuestionIds | [ObjectId] | DEFAULT: [] | Different questions answered (evidence for the higher mastery states) |
| lastPracticedAt | Date | | Last practice timestamp |
| masteryScore | Number | 0.0 - 1.0 | Weighted mastery score |
| masteryState | String | ENUM | WEAK, LEARNING, PRACTICING, MASTERED |

**Indexes:** `{ userId, topicId, chapterId }` (unique)

**Mastery Calculation:**
```javascript
masteryScore = (easyCorrect × 0.25 + mediumCorrect × 0.35 + hardCorrect × 0.40) 
             / (easyAttempts × 0.25 + mediumAttempts × 0.35 + hardAttempts × 0.40)
```

Only tiers that were attempted count in both sums. A slow average time (over 60 seconds) multiplies the score by 0.9.

---

## Relationship Models

### TeacherStudent
**File:** `src/modules/teacher/models/teacherStudent.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| teacher_id | ObjectId | REF: User, REQUIRED | Teacher user reference |
| student_id | ObjectId | REF: User, REQUIRED | Student user reference |
| class_id | ObjectId | REF: Class, REQUIRED | Class |
| _subject_id | ObjectId | REF: Subject, REQUIRED | Subject |
| school_id | ObjectId | REF: School, REQUIRED | School |
| section_id | ObjectId | REF: Section | Section reference |
| joinedVia | ObjectId | REF: TeacherClass, INDEX | Set when the student joined through a class link |
| createdAt | Date | AUTO | Assignment date |

**Indexes:** `{ teacher_id, student_id, class_id, _subject_id, school_id }` (unique compound), `joinedVia`

---

### TeacherClass
**File:** `src/modules/teacher/models/teacherClass.model.js`

A teacher's class join link (`/join/:code`).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| code | String | REQUIRED, UNIQUE, uppercase | Join code |
| teacherId | ObjectId | REF: User, REQUIRED, INDEX | Teacher |
| schoolId | ObjectId | REF: School, REQUIRED | Teacher's school (or independent school) |
| classId | ObjectId | REF: Class, REQUIRED | Class |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject |
| sectionId | ObjectId | REF: Section, DEFAULT: null | Optional section |
| className, subjectName, sectionName | String | | Copied in for the public join page |
| expectedStudents | Number | MIN: 1, MAX: 300 | Class size the teacher expects |
| active | Boolean | DEFAULT: true | Turned-off links reject joins (410) |
| joinsCount | Number | DEFAULT: 0 | Students who joined |

**Indexes:** `code` (unique), `teacherId`, `{ teacherId, classId, subjectId, sectionId }`

---

## Supporting Models

### Achievement
**File:** `src/modules/supporting/models/achievement.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String | REQUIRED, UNIQUE | Badge id |
| title | String | REQUIRED | Badge title |
| description | String | REQUIRED | Description |
| icon | String | REQUIRED | Icon |

Earned badges are stored on `Profile.achievements`.

---

### OTP
**File:** `src/shared/models/otp.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| email | String | REQUIRED | User email |
| otp | String | REQUIRED | SHA-256 of the 6-digit OTP |
| attempts | Number | DEFAULT: 0 | Wrong tries so far |
| createdAt | Date | DEFAULT: now (per document) | Creation time; also drives the expiry |

**Indexes:** TTL index on `createdAt` (5 minutes). This is the only OTP model: the auth module re-exports it, and `createdAt` is a per-document default so each code expires 5 minutes after its own creation.

---

### UserActivityDay
**File:** `src/shared/models/userActivityDay.model.js`

One row per user per IST calendar day on which they made any signed-in request. Written by the `auth` middleware (`src/shared/utils/activityTracker.js`), at most once per user every 15 minutes.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | User reference |
| day | String | REQUIRED | `YYYY-MM-DD` in Asia/Kolkata |
| accountType | String | | Role at the time |
| firstSeenAt | Date | | First request that day |
| lastSeenAt | Date | | Latest recorded request that day |

**Indexes:** `{ userId, day }` (unique compound), `{ day, accountType }`

---

### EmailChangeRequest
**File:** `src/modules/user/models/emailChangeRequest.model.js`

A pending change of a user's login email. The code goes to the new address; the email changes only after it is entered.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED, UNIQUE | One pending request per user (asking again replaces it) |
| newEmail | String | REQUIRED, lowercase | Requested address |
| codeHash | String | REQUIRED | SHA-256 of the 6-digit code (the code is never stored) |
| attempts | Number | DEFAULT: 0 | Wrong tries (max 5) |
| expiresAt | Date | REQUIRED | 10 minutes after the request |

**Indexes:** `userId` (unique), TTL index on `expiresAt`

---

### ApiLog
**File:** `src/modules/supporting/models/apiLog.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| correlationId | String | | Request id |
| method | String | REQUIRED, ENUM | GET, POST, PUT, DELETE, PATCH |
| endpoint | String | REQUIRED | Path without the query string |
| query, body | Mixed | | Query and masked request body |
| responseStatus | Number | REQUIRED | Response status |
| responseBody | Mixed | | Kept for errors |
| userId | ObjectId | REF: User | Authenticated user |
| sessionId | ObjectId | REF: Session | Session, when present |
| ip, userAgent | String | | Client details |
| processingTime | Number | REQUIRED | Request duration (ms) |
| error | String | | Error message |
| createdAt | Date | DEFAULT: now | Timestamp |

**Indexes:** `{ endpoint, createdAt }`, `{ userId, createdAt }`, `correlationId`, TTL on `createdAt` (30 days)

---

## Quiz Module

### Quiz
**File:** `src/modules/quiz/models/quiz.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| _id | ObjectId | PRIMARY KEY | Auto-generated |
| createdBy | ObjectId | REF: User | Teacher who created |
| title | String | REQUIRED | Quiz title |
| description | String | | Optional description |
| classId | ObjectId | REF: Class | Target class |
| subjectId | ObjectId | REF: Subject | Target subject |
| chapterIds | [ObjectId] | REF: Chapter | Covered chapters |
| sectionIds | [ObjectId] | REF: Section | Target sections |
| settings.timeLimit | Number | DEFAULT: null | Minutes (null = no limit) |
| settings.shuffleQuestions | Boolean | DEFAULT: false | Randomize question order |
| settings.shuffleOptions | Boolean | DEFAULT: false | Randomize option order |
| settings.showAnswersAfter | String | ENUM | immediately, submission, deadline, never |
| settings.allowedAttempts | Number | DEFAULT: 1 | Max attempts (null = unlimited) |
| settings.passingPercentage | Number | DEFAULT: 50 | Pass threshold |
| settings.deadline | Date | DEFAULT: null | Optional deadline |
| status | String | ENUM | draft, published, closed |
| totalQuestions | Number | DEFAULT: 0 | Question count |
| totalMarks | Number | DEFAULT: 0 | Total available marks |
| publishedAt | Date | | Publication timestamp |
| closedAt | Date | | Closure timestamp |
| isDeleted | Boolean | DEFAULT: false | Soft delete flag |
| deletedAt | Date | DEFAULT: null | When it was deleted |

**Indexes:** `{ createdBy, status }`, `{ classId, subjectId, status }`, `{ status, settings.deadline }`

---

### QuizQuestion
**File:** `src/modules/quiz/models/quizQuestion.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| quizId | ObjectId | REF: Quiz | Parent quiz |
| questionId | ObjectId | REF: Question | Question bank reference |
| order | Number | REQUIRED | Display order |
| marks | Number | DEFAULT: 1 | Points for this question |
| isCustom | Boolean | DEFAULT: false | Custom question flag |
| customQuestion | Object | | Optional custom question data |
| customQuestion.questionText | String | | Question text |
| customQuestion.options | [Object] | | MCQ options |
| customQuestion.correctAnswer | String | | Correct answer |
| customQuestion.explanation | String | | Answer explanation |
| customQuestion.questionType | String | ENUM | mcq, fillblanks |
| customQuestion.difficulty | String | ENUM | Easy, Medium, Hard |

**Indexes:** `{ quizId, order }`

---

### QuizAttempt
**File:** `src/modules/quiz/models/quizAttempt.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| studentId | ObjectId | REF: User, REQUIRED | Student reference |
| quizId | ObjectId | REF: Quiz, REQUIRED | Quiz reference |
| attemptNumber | Number | REQUIRED | Attempt sequence (1st, 2nd, etc.) |
| startedAt | Date | | Attempt start time |
| submittedAt | Date | | Submission time |
| timeSpent | Number | | Seconds spent |
| status | String | REQUIRED, ENUM | in_progress, completed, abandoned |
| totalQuestions | Number | REQUIRED | Questions in quiz |
| totalAnswers | Number | | Questions answered |
| totalCorrectAnswers | Number | | Correct answers |
| score | Number | | Marks obtained |
| percentage | Number | | Calculated percentage |
| passed | Boolean | | Based on passingPercentage |

**Indexes:** `{ studentId, quizId }`, `{ quizId, status }`, `{ studentId, quizId, attemptNumber }` (unique)

---

### QuizAnswer
**File:** `src/modules/quiz/models/quizAnswer.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| quizAttemptId | ObjectId | REF: QuizAttempt, REQUIRED | Attempt reference |
| quizQuestionId | ObjectId | REF: QuizQuestion, REQUIRED | Question reference |
| selectedAnswer | String | REQUIRED | Student's answer |
| isCorrect | Boolean | REQUIRED | Correctness flag |
| marksObtained | Number | REQUIRED | Points for this answer |
| answeredAt | Date | DEFAULT: now | Answer timestamp |
| timeTaken | Number | REQUIRED | Seconds for this question |

**Indexes:** `{ quizAttemptId }`, `{ quizQuestionId }`, `{ quizAttemptId, answeredAt }`

---

### Lead
**File:** `src/modules/question-paper/models/lead.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| name | String | REQUIRED | Prospect name |
| schoolName | String | REQUIRED | Prospect school |
| contactInfo | String | REQUIRED | Contact details |
| paperId | ObjectId | REF: QuestionPaper | Paper requested |
| source | String | DEFAULT: 'public_paper_generator' | Lead source |
| createdAt, updatedAt | Date | AUTO | Timestamps |

---

## Additional Models

### QuestionPaper
**File:** `src/modules/question-paper/models/questionPaper.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| createdBy | ObjectId | REF: User | Teacher who generated; optional for public papers |
| title | String | REQUIRED | Paper title |
| classId | ObjectId | REF: Class, REQUIRED | Target class |
| subjectId | ObjectId | REF: Subject, REQUIRED | Target subject |
| chapterIds | [ObjectId] | REF: Chapter | Covered chapters |
| config | Object | | `totalQuestions` (1–100), `difficultyMix` (`easy`/`medium`/`hard`), `questionTypes` (ENUM: mcq, fillblanks, assertion, short2, short3, long5, case), `includeAnswerKey` (DEFAULT: true) |
| questionIds | [ObjectId] | REF: Question | Practice-bank questions on the paper (kept in sync with `items`; written types are only in `items`) |
| totalMarks | Number | DEFAULT: 0 | Sum of item marks |
| duration | Number | DEFAULT: 60 | Exam duration in minutes |
| schoolName | String | | School name for header |
| examName | String | DEFAULT: 'Examination' | Exam name (e.g., "Term 1") |
| instructions | [String] | | Exam instructions |
| header | Object | | Printed header the teacher fills in: `session`, `classSection`, `examDate` (free text), `autoInstructions` (rebuild instructions from the questions when true) |
| items | [Object] | | The teacher's edited paper, in print order — empty for papers made before editing existed (those are shown from `questionIds`). See below |
| status | String | ENUM | generated, failed |
| isDeleted | Boolean | DEFAULT: false | Soft delete flag |

**`items[]` entries** (`_id` is not stored):

| Field | Type | Description |
|-------|------|-------------|
| source | String, ENUM, REQUIRED | `bank` (from the question store) or `own` (the teacher wrote it) |
| questionId | ObjectId, REF: Question (`source: bank`) | For written types it points at `paperquestions` |
| type | String, ENUM, REQUIRED | mcq, fillblanks, assertion, short2, short3, long5, case |
| difficulty | String, ENUM | Easy, Medium, Hard — lets Swap keep the level |
| text | String, REQUIRED | Case-based: the passage |
| options | [String] | MCQ and assertion-reason options |
| answer | String, DEFAULT: '' | Written questions: the model solution |
| markingScheme | [Object] | Value points: `{ point, marks }` (each `_id` not stored) |
| parts | [Object] | Case-based: `{ text, marks, answer, markingScheme }` (each `_id` not stored) |
| marks | Number, DEFAULT: 1 | Marks follow the type (mcq/fillblanks/assertion 1, short2 2, short3 3, long5 5, case sum of parts) unless the teacher changed them |

**Indexes:** `{ createdBy: 1, createdAt: -1 }`, `{ classId: 1, subjectId: 1 }`

---

### PaperQuestion
**File:** `src/modules/question-paper/models/paperQuestion.model.js` · **MongoDB collection:** `paperquestions`

Written questions for printed question papers: assertion-reason, 2/3/5-mark answers, case-based. Kept **apart** from the student practice bank (`questions`) so practice, quizzes, SEO pages and stats never see these types. Written offline by ai-service `scripts/generate_paper_questions.py` (one chapter at a time, checked by a second model) as `draft`; a person reviews them and sets `live`. Paper generation, Swap and `/public/availability` counts only ever read `live` questions.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| classId | ObjectId | REF: Class, REQUIRED | Class |
| subjectId | ObjectId | REF: Subject, REQUIRED | Subject |
| chapterId | ObjectId | REF: Chapter, REQUIRED | Chapter it belongs to |
| type | String | ENUM, REQUIRED | assertion, short2, short3, long5, case |
| marks | Number | REQUIRED | 1 / 2 / 3 / 5 / 4 by type |
| difficulty | String | ENUM, DEFAULT: 'Medium' | Easy, Medium, Hard |
| text | String | REQUIRED | Case-based: the passage; assertion: "Assertion (A): …\nReason (R): …" |
| options | [String] | | Assertion-reason: the four standard CBSE options |
| correctOptionIndex | Number | DEFAULT: null | Assertion-reason only |
| answer | String | DEFAULT: '' | Model solution; assertion: the explanation |
| markingScheme | [Object] | | Value points: `{ point, marks }` (each `_id` not stored) |
| parts | [Object] | | Case-based: `{ text, marks, answer, markingScheme }` — 3 parts, 1 + 1 + 2 marks (each `_id` not stored) |
| status | String | ENUM, DEFAULT: 'draft' | draft, live, rejected |
| check | Mixed | | The checker model's verdict (`pass`/`fail`, issues, flags) |
| generator | Mixed | | Which model wrote it |
| fingerprint | String | REQUIRED | Unique per chapter, so re-runs never duplicate a question or undo a review |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ chapterId: 1, fingerprint: 1 }` (unique), `{ chapterId: 1, type: 1, status: 1 }`

---

### Referral
**File:** `src/modules/referral/models/referral.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED, UNIQUE | User who owns the code |
| referralCode | String | REQUIRED, UNIQUE, uppercase | 6-character invite code (no 0/O/1/I) |
| referrals | [Object] | | Invited friends, see below |
| totalRewards | Number | DEFAULT: 0 | Friends who earned this user a reward |
| paperCredits | Number | DEFAULT: 0, MIN: 0 | Practice-paper credits earned (both sides get one per activated friend) |
| papersUsed | Number | DEFAULT: 0, MIN: 0 | Credits spent |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**`referrals[]` entries:**

| Field | Type | Description |
|-------|------|-------------|
| referredUserId | ObjectId (REF: User) | The friend |
| referredName | String | Friend's name at signup |
| source | String (ENUM: link, challenge; DEFAULT: link) | How the friend arrived |
| challengeId | ObjectId (REF: Challenge) | Set when `source` is `challenge` |
| joinedAt | Date | When the friend was credited |
| activatedAt | Date (DEFAULT: null) | Set once the friend has answered 3 questions; rewards are given then |
| rewardClaimed | Boolean (DEFAULT: false) | `false` when the friend activated but the referrer was over the monthly cap |

**Indexes:** `userId` (unique), `referralCode` (unique), `referrals.referredUserId`

---

### Challenge
**File:** `src/modules/challenge/models/challenge.model.js`

A challenge-a-friend link (`/c/:code`): the questions a student answered in one session, frozen with their score.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| code | String | REQUIRED, UNIQUE, uppercase | Share code |
| ownerId | ObjectId | REF: User, REQUIRED, INDEX | Student who sent it |
| ownerName | String | REQUIRED | Owner's first name |
| sessionId | ObjectId | REF: Session, REQUIRED, UNIQUE | One challenge per session |
| classId, subjectId, chapterId | ObjectId | REF: Class / Subject / Chapter | Context |
| className, subjectName, chapterName | String | | Copied in for the public page |
| questionIds | [ObjectId] | REF: Question | 3 to 10 multiple-choice questions, in order |
| ownerScore | Number | REQUIRED, MIN: 0 | Owner's correct answers |
| total | Number | REQUIRED, MIN: 1 | Number of questions |
| attemptsCount | Number | DEFAULT: 0 | Plays so far |
| lastAttemptAt | Date | | Latest play |

**Indexes:** `code` (unique), `sessionId` (unique), `ownerId`

---

### ChallengeAttempt
**File:** `src/modules/challenge/models/challengeAttempt.model.js`

One friend's play of a challenge. Guests play without an account and claim the attempt after signing up.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| challengeId | ObjectId | REF: Challenge, REQUIRED | Challenge |
| userId | ObjectId | REF: User, DEFAULT: null | Player, null until a guest claims |
| name | String | | Guest's typed name, or the account's first name |
| answers | [Object] | | `{ questionId, selected, isCorrect }` per question |
| score | Number | REQUIRED, MIN: 0 | Correct answers (graded on the server) |
| total | Number | REQUIRED | Number of questions |
| outcome | String | REQUIRED, ENUM | won, lost, tie (from the player's side) |
| claimTokenHash | String | `select: false` | SHA-256 of the single-use claim token; removed once claimed |
| claimedAt | Date | | When the attempt was linked to an account |

**Indexes:** `{ challengeId, score: -1, createdAt: 1 }`, `{ userId, challengeId }`, `{ challengeId, userId }` (unique for signed-in players)

---

### Notification
**File:** `src/modules/notification/models/notification.model.js`

One row in a user's notification bell. Events with the same type and `groupKey` on the same IST day fold into one row.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | Who sees it |
| type | String | REQUIRED, ENUM | challenge_played, friend_joined, gift_unlocked, gift_reminder, badge_earned, class_joined, class_milestone, streak_reminder, homework_reminder, announcement, feedback_resolved, child_absent, child_absent_corrected |
| groupKey | String | REQUIRED | Target the events are grouped by (for example a challenge code or a class link) |
| day | String | REQUIRED | IST `YYYY-MM-DD`, or `once` for one-time events |
| count | Number | | Events folded into the row |
| actors | [String] | | First names behind the events, newest last (max 5) |
| data | Mixed | | Latest event's details, used to word the row |
| link | String | | Where tapping it goes |
| readAt | Date | | Null while unread |
| lastAt | Date | | Latest event |

**Indexes:** `{ userId, type, groupKey, day }` (unique compound), `{ userId, lastAt: -1 }`, `{ userId, readAt }`, `{ type, groupKey }` (every row of one event, used for announcement read counts and withdraw), TTL on `lastAt` (60 days)

---

### PushSubscription
**File:** `src/modules/notification/models/pushSubscription.model.js`

One phone or browser that turned on alerts (web push). Deleted when the user turns alerts off, on logout, when the push service reports the device gone (`404` or `410`), or when the account passes 10 devices (the oldest is dropped).

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED, INDEX | Who gets the alerts. A device another account turns alerts on for moves to that account |
| endpoint | String | REQUIRED, UNIQUE, MAX: 1000 | The browser push service address for this device |
| keys.p256dh | String | REQUIRED, MAX: 200 | The device's public key for encrypting the push |
| keys.auth | String | REQUIRED, MAX: 100 | The device's auth secret for the push |
| userAgent | String | MAX: 300, DEFAULT: null | The browser that subscribed |
| day | String | DEFAULT: null | IST `YYYY-MM-DD` of the last automatic push |
| sentToday | Number | DEFAULT: 0 | Automatic pushes sent on `day`; capped at 3 |
| lastSentAt | Date | DEFAULT: null | When the last automatic push was sent |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ userId }`, `{ endpoint }` (unique)

---

### Announcement
**File:** `src/modules/announcement/models/announcement.model.js`

A SuperAdmin message put into users' notification bells. Sending writes one `announcement` Notification row per user (its `groupKey` is this document's id). Withdrawing deletes those rows and keeps this record.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| title | String | REQUIRED, MAX: 80 | Heading |
| body | String | REQUIRED, MAX: 300 | Message |
| link | String | DEFAULT: null | In-app path opened when the row is tapped, for example `/study` |
| roles | [String] | ENUM, DEFAULT: [] | Student, Teacher, Principal, Parent, NormalUser, SuperAdmin |
| userIds | [ObjectId] | REF: User, DEFAULT: [] | Named recipients (up to 50); used instead of `roles` |
| schoolId | ObjectId | REF: School, DEFAULT: null | Only users of this school, when set |
| requestId | String | REQUIRED, UNIQUE | One id per Send click, so a repeat is refused (`409 DUPLICATE_ANNOUNCEMENT`) |
| status | String | ENUM, DEFAULT: sending | sending, sent, failed, withdrawn |
| sentCount | Number | DEFAULT: 0 | Bell rows written |
| pushedCount | Number | DEFAULT: null | Phones the push reached. Null while still sending, or when push is off on the server |
| sentBy | ObjectId | REF: User, REQUIRED | The SuperAdmin who sent it |
| sentAt, withdrawnAt | Date | DEFAULT: null | When it finished sending, and when it was withdrawn |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ requestId }` (unique), `{ createdAt: -1 }`

---

### Goal
**File:** `src/modules/goal/models/goal.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED, UNIQUE | Student reference |
| dailyGoal | Number | DEFAULT: 20, 5 to 200 | Questions per day target |
| currentProgress | Number | DEFAULT: 0 | Progress counter |
| lastResetDate | String | DEFAULT: null | Last daily reset day |
| createdAt, updatedAt | Date | AUTO | Timestamps |

---

### ParentStudent
**File:** `src/modules/parent/models/parentStudent.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| parent_id | ObjectId | REF: User, REQUIRED | Parent user |
| student_id | ObjectId | REF: User, REQUIRED | Linked student |
| school_id | ObjectId | REF: School, REQUIRED | School |
| class_id | ObjectId | REF: Class, REQUIRED | Class |
| section_id | ObjectId | REF: Section | Section |
| relationship | String | ENUM, DEFAULT: guardian | father, mother, guardian |
| isPrimary | Boolean | DEFAULT: true | Primary contact |
| notificationPreferences | Object | | `weeklyReport`, `dailyActivity`, `achievementAlerts`, `lowPerformanceAlerts` |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ parent_id, student_id, school_id }` (unique), `{ parent_id, isPrimary }`, `{ student_id }`

---

### Streak
**File:** `src/modules/progress/models/streak.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED, UNIQUE | Student reference |
| currentStreak | Number | DEFAULT: 0 | Consecutive days practiced |
| longestStreak | Number | DEFAULT: 0 | All-time best streak |
| lastPracticeDate | String | DEFAULT: null | Last practice date, `YYYY-MM-DD` (IST) |
| streakFreezes.total | Number | DEFAULT: 1 | Weekly freezes allowed |
| streakFreezes.used | Number | DEFAULT: 0 | Weekly freezes used this week |
| streakFreezes.bonus | Number | DEFAULT: 0, MIN: 0 | Earned freezes (referral rewards); never reset, spent after the weekly one |
| weeklyFreezeResetDate | Date | DEFAULT: next Monday | When `used` resets |
| practiceDates | [String] | | Last 90 days of practice dates |
| totalPracticeDays | Number | DEFAULT: 0 | Days practised |

---

### DailyChallenge
**File:** `src/modules/progress/models/dailyChallenge.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | Student reference |
| date | String | REQUIRED | India (IST) day, `YYYY-MM-DD` |
| questions | [ObjectId] | REF: Question | The challenge's questions (multiple choice only for new challenges) |
| subjectId, chapterId, topicId | ObjectId | | What the challenge practises |
| subjectName, chapterName, topicName | String | | Names shown on the card |
| difficulty | String | ENUM, DEFAULT: Medium | Easy, Medium, Hard |
| totalQuestions | Number | DEFAULT: 5 | Questions in the challenge |
| completed | Boolean | DEFAULT: false | Set once, by a guarded update (`completed: false` in the filter), so a repeat cannot overwrite the first result |
| score | Number | DEFAULT: 0 | Computed on the server from the stored correct answers; a client-sent `isCorrect` is ignored |
| answers | [Object] | | One per challenge question, as scored: `questionId`, `selectedOption`, `selectedAnswer`, `isCorrect`, `timeSpent` |
| completedAt | Date | | Completion timestamp |

**Indexes:** `{ userId, date }` (unique compound), `{ userId, createdAt: -1 }`

---

### SessionFeedback
**File:** `src/modules/progress/models/sessionFeedback.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| userId | ObjectId | REF: User, REQUIRED | User reference |
| sessionId | ObjectId | REF: Session | Session reference |
| reaction | String | REQUIRED, ENUM | positive, neutral, negative |
| comment | String | MAX: 500, DEFAULT: '' | Optional comments |
| npsScore | Number | MIN: 0, MAX: 10 | Net Promoter Score |
| subject, chapter, difficulty | String | | Session context |
| sessionScore | Number | | Accuracy in the session |
| feedbackType | String | ENUM, DEFAULT: session_reaction | session_reaction, nps_survey, behavioral_prompt |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ userId, sessionId }` (unique, sparse), `{ subject, createdAt }`, `{ userId, feedbackType, createdAt }`

---

### Feedback
**File:** `src/modules/supporting/models/feedback.model.js`

A private message to the team from the public feedback page or the in-app report buttons. It may come from someone with no account. The database is the source of truth; a Google Sheet append is a best-effort mirror.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| name | String | REQUIRED, MAX: 200 | Sender name |
| email | String | MAX: 200, DEFAULT: '' | Optional email |
| message | String | REQUIRED, MAX: 5000 | The message |
| userId | ObjectId | REF: User, DEFAULT: null | Set when the sender was signed in |
| source | String | ENUM, DEFAULT: public_link | public_link, in_app, question_report |
| category | String | ENUM, DEFAULT: '' | The type chip: wrong_question, app_problem, hard_to_understand, idea; empty for older rows |
| context | Object | | Short strings: `path` (300), `questionId` (100), `sessionId` (100), `version` (40), `device` (200, a summary such as "Android Chrome 126, 390x844", never a raw user agent or IP), `error` (300, a message only, no stack) |
| replyNumber | String | MAX: 10, DEFAULT: '' | 10-digit mobile for a reply. Stored only for Teacher and Principal senders; never for students |
| status | String | ENUM, DEFAULT: new | new, in_progress, resolved, archived |
| adminNote | String | MAX: 2000 | SuperAdmin's note |
| handledBy, handledAt | ObjectId, Date | | Who last updated it, and when |
| notifiedAt | Date | DEFAULT: null | When the sender was told it was resolved |
| createdAt, updatedAt | Date | AUTO | Timestamps |

**Indexes:** `{ status, createdAt: -1 }`, `{ createdAt: -1 }`, plus single-field indexes on `userId`, `source`, `category` and `status`. A SuperAdmin can delete a row permanently.

---

## Board Sprint Models
**Files:** `src/modules/board-sprint/models/`

| Model | Holds |
|--------|-------------|
| BoardSprintPurchase | One order: `userId`, `orderId`, `product` (pack id), `gateway`, `amount`, `status` (PENDING, PAID, FAILED, REFUNDED), `validTill`, gateway ids, a `problem` flag for manual review, `via: 'parent-link'`. At most one PENDING order per user and gateway environment |
| BoardSprintPayLink | A parent pay link: `code`, `userId`, `product`, `expiresAt` (TTL, 7 days) |
| BoardSprintOpen | First time a signed-in user opened each paper (`userId`, `paperId`, `free`) |
| BoardSprintInterest | Who saw or tapped the buy card (random browser id) and the notify list |
| BoardSprintRequest | "I want this" for packs not yet available |

---

## Other Models

| Model | File | Holds |
|-------|------|-------|
| RefreshToken | `src/modules/auth/models/refreshToken.model.js` | `userId`, hashed `token`, `expiresAt` (TTL), `revoked`, `revokedAt`, `ip`, `userAgent` |
| InlineFeedback | `src/modules/feedback/models/inlineFeedback.model.js` | One `positive` or `negative` reaction per user and feature, with a `context` object |
| Suggestion | `src/modules/feedback/models/suggestion.model.js` | `title`, `description`, `category` (bug, feature, improvement), `status` (under_review, planned, in_progress, shipped, declined), `upvoteCount`, admin reply, `isHidden` |
| SuggestionUpvote | `src/modules/feedback/models/suggestionUpvote.model.js` | `suggestionId`, `userId` (unique pair) |
| Campaign | `src/modules/campaign/models/campaign.model.js` | `title`, `subject`, `body`, target roles/school/users, `status` (draft, sending, sent, failed), `sentAt`, `stats`, `createdBy` |

---

## School Operations Models

These models back the school modules (fees, attendance, timetable, notices, gradebook and onboarding). Every row carries `schoolId`, and every route is limited to the caller's school (SuperAdmin excepted). Money is always integer paise.

### FeeHeadMaster
**File:** `src/modules/fees/models/feeHeadMaster.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| name | String | REQUIRED, MAX: 60 | Head name (for example Tuition) |
| amountPaise | Number | REQUIRED, INTEGER, MIN: 0 | Default amount |
| type | String | ENUM, DEFAULT: tuition | tuition, transport, exam, admission, hostel, library, activity, other |
| isActive | Boolean | DEFAULT: true | Retired heads stay for history |
| createdBy, updatedBy, deletedBy | ObjectId | REF: User | Who changed it |
| deletedAt | Date | DEFAULT: null | Soft delete |

### FeeStructure
**File:** `src/modules/fees/models/feeStructure.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | For example `2026-27` (any common spelling is accepted on input and stored this way) |
| classId | ObjectId | REF: Class | Class it is for. Required when a structure is created; bills are refused for students of another class (`WRONG_CLASS`). Structures saved before this rule, and the demo school's, may have null (billable to anyone) |
| name | String | REQUIRED | Structure name |
| lines | [Object] | REQUIRED, at least 1 | Each line: `headId` (REF: FeeHeadMaster), `name`, `amountPaise`, `type` |
| totalPaise | Number | REQUIRED, INTEGER | Sum of the lines per year |
| installments | Number | DEFAULT: 1, MIN 1, MAX 12 | Number of instalments |
| dueDates | [Date] | | One per instalment |
| lateFinePaisePerDay | Number | DEFAULT: 0 | Late fine per full IST day past the due date |
| advanceDiscountPct | Number | DEFAULT: 0, MIN 0, MAX 50 | Advance-payment discount |
| status | String | ENUM, DEFAULT: DRAFT | DRAFT, PUBLISHED, LOCKED. Heads freeze at the first bill generation |
| publishedBy, publishedAt | ObjectId, Date | | Publication record |

**Indexes:** `{ schoolId, academicYear, classId, name }` (unique), `{ schoolId, status }`

### FeeInvoice
**File:** `src/modules/fees/models/invoice.model.js`

One bill: one student, one structure, one instalment.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, studentId | ObjectId | REF: School, User, REQUIRED | Owner |
| structureId | ObjectId | REF: FeeStructure, REQUIRED | Source structure |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | Year |
| installmentNo | Number | DEFAULT: 1 | Instalment number |
| totalPaise | Number | REQUIRED, INTEGER | Bill amount |
| concessionPaise | Number | DEFAULT: 0 | Concession and advance discount |
| lateFinePaise | Number | DEFAULT: 0 | Late fine accrued so far (only grows) |
| amountDuePaise | Number | REQUIRED, INTEGER | Still to pay |
| amountPaidPaise | Number | DEFAULT: 0 | Paid so far (can exceed the bill; refunded by the principal) |
| status | String | ENUM, DEFAULT: UNPAID | UNPAID, PARTIAL, PAID, OVERDUE, CANCELLED |
| dueDate | Date | | Due date of the instalment |
| idempotencyKey | String | REQUIRED, UNIQUE | `student + structure + installment`, so a retry never bills twice |
| generatedBy, cancelledBy | ObjectId | REF: User | Who generated and who cancelled |
| cancelReason, cancelledAt | String, Date | | Cancellation record |
| replacesInvoiceId | ObjectId | REF: FeeInvoice | Reserved for bill replacement; the current code does not write it |

The stored row has no student name. Invoice and defaulter list responses add `studentName`, `admissionNo` and `classSection` (looked up from the student's record, blank if it is gone) so the fee counter can show names.

**Indexes:** `{ schoolId, status, dueDate }`, `{ schoolId, studentId, academicYear }`

### FeePayment
**File:** `src/modules/fees/models/payment.model.js`

Append-only money-in event. Corrections are new REFUND rows, never edits.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, invoiceId, studentId | ObjectId | REQUIRED | Owner and first bill |
| amountPaise | Number | REQUIRED, INTEGER, MIN: 1 | Amount |
| mode | String | ENUM, REQUIRED | cash, bank-transfer, upi-link, online |
| status | String | ENUM, DEFAULT: SUCCESS | PENDING, SUCCESS, FAILED, REFUNDED |
| transactionRef | String | | UTR or gateway reference. Unique per school when present |
| receiptNo | String | REQUIRED | Receipt number, unique per school |
| receivedBy | ObjectId | REF: User, REQUIRED | Cashier |
| notes | String | MAX: 300 | Notes |
| clientRequestId | String | | One key per screen submit. Unique per school when present, so a double click returns the first receipt |
| reversesPaymentId | ObjectId | REF: FeePayment | The payment a REFUND row reverses. Unique: a payment can be refunded once |
| refundReason | String | | Reason for the refund |
| source | String | ENUM, DEFAULT: office | office, parent. `parent` is a parent's "I've paid" UPI claim, which stays PENDING and is never counted until staff confirm it |
| claimedBy | ObjectId | REF: User | The parent who made the claim |
| settledBy, settledAt | ObjectId, Date | | Who confirmed or rejected a PENDING payment, and when |
| rejectReason | String | MAX: 300 | Why a claim was rejected; the parent sees it |
| allocations | [Object] | | For a multi-bill payment: `invoiceId`, `amountPaise`, `discountPaise` per bill. Empty for a single-bill payment |

**Indexes:** `{ schoolId, receiptNo }` (unique), `{ schoolId, transactionRef }` (unique, partial), `{ schoolId, clientRequestId }` (unique, partial), `{ reversesPaymentId }` (unique, partial), `{ invoiceId, status }`, `{ schoolId, studentId }` (unique while a parent claim is PENDING), `{ schoolId, status, createdAt }`

### FeeSettings
**File:** `src/modules/fees/models/feeSettings.model.js`

One row per school.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, UNIQUE | School |
| receiptPrefix | String | DEFAULT: SCH, MAX: 8 | Receipt number prefix |
| receiptCounter | Number | DEFAULT: 0 | Advanced only with atomic `$inc` |
| upiId | String | MAX: 60 | The school's own UPI ID shown to parents. Blank means parents see "Pay at the school office" |
| upiPayeeName | String | MAX: 50 | Name parents see in their UPI app. Blank uses the school name |
| gatewayProvider, gatewayKeyRef | String | MAX: 40, 120 | Gateway name and the vault key name. The secret itself is never stored here |
| lateFinePaisePerDay | Number | DEFAULT: 0 | School default late fine |
| updatedBy | ObjectId | REF: User | Last editor |

### FeeAudit
**File:** `src/modules/fees/models/feeAudit.model.js`

Who changed a money rule and why.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| actorId | ObjectId | REF: User, REQUIRED | Who acted |
| action | String | ENUM, REQUIRED | STRUCTURE_PUBLISH, CONCESSION, INVOICE_CANCEL, REFUND, SETTINGS_CHANGE, MASTER_CHANGE, TC_OVERRIDE, DISCOUNT_RULE |
| entityType, entityId | String, ObjectId | REQUIRED | What changed |
| before, after | Mixed | | Snapshots |
| reason | String | REQUIRED, 5 to 500 chars | Why |

**Indexes:** `{ schoolId, createdAt: -1 }`

### AttendanceDay
**File:** `src/modules/attendance/models/attendanceDay.model.js`

One register per section per IST day. The whole list is submitted at once, and the unique key makes a retry idempotent.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| sectionId | ObjectId | REF: Section, REQUIRED | Section |
| date | Date | REQUIRED | IST midnight, stored as UTC |
| status | String | ENUM, DEFAULT: DRAFT | DRAFT, SUBMITTED, LOCKED |
| entries | [Object] | | Per student: `studentId`, `status` (PRESENT, ABSENT, HALFDAY, LEAVE), `source` (manual, device) |
| presentCount, absentCount, halfDayCount | Number | DEFAULT: 0 | Summary counts |
| periodMode | Boolean | DEFAULT: false | Register is kept by period |
| editReason | String | DEFAULT: null | Why a locked register was changed |
| markedBy, lastMarkedBy, editedAfterLockBy | ObjectId | REF: User | Who marked, last changed it, and who edited after a lock |

**Indexes:** `{ sectionId, date }` (unique), `{ schoolId, date, status }`

### AttendancePeriod
**File:** `src/modules/attendance/models/attendancePeriod.model.js`

Period register (only when period tracking is on), one per day and period.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| dayId | ObjectId | REF: AttendanceDay, REQUIRED | Parent day |
| schoolId, sectionId | ObjectId | REQUIRED | Scope |
| date | Date | REQUIRED | Denormalised from the day |
| periodNo | Number | REQUIRED, 1 to 12 | Period |
| subjectId, teacherId | ObjectId | REF: Subject, User | Who taught it |
| substitutionId | ObjectId | REF: Substitution | Set when a cover took the period |
| entries | [Object] | | Per student status, as on AttendanceDay |
| markedBy | ObjectId | REF: User | Who marked it |

**Indexes:** `{ dayId, periodNo }` (unique), `{ schoolId, date }`

### StaffAttendance
**File:** `src/modules/attendance/models/staffAttendance.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, staffId | ObjectId | REF: School, User, REQUIRED | Staff are the school's teachers and principal |
| date | Date | REQUIRED | IST day |
| status | String | ENUM, DEFAULT: PRESENT | PRESENT, ABSENT, HALFDAY, LEAVE, HOLIDAY |
| leaveType | String | ENUM | CL, SL, EL, LWP |
| source | String | ENUM, DEFAULT: manual | manual, device |
| markedBy, regularizedBy | ObjectId | REF: User | Who marked and who regularised |
| regularizeReason | String | | Why it was regularised |

**Indexes:** `{ schoolId, staffId, date }` (unique), `{ schoolId, date, status }`

### AbsenteeEvent
**File:** `src/modules/attendance/models/absenteeEvent.model.js`

Absence-message outbox. The day register queues one row per absent or half-day student with a Hindi message (in Devanagari script) and an English one, both naming the child. 15 minutes later a scheduler sends each row in the app to the linked parents. A child with no parent in the app stays PENDING for the office, which sends it from its own phone through a `wa.me` link and marks it sent.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, studentId, sectionId | ObjectId | REQUIRED | Scope |
| date | Date | REQUIRED | Day |
| kind | String | ENUM, REQUIRED | ABSENT, HALFDAY |
| messageHi, messageEn | String | REQUIRED | Message text |
| status | String | ENUM, DEFAULT: PENDING | PENDING, SENT, FAILED. SENT after an app send or the office's "mark sent" |
| channel | String | DEFAULT: null | app or whatsapp |
| autoAttemptedAt | Date | DEFAULT: null | When the automatic send claimed the row |
| appParents, pushDevices | Number | DEFAULT: null | Parent accounts and devices reached |
| held | Boolean | DEFAULT: false | Waiting for release because more than half the section was marked away |
| correctedAt, correctedTo | Date, String | DEFAULT: null | Set when the child was later marked PRESENT or LEAVE |
| sentAt, sentBy | Date, ObjectId | DEFAULT: null | When the office marked it sent, and who (REF: User) |
| idempotencyKey | String | REQUIRED, UNIQUE | One row per student, section and day |

**Indexes:** `{ schoolId, status, date }`

### SchoolSettings (attendance)
**File:** `src/modules/attendance/models/schoolSettings.model.js`

One row per school.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, UNIQUE | School |
| periodTracking | Boolean | DEFAULT: false | Turns on period registers |
| workingDays | [Number] | DEFAULT: [1..6] | 0 = Sunday to 6 = Saturday, IST |
| holidays | [Date] | | Explicit holidays |
| updatedBy | ObjectId | REF: User | Last editor |

### TimetableVersion
**File:** `src/modules/timetable/models/timetableVersion.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | Year |
| term | String | DEFAULT: Annual | Term name |
| effectiveFrom | Date | REQUIRED | Start of the version's term |
| status | String | ENUM | DRAFT, PUBLISHED |
| createdBy, publishedBy | ObjectId | REF: User | Who created and published |
| publishedAt | Date | DEFAULT: null | Publication time |

**Indexes:** `{ schoolId, academicYear, effectiveFrom: -1 }`, `{ schoolId, status }`

### TimetableSlot
**File:** `src/modules/timetable/models/timetableSlot.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| versionId | ObjectId | REF: TimetableVersion, REQUIRED | Grid version |
| schoolId, sectionId, subjectId | ObjectId | REQUIRED | Scope |
| teacherId | ObjectId | REF: User, REQUIRED | Teacher of the period |
| weekday | Number | REQUIRED, 1 to 6 | 1 = Monday to 6 = Saturday |
| periodNo | Number | REQUIRED, 1 to 12 | Period |
| room | String | MAX: 20, DEFAULT: null | Room |

**Indexes:** `{ versionId, sectionId, weekday, periodNo }` (unique), `{ versionId, teacherId, weekday, periodNo }` (unique), `{ schoolId, teacherId, weekday }`

### Substitution
**File:** `src/modules/timetable/models/substitution.model.js`

Cover for one absent teacher's period on one date.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, sectionId, subjectId | ObjectId | REQUIRED | Scope |
| date | Date | REQUIRED | Day |
| periodNo | Number | REQUIRED | Period |
| absentTeacherId, substituteTeacherId | ObjectId | REF: User, REQUIRED | Who is out and who covers |
| status | String | ENUM | ASSIGNED, CANCELLED |
| assignedBy, cancelledBy | ObjectId | REF: User | Who assigned and cancelled |
| reason, cancelReason | String | `reason` REQUIRED, 5 to 500 chars | Why |

**Indexes:** `{ schoolId, sectionId, date, periodNo }` (unique), `{ schoolId, substituteTeacherId, date }`, `{ schoolId, date, status }`

### Notice
**File:** `src/modules/notice/models/notice.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| title | String | REQUIRED, MAX: 120 | Title |
| body | String | REQUIRED, MAX: 1000 | Text |
| scope | String | ENUM, REQUIRED | school, class, section |
| classId, sectionId | ObjectId | REF: Class, Section | Audience for class or section notices |
| lastDate | Date | DEFAULT: null | Optional last date |
| createdBy | ObjectId | REF: User, REQUIRED | Author |
| createdByName | String | | Author's name, shown on the parent's notice |
| editedAt | Date | DEFAULT: null | Set when edited |

**Indexes:** `{ schoolId, createdAt: -1 }`

### NoticeRead
**File:** `src/modules/notice/models/noticeRead.model.js`

One row when a parent has seen a notice ("seen by").

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| noticeId | ObjectId | REF: Notice, REQUIRED | Notice |
| parentId | ObjectId | REF: User, REQUIRED | Parent who saw it |
| schoolId | ObjectId | REF: School, REQUIRED | School |
| readAt | Date | DEFAULT: now | When it was seen |

**Indexes:** `{ noticeId, parentId }` (unique), `{ parentId }`

### ExamPlan
**File:** `src/modules/gradebook/models/examPlan.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | Year |
| name | String | REQUIRED, MAX: 80 | Plan name (for example Term 1) |
| exams | [Object] | REQUIRED, at least 1 | Each exam: `key` (MAX 30), `name` (MAX 60), `maxMarks` (MIN 1), `weightage` (0 to 100) |
| status | String | ENUM, DEFAULT: DRAFT | DRAFT, PUBLISHED, LOCKED. LOCKED freezes all sheets and cards |
| createdBy, publishedBy | ObjectId | REF: User | Who created and published |
| publishedAt | Date | DEFAULT: null | Publication time |

**Indexes:** `{ schoolId, academicYear, name }` (unique), `{ schoolId, status }`

### MarkSheet
**File:** `src/modules/gradebook/models/markSheet.model.js`

One grid per section, subject and exam.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| planId | ObjectId | REF: ExamPlan, REQUIRED | Plan |
| schoolId, sectionId, subjectId | ObjectId | REQUIRED | Scope |
| examKey | String | REQUIRED | Exam within the plan |
| maxMarks | Number | REQUIRED, MIN 1 | Snapshot taken at submit, so later plan edits never rewrite marks |
| entries | [Object] | | Per student: `studentId`, `marks` (null = not entered yet, distinct from 0), `absent` |
| status | String | ENUM, DEFAULT: DRAFT | DRAFT, SUBMITTED, LOCKED |
| markedBy, lastMarkedBy | ObjectId | REF: User | Who marked |

**Indexes:** `{ planId, sectionId, subjectId, examKey }` (unique), `{ schoolId, sectionId }`

### ReportCard
**File:** `src/modules/gradebook/models/reportCard.model.js`

An immutable published snapshot per student per plan. Republishing needs the principal and a reason.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| planId | ObjectId | REF: ExamPlan, REQUIRED | Plan |
| schoolId, studentId | ObjectId | REQUIRED | Scope |
| subjects | [Object] | | Per subject: `subjectId`, `subjectName`, `exams` (`key`, `obtained`, `max`, `absent`, `counted`), `totalObtained`, `totalMax`, `pct`, `grade` |
| weightedPct | Number | REQUIRED, 0 to 100 | Weighted percentage over exams entered so far |
| grade | String | REQUIRED, MAX: 3 | CBSE-style grade |
| attendancePct | Number | DEFAULT: null | Attendance percentage for the card |
| attendanceDays | Object | | `present`, `total` |
| remark | String | MAX: 300 | Remark on the card |
| status | String | ENUM, DEFAULT: PUBLISHED | PUBLISHED |
| publishedBy, publishedAt | ObjectId, Date | REQUIRED | Who published and when |

**Indexes:** `{ planId, studentId }` (unique), `{ schoolId, studentId }`

### TcCertificate
**File:** `src/modules/onboarding/models/tcCertificate.model.js`

Transfer certificate record. A BLOCKED row is kept as a paper trail for each refused request.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, studentId | ObjectId | REQUIRED | Scope |
| tcNo | String | REQUIRED | Certificate number, unique per school |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | Year |
| duesSnapshotPaise | Number | REQUIRED, INTEGER | Open dues at the time of the request |
| status | String | ENUM | PENDING (a teacher's request waiting for the principal), ISSUED, BLOCKED, REJECTED, CANCELLED |
| reason | String | REQUIRED, 5 to 500 chars | Reason for the request |
| requestedBy | ObjectId | REF: User | Who asked for the TC |
| issuedBy, issuedAt, overrideBy | ObjectId, Date | REF: User | Who issued the TC and when, and who overrode the dues block |
| rteDues | Boolean | DEFAULT: false | Classes 1 to 8 with dues, or a student whose class is unknown: the TC is issued anyway (Right to Education Act) and the dues stay on the fee record |
| approvedBy, approvedAt | ObjectId, Date | | The principal's approval |
| rejectedBy, rejectedAt, rejectReason | ObjectId, Date, String | | A rejected request and why |
| cancelledBy, cancelledAt, cancelReason | ObjectId, Date, String | | A cancelled TC and why. The TC number is never reused |

**Indexes:** `{ schoolId, tcNo }` (unique), `{ schoolId, studentId }`, one `PENDING` request per student and one `ISSUED` TC per student (unique partial indexes)

### StudentRecordAudit
**File:** `src/modules/onboarding/models/studentRecordAudit.model.js`

Append-only log of changes to a student's school record.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, studentId | ObjectId | REQUIRED | Scope |
| actorId | ObjectId | REF: User, REQUIRED | Who changed it |
| source | String | REQUIRED, ENUM | EDIT (the principal's form) or IMPORT (a re-import filling blank fields) |
| changes | [Object] | | `field`, `from`, `to` for each change |
| createdAt | Date | AUTO | When |

**Indexes:** `{ schoolId, studentId, createdAt: -1 }`

### TcCounter
**File:** `src/modules/onboarding/models/tcCounter.model.js`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, UNIQUE | School |
| prefix | String | DEFAULT: TC, MAX: 8 | TC number prefix |
| counter | Number | DEFAULT: 0 | Advanced with atomic `$inc` |
| updatedBy | ObjectId | REF: User | Last editor |

### PromotionRun
**File:** `src/modules/onboarding/models/promotionRun.model.js`

One row per year-end promotion of a school: the summary the principal sees and the handle undo works from.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId | ObjectId | REF: School, REQUIRED | School |
| fromYear, toYear | String | REQUIRED, MATCH `YYYY-YY` | The year finished and the year started |
| status | String | ENUM, DEFAULT: DONE | DONE, UNDONE |
| counts | Object | | `promoted`, `detained`, `passedOut` |
| createdSectionIds | [ObjectId] | REF: Section | Sections the run created, so undo can remove the ones still unused |
| previousSchoolYear | String | DEFAULT: null | `School.currentAcademicYear` before the run, restored by undo |
| runBy, undoneBy | ObjectId | REF: User | Who ran and who undid it |
| undoneAt | Date | DEFAULT: null | When it was undone |
| createdAt, updatedAt | Date | AUTO | Undo is allowed for 30 days after `createdAt` |

**Indexes:** `{ schoolId, fromYear }` (unique, partial: only `DONE` rows, so one live run per school and year)

### StudentYear
**File:** `src/modules/onboarding/models/studentYear.model.js`

One row per student per finished school year: where the student was and what the promotion decided. Written by the promotion run, deleted only by its undo.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| schoolId, studentId | ObjectId | REF: School, User, REQUIRED | Scope |
| academicYear | String | REQUIRED, MATCH `YYYY-YY` | The finished year |
| classId, sectionId | ObjectId | REF: Class, Section, REQUIRED | Where the student was |
| sectionLabel | String | REQUIRED | The section as text (for example `9th-A`), so it reads right after a rename |
| outcome | String | ENUM, REQUIRED | PROMOTED, DETAINED, PASSED_OUT |
| toClassId, toSectionId | ObjectId | DEFAULT: null | Where the student went (null for PASSED_OUT) |
| before | Object | | The user fields the run changed (`class`, `leftSchoolAt`), so undo restores them exactly |
| runId | ObjectId | REQUIRED | The `PromotionRun` it belongs to |
| decidedBy | ObjectId | REF: User, REQUIRED | The principal who ran it |
| createdAt | Date | AUTO | When |

**Indexes:** `{ schoolId, studentId, academicYear }` (unique: one decision per student per year, which also stops a second run), `{ schoolId, academicYear, sectionId }`, `{ runId }`

---

## Database Indexes

### Overview
Database indexes are critical for query performance. The following indexes have been optimized for common query patterns.

### Question Model Indexes
**File:** `src/modules/questions/models/question.model.js`

```javascript
// Compound index for question bank queries
{ chapterId: 1, questionType: 1, difficulty: 1 }

// Duplicate protection
{ chapterId: 1, questionType: 1, normalizedText: 1 }  // unique

// Additional indexes for filtered lookups
{ chapterId: 1 }
{ difficulty: 1 }
{ questionType: 1 }

// Optimized indexes for common query patterns
{ chapterId: 1, questionType: 1, difficulty: 1, createdAt: -1 }
{ chapterId: 1, createdAt: -1 }
```

**Purpose:**
- Fast retrieval of questions by chapter, type, and difficulty
- Optimized for question bank search and batch retrieval
- Supports sorting by creation date

---

### UserAnswer Model Indexes
**File:** `src/modules/progress/models/userAnswer.model.js`

```javascript
// Session-based queries
{ userId: 1, sessionId: 1, createdAt: -1 }

// User progress tracking
{ userId: 1, subjectId: 1, chapterId: 1 }

// Leaderboards: the weekly one filters on createdAt alone, the subject one on subjectId
{ createdAt: -1 }
{ subjectId: 1, userId: 1, questionId: 1 }

// One answer per question per session (a replayed answer batch cannot be saved twice)
{ sessionId: 1, questionId: 1 }  // unique
```

**Purpose:**
- Fast retrieval of user answers for sessions
- Optimized for progress calculations and dashboard aggregations
- Supports filtering by subject and chapter
- The unique `{ sessionId, questionId }` index backs the server's own check that drops answers already saved. A database that still holds duplicate rows cannot build it until they are removed with the dry-run-by-default script `src/modules/progress/scripts/dedupeUserAnswers.js` (`--apply` writes)

---

### Session Model Indexes
**File:** `src/modules/progress/models/session.model.js`

```javascript
// User session history
{ userId: 1 }
{ userId: 1, chapter: 1 }
{ userId: 1, subject: 1 }
{ userId: 1, createdAt: -1 }

// Optimized indexes for common query patterns
{ userId: 1, endedAt: 1, createdAt: -1 }
```

**Purpose:**
- Fast retrieval of user sessions
- Optimized for "continue where you left off" functionality
- Supports session history and filtering

---

### QuizAnswer Model Indexes
**File:** `src/modules/quiz/models/quizAnswer.model.js`

```javascript
// Attempt-based queries
{ quizAttemptId: 1 }
{ quizQuestionId: 1 }

// Optimized indexes for common query patterns
{ quizAttemptId: 1, answeredAt: -1 }
```

**Purpose:**
- Fast retrieval of quiz answers for attempts
- Optimized for quiz analytics and question analysis
- Supports sorting by answer time

---

### Index Creation at Startup

**File:** `src/shared/utils/ensureIndexes.js`

The server builds every index declared in the models itself. After the database connects, `index.js` calls `ensureIndexes()` in the background, which runs `Model.createIndexes()` for every registered model.

- Mongoose's automatic index build does nothing when the connection uses the `secondaryPreferred` read preference (as `config/db.config.js` does). `createIndexes()` is a write, so it reaches the primary.
- Existing indexes are left alone; nothing is dropped.
- A model whose indexes fail is logged and does not stop the server.

No manual script is needed. (`scripts/` is gitignored, so an older `scripts/createIndexes.js` may not exist in a given checkout.)

---

## Performance Considerations

### Query Optimization Best Practices

1. **Use `.lean()` for read-only queries**
   - Reduces memory overhead
   - Faster query execution
   - No Mongoose document methods needed

2. **Use projection to limit fields**
   - Only fetch needed fields
   - Reduces data transfer
   - Improves query speed

3. **Use aggregation for complex queries**
   - Single query instead of multiple
   - All processing in database
   - Better performance for data enrichment

4. **Use caching for frequently accessed data**
   - Faster cached reads
   - Reduces database load
   - Better scalability

### Index Usage Monitoring

Monitor index usage with MongoDB:

```javascript
// Check index usage
db.collection.getIndexes()

// Check query execution plan
db.collection.find({}).explain("executionStats")
```

Target metrics:
- Index hit ratio: > 95%
- Average query time: < 50ms
- Slow queries (>100ms): < 5%

---

*Last Updated: 2026-12-29*

*See [ARCHITECTURE.md](../architecture) for how models are used in the application.*


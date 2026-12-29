---
title: "Cross-Service Integration Guide — AskAide AI"
description: "How the services integrate: architecture, every cross-service integration point, data flows, request formats, timeouts, and error handling."
sidebar_position: 630
---

# Cross-Service Integration Guide — AskAide AI

This document covers how the three services (Frontend, Backend, AI Service) integrate, communicate, and maintain consistency across the AskAide AI platform.

---

## 1. Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                              BROWSER                                     │
│                              (User)                                      │
└──────────────────────┬───────────────────────────────────────────────────┘
                       │ HTTP
                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React 18 + Vite)                        │
│                           Port 5173                                      │
│                                                                          │
│  VITE_API_URL = http://localhost:4000/api/v1                             │
│                                                                          │
│  ┌─────────────┐ ┌──────────────┐ ┌────────────┐ ┌──────────────────┐  │
│  │  Chapter     │ │  Study       │ │  Progress  │ │  Teacher AI      │  │
│  │  Upload      │ │  Session     │ │  Pages     │ │  Generator       │  │
│  └─────────────┘ └──────────────┘ └────────────┘ └──────────────────┘  │
└──────────────────────┬───────────────────────────────────────────────────┘
                       │ HTTP (REST API)
                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        BACKEND (Express.js)                              │
│                           Port 4000                                      │
│                                                                          │
│  AI_ENDPOINT = http://localhost:8000                                     │
│  AI_SERVICE_API_KEY = <shared secret, sent as x-api-key>                 │
│                                                                          │
│  ┌────────────────┐ ┌──────────────┐ ┌────────────┐ ┌───────────────┐  │
│  │  content/       │ │  questions/  │ │  progress/ │ │  ai-assistant/│  │
│  │  service.js     │ │  service.js  │ │  controller│ │  service.js   │  │
│  └───────┬────────┘ └──────┬───────┘ └──────┬─────┘ └──────┬────────┘  │
│          │                 │                │              │             │
│          │  ┌──────────────┴────────────────┴──────────────┘            │
│          │  │  fetch() — HTTP calls to AI Service                       │
│          ▼  ▼                                                           │
└──────────────────────┬───────────────────────────────────────────────────┘
                       │ HTTP (REST API)
                       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        AI SERVICE (FastAPI)                               │
│                           Port 8000                                      │
│                                                                          │
│  ┌────────────────┐ ┌──────────────┐ ┌─────────────┐ ┌──────────────┐  │
│  │  upload_service │ │  question_   │ │  llm_       │ │  ai_agent    │  │
│  │  _service.py    │ │  gen_service │ │  insights.py│ │  _service.py │  │
│  └───────┬────────┘ └──────┬───────┘ └──────┬──────┘ └──────┬───────┘  │
│          │                 │                │               │            │
│          │  ┌──────────────┴────────────────┴───────────────┘           │
│          │  │  LLM Providers (OpenRouter / Gemini / OpenAI / Anthropic) │
│          ▼  ▼                                                           │
└──────────────────────┬───────────────────────────────────────────────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │  Qdrant  │ │  MongoDB │ │  Redis   │
    │ (Vectors)│ │ (Metadata│ │ (Cache/  │
    │          │ │  + Data) │ │  Sessions│
    └──────────┘ └──────────┘ └──────────┘
```

### Key Rules

- **Frontend NEVER calls AI Service directly.** All AI requests are proxied through Backend.
- Backend acts as the single gateway between the UI and AI capabilities.
- AI Service owns RAG, embeddings, LLM calls, and vector storage.
- Backend owns auth, business logic, and data persistence (MongoDB via Mongoose).

---

## 2. Cross-Service Integration Points

### 2.1 Complete Integration Map

| # | Backend File | AI Endpoint | Method | Purpose | Timeout |
|---|---|---|---|---|---|
| 1 | `src/modules/content/services/content.service.js` | `POST /v1/upload-document` | POST (FormData) | Chapter PDF ingestion | 120s |
| 2 | `src/modules/content/services/content.service.js` | `POST /v1/delete-document` | POST (JSON) | Chapter deletion | 30s |
| 3 | `src/modules/content/services/content.service.js` | `POST /v1/search-document` | POST (JSON) | RAG status check | 30s |
| 4 | `src/modules/questions/services/questions.service.js` | `POST /v1/generate-questions` | POST (JSON) | AI question generation | 240s |
| 5 | `src/modules/progress/services/aiInsights.service.js` | `GET /v1/ai-insights/chapter` | GET | Chapter learning insights (cached, daily limit) | 30s |
| 6 | `src/modules/progress/services/aiInsights.service.js` | `GET /v1/ai-insights/subject` | GET | Subject learning insights (cached, daily limit) | 30s |
| 7 | `src/modules/progress/services/aiInsights.service.js` | `GET /v1/ai-insights/teacher/class` | GET | Teacher class insights (cached, daily limit) | 30s |
| 8 | `src/modules/ai-assistant/services/ai-assistant.service.js` | `POST /v1/ai-agent` | POST (JSON) | Teacher AI content generation | 600s |
| 9 | `src/modules/ai-assistant/services/ai-assistant.service.js` | `GET /v1/ai-agent/classes` | GET | Teacher accessible classes | 30s |
| 10 | `src/modules/ai-assistant/services/ai-assistant.service.js` | `GET /v1/ai-agent/tasks` | GET | Available AI tasks | 30s |
| 11 | `src/modules/supporting/services/llmSystem.service.js` | `GET /v1/admin/llm/status`, `GET /v1/admin/llm/models` | GET | SuperAdmin AI System tab: live LLM status, model suggestions | 20s / 30s |
| 12 | `src/modules/supporting/services/llmSystem.service.js` | `POST /v1/admin/llm/test`, `/active`, `/reset` | POST (JSON) | Test a model; switch the live LLM instantly (or back to env default) | 100s test / 110s activate / 20s reset |
| 13 | `src/modules/supporting/services/llmSystem.service.js` | `POST /v1/admin/llm/features/{feature}`, `/features/{feature}/reset` | POST (JSON) | Give one AI feature its own model and/or temperature, or make it follow the live model again | 110s set / 20s reset |

---

## 3. Detailed Data Flow by Integration Point

### 3.1 Chapter PDF Upload Flow

```
Frontend (ChapterUpload.jsx)
  │
  ├─ 1. POST /api/v1/chapters/create-with-pdf
  │     Body: multipart FormData (pdf, chapter_name, subject_id, class_id, chapter_id)
  │
  ▼
Backend (content.service.js)
  │
  ├─ 2. Find or create the Chapter doc in MongoDB (the PDF itself is not stored)
  ├─ 3. Call AI Service
  │     POST {AI_ENDPOINT}/v1/upload-document
  │     Body: multipart FormData
  │       - file: Blob (PDF)
  │       - chapter_id, chapter_name, class_id, class_name, subject_id, subject_name
  │
  │     Response: 202 Accepted
  │       { "task_id": "abc123", "status": "queued" }
  │
  ├─ 4. On a 2xx: set Chapter.ragIndexed = true and start question pre-warming
  ├─ 5. Return to Frontend with success + aiStatusMessage
  │
  ▼
AI Service (upload_service.py → rag.py), in the background
  │
  ├─ 6. Extract and clean the PDF text (10 MB upload limit)
  ├─ 7. Summarise; reuse the subject's topics or extract new ones
  ├─ 8. Chunk (utils/chunker.py) and embed (utils/embedding.py — fallback chain)
  ├─ 9. Store vectors in Qdrant
  │
  └─ Clients can poll /v1/upload-status/{task_id} for completion (the Backend does not)
```

**Backend request format:**
```javascript
// content.service.js, _processChapterWithAI()
const formData = new FormData();
const blob = new Blob([file.buffer], { type: file.mimetype });
formData.append('file', blob, file.originalname);
formData.append('chapter_id', chapter._id.toString());
formData.append('chapter_name', chapter.name);
formData.append('class_id', classDoc._id.toString());
formData.append('class_name', classDoc.name);
formData.append('subject_id', subjectDoc._id.toString());
formData.append('subject_name', subjectDoc.name);

const response = await fetchWithTimeout(`${process.env.AI_ENDPOINT}/v1/upload-document`, {
  method: 'POST',
  headers: correlationHeaders(), // x-correlation-id and x-api-key
  body: formData
}, 120000);
```

**AI response handling:**
- The Backend still looks for `is_reuploaded` and `topic_keys` in the reply, but the `202` carries only `task_id` and `status`, so this upload path creates no topics (see [HLD, section 12](./hld.md))
- AI call failure is **non-blocking** — the chapter is still created, just flagged with `aiStatusMessage`

---

### 3.2 Chapter Deletion Flow

```
Frontend
  │
  ├─ DELETE /api/v1/chapters     Body: { classId, subjectId, chapterIds }
  │
  ▼
Backend (content.service.js)
  │
  ├─ 1. Validate chapters belong to class/subject
  ├─ 2. Call AI Service (parallel, one per chapter)
  │     POST {AI_ENDPOINT}/v1/delete-document
  │     Body (JSON):
  │       {
  │         "class_id": "string",
  │         "subject_id": "string",
  │         "chapter_id": "string"
  │       }
  │
  ├─ 3. await Promise.allSettled(aiPromises)
  │     (AI deletion failure is non-blocking)
  │
  ├─ 4. Batch delete ChapterTopics mappings
  ├─ 5. Batch delete Chapter documents
  └─ 6. Return stats: { total, deleted, failed, errors }
```

---

### 3.3 RAG Status Check Flow

```
Frontend
  │
  ├─ POST /api/v1/chapters/check-rag-status     Body: { classId, subjectId, chapterIds }
  │
  ▼
Backend (content.service.js)
  │
  ├─ For each chapterId:
  │     POST {AI_ENDPOINT}/v1/search-document
  │     Body (JSON):
  │       {
  │         "class_id": "string",
  │         "subject_id": "string",
  │         "chapter_id": "string"
  │       }
  │
  │     Response (per chapter):
  │       { "found": true/false, "metadata": { ... }, "data": { ... } }
  │
  └─ Return { classId, subjectId, results: [{ chapterId, found, status }] }
```

---

### 3.4 AI Question Generation Flow

```
Frontend
  │
  ├─ GET /api/v1/questions/batch/chapter/:chapterId/type/:type/difficulty/:difficulty/session/:sessionId
  │     (a teacher can also call POST /api/v1/questions/generate/chapter/:chapterId)
  │
  ▼
Backend (questions.service.js)
  │
  ├─ 1. If the bank is empty or running low, start a background generation run
  ├─ 2. Build payload from the chapter's topics:
  │     POST {AI_ENDPOINT}/v1/generate-questions
  │     Body (JSON):
  │       {
  │         "class_id": "string",
  │         "subject_id": "string",
  │         "chapter_id": "string",
  │         "topics": ["Topic title", "..."],
  │         "is_distinct": true,
  │         "n": 5,
  │         "type": "mcq",
  │         "difficulty": "easy" | "medium" | "hard",
  │         "max_retries": 1
  │       }
  │     (a run makes a small first call, then a second for the rest of 30)
  │
  │     Response:
  │       {
  │         "questions": [
  │           {
  │             "question_text": "string",
  │             "answer": "string",
  │             "difficulty": "string",
  │             "type": "string",
  │             "explanation": "string",
  │             "topic_ids": ["string"],
  │             "options": ["A", "B", "C", "D"],
  │             "correct_option_index": 0
  │           }
  │         ],
  │         "count": 1
  │       }
  │
  ├─ 3. De-duplicate and save the questions to MongoDB
  ├─ 4. The Frontend polls the batch endpoint until they appear
  │
  │ Each AI call uses a 240s (4 min) timeout
```

---

### 3.5 AI Insights Flow

```
Frontend (Progress pages)
  │
  ├─ GET /api/v1/topic-progress/ai-insights/chapter/:chapterId     (user from the JWT)
  ├─ GET /api/v1/topic-progress/ai-insights/subject/:subjectId     (user from the JWT)
  ├─ GET /api/v1/topic-progress/teacher/class-insights?subjectId=...
  │
  ▼
Backend (topicProgress.controller.js + aiInsights.service.js)
  │
  ├─ 1. Cache lookup: chapter/subject insights are cached until the student's
  │     progress there changes (max 1 day); teacher class insights for 3 hours.
  │     A hit is returned without calling the AI Service (X-Insight-Cache: hit).
  ├─ 2. Daily limit per user for fresh insights. Past it, the last insight is
  │     returned again (X-Insight-Cache: stale), or 429 AI_DAILY_LIMIT if none.
  │     Limits reset at midnight IST.
  ├─ 3. On a miss, call the AI Service:
  │     GET {AI_ENDPOINT}/v1/ai-insights/chapter?chapter_id=X&user_id=Y
  │     GET {AI_ENDPOINT}/v1/ai-insights/subject?subject_id=X&user_id=Y
  │     GET {AI_ENDPOINT}/v1/ai-insights/teacher/class?teacher_id=X&subject_id=Y
  │
  │ AI Service response (student insights speak to the student as "you"):
  │   { "insight": "You are doing well on ... start Irrational numbers next." }
  │   Teacher class: { "insight", "weak_topics", "students_needing_help",
  │                    "total_students", "unstarted_chapters" }
  │
  └─ Backend passes the AI response to Frontend in `data`
     (cache and counters: Redis when configured, otherwise process memory)
```

---

### 3.6 Teacher AI Assistant Flow

```
Frontend (TeacherAIGenerator.jsx)
  │
  ├─ POST /api/v1/ai-assistant
  │     Body: { prompt, sessionId?, responses?, classId?, subjectId?, chapterId? }
  │     (the UI uses POST /api/v1/ai-assistant/stream for live progress)
  │
  ▼
Backend (ai-assistant.service.js)
  │
  ├─ POST {AI_ENDPOINT}/v1/ai-agent
  │     Body (JSON):
  │       {
  │         "teacher_id": "string",
  │         "prompt": "string",
  │         "responses": { ... } | null,
  │         "session_id": "string" | null,
  │         "class_id": "string" | undefined,
  │         "subject_id": "string" | undefined,
  │         "chapter_id": "string" | undefined
  │       }
  │
  │     Response (clarification):
  │       {
  │         "needs_clarification": true,
  │         "session_id": "string",
  │         "ai_message": "string",
  │         "task_detected": "quiz" | "paper" | "notes" | "assignment" | "worksheet",
  │         "topics_identified": [...],
  │         "clarification": {
  │           "questions": [...]
  │         }
  │       }
  │
  │     Response (content):
  │       {
  │         "success": true,
  │         "content": "...",
  │         "metadata": { ... },
  │         "task_type": "quiz" | "paper" | "notes" | "assignment" | "worksheet"
  │       }
  │
  │     Response (not a request: thanks, abuse, gibberish, off-topic):
  │       { "success": false, "needs_clarification": false,
  │         "reply_only": true, "message_kind": "thanks", "ai_message": "..." }
  │       (the Backend returns it as HTTP 200 with replyOnly: true)
  │
  ├─ Multi-turn: Frontend sends sessionId + responses to continue
  ├─ Session stored in Redis with 30-minute TTL
  ├─ Uses AbortController with 600s (10 min) timeout
  ├─ Backend applies a daily per-teacher limit before calling the AI Service
  │  (X-Daily-Limit / X-Daily-Remaining headers; 429 AI_DAILY_LIMIT past it; SuperAdmin exempt)
  └─ Returns parsed content (quiz questions, paper, notes, etc.)
```

**Additional AI Agent endpoints:**

```javascript
// Get teacher's accessible classes
GET {AI_ENDPOINT}/v1/ai-agent/classes?teacher_id=XXX
Response: { "success": true, "classes": [ ... ] }

// Get available AI task types
GET {AI_ENDPOINT}/v1/ai-agent/tasks
Response: { "success": true, "tasks": [{ "id": "quiz", "name": "Quiz", "description": "...", "icon": "..." }] }
```

---

### 3.7 Flows WITHOUT AI Service

These flows are entirely Backend-frontend with no AI involvement:

| Flow | Description |
|---|---|
| Study Session | Frontend → Backend (POST /sessions, GET /questions/batch, POST /user-answers/batch — one answer per call, as each is given — PATCH /sessions/:id/end) |
| Quiz Flow | Full quiz CRUD + attempt lifecycle — Backend only |
| Question Paper | Backend generates PDF via Puppeteer — no AI service (also used for the Refer & Earn practice paper, `POST /referral/rewards/practice-paper`) |
| Auth (JWT) | Login, signup (optional `referralCode` + `acquisition`, teacher self-signup), Google sign-in, single-use refresh-token rotation — Backend only |
| User Management | Profile CRUD, name change, verified email change (`/profile/name`, `/profile/email/*`), role assignment — Backend only |
| Referrals & Challenges | Invite codes, referral rewards after 3 answers, challenge-a-friend links played without login (`/referral/*`, `/challenges/*`) — Backend only |
| Teacher Class Links | Create/close links, public join info, student join (`/teacher-classes/*`) — Backend only |
| Notifications | In-app bell: list, unread count, mark read (`/notifications/*`), written by Backend services and two daily IST jobs (5 pm gift and class reminders, 7 pm student comeback reminder) — Backend only |

---

## 4. Request/Response Formats

### 4.1 Common Response Envelope (Backend)

All Backend endpoints return:
```json
{
  "success": true,
  "message": "Operation completed",
  "data": { ... }
}
```

### 4.2 Error Response

```json
{
  "success": false,
  "message": "Error description",
  "code": "ERROR_CODE"
}
```

Joi validation failures return `{ success: false, message: "Validation failed", error: { errors: [{ field, message }] } }`; the auth middleware's `401`s carry `error: "noToken" | "tokenExpired" | "tokenInvalid"` instead of `code`.

### 4.3 AI Service Error

```json
{
  "detail": "Error message from AI service"
}
```

---

## 5. Error Handling Across Services

### 5.1 Error Propagation Model

```
AI Service (500/502/504)
  │
  ▼
Backend catches:
  │  ├─ AI_TIMEOUT (AbortError after the call's timeout: 240s for question generation, 600s for the teacher assistant) → throws AppError 504
  │  ├─ AI_SERVICE_ERROR (non-200 response) → throws AppError 502
  │  ├─ AI_ERROR (network/fetch failure) → throws AppError 500
  │  └─ AI_NOT_CONFIGURED (missing env var) → throws AppError 503
  │
  ▼
Frontend receives Backend's error response
  │  └─ Displays user-friendly error message
```

### 5.2 Non-Blocking AI Failures

Some flows tolerate AI failures gracefully:

| Flow | Behavior on AI failure |
|---|---|
| Chapter PDF Upload | Chapter created in MongoDB; `aiStatusMessage` set to "but AI service is unavailable"; topics not processed |
| Chapter Deletion | `Promise.allSettled` — AI deletion failure logged but does not block MongoDB cleanup |
| RAG Status Check | Individual chapter failures logged; results returned for remaining chapters |

### 5.3 Blocking AI Failures

These flows fail the entire operation if AI is unavailable:

| Flow | Error behavior |
|---|---|
| AI Question Generation | Throws `QuestionsError` 502/504 to Frontend |
| AI Insights | Throws error to Frontend |
| Teacher AI Assistant | Throws `AIAssistantError` 502/503/504 to Frontend |

### 5.4 Custom Error Classes

```javascript
// Backend: src/shared/middleware/errorHandler.js
class AppError extends Error {
  constructor(message, statusCode, code) { ... }
}

// Backend: src/modules/ai-assistant/services/ai-assistant.service.js
class AIAssistantError extends AppError {
  constructor(message, statusCode = 500, code = 'AI_ASSISTANT_ERROR') { ... }
}

// Backend: src/modules/questions/services/questions.service.js
class QuestionsError extends Error {
  constructor(message, statusCode, code) { ... }
}

// Backend: src/modules/content/services/content.service.js
class ContentError extends Error {
  constructor(message, statusCode, code) { ... }
}
```

---

## 6. Timeout and Retry Policies

### 6.1 Timeout Configuration

| Endpoint | Timeout | Implementation |
|---|---|---|
| `/v1/upload-document` | 120s | `fetchWithTimeout()` (`AbortController`) |
| `/v1/delete-document` | 30s | `fetchWithTimeout()` default |
| `/v1/search-document` | 30s | `fetchWithTimeout()` default |
| `/v1/generate-questions` | 240s (4 min) | `AbortController` with `setTimeout` |
| `/v1/ai-insights/*` | 30s | `fetchWithTimeout()` default |
| `/v1/ai-agent` | 600s (10 min) | `AbortController` with `setTimeout` |
| `/v1/ai-agent/classes` | 30s | `fetchWithTimeout()` default |
| `/v1/ai-agent/tasks` | 30s | `fetchWithTimeout()` default |
| `/v1/admin/llm/status`, `/models` | 20s, 30s | `AbortController` with `setTimeout` |
| `/v1/admin/llm/test`, `/active`, `/reset` | 100s (test), 110s (activate), 20s (reset) | `AbortController`; test/activate sit above the ai-service's own `LLM_TEST_TIMEOUT` (90s) cap |

### 6.2 Timeout Implementation Pattern

```javascript
// Pattern used for the long AI calls (600 s in ai-assistant.service.js, 240 s for question generation)
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 600000); // 10 minutes

try {
  const response = await fetch(url, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
    signal: controller.signal
  });
  clearTimeout(timeoutId);
  // handle response
} catch (error) {
  clearTimeout(timeoutId);
  if (error.name === 'AbortError') {
    throw new AppError('AI request timed out', 504, 'AI_TIMEOUT');
  }
  throw error;
}
```

### 6.3 Retry Policy

- **No automatic retries** are implemented at the Backend level.
- AI Service failures are logged and reported to Frontend as-is.
- Frontend may implement user-initiated retry (e.g., "Retry" button on error states).
- For batch operations (e.g., chapter deletion), `Promise.allSettled` ensures partial failures don't block the entire batch.

---

## 7. Data Consistency Patterns

### 7.1 Ownership Boundaries

| Data | Owner | Access Pattern |
|---|---|---|
| Users, Auth, JWT | Backend (MongoDB) | Direct Mongoose CRUD |
| Chapters, Classes, Subjects | Backend (MongoDB) | Direct Mongoose CRUD |
| Study Sessions, Progress | Backend (MongoDB) | Direct Mongoose CRUD |
| Questions | Backend (MongoDB) | AI generates → Backend stores |
| Document Embeddings | AI Service (Qdrant) | AI creates/deletes on Backend request |
| Document Metadata | AI Service (MongoDB) | AI creates on upload |
| Topics (extracted) | Backend (MongoDB) | Upserted from AI response `topic_keys` |
| AI Session State | AI Service (Redis) | 30-min TTL, teacher assistant only |
| LLM Insights | AI Service (computed), Backend (cache) | Generated on demand by the AI Service; the Backend caches the text for a while (Redis or memory) but it is not stored in MongoDB |

### 7.2 Consistency Strategies

**Eventual Consistency (Upload → Process):**
1. Backend creates Chapter in MongoDB immediately
2. PDF sent to AI Service for async processing
3. AI returns `task_id`; client polls `/v1/upload-status/{task_id}`
4. Embeddings become available in Qdrant after processing completes
5. Topics extracted and upserted from AI response `topic_keys`

**Dual-Write Pattern (Delete):**
1. Backend calls AI Service to delete vectors from Qdrant
2. Backend deletes Chapter + ChapterTopics from MongoDB
3. Uses `Promise.allSettled` — AI deletion failure does not prevent MongoDB cleanup

**On-Demand Generation (Insights):**
- AI Service computes insights from student progress data in MongoDB
- The Backend caches the response (see 3.5) and enforces a daily limit per user; nothing is stored in MongoDB
- Frontend displays directly from API response

---

## 8. Shared Contracts Usage Guide

When a change affects the request/response shape crossing the Backend ↔ AI Service boundary:

### 8.1 Contract Files

| File | Purpose |
|---|---|
| `shared-contracts/api-definitions.md` | Endpoint documentation (URLs, methods, parameters) |
| `shared-contracts/data-models.ts` | TypeScript interfaces for request/response shapes |
| `shared-contracts/data-models.schema.json` | JSON Schema mirror of the TypeScript types |

### 8.2 Workflow for Contract Changes

1. **Design** the new/modified endpoint shape
2. **Update** `shared-contracts/api-definitions.md` with endpoint docs
3. **Update** `shared-contracts/data-models.ts` with TypeScript types
4. **Update** `shared-contracts/data-models.schema.json` to mirror types
5. **Implement** in AI Service (FastAPI + Pydantic)
6. **Implement** in Backend (Express + fetch)
7. **Verify** both sides match the contract

### 8.3 Example: Adding a New Cross-Service Endpoint

```typescript
// shared-contracts/data-models.ts
export interface NewAIRequest {
  chapter_id: string;
  user_id: string;
  options?: {
    difficulty?: 'easy' | 'medium' | 'hard';
    count?: number;
  };
}

export interface NewAIResponse {
  success: boolean;
  data: {
    items: Array<{
      id: string;
      text: string;
      score: number;
    }>;
  };
  metadata: {
    generated_at: string;
    model_used: string;
  };
}
```

```markdown
<!-- shared-contracts/api-definitions.md -->
## POST /new-ai-endpoint

**Purpose:** Description of what this endpoint does.

**Request Body:** `NewAIRequest`
**Response:** `NewAIResponse`
**Timeout:** 30s
**Errors:** 400 (validation), 502 (AI service error), 504 (timeout)
```

---

## 9. How to Add a New Cross-Service Feature

### Step-by-Step Guide

1. **Define the feature scope**
   - Which flows involve AI? Which are Backend-only?
   - Does Frontend need new UI components?

2. **Design the API contract**
   - Request/response shapes in `shared-contracts/data-models.ts`
   - Endpoint definition in `shared-contracts/api-definitions.md`

3. **Implement AI Service endpoint** (`ai-service/`)
   - Add Pydantic models in `utils/schema.py`
   - Add route in `main.py`
   - Add service logic in `services/`
   - Test with `pytest`

4. **Implement Backend integration** (`backend/`)
   - Create/update module (controller + service)
   - Add route in module's `routes/`
   - Wire into `routes/v1/index.js`
   - Use `fetch()` with `AI_ENDPOINT` to call AI Service
   - Add error handling with appropriate `AppError` subclass
   - Test with `npm test`

5. **Implement Frontend UI** (`frontend/`)
   - Create/update components
   - Add API calls via `VITE_API_URL`
   - Handle loading, error, and success states
   - Test manually

6. **Update environment variables** if needed
   - Backend: add to `.env` if new env var introduced
   - AI Service: add to `.env` if new env var introduced
   - Document in each relevant repo's `.env.example` and README

7. **Cross-check**
   - Verify request/response shapes match between Backend and AI Service
   - Verify error handling covers all failure modes
   - Verify timeout is appropriate for the operation

---

## 10. Debugging Integration Issues

### 10.1 Common Issues and Solutions

| Symptom | Likely Cause | Solution |
|---|---|---|
| `AI_NOT_CONFIGURED` error | Missing `AI_ENDPOINT` in Backend `.env` | Add `AI_ENDPOINT=http://localhost:8000` to Backend `.env` |
| `AI_TIMEOUT` (504) | AI Service took longer than the call's timeout (240s question generation, 600s teacher assistant) | Check AI Service logs; increase timeout if needed |
| `AI_SERVICE_ERROR` (502) | AI Service returned non-200 | Check AI Service logs for exception |
| Chapter upload succeeds but no embeddings | AI processing failed silently | Check AI Service logs; poll `/v1/upload-status/{task_id}` |
| `fetch failed` network error | AI Service not running or wrong port | Verify AI Service is running on port 8000; check firewall |
| Topics not extracted from AI response | `topic_keys` missing or `is_reuploaded: true` | Check AI Service response; verify PDF parsing |
| AI Agent returns empty content | Session expired (30-min Redis TTL) | Frontend should handle session expiry gracefully |
| Questions not generated | `AI_ENDPOINT` misconfigured | Verify it is the base URL only (`http://localhost:8000`) — the code appends `/v1/generate-questions` |

### 10.2 Debugging Tools

**Check AI Service health:**
```bash
curl http://localhost:8000/health
# or
curl http://localhost:8000/v1/ai-agent/health
```

**Check Backend → AI connectivity:**
```bash
# From the backend directory
node -e "fetch(process.env.AI_ENDPOINT + '/health').then(r => r.json()).then(console.log).catch(console.error)"
```

**Check environment variables:**
```bash
# Backend
grep AI_ENDPOINT backend/.env

# AI Service
grep -E "LLM_PROVIDER|EMBEDDING_PROVIDERS|QDRANT_HOST" ai-service/.env
```

### 10.3 Log Locations

| Service | Log Location | What to Look For |
|---|---|---|
| Backend | Console (Winston logger) | `[AI Endpoint called successfully]`, `[Error calling AI endpoint]`, `[AI agent request timed out]` |
| AI Service | Console (uvicorn logs) | Request/response logs, exceptions, LLM provider errors |
| Frontend | Browser DevTools Network tab | Request payloads, response bodies, status codes |

### 10.4 Testing Integration Endpoints

```bash
# TOKEN is an access token from POST /api/v1/authenticate/login

# Upload a chapter PDF (SuperAdmin)
curl -X POST http://localhost:4000/api/v1/chapters/create-with-pdf \
  -H "Authorization: Bearer $TOKEN" \
  -F "pdf=@test.pdf" -F "chapter_name=Test Chapter" \
  -F "class_id=..." -F "subject_id=..."

# Generate questions (teacher)
curl -X POST http://localhost:4000/api/v1/questions/generate/chapter/CHAPTER_ID \
  -H "Authorization: Bearer $TOKEN"

# Get chapter insights
curl http://localhost:4000/api/v1/topic-progress/ai-insights/chapter/CHAPTER_ID \
  -H "Authorization: Bearer $TOKEN"

# Teacher AI assistant
curl -X POST http://localhost:4000/api/v1/ai-assistant \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Generate a quiz on photosynthesis","classId":"...","subjectId":"..."}'
```

---

## 11. Service Health Checks

### 11.1 Backend Health

```bash
curl http://localhost:4000/ping
# Response: { "message": "Working Fine" }
```

### 11.2 AI Service Health

```bash
curl http://localhost:8000/health
# or
curl http://localhost:8000/v1/ai-agent/health
```

### 11.3 Backend → AI Service Health Check

```javascript
// ai-assistant.service.js — checkHealth()
async checkHealth() {
  const res = await fetchWithTimeout(`${aiEndpoint}/v1/ai-agent/health`,
    { headers: correlationHeaders() }, 5000);
  return await res.json();
}
```

### 11.4 Full Stack Health Check Script

```bash
#!/bin/bash
echo "=== Frontend ==="
curl -s -o /dev/null -w "HTTP %{http_code}" http://localhost:5173/ || echo "DOWN"

echo -e "\n=== Backend ==="
curl -s -o /dev/null -w "HTTP %{http_code}" http://localhost:4000/ping || echo "DOWN"

echo -e "\n=== AI Service ==="
curl -s -o /dev/null -w "HTTP %{http_code}" http://localhost:8000/health || echo "DOWN"

echo -e "\n=== Qdrant ==="
curl -s -o /dev/null -w "HTTP %{http_code}" http://localhost:6333/collections || echo "DOWN"

echo -e "\n=== MongoDB ==="
mongosh --eval "db.runCommand({ping:1})" --quiet || echo "DOWN"
```

---

## 12. Environment Variables Reference

### Backend (`.env`)

```env
PORT=4000
DATABASE_URL=mongodb://...
JWT_SECRET=...
AI_ENDPOINT=http://localhost:8000
AI_SERVICE_API_KEY=your_shared_ai_key
FRONTEND_URL=http://localhost:5173   # base of links in emails and of invite, challenge and class-join links
CLOUD_NAME=...
API_KEY=...
API_SECRET=...
BREVO_API_KEY=...            # mail goes through Brevo when set, else SendGrid
SENDGRID_API_KEY=...
RAZORPAY_KEY_ID=...          # Board Sprint payments
RAZORPAY_KEY_SECRET=...
RAZORPAY_WEBHOOK_SECRET=...
BOARD_SPRINT_ON_SALE=        # true = sell (live keys only)
```

### Frontend (`.env`)

```env
VITE_API_URL=http://localhost:4000/api/v1
VITE_BOARD_SPRINT_ON_SALE=   # true shows the Buy button
```

### AI Service (`.env`)

```env
AI_SERVICE_API_KEY=your_shared_ai_key   # same value as the Backend
LLM_PROVIDER=openrouter          # default only: openrouter | gemini | openai | anthropic; overridable live from /admin → AI System
LLM_TEST_TIMEOUT=90              # cap (s) for admin model test / activate checks
# LLM_SETTINGS_SCOPE=...         # optional; scope of the saved LLM choice (default: per deployment)
EMBEDDING_PROVIDERS=ollama,google # comma-separated fallback chain
QDRANT_HOST=localhost
QDRANT_PORT=6333
MONGO_URI=mongodb://...
REDIS_HOST=localhost
REDIS_PORT=6379
```

---
title: "Question Generation & Endless-Practice Flow"
description: "The cross-service contract for serving and generating practice questions: polling, the backend state machine, and yield-based mastery."
sidebar_position: 320
---

# Question Generation & Endless-Practice Flow

Cross-service reference for how study-session questions are served, generated,
and "run out" gracefully. Touches all three repos:

```
Frontend (useQuestionPolling) ─▶ Backend (questions.service) ─▶ AI Service (/v1/generate-questions)
```

Owner of the logic: `backend/src/modules/questions/services/questions.service.js`.
Client: `frontend/src/hooks/useQuestionPolling.js` + `components/study/QuestionPractice.jsx`.

---

## 1. The contract

`GET /questions/batch/chapter/:chapterId/type/:type/difficulty/:difficulty/session/:sessionId[?retry=true&limit=10]`

This endpoint is a **fast, non-blocking status check** — it NEVER awaits the AI
call. All generation runs as a fire-and-forget background task; the client polls
until questions arrive or it hits a terminal state.

Response is the standard envelope; the batch result lives one level deep:

```jsonc
{ "success": true, "message": "Questions batch fetched successfully",
  "data": { "success": true, "data": [/* questions */], "status": "...", "stage": "...", "message": "..." } }
```

`data.status` values the client acts on:

| status        | meaning                                          | client action                          |
|---------------|--------------------------------------------------|----------------------------------------|
| _(absent)_    | `data.data` has questions                         | render them, stop polling              |
| `generating`  | a background job is in flight (`data.stage` says where: `starting`, `writing`, `saving`) | poll again in 5s, **no** `retry` flag  |
| `failed`      | last generation errored                           | poll again with `retry=true` (max 2x). The backend ignores the flag: it restarts a failed job by itself after a 2 min cooldown, or after 6 hours once it has failed 3 times in a row |
| `mastered`    | chapter is tapped out (content-complete)          | terminal — celebrate, offer next step  |

`data.stage` is present only while `status` is `generating`. It is the job's
current step: `starting` (claimed, not yet calling the AI service), `writing`
(the AI call is running) or `saving` (the questions are being de-duplicated and
stored). It lets the practice screen say more than a spinner. A restarted job
goes back to `starting`.

> ⚠️ The status lives at `data.status`, **not** the top level. Reading it at the
> wrong depth is the original bug that caused the request storm (see §5).

---

Before saving, questions are compared with the stored ones on a normalised form of their text. The form keeps Latin and Devanagari letters and digits, so Hindi and Sanskrit questions are compared correctly. A SuperAdmin can retry failed generation jobs from the admin overview (`POST /admin/metrics/question-jobs/:id/retry` or `.../retry-failed`).

---

## 2. Backend state machine (`_handleNoQuestions`)

When a session has no unanswered questions left (the public demo school never
starts generation; it gets `failed` with a "try another chapter" message):

1. **Chapter has no topics** → return `failed` (generation could not succeed).
2. **Job `processing` & fresh** → return `generating` with its `stage` (never block).
3. **Job `processing` & stale** → atomically restart it (guarded on the `updatedAt`
   that was read, so only one request relaunches), return `generating`. "Stale"
   means no heartbeat for 90 s (see below); a job with no heartbeat (started
   before heartbeats existed) keeps the old rule of 5 min without an update.
4. **Job `failed` & cooldown elapsed** → auto-recover (atomically reset to
   `processing`), restart background generation, return `generating`. The
   cooldown is 2 min, but after 3 failures in a row (`failedAttempts`) it is
   6 hours.
5. **Job `failed` & cooldown not elapsed** → return `failed`. After 3 failures in
   a row the message is a friendly "we couldn't make questions for this
   selection right now, try another chapter or difficulty, or come back in a few
   hours".
6. **Content-complete?** (see §3) → return `mastered`. Terminal.
7. **Otherwise** (no job, or a completed job whose pool is drained) → **endless
   practice**: atomically claim the job and start background generation, return
   `generating`.

Each run makes two AI calls: a small first batch (5 questions, one attempt),
saved at once so the student can start, then the rest of the batch (30 in all).

### Race safety

- `questionGenerationJob` has a **unique** compound index on
  `(chapterId, questionType, difficulty)`.
- `_claimGenerationJob` does an upsert whose filter matches a job that is not
  `processing`, or one whose `updatedAt` is older than 30 min. Concurrent
  first-time requests collide on duplicate-key (11000) → only one wins → no
  duplicate AI generations. The 30-minute clause lets a new run take over a job
  whose server restarted mid-run (a deploy kills the background task); a real
  run is two AI calls of at most 4 min each, so it can never cut into a live one.

### Heartbeat and stage

The process running a job writes `lastHeartbeat` every 30 s and stops when the
run ends. No beat for 90 s means the process died, so the next poll restarts the
job in about a minute and a half instead of waiting out 5 min. A slow AI call
keeps beating and ends at its own 4-minute timeout. The same process records
`stage` as it goes (`starting`, then `writing` around the first AI call, then
`saving`); both writes are best effort and never fail the run.

### Retry cap

Each failed run adds 1 to `failedAttempts` on the job, and any successful run
resets it to 0. Once it reaches 3 the auto-retry waits 6 hours instead of 2 min,
so a selection the AI cannot serve (for example a poem it returns nothing for)
stops costing an AI call every couple of minutes while a student polls.

### Serving each question once

The same question can exist twice under different ids (older generation runs,
before insert-time de-duplication). `getQuestionsBatch` serves each question text
once per session: it skips stems the student already answered in the session and
stems already picked for the batch. Nothing is changed in the database.

### Timeouts (must stay ordered)

- AI fetch abort: **4 min** (`AI_REQUEST_TIMEOUT_MS`).
- Stale-job threshold: **90 s** without a heartbeat (**5 min** for a job with no heartbeat, `STALE_TIMEOUT_MS`).
- Frontend poll interval: **5 s**; total budget **~5 min** (`MAX_POLLS`).

A hung AI call aborts (→ `failed`) *before* the stale logic could spawn a
duplicate. Polls are far under the 30 s axios timeout because the endpoint
returns instantly.

---

## 3. Endless practice that masters *honestly* (yield-based)

Goal: the student practises as long as they want, with genuinely-new questions —
and mastery fires only when the chapter is *actually* exhausted, never on
duplicate volume. Three mechanisms make this correct:

1. **Context rotation (AI service).** `search_topics_rag` pulls a broad pool of
   the chapter's chunks (`QG_CANDIDATE_POOL`) and **randomly samples**
   `QG_CANDIDATE_SAMPLE` of them per call. Successive generations draw on
   different material instead of always rewording the first ~10 chunks.
   > This was the critical bug: a plain `scroll(limit=10)` returned the *same*
   > chunks every call, so "endless" generation could only reword the chapter's
   > opening pages — and a count-based cap would have counted those duplicates as
   > mastery. Verified against real data: chapters span 1–208 chunks.
2. **Dedup on insert (backend).** `_dedupeNewQuestions` drops any question whose
   normalized text already exists for the chapter (or repeats within the batch).
   Only genuinely-new questions are saved and counted.
3. **Yield-based mastery (backend).** A generation run that adds fewer than
   `MIN_NEW_PER_RUN` new questions is "low yield". After `LOW_YIELD_LIMIT`
   *consecutive* low-yield runs (tracked in `job.lowYieldStreak`, reset on any
   productive run) the selection is `contentComplete`. `HARD_CAP` is only an
   absolute cost ceiling. **No guessed number drives mastery** — the chapter's
   own content does.

Plus:
- **Prefetch:** when `≤ PREFETCH_AHEAD` unanswered questions remain,
  `getQuestionsBatch` warms the next batch in the background → no mid-session wait.
- **Mastery moment:** once content-complete, draining the pool returns `mastered`;
  the UI celebrates (🏆) and points to the next chapter / difficulty / finishing.
  A new session reshuffles the existing pool — served questions are drawn from
  the pool and shuffled in JS with Fisher-Yates (not via MongoDB `$sample`), and
  each question's answer options are shuffled too, so the correct answer is not
  always in the same position.
- Generation targets the requested `difficulty` (passed to the AI, lowercased).

> **Why not a chunk-count or fixed cap?** Because the generator's output isn't
> guaranteed distinct, a raw count is inflated by duplicates and would declare
> false mastery. Yield is the only signal that reflects *distinct* content
> remaining. See §4.

### Config knobs

Backend `.env`:
```env
QUESTION_PREFETCH_AHEAD=10   # warm next batch when this many or fewer remain
QUESTION_MIN_NEW_PER_RUN=3   # a run adding fewer new questions = "low yield"
QUESTION_LOW_YIELD_LIMIT=2   # consecutive low-yield runs before mastery
QUESTION_HARD_CAP=300        # absolute cost ceiling per (chapter,type,difficulty)
QUESTION_FIRST_BATCH_SIZE=5  # questions in the fast first AI call
QUESTION_BATCH_SIZE=30       # questions per run, both calls together
QUESTION_FIRST_BATCH_MAX_RETRIES=1  # AI attempts for the first call
QUESTION_PREWARM_ON_UPLOAD=false    # true = generate as soon as a chapter PDF is ingested
QUESTION_PREWARM_TYPES=mcq
QUESTION_PREWARM_DIFFICULTIES=Easy,Medium,Hard
```
The failed-job cooldown (2 min), the retry cap (3 failures, then 6 hours), the
heartbeat (every 30 s, stale after 90 s) and the 30-minute takeover are fixed in
code, not env settings.
AI service `.env`:
```env
QG_CANDIDATE_POOL=200        # chapter chunks considered per generation
QG_CANDIDATE_SAMPLE=12       # chunks randomly fed to the LLM per call
```

Structured logging (Winston) now covers the full generation lifecycle — every status transition, DB error, and retry is logged with metadata at info/warn/error levels.

---

## 4. Why mastery instead of infinite identical questions

- A chapter's source content is finite; past ~100–150 the LLM only produces
  reworded duplicates. Re-drilling those is weak learning (recognition, not recall).
- The students who hit the wall are the most engaged ones. Handle the moment as
  an **achievement**, not an error.
- A celebration + clear next step deepens the loop (chapter → chapter → revision →
  exam prep) without spending more AI calls.

---

## 5. Edge cases covered

- Status read at correct envelope depth (the original storm bug).
- `retry=true` no longer blocks the request on a synchronous AI call.
- No duplicate concurrent generations (atomic claim + unique index).
- Stuck/crashed jobs auto-restart (about 90 s after the last heartbeat; 5 min for a job without one), guarded against double-restart.
- A job left `processing` for 30 min by a restart can be claimed again, so it cannot block its chapter.
- A selection that fails 3 times in a row backs off for 6 hours instead of retrying every 2 min.
- Duplicate stored questions are served once per session.
- Network/axios timeout resumes **plain** polling (never retries → no storm).
- Tab hidden pauses polling; unmount clears the timer.
- Generation only ever reworded the first ~10 chunks → fixed by context rotation.
- Count inflated by duplicate questions → fixed by dedup-on-insert; mastery is
  yield-based, not count-based.
- One unlucky low-yield random sample → can't trigger mastery (needs
  `LOW_YIELD_LIMIT` consecutive low-yield runs).
- AI returns no questions at all → `failed`, even if older questions exist; it never counts toward mastery.
- Tapped out before the student ever saw a question → friendly "try later".
- Failed jobs auto-recover after 2 min cooldown (was: permanent death).
- Non-11000 DB errors in job claim return graceful `generating` instead of 500.
- Structured logging for generation lifecycle (info/warn/error with metadata).

---

## 6. Roadmap — fallback ladder (future phases)

Done: non-blocking polling, endless practice, prefetch, **context rotation +
dedup-on-insert + yield-based mastery**, mastery moment, failed-job auto-recovery,
DB error resilience, structured production logging, updated test suite.

When fresh-distinct questions run low, walk this ladder (cheapest + most valuable
first) instead of only generating or only stopping:

| Tier | Serve | LLM cost | Value | Status |
|------|-------|----------|-------|--------|
| 1 | **Mistakes-first / spaced repetition** (re-serve wrong/hard answers, spaced) | none | highest | TODO |
| 2 | **Difficulty escalation** (Easy → Medium → Hard) | none | high | TODO |
| 3 | **Question-type switch** (MCQ ↔ fillblanks on same topics) | none | medium | TODO |
| 4 | **Synthetic variants** (vary numbers/scenarios for numeric subjects) | low | medium | TODO |
| 5 | **Cross-chapter mixed revision** ("revision mode", exam-prep) | none | high | TODO |
| 6 | **Recycle reshuffled** (re-serve previously-correct) | none | low | last resort |

Tiers 1–2 reuse data already in `UserAnswer` + topic progress; they're the
highest ROI next step and also award the existing badge/mastery systems.

### Also worth doing later

- **Semantic dedup:** `_dedupeNewQuestions` catches verbatim / punctuation-only
  repeats via normalized text. Reworded-but-equivalent questions still pass — an
  embedding-similarity check would catch those (the AI service already has an
  embedding pipeline to reuse).
- **Badge wiring:** fire a "Chapter Mastered" badge on the `mastered` event via the
  existing badge system (`POST /badges/check`).

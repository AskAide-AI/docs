---
title: "Frontend Study Session Flow - Automation Testing Guide"
description: "How a study session runs in the UI: selectors, the question polling state machine, batch responses, and the mastered state — for test automation."
sidebar_position: 60
---

# Frontend Study Session Flow - Automation Testing Guide

This document provides **CSS selectors** and flow information for automating the study session on the AskAideAI frontend platform.

---

## Component Type: HeadlessUI Listbox (NOT native `<select>`)

The dropdowns are `ui/Dropdown`, a wrapper around `ui/Field` + `ui/Select`. `Select` is a **[@headlessui/react](https://headlessui.com/) Listbox**.

The form is revealed step by step: only **Class** is on screen at first. **Subject** appears after a class is picked, **Chapter** after a subject, and **Question Type**, **Difficulty** and **Start Learning** after a chapter.

---

## CSS Selectors Configuration

```javascript
const field = (label) => `.ui-field:has(> label:text-is("${label}"))`;

const STUDY_CONFIG_SELECTORS = {
  classDropdown:        `${field('Class')} button`,         // placeholder "Select class"
  subjectDropdown:      `${field('Subject')} button`,       // placeholder "Select subject"
  chapterDropdown:      `${field('Chapter')} button`,       // placeholder "Choose a chapter"
  questionTypeDropdown: `${field('Question Type')} button`, // default "Multiple Choice"
  difficultyDropdown:   `${field('Difficulty')} button`,    // default "Easy"

  optionsList: '[role="listbox"]',       // appears after click
  option: '[role="option"]',
  selectedIndicator: 'svg.lucide-check', // inside the chosen option

  startButton: 'button:has-text("Start Learning")',
  quickStart: 'button:has-text("Quick Start")', // returning users with a recent session

  configLoading: 'text="Setting up your study session..."',
  spinner: 'svg.animate-spin',
  errorMessage: '[role="alert"] p',
};
```

A subject with no chapters, and a chapter that is not ready, are listed with "(Coming Soon)" and cannot be picked.

---

## Question Polling State Machine

The `useQuestionPolling` hook (see `src/hooks/useQuestionPolling.js`) drives question loading with these states:

| State | UI Treatment | Meaning |
|---|---|---|
| `loading=true` | Full-screen skeleton | Initial load before first batch arrives |
| `isGenerating=true` | Inline spinner + a progress line | Backend reports `"generating"`; polling every 5s. With a `stage` in the response the line reads "Getting your questions ready..." (`starting`), "Writing new questions from your chapter..." (`writing`) or "Almost there, saving your questions..." (`saving`); with none, the typewriter messages show |
| `inlineError` set | Inline error bubble (mid-session, non-blocking) | A batch fetch failed after questions were already shown |
| `error` set | Full-screen error with "Try Again" button | Initial load failed before questions ever appeared |
| `mastered=true` | Inline celebration banner (Trophy icon) | Chapter tapped out; see **Mastered State** below |
| `retryCount` | Hidden; drives retry limit UX | Number of `"failed"` re-kicks attempted (max 2) |

**Entry point:** `loadQuestions(isPolling)`
- `isPolling=false` (default): Shows full-screen skeleton — use for the very first load.
- `isPolling=true`: Suppresses full-screen loader — use for next-batch fetches so the chat history doesn't flash white.

---

## Batch Endpoint Response Format

`GET /questions/batch/chapter/:chapterId/type/:type/difficulty/:difficulty/session/:sessionId`

The endpoint is a **fast status check** — it NEVER blocks on AI generation. The batch result lives inside the standard envelope:

```json
{
  "success": true,
  "message": "...",
  "data": {
    "success": true,
    "data": [],
    "status": "generating | failed | mastered",
    "message": "..."
  }
}
```

### Status-Field Values

| Value | Meaning | Hook Behaviour |
|---|---|---|
| Absent / `undefined` + non-empty `data` array | Questions are ready | Stop polling, render questions immediately |
| `"generating"` | AI is still generating; check back later. May carry `stage`: `starting`, `writing` or `saving` | Keep polling every 5s (max 60 polls ≈ 5 min total budget); store the stage for the progress line |
| `"failed"` | Generation failed; backend can retry | Re-kick once with `retry=true`, then resume polling (max 2 retries, then give up with inline error) |
| `"mastered"` | All questions exhausted for this selection | Terminal; set `mastered=true` — celebrate, don't error (see below) |

---

## Mastered State

`mastered` is a **positive terminal state** — not an error. It means the student has answered every question the AI can generate for the current selection (chapter + difficulty + question type).

**UI treatment:** An inline celebration message with a Trophy icon: "🏆 You've mastered this selection!" plus a "Finish & see results" button.

**Key behaviours:**
- **Auto-reset:** `mastered` resets to `false` when `session.chapterId`, `session.difficulty`, or `session.questionType` changes (an effect in `useQuestionPolling`).
- **Yield-based, not cap-based:** There is no `CONTENT_CAP` or fixed-number limit. Mastery is determined by the backend's yield-based exhaustion — the student gets every question the AI can generate for that selection.
- **Edge case — pre-load mastery:** If the backend returns `mastered` before the student ever saw a question, the hook surfaces: "No questions are available for this selection yet. Please try again later." instead of the celebration banner.

---

## How to Select an Option Programmatically

```javascript
// Playwright example
async function selectDropdownOption(page, labelText, optionText) {
  // 1. Open the dropdown
  await page.click(`.ui-field:has(> label:text-is("${labelText}")) button`);

  // 2. Wait for the list
  await page.waitForSelector('[role="listbox"]', { state: 'visible' });

  // 3. Click the option
  await page.locator(`[role="option"]:has-text("${optionText}")`).click();

  // 4. Wait for the list to close
  await page.waitForSelector('[role="listbox"]', { state: 'hidden' });
}

// Usage:
await selectDropdownOption(page, 'Class', '10th');
await selectDropdownOption(page, 'Subject', 'Science');
await selectDropdownOption(page, 'Chapter', 'Light');
```

---

## Selection Flow Order (REQUIRED)

```
┌─────────────────────────────────────────────────────────────────┐
│  1. CLASS          2. SUBJECT         3. CHAPTER                │
│  (always     ──►   (appears after ──► (appears after            │
│   shown)            class)             subject)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. QUESTION TYPE      5. DIFFICULTY       6. START BUTTON      │
│  (appears after        (appears after      (appears after       │
│   chapter; mcq)         chapter; Easy)      chapter)            │
└─────────────────────────────────────────────────────────────────┘
```

> [!IMPORTANT]
> A later field is not in the DOM until the earlier one is chosen, so wait for it to appear rather than to become enabled.
>
> On phones **Start Learning** is pinned above the bottom bar (position fixed), so scroll is not needed to reach it.

### Pre-filled configurations

The config can arrive already filled in. Automation should check the trigger text before selecting:

| Source | How it arrives |
|--------|----------------|
| Progress page "Start Learning" | `location.state.preselectConfig` |
| Onboarding wizard | `location.state.preselectConfig` (`mcq` / `Easy` defaults) |
| Joined class (`/join/:code`) or challenge results | `location.state.preselectConfig` (`mcq` / `Medium`) |
| **Practise these** on the results screen | `location.state.preselectConfig` (`Easy`) |
| Chapter tried on `/try` before signup | `localStorage` key `askaide:tryChoice` (kept 24 h, read once by `Home.jsx` or the onboarding wizard, then cleared) |
| Last pick on this browser (students without a school class list) | `localStorage`, via `utils/studyLastConfig.js` |

To start from a blank config in a test, use a fresh browser context and an account with no earlier session.

---

## Wait Conditions Between Selections

| Action | Wait For |
|--------|----------|
| After page load | `text="Setting up your study session..."` disappears |
| After selecting Class | The Subject field appears |
| After selecting Subject | The Chapter field appears |
| After selecting Chapter | **Start Learning** appears |
| After clicking Start | **Start Learning** disappears (session created, practice screen shown) |

---

## Complete Automation Example

```javascript
async function startStudySession(page, config) {
  const { className, subject, chapter, questionType, difficulty } = config;

  await page.goto('/study');
  await page.waitForSelector('button:has-text("Select class")', { timeout: 10000 });

  await selectDropdownOption(page, 'Class', className);
  await selectDropdownOption(page, 'Subject', subject);
  await selectDropdownOption(page, 'Chapter', chapter);

  // Optional: change the defaults
  if (questionType === 'fillblanks') {
    await selectDropdownOption(page, 'Question Type', 'Fill in Blanks');
  }
  if (difficulty && difficulty !== 'Easy') {
    await selectDropdownOption(page, 'Difficulty', difficulty);
  }

  const start = page.locator('button:has-text("Start Learning")');
  await start.click();
  await start.waitFor({ state: 'hidden', timeout: 30000 });
}
```

---

## During and After a Session

| Behaviour | Detail |
|-----------|--------|
| Answer saving | Each answer is sent on its own (`POST /user-answers/batch` with one answer) right after it is given. A failed save goes to `localStorage.unsyncedAnswers` and is retried when `Home` mounts, the next session starts or the connection returns. |
| Tab or app switch | No dialog. Switching tabs does not interrupt the test flow. |
| In-app navigation | Clicking the Navbar, sidebar, BottomNav or mobile menu during a session opens the "leave session?" `ConfirmDialog`. |
| Leaving without End Session | The session is ended for the student: `PATCH /sessions/:id/end` on in-app navigation, or a `keepalive` fetch on `pagehide` when the tab closes. Sessions with no answers are not ended. |
| Practice tour | Starts after the first answer (about 1.8 s later), not when the session loads. It draws no dimming overlay, so the answer buttons stay clickable; automation can still dismiss it. |
| Wrong answer | The answer panel (`data-testid="answer-panel"`) shows the verdict and the full explanation, with **Next** pinned below it; focus moves to **Next**. The session does not advance until **Next** is pressed. A right answer advances by itself after 1.5 s. |
| Report | A **Report** text button sits under the question. It reports the question that was on screen when it was tapped, and the 1.5 s auto-advance pauses while its sheet is open. The 1 to 4 option shortcuts ignore keys typed in fields and are off while a dialog is open. |
| 10-answer pause | After every 10th answer a card under the answered question says "10 done. You got N of 10 right. Continue or finish?" with **Continue** and **Finish and see results**; there is no **Next** while it shows. A first session also gets a "5 done!" card with **Keep going**, which gives way to the pause at 10. |
| Fill-in-the-blank marking | A typed answer matches the key ignoring letter case, spaces, a hyphen between two letters, a trailing full stop and subscript or superscript digits (`CO₂` equals `CO2`). Other digits and a minus sign must match. Multiple choice stays exact. The box turns off auto-capitalise, auto-correct and spell check. |
| History | Each answered question is one line (a wrong one keeps the right answer). Options never show an old `A.` to `D.` letter. `*italic*` and `**bold**` in questions and explanations render as emphasis. |
| Results | The results dialog opens first; a new badge is its own card after it. Esc does what **Back to Dashboard** does and a tap outside does nothing (focus is trapped and the page behind is inert). A **Weak topics** card (`data-testid="weak-topics"`) lists topics under 50% correct in the session with **Practise these**; with no weak topic, **Practise again** shows instead. The rating is one line under the primary button. With 3+ answers, **Challenge on WhatsApp** (shorter label "Challenge a friend" below 360 px) and a copy-link button are in the pinned footer. |
| Survey | The 0 to 10 survey (`data-testid="nps-scores"`, 44 px cells, **Not now**) opens only when the student leaves the results (Back to Dashboard, X, Esc or Practise these), never over the score. |

---

- A served question that does not match the session's chapter or difficulty is dropped and refetched, and a late reply for a session already left is ignored.
- After a Class 10 or 12 session of at least 5 answers with 50% or more, the results screen may offer a free Board Sprint paper (at most once in 3 days, 7 days after it is closed, never for staff, demo accounts or owners).

## Option Values Reference

### Question Types
| Display Text | Value |
|--------------|-------|
| Multiple Choice | `mcq` |
| Fill in Blanks | `fillblanks` |

### Difficulties
| Display Text | Value |
|--------------|-------|
| 🟢 Easy | `Easy` |
| 🟡 Medium | `Medium` |
| 🔴 Hard | `Hard` |

---

## HeadlessUI Listbox DOM Structure

Simplified:

```html
<div class="ui-field">
  <label class="ui-label">Class</label>
  <div class="ui-select">
    <label class="ui-sr-only">Class</label>
    <button class="ui-input ui-select__button">
      <span class="ui-select__value ui-select__value--placeholder">Select class</span>
      <svg><!-- ChevronDown --></svg>
    </button>

    <!-- appears on click; flips above the button when there is more room there -->
    <ul role="listbox" class="ui-select__options">
      <li role="option" class="ui-select__option">
        <span>10th</span>
        <!-- on the selected option: <svg class="lucide-check ui-select__check"> -->
      </li>
    </ul>
  </div>
</div>
```

---

## Files Reference

| Component | Path |
|-----------|------|
| Dropdown / Select | `src/components/ui/Dropdown.jsx`, `src/components/ui/Select.jsx` |
| StudyConfig | `src/components/study/StudyConfig.jsx` |
| Home | `src/components/study/Home.jsx` |
| QuestionPractice | `src/components/study/QuestionPractice.jsx` |
| useQuestionPolling | `src/hooks/useQuestionPolling.js` |
| Endpoints | `src/api/endpoints.js` |
| Study API | `src/api/study.api.js` |

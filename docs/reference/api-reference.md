---
title: "API Reference — AskAide AI"
description: "The full API reference for both services: authentication, every backend and AI service endpoint with request and response examples, and errors."
sidebar_position: 620
---

# API Reference — AskAide AI

> Comprehensive reference for all Backend and AI Service endpoints.

---

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Backend API (`/api/v1/`)](#backend-api)
  - [Authentication](#1-authentication)
  - [Profile](#2-profile)
  - [Content](#3-content)
  - [Questions](#4-questions)
  - [Sessions](#5-sessions)
  - [User Answers](#6-user-answers)
  - [Progress](#7-progress)
  - [Gamification](#8-gamification)
  - [Quiz](#9-quiz)
  - [Teacher Dashboard](#10-teacher-dashboard)
  - [Parent Dashboard](#11-parent-dashboard)
  - [Question Paper](#12-question-paper)
  - [School & Sections](#13-school--sections)
  - [AI Assistant](#14-ai-assistant)
  - [Supporting](#15-supporting)
  - [Inline Feedback](#16-inline-feedback)
  - [Behavioral Prompt](#17-behavioral-prompt)
  - [Suggestions / Feature Requests](#18-suggestions--feature-requests)
  - [Admin Metrics](#19-admin-metrics)
  - [AI System (LLM)](#20-ai-system-llm)
  - [Challenges](#21-challenges)
  - [Teacher Class Links](#22-teacher-class-links)
  - [Notifications](#23-notifications)
  - [Health](#24-health)
  - [Fees](#25-fees)
  - [Attendance](#26-attendance)
  - [Timetable](#27-timetable)
  - [Gradebook](#28-gradebook)
  - [Onboarding (import, TC, parent logins)](#29-onboarding-student-import-transfer-certificates-parent-logins)
  - [Notices](#30-notices)
  - [Principal Today](#31-principal-today)
  - [Demo School](#32-demo-school)
  - [Announcements](#33-announcements)
  - [Board Sprint](#34-board-sprint)
  - [Session Feedback](#35-session-feedback)
  - [Principal Dashboard and Accounts](#36-principal-dashboard-and-accounts)
  - [Student Accounts](#37-student-accounts)
  - [Email Campaigns](#38-email-campaigns)
- [AI Service API (`/`)](#ai-service-api)
  - [Document Management](#1-document-management)
  - [Search & RAG](#2-search--rag)
  - [AI Insights](#3-ai-insights)
  - [AI Agent](#4-ai-agent)
  - [Topic Management](#5-topic-management)
  - [Health & Monitoring](#6-health--monitoring)
  - [Admin LLM](#7-admin-llm)
- [Error Codes](#error-codes)
- [Rate Limits](#rate-limits)
- [Appendix: Data Models](#appendix-data-models)

---

## Overview

| Service | Base URL | Protocol | Auth |
|---------|----------|----------|------|
| **Backend** | `http://localhost:4000` | REST | JWT Bearer (via Cookie, Header, or Body) |
| **AI Service** | `http://localhost:8000` | REST | `x-api-key` header (shared secret) |

**Frontend never calls AI Service directly.** All AI calls are proxied through the Backend.

### Common Headers

```
Content-Type: application/json
Authorization: Bearer <jwt_token>        # Backend only
```

### Response Envelope

All Backend endpoints return responses wrapped in:

```json
{
  "success": true,
  "message": "Human-readable message",
  "data": { ... }
}
```

Errors use `{ "success": false, "message": "...", "code": "ERROR_CODE" }` (see [Error Response Format](#error-response-format)). Exceptions: `POST /authenticate/login`, `/signup`, `/google` and `/refresh` return `tokens` and `user` at the top level instead of under `data`, the leaderboard endpoints return `{ success, data }` without a `message`, and the [Quiz](#9-quiz), [Question Paper](#12-question-paper) and API log endpoints build their own bodies (some without `message`; question paper history puts `pagination` next to `data`).

---

## Authentication

### JWT Token

- Obtained via `POST /authenticate/login`, `POST /authenticate/signup` or `POST /authenticate/google`
- Accepted via Header (`Authorization: Bearer <jwt>`), else the httpOnly `aa_at` cookie, or Body (`{ token }`)
- **Cookies:** login, Google sign-in, signup, demo login and `/authenticate/refresh` also set httpOnly cookies `aa_at` (access token, path `/`) and `aa_rt` (refresh token, only sent to `/api/v1/authenticate`); `/authenticate/logout` clears them. The JSON body still carries `tokens`. `/refresh` and `/logout` read `refreshToken` from the body first, else the `aa_rt` cookie (`400 MISSING_REFRESH_TOKEN` if neither). A `POST`, `PUT`, `PATCH` or `DELETE` that carries an auth cookie and no `Authorization` header must come from an allowed `Origin` or `Referer`, otherwise it fails with `403 CSRF_ORIGIN`
- **accessToken** expires after 2 hours; **refreshToken** expires after 30 days (`REFRESH_TOKEN_EXPIRY`, default `30d`). Each user keeps at most 10 active refresh tokens (`MAX_REFRESH_TOKENS`); the oldest is dropped when an 11th is issued (multi-device support)
- Refresh tokens are **single-use**: `POST /authenticate/refresh` claims the old token atomically and returns a new pair, so a second refresh with the same token fails with `401`
- Admin-protected endpoints require `accountType: "SuperAdmin"`

### Role-Based Access

| Role | Access Level |
|------|-------------|
| `Student` | Own data, practice sessions, quizzes, challenges, referrals |
| `Teacher` | Their own teacher dashboard, quizzes (including homework status, reminders and deadlines), question papers, AI assistant, class join links, attendance, fee collection and notices for their class or section |
| `Principal` | School-scoped dashboards; teacher, school and section management, fees, attendance, timetable, gradebook, notices and student import within their own school |
| `Parent` | Linked children's data, progress overview, and the child's school view (attendance, fees receipts, report cards, notices, homework) |
| `SuperAdmin` | Full access; passes every role guard |

Routes keyed by a user id (`/streaks/:userId`, `/progress/user/:userId`, `/teacher-dashboard/:teacherId/...` and the others noted below) serve only the signed-in user's own data; a SuperAdmin may open anyone's. Other callers get `403` with `code: "NOT_YOUR_DATA"`. Teachers, principals and parents see students through their own dashboards, which check the teacher–student, school or parent–child link.

---

## Backend API

### 1. Authentication

Base: `/api/v1/authenticate/`

---

#### POST `/login`

Login with username (or email) and password.

**Rate limit:** 10 per 15 minutes (shared with `/google`).

**Request:**
```json
{
  "userName": "john",
  "password": "secret123"
}
```

`userName` accepts either the username or the email address.

**Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": "2h"
  },
  "user": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "userName": "john",
    "name": "John Doe",
    "email": "user@example.com",
    "accountType": "Student",
    "image": "https://..."
  }
}
```

**Errors:** 400 (validation), 401 (`INVALID_CREDENTIALS`; `NO_LOCAL_PASSWORD` for a Google-only account), 429 (too many attempts)

---

#### POST `/signup`

Register a new user. The new account is signed in straight away (tokens are returned). `user.emailVerified` is `false` and a confirmation link is emailed; nothing is blocked while it is unconfirmed (the app shows a banner), and a mail failure never fails signup.

**Rate limit:** 10 per hour.

**Request:**
```json
{
  "userName": "john",
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Secret123",
  "confirmPassword": "Secret123",
  "accountType": "Student",
  "referralCode": "K7QM2P",
  "acquisition": {
    "source": "referral",
    "ref": "K7QM2P",
    "utmSource": "whatsapp",
    "landingPath": "/signup",
    "firstSeenAt": "2026-10-09T10:15:00.000Z"
  }
}
```

| Field | Required | Notes |
|-------|----------|-------|
| `userName` | Yes | 3–50 characters, unique |
| `name` | Yes | 2–100 characters |
| `email` | Yes | Valid email, unique |
| `password` | Yes | 8–128 characters, see requirements below |
| `confirmPassword` | Yes | Must equal `password` |
| `accountType` | No | `Student` (default) or `Teacher` (teacher self-signup). Any other value is rejected with `400` "Account type must be Student or Teacher". Principal accounts are created by an admin and linked to a school; parents are linked through the parent module |
| `contactNumber` | No | 10–15 characters: digits, spaces, `-`, optional leading `+` |
| `referralCode` | No | A friend's invite code (max 10 chars). Credits the new account to that friend |
| `acquisition` | No | First-touch attribution (`UserAcquisition`): `source` (`referral` \| `challenge` \| `class` \| `organic`), `ref`, `utmSource`, `utmMedium`, `utmCampaign`, `landingPath`, `firstSeenAt`. All optional |

**Password requirements:**
- Minimum 8 characters
- Must include at least one letter and one number (any other characters allowed)

**Response (201):**
```json
{
  "success": true,
  "message": "User registered successfully",
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
  },
  "user": { "_id": "64f1a2b3c4d5e6f7a8b9c0d1", "userName": "john", "accountType": "Student", "...": "..." },
  "referral": { "attributed": true, "referrerName": "Riya" }
}
```

`referral` is `null` when no `referralCode` was sent. A bad or stale code **never fails signup**: it comes back as `{ "attributed": false, "reason": "INVALID_CODE" }` (other reasons: `MISSING`, `SELF`, `USER_NOT_FOUND`, `NOT_NEW`, `ALREADY_REFERRED`).

**Errors:** 400 (validation failed, `INVALID_ACCOUNT_TYPE`, `USERNAME_TAKEN`, `EMAIL_TAKEN`), 429 (too many attempts)

---

#### POST `/google`

Sign in, or sign up, with a Google ID token. The Backend verifies the token with Google, then finds the account by Google ID, else links it by email, else creates a new account.

**Rate limit:** 10 per 15 minutes (shared with `/login`).

**Request:**
```json
{
  "idToken": "<Google ID token>",
  "accountType": "Teacher",
  "referralCode": "K7QM2P",
  "acquisition": { "source": "referral", "ref": "K7QM2P" }
}
```

`accountType` (`Student` | `Teacher`), `referralCode` and `acquisition` are optional and are used **only when this call creates the account**. A new account is a `Teacher` when `accountType: "Teacher"` is sent (teacher Google signup), otherwise a `Student`.

**Response (200):**
```json
{
  "success": true,
  "message": "Login successful",
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": "2h"
  },
  "user": { "_id": "64f1a2b3c4d5e6f7a8b9c0d1", "accountType": "Teacher", "...": "..." },
  "isNewUser": true,
  "referral": { "attributed": true, "referrerName": "Riya" }
}
```

`referral` follows the same rules as `/signup` and is `null` for an existing account or when no code was sent.

**Errors:** 400 (`GOOGLE_NO_EMAIL`, `GOOGLE_EMAIL_UNVERIFIED`), 401 (`INVALID_GOOGLE_TOKEN`), 429 (too many attempts), 500 (`GOOGLE_NOT_CONFIGURED`)

---

#### POST `/refresh`

Exchange a refresh token (from the body, else the `aa_rt` cookie) for a new access + refresh token pair. Refresh tokens are **single-use**: the old token is claimed and revoked in one atomic step, so if two requests send the same token at the same moment only one gets new tokens.

**Request:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Token refreshed successfully",
  "tokens": {
    "accessToken": "eyJhbGciOiJIUzI1NiIs...",
    "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
    "expiresIn": "2h"
  }
}
```

**Retry grace:** if the response to a refresh is lost, the client may send the same token again. A repeat of a token that was rotated 2 to 60 seconds earlier gets a fresh pair (so a dropped response does not log the user out). A repeat within 2 seconds of the rotation, or more than 60 seconds after it, gets `401 REFRESH_TOKEN_REVOKED`.

**Errors:** 401 (`INVALID_REFRESH_TOKEN`, `REFRESH_TOKEN_REVOKED` — already used or logged out, `REFRESH_TOKEN_EXPIRED`, `USER_NOT_FOUND`)

> **Client note:** with several tabs open, refresh once and share the result. The web app takes a cross-tab lock before refreshing and reuses tokens another tab has just saved, so tabs never race with the same refresh token.

---

#### POST `/logout`

Revoke a refresh token. The access token stays valid until it expires.

**Request:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Logged out successfully",
  "data": null
}
```

---

#### POST `/changepassword`

Change password for logged-in user. Revokes all of the user's refresh tokens.

**Request:**
```json
{
  "oldPassword": "OldSecret123",
  "newPassword": "NewSecret456",
  "confirmPassword": "NewSecret456"
}
```

**Password requirements** (same as signup): minimum 8 characters, with at least one letter and one number.

**Response (200):**
```json
{
  "success": true,
  "message": "Password changed successfully"
}
```

`confirmPassword` must match `newPassword`. Not available in the demo school.

**Errors:** 400 (validation), 401 (incorrect old password), 403 (`DEMO_READ_ONLY`)

---

#### POST `/reset-password-token`

Request a password reset email. The link opens `{FRONTEND_URL}/update-password/:token` and is valid for 5 minutes.

**Rate limit:** 5 per 15 minutes (shared with `/reset-password`).

**Request:**
```json
{ "email": "john@example.com" }
```

**Response (200):**
```json
{
  "success": true,
  "message": "Reset password token generated",
  "data": { "success": true, "message": "Email sent successfully, You can change your password" }
}
```

**Errors:** 400 (no account with this email)

---

#### POST `/reset-password`

Reset password with token from email. Revokes all of the user's refresh tokens.

**Rate limit:** 5 per 15 minutes (shared with `/reset-password-token`).

**Request:**
```json
{
  "token": "abc123def456",
  "password": "NewSecret456",
  "confirmPassword": "NewSecret456"
}
```

**Password requirements** (same as signup): minimum 8 characters, with at least one letter and one number.

**Response (200):**
```json
{
  "success": true,
  "message": "Password reset successfully"
}
```

**Errors:** 400 (invalid token, validation), 403 (expired token), 429

---

#### POST `/sendotp`

Email a 6-digit code to an address. Public; 5 per 15 minutes.

**Request:** `{ "email": "john@example.com" }`

**Response (200):** `message` "OTP sent successfully".

---

#### POST `/verify-email`

Verify an email address with a code from `/sendotp`. Public; 10 per 15 minutes (shared with `/verify-email-link`).

**Request:**
```json
{
  "email": "john@example.com",
  "otp": "123456"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Email verified successfully",
  "data": { "success": true, "message": "OTP verified successfully" }
}
```

**Errors:** 400 (code not found, expired or wrong)

---

#### POST `/verify-email-link`

Confirm an email address from the link in the signup email (the app page `/verify-email/:token`). Public, rate limited. The token is single use and valid for 7 days.

**Request:**
```json
{
  "token": "<64 hex characters from the email link>"
}
```

**Response (200):** `message` "Email confirmed", `data` is `{ "verified": true }`.

**Errors:** 400 `VERIFY_LINK_INVALID` (expired or already used)

---

#### POST `/resend-verification`

Email a new confirmation link to the signed-in user. Requires auth; 3 per hour.

**Response (200):** `data` is `{ "sent": true }`, or `{ "alreadyVerified": true }` when `user.emailVerified` is not `false`. Not available in the demo school.

---

### 2. Profile

Base: `/api/v1/profile/`

**Auth required for all endpoints.**

---

#### GET `/details`

Get logged-in user's full profile.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "userName": "john",
    "email": "john@example.com",
    "accountType": "Student",
    "image": "https://...",
    "class": "64f1a2b3c4d5e6f7a8b9c0d2",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "updatedAt": "2024-06-20T14:22:00.000Z"
  }
}
```

---

#### PUT `/update`

Update the personal profile fields. All four are written on every call: a field that is left out is cleared. The user name, class and account type cannot be changed here.

**Request:**
```json
{
  "dateOfBirth": "2012-04-18",
  "about": "I like maths",
  "contactNumber": "9876543210",
  "gender": "female"
}
```

**Response (200):** `message` "Profile updated successfully", `data` is the saved profile.

---

#### PUT `/name`

Change the display name. No verification is needed, because the name is not used to sign in. Extra spaces are collapsed.

**Request:**
```json
{
  "name": "Aarav Sharma"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Name updated",
  "data": { "name": "Aarav Sharma" }
}
```

**Errors:** 400 (name not 2–100 characters)

---

#### POST `/email/request-change`

Start changing the login email. A 6-digit code is emailed to the **new** address; nothing on the account changes until the code is confirmed. The code is valid for 10 minutes.

**Rate limit:** 10 per 15 minutes (shared with `/email/confirm-change`), and at most one code per 60 seconds.

**Request:**
```json
{
  "email": "new.address@example.com"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "We sent a 6-digit code to new.address@example.com",
  "data": {
    "newEmail": "new.address@example.com",
    "expiresInMinutes": 10
  }
}
```

**Errors:** 400 (`SAME_EMAIL`), 409 (`EMAIL_TAKEN` — another account uses it), 429 (`CODE_TOO_SOON` — within 60 s of the last code), 502 (`EMAIL_SEND_FAILED` — the code could not be sent; nothing was saved)

---

#### POST `/email/confirm-change`

Finish the change with the code sent to the new address. The login email switches and the old address gets a notice.

**Request:**
```json
{
  "code": "482915"
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Email updated",
  "data": { "email": "new.address@example.com" }
}
```

**Errors:** 400 (`WRONG_CODE` — the message says how many tries are left; `CODE_EXPIRED` — expired or no pending change), 409 (`EMAIL_TAKEN` — taken in the meantime), 429 (`TOO_MANY_ATTEMPTS` — 5 wrong codes; request a new code)

---

#### DELETE `/delete`

Soft-delete the account: it is switched off and signed out at once, can be restored on request for 30 days, then personal data is erased (payment and school records are kept). `403 ACCOUNT_PROTECTED` for demo and SuperAdmin accounts.

**Response (200):**
```json
{
  "success": true,
  "message": "User deleted successfully"
}
```

---

#### PUT `/study-class`

`{ classId }` (Class 6–12). Saves the class picked in the first-run wizard for a student without a school, only while the account has none; the first practice session replaces it. Returns `{ saved, studyClass }`. `403 NOT_ALLOWED` for school students, `400 INVALID_CLASS`.

#### PUT `/display-picture`

Change the profile picture. The handler reads an uploaded image from `displayPicture`, but the Backend mounts no upload parser for this route at present, so a multipart upload returns `404` "No image found".

**Response (200):** `message` "Profile pic changed successfully".

---

#### DELETE `/display-picture`

Remove profile avatar (reverts to default).

**Response (200):**
```json
{
  "success": true,
  "message": "Profile pic changed successfully"
}
```

---

#### GET `/public/:userId`

Get public profile for any user (no sensitive data). No auth needed: the shareable student page calls only this endpoint.

**Params:** `userId` — MongoDB ObjectId

**Response (200):**
```json
{
  "success": true,
  "data": {
    "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
    "name": "John",
    "image": "https://...",
    "accountType": "Student",
    "createdAt": "2024-01-15T10:30:00.000Z",
    "streak": { "currentStreak": 5, "longestStreak": 12 },
    "stats": { "questionsAnswered": 480, "accuracy": 79, "subjectsCount": 3 }
  }
}
```

`streak` and `stats` are sent only for Student accounts. `accuracy` is the percentage of practice answers that were correct (0 with no answers); `subjectsCount` is the number of subjects practised.

**Errors:** 404 (user not found)

---

### 3. Content

Base: `/api/v1/` (routes mounted at `/classes`, `/subjects`, `/chapters`, `/topic`, `/study` — no `/content` prefix)

---

#### GET `/classes`

List the active classes used for practice, lowest grade first. Signed in. `?schoolOnly=include` also returns the school-office-only classes.

**Response (200):**
```json
{
  "success": true,
  "data": [
    { "_id": "64f1...", "name": "6th", "grade": 6, "isActive": true },
    { "_id": "64f2...", "name": "7th", "grade": 7, "isActive": true }
  ]
}
```

---

#### GET `/subjects`

List the active subjects, by name, with `classId` populated (`name`, `grade`). Signed in.

**Response (200):**
```json
{
  "success": true,
  "message": "Subjects fetched successfully",
  "data": [ { "_id": "64f3...", "name": "Mathematics", "classId": { "_id": "64f1...", "name": "6th", "grade": 6 } } ]
}
```

---

#### GET `/subjects/class/:classId`

Get subjects for a specific class.

**Params:** `classId` — MongoDB ObjectId. Signed in.

**Response (200):**
```json
{
  "success": true,
  "message": "Subjects fetched by class successfully",
  "data": [
    { "_id": "64f3...", "name": "Mathematics" },
    { "_id": "64f4...", "name": "Science" }
  ]
}
```

---

#### GET `/study/configuration`

The full class → subject → chapter tree for the study flow. No auth.

**Query:** `?classIds=<id>,<id>` (optional)

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "_id": "64f1...",
      "name": "6th",
      "grade": 6,
      "subjects": [
        {
          "_id": "64f3...",
          "name": "Mathematics",
          "code": "...",
          "chapters": [
            { "_id": "64c1...", "name": "Number System", "description": "...", "order": 1, "isStartable": true }
          ]
        }
      ]
    }
  ]
}
```

---

#### GET `/study/filter`

Signed in. The classes that have at least one chapter with questions, each with its subjects (`_id`, `name`, `code`) but no chapters. Takes the same `classIds` query. `data` is an array.

---

#### POST `/chapters`

Create a chapter. **SuperAdmin.**

**Request:** `name` (1–200), `classId`, `subjectId` and `order` (integer, 1 or more) are required.
```json
{
  "name": "Number System",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d1",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "order": 1
}
```

**Response (201):** `message` "Chapter created successfully", `data` is the chapter.

---

#### POST `/chapters/create-with-pdf`

Upload a chapter PDF for RAG indexing (multipart/form-data). **SuperAdmin.**

**Request:** `multipart/form-data`
| Field | Type | Required |
|-------|------|----------|
| `pdf` | PDF file (up to 50 MB; the AI Service accepts up to 10 MB) | Yes |
| `chapter_id` | String (ObjectId) of an existing chapter | Either this or the three below |
| `chapter_name`, `class_id`, `subject_id` | String | To create the chapter (or reuse one with the same name) |

**Response (201):** `data` is the chapter. `message` reads "Chapter processed …" and says whether the AI Service accepted the file (or that this is a re-upload).

**Errors:** 400 (`MISSING_FIELDS`, `MISSING_FILE`, `SCHOOL_ONLY_CLASS`), 404 (`CLASS_NOT_FOUND`, `SUBJECT_NOT_FOUND`)

---

#### POST `/chapters/check-rag-status`

Check which chapters' PDFs are indexed in the vector database. Signed in.

**Request:** all three are required.
```json
{
  "classId": "64f1a2b3c4d5e6f7a8b9c0d1",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d1"]
}
```

**Response (200):** `message` "RAG status checked successfully", `data` is an array of `{ chapterId, found, status }` (`status` is `success` or `error`, with `details` on error).

---

#### GET `/chapters/class/:classId/subject/:subjectId`

The active chapters of a class and subject, in book order. No auth.

**Params:** `classId`, `subjectId` — MongoDB ObjectIds

**Response (200):**
```json
{
  "success": true,
  "data": [
    { "_id": "64c1...", "name": "Number System", "order": 1, "isStartable": true, "...": "..." },
    { "_id": "64c2...", "name": "Algebra", "order": 2, "isStartable": false, "...": "..." }
  ]
}
```

---

#### DELETE `/chapters`

Delete chapters and their topic links, and remove their documents from the vector database. **SuperAdmin.**

**Request:**
```json
{
  "classId": "64f1a2b3c4d5e6f7a8b9c0d1",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d1"]
}
```

**Response (200):** `data` is `{ total, deleted, failed, errors[] }`.

---

#### POST `/topic`

Create a topic. Teacher (or SuperAdmin). A topic is attached to a chapter with `/topic/create-topic-mapping`.

**Request:** `title` and `slug` (1–300) are required; `description`, `keywords[]` and `status` (`active` | `inactive`) are optional.
```json
{ "title": "Natural Numbers", "slug": "natural-numbers" }
```

**Response (201):** `message` "Topic created successfully", `data` is the topic.

---

#### POST `/topic/create-topic-mapping`

Attach a topic to a chapter. Teacher (or SuperAdmin). Body: `chapterId`, `topicId`, `classId`, `subjectId`, `order` (integer, 1 or more), all required. **Response (201):** `data` is the mapping.

---

#### GET `/topic/get-topics-by-chapter/:chapterId`

Get all topics for a chapter. Signed in.

**Params:** `chapterId` — MongoDB ObjectId

**Response (200):**
```json
{
  "success": true,
  "data": [
    { "_id": "64m1...", "chapterId": "64c1...", "order": 1, "topicId": { "_id": "64t1...", "title": "Natural Numbers", "slug": "natural-numbers" } }
  ]
}
```

---

### 4. Questions

Base: `/api/v1/questions/`

---

#### POST `/`

Create a single question. Teacher (or SuperAdmin).

**Request:** `chapterId`, `questionText` (5 characters or more), `correctAnswer`, `explanation`, `questionType` (`mcq` | `fillblanks`) and `difficulty` (`Easy` | `Medium` | `Hard`) are required; `options[]` and `topicIds[]` are optional.
```json
{
  "chapterId": "64c1a2b3c4d5e6f7a8b9c0d1",
  "questionText": "What is the HCF of 12 and 18?",
  "options": ["2", "3", "4", "6"],
  "correctAnswer": "6",
  "explanation": "6 is the largest number that divides both.",
  "questionType": "mcq",
  "difficulty": "Medium"
}
```

**Response (201):** `message` "Question created successfully", `data` is the question.

---

#### GET `/questions/chapter/:chapterId`

All questions of a chapter, newest first. Signed in. Two narrower forms filter the list:

- `GET /questions/chapter/:chapterId/type/:questionType`
- `GET /questions/chapter/:chapterId/type/:questionType/difficulty/:difficulty`

`questionType` is `mcq` or `fillblanks`; `difficulty` is `Easy`, `Medium` or `Hard`.

**Response (200):**
```json
{
  "success": true,
  "message": "Questions fetched successfully",
  "data": [
    {
      "_id": "64q1...",
      "questionText": "What is the HCF of 12 and 18?",
      "options": ["2", "3", "4", "6"],
      "correctAnswer": "6",
      "questionType": "mcq",
      "difficulty": "Medium"
    }
  ]
}
```

---

#### GET `/questions/batch/chapter/:chapterId/type/:questionType/difficulty/:difficulty/session/:sessionId`

Smart batch fetch — returns questions **not yet answered** in the given session.

**Params:** `chapterId`, `questionType` (`mcq` | `fillblanks`), `difficulty` (`Easy` | `Medium` | `Hard`), `sessionId`. Signed in.

**Query:** `?limit=10` (default 10); `retry=true` after a failed generation

**Response (200):** the batch sits in `data.data`; options are shuffled.
```json
{
  "success": true,
  "message": "Questions batch fetched successfully",
  "data": {
    "success": true,
    "data": [
      {
        "_id": "64q1...",
        "questionText": "What is the HCF of 12 and 18?",
        "options": ["2", "3", "4", "6"],
        "correctAnswer": "6",
        "questionType": "mcq",
        "difficulty": "Medium"
      }
    ]
  }
}
```

When no unanswered question is left and new ones are being written, the inner object is `data: []`, `status: "generating"`, with a `message` and, while a job reports it, a `stage` (`starting`, `writing` or `saving`); poll again. `status: "failed"` means there is nothing to generate from (no chapter content) or nothing left in the demo school. A generation job that stops reporting progress for about 90 seconds is treated as dead and restarted.

---

#### GET `/questions/public-batch/chapter/:chapterId`

**No auth.** Up to 3 random multiple-choice questions of a chapter, with answers, for trying practice before signing up. `data` is the array.

---

#### GET `/questions/public-preview/class/:classSlug/subject/:subjectSlug/chapter/:chapterSlug`

**No auth.** Powers the prerendered public chapter pages (SEO). Resolves the class/subject/chapter slugs to a chapter and returns a deterministic, limited preview of questions **including explanations**. Always returns `200` — chapters with no question bank yet return an empty `questions` array.

**Params:** `classSlug` (e.g. `10th`), `subjectSlug` (e.g. `mathematics`), `chapterSlug` (e.g. `real-numbers`)

**Query:** `?limit=12` (default 12, min 1, max 20)

**Response (200):**
```json
{
  "success": true,
  "message": "Public chapter preview fetched successfully",
  "data": {
    "chapterId": "64c1...",
    "chapterName": "Real Numbers",
    "totalAvailable": 42,
    "questions": [
      {
        "questionText": "What is the HCF of 12 and 18?",
        "options": ["2", "3", "4", "6"],
        "correctAnswer": "6",
        "explanation": "...",
        "questionType": "MCQ",
        "difficulty": "medium"
      }
    ]
  }
}
```

---

#### POST `/questions/generate/chapter/:chapterId`

**Auth: Teacher or SuperAdmin.** Fire-and-forget trigger that generates questions for a chapter (MCQ × Easy/Medium/Hard) in the background. Requires the chapter to already have topics.

**Params:** `chapterId` — MongoDB ObjectId

**Response (200):** `data` is `{ chapterId, chapterName, started[], skipped[], existingCount, message }`; `skipped` lists combinations already running.

**Errors:** 404 (`NOT_FOUND`), 409 (`NO_TOPICS`)

---

#### POST `/questions/counts`

**Auth: Teacher/Admin.** Returns a map of `chapterId → question count` for a set of chapters — used by the admin chapter list.

**Request:**
```json
{ "chapterIds": ["64c1...", "64c2..."] }
```

**Response (200):**
```json
{
  "success": true,
  "message": "Question counts fetched successfully",
  "data": { "64c1...": 42, "64c2...": 0 }
}
```

---

#### GET `/questions/coverage` — Question Bank Coverage

**Auth:** Teacher or SuperAdmin (`isTeacher`). Counts chapters (not hidden) by state. Optional `classId` limits the count to one class.

**Response (200):**
```json
{ "success": true, "message": "Coverage fetched successfully", "data": { "total": 120, "covered": 84, "ready": 20, "needPdf": 16 } }
```

`covered` = chapters with at least one question; `ready` = chapters with topics but no questions yet; `needPdf` = chapters with no topics (no PDF processed).

**Errors:** 400 (`INVALID_CLASS_ID`)

---

#### POST `/questions/generate/missing` — Fill Gaps (SuperAdmin)

**Auth:** SuperAdmin only.

Starts background generation for up to `limit` chapters that have topics but no questions. Generation is fire-and-forget per chapter; new questions appear in about 1–2 minutes. Chapters without topics are reported and do not use up the budget.

**Query:** `?classId=` (optional, one class), `&limit=` (1–10, default 3)

**Response (200):**
```json
{
  "success": true,
  "message": "Generation started for 2 chapters. New questions appear in ~1–2 minutes — Refresh counts to watch them land.",
  "data": {
    "startedChapters": 2,
    "processed": [
      { "chapterId": "64ch1...", "chapterName": "Light", "started": [ { "...": "..." } ], "skipped": [] },
      { "chapterId": "64ch2...", "chapterName": "Motion", "started": [], "skipped": "no-topics" }
    ],
    "message": "Generation started for 2 chapters. New questions appear in ~1–2 minutes — Refresh counts to watch them land."
  }
}
```

If nothing is started, `message` reads "Nothing to start: every chapter with topics already has questions or generation running."

**Errors:** 400 (`INVALID_CLASS_ID`)

---

### 5. Sessions

Base: `/api/v1/sessions/`

Signed in. Sessions are private to their owner. `GET /sessions/user/:userId` and `GET /sessions/last-incomplete/:userId` need `:userId` to be the signed-in user; reading, ending or sharing a session needs it to be theirs. A SuperAdmin may access any. Other callers get `403`.

---

#### POST `/sessions`

Start a practice session for the signed-in user (the user id comes from the token).

**Request:** all fields except `chapterId` are required.
```json
{
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subject": "Mathematics",
  "chapter": "Number System",
  "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
  "questionType": "mcq",
  "difficulty": "Medium"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "Session created successfully",
  "data": {
    "_id": "64s1a2b3c4d5e6f7a8b9c0d1",
    "userId": "64f1...",
    "classId": "64f1...",
    "subject": "Mathematics",
    "chapter": "Number System",
    "questionType": "mcq",
    "difficulty": "Medium",
    "score": 0,
    "totalcorrectquestions": 0,
    "totalquestions": 0,
    "createdAt": "2026-10-10T09:00:00.000Z"
  }
}
```

A session has no `status` field: it is finished once `endedAt` is set.

**Errors:** 400 (`MISSING_FIELDS`, `CHAPTER_NOT_STARTABLE`), 403 (`UNAUTHORIZED`: a school student practising another class)

---

#### DELETE `/sessions`

**SuperAdmin only.** Deletes **every** session. No body.

**Response (200):** `message` "All sessions deleted", `data` is `{ deletedCount }`.

---

#### GET `/sessions/user/:userId`

A user's sessions, newest first, paginated (`pagination` sits next to `data`).

**Query:** `?page=1&limit=20&period=week&answered=1`

| Param | Notes |
|-------|-------|
| `page`, `limit` | Defaults 1 and 20 |
| `period` | Optional: `today`, `week` (the last 7 days including today) or `month` (the last 30). Days are IST calendar days |
| `answered` | `1` drops sessions with no answered questions |

**Response (200):** `message` "User sessions fetched successfully", `data` is an array of sessions and `pagination` is `{ currentPage, totalPages, totalItems, itemsPerPage }`. `totalItems` counts the same filtered rows.

---

#### PATCH `/sessions/:id/end`

End a session. The score and question count are computed from the saved answers; the body values are used only when the session has none.

**Request:**
```json
{ "score": 8, "totalquestions": 10 }
```

**Response (200):** `message` "Session ended successfully", `data` is the session with `endedAt`, `score`, `totalcorrectquestions` and `totalquestions`.

**Errors:** 403 (`UNAUTHORIZED`), 404 (`SESSION_NOT_FOUND`)

---

#### GET `/sessions/:id`

**Response (200):** `message` "Session fetched successfully", `data` is the session.

**Errors:** 403, 404 (`SESSION_NOT_FOUND`)

---

#### GET `/sessions/last-incomplete/:userId`

The most recent session without `endedAt`, for resuming.

**Response (200):** `data` is `{ _id, sessionId, userId, subjectId, chapterId, classId, subject, chapter, difficulty, questionType, startedAt, answeredCount }` (fields a session does not store are absent), or `null` with `message` "No incomplete sessions".

---

#### GET `/sessions/:id/share`

Share card data for a finished session.

**Response (200):**
```json
{
  "success": true,
  "message": "Share card data fetched successfully",
  "data": {
    "sessionId": "64s1...",
    "user": { "name": "John Doe", "userName": "john", "image": "https://..." },
    "session": {
      "subject": "Mathematics",
      "chapter": "Number System",
      "difficulty": "Medium",
      "questionType": "mcq",
      "score": 8,
      "totalQuestions": 10,
      "percentage": 80,
      "completedAt": "2026-10-10T09:15:00.000Z"
    },
    "performance": { "...": "..." },
    "shareText": "I scored 8/10 (80%) in Mathematics - Number System on AskAide AI!"
  }
}
```

**Errors:** 400 (`SESSION_NOT_COMPLETED`), 403, 404

---

#### GET `/sessions/:id/share-image`

The same card as a PNG download.

**Errors:** 400, 403, 404, 500 (`IMAGE_GENERATION_FAILED`)

---

### 6. User Answers

Base: `/api/v1/user-answers/` — signed in.

---

#### POST `/user-answers/batch`

Save 1 to 10 answers. An answer already saved for the same session and question is ignored.

**Request:** every field shown is required in each answer.
```json
{
  "answers": [
    {
      "userId": "64f1a2b3c4d5e6f7a8b9c0d1",
      "sessionId": "64s1a2b3c4d5e6f7a8b9c0d1",
      "questionId": "64q1a2b3c4d5e6f7a8b9c0d1",
      "selectedOption": "D",
      "selectedAnswer": "6",
      "isCorrect": true,
      "timeSpent": 15,
      "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
      "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
      "difficulty": "medium",
      "batchNumber": 1,
      "sessionSequence": 1
    }
  ]
}
```

`difficulty` is `easy`, `medium` or `hard`.

**Response (201):** `message` "Answers batch submitted successfully", `data` is the array of newly saved answers.

**Errors:** 400 (`INVALID_BATCH_SIZE`, `MISSING_FIELDS`)

---

#### GET `/user-answers/session/:sessionId`

All answers of one of your sessions, oldest first, with `questionId` and `sessionId` populated. A SuperAdmin may read any.

**Errors:** 403 (`UNAUTHORIZED`), 404 (`SESSION_NOT_FOUND`)

---

#### GET `/user-answers/user/:userId`

A user's answers across sessions, newest first. Only the user themself or a SuperAdmin (`403 NOT_YOUR_DATA` otherwise).

**Query:** `?subjectId=&chapterId=&startDate=&endDate=&page=1&limit=50` (all optional)

**Response (200):** `data` is `{ answers: [...], pagination: { currentPage, totalPages, totalItems, itemsPerPage } }`.

---

### 7. Progress

Base: `/api/v1/` (routes mounted at `/topic-progress`, `/sessions`, `/user-answers`, `/progress`, `/streaks`, `/daily-challenge`, `/session-feedback`, `/badges` — no single `/progress` prefix)

The `/topic-progress` endpoints always report on the **signed-in user** (taken from the token), so they have no `userId` in the path. Mastery scores are between 0 and 1. Routes with `:userId` in the path serve only that user or a SuperAdmin (`403 NOT_YOUR_DATA` otherwise).

---

#### GET `/topic-progress/progress/chapter/:chapterId`

Topic-level progress in one chapter.

**Params:** `chapterId`

**Response (200):**
```json
{
  "success": true,
  "message": null,
  "data": {
    "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
    "totalTopics": 6,
    "coverage": { "attempted": 4, "unattempted": 2, "percentage": 67 },
    "mastery": { "averageScore": 0.62, "status": "GOOD" },
    "topicBreakdown": { "unattempted": 2, "weak": 1, "learning": 1, "practicing": 1, "mastered": 1 },
    "topics": [
      {
        "topicId": "64t1a2b3c4d5e6f7a8b9c0d1",
        "topicName": "Natural Numbers",
        "state": "MASTERED",
        "masteryScore": 0.86,
        "hardAttempted": true,
        "lastPracticedAt": "2026-10-08T09:12:00.000Z"
      },
      { "topicId": "64t2a2b3c4d5e6f7a8b9c0d2", "topicName": "Integers", "state": "UNATTEMPTED" }
    ],
    "isStartable": true
  }
}
```

- `mastery.status`: `WEAK` (below 0.4), `NEEDS_REVISION` (below 0.6), `GOOD` (below 0.8) or `STRONG`
- Topic `state`: `WEAK`, `LEARNING`, `PRACTICING`, `MASTERED`, or `UNATTEMPTED` (then only `topicId` and `topicName` are sent). `hardAttempted` is `true` once the student has tried a Hard question on that topic
- `isStartable` is `true` once the chapter has topics and its PDF has finished indexing

---

#### GET `/topic-progress/progress/subject/:subjectId`

Progress across every active chapter of a subject.

**Params:** `subjectId`

**Response (200):**
```json
{
  "success": true,
  "message": null,
  "data": {
    "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
    "subjectCoverage": 35,
    "subjectMastery": 0.41,
    "chapterBreakdown": { "not_started": 8, "weak": 1, "needs_revision": 2, "good": 1, "strong": 0 },
    "chaptersStarted": 4,
    "chaptersWithContent": 10,
    "totalChapters": 12,
    "chapters": [
      {
        "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
        "name": "Number Systems",
        "order": 1,
        "status": "GOOD",
        "totalTopics": 6,
        "attemptedTopics": 4,
        "masteryScore": 0.62,
        "coveragePercentage": 67,
        "topics": [ "...same items as the chapter endpoint, without hardAttempted..." ],
        "isStartable": true
      }
    ]
  }
}
```

A chapter's `status` is `NOT_STARTED` until a topic is attempted, then one of the chapter statuses above.

---

#### GET `/topic-progress/ai-insights/chapter/:chapterId`

AI-generated insights on one chapter. The Backend calls the AI Service `GET /v1/ai-insights/chapter` with the signed-in user's id and returns its response unchanged in `data` (see [AI Insights](#3-ai-insights)). `message` is `null`.

**Params:** `chapterId`

**Caching and limits:** the insight is cached until the student's progress in that chapter changes (at most one day); the `X-Insight-Cache` response header is `hit`, `miss` or `stale`. Each user has a daily limit of fresh insights (shared between chapter and subject insights). Past it, the last insight is returned again (`stale`), or `429` with `code: "AI_DAILY_LIMIT"` when there is none. Limits reset at midnight IST.

---

#### GET `/topic-progress/ai-insights/subject/:subjectId`

AI-generated insights on a whole subject, through the AI Service `GET /v1/ai-insights/subject`. Same envelope as the chapter insights; cached and limited the same way.

**Params:** `subjectId`

---

#### GET `/topic-progress/mastery-summary`

Mastery counts and highlights across all of the signed-in user's topics. `topicName` is the topic's title (`"Unknown"` only if the topic no longer exists).

**Response (200):**
```json
{
  "success": true,
  "message": "Mastery summary fetched",
  "data": {
    "total": 42,
    "counts": { "WEAK": 6, "LEARNING": 12, "PRACTICING": 14, "MASTERED": 10 },
    "weakestTopics": [
      {
        "topicId": "...",
        "topicName": "Integers",
        "chapterId": "...",
        "chapterName": "Number Systems",
        "subjectId": "...",
        "subjectName": "Mathematics",
        "classId": "...",
        "masteryState": "WEAK",
        "masteryScore": 0.22,
        "totalAttempts": 9
      }
    ],
    "strongestTopics": [ "...same item shape, without the ids..." ],
    "recentlyImproved": [ "...same item shape, without the ids and totalAttempts..." ]
  }
}
```

Each list holds up to 5 topics. `weakestTopics` lists only topics with at least 5 answers and mastery below 0.6, in an open chapter of the student's current class. `recentlyImproved` lists topics updated in the last 7 days with mastery above 0.3.

---

#### GET `/topic-progress/teacher/class-insights`

AI insights on a teacher's class for one subject. The Backend calls the AI Service `GET /v1/ai-insights/teacher/class` with the signed-in teacher's id and returns its response unchanged in `data`.

**Auth:** Teacher role required.

**Query:** `?subjectId=64f3...` (required)

The insight is cached for 3 hours per teacher and subject, and each teacher has a daily limit of fresh insights (`429` with `code: "AI_DAILY_LIMIT"` past it).

**Errors:** 400 (missing `subjectId`), 429 (`AI_DAILY_LIMIT`)

---

#### GET `/progress/user/:userId`

Everything the student dashboard shows, in one call. The shape is large; the main fields are below. Only the student themself or a SuperAdmin (`403 NOT_YOUR_DATA` otherwise).

**Params:** `userId`

**Response (200):**
```json
{
  "success": true,
  "message": "Progress fetched successfully",
  "data": {
    "currentStreak": 5,
    "longestStreak": 12,
    "streakData": { "...": "same shape as GET /streaks/:userId" },
    "todayStats": { "questionsAnswered": 12, "correctAnswers": 9, "timeSpent": 540, "accuracy": 75 },
    "lastStudiedChapter": {
      "subject": "Mathematics",
      "chapter": "Number Systems",
      "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
      "studiedAt": "2026-10-09T16:40:00.000Z"
    },
    "subjects": [ "...per-subject question counts and accuracy by difficulty..." ],
    "overallAccuracy": { "correctCount": 380, "totalCount": 480, "accuracyPercent": 79 },
    "avgTime": { "averageTimeSpent": 42 },
    "weeklyProgress": [ "..." ],
    "chapterWiseProgress": [ "..." ],
    "subjectWiseBestWorstChapter": [ "..." ]
  }
}
```

`lastStudiedChapter` is `null` before the first session.

---

### 8. Gamification

Base: `/api/v1/` — there is no single gamification prefix; each path below is the full path under `/api/v1` (`/streaks`, `/daily-challenge`, `/badges`, `/leaderboard`, `/goals`, `/referral`). All require auth. Routes with `:userId` in the path serve only that user or a SuperAdmin; anyone else gets `403` with `code: "NOT_YOUR_DATA"`.

---

#### GET `/streaks/:userId`

Get current streak info.

**Params:** `userId`

**Response (200):**
```json
{
  "success": true,
  "message": "Streak data fetched successfully",
  "data": {
    "currentStreak": 5,
    "longestStreak": 12,
    "lastPracticeDate": "2026-10-09",
    "totalPracticeDays": 23,
    "streakFreezes": {
      "available": 2,
      "total": 1,
      "bonus": 1,
      "resetsOn": "2026-10-12T18:30:00.000Z"
    },
    "practiceDates": ["2026-10-05", "2026-10-06", "2026-10-09"],
    "practicedToday": false
  }
}
```

`streakFreezes.total` is the free weekly freeze allowance (reset every Monday); `bonus` counts earned freezes ("streak shields" from referral gifts), which never reset and are spent only after the weekly one. `available` = unused weekly freezes + `bonus`.

---

#### POST `/streaks/:userId/use-freeze`

Use a streak freeze to maintain streak for a missed day.

**Params:** `userId`

**Response (200):**
```json
{
  "success": true,
  "message": "Streak freeze activated! Your streak is protected for 1 missed day.",
  "data": {
    "currentStreak": 5,
    "longestStreak": 12,
    "lastPracticeDate": "2026-10-09",
    "totalPracticeDays": 23,
    "streakFreezes": { "available": 1, "total": 1, "bonus": 1, "resetsOn": "2026-10-12T18:30:00.000Z" },
    "practiceDates": ["2026-10-05", "2026-10-06", "2026-10-09"],
    "practicedToday": false
  }
}
```

`data` has the same shape as `GET /streaks/:userId`.

**Errors:** 400 when no freeze is left ("No streak freezes available. Freezes reset every Monday.") or there is no streak to protect ("No active streak to protect."). The body is `{ "success": false, "message": "<reason>", "data": <unchanged streak> }`. 403 (`NOT_YOUR_DATA`).

---

#### GET `/daily-challenge/:userId`

Get today's daily challenge, creating it on the first call of the day (IST). It holds 5 questions from one of the user's weakest topics (`WEAK` or `LEARNING`), topped up with random questions when that topic has fewer than 5. `topicName` is that topic's title; with no weak topic, the names are `"Mixed"` / `"Mixed Topics"`. `difficulty` is `Easy`, `Medium` or `Hard`, from the topic's mastery.

**Params:** `userId`

**Response (200):**
```json
{
  "success": true,
  "message": "Daily challenge fetched successfully",
  "data": {
    "id": "64dc1a2b3c4d5e6f7a8b9c0d1",
    "date": "2026-10-10",
    "subjectName": "Mathematics",
    "chapterName": "Number Systems",
    "topicName": "Integers",
    "difficulty": "Easy",
    "totalQuestions": 5,
    "completed": false,
    "score": 0,
    "questions": [
      {
        "_id": "64q1a2b3c4d5e6f7a8b9c0d1",
        "questionText": "Which of these is a negative integer?",
        "options": ["-3", "0", "3", "1/2"],
        "difficulty": "Easy"
      }
    ]
  }
}
```

Before completion the questions carry no answers. Once completed, `questions` also include `correctAnswer` and `explanation`, and `answers` and `completedAt` are added.

---

#### POST `/daily-challenge/:userId/complete`

Mark today's challenge as completed. The server scores the answers against the challenge's own questions: an `isCorrect` sent by the client is ignored, and only one answer per question counts. `score` is the number of correct answers. Completing an already completed challenge returns the saved result unchanged.

**Params:** `userId`

**Request:**
```json
{
  "answers": [
    {
      "questionId": "64q1a2b3c4d5e6f7a8b9c0d1",
      "selectedOption": "A",
      "selectedAnswer": "-3",
      "isCorrect": true,
      "timeSpent": 12
    }
  ]
}
```

**Response (200):** `message` is "Daily challenge completed!" and `data` has the same shape as `GET /daily-challenge/:userId`, with `completed: true`, `score`, `completedAt`, `answers` and the full questions.

**Errors:** 400 (`success: false`, "Answers array is required") when `answers` is not an array, or `NO_VALID_ANSWERS`; 403 (`NOT_YOUR_DATA`); 404 (`NO_DAILY_CHALLENGE`) if today's challenge was never fetched.

---

#### GET `/daily-challenge/:userId/history`

Get recent daily challenges, newest first.

**Params:** `userId`

**Query:** `?limit=7` (default 7)

**Response (200):**
```json
{
  "success": true,
  "message": "Challenge history fetched",
  "data": [
    {
      "date": "2026-10-10",
      "completed": true,
      "score": 4,
      "totalQuestions": 5,
      "subjectName": "Mathematics",
      "chapterName": "Number Systems",
      "topicName": "Integers"
    }
  ]
}
```

---

#### GET `/badges/:userId`

Get every badge, earned and locked.

**Params:** `userId`

**Response (200):**
```json
{
  "success": true,
  "message": "Badges fetched successfully",
  "data": [
    {
      "badgeId": "first_session",
      "title": "First Steps",
      "description": "Complete your first practice session",
      "icon": "🎯",
      "earned": true,
      "earnedAt": "2026-09-20T10:00:00.000Z"
    },
    {
      "badgeId": "streak_keeper",
      "title": "Streak Starter",
      "description": "Achieve a 7-day practice streak",
      "icon": "🔥",
      "earned": false,
      "earnedAt": null
    }
  ]
}
```

There are 21 badges (practice, study time, streaks, time of day, subjects, challenges and invited friends). The list always contains all of them in the same order.

---

#### POST `/badges/check`

Check and award any newly earned badges for the signed-in user. The session and quiz result screens call it, then show the new badges; the badges also go into the notification bell, already marked read.

**Request** (all optional):
```json
{
  "sessionId": "64s1a2b3c4d5e6f7a8b9c0d1",
  "score": 8,
  "totalQuestions": 10
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Badge check completed",
  "data": [ { "badgeId": "perfect_score", "title": "Perfect Score" } ]
}
```

`data` lists only the badges awarded by this call (empty when none).

---

#### GET `/leaderboard`

Top 10 learners of **this week**, counted from Monday 00:00 IST, so a student who joined today can still catch up. Ranked by correct answers (each question counted once per student). Names are first names only. No query parameters.

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "userId": "64f1a2b3c4d5e6f7a8b9c0d1",
      "name": "Aarav",
      "totalScore": 42,
      "totalQuestions": 50,
      "accuracy": 84
    }
  ]
}
```

The array is already sorted (rank = position). `totalScore` is correct answers this week, `totalQuestions` distinct questions answered this week, `accuracy` a percentage.

---

#### GET `/leaderboard/subject/:subjectId`

Top 10 for one subject, **all-time**.

**Params:** `subjectId`

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "_id": "64f1a2b3c4d5e6f7a8b9c0d1",
      "userId": "64f1a2b3c4d5e6f7a8b9c0d1",
      "totalScore": 120,
      "totalQuestions": 150,
      "accuracy": 80
    }
  ]
}
```

**Errors:** 400 (missing subject ID)

---

#### GET `/goals`

The signed-in user's daily question goal. The count resets each day (IST).

**Response (200):**
```json
{
  "success": true,
  "message": "Goal fetched",
  "data": { "dailyGoal": 20, "currentProgress": 12, "remaining": 8, "completed": false, "percentComplete": 60 }
}
```

---

#### PUT `/goals`

Change the daily goal (5–200 questions).

**Request:**
```json
{ "dailyGoal": 30 }
```

**Response (200):** `message` "Goal updated", `data` has the same shape as `GET /goals`.

**Errors:** 400 (missing or out of range)

---

#### Referral rewards — how they work

- Every user has a 6-character invite code (`A–Z` and `2–9`, without look-alike characters). The invite link is `{FRONTEND_URL}/signup?ref=CODE`.
- A new account is credited to the inviter when it signs up with `referralCode` (`POST /authenticate/signup` or `/google`), redeems a code with `POST /referral/redeem/:code` shortly after signing up, or claims a challenge play (`POST /challenges/attempts/:attemptId/claim`, see [§21](#21-challenges)). Only brand-new accounts can be credited.
- **Nothing is rewarded at signup.** When the referred friend has answered **3 questions** (practice answers plus answers in challenges they played), the friend is marked active and **both** people get +1 practice-paper credit (`paperCredits`) and +1 bonus streak freeze (`streakFreezes.bonus`). Each person who gets the gift also gets a `gift_unlocked` notification ([§23](#23-notifications)).
- Referrer rewards are capped per calendar month; a friend activated past the cap still gets their own gift, and the referral entry shows `rewardClaimed: false`.

---

#### GET `/referral/my-code`

The signed-in user's invite code, link, rewards and friends. Opening it also settles any gift that is due but was not recorded yet (for the user and for recently joined friends), so the credits shown are current.

**Response (200):**
```json
{
  "success": true,
  "message": "Referral data fetched",
  "data": {
    "referralCode": "K7QM2P",
    "referralLink": "https://askaide.in/signup?ref=K7QM2P",
    "shareText": "AskAide try karo 📚 ... https://askaide.in/signup?ref=K7QM2P",
    "activationAnswers": 3,
    "totalReferrals": 3,
    "activeReferrals": 1,
    "totalRewards": 1,
    "rewards": { "paperCredits": 1, "papersUsed": 0, "papersAvailable": 1 },
    "milestones": [
      { "count": 1, "badgeId": "squad_starter", "title": "Squad Starter", "reached": true },
      { "count": 3, "badgeId": "squad_leader", "title": "Squad Leader", "reached": false },
      { "count": 5, "badgeId": "class_captain", "title": "Class Captain", "reached": false }
    ],
    "referredBy": { "name": "Riya", "activated": false, "answered": 2 },
    "referrals": [
      { "name": "Kabir", "joinedAt": "2026-10-09T08:00:00.000Z", "source": "challenge", "status": "active", "rewardClaimed": true },
      { "name": "Meera", "joinedAt": "2026-10-08T12:30:00.000Z", "source": "link", "status": "joined", "rewardClaimed": false }
    ]
  }
}
```

`referredBy` is `null` unless someone invited this user; `answered` is capped at `activationAnswers`. Each `referrals[].source` is `link` (invite link/code) or `challenge` (joined by playing a challenge); `status` is `joined` until that friend answers 3 questions, then `active`. Names are first names only. Shape: `ReferralSummary` in shared contracts.

---

#### POST `/referral/redeem/:code`

Apply a friend's invite code to the signed-in account after signup. Same rules as `referralCode` at signup: only for new accounts.

**Params:** `code` — invite code

**Response (200):**
```json
{
  "success": true,
  "message": "You joined with Riya's invite! Answer 3 questions and you both get a gift.",
  "data": {
    "success": true,
    "message": "You joined with Riya's invite! Answer 3 questions and you both get a gift."
  }
}
```

**Errors:** 400 (`SELF` — your own code, `NOT_NEW` — account too old, `ALREADY_REFERRED`), 404 (`INVALID_CODE`)

---

#### POST `/referral/rewards/practice-paper`

Spend one practice-paper credit on a 20-question practice paper (with answer key) for a chapter. If the paper can't be made (for example the chapter has no questions yet), the credit is given back.

**Request:**
```json
{
  "chapterId": "64f1a2b3c4d5e6f7a8b9c0d5"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "Practice paper ready",
  "data": {
    "paperId": "6704c1a2b3c4d5e6f7a8b9c0",
    "title": "Chemical Reactions and Equations — Practice Paper",
    "questionsSelected": 20,
    "papersAvailable": 0
  }
}
```

Download the paper with `GET /question-paper/:paperId/pdf`.

**Errors:** 400 (`INVALID_CHAPTER`, `NO_CREDITS` — no practice papers left), 404 (`CHAPTER_NOT_FOUND`)

---

### 9. Quiz

Base: `/api/v1/quiz/`

Full lifecycle: create (draft) → add questions → publish → start → answer → submit → result

**Auth:** every route needs a signed-in user; there is no role guard on the routes. Teacher operations only work on quizzes the signed-in user created (a SuperAdmin may read any quiz and any teacher's list), and creating a quiz (or searching the bank for one) needs a teacher–student link for that class and subject. Students only see, and can only start, published quizzes from the teachers they are assigned to for that class and subject.

Quiz `status`: `draft`, `published` or `closed`. Attempt `status`: `in_progress`, `completed` or `abandoned`.

These responses are not built with `sendSuccess`: some have no `message`. Errors are `{ "success": false, "message": "...", "code": "..." }` (for example `NOT_FOUND`, `ACCESS_DENIED`, `QUIZ_PUBLISHED`).

---

#### GET `/questions/search` — Search Question Bank (Teacher)

Find bank questions to add to a quiz.

**Query:**

| Param | Required | Notes |
|-------|----------|-------|
| `classId`, `subjectId` | Yes | The teacher must be linked to this class and subject |
| `chapterIds` | No | Comma-separated chapter IDs. Leave it out to search every chapter of the subject |
| `questionType` | No | `mcq` or `fillblanks` |
| `difficulty` | No | `Easy`, `Medium` or `Hard` |
| `search` | No | Text to find in the question |
| `excludeQuizId` | No | Leave out questions already in this quiz |
| `page`, `limit` | No | Defaults 1 and 20; `limit` max 50 |

**Response (200):**
```json
{
  "success": true,
  "data": {
    "questions": [
      {
        "_id": "64q1a2b3c4d5e6f7a8b9c0d1",
        "questionText": "What is 2 + 2?",
        "options": ["3", "4", "5", "6"],
        "correctAnswer": "4",
        "explanation": "...",
        "questionType": "mcq",
        "difficulty": "Easy",
        "chapterId": { "_id": "64c1a2b3c4d5e6f7a8b9c0d4", "name": "Number Systems" },
        "createdAt": "2026-09-01T10:00:00.000Z"
      }
    ],
    "pagination": { "page": 1, "limit": 20, "total": 57, "pages": 3 }
  }
}
```

**Errors:** 400 (`MISSING_FIELDS`, `INVALID_CHAPTERS`), 403 (`ACCESS_DENIED`)

---

#### POST `/` — Create Quiz

Creates a draft quiz with no questions.

**Request:**
```json
{
  "title": "Midterm Practice",
  "description": "Covers chapters 1-5",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d4"],
  "sectionIds": [],
  "settings": {
    "timeLimit": 30,
    "shuffleQuestions": false,
    "shuffleOptions": false,
    "showAnswersAfter": "submission",
    "allowedAttempts": 1,
    "passingPercentage": 50,
    "deadline": "2026-10-20T18:29:59.000Z"
  }
}
```

`title`, `classId` and `subjectId` are required. `settings` is optional: `timeLimit` is in minutes (`null` = no limit), `showAnswersAfter` is `immediately`, `submission`, `deadline` or `never` (default `immediately`), `allowedAttempts` defaults to 1, `passingPercentage` to 50, `deadline` to none.

**Response (201):**
```json
{
  "success": true,
  "message": "Quiz created successfully",
  "data": {
    "quiz": {
      "_id": "64qz1a2b3c4d5e6f7a8b9c0d1",
      "title": "Midterm Practice",
      "status": "draft",
      "totalQuestions": 0,
      "totalMarks": 0,
      "settings": { "...": "as sent, with defaults filled in" },
      "...": "..."
    }
  }
}
```

**Errors:** 400 (`MISSING_FIELDS`), 403 (`ACCESS_DENIED`: not linked to this class/subject)

---

#### GET `/teacher/:teacherId` — List My Quizzes (Teacher)

`:teacherId` must be the signed-in user, unless the caller is a SuperAdmin (otherwise 403). Deleted quizzes are left out.

**Query:** `?status=published&subjectId=...&classId=...&page=1&limit=10`

Each quiz row carries `effectiveStatus`: the stored `status`, except that a published quiz whose deadline has passed reads `closed` (nothing is stored). The `status` filter works on the effective status, and `counts` covers the whole list (it ignores the status filter and the page).

**Response (200):**
```json
{
  "success": true,
  "data": {
    "quizzes": [ "...quiz documents, newest first, each with effectiveStatus, and classId, subjectId and chapterIds populated ({ _id, name })..." ],
    "counts": { "total": 4, "draft": 1, "published": 2, "closed": 1 },
    "pagination": { "page": 1, "limit": 10, "total": 4, "pages": 1 }
  }
}
```

---

#### GET `/:quizId` — Get Quiz

Returns the quiz and its questions, including custom questions' answers. Only the teacher who created the quiz, or a SuperAdmin, may read it; anyone else gets 403 (`ACCESS_DENIED`). Students take a quiz through [`POST /:quizId/start`](#post-quizidstart--start-quiz-attempt), which never sends answers.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "quiz": { "_id": "64qz1...", "title": "Midterm Practice", "classId": { "_id": "...", "name": "Class 7" }, "...": "..." },
    "questions": [
      {
        "_id": "64qq1a2b3c4d5e6f7a8b9c0d1",
        "questionId": { "_id": "64q1...", "questionText": "What is 2 + 2?", "options": ["3", "4", "5", "6"], "questionType": "mcq", "difficulty": "Easy" },
        "order": 1,
        "marks": 1,
        "isCustom": false
      }
    ]
  }
}
```

Each item's `_id` is the quiz-question ID used by the remove, reorder and answer endpoints. Custom questions have `isCustom: true`, `questionId: null` and the question in `customQuestion`.

---

#### PUT `/:quizId` — Update Quiz

Draft quizzes only. Send any of `title`, `description`, `chapterIds`, `sectionIds`, `settings` (merged into the current settings).

**Response (200):** `{ "success": true, "message": "Quiz updated successfully", "data": { "quiz": { ... } } }`

**Errors:** 400 (`QUIZ_PUBLISHED`), 403, 404

---

#### DELETE `/:quizId` — Delete Quiz

A draft is removed completely. A closed quiz, or a published one whose deadline has passed, is soft-deleted (kept for results). A published quiz before its deadline needs `?forceDelete=true`.

**Response (200):**
```json
{
  "success": true,
  "message": "Quiz deleted successfully",
  "data": { "deleteType": "hard" }
}
```

`deleteType` is `hard` or `soft`.

**Errors:** 400 (`QUIZ_ACTIVE`, `ALREADY_DELETED`), 403, 404

---

#### POST `/:quizId/publish` — Publish Quiz

Makes a draft visible to students. It needs at least one question, and the deadline (if set) must be in the future.

**Response (200):** `{ "success": true, "message": "Quiz published successfully", "data": { "quiz": { "status": "published", "publishedAt": "...", "...": "..." } } }`

**Errors:** 400 (`ALREADY_PUBLISHED`, `NO_QUESTIONS`, `DEADLINE_EXPIRED`), 403, 404

---

#### POST `/:quizId/close` — Close Quiz

Stops a published quiz.

**Response (200):** `{ "success": true, "message": "Quiz closed successfully", "data": { "quiz": { "status": "closed", "closedAt": "...", "...": "..." } } }`

**Errors:** 400 (`QUIZ_DRAFT`, `ALREADY_CLOSED`), 403, 404

---

#### POST `/:quizId/clone` — Clone Quiz

Copies the quiz and its questions into a new draft. The deadline is cleared.

**Request (optional):**
```json
{ "title": "Midterm Practice - Section B" }
```

Without `title`, the copy is called "`<title>` (Copy)".

**Response (201):** `{ "success": true, "message": "Quiz cloned successfully", "data": { "quiz": { "status": "draft", "...": "..." } } }`

---

#### POST `/:quizId/questions` — Add Questions

Draft quizzes only. Each item is either a bank question or a custom one; `marks` defaults to 1.

**Request:**
```json
{
  "questions": [
    { "questionId": "64q5a2b3c4d5e6f7a8b9c0d5", "marks": 1 },
    {
      "customQuestion": {
        "questionText": "Name the smallest prime number.",
        "options": ["0", "1", "2", "3"],
        "correctAnswer": "2",
        "explanation": "2 is the only even prime.",
        "questionType": "mcq",
        "difficulty": "Easy"
      },
      "marks": 2
    }
  ]
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "Questions added successfully",
  "data": { "added": 2, "totalQuestions": 12, "totalMarks": 15 }
}
```

**Errors:** 400 (no `questions` array, `QUIZ_PUBLISHED`), 403, 404 (`QUESTION_NOT_FOUND`)

---

#### DELETE `/:quizId/questions/:questionId` — Remove Question

Draft quizzes only. `:questionId` is the **quiz-question** `_id` from `GET /:quizId`, not the bank question ID. The remaining questions are renumbered.

**Response (200):**
```json
{ "success": true, "message": "Question removed successfully" }
```

**Errors:** 400 (`QUIZ_PUBLISHED`), 403, 404 (`QUESTION_NOT_FOUND`)

---

#### PUT `/:quizId/questions/reorder` — Reorder Questions

Draft quizzes only.

**Request:**
```json
{ "order": ["64qq3...", "64qq1...", "64qq2..."] }
```

`order` lists quiz-question IDs in the new order. Without it, the questions are just renumbered 1, 2, 3...

**Response (200):**
```json
{ "success": true, "message": "Questions reordered successfully" }
```

---

#### GET `/:quizId/analytics` — Quiz Analytics (Teacher)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "quiz": { "_id": "64qz1...", "title": "Midterm Practice", "totalMarks": 20, "totalQuestions": 20, "status": "published" },
    "overview": {
      "totalStudentsAssigned": 38,
      "totalAttempts": 35,
      "completedAttempts": 33,
      "inProgressAttempts": 2,
      "avgScore": 72,
      "passRate": 82,
      "avgTimeSpent": 1260
    },
    "questionAnalysis": [
      {
        "questionId": "64qq1...",
        "questionText": "What is 2 + 2?",
        "order": 1,
        "marks": 1,
        "totalAttempts": 33,
        "correctPercentage": 85,
        "avgTimeSpent": 21,
        "optionDistribution": [ "..." ]
      }
    ],
    "topPerformers": [
      { "student": { "_id": "...", "name": "Aarav", "email": "...", "image": "..." }, "score": 19, "percentage": 95, "timeSpent": 980 }
    ],
    "strugglingStudents": [
      { "student": { "_id": "...", "name": "...", "email": "...", "image": "..." }, "score": 6, "percentage": 30 }
    ]
  }
}
```

`avgScore` and `passRate` are percentages; times are in seconds. `questionAnalysis` has one entry per quiz question, in quiz order. `topPerformers` (passed) and `strugglingStudents` (not passed) hold up to 5 each.

---

#### GET `/:quizId/students` — Homework Status (Teacher)

**Auth:** Teacher, quiz owner only (`403 ACCESS_DENIED` otherwise).

Lists every student the quiz is assigned to (the same roster as `analytics.totalStudentsAssigned`, minus students who have left school). Each row gets one `status`: `done`, `in_progress`, `not_done` or `never_logged_in`. Rows are sorted not done first, then never logged in, in progress, done.

**Response (200):**
```json
{
  "success": true,
  "message": "Quiz students fetched successfully",
  "data": {
    "quiz": { "_id": "64qz1...", "title": "Midterm Practice", "subject": "Science", "deadline": "2026-10-25T12:00:00.000Z", "status": "published", "totalQuestions": 20 },
    "counts": { "done": 20, "inProgress": 3, "notDone": 8, "neverLoggedIn": 2 },
    "students": [
      {
        "student": { "_id": "64st1...", "name": "Aarav", "admissionNo": "2041" },
        "status": "not_done",
        "tooFast": false,
        "remindedAt": "2026-10-18T05:30:00.000Z",
        "parentPhone": "9876543210"
      }
    ]
  }
}
```

- `score`, `percentage`, `passed`, `timeSpent` and `submittedAt` appear only for `done` students.
- `tooFast` is a hint that a completed attempt was answered implausibly quickly.
- `remindedAt` appears once a reminder has been sent.
- `parentPhone` (10 digits) appears only for students who are not done, so the teacher can call the parent.

---

#### POST `/:quizId/remind` — Remind Students (Teacher)

**Auth:** Teacher, quiz owner only. Empty body.

Sends one in-app notification (`homework_reminder`) to each student who is `not_done` or `in_progress`. A student is reminded once per quiz, so a second press adds nothing. Students who never logged in are not sent an in-app reminder; the teacher contacts their parent instead.

**Response (200):**
```json
{ "success": true, "message": "Reminders sent", "data": { "reminded": 8, "alreadyReminded": 3 } }
```

**Errors:** 400 (`QUIZ_NOT_AVAILABLE` when the quiz is not published, `DEADLINE_PASSED`). A demo-school teacher gets the counts and nothing is written.

---

#### PATCH `/:quizId/deadline` — Extend Deadline (Teacher)

**Auth:** Teacher, quiz owner only.

**Request:** `{ "deadline": "2026-10-28T12:00:00.000Z" }` (ISO date)

The quiz must be published and must already have a deadline. The new deadline must be in the future and later than the current one. Late attempts are never accepted (answers can be revealed at the deadline), so extending is how a teacher gives more time.

**Response (200):**
```json
{ "success": true, "message": "Deadline extended", "data": { "quizId": "64qz1...", "deadline": "2026-10-28T12:00:00.000Z" } }
```

**Errors:** 400 (`NO_DEADLINE`, `DEADLINE_IN_PAST`, `DEADLINE_NOT_LATER`), 409 (`CONFLICT`, the quiz changed meanwhile)

---

#### GET `/student/available` — Available Quizzes (Student)

Published, not deleted quizzes for the student's class/subject links.

**Query:** `?subjectId=...&classId=...` (both optional)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "quizzes": [
      {
        "_id": "64qz1...",
        "title": "Midterm Practice",
        "classId": { "_id": "...", "name": "Class 7" },
        "subjectId": { "_id": "...", "name": "Mathematics" },
        "chapterIds": [ { "_id": "...", "name": "Number Systems" } ],
        "settings": { "timeLimit": 30, "deadline": "2026-10-20T18:29:59.000Z", "allowedAttempts": 1, "...": "..." },
        "attemptInfo": {
          "totalAttempts": 1,
          "completedAttempts": 1,
          "inProgressAttempt": null,
          "canAttempt": false,
          "bestScore": 85,
          "lastAttemptId": "64at1..."
        },
        "isExpired": false
      }
    ]
  }
}
```

`attemptInfo.inProgressAttempt` is the ID of an unfinished attempt (or `null`); `bestScore` is the best percentage (or `null`); `canAttempt` is `true` while the deadline hasn't passed and attempts are left, and `false` otherwise.

---

#### POST `/:quizId/start` — Start Quiz Attempt

Starts an attempt on a published quiz, or returns the student's attempt in progress (the quiz page loads and resumes through this call). The student must be assigned to the quiz's teacher for its class and subject.

**Response (201):**
```json
{
  "success": true,
  "message": "Quiz started",
  "data": {
    "attempt": {
      "_id": "64at1a2b3c4d5e6f7a8b9c0d1",
      "studentId": "64f1...",
      "quizId": "64qz1...",
      "attemptNumber": 1,
      "status": "in_progress",
      "startedAt": "2026-10-10T09:00:00.000Z",
      "totalQuestions": 20,
      "answers": [
        { "questionId": "64qq1a2b3c4d5e6f7a8b9c0d1", "answer": "4" }
      ],
      "...": "..."
    },
    "questions": [
      {
        "_id": "64qq1a2b3c4d5e6f7a8b9c0d1",
        "questionText": "What is 2 + 2?",
        "options": ["3", "4", "5", "6"],
        "questionType": "mcq",
        "difficulty": "Easy",
        "marks": 1,
        "order": 1
      }
    ],
    "quiz": { "_id": "64qz1...", "title": "Midterm Practice", "settings": { "timeLimit": 30, "shuffleQuestions": true, "...": "..." }, "...": "..." }
  }
}
```

- Each question's `_id` is the quiz-question ID to send as `quizQuestionId` when answering. Questions never include the correct answer or explanation.
- `attempt.answers` lists the answers saved so far (`questionId` is the quiz-question ID); it is empty for a new attempt.
- With `shuffleQuestions` on, the order is shuffled once per attempt and stays the same every time that attempt is loaded.
- A new attempt is created only while the quiz is published, before its deadline, and with attempts left. An attempt already in progress is returned as it is.

**Errors:** 400 (`QUIZ_NOT_AVAILABLE`: not published; `DEADLINE_PASSED`; `MAX_ATTEMPTS_REACHED`), 403 (`ACCESS_DENIED`: not assigned to this quiz's teacher for its class and subject), 404 (`NOT_FOUND`: no such quiz, or deleted)

---

#### POST `/attempt/:attemptId/answer` — Submit Single Answer

Saves (or replaces) the answer to one question. Rejected once the time limit has passed.

**Request:**
```json
{
  "quizQuestionId": "64qq1a2b3c4d5e6f7a8b9c0d1",
  "selectedAnswer": "4"
}
```

**Response (200):**
```json
{
  "success": true,
  "data": { "saved": true, "isCorrect": true, "marksObtained": 1 }
}
```

**Errors:** 400 (missing fields, `ALREADY_SUBMITTED`, `TIME_EXCEEDED`), 403, 404

---

#### POST `/attempt/:attemptId/submit` — Submit Quiz

Finalize attempt.

**Response (200):**
```json
{
  "success": true,
  "message": "Quiz submitted successfully",
  "data": {
    "attempt": { "_id": "64at1...", "status": "completed", "...": "..." },
    "results": {
      "totalQuestions": 20,
      "totalAnswered": 19,
      "correctAnswers": 16,
      "score": 16,
      "totalMarks": 20,
      "percentage": 80,
      "passed": true,
      "timeSpent": 1440
    }
  }
}
```

`timeSpent` is in seconds.

**Errors:** 400 (`ALREADY_SUBMITTED`), 403, 404

---

#### GET `/attempt/:attemptId` — Resume Attempt

Loads an attempt that is still in progress, with the answers saved so far. Correct answers are never included.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "attempt": {
      "_id": "64at1...",
      "quizId": "64qz1...",
      "quizTitle": "Midterm Practice",
      "status": "in_progress",
      "startedAt": "2026-10-10T09:00:00.000Z",
      "totalQuestions": 20,
      "settings": { "timeLimit": 30, "...": "..." }
    },
    "questions": [
      {
        "quizQuestionId": "64qq1...",
        "questionText": "What is 2 + 2?",
        "options": ["3", "4", "5", "6"],
        "questionType": "mcq",
        "marks": 1,
        "explanation": null,
        "correctAnswer": null,
        "selectedAnswer": "4"
      }
    ]
  }
}
```

**Errors:** 400 (`NOT_IN_PROGRESS`), 403, 404

---

#### GET `/:quizId/in-progress` — Find Attempt in Progress

Same response as `GET /attempt/:attemptId` for the student's unfinished attempt on this quiz.

**Errors:** 404 (`NOT_FOUND`: no attempt in progress)

---

#### GET `/attempt/:attemptId/result` — Get Quiz Result

**Response (200):**
```json
{
  "success": true,
  "data": {
    "attempt": {
      "_id": "64at1...",
      "status": "completed",
      "startedAt": "2026-10-10T09:00:00.000Z",
      "submittedAt": "2026-10-10T09:24:00.000Z",
      "timeSpent": 1440,
      "totalQuestions": 20,
      "totalAnswers": 19,
      "correctAnswers": 16,
      "score": 16,
      "percentage": 80,
      "passed": true,
      "canRetry": false
    },
    "quiz": { "_id": "64qz1...", "title": "Midterm Practice", "totalMarks": 20, "passingPercentage": 50 },
    "questionDetails": [
      {
        "questionText": "What is 2 + 2?",
        "options": ["3", "4", "5", "6"],
        "selectedAnswer": "4",
        "isCorrect": true,
        "marksObtained": 1,
        "timeTaken": 21,
        "correctAnswer": "4",
        "explanation": "..."
      }
    ],
    "showAnswers": true
  }
}
```

`correctAnswer` and `explanation` are `null` unless `showAnswers` is `true`, which follows the quiz's `showAnswersAfter` setting. `attempt.canRetry` is `true` when the student may start another attempt: the quiz is still published, its deadline hasn't passed, and the completed attempts are below `allowedAttempts` (or attempts are unlimited).

---

#### GET `/student/history` — Quiz History (Student)

The signed-in student's completed attempts, newest first.

**Query:** `?subjectId=...&page=1&limit=10` (all optional; `limit` defaults to 10, max 50). An invalid `subjectId` returns an empty list.

**Response (200):**
```json
{
  "success": true,
  "data": {
    "attempts": [
      {
        "_id": "64at1...",
        "status": "completed",
        "score": 16,
        "percentage": 80,
        "passed": true,
        "submittedAt": "2026-10-10T09:24:00.000Z",
        "quizId": { "_id": "64qz1...", "title": "Midterm Practice", "subjectId": { "_id": "...", "name": "Mathematics" }, "classId": { "_id": "...", "name": "Class 7" }, "...": "..." },
        "...": "..."
      }
    ],
    "pagination": { "page": 1, "limit": 10, "total": 3, "pages": 1 }
  }
}
```

---

### 10. Teacher Dashboard

Three routers serve teachers and the people who manage them:

| Base | Auth | Purpose |
|------|------|---------|
| `/api/v1/teacher-dashboard/:teacherId/` | Teacher role required | Analytics on the students assigned to one teacher. `:teacherId` must be the signed-in teacher's own user ID (a SuperAdmin may use any); otherwise `403` with `code: "NOT_YOUR_DATA"` |
| `/api/v1/teacher/` | Principal role required | Create, list, update and delete teacher accounts. A principal works only within their own school; a SuperAdmin has no limit |
| `/api/v1/teacher-students/` | Teacher or Principal role required | Assign students to teachers |

A student counts as assigned once a teacher–student link exists for a subject (made with `POST /teacher-students/bulk`, or when the student joins a class link, see [Teacher Class Links](#22-teacher-class-links)). Mastery scores are between 0 and 1.

On the `/teacher` routes, a principal's school comes from their account. A principal with no school linked gets `403` with `code: "NO_SCHOOL"`.

---

#### GET `/teacher-dashboard/:teacherId/my-assignments`

The teacher's subjects, classes and sections with student counts. `?includeLinks=1` also lists the classes of the teacher's active class join links (with 0 students until someone joins), which is how a self-signed-up teacher with no school assignment reaches the paper generator.

**Response (200):**
```json
{
  "success": true,
  "message": "Assignments fetched successfully",
  "data": {
    "teacher": { "_id": "64t1a2b3c4d5e6f7a8b9c0d1", "name": "Teacher Name", "image": "https://..." },
    "schoolName": "Springfield Academy",
    "assignments": [
      {
        "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
        "subjectName": "Mathematics",
        "classes": [
          {
            "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
            "className": "Class 7",
            "sections": [ { "sectionId": "64sc1...", "name": "A", "studentCount": 28 } ],
            "totalStudents": 28
          }
        ],
        "totalStudents": 28
      }
    ],
    "totalStudentsAcrossSubjects": 28
  }
}
```

Links without a section are grouped under a section named `Default` (`sectionId: null`). A teacher with no links gets `assignments: []` and `schoolName: null`.

**Errors:** 404 (teacher not found)

---

#### GET `/teacher-dashboard/:teacherId/subject/:subjectId/dashboard`

Overview of one subject across the teacher's students.

**Response (200):**
```json
{
  "success": true,
  "message": "Subject dashboard fetched successfully",
  "data": {
    "subject": { "_id": "64f3a2b3c4d5e6f7a8b9c0d3", "name": "Mathematics" },
    "overview": {
      "totalStudents": 28,
      "activeThisWeek": 17,
      "avgSubjectMastery": 0.52,
      "avgSubjectCoverage": 64,
      "studentsNeedingHelp": 4
    },
    "chapterProgress": [
      {
        "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4",
        "name": "Number Systems",
        "order": 1,
        "classAvgMastery": 0.61,
        "studentsCompleted": 6,
        "studentsInProgress": 15,
        "studentsNotStarted": 7,
        "status": "ON_TRACK"
      }
    ],
    "topWeakTopics": [
      { "topicId": "64tp1...", "name": "Integers", "chapterName": "Number Systems", "studentsWeak": 9 }
    ],
    "classSummary": [
      { "classId": "64f1...", "className": "Class 7", "sectionName": "A", "avgMastery": 0.52, "studentCount": 28 }
    ]
  }
}
```

- `activeThisWeek`: students with a session in the last 7 days. `studentsNeedingHelp`: average mastery below 0.4
- Chapter `status`: `NOT_STARTED`, `NEEDS_ATTENTION` (below 0.5), `ON_TRACK` (below 0.7) or `STRONG`
- `topWeakTopics`: up to 5 topics where at least a fifth of the students (minimum 1) are weak

**Errors:** 404 (no students assigned for this subject)

---

#### GET `/teacher-dashboard/:teacherId/subject/:subjectId/students`

The teacher's students in a subject, with their progress.

**Query:**

| Param | Values |
|-------|--------|
| `classId`, `sectionId` | Optional filters |
| `status` | `struggling` (needs help, or 3+ weak topics), `top` (strong), `inactive` (5+ days without a session) |
| `sortBy` | `name` (default), `mastery`, `coverage`, `lastPracticed` |
| `order` | `asc` (default) or `desc` |

**Response (200):**
```json
{
  "success": true,
  "message": "Students list fetched successfully",
  "data": {
    "totalCount": 1,
    "students": [
      {
        "studentId": "64s1a2b3c4d5e6f7a8b9c0d1",
        "name": "Aarav",
        "email": "student@example.com",
        "image": "https://...",
        "class": "Class 7",
        "section": "A",
        "subjectMastery": 0.58,
        "subjectCoverage": 45,
        "chaptersCompleted": 2,
        "totalChapters": 12,
        "lastPracticed": "2026-10-09T16:40:00.000Z",
        "status": "ON_TRACK",
        "weakTopicsCount": 1,
        "daysInactive": 0
      }
    ]
  }
}
```

Student `status`: `NOT_STARTED`, `NEEDS_HELP` (below 0.3), `NEEDS_REVISION` (below 0.5), `ON_TRACK` (below 0.7) or `STRONG`. A chapter counts as completed at an average mastery of 0.7.

---

#### GET `/teacher-dashboard/:teacherId/subject/:subjectId/chapter/:chapterId/analytics`

Topic-by-topic results for one chapter.

**Query:** `?classId=...&sectionId=...` (optional)

**Response (200):**
```json
{
  "success": true,
  "message": "Chapter analytics fetched successfully",
  "data": {
    "chapter": { "_id": "64c1a2b3c4d5e6f7a8b9c0d4", "name": "Number Systems", "order": 1 },
    "overview": { "totalTopics": 6, "classAvgCoverage": 75, "classAvgMastery": 0.55 },
    "topics": [
      {
        "topicId": "64tp1...",
        "name": "Integers",
        "classAvgMastery": 0.38,
        "masteryDistribution": { "MASTERED": 3, "PRACTICING": 6, "LEARNING": 7, "WEAK": 8 },
        "studentsAttempted": 24,
        "studentsTotal": 28,
        "status": "CRITICAL"
      }
    ],
    "strugglingStudents": [
      { "studentId": "64s2...", "name": "...", "image": "https://...", "masteryScore": 0.21, "weakTopics": 3 }
    ]
  }
}
```

Topic `status`: `NOT_STARTED`, `CRITICAL` (30% or more of the students who tried it are weak), `ON_TRACK` (average 0.7 or more) or `NEEDS_ATTENTION`. `strugglingStudents` (average below 0.4, or 2+ weak topics) holds up to 10, weakest first.

**Errors:** 404 (no students assigned)

---

#### GET `/teacher-dashboard/:teacherId/student/:studentId/subject/:subjectId/progress`

One student's progress in a subject.

**Response (200):**
```json
{
  "success": true,
  "message": "Student progress fetched successfully",
  "data": {
    "student": { "_id": "64s1...", "name": "Aarav", "email": "student@example.com", "image": "https://...", "class": "Class 7-A" },
    "subjectSummary": {
      "subjectId": "64f3...",
      "subjectName": "Mathematics",
      "overallMastery": 0.41,
      "overallCoverage": 35,
      "chaptersStarted": 4,
      "totalChapters": 12,
      "totalTimeSpent": 310,
      "lastActive": "2026-10-09T16:40:00.000Z"
    },
    "chapters": [ "...same items as GET /topic-progress/progress/subject/:subjectId chapters..." ],
    "weakTopics": [
      { "topicId": "64tp1...", "name": "Integers", "chapterName": "Number Systems", "masteryScore": 0.22 }
    ],
    "recommendations": ["Student has not started 8 chapters yet"]
  }
}
```

`totalTimeSpent` is in minutes. `weakTopics` holds up to 10.

**Errors:** 403 (`FORBIDDEN`: the teacher isn't assigned to this student for this subject)

---

#### GET `/teacher-dashboard/:teacherId/subject/:subjectId/weak-topics`

Topics the class finds hard.

**Query:** `?classId=...&sectionId=...&threshold=0.4` (`threshold` between 0 and 1, default 0.4)

**Response (200):**
```json
{
  "success": true,
  "message": "Weak topics fetched successfully",
  "data": {
    "totalWeakTopics": 1,
    "topics": [
      {
        "topicId": "64tp1...",
        "name": "Integers",
        "chapterName": "Number Systems",
        "studentsWeak": 9,
        "totalStudents": 24,
        "weakPercentage": 38,
        "avgMastery": 0.36,
        "difficulty": { "easyAccuracy": 0.71, "mediumAccuracy": 0.42, "hardAccuracy": 0.18 },
        "teacherAction": "MEDIUM_PRIORITY"
      }
    ],
    "classroomRecommendation": "Consider revisiting \"Number Systems\" focusing on Integers concept."
  }
}
```

A topic is listed when its average mastery is below `threshold` or 30% or more of the students who tried it are weak. `teacherAction`: `HIGH_PRIORITY` (40%+ weak), `MEDIUM_PRIORITY` (25%+) or `MONITOR`. Up to 20 topics, most weak students first.

---

#### GET `/teacher-dashboard/:teacherId/subject/:subjectId/activity`

Recent practice sessions by the teacher's students.

**Query:** `?limit=20` (1–100, default 20)

**Response (200):**
```json
{
  "success": true,
  "message": "Activity feed fetched successfully",
  "data": {
    "activities": [
      {
        "type": "SESSION_COMPLETED",
        "student": { "_id": "64s1...", "name": "Aarav", "image": "https://..." },
        "timestamp": "2026-10-09T16:40:00.000Z",
        "chapter": "Number Systems",
        "score": 8,
        "questionsAttempted": 10,
        "correctAnswers": 8
      }
    ]
  }
}
```

---

#### POST `/teacher` — Create Teacher

**Auth:** Principal role required. The new teacher joins the principal's own school (`principalSchoolScope`). Not available in the demo school (`403 DEMO_READ_ONLY`).

Send one teacher object, or an array of them for a bulk create.

**Request:**
```json
{
  "name": "Teacher Name",
  "email": "teacher@example.com",
  "password": "secret123",
  "schoolId": "64sch1a2b3c4d5e6f7a8b9c0",
  "subject": ["64f3a2b3c4d5e6f7a8b9c0d3"],
  "class": ["64f1a2b3c4d5e6f7a8b9c0d2"]
}
```

`name`, `email` and `password` (6–128 characters) are required. For a principal, every new teacher goes into the principal's own school, whatever `schoolId` is sent (so it can be left out). A SuperAdmin must send `schoolId`.

**Response (201), one teacher:**
```json
{
  "success": true,
  "message": "Teacher created successfully",
  "data": { "_id": "64t1...", "name": "Teacher Name", "email": "teacher@example.com" }
}
```

**Response (200), array:** `message` is "Bulk creation completed" and `data` is `{ "success": [{ "_id", "name", "email", "accountType", "schoolId" }], "failed": [{ "email", "error" }] }`.

**Errors:** 400 (validation failed, `MISSING_FIELDS`, `USER_EXISTS`), 403 (`NO_SCHOOL`)

---

#### GET `/teacher/get-all` — List Teachers

**Auth:** Principal role required.

A principal gets only their own school's teachers. A SuperAdmin gets every teacher, or one school's with `?schoolId=...`.

**Query:** `?schoolId=...` (optional; SuperAdmin only, a principal's own school is always used)

**Response (200):** `message` "Teachers fetched successfully", `data` is an array of teacher user records with their profile (`additionalDetails`) populated.

---

#### PUT `/teacher/:id` — Update Teacher

**Auth:** Principal role required.

**Request:** any of `name`, `email`, `subject` (array of subject IDs), `class` (array of class IDs).

**Response (200):** `message` "Teacher updated successfully", `data` is the updated teacher.

**Errors:** 400 (`EMAIL_EXISTS`), 403 (`NO_SCHOOL`), 404 (`NOT_FOUND`: no such teacher, or, for a principal, a teacher in another school)

---

#### DELETE `/teacher/:id` — Delete Teacher

**Auth:** Principal role required.

Deletes the teacher and all of their teacher–student links.

**Response (200):** `{ "success": true, "message": "Teacher deleted successfully", "data": null }`

**Errors:** 403 (`NO_SCHOOL`), 404 (`NOT_FOUND`: no such teacher, or, for a principal, a teacher in another school)

---

#### POST `/teacher-students/bulk` — Assign Students

**Auth:** Teacher or Principal role required.

**Request:** an array of links.
```json
[
  {
    "teacher_id": "64t1a2b3c4d5e6f7a8b9c0d1",
    "student_id": "64s1a2b3c4d5e6f7a8b9c0d1",
    "class_id": "64f1a2b3c4d5e6f7a8b9c0d2",
    "_subject_id": "64f3a2b3c4d5e6f7a8b9c0d3",
    "school_id": "64sch1a2b3c4d5e6f7a8b9c0",
    "section_id": "64sc1a2b3c4d5e6f7a8b9c0d"
  }
]
```

`section_id` is optional. Each student's `class` list also gains the link's class.

**Response (201):** `message` "Teacher-Student links created successfully", `data` is the array of created links.

**Errors:** 400 (validation failed)

---

#### GET `/teacher-students` — List Assignments

**Auth:** Teacher or Principal role required.

**Query:** `?schoolId=...` (required), plus optional `teacherId`, `classId`, `subjectId`, `sectionId`

**Response (200):** `message` "Teacher Students fetched successfully", `data` is an array of links with `teacher_id` and `student_id` (`name`, `email`), `class_id`, `section_id`, `_subject_id` and `school_id` populated.

**Errors:** 400 (`MISSING_FIELDS`: no `schoolId`)

---

### 11. Parent Dashboard

| Base | Auth | Purpose |
|------|------|---------|
| `/api/v1/parent-dashboard/` | Parent role required | The signed-in parent's linked children and their progress |
| `/api/v1/parent-students/` | See each endpoint | Link and unlink parents and students |

The parent is always the signed-in user (from the token); the paths carry only `childId` and, where present, `subjectId`, and each must be a valid ObjectId (`400` validation error otherwise). Every `/parent-dashboard/child/:childId/...` request checks that the child is linked to the signed-in parent; otherwise it returns `403` (`FORBIDDEN`).

---

#### GET `/parent-dashboard/children`

Children linked to the signed-in parent, primary child first.

**Response (200):**
```json
{
  "success": true,
  "message": "Children fetched successfully",
  "data": {
    "parent": { "_id": "64p1a2b3c4d5e6f7a8b9c0d1", "name": "Parent Name", "image": "https://..." },
    "children": [
      {
        "childId": "64s1a2b3c4d5e6f7a8b9c0d1",
        "name": "Aarav",
        "email": "student@example.com",
        "image": "https://...",
        "className": "Class 7",
        "sectionName": "A",
        "schoolName": "Springfield Academy",
        "relationship": "mother",
        "isPrimary": true,
        "currentStreak": 5,
        "longestStreak": 12,
        "practicedToday": false,
        "lastActive": "2026-10-09T16:40:00.000Z",
        "linkedAt": "2026-08-01T10:00:00.000Z"
      }
    ],
    "totalChildren": 1
  }
}
```

---

#### GET `/parent-dashboard/child/:childId/overview`

One child's dashboard.

**Params:** `childId`

**Response (200):**
```json
{
  "success": true,
  "message": "Child overview fetched successfully",
  "data": {
    "child": { "_id": "64s1...", "name": "Aarav", "email": "student@example.com", "image": "https://...", "className": "Class 7" },
    "overview": {
      "currentStreak": 5,
      "longestStreak": 12,
      "practicedToday": false,
      "streakFreezes": { "available": 1, "total": 1, "bonus": 0, "resetsOn": "2026-10-12T18:30:00.000Z" },
      "weeklyStudyMinutes": 95,
      "totalQuestions": 480,
      "overallAccuracy": 79
    },
    "todayStats": { "questionsAnswered": 12, "correctAnswers": 9, "timeSpent": 540, "accuracy": 75 },
    "subjects": [ "...same as subjects in GET /progress/user/:userId..." ],
    "lastStudiedChapter": { "subject": "Mathematics", "chapter": "Number Systems", "chapterId": "...", "studiedAt": "..." },
    "recentSessions": [ "...up to 5 most recent sessions..." ]
  }
}
```

---

#### GET `/parent-dashboard/child/:childId/subject/:subjectId/progress`

One child's progress in a subject.

**Response (200):**
```json
{
  "success": true,
  "message": "Child subject progress fetched successfully",
  "data": {
    "child": { "_id": "64s1...", "name": "Aarav", "image": "https://..." },
    "subjectSummary": {
      "subjectId": "64f3...",
      "overallMastery": 0.41,
      "overallCoverage": 35,
      "chaptersStarted": 4,
      "totalChapters": 12
    },
    "chapters": [ "...same items as GET /topic-progress/progress/subject/:subjectId chapters..." ],
    "weakTopics": [
      { "topicId": "64tp1...", "name": "Integers", "chapterName": "Number Systems", "chapterId": "64c1...", "masteryScore": 0.22, "state": "WEAK" }
    ]
  }
}
```

`weakTopics` holds up to 10.

---

#### GET `/parent-dashboard/child/:childId/subject/:subjectId/weak-topics`

Topics the child has tried and is weak in (state `WEAK`, or mastery below 0.4), weakest first.

**Response (200):**
```json
{
  "success": true,
  "message": "Child weak topics fetched successfully",
  "data": {
    "totalWeakTopics": 1,
    "topics": [
      {
        "topicId": "64tp1...",
        "name": "Integers",
        "subjectName": "Mathematics",
        "chapterName": "Number Systems",
        "chapterId": "64c1...",
        "masteryScore": 0.22,
        "masteryState": "WEAK",
        "totalAttempts": 9
      }
    ]
  }
}
```

---

#### GET `/parent-dashboard/child/:childId/activity`

The child's recent practice sessions, newest first.

**Query:** `?limit=20` (1–100, default 20)

**Response (200):**
```json
{
  "success": true,
  "message": "Child activity fetched successfully",
  "data": {
    "activities": [
      {
        "type": "SESSION_COMPLETED",
        "timestamp": "2026-10-09T16:40:00.000Z",
        "chapter": "Number Systems",
        "subject": "Mathematics",
        "chapterId": "64c1...",
        "subjectId": "64f3...",
        "score": 8,
        "questionsAttempted": 10,
        "correctAnswers": 8,
        "accuracy": 80,
        "duration": 420
      }
    ],
    "total": 1
  }
}
```

`duration` is in seconds.

---

#### POST `/parent-students/bulk` — Link Parent to Students

**Auth:** Teacher or Principal role required.

Links one parent to one or more students. Identify the parent by `parentEmails` (exactly one email) **or** `parentIds` (exactly one ID), not both.

**Request:**
```json
{
  "parentEmails": ["parent@example.com"],
  "studentIds": ["64s1a2b3c4d5e6f7a8b9c0d1"],
  "schoolId": "64sch1a2b3c4d5e6f7a8b9c0",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "sectionId": "64sc1a2b3c4d5e6f7a8b9c0d",
  "relationship": "mother",
  "createParentsIfNotExist": true
}
```

`relationship` is `father`, `mother` or `guardian` (default). With `createParentsIfNotExist: true`, an unknown email gets a new Parent account. The first parent linked to a student is marked primary. Links that already exist are skipped.

**Response (201):** `message` "Parent-Student links created successfully", `data` is the array of new links (empty when all existed).

**Errors:** 400 (validation failed, `INVALID_DATA`, `INVALID_ACCOUNT_TYPE`), 404 (`PARENT_NOT_FOUND`, `STUDENTS_NOT_FOUND`)

---

#### GET `/parent-students` — List Links

**Auth:** Teacher or Principal role required.

**Query:** `?parentId=...&studentId=...` (both optional)

**Response (200):** `message` "Parent Students fetched successfully", `data` is an array of links with parent, student, class, section and school populated.

---

#### DELETE `/parent-students/unlink/:studentId` — Unlink a Child

**Auth:** Parent role required.

Removes the link between the signed-in parent and the student.

**Response (200):** `message` "Parent-Student link removed successfully", `data` is `{ "acknowledged": true, "deletedCount": 1 }`.

**Errors:** 404 (`LINK_NOT_FOUND`)

---

#### The child's school (Parent)

Base: `/api/v1/parent-dashboard/child/:childId/...` — `auth` + `isParent`, read-only. Each route checks that the child is linked to the signed-in parent (else `403 FORBIDDEN`) and reads only from the link's school. Receipts and report cards also open as printable pages with the parent copy (`/print/receipt/:no?child=` and `/print/report-card/:planId/:childId?child=`).

| Method | Route | Response `data` |
|--------|-------|-----------------|
| GET | `/child/:childId/school?month=YYYY-MM` | `ParentChildSchool`: the child's school view for the IST month (default: this month). A child who is not on a class list gets `{ onRoster: false, child }`. Includes `homework` (`ParentChildHomework`): quizzes the child's teachers set with a deadline from Monday (IST) to 7 days ahead, each `done`, `in_progress`, `not_done` or `upcoming`, with a percentage when done; nearest deadline first; never questions or answers. Also includes the school's notices for the child's class and section (last 60 days) |
| GET | `/child/:childId/receipts/:receiptNo` | `{ print }`: the same print shape as `GET /fees/receipts/:receiptNo`, without the payment row. `404` if the receipt belongs to another child |
| GET | `/child/:childId/report-cards/:planId` | The published report card with `print`, as `GET /gradebook/cards`. `404 CARD_NOT_FOUND` until published; `print.provisional` is true until the plan is locked |
| POST | `/notices/read` | Body `{ noticeIds }` (up to 50) → `{ marked }`. Only notices of a school where the parent has a child are marked |

---

### 12. Question Paper

Base: `/api/v1/question-paper/`

**Auth:** signed in, except the `POST /public/*` paths (the free generator is a lead magnet). (The app shows the generator to teachers.)

**Question types.** A paper item's `type` is one of `mcq`, `fillblanks`, `assertion`, `short2`, `short3`, `long5`, `case` (`PaperQuestionType`). `mcq` and `fillblanks` come from the student practice bank (`questions`); the other five are **written paper questions** from the separate `paperquestions` collection — assertion-reason with the four standard CBSE options, 2/3/5-mark answers, and case-based passages with parts (1 + 1 + 2 marks). Written questions are never shown to students and never used by practice, quizzes or SEO pages; only ones a person has reviewed and set `live` are picked. **Marks follow the type** (`mcq`/`fillblanks`/`assertion` = 1, `short2` = 2, `short3` = 3, `long5` = 5, `case` = sum of its parts' marks), like a real paper — not the difficulty.

**Rate limits:** `POST /public/generate` 20 / hour per network; `/swap` and `/public/availability` share one limit of 150 / hour per network.

---

#### POST `/` — Create Question Paper

Builds a paper from the question bank of the chosen chapters.

**Request:**
```json
{
  "title": "Unit Test 1",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d4", "64c2a2b3c4d5e6f7a8b9c0d5"],
  "config": {
    "totalQuestions": 10,
    "difficultyMix": { "easy": 4, "medium": 4, "hard": 2 },
    "questionTypes": ["mcq", "fillblanks"],
    "includeAnswerKey": true
  },
  "duration": 60,
  "schoolName": "Springfield Academy",
  "examName": "Unit Test",
  "instructions": []
}
```

- `difficultyMix` must add up to `totalQuestions`
- Questions are picked at random per difficulty; if a difficulty runs short, the paper is topped up from any difficulty
- Marks follow the question type (an MCQ or fill-in is 1 mark however hard it is)
- `config` may instead send `typeCounts` (exact counts per type, including written types). Written types are picked only from `live` questions in `paperquestions` and are **never** topped up from another type; only `mcq` and `fillblanks` top each other up
- `duration` (minutes) defaults to 60, `examName` to "Examination", `questionTypes` to `["mcq"]`. With no `instructions`, four standard instructions are added

**Response (201):**
```json
{
  "success": true,
  "message": "Question paper generated with 10 questions (18 marks)",
  "data": {
    "_id": "64qp1a2b3c4d5e6f7a8b9c0d1",
    "title": "Unit Test 1",
    "classId": "64f1...",
    "subjectId": "64f3...",
    "chapterIds": ["64c1...", "64c2..."],
    "config": { "totalQuestions": 10, "difficultyMix": { "easy": 4, "medium": 4, "hard": 2 }, "questionTypes": ["mcq", "fillblanks"], "includeAnswerKey": true },
    "questionIds": ["64q1...", "..."],
    "totalMarks": 18,
    "duration": 60,
    "examName": "Unit Test",
    "instructions": ["All questions are compulsory.", "..."],
    "status": "generated",
    "createdAt": "2026-10-10T09:00:00.000Z"
  }
}
```

**Errors:** 400 (`INVALID_MIX`), 404 (`NO_QUESTIONS`: nothing matches)

---

#### POST `/public/generate` — Public Generation

Free paper for visitors (no sign-in). The name, school and contact are saved with the paper (a `Lead`). The browser builds the PDF/Word file — the server returns only the paper data.

**Request:**
```json
{
  "leadParams": {
    "name": "Teacher Name",
    "schoolName": "Springfield Academy",
    "contactInfo": "teacher@example.com"
  },
  "paperParams": {
    "title": "Practice Paper",
    "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
    "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
    "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d4"],
    "config": {
      "typeCounts": { "mcq": 10, "fillblanks": 5, "long5": 2 }
    }
  }
}
```

- `config.typeCounts` asks for exact counts per type (up to **30 questions** in total). Over the cap, questions are trimmed in the order fill-ins, MCQ, assertion, short2, short3, case, long5. Old clients may still send `totalQuestions` + `difficultyMix` (capped at 30)
- Written types are picked only from `live` questions in `paperquestions` and are never topped up from another type

**Response (201):** the shortfall notes — plain-English messages such as *"Only 1 five-mark question is ready for these chapters."* — are joined into the response `message` (or *"Your free question paper is ready!"* when there were no shortfalls). `data` is the paper, which carries `questions` (the full question objects, in paper order, in the bank-question shape so the page can build the PDF; written questions carry `markingScheme` and, for case-based, `parts`) and the same `notes`. The exam name defaults to "Class Test" on free papers.

**Errors:** 400 (missing `name`, `schoolName` or `contactInfo`; `INVALID_MIX`), 404 (`NO_QUESTIONS`), 429 (over the network limit)

---

#### POST `/public/availability` — Ready Counts per Type

No sign-in. Tells the free generator how many questions of each type the chosen chapters have, so the teacher picks realistic counts.

**Request:** `{ "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d4"] }` — 1–50 chapters

**Response (200):** `data` is `PaperAvailability` — counts for all seven types (0 when none):

```json
{ "mcq": 42, "fillblanks": 18, "assertion": 6, "short2": 8, "short3": 5, "long5": 2, "case": 1 }
```

Written types count only `live` questions. **Shares the swap rate limit** (150 / hour per network).

**Errors:** 400 (empty or too many chapters), 429

---

#### POST `/swap` and `POST /public/swap` — One Replacement Question

`/swap` needs auth; `/public/swap` doesn't (both share the 150 / hour per network limit). Takes a `PaperSwapRequest` and returns one question of the same type from the same chapters, at the same difficulty first, or `404` with code `NO_MORE_QUESTIONS`.

**Request:**
```json
{
  "chapterIds": ["64c1a2b3c4d5e6f7a8b9c0d4"],
  "questionType": "short2",
  "difficulty": "Easy",
  "excludeIds": ["64q1a2b3c4d5e6f7a8b9c0d1"]
}
```

`excludeIds` (up to 150) are the questions already on the paper, so the same question is never returned twice.

**Response (200):** `{ "success": true, "data": <one question in the bank-question shape> }` — for a written type it is a `live` question from `paperquestions` in the same shape, carrying `markingScheme` and `parts`.

---

#### GET `/history`

The signed-in user's papers, newest first. Deleted papers are left out.

**Query:** `?page=1&limit=10&classId=...&subjectId=...`

**Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "_id": "64qp1...",
      "title": "Unit Test 1",
      "classId": { "_id": "...", "name": "Class 7", "grade": 7 },
      "subjectId": { "_id": "...", "name": "Mathematics", "code": "..." },
      "totalMarks": 18,
      "createdAt": "2026-10-10T09:00:00.000Z",
      "...": "..."
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 3, "totalPages": 1 }
}
```

`pagination` is at the top level, next to `data`.

---

#### GET `/:paperId/preview`

The paper with its class, subject and chapters populated, plus `questions` (the full question objects). Papers made with the paper editor also return `items` (the teacher's edited paper, in print order) and `header`.

**Params:** `paperId` · **Access:** the paper's owner or a SuperAdmin — another teacher's paper is a `404`

**Response (200):** `{ "success": true, "data": { "_id": "64qp1...", "title": "Unit Test 1", "questions": [ { "questionText": "...", "options": ["..."], "correctAnswer": "...", "difficulty": "Easy", "...": "..." } ], "...": "..." } }`

**Errors:** 404 (`NOT_FOUND`)

---

#### GET `/:paperId/pdf`

Download the paper as an A4 PDF (with the answer key when `includeAnswerKey` is on; written questions carry their model solution and value points in the key).

**Params:** `paperId` · **Access:** the paper's owner or a SuperAdmin

**Response:** PDF binary (`application/pdf`), `Content-Disposition: attachment; filename="question-paper-<paperId>.pdf"`

**Errors:** 404 (`NOT_FOUND`), 500 (`PDF_GENERATION_FAILED`)

---

#### PUT `/:paperId` — Save the Teacher's Edited Paper

Owner or SuperAdmin. The paper editor autosaves here. The body replaces the paper's header and question list; the server recomputes `totalMarks` and `questionIds` from `items` (always omitting a `questionId` whose `source` is `own`, and keeping only practice-bank questions in `questionIds`).

**Request:**
```json
{
  "title": "Unit Test 1",
  "examName": "Half-Yearly",
  "duration": 90,
  "instructions": ["All questions are compulsory."],
  "header": { "session": "2026-27", "classSection": "10-B", "examDate": "19 Oct 2026", "autoInstructions": true },
  "items": [
    {
      "source": "bank",
      "questionId": "64q1a2b3c4d5e6f7a8b9c0d1",
      "type": "mcq",
      "text": "The SI unit of force is",
      "options": ["newton", "joule", "watt", "pascal"],
      "answer": "newton",
      "marks": 1
    },
    {
      "source": "bank",
      "questionId": "64q2a2b3c4d5e6f7a8b9c0d2",
      "type": "long5",
      "text": "Explain the working of an electric motor.",
      "answer": "The working principle ... (model solution)",
      "markingScheme": [{ "point": "Diagram of the motor", "marks": 1 }, { "point": "Explanation of the split ring", "marks": 2 }],
      "marks": 5
    }
  ]
}
```

Item rules: `questionId` is required for `source: "bank"` items (for written types it points at `paperquestions`) and must not be sent for `source: "own"`; `text` up to 3000 chars; `options` 2–6 for `mcq` and `assertion`, **exactly none** for other types; `answer` up to 3000 chars; `markingScheme` up to 12 rows (`{ point, marks }`, marks 0.5–10 in half-mark steps); `parts` (case-based only) 1–5 rows (`{ text, marks, answer, markingScheme }`); `marks` 1–10; 1–100 items.

**Response (200):** `"message": "Paper saved"`, `data` is the saved paper.

**Errors:** 404 (`NOT_FOUND`: no such paper, or not yours), 400 (validation)

---

#### DELETE `/:paperId`

Delete one of your own papers (it is hidden, not erased).

**Params:** `paperId`

**Response (200):**
```json
{
  "success": true,
  "message": "Question paper deleted successfully"
}
```

**Errors:** 404 (`NOT_FOUND`: no such paper, or not yours)

---

### 13. School & Sections

Base: `/api/v1/school/` and `/api/v1/sections/`

**Auth:** reads need a signed-in user; creating and changing schools and sections needs the Principal role. A principal updates only their own school and creates, updates and deletes sections only in it; a principal with no school linked gets `403` with `code: "NO_SCHOOL"` on those routes. A SuperAdmin has no limit.

---

#### POST `/school` — Create School

**Request:**
```json
{
  "schoolName": "Springfield Academy",
  "schoolCode": "SPR001",
  "schoolBoard": "CBSE",
  "schoolAddress": "123 Main Street",
  "schoolPhone": "+91 98765 43210",
  "schoolEmail": "office@example.com",
  "schoolWebsite": "https://example.com"
}
```

`schoolName`, `schoolCode` (unique), `schoolBoard` and `schoolAddress` are required.

**Response (201):**
```json
{
  "success": true,
  "message": "School created successfully",
  "data": {
    "_id": "64sch1a2b3c4d5e6f7a8b9c0",
    "schoolName": "Springfield Academy",
    "schoolCode": "SPR001",
    "board": "CBSE",
    "address": "123 Main Street",
    "phone": "+91 98765 43210",
    "email": "office@example.com",
    "website": "https://example.com",
    "kind": "school",
    "createdAt": "2026-10-10T09:00:00.000Z"
  }
}
```

`kind` is `school`, or `independent` for the private school created for a self-signed-up teacher's first class link.

**Errors:** 400 (`MISSING_FIELDS`), 409 (`DUPLICATE_CODE`)

---

#### GET `/school` — List Schools

**Query:** `?page=1&limit=20` (`limit` max 100)

A SuperAdmin sees every school; anyone else sees only their own school (an empty list when none is linked).

**Response (200):**
```json
{
  "success": true,
  "message": "Schools fetched successfully",
  "data": {
    "schools": [ { "_id": "64sch1...", "schoolName": "Springfield Academy", "schoolCode": "SPR001", "...": "..." } ],
    "pagination": { "page": 1, "limit": 20, "total": 1, "totalPages": 1 }
  }
}
```

---

#### GET `/school/:id` — Get School

**Params:** `id`

**Response (200):** `message` "School fetched successfully", `data` is the school (same fields as above, plus `currentAcademicYear` and `mediums` once set).

A SuperAdmin may read any school; everyone else only their own.

**Errors:** 404 (`SCHOOL_NOT_FOUND`: no such school, or not yours)

---

#### PUT `/school/:id` — Update School

`schoolName` and `schoolCode` are required. The letterhead fields `schoolAddress`, `schoolBoard`, `schoolPhone`, `schoolEmail` and `schoolWebsite` are optional: only the ones sent change, and address and board cannot be blanked.

**Request:**
```json
{
  "schoolName": "Springfield Academy",
  "schoolCode": "SPR002",
  "schoolAddress": "123 Main Street"
}
```

**Response (200):** `message` "School updated successfully", `data` is the updated school.

**Errors:** 400 (`MISSING_FIELDS`), 403 (`NOT_YOUR_SCHOOL`: a principal editing another school; `NO_SCHOOL`), 404 (`SCHOOL_NOT_FOUND`), 409 (`DUPLICATE_CODE`)

There is no endpoint to delete a school.

---

#### PATCH `/school/:id/academic` — Set Academic Year and Medium

Set the year the School Ops screens open on, and the medium(s) of instruction. Principal (own school) or SuperAdmin.

**Request:**
```json
{
  "currentAcademicYear": "2026-27",
  "mediums": ["English", "Hindi"]
}
```

Both fields are optional but at least one is required. `currentAcademicYear: null` goes back to the calendar default (the year changes on 1 April, IST). `mediums` come from the UDISE+ list (English, Hindi, Assamese, Bengali, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil, Telugu, Urdu, Sanskrit, Other and more).

Every School Ops `academicYear` (fee structures, invoices, exam plans, timetable versions, transfer certificates and the `?academicYear=` list filters) is two consecutive years. `2026-27`, `2026–27`, `2026/27` and `2026-2027` are all accepted and stored as `2026-27`; anything else is rejected.

**Response (200):** the updated school.

**Errors:** 400 (`BAD_ACADEMIC_YEAR`, `BAD_MEDIUM`, `MISSING_FIELDS`), 403 (`NOT_YOUR_SCHOOL`), 404 (`SCHOOL_NOT_FOUND`)

---

#### POST `/sections` — Create Section

**Request:**
```json
{
  "schoolId": "64sch1a2b3c4d5e6f7a8b9c0",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "name": "a"
}
```

The name is stored in capitals, and `displayName` is "`<class name>`-`<NAME>`". For a principal, `schoolId` is always their own school, whatever is sent.

**Response (201):**
```json
{
  "success": true,
  "message": "Section created successfully",
  "data": {
    "_id": "64sc1a2b3c4d5e6f7a8b9c0d",
    "schoolId": "64sch1...",
    "classId": "64f1...",
    "name": "A",
    "displayName": "Class 7-A",
    "maxStrength": 40,
    "currentStrength": 0,
    "isActive": true,
    "createdAt": "2026-10-10T09:00:00.000Z"
  }
}
```

**Errors:** 400 (`MISSING_FIELDS`), 403 (`NO_SCHOOL`), 404 (`SCHOOL_NOT_FOUND`, `CLASS_NOT_FOUND`), 409 (`DUPLICATE_SECTION`)

---

#### POST `/sections/bulk` — Create Several Sections

**Request:**
```json
{
  "schoolId": "64sch1a2b3c4d5e6f7a8b9c0",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "sections": ["A", "B", "C"]
}
```

As with a single section, a principal's sections always go into their own school.

**Response (201):**
```json
{
  "success": true,
  "message": "Bulk sections created successfully",
  "data": {
    "created": [ { "_id": "...", "name": "B", "displayName": "Class 7-B", "...": "..." } ],
    "skipped": [ { "name": "A", "reason": "Already exists" } ],
    "failed": []
  }
}
```

---

#### GET `/sections/school/:schoolId` — List Sections

Active sections of a school, with `classId` (`name`, `grade`) and `schoolId` (`schoolName`, `schoolCode`) populated.

**Response (200):** `message` "Sections fetched successfully", `data` is an array of sections.

---

#### GET `/sections/school/:schoolId/class/:classId` — List Sections of a Class

Same as above, for one class.

---

#### GET `/sections/:sectionId` — Get Section

**Response (200):** `message` "Section fetched successfully", `data` is the section with class and school populated.

**Errors:** 404 (`SECTION_NOT_FOUND`)

---

#### PUT `/sections/:sectionId` — Update Section

**Request:** any of `name`, `isActive`, `medium` and `classTeacherId`.
```json
{ "name": "D", "isActive": true, "medium": "English", "classTeacherId": "64t1a2b3c4d5e6f7a8b9c0d1" }
```

A new name also updates `displayName`. `medium` is one of the UDISE+ mediums or `null` (not set). `classTeacherId` must be a Teacher or Principal of the same school, or `null` to clear it.

**Who writes a section's attendance and marks:** the Principal and the section's class teacher always can. Once a class teacher is set, only they (or the Principal) mark the day's attendance. Period attendance is also open to teachers in the section's published timetable and to that day's substitute. Marks for a subject are also open to the teacher timetabled for that subject in the section. A section with no class teacher and nothing timetabled stays open to every teacher of the school. Anyone else gets `403` with `code: "NOT_SECTION_TEACHER"` and a message naming who can.

**Response (200):** `message` "Section updated successfully", `data` is the updated section.

**Errors:** 400 (`BAD_MEDIUM`, `NOT_A_SCHOOL_TEACHER`), 403 (`NO_SCHOOL`), 404 (`SECTION_NOT_FOUND`: no such section, or, for a principal, a section in another school), 409 (`DUPLICATE_SECTION`)

---

#### DELETE `/sections/:sectionId` — Delete Section

Soft delete: sets `isActive` to `false`.

**Response (200):** `message` "Section deleted (soft delete)", `data` is the section.

**Errors:** 403 (`NO_SCHOOL`), 404 (`SECTION_NOT_FOUND`: no such section, or, for a principal, a section in another school)

---

### 14. AI Assistant

Base: `/api/v1/ai-assistant/`

**Auth:** Teacher/Admin role required.

**Daily limit:** `POST /`, `POST /continue` and `POST /stream` count against a per-teacher daily limit (SuperAdmin is exempt). Responses carry `X-Daily-Limit` and `X-Daily-Remaining` headers; past the limit the call fails with `429` and `{ "success": false, "code": "AI_DAILY_LIMIT", "message": "..." }`. Daily limits reset at midnight IST. Counters live in Redis when the Backend has one configured, otherwise in process memory (per instance).

---

#### POST `/` — Generate Content

Generate teaching content via the AI Service.

**Request:** `prompt` is required; the rest are optional.
```json
{
  "prompt": "Create a worksheet on fractions for Class 7",
  "responses": {},
  "sessionId": "optional-session-id",
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subjectId": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapterId": "64c1a2b3c4d5e6f7a8b9c0d4"
}
```

**Response (200):** `data` is one of:

- content: `{ needsClarification: false, content, metadata, taskType, generationId }`
- a question back to the teacher: `{ needsClarification: true, sessionId, taskDetected, topicsIdentified, clarification }`
- a short reply to a message that is not a request (thanks, abuse, gibberish, off-topic): `{ needsClarification: false, replyOnly: true, messageKind }`, with the reply in `message`

**Errors:** 400 (generation failed), 429 (`AI_DAILY_LIMIT`), 502 (`AI_SERVICE_ERROR`), 503 (`AI_NOT_CONFIGURED`), 504 (`AI_TIMEOUT`)

---

#### POST `/continue` — Continue Clarification

Answer the clarification questions of an earlier call.

**Request:** `sessionId` is required; `responses`, `classId`, `subjectId` and `chapterId` are optional.

**Response (200):** content or a further clarification, as for `POST /`.

---

#### POST `/stream` — Streamed Generation

Same body as `POST /`. The response is a Server-Sent Events stream passed through from the AI Service.

---

#### GET `/classes` — Get Teacher's Classes

**Response (200):** `data` is `{ classes: [{ class_id, class_name, subject_id, subject_name }] }`.

---

#### GET `/tasks` — Available AI Tasks

**Response (200):** `data` is `{ tasks: [{ id, name, description, icon }] }` (`quiz`, `paper`, `assignment`, `notes`, `worksheet`).

---

#### GET `/health` — AI Assistant Health Check

**Response (200):** `data` is `{ "status": "healthy", "agent": "education_ai_agent" }`, or `{ status: "unhealthy" | "unavailable", message }`.

---

#### GET `/export/:generationId` — Download as PDF

A PDF of one of your own generations.

**Errors:** 403 (`ACCESS_DENIED`), 404 (`GENERATION_NOT_FOUND`)

---

#### Conversations (chat history)

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/conversations` | `{ title? }` (default "New Chat") | `{ conversation }` |
| GET | `/conversations?limit=50` | query | `{ conversations }` |
| GET | `/conversations/:conversationId/messages` | none | `{ messages }` |
| POST | `/conversations/:conversationId/messages` | `{ role, content }` | `{ message }` |
| DELETE | `/conversations/:conversationId` | none | none |

---

### 15. Supporting

Base: `/api/v1/` (routes mounted at `/feedback`, `/logs` and `/stats`; the leaderboard is in [Gamification](#8-gamification), admin metrics in [Admin Metrics](#19-admin-metrics))

---

#### POST `/feedback`

Submit feedback from the public `/feedback` page or from inside the app. No sign-in needed; when a valid token is sent, the message is linked to that account.

**Rate limit:** 10 per hour per signed-in user, 5 per hour per IP address for guests (a whole class on one school network shares an IP).

**Request:**
```json
{
  "name": "Riya",
  "email": "user@example.com",
  "feedback": "The quiz timer resets on page reload",
  "source": "in_app",
  "category": "app_problem",
  "context": {
    "path": "/quizzes",
    "questionId": "",
    "sessionId": "",
    "version": "",
    "device": "Android Chrome 126, 390x844",
    "error": ""
  },
  "replyNumber": "9876543210"
}
```

`name` and `feedback` are required. `source` is `public_link` (default), `in_app` or `question_report`. `category` is optional: `wrong_question`, `app_problem`, `hard_to_understand` or `idea`. `context` is optional; every value is a short string, `device` is a summary rather than a raw user agent, and `error` is a message only, never a stack trace. `replyNumber` is an optional 10-digit mobile number so the team can reply; it is stored for Teacher and Principal accounts only and ignored for others (`400 INVALID_PHONE` if it is malformed). The form also has a hidden `website` field: a request that fills it in is answered with success but not saved.

**Response (200):**
```json
{
  "success": true,
  "message": "Feedback submitted successfully."
}
```

**Errors:** 400 (missing `name` or `feedback`), 429 (too many submissions)

---

#### GET `/feedback/admin`

The feedback inbox, newest first.

**Auth:** SuperAdmin.

**Query:** `?status=new&source=in_app&category=idea&page=1&limit=20` (`status`, `source` and `category` accept `all`; `limit` max 100)

**Response (200):**
```json
{
  "success": true,
  "message": "Feedback fetched",
  "data": {
    "items": [
      {
        "_id": "6705e1a2b3c4d5e6f7a8b9c0",
        "name": "Riya",
        "email": "user@example.com",
        "message": "The quiz timer resets on page reload",
        "source": "in_app",
        "status": "new",
        "category": "app_problem",
        "context": { "path": "/quizzes", "questionId": "", "sessionId": "", "version": "", "device": "Android Chrome 126, 390x844", "error": "" },
        "userId": { "_id": "...", "email": "user@example.com", "accountType": "Student" },
        "createdAt": "2026-10-10T09:00:00.000Z"
      }
    ],
    "counts": { "new": 3, "in_progress": 1, "resolved": 10, "archived": 2 },
    "pagination": { "page": 1, "limit": 20, "total": 16, "pages": 1 }
  }
}
```

---

#### PATCH `/feedback/admin/:id`

Triage one message.

**Auth:** SuperAdmin.

**Request:**
```json
{ "status": "resolved", "adminNote": "Fixed in the latest release" }
```

`status` is `new`, `in_progress`, `resolved` or `archived`. Both fields are optional.

With `status: "resolved"` you may add `notify: { message?, link? }` (message ≤ 300 characters, link an in-app path). The reporter gets one `feedback_resolved` notification, at most once per report; the response includes `notified`. Errors: `NOTIFY_NEEDS_RESOLVED`, `MESSAGE_TOO_LONG`, `INVALID_LINK`.

**Response (200):** `message` "Feedback updated", `data` is the updated message.

**Errors:** 400 (`Invalid feedback id`, `Invalid status`), 404 (not found)

---

#### DELETE `/feedback/admin/:id`

Permanently delete one message.

**Auth:** SuperAdmin.

**Errors:** 400 (bad id), 404 (not found)

---

#### GET `/logs`

Stored API request logs, newest first.

**Auth:** SuperAdmin.

**Query:** all optional: `userId`, `sessionId`, `endpoint` (matches part of the path), `method`, `startDate`, `endDate`, `hasError=true`, `minProcessingTime`, `page` (default 1), `limit` (default 50)

**Response (200):**
```json
{
  "success": true,
  "data": {
    "logs": [ "...log entries..." ],
    "pagination": { "currentPage": 1, "totalPages": 8, "totalItems": 391, "itemsPerPage": 50 }
  }
}
```

---

#### GET `/logs/stats`

**Auth:** SuperAdmin.

**Response (200):**
```json
{
  "success": true,
  "data": { "totalRequests": 391, "avgProcessingTime": 84.2, "maxProcessingTime": 2310, "errorCount": 7 }
}
```

---

#### DELETE `/logs`

Delete every stored API log.

**Auth:** SuperAdmin.

**Response (200):**
```json
{
  "success": true,
  "message": "All logs deleted",
  "data": { "deletedCount": 391 }
}
```

---

#### GET `/stats/public`

Platform totals for the landing page. No auth.

**Response (200):**
```json
{
  "success": true,
  "message": "Public stats fetched",
  "data": {
    "totalStudents": 1234,
    "totalSessions": 5678,
    "totalQuestionsAnswered": 91011
  }
}
```

Example values. `totalStudents` counts student and teacher accounts.

---

### 16. Inline Feedback

Base: `/api/v1/inline-feedback/`

---

#### POST `/`

A thumbs up or down on one feature. Signed in. One reaction is kept per user and feature; a new one replaces it.

**Request:**
```json
{
  "feature": "question_explanation",
  "reaction": "positive",
  "context": { "questionId": "64f1..." }
}
```

`feature` is `question_explanation`, `performance_graph`, `daily_challenge`, `ai_assistant` or `achievement`; `reaction` is `positive` or `negative`; `context` is optional.

**Response (201):** `message` "Feedback recorded", `data` is `{ id }`.

**Errors:** 400, 429 (10 per minute)

---

#### GET `/sentiment/:feature`

One feature's totals. Teacher or Principal. `data` is `{ feature, total, positive, negative, positivePct }`.

---

#### GET `/sentiment`

Every feature's totals. SuperAdmin. `data` is an array of the same items.

---

### 17. Behavioral Prompt

Base: `/api/v1/behavioral-prompt/` — signed in.

---

#### GET `/check`

Should the app ask this user how things are going?

**Response (200):**
```json
{
  "success": true,
  "message": null,
  "data": { "shouldPrompt": true, "signalScore": 60, "reason": "accuracy_drop" }
}
```

`signalScore` is 0–100. `reason` is `multiple_signals`, `accuracy_drop`, `engagement_change`, `cooldown`, `error` or `null`.

---

#### POST `/dismiss`

Record that the prompt was dismissed. No body. **Response (200):** `message` "Prompt dismissed".

---

#### GET `/trend/:userId`

`data` is `{ trend: "declining" | "stable" | "improving", signalScore }`. Own data only (SuperAdmin may read any).

---

### 18. Suggestions / Feature Requests

Base: `/api/v1/suggestions/` — signed in.

Status is `under_review` (new), `planned`, `in_progress`, `shipped` or `declined`.

---

#### POST `/`

Submit a request. `title` (up to 120 characters), `description` (up to 2000) and `category` (`bug`, `feature` or `improvement`) are required.

```json
{ "title": "Dark mode", "description": "Add a dark mode toggle", "category": "feature" }
```

**Response (201):** `message` "Suggestion submitted", `data` is `{ id }`.

---

#### POST `/:id/upvote`

Toggle your upvote. `data.upvoted` says whether it is now on.

---

#### GET `/`

**Query:** `?status=planned&category=feature&page=1&limit=20` (`limit` max 50; a SuperAdmin may add `includeHidden=true`)

**Response (200):** `data` is `{ items, total, page, totalPages }`; each item carries `upvotedByMe`.

---

#### GET `/mine`

Your own suggestions, paginated (`page`, `limit`), in the same shape.

---

#### Other routes

| Method | Route | Access | Notes |
|--------|-------|--------|-------|
| GET | `/recently-shipped?days=30` | Signed in | Shipped items, with `upvotedByMe` and `submittedByMe` |
| GET | `/user-impact` | Signed in | `{ suggestionsShipped, upvotesShipped }` |
| PUT | `/:id/respond` | SuperAdmin | `{ status, response? }` |
| PUT | `/:id/hide`, `/:id/unhide` | SuperAdmin | Hide or restore a suggestion |

---

### 19. Admin Metrics

Base: `/api/v1/admin/metrics/`

All endpoints require **SuperAdmin** role.

---

Every response uses the standard envelope; the fields below are inside `data`.

#### GET `/overview`

Platform totals: `totalUsers`, `totalStudents`, `totalTeachers`, `totalSessions`, `totalQuestionsAnswered`, `totalQuestions`, `totalChapters`, `chaptersWithQuestions`, `contentCoveragePct`, `totalSchools`, `demoSchools`.

---

#### GET `/users`

**Query:** `?from=&to=&days=` (optional date range). Returns `byRole[{ role, count }]`, `status{ active, inactive, approved, pending }`, `range{ from, to }`, `signupsByDay[]` and `studentsPerSchool[]`.

---

#### GET `/new-users`

**Query:** `?page=1&limit=15&role=&search=`. Returns `{ users[], total, page, pages, limit }`; each user carries `sessions`, `answers`, `lastActiveAt`, `daysSinceActive` and `state` (`new`, `stalled`, `blocked`, `active`, `cooling`, `dormant`).

---

#### GET `/users/:id/detail`

One user's `profile`, `funnel`, `activity`, `streak`, `mastery`, `weakTopics`, `quizzes`, daily challenge figures and related data.

---

#### PATCH `/users/:id/approval`

`{ approved }`. Returns `{ _id, name, email, approved, accountType }`. Errors: `400 INVALID_USER_ID`, `404 USER_NOT_FOUND`.

---

#### GET `/content`

**Query:** `?classId=&subjectId=`. Returns `filtered`, `counts{ classes, subjects, chapters, topics }`, `coverage{ chaptersWithQuestions, totalChapters, chaptersWithoutQuestions, coveragePct }`, `coverageByClass[]`, `questionBank[]` (by type and difficulty) and `totalQuestions`.

---

#### GET `/engagement`

**Query:** `?from=&to=&days=&classId=&subjectId=`. Returns `filtered`, `range`, `sessionsByDay[]`, `answersByDay[]`, `activeLearners{ dau, wau, mau }`, `accuracy`, `masteryDistribution[]`, `streaks`, `dailyChallenge`, `quizzes` and `feedback{ sentiment, avgNps, npsResponses }`.

---

#### GET `/feedback-insights`

**Query:** `?from=&to=&days=`. Returns `featureSentiment`, `suggestionPipeline[]`, `suggestionCategories[]`, `npsTrend`, `recentComments[]` and `mostUpvoted[]`.

---

#### GET `/question-jobs` and retries

`GET /question-jobs` returns `byStatus{ processing, completed, failed }`, `total`, `failureRatePct` and `recentFailures[]` (up to 25, each with `_id`, `chapterName`, `questionType`, `difficulty`, `errorMessage`, `failedAttempts`, `updatedAt`). `POST /question-jobs/:id/retry` retries one job (`409 JOB_NOT_RETRYABLE`); `POST /question-jobs/retry-failed` with `{ limit }` returns `{ started, skipped, remainingFailed }`.

---

### 20. AI System (LLM)

Base: `/api/v1/admin/system/llm/`

All endpoints require **SuperAdmin** role. They back the **AI System** tab in `/admin` and proxy the AI Service's `/v1/admin/llm/*` (§7 of the AI Service API) with `x-api-key`. Unlike other AI proxies, the AI Service's `400` / `409` / `503` / `504` are passed through as-is instead of being mapped to `502`.

Switching takes effect **instantly for every AI feature** — no restart or redeploy; requests already running finish on the old model. API keys stay in the AI Service's environment; a provider can only be used if its key is set there. The env default (`LLM_PROVIDER` + that provider's model variable) is used whenever no choice has been saved.

---

#### GET `/status`

The live provider/model and where it came from.

**Response (200):**
```json
{
  "success": true,
  "message": "LLM status fetched",
  "data": {
    "provider": "openrouter",
    "model": "openai/gpt-4o-mini",
    "source": "database",
    "updated_by": "admin@example.com",
    "updated_at": "2026-10-02T09:30:00Z",
    "previous": { "provider": "openrouter", "model": "meta-llama/llama-3.3-70b-instruct:free" },
    "saved_choice_error": null,
    "env_default": { "provider": "openrouter", "model": "meta-llama/llama-3.3-70b-instruct:free" },
    "recent_changes": [
      { "action": "activate", "from": { "...": "..." }, "to": { "...": "..." }, "requested_by": "admin@example.com", "at": "2026-10-02T09:30:00Z" }
    ],
    "providers": [
      { "name": "openrouter", "key_configured": true, "configured_model": "meta-llama/llama-3.3-70b-instruct:free" },
      { "name": "gemini", "key_configured": false, "configured_model": null }
    ]
  }
}
```

`source` is `database` (chosen in the admin panel) or `env` (env default). `saved_choice_error` is set when a saved choice could not start (e.g. its key was removed), so the env default is live. Key values are never returned. Also includes `settings_scope`, `started_at`, `commit` and `error` (see `LlmStatus` in shared contracts).

---

#### GET `/models`

Model suggestions for a provider.

**Query:** `provider` (`openrouter` | `gemini` | `openai` | `anthropic`), `freeOnly` (`true` default; OpenRouter only)

**Response (200):** `data` = `{ provider, source: "live" | "curated", models: [{ id, name, context_length, free }], error }`. Live listings are cached for 10 minutes; a curated list is returned when the key is missing or the listing fails.

---

#### POST `/test`

Runs three checks (plain reply, JSON reply, MCQ question-schema reply) against a model. **Never changes anything.** An empty body tests the live model.

**Rate limit:** 10 per minute.

**Request:**
```json
{ "provider": "openrouter", "model": "openai/gpt-4o-mini" }
```

**Response (200):**
```json
{
  "success": true,
  "message": "All LLM checks passed",
  "data": {
    "ok": true,
    "provider": "openrouter",
    "model": "openai/gpt-4o-mini",
    "total_ms": 6120,
    "checks": [
      { "name": "plain", "ok": true, "latency_ms": 1300, "sample": "..." },
      { "name": "json", "ok": true, "latency_ms": 1900, "sample": "..." },
      { "name": "question", "ok": true, "latency_ms": 2900, "sample": "..." }
    ]
  }
}
```

**Errors:** `400` unknown provider or its key is not configured · `504` the checks took longer than the AI Service's cap (`LLM_TEST_TIMEOUT`, 90 s).

---

#### POST `/active`

Makes `provider` + `model` the live model for every AI feature. The AI Service re-runs the three checks first and switches **only if all pass**; the choice is then saved and swapped in memory. The SuperAdmin's email is recorded as `requested_by`.

**Rate limit:** 5 per 10 minutes (shared with `/reset`).

**Request:**
```json
{ "provider": "openrouter", "model": "openai/gpt-4o-mini" }
```

**Response (200):** `data` = `{ activated, changed, test, status, error? }`. `activated: false` means the checks failed and **nothing changed** (`test` holds the failing checks); `changed: false` with `activated: true` means that model was already live.

**Errors:** `400` unknown provider or key not configured · `409` another switch is already running · `503` the choice could not be saved (not switched) · `504` timed out (not switched).

---

#### POST `/reset`

Deletes the saved choice and goes back to the env default.

**Rate limit:** 5 per 10 minutes (shared with `/active`).

**Response (200):** `data` = `{ activated, changed, test: null, status }`. Features that have their own model keep it.

**Errors:** `409` a switch is already running · `503` the saved choice could not be cleared.

---

#### POST `/features/:feature`

Gives one AI feature its own model and/or temperature ("Model per feature" in the AI System tab). `:feature` is one of `ingestion`, `questions`, `assistant_chat`, `assistant_content`, `insights`. Send `provider` + `model` together, or only a `temperature` (0–2) to stay on the live model. The AI Service runs the three checks on exactly that combination and saves it only if all pass.

**Rate limit:** 20 per 10 minutes (shared with `/features/:feature/reset`).

**Request:**
```json
{ "provider": "openrouter", "model": "openai/gpt-4o-mini", "temperature": 0.4 }
```

**Response (200):** `data` = `{ activated, changed, test, status, feature }` (`LlmFeatureSwitchResult`), where `feature` is what that feature runs now. `GET /status` also lists every feature under `features`.

**Errors:** `400` bad combination, unknown provider or key not configured · `404` unknown feature · `409` a switch is already running · `503` the choice could not be saved.

---

#### POST `/features/:feature/reset`

Deletes the feature's own choice; it follows the live model again at the provider's default temperature.

**Response (200):** `data` = `LlmFeatureSwitchResult`.

`POST /test` also accepts `temperature` and `feature` (with `feature` and no model, it tests what that feature runs now).

---

### 21. Challenges

Base: `/api/v1/challenges/`

"Challenge a friend": a student turns a finished practice session into a link (`{FRONTEND_URL}/c/CODE`). Friends play the same questions **without logging in**, see who won, and sign in to see the answers. A guest's play can be claimed after signup, which credits the challenge owner as the new account's inviter ([Referral rewards](#referral-rewards--how-they-work)). Challenge answers count towards the referral gift. Shapes: `ChallengeSummary`, `PublicChallenge`, `ChallengeAttemptResult`, `ChallengeClaimResult`, `ChallengeReview`, `MyChallenge`, `ChallengeGiftStatus` in shared contracts.

| Endpoint | Auth | Rate limit |
|----------|------|------------|
| `POST /` | Required | Global only |
| `GET /mine` | Required | Global only |
| `GET /:code` | Optional | 120 per 10 min |
| `POST /:code/attempts` | Optional | 20 per 10 min |
| `POST /attempts/:attemptId/claim` | Required | Global only |
| `GET /:code/review` | Required | Global only |

---

#### POST `/`

Create a challenge from one of your finished practice sessions. Uses the session's first multiple-choice answers (up to 10). Calling it again for the same session returns the same challenge.

**Request:**
```json
{
  "sessionId": "6704b1a2b3c4d5e6f7a8b9c0"
}
```

**Response (201):**
```json
{
  "success": true,
  "message": "Challenge ready to share",
  "data": {
    "code": "M4RT9K",
    "url": "https://askaide.in/c/M4RT9K",
    "ownerName": "Aarav",
    "ownerScore": 7,
    "total": 10,
    "className": "10th",
    "classLabel": "Class 10",
    "subjectName": "Science",
    "chapterName": "Chemical Reactions and Equations",
    "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
    "subjectId": "64f1a2b3c4d5e6f7a8b9c0d3",
    "chapterId": "64f1a2b3c4d5e6f7a8b9c0d5",
    "attemptsCount": 0,
    "shareText": "Maine Science ... me 7/10 score kiya 🔥 Tum beat kar sakte ho? ... 👉 https://askaide.in/c/M4RT9K"
  }
}
```

**Errors:** 400 (`INVALID_SESSION`, `NOT_ENOUGH_QUESTIONS` — fewer than 3 multiple-choice answers in the session), 403 (`UNAUTHORIZED` — not your session), 404 (`SESSION_NOT_FOUND`)

---

#### GET `/mine`

Challenges the signed-in student has sent, each with its best players.

**Response (200):** `data` = array of `ChallengeSummary` fields plus `createdAt` and `players: [{ name, score }]` (best 5).

---

#### GET `/:code`

Public play payload. Questions come **without answers**. Works with or without a token; with a token, `isOwner` and `myAttempt` reflect the signed-in user.

**Response (200):**
```json
{
  "success": true,
  "message": "Challenge fetched",
  "data": {
    "code": "M4RT9K",
    "ownerName": "Aarav",
    "ownerScore": 7,
    "total": 10,
    "subjectName": "Science",
    "chapterName": "Chemical Reactions and Equations",
    "...": "other ChallengeSummary fields",
    "isOwner": false,
    "myAttempt": null,
    "questions": [
      { "_id": "64q1...", "questionText": "Which of these is a combination reaction?", "options": ["...", "...", "...", "..."] }
    ],
    "leaderboard": [
      { "name": "Aarav", "score": 7, "isOwner": true, "isMe": false },
      { "name": "Kabir", "score": 8, "isOwner": false, "isMe": false }
    ]
  }
}
```

`myAttempt` is `{ score, outcome }` once the signed-in user has played. `leaderboard` is the top 5.

**Errors:** 404 (`CHALLENGE_NOT_FOUND`), 429 (too many requests)

---

#### POST `/:code/attempts`

Play a challenge. No login needed; the answers are scored on the server.

**Request:**
```json
{
  "name": "Kabir",
  "answers": [
    { "questionId": "64q1a2b3c4d5e6f7a8b9c0d1", "selected": "2Mg + O₂ → 2MgO" }
  ]
}
```

`name` (optional, max 60 characters) is used for guests; signed-in players appear under their first name. `answers` holds up to 20 items; `selected` may be `null` for a skipped question.

**Response (201):**
```json
{
  "success": true,
  "message": "Attempt scored",
  "data": {
    "attemptId": "6705c1a2b3c4d5e6f7a8b9c0",
    "code": "M4RT9K",
    "score": 8,
    "total": 10,
    "ownerName": "Aarav",
    "ownerScore": 7,
    "outcome": "won",
    "rank": 1,
    "players": 2,
    "claimToken": "9f2c...48 hex characters...",
    "gift": null
  }
}
```

- `outcome` is from the player's side: `won`, `lost` or `tie`. `rank` is 1-based with the owner included; `players` = owner + attempts.
- **Guests** get a single-use `claimToken` (48 hex characters) to claim the play after signing up. Signed-in players get `claimToken: null`; their play is linked to the account straight away.
- A signed-in player who already played gets their **first** result back with `alreadyPlayed: true`.
- `gift` (`ChallengeGiftStatus`) appears for signed-in players who were referred: `{ from, unlocked, justUnlocked, answered, goal }`, where `answered` counts practice and challenge answers (capped at `goal`, 3). A play can unlock the gift on the spot (`justUnlocked: true`).
- The owner gets a `challenge_played` notification.

**Errors:** 400 (`OWN_CHALLENGE` — the owner can't play their own challenge; validation), 404 (`CHALLENGE_NOT_FOUND`), 429 (too many attempts)

---

#### POST `/attempts/:attemptId/claim`

Link a guest's play to the account they just signed up or logged in with. If the account is new, the challenge owner is credited as its inviter, and the play's answers count towards the referral gift.

**Request:**
```json
{
  "claimToken": "9f2c...48 hex characters..."
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Attempt saved to your account",
  "data": {
    "code": "M4RT9K",
    "claimed": true,
    "referral": { "attributed": true, "referrerName": "Aarav" },
    "gift": { "from": "Aarav", "unlocked": false, "justUnlocked": false, "answered": 2, "goal": 3 }
  }
}
```

`claimed: false` (without `referral`/`gift`) when the owner claims their own play or the account already played this challenge (the first score is kept). Claiming again with the same account returns `claimed: true`. `gift` is `null` when nobody referred the player. Use `code` to open the results page.

**Errors:** 400 (`INVALID_ATTEMPT`), 403 (`INVALID_CLAIM_TOKEN`), 404 (`ATTEMPT_NOT_FOUND`, `CHALLENGE_NOT_FOUND`), 409 (`ALREADY_CLAIMED` — linked to another account)

---

#### GET `/:code/review`

Results page: every question with the correct answer, explanation and the caller's choice, plus the scoreboard. Only for the owner or someone who has played (and, for guests, claimed) the challenge.

**Response (200):**
```json
{
  "success": true,
  "message": "Challenge results fetched",
  "data": {
    "code": "M4RT9K",
    "...": "other ChallengeSummary fields",
    "isOwner": false,
    "myScore": 8,
    "outcome": "won",
    "questions": [
      {
        "_id": "64q1...",
        "questionText": "Which of these is a combination reaction?",
        "options": ["...", "...", "...", "..."],
        "correctAnswer": "2Mg + O₂ → 2MgO",
        "explanation": "Two reactants combine to form a single product.",
        "selected": "2Mg + O₂ → 2MgO",
        "isCorrect": true
      }
    ],
    "leaderboard": [ { "name": "Kabir", "score": 8, "isOwner": false, "isMe": true } ]
  }
}
```

`outcome` is `null` for the owner. `leaderboard` is the top 20.

**Errors:** 403 (`PLAY_FIRST`), 404 (`CHALLENGE_NOT_FOUND`)

---

### 22. Teacher Class Links

Base: `/api/v1/teacher-classes/`

A teacher creates a join link for one class + subject (+ optional section) and shares it with the class (WhatsApp, copy, or a QR code). Students who open `{FRONTEND_URL}/join/CODE` and join are linked to the teacher exactly like a school-created teacher–student link (a `TeacherStudent` row with `joinedVia` = the link), so they appear in every Teacher Dashboard view. The student's `schoolId` is left unset, so their own practice is not restricted. Shapes: `ClassLinkSummary`, `MyClassLinks`, `ClassLinkPublic`, `ClassJoinResult`, `ClassReport`, `TeacherCertificate` in shared contracts.

| Endpoint | Auth |
|----------|------|
| `POST /`, `GET /mine`, `PATCH /:id`, `GET /:id/report`, `GET /certificate` | Teacher |
| `GET /join/:code` | Public (120 per 10 min) |
| `POST /join/:code` | Any signed-in user; only students can join |

---

#### POST `/`

Create a class link, or get the active one that already exists for the same class, subject and section. A teacher who has no school yet gets a private independent school set up first.

**Request:**
```json
{
  "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subjectId": "64f1a2b3c4d5e6f7a8b9c0d3",
  "sectionName": "B",
  "expectedStudents": 35
}
```

`sectionName` (max 20 characters) and `expectedStudents` (1–300) are optional.

**Response (201):**
```json
{
  "success": true,
  "message": "Class link ready",
  "data": {
    "code": "P8HV3D",
    "url": "https://askaide.in/join/P8HV3D",
    "label": "Class 10 · Science · B",
    "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
    "subjectId": "64f1a2b3c4d5e6f7a8b9c0d3",
    "className": "10th",
    "subjectName": "Science",
    "sectionName": "B",
    "shareText": "..."
  }
}
```

`shareText` is a ready-to-send English + Hindi message for the class or parents' group.

**Errors:** 400 (`INVALID_CLASS`, `INVALID_SUBJECT` — the subject is not part of this class), 404 (`TEACHER_NOT_FOUND`)

---

#### GET `/mine`

The teacher's links with join and practice counts, and progress towards the class report and the Champion Teacher certificate.

**Response (200):**
```json
{
  "success": true,
  "message": "Class links fetched",
  "data": {
    "links": [
      {
        "id": "6705d1a2b3c4d5e6f7a8b9c0",
        "code": "P8HV3D",
        "label": "Class 10 · Science · B",
        "...": "other ClassLinkSummary fields",
        "active": true,
        "expectedStudents": 35,
        "joined": 18,
        "practised": 11,
        "activeThisWeek": 6,
        "reportUnlocked": true,
        "createdAt": "2026-10-10T05:00:00.000Z"
      }
    ],
    "totals": { "joined": 18, "practised": 11 },
    "milestones": [
      { "key": "class_report", "count": 10, "title": "Class progress report", "reached": true },
      { "key": "certificate", "count": 25, "title": "AskAide Champion Teacher certificate", "reached": false }
    ]
  }
}
```

`practised` counts students who joined through the link **and** answered questions after joining.

---

#### PATCH `/:id`

Turn one of your links off (close it) or back on. Closed links can't be joined.

**Request:**
```json
{ "active": false }
```

**Response (200):**
```json
{
  "success": true,
  "message": "Class link turned off",
  "data": { "id": "6705d1a2b3c4d5e6f7a8b9c0", "code": "P8HV3D", "active": false }
}
```

**Errors:** 400 (`INVALID_LINK`), 404 (`LINK_NOT_FOUND` — not found or not yours)

---

#### GET `/:id/report`

Per-student report for one link: `{ label, teacherName, generatedAt, joined, practised, students: [{ name, joinedAt, answered, accuracy, lastPractisedAt }] }`.

**Errors:** 403 (`REPORT_LOCKED` — fewer than 10 students have practised), 404 (`LINK_NOT_FOUND`)

---

#### GET `/certificate`

Champion Teacher certificate data: `{ teacherName, studentsPractised, questionsAnswered, classes, issuedAt, certificateId }`.

**Errors:** 403 (`CERTIFICATE_LOCKED` — fewer than 25 students have practised across the teacher's links)

---

#### GET `/join/:code`

Public info for the join page. No login needed.

**Response (200):**
```json
{
  "success": true,
  "message": "Class fetched",
  "data": {
    "code": "P8HV3D",
    "active": true,
    "teacherName": "Mrs. Gupta",
    "className": "10th",
    "classLabel": "Class 10",
    "subjectName": "Science",
    "sectionName": "B",
    "label": "Class 10 · Science · B",
    "schoolName": null,
    "joinedCount": 18
  }
}
```

`schoolName` is `null` for a teacher without a school. A closed link still returns, with `active: false`.

**Errors:** 404 (`LINK_NOT_FOUND`), 429 (too many requests)

---

#### POST `/join/:code`

The signed-in student joins the class. Joining twice is harmless. The teacher gets a `class_joined` notification.

**Response (200):**
```json
{
  "success": true,
  "message": "You joined the class",
  "data": {
    "code": "P8HV3D",
    "alreadyJoined": false,
    "teacherName": "Mrs. Gupta",
    "label": "Class 10 · Science · B",
    "classId": "64f1a2b3c4d5e6f7a8b9c0d2",
    "subjectId": "64f1a2b3c4d5e6f7a8b9c0d3",
    "subjectName": "Science"
  }
}
```

When `alreadyJoined` is `true` the message is "You are already in this class".

**Errors:** 403 (`ONLY_STUDENTS` — teacher, parent or other non-student accounts), 404 (`LINK_NOT_FOUND`), 410 (`LINK_INACTIVE` — the teacher closed the link)

---

### 23. Notifications

Base: `/api/v1/notifications/`

**Auth required for all endpoints** (any role). The in-app notification bell. Rows are written by the Backend when:

| `type` | When |
|--------|------|
| `challenge_played` | A friend played your challenge |
| `friend_joined` | A new account joined with your invite link or challenge |
| `gift_unlocked` | A referral gift unlocked (for the friend, and for the inviter when rewarded) |
| `gift_reminder` | Daily job: a referred friend who joined about a day ago (within the last week) still has questions left before the gift (sent once) |
| `homework_reminder` | A teacher pressed Remind on a quiz (`POST /quiz/:quizId/remind`): sent once per student per quiz |
| `badge_earned` | You earned a badge |
| `class_joined` | Students joined a teacher's class link |
| `feedback_resolved` | A problem you reported was marked resolved |
| `child_absent` / `child_absent_corrected` | A parent's child was marked absent or half-day, or that mark was later corrected. These pushes are not counted in the daily limit but still wait out quiet hours |
| `class_milestone` | Daily job: a teacher's class report or certificate unlocked (sent once) |
| `announcement` | A SuperAdmin announcement ([Announcements](#33-announcements)); `title` and `body` are the message |

Phone alerts for these events are described under [Phone push](#phone-push-web-push) below.

The daily job runs at **5 pm IST** (gift reminders and teacher class milestones); the student comeback reminder (`streak_reminder`) goes out at **7 pm IST**, only on day 1, 3 and 7 after the student's last visit. Events of the same type and target on the same IST day are grouped into one row (`count` > 1, e.g. "Kabir and 2 others played your challenge"); `title` and `body` are written from the grouped data when the list is read. One-time events never repeat. Rows are deleted 60 days after their last event. Shapes: `NotificationItem`, `NotificationList`, `NotificationReadResult` in shared contracts.

---

#### GET `/`

The signed-in user's notifications, newest first (by `lastAt`).

**Query:**

| Param | Notes |
|-------|-------|
| `before` | Optional ISO date: the `nextCursor` from the previous page |
| `limit` | Optional, 1–50, default 20 |

**Response (200):**
```json
{
  "success": true,
  "message": "Notifications fetched",
  "data": {
    "items": [
      {
        "id": "6705e1a2b3c4d5e6f7a8b9c0",
        "type": "challenge_played",
        "icon": "⚔️",
        "title": "Kabir beat your challenge! 😤",
        "body": "Kabir 8/10 · you 7/10 in Chemical Reactions and Equations",
        "link": "/c/M4RT9K/results",
        "count": 1,
        "read": false,
        "lastAt": "2026-10-10T11:20:00.000Z",
        "createdAt": "2026-10-10T11:20:00.000Z"
      }
    ],
    "hasMore": false,
    "nextCursor": null,
    "unread": 1
  }
}
```

`link` is the in-app path to open (or `null`). Pass `nextCursor` as `before` to get the next page.

**Errors:** 400 (invalid `before` or `limit`)

---

#### GET `/unread-count`

The number on the bell. The web app polls it every 60 seconds while the tab is visible.

**Response (200):**
```json
{
  "success": true,
  "message": "Unread count fetched",
  "data": { "unread": 3 }
}
```

---

#### POST `/read`

Mark notifications read, either some by id or all of them.

**Request:**
```json
{ "ids": ["6705e1a2b3c4d5e6f7a8b9c0"] }
```
or
```json
{ "all": true }
```

`ids` holds up to 100 ids. One of `ids` or `all` is required.

**Response (200):**
```json
{
  "success": true,
  "message": "Notifications marked read",
  "data": { "updated": 1, "unread": 2 }
}
```

**Errors:** 400 (neither `ids` nor `all`, or an invalid id)

---

#### Phone push (web push)

Three routes let a browser turn on phone alerts (a push notification on the lock screen) for the signed-in user. Push is off on a server until its three web push settings are set; then `GET /push/key` returns `publicKey: null` and nothing is sent. Shapes: `PushKeyResult`, `PushSubscribeRequest`, `PushUnsubscribeRequest`, `PushPayload`.

**What gets pushed.** A brand-new bell row for `challenge_played`, `friend_joined`, `gift_unlocked`, `gift_reminder`, `class_joined`, `class_milestone`, `streak_reminder` or `homework_reminder` is also pushed to the user's devices. A row folded into an existing one, or stored as already read, is not pushed again. `badge_earned` is never pushed. Each device gets at most 3 of these a day (IST) and none from 9:30 pm to 7 am IST; the bell still has them. `announcement` rows are pushed separately (see [Announcements](#33-announcements)). A device the push service reports as gone is deleted.

**Push payload** (what the service worker receives): `{ "title": "⚔️ Kabir beat your challenge! 😤", "body": "...", "link": "/c/M4RT9K/results", "tag": "challenge_played:M4RT9K" }`. `link` is the in-app page opened when the alert is tapped.

##### GET `/push/key`

The public key a browser needs to subscribe.

**Response (200):**
```json
{
  "success": true,
  "message": "Push key fetched",
  "data": { "publicKey": "<public key>" }
}
```

`publicKey` is `null` when push is off on this server.

---

##### POST `/push/subscribe`

Turn on alerts for this device. Send the browser's push subscription (`subscription.toJSON()`).

**Request:**
```json
{
  "endpoint": "https://fcm.googleapis.com/fcm/send/...",
  "keys": { "p256dh": "...", "auth": "..." }
}
```

**Response (200):**
```json
{
  "success": true,
  "message": "Alerts turned on for this device",
  "data": { "subscribed": true }
}
```

`endpoint` must be an `https` address on a known browser push service (Google, Apple, Mozilla or Microsoft), or the request fails with `400 BAD_PUSH_ENDPOINT`. Sending the same endpoint again updates it, so it is safe to repeat. A device belongs to one account: if another account turns alerts on from the same device, it moves to that account. An account keeps at most 10 devices; turning on an 11th drops the oldest.

**Errors:** 400 (`BAD_PUSH_ENDPOINT`, or a missing or invalid `keys`)

---

##### POST `/push/unsubscribe`

Turn off alerts for one of the signed-in user's devices. The web app also calls it on logout.

**Request:**
```json
{ "endpoint": "https://fcm.googleapis.com/fcm/send/..." }
```

**Response (200):**
```json
{
  "success": true,
  "message": "Alerts turned off for this device",
  "data": { "removed": true }
}
```

`removed` is `false` if that device was not registered to this account.

---

### 24. Health

Base: the server root (`http://localhost:4000/`), **not** `/api/v1`. No auth.

---

#### GET `/ping`

Liveness check. Skipped by the general rate limiter.

**Response (200):**
```json
{ "message": "Working Fine" }
```

`GET /` answers the same way for platform uptime probes, with `{ "message": "AskAide AI Backend is running" }`.

---

#### GET `/health`

Deep health check: reports whether MongoDB is connected. It goes through the general rate limiter like other routes.

**Response (200):**
```json
{
  "status": "healthy",
  "server": "ok",
  "database": "ok",
  "timestamp": "2026-06-29T12:00:00.000Z"
}
```

**Response (503):**
```json
{
  "status": "degraded",
  "server": "ok",
  "database": "disconnected",
  "timestamp": "2026-06-29T12:00:00.000Z"
}
```

`database` is `ok`, `connecting`, `disconnected` or `error`; anything but `ok` returns `503`.

---

### 25. Fees

Base: `/api/v1/fees/`

School fee collection: fee heads, structures, invoices, payments, receipts and the day book. Money in requests and responses is in **rupees** (decimal numbers); the database stores paise (`*Paise` fields). Every route needs a signed-in user. Principal routes require the Principal role, Teacher or Principal routes accept either, and a principal is limited to their own school (`principalSchoolScope`; SuperAdmin has no limit). A Teacher's collection list shows only what that teacher collected.

Payment `mode` values: `cash`, `bank-transfer`, `upi-link`, `online`.

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| POST | `/fees/heads` | Principal | `{ schoolId, name, amount, type? }` | `FeeHeadMaster` |
| GET | `/fees/heads?schoolId=` | Teacher / Principal | query (auto-scoped to own school) | `{ heads: FeeHeadMaster[] }` |
| PATCH | `/fees/heads/:id` | Principal | `{ name?, amount?, type? }`, future structures only | `FeeHeadMaster` |
| POST | `/fees/heads/:id/retire` | Principal | `{ reason }` (5–500 chars); soft delete, old structures keep working | `FeeHeadMaster` |
| POST | `/fees/structures` | Principal | `{ schoolId, academicYear, classId, name, headIds[]?, inlineHeads[]? ({ name, amount }), installments? (1–12, default 1), dueDates[]?, lateFinePerDay?, advanceDiscountPct? (0–50, default 0) }`; creates a DRAFT. `classId` is required (`400 CLASS_REQUIRED`, `404 CLASS_NOT_FOUND`) | `FeeStructure` |
| POST | `/fees/structures/:id/publish` | Principal | `{ reason? }`; DRAFT → PUBLISHED | `FeeStructure` |
| GET | `/fees/structures?schoolId=&academicYear=&status=` | Teacher / Principal | query | `{ structures: FeeStructure[] }` |
| PATCH | `/fees/structures/:id/advance-discount` | Principal | `{ advanceDiscountPct (0–50), reason }`; audited as `DISCOUNT_RULE` | `FeeStructure` |
| POST | `/fees/invoices/generate` | Teacher / Principal | `{ schoolId, structureId, studentIds[] (1–500), dueDate?, installmentNo? (default 1), allInstallments? }`. Idempotent. `allInstallments: true` bills every instalment at once, each with its own due date. The first successful generation locks the structure. `installmentNo` above the structure's instalments → `400 BAD_INSTALLMENT`; non-students or other schools → `403 NOT_YOUR_STUDENT`; students who have left (TC) → `400 STUDENT_LEFT`; a student whose section is in a different class than the structure's (or who has no section) → `400 WRONG_CLASS` (older structures with no class skip this check) | `{ invoices: FeeInvoice[], skipped: [{ studentId, reason }] }` |
| GET | `/fees/invoices?schoolId=&status=&studentId=` | Teacher / Principal | query, paginated `page` / `limit` | `{ invoices, pagination }`. Each invoice also carries `studentName`, `admissionNo` and `classSection` (blank when the student record is gone) |
| GET | `/fees/defaulters?schoolId=&academicYear=` | Teacher / Principal | query | `{ defaulters: FeeInvoice[], total }`; rows carry `studentName`, `admissionNo` and `classSection` like `/fees/invoices` |
| GET | `/fees/dues/check?schoolId=&studentId=` | Teacher / Principal | query (TC dues check) | `{ hasDues, openInvoices }` |
| PATCH | `/fees/invoices/:id/concession` | Principal | `{ concession, reason }`; audit-written | `FeeInvoice` |
| POST | `/fees/invoices/:id/cancel` | Principal | `{ reason }`; unpaid invoices only | `FeeInvoice` |
| POST | `/fees/payments` | Teacher / Principal | `{ invoiceId, amount, mode, transactionRef?, clientRequestId?, notes? }`. Cash / bank settle immediately and atomically (only if that much is still due, else `400 OVERPAYMENT`); `upi-link` / `online` go to PENDING. The same `clientRequestId`, or the same UTR on the same bill, returns `200 duplicate: true` with the first receipt. A UTR already used on another bill → `409 REF_USED_ELSEWHERE`. Another school's invoice → `403 NOT_YOUR_SCHOOL` before any write | `{ payment, invoice, duplicate }` |
| GET | `/fees/payments/pending?schoolId=` | Teacher / Principal (scoped) | query. Every pending payment of the school, oldest first, up to 200 | `{ items: FeePendingPayment[] }`: parents' UPI "I've paid" claims and office "UPI (confirm later)" receipts, to confirm or reject after checking the bank |
| POST | `/parent-dashboard/child/:childId/fees/upi-claim` | Parent | `{ utr }` (exactly 12 digits). The parent paid the school's own UPI ID and says so. Records a PENDING payment for everything due now, oldest bills first; it never counts until the office confirms it. The school comes from the child's link, never the body | `201 { claim: { _id, status: 'PENDING', amountPaise, utr, at }, duplicate }`. `400 UPI_NOT_SET`, `400 NOTHING_DUE`, `409 CLAIM_PENDING` (one open claim per child), `409 UTR_USED` (a UTR is unique per school) |
| POST | `/fees/payments/:id/reconcile` | Teacher / Principal | `{ success, gatewayRef?, reason? }`; `reason` (3–300 characters) is required when `success` is false (`400 REASON_REQUIRED`) and is shown to the parent. PENDING → SUCCESS / FAILED, claimed atomically (a retry → `400 ALREADY_SETTLED`). Money beyond the due stays in `amountPaidPaise` | `{ payment, invoice }` |
| POST | `/fees/payments/:id/refund` | Principal | `{ reason }`; writes a new REFUND row; once per payment (`400 ALREADY_REFUNDED`) | `{ refund, invoice }` |
| POST | `/fees/payments/collect` | Teacher / Principal | `{ schoolId?, studentId, invoiceIds[] \| amount, mode, transactionRef?, clientRequestId?, notes?, expectedTotalPaise?, preview? }`. One payment and one receipt for several bills (advance or multi-month). `invoiceIds` pays those bills in full; `amount` is spread oldest-first, the last bill may be part-paid; more than all open bills → `400 MORE_THAN_DUE`. When every remaining bill of a structure is paid together, its `advanceDiscountPct` comes off the bills not yet due (stored as a concession, audited). Bills change together or not at all (`409 BILLS_CHANGED`, also when the total differs from `expectedTotalPaise`). `preview: true` returns only the plan | Preview: `{ plan: { allocations[], discountPaise, totalPaise } }`. Record: `{ payment, plan, duplicate }` |
| GET | `/fees/collections?schoolId=&from=&to=&receivedBy=&page=&limit=` | Teacher / Principal (scoped) | query. IST day range, max 1 year; `limit` up to 5000 for print and export | The day book: `{ from, to, rows[], pagination, totals: { byMode, collectedPaise, refundsPaise, netPaise, receipts, pending }, byCashier[] }`. Pending UPI is listed but not counted |
| GET | `/fees/collections/export?schoolId=&from=&to=` | Principal / SuperAdmin | query. Same range rules as the day book | A `text/csv` download (UTF-8 with BOM): the fee ledger, one row per payment with date and time (IST), receipt number, status, mode, UTR, amount in rupees (refunds negative), months covered, entered by, student, admission number, class and section, and received by. File name `fee-ledger_<from>_to_<to>.csv`. The `Content-Disposition` header is exposed to the browser so the file keeps that name |
| GET | `/fees/students/:studentId/bills?schoolId=` | Teacher / Principal (scoped) | query. Open bills, oldest due first; late fines refreshed | `{ bills: (FeeInvoice & { label, structureName, installments, advanceDiscountPct })[] }` |
| GET | `/fees/receipts/:receiptNo?schoolId=` | Teacher / Principal (scoped) | `schoolId` is needed for SuperAdmin (receipt numbers are unique per school) | `{ payment, invoice, print: { docType, school, student, structure, installmentNo, amountPaise, amountWords, mode, transactionRef, receivedByName, date, balanceDuePaise, ... } }` |
| GET | `/fees/settings?schoolId=` | Teacher / Principal (scoped) | query | `FeeSettings` |
| PUT | `/fees/settings` | Principal | `{ schoolId, receiptPrefix?, upiId?, upiPayeeName?, gatewayProvider?, gatewayKeyRef?, lateFinePerDay? }` | `FeeSettings` |

Fee events are also published to webhooks as `fee.paid` (see Webhook Events in the shared contracts).

---

### 26. Attendance

Base: `/api/v1/attendance/`

Day and period registers, staff attendance and the absentee list. Dates are IST midnight; future dates are rejected, and holidays and non-working days are blocked (a Principal can override with `force`). Teachers may mark today, or a missed register up to 2 days back (`403 TOO_OLD`), and never a locked day. Settings, staff marking, regularisation and the bulk-present audit are Principal only. Marking, listing and reports accept Teacher or Principal (scoped to the school).

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| GET | `/attendance/roster?schoolId=&sectionId=` | Teacher / Principal | query. Students of the section who have not left, by name | `{ section, students: [{ _id, name, admissionNo }] }` |
| POST | `/attendance/days/mark` | Teacher / Principal | `{ schoolId, sectionId, date?, entries[{ studentId, status }], reason?, force? }`. Whole-list upsert. Entries must be this section's students, once each, and not left (`NOT_IN_SECTION`, `DUPLICATE_STUDENT`, `STUDENT_LEFT`) | `AttendanceDay` |
| GET | `/attendance/days?schoolId=&sectionId=&date=` | Teacher / Principal | query (period overlay applied) | `{ day, periods }` |
| GET | `/attendance/school-day?schoolId=&date=` | Teacher / Principal | query | `{ date, sections, totals, rows }` |
| GET | `/attendance/audit/bulk-present` | Principal | query. Proxy-marking flags | `{ flagged: [{ sectionId, streak }] }` |
| POST | `/attendance/periods/mark` | Teacher / Principal | `{ schoolId, sectionId, date?, periodNo (1–12), subjectId?, teacherId?, substitutionId?, entries[], reason? }`. Feature-flagged; same entry, working-day and lock rules as the day register | `{ dayId, period }` |
| GET | `/attendance/monthly?schoolId=&sectionId=&studentId=&year=&month=` | Teacher / Principal | query. Computed on read (half day = 0.5, leave excluded) | `{ workingDays, present, absent, half, leave, pct }` |
| GET | `/attendance/absentees?schoolId=&date=` | Teacher / Principal | query (parent-call list) | `{ date, count, absentees }` |
| GET | `/attendance/absentee-alerts?schoolId=&date=` | Teacher / Principal (scoped) | query. The day register queues one message per absent or half-day child, naming the child | `{ date, pending, summary, alerts: [{ _id, studentId, studentName, sectionId, section, kind: 'ABSENT' \| 'HALFDAY', status, sentAt, channel, appParents, held, correctedAt, correctedTo, phone, messageHi, messageEn }] }`. About 15 minutes after marking, linked parents are told in the app (`channel: 'app'`); if none can be reached the row stays `PENDING` and the screen opens a `wa.me` WhatsApp link |
| POST | `/attendance/absentee-alerts/held` | Teacher / Principal (scoped) | `{ schoolId, sectionId, date?, action: 'release' \| 'discard' }`. Alerts are held when more than half a section (at least 4 students) is absent | `{ released, sent, waiting }` or `{ discarded }` |
| POST | `/attendance/absentee-alerts/:id/sent` | Teacher / Principal (scoped) | `{ schoolId? }` | `{ _id, status: 'SENT', sentAt }`. PENDING → SENT; a repeat is harmless; another school's alert → `404 ALERT_NOT_FOUND` |
| POST | `/attendance/staff/mark` | Principal | `{ schoolId, staffId, date?, status? (PRESENT, ABSENT, HALFDAY, LEAVE, HOLIDAY), leaveType? (CL, SL, EL, LWP) }`. `staffId` must be a Teacher or Principal of the school (`400 NOT_STAFF`) | `StaffAttendance` |
| GET | `/attendance/staff/day?schoolId=&date=` | Teacher / Principal | query | `{ date, count, rows }` |
| POST | `/attendance/staff/:id/regularize` | Principal | `{ status?, leaveType?, reason }` | `StaffAttendance` |
| GET | `/attendance/settings?schoolId=` | Teacher / Principal | query | `SchoolSettings` |
| PUT | `/attendance/settings` | Principal | `{ schoolId, periodTracking?, workingDays?, holidays? }` | `SchoolSettings` |

---

### 27. Timetable

Base: `/api/v1/timetable/`

Weekly grid versions and daily substitutions. Grid setup (versions and slots) is Principal (scoped). A published grid is frozen; a new term needs a new version. Substitutions are Principal only and need a reason; the planning horizon is today and tomorrow. Teachers calling `teacher-day` are always reported as themselves.

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| POST | `/timetable/versions` | Principal | `{ schoolId, academicYear, term? (default `Annual`), effectiveFrom }`; creates a DRAFT | `TimetableVersion` |
| POST | `/timetable/versions/:id/publish` | Principal | `{ schoolId? }`; SuperAdmin may omit it (the version's own school is used) | `TimetableVersion` |
| GET | `/timetable/versions?schoolId=&academicYear=` | Teacher / Principal | query | `{ versions }` |
| POST | `/timetable/slots` | Principal | `{ versionId, schoolId, slots[{ sectionId, weekday (1–6), periodNo (1–12), subjectId, teacherId, room? }] }`. DRAFT only; per-row double-booking report | `{ saved, failed, total }` |
| GET | `/timetable/week?schoolId=&sectionId=&versionId?&date?` | Teacher / Principal | query. Default is the grid in force on `date`: the latest PUBLISHED version whose `effectiveFrom` is on or before that day. Slot subjects must belong to the section's class (`SUBJECT_NOT_IN_CLASS`) | `{ version, slots }` |
| GET | `/timetable/teacher-day?schoolId=&teacherId?&date=` | Teacher / Principal | query (teachers are forced to their own id) | `{ date, weekday, own, substitutionsCovering, ownCoveredByOthers }` |
| GET | `/timetable/free-teachers?schoolId=&weekday=&periodNo=&date=&subjectId?` | Teacher / Principal | query; same-subject teachers first | `{ date, free: [{ teacher, sameSubject, load }] }` |
| POST | `/timetable/substitutions` | Principal | `{ schoolId, sectionId, date, periodNo, subjectId, absentTeacherId, substituteTeacherId, reason }`. Checks the slot holder and that the substitute is free | `Substitution` |
| POST | `/timetable/substitutions/:id/cancel` | Principal | `{ reason }` | `Substitution` |
| GET | `/timetable/substitutions?schoolId=&date=` | Teacher / Principal | query (morning board) | `{ date, count, rows }` |

---

### 28. Gradebook

Base: `/api/v1/gradebook/`

Exam plans, mark sheets and report cards. Plans are Principal (scoped). Marks are Teacher or Principal. Publishing and locking cards is Principal. SuperAdmin may omit `schoolId` on publish and lock (the plan's own school is used).

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| POST | `/gradebook/plans` | Principal | `{ schoolId, academicYear, name, exams[{ key, name, maxMarks, weightage }] }`. Weightage sums to 100, keys unique; creates a DRAFT | `ExamPlan` |
| POST | `/gradebook/plans/:id/publish` | Principal | `{ schoolId? }`; DRAFT → PUBLISHED (marks accepted) | `ExamPlan` |
| POST | `/gradebook/plans/:id/lock` | Principal | `{ schoolId? }`; freezes the plan. Teachers can no longer write any sheet (`403 SHEET_LOCKED`). Principal edits need `reason` | `ExamPlan` |
| GET | `/gradebook/plans?schoolId=&academicYear=` | Teacher / Principal | query | `ExamPlan[]` |
| POST | `/gradebook/marks` | Teacher / Principal | `{ planId, schoolId, sectionId, subjectId, examKey, entries[{ studentId, marks?, absent? }], reason? }`. Entries merge by student. Per-cell range check (`failed[]`); the subject must belong to the section's class (`SUBJECT_NOT_IN_CLASS`) and students must be in the section (`NOT_IN_SECTION`) | `{ sheet, failed, total }` |
| GET | `/gradebook/marks?planId=&schoolId=&sectionId=&subjectId=&examKey=` | Teacher / Principal | query | `{ planStatus, maxMarks, sheet }` |
| POST | `/gradebook/cards/publish` | Principal | `{ planId, schoolId, sectionId, studentId, remark?, reason? }`. Subject % = Σ(obtained / max × weight) / Σ(weight) over the exams entered for the student (absent counts as 0; an exam with no entry is left out). `weightedPct` is the average of subject %. No marks → `400 NO_MARKS`; re-publishing needs `reason` (`409 CARD_EXISTS`) | `ReportCard` |
| GET | `/gradebook/cards?planId=&schoolId=&studentId=` | Teacher / Principal | query | `ReportCard & { print: { school, student, plan, provisional } }`. `provisional` is true until the plan is locked |
| GET | `/gradebook/class-totals?planId=&schoolId=&sectionId=` | Teacher / Principal | query | `{ students: [{ studentId, obtained, max, exams, pct }] }` |

Printable documents share two shapes: `school = { name, code, address, phone, email, board }` (letterhead) and `student = { _id, name, admissionNo, className, sectionName, classSection, leftSchoolAt }`. Amounts in words use Indian numbering (lakh, crore).

---

### 29. Onboarding (Student Import, Transfer Certificates, Parent Logins)

Base: `/api/v1/` (the routes are mounted at `/school/import-students`, `/school/students/:studentId/record`, `/tc/*`, `/parent-logins` and `/student-logins`).

**Student import.** Principal (own school) or SuperAdmin. `POST /school/import-students` takes `{ schoolId, rows[{ admissionNo, name, className, sectionName, parentPhone? }] }` (max 500 rows). Each row is validated; missing sections are created; the import is idempotent on `schoolId + admissionNo`. Student logins are minted as `adm<schoolcode><admissionNo>` with a random password. The parent phone is stored on the student's profile. Response `data`: `ImportResult { created, updated, skipped, failed, total }`.

**Student records.** Each import row may also carry `dateOfBirth`, `gender`, `fatherName`, `motherName`, `guardianName`, `category`, `nationality`, `admissionDate`, `admissionClass`, `pen`, `apaar` and `address` (one line, up to 300 characters). They are saved on the student and printed on the TC and report card. Dates are read day first. An impossible date, a future birth date, a PEN that is not 11 digits, an APAAR ID that is not 12 digits or is already used in the school, or an unknown category or gender fails that row with the reason. A re-import never overwrites: for a student that already exists it only fills blank record fields (reported under `updated`). Aadhaar numbers are never stored: there is no field, and a 12-digit PEN is refused. `GET /school/students/export?schoolId=` (Principal or SuperAdmin) downloads every student still at the school (a TC takes them off) as a `text/csv` laid out for the UDISE+ census, ordered by class, section and name: admission number, PEN, APAAR, name, gender, date of birth (DD/MM/YYYY), class, section, father, mother, guardian, parent phone, category, nationality, admission date, class at admission and address. Blank means not entered; Aadhaar is never included. `GET /school/students/:studentId/record` (Teacher / Principal of the school) returns the record, the finished school years (`years[]`) and its change history; `PATCH /school/students/:studentId/record` (Principal or SuperAdmin) changes only the fields sent (an empty string clears one), and every change is logged from old to new value.

**Transfer certificates (TC).** Teacher or Principal (scoped). `POST /tc/request` takes `{ schoolId, studentId, academicYear?, reason, override? }`. The server sums all open dues across years:

- a Teacher's request becomes `PENDING` (no TC number yet) and waits for the Principal: `201 { tc: PENDING, pending: true }`. A Principal's or SuperAdmin's request issues at once;
- Classes 1 to 8 are never blocked for dues (Right to Education Act): the TC is issued, the dues stay on the fee record, and the row carries `rteDues: true`;
- Classes 9 to 12 with dues above zero and no Principal override → `409` with `tc: BLOCKED` and `duesPaise` (the request is kept as a paper-trail row);
- dues of zero, or a Principal override → `201` with `tc: ISSUED` and an atomic `tcNo` (for example `TC26-000123`);
- a repeat request returns the existing certificate or waiting request with `duplicate: true`;
- a Teacher sending `override: true` while dues are open gets `403 OVERRIDE_PRINCIPAL_ONLY`.

The Principal (or SuperAdmin with `schoolId`) decides: `POST /tc/:tcId/approve` moves `PENDING` to `ISSUED` and assigns the number (dues are checked again: `409 DUES_OPEN` for Classes 9 to 12 without an override), `POST /tc/:tcId/reject` (`reason`) moves `PENDING` to `REJECTED`, and `POST /tc/:tcId/cancel` (`reason`) moves `ISSUED` to `CANCELLED`. A cancelled TC keeps its number (never reused), prints stamped CANCELLED and puts the student back on the class list. A wrong state returns `409 NOT_PENDING` or `NOT_ISSUED`. `GET /tc?status=` lists the school's TCs.

An issued TC sets the student's `leftSchoolAt`: they leave the class list and can no longer be marked present or billed. Marks and the final report card still work.

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| POST | `/school/import-students` | Principal / SuperAdmin | `{ schoolId, rows[] }` (max 500) | `ImportResult` |
| POST | `/tc/request` | Teacher / Principal | `{ schoolId, studentId, academicYear?, reason, override? }` | `{ tc, duplicate?, blocked?, duesPaise?, advancePaidPaise? }`. `advancePaidPaise` is fees already paid for bills due after today |
| GET | `/tc/:studentId?schoolId=` | Teacher / Principal | query | `{ certificates: TcCertificate[], print: { school, student, attendance } }` (the printable TC or dues slip) |
| GET | `/school/students/:studentId/record?schoolId=` | Teacher / Principal (own school) | query | The student's record and change history. `404 NOT_YOUR_STUDENT` for another school |
| PATCH | `/school/students/:studentId/record` | Principal / SuperAdmin | `{ schoolId?, ...record fields }`, at least one field | `{ record, changes[] }`. `400 INVALID_RECORD`, `409 APAAR_IN_USE` |
| GET | `/tc?status=` | Teacher / Principal | query | The school's TC list |
| POST | `/tc/:tcId/approve` | Principal / SuperAdmin | `{ schoolId?, override? }` | `{ tc, duesPaise, rte, advancePaidPaise }`. `409 DUES_OPEN`, `NOT_PENDING` |
| POST | `/tc/:tcId/reject` | Principal / SuperAdmin | `{ schoolId?, reason }` | `{ tc }` |
| POST | `/tc/:tcId/cancel` | Principal / SuperAdmin | `{ schoolId?, reason }` | `{ tc }` |
| GET | `/parent-logins?sectionId=&schoolId=` | Principal / SuperAdmin | query | `{ school, section, counts: { families, new, 'not-used', using }, families: ParentLoginFamily[] }` |
| POST | `/parent-logins` | Principal / SuperAdmin | `{ sectionId, schoolId? }` | `201 { school, section, made, renewed, skipped: [{ key, reason: 'using' \| 'busy', children[] }], slips: ParentLoginSlip[] }` |
| POST | `/parent-logins/renew` | Principal / SuperAdmin | `{ studentId, schoolId? }` | `201 { school, slips: [ParentLoginSlip] }`. `404 STUDENT_NOT_FOUND`, `409 SLIP_BUSY` |
| GET | `/student-logins?sectionId=&schoolId=` | Principal / SuperAdmin | query | `{ school, section, allowed, counts, students[] }`. `allowed` is false below Class 6 |
| POST | `/student-logins` | Principal / SuperAdmin | `{ sectionId, schoolId? }` | `201 { school, section, made, renewed, skipped[], slips[] }`. `400 CLASS_NOT_ON_ASKAIDE` below Class 6 |
| POST | `/student-logins/renew` | Principal / SuperAdmin | `{ studentId, schoolId? }` | `201 { school, section, slips: [slip] }`. `404 STUDENT_NOT_FOUND`, `400 NOT_IMPORTED`, `409 SLIP_BUSY` |

**Year-end promotion.** Principal (own school) or SuperAdmin with `schoolId`. The whole school moves up one class in one transaction: every student on a class list goes to the next class in the **same section name** (9th-A becomes 10th-A; a missing target section is created with the source's medium and strength, and no class teacher). Students in the school's highest class with a section pass out (`leftSchoolAt` is set, like a TC: off attendance and billing, history stays). Students listed in `keepBack` stay where they are. Each student gets a finished-year row, `School.currentAcademicYear` becomes the next year, and the old year's attendance, marks and fee records are untouched.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| GET | `/promotion/preview?schoolId=&fromYear=` | `fromYear` defaults to the school's year | `{ schoolYear, fromYear, toYear, alreadyDone, lastRun, blockers[{ code, message }], studentCount, sections[{ sectionId, label, outcome: 'PROMOTE' \| 'PASS_OUT' \| 'UNKNOWN', target, students[] }] }`. Blockers: `MISSING_CLASS` (the next class is not set up), `UNKNOWN_CLASS` |
| POST | `/promotion/run` | `{ schoolId?, fromYear?, keepBack?: studentId[], expectedStudents? }` | `201 { run, schoolYear }`. `409 ALREADY_PROMOTED` (undo first), `409 LATER_YEAR_PROMOTED`, `409 PLAN_CHANGED` (class lists changed since the preview; nothing is written), `400 NOT_ON_PLAN`, `NO_STUDENTS` or a blocker code, `400 BAD_ACADEMIC_YEAR` |
| POST | `/promotion/:runId/undo` | `{ schoolId? }` | `{ undone, skipped, removedSections, schoolYear }`. Puts students back from their finished-year rows (a student moved again since is skipped), removes created sections nothing uses yet, and restores the school year. Only the latest run, within 30 days: `409 UNDO_TOO_LATE`, `ALREADY_UNDONE` or `LATER_YEAR_PROMOTED`; `404 RUN_NOT_FOUND` |
| GET | `/school/students/:studentId/years?schoolId=` | Teacher / Principal of the school | `{ years: [{ academicYear, section, outcome: 'PROMOTED' \| 'DETAINED' \| 'PASSED_OUT', decidedAt }] }` |

**Student login slips.** Same rules as parent slips, for the students themselves: only imported students still on a class list, and only Class 6 and above (practice starts at Class 6). The login ID is built from the school code and admission number. The password is shown once, in the response that sets it, and stored hashed. A section batch skips students who already use their login; a new slip for one student replaces the password even if they use it.

**Parent logins on printed slips.** No email and no SMS: each slip is printed by the school. A family is the school's students (on a class list, not left) who share the parent phone from the import, so siblings in any section share one login. A phone on more than 4 children (an office number), or no phone, gives each child a login of its own. The login ID is the 10-digit phone, otherwise `<schoolcode>-<admissionNo>`. The password is shown **only once**, in the response that sets it, and is stored hashed. A new password ends all of that parent's sessions. Slip logins are accepted by `POST /authenticate/login` as typed (spaces, dashes or capitals are ignored). `POST /parent-logins` gives a new password to families that have not logged in since their last slip; families that are using their login are skipped.

---

### 30. Notices

Base: `/api/v1/notices/`

Plain-text notices for parents: title 3 to 120 characters, body 3 to 1000. A notice goes to the whole school (Principal or SuperAdmin only), one class (`classId`) or one section. Teachers can post to a class or section only (`403 TEACHER_SCOPE` for a whole-school notice). The author or the Principal can edit (sets `editedAt`) or delete a notice; the audience cannot be changed. Parents see the notices on the School card of `/parent-dashboard` (last 60 days, the school, the child's class and section). Staff see how many of the parents have seen each notice.

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| GET | `/notices?schoolId=&page=&limit=` | Teacher / Principal (own school) / SuperAdmin | query (`limit` up to 50) | `{ items: (Notice & { seen, parents })[], pagination }`, newest first |
| POST | `/notices` | Teacher / Principal | `{ schoolId?, title, body, scope: 'school' \| 'class' \| 'section', classId?, sectionId?, lastDate? }` | `201 Notice`. `404 SECTION_NOT_FOUND` or `CLASS_NOT_IN_SCHOOL` |
| PATCH | `/notices/:id` | Teacher / Principal | `{ schoolId?, title?, body?, lastDate? }` | `Notice`. `404 NOTICE_NOT_FOUND` if missing or another author's |
| DELETE | `/notices/:id?schoolId=` | Teacher / Principal | query | `{ deleted: true }` |
| POST | `/parent-dashboard/notices/read` | Parent | `{ noticeIds }` (up to 50) | `{ marked }`. Only notices of a school where the parent has a child |

---

### 31. Principal Today

Base: `/api/v1/principal/` and `/api/v1/fees/collections`

Counts for the school on the day, computed when the page is opened. Principal (own school) or SuperAdmin, where `schoolId` is required.

| Method | Route | Access | Query | Response `data` |
|--------|-------|--------|-------|-----------------|
| GET | `/principal/today?schoolId=` | Principal / SuperAdmin | `schoolId` | `{ school, date, asOf, attendance: { workingDay, holiday, enrolled, sectionsTotal, sectionsMarked, notMarked[], present, absent, halfDay, leave, presentPct }, fees: { today: { cashPaise, upiPaise, bankPaise, onlinePaise, refundPaise, receipts, netPaise }, monthPaise, openDuePaise, studentsWithDues, overduePaise, overdueStudents, pendingUpi: { paise, count } }, staff: { total, marked, onLeaveOrAbsent, substitutions }, tc: { issued, blocked } }`. The TC counts cover the calendar month |

The **day book** is `GET /fees/collections` (see [Fees](#25-fees)): the day's receipts, refunds and totals per payment mode and per cashier, for Principals and for Teachers (who see only their own collections).

---

### 32. Demo School

Base: `/api/v1/demo/`

A public demo school, **Saraswati Vidya Mandir (Demo)** (school code `DEMO-SVM`, `isDemo: true`): about 420 students in Classes 6–10, with fee advance-payers and defaulters, attendance, a timetable, Term-1 marks and report cards, and TCs. It is rebuilt from scratch every night at 02:00 IST, and on start-up when it is missing or half-built (the school exists but has no sections). A failed rebuild is retried twice, 3 and 10 minutes later; a demo login on a half-built school starts a rebuild and answers `503 DEMO_NOT_READY`. Demo accounts are left out of SuperAdmin metrics, public stats, email campaigns, badges and activity tracking. They can explore the demo school, but any change to name, email, password or photo, and creating teachers or parents, returns `403 DEMO_READ_ONLY`.

| Method | Route | Access | Body / Query | Response |
|--------|-------|--------|--------------|----------|
| POST | `/demo/login` | Public; 20 per hour per IP | `{ role: 'principal' \| 'teacher' \| 'parent' \| 'student' }`. Any other value signs in as the principal. The parent is a parent of a 9th-A child and a 7th-A sibling (with a slip login). The student is a 9th-A student with weeks of practice history; practice uses the existing question bank and never triggers AI generation | Same shape as `/authenticate/login`: `{ success, tokens: { accessToken, refreshToken, expiresIn }, user }`, with `user.isDemo = true`. `503 DEMO_NOT_READY` or `DEMO_REBUILDING` while the school is being built |
| GET | `/demo/status` | SuperAdmin | none | `{ ready, rebuilding, incomplete, lastFailure: { at, reason, error, attempt, retryAt } \| null, school: { name, builtAt } \| null }`. `incomplete` means half-built; `lastFailure` is cleared by the next successful rebuild and is kept per server instance only |
| POST | `/demo/rebuild` | SuperAdmin | none | `202 { started, message }`. Wipes and rebuilds in the background |


---

### 33. Announcements

Base: `/api/v1/announcements/`

A SuperAdmin message put into the notification bell of every user in the chosen roles. Every route needs a signed-in **SuperAdmin**. Sending writes one `announcement` row per active, non-demo user with one of the chosen roles (optionally only one school's users), in batches of 1000. Users see it in the bell and as a toast the next time the app is open. Devices with phone alerts on also get a push right after the send, in the background and 20 at a time; it is not capped and not held for quiet hours, and `pushedCount` on the announcement records how many devices it reached (`null` while still pushing, or when push is off on the server). Withdrawing cannot recall a push that was already shown. Accounts created after the send do not receive it. Shapes: `AdminAnnouncement`, `SendAnnouncementRequest`, `AnnouncementList`, `AnnouncementWithdrawResult`.

| Method | Route | Access | Body / Query | Response `data` |
|--------|-------|--------|--------------|-----------------|
| POST | `/announcements/audience` | SuperAdmin | `{ roles[], schoolId? }` | `{ count }`: how many users the message would reach |
| POST | `/announcements` | SuperAdmin | `{ title, body, link?, roles[], schoolId?, requestId }`. `title` 1 to 80 characters, `body` 1 to 300, `roles` one or more of `Student`, `Teacher`, `Principal`, `Parent`, `NormalUser`, `SuperAdmin`. `link` must be an in-app path with a single leading `/` (for example `/study`). `requestId` is 8 to 64 letters, digits or dashes: one per Send click | `201 AdminAnnouncement`. `status` is `sent`, or `failed` with a partial `sentCount` if it stopped partway. The same `requestId` again returns `409 DUPLICATE_ANNOUNCEMENT` |
| GET | `/announcements?page=&limit=` | SuperAdmin | query (`limit` up to 50) | `{ items: AdminAnnouncement[], pagination }`, newest first, each with `readCount` |
| DELETE | `/announcements/:id` | SuperAdmin | none | `{ id, removedFrom }`. Deletes the bell rows everywhere and keeps the record as `withdrawn`. `409 ALREADY_WITHDRAWN`; `409 STILL_SENDING` while the send is still running (for up to 10 minutes). Phone alerts already shown are not recalled |

Announcements can also go to named users: send `userIds` (1–50) instead of `roles` (exactly one of the two). `POST /announcements/users/lookup` `{ emails }` and `GET /announcements/users/search?q=` support the picker.

---

### 34. Board Sprint

Base `/api/v1/board-sprint`. Step-marked answers to CBSE board papers. Full request and response shapes are in the [Shared Contracts](../shared-contracts/api-definitions.md).

| Endpoints | Who | Purpose |
|---|---|---|
| `GET /papers`, `GET /papers/:paperId` | Public | Paper list and free papers. A paid paper needs a purchase of its subject pack, else `403 PAPER_LOCKED` |
| `GET /access/me` | Signed in | Packs you own |
| `POST /quick-account` | Guest | Create a student account from an email at the moment of buying (`409 EMAIL_TAKEN`) |
| `POST /orders`, `GET /orders/:orderId`, `POST /razorpay/verify` | Signed in | Create and confirm a purchase. The server sets the price and checks the payment with the gateway |
| `POST /pay-links`, `GET /pay-links/:code` and its `/orders`, `/razorpay/verify` routes | Student creates; parent pays signed out | "Ask a parent to pay" links, valid 7 days |
| `POST /razorpay/webhook`, `POST /webhook` | Payment gateways | Signed payment notifications |
| `POST /interest`, `POST /requests`, `GET /interest/me`, `GET /requests/me`, `DELETE /interest/notify` | Public / signed in | "I want this" and notify-me (the delete leaves the list) |
| `GET /admin/sales`, `/admin/interest`, `/admin/requests` | SuperAdmin | Sales and demand summaries |

---

### 35. Session Feedback

Base: `/api/v1/session-feedback/` — signed in.

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/reaction` | `{ reaction: 'positive' \| 'neutral' \| 'negative', sessionId?, comment?, subject?, chapter?, difficulty?, sessionScore? }` | `201 { id }` |
| POST | `/nps` | `{ npsScore (0–10), comment? }` | `201`, `null` |
| GET | `/nps/check/:userId` (own id, or SuperAdmin) | none | `{ shouldShowNps }` |
| GET | `/stats?subject=&days=30` | query | Reaction totals |
| GET | `/nps/stats?days=90` | query | NPS totals |

---

### 36. Principal Dashboard and Accounts

Base: `/api/v1/principal/` (Principal or SuperAdmin) reports on the signed-in principal's school. `GET /principal/today` is in [§31](#31-principal-today).

| Method | Route | Query | Response `data` |
|--------|-------|-------|-----------------|
| GET | `/principal/overview` | none | `{ school, counts, academics, engagement, ... }` |
| GET | `/principal/classes` | none | `{ school, classes[] }` |
| GET | `/principal/subjects` | none | `{ school, subjects[] }` |
| GET | `/principal/teachers` | none | `{ school, teachers[] }` |
| GET | `/principal/students` | `classId`, `sectionId`, `subjectId`, `status` (`at-risk`, `top`, `inactive`), `search`, `sortBy` (`name`, `mastery`, `lastActive`), `order` | `{ school, totalCount, students[] }` |
| GET | `/principal/student/:studentId` | none | `{ school, student, summary, subjects[], weakTopics[], recentSessions[] }` |

Principal accounts, `/api/v1/principals/`, are **SuperAdmin** only:

| Method | Route | Body / Query |
|--------|-------|--------------|
| POST | `/principals` | One object or an array: `{ name, email, password (6–128), schoolId, phone? }` |
| GET | `/principals/get-all?schoolId=` | query |
| PUT | `/principals/:id` | Any of `name`, `email`, `schoolId` |
| DELETE | `/principals/:id` | none |

---

### 37. Student Accounts

Base: `/api/v1/student/` — Teacher or Principal, limited to their own school (SuperAdmin has no limit).

| Method | Route | Body / Query | Response `data` |
|--------|-------|--------------|-----------------|
| POST | `/student/create` | `{ name, email, password, schoolId, class? }`, or an array (or `{ students: [] }`) for bulk | `201` the student, or the bulk result |
| GET | `/student/get-all?schoolId=` | query | Students |
| PUT | `/student/:id` | `name`, `email`, `class` | The updated student |
| DELETE | `/student/:id` | none | `null` |

Errors include `MISSING_FIELDS`, `USER_EXISTS`, `EMAIL_EXISTS` and `404 NOT_FOUND`.

---

### 38. Email Campaigns

Base: `/api/v1/campaign/` — **SuperAdmin**, except unsubscribe.

| Method | Route | Body / Query | Notes |
|--------|-------|--------------|-------|
| POST | `/campaign` | `{ title, subject, body, targetRoles?, targetSchoolId?, targetUsers? }` | Creates a draft |
| GET | `/campaign?page=&limit=&status=` | query | `status`: `draft`, `sending`, `sent`, `failed` |
| GET | `/campaign/:id` | none | One campaign |
| PUT | `/campaign/:id` | Same fields | Drafts only |
| POST | `/campaign/:id/send` | none | Starts sending in the background |
| DELETE | `/campaign/:id` | none | Drafts only |
| GET / POST | `/campaign/unsubscribe?t=` | token from the email | Public one-click unsubscribe |

## AI Service API

Base: `http://localhost:8000`

All AI Service endpoints are **internal only** — called by the Backend, not the Frontend directly.

> **Integration legend:** `✅` = the Backend calls it. `⚠️` = no Backend caller.

Requests need the `x-api-key` header, except `/ping`, `/health`, `/health/live`, `/health/ready` and the API docs pages. FastAPI errors have the body `{ "detail": "..." }`. Each client address may make 200 requests per minute (`429`).

---

### 1. Document Management

---

#### POST `/v1/upload-document`

Asynchronous document ingestion into the vector DB (Qdrant). PDF, TXT or DOCX, up to 10 MB.

✅ Called by the Backend on chapter upload.

**Request (multipart/form-data):** `file`, `chapter_id`, `class_id`, `subject_id` (all required).

**Response (202):**
```json
{ "task_id": "3f2b9c...", "status": "queued" }
```

**Errors:** 400 (file type or content), 413 (too large)

The Backend treats the `202` as success and does not poll the task.

---

#### GET `/v1/upload-status/{task_id}`

**Response (200):** `{ task_id, status, result?, error? }`. `status` is `queued`, `processing`, `completed`, `failed` or `not_found`. A completed upload's `result` is `{ success, metadata, topics_extracted, topic_keys, summary, summary_length, is_reuploaded }`. Finished tasks are kept in memory for about an hour.

⚠️ No Backend caller.

---

#### POST `/v1/delete-document`

Remove a chapter's document from the vector DB. ✅ Called on chapter delete.

**Request:** `{ "class_id": "...", "chapter_id": "...", "subject_id": "..." }` (all required)

**Response (200):** `{ success, metadata, status?, error? }`

---

#### POST `/v1/search-documents/batch`

Check several chapters in one call. ⚠️ No Backend caller (the Backend calls `/v1/search-document` once per chapter).

**Request:**
```json
{ "chapters": [ { "class_id": "64f1...", "subject_id": "64f3...", "chapter_id": "64c1..." } ] }
```

**Response (200):**
```json
{ "results": [ { "chapter_id": "64c1...", "found": true } ], "total": 1, "found_count": 1 }
```

---

#### POST `/v1/search-document`

Check whether a chapter is indexed. ✅ Behind the Backend's `check-rag-status`.

**Request:** `{ "class_id": "...", "chapter_id": "...", "subject_id": "..." }`

**Response (200):** `{ "found": true, "metadata": { ... }, "data": { ... } }`, or `{ "found": false }` with `metadata` and `data` null.

---

### 2. Search & RAG

---

#### POST `/v1/query`

RAG-based question answering over the indexed chapter text.

> ⚠️ **Integration gap:** No Backend caller exists. This endpoint provides the core "Ask AI about chapter content" capability but is not wired through the stack. To use it, create a Backend route + service that proxies to this endpoint.

**Request:**
```json
{
  "query": "Explain the properties of integers",
  "class_id": "64f1a2b3c4d5e6f7a8b9c0d1",
  "subject_id": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapter_ids": ["64c1a2b3c4d5e6f7a8b9c0d1"],
  "stream": false
}
```

| Field | Notes |
|-------|-------|
| `query` | Required. An empty or blank query is `400` |
| `class_id`, `subject_id` | Required, 24-character hex ids (else `422`) |
| `chapter_ids` | Required list of chapter ids to search within |
| `stream` | Required by the request schema; the endpoint always returns one complete response |

**Response (200):**
```json
{
  "answer": "Integers have several key properties including closure, commutative, and associative properties...",
  "sources": [
    {
      "chapter_ids": ["64c1a2b3c4d5e6f7a8b9c0d1"],
      "subject_id": "64f3a2b3c4d5e6f7a8b9c0d3",
      "class_id": "64f1a2b3c4d5e6f7a8b9c0d1",
      "source_files": ["number-system.pdf"]
    }
  ]
}
```

**Errors:** `400` (empty query), `422` (invalid ids), `500` (query failed)

---

#### POST `/v1/generate-questions`

AI-powered question generation, grounded in the chapter's indexed text. A call can take a while; the Backend waits up to 240 seconds for it.

**Request:**
```json
{
  "class_id": "64f1a2b3c4d5e6f7a8b9c0d1",
  "subject_id": "64f3a2b3c4d5e6f7a8b9c0d3",
  "chapter_id": "64c1a2b3c4d5e6f7a8b9c0d1",
  "topics": ["Natural Numbers", "Integers"],
  "n": 10,
  "type": "mcq",
  "is_distinct": false,
  "difficulty": "medium",
  "max_retries": 1
}
```

| Field | Notes |
|-------|-------|
| `class_id`, `subject_id`, `chapter_id` | Required, 24-character hex ids (else `422`) |
| `topics` | Required list of topic names or ids |
| `n` | 1 to 50 (default 10); out of range is `422` |
| `type` | `mcq` (default) or `subjective` |
| `difficulty` | Optional |
| `max_retries` | Optional total LLM attempts. A low value (such as 1) is used for a fast first batch. When more than one attempt is allowed, the first round asks the model for a few extra questions so invalid ones are already covered |

**Response (200):**
```json
{
  "questions": [
    {
      "question_text": "Which of the following is an integer?",
      "answer": "-3",
      "difficulty": "medium",
      "type": "mcq",
      "explanation": "Integers include positive and negative whole numbers and zero.",
      "topic_ids": ["64t1a2b3c4d5e6f7a8b9c0d1"],
      "options": ["2.5", "-3", "√2", "3/4"],
      "correct_option_index": 1
    }
  ],
  "count": 1
}
```

Questions are written as plain text: maths uses Unicode symbols (x², √3, π, ∠ABC) and never markdown or LaTeX. MCQ options are stored without a leading `A.` or `B)` letter, because the Backend shuffles options before serving them, and `answer` is the option at `correct_option_index`. Fewer than `n` questions can come back when the chapter text cannot support more valid ones.

**Errors:** `422` (invalid ids or `n`), `500` (generation failed)

---

### 3. AI Insights

Each endpoint asks the LLM (the live model, or the one set for the "Learning insights" feature) for a short written summary. Student insights (chapter and subject) speak to the student directly as "you" and "your". The Backend caches these and limits how many fresh ones each user can ask for per day (see [Progress](#7-progress)).

---

#### GET `/v1/ai-insights/chapter`

Chapter-level insight for one student: how they are doing on the chapter's topics, and which topics they have not tried yet.

**Query:** `?user_id=64f1...&chapter_id=64c1...`

**Response (200):**
```json
{
  "insight": "You are doing well on Real Numbers, but Euclid's division lemma needs more practice. You have not tried Irrational numbers yet, so start there next."
}
```

`insight` is one short paragraph (about 50 words). A student with no progress yet gets a friendly "start practising" message instead.

---

#### GET `/v1/ai-insights/subject`

Subject-level insight for one student: which chapters are weak and need practice.

**Query:** `?user_id=64f1...&subject_id=64f3...`

**Response (200):**
```json
{
  "insight": "Your Algebra chapter needs the most practice, while you are strong in Number Systems. Spend a little time each day on Algebra."
}
```

`insight` is one short paragraph (40 to 50 words).

---

#### GET `/v1/ai-insights/teacher/class`

Class-level insight for a teacher: a recommendation paragraph plus structured weak-topic data, built from the teacher's linked students.

**Query:** `?teacher_id=64f1...&subject_id=64f3...` (both required, `400` otherwise)

**Response (200):**
```json
{
  "insight": "Many students find Integers hard. Plan a short revision session and set a practice quiz before moving on.",
  "weak_topics": [
    { "name": "Integers", "chapter": "Number Systems", "pct_weak": 0.55, "students_weak": 11, "students_attempted": 20 }
  ],
  "students_needing_help": 7,
  "total_students": 24,
  "unstarted_chapters": ["Algebra"]
}
```

`weak_topics` lists topics where at least 40 percent of the students who tried them are weak (up to 10, worst first); `unstarted_chapters` holds up to 5 chapter names.

---

### 4. AI Agent

---

#### POST `/v1/ai-agent`

The teacher content agent. ✅ Behind the Backend's `POST /ai-assistant` and `/continue`.

**Request:** `teacher_id` and `prompt` are required.
```json
{
  "teacher_id": "64t1...",
  "prompt": "Create a quiz on photosynthesis",
  "responses": null,
  "session_id": null,
  "class_id": "64f1a2b3c4d5e6f7a8b9c0d2",
  "subject_id": "64f4a2b3c4d5e6f7a8b9c0d4",
  "chapter_id": null
}
```

**Response (200):** `{ success, needs_clarification, reply_only, message_kind, session_id, generation_id, ai_message, task_detected, topics_identified, clarification, content, metadata, error }`. Fields that do not apply are `null` or `false`.

A message that isn't a request (thanks, abuse, gibberish, off-topic) gets `success: false`, `reply_only: true`, `message_kind` and `ai_message`; the Backend returns it as `200` with `replyOnly: true` and `messageKind`.

---

#### POST `/v1/ai-agent/stream`

Same body; the reply is a Server-Sent Events stream. ✅ Behind `POST /ai-assistant/stream`.

---

#### GET `/v1/ai-agent/classes`

**Query:** `teacher_id`. **Response:** `{ success, classes: [{ class_id, class_name, subject_id, subject_name }] }`. ✅ Behind `GET /ai-assistant/classes`.

---

#### GET `/v1/ai-agent/chapters`

**Query:** `teacher_id`, `subject_id?`. **Response:** `{ success, chapters }`, the teacher's chapters with topics and content status. ⚠️ No Backend caller.

---

#### GET `/v1/ai-agent/tasks`

**Response:** `{ success, tasks: [{ id, name, description, icon }] }` for `quiz`, `paper`, `assignment`, `notes` and `worksheet`. ✅

---

#### GET `/v1/ai-agent/health`

**Response:** `{ "status": "healthy", "agent": "education_ai_agent" }` ✅

---

#### POST `/v1/ai-agent/modify`

Re-run an earlier generation with changed settings. ⚠️ No Backend caller.

**Request:** `teacher_id`, `generation_id` and any of `difficulty`, `num_questions`, `question_type`, `sections`, `duration_minutes`. **Response:** the same shape as `/v1/ai-agent`.

---

#### GET `/v1/ai-agent/history`

**Query:** `teacher_id`, `limit` (default 20), `offset` (default 0). **Response:** `{ success, generations }`, newest first. ⚠️ No Backend caller.

---

#### GET `/v1/ai-agent/generation/{generation_id}`

**Response:** `{ success, generation }`, or `404`. ✅ Behind `GET /ai-assistant/export/:generationId`.

---

#### Conversations

✅ Behind the Backend's `/ai-assistant/conversations` routes. All parameters are **query** parameters.

| Method | Route | Query | Response |
|--------|-------|-------|----------|
| POST | `/v1/conversations` | `user_id`, `title?` | `{ success, conversation }` |
| GET | `/v1/conversations` | `user_id`, `limit?` (50) | `{ success, conversations }` |
| GET | `/v1/conversations/{id}/messages` | `user_id` | `{ success, messages }` |
| POST | `/v1/conversations/{id}/messages` | `user_id`, `role`, `content` | `{ success, message }` |
| DELETE | `/v1/conversations/{id}` | `user_id` | `{ success }` |

---

#### Legacy teacher routes

`POST /v1/teacher/create-quiz` (`{ teacher_id, prompt }`) and `GET /v1/teacher/classes?teacher_id=` use the same agent. ⚠️ No Backend caller.

---

### 5. Topic Management

---

#### POST `/v1/regenerate-topics`

Rebuild a chapter's topics from its indexed text, in the background. ⚠️ No Backend caller.

**Request:** `{ "class_id": "...", "chapter_id": "...", "subject_id": "..." }`

**Response (202):** `{ "task_id": "...", "status": "queued" }`; poll `/v1/upload-status/{task_id}`.

---

#### POST `/v1/sync-chapter-topics`

A manual backfill: copies a chapter's topics from its Qdrant chunks into MongoDB. ⚠️ No Backend caller.

**Request:** `{ "chapter_id": "...", "class_id": "...", "subject_id": "...", "class_name": "9th" }` (all required)

**Response (200):** `{ chapter_id, skipped, existing_topics, qdrant_chunks, topics_found, topics_created, topics_linked, error }`

---

### 6. Health & Monitoring

---

#### GET `/ping`

Keep-alive. No key, not rate limited. **Response:** `{ "status": "alive" }`. `GET /` returns a short description of the service.

---

#### GET `/health`

**Response:** `{ status: "healthy" | "degraded", version, timestamp, checks }`

---

#### GET `/health/live`

**Response:** `{ "status": "alive" }`

---

#### GET `/health/ready`

**Response:** `{ status: "ready" | "not_ready", checks }`

---

#### GET `/metrics`

Service metrics as JSON (`uptime_seconds`, `timestamp`, `counters`, `histograms` and more). Needs the API key.

---

### 7. Admin LLM

Live LLM switching. ✅ Called only by the Backend's SuperAdmin routes `/api/v1/admin/system/llm/*` (Backend §20), which add `requested_by`. Request/response types: `LlmStatus`, `LlmTestRequest`, `LlmTestResult`, `LlmActivateRequest`, `LlmSwitchResult`, `LlmFeatureRequest`, `LlmFeatureSwitchResult`, `LlmModelList` in shared contracts.

Every AI feature uses one shared, switchable LLM client, so a switch takes effect instantly with no restart; in-flight calls finish on the old client. The choice is saved in MongoDB `llm_settings` (scoped per deployment) and read once at startup; with none, `LLM_PROVIDER` + that provider's model variable is used. API keys stay in env only.

---

#### GET `/v1/admin/llm/status`

Live provider/model, `source` (`database` / `env`), who set it and when, the previous choice, the env default, recent switches, start time, commit, and a per-provider `key_configured` flag (never the key).

---

#### POST `/v1/admin/llm/test`

Plain / JSON / MCQ-schema checks. Empty body tests the live model. Never changes anything.

**Request:** `{ "provider"?: "openrouter", "model"?: "openai/gpt-4o-mini", "temperature"?: 0.4, "feature"?: "questions" }` — with `feature` and no model, tests what that feature runs now; `temperature` runs the checks at that temperature.

**Response (200):** `{ ok, provider, model, total_ms, checks: [{ name, ok, latency_ms, sample?, error?, skipped? }] }`

**Errors:** `400` unknown provider or key not configured · `504` past `LLM_TEST_TIMEOUT` (90 s).

---

#### POST `/v1/admin/llm/active`

Re-runs the three checks on the candidate; only if all pass, saves the choice then swaps the live client.

**Request:** `{ "provider": "openrouter", "model": "openai/gpt-4o-mini", "requested_by": "admin@example.com" }`

**Response (200):** `{ activated, changed, test, status, error? }` — `activated: false` = checks failed, nothing changed.

**Errors:** `409` a switch is already running · `503` can't save the choice (not switched) · `504` timed out (not switched).

---

#### POST `/v1/admin/llm/reset`

Deletes the saved choice and swaps back to the env default. Features with their own model keep it. **Request:** `{ "requested_by"?: "..." }` · **Response:** `LlmSwitchResult`.

---

#### POST `/v1/admin/llm/features/{feature}`

Give one feature (`ingestion`, `questions`, `assistant_chat`, `assistant_content`, `insights`) its own model and/or temperature. `provider` + `model` together, or only `temperature` to stay on the live model. Runs the three checks on exactly that combination; only if all pass, saves it to `llm_settings` and swaps it in instantly.

**Request:** `{ "provider"?: "openrouter", "model"?: "openai/gpt-4o-mini", "temperature"?: 0.4, "requested_by"?: "..." }` · **Response:** `LlmFeatureSwitchResult` (`LlmSwitchResult` plus `feature`).

**Errors:** `400` bad combination · `404` unknown feature · `409` a switch is already running · `503` can't save.

---

#### POST `/v1/admin/llm/features/{feature}/reset`

Deletes the feature's own choice; it follows the live model at the provider's default temperature. **Request:** `{ "requested_by"?: "..." }` · **Response:** `LlmFeatureSwitchResult`.

---

#### GET `/v1/admin/llm/models`

**Query:** `provider?`, `free_only?` (default `true`, OpenRouter only)

**Response (200):** `{ provider, source: "live" | "curated", models: [{ id, name, context_length, free }], error }` — live listing cached 10 min; curated fallback when the key is missing or listing fails (`502` only if OpenRouter's public catalogue is down).

---

## Error Codes

### Backend Error Responses

| Code | Meaning |
|------|---------|
| `400` | Bad Request — missing or invalid fields |
| `401` | Unauthorized — invalid/missing JWT token |
| `403` | Forbidden — insufficient role permissions, or another user's or school's records (`NOT_YOUR_DATA`, `NOT_YOUR_SCHOOL`, `NO_SCHOOL`), or a cookie-authenticated write from a disallowed origin (`CSRF_ORIGIN`) |
| `404` | Not Found — resource does not exist |
| `409` | Conflict — duplicate entry (email, code, etc.) |
| `413` | Payload Too Large — file exceeds limit |
| `422` | Unprocessable Entity — validation error |
| `429` | Too Many Requests — rate limit exceeded, or a daily AI limit reached (`AI_DAILY_LIMIT`) |
| `500` | Internal Server Error |
| `502` | Bad Gateway — AI Service error (proxied) |
| `504` | Gateway Timeout — AI Service timeout |

### AI Service Error Responses

| Code | Meaning |
|------|---------|
| `400` | Bad Request — missing or invalid parameters |
| `401` | Invalid or missing API key |
| `404` | Not Found — generation, conversation or feature not found |
| `413` | Upload too large |
| `422` | Unprocessable Entity — request validation failed |
| `429` | Rate limit exceeded |
| `500` | Internal Server Error — LLM/embedding failure |
| `502` | Bad Gateway — upstream provider error (OpenRouter, etc.) |
| `503` | Service Unavailable — Qdrant/Redis/MongoDB down |
| `504` | Gateway Timeout — upstream provider timed out |

### Error Response Format

```json
{
  "success": false,
  "message": "Answer at least 3 multiple-choice questions to send a challenge",
  "code": "NOT_ENOUGH_QUESTIONS"
}
```

`code` is a stable machine-readable value (for example `DUPLICATE_KEY`, `INVALID_ID`, or a module-specific code such as `NO_CREDITS` or `LINK_INACTIVE`); show `message` to users. Two other shapes exist:

- **Request validation** (Joi): `400` with `{ "success": false, "message": "Validation failed", "error": { "errors": [{ "field": "...", "message": "..." }] } }`.
- **Auth middleware**: `401` with `{ "success": false, "message": "Token has expired", "error": "tokenExpired" }` (also `noToken`, `tokenInvalid`). Clients refresh on `tokenExpired`.

Rate-limited requests (`429`) return `{ "success": false, "message": "Too many ... Please try again ..." }`.

---

## Rate Limits

| Endpoint Group | Limit | Window |
|---------------|-------|--------|
| General API (all routes, per IP; skips `/api-docs`, `/ping` and localhost) | 500 req | 5 min |
| Login (`/authenticate/login`, `/authenticate/google`) | 10 req | 15 min |
| Signup (`/authenticate/signup`) | 10 req | 1 hour |
| Send code (`/authenticate/sendotp`) | 5 req | 15 min |
| Email verification (`/authenticate/verify-email`, `/verify-email-link`) | 10 req | 15 min |
| Resend confirmation (`/authenticate/resend-verification`) | 3 req | 1 hour |
| Free question paper (`POST /question-paper/public/generate`) | 20 req | 1 hour |
| Paper swap and availability (`/question-paper/swap`, `/public/swap`, `/public/availability`) | 150 req | 1 hour |
| Board Sprint orders (per user) | 15 req | 10 min |
| Board Sprint parent pay links (per link and address) | 20 req | 10 min |
| Board Sprint quick account | 10 req | 1 hour |
| Board Sprint interest and requests | 30 req | 10 min |
| Password reset (`/authenticate/reset-password-token`, `/reset-password`) | 5 req | 15 min |
| Email change (`/profile/email/request-change`, `/confirm-change`) | 10 req | 15 min |
| Public challenge view (`GET /challenges/:code`) | 120 req | 10 min |
| Public challenge play (`POST /challenges/:code/attempts`) | 20 req | 10 min |
| Class link join info (`GET /teacher-classes/join/:code`) | 120 req | 10 min |
| Inline feedback (`/inline-feedback`) | 10 req | 1 min |
| Feedback form (`POST /feedback`; per signed-in user, per IP for guests) | 10 req (signed in) / 5 req (guests) | 1 hour |
| Demo school sign-in (`POST /demo/login`) | 20 req | 1 hour |
| AI System model test (`/admin/system/llm/test`) | 10 req | 1 min |
| AI System switch / reset (`/admin/system/llm/active`, `/reset`) | 5 req | 10 min |
| AI System per-feature model (`/admin/system/llm/features/*`) | 20 req | 10 min |

Most limiters send the IETF draft-8 `RateLimit` and `RateLimit-Policy` headers instead of the legacy `X-RateLimit-*` headers. A rate-limited request gets `429`.

---

## Appendix: Data Models

### User
```typescript
{
  _id: string;
  userName: string;
  name: string;
  email: string;
  accountType: "Student" | "Teacher" | "Principal" | "Parent" | "SuperAdmin" | "NormalUser";
  image?: string;
  class?: string[];        // Class ObjectIds
  emailVerified?: boolean; // false after an email signup until the emailed link is clicked; true for Google signups
  acquisition?: {          // first-touch attribution sent at signup (UserAcquisition)
    source?: "referral" | "challenge" | "class" | "organic";
    ref?: string;
    utmSource?: string; utmMedium?: string; utmCampaign?: string;
    landingPath?: string; firstSeenAt?: Date;
  };
  createdAt: Date;
  updatedAt: Date;
}
```

### Session
```typescript
{
  _id: string;
  userId: string;
  classId: string;
  subject: string;
  chapter: string;
  questionType: "mcq" | "fillblanks";
  difficulty: "Easy" | "Medium" | "Hard";
  score: number;
  totalcorrectquestions: number;
  totalquestions: number;
  createdAt: Date;
  endedAt?: Date;          // set when the session is finished
}
```

### Question
```typescript
{
  _id: string;
  chapterId: string;
  topicIds: string[];
  questionText: string;
  options?: string[];
  correctAnswer: string;
  explanation: string;
  questionType: "mcq" | "fillblanks";
  difficulty: "Easy" | "Medium" | "Hard";
}
```

### UserAnswer
```typescript
{
  _id: string;
  sessionId: string;
  userId: string;
  questionId: string;
  subjectId: string;
  chapterId: string;
  selectedOption: string;
  selectedAnswer: string;
  isCorrect: boolean;
  timeSpent: number;       // seconds
  difficulty: "easy" | "medium" | "hard";
  batchNumber: number;
  sessionSequence: number;
  createdAt: Date;
}
```

### Quiz
```typescript
{
  _id: string;
  createdBy: string;
  title: string;
  description?: string;
  classId: string;
  subjectId: string;
  chapterIds: string[];
  sectionIds: string[];
  settings: {
    timeLimit: number | null;   // minutes
    shuffleQuestions: boolean;
    shuffleOptions: boolean;
    showAnswersAfter: "immediately" | "submission" | "deadline" | "never";
    allowedAttempts: number;
    passingPercentage: number;
    deadline: Date | null;
  };
  status: "draft" | "published" | "closed";
  totalQuestions: number;
  totalMarks: number;
  publishedAt: Date | null;
  closedAt: Date | null;
  isDeleted: boolean;
  deletedAt: Date | null;
  createdAt: Date;
}
```

### Chapter
```typescript
{
  _id: string;
  name: string;
  classId: string;
  subjectId: string;
  description?: string;
  order: number;
  isActive: boolean;
  hidden: boolean;
  ragIndexed: boolean;     // PDF finished indexing in the vector DB
  createdAt: Date;
}
```

### Topic
```typescript
{
  _id: string;
  title: string;
  slug: string;
  description?: string;
  keywords: string[];
  status: "active" | "inactive";
  createdAt: Date;
  updatedAt: Date;
}
```

Topics are linked to chapters through a separate chapter-topic mapping (with an `order`), so a topic has no `chapterId` of its own.

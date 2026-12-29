---
title: "AskAide AI - Error Handling"
description: "The backend error-handling contract: response format, HTTP status codes, common error scenarios, Mongoose errors, and logging."
sidebar_position: 380
---

# AskAide AI - Error Handling

**Last Updated:** 2026-12-29

---

## Error Response Format

Most API errors follow this structure (the sign-in guards, request validation and rate limiters differ slightly, as shown below):

```json
{
  "success": false,
  "message": "Human-readable error message",
  "code": "MACHINE_READABLE_CODE"
}
```

`code` is a stable string the frontend can branch on (for example `NOT_SECTION_TEACHER`). An error the server did not expect is answered with a generic `500` (`INTERNAL_ERROR`): stack traces, database text and paths stay in the server log and are never sent to the client, in any environment.

---

## HTTP Status Codes

| Code | Name | When Used |
|------|------|-----------|
| `200` | OK | Successful GET, PUT, PATCH |
| `201` | Created | Successful POST (resource created) |
| `400` | Bad Request | Validation errors, missing fields |
| `401` | Unauthorized | Missing or invalid JWT token |
| `403` | Forbidden | Valid auth but insufficient permissions, or a feature not unlocked yet (e.g., class report before 10 students practised); a cookie-signed request from an untrusted origin (`CSRF_ORIGIN`) |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Duplicate resource (e.g., changing to an email another account uses), or a challenge attempt already claimed by another account |
| `410` | Gone | A teacher class link that has been turned off |
| `429` | Too Many Requests | Rate limit exceeded, or a daily AI limit reached (`AI_DAILY_LIMIT`) |
| `500` | Internal Server Error | Unexpected server errors |
| `502` | Bad Gateway | AI Service returned an error (proxied via AppError) |
| `503` | Service Unavailable | The demo school is being rebuilt (`DEMO_NOT_READY`) |
| `504` | Gateway Timeout | AI Service did not respond within timeout (AbortController) |

---

## Common Error Scenarios

### Validation Errors (400)
```json
{
  "success": false,
  "message": "Validation failed",
  "error": {
    "errors": [
      { "field": "email", "message": "Email is required" },
      { "field": "password", "message": "Password must be at least 8 characters" }
    ]
  }
}
```

### Authentication Errors (401)
```json
{
  "success": false,
  "message": "No token found",
  "error": "noToken"
}
```

```json
{
  "success": false,
  "message": "Token has expired",
  "error": "tokenExpired"
}
```

`error` is `noToken`, `tokenExpired` or `tokenInvalid`, so a client can tell an expired token from a bad one.

### Authorization Errors (403)
```json
{
  "success": false,
  "message": "This is a protected route for SuperAdmin only"
}
```

### Not Found Errors (404)
```json
{
  "success": false,
  "message": "Chapter not found"
}
```

### Conflict Errors (409)
```json
{
  "success": false,
  "message": "Another account already uses this email",
  "code": "EMAIL_TAKEN"
}
```

### Rate Limit Errors (429)
```json
{
  "success": false,
  "message": "Too many login attempts. Please try again after 15 minutes."
}
```

A per-user daily AI limit (teacher AI generations, AI insights) answers `429` with `code: "AI_DAILY_LIMIT"` and a message saying when it resets (midnight IST). Teacher generation routes also send `X-Daily-Limit` and `X-Daily-Remaining` headers.

### Codes added in late 2026

| Code | Status | Meaning |
|------|--------|---------|
| `CSRF_ORIGIN` | 403 | A state-changing request signed in by cookie only, from an origin that is not on the allowlist |
| `VERIFY_LINK_INVALID` | 400 | The email confirmation link expired or was already used |
| `NOT_SECTION_TEACHER` | 403 | Attendance or marks written by a teacher who is not this section's class teacher, timetabled teacher or substitute; the message names who can |
| `WRONG_CLASS` | 400 | A fee structure billed to a student of another class, or one with no section |
| `CLASS_REQUIRED` / `CLASS_NOT_FOUND` | 400 / 404 | A fee structure created without a class, or with an unknown one |
| `ALREADY_PROMOTED` / `LATER_YEAR_PROMOTED` / `PLAN_CHANGED` | 409 | Year-end promotion already done for the year, a later year already promoted, or class lists changed since the preview (nothing written) |
| `UNDO_TOO_LATE` / `ALREADY_UNDONE` | 409 | A promotion can be undone for 30 days, and once |
| `BAD_ACADEMIC_YEAR` / `BAD_MEDIUM` | 400 | An academic year that is not two consecutive years, or a medium outside the UDISE+ list |
| `NOT_A_SCHOOL_TEACHER` | 400 | A class teacher who is not a teacher of the section's school |
| `ALERT_NOT_FOUND` | 404 | An absence message id that is not in the caller's school |
| `INVALID_PHONE` | 400 | A feedback reply number that is not a 10-digit mobile number |
| `NO_DAILY_CHALLENGE` / `NO_VALID_ANSWERS` | 404 / 400 | Completing a daily challenge that does not exist, or with no valid answer |
| `DEMO_NOT_READY` | 503 | The demo school is being rebuilt or repaired |

---

## Current Error Handling Implementation

The project uses a centralized error handling system with three components:

### 0. `fetchWithTimeout` & `proxyAiService` Utilities
Located in `src/shared/utils/requestContext.js`:
```javascript
fetchWithTimeout(url, options, timeoutMs)
// Wraps fetch with AbortController timeout (default 30s).
// Clears timer in .finally() to prevent lingering listeners.

proxyAiService(url, options, timeoutMs)
// Calls fetchWithTimeout, then on non-ok response attempts to
// parse { detail } from the AI Service error body. Throws AppError
// with status 502 (AI_SERVICE_ERROR) or 504 (AI_TIMEOUT).
```
These are used by `content.service.js` (AI Service calls with 120s timeout for uploads) and `aiInsights.service.js` (AI insights calls, which sit behind a cache and a daily limit).

### 1. `AppError` Custom Class
Located in `src/shared/middleware/errorHandler.js`:
```javascript
class AppError extends Error {
  constructor(message, statusCode = 500, code = 'INTERNAL_ERROR') {
    super(message);
    this.statusCode = statusCode;
    this.code = code;
    this.isOperational = true;
  }
}

// Usage
throw new AppError('Chapter not found', 404, 'CHAPTER_NOT_FOUND');
```

### 2. `asyncHandler` Wrapper
Exported from `src/shared/middleware/errorHandler.js`:
```javascript
const asyncHandler = (fn) => (req, res, next) => {
  Promise.resolve(fn(req, res, next)).catch(next);
};

// Usage in routes
router.get('/:id', asyncHandler(async (req, res) => {
  const chapter = await Chapter.findById(req.params.id);
  if (!chapter) throw new AppError('Not found', 404);
  sendSuccess(res, 'Chapter found', chapter);
}));
```

### 3. Global Error Middleware
Registered last in `index.js` middleware chain:
```javascript
const errorHandler = (err, req, res, next) => {
  // Logs the error with its stack, then maps known cases:
  // Mongoose ValidationError -> 400, CastError -> 400, duplicate key -> 409,
  // JWT errors -> 401, any error with a numeric statusCode -> that status.
  // Anything else becomes a generic 500 with no internals in the body.
  res.status(statusCode).json({ success: false, message, code });
};
```

### 4. Response Helper
All successful responses use `sendSuccess()` from `src/shared/utils/responseHandler.js`:
```javascript
sendSuccess(res, message, data, statusCode);
// Output: { success: true, message: "...", data: ... }
```

---

## Mongoose-Specific Errors

### CastError (Invalid ObjectId)
```javascript
// Thrown when: findById('invalid-id')
{
  "success": false,
  "message": "Invalid id",
  "code": "INVALID_ID"
}
```

### ValidationError (Schema Validation)
```javascript
// Thrown when: required field missing
{
  "success": false,
  "message": "Path `email` is required.",
  "code": "VALIDATION_ERROR"
}
```

### Duplicate Key Error (E11000)
```javascript
// Thrown when: unique constraint violated
{
  "success": false,
  "message": "Duplicate value for field: email",
  "code": "DUPLICATE_KEY"
}
```

---

## Error Logging

### Current Implementation
- Winston logger with daily rotate file transport (`winston-daily-rotate-file`)
- Custom `apiLogger` middleware logs requests (method, path, status code, duration); health checks and crawler noise are skipped. It saves non-GET requests and errors to MongoDB, with the response body for errors only
- API logs buffered via `apiLogBuffer.js` and flushed on shutdown (SIGTERM/SIGINT)
- Correlation IDs tracked per request via `requestContext.js`
- Log files stored in `logs/` directory
- Console output always, plus Grafana Loki when `LOKI_HOST` is set
- Passwords, tokens, one-time codes and contact details are masked in saved request bodies

A request that arrives with MongoDB operator keys (`$ne`, `$where` and so on) in its body, query or params is logged as a warning with the removed key paths (never the values), and the keys are stripped before the request reaches a controller. OTP mail logs do not carry the email address.

---

## Client-Side Error Handling

### Recommended Approach
```javascript
// API client wrapper
const api = async (url, options = {}) => {
  try {
    const response = await fetch(url, {
      ...options,
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${getToken()}`,
        ...options.headers
      }
    });
    
    const data = await response.json();
    
    if (!data.success) {
      throw new Error(data.message);
    }
    
    return data;
  } catch (error) {
    // Handle network errors
    if (!error.message) {
      throw new Error('Network error. Please check your connection.');
    }
    throw error;
  }
};
```

---


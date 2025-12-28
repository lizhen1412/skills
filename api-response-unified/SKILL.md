---
name: api-response-unified
description: Enforce a strict POST-only unified API response schema with exactly code/data/error and shared error-code conventions.
metadata:
  short-description: Unified API response (POST-only)
---


# skill_api_response_unified

## 1. Purpose

Implement a **Unified API Response Format** for any backend service so that **every API endpoint** (success or failure) returns a consistent, predictable JSON body.

This skill is **language- and framework-agnostic** and can be implemented in Java, Python, Go, Node.js, PHP, etc.

---

## 2. Strict Response Schema (Non-Negotiable)

Every API response **MUST** be a JSON object with **exactly three keys**:

```json
{
  "code": 0,
  "data": null,
  "error": null
}
```

### Field definitions

- `code` (integer, required)
  - `0` means **success**
  - any non-zero value means **failure**
- `data` (any JSON type or `null`, required)
  - on success: contains business data (object/array/string/number/etc.)
  - on failure: usually `null`
- `error` (string or `null`, required)
  - on success: **must be `null`**
  - on failure: **must be a human-readable error message**
  - must not leak internal details (stack traces, SQL, secrets)

### Hard constraints (must follow)

- Always return **exactly** `code`, `data`, and `error`
- Do **not** add any other fields (`message`, `success`, `timestamp`, `traceId`, etc.)
- If `code == 0`, then `error == null`
- If `code != 0`, then `error` must be a non-empty string (unless explicitly justified)

------

## 3. Error Code Policy (Recommended)

You may customize codes, but keep **semantic ranges** stable.

### Recommended ranges

- `0` → success
- `1` → default/general failure (unknown or generic errors)
- `4000–4999` → parameter/validation errors
- `1000–1999` → business rule errors
- `2000–2999` → data/database errors
- `3000–3999` → system errors

### Minimal cross-project code set

| Name           | code | Default `error` message     |
| -------------- | ---- | --------------------------- |
| SUCCESS        | 0    | `null`                      |
| ERROR          | 1    | `"error"`                   |
| PARAM_ERROR    | 4000 | `"Invalid parameters"`      |
| NOT_FOUND      | 1000 | `"Resource not found"`      |
| ALREADY_EXISTS | 1001 | `"Resource already exists"` |
| BUSINESS_ERROR | 1002 | `"Business rule violation"` |
| DATABASE_ERROR | 2000 | `"Database error"`          |
| SYSTEM_ERROR   | 3000 | `"System error"`            |

------

## 4. Required Components (Language-Independent)

Implement a unified response utility consisting of:

### 4.1 Response type / struct / DTO

Recommended name: `ApiResponse<T>` (generic if the language supports it)

Required fields:

- `code: int`
- `data: T | any | null`
- `error: string | null`

### 4.2 Factory helpers (strongly recommended)

Different languages will implement these as static methods, class methods, constructors, or standalone functions. The behavior must match.

#### Success helpers

- `success(data = null)`
  → `{code: 0, data: <data>, error: null}`
- `successMsg(message)` (optional)
  → `{code: 0, data: <message>, error: null}`

#### Failure helpers

- `error(code, message)`
  → `{code: <code>, data: null, error: <message>}`
- `errorMsg(message)`
  → `{code: 1, data: null, error: <message>}`
- `paramError(message)`
  → `{code: 4000, data: null, error: <message>}`
- `paramEmpty(paramName)`
  → `{code: 4000, data: null, error: "<paramName> is required"}`
- `paramFormat(paramName)`
  → `{code: 4000, data: null, error: "<paramName> has invalid format"}`
- `notFound(resourceName)`
  → `{code: 1000, data: null, error: "<resourceName> not found"}`
- `alreadyExists(resourceName)`
  → `{code: 1001, data: null, error: "<resourceName> already exists"}`
- `businessError(message, data = null)`
  → `{code: 1002, data: <data>, error: <message>}`
- `databaseError(message)`
  → `{code: 2000, data: null, error: <message>}`
- `systemError(message = "System error")`
  → `{code: 3000, data: null, error: <message>}`

### 4.3 Helper predicates (not serialized)

Optional but recommended:

- `isSuccess()` / `isFailed()`

These are internal convenience methods and should **not** appear in JSON output.

### 4.4 Serialization requirement

Your response type must serialize to JSON with **exact keys**:

- `code`
- `data`
- `error`

------

## 5. HTTP Method Policy

This project uses **POST-only APIs**.

- All examples and templates in this skill must use **POST**
- Do not include any **GET** examples to avoid confusing code generation systems or future AI prompts

------

## 6. HTTP Status Strategy

### Default strategy (recommended for simplicity)

- Always return **HTTP 200**
- Success/failure is determined by the JSON `code`

### Optional strategy (team decision)

You may use HTTP statuses while still keeping the JSON schema:

- 400 for parameter errors
- 401/403 for authentication/authorization errors
- 404 for not found
- 500 for system errors

**Important:** even if you use HTTP status codes, the body must remain `{code,data,error}`.

------

## 7. Integration Patterns (Framework-Agnostic)

### 7.1 Return directly from handlers/controllers

- Each endpoint returns `ApiResponse.success(...)` or `ApiResponse.error(...)`

### 7.2 Global exception mapping (highly recommended)

Implement a global exception handler/middleware that:

- Converts uncaught exceptions → `systemError(...)`
- Converts validation exceptions → `paramError(...)`
- Converts “resource not found” exceptions → `notFound(...)`
- Logs internal detail while returning a safe `error` string to clients

This ensures clients never receive framework-default HTML errors or inconsistent JSON.

------

## 8. Acceptance Criteria (Must Pass)

### 8.1 Schema checks

-  Every response has exactly 3 fields: `code`, `data`, `error`
-  When `code == 0`, `error == null`
-  When `code != 0`, `error` is a non-empty string (unless explicitly justified)
-  No additional keys appear

### 8.2 Behavior checks (examples)

-  `success({"a":1})` → `{"code":0,"data":{"a":1},"error":null}`
-  `paramEmpty("name")` → `{"code":4000,"data":null,"error":"name is required"}`
-  Unhandled exception → `{"code":3000,"data":null,"error":"System error"}` (or your chosen default message)

------

## 9. POST-Only Example Scenarios (No GET)

> These are conceptual examples to clarify behavior. They use POST only.

### 9.1 Success scenario (POST)

- Endpoint: `POST /api/ping`
- Response body:

```json
{"code":0,"data":{"pong":true},"error":null}
```

### 9.2 Validation error scenario (POST)

- Endpoint: `POST /api/demo/validate`
- Rule: if request body misses field `name`
- Response body:

```json
{"code":4000,"data":null,"error":"name is required"}
```

------

## 10. AI Implementation Prompt Template (POST-Only)

Copy/paste this template to instruct an AI to implement the skill in any stack:

```text
Implement a Unified API Response Format for <LANGUAGE> using <FRAMEWORK>.

Return JSON with exactly:
{"code": int, "data": any|null, "error": string|null}

Rules:
- code=0 success; non-zero failure
- success => error must be null
- failure => data usually null; error is human-readable
- do not add extra fields beyond code/data/error
- this project uses POST-only APIs. Do not generate GET endpoints.

Implement:
1) ApiResponse<T> (or equivalent) with code/data/error
2) Factory helpers:
   success(data=None), error(code,msg), errorMsg(msg),
   paramError(msg), paramEmpty(name), paramFormat(name),
   notFound(resource), alreadyExists(resource),
   businessError(msg, data=None), databaseError(msg), systemError(msg="System error")
3) ResultCode enum with the minimal code set and messages
4) Optional: global exception handler that converts framework errors into ApiResponse
5) Provide 2 POST endpoint examples:
   - POST /api/ping  -> success response
   - POST /api/demo/validate -> paramEmpty("name") if missing field

Constraints:
- Keep JSON schema exactly three fields
- Avoid heavy dependencies
- Provide complete code and file layout
```

------

## 11. Versioning

- v1.0.0: Defines strict `code/data/error` schema, recommended error code ranges, factory helpers, POST-only examples, and integration guidance


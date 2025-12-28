---
name: header-token-auth
description: |
  Implement or review header-based opaque token authentication across web frameworks. Use when a user asks to read tokens from HTTP headers (Authorization Bearer/Token/X-Token), build middleware/filters, validate tokens against server-side storage, inject current user into request context, enforce roles/permissions, implement logout/revoke, or support optional authentication (Django/DRF, Gin, Spring, etc).
---

# Header Token Auth

## Overview

Implement consistent, header-only token auth with optional user context injection and role checks across frameworks.

## Workflow

1. Clarify requirements: token type (opaque vs JWT), storage (DB/Redis), TTL, refresh, optional auth, role model, response schema.
2. Define header extraction rules and precedence.
3. Implement a shared extractor and a validator service.
4. Add a framework hook (middleware/filter/aspect) to extract, validate, inject context, and update usage.
5. Enforce role or permission checks for restricted routes.
6. Implement logout/revoke and token cleanup.
7. Add tests for header variants, expiration, role failure, and optional auth.

## Header Extraction Rules

- Read only from HTTP headers; do not accept query params or cookies unless explicitly required.
- Precedence order:
  1) Authorization: Bearer <token>
  2) Token: <token>
  3) X-Token: <token>
- Trim whitespace and ignore empty values.

```python
def extract_token(headers):
    auth = headers.get("Authorization")
    if auth and auth.startswith("Bearer "):
        return auth[7:].strip()
    for key in ("Token", "X-Token"):
        val = headers.get(key)
        if val and val.strip():
            return val.strip()
    return None
```

## Validation Contract

- If token is missing:
  - If optional, continue without user context.
  - If required, return 401.
- If token is invalid or expired, return 401.
- If user is disabled or role is insufficient, return 403.
- Admin/permission failure returns 403; token missing/invalid/expired returns 401.

## Context Injection

- Set request context keys consistently: current_user, current_user_id, current_token.
- Provide helper accessors for handlers/controllers.

## Framework Patterns

### Django / DRF

- Prefer a DRF Authentication class for API endpoints.
- Use middleware only if non-DRF views must share the same logic.

```python
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

class HeaderTokenAuthentication(BaseAuthentication):
    def authenticate(self, request):
        token = extract_token(request.headers)
        if not token:
            return None
        user = validate_token(token)
        if not user:
            raise AuthenticationFailed("invalid token")
        request.current_token = token
        return (user, token)
```

### Gin (Go)

- Use middleware to extract, validate, and store user context in gin.Context.

```go
func HeaderTokenAuth(optional bool) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := ExtractToken(c.Request.Header)
        if token == "" && optional {
            c.Next()
            return
        }
        if token == "" {
            c.AbortWithStatusJSON(401, gin.H{"error": "missing token"})
            return
        }
        user := ValidateToken(token)
        if user == nil {
            c.AbortWithStatusJSON(401, gin.H{"error": "invalid token"})
            return
        }
        c.Set("current_user", user)
        c.Set("current_user_id", user.ID)
        c.Set("current_token", token)
        c.Next()
    }
}
```

### Spring (Generic)

- Use a filter/interceptor/aspect to extract and validate, then set request attributes.

## Storage Model (Opaque Tokens)

- Store at least: token, user_id, expires_at, status, created_at.
- Optionally store: last_used_at, usage_count, ip/device, token_type.
- For single-token-per-user, store token fields on the user record instead of a token table.

## CORS Considerations

- If using Token or X-Token headers, allow them in CORS configuration.

## Logout / Revoke

- Revoke by deleting the token or marking it revoked.
- Make logout idempotent (revoking a missing token should still succeed).

## Tests

- Verify header precedence and case variations.
- Verify missing token behavior for optional and required routes.
- Verify invalid, expired, and revoked tokens.
- Verify role or permission failures.
- Verify context injection fields are set correctly.

## Security Checklist

- Require HTTPS.
- Use long, random, non-guessable tokens (prefer 256-bit random over UUID).
- Rate limit auth endpoints.
- Rotate tokens on login and support revocation.

---
name: rest-api
description: REST API design principles, HTTP conventions, and versioning. Use when designing REST endpoints, reviewing API contracts, or writing OpenAPI specs.
category: framework
tags: [rest, http, openapi, api-design]
version: 1.0.0
---

# REST API Skill

## URL Design

- Nouns, not verbs: `/users`, `/orders/{id}`, `/orders/{id}/items`
- Plural resource names; version in path prefix: `/v1/users`
- Use kebab-case: `/payment-methods` not `/paymentMethods`
- Avoid deep nesting (>2 levels); use query params for filtering: `GET /items?userId=123`

## HTTP Methods & Status Codes

| Method | Semantics | Status |
|--------|-----------|--------|
| GET | Read | 200 |
| POST | Create | 201 + Location header |
| PUT | Full replace | 200 / 204 |
| PATCH | Partial update | 200 |
| DELETE | Remove | 204 |

- `400` — validation error with field-level detail
- `401` — missing/invalid auth; `403` — not allowed
- `409` — duplicate create or optimistic lock failure
- `422` — semantically invalid; `429` — rate limited with `Retry-After`

## Error Response (RFC 7807)

```json
{
  "type": "https://example.com/errors/validation",
  "title": "Validation Failed",
  "status": 400,
  "errors": [{ "field": "email", "message": "must be a valid email" }]
}
```

## Pagination

```json
{
  "data": [...],
  "meta": { "total": 150, "page": 1, "per_page": 20, "next_cursor": "..." }
}
```

- Cursor-based for large/live datasets; offset for simple admin UIs

## Idempotency

- `POST` mutations should accept `Idempotency-Key` header
- Cache key + response; replay on duplicate within 24h TTL

## Versioning Strategy

- URL versioning (`/v1/`) for public APIs
- Never remove a field without a deprecation period

# API Design Standards

## Versioning

- All endpoints must be prefixed with `/api/v{n}/`
- Breaking changes require a new version — never modify existing versioned contracts
- Deprecated endpoints must return `Deprecation` and `Sunset` headers per RFC 8594

## Request / Response Shape

- Use snake_case for all JSON field names
- Timestamps must be ISO 8601 with UTC timezone (`2025-01-15T14:30:00Z`)
- Monetary amounts are integers in **cents** — never floats
- Percentages and ratios are decimals (e.g., `0.43` for 43%)

## HTTP Conventions

| Situation | Status Code |
|---|---|
| Successful read | 200 |
| Resource created | 201 with `Location` header |
| Async operation accepted | 202 |
| Validation failure | 422 with field-level errors |
| Business rule violation | 409 |
| Not found | 404 |
| Unauthorized | 401 |
| Forbidden (has auth, lacks permission) | 403 |

## Pagination

All list endpoints must support cursor-based pagination:
```json
{
  "data": [...],
  "pagination": {
    "cursor": "eyJpZCI6MTIzfQ==",
    "has_more": true,
    "total_count": 847
  }
}
```

## Standard Error Envelope

```json
{
  "error": {
    "code": "ELIGIBILITY_RULE_VIOLATION",
    "message": "Applicant DTI ratio exceeds maximum threshold",
    "details": {
      "field": "dti_ratio",
      "provided": 0.52,
      "maximum": 0.45
    },
    "request_id": "req_abc123"
  }
}
```

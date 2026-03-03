# Feature Spec: API Rate Limiting

**Status**: Ready for Development
**Author**: Platform Engineering
**Last Updated**: 2026-03-02
**Linked Issue**: #51

---

## Summary

Implement per-client rate limiting on all FinCorp API endpoints to protect against abuse, accidental runaway clients, and denial-of-service scenarios. Rate limit state is stored in Redis using a sliding window algorithm. Clients that exceed their limit receive a structured `429` response with retry guidance.

---

## Business Rules

### Limits by Client Tier

| Tier | Requests / Minute | Burst Allowance |
|---|---|---|
| `INTERNAL` | 600 | 100 |
| `PARTNER` | 120 | 30 |
| `SANDBOX` | 20 | 5 |

- Tier is determined from the validated JWT claim `client_tier`.
- If `client_tier` is absent or unrecognized, treat as `SANDBOX`.
- The eligibility check endpoint (`POST /api/v1/eligibility/check`) counts against the client's global limit — there is no per-endpoint sub-limit in v1.

### Sliding Window Algorithm

- Use a **sliding window log** with a 60-second window.
- Each request stores a timestamp entry in Redis with a TTL of 60 seconds.
- On each request: prune entries older than 60 seconds, count remaining entries, compare to limit.
- If count exceeds limit → reject with `429`.

### Burst Allowance

- Burst allowance is additive: a `PARTNER` client may send up to 150 requests in a single second if their 60-second window is otherwise empty.
- Burst is not a separate counter — it is simply the maximum instantaneous spike permitted within the window.

---

## API Contract

### Headers on Every Response

```
X-RateLimit-Limit: 120
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1740921600
```

- `X-RateLimit-Reset` is a Unix timestamp (UTC) for when the oldest entry in the window expires.

### 429 Response

**Status**: `429 Too Many Requests`

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Request rate limit exceeded. Please retry after the indicated time.",
    "details": {
      "limit": 120,
      "window_seconds": 60,
      "retry_after_seconds": 14
    },
    "request_id": "req_xyz789"
  }
}
```

- Also include `Retry-After: 14` HTTP header (seconds until window clears enough for one request).

---

## Implementation Notes

- Rate limiting must be implemented as a **FastAPI middleware** (`src/middleware/rate_limit.py`), not inline in route handlers.
- Redis client: use `redis.asyncio` (already in dependencies).
- Key format: `ratelimit:{client_id}` — client ID extracted from JWT `sub` claim.
- If Redis is unavailable, **fail open** (allow the request) and emit a `rate_limit_redis_unavailable` warning log. Do not block traffic due to a cache outage.
- All rate limit decisions must be logged at DEBUG level with `client_id`, `tier`, `count`, and `limit`.

---

## Non-Functional Requirements

- Overhead per request: < 5ms P99 (single Redis round-trip).
- Must be safe for horizontal scaling — no in-process counters.
- Must handle Redis `WRONGTYPE` errors gracefully (log + fail open).

---

## Out of Scope

- Per-endpoint rate limits (tracked in #58)
- IP-based rate limiting (tracked in #59)
- Admin override / allowlist (tracked in #60)
- Rate limit dashboards / alerting (tracked in #61)

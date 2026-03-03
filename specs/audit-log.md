# Feature Spec: Audit Log

**Status**: Ready for Development
**Author**: Platform Engineering
**Last Updated**: 2026-03-02
**Linked Issue**: #54

---

## Summary

Implement a durable, append-only audit log for all eligibility decisions made by the FinCorp platform. The audit log satisfies SOC 2 Type II and internal compliance requirements by providing a tamper-evident record of who requested what decision, what inputs were provided, and what outcome was produced — without storing PII in the application database.

---

## Business Rules

### What Must Be Logged

Every call to `POST /api/v1/eligibility/check` must produce exactly one audit event containing:

| Field | Description | PII? |
|---|---|---|
| `event_id` | UUID v4, generated per decision | No |
| `event_type` | Always `ELIGIBILITY_DECISION` | No |
| `occurred_at` | ISO 8601 UTC timestamp | No |
| `actor_id` | JWT `sub` claim of the requesting client | No |
| `client_tier` | JWT `client_tier` claim | No |
| `applicant_id` | Opaque applicant identifier (e.g., `app_abc123`) | No* |
| `loan_product` | Loan product enum value | No |
| `outcome` | `APPROVED` or `DENIED` | No |
| `rules_evaluated` | Full list of `RuleEvaluation` objects | No |
| `denial_reasons` | List of `DenialReason` objects (empty if approved) | No |
| `request_id` | Inbound `X-Request-ID` header value | No |

> \* `applicant_id` is an opaque system-generated token — it must not be a SSN, DOB, or any value that could be reverse-engineered to identify an individual.

### What Must Never Be Logged

- `credit_score` raw value (include only pass/fail per rule)
- `annual_income_cents`
- `monthly_debt_cents`
- `employment_months`
- `age`
- Any field tagged `# PII` in `models.py`

### Retention

- Audit events are retained for **7 years** per regulatory requirement.
- Events are immutable after write — no UPDATE or DELETE is permitted on the audit table.
- Events must be written to a **separate** audit database / schema, not the application transactional DB.

---

## Storage Contract

### Audit Event Schema (PostgreSQL)

```sql
CREATE TABLE audit_events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type      TEXT NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    actor_id        TEXT NOT NULL,
    client_tier     TEXT NOT NULL,
    applicant_id    TEXT NOT NULL,
    loan_product    TEXT NOT NULL,
    outcome         TEXT NOT NULL,
    rules_evaluated JSONB NOT NULL,
    denial_reasons  JSONB NOT NULL DEFAULT '[]',
    request_id      TEXT
);

-- No UPDATE or DELETE privileges granted on this table.
CREATE INDEX ON audit_events (applicant_id);
CREATE INDEX ON audit_events (occurred_at);
```

---

## API Contract

Audit events are **write-only** from the application's perspective. There is no read API in v1 — compliance teams access the audit DB directly via read replica.

### Internal Audit Logger Interface

```python
# src/audit/logger.py

def emit_eligibility_decision(
    *,
    actor_id: str,
    client_tier: str,
    applicant_id: str,
    loan_product: LoanProduct,
    outcome: EligibilityOutcome,
    rules_evaluated: list[RuleEvaluation],
    denial_reasons: list[DenialReason],
    request_id: str | None,
) -> None: ...
```

- This function must be called from the API route handler **after** `check_eligibility()` returns — not inside the business logic function.
- If the audit write fails, log at `CRITICAL` level and return `500` to the caller — **do not silently drop audit events**.

---

## Non-Functional Requirements

- Audit writes must complete within 50ms P99 (async, non-blocking).
- The audit DB connection must use a **write-only** database role (`audit_writer`) — this role has no SELECT, UPDATE, or DELETE privileges.
- Audit events must be written inside a database transaction that commits before the HTTP response is returned.

---

## Out of Scope

- Audit query / search API (tracked in #55)
- Audit event streaming to SIEM (tracked in #56)
- Audit log for non-eligibility endpoints (tracked in #57)
- Co-borrower audit events (tracked in #67)

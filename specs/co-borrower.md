# Feature Spec: Co-Borrower Eligibility

**Status**: Draft — Pending Legal Review
**Author**: Platform Engineering
**Last Updated**: 2026-03-02
**Linked Issue**: #67

---

## Summary

Extend the loan eligibility check to support a **co-borrower** (joint applicant) scenario. When a co-borrower is present, the eligibility engine combines financial attributes from both applicants according to FinCorp's joint underwriting rules and produces a single eligibility decision. This spec supersedes the "Out of Scope" note in `specs/loan-eligibility.md`.

---

## Business Rules

### When a Co-Borrower Changes the Decision

The following attributes are **combined** from primary and co-borrower:

| Attribute | Combination Method |
|---|---|
| `annual_income_cents` | Sum of both incomes |
| `monthly_debt_cents` | Sum of both monthly debts |
| `credit_score` | Use the **lower** of the two scores for decisioning |
| `employment_months` | Each applicant is evaluated independently; **both** must meet the minimum |

### Credit Score Rule (Joint)

- The decision credit score is `min(primary.credit_score, co_borrower.credit_score)`.
- Both scores must be individually valid (300–850).
- The `CREDIT_SCORE_MINIMUM` rule is evaluated against the combined (lower) score.

### DTI Rule (Joint)

- Combined monthly debt = `primary.monthly_debt_cents + co_borrower.monthly_debt_cents`
- Combined monthly gross income = `(primary.annual_income_cents + co_borrower.annual_income_cents) / 12`
- DTI = combined monthly debt / combined monthly gross income
- Standard DTI threshold applies.

### Employment Rule (Joint)

- Both applicants must independently meet `MIN_EMPLOYMENT_MONTHS` (24 months).
- If either fails, the rule fails with the failing applicant identified in the denial reason.

### Age & Residency (Joint)

- Both applicants must independently be 18+ and US residents.
- If either fails, the rule fails with the failing applicant identified in the denial reason.

### Loan-to-Income Rule (Joint)

- Uses combined annual income: `loan_amount_cents / (primary.annual_income_cents + co_borrower.annual_income_cents)`
- Max multiple remains 4x.

---

## API Contract

### Request

`POST /api/v1/eligibility/check`

The existing request schema is extended with an optional `co_borrower` field. Single-applicant requests remain fully backward compatible.

```json
{
  "applicant": {
    "id": "app_abc123",
    "credit_score": 680,
    "annual_income_cents": 6000000,
    "monthly_debt_cents": 150000,
    "employment_months": 30,
    "age": 29,
    "is_us_resident": true,
    "employment_type": "W2"
  },
  "co_borrower": {
    "id": "app_xyz456",
    "credit_score": 740,
    "annual_income_cents": 4500000,
    "monthly_debt_cents": 80000,
    "employment_months": 48,
    "age": 31,
    "is_us_resident": true,
    "employment_type": "W2"
  },
  "loan_request": {
    "amount_cents": 3500000,
    "loan_product": "STANDARD_PERSONAL"
  }
}
```

### Response

The response shape is unchanged. `applicant_id` in the decision refers to the **primary** applicant. A new `co_borrower_id` field is added to `EligibilityDecision`.

```json
{
  "eligibility_decision": {
    "outcome": "APPROVED",
    "applicant_id": "app_abc123",
    "co_borrower_id": "app_xyz456",
    "loan_product": "STANDARD_PERSONAL",
    "rules_evaluated": [
      { "rule": "CREDIT_SCORE_MINIMUM", "passed": true, "value": 680 },
      { "rule": "DTI_MAXIMUM", "passed": true, "value": 0.22 },
      { "rule": "EMPLOYMENT_DURATION", "passed": true, "value": 30 },
      { "rule": "US_RESIDENCY", "passed": true, "value": true },
      { "rule": "LOAN_TO_INCOME_RATIO", "passed": true, "value": 0.33 }
    ],
    "denial_reasons": [],
    "evaluated_at": "2026-03-02T10:00:00Z"
  }
}
```

### Denial Reason with Applicant Context

When a rule fails for a specific applicant, the denial reason must identify which applicant caused the failure:

```json
{
  "rule": "EMPLOYMENT_DURATION",
  "message": "Co-borrower employment duration 18 months is below minimum of 24",
  "code": "INSUFFICIENT_EMPLOYMENT_HISTORY",
  "applicant_context": "CO_BORROWER"
}
```

`applicant_context` values: `PRIMARY`, `CO_BORROWER`, `COMBINED` (for DTI, LTI rules).

---

## Model Changes

- `EligibilityRequest.co_borrower`: `ApplicantInput | None = None` — optional, defaults to `None` for backward compatibility.
- `EligibilityDecision.co_borrower_id`: `str | None = None`
- `DenialReason.applicant_context`: `ApplicantContext | None = None` — new optional enum field.

---

## Non-Functional Requirements

- Single-applicant requests must not regress in latency.
- Co-borrower requests must remain deterministic and pure (no I/O).
- Both applicant IDs must appear in audit log events.

---

## Out of Scope

- Three or more applicants (not permitted under current underwriting policy)
- Co-borrower with a different loan product than the primary
- Removing a co-borrower after submission (amendment flow, tracked in #72)

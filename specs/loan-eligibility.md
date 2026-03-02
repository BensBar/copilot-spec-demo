# Feature Spec: Loan Eligibility Check

**Status**: Ready for Development  
**Author**: Platform Engineering  
**Last Updated**: 2025-11-01  
**Linked Issue**: #42

---

## Summary

Implement a synchronous loan eligibility check endpoint that evaluates an applicant's eligibility for a given loan product based on FinCorp's underwriting rules. This is a decision-support tool — it does not approve or deny loans, it computes eligibility based on objective criteria.

---

## Business Rules

### Credit Score
| Rule | Value |
|---|---|
| Minimum FICO score | 620 |
| Preferred FICO score (better rates) | 720+ |
| Maximum FICO score (validation) | 850 |

### Debt-to-Income (DTI) Ratio
| Rule | Value |
|---|---|
| Maximum DTI for standard products | 0.45 (45%) |
| Maximum DTI for FHA products | 0.50 (50%) |

### Employment
- Applicant must have been continuously employed for at least 24 months
- Self-employed applicants require 2 years of verified tax returns
- On any form of income assistance, minimum income verification required

### Loan Amount
- Minimum loan: $5,000 (500,000 cents)
- Maximum loan: $500,000 (50,000,000 cents)
- Loan amount cannot exceed 4x annual gross income

### Regulatory Constraints
- Applicants must be 18+ years old
- Must be a US resident (citizenship or valid visa status)

---

## API Contract

### Request

`POST /api/v1/eligibility/check`

```json
{
  "applicant": {
    "id": "app_abc123",
    "credit_score": 720,
    "annual_income_cents": 8500000,
    "monthly_debt_cents": 180000,
    "employment_months": 36,
    "age": 32,
    "is_us_resident": true,
    "employment_type": "W2"
  },
  "loan_request": {
    "amount_cents": 2500000,
    "loan_product": "STANDARD_PERSONAL"
  }
}
```

### Response — Approved

```json
{
  "eligibility_decision": {
    "outcome": "APPROVED",
    "applicant_id": "app_abc123",
    "loan_product": "STANDARD_PERSONAL",
    "rules_evaluated": [
      { "rule": "CREDIT_SCORE_MINIMUM", "passed": true, "value": 720 },
      { "rule": "DTI_MAXIMUM", "passed": true, "value": 0.25 },
      { "rule": "EMPLOYMENT_DURATION", "passed": true, "value": 36 },
      { "rule": "LOAN_TO_INCOME_RATIO", "passed": true, "value": 0.29 }
    ],
    "evaluated_at": "2025-11-01T14:30:00Z"
  }
}
```

### Response — Denied

```json
{
  "eligibility_decision": {
    "outcome": "DENIED",
    "applicant_id": "app_abc123",
    "denial_reasons": [
      {
        "rule": "CREDIT_SCORE_MINIMUM",
        "message": "Credit score 580 is below minimum of 620",
        "code": "CREDIT_SCORE_TOO_LOW"
      }
    ],
    "rules_evaluated": [...],
    "evaluated_at": "2025-11-01T14:30:00Z"
  }
}
```

---

## Non-Functional Requirements

- P99 latency < 200ms (no external calls — pure computation)
- All decisions must be audit-logged (see security spec)
- The endpoint is idempotent — same input always produces same output
- No state is persisted by this endpoint (decisions stored by caller)

---

## Out of Scope

- Manual underwriting override workflow
- Rate/pricing calculation
- Hard credit pull (this is a soft-check only)
- Multi-applicant (co-borrower) scenarios — tracked in #67

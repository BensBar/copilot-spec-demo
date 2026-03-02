# Security & Compliance Requirements

## Authentication & Authorization

- All API endpoints require a valid JWT bearer token (RS256)
- Token validation must check: signature, expiry, issuer (`iss`), audience (`aud`)
- Use the `require_permission()` dependency from `src/auth/dependencies.py`
- Never implement auth logic inline — always use the shared dependency

## PII Handling

- Fields containing PII must be annotated with `# PII` inline comment
- PII fields: `ssn`, `date_of_birth`, `email`, `phone_number`, `address`, `full_name`
- SSN: store only last 4 digits in application DB. Full SSN goes to encrypted vault only.
- Mask PII in all logs: use `structlog`'s `redact` processor already configured in `src/logging_config.py`

## Input Validation

- Reject any input exceeding defined max lengths (see model definitions)
- Validate all enum values server-side — never trust client-provided strings
- Credit scores must be validated in range 300–850
- DTI ratio must be validated in range 0.0–1.0
- Loan amounts must be positive integers (cents)

## OWASP Top 10 Compliance

When generating code, ensure:
- **A01 Broken Access Control**: Every endpoint has explicit permission check
- **A02 Cryptographic Failures**: No PII at rest without encryption
- **A03 Injection**: All DB queries parameterized, no string interpolation
- **A04 Insecure Design**: Business logic in service layer, not controllers
- **A07 Auth Failures**: JWT validation non-negotiable on every request

## Audit Logging

All eligibility decisions must emit an audit event:
```python
audit_logger.info(
    "eligibility_decision",
    applicant_id=applicant.id,
    decision=decision.outcome,
    loan_product=loan_product.id,
    rules_evaluated=decision.rules_evaluated,
    actor=current_user.id,
)
```

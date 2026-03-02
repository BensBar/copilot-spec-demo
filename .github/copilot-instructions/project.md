# FinCorp Engineering — Copilot Project Spec

## Project Context

You are assisting engineers at **FinCorp**, a regulated financial services company operating under SOC 2 Type II, PCI-DSS, and applicable state lending regulations.

This project builds internal APIs for loan origination workflows. Code you generate must adhere to the standards defined in this specification and the supporting spec files in this directory.

---

## Technology Stack

- **Language**: Python 3.11+
- **Framework**: FastAPI
- **Data Validation**: Pydantic v2
- **Testing**: pytest with pytest-cov
- **Linting**: ruff, mypy (strict mode)
- **Database**: PostgreSQL via SQLAlchemy async

---

## Code Style & Patterns

- All functions must have full type annotations
- Use dataclasses or Pydantic models — no raw dicts as function parameters or return values
- Prefer composition over inheritance
- All public functions require docstrings (Google style)
- Maximum function length: 40 lines. If longer, refactor into helpers.
- No magic numbers — use named constants or enums
- Use `structlog` for all logging. Never use `print()`.

---

## Error Handling

- Use custom exception classes defined in `src/exceptions.py`
- Never expose internal stack traces in API responses
- HTTP 4xx errors must include a `code` (machine-readable) and `message` (human-readable)
- Log all unhandled exceptions at ERROR level with full context

---

## Domain Terminology

When generating code, use these canonical terms:
- `applicant` — the person applying for a loan (not `user`, `customer`, `borrower`)
- `loan_product` — the type of loan (not `product`, `loan_type`)
- `eligibility_decision` — the outcome of an eligibility check (not `result`, `response`)
- `credit_score` — always FICO score, range 300–850
- `dti_ratio` — debt-to-income ratio, expressed as a decimal (0.0–1.0)

---

## Constraints

- Never generate code that stores raw SSNs, full card numbers, or unmasked account numbers
- All PII fields must be annotated with `# PII` comments
- Database queries must use parameterized statements — never string concatenation
- Do not generate TODO comments in production code paths — either implement or raise NotImplementedError with a GitHub issue reference

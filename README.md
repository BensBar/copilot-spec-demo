# GitHub Copilot Spec Development Demo

This repository demonstrates how to use **GitHub Copilot's Spec feature** to drive consistent, AI-assisted development across a team — from idea → spec → implementation → tests.

## What is Copilot Spec?

Copilot Specs allow you to define structured natural-language specifications that Copilot uses as persistent context when generating code, tests, and documentation. Think of it as your team's "AI development brief" that travels with every prompt.

Specs live in `.github/copilot-instructions/` and are automatically loaded by Copilot in supported editors.

---

## Demo Scenario

We're building a **Loan Eligibility API** for a fictional financial services company (`FinCorp`). The spec defines:

- Business rules (regulatory constraints, eligibility logic)
- Engineering standards (language, framework, error handling patterns)
- Security requirements (OWASP compliance, PII handling)
- Testing standards (coverage thresholds, test naming conventions)

---

## Repository Structure

```
copilot-spec-demo/
├── .github/
│   └── copilot-instructions/
│       ├── project.md          # Top-level project spec (always loaded)
│       ├── api-standards.md    # API design standards
│       ├── security.md         # Security & compliance requirements
│       └── testing.md          # Test standards & conventions
├── specs/
│   ├── loan-eligibility.md     # Feature spec (human-authored)
│   └── rate-limiting.md        # Feature spec (human-authored)
├── src/
│   └── api/
│       ├── loan_eligibility.py # Generated with Copilot guided by specs
│       └── models.py           # Data models
├── tests/
│   └── test_loan_eligibility.py
└── README.md
```

---

## Demo Flow

### Step 1 — Review the Specs
Open `.github/copilot-instructions/project.md` and walk through how the spec defines the AI's behavior guardrails.

### Step 2 — Open a Feature Spec
Open `specs/loan-eligibility.md`. This is the *feature brief* an engineer writes before touching code.

### Step 3 — Generate Code with Copilot
With the spec loaded, open `src/api/loan_eligibility.py` and use:
- **Copilot Chat**: `@workspace Implement the loan eligibility check based on the spec`
- **Inline**: Start typing `def check_eligibility` and watch Copilot complete it spec-aware

### Step 4 — Generate Tests
Open `tests/test_loan_eligibility.py` and prompt:
- `Generate unit tests for loan eligibility using pytest, following our testing spec`

### Step 5 — Iterate on the Spec
Modify a business rule in `specs/loan-eligibility.md` (e.g., change the minimum credit score) and regenerate — observe how Copilot picks up the change.

---

## Key Talking Points for Enterprise Customers

| Benefit | Detail |
|---|---|
| **Consistency** | Every engineer uses the same business rules and patterns |
| **Governance** | Security & compliance rules embedded in the AI context |
| **Onboarding** | New engineers are productive faster — the spec is the onboarding doc |
| **Auditability** | Spec changes are version-controlled just like code |
| **Reduced Review Burden** | Code reviews shift to spec reviews |

---

## Requirements

- GitHub Copilot (Individual, Business, or Enterprise)
- VS Code with GitHub Copilot extension, or JetBrains IDE
- Python 3.11+
- `pip install fastapi uvicorn pytest pydantic`

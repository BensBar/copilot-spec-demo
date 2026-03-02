# Testing Standards

## Framework & Coverage

- Use **pytest** exclusively — no unittest
- Minimum coverage: **85%** overall, **100%** on eligibility decision logic
- Run coverage: `pytest --cov=src --cov-report=term-missing`
- Coverage is enforced in CI — PRs will fail below threshold

## Test Structure

```
tests/
├── unit/          # Pure logic, no I/O, no DB
├── integration/   # DB + service layer together
└── e2e/           # Full API via httpx TestClient
```

## Naming Convention

```
test_{thing_being_tested}__{scenario}__{expected_outcome}

# Examples:
test_check_eligibility__credit_score_below_minimum__returns_denied
test_check_eligibility__all_criteria_met__returns_approved
test_check_eligibility__dti_exceeds_threshold__returns_denied_with_reason
```

## Test Data

- Never use production data or real SSNs in tests
- Use `factory_boy` factories defined in `tests/factories.py`
- Factories use faker with seed for deterministic output
- Fixture scope: use `function` scope by default, `session` only for DB connection

## Mocking Rules

- Mock at the boundary (external HTTP calls, third-party APIs)
- Never mock business logic — if you need to, the logic needs refactoring
- Use `pytest-mock`'s `mocker` fixture — no `unittest.mock.patch` decorators
- All external API calls must have corresponding VCR cassette or explicit mock

## Assertion Style

```python
# Preferred — explicit and readable
assert decision.outcome == EligibilityOutcome.APPROVED
assert decision.credit_score_evaluated == 720

# Not preferred — vague
assert decision is not None
assert result
```

## Parametrize Boundary Cases

Use `@pytest.mark.parametrize` for boundary value tests:
```python
@pytest.mark.parametrize("credit_score,expected", [
    (619, EligibilityOutcome.DENIED),   # below minimum
    (620, EligibilityOutcome.APPROVED), # at minimum
    (850, EligibilityOutcome.APPROVED), # maximum valid
    (851, ValueError),                  # invalid — above max
])
```

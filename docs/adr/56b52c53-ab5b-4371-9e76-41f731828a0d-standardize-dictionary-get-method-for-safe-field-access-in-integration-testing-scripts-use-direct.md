# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Scripts Use Direct

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Integration scripts in .github/scripts/ interact with external APIs (JIRA, GitHub) where response structures may vary or contain optional fields
- Python's dictionary .get() method provides safe access to potentially missing keys without raising KeyError exceptions
- Two automation scripts (jira_release_notes.py, label-pr.py) demonstrate consistent use of .get() for accessing nested JSON response fields
- The pattern appears in CI/CD automation context where script failures would block workflows and require defensive programming

## Problem Statement

Integration scripts that parse external API responses need a consistent approach to handle optional or missing fields without causing runtime exceptions that would fail CI/CD workflows. Direct dictionary key access raises KeyError for missing keys, requiring explicit exception handling or key existence checks throughout the codebase.

## Decision

1. SHOULD: Scripts SHOULD use direct key access (bracket notation) only when the field is guaranteed to exist by API contract or when KeyError is the desired behavior

## Policy Block

- SHOULD Scripts SHOULD use direct key access (bracket notation) only when the field is guaranteed to exist by API contract or when KeyError is the desired behavior

In scope:
- Python scripts in .github/scripts/ that parse JSON responses from external APIs
- Integration test utilities that process configuration files with optional fields
- Automation scripts that interact with GitHub API, JIRA API, or similar external services

Out of scope:
- Internal data structures where key presence is guaranteed by construction
- Type-checked code using TypedDict or dataclasses where missing keys indicate programming errors
- Performance-critical paths where exception handling overhead is measured and acceptable

Exceptions:
- EXC-001: API contract explicitly guarantees field presence and KeyError is preferred for contract violations

## Rationale

- The evidence shows consistent use of .get() across two independent scripts (jira_release_notes.py, label-pr.py) when accessing fields from external API responses, indicating an established pattern
- Using .get() prevents KeyError exceptions in CI/CD automation where script failures would block workflows and require manual intervention
- The pattern appears specifically in integration contexts (testing.integration facet) where external system responses are unpredictable
- Python's .get() method provides a concise, readable alternative to try-except blocks or explicit key existence checks

## Consequences

Positive:
- Reduced runtime exceptions in CI/CD workflows from missing or optional API response fields
- More resilient integration scripts that gracefully handle API schema variations
- Cleaner code without verbose try-except blocks or 'key in dict' checks
- Easier debugging with explicit default values visible at access points

Negative:
- Silent failures possible if default values mask actual API errors or schema changes
- Potential confusion between missing keys (None) and explicit null values without additional checks
- May hide API contract violations that should be caught and reported
- Slightly less explicit than try-except blocks for documenting expected vs. exceptional cases

## Alternatives

- Use try-except blocks with KeyError handling for all dictionary access (rejected)
  Rejected because: More verbose and reduces code readability; evidence shows .get() is preferred pattern in existing scripts
  When valid: When explicit exception handling logic is needed or when distinguishing KeyError from other exceptions is important
- Use 'key in dict' checks before accessing each field (rejected)
  Rejected because: Requires two dictionary lookups and increases code verbosity; .get() is more idiomatic Python
  When valid: When the presence check itself needs to trigger different logic paths beyond default values
- Parse responses into typed dataclasses with validation (deferred)
  Rejected because: Would require additional dependencies (pydantic, attrs) and refactoring; may be considered for future enhancement
  When valid: For complex response schemas where full validation and type safety are required

## Risks

- API schema changes may go undetected if missing fields are silently handled with defaults
  Mitigation: Log warnings when expected fields are missing; implement schema validation tests for critical API endpoints
  Owner: Engineering team
- Inconsistent default value choices across scripts may lead to unexpected behavior
  Mitigation: Document standard default values for common field types; review default choices in code review
  Owner: Engineering team
- Overuse of .get() may mask programming errors in internal data structures
  Mitigation: Limit .get() usage to external API boundaries as defined in policy scope; use direct access for internal structures
  Owner: Engineering team

## Implementation Notes

- When accessing nested fields, use .get() with empty dict default for intermediate keys: response.get('fields', {}).get('field_name')
- Choose default values that make sense for the business logic: empty string for text, empty list for collections, None when absence needs explicit handling
- Add comments documenting why a field might be missing when using .get() for non-obvious cases
- Consider logging at debug level when .get() returns a default value to aid troubleshooting

## Continuation Context


Verify commands:
- grep -r '\.get(' .github/scripts/*.py | wc -l
- grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l
- python -m py_compile .github/scripts/*.py

Accept when:
- Integration scripts in .github/scripts/ use .get() for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields

## Enforcement

- Verified by: Code review for new integration scripts
- Verified by: Grep-based verification in CI to detect bracket notation in API response handling
- Verified by: Runtime monitoring of CI/CD workflow failures
- Violation handling: Code review feedback requesting .get() usage for external API access
- Violation handling: CI workflow failures due to KeyError trigger review of dictionary access patterns
- Violation handling: Documentation updates if legitimate exceptions are identified
- Exception process: Document API contract guarantee in code comments
- Exception process: Obtain code review approval with explicit justification
- Exception process: Add to exception registry with EXC-001 reference
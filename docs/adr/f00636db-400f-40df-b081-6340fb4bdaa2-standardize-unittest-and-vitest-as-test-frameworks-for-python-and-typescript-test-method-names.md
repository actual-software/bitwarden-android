# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Test Method Names

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains test suites written in both Python and TypeScript, requiring language-appropriate testing frameworks for each ecosystem
- Python test files use unittest.TestCase classes with setUp/tearDown lifecycle methods and assertion methods like assertTrue, assertFalse, assertEqual, and assertIn
- TypeScript test files use vitest with describe/it block structure for organizing test cases and expectations
- Test files are located in distinct areas: Python tests in .github/scripts/validate-json/ and TypeScript tests in .claude/mcp/android-device-server/src/parsers/
- Both frameworks provide standard test organization patterns: class-based with lifecycle hooks (unittest) and nested describe/it blocks (vitest)

## Problem Statement

The codebase requires consistent, language-appropriate testing frameworks to ensure test reliability, maintainability, and developer familiarity across Python and TypeScript components. Without standardized test frameworks, teams may introduce incompatible testing approaches, leading to fragmented tooling, inconsistent CI/CD integration, and increased cognitive overhead when switching between language contexts.

## Decision

1. SHOULD: Test method names SHOULD follow descriptive naming conventions that clearly indicate the behavior being tested (e.g., test_validate_json_valid, test_find_duplicates_returns_empty_list_when_no_duplicates)

## Policy Block

- SHOULD Test method names SHOULD follow descriptive naming conventions that clearly indicate the behavior being tested (e.g., test_validate_json_valid, test_find_duplicates_returns_empty_list_when_no_duplicates)

In scope:
- All Python test files with test_ prefix or _test suffix
- All TypeScript test files with .spec.ts or .test.ts extensions
- Unit tests, integration tests, and functional tests in both languages
- Test fixtures and test utilities that support the primary test frameworks

Out of scope:
- End-to-end tests that may use specialized frameworks like Playwright or Selenium
- Performance benchmarking tests that may use dedicated benchmarking libraries
- Property-based testing that may use hypothesis (Python) or fast-check (TypeScript)
- Test files in other languages not covered by this ADR

Exceptions:
- EXC-001: Legacy test files written in pytest may remain unchanged if migration cost exceeds benefit and tests are stable
- EXC-002: Specialized testing scenarios require framework-specific features not available in unittest or vitest

## Rationale

- Evidence shows consistent usage of unittest in Python test files with standard TestCase patterns including setUp/tearDown lifecycle and assertion methods across 5 test functions
- Evidence shows vitest adoption in TypeScript with describe/it structure and standard imports from 'vitest' package, indicating established testing patterns
- Both frameworks are standard choices in their respective ecosystems: unittest is part of Python standard library, vitest is a modern Vite-native test runner with strong TypeScript support
- The pattern demonstrates 92.50% confidence across 2 files with clear framework-specific APIs and test organization patterns that indicate deliberate framework selection

## Consequences

Positive:
- Developers gain predictable test structure and familiar APIs when working within each language ecosystem
- CI/CD pipelines can standardize on framework-specific test runners and reporting formats
- Test tooling, IDE integrations, and debugging workflows become consistent within each language
- New team members can leverage existing framework knowledge and documentation from the broader community

Negative:
- Teams must maintain knowledge of two different testing paradigms (class-based unittest vs. function-based vitest)
- Test patterns and idioms cannot be directly translated between Python and TypeScript codebases
- Framework-specific limitations constrain testing approaches (e.g., unittest lacks built-in parametrization without subtest)
- Migration from alternative frameworks (pytest, jest) requires test rewriting and potential loss of framework-specific features

## Alternatives

- Use pytest for Python testing instead of unittest (rejected)
  Rejected because: Evidence shows established unittest patterns with TestCase classes, setUp/tearDown methods, and unittest-specific assertions. Migration would require rewriting existing tests and changing established patterns.
  When valid: For new Python projects without existing unittest investment, pytest offers more concise syntax and better parametrization
- Use jest for TypeScript testing instead of vitest (rejected)
  Rejected because: Evidence shows vitest adoption with describe/it patterns already in place. Jest and vitest have similar APIs, but vitest offers better Vite integration and faster execution for Vite-based projects.
  When valid: For projects not using Vite or requiring jest-specific ecosystem plugins
- Standardize on a single cross-language testing approach using a unified framework (rejected)
  Rejected because: No mature cross-language testing framework provides idiomatic support for both Python and TypeScript with comparable ecosystem integration and tooling support
  When valid: Never valid for unit testing; may be appropriate for API contract testing or end-to-end testing scenarios

## Risks

- Developers unfamiliar with unittest may write tests using plain assert statements instead of unittest assertion methods, reducing test failure diagnostics quality
  Mitigation: Provide linting rules to detect plain assert usage in unittest.TestCase classes and include unittest best practices in onboarding documentation
  Owner: Engineering team
- Framework version updates may introduce breaking changes to test APIs or behavior, requiring test suite updates
  Mitigation: Pin framework versions in dependency files, test framework upgrades in isolated branches, and maintain framework upgrade runbooks
  Owner: DevOps and engineering team
- Specialized testing needs may not be well-supported by chosen frameworks, leading to workarounds or framework exceptions
  Mitigation: Document exception process for specialized testing scenarios and evaluate complementary libraries (e.g., unittest.mock, vitest mocking) before seeking framework exceptions
  Owner: Architecture review board

## Implementation Notes

- Python test files should import unittest and define test classes inheriting from unittest.TestCase with test methods prefixed with test_
- TypeScript test files should import describe, it, and expect from 'vitest' and organize tests using nested describe blocks for logical grouping
- Use setUp/tearDown in Python for fixture management and beforeEach/afterEach in TypeScript for equivalent lifecycle management
- Follow naming conventions: descriptive test method names in Python (test_<behavior>_<condition>) and descriptive strings in TypeScript it() blocks
- Configure test discovery patterns in CI: Python unittest discovery with 'test_*.py' pattern and vitest configuration for '*.spec.ts' files

## Continuation Context


Verify commands:
- grep -r 'import unittest' --include='test_*.py' .github/scripts/
- grep -r 'from vitest import' --include='*.spec.ts' .claude/
- grep -r 'class.*unittest\.TestCase' --include='test_*.py' .
- grep -r 'describe\|it' --include='*.spec.ts' .

Accept when:
- All Python test files contain 'import unittest' and define classes inheriting from unittest.TestCase
- All TypeScript test files with .spec.ts extension import from 'vitest' and use describe/it structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results

## Enforcement

- Verified by: CI pipeline test execution requiring unittest and vitest as test runners
- Verified by: Code review checklist verifying test framework compliance for new test files
- Verified by: Static analysis linting rules detecting non-compliant test patterns
- Violation handling: CI build fails if tests cannot be discovered or executed by the specified framework
- Violation handling: Code review blocks merge if test files use non-standard frameworks without documented exception
- Violation handling: Linting warnings flag plain assert usage in unittest.TestCase classes
- Exception process: Submit exception request to engineering lead with justification for alternative framework
- Exception process: Architecture review board evaluates exception for specialized testing scenarios
- Exception process: Approved exceptions documented in ADR addendum with scope and rationale
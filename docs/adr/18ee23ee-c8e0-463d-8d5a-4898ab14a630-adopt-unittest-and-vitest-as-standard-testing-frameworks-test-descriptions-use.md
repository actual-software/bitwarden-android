# Adopt unittest and vitest as Standard Testing Frameworks: Test Descriptions Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains Python validation scripts in .github/scripts/validate-json/ that require unit testing for JSON validation and duplicate detection logic
- TypeScript parser modules in .claude/mcp/android-device-server/src/parsers/ require testing for dumpsys output parsing and window overlay detection
- Both Python and TypeScript components use language-native testing frameworks (unittest for Python, vitest for TypeScript) with structured test class organization and describe/it patterns
- Test fixtures are organized in dedicated directories (fixtures/) and tests follow naming conventions (test_* for Python, *.spec.ts for TypeScript)

## Problem Statement

The codebase spans multiple languages (Python and TypeScript) with distinct testing requirements for validation scripts and parser modules, requiring a consistent testing strategy that accommodates language-specific testing frameworks while maintaining uniform test organization, fixture management, and verification patterns across the project.

## Decision

1. SHOULD: Test descriptions SHOULD use docstrings (Python) or string literals (TypeScript) to document test intent

## Policy Block

- SHOULD Test descriptions SHOULD use docstrings (Python) or string literals (TypeScript) to document test intent

In scope:
- All Python test modules in .github/scripts/*/test_*.py
- All TypeScript test modules in .claude/mcp/**/src/**/*.spec.ts
- Unit tests for validation logic, parser modules, and utility functions
- Test fixture management and organization

Out of scope:
- Integration tests requiring external services or databases
- End-to-end tests requiring full system deployment
- Performance or load testing frameworks
- Language-specific testing beyond Python and TypeScript

## Rationale

- The evidence shows consistent use of unittest in Python modules (.github/scripts/validate-json/test_validate_json.py) with TestCase classes, setUp/tearDown lifecycle methods, and assertion methods (assertTrue, assertFalse, assertEqual, assertIn)
- The evidence shows vitest adoption in TypeScript modules (.claude/mcp/android-device-server/src/parsers/dumpsys.spec.ts) with describe/it block structure for organizing test suites and individual test cases
- Both frameworks provide language-native testing capabilities with minimal external dependencies, reducing tooling complexity and maintenance overhead
- The pattern demonstrates mature test organization with fixture management, lifecycle hooks, and comprehensive coverage of both valid and invalid input scenarios

## Consequences

Positive:
- Language-native frameworks reduce learning curve for developers familiar with Python or TypeScript ecosystems
- unittest and vitest provide comprehensive assertion libraries and test organization patterns without additional dependencies
- Consistent test structure across modules improves code readability and maintainability
- Fixture-based testing enables reliable test isolation and repeatable test execution

Negative:
- Multi-language testing strategy requires maintaining knowledge of two distinct testing frameworks and their conventions
- Test execution requires separate commands and tooling for Python (unittest) and TypeScript (vitest) test suites
- Cross-language test reporting and aggregation requires additional tooling or manual consolidation
- Framework-specific features may not be portable between Python and TypeScript test suites

## Alternatives

- Adopt pytest for Python testing instead of unittest (rejected)
  Rejected because: Evidence shows existing unittest implementation with TestCase classes, setUp/tearDown methods, and assertion patterns already established in the codebase; migration would require rewriting existing tests without clear benefit
  When valid: For new Python projects without existing unittest investment, or when advanced pytest features (fixtures, parametrization, plugins) are required
- Use Jest instead of vitest for TypeScript testing (rejected)
  Rejected because: Evidence shows vitest already adopted in TypeScript modules; Jest would provide similar capabilities but require migration of existing test suites and configuration
  When valid: For projects requiring Jest-specific ecosystem integrations or when team expertise is concentrated in Jest
- Consolidate to a single cross-language testing framework (rejected)
  Rejected because: No evidence of cross-language testing framework usage; language-native frameworks provide better integration with respective ecosystems and tooling
  When valid: For projects with extensive cross-language integration testing requirements or unified test reporting needs

## Risks

- Developers may introduce inconsistent testing patterns when working across Python and TypeScript modules
  Mitigation: Document testing conventions in project README or CONTRIBUTING.md; provide example test templates for each language; enforce conventions through code review
  Owner: engineering team
- Test coverage may diverge between Python and TypeScript modules due to framework capability differences
  Mitigation: Establish minimum coverage requirements applicable to both languages; use language-specific coverage tools (coverage.py, vitest coverage) with unified reporting thresholds
  Owner: engineering team
- CI/CD pipeline complexity increases with multiple test framework execution and reporting requirements
  Mitigation: Implement parallel test execution for Python and TypeScript suites; use unified CI reporting format (JUnit XML) for aggregated test results
  Owner: engineering team

## Implementation Notes

- Python tests should import unittest and create test classes inheriting from unittest.TestCase with test methods prefixed by test_
- TypeScript tests should import describe, it, and expect from vitest and organize tests in describe blocks with individual test cases in it blocks
- Test fixtures should be placed in fixtures/ subdirectories relative to test files and loaded using os.path.join (Python) or node:path (TypeScript)
- Use setUp/tearDown (Python) or beforeEach/afterEach (TypeScript) for test lifecycle management including resource initialization and cleanup

## Continuation Context


Verify commands:
- grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py
- grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts
- find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

Accept when:
- All Python test files use unittest.TestCase base class and test_* method naming convention
- All TypeScript test files use vitest with describe/it structure and *.spec.ts naming convention
- Test fixtures are organized in dedicated fixtures/ directories with proper path resolution

## Enforcement

- Verified by: Code review verification of test file structure and framework usage
- Verified by: CI pipeline execution of unittest (Python) and vitest (TypeScript) test suites
- Verified by: Automated linting rules checking test file naming conventions
- Violation handling: Pull requests introducing tests with non-standard frameworks or conventions are rejected during code review
- Violation handling: CI pipeline fails if test files do not follow naming conventions or framework patterns
- Violation handling: Documentation and examples are updated to reflect correct testing patterns
- Exception process: Exceptions require architectural review and documentation of rationale in ADR or technical design document
- Exception process: Exception approval requires demonstration that standard frameworks cannot meet specific testing requirements
- Exception process: Approved exceptions are documented in project testing guidelines with scope and justification
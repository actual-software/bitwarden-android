# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Custom Exception Bitwardenerror

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Network error handling requires consistent testing patterns to validate error response parsing and exception mapping behavior
- The codebase uses custom exception types (CookieRedirectException, LocalNetworkAccessException) that must be converted to BitwardenError types with specific HTTP status codes
- OkHttp's Response.error() and ResponseBody.toResponseBody() provide a standard mechanism for creating mock HTTP error responses in unit tests
- JUnit 5 (@Test annotations) serves as the testing framework with assertion methods (assertEquals, assertTrue) for validating error transformation logic
- Error response bodies contain structured JSON with message and validationErrors fields that must be parsed and validated in test scenarios

## Problem Statement

Network layer error handling involves complex transformations between HTTP responses, custom exceptions, and domain error types. Without standardized testing patterns for error scenarios, teams may create inconsistent mock responses, fail to validate critical error parsing paths, or miss edge cases in exception-to-error mappings. This leads to fragile error handling code and potential runtime failures when unexpected HTTP error responses occur.

## Decision

1. MUST: Custom exception to BitwardenError transformations MUST be tested with JUnit 5 @Test methods that validate both error type and HTTP status code

## Policy Block

- MUST Custom exception to BitwardenError transformations MUST be tested with JUnit 5 @Test methods that validate both error type and HTTP status code

In scope:
- Network layer unit tests in network/src/test/kotlin/**/*Test.kt
- Tests validating toBitwardenError() extension functions
- Tests validating parseErrorBodyOrNull() error parsing logic
- HTTP error response mocking for status codes 400-599
- Custom exception type testing (CookieRedirectException, LocalNetworkAccessException)

Out of scope:
- Integration tests with real HTTP clients
- End-to-end error handling flows
- UI layer error display testing
- Non-HTTP error scenarios (e.g., network timeouts, SSL errors)
- Production error logging implementation

## Rationale

- The evidence shows consistent use of Response.error() and toResponseBody() across 2 test files, indicating an established pattern for mocking HTTP error responses
- JUnit 5 assertions (assertEquals, assertTrue) provide type-safe validation of error transformations with clear failure messages
- Testing both exception-to-error mapping and JSON body parsing ensures comprehensive coverage of the error handling pipeline
- The pattern enables isolated unit testing of error logic without requiring actual network calls or HTTP server infrastructure

## Consequences

Positive:
- Consistent error response mocking reduces test code duplication and improves maintainability
- Type-safe assertions catch regressions in error transformation logic during refactoring
- Isolated unit tests execute quickly without network dependencies, enabling fast feedback loops
- Structured JSON validation ensures error messages and validation errors are correctly extracted for user display

Negative:
- OkHttp-specific mocking creates tight coupling between tests and the HTTP client library
- Mock responses may diverge from actual server error formats if not kept synchronized
- Test coverage is limited to known error scenarios and may miss unexpected server responses
- Additional test code is required to maintain comprehensive error scenario coverage

## Alternatives

- Use MockWebServer to simulate full HTTP server responses for error testing (rejected)
  Rejected because: MockWebServer adds complexity and slower test execution for unit-level error transformation logic that can be tested with simple mock objects
  When valid: Integration tests requiring full request/response cycles with headers, redirects, and connection handling
- Create custom test fixtures or builders for BitwardenError instances (rejected)
  Rejected because: Direct construction bypasses the actual transformation logic (toBitwardenError) that needs validation, reducing test coverage of production code paths
  When valid: Tests focused on error handling behavior downstream of error creation, where the transformation itself is not under test
- Use property-based testing to generate random error responses (deferred)
  Rejected because: Not currently implemented in the codebase; would require additional testing framework dependencies
  When valid: Future enhancement to discover edge cases in error parsing logic with generated inputs

## Risks

- Mock error responses diverge from actual server API error formats over time
  Mitigation: Maintain contract tests or API schema validation to ensure mock responses match production error formats; periodically review server API documentation
  Owner: Network layer team
- OkHttp library updates may change Response.error() behavior or deprecate APIs
  Mitigation: Pin OkHttp version in dependency management; review release notes during upgrades; maintain adapter layer if API changes
  Owner: Engineering team
- Test coverage gaps for uncommon HTTP status codes or malformed response bodies
  Mitigation: Use code coverage tools to identify untested error paths; add parameterized tests for status code ranges; include malformed JSON test cases
  Owner: QA and development team

## Implementation Notes

- Import okhttp3.ResponseBody.Companion.toResponseBody and retrofit2.Response for creating mock error responses in test setup
- Structure test methods with clear arrange-act-assert phases: create exception/response, call transformation method, validate result with assertions
- Use trimIndent() for multi-line JSON response bodies to improve test readability and maintainability
- Group related error tests in dedicated test classes (e.g., BitwardenErrorTest for exception mappings, ExceptionExtensionsTest for parsing logic)
- Include both positive cases (successful error parsing) and negative cases (missing fields, malformed JSON) in test suites

## Continuation Context


Verify commands:
- grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l
- grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l
- grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l

Accept when:
- At least 2 test files use Response.error<Unit>() with toResponseBody() for HTTP error mocking
- All custom exception types have corresponding @Test methods validating toBitwardenError() transformations
- Error parsing tests include assertEquals assertions for both message and validationErrors fields

## Enforcement

- Verified by: Code review checklist requiring error transformation tests for new exception types
- Verified by: CI pipeline test execution with minimum coverage thresholds for network error handling code
- Verified by: Static analysis to detect Response.error() usage patterns in test files
- Violation handling: Pull requests adding new error types without corresponding tests are blocked until tests are added
- Violation handling: Coverage drops in network error handling modules trigger build warnings and team notifications
- Violation handling: Quarterly audit of error test patterns identifies inconsistencies for remediation
- Exception process: Temporary exception granted for prototype or spike work with technical debt ticket created
- Exception process: Exception requires architecture team approval with documented rationale
- Exception process: All exceptions reviewed in monthly technical debt review meetings with remediation timeline
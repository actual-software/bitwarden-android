# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Custom Exception Bitwardenerror

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt` that validate custom exception to BitwardenError transformations, error response parsing, and HTTP error mocking.

### Rules

- **R-BITWARDEN-001** MUST: Custom exception to BitwardenError transformations MUST be tested with JUnit 5 @Test methods that validate both error type and HTTP status code.
- **R-BITWARDEN-002** MUST: Use Response.error() and ResponseBody.toResponseBody() for creating mock HTTP error responses in unit tests.
- **R-BITWARDEN-003** MUST: Structure test methods with clear arrange-act-assert phases: create exception/response, call transformation method, validate result with assertions.
- **R-BITWARDEN-004** MUST: Include both positive cases (successful error parsing) and negative cases (missing fields, malformed JSON) in test suites.
- **R-BITWARDEN-005** SHOULD: Use trimIndent() for multi-line JSON response bodies to improve test readability and maintainability.
- **R-BITWARDEN-006** SHOULD: Group related error tests in dedicated test classes (e.g., BitwardenErrorTest for exception mappings, ExceptionExtensionsTest for parsing logic).
- **R-BITWARDEN-007** SHOULD: Validate both message and validationErrors fields when testing error parsing logic with assertEquals assertions.

### Verify

```bash
# Count Response.error<Unit>() usage in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods validating BitwardenError or Exception transformations
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertEquals/assertTrue assertions in error-related test files
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use Response.error<Unit>() with toResponseBody() for HTTP error mocking
- All custom exception types (CookieRedirectException, LocalNetworkAccessException) have corresponding @Test methods validating toBitwardenError() transformations
- Error parsing tests include assertEquals assertions for both message and validationErrors fields
- Test methods follow arrange-act-assert structure with clear separation of concerns

<enforcement>
Claude Code MUST NOT skip or defer verification. All new exception types added to the codebase MUST have corresponding @Test methods validating their transformation to BitwardenError. Pull requests adding error handling without tests MUST be blocked until tests are added.
</enforcement>
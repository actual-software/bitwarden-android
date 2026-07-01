# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Http Error Response

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt` that validate HTTP error response handling, exception-to-error mappings, and error body parsing logic.

### Rules

- **R-HTTP-ERR-001** MUST: HTTP error response tests MUST use OkHttp's `Response.error<Unit>()` with `ResponseBody.toResponseBody()` to create mock error responses.
- **R-HTTP-ERR-002** MUST: Tests validating `toBitwardenError()` extension functions MUST include assertions for both exception type mapping and resulting HTTP status codes.
- **R-HTTP-ERR-003** MUST: Tests validating `parseErrorBodyOrNull()` error parsing logic MUST include assertions for both `message` and `validationErrors` fields from structured JSON response bodies.
- **R-HTTP-ERR-004** SHOULD: Test methods SHOULD follow clear arrange-act-assert phases: create exception/response, call transformation method, validate result with assertions.
- **R-HTTP-ERR-005** SHOULD: Multi-line JSON response bodies in tests SHOULD use `trimIndent()` to improve test readability and maintainability.
- **R-HTTP-ERR-006** SHOULD: Related error tests SHOULD be grouped in dedicated test classes (e.g., `BitwardenErrorTest` for exception mappings, `ExceptionExtensionsTest` for parsing logic).
- **R-HTTP-ERR-007** SHOULD: Test suites SHOULD include both positive cases (successful error parsing) and negative cases (missing fields, malformed JSON).

### Verify

```bash
# Count Response.error<Unit>() usage in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods validating exception mappings
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertEquals/assertTrue assertions in error handling tests
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use `Response.error<Unit>()` with `toResponseBody()` for HTTP error mocking
- All custom exception types (CookieRedirectException, LocalNetworkAccessException) have corresponding `@Test` methods validating `toBitwardenError()` transformations
- Error parsing tests include `assertEquals` assertions for both `message` and `validationErrors` fields
- Test methods follow arrange-act-assert structure with clear separation of concerns

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All new error handling tests and exception type additions MUST comply with R-HTTP-ERR-001 through R-HTTP-ERR-007 before merge.
</enforcement>
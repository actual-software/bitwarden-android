# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Test Methods Use

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt`, particularly those validating `toBitwardenError()` extension functions, `parseErrorBodyOrNull()` error parsing logic, and HTTP error response mocking for status codes 400-599.

### Rules

- **R-HTTP-TEST-001** SHOULD: Test methods SHOULD use `assertTrue` for type checking error instances before casting to specific error types.

### Verify

```bash
# Count Response.error<Unit>() usage in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods validating BitwardenError or Exception transformations
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertEquals and assertTrue assertions in error-related tests
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use `Response.error<Unit>()` with `toResponseBody()` for HTTP error mocking
- All custom exception types (CookieRedirectException, LocalNetworkAccessException) have corresponding `@Test` methods validating `toBitwardenError()` transformations
- Error parsing tests include `assertEquals` assertions for both `message` and `validationErrors` fields
- `assertTrue` is used to type-check error instances before casting in error transformation tests

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules during code review or test implementation. All new error types added to the network layer MUST include corresponding unit tests following this pattern, or pull requests MUST be blocked until tests are added.
</enforcement>
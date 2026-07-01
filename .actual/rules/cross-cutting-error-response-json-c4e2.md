# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Error Response Json

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt`, particularly tests validating `toBitwardenError()` extension functions, `parseErrorBodyOrNull()` error parsing logic, and HTTP error response mocking for status codes 400-599.

### Rules

- **R-ERR-001** SHOULD: Error response JSON in tests SHOULD include both `message` and `validationErrors` fields to validate complete parsing logic.

### Verify

```bash
# Count Response.error<Unit>() usage patterns in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods validating BitwardenError or Exception transformations
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertEquals/assertTrue assertions in error-related test modules
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use `Response.error<Unit>()` with `toResponseBody()` for HTTP error mocking
- All custom exception types have corresponding `@Test` methods validating `toBitwardenError()` transformations
- Error parsing tests include `assertEquals` assertions for both `message` and `validationErrors` fields

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests adding new error types without corresponding tests validating both message and validationErrors fields are blocked until tests are added. Coverage drops in network error handling modules trigger build warnings.
</enforcement>
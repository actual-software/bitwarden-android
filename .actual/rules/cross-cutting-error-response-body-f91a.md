# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Error Response Body

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt`, particularly tests validating `toBitwardenError()` extension functions, `parseErrorBodyOrNull()` error parsing logic, and HTTP error response mocking for status codes 400-599.

### Rules

- **R-ERR-001** MUST: Error response body parsing tests MUST use `assertEquals` to validate extracted `message` and `validationErrors` fields.

### Verify

```bash
# Count Response.error<Unit>() usage in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods validating exception-to-error transformations
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertEquals/assertTrue assertions in error-related tests
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use `Response.error<Unit>()` with `toResponseBody()` for HTTP error mocking
- All custom exception types have corresponding `@Test` methods validating `toBitwardenError()` transformations
- Error parsing tests include `assertEquals` assertions for both `message` and `validationErrors` fields

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All new error response body parsing tests MUST include `assertEquals` assertions validating extracted fields. Pull requests adding new exception types without corresponding tests are blocked until tests are added.
</enforcement>
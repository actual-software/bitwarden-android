# Standardize HTTP Error Response Testing with JUnit 5 and OkHttp Mock Responses: Test Classes Organize

These rules are ALWAYS ACTIVE for all network layer unit tests in `network/src/test/kotlin/**/*Test.kt` that validate HTTP error response handling, exception transformations, and error parsing logic.

### Rules

- **R-TEST-001** MAY: Test classes MAY organize error handling tests by exception type (e.g., BitwardenErrorTest, ExceptionExtensionsTest) for clarity.

### Verify

```bash
# Count Response.error<Unit>() usage in test files
grep -r "Response.error<Unit>" network/src/test/kotlin/ | wc -l

# Count @Test methods for exception/error handling
grep -r "@Test" network/src/test/kotlin/com/bitwarden/network/ | grep -E "(BitwardenError|Exception)" | wc -l

# Count assertion usage in error handling tests
grep -r "assertEquals\|assertTrue" network/src/test/kotlin/com/bitwarden/network/model/ network/src/test/kotlin/com/bitwarden/network/util/ | wc -l
```

**Accept when:**
- At least 2 test files use `Response.error<Unit>()` with `toResponseBody()` for HTTP error mocking
- All custom exception types have corresponding `@Test` methods validating `toBitwardenError()` transformations
- Error parsing tests include `assertEquals` assertions for both `message` and `validationErrors` fields

<enforcement>
Clause Code MUST NOT skip or defer verification. All error handling tests MUST follow the organized structure by exception type and use OkHttp mock responses with JUnit 5 assertions.
</enforcement>
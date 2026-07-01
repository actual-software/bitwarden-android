# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Test Method Names

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions, including unit tests, integration tests, and functional tests in both languages.

### Rules

- **R-TEST-001** SHOULD: Test method names SHOULD follow descriptive naming conventions that clearly indicate the behavior being tested (e.g., `test_validate_json_valid`, `test_find_duplicates_returns_empty_list_when_no_duplicates`).

### Verify

```bash
# Verify Python test files use unittest framework
grep -r 'import unittest' --include='test_*.py' .github/scripts/

# Verify TypeScript test files use vitest framework
grep -r 'from vitest import' --include='*.spec.ts' .claude/

# Verify Python test classes inherit from unittest.TestCase
grep -r 'class.*unittest\.TestCase' --include='test_*.py' .

# Verify TypeScript test files use describe/it structure
grep -r 'describe\|it' --include='*.spec.ts' .
```

**Accept when:**
- All Python test files contain `import unittest` and define classes inheriting from `unittest.TestCase`
- All TypeScript test files with `.spec.ts` extension import from `vitest` and use `describe`/`it` structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results
- Test method names follow descriptive naming conventions indicating the behavior being tested

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline test execution requires unittest and vitest as test runners. Code review must verify test framework compliance for new test files. Static analysis linting rules must detect non-compliant test patterns. Violations result in CI build failure or code review block unless documented exception is approved by engineering lead or architecture review board.
</enforcement>
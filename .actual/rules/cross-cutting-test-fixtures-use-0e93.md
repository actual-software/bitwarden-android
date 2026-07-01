# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Fixtures Use

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that validate JSON structure, configuration, or CI/CD artifacts, and for integration tests that validate public API contracts of utility functions.

### Rules

- **R-TEST-001** MUST: Test classes in `.github/scripts/` MUST inherit from `unittest.TestCase`.
- **R-TEST-002** MUST: Test classes that use fixtures MUST implement both `setUp` and `tearDown` methods.
- **R-TEST-003** MUST: Test methods MUST follow the `test_*` naming convention.
- **R-TEST-004** SHOULD: Test fixtures SHOULD use file-based resources stored in a `fixtures/` subdirectory relative to the test file.
- **R-TEST-005** SHOULD: Fixture paths SHOULD be constructed using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-006** SHOULD: Test methods SHOULD include docstrings that explain what contract or behavior is being validated.
- **R-TEST-007** SHOULD: Fixture files SHOULD use descriptive names like `sample-valid1.json`, `sample-invalid.json`.
- **R-TEST-008** MAY: Use `patch('sys.stdout', new=io.StringIO())` in `setUp` and stop in `tearDown` to suppress output from CLI utilities during testing.

### Verify

```bash
# Verify all test classes inherit from unittest.TestCase
grep -r 'class.*unittest\.TestCase' .github/scripts/

# Verify setUp methods exist in test classes
grep -r 'def setUp\(self\):' .github/scripts/

# Verify tearDown methods exist in test classes
grep -r 'def tearDown\(self\):' .github/scripts/

# Run unittest discovery to verify all tests pass
python -m unittest discover -s .github/scripts/ -p 'test_*.py'
```

**Accept when:**
- All test classes in `.github/scripts/` inherit from `unittest.TestCase`
- Test classes that use fixtures implement both `setUp` and `tearDown` methods
- Test methods follow `test_*` naming convention and include docstrings
- All tests pass when executed via `unittest discover -s .github/scripts/ -p 'test_*.py'`
- Fixture files are stored in `fixtures/` subdirectories adjacent to test files
- Fixture paths are constructed using `os.path.dirname(__file__)` for portability

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` MUST be checked for compliance with R-TEST-001 through R-TEST-008. CI pipeline MUST run unittest discovery and fail the build if tests do not follow the unittest.TestCase pattern. Code review MUST verify setUp/tearDown implementation for new test classes.
</enforcement>
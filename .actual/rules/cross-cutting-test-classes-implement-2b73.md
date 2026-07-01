# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Classes Implement

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that validate JSON structure, configuration, or CI/CD artifacts, and for integration tests that validate public API contracts of utility functions.

### Rules

- **R-TEST-001** MUST: Test classes MUST implement `setUp` method to initialize test fixtures, file paths, and resource state before each test execution.
- **R-TEST-002** MUST: Test classes that use fixtures MUST implement `tearDown` method to clean up resources and restore state after each test execution.
- **R-TEST-003** MUST: Test methods MUST follow the `test_*` naming convention and include docstrings that explain what contract or behavior is being validated.
- **R-TEST-004** MUST: Test classes MUST inherit from `unittest.TestCase`.
- **R-TEST-005** SHOULD: Store test fixtures in a `fixtures/` subdirectory adjacent to test files, using descriptive names (e.g., `sample-valid1.json`, `sample-invalid.json`).
- **R-TEST-006** SHOULD: Construct fixture paths using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-007** SHOULD: Use `try/finally` blocks or context managers in `tearDown` to ensure cleanup runs even if tests fail.
- **R-TEST-008** MAY: Use `patch('sys.stdout', new=io.StringIO())` in `setUp` and stop in `tearDown` to suppress output from CLI utilities during testing.

### Verify

```bash
# Verify all test classes inherit from unittest.TestCase
grep -r 'class.*unittest\.TestCase' .github/scripts/

# Verify setUp methods are implemented
grep -r 'def setUp\(self\):' .github/scripts/

# Verify tearDown methods are implemented
grep -r 'def tearDown\(self\):' .github/scripts/

# Run all tests via unittest discovery
python -m unittest discover -s .github/scripts/ -p 'test_*.py'
```

**Accept when:**
- All test classes in `.github/scripts/` inherit from `unittest.TestCase`
- Test classes that use fixtures implement both `setUp` and `tearDown` methods
- Test methods follow `test_*` naming convention and include docstrings
- All tests pass when executed via unittest discovery
- Fixture paths are constructed using `os.path.dirname(__file__)` for portability
- Resource cleanup is guaranteed through `try/finally` or context managers in `tearDown`

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` MUST be checked for compliance with R-TEST-001 through R-TEST-008. CI pipeline MUST run unittest discovery and verify test structure before accepting changes.
</enforcement>
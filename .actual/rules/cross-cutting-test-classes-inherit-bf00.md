# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Classes Inherit

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that validate JSON structure, configuration, or CI/CD artifacts, and for integration tests that validate public API contracts of utility functions.

### Rules

- **R-TEST-001** MUST: All test classes MUST inherit from `unittest.TestCase` to provide standardized test discovery and execution.
- **R-TEST-002** MUST: Test classes that use fixtures MUST implement both `setUp` and `tearDown` methods for consistent lifecycle management.
- **R-TEST-003** MUST: Test methods MUST follow the `test_*` naming convention and include docstrings that explain what contract or behavior is being validated.
- **R-TEST-004** SHOULD: Store test fixtures in a `fixtures/` subdirectory adjacent to test files, using descriptive names (e.g., `sample-valid1.json`, `sample-invalid.json`).
- **R-TEST-005** SHOULD: Construct fixture paths using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-006** SHOULD: Use `try/finally` blocks or context managers in `tearDown` to ensure cleanup runs even if tests fail.
- **R-TEST-007** MAY: Use `setUpClass`/`tearDownClass` for expensive fixtures that can be safely shared across all test methods without pollution risk.

### Verify

```bash
# Verify all test classes inherit from unittest.TestCase
grep -r 'class.*unittest\.TestCase' .github/scripts/

# Verify setUp methods are implemented
grep -r 'def setUp\(self\):' .github/scripts/

# Verify tearDown methods are implemented
grep -r 'def tearDown\(self\):' .github/scripts/

# Run unittest discovery to verify all tests pass
python -m unittest discover -s .github/scripts/ -p 'test_*.py'
```

**Accept when:**
- All test classes in `.github/scripts/` inherit from `unittest.TestCase`
- Test classes that use fixtures implement both `setUp` and `tearDown` methods
- Test methods follow `test_*` naming convention and include docstrings
- All tests pass when executed via `unittest discover`
- Fixture paths are constructed using `os.path.join(os.path.dirname(__file__), ...)`
- `tearDown` methods use `try/finally` or context managers to guarantee cleanup

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` MUST be checked for `unittest.TestCase` inheritance, `setUp`/`tearDown` implementation, and successful test discovery execution before accepting changes.
</enforcement>
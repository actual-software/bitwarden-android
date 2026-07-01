# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Public Test Contracts

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that validate JSON structure, configuration, or CI/CD artifacts, and for integration tests that validate public API contracts of utility functions.

### Rules

- **R-UTC-001** MUST: Public test contracts MUST be expressed as methods prefixed with `test_` that describe the behavior being validated.
- **R-UTC-002** MUST: All test classes that use fixtures MUST implement both `setUp` and `tearDown` methods for test isolation and resource cleanup.
- **R-UTC-003** MUST: Test methods MUST include docstrings that explain what contract or behavior is being validated.
- **R-UTC-004** SHOULD: Store test fixtures in a `fixtures/` subdirectory adjacent to test files, using descriptive names (e.g., `sample-valid1.json`, `sample-invalid.json`).
- **R-UTC-005** SHOULD: Construct fixture paths using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-UTC-006** SHOULD: Use `patch('sys.stdout', new=io.StringIO())` in `setUp` and `stop` in `tearDown` to suppress output from CLI utilities during testing.
- **R-UTC-007** SHOULD: Name test methods with `test_` prefix followed by descriptive names that communicate the contract being validated (e.g., `test_validate_json_valid`, `test_find_duplicates_returns_empty_list_when_no_duplicates`).
- **R-UTC-008** MAY: Use `setUpClass`/`tearDownClass` for shared fixtures across all test methods when fixture initialization is expensive and tests can safely share state without pollution risk.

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
- Fixture paths are constructed using `os.path.join(os.path.dirname(__file__), ...)`
- Test method names clearly describe the contract or behavior being validated

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` MUST follow these rules. CI pipeline MUST run unittest discovery on all `test_*.py` files. Code review MUST verify `setUp`/`tearDown` implementation for new test classes. Violations block merge.
</enforcement>
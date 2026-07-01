# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Methods Include

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that use `unittest.TestCase` and manage test fixtures through setUp/tearDown lifecycle methods.

### Rules

- **R-TEST-001** MUST: Test classes in `.github/scripts/` that manage fixtures MUST implement both `setUp` and `tearDown` methods for consistent test isolation and resource cleanup.
- **R-TEST-002** MUST: Test methods MUST follow the `test_*` naming convention to enable unittest discovery and execution.
- **R-TEST-003** SHOULD: Test methods SHOULD include docstrings that clearly describe the contract being tested.
- **R-TEST-004** SHOULD: Fixture paths SHOULD be constructed using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-005** SHOULD: Test fixtures SHOULD be stored in a `fixtures/` subdirectory adjacent to test files, using descriptive names (e.g., `sample-valid1.json`, `sample-invalid.json`).
- **R-TEST-006** SHOULD: Output suppression in setUp/tearDown SHOULD use `patch('sys.stdout', new=io.StringIO())` to suppress CLI utility output during testing.
- **R-TEST-007** SHOULD: tearDown implementations SHOULD use try/finally blocks or context managers to ensure cleanup runs even if tests fail.

### Verify

```bash
# Verify unittest.TestCase inheritance
grep -r 'class.*unittest\.TestCase' .github/scripts/

# Verify setUp implementation
grep -r 'def setUp\(self\):' .github/scripts/

# Verify tearDown implementation
grep -r 'def tearDown\(self\):' .github/scripts/

# Run unittest discovery
python -m unittest discover -s .github/scripts/ -p 'test_*.py'
```

**Accept when:**
- All test classes in `.github/scripts/` inherit from `unittest.TestCase`
- Test classes that use fixtures implement both `setUp` and `tearDown` methods
- Test methods follow `test_*` naming convention and include docstrings
- All tests pass when executed via unittest discovery
- Fixture paths use `os.path.join(os.path.dirname(__file__), ...)` for portability
- Test fixtures are stored in descriptive `fixtures/` subdirectories

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` must be checked for compliance with R-TEST-001 through R-TEST-007 before accepting changes.
</enforcement>
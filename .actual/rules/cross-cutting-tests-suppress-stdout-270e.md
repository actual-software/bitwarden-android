# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Tests Suppress Stdout

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that validate JSON structure, configuration, or CI/CD artifacts using unittest.TestCase with fixture initialization and resource cleanup.

### Rules

- **R-TEST-001** MUST: All test classes in `.github/scripts/` inherit from `unittest.TestCase`.
- **R-TEST-002** MUST: Test classes that use fixtures implement both `setUp` and `tearDown` methods.
- **R-TEST-003** MUST: Test methods follow the `test_*` naming convention and include docstrings explaining the contract being validated.
- **R-TEST-004** SHOULD: Store test fixtures in a `fixtures/` subdirectory adjacent to test files, using descriptive names (e.g., `sample-valid1.json`, `sample-invalid.json`).
- **R-TEST-005** SHOULD: Construct fixture paths using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-006** MAY: Tests MAY suppress stdout/stderr using patches or context managers (e.g., `patch('sys.stdout', new=io.StringIO())`) when testing CLI utilities to reduce noise.
- **R-TEST-007** SHOULD: Use try/finally blocks or context managers in `tearDown` to ensure cleanup runs even if tests fail.

### Verify

```bash
# Verify unittest.TestCase inheritance
grep -r 'class.*unittest\.TestCase' .github/scripts/

# Verify setUp implementation
grep -r 'def setUp\(self\):' .github/scripts/

# Verify tearDown implementation
grep -r 'def tearDown\(self\):' .github/scripts/

# Run all tests via unittest discovery
python -m unittest discover -s .github/scripts/ -p 'test_*.py'
```

**Accept when:**
- All test classes in `.github/scripts/` inherit from `unittest.TestCase`
- Test classes that use fixtures implement both `setUp` and `tearDown` methods
- Test methods follow `test_*` naming convention and include docstrings
- All tests pass when executed via unittest discovery
- Fixture paths use `os.path.join(os.path.dirname(__file__), ...)` for portability
- stdout/stderr suppression uses patches or context managers where appropriate

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in `.github/scripts/` MUST be validated against these rules before acceptance.
</enforcement>
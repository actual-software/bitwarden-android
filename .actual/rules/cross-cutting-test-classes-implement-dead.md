# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Classes Implement

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/` that use `unittest.TestCase` and manage test fixtures or resources.

### Rules

- **R-TEST-001** MUST: Test classes MUST implement `tearDown` method to clean up resources, restore state, and prevent test pollution.
- **R-TEST-002** MUST: All test classes in `.github/scripts/` MUST inherit from `unittest.TestCase`.
- **R-TEST-003** MUST: Test methods MUST follow the `test_*` naming convention and include docstrings explaining the contract being validated.
- **R-TEST-004** SHOULD: Construct fixture paths using `os.path.join(os.path.dirname(__file__), 'fixtures/filename')` to ensure portability across execution environments.
- **R-TEST-005** SHOULD: Store test fixtures in a `fixtures/` subdirectory adjacent to test files, using descriptive names.
- **R-TEST-006** MAY: Use `patch('sys.stdout', new=io.StringIO())` in `setUp` and stop in `tearDown` to suppress output from CLI utilities during testing.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. All test classes using fixtures MUST implement tearDown. CI pipeline MUST run unittest discovery on all test_*.py files in .github/scripts/ and fail the build if tests do not follow the unittest.TestCase pattern or if tearDown is missing from fixture-using test classes.
</enforcement>
# Adopt unittest and vitest as Standard Testing Frameworks: Tests Verify Both

These rules are ALWAYS ACTIVE for all Python test modules in `.github/scripts/*/test_*.py` and all TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** MUST: Tests MUST verify both positive cases (valid inputs) and negative cases (invalid inputs).
- **R-TEST-002** MUST: All Python test files MUST use `unittest.TestCase` base class with test methods prefixed by `test_`.
- **R-TEST-003** MUST: All TypeScript test files MUST use vitest with `describe`/`it` structure and `*.spec.ts` naming convention.
- **R-TEST-004** MUST: Test fixtures MUST be organized in dedicated `fixtures/` directories relative to test files.
- **R-TEST-005** MUST: Python tests MUST use `setUp`/`tearDown` lifecycle methods for resource initialization and cleanup.
- **R-TEST-006** MUST: TypeScript tests MUST use `beforeEach`/`afterEach` for test lifecycle management.
- **R-TEST-007** SHOULD: Test fixtures SHOULD be loaded using `os.path.join` (Python) or `node:path` (TypeScript) for proper path resolution.

### Verify

```bash
# Verify Python tests use unittest.TestCase
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests import from vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files to ensure coverage
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find .github/scripts -name 'test_*.py' | wc -l
find .claude/mcp -name '*.spec.ts' | wc -l

# Verify fixtures directory structure exists
find . -type d -name 'fixtures' | grep -E '(test_|spec)'
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- Both positive and negative test cases are present for validation logic, parser modules, and utility functions
- Python tests include `setUp`/`tearDown` lifecycle methods where applicable
- TypeScript tests include `beforeEach`/`afterEach` lifecycle hooks where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification of test framework compliance, test naming conventions, fixture organization, and comprehensive test coverage (both positive and negative cases). All violations MUST be flagged during code review and CI pipeline execution.
</enforcement>
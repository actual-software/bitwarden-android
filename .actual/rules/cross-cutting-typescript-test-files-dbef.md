# Adopt unittest and vitest as Standard Testing Frameworks: Typescript Test Files

These rules are ALWAYS ACTIVE for all TypeScript test files and Python test modules within the configured scope.

### Rules

- **R-TEST-001** MUST: TypeScript test files MUST use the `*.spec.ts` naming convention.
- **R-TEST-002** MUST: Python test files MUST use the `test_*.py` naming convention.
- **R-TEST-003** MUST: TypeScript test files MUST import and use vitest with `describe`/`it` block structure for organizing test suites.
- **R-TEST-004** MUST: Python test files MUST inherit from `unittest.TestCase` and use `test_*` method naming convention.
- **R-TEST-005** SHOULD: Test fixtures SHOULD be organized in dedicated `fixtures/` subdirectories relative to test files.
- **R-TEST-006** SHOULD: TypeScript tests SHOULD use `beforeEach`/`afterEach` for test lifecycle management.
- **R-TEST-007** SHOULD: Python tests SHOULD use `setUp`/`tearDown` for test lifecycle management.

### Verify

```bash
# Verify Python tests use unittest.TestCase base class
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests import vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files by naming convention
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find . -path './node_modules' -prune -o -path './.git' -prune -o -name '*.spec.ts' -type f -print
find . -path './node_modules' -prune -o -path './.git' -prune -o -name 'test_*.py' -type f -print
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- No test files exist with non-standard naming conventions (e.g., `*.test.ts`, `*_test.py`)

<enforcement>
Claude Code MUST NOT skip or defer verification of test file naming conventions and framework usage. Pull requests introducing tests with non-standard frameworks or naming patterns MUST be rejected during code review. CI pipeline execution MUST fail if test files do not follow these conventions.
</enforcement>
# Adopt unittest and vitest as Standard Testing Frameworks: Python Test Methods

These rules are ALWAYS ACTIVE for all Python test files in `.github/scripts/*/test_*.py` and TypeScript test files in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** MUST: Python test methods MUST follow the `test_*` naming convention.
- **R-TEST-002** MUST: All Python test files MUST use `unittest.TestCase` as the base class for test classes.
- **R-TEST-003** MUST: All TypeScript test files MUST use vitest with `describe`/`it` structure and `*.spec.ts` naming convention.
- **R-TEST-004** MUST: Test fixtures MUST be organized in dedicated `fixtures/` directories relative to test files.
- **R-TEST-005** SHOULD: Python tests SHOULD use `setUp`/`tearDown` lifecycle methods for resource initialization and cleanup.
- **R-TEST-006** SHOULD: TypeScript tests SHOULD use `beforeEach`/`afterEach` for test lifecycle management.

### Verify

```bash
# Verify Python tests use unittest.TestCase and test_* naming
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests use vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files to ensure coverage
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find .github/scripts -name 'test_*.py' -type f
find .claude/mcp -name '*.spec.ts' -type f
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- No test files exist outside the configured scope using non-standard frameworks or naming conventions

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files MUST conform to the specified frameworks and naming conventions before acceptance.
</enforcement>
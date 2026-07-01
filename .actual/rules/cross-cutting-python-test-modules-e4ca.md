# Adopt unittest and vitest as Standard Testing Frameworks: Python Test Modules

These rules are ALWAYS ACTIVE for all Python test modules in `.github/scripts/*/test_*.py` and TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** MUST: Python test modules MUST use `unittest.TestCase` as the base class for test organization.
- **R-TEST-002** MUST: Python test methods MUST be prefixed with `test_` and organized within classes inheriting from `unittest.TestCase`.
- **R-TEST-003** MUST: TypeScript test modules MUST use vitest with `describe` and `it` block structure for organizing test suites and individual test cases.
- **R-TEST-004** MUST: TypeScript test files MUST follow the `*.spec.ts` naming convention.
- **R-TEST-005** MUST: Test fixtures MUST be organized in dedicated `fixtures/` subdirectories relative to test files.
- **R-TEST-006** SHOULD: Python tests SHOULD use `setUp`/`tearDown` lifecycle methods for test initialization and cleanup.
- **R-TEST-007** SHOULD: TypeScript tests SHOULD use `beforeEach`/`afterEach` for test lifecycle management including resource initialization and cleanup.
- **R-TEST-008** SHOULD: Test fixtures SHOULD be loaded using `os.path.join` (Python) or `node:path` (TypeScript) for proper path resolution.

### Verify

```bash
# Verify Python tests use unittest.TestCase
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests import from vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count total test files
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find .github/scripts -name 'test_*.py' | wc -l
find .claude/mcp -name '*.spec.ts' | wc -l

# Verify fixtures directory structure
find . -type d -name 'fixtures' | grep -E '(test_|spec)'
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- Python tests use `setUp`/`tearDown` for lifecycle management
- TypeScript tests use `beforeEach`/`afterEach` for lifecycle management

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules during code review and CI pipeline execution. Pull requests introducing tests with non-standard frameworks or naming conventions MUST be rejected. CI pipeline execution of unittest (Python) and vitest (TypeScript) test suites MUST succeed.
</enforcement>
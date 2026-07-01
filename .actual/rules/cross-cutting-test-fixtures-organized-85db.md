# Adopt unittest and vitest as Standard Testing Frameworks: Test Fixtures Organized

These rules are ALWAYS ACTIVE for all Python test modules in `.github/scripts/*/test_*.py` and all TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** SHOULD: Test fixtures SHOULD be organized in dedicated `fixtures/` directories relative to test files.
- **R-TEST-002** MUST: All Python test files MUST use `unittest.TestCase` base class with test methods prefixed by `test_`.
- **R-TEST-003** MUST: All TypeScript test files MUST use vitest with `describe`/`it` structure and `*.spec.ts` naming convention.
- **R-TEST-004** SHOULD: Test lifecycle management SHOULD use `setUp`/`tearDown` (Python) or `beforeEach`/`afterEach` (TypeScript) for resource initialization and cleanup.
- **R-TEST-005** SHOULD: Test fixtures SHOULD be loaded using `os.path.join` (Python) or `node:path` (TypeScript) for proper path resolution.

### Verify

```bash
# Verify Python tests use unittest.TestCase
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests use vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find .github/scripts -name 'test_*.py' | wc -l
find .claude/mcp -name '*.spec.ts' | wc -l

# Verify fixtures directories exist
find . -path '*/fixtures/*' -type f | head -20
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- Test lifecycle methods (`setUp`/`tearDown` or `beforeEach`/`afterEach`) are present for resource management
- No test files use non-standard frameworks (pytest, Jest, or other alternatives) without documented exception

<enforcement>
Claude Code MUST NOT skip or defer verification of test framework compliance and fixture organization. All pull requests introducing test files MUST conform to these rules or include documented architectural exception approval.
</enforcement>
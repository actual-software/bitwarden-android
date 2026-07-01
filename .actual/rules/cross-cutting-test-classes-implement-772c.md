# Adopt unittest and vitest as Standard Testing Frameworks: Test Classes Implement

These rules are ALWAYS ACTIVE for all Python test modules in `.github/scripts/*/test_*.py` and all TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** SHOULD: Test classes SHOULD implement setUp and tearDown methods for test fixture initialization and cleanup.

### Verify

```bash
# Verify Python tests use unittest.TestCase with setUp/tearDown
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests use vitest with describe/it structure
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files to ensure coverage
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class and `test_*` method naming convention
- All TypeScript test files use vitest with `describe`/`it` structure and `*.spec.ts` naming convention
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- Python tests implement `setUp` and `tearDown` methods for fixture management
- TypeScript tests implement `beforeEach` and `afterEach` hooks for fixture management

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files must conform to the specified frameworks and lifecycle patterns before acceptance.
</enforcement>
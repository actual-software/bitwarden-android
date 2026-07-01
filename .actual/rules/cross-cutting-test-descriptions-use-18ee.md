# Adopt unittest and vitest as Standard Testing Frameworks: Test Descriptions Use

These rules are ALWAYS ACTIVE for all Python test modules in `.github/scripts/*/test_*.py` and all TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts`.

### Rules

- **R-TEST-001** SHOULD: Test descriptions SHOULD use docstrings (Python) or string literals (TypeScript) to document test intent.

### Verify

```bash
# Verify Python tests use unittest.TestCase with docstrings
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests import from vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files to ensure coverage
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l
```

**Accept when:**
- All Python test files use `unittest.TestCase` base class with `test_*` method naming convention and include docstrings documenting test intent
- All TypeScript test files use vitest with `describe/it` structure, `*.spec.ts` naming convention, and include string literals documenting test intent
- Test fixtures are organized in dedicated `fixtures/` directories with proper path resolution
- All test methods and test cases include descriptive documentation of their purpose

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files must conform to the documented framework patterns and include descriptive test documentation before code review approval.
</enforcement>
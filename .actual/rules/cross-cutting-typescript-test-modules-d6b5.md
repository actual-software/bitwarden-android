# Adopt unittest and vitest as Standard Testing Frameworks: Typescript Test Modules

These rules are ALWAYS ACTIVE for all TypeScript test modules in `.claude/mcp/**/src/**/*.spec.ts` and Python test modules in `.github/scripts/*/test_*.py`.

### Rules

- **R-TEST-001** MUST: TypeScript test modules MUST use vitest with describe/it block structure for test organization.
- **R-TEST-002** MUST: Python test modules MUST use unittest with TestCase classes and test_* method naming convention.
- **R-TEST-003** MUST: Test fixtures MUST be organized in dedicated fixtures/ subdirectories relative to test files.
- **R-TEST-004** MUST: TypeScript test files MUST follow the *.spec.ts naming convention.
- **R-TEST-005** MUST: Python test files MUST follow the test_*.py naming convention.
- **R-TEST-006** SHOULD: Use setUp/tearDown (Python) or beforeEach/afterEach (TypeScript) for test lifecycle management including resource initialization and cleanup.

### Verify

```bash
# Verify Python tests use unittest.TestCase
grep -r 'class.*unittest.TestCase' .github/scripts/*/test_*.py

# Verify TypeScript tests import vitest
grep -r "from 'vitest'" .claude/mcp/**/src/**/*.spec.ts

# Count test files by convention
find . -name 'test_*.py' -o -name '*.spec.ts' | wc -l

# Verify test file naming conventions
find .github/scripts -name 'test_*.py' | wc -l
find .claude/mcp -name '*.spec.ts' | wc -l
```

**Accept when:**
- All Python test files use unittest.TestCase base class and test_* method naming convention
- All TypeScript test files use vitest with describe/it structure and *.spec.ts naming convention
- Test fixtures are organized in dedicated fixtures/ directories with proper path resolution
- Python tests import unittest and create test classes inheriting from unittest.TestCase
- TypeScript tests import describe, it, and expect from vitest

<enforcement>
Claude Code MUST NOT skip or defer verification of test framework compliance. All test files must conform to the specified frameworks and naming conventions before acceptance.
</enforcement>
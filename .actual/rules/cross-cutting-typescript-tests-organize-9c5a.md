# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Typescript Tests Organize

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions, including unit tests, integration tests, and functional tests in both languages.

### Rules

- **R-TEST-001** SHOULD: TypeScript tests SHOULD organize related test cases using nested describe blocks to provide hierarchical test structure.
- **R-TEST-002** MUST: Python test files MUST import unittest and define test classes inheriting from unittest.TestCase with test methods prefixed with `test_`.
- **R-TEST-003** MUST: TypeScript test files MUST import describe, it, and expect from 'vitest' and organize tests using nested describe blocks for logical grouping.
- **R-TEST-004** SHOULD: Use setUp/tearDown in Python for fixture management and beforeEach/afterEach in TypeScript for equivalent lifecycle management.
- **R-TEST-005** SHOULD: Follow naming conventions with descriptive test method names in Python (test_<behavior>_<condition>) and descriptive strings in TypeScript it() blocks.

### Verify

```bash
# Verify Python test files use unittest
grep -r 'import unittest' --include='test_*.py' .github/scripts/

# Verify TypeScript test files use vitest
grep -r 'from vitest import' --include='*.spec.ts' .claude/

# Verify Python test classes inherit from unittest.TestCase
grep -r 'class.*unittest\.TestCase' --include='test_*.py' .

# Verify TypeScript tests use describe/it structure
grep -r 'describe\|it' --include='*.spec.ts' .
```

**Accept when:**
- All Python test files contain 'import unittest' and define classes inheriting from unittest.TestCase
- All TypeScript test files with .spec.ts extension import from 'vitest' and use describe/it structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results
- No plain assert statements are used in unittest.TestCase classes (use unittest assertion methods instead)

<enforcement>
Claude Code MUST NOT skip or defer verification. All test files in scope MUST comply with the specified framework requirements before code review approval.
</enforcement>
# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Python Tests Use

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions.

### Rules

- **R-UNITTEST-001** MUST: Python tests MUST use unittest assertion methods (assertTrue, assertFalse, assertEqual, assertIn) rather than plain assert statements.
- **R-UNITTEST-002** MUST: Python test files MUST import unittest and define test classes inheriting from unittest.TestCase with test methods prefixed with `test_`.
- **R-VITEST-001** MUST: TypeScript test files MUST import describe, it, and expect from 'vitest' and organize tests using nested describe blocks for logical grouping.
- **R-UNITTEST-003** SHOULD: Use setUp/tearDown in Python for fixture management and beforeEach/afterEach in TypeScript for equivalent lifecycle management.
- **R-UNITTEST-004** SHOULD: Follow naming conventions with descriptive test method names in Python (test_<behavior>_<condition>) and descriptive strings in TypeScript it() blocks.

### Verify

```bash
# Verify Python test files use unittest
grep -r 'import unittest' --include='test_*.py' .github/scripts/
grep -r 'class.*unittest\.TestCase' --include='test_*.py' .

# Verify TypeScript test files use vitest
grep -r 'from vitest import' --include='*.spec.ts' .claude/
grep -r 'describe\|it' --include='*.spec.ts' .

# Verify no plain assert statements in unittest test classes
grep -r 'assert ' --include='test_*.py' . | grep -v 'assertTrue\|assertFalse\|assertEqual\|assertIn\|assertRaises\|assertIsNone'
```

**Accept when:**
- All Python test files contain 'import unittest' and define classes inheriting from unittest.TestCase
- All TypeScript test files with .spec.ts extension import from 'vitest' and use describe/it structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results
- No plain assert statements are found in unittest.TestCase classes (only unittest assertion methods are used)

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI pipeline enforcement.
</enforcement>
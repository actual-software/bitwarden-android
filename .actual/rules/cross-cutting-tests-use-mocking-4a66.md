# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Tests Use Mocking

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions.

### Rules

- **R-TEST-001** MAY: Tests MAY use mocking and patching utilities provided by the respective framework ecosystem (unittest.mock for Python, vitest mocking for TypeScript).
- **R-TEST-002** MUST: All Python test files shall import unittest and define test classes inheriting from unittest.TestCase with test methods prefixed with `test_`.
- **R-TEST-003** MUST: All TypeScript test files shall import describe, it, and expect from 'vitest' and organize tests using nested describe blocks for logical grouping.
- **R-TEST-004** SHOULD: Use setUp/tearDown in Python for fixture management and beforeEach/afterEach in TypeScript for equivalent lifecycle management.
- **R-TEST-005** SHOULD: Follow naming conventions: descriptive test method names in Python (test_<behavior>_<condition>) and descriptive strings in TypeScript it() blocks.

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
Claude Code MUST NOT skip or defer verification. All test files must comply with the specified framework requirements before merge.
</enforcement>
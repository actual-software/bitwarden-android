# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Python Test Files

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions.

### Rules

- **R-TEST-001** MUST: Python test files MUST use unittest as the test framework with unittest.TestCase as the base class for test suites.
- **R-TEST-002** MUST: Python test files MUST import unittest and define test classes inheriting from unittest.TestCase with test methods prefixed with `test_`.
- **R-TEST-003** MUST: TypeScript test files MUST import describe, it, and expect from 'vitest' and organize tests using nested describe blocks for logical grouping.
- **R-TEST-004** SHOULD: Use setUp/tearDown in Python for fixture management and beforeEach/afterEach in TypeScript for equivalent lifecycle management.
- **R-TEST-005** SHOULD: Follow naming conventions: descriptive test method names in Python (test_<behavior>_<condition>) and descriptive strings in TypeScript it() blocks.
- **R-TEST-006** MAY: Legacy test files written in pytest may remain unchanged if migration cost exceeds benefit and tests are stable (EXC-001).
- **R-TEST-007** MAY: Specialized testing scenarios may use framework-specific features not available in unittest or vitest with documented exception (EXC-002).

### Verify

```bash
# Verify Python test files use unittest
grep -r 'import unittest' --include='test_*.py' .github/scripts/
grep -r 'class.*unittest\.TestCase' --include='test_*.py' .

# Verify TypeScript test files use vitest
grep -r 'from vitest import' --include='*.spec.ts' .claude/
grep -r 'describe\|it' --include='*.spec.ts' .

# Verify test execution in CI
# Python unittest discovery with 'test_*.py' pattern
# vitest configuration for '*.spec.ts' files
```

**Accept when:**
- All Python test files contain 'import unittest' and define classes inheriting from unittest.TestCase
- All TypeScript test files with .spec.ts extension import from 'vitest' and use describe/it structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results
- No plain assert statements are used in unittest.TestCase classes (detected via linting)

<enforcement>
Clause Code MUST NOT skip or defer verification. CI pipeline test execution MUST require unittest and vitest as test runners. Code review MUST verify test framework compliance for new test files. Static analysis linting rules MUST detect non-compliant test patterns. CI build MUST fail if tests cannot be discovered or executed by the specified framework.
</enforcement>
# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Python Test Classes

These rules are ALWAYS ACTIVE for all Python test files with `test_` prefix or `_test` suffix, and all TypeScript test files with `.spec.ts` or `.test.ts` extensions.

### Rules

- **R-UNITTEST-001** SHOULD: Python test classes SHOULD implement setUp and tearDown methods for test fixture initialization and cleanup when shared state is required.

### Verify

```bash
# Verify unittest imports in Python test files
grep -r 'import unittest' --include='test_*.py' .github/scripts/

# Verify vitest imports in TypeScript test files
grep -r 'from vitest import' --include='*.spec.ts' .claude/

# Verify unittest.TestCase inheritance in Python tests
grep -r 'class.*unittest\.TestCase' --include='test_*.py' .

# Verify describe/it structure in TypeScript tests
grep -r 'describe\|it' --include='*.spec.ts' .
```

**Accept when:**
- All Python test files contain `import unittest` and define classes inheriting from `unittest.TestCase`
- All TypeScript test files with `.spec.ts` extension import from `vitest` and use `describe/it` structure
- Test execution in CI successfully runs unittest for Python tests and vitest for TypeScript tests with passing results
- Python test classes implement `setUp` and `tearDown` methods for fixture management when shared state is required

<enforcement>
Claude Code MUST NOT skip or defer verification. All Python test classes SHOULD follow the setUp/tearDown pattern for fixture initialization and cleanup. Violations must be flagged during code review and CI pipeline execution.
</enforcement>
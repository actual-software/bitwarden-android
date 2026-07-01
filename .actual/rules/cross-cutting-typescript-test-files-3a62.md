# Standardize unittest and vitest as Test Frameworks for Python and TypeScript: Typescript Test Files

These rules are ALWAYS ACTIVE for all TypeScript test files with `.spec.ts` or `.test.ts` extensions, and all Python test files with `test_` prefix or `_test` suffix in the codebase.

### Rules

- **R-TEST-001** MUST: TypeScript test files MUST use vitest as the test framework with describe/it block structure for test organization.
- **R-TEST-002** MUST: TypeScript test files MUST import describe, it, and expect from the 'vitest' package.
- **R-TEST-003** MUST: TypeScript test files MUST organize tests using nested describe blocks for logical grouping.
- **R-TEST-004** SHOULD: TypeScript test files SHOULD use beforeEach/afterEach for equivalent lifecycle management to Python's setUp/tearDown.
- **R-TEST-005** SHOULD: TypeScript test files SHOULD follow naming conventions with descriptive strings in it() blocks.

### Verify

```bash
# Verify vitest imports in TypeScript test files
grep -r 'from vitest import' --include='*.spec.ts' .
grep -r 'from vitest import' --include='*.test.ts' .

# Verify describe/it structure in TypeScript test files
grep -r 'describe\|it' --include='*.spec.ts' .
grep -r 'describe\|it' --include='*.test.ts' .

# Verify test execution in CI
# (CI pipeline test execution requiring vitest as test runner)
```

**Accept when:**
- All TypeScript test files with .spec.ts or .test.ts extension import from 'vitest'
- All TypeScript test files use describe/it structure for test organization
- Test execution in CI successfully runs vitest for TypeScript tests with passing results
- No TypeScript test files use jest or other competing frameworks without documented exception

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules when reviewing or creating TypeScript test files.
</enforcement>
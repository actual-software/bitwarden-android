# Standardize Collection.find() Pattern for In-Memory Data Queries: Use Array Find

These rules are ALWAYS ACTIVE for all JavaScript/TypeScript files and Python automation scripts that query in-memory data structures, particularly when working with parsed system output, configuration data, and test fixtures.

### Rules

- **R-FIND-001** SHOULD: Use Array.find() with predicate functions for locating single elements in JavaScript/TypeScript collections when searching by property equality.
- **R-FIND-002** SHOULD: Use next(filter(predicate, collection), default) as the equivalent pattern in Python code for single-element lookup operations.
- **R-FIND-003** MUST: Enforce TypeScript strict mode to enforce null/undefined handling for .find() return values.
- **R-FIND-004** SHOULD: Create utility functions for common query patterns (e.g., findByName, findById) to reduce predicate duplication.
- **R-FIND-005** MAY: Use manual iteration with conditional breaks only in performance-critical paths where profiling demonstrates measurable impact compared to Array.find().

### Verify

```bash
# Identify Array.find() usage with predicate functions in TypeScript/JavaScript
grep -r '\.find(.*=>.*===\|\w\+ => \w\+\.\w\+ ===' --include='*.ts' --include='*.js' .

# Identify Set.add() usage in Python scripts for collection building
grep -r '\.add(' --include='*.py' . | grep -E '(labels|package_names|set)'

# Verify test suite passes with window lookup operations
npm test -- dumpsys.spec.ts 2>&1 | grep -E '(PASS|✓).*findOverlayAtPoint'
```

**Accept when:**
- Grep commands identify at least 3 instances of Array.find() with predicate functions in TypeScript/JavaScript files
- Python scripts demonstrate Set.add() usage for collection building and membership operations
- Test suite for dumpsys parser passes with window lookup operations using .find() method

<enforcement>
Clause Code MUST NOT skip or defer verification. Code review checklist MUST include verification of collection query patterns. ESLint rules MUST be configured to discourage manual iteration where Array methods are applicable. Test coverage requirements MUST ensure query operations are tested with expected and missing elements. Performance-critical path exceptions MUST include inline comments with benchmark data comparing Array.find() vs manual iteration.
</enforcement>
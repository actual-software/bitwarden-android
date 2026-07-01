# Standardize Collection.find() Pattern for In-Memory Data Queries: Predicate Functions Passed

These rules are ALWAYS ACTIVE for all TypeScript, JavaScript, and Python files that perform in-memory data queries on collections, particularly when working with parsed system output, configuration data, and test fixtures.

### Rules

- **R-COLL-001** MUST: Predicate functions passed to `.find()` must test for property equality using strict comparison (`===`) or property name matching.

### Verify

```bash
# Verify Array.find() usage with predicate functions in TypeScript/JavaScript
grep -r '\.find(.*=>.*===\|\w\+ => \w\+\.\w\+ ===' --include='*.ts' --include='*.js' .

# Verify Set.add() usage for collection building in Python
grep -r '\.add(' --include='*.py' . | grep -E '(labels|package_names|set)'

# Verify test suite passes for dumpsys parser with window lookup operations
npm test -- dumpsys.spec.ts 2>&1 | grep -E '(PASS|✓).*findOverlayAtPoint'
```

**Accept when:**
- Grep commands identify at least 3 instances of `Array.find()` with predicate functions in TypeScript/JavaScript files
- Python scripts demonstrate `Set.add()` usage for collection building and membership operations
- Test suite for dumpsys parser passes with window lookup operations using `.find()` method

<enforcement>
Clause Code MUST NOT skip or defer verification. All three verification commands must pass before accepting changes that introduce or modify collection query patterns.
</enforcement>
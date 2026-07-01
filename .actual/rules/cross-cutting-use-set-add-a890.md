# Standardize Collection.find() Pattern for In-Memory Data Queries: Use Set Add

These rules are ALWAYS ACTIVE for all TypeScript, JavaScript, and Python files performing in-memory data queries, collection building, and membership testing operations across test specifications, automation scripts, and operational code.

### Rules

- **R-COLL-001** SHOULD: Use Set.add() for building unique collections when membership testing or duplicate prevention is required.
- **R-COLL-002** SHOULD: Use Array.find() with predicate functions for single-element lookup operations to improve code readability and semantic clarity.
- **R-COLL-003** MUST: Enforce TypeScript strict mode to enforce null/undefined handling for .find() return values.
- **R-COLL-004** SHOULD: Create utility functions for common query patterns (e.g., findByName, findById) to reduce predicate duplication.
- **R-COLL-005** SHOULD: Use next(filter(predicate, collection), default) as the equivalent pattern to JavaScript Array.find() in Python code.
- **R-COLL-006** MAY: Use manual iteration with conditional breaks only in performance-critical paths where profiling demonstrates measurable impact.

### Verify

```bash
# Identify Array.find() usage with predicate functions in TypeScript/JavaScript
grep -r '\.find(.*=>.*===\|\w\+ => \w\+\.\w\+ ===' --include='*.ts' --include='*.js' .

# Identify Set.add() usage for collection building in Python
grep -r '\.add(' --include='*.py' . | grep -E '(labels|package_names|set)'

# Verify test suite passes for dumpsys parser with window lookup operations
npm test -- dumpsys.spec.ts 2>&1 | grep -E '(PASS|✓).*findOverlayAtPoint'
```

**Accept when:**
- Grep commands identify at least 3 instances of Array.find() with predicate functions in TypeScript/JavaScript files
- Python scripts demonstrate Set.add() usage for collection building and membership operations
- Test suite for dumpsys parser passes with window lookup operations using .find() method
- TypeScript strict null checks are enabled and enforced in tsconfig.json
- Code review checklist includes verification of collection query patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and must be checked before merge. Performance-critical path exceptions require inline documentation with benchmark data comparing Array.find() vs manual iteration.
</enforcement>
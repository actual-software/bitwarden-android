# Standardize Collection.find() Pattern for In-Memory Data Queries: Use Alternative Collection

These rules are ALWAYS ACTIVE for all TypeScript, JavaScript, and Python files that perform in-memory data queries, particularly in test specifications, automation scripts, and utilities that parse system output or configuration data.

### Rules

- **R-COLL-001** MUST: Use Array.find() for single-element lookup operations with predicate functions in TypeScript/JavaScript code.
- **R-COLL-002** MAY: Use alternative collection methods (filter, some, every) when query semantics require multiple results or boolean existence checks.
- **R-COLL-003** MUST: Use TypeScript strict mode to enforce null/undefined handling for .find() return values.
- **R-COLL-004** SHOULD: Create utility functions for common query patterns (e.g., findByName, findById) to reduce predicate duplication.
- **R-COLL-005** MUST: For Python code, use next(filter(predicate, collection), default) as the equivalent pattern to JavaScript Array.find().
- **R-COLL-006** SHOULD: Avoid Array.filter() followed by index access [0] for single-element lookup due to unnecessary performance overhead.
- **R-COLL-007** MAY: Use Map or Object lookup with key-based access for frequently queried large collections where pre-indexing justifies overhead.

### Verify

```bash
# Identify Array.find() usage with predicate functions in TypeScript/JavaScript
grep -r '\.find(.*=>.*===\|\w\+ => \w\+\.\w\+ ===' --include='*.ts' --include='*.js' .

# Identify Set.add() operations in Python scripts for collection building
grep -r '\.add(' --include='*.py' . | grep -E '(labels|package_names|set)'

# Verify test suite passes with window lookup operations
npm test -- dumpsys.spec.ts 2>&1 | grep -E '(PASS|✓).*findOverlayAtPoint'
```

**Accept when:**
- Grep commands identify at least 3 instances of Array.find() with predicate functions in TypeScript/JavaScript files
- Python scripts demonstrate Set.add() usage for collection building and membership operations
- Test suite for dumpsys parser passes with window lookup operations using .find() method
- TypeScript strict null checks are enabled and enforced
- Code review checklist verification of collection query patterns is documented

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must execute successfully before accepting code that modifies collection query patterns. Performance-critical path exceptions require inline benchmark documentation and explicit approval.
</enforcement>
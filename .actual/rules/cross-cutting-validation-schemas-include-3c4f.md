# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Validation Schemas Include

These rules are ALWAYS ACTIVE for all tool handlers in `src/tools/` that expose public API contracts (capture, tapAt, findElementWithObstruction) and coordinate with external ADB processes or filesystem operations.

### Rules

- **R-ASYNC-VAL-001** MUST: All public API tool handlers import Zod at the module level with `import { z } from 'zod'`.
- **R-ASYNC-VAL-002** MUST: All public API tool handlers define validation schemas as `const` objects using `z.object()` with field-level constraints before the handler function.
- **R-ASYNC-VAL-003** MUST: All public API tool handlers are declared as `async` functions that properly await ADB operations and filesystem calls.
- **R-ASYNC-VAL-004** MUST: Input validation occurs at the entry point of each handler using `schema.parse()` or `schema.safeParse()` before proceeding with handler logic.
- **R-ASYNC-VAL-005** MUST: All async handlers wrap ADB and filesystem operations in try/catch blocks for error handling.
- **R-ASYNC-VAL-006** MUST: Public API contracts (handler functions and result types) are exported as named exports for API consumers.
- **R-ASYNC-VAL-007** MAY: Validation schemas MAY include constraints such as `.int()`, `.nonnegative()`, `.min()` to enforce domain-specific invariants.
- **R-ASYNC-VAL-008** SHOULD: Use Zod's `z.infer<>` utility to derive TypeScript types from schemas, ensuring single source of truth and preventing schema drift.

### Verify

```bash
# Count Zod imports in tool files
grep -r "from 'zod'" src/tools/ | wc -l

# Count async handler declarations
grep -r "async.*handler\|async function" src/tools/*.ts | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/*.ts | wc -l
```

**Accept when:**
- All tool files in `src/tools/` import Zod and define at least one `z.object()` schema
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as `async` functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files
- All handlers validate inputs before proceeding with execution logic
- All async operations are properly awaited and wrapped in error handling

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests adding new tools without Zod validation are blocked until schemas are added. Existing tools without validation are flagged for refactoring in technical debt backlog.
</enforcement>
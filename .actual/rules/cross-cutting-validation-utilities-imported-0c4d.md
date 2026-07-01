# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Validation Utilities Imported

These rules are ALWAYS ACTIVE for all tool handlers in `src/tools/` that expose public API contracts (capture, tapAt, findElementWithObstruction) requiring input validation and asynchronous execution with external ADB processes and filesystem operations.

### Rules

- **R-ASYNC-VAL-001** MUST: Validation utilities MUST be imported from `'../utils/validation.js'` to promote reuse across tool implementations.
- **R-ASYNC-VAL-002** MUST: All public API handlers (capture, tapAt, findElementWithObstruction) MUST be declared as async functions.
- **R-ASYNC-VAL-003** MUST: Zod MUST be imported at the top of each tool module: `import { z } from 'zod'`.
- **R-ASYNC-VAL-004** MUST: Validation schemas MUST be defined as const objects before handler functions using `z.object()` with field-level constraints.
- **R-ASYNC-VAL-005** MUST: Schema validation MUST occur at the entry point of each handler using `schema.parse()` or `schema.safeParse()` before proceeding with handler logic.
- **R-ASYNC-VAL-006** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap in try/catch for error handling.
- **R-ASYNC-VAL-007** MUST: Both handler functions and result types (e.g., FindElementResult) MUST be exported as named exports for API consumers.
- **R-ASYNC-VAL-008** SHOULD: Zod validation errors SHOULD be wrapped in error handling that transforms validation errors into user-friendly messages with field-level details.
- **R-ASYNC-VAL-009** SHOULD: TypeScript types SHOULD be derived from Zod schemas using `z.infer<>` utility to ensure single source of truth and prevent schema drift.

### Verify

```bash
# Count Zod imports across tool files
grep -r "from 'zod'" src/tools/ | wc -l

# Count async handler declarations
grep -r "async.*handler\|async function" src/tools/*.ts | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/*.ts | wc -l

# Verify validation utilities are imported from correct path
grep -r "from.*utils/validation" src/tools/ | wc -l
```

**Accept when:**
- All tool files in `src/tools/` import Zod and define at least one `z.object()` schema
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files
- Validation utilities are imported from `'../utils/validation.js'` in all tool implementations

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests adding new tools without Zod validation are blocked until schemas are added. Existing tools without validation are flagged for refactoring in technical debt backlog. Runtime errors from unvalidated inputs are escalated as P1 bugs requiring immediate schema addition.
</enforcement>
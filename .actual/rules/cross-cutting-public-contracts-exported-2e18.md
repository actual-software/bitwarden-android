# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Public Contracts Exported

These rules are ALWAYS ACTIVE for all public API tool handlers in `src/tools/` that expose contracts to external callers, requiring consistent input validation, asynchronous execution patterns, and named exports.

### Rules

- **R-ASYNC-ZOD-001** MUST: Public API contracts MUST be exported as named exports (e.g., capture, tapAt, FindElementResult, findElementWithObstruction).
- **R-ASYNC-ZOD-002** MUST: All tool files in `src/tools/` that expose public API handlers MUST import Zod at the top: `import { z } from 'zod'`.
- **R-ASYNC-ZOD-003** MUST: All public API handlers (capture, tapAt, findElementWithObstruction) MUST be declared as async functions.
- **R-ASYNC-ZOD-004** MUST: Validation schemas MUST be defined as const objects before handler functions using `z.object()` with field-level constraints.
- **R-ASYNC-ZOD-005** MUST: Input validation MUST occur at the entry point of each handler using `schema.parse()` or `schema.safeParse()` before proceeding with handler logic.
- **R-ASYNC-ZOD-006** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap execution in try/catch for error handling.
- **R-ASYNC-ZOD-007** SHOULD: Use Zod's `z.infer<>` utility to derive TypeScript types from schemas, ensuring single source of truth and preventing schema drift.
- **R-ASYNC-ZOD-008** SHOULD: Wrap Zod validation errors in error handling that transforms them into user-friendly messages with field-level details.

### Verify

```bash
# Count Zod imports across tool files
grep -r "from 'zod'" src/tools/ | wc -l

# Count async handler declarations
grep -r "async.*handler\|async function" src/tools/*.ts | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/*.ts | wc -l

# Verify named exports for public contracts
grep -r "export.*\(capture\|tapAt\|FindElementResult\|findElementWithObstruction\)" src/tools/ | wc -l
```

**Accept when:**
- All tool files in `src/tools/` import Zod and define at least one `z.object()` schema.
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions.
- Verification commands show consistent usage of Zod schemas across at least 3 tool files.
- Public API contracts are exported as named exports with clear API boundaries.
- Validation occurs at handler entry points before execution logic proceeds.

<enforcement>
Claude Code MUST NOT skip or defer verification. All tool handlers exposing public API contracts MUST satisfy R-ASYNC-ZOD-001 through R-ASYNC-ZOD-006 before code review approval. Violations are P1 bugs requiring immediate schema addition.
</enforcement>
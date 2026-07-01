# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Tool Handlers Implemented

These rules are ALWAYS ACTIVE for all tool handlers in `src/tools/` that expose public API contracts (capture, tapAt, findElementWithObstruction) and coordinate with ADB operations or filesystem I/O.

### Rules

- **R-ASYNC-001** MUST: Tool handlers MUST be implemented as async functions to coordinate with ADB operations and filesystem I/O.
- **R-ASYNC-002** MUST: All tool files in `src/tools/` MUST import Zod at the top: `import { z } from 'zod'`.
- **R-ASYNC-003** MUST: Validation schemas MUST be defined as const objects before handler functions using `z.object()` with field-level constraints.
- **R-ASYNC-004** MUST: Input validation MUST occur at the entry point of each handler using `schema.parse()` or `schema.safeParse()` before proceeding with handler logic.
- **R-ASYNC-005** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap execution in try/catch for error handling.
- **R-ASYNC-006** MUST: Handler functions and result types (e.g., FindElementResult) MUST be exported as named exports for API consumers.
- **R-ASYNC-007** SHOULD: Zod validation errors SHOULD be wrapped in error handling that transforms them into user-friendly messages with field-level details.
- **R-ASYNC-008** SHOULD: TypeScript types SHOULD be derived from Zod schemas using `z.infer<>` to ensure a single source of truth and prevent schema drift.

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
- All tool files in `src/tools/` import Zod and define at least one `z.object()` schema.
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions.
- Verification commands show consistent usage of Zod schemas across at least 3 tool files.
- No tool handler lacks Zod validation or is implemented as a synchronous function.

<enforcement>
Claude Code MUST NOT skip or defer verification. All tool handlers must pass the verification commands before acceptance. Pull requests adding new tools without Zod validation are blocked until schemas are added.
</enforcement>
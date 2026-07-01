# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Public Tool Handlers

These rules are ALWAYS ACTIVE for all public API tool handlers in `src/tools/` that expose contracts for capture, tapAt, findElementWithObstruction, and similar external-process-coordinating functions.

### Rules

- **R-HANDLER-001** MUST: All public API tool handlers MUST use Zod schemas to validate input parameters before execution.
- **R-HANDLER-002** MUST: All public API tool handlers MUST be declared as async functions to enable non-blocking coordination with ADB processes and filesystem operations.
- **R-HANDLER-003** MUST: Validation schemas MUST be defined as const objects using `z.object()` before handler functions in the same module.
- **R-HANDLER-004** MUST: Zod MUST be imported at the top of each tool module: `import { z } from 'zod'`.
- **R-HANDLER-005** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap in try/catch for error handling.
- **R-HANDLER-006** MUST: Handler entry points MUST call `schema.parse()` or `schema.safeParse()` to validate inputs before proceeding with business logic.
- **R-HANDLER-007** SHOULD: Export both the handler function and any result types (e.g., FindElementResult) as named exports for API consumers.
- **R-HANDLER-008** SHOULD: Use Zod's `z.infer<>` utility to derive TypeScript types from schemas, ensuring single source of truth and preventing schema drift.

### Verify

```bash
# Count Zod imports across tool files
grep -r "from 'zod'" src/tools/ | wc -l

# Count async handler declarations
grep -r "async.*handler\|async function" src/tools/*.ts | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/*.ts | wc -l
```

**Accept when:**
- All tool files in `src/tools/` import Zod and define at least one `z.object()` schema
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files
- No public API tool handler exists without Zod validation at its entry point

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests adding new tools without Zod validation are blocked until schemas are added. Existing tools without validation must be flagged for refactoring in technical debt backlog.
</enforcement>
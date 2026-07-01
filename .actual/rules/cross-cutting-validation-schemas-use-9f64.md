# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Validation Schemas Use

These rules are ALWAYS ACTIVE for all tool handlers in `src/tools/` that expose public API contracts, including input validation for parameters passed to capture, tapAt, and findElementWithObstruction functions, and async coordination with ADB shell commands and filesystem operations.

### Rules

- **R-VALIDATION-001** MUST: Validation schemas MUST use `z.object()` with typed fields (`z.number()`, `z.boolean()`, `z.string()`) and MUST specify defaults using `.default()` where appropriate.
- **R-VALIDATION-002** MUST: All public API handlers (capture, tapAt, findElementWithObstruction) MUST be declared as async functions.
- **R-VALIDATION-003** MUST: Import Zod at the top of each tool module: `import { z } from 'zod'`.
- **R-VALIDATION-004** MUST: Define validation schemas as const objects before handler functions, using `z.object()` with field-level constraints.
- **R-VALIDATION-005** MUST: Use `schema.parse()` or `schema.safeParse()` at the entry point of each handler to validate inputs before proceeding.
- **R-VALIDATION-006** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap in try/catch for error handling.
- **R-VALIDATION-007** MUST: Export both the handler function and any result types (e.g., FindElementResult) as named exports for API consumers.
- **R-VALIDATION-008** SHOULD: Wrap Zod validation in error handling that transforms validation errors into user-friendly messages with field-level details.
- **R-VALIDATION-009** SHOULD: Use Zod's `z.infer<>` utility to derive TypeScript types from schemas, ensuring single source of truth.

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
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests adding new tools without Zod validation are blocked until schemas are added. Existing tools without validation are flagged for refactoring in technical debt backlog. Runtime errors from unvalidated inputs are escalated as P1 bugs requiring immediate schema addition.
</enforcement>
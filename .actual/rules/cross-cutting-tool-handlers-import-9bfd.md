# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Tool Handlers Import

These rules are ALWAYS ACTIVE for all tool handler files in `src/tools/` that expose public API contracts (capture, tapAt, findElementWithObstruction) requiring consistent input validation and asynchronous execution patterns.

### Rules

- **R-TOOL-001** MUST: Tool handlers MUST import core dependencies (zod, node:path, node:fs) and domain modules (../adb/adb.js, ../geometry/*) at the module level.
- **R-TOOL-002** MUST: All public API handlers (capture, tapAt, findElementWithObstruction) MUST be declared as async functions.
- **R-TOOL-003** MUST: Input validation MUST use Zod schemas defined as const objects before handler functions, using z.object() with field-level constraints.
- **R-TOOL-004** MUST: Validation MUST occur at the entry point of each handler using schema.parse() or schema.safeParse() before proceeding with handler logic.
- **R-TOOL-005** MUST: All async handlers MUST properly await ADB operations and filesystem calls, and wrap in try/catch for error handling.
- **R-TOOL-006** MUST: Both handler functions and result types (e.g., FindElementResult) MUST be exported as named exports for API consumers.
- **R-TOOL-007** SHOULD: Zod validation errors SHOULD be wrapped in error handling that transforms validation errors into user-friendly messages with field-level details.
- **R-TOOL-008** SHOULD: TypeScript types SHOULD be derived from Zod schemas using z.infer<> utility to ensure single source of truth and prevent schema drift.

### Verify

```bash
# Count Zod imports in tool handlers
grep -r "from 'zod'" src/tools/ | wc -l

# Count async handler declarations
grep -r "async.*handler\|async function" src/tools/*.ts | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/*.ts | wc -l
```

**Accept when:**
- All tool files in src/tools/ import Zod and define at least one z.object() schema
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files
- No tool handler exposes public API contracts without Zod validation schemas
- All async handlers include try/catch error handling for ADB and filesystem operations

<enforcement>
Clause Code MUST NOT skip or defer verification. Pull requests adding new tools without Zod validation are blocked until schemas are added. Existing tools without validation must be flagged for refactoring in technical debt backlog.
</enforcement>
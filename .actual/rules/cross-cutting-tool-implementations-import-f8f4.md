# Adopt Zod Schema Validation for Tool Input Parameters: Tool Implementations Import

These rules are ALWAYS ACTIVE for all tool handler implementations in `src/tools/` that accept external input parameters from MCP clients.

### Rules

- **R-ZOD-001** MUST: Tool implementations MUST import validation utilities from `'../utils/validation.js'` for consistent error handling.
- **R-ZOD-002** MUST: Tool handlers that accept external parameters MUST define input schemas using `z.object()` with appropriate field validators before the handler function.
- **R-ZOD-003** MUST: Coordinate parameters MUST use `.int().nonnegative()` validators to enforce non-negative integer constraints.
- **R-ZOD-004** MUST: Timing parameters MUST use `.min(0)` validators to enforce valid timing ranges.
- **R-ZOD-005** MUST: Optional flags MUST use `.optional().default()` for proper default value handling.
- **R-ZOD-006** MUST: Tool implementations MUST import Zod at the top of each file: `import { z } from 'zod'`.
- **R-ZOD-007** SHOULD: Export inferred TypeScript types using `z.infer<typeof schema>` for use in function signatures and documentation.
- **R-ZOD-008** SHOULD: Pass schemas to validation utilities to parse and validate input, handling validation errors with clear messages.

### Verify

```bash
# Count Zod imports in tool implementations
grep -r "from 'zod'" src/tools/ | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/ | wc -l

# Count validation utility imports
grep -r "../utils/validation" src/tools/ | wc -l
```

**Accept when:**
- All tool handlers in `src/tools/` that accept external parameters import `'zod'` and define validation schemas
- Grep commands show consistent usage of `z.object()` schema definitions across tool implementations
- Validation utility imports from `'../utils/validation.js'` are present in all relevant tool files
- TypeScript compilation succeeds, confirming type safety through schema inference

<enforcement>
Claude Code MUST NOT skip or defer verification. All tool handlers accepting external parameters MUST conform to these rules before merge. Pull requests lacking Zod validation schemas are rejected during code review. CI pipeline fails if tool files lack required validation imports.
</enforcement>
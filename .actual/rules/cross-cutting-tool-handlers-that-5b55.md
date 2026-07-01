# Adopt Zod Schema Validation for Tool Input Parameters: Tool Handlers That

These rules are ALWAYS ACTIVE for all tool handler implementations in `src/tools/` that accept external input parameters from MCP clients.

### Rules

- **R-ZOD-001** MUST: All tool handlers that accept external input parameters MUST define a Zod schema using `z.object()` to validate input structure and types.
- **R-ZOD-002** MUST: Import Zod and validation utilities at the top of each tool handler file: `import { z } from 'zod'` and validation utilities from `'../utils/validation.js'`.
- **R-ZOD-003** MUST: Define the input schema as a const using `z.object()` with appropriate field validators before the handler function.
- **R-ZOD-004** MUST: Use `.int().nonnegative()` for coordinate parameters, `.min(0)` for timing parameters, and `.optional().default()` for optional flags.
- **R-ZOD-005** MUST: Pass the schema to the validation utility to parse and validate input, handling validation errors with clear messages.
- **R-ZOD-006** SHOULD: Export the inferred TypeScript type using `z.infer<typeof schema>` for use in function signatures and documentation.

### Verify

```bash
# Count Zod imports in tool handlers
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
Clause Code MUST NOT skip or defer verification. Pull requests adding tool handlers without Zod validation are rejected during code review. CI pipeline fails if tool files lack required validation imports. Runtime errors from unvalidated input are treated as P1 bugs requiring immediate remediation.
</enforcement>
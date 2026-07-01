# Adopt Zod Schema Validation for Tool Input Parameters: Numeric Coordinate Parameters

These rules are ALWAYS ACTIVE for all tool handler implementations in `src/tools/` that accept external input parameters from MCP clients.

### Rules

- **R-ZOD-001** MUST: Numeric coordinate parameters (x, y) MUST be validated as non-negative integers using `z.number().int().nonnegative()`
- **R-ZOD-002** MUST: All tool handlers accepting external parameters MUST import Zod at the top: `import { z } from 'zod'`
- **R-ZOD-003** MUST: All tool handlers accepting external parameters MUST import validation utilities: `import validation from '../utils/validation.js'`
- **R-ZOD-004** MUST: Input schemas MUST be defined as a const using `z.object()` with appropriate field validators before the handler function
- **R-ZOD-005** MUST: Timing parameters MUST be validated with `.min(0)` constraint
- **R-ZOD-006** SHOULD: Optional flags SHOULD use `.optional().default()` for sensible defaults
- **R-ZOD-007** SHOULD: TypeScript types SHOULD be exported using `z.infer<typeof schema>` for use in function signatures
- **R-ZOD-008** SHOULD: Validation errors SHOULD be handled with clear, descriptive messages

### Verify

```bash
# Count Zod imports across tool handlers
grep -r "from 'zod'" src/tools/ | wc -l

# Count z.object() schema definitions
grep -r "z\.object({" src/tools/ | wc -l

# Count validation utility imports
grep -r "../utils/validation" src/tools/ | wc -l
```

**Accept when:**
- All tool handlers in `src/tools/` that accept external parameters import `'zod'`
- All relevant tool files define validation schemas using `z.object()`
- All relevant tool files import validation utilities from `'../utils/validation.js'`
- Coordinate parameters use `.int().nonnegative()` validation
- TypeScript compilation succeeds with type inference from schemas
- Code review confirms consistent schema patterns across implementations

<enforcement>
Claude Code MUST NOT skip or defer verification. All tool handlers accepting external parameters MUST conform to these validation rules before merge. Violations are treated as blocking code review issues.
</enforcement>
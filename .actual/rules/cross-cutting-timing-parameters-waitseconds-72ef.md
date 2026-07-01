# Adopt Zod Schema Validation for Tool Input Parameters: Timing Parameters Waitseconds

These rules are ALWAYS ACTIVE for all tool handler implementations in `src/tools/` that accept external input parameters, particularly those handling timing values, coordinates, and boolean flags.

### Rules

- **R-TIMING-001** MUST: Timing parameters (waitSeconds, delays) MUST be validated with minimum value constraints using `z.number().min()`.
- **R-TIMING-002** MUST: All tool handlers accepting external parameters MUST import Zod and define validation schemas using `z.object()` before the handler function.
- **R-TIMING-003** MUST: Input validation MUST use centralized validation utilities from `../utils/validation.js` for consistent error handling and messages.
- **R-TIMING-004** SHOULD: Coordinate parameters SHOULD use `.int().nonnegative()` validators; timing parameters SHOULD use `.min(0)` constraints.
- **R-TIMING-005** SHOULD: Optional flags SHOULD use `.optional().default()` patterns in schema definitions.
- **R-TIMING-006** SHOULD: TypeScript types SHOULD be exported using `z.infer<typeof schema>` for use in function signatures and documentation.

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
- Validation utility imports from `../utils/validation.js` are present in all relevant tool files
- Timing parameters use `z.number().min()` constraints with appropriate minimum values
- TypeScript compilation succeeds, confirming type safety through schema inference

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All tool handlers accepting external parameters MUST conform to R-TIMING-001 through R-TIMING-006 before merge. Violations are treated as blocking issues requiring remediation.
</enforcement>
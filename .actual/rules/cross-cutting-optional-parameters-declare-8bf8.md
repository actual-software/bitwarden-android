# Adopt Zod Schema Validation for Tool Input Parameters: Optional Parameters Declare

These rules are ALWAYS ACTIVE for all tool handler implementations in `src/tools/` that accept external input parameters.

### Rules

- **R-ZOD-001** SHOULD: Optional parameters SHOULD declare default values using `.optional().default()` to simplify client usage.

### Verify

```bash
# Verify Zod imports are present in tool handlers
grep -r "from 'zod'" src/tools/ | wc -l

# Verify z.object() schema definitions are used
grep -r "z\.object({" src/tools/ | wc -l

# Verify validation utility imports are present
grep -r "../utils/validation" src/tools/ | wc -l
```

**Accept when:**
- All tool handlers in `src/tools/` that accept external parameters import `'zod'` and define validation schemas
- Grep commands show consistent usage of `z.object()` schema definitions across tool implementations
- Validation utility imports from `'../utils/validation.js'` are present in all relevant tool files
- Optional parameters use `.optional().default()` pattern for sensible defaults

<enforcement>
Clause Code MUST NOT skip or defer verification. All tool handlers accepting external input MUST conform to this schema validation pattern with explicit default declarations for optional parameters.
</enforcement>
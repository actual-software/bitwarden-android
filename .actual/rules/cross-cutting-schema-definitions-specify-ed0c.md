# Enforce Schema-Based Input Validation for Public API Endpoints: Schema Definitions Specify

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-SCHEMA-001** MUST: Schema definitions MUST specify type constraints, required fields, and acceptable value ranges using the validation library's type system (z.object, z.number, z.boolean, etc.)

### Verify

```bash
# Count schema validation usage in TypeScript tools
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Count JSON parsing in Python scripts
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions
- For TypeScript tools, validation schemas are defined using zod's z.object() with explicit types (z.number().int().nonnegative(), z.boolean().optional().default(value))
- For Python scripts, json.load() is used with subsequent schema validation or a Python schema validation library (pydantic, marshmallow)

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints accepting external input MUST include schema-based validation before processing. Pull requests introducing API endpoints without validation are blocked until validation is added.
</enforcement>
# Enforce Schema-Based Input Validation for Public API Endpoints: Optional Parameters Declare

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-SCHEMA-001** SHOULD: Optional parameters SHOULD declare explicit default values in the schema definition rather than handling defaults in business logic.

### Verify

```bash
# Verify schema validation presence in TypeScript tools
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Verify JSON parsing in Python scripts
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions
- Optional parameters in schemas explicitly declare default values using z.optional().default(value) or equivalent patterns

<enforcement>
Claude Code MUST NOT skip or defer verification. All new API endpoints and modifications to existing endpoints must include schema-based validation with explicit default value declarations for optional parameters before code review approval.
</enforcement>
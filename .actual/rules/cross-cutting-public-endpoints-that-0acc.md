# Enforce Schema-Based Input Validation for Public API Endpoints: Public Endpoints That

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-SCHEMA-001** MUST: All public API endpoints that accept external input MUST validate input using a schema validation library (zod for TypeScript, json.load with schema validation for Python) before processing.

### Verify

```bash
# Count schema validation usage in TypeScript tools
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Count JSON loading in Python scripts
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints must be validated using schema-based libraries before merging. Pull requests introducing API endpoints without validation are blocked until validation is added.
</enforcement>
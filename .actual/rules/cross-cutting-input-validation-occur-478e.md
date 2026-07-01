# Enforce Schema-Based Input Validation for Public API Endpoints: Input Validation Occur

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-VALIDATION-001** MUST: Input validation MUST occur at the API boundary before the input reaches core business logic or is passed to downstream services.

### Verify

```bash
# Check for schema validation usage in TypeScript tool handlers
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Check for JSON parsing in Python scripts
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation-specific tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions
- For TypeScript tools, validation schemas are defined using zod's z.object() with explicit types
- For Python scripts, json.load() is used with subsequent schema validation or a Python schema validation library (pydantic, marshmallow)

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints must demonstrate schema-based input validation at the boundary before processing external input. Code review and CI/CD pipeline tests must verify validation behavior for each endpoint.
</enforcement>
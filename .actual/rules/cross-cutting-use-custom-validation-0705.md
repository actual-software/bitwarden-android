# Enforce Schema-Based Input Validation for Public API Endpoints: Use Custom Validation

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-VAL-001** MAY: APIs MAY use custom validation functions for complex business rules that cannot be expressed through declarative schema constraints.

### Verify

```bash
# Verify schema validation usage across TypeScript tools
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Verify JSON validation in Python scripts
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation-specific tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions
- For TypeScript tools, validation schemas are defined using zod's z.object() with explicit types
- For Python scripts, json.load() is used with subsequent schema validation or a Python schema validation library

<enforcement>
Claude Code MUST NOT skip or defer verification. All public API endpoints accepting external input MUST implement schema-based validation before processing. Code review and CI/CD pipeline checks are mandatory for all new endpoints.
</enforcement>
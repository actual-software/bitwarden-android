# Enforce Schema-Based Input Validation for Public API Endpoints: Numeric Inputs Include

These rules are ALWAYS ACTIVE for all public and external API endpoints that accept external input, including MCP tool handlers, GitHub automation scripts, XML parsing functions, and any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data.

### Rules

- **R-SCHEMA-001** SHOULD: Numeric inputs SHOULD include range constraints (min, max, nonnegative) and type constraints (int, float) appropriate to their domain.

### Verify

```bash
# Verify TypeScript tools use schema validation
grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l

# Verify Python scripts use json.load with validation
grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l

# Run validation tests
npm test -- --grep 'validation' || python -m pytest -k validation
```

**Accept when:**
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions
- Numeric input schemas explicitly define type constraints (int, float) and range constraints (min, max, nonnegative) where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification. All new API endpoints accepting numeric inputs MUST include schema-based validation with explicit range and type constraints before processing. Pull requests introducing endpoints without such validation are blocked until validation is added.
</enforcement>
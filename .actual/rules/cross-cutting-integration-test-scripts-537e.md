# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Integration Test Scripts

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON responses from external APIs (JIRA, GitHub, and similar services), as well as integration test utilities that process configuration files with optional fields.

### Rules

- **R-INT-001** MUST: Integration test scripts MUST use the `.get()` method when accessing dictionary keys from external API responses.
- **R-INT-002** MUST: When accessing nested fields, use `.get()` with empty dict default for intermediate keys: `response.get('fields', {}).get('field_name')`.
- **R-INT-003** SHOULD: Choose default values that make sense for the business logic: empty string for text, empty list for collections, None when absence needs explicit handling.
- **R-INT-004** SHOULD: Add comments documenting why a field might be missing when using `.get()` for non-obvious cases.
- **R-INT-005** MAY: Consider logging at debug level when `.get()` returns a default value to aid troubleshooting.

### Verify

```bash
# Count .get() usage in integration scripts
grep -r '\.get(' .github/scripts/*.py | wc -l

# Count direct bracket notation (potential violations)
grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l

# Verify scripts compile without syntax errors
python -m py_compile .github/scripts/*.py
```

**Accept when:**
- Integration scripts in `.github/scripts/` use `.get()` for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields
- No KeyError exceptions are raised during CI/CD workflow execution

<enforcement>
Clause Code MUST NOT skip or defer verification. All integration scripts must be reviewed for compliance with R-INT-001 through R-INT-005 before merge. Violations trigger code review feedback requesting `.get()` usage for external API access.
</enforcement>
# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Nested Field Access

These rules are ALWAYS ACTIVE for Python scripts in `.github/scripts/` that parse JSON responses from external APIs, integration test utilities that process configuration files with optional fields, and automation scripts that interact with GitHub API, JIRA API, or similar external services.

### Rules

- **R-NESTED-001** SHOULD: Nested field access SHOULD chain .get() calls (e.g., `response.get('fields', {}).get('field_name')`) to handle missing intermediate keys when accessing external API response fields.
- **R-NESTED-002** SHOULD: Choose default values that make sense for the business logic: empty string for text, empty list for collections, None when absence needs explicit handling.
- **R-NESTED-003** SHOULD: Add comments documenting why a field might be missing when using .get() for non-obvious cases.
- **R-NESTED-004** SHOULD: Consider logging at debug level when .get() returns a default value to aid troubleshooting.
- **R-NESTED-005** MUST: Use direct bracket notation only for guaranteed fields with documented justification in code comments.

### Verify

```bash
# Count .get() usage in integration scripts
grep -r '\.get(' .github/scripts/*.py | wc -l

# Count direct bracket notation (potential violations)
grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l

# Verify Python syntax
python -m py_compile .github/scripts/*.py
```

**Accept when:**
- Integration scripts in `.github/scripts/` use `.get()` for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields
- Nested field access chains `.get()` calls with appropriate default values for intermediate keys

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration scripts must be reviewed for compliance with nested field access patterns before acceptance.
</enforcement>
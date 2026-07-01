# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Scripts Use Direct

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON responses from external APIs (GitHub, JIRA, or similar services) and integration test utilities that process configuration files with optional fields.

### Rules

- **R-DICT-001** SHOULD: Scripts SHOULD use `.get()` method for accessing fields from external API responses to safely handle optional or missing fields without raising KeyError exceptions.
- **R-DICT-002** SHOULD: Scripts SHOULD use direct key access (bracket notation) only when the field is guaranteed to exist by API contract or when KeyError is the desired behavior for contract violations.
- **R-DICT-003** SHOULD: When accessing nested fields, use `.get()` with empty dict default for intermediate keys: `response.get('fields', {}).get('field_name')`.
- **R-DICT-004** SHOULD: Choose default values that make sense for the business logic: empty string for text, empty list for collections, None when absence needs explicit handling.
- **R-DICT-005** MAY: Add comments documenting why a field might be missing when using `.get()` for non-obvious cases.
- **R-DICT-006** MAY: Consider logging at debug level when `.get()` returns a default value to aid troubleshooting.

### Verify

```bash
# Count .get() usage in scripts
grep -r '\.get(' .github/scripts/*.py | wc -l

# Count direct bracket notation (excluding .get() patterns)
grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l

# Verify Python syntax
python -m py_compile .github/scripts/*.py
```

**Accept when:**
- Integration scripts in `.github/scripts/` use `.get()` for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields
- No KeyError exceptions are raised during CI/CD workflow execution for missing optional fields

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration scripts must be reviewed for compliance with R-DICT-001 and R-DICT-002 before merging. Verification commands MUST be executed to confirm no KeyError exceptions occur in production workflows.
</enforcement>
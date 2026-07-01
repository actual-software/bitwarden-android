# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Scripts Provide Appropriate

These rules are ALWAYS ACTIVE for Python scripts in `.github/scripts/` that parse JSON responses from external APIs, integration test utilities that process configuration files with optional fields, and automation scripts that interact with GitHub API, JIRA API, or similar external services.

### Rules

- **R-DICT-001** MUST: Scripts MUST provide appropriate default values to .get() when a missing field should result in a specific fallback behavior.

### Verify

```bash
# Count .get() usage in scripts
grep -r '\.get(' .github/scripts/*.py | wc -l

# Count direct bracket notation (should be minimal/justified)
grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l

# Verify scripts compile without syntax errors
python -m py_compile .github/scripts/*.py
```

**Accept when:**
- Integration scripts in `.github/scripts/` use `.get()` for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields
- Nested field access uses pattern: `response.get('fields', {}).get('field_name')`
- Default values are chosen appropriately for business logic (empty string for text, empty list for collections, None when absence needs explicit handling)

<enforcement>
Claude Code MUST NOT skip or defer verification. All integration scripts accessing external API responses MUST use `.get()` with appropriate defaults. Code review is required for any direct bracket notation on API response fields.
</enforcement>
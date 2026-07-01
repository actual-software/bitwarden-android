# Standardize Dictionary .get() Method for Safe Field Access in Integration Testing: Scripts Combine Get

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON responses from external APIs (JIRA, GitHub) and integration test utilities that process configuration files with optional fields.

### Rules

- **R-DICT-001** MAY: Scripts MAY combine .get() with explicit None checks when distinguishing between missing keys and null values is required.
- **R-DICT-002** MUST: Use .get() for all external API response field access to prevent KeyError exceptions in CI/CD workflows.
- **R-DICT-003** SHOULD: When accessing nested fields, use .get() with empty dict default for intermediate keys: `response.get('fields', {}).get('field_name')`.
- **R-DICT-004** SHOULD: Choose default values that make sense for the business logic: empty string for text, empty list for collections, None when absence needs explicit handling.
- **R-DICT-005** SHOULD: Add comments documenting why a field might be missing when using .get() for non-obvious cases.
- **R-DICT-006** SHOULD: Consider logging at debug level when .get() returns a default value to aid troubleshooting.
- **R-DICT-007** MUST NOT: Use direct bracket notation for external API response fields unless the API contract explicitly guarantees field presence and KeyError is preferred for contract violations (EXC-001).

### Verify

```bash
# Count .get() usage in integration scripts
grep -r '\.get(' .github/scripts/*.py | wc -l

# Count direct bracket notation (excluding .get() patterns)
grep -r '\["' .github/scripts/*.py | grep -v '.get' | wc -l

# Verify scripts compile without syntax errors
python -m py_compile .github/scripts/*.py
```

**Accept when:**
- Integration scripts in `.github/scripts/` use .get() for all external API response field access
- Direct bracket notation is used only for guaranteed fields with documented justification
- Scripts execute without KeyError exceptions when processing API responses with optional fields
- No syntax errors are detected during compilation

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST execute successfully before accepting changes to integration scripts.
</enforcement>
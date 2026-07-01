# Enforce Input Validation for Internal API Configuration Parsers: Internal Scripts That

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration files, accept command-line arguments, or interact with external APIs and systems.

### Rules

- **R-IAPI-001** MUST: Internal API scripts that parse JSON configuration files MUST use exception handling (try-except blocks) to catch json parsing errors and handle malformed input gracefully.
- **R-IAPI-002** MUST: Dictionary access in configuration parsing MUST use `.get()` methods or explicit `'key in dict'` checks rather than direct bracket notation to prevent KeyError exceptions.
- **R-IAPI-003** MUST: Scripts accepting command-line arguments MUST use `argparse` or equivalent structured parsing libraries instead of direct `sys.argv` parsing.

### Verify

```bash
# Check for json.load() calls without try-except blocks
grep -r 'json\.load' .github/scripts/ | while read line; do
  file=$(echo "$line" | cut -d: -f1)
  if ! grep -q "try:" "$file"; then
    echo "Missing exception handling: $file"
  fi
done

# Check for unsafe dictionary access patterns (direct bracket notation)
grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' || echo "No unsafe dictionary access detected"

# Verify argparse usage in scripts with command-line arguments
find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l
```

**Accept when:**
- All Python scripts that use `json.load()` include try-except blocks with `JSONDecodeError` or general exception handling
- Dictionary access in configuration parsing uses `.get()` methods or explicit `'key in dict'` checks rather than direct bracket notation
- Scripts accepting command-line arguments use `argparse` or equivalent structured parsing libraries
- Configuration schema is documented in script docstrings or adjacent README files

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All three rule levels (R-IAPI-001, R-IAPI-002, R-IAPI-003) are mandatory for scripts in scope. Code review and static analysis verification is required before approval.
</enforcement>
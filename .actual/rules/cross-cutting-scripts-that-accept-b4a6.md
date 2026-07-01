# Enforce Input Validation for Internal API Configuration Parsers: Scripts That Accept

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration, accept command-line arguments, or interact with external APIs (GitHub, CI/CD systems).

### Rules

- **R-VALIDATE-001** MUST: Scripts that accept command-line arguments MUST use argparse or equivalent structured argument parsing libraries rather than direct sys.argv manipulation.
- **R-VALIDATE-002** MUST: All json.load() calls MUST be wrapped in try-except blocks with specific exception handling for JSONDecodeError to provide clear error messages.
- **R-VALIDATE-003** MUST: Configuration dictionary access MUST use safe access patterns (config.get('key', default_value)) or explicit 'key in dict' checks rather than direct bracket notation (config['key']).
- **R-VALIDATE-004** SHOULD: Scripts that interact with external systems or process untrusted input SHOULD include docstrings or adjacent documentation describing the expected configuration schema.

### Verify

```bash
# Check for json.load calls without try-except blocks
grep -r 'json\.load' .github/scripts/ | while read line; do
  file=$(echo "$line" | cut -d: -f1)
  if ! grep -q "try:" "$file"; then
    echo "Missing exception handling: $file"
  fi
done

# Check for unsafe dictionary access (direct bracket notation without .get)
grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' || echo "No unsafe dictionary access detected"

# Verify argparse usage in scripts accepting arguments
find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l
```

**Accept when:**
- All Python scripts that use json.load() include try-except blocks with JSONDecodeError or general exception handling
- Dictionary access in configuration parsing uses .get() methods or explicit 'key in dict' checks rather than direct bracket notation
- Scripts accepting command-line arguments use argparse or equivalent structured parsing libraries
- Scripts interacting with external systems include documentation of expected configuration schema

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification checks MUST pass before accepting changes to scripts in scope.
</enforcement>
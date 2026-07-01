# Enforce Input Validation for Internal API Configuration Parsers: Internal That Process

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration, process command-line arguments, or interact with external APIs (GitHub, CI/CD systems).

### Rules

- **R-IVCP-001** MUST: All Python scripts that use `json.load()` include try-except blocks with specific exception handling for `JSONDecodeError` or general exceptions to provide clear error messages.
- **R-IVCP-002** MUST: Dictionary access in configuration parsing uses `.get()` methods or explicit `'key' in dict` checks rather than direct bracket notation (`dict['key']`).
- **R-IVCP-003** MUST: Scripts accepting command-line arguments use `argparse` or equivalent structured parsing libraries with explicit type specifications and help text.
- **R-IVCP-004** SHOULD: Internal APIs that process pattern matching (title_patterns, path_patterns) SHOULD validate pattern syntax before applying them to untrusted input.
- **R-IVCP-005** SHOULD: Configuration schema be documented in script docstrings or adjacent README files to guide validation implementation.

### Verify

```bash
# Check for json.load() calls without try-except blocks
grep -r 'json\.load' .github/scripts/ | while read line; do
  file=$(echo "$line" | cut -d: -f1)
  if ! grep -q "try:" "$file"; then
    echo "Missing exception handling: $file"
  fi
done

# Check for unsafe dictionary access (direct bracket notation without .get())
grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' | head -5

# Verify argparse usage in scripts with command-line arguments
find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l
```

**Accept when:**
- All Python scripts that use `json.load()` include try-except blocks with `JSONDecodeError` or general exception handling
- Dictionary access in configuration parsing uses `.get()` methods or explicit `'key in dict'` checks rather than direct bracket notation
- Scripts accepting command-line arguments use `argparse` or equivalent structured parsing libraries
- Pattern matching validation is implemented before applying patterns to untrusted input
- Configuration schemas are documented alongside validation code

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Static analysis tools (pylint, bandit) MUST be configured to flag unsafe dictionary access and missing exception handling. Security review is required for scripts that interact with external systems or process untrusted input.
</enforcement>
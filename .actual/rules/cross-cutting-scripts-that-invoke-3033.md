# Enforce Input Validation for Internal API Configuration Parsers: Scripts That Invoke

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration, invoke external processes via subprocess, or accept command-line arguments.

### Rules

- **R-INVOKE-001** SHOULD: Scripts that invoke external processes via subprocess SHOULD sanitize or validate any user-controlled input before passing it to shell commands.
- **R-INVOKE-002** SHOULD: All json.load() calls SHOULD be wrapped in try-except blocks with specific exception handling for JSONDecodeError to provide clear error messages.
- **R-INVOKE-003** SHOULD: Configuration dictionary access SHOULD use safe patterns (.get() methods or explicit 'key in dict' checks) rather than direct bracket notation.
- **R-INVOKE-004** SHOULD: Scripts accepting command-line arguments SHOULD use argparse or equivalent structured parsing libraries with explicit type specifications and help text.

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
grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' || echo "No unsafe dictionary access detected"

# Verify argparse usage in scripts accepting arguments
find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l
```

**Accept when:**
- All Python scripts that use json.load() include try-except blocks with JSONDecodeError or general exception handling
- Dictionary access in configuration parsing uses .get() methods or explicit 'key in dict' checks rather than direct bracket notation
- Scripts accepting command-line arguments use argparse or equivalent structured parsing libraries
- User-controlled input passed to subprocess calls is validated or sanitized before use

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Code review checklist MUST include input validation verification for internal API scripts. Static analysis tools (pylint, bandit) MUST be configured to flag unsafe dictionary access and missing exception handling. CI pipeline MUST include grep-based validation checks for common input validation patterns.
</enforcement>
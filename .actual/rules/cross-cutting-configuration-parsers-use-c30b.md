# Enforce Input Validation for Internal API Configuration Parsers: Configuration Parsers Use

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration, use argparse for command-line argument handling, or interact with external APIs and systems.

### Rules

- **R-CFGPARSE-001** MUST: Configuration parsers MUST use safe dictionary access methods (.get() with defaults or explicit key existence checks) when extracting values from parsed JSON structures.
- **R-CFGPARSE-002** MUST: All json.load() calls MUST be wrapped in try-except blocks with specific exception handling for JSONDecodeError to provide clear error messages.
- **R-CFGPARSE-003** MUST: Scripts accepting command-line arguments MUST use argparse or equivalent structured parsing libraries instead of direct sys.argv parsing.
- **R-CFGPARSE-004** SHOULD: Configuration schemas SHOULD be documented in script docstrings or adjacent README files to guide validation implementation.

### Verify

```bash
# Check for json.load calls without try-except blocks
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
- All Python scripts that use json.load() include try-except blocks with JSONDecodeError or general exception handling
- Dictionary access in configuration parsing uses .get() methods or explicit 'key in dict' checks rather than direct bracket notation
- Scripts accepting command-line arguments use argparse or equivalent structured parsing libraries
- Configuration schemas are documented in script docstrings or README files

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All configuration parser scripts MUST comply with R-CFGPARSE-001 through R-CFGPARSE-003 before approval. Violations require code review feedback and security review for scripts interacting with external systems.
</enforcement>
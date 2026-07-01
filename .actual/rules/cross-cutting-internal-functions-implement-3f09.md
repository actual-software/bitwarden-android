# Enforce Input Validation for Internal API Configuration Parsers: Internal Functions Implement

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that parse JSON configuration, accept command-line arguments, or interact with external APIs and systems.

### Rules

- **R-IVIP-001** MUST: Wrap all `json.load()` calls in try-except blocks with specific exception handling for `JSONDecodeError` to provide clear error messages.
- **R-IVIP-002** MUST: Replace direct dictionary key access (e.g., `config['key']`) with safe access patterns (e.g., `config.get('key', default_value)`) or explicit `'key' in dict` checks throughout internal scripts.
- **R-IVIP-003** MUST: Use `argparse.ArgumentParser` for all command-line argument parsing with explicit type specifications and help text.
- **R-IVIP-004** MAY: Internal API functions MAY implement additional schema validation using JSON Schema or similar validation frameworks for complex configuration structures.

### Verify

```bash
# Check for json.load() calls without try-except blocks
grep -r 'json\.load' .github/scripts/ | xargs -I {} sh -c 'grep -L "try:" $(echo {} | cut -d: -f1) && echo "Missing exception handling: {}"'

# Check for unsafe dictionary access patterns (direct bracket notation without .get())
grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' | head -5

# Verify argparse usage in scripts accepting arguments
find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l
```

**Accept when:**
- All Python scripts that use `json.load()` include try-except blocks with `JSONDecodeError` or general exception handling
- Dictionary access in configuration parsing uses `.get()` methods or explicit `'key' in dict` checks rather than direct bracket notation
- Scripts accepting command-line arguments use `argparse` or equivalent structured parsing libraries
- Configuration schema is documented in script docstrings or adjacent README files

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verification commands MUST pass before accepting changes to internal API scripts. Code review checklist MUST include input validation verification. Static analysis tools (pylint, bandit) MUST be configured to flag unsafe dictionary access and missing exception handling.
</enforcement>
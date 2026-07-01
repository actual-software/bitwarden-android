# Standardize Public Contract Functions for GitHub Integration Automation: Public Contract Functions

These rules are ALWAYS ACTIVE for all GitHub automation scripts in `.github/scripts/` that interact with GitHub APIs and configuration management.

### Rules

- **R-PUBCON-001** MUST: Public contract functions MUST handle JSON parsing errors with explicit exception handling (json.JSONDecodeError) and provide meaningful error context.
- **R-PUBCON-002** MUST: All GitHub API interaction functions MUST follow the naming convention prefix 'gh_' to clearly mark the integration boundary and distinguish from internal helper functions.
- **R-PUBCON-003** MUST: Configuration file parsing MUST use json.load() with explicit try/except json.JSONDecodeError exception handling.
- **R-PUBCON-004** MUST: GitHub API interactions MUST use subprocess invocation of gh CLI rather than direct HTTP client libraries.
- **R-PUBCON-005** SHOULD: Label manipulation SHOULD use Python sets for deduplication, converting to lists only when calling gh CLI commands.
- **R-PUBCON-006** SHOULD: Subprocess calls SHOULD capture both stdout and stderr, logging errors with context about which gh command failed.

### Verify

```bash
# Verify GitHub integration functions follow naming convention and are discoverable
grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py

# Verify JSON parsing includes explicit exception handling for JSONDecodeError
grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py

# Verify GitHub API interactions use subprocess invocation of gh CLI
grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py
```

**Accept when:**
- All GitHub integration functions follow naming convention (load_config_json, gh_*) and are discoverable via grep
- JSON parsing includes explicit exception handling for JSONDecodeError in configuration loading functions
- GitHub API interactions use subprocess invocation of gh CLI rather than direct HTTP client libraries
- Function contracts are stable and testable without requiring live API access

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All public contract functions in GitHub automation scripts MUST comply with naming conventions, exception handling patterns, and subprocess-based gh CLI invocation requirements before code review approval.
</enforcement>
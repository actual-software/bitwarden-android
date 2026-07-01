# Standardize Public Contract Functions for GitHub Integration Automation: Functions Interacting External

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that implement GitHub integration automation, particularly those exposing public contract functions for configuration loading, GitHub data retrieval, and label manipulation.

### Rules

- **R-GH-001** MUST: Functions interacting with external GitHub APIs MUST use subprocess invocation of gh CLI rather than direct HTTP client libraries.
- **R-GH-002** MUST: All GitHub API interaction functions MUST be prefixed with 'gh_' to clearly mark the integration boundary and distinguish from internal helper functions.
- **R-GH-003** MUST: Configuration file parsing functions MUST use json.load() with explicit exception handling (try/except json.JSONDecodeError).
- **R-GH-004** MUST: Subprocess calls MUST capture both stdout and stderr, logging errors with context about which gh command failed.
- **R-GH-005** SHOULD: Label manipulation SHOULD use Python sets for deduplication, converting to lists only when calling gh CLI commands.

### Verify

```bash
# Verify GitHub integration functions follow naming convention
grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py

# Verify JSON parsing includes explicit exception handling
grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py

# Verify GitHub API interactions use subprocess invocation of gh CLI
grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py
```

**Accept when:**
- All GitHub integration functions follow naming convention (load_config_json, gh_*) and are discoverable via grep
- JSON parsing includes explicit exception handling for JSONDecodeError in configuration loading functions
- GitHub API interactions use subprocess invocation of gh CLI rather than direct HTTP client libraries
- Subprocess calls capture and log both stdout and stderr with contextual error information

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST pass before accepting changes to GitHub integration scripts.
</enforcement>
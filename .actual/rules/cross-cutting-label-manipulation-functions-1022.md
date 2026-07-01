# Standardize Public Contract Functions for GitHub Integration Automation: Label Manipulation Functions

These rules are ALWAYS ACTIVE for all GitHub automation scripts in `.github/scripts/` that implement label manipulation and GitHub API integration logic.

### Rules

- **R-LABEL-001** SHOULD: Label manipulation functions SHOULD use set-based data structures for deduplication and membership testing.
- **R-LABEL-002** MUST: All GitHub API interaction functions MUST be prefixed with 'gh_' to clearly mark the integration boundary and distinguish from internal helper functions.
- **R-LABEL-003** MUST: Configuration file parsing MUST include explicit exception handling for `json.JSONDecodeError` in all `load_config_json` and related configuration loading functions.
- **R-LABEL-004** MUST: GitHub API interactions MUST use subprocess invocation of gh CLI rather than direct HTTP client libraries.
- **R-LABEL-005** MUST: Subprocess calls MUST capture both stdout and stderr, logging errors with context about which gh command failed.

### Verify

```bash
# Verify GitHub integration function naming conventions
grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py

# Verify JSON parsing includes explicit exception handling
grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py

# Verify subprocess invocation of gh CLI
grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py
```

**Accept when:**
- All GitHub integration functions follow naming convention (load_config_json, gh_*) and are discoverable via grep
- JSON parsing includes explicit exception handling for JSONDecodeError in configuration loading functions
- GitHub API interactions use subprocess invocation of gh CLI rather than direct HTTP client libraries
- Label manipulation logic uses set-based operations (.add(), membership testing) for deduplication
- Subprocess calls include error handling that captures and logs both stdout and stderr

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All GitHub automation scripts in `.github/scripts/` MUST comply with the naming conventions, exception handling patterns, and subprocess invocation requirements before approval.
</enforcement>
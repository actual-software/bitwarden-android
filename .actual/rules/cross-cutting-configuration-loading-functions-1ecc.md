# Standardize Public Contract Functions for GitHub Integration Automation: Configuration Loading Functions

These rules are ALWAYS ACTIVE for all Python scripts in `.github/scripts/` that implement GitHub integration automation, particularly those handling configuration loading, GitHub API interactions via subprocess, and label manipulation.

### Rules

- **R-GHINT-001** MUST: All GitHub API interaction functions SHALL be prefixed with `gh_` to clearly mark the integration boundary and distinguish from internal helper functions.
- **R-GHINT-002** MUST: Configuration loading functions SHALL validate input data structure including required keys (`title_patterns`, `path_patterns`) before returning to callers.
- **R-GHINT-003** MUST: All JSON parsing in configuration loading functions SHALL include explicit exception handling for `json.JSONDecodeError` with clear error messages.
- **R-GHINT-004** MUST: GitHub API interactions SHALL use subprocess invocation of `gh` CLI rather than direct HTTP client libraries.
- **R-GHINT-005** MUST: Subprocess calls to `gh` CLI SHALL capture both stdout and stderr, logging errors with context about which command failed.
- **R-GHINT-006** SHOULD: Label manipulation SHALL use Python sets for deduplication, converting to lists only when calling `gh` CLI commands.
- **R-GHINT-007** SHOULD: Configuration loading functions SHOULD provide clear error messages when required keys are missing or validation fails.

### Verify

```bash
# Verify GitHub integration function naming conventions
grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py

# Verify JSON parsing includes explicit exception handling
grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py

# Verify subprocess invocation of gh CLI
grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py

# Verify no direct HTTP client library usage for GitHub API
grep -vE '(PyGithub|github3|requests.*api\.github)' .github/scripts/*.py
```

**Accept when:**
- All GitHub integration functions follow naming convention (`load_config_json`, `gh_*`) and are discoverable via grep
- JSON parsing includes explicit exception handling for `JSONDecodeError` in configuration loading functions
- GitHub API interactions use subprocess invocation of `gh` CLI rather than direct HTTP client libraries
- Configuration validation explicitly checks for required keys (`title_patterns`, `path_patterns`) before returning
- Subprocess calls capture and log both stdout and stderr with contextual information

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All GitHub integration functions in `.github/scripts/` MUST conform to the naming conventions, error handling patterns, and subprocess-based gh CLI invocation requirements before code is considered complete.
</enforcement>
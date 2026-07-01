# Standardize Public Contract Functions for GitHub Integration Automation: Scripts Use Standard

These rules are ALWAYS ACTIVE for all Python automation scripts in `.github/scripts/` that implement GitHub integration logic.

### Rules

- **R-GITHUB-001** MAY: Scripts MAY use standard library modules (argparse, json, os, subprocess, sys) without introducing external dependencies for GitHub integration.
- **R-GITHUB-002** MUST: Prefix all GitHub API interaction functions with 'gh_' to clearly mark integration boundary and distinguish from internal helper functions.
- **R-GITHUB-003** MUST: Use json.load() with explicit exception handling (try/except json.JSONDecodeError) for all configuration file parsing.
- **R-GITHUB-004** MUST: Implement label manipulation using Python sets for deduplication, converting to lists only when calling gh CLI commands.
- **R-GITHUB-005** MUST: Structure subprocess calls to capture both stdout and stderr, logging errors with context about which gh command failed.

### Verify

```bash
# Verify GitHub integration function naming conventions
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
- All subprocess calls capture and log both stdout and stderr with contextual error information
- Label manipulation logic uses Python sets for deduplication before converting to lists for CLI invocation

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for GitHub integration scripts in `.github/scripts/`.
</enforcement>
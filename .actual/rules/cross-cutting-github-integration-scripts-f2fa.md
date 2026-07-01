# Standardize Public Contract Functions for GitHub Integration Automation: Github Integration Scripts

These rules are ALWAYS ACTIVE for all GitHub integration automation scripts in `.github/scripts/` that interact with GitHub APIs via subprocess invocation of the gh CLI.

### Rules

- **R-GH-001** MUST: GitHub integration scripts MUST expose public contract functions with explicit names following the pattern: `load_config_json`, `gh_get_*`, `gh_add_*`, `gh_replace_*` for configuration, retrieval, and mutation operations respectively.
- **R-GH-002** MUST: All configuration file parsing MUST include explicit exception handling for `json.JSONDecodeError` with clear error messages indicating which configuration file failed to parse.
- **R-GH-003** MUST: GitHub API interactions MUST use subprocess invocation of the `gh` CLI rather than direct HTTP client libraries or external API wrapper packages.
- **R-GH-004** MUST: Subprocess calls to `gh` commands MUST capture both stdout and stderr, with error logging that includes context about which gh command failed.
- **R-GH-005** SHOULD: Label manipulation operations SHOULD use Python sets for deduplication, converting to lists only when passing arguments to gh CLI commands.

### Verify

```bash
# Verify all GitHub integration functions follow naming convention
grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py

# Verify JSON parsing includes explicit exception handling
grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py

# Verify GitHub API interactions use subprocess invocation of gh CLI
grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py
```

**Accept when:**
- All GitHub integration functions follow naming convention (`load_config_json`, `gh_*`) and are discoverable via grep
- JSON parsing includes explicit exception handling for `JSONDecodeError` in configuration loading functions
- GitHub API interactions use subprocess invocation of `gh` CLI rather than direct HTTP client libraries
- Subprocess calls capture and log both stdout and stderr with contextual error information

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All GitHub integration scripts MUST be checked against R-GH-001 through R-GH-005 before approval.
</enforcement>
# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Scripts Use Subprocess

These rules are ALWAYS ACTIVE for PR automation scripts in `.github/scripts/` directory, JSON configuration files defining title_patterns and path_patterns, GitHub API wrapper functions, and label assignment logic for application and component classification.

### Rules

- **R-SUBPROCESS-001** MAY: Scripts MAY use subprocess module to invoke git or GitHub CLI commands for retrieving PR metadata and file changes.

### Verify

```bash
# Verify JSON configuration loading in label-pr.py
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions exist with gh_ prefix
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with gh_ prefix
- The script evaluates both title_patterns and path_patterns from configuration to determine label assignment

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands MUST execute successfully before accepting changes to PR automation scripts.
</enforcement>
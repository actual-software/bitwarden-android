# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Label Operations Use

These rules are ALWAYS ACTIVE for PR automation scripts in `.github/scripts/` directory, JSON configuration files defining title_patterns and path_patterns, GitHub API wrapper functions, and label assignment logic for application and component classification.

### Rules

- **R-LABEL-001** SHOULD: Label operations SHOULD use set-based collection (.add, .remove) to ensure uniqueness and prevent duplicate label application.

### Verify

```bash
# Verify JSON configuration loading with exception handling
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions are encapsulated with gh_ prefix
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

# Verify set-based label collection usage
grep -E '(labels\.add|labels\.remove|set\(|\{.*\})' .github/scripts/label-pr.py
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with gh_ prefix
- The script evaluates both title_patterns and path_patterns from configuration to determine label assignment
- Label collection uses set-based operations (.add, .remove) to prevent duplicates
- JSON schema validation tests exist for configuration files

<enforcement>
Claude Code MUST NOT skip or defer verification. All verify commands MUST execute successfully before accepting changes to PR automation label operations. Configuration validation errors MUST block PR automation workflow execution. Violation handling requires manual label review and explicit error logging for all GitHub API interactions.
</enforcement>
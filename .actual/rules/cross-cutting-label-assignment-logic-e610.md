# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Label Assignment Logic

These rules are ALWAYS ACTIVE for PR automation scripts in `.github/scripts/` directory, JSON configuration files defining title_patterns and path_patterns, GitHub API wrapper functions, and CI/CD workflows that trigger PR labeling automation.

### Rules

- **R-LABEL-001** MUST: Label assignment logic MUST evaluate both title_patterns and path_patterns from configuration to determine applicable labels.
- **R-LABEL-002** MUST: All GitHub API interactions MUST be encapsulated in dedicated functions with `gh_` prefix.
- **R-LABEL-003** MUST: JSON configuration loading MUST include exception handling for `json.JSONDecodeError` to handle malformed configuration gracefully.
- **R-LABEL-004** SHOULD: Use Python sets for label collection to automatically deduplicate labels before applying to PR.
- **R-LABEL-005** SHOULD: Add logging statements at key decision points (pattern matches, label additions) to enable debugging and audit trail.
- **R-LABEL-006** SHOULD: Implement dry-run mode for testing pattern changes and maintain audit logs of label assignments with pattern match details.

### Verify

```bash
# Verify JSON configuration loading with exception handling
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions exist
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

# Verify both title_patterns and path_patterns are evaluated
grep -E '(title_patterns|path_patterns)' .github/scripts/label-pr.py | wc -l
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with `gh_` prefix
- The script evaluates both title_patterns and path_patterns from configuration to determine label assignment
- JSON schema validation tests exist for configuration files
- Logging statements are present at pattern match and label assignment decision points

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for PR automation label assignment logic. Violations must be caught during code review and CI pipeline validation before merge.
</enforcement>
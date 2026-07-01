# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Github Interactions Encapsulated

These rules are ALWAYS ACTIVE for PR automation scripts in the `.github/scripts/` directory, JSON configuration files defining title_patterns and path_patterns, GitHub API wrapper functions, label assignment logic for application and component classification, and CI/CD workflows that trigger PR labeling automation.

### Rules

- **R-GH-001** MUST: GitHub API interactions MUST be encapsulated in dedicated functions (gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) to isolate external client boundaries.
- **R-GH-002** MUST: PR automation scripts MUST load JSON configuration with exception handling for json.JSONDecodeError to handle malformed configuration gracefully.
- **R-GH-003** MUST: Label assignment logic MUST evaluate both title_patterns and path_patterns from configuration to determine label application.
- **R-GH-004** SHOULD: GitHub API wrapper functions SHOULD use subprocess or GitHub REST API client with retry logic and exponential backoff for rate limiting and authentication failures.
- **R-GH-005** SHOULD: Label collection SHOULD use Python sets to automatically deduplicate labels before applying to PR.
- **R-GH-006** SHOULD: Logging statements SHOULD be added at key decision points (pattern matches, label additions) to enable debugging and audit trail.

### Verify

```bash
# Verify JSON configuration loading in label-pr.py
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions are defined
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with gh_ prefix
- The script evaluates both title_patterns and path_patterns from configuration to determine label assignment
- Python syntax validation passes without errors

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All GitHub API interactions in PR automation scripts MUST be encapsulated in dedicated functions, and JSON configuration MUST be loaded with proper exception handling.
</enforcement>
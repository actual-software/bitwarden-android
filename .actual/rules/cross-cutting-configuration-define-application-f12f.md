# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Configuration Define Application

These rules are ALWAYS ACTIVE for all PR automation scripts in the `.github/scripts/` directory, JSON configuration files defining title_patterns and path_patterns, GitHub API wrapper functions, and CI/CD workflows that trigger PR labeling automation.

### Rules

- **R-LABEL-001** MUST: Configuration MUST define application-specific labels (e.g., 'app:password-manager', 'app:authenticator') to enable component-level change tracking.
- **R-LABEL-002** MUST: All GitHub API interactions MUST be encapsulated in dedicated functions with `gh_` prefix (e.g., `gh_get_changed_files`, `gh_get_pr_title`, `gh_add_labels`, `gh_replace_labels`).
- **R-LABEL-003** MUST: Label assignment logic MUST evaluate both `title_patterns` and `path_patterns` from configuration to determine label application.
- **R-LABEL-004** MUST: JSON configuration loading MUST include exception handling for `json.JSONDecodeError` to handle malformed configuration gracefully.
- **R-LABEL-005** SHOULD: Pattern matching logic SHOULD use Python sets for label collection to automatically deduplicate labels before applying to PR.
- **R-LABEL-006** SHOULD: Logging statements SHOULD be added at key decision points (pattern matches, label additions) to enable debugging and audit trail.
- **R-LABEL-007** SHOULD: A dry-run mode SHOULD be implemented for testing pattern changes and maintaining audit logs of label assignments with pattern match details.
- **R-LABEL-008** MAY: Retry logic with exponential backoff MAY be implemented for GitHub API interactions to handle rate limiting and authentication failures.

### Verify

```bash
# Verify JSON configuration loading with exception handling
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions exist
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

# Verify JSON schema validation for configuration
grep -E '(title_patterns|path_patterns)' .github/scripts/label-pr.py

# Verify exception handling for JSON parsing
grep -A 5 'json.load' .github/scripts/label-pr.py | grep -E '(except|JSONDecodeError)'
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with `gh_` prefix
- The script evaluates both `title_patterns` and `path_patterns` from configuration to determine label assignment
- Configuration defines application-specific labels for component-level change tracking
- Python syntax validation passes without errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All verify commands MUST execute successfully before accepting changes to PR automation scripts or configuration files.
</enforcement>
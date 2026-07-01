# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Automation Scripts Load

These rules are ALWAYS ACTIVE for PR automation scripts in the `.github/scripts/` directory that process pull requests through pattern-based label assignment, particularly `label-pr.py` and related configuration-driven labeling workflows.

### Rules

- **R-AUTOMATION-001** MUST: PR automation scripts MUST load label classification rules from JSON configuration files using `json.load` to enable data-driven pattern matching.
- **R-AUTOMATION-002** MUST: All GitHub API interactions MUST be encapsulated in dedicated functions with `gh_` prefix (e.g., `gh_get_changed_files`, `gh_get_pr_title`, `gh_add_labels`, `gh_replace_labels`).
- **R-AUTOMATION-003** MUST: Label assignment logic MUST evaluate both `title_patterns` and `path_patterns` from configuration to determine label application.
- **R-AUTOMATION-004** MUST: JSON configuration parsing MUST include exception handling for `json.JSONDecodeError` to handle malformed configuration gracefully.
- **R-AUTOMATION-005** SHOULD: PR automation scripts SHOULD use Python sets for label collection to automatically deduplicate labels before applying to PR.
- **R-AUTOMATION-006** SHOULD: Logging statements SHOULD be added at key decision points (pattern matches, label additions) to enable debugging and audit trail.
- **R-AUTOMATION-007** SHOULD: Dry-run mode SHOULD be implemented for testing pattern changes and maintaining audit logs of label assignments with pattern match details.

### Verify

```bash
# Verify json.load usage in label-pr.py
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions exist
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

# Verify JSON exception handling
grep -E 'except.*json|JSONDecodeError' .github/scripts/label-pr.py

# Verify pattern evaluation logic
grep -E '(title_patterns|path_patterns)' .github/scripts/label-pr.py
```

**Accept when:**
- The `label-pr.py` script successfully loads JSON configuration and contains exception handling for JSON parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with `gh_` prefix
- The script evaluates both `title_patterns` and `path_patterns` from configuration to determine label assignment
- Python syntax validation passes without errors
- Configuration-driven pattern matching is the primary mechanism for label assignment

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All R-AUTOMATION rules must be validated before accepting changes to PR automation scripts. Violations of MUST-level rules block PR automation workflow execution.
</enforcement>
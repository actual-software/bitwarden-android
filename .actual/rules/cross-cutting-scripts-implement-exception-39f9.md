# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Scripts Implement Exception

These rules are ALWAYS ACTIVE for all PR automation scripts in the `.github/scripts/` directory, particularly those implementing pattern-based label assignment and GitHub API interactions.

### Rules

- **R-EX-001** MUST: Scripts MUST implement exception handling for JSON parsing errors (except json.JSONDecodeError) to gracefully handle malformed configuration files.
- **R-EX-002** MUST: All GitHub API interactions MUST be encapsulated in dedicated functions with `gh_` prefix (e.g., `gh_get_changed_files`, `gh_get_pr_title`, `gh_add_labels`, `gh_replace_labels`).
- **R-EX-003** MUST: Label assignment logic MUST evaluate both `title_patterns` and `path_patterns` from configuration to determine label application.
- **R-EX-004** SHOULD: Configuration-driven pattern matching SHOULD use Python sets for label collection to automatically deduplicate labels before applying to PR.
- **R-EX-005** SHOULD: Key decision points (pattern matches, label additions, API calls) SHOULD include logging statements to enable debugging and audit trail.

### Verify

```bash
# Verify JSON configuration loading with exception handling
grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'

# Verify GitHub API wrapper functions exist
grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py

# Verify Python syntax is valid
python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

# Verify exception handling for JSON parsing
grep -E 'except.*json|JSONDecodeError' .github/scripts/label-pr.py

# Verify pattern evaluation logic
grep -E '(title_patterns|path_patterns)' .github/scripts/label-pr.py
```

**Accept when:**
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json.JSONDecodeError
- All GitHub API interactions are encapsulated in dedicated functions with `gh_` prefix
- The script evaluates both `title_patterns` and `path_patterns` from configuration to determine label assignment
- JSON configuration files are syntactically valid and conform to expected schema
- Python syntax validation passes without errors

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All R-EX rules must be confirmed present in the codebase before accepting PR automation scripts.
</enforcement>
# Standardize Set-Based Label Management for External Client Boundaries: Configuration Pattern Matching

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring label management based on configuration-driven pattern matching.

### Rules

- **R-LABEL-001** SHOULD: Configuration for pattern matching SHOULD be loaded from JSON files using security-validated input parsing.
- **R-LABEL-002** MUST: Use set-based operations (.add, in-membership checks) to accumulate labels before applying them via external API calls.
- **R-LABEL-003** MUST: Initialize label sets early in the workflow to ensure all conditional branches can add labels safely.
- **R-LABEL-004** SHOULD: Use descriptive variable names (e.g., labels_to_add) to distinguish accumulated sets from applied labels.
- **R-LABEL-005** MUST: Validate JSON configuration schema on load to catch malformed patterns before runtime.
- **R-LABEL-006** SHOULD: Implement try-except blocks around json.load() calls and provide fallback behavior or alerting.
- **R-LABEL-007** SHOULD: Log the final label set before API calls to aid debugging and auditing.
- **R-LABEL-008** MUST: Batch label operations before external API calls to minimize network overhead and API rate limit consumption.
- **R-LABEL-009** SHOULD: Add configuration validation to detect and warn about overlapping or duplicate patterns.

### Verify

```bash
# Detect set-based label accumulation patterns
grep -r '\.add("app:' .github/scripts/ | wc -l

# Verify set initialization
grep -r 'labels.*=.*set()' .github/scripts/ | wc -l

# Verify Python syntax
python3 -m py_compile .github/scripts/label-pr.py

# Check for JSON configuration loading
grep -r 'json\.load' .github/scripts/ | wc -l

# Verify pattern matching precedes label addition
grep -B5 '\.add(' .github/scripts/label-pr.py | grep -E '(title_patterns|path_patterns)'
```

**Accept when:**
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation
- JSON configuration is loaded with error handling (try-except blocks)
- Label sets are initialized before conditional branches that add labels
- Descriptive variable names distinguish accumulated sets from applied labels

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for pull request labeling automation scripts. Violations must be addressed through code review feedback requesting refactoring to the set-based approach, or documented exceptions must be approved by the platform engineering team with inline comments explaining the deviation.
</enforcement>
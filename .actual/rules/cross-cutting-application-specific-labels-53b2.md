# Standardize Set-Based Label Management for External Client Boundaries: Application Specific Labels

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring label management based on configuration-driven pattern matching.

### Rules

- **R-LABEL-001** MAY: Application-specific labels (e.g., app:password-manager, app:authenticator) MAY be added conditionally based on path patterns.
- **R-LABEL-002** MUST: Use set-based operations (.add, in-membership checks) to accumulate labels before applying them via GitHub API calls to ensure O(1) deduplication and prevent duplicate API calls.
- **R-LABEL-003** MUST: Initialize label sets early in the workflow to ensure all conditional branches can add labels safely.
- **R-LABEL-004** SHOULD: Use descriptive variable names (e.g., labels_to_add) to distinguish accumulated sets from applied labels.
- **R-LABEL-005** MUST: Validate JSON configuration schema on load to catch malformed patterns before runtime.
- **R-LABEL-006** SHOULD: Log the final label set before API calls to aid debugging and auditing.
- **R-LABEL-007** MUST: Batch label operations before external API calls to minimize network overhead and API rate limit consumption.
- **R-LABEL-008** SHOULD: Implement configuration validation to detect and warn about overlapping or duplicate patterns.

### Verify

```bash
# Detect set-based label accumulation patterns
grep -r '\.add("app:' .github/scripts/ | wc -l

# Verify set initialization
grep -r 'labels.*=.*set()' .github/scripts/ | wc -l

# Verify Python syntax
python3 -m py_compile .github/scripts/label-pr.py
```

**Accept when:**
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation
- JSON configuration schema validation is implemented around json.load() calls
- Label sets are initialized before conditional branches that add labels

<enforcement>
Claude Code MUST NOT skip or defer verification. All set-based label accumulation patterns MUST be validated before approving pull request labeling automation scripts. Configuration parsing errors MUST be handled with try-except blocks and fallback behavior.
</enforcement>
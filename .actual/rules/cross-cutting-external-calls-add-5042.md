# Standardize Set-Based Label Management for External Client Boundaries: External Calls Add

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring label management based on configuration-driven pattern matching.

### Rules

- **R-EX-001** MUST: External API calls (gh_add_labels, gh_replace_labels) MUST be invoked only after all labels have been accumulated locally in a set-based structure.
- **R-EX-002** MUST: Initialize label sets early in the workflow to ensure all conditional branches can add labels safely.
- **R-EX-003** SHOULD: Use descriptive variable names (e.g., labels_to_add) to distinguish accumulated sets from applied labels.
- **R-EX-004** SHOULD: Validate JSON configuration schema on load to catch malformed patterns before runtime.
- **R-EX-005** SHOULD: Log the final label set before API calls to aid debugging and auditing.
- **R-EX-006** MAY: Implement unit tests that verify set operations produce expected deduplication behavior.

### Verify

```bash
# Detect set-based label accumulation patterns
grep -r '\.add("app:' .github/scripts/ | wc -l

# Verify set initialization
grep -r 'labels.*=.*set()' .github/scripts/ | wc -l

# Validate Python syntax
python3 -m py_compile .github/scripts/label-pr.py
```

**Accept when:**
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation
- JSON configuration parsing includes error handling (try-except blocks)

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must execute successfully before accepting changes to label management automation scripts.
</enforcement>
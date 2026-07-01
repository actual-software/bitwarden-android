# Standardize Set-Based Label Management for External Client Boundaries: Label Operations Handle

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring label management based on configuration-driven pattern matching.

### Rules

- **R-LABEL-001** SHOULD: Label operations SHOULD handle JSON parsing exceptions gracefully to prevent automation failures.

### Verify

```bash
# Detect set-based label accumulation patterns
grep -r '\.add("app:' .github/scripts/ | wc -l

# Verify set initialization in automation scripts
grep -r 'labels.*=.*set()' .github/scripts/ | wc -l

# Validate Python syntax of label automation scripts
python3 -m py_compile .github/scripts/label-pr.py
```

**Accept when:**
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation
- JSON parsing is wrapped in try-except blocks to handle malformed configuration gracefully

<enforcement>
Claude Code MUST NOT skip or defer verification of set-based label accumulation patterns and JSON exception handling in GitHub automation scripts.
</enforcement>
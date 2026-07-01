# Standardize Set-Based Label Management for External Client Boundaries: Label Accumulation Use

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring label management based on configuration-driven pattern matching.

### Rules

- **R-LABEL-001** MUST: Label accumulation MUST use set-based data structures to ensure automatic deduplication.

### Verify

```bash
# Detect set-based label accumulation patterns in automation scripts
grep -r '\.add("app:' .github/scripts/ | wc -l

# Verify set initialization for label accumulation
grep -r 'labels.*=.*set()' .github/scripts/ | wc -l

# Validate Python syntax in label automation scripts
python3 -m py_compile .github/scripts/label-pr.py
```

**Accept when:**
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation

<enforcement>
Claude Code MUST NOT skip or defer verification. All three verify commands must pass before accepting label accumulation logic.
</enforcement>
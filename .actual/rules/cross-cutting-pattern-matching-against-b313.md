# Standardize Set-Based Label Management for External Client Boundaries: Pattern Matching Against

These rules are ALWAYS ACTIVE for GitHub pull request labeling automation scripts and external client boundary interactions requiring pattern-driven label management.

### Rules

- **R-LABEL-001** MUST: Pattern matching against title_patterns and path_patterns MUST be performed before label addition.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. Pattern matching must precede all label additions to prevent invalid labels from being applied to pull requests.
</enforcement>
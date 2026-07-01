# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: Python Automation Scripts

These rules are ALWAYS ACTIVE for all Python automation scripts in `.github/scripts/`, test specifications (*.spec.ts, *.test.ts), validation and parsing utilities, and CI/CD pipeline scripts.

### Rules

- **R-PYAUTO-001** MUST: Python automation scripts MUST use standard library modules (json, sys, os, argparse) for file I/O, argument parsing, and JSON processing rather than external dependencies.
- **R-PYAUTO-002** MUST: Python automation scripts MUST NOT import third-party collection libraries (lodash, ramda, pandas, etc.) for data manipulation in test and automation contexts.
- **R-PYAUTO-003** SHOULD: Data access patterns SHOULD use native collection methods (find(), add(), json.load()) rather than abstraction layers for low-complexity query operations.
- **R-PYAUTO-004** SHOULD: Shared utility modules SHOULD be created for common patterns (parseJsonFile(), findInCollection(), addToSet()) to reduce duplication while maintaining standard library usage.
- **R-PYAUTO-005** MAY: External dependencies MAY be used only when performance profiling indicates native collection methods create bottlenecks in large dataset processing, or when external API contracts require specific JSON schema validation beyond standard json module capabilities.

### Verify

```bash
# Verify Python automation scripts use only standard library imports
grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l

# Verify no prohibited third-party imports in automation scripts
grep -r "import lodash\|import ramda\|import pandas\|from lodash\|from ramda\|from pandas" .github/scripts/**/*.py | wc -l

# Verify data access patterns use native methods
grep -r "\.find(\|\.add(\|json\.load" .github/scripts/**/*.py | wc -l

# Verify no external dependencies in requirements.txt for automation scripts
grep -v "^#" .github/scripts/requirements.txt 2>/dev/null | grep -v "^$" | wc -l
```

**Accept when:**
- All Python automation scripts in `.github/scripts/` import only standard library modules (json, sys, os, argparse) for core functionality
- No prohibited third-party imports (lodash, ramda, pandas, etc.) are detected in automation script directories
- Data access patterns consistently use native collection methods (find(), add(), json.load()) across automation contexts
- Any external dependencies are explicitly documented with justification referencing performance benchmarks or capability gaps

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All Python automation scripts MUST comply with R-PYAUTO-001 and R-PYAUTO-002 before merge. Violations trigger CI build failure and require architecture review.
</enforcement>
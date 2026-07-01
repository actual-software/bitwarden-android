# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: Test Specifications Typescript

These rules are ALWAYS ACTIVE for all TypeScript test specifications (*.spec.ts, *.test.ts), Python automation scripts in .github/scripts/, validation and parsing utilities, and CI/CD pipeline scripts.

### Rules

- **R-CORE-001** MUST: Test specifications in TypeScript MUST use vitest as the test framework with standard describe/it block structure for organizing test cases.
- **R-CORE-002** MUST: Test and automation scripts MUST use only standard library modules (node:fs, node:path for TypeScript; json, sys, os, argparse for Python) for core functionality without external collection libraries (lodash, ramda, underscore).
- **R-CORE-003** MUST: Data access patterns MUST consistently use native collection methods (Array.find(), Set.add() in TypeScript; json.load() in Python) rather than abstraction layers or third-party query libraries.
- **R-CORE-004** SHOULD: Shared utility modules SHOULD be created for common data access patterns (parseJsonFile(), findInCollection(), addToSet()) to reduce duplication while maintaining standard library usage.
- **R-CORE-005** SHOULD: New automation scripts SHOULD use existing scripts (dumpsys.spec.ts, label-pr.py, validate_json.py) as templates to ensure consistency in import patterns and data access approaches.
- **R-CORE-006** MAY: External API contracts MAY require specific JSON schema validation libraries beyond standard json module capabilities (EXC-002).
- **R-CORE-007** MAY: Performance profiling MAY indicate native collection methods create bottlenecks in large dataset processing, triggering refactor to query libraries (EXC-001).

### Verify

```bash
# Verify vitest usage in TypeScript test specifications
grep -r "import.*vitest" .claude/mcp/**/*.spec.ts | wc -l

# Verify standard library file operations
grep -r "import.*node:fs\|import.*node:path" .claude/mcp/**/*.ts .github/scripts/**/*.js | wc -l

# Verify Python standard library imports
grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l

# Verify native collection method usage
grep -r "\.find(\|\.add(" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py | wc -l

# Flag prohibited third-party imports in test/automation directories
grep -r "import.*lodash\|import.*ramda\|import.*underscore" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py
```

**Accept when:**
- All TypeScript test specifications use vitest framework with describe/it structure and node:fs/node:path for file operations
- All Python automation scripts import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies
- Data access patterns consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts
- No prohibited third-party imports (lodash, ramda, underscore) are detected in test or automation script directories
- Shared utility modules exist for common patterns without introducing external dependencies

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline static analysis MUST check for prohibited third-party imports in test and automation script directories. Code review MUST verify standard library usage for new test specifications and automation scripts. Pull requests adding external dependencies to automation scripts MUST require architecture review and explicit justification. Violations trigger CI build failure and technical debt tracking.
</enforcement>
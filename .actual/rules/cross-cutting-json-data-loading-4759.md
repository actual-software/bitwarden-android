# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: Json Data Loading

These rules are ALWAYS ACTIVE for test specification files (*.spec.ts, *.test.ts), automation scripts in .github/scripts/, validation and parsing utilities, and CI/CD pipeline scripts.

### Rules

- **R-JSON-001** SHOULD: JSON data loading SHOULD use `json.load(f)` in Python and `JSON.parse()` in TypeScript/JavaScript with explicit file handle management.

### Verify

```bash
# Verify vitest usage in TypeScript test specifications
grep -r "import.*vitest" .claude/mcp/**/*.spec.ts | wc -l

# Verify standard library file operations
grep -r "import.*node:fs\|import.*node:path" .claude/mcp/**/*.ts .github/scripts/**/*.js | wc -l

# Verify Python standard library imports only
grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l

# Verify native collection method usage
grep -r "\.find(\|\.add(" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py | wc -l
```

**Accept when:**
- All TypeScript test specifications use vitest framework with describe/it structure and node:fs/node:path for file operations
- All Python automation scripts import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies
- Data access patterns consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts
- No prohibited third-party imports (lodash, ramda, Pydantic, JSON Schema validators) are detected in test and automation script directories

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline static analysis MUST check for prohibited third-party imports in test and automation script directories. Code review MUST verify standard library usage for new test specifications and automation scripts. Pull requests adding external dependencies to automation scripts MUST require architecture review and explicit justification.
</enforcement>
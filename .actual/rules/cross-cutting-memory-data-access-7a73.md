# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: Memory Data Access

These rules are ALWAYS ACTIVE for test specification files (*.spec.ts, *.test.ts), automation scripts in .github/scripts/, validation and parsing utilities, and CI/CD pipeline scripts.

### Rules

- **R-MEMORY-001** MUST: In-memory data access operations MUST use native collection methods (Array.find(), Set.add()) for querying and mutating data structures rather than introducing query abstraction libraries.
- **R-MEMORY-002** SHOULD: TypeScript test specifications SHOULD use vitest framework with describe/it structure and node:fs/node:path for file operations.
- **R-MEMORY-003** SHOULD: Python automation scripts SHOULD import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies.
- **R-MEMORY-004** SHOULD: Data access patterns SHOULD consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts.
- **R-MEMORY-005** MAY: Create shared utility modules for common patterns (parseJsonFile(), findInCollection(), addToSet()) to reduce duplication while maintaining standard library usage.

### Verify

```bash
# Verify vitest usage in TypeScript test files
grep -r "import.*vitest" .claude/mcp/**/*.spec.ts | wc -l

# Verify standard library file operations
grep -r "import.*node:fs\|import.*node:path" .claude/mcp/**/*.ts .github/scripts/**/*.js | wc -l

# Verify Python standard library imports only
grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l

# Verify native collection method usage
grep -r "\.find(\|\.add(" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py | wc -l

# Flag prohibited third-party imports in test/automation directories
grep -r "import.*lodash\|import.*ramda\|from.*lodash\|from.*ramda" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py
```

**Accept when:**
- All TypeScript test specifications use vitest framework with describe/it structure and node:fs/node:path for file operations
- All Python automation scripts import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies
- Data access patterns consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts
- No prohibited third-party imports (lodash, ramda, etc.) are detected in test or automation script directories
- Shared utility modules follow standard library patterns without introducing external dependencies

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline static analysis MUST check for prohibited third-party imports in test and automation script directories. Code review MUST verify standard library usage for new test specifications and automation scripts. Pull requests adding external dependencies to automation scripts MUST require architecture review and explicit justification. Violations trigger CI build failure.
</enforcement>
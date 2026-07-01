# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: File System Operations

These rules are ALWAYS ACTIVE for all TypeScript test specifications (*.spec.ts, *.test.ts), Python automation scripts in .github/scripts/, validation and parsing utilities, and CI/CD pipeline scripts.

### Rules

- **R-FSO-001** MUST: File system operations in Node.js test and automation scripts MUST use the node:fs and node:path core modules rather than third-party file system libraries.
- **R-FSO-002** MUST: Test specifications and automation scripts MUST import only standard library modules (json, sys, os, argparse in Python; node:fs, node:path in Node.js) for core functionality without external dependencies.
- **R-FSO-003** MUST: Data access patterns MUST consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts rather than third-party collection libraries.
- **R-FSO-004** SHOULD: Create shared utility modules for common patterns (parseJsonFile(), findInCollection(), addToSet()) to reduce duplication while maintaining standard library usage.
- **R-FSO-005** SHOULD: Document encoding assumptions (UTF-8) explicitly and add file size checks for large file handling in file I/O operations.

### Verify

```bash
# Verify vitest usage in TypeScript test specifications
grep -r "import.*vitest" .claude/mcp/**/*.spec.ts | wc -l

# Verify node:fs and node:path usage in TypeScript and JavaScript files
grep -r "import.*node:fs\|import.*node:path" .claude/mcp/**/*.ts .github/scripts/**/*.js | wc -l

# Verify standard library imports in Python automation scripts
grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l

# Verify native collection method usage
grep -r "\.find(\|\.add(" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py | wc -l

# Verify no prohibited third-party imports in test/automation directories
grep -r "import.*lodash\|import.*ramda\|from lodash\|from ramda" .claude/mcp/**/*.spec.ts .claude/mcp/**/*.test.ts .github/scripts/**/*.py && echo "FAIL: Prohibited imports found" || echo "PASS: No prohibited imports"
```

**Accept when:**
- All TypeScript test specifications use vitest framework with describe/it structure and node:fs/node:path for file operations
- All Python automation scripts import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies
- Data access patterns consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts
- No prohibited third-party imports (lodash, ramda, etc.) are detected in test or automation script directories
- File I/O operations explicitly document encoding assumptions and include appropriate error handling

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. CI pipeline static analysis MUST check for prohibited third-party imports in test and automation script directories. Code review MUST verify standard library usage for new test specifications and automation scripts. Pull requests adding external dependencies to automation scripts MUST require architecture review and explicit justification.
</enforcement>
# Standardize Core Library Detection and Data Access Patterns in Test and Automation Scripts: Memory Data Access

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Test specifications and automation scripts across the codebase demonstrate consistent patterns of importing core libraries (vitest, node:fs, node:path, argparse, json, sys, os) and performing data access operations using collection methods like find(), add(), and load().
- The pattern emerges in three distinct contexts: TypeScript test files using vitest for parsing dumpsys output, Python scripts for GitHub PR labeling automation, and Python scripts for JSON validation, indicating a cross-language consistency in data access approaches.
- Data access patterns consistently involve in-memory collection operations (Set.add(), Array.find()) and file-based JSON loading (json.load(f)), suggesting a preference for simple, direct data manipulation over abstraction layers.
- The detection spans test frameworks (describe, it), standard library imports (node:fs, node:path, argparse, json, sys, os), and runtime libraries (vitest), indicating these are foundational dependencies for testing and automation workflows.

## Problem Statement

The codebase lacks explicit guidance on which core libraries and data access patterns should be used for test specifications and automation scripts, leading to potential inconsistency in how data is loaded, queried, and manipulated across different modules and languages.

## Decision

1. SHOULD: In-memory data access operations SHOULD use native collection methods (Array.find(), Set.add()) for querying and mutating data structures rather than introducing query abstraction libraries.

## Policy Block

- SHOULD In-memory data access operations SHOULD use native collection methods (Array.find(), Set.add()) for querying and mutating data structures rather than introducing query abstraction libraries.

In scope:
- Test specification files (*.spec.ts, *.test.ts)
- Automation scripts in .github/scripts/
- Validation and parsing utilities
- CI/CD pipeline scripts

Out of scope:
- Production application code with complex query requirements
- Database access layers requiring ORM or query builders
- High-performance data processing pipelines
- Browser-based test runners (e.g., Playwright, Cypress)

Exceptions:
- EXC-001: Performance profiling indicates native collection methods create bottlenecks in large dataset processing
- EXC-002: External API contracts require specific JSON schema validation libraries beyond standard json module capabilities

## Rationale

- The evidence shows consistent use of standard library modules across 3 files with 90.83% confidence, indicating an established pattern that minimizes external dependencies and reduces maintenance burden.
- Using native collection methods (find(), add()) and standard library JSON parsing provides predictable behavior, reduces bundle size, and eliminates version compatibility issues with third-party libraries.
- The pattern spans both TypeScript (vitest, node:fs, node:path) and Python (json, sys, os, argparse) contexts, demonstrating language-appropriate choices that align with ecosystem conventions.
- Direct data access patterns without abstraction layers are appropriate for the observed use cases (test parsing, label automation, JSON validation) where query complexity is low and transparency is valuable.

## Consequences

Positive:
- Reduced dependency footprint in test and automation scripts, minimizing security surface area and dependency update overhead
- Improved script portability and long-term maintainability by relying on stable standard library APIs rather than third-party package ecosystems
- Lower cognitive overhead for developers familiar with standard library APIs, reducing onboarding time for test and automation contributions
- Faster script execution and smaller bundle sizes due to elimination of unnecessary abstraction layers

Negative:
- Limited query expressiveness for complex data access patterns, requiring manual predicate logic rather than declarative query syntax
- Potential code duplication if similar data access patterns are repeated across multiple scripts without shared utility functions
- Lack of type safety in Python json.load() operations without additional validation layers or schema enforcement
- Manual error handling required for file I/O and JSON parsing operations without framework-provided retry or validation mechanisms

## Alternatives

- Adopt lodash/underscore for collection operations and data manipulation in both TypeScript and Python scripts (rejected)
  Rejected because: Evidence shows native methods (Array.find(), Set.add()) are sufficient for current use cases; adding lodash would increase bundle size and introduce unnecessary dependency without demonstrated performance or expressiveness benefits
  When valid: Valid for scripts processing large datasets requiring complex transformations like groupBy, partition, or deep merging
- Use Pydantic or JSON Schema validators for structured JSON validation instead of raw json.load() (deferred)
  Rejected because: Current validation scripts use simple duplicate detection and basic structure checks; schema validation libraries add complexity without clear evidence of validation requirements beyond basic parsing
  When valid: Valid when external API contracts require strict schema enforcement or when validation error messages need to be user-facing
- Standardize on Jest instead of vitest for TypeScript test specifications (rejected)
  Rejected because: Evidence explicitly shows vitest usage in test specifications; Jest would require migration effort and vitest provides faster execution with native ESM support
  When valid: Valid for projects requiring Jest-specific ecosystem plugins or snapshot testing features not available in vitest

## Risks

- Scripts may grow complex enough that native collection methods become verbose and error-prone, leading to maintenance burden
  Mitigation: Establish shared utility modules for common data access patterns; set complexity threshold (e.g., >3 nested loops) triggering refactor to query library
  Owner: Engineering team
- Lack of schema validation in JSON loading may allow malformed data to propagate through automation pipelines, causing runtime failures
  Mitigation: Add explicit validation checks after json.load() for critical fields; document expected JSON structure in script docstrings; consider schema validation for external data sources
  Owner: DevOps and automation team
- Standard library file I/O patterns may not handle edge cases (encoding issues, large files, concurrent access) as robustly as specialized libraries
  Mitigation: Document encoding assumptions (UTF-8) explicitly; add file size checks for large file handling; use file locking for concurrent access scenarios
  Owner: Engineering team

## Implementation Notes

- Create shared utility modules for common patterns: parseJsonFile(), findInCollection(), addToSet() to reduce duplication while maintaining standard library usage
- Add ESLint/Pylint rules to flag imports of lodash, ramda, or other collection libraries in test and automation script directories
- Document standard library API patterns in developer guide with examples from existing scripts (dumpsys.spec.ts, label-pr.py, validate_json.py)
- For new automation scripts, use existing scripts as templates to ensure consistency in import patterns and data access approaches

## Continuation Context


Verify commands:
- grep -r "import.*vitest" .claude/mcp/**/*.spec.ts | wc -l
- grep -r "import.*node:fs\|import.*node:path" .claude/mcp/**/*.ts .github/scripts/**/*.js | wc -l
- grep -r "import json\|import sys\|import os\|import argparse" .github/scripts/**/*.py | wc -l
- grep -r "\.find(\|.add(" .claude/mcp/**/*.spec.ts .github/scripts/**/*.py | wc -l

Accept when:
- All TypeScript test specifications use vitest framework with describe/it structure and node:fs/node:path for file operations
- All Python automation scripts import only standard library modules (json, sys, os, argparse) for core functionality without external dependencies
- Data access patterns consistently use native collection methods (Array.find(), Set.add(), json.load()) across test and automation contexts

## Enforcement

- Verified by: CI pipeline static analysis checking for prohibited third-party imports in test and automation script directories
- Verified by: Code review checklist item verifying standard library usage for new test specifications and automation scripts
- Verified by: Automated dependency audits flagging new dependencies in package.json or requirements.txt within scope directories
- Violation handling: CI build fails if prohibited imports (lodash, ramda, etc.) are detected in test or automation scripts
- Violation handling: Pull requests adding external dependencies to automation scripts require architecture review and explicit justification
- Violation handling: Existing violations are tracked in technical debt backlog with migration plan to standard library equivalents
- Exception process: Submit exception request to tech lead with performance benchmarks or capability gap analysis
- Exception process: Document approved exceptions in ADR amendments with specific scope and expiration criteria
- Exception process: Review exceptions quarterly to assess if standard library improvements or refactoring can eliminate the need
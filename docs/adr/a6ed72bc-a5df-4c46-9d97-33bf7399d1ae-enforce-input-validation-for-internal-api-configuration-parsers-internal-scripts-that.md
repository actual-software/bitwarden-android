# Enforce Input Validation for Internal API Configuration Parsers: Internal Scripts That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains internal API scripts that parse external configuration data using json.load and process command-line arguments via argparse
- Configuration-driven automation scripts interact with external systems (GitHub API via subprocess) and make decisions based on parsed JSON structures
- Input validation patterns are present in the form of dictionary key access with .get() methods and exception handling for json parsing errors
- The label-pr.py script demonstrates a pattern where untrusted input (PR titles, file paths, JSON configuration) flows through validation logic before triggering actions
- The pattern reflects a security-conscious approach to internal tooling where configuration parsing includes defensive programming practices

## Problem Statement

Internal API scripts that consume external configuration and interact with external systems require consistent input validation to prevent injection attacks, malformed data propagation, and runtime failures when processing untrusted or semi-trusted input sources.

## Decision

1. MUST: Internal API scripts that parse JSON configuration files MUST use exception handling (try-except blocks) to catch json parsing errors and handle malformed input gracefully

## Policy Block

- MUST Internal API scripts that parse JSON configuration files MUST use exception handling (try-except blocks) to catch json parsing errors and handle malformed input gracefully

In scope:
- Python scripts in .github/scripts/ that parse JSON configuration
- Internal automation tools that interact with external APIs (GitHub, CI/CD systems)
- Configuration-driven label assignment and PR processing workflows
- Scripts that use argparse, json.load, or subprocess modules

Out of scope:
- Public-facing API endpoints with dedicated web frameworks
- Database query parameter validation (covered by separate ORM/query builder policies)
- Frontend form validation logic
- Third-party library internal validation

Exceptions:
- EXC-001: Prototype or proof-of-concept scripts in development branches that are not merged to main
- EXC-002: Scripts that only process configuration files maintained exclusively by the core team with no external input

## Rationale

- The evidence shows a consistent pattern of defensive programming in label-pr.py using .get() methods for dictionary access and exception handling for JSON parsing, indicating an established practice worth codifying
- Internal automation scripts often bridge trusted configuration with untrusted external input (PR titles, file paths), creating a security boundary that requires explicit validation
- The use of argparse demonstrates structured input handling that prevents common injection vulnerabilities compared to raw sys.argv parsing
- Codifying this pattern reduces the risk of security vulnerabilities in internal tooling that could be exploited to manipulate CI/CD pipelines or access control systems

## Consequences

Positive:
- Reduced risk of injection attacks and malformed data propagation in internal automation scripts
- Consistent error handling improves debuggability and reduces runtime failures in CI/CD pipelines
- Structured argument parsing with argparse provides built-in help documentation and type validation
- Defensive dictionary access patterns prevent KeyError exceptions and improve script resilience

Negative:
- Additional validation code increases initial development time for internal scripts
- Exception handling and safe access patterns add modest runtime overhead
- May create false sense of security if validation is incomplete or bypassed in edge cases
- Requires ongoing developer education to maintain validation practices across the team

## Alternatives

- Use JSON Schema validation libraries (jsonschema, pydantic) for comprehensive configuration validation (deferred)
  Rejected because: null
  When valid: Consider for complex configuration structures with nested objects and strict type requirements; current evidence shows simpler validation patterns are sufficient for existing use cases
- Rely on implicit Python exception handling without explicit try-except blocks (rejected)
  Rejected because: Implicit exception handling provides poor error messages and makes debugging difficult; the evidence shows explicit exception handling is already practiced
  When valid: Never valid for production internal APIs
- Use direct sys.argv parsing instead of argparse (rejected)
  Rejected because: Direct sys.argv parsing is error-prone, lacks built-in validation, and provides no automatic help documentation; argparse is already in use and provides superior developer experience
  When valid: Only acceptable for trivial single-argument scripts with no validation requirements

## Risks

- Incomplete validation coverage may leave security gaps if developers only validate some input paths
  Mitigation: Establish code review checklist for input validation; use static analysis tools to detect unvalidated input flows
  Owner: Engineering team and security reviewers
- Validation logic may become outdated as configuration schemas evolve
  Mitigation: Document configuration schema alongside validation code; include validation tests in CI pipeline
  Owner: Script maintainers
- Overly strict validation may break existing workflows or prevent legitimate use cases
  Mitigation: Implement validation incrementally with clear error messages; provide exception process for legitimate edge cases
  Owner: Engineering team

## Implementation Notes

- Add try-except blocks around json.load() calls with specific exception handling for JSONDecodeError to provide clear error messages
- Replace direct dictionary key access (config['key']) with safe access patterns (config.get('key', default_value)) throughout internal scripts
- Use argparse.ArgumentParser for all command-line argument parsing with explicit type specifications and help text
- Document expected configuration schema in script docstrings or adjacent README files to guide validation implementation

## Continuation Context


Verify commands:
- grep -r 'json\.load' .github/scripts/ | xargs -I {} sh -c 'grep -L "try:" $(echo {} | cut -d: -f1) && echo "Missing exception handling: {}"'
- grep -r '\["[^"]*"\]' .github/scripts/*.py | grep -v '\.get(' | head -5
- find .github/scripts -name '*.py' -exec grep -l 'import argparse' {} \; | wc -l

Accept when:
- All Python scripts that use json.load() include try-except blocks with JSONDecodeError or general exception handling
- Dictionary access in configuration parsing uses .get() methods or explicit 'key in dict' checks rather than direct bracket notation
- Scripts accepting command-line arguments use argparse or equivalent structured parsing libraries

## Enforcement

- Verified by: Code review checklist includes input validation verification for internal API scripts
- Verified by: Static analysis tools (pylint, bandit) configured to flag unsafe dictionary access and missing exception handling
- Verified by: CI pipeline includes grep-based validation checks for common input validation patterns
- Violation handling: Code review feedback requests addition of validation before approval
- Violation handling: CI warnings for detected validation gaps (non-blocking initially, blocking after grace period)
- Violation handling: Security review required for scripts that interact with external systems or process untrusted input
- Exception process: Developer documents the trust boundary and justification in PR description
- Exception process: Tech lead or security reviewer approves exception with explicit acknowledgment of risk
- Exception process: Exception is documented in script header comments with EXC-ID reference and expiration date if temporary
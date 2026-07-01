# Standardize Public Contract Functions for GitHub Integration Automation: Github Integration Scripts

Status: proposed
Date: 2025-01-10
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains automation scripts for GitHub PR labeling that require structured interaction with GitHub APIs and configuration management
- Python scripts in .github/scripts/ implement integration logic using standard library modules (argparse, json, os, subprocess, sys) without external API client libraries
- The label-pr.py script exposes public contract functions (load_config_json, gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) that abstract GitHub CLI interactions
- Configuration-driven pattern matching against PR titles and file paths determines label application, requiring consistent data access patterns and input validation
- The automation boundary separates internal contract functions from external GitHub API calls via subprocess invocation of gh CLI

## Problem Statement

GitHub automation scripts require stable, testable internal APIs for configuration loading, GitHub data retrieval, and label manipulation, but ad-hoc function definitions without explicit contracts lead to inconsistent error handling, difficult testing, and fragile integration boundaries when scripts evolve or are reused across workflows.

## Decision

1. MUST: GitHub integration scripts MUST expose public contract functions with explicit names following the pattern: load_config_json, gh_get_*, gh_add_*, gh_replace_* for configuration, retrieval, and mutation operations respectively

## Policy Block

- MUST GitHub integration scripts MUST expose public contract functions with explicit names following the pattern: load_config_json, gh_get_*, gh_add_*, gh_replace_* for configuration, retrieval, and mutation operations respectively

## Rationale

- The detected pattern shows consistent naming conventions (gh_* prefix) and explicit public contracts in label-pr.py, indicating intentional API design for internal reuse and testing
- Using subprocess with gh CLI rather than direct API clients reduces dependency complexity and leverages GitHub's official CLI for authentication and API versioning
- Explicit exception handling for JSON parsing and pattern matching demonstrates defensive programming at integration boundaries where external configuration drives behavior
- Set-based label manipulation (.add() operations) prevents duplicate labels and provides efficient membership testing for conditional logic

## Consequences

Positive:
- Clear function contracts enable unit testing of GitHub integration logic without requiring live API access or complex mocking
- Standardized naming conventions (gh_* prefix) make integration boundaries explicit and improve code discoverability
- Subprocess-based gh CLI invocation isolates authentication complexity and API versioning from script logic
- Configuration-driven pattern matching allows non-developers to modify labeling rules without code changes

Negative:
- Subprocess invocation of gh CLI adds latency and process overhead compared to direct HTTP API calls
- Reliance on gh CLI availability creates an external dependency that must be present in CI/CD environments
- Standard library-only constraint limits access to advanced HTTP features like connection pooling, retry logic, and structured error responses
- Set-based label manipulation requires conversion overhead when interfacing with list-based GitHub API responses

## Alternatives

- Use PyGithub or github3.py library for direct GitHub API access with native Python objects (rejected)
  Rejected because: Introduces external dependency management complexity and requires explicit authentication token handling, whereas gh CLI provides authenticated context automatically in GitHub Actions
  When valid: When scripts run outside GitHub Actions environment or require advanced API features not exposed by gh CLI
- Implement inline GitHub API calls without abstraction functions (rejected)
  Rejected because: Reduces testability and code reuse, making it difficult to mock external dependencies or refactor integration logic independently
  When valid: For one-off scripts with no reuse requirements and no testing needs
- Create a formal Python package with typed interfaces for GitHub integration contracts (deferred)
  Rejected because: Current evidence shows single-file script usage without cross-repository reuse patterns that would justify packaging overhead
  When valid: When GitHub integration patterns are reused across multiple repositories or require versioned distribution

## Risks

- gh CLI command interface changes could break subprocess invocations without compile-time detection
  Mitigation: Pin gh CLI version in CI environment and add integration tests that verify command output format
  Owner: engineering team
- Configuration JSON schema drift could cause runtime failures if validation is insufficient
  Mitigation: Implement explicit schema validation for required keys (title_patterns, path_patterns) with clear error messages
  Owner: engineering team
- Subprocess error handling may not capture all gh CLI failure modes (network errors, rate limits, authentication failures)
  Mitigation: Wrap subprocess calls with comprehensive exception handling and log stderr output for debugging
  Owner: engineering team

## Implementation Notes

- Prefix all GitHub API interaction functions with 'gh_' to clearly mark integration boundary and distinguish from internal helper functions
- Use json.load() with explicit exception handling (try/except json.JSONDecodeError) for all configuration file parsing
- Implement label manipulation using Python sets for deduplication, converting to lists only when calling gh CLI commands
- Structure subprocess calls to capture both stdout and stderr, logging errors with context about which gh command failed

## Continuation Context


Verify commands:
- grep -E '(load_config_json|gh_get_|gh_add_|gh_replace_)' .github/scripts/*.py
- grep -E 'except.*json\.JSONDecodeError' .github/scripts/*.py
- grep -E 'subprocess\.(run|check_output|Popen).*gh ' .github/scripts/*.py

Accept when:
- All GitHub integration functions follow naming convention (load_config_json, gh_*) and are discoverable via grep
- JSON parsing includes explicit exception handling for JSONDecodeError in configuration loading functions
- GitHub API interactions use subprocess invocation of gh CLI rather than direct HTTP client libraries

## Enforcement

- Verified by: Code review checklist verifying function naming conventions and exception handling patterns
- Verified by: Automated grep-based verification in CI pipeline checking for required function prefixes and error handling
- Violation handling: PR comments requesting refactoring to match established naming conventions
- Violation handling: CI pipeline warnings when new GitHub integration functions lack proper error handling
- Exception process: Document rationale in code comments when alternative patterns are necessary
- Exception process: Obtain approval from platform team for deviations from standard contract patterns
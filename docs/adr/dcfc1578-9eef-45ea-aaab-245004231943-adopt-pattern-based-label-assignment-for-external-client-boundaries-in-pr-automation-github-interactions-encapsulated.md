# Adopt Pattern-Based Label Assignment for External Client Boundaries in PR Automation: Github Interactions Encapsulated

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains a PR labeling automation script (.github/scripts/label-pr.py) that processes pull requests by matching title and path patterns against configuration-driven rules
- The script uses argparse, json, os, subprocess, and sys to coordinate GitHub API interactions and label management operations
- Label assignment logic evaluates both title_patterns and path_patterns from configuration, applying labels conditionally based on matches (e.g., 'app:password-manager', 'app:authenticator')
- The pattern demonstrates boundary testing strategy where external client interactions (GitHub PR workflow) are validated through pattern matching and automated classification
- JSON configuration loading (json.load) and exception handling (except json) indicate a data-driven approach to defining test boundaries and classification rules

## Problem Statement

Pull request automation workflows require consistent, testable mechanisms for classifying changes and applying labels based on both metadata (titles) and structural changes (file paths), but manual label assignment is error-prone and lacks systematic validation of external client boundary interactions with the CI/CD pipeline.

## Decision

1. MUST: GitHub API interactions MUST be encapsulated in dedicated functions (gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) to isolate external client boundaries

## Policy Block

- MUST GitHub API interactions MUST be encapsulated in dedicated functions (gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) to isolate external client boundaries

In scope:
- PR automation scripts in .github/scripts/ directory
- JSON configuration files defining title_patterns and path_patterns
- GitHub API wrapper functions (gh_* prefix)
- Label assignment logic for application and component classification
- CI/CD workflows that trigger PR labeling automation

Out of scope:
- Manual label assignment through GitHub UI
- Label assignment in issue tracking (non-PR contexts)
- Runtime application labeling or tagging
- Deployment environment labels or tags
- Container or infrastructure labeling systems

## Rationale

- The evidence shows a systematic approach to testing external client boundaries by automating PR classification through pattern matching, reducing manual errors and ensuring consistent label application
- Configuration-driven pattern matching (title_patterns, path_patterns) enables declarative definition of test boundaries and validation rules without code changes
- Encapsulation of GitHub API interactions in dedicated functions (gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) creates testable boundaries for external client integration
- The pattern supports testing strategy by making PR workflow behavior predictable, auditable, and verifiable through configuration inspection

## Consequences

Positive:
- Automated label assignment reduces manual effort and human error in PR classification
- Configuration-driven approach enables non-developers to modify labeling rules without code changes
- Encapsulated GitHub API functions provide clear testing boundaries and enable mocking in unit tests
- Pattern matching on both titles and paths provides comprehensive change classification coverage

Negative:
- Configuration complexity increases as the number of patterns and labels grows
- Pattern matching logic may become brittle if PR title conventions are not consistently followed
- Dependency on subprocess and GitHub API introduces external failure modes that require error handling
- JSON configuration parsing errors can silently fail if exception handling is not comprehensive

## Alternatives

- Use GitHub Actions marketplace actions for PR labeling instead of custom Python scripts (rejected)
  Rejected because: Marketplace actions lack the specific pattern matching flexibility and configuration structure required for multi-faceted classification (title + path patterns with application-specific labels)
  When valid: When labeling requirements are simple and covered by existing marketplace actions with minimal customization needs
- Implement labeling logic directly in GitHub Actions workflow YAML using conditional expressions (rejected)
  Rejected because: YAML-based conditional logic becomes unmaintainable for complex pattern matching and lacks structured configuration management capabilities
  When valid: When labeling rules are extremely simple (e.g., single path prefix matching) and unlikely to change frequently
- Use CODEOWNERS file for automatic label assignment based on file ownership (deferred)
  Rejected because: CODEOWNERS provides ownership mapping but does not support title pattern matching or flexible label classification beyond team assignment
  When valid: When label assignment should be strictly based on code ownership rather than change content or PR metadata

## Risks

- JSON configuration schema drift may cause runtime errors if pattern structure changes without corresponding code updates
  Mitigation: Implement JSON schema validation and unit tests that verify configuration structure before pattern matching execution
  Owner: engineering team
- GitHub API rate limiting or authentication failures may cause label assignment to fail silently or incompletely
  Mitigation: Add retry logic with exponential backoff and explicit error logging for all GitHub API interactions
  Owner: engineering team
- Pattern matching false positives may apply incorrect labels, causing confusion in PR triage and routing
  Mitigation: Implement dry-run mode for testing pattern changes and maintain audit logs of label assignments with pattern match details
  Owner: engineering team

## Implementation Notes

- Create JSON configuration schema with title_patterns and path_patterns arrays, each containing regex or glob patterns mapped to label names
- Implement load_config_json function with try-except block for json.JSONDecodeError to handle malformed configuration gracefully
- Define GitHub API wrapper functions (gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) using subprocess or GitHub REST API client
- Use Python sets for label collection to automatically deduplicate labels before applying to PR
- Add logging statements at key decision points (pattern matches, label additions) to enable debugging and audit trail

## Continuation Context


Verify commands:
- grep -r 'json.load' .github/scripts/ | grep -q 'label-pr.py'
- grep -E '(gh_get_changed_files|gh_get_pr_title|gh_add_labels|gh_replace_labels)' .github/scripts/label-pr.py
- python3 -m py_compile .github/scripts/label-pr.py && echo 'Syntax valid'

Accept when:
- The label-pr.py script successfully loads JSON configuration and contains exception handling for json parsing errors
- All GitHub API interactions are encapsulated in dedicated functions with gh_ prefix
- The script evaluates both title_patterns and path_patterns from configuration to determine label assignment

## Enforcement

- Verified by: Code review of PR automation scripts in .github/scripts/
- Verified by: CI pipeline validation that executes label-pr.py on test PRs
- Verified by: JSON schema validation tests for configuration files
- Violation handling: PR labeling failures trigger workflow warnings visible in GitHub Actions logs
- Violation handling: Configuration validation errors block PR automation workflow execution
- Violation handling: Manual label review required when automated assignment fails or produces unexpected results
- Exception process: Document exceptional cases requiring manual label override in PR comments
- Exception process: Maintain exception log in configuration repository with rationale for pattern bypasses
- Exception process: Review exceptions quarterly to identify patterns that should be codified in configuration
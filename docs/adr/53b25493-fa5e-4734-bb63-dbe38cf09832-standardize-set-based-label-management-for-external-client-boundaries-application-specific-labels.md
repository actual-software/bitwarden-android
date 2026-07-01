# Standardize Set-Based Label Management for External Client Boundaries: Application Specific Labels

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase processes GitHub pull request metadata to classify and label changes based on title and path patterns
- External client boundaries require dynamic label assignment based on pattern matching against configuration-driven rules
- The system uses set-based operations (.add, in-membership checks) to accumulate labels before applying them via GitHub API calls
- Configuration is loaded from JSON files and parsed using standard library modules (argparse, json, os, subprocess, sys)
- The pattern emerged in automation scripts that bridge external GitHub API interactions with internal classification logic

## Problem Statement

When managing labels for external client boundaries such as GitHub pull requests, the system must efficiently accumulate, deduplicate, and conditionally apply labels based on pattern matching without introducing race conditions or duplicate API calls. A consistent data access pattern is needed to handle label state transitions and batch operations.

## Decision

1. MAY: Application-specific labels (e.g., app:password-manager, app:authenticator) MAY be added conditionally based on path patterns

## Policy Block

- MAY Application-specific labels (e.g., app:password-manager, app:authenticator) MAY be added conditionally based on path patterns

In scope:
- GitHub pull request labeling automation scripts
- External client boundary interactions requiring label management
- Configuration-driven pattern matching workflows
- Set-based label accumulation and deduplication logic

Out of scope:
- Internal database label storage or persistence
- Real-time streaming label updates
- Label management for non-GitHub external systems
- Manual label assignment workflows

## Rationale

- Set-based operations provide O(1) deduplication and membership testing, reducing complexity in label accumulation logic
- Batching label operations before external API calls minimizes network overhead and API rate limit consumption
- Pattern-driven configuration enables declarative label rules without code changes, improving maintainability
- The evidence shows consistent use of .add() and 'in' operators across label management, indicating an established pattern

## Consequences

Positive:
- Automatic deduplication prevents duplicate labels from being applied to pull requests
- Reduced API calls through batching improves performance and reduces rate limit pressure
- Declarative JSON configuration enables non-developers to modify labeling rules
- Set-based operations provide clear, idiomatic Python code that is easy to test and maintain

Negative:
- Set-based approach loses ordering information if label application order matters
- In-memory accumulation requires all labels to be determined before any can be applied
- JSON configuration parsing adds a dependency on file I/O and introduces potential parsing errors
- Pattern matching complexity grows linearly with the number of configured patterns

## Alternatives

- Apply labels immediately upon pattern match without accumulation (rejected)
  Rejected because: Would result in multiple API calls per PR and potential race conditions with concurrent label operations
  When valid: When label order must be preserved or when real-time feedback is required
- Use list-based accumulation with manual deduplication (rejected)
  Rejected because: Introduces O(n) membership checks and requires explicit deduplication logic, increasing complexity
  When valid: When label ordering must be preserved or when duplicate labels have semantic meaning
- Store label state in a database with transactional updates (deferred)
  Rejected because: Adds infrastructure complexity and latency for a lightweight automation script
  When valid: When label history tracking, auditing, or multi-step workflows are required

## Risks

- JSON configuration parsing errors could cause automation failures and unlabeled pull requests
  Mitigation: Implement try-except blocks around json.load() calls and provide fallback behavior or alerting
  Owner: engineering team
- Pattern matching complexity may degrade performance as configuration grows
  Mitigation: Profile pattern matching performance and consider caching compiled patterns or using more efficient matching algorithms
  Owner: engineering team
- Set-based deduplication may hide configuration errors where duplicate patterns exist
  Mitigation: Add configuration validation to detect and warn about overlapping or duplicate patterns
  Owner: engineering team

## Implementation Notes

- Initialize label sets early in the workflow to ensure all conditional branches can add labels safely
- Use descriptive variable names (e.g., labels_to_add) to distinguish accumulated sets from applied labels
- Validate JSON configuration schema on load to catch malformed patterns before runtime
- Consider logging the final label set before API calls to aid debugging and auditing
- Implement unit tests that verify set operations produce expected deduplication behavior

## Continuation Context


Verify commands:
- grep -r '\.add("app:' .github/scripts/ | wc -l
- grep -r 'labels.*=.*set()' .github/scripts/ | wc -l
- python3 -m py_compile .github/scripts/label-pr.py

Accept when:
- At least one set-based label accumulation pattern is detected in automation scripts
- Pattern matching against title_patterns or path_patterns precedes label addition
- External API calls (gh_add_labels or gh_replace_labels) are invoked after local accumulation

## Enforcement

- Verified by: Code review of pull request automation scripts
- Verified by: Static analysis to detect non-set-based label accumulation patterns
- Verified by: Integration tests that verify label deduplication behavior
- Violation handling: Code review feedback requesting refactoring to set-based approach
- Violation handling: CI pipeline warnings when list-based label accumulation is detected
- Violation handling: Documentation updates to clarify the standard pattern
- Exception process: Document the specific requirement that necessitates deviation (e.g., label ordering)
- Exception process: Obtain approval from the platform engineering team
- Exception process: Add inline comments explaining why the exception is necessary
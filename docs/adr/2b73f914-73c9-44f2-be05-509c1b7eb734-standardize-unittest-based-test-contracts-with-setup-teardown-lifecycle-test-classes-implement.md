# Standardize unittest-based Test Contracts with setUp/tearDown Lifecycle: Test Classes Implement

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Test validation scripts in .github/scripts/ use unittest.TestCase with explicit setUp and tearDown methods to manage test fixtures and resource lifecycle
- The codebase demonstrates a pattern of defining public test contracts through named test methods (test_validate_json_valid, test_validate_json_invalid, test_find_duplicates) that serve as executable specifications
- Test fixtures are managed through file-based resources (sample-valid1.json, sample-valid2.json, sample-invalid.json) initialized in setUp and cleaned up in tearDown
- The pattern appears in CI/CD validation scripts that verify JSON structure and detect duplicates, requiring consistent test isolation and repeatable execution
- Public contracts are exposed through utility functions (load_config_json, gh_get_changed_files, gh_get_pr_title, gh_add_labels, gh_replace_labels) that are tested through integration-style tests

## Problem Statement

Testing scripts lack a consistent approach to test lifecycle management, fixture initialization, and contract definition, leading to potential test pollution, unclear test boundaries, and difficulty in maintaining repeatable test execution across CI/CD pipelines.

## Decision

1. MUST: Test classes MUST implement setUp method to initialize test fixtures, file paths, and resource state before each test execution

## Policy Block

- MUST Test classes MUST implement setUp method to initialize test fixtures, file paths, and resource state before each test execution

In scope:
- Python test files in .github/scripts/ directory
- Validation scripts that verify JSON structure, configuration, or CI/CD artifacts
- Integration tests that validate public API contracts of utility functions
- Test classes that require fixture initialization or resource cleanup

Out of scope:
- End-to-end tests that span multiple services or repositories
- Performance or load tests that require different lifecycle management
- Mock-heavy unit tests where fixtures are constructed inline
- Tests in application code outside of CI/CD scripts

## Rationale

- The unittest framework provides standardized test discovery, execution, and reporting that integrates with CI/CD pipelines without additional tooling
- setUp and tearDown methods enforce test isolation by ensuring each test starts with clean state and cleans up after itself, preventing cascading failures
- Named test methods with descriptive names serve as living documentation of the public contracts and expected behaviors of utility functions
- File-based fixtures enable realistic integration testing of JSON validation and file processing logic without requiring complex mocking

## Consequences

Positive:
- Consistent test lifecycle management prevents test pollution and ensures repeatable execution across local and CI environments
- Clear test method naming creates self-documenting contracts that communicate expected behavior to maintainers
- Standardized unittest.TestCase inheritance enables test discovery and execution through standard Python tooling
- Explicit setUp/tearDown methods make resource management visible and auditable

Negative:
- setUp/tearDown runs before/after every test method, which may introduce overhead for expensive fixture initialization
- unittest framework is more verbose than modern alternatives like pytest, requiring more boilerplate code
- File-based fixtures require careful path management and may be fragile across different execution environments
- Test isolation through setUp/tearDown may hide integration issues that would surface with shared state

## Alternatives

- Use pytest with fixtures and dependency injection instead of unittest.TestCase (rejected)
  Rejected because: Evidence shows existing codebase uses unittest.TestCase consistently; migration would require rewriting existing tests without clear benefit for CI/CD validation scripts
  When valid: For new projects or when advanced fixture scoping (function, module, session) is required
- Inline fixture construction within each test method without setUp/tearDown (rejected)
  Rejected because: Would duplicate fixture initialization code across test methods and eliminate guaranteed cleanup, increasing risk of test pollution
  When valid: For simple tests with trivial fixtures that require no cleanup
- Use setUpClass/tearDownClass for shared fixtures across all test methods (deferred)
  When valid: When fixture initialization is expensive and tests can safely share state without pollution risk

## Risks

- File-based fixtures may fail if executed from unexpected working directories or in containerized CI environments
  Mitigation: Use os.path.join with __file__ and os.path.dirname to construct relative paths that work regardless of execution context
  Owner: CI/CD engineering team
- setUp/tearDown overhead may slow test execution if fixtures are expensive to initialize
  Mitigation: Profile test execution time and consider setUpClass/tearDownClass for expensive fixtures that can be safely shared
  Owner: Test infrastructure team
- Incomplete tearDown implementation may leave resources open or state modified, causing cascading test failures
  Mitigation: Use try/finally blocks or context managers in tearDown to ensure cleanup runs even if tests fail
  Owner: Engineering team

## Implementation Notes

- Store test fixtures in a fixtures/ subdirectory adjacent to test files, using descriptive names like sample-valid1.json, sample-invalid.json
- Construct fixture paths using os.path.join(os.path.dirname(__file__), 'fixtures/filename') to ensure portability across execution environments
- Use patch('sys.stdout', new=io.StringIO()) in setUp and stop in tearDown to suppress output from CLI utilities during testing
- Name test methods with test_ prefix followed by descriptive names that communicate the contract being validated (e.g., test_validate_json_valid, test_find_duplicates_returns_empty_list_when_no_duplicates)
- Include docstrings in test methods that explain what contract or behavior is being validated

## Continuation Context


Verify commands:
- grep -r 'class.*unittest\.TestCase' .github/scripts/
- grep -r 'def setUp\(self\):' .github/scripts/
- grep -r 'def tearDown\(self\):' .github/scripts/
- python -m unittest discover -s .github/scripts/ -p 'test_*.py'

Accept when:
- All test classes in .github/scripts/ inherit from unittest.TestCase
- Test classes that use fixtures implement both setUp and tearDown methods
- Test methods follow test_* naming convention and include docstrings
- All tests pass when executed via unittest discovery

## Enforcement

- Verified by: CI pipeline runs unittest discovery on all test_*.py files in .github/scripts/
- Verified by: Code review checklist verifies setUp/tearDown implementation for new test classes
- Verified by: Static analysis checks for unittest.TestCase inheritance in test files
- Violation handling: CI build fails if tests do not follow unittest.TestCase pattern
- Violation handling: Code review blocks merge if setUp/tearDown are missing from test classes that use fixtures
- Violation handling: Linting warnings for test files that do not follow naming conventions
- Exception process: Document rationale in test file comments if alternative pattern is required
- Exception process: Obtain approval from CI/CD engineering team for deviations
- Exception process: Create tracking issue for technical debt if temporary exception is granted
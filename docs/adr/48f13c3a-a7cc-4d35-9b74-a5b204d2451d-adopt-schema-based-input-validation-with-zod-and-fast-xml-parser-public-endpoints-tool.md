# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Public Endpoints Tool

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase processes external inputs from multiple sources including XML hierarchies, tool parameters, JSON configuration files, and command-line arguments
- Input validation requirements span type checking, range constraints, format validation, and structural parsing across TypeScript and Python modules
- The android-device-server MCP components expose public APIs (capture, tapAt, parseHierarchy) that accept user-provided coordinates, flags, and XML data requiring validation before processing
- GitHub automation scripts process untrusted inputs from pull request metadata, file paths, and JSON configuration requiring validation before label assignment and file operations
- The pattern emerged across 6 files with 91.10% confidence, indicating consistent adoption of declarative schema-based validation rather than imperative validation logic

## Problem Statement

Without standardized input validation, the codebase risks runtime errors from malformed data, security vulnerabilities from unvalidated external inputs, and inconsistent validation logic scattered across modules. The system requires a uniform approach to validate XML parsing, tool parameters, configuration files, and API inputs while maintaining type safety and clear error reporting.

## Decision

1. MUST: All public API endpoints and tool handlers MUST validate input parameters using zod schemas with explicit type constraints (z.number(), z.boolean(), z.string()) before processing

## Policy Block

- MUST All public API endpoints and tool handlers MUST validate input parameters using zod schemas with explicit type constraints (z.number(), z.boolean(), z.string()) before processing

In scope:
- All tool handlers in android-device-server (capture.ts, tap-at.ts)
- XML parsing operations for UI hierarchy extraction (xml.ts)
- GitHub automation scripts processing PR metadata and JSON configs (label-pr.py, validate_json.py)
- Public API contracts exposed through ToolDefinition interfaces
- Command-line argument parsing using argparse

Out of scope:
- Internal function parameters with compile-time type guarantees
- Data transformations on already-validated inputs
- Test fixtures and mock data generation
- Logging and debugging output formatting

## Rationale

- Schema-based validation with zod provides compile-time type inference and runtime validation in a single declaration, reducing duplication between TypeScript types and validation logic
- The fast-xml-parser library offers structured parsing with error handling for XML inputs, preventing injection attacks and malformed data from propagating through the UI hierarchy extraction pipeline
- Centralized validation in utils/validation.ts enables consistent error messages and reusable schema definitions across the 6 detected files, reducing maintenance burden
- The pattern demonstrates 91.10% confidence across multiple language contexts (TypeScript, Python), indicating architectural consensus on declarative validation over imperative checks

## Consequences

Positive:
- Type-safe validation with automatic TypeScript inference reduces runtime errors and improves IDE autocomplete for validated inputs
- Declarative schemas serve as self-documenting contracts for API boundaries, making input requirements explicit
- Consistent validation approach across TypeScript and Python modules reduces cognitive load for developers working across the codebase
- Early validation at API boundaries prevents invalid data from propagating deep into business logic, simplifying error handling

Negative:
- Additional dependency on zod and fast-xml-parser increases bundle size and introduces external library maintenance burden
- Schema definitions require updates when API contracts change, adding a maintenance step beyond TypeScript type updates
- Runtime validation overhead adds latency to request processing, particularly for complex nested schemas
- Developers must learn zod API conventions and schema composition patterns, increasing onboarding complexity

## Alternatives

- Use imperative validation with manual type checks and if-statements for each parameter (rejected)
  Rejected because: Imperative validation scatters validation logic across modules, lacks type inference, and requires manual synchronization between TypeScript types and runtime checks, increasing maintenance burden and error risk
  When valid: For simple single-parameter validations in internal utility functions where schema overhead exceeds benefit
- Adopt class-validator with decorator-based validation on class properties (rejected)
  Rejected because: Class-validator requires class instantiation and decorator metadata, adding complexity for simple function parameters; zod's functional approach better matches the codebase's tool handler pattern
  When valid: In object-oriented codebases with persistent entity classes requiring validation across multiple lifecycle stages
- Use JSON Schema with ajv for validation across TypeScript and Python (rejected)
  Rejected because: JSON Schema lacks TypeScript type inference and requires separate type definitions; zod provides superior developer experience with compile-time types derived from schemas
  When valid: When validation schemas must be shared across multiple languages or serialized for external API documentation

## Risks

- Schema validation errors may expose internal implementation details through error messages, creating information disclosure vulnerabilities
  Mitigation: Implement error sanitization layer that maps validation errors to generic user-facing messages while logging detailed errors internally
  Owner: engineering team
- Complex nested schemas with recursive validation may introduce performance bottlenecks on high-frequency API endpoints
  Mitigation: Profile validation overhead on critical paths and consider caching parsed schemas or implementing fast-path validation for common cases
  Owner: engineering team
- Inconsistent validation between TypeScript (zod) and Python (json.load) may allow attacks that bypass one language's validation but not the other
  Mitigation: Document validation requirements in language-agnostic terms and implement integration tests that verify equivalent validation behavior across language boundaries
  Owner: engineering team

## Implementation Notes

- Define zod schemas adjacent to tool handler implementations using z.object() with explicit type constraints for all required and optional parameters
- Use the validateInput utility from utils/validation.ts to apply schemas consistently, ensuring uniform error handling across tool handlers
- For XML parsing, configure fast-xml-parser with appropriate options for attribute handling and text node parsing based on UI hierarchy requirements
- In Python modules, wrap json.load() calls in try-except blocks and validate required fields exist before accessing to prevent KeyError exceptions

## Continuation Context


Verify commands:
- grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l
- grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l
- grep -r "json\.load(" .github/scripts/ | wc -l
- npm test -- --testPathPattern=validation

Accept when:
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML

## Enforcement

- Verified by: Code review checklist requiring zod schema definitions for new API endpoints and tool handlers
- Verified by: Static analysis with ESLint rules detecting unvalidated external inputs in TypeScript modules
- Verified by: Integration tests verifying validation error responses for invalid inputs across all public APIs
- Violation handling: Pull requests introducing new API endpoints without input validation schemas are blocked in code review
- Violation handling: Runtime validation errors are logged with request context for security monitoring and debugging
- Violation handling: Quarterly security audits identify unvalidated input paths and create remediation tickets
- Exception process: Exceptions require written justification documenting why alternative validation is sufficient for the specific use case
- Exception process: Security team review and approval for any API endpoint processing external input without schema validation
- Exception process: Approved exceptions are documented in code comments with links to approval decision and expiration review date
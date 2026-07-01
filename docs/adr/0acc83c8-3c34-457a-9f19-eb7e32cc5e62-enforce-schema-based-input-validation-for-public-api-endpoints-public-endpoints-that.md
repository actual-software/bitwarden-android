# Enforce Schema-Based Input Validation for Public API Endpoints: Public Endpoints That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all public and external API endpoints that accept external input.

## Context

- Public API endpoints in the Android device server MCP tools (capture, tap-at) and GitHub automation scripts accept external input that requires validation before processing
- Multiple validation libraries are in use across the codebase: zod for TypeScript tool definitions and JSON parsing for Python configuration files
- Input validation occurs at API boundaries through schema.parse() calls in validation.ts and parser.parse() calls in xml.ts, establishing a consistent pattern of parse-time validation
- The codebase demonstrates 6 instances across TypeScript and Python modules where structured validation prevents malformed input from reaching core business logic
- External clients interact with these APIs through tool invocations and CI/CD workflows, requiring robust input validation to prevent injection attacks and runtime errors

## Problem Statement

Public API endpoints that accept external input without schema-based validation are vulnerable to malformed data, type errors, and potential security exploits. The absence of consistent validation patterns across API boundaries increases the risk of runtime failures and makes it difficult to enforce input contracts systematically.

## Decision

1. MUST: All public API endpoints that accept external input MUST validate input using a schema validation library (zod for TypeScript, json.load with schema validation for Python) before processing

## Policy Block

- MUST All public API endpoints that accept external input MUST validate input using a schema validation library (zod for TypeScript, json.load with schema validation for Python) before processing

In scope:
- All MCP tool handlers that accept external parameters (capture, tap-at, and similar tools)
- GitHub automation scripts that parse JSON configuration files or accept command-line arguments
- XML parsing functions that process external UI hierarchy data
- Any API endpoint or function that accepts input from external clients, CI/CD systems, or user-provided data

Out of scope:
- Internal function calls between trusted modules within the same service boundary
- Data transformations on already-validated data structures
- Test fixtures and mock data used exclusively in test environments
- Configuration files loaded at startup that are not user-modifiable

Exceptions:
- EXC-001: Performance-critical hot paths where input has been validated upstream and re-validation would cause unacceptable latency
- EXC-002: Legacy endpoints scheduled for deprecation within the current quarter

## Rationale

- Evidence shows consistent use of schema validation across 6 files with 91.10% confidence, indicating an established architectural pattern rather than isolated instances
- The pattern uses industry-standard validation libraries (zod for TypeScript, json with schema validation for Python) that provide type safety and runtime validation
- Validation at API boundaries (parser.parse, schema.parse) creates a clear security perimeter that prevents malformed data from propagating through the system
- The pattern supports multiple input types (coordinates, booleans, XML documents, JSON configurations) demonstrating broad applicability across different API surfaces

## Consequences

Positive:
- Type safety and runtime validation prevent malformed input from causing runtime errors or security vulnerabilities in downstream components
- Declarative schema definitions serve as self-documenting API contracts that are easier to maintain than imperative validation code
- Early validation at API boundaries provides clear error messages to clients and reduces debugging time by failing fast
- Consistent validation patterns across TypeScript and Python codebases reduce cognitive load and make the validation approach predictable for developers

Negative:
- Schema validation adds runtime overhead to every API call, though this is typically negligible compared to I/O operations
- Validation library dependencies (zod, fast-xml-parser) increase bundle size and create additional maintenance burden for security updates
- Complex validation rules may require custom validators that are harder to test and maintain than simple type checks
- Overly strict schemas can reject valid edge cases, requiring schema updates and potentially breaking existing clients

## Alternatives

- Manual validation using conditional checks and type guards without schema libraries (rejected)
  Rejected because: Manual validation is error-prone, lacks composability, and does not provide the same level of type safety or maintainability as declarative schemas. Evidence shows the codebase has already standardized on schema-based validation.
  When valid: Only for trivial single-parameter validations where schema library overhead is demonstrably excessive
- Runtime type checking using TypeScript decorators or Python type hints without explicit validation (rejected)
  Rejected because: Type hints provide static analysis benefits but do not enforce runtime validation. TypeScript types are erased at runtime and Python type hints are not enforced without additional tooling.
  When valid: As a complement to schema validation for improved IDE support and static analysis, not as a replacement
- API gateway-level validation using OpenAPI specifications or similar declarative formats (deferred)
  Rejected because: Not rejected, but deferred pending evaluation of API gateway infrastructure. Would complement rather than replace application-level validation.
  When valid: When API gateway infrastructure is available and can enforce OpenAPI specifications before requests reach application code

## Risks

- Validation library vulnerabilities (e.g., prototype pollution in fast-xml-parser) could compromise security despite validation being present
  Mitigation: Maintain up-to-date dependencies, subscribe to security advisories for zod and fast-xml-parser, and run automated dependency scanning in CI/CD
  Owner: Security team with engineering team support
- Inconsistent validation patterns between TypeScript (zod) and Python (json.load) could lead to validation gaps when porting code or maintaining cross-language consistency
  Mitigation: Document validation patterns for both languages, establish code review guidelines to verify validation presence, and consider schema-sharing approaches like JSON Schema
  Owner: Engineering team
- Performance degradation on high-throughput endpoints if validation schemas are complex or inefficiently structured
  Mitigation: Profile validation performance on critical paths, optimize schemas for common cases, and consider caching parsed schemas or using faster validation libraries if needed
  Owner: Engineering team

## Implementation Notes

- For TypeScript tools, define validation schemas using zod's z.object() with explicit types (z.number().int().nonnegative(), z.boolean().optional().default(value)) as demonstrated in capture.ts and tap-at.ts
- Use the validateInput utility function from utils/validation.ts to centralize validation logic and ensure consistent error handling across all tool handlers
- For Python scripts, use json.load() with subsequent schema validation or consider adopting a Python schema validation library (pydantic, marshmallow) for consistency with the TypeScript approach
- Document validation schemas alongside API documentation so clients understand input contracts and can anticipate validation errors

## Continuation Context


Verify commands:
- grep -r 'z\.object\|schema\.parse\|validateInput' --include='*.ts' --include='*.js' src/tools/ | wc -l
- grep -r 'json\.load' --include='*.py' .github/scripts/ | wc -l
- npm test -- --grep 'validation' || python -m pytest -k validation

Accept when:
- All tool handlers in src/tools/ use validateInput or equivalent schema validation before processing input parameters
- All Python scripts that parse external JSON use json.load with subsequent validation or a schema validation library
- Validation tests exist for each public API endpoint covering valid inputs, invalid inputs, and boundary conditions

## Enforcement

- Verified by: Code review checklist requiring validation presence for all new API endpoints
- Verified by: Automated linting rules that flag API handlers without schema validation
- Verified by: CI/CD pipeline tests that verify validation behavior for each endpoint
- Violation handling: Pull requests introducing API endpoints without validation are blocked until validation is added
- Violation handling: Existing violations are tracked in technical debt backlog with priority based on endpoint exposure and risk
- Violation handling: Security team is notified of validation gaps discovered in production endpoints
- Exception process: Request exception through architecture review board with justification and risk assessment
- Exception process: Document approved exceptions in code comments with reference to exception ID and approval date
- Exception process: Review exceptions quarterly to determine if they can be resolved or should be renewed
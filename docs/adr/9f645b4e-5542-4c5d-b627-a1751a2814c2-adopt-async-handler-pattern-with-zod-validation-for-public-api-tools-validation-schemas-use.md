# Adopt Async Handler Pattern with Zod Validation for Public API Tools: Validation Schemas Use

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The android-device-server MCP implements public API tools (capture, tapAt, findElementWithObstruction) that require consistent input validation and asynchronous execution patterns
- Each tool handler coordinates with external ADB processes and filesystem operations, necessitating async/await concurrency control
- Zod schema validation is used uniformly across tool entry points to enforce type safety and provide default values before handler execution
- The pattern separates validation concerns (Zod schemas) from execution logic (async handler functions), enabling reusable validation utilities imported from '../utils/validation.js'

## Problem Statement

Public API tools in the android-device-server require a consistent approach to input validation, error handling, and asynchronous coordination with external processes (ADB) and I/O operations (filesystem, path resolution). Without standardized validation schemas and handler patterns, each tool would implement validation inconsistently, leading to runtime errors, poor developer experience, and difficulty maintaining contract stability across the API surface.

## Decision

1. MUST: Validation schemas MUST use z.object() with typed fields (z.number(), z.boolean(), z.string()) and MUST specify defaults using .default() where appropriate

## Policy Block

- MUST Validation schemas MUST use z.object() with typed fields (z.number(), z.boolean(), z.string()) and MUST specify defaults using .default() where appropriate

In scope:
- All tool handlers in src/tools/ directory that expose public API contracts
- Input validation for parameters passed to capture, tapAt, and findElementWithObstruction functions
- Async coordination with ADB shell commands and filesystem operations

Out of scope:
- Internal utility functions that do not expose public API contracts
- Synchronous helper functions that do not coordinate with external processes
- Test fixtures and mock implementations

## Rationale

- Zod provides runtime type safety and schema validation that complements TypeScript's compile-time checks, preventing invalid inputs from reaching handler logic
- The async handler pattern enables non-blocking coordination with ADB processes and filesystem operations, which are inherently asynchronous and I/O-bound
- Centralizing validation utilities in '../utils/validation.js' reduces duplication and ensures consistent error messages across the API surface
- Named exports for contracts (capture, tapAt, FindElementResult, findElementWithObstruction) establish clear API boundaries and facilitate tree-shaking in consuming code

## Consequences

Positive:
- Input validation errors are caught early with descriptive Zod error messages before handler execution
- Async handlers enable efficient coordination with external ADB processes without blocking the event loop
- Consistent validation patterns across tools reduce cognitive load for developers adding new API endpoints
- Type-safe schemas with defaults reduce boilerplate in handler implementations and improve API ergonomics

Negative:
- Zod adds runtime overhead for schema validation on every API call, though this is typically negligible compared to ADB operation latency
- Async/await patterns require careful error handling to prevent unhandled promise rejections
- Developers must learn Zod schema syntax in addition to TypeScript type annotations
- Validation schemas must be kept in sync with TypeScript types, creating potential for drift

## Alternatives

- Use plain TypeScript types without runtime validation (rejected)
  Rejected because: TypeScript types are erased at runtime and provide no protection against invalid inputs from external callers or dynamic data sources
  When valid: Only valid for internal functions with guaranteed compile-time type safety
- Implement custom validation functions for each tool handler (rejected)
  Rejected because: Custom validation leads to inconsistent error handling, duplicated logic, and higher maintenance burden across the API surface
  When valid: Valid for highly specialized validation logic that cannot be expressed in Zod schemas
- Use synchronous handlers with callback-based ADB operations (rejected)
  Rejected because: Callback-based patterns are harder to reason about, compose, and error-handle compared to async/await, and do not align with modern Node.js idioms
  When valid: Valid only for legacy codebases or environments without async/await support

## Risks

- Zod schema validation failures may produce cryptic error messages that are difficult for API consumers to debug
  Mitigation: Wrap Zod validation in error handling that transforms validation errors into user-friendly messages with field-level details
  Owner: engineering team
- Async handlers may introduce race conditions when multiple tools access shared ADB state concurrently
  Mitigation: Implement request queuing or locking mechanisms in the ADB module to serialize operations that cannot safely run in parallel
  Owner: engineering team
- Schema drift between Zod validation and TypeScript types may allow type-unsafe code to pass validation
  Mitigation: Use Zod's z.infer<> utility to derive TypeScript types from schemas, ensuring single source of truth
  Owner: engineering team

## Implementation Notes

- Import Zod at the top of each tool module: import { z } from 'zod'
- Define validation schemas as const objects before handler functions, using z.object() with field-level constraints
- Use schema.parse() or schema.safeParse() at the entry point of each handler to validate inputs before proceeding
- Ensure all async handlers properly await ADB operations and filesystem calls, and wrap in try/catch for error handling
- Export both the handler function and any result types (e.g., FindElementResult) as named exports for API consumers

## Continuation Context


Verify commands:
- grep -r "from 'zod'" src/tools/ | wc -l
- grep -r "async.*handler\|async function" src/tools/*.ts | wc -l
- grep -r "z\.object({" src/tools/*.ts | wc -l

Accept when:
- All tool files in src/tools/ import Zod and define at least one z.object() schema
- All public API handlers (capture, tapAt, findElementWithObstruction) are declared as async functions
- Verification commands show consistent usage of Zod schemas across at least 3 tool files

## Enforcement

- Verified by: Code review checklist requiring Zod schema validation for all new public API tools
- Verified by: Static analysis with ESLint rules enforcing async handler signatures
- Verified by: CI pipeline grep checks verifying presence of Zod imports and z.object() schemas in src/tools/
- Violation handling: Pull requests adding new tools without Zod validation are blocked until schemas are added
- Violation handling: Existing tools without validation are flagged for refactoring in technical debt backlog
- Violation handling: Runtime errors from unvalidated inputs are escalated as P1 bugs requiring immediate schema addition
- Exception process: Exceptions require written justification documenting why Zod validation is infeasible for the specific tool
- Exception process: Alternative validation approach must be proposed and approved by tech lead
- Exception process: Exception is documented in tool module comments with rationale and expiration date for review
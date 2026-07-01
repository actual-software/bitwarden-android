# Adopt Zod Schema Validation for Tool Input Parameters: Tool Handlers That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all tool implementations in the Android Device Server MCP that accept external input parameters.

## Context

- The Android Device Server MCP exposes tool handlers that accept external input from clients, requiring validation to prevent invalid operations and runtime errors
- Tool parameters include coordinates, timing values, and boolean flags that must conform to specific constraints (non-negative integers, minimum values, type safety)
- The codebase imports 'zod' as a core dependency and '../utils/validation.js' across multiple tool implementations, indicating a standardized validation approach
- Two tool handlers (capture.ts and tap-at.ts) demonstrate consistent schema definition patterns using z.object() with typed field validators

## Problem Statement

Tool handlers in the Android Device Server MCP must validate external input parameters to ensure type safety, enforce domain constraints (e.g., non-negative coordinates, valid timing ranges), and prevent invalid ADB commands from being executed, but without a standardized validation approach, each tool would implement ad-hoc validation logic leading to inconsistency and maintenance burden.

## Decision

1. MUST: All tool handlers that accept external input parameters MUST define a Zod schema using z.object() to validate input structure and types

## Policy Block

- MUST All tool handlers that accept external input parameters MUST define a Zod schema using z.object() to validate input structure and types

In scope:
- All tool handler implementations in src/tools/ that accept external parameters
- Input validation for ADB command parameters (coordinates, timing, flags)
- Public API contracts exposed through MCP tool interfaces

Out of scope:
- Internal utility functions that do not accept external input
- ADB command output parsing and response formatting
- Device discovery and connection management logic

## Rationale

- The evidence shows consistent use of Zod schemas across capture.ts and tap-at.ts with identical import patterns ('zod', '../utils/validation.js'), indicating an established validation standard
- Schema definitions enforce domain-specific constraints (non-negative coordinates, minimum timing values) that prevent invalid ADB commands and improve system reliability
- Centralized validation through Zod provides type inference, runtime validation, and clear error messages, reducing boilerplate and improving developer experience
- The pattern appears in the security.input_validation facet with 91.20% confidence across 2 files, demonstrating measurable adoption

## Consequences

Positive:
- Type-safe input validation with automatic TypeScript type inference from schemas
- Consistent validation error messages and handling across all tool implementations
- Reduced boilerplate code compared to manual parameter checking and validation
- Clear API contracts that are self-documenting through schema definitions

Negative:
- Additional runtime overhead for schema validation on every tool invocation
- Dependency on the Zod library increases bundle size and introduces external maintenance risk
- Developers must learn Zod API and schema composition patterns
- Schema definitions add verbosity to tool handler implementations

## Alternatives

- Manual parameter validation using TypeScript type guards and conditional checks (rejected)
  Rejected because: Leads to inconsistent validation logic, verbose boilerplate, and no runtime type safety guarantees
  When valid: For simple internal functions with minimal validation requirements
- Use JSON Schema with ajv validator for runtime validation (rejected)
  Rejected because: Requires separate type definitions and schema definitions, losing TypeScript type inference benefits
  When valid: When interoperating with systems that already use JSON Schema standards
- Use io-ts for functional programming style validation (rejected)
  Rejected because: Steeper learning curve and more verbose syntax compared to Zod's developer-friendly API
  When valid: In codebases with strong functional programming conventions using fp-ts

## Risks

- Zod library vulnerabilities or breaking changes in future versions could impact all tool handlers
  Mitigation: Pin Zod version in package.json, monitor security advisories, and maintain comprehensive test coverage for validation logic
  Owner: engineering team
- Complex nested schemas may introduce performance bottlenecks for high-frequency tool invocations
  Mitigation: Profile validation performance, cache parsed schemas, and consider lazy validation for optional deep structures
  Owner: engineering team
- Inconsistent schema patterns across tools if validation utilities are not properly documented
  Mitigation: Document standard validation patterns in ../utils/validation.js, provide schema templates, and enforce through code review
  Owner: engineering team

## Implementation Notes

- Import Zod and validation utilities at the top of each tool handler: import { z } from 'zod' and import validation utilities from '../utils/validation.js'
- Define the input schema as a const using z.object() with appropriate field validators before the handler function
- Use .int().nonnegative() for coordinate parameters, .min(0) for timing parameters, and .optional().default() for optional flags
- Pass the schema to the validation utility to parse and validate input, handling validation errors with clear messages
- Export the inferred TypeScript type using z.infer<typeof schema> for use in function signatures and documentation

## Continuation Context


Verify commands:
- grep -r "from 'zod'" .claude/mcp/android-device-server/src/tools/ | wc -l
- grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l
- grep -r "../utils/validation" .claude/mcp/android-device-server/src/tools/ | wc -l

Accept when:
- All tool handlers in src/tools/ that accept external parameters import 'zod' and define validation schemas
- Grep commands show consistent usage of z.object() schema definitions across tool implementations
- Validation utility imports from '../utils/validation.js' are present in all relevant tool files

## Enforcement

- Verified by: Code review checklist requiring Zod schema validation for new tool handlers
- Verified by: Automated grep-based checks in CI pipeline verifying presence of validation imports
- Verified by: TypeScript compilation ensuring type safety through schema inference
- Violation handling: Pull requests adding tool handlers without Zod validation are rejected during code review
- Violation handling: CI pipeline fails if tool files lack required validation imports
- Violation handling: Runtime errors from unvalidated input are treated as P1 bugs requiring immediate remediation
- Exception process: Exceptions require written justification documenting why Zod validation is inappropriate for the specific use case
- Exception process: Alternative validation approach must be proposed and approved by tech lead
- Exception process: Exception is documented in code comments with reference to approval decision
# Standardize console.error and Response.error for Error Logging in Libraries: Library Modules Use

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- Library modules in both TypeScript (android-device-server) and Kotlin (bitwarden network layer) implement error logging using platform-native error reporting mechanisms
- The TypeScript implementation uses console.error for tool errors and fatal errors in an MCP server context, while the Kotlin implementation uses Response.error with HTTP status codes and JSON-formatted error messages
- Both implementations integrate error logging within core library functionality, suggesting a cross-platform pattern for observable error handling in modular architectures
- The pattern appears in libraries that serve as integration points: an Android device MCP server and a network layer for API communication

## Problem Statement

Library modules require consistent, observable error logging mechanisms that integrate with their respective runtime environments (Node.js console for TypeScript, Retrofit Response for Kotlin) to enable debugging, monitoring, and error propagation without introducing external logging framework dependencies.

## Decision

1. MUST: Library modules MUST use platform-native error logging mechanisms (console.error for TypeScript/Node.js, Response.error for Kotlin/Retrofit) rather than introducing external logging framework dependencies

## Policy Block

- MUST Library modules MUST use platform-native error logging mechanisms (console.error for TypeScript/Node.js, Response.error for Kotlin/Retrofit) rather than introducing external logging framework dependencies

In scope:
- TypeScript libraries running in Node.js environments with console API access
- Kotlin libraries using Retrofit for HTTP client functionality
- Library modules designed for reuse across multiple applications or services
- Error handling code paths within library boundaries

Out of scope:
- Application-level logging infrastructure and aggregation systems
- Structured logging frameworks (Winston, Log4j, SLF4J) used by consuming applications
- Production monitoring and alerting systems external to library code
- Log persistence, rotation, or archival mechanisms

Exceptions:
- EXC-001: Library is explicitly designed as a logging abstraction or wrapper (e.g., a logging facade library)
- EXC-002: Library operates in an environment without platform-native error logging (embedded systems, constrained runtimes)

## Rationale

- Platform-native error logging mechanisms (console.error, Response.error) are universally available in their respective runtime environments, eliminating external dependencies and reducing library footprint
- The pattern observed across TypeScript and Kotlin implementations demonstrates a cross-platform architectural principle: libraries should use runtime-provided error reporting rather than introducing framework coupling
- Using platform-native mechanisms enables library consumers to intercept, redirect, or enhance error logging through standard runtime hooks (console redirection, Retrofit interceptors) without modifying library code
- The evidence shows consistent integration of error logging with core library operations (tool execution, HTTP response construction), indicating error observability is treated as a first-class concern in library design

## Consequences

Positive:
- Reduced library dependency footprint by avoiding external logging framework dependencies
- Improved library portability across different application contexts and deployment environments
- Simplified library testing through standard console/response mocking mechanisms
- Enhanced consumer flexibility to integrate library error logging with application-specific monitoring infrastructure

Negative:
- Limited structured logging capabilities compared to dedicated logging frameworks (no log levels, structured fields, or filtering)
- Potential inconsistency in error log format across different libraries and platforms
- Reduced observability features such as automatic context propagation, correlation IDs, or distributed tracing integration
- Console.error output may be difficult to parse or aggregate in production monitoring systems without additional tooling

## Alternatives

- Adopt a lightweight, cross-platform logging abstraction library (e.g., pino for TypeScript, SLF4J for Kotlin) as a standard dependency (rejected)
  Rejected because: Introduces external dependency and version management complexity; conflicts with the observed pattern of using platform-native mechanisms; reduces library portability
  When valid: When libraries require structured logging with log levels, filtering, and production-grade observability features that justify the dependency cost
- Implement custom logging abstraction within each library with pluggable backends (rejected)
  Rejected because: Increases library code complexity and maintenance burden; duplicates logging abstraction logic across libraries; evidence shows preference for simple, direct error reporting
  When valid: When building a library ecosystem with shared logging requirements and centralized logging infrastructure management
- Provide optional logging callback parameters for all error-prone operations (deferred)
  Rejected because: Not observed in current evidence; would require API design changes across library interfaces
  When valid: As an enhancement to enable custom error handling while maintaining platform-native defaults (see R-20-006)

## Risks

- Inconsistent error log formats across libraries make centralized monitoring and alerting difficult to implement
  Mitigation: Establish error message format conventions (e.g., prefix patterns, JSON structure) documented in library development guidelines; provide examples of log parsing patterns for common monitoring tools
  Owner: Engineering team, library maintainers
- Platform-native error logging may not provide sufficient detail for debugging complex library interactions in production
  Mitigation: Ensure error messages include actionable context (operation name, input parameters, error codes); document error scenarios and troubleshooting steps in library documentation; consider optional verbose logging modes
  Owner: Engineering team
- Console.error output in high-throughput scenarios may impact performance or overwhelm log aggregation systems
  Mitigation: Implement error rate limiting or sampling for repetitive errors; document expected error logging volume in library performance characteristics; provide guidance on console redirection for production environments
  Owner: Engineering team, SRE team

## Implementation Notes

- For TypeScript libraries, use console.error with descriptive prefixes that identify the library name, operation, and error category (e.g., 'Tool error (${toolName}):', 'Fatal error:')
- For Kotlin network libraries using Retrofit, construct Response.error with appropriate HTTP status codes (e.g., HTTP_CODE_BAD_REQUEST) and JSON-formatted error messages using ResponseBody.Companion.toResponseBody
- Include sufficient context in error messages to enable debugging without requiring source code access: operation identifiers, input validation failures, exception types, and error codes
- Document expected error log output format and examples in library README to help consumers implement log parsing and monitoring

## Continuation Context


Verify commands:
- grep -r "console\.error" --include="*.ts" --include="*.js" src/ | grep -v "node_modules"
- grep -r "Response\.error" --include="*.kt" src/ | head -20
- grep -r "import.*logging" --include="*.ts" --include="*.kt" src/ | grep -v "obs.logging" | wc -l

Accept when:
- Library code uses console.error (TypeScript) or Response.error (Kotlin) for error logging without importing external logging frameworks
- Error log statements include contextual information (operation name, error type, or source identifier)
- No dependencies on external logging libraries (winston, pino, log4j, slf4j) appear in library package manifests or import statements

## Enforcement

- Verified by: Code review checklist verifying use of platform-native error logging mechanisms
- Verified by: Dependency analysis in CI pipeline flagging external logging framework dependencies in library modules
- Verified by: Grep-based verification commands checking for console.error and Response.error patterns in library code
- Violation handling: Code review feedback requesting removal of external logging framework dependencies and migration to platform-native mechanisms
- Violation handling: CI pipeline warnings when external logging dependencies are detected in library package manifests
- Violation handling: Architecture review required for libraries that cannot use platform-native error logging due to runtime constraints
- Exception process: Submit exception request documenting runtime environment constraints or logging requirements that cannot be met with platform-native mechanisms
- Exception process: Technical lead or architecture review approval required for exception
- Exception process: Document approved exceptions in library README with justification and alternative error reporting mechanism details
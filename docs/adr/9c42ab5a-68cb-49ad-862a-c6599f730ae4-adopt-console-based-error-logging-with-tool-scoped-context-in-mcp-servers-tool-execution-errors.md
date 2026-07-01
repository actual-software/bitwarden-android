# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Tool Execution Errors

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase implements an MCP (Model Context Protocol) server using @modelcontextprotocol/sdk/server/index.js and stdio.js for communication
- Error conditions arise from both tool execution failures and fatal server-level errors requiring distinct logging contexts
- The server manages multiple tools accessed via a find pattern (tools.find(t => t.name === name)) requiring tool-scoped error identification
- Console-based logging provides immediate visibility in stdio-based server environments without external logging infrastructure dependencies
- The realtime boundary pattern (new Server with capabilities) necessitates synchronous error reporting for operational visibility

## Problem Statement

MCP servers operating over stdio require immediate, context-aware error logging that distinguishes between tool-level failures and fatal server errors while maintaining compatibility with the stdio transport layer and enabling operators to diagnose issues without external logging infrastructure.

## Decision

1. MUST: Tool execution errors MUST be logged using console.error with tool name context in the format 'Tool error ({name}): {message}'

## Policy Block

- MUST Tool execution errors MUST be logged using console.error with tool name context in the format 'Tool error ({name}): {message}'

In scope:
- MCP server implementations using @modelcontextprotocol/sdk
- Tool execution error handling within the server capabilities boundary
- Fatal error conditions that terminate server operation
- Stdio-based transport layer error reporting

Out of scope:
- Application-level logging within tool implementations
- Structured logging to external aggregation systems
- Client-side error handling and logging
- Non-error informational or debug logging

## Rationale

- The evidence shows explicit console.error usage for both tool-scoped errors (with name interpolation) and fatal errors, establishing a consistent pattern for synchronous error visibility
- The stdio transport layer used by @modelcontextprotocol/sdk/server/stdio.js requires console-based logging as the primary mechanism for operator visibility without interfering with protocol messages
- The tools.find pattern for tool resolution creates a natural boundary for tool-scoped error context, enabling precise error attribution
- The realtime server boundary (new Server with capabilities) necessitates immediate error reporting to maintain operational visibility during concurrent tool execution

## Consequences

Positive:
- Immediate error visibility in stdio-based environments without external dependencies
- Clear distinction between tool-level and server-level failures through consistent prefixing
- Simplified debugging through tool name context in error messages
- Zero-latency error reporting suitable for fatal error scenarios

Negative:
- Console-based logging lacks structured metadata for automated analysis or aggregation
- No built-in error correlation across multiple tool invocations or server instances
- Limited filtering and search capabilities compared to structured logging systems
- Potential stderr pollution in environments with high error rates

## Alternatives

- Adopt structured logging library (e.g., winston, pino) with JSON output (rejected)
  Rejected because: Adds external dependency and complexity for stdio-based MCP servers where console.error provides sufficient immediate visibility; structured logging better suited for long-running services with aggregation infrastructure
  When valid: When MCP server operates in containerized environment with log aggregation pipeline or requires correlation across distributed tool executions
- Implement custom error event emitter with pluggable handlers (rejected)
  Rejected because: Introduces abstraction overhead and delayed error reporting incompatible with fatal error scenarios requiring immediate visibility before process termination
  When valid: When multiple error handling strategies must coexist or when error handling requires asynchronous processing
- Use MCP protocol error responses exclusively without console logging (rejected)
  Rejected because: Protocol-level error responses do not provide operator visibility for fatal server errors or debugging during development; console logging serves distinct operational monitoring purpose
  When valid: When all error handling occurs at client level and server-side operational monitoring is handled through external process supervision

## Risks

- Console error output may interfere with MCP protocol messages on stderr if not properly separated by transport layer
  Mitigation: Verify @modelcontextprotocol/sdk/server/stdio.js properly isolates protocol messages from stderr; implement integration tests validating protocol integrity with error logging
  Owner: MCP server engineering team
- Lack of structured error metadata limits automated error analysis and alerting capabilities
  Mitigation: Document error message formats for parsing; consider hybrid approach with optional structured logging for production deployments while maintaining console.error baseline
  Owner: Observability team
- Tool name context in error messages depends on correct name parameter propagation through tool resolution
  Mitigation: Implement validation ensuring tool name is captured before execution; add fallback error logging for tool resolution failures
  Owner: MCP server engineering team

## Implementation Notes

- Wrap all tool execution in try-catch blocks that call console.error with 'Tool error ({name}):' prefix before propagating or handling errors
- Implement top-level error handlers for fatal errors using console.error('Fatal error:', error) before process exit
- Ensure tool name is captured from tools.find(t => t.name === name) result before execution to guarantee availability in error context
- Consider adding error codes or categories as structured prefixes within console.error messages to enable basic parsing without full structured logging

## Continuation Context


Verify commands:
- grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/
- grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/
- grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/

Accept when:
- All tool execution error paths include console.error calls with tool name context
- Fatal error handlers log to console.error before process termination
- Tool resolution using tools.find pattern is followed by error handling with captured tool name

## Enforcement

- Verified by: Code review checking for console.error usage in error handling paths
- Verified by: Integration tests validating error log output format and content
- Verified by: Grep-based verification commands in CI pipeline
- Violation handling: Code review rejection for error handling without console.error logging
- Violation handling: CI pipeline warnings for missing tool name context in error logs
- Violation handling: Post-incident review when operational errors lack sufficient logging context
- Exception process: Document rationale for alternative logging approach in code comments
- Exception process: Obtain approval from observability team for structured logging adoption
- Exception process: Update ADR with amendment describing exception scope and justification
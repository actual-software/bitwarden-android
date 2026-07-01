# Adopt @modelcontextprotocol/sdk for MCP Server Implementation with Console-Based Error Logging: Mcp Servers Import

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The android-device-mcp server implementation requires structured error reporting for tool execution failures and fatal errors
- The @modelcontextprotocol/sdk provides server infrastructure including server/index.js, server/stdio.js, and types.js modules for building MCP-compliant servers
- Console-based error logging is used for both tool-level errors (with tool name context) and fatal server errors
- The server operates in a real-time boundary context with tool discovery patterns using array find operations
- Error visibility is critical for debugging tool execution failures in the MCP server environment

## Problem Statement

MCP server implementations need consistent error logging that captures both tool-specific failures and fatal server errors while maintaining compatibility with the @modelcontextprotocol/sdk framework and stdio-based communication patterns.

## Decision

1. MUST: MCP servers MUST import from @modelcontextprotocol/sdk/server/index.js, @modelcontextprotocol/sdk/server/stdio.js, and @modelcontextprotocol/sdk/types.js

## Policy Block

- MUST MCP servers MUST import from @modelcontextprotocol/sdk/server/index.js, @modelcontextprotocol/sdk/server/stdio.js, and @modelcontextprotocol/sdk/types.js

In scope:
- MCP server implementations using @modelcontextprotocol/sdk
- Tool execution error handling within MCP servers
- Fatal error reporting in server lifecycle
- stdio-based MCP server communication

Out of scope:
- Client-side MCP implementations
- Structured logging frameworks (e.g., Winston, Bunyan)
- Application-level business logic logging
- Performance metrics or tracing

## Rationale

- The evidence shows consistent use of console.error for both tool-level and fatal errors, establishing a pattern for error visibility in MCP server contexts
- The @modelcontextprotocol/sdk provides the foundational server infrastructure, making it a core dependency for MCP server implementations
- Console-based logging aligns with stdio-based server communication patterns where structured logging frameworks might interfere with the protocol
- The pattern of including tool names in error messages provides essential context for debugging in a tool-discovery architecture

## Consequences

Positive:
- Simple, dependency-free error logging that works immediately without configuration
- Compatible with stdio-based MCP protocol communication without interference
- Clear error context through structured message formats including tool names
- Minimal overhead for error reporting in real-time server operations

Negative:
- Console.error lacks structured logging capabilities (no log levels, filtering, or formatting)
- No built-in log aggregation or persistence mechanisms
- Limited observability compared to dedicated logging frameworks
- Difficult to implement log sampling or rate limiting for high-frequency errors

## Alternatives

- Use a structured logging framework like Winston or Pino (rejected)
  Rejected because: Structured logging frameworks may interfere with stdio-based MCP protocol communication and add unnecessary dependencies for simple error reporting
  When valid: When MCP servers require log aggregation, filtering, or integration with centralized logging systems
- Implement custom error handling without console output (rejected)
  Rejected because: Silent error handling would eliminate visibility into tool failures and fatal errors, making debugging impossible
  When valid: Never valid for server implementations requiring operational visibility
- Use process.stderr.write for direct stream writing (rejected)
  Rejected because: Direct stream writing requires manual formatting and lacks the convenience of console.error while providing minimal benefit
  When valid: When precise control over stderr buffering or formatting is required

## Risks

- Console.error output may interfere with MCP protocol messages on stdio if not properly separated
  Mitigation: Ensure stderr is used for errors (console.error) while stdout is reserved for protocol messages
  Owner: engineering team
- Lack of log levels makes it difficult to filter or prioritize errors in production
  Mitigation: Use consistent message prefixes ('Tool error', 'Fatal error') to enable grep-based filtering
  Owner: engineering team
- No log persistence means errors are lost if not captured by process supervisor
  Mitigation: Deploy MCP servers with process managers that capture stderr (systemd, PM2, Docker logging)
  Owner: operations team

## Implementation Notes

- Import Server and related types from @modelcontextprotocol/sdk/server/index.js and configure with name, version, and capabilities
- Wrap tool execution in try-catch blocks and log errors using console.error with the format 'Tool error ({toolName}): {error.message}'
- Implement top-level error handlers for fatal errors using console.error('Fatal error:', error)
- Ensure the server uses stdio transport from @modelcontextprotocol/sdk/server/stdio.js to maintain separation between protocol messages (stdout) and errors (stderr)

## Continuation Context


Verify commands:
- grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/
- grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/
- grep -r "@modelcontextprotocol/sdk" .claude/mcp/android-device-server/src/index.ts

Accept when:
- All tool error logging uses console.error with 'Tool error ({name}):' prefix
- Fatal errors are logged with console.error using 'Fatal error:' prefix
- Server imports @modelcontextprotocol/sdk modules for server infrastructure

## Enforcement

- Verified by: Code review checking for console.error usage patterns
- Verified by: Grep-based verification commands in CI pipeline
- Verified by: Runtime testing of error scenarios to verify stderr output
- Violation handling: Code review feedback requesting correction to standard error logging format
- Violation handling: CI pipeline warnings for missing or non-standard error logging
- Violation handling: Documentation updates to clarify error logging requirements
- Exception process: Request exception through architecture review for alternative logging approaches
- Exception process: Document rationale for deviation including technical constraints
- Exception process: Obtain approval from platform team before implementing alternative logging
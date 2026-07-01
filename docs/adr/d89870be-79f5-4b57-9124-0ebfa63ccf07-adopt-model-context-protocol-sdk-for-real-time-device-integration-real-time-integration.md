# Adopt Model Context Protocol SDK for Real-Time Device Integration: Real Time Integration

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all integration components that establish real-time communication boundaries with external devices or services.

## Context

- The android-device-mcp server requires bidirectional real-time communication with Android devices through a standardized protocol interface
- The Model Context Protocol SDK (@modelcontextprotocol/sdk) provides server capabilities, stdio transport, and type definitions for tool-based integrations
- Tool discovery and invocation patterns require runtime lookup mechanisms (tools.find) to match requested tool names with registered handlers
- Error handling and logging boundaries separate tool-level errors from fatal server errors, enabling graceful degradation
- The server declares capabilities upfront ({ capabilities: { tools: {} } }) to establish the integration contract with clients

## Problem Statement

Integration components that communicate with external devices or services need a standardized protocol framework that supports real-time bidirectional communication, tool registration and discovery, structured error handling, and capability negotiation without requiring custom protocol implementation for each integration point.

## Decision

1. MUST: Real-time integration servers MUST use the Model Context Protocol SDK (@modelcontextprotocol/sdk/server/index.js) as the foundation for server implementation

## Policy Block

- MUST Real-time integration servers MUST use the Model Context Protocol SDK (@modelcontextprotocol/sdk/server/index.js) as the foundation for server implementation

In scope:
- Real-time device integration servers (e.g., android-device-mcp)
- Tool-based integration components that expose capabilities to external clients
- Bidirectional communication boundaries requiring protocol standardization
- Integration points that require capability negotiation and discovery

Out of scope:
- Unidirectional data pipelines or batch processing integrations
- REST API endpoints without real-time requirements
- Internal service-to-service communication within the same runtime
- Legacy integrations with established custom protocols

Exceptions:
- EXC-001: The integration target does not support stdio transport and requires alternative transport mechanisms (WebSocket, HTTP SSE)
- EXC-002: Performance profiling demonstrates that MCP SDK overhead exceeds 10% of total request latency for high-throughput integrations

## Rationale

- The evidence shows explicit imports of @modelcontextprotocol/sdk components (server/index.js, server/stdio.js, types.js), indicating deliberate adoption of a standardized protocol framework rather than custom implementation
- The server initialization pattern (new Server with name, version, and capabilities) establishes a contract-first approach to integration, enabling clients to discover available functionality before invocation
- Runtime tool lookup (tools.find(t => t.name === name)) demonstrates dynamic dispatch requirements that benefit from protocol-level standardization rather than hardcoded routing
- Separation of tool-level errors from fatal errors in the logging evidence indicates architectural boundaries that align with the MCP SDK's error handling model

## Consequences

Positive:
- Standardized protocol reduces integration complexity and eliminates custom protocol implementation for each device or service boundary
- Capability declaration enables clients to discover available tools and features without out-of-band documentation or trial-and-error
- Structured error handling boundaries improve debuggability by separating tool failures from server infrastructure failures
- Type definitions from the SDK provide compile-time safety and reduce protocol compliance errors

Negative:
- Dependency on @modelcontextprotocol/sdk introduces external package maintenance burden and potential breaking changes
- Protocol overhead may impact latency for high-frequency, low-latency integration scenarios
- Stdio transport assumption may require adaptation layers for integrations that need alternative transport mechanisms
- Learning curve for teams unfamiliar with Model Context Protocol conventions and patterns

## Alternatives

- Implement custom JSON-RPC protocol over stdio without SDK dependency (rejected)
  Rejected because: Custom protocol implementation increases maintenance burden, lacks standardized capability negotiation, and requires clients to implement protocol-specific logic for each integration
  When valid: Valid for integrations with extreme performance requirements where SDK overhead is measured and unacceptable
- Use gRPC with protocol buffers for device communication (rejected)
  Rejected because: gRPC requires more complex infrastructure (HTTP/2, protobuf compilation), lacks the tool-oriented capability model, and introduces heavier runtime dependencies
  When valid: Valid for high-throughput streaming scenarios or when integrating with existing gRPC-based ecosystems
- Adopt GraphQL subscriptions for real-time device queries (rejected)
  Rejected because: GraphQL is query-oriented rather than tool/action-oriented, requires schema definition overhead, and lacks the stdio transport simplicity for process-based integrations
  When valid: Valid when integration clients primarily need flexible data querying rather than tool invocation

## Risks

- Model Context Protocol SDK may introduce breaking changes in future versions, requiring integration rewrites
  Mitigation: Pin SDK version in package.json, establish automated integration tests, monitor SDK release notes, and budget time for migration testing before upgrading
  Owner: Integration team
- Stdio transport may not scale to high-concurrency scenarios with multiple simultaneous device connections
  Mitigation: Implement connection pooling, measure concurrent connection limits in load testing, and document transport adaptation points for future scaling needs
  Owner: Performance engineering team
- Tool lookup using runtime search (tools.find) may become a performance bottleneck as tool count grows
  Mitigation: Profile tool lookup latency, consider migrating to Map-based lookup if tool count exceeds 50, and implement caching for frequently accessed tools
  Owner: Engineering team

## Implementation Notes

- Initialize the MCP server with explicit name and version metadata to enable client identification and version negotiation
- Declare all capabilities upfront in the server constructor to establish the integration contract before handling requests
- Organize tool implementations in separate modules (e.g., ./tools/capture.js) and maintain a registry for runtime lookup
- Implement validation utilities (e.g., ./utils/validation.js) to verify tool parameters before execution and provide clear error messages
- Use console.error with contextual prefixes ('Tool error', 'Fatal error') to distinguish error severity levels in logs

## Continuation Context


Verify commands:
- grep -r '@modelcontextprotocol/sdk' --include='*.ts' --include='*.js' | grep -E '(server/index|server/stdio|types)' | wc -l
- grep -r 'new Server' --include='*.ts' --include='*.js' -A 3 | grep 'capabilities:' | wc -l
- grep -r '\.find.*=>.*\.name ===' --include='*.ts' --include='*.js' | wc -l

Accept when:
- All integration server implementations import at least one @modelcontextprotocol/sdk module (server, stdio, or types)
- Server initialization includes capabilities declaration with at least one capability key
- Tool lookup or dispatch logic uses collection search patterns to resolve names to handlers

## Enforcement

- Verified by: Static analysis scanning for @modelcontextprotocol/sdk imports in integration server files
- Verified by: Code review checklist requiring capabilities declaration in server initialization
- Verified by: Integration tests verifying tool discovery and invocation through MCP protocol
- Violation handling: CI pipeline fails if integration servers lack MCP SDK imports or capabilities declaration
- Violation handling: Code review blocks merge if tool lookup patterns bypass protocol-standard discovery mechanisms
- Violation handling: Architecture review required for any custom protocol implementation in real-time integration boundaries
- Exception process: Submit exception request with performance benchmarks or technical constraints documentation
- Exception process: Architecture review board evaluates alternative protocol justification
- Exception process: Approved exceptions require documented protocol compliance verification and migration path
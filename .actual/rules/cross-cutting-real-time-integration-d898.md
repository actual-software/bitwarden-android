# Adopt Model Context Protocol SDK for Real-Time Device Integration: Real Time Integration

These rules are ALWAYS ACTIVE for all integration components that establish real-time communication boundaries with external devices or services.

### Rules

- **R-RTDI-001** MUST: Real-time integration servers MUST use the Model Context Protocol SDK (@modelcontextprotocol/sdk/server/index.js) as the foundation for server implementation.
- **R-RTDI-002** MUST: Initialize the MCP server with explicit name and version metadata to enable client identification and version negotiation.
- **R-RTDI-003** MUST: Declare all capabilities upfront in the server constructor to establish the integration contract before handling requests.
- **R-RTDI-004** MUST: Organize tool implementations in separate modules and maintain a registry for runtime lookup.
- **R-RTDI-005** MUST: Implement validation utilities to verify tool parameters before execution and provide clear error messages.
- **R-RTDI-006** SHOULD: Use console.error with contextual prefixes ('Tool error', 'Fatal error') to distinguish error severity levels in logs.
- **R-RTDI-007** SHOULD: Implement connection pooling and measure concurrent connection limits in load testing to address stdio transport scalability concerns.
- **R-RTDI-008** MAY: Migrate tool lookup from runtime search to Map-based lookup if tool count exceeds 50 to optimize performance.

### Verify

```bash
# Verify MCP SDK imports in integration server files
grep -r '@modelcontextprotocol/sdk' --include='*.ts' --include='*.js' | grep -E '(server/index|server/stdio|types)' | wc -l

# Verify Server initialization with capabilities declaration
grep -r 'new Server' --include='*.ts' --include='*.js' -A 3 | grep 'capabilities:' | wc -l

# Verify tool lookup or dispatch logic using collection search patterns
grep -r '\.find.*=>.*\.name ===' --include='*.ts' --include='*.js' | wc -l
```

**Accept when:**
- All integration server implementations import at least one @modelcontextprotocol/sdk module (server, stdio, or types)
- Server initialization includes capabilities declaration with at least one capability key
- Tool lookup or dispatch logic uses collection search patterns to resolve names to handlers

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk imports, code review checklist verification of capabilities declaration, and integration tests verifying tool discovery are mandatory before acceptance.
</enforcement>
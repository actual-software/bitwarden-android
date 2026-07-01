# Adopt Model Context Protocol SDK for Real-Time Device Integration: Server Instances Declare

These rules are ALWAYS ACTIVE for all integration components that establish real-time communication boundaries with external devices or services, including real-time device integration servers, tool-based integration components, bidirectional communication boundaries, and integration points requiring capability negotiation and discovery.

### Rules

- **R-MCP-001** MUST: Server instances MUST declare capabilities at initialization time using the capabilities object structure.

### Verify

```bash
# Verify MCP SDK imports in integration server files
grep -r '@modelcontextprotocol/sdk' --include='*.ts' --include='*.js' | grep -E '(server/index|server/stdio|types)' | wc -l

# Verify Server initialization includes capabilities declaration
grep -r 'new Server' --include='*.ts' --include='*.js' -A 3 | grep 'capabilities:' | wc -l

# Verify tool lookup or dispatch logic uses collection search patterns
grep -r '\.find.*=>.*\.name ===' --include='*.ts' --include='*.js' | wc -l
```

**Accept when:**
- All integration server implementations import at least one @modelcontextprotocol/sdk module (server, stdio, or types)
- Server initialization includes capabilities declaration with at least one capability key
- Tool lookup or dispatch logic uses collection search patterns to resolve names to handlers

<enforcement>
Verification by static analysis scanning for @modelcontextprotocol/sdk imports in integration server files is mandatory. Code review must verify capabilities declaration in server initialization. Integration tests must verify tool discovery and invocation through MCP protocol. CI pipeline must fail if integration servers lack MCP SDK imports or capabilities declaration. Code review must block merge if tool lookup patterns bypass protocol-standard discovery mechanisms. Architecture review is required for any custom protocol implementation in real-time integration boundaries. Claude Code MUST NOT skip or defer verification.
</enforcement>
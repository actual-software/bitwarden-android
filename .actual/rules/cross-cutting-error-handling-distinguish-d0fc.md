# Adopt Model Context Protocol SDK for Real-Time Device Integration: Error Handling Distinguish

These rules are ALWAYS ACTIVE for all integration components that establish real-time communication boundaries with external devices or services, including real-time device integration servers (e.g., android-device-mcp), tool-based integration components that expose capabilities to external clients, bidirectional communication boundaries requiring protocol standardization, and integration points that require capability negotiation and discovery.

### Rules

- **R-MCP-001** MUST: Error handling MUST distinguish between tool-level errors (logged with tool context) and fatal server errors (logged as fatal).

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
- Error handling code distinguishes tool-level errors from fatal server errors with contextual logging prefixes

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk imports, code review checklist verification of capabilities declaration, and integration tests verifying tool discovery are mandatory. CI pipeline MUST fail if integration servers lack MCP SDK imports or capabilities declaration. Code review MUST block merge if tool lookup patterns bypass protocol-standard discovery mechanisms or if error handling does not distinguish between tool-level and fatal errors.
</enforcement>
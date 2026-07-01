# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Error Logging Occur

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, tool execution error handling within the server capabilities boundary, fatal error conditions that terminate server operation, and stdio-based transport layer error reporting.

### Rules

- **R-LOGGING-001** MUST: Error logging MUST occur synchronously to ensure visibility before process termination in fatal scenarios.

### Verify

```bash
# Verify tool execution errors include console.error with tool name context
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal error handlers log to console.error
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify tool resolution pattern is present
grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All tool execution error paths include console.error calls with tool name context
- Fatal error handlers log to console.error before process termination
- Tool resolution using tools.find pattern is followed by error handling with captured tool name

<enforcement>
Claude Code MUST NOT skip or defer verification. All three grep commands must return results indicating proper console.error usage in error handling paths before accepting changes to MCP server error handling.
</enforcement>
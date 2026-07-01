# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Error Messages Include

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, tool execution error handling within the server capabilities boundary, fatal error conditions that terminate server operation, and stdio-based transport layer error reporting.

### Rules

- **R-CONSOLE-001** SHOULD: Error messages SHOULD include sufficient context to identify the failing component without requiring additional correlation.

### Verify

```bash
# Verify tool execution errors include console.error with tool name context
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal errors are logged to console.error before process termination
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify tool resolution using tools.find pattern is present
grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All tool execution error paths include console.error calls with tool name context
- Fatal error handlers log to console.error before process termination
- Tool resolution using tools.find pattern is followed by error handling with captured tool name
- Error messages use consistent prefixing (e.g., 'Tool error ({name}):' for tool-scoped errors and 'Fatal error:' for server-level errors)

<enforcement>
Claude Code MUST NOT skip or defer verification. All three grep commands must execute successfully and return results matching the expected patterns before accepting changes to error handling paths in MCP server implementations.
</enforcement>
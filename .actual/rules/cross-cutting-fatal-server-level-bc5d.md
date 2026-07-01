# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Fatal Server Level

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, tool execution error handling within the server capabilities boundary, fatal error conditions that terminate server operation, and stdio-based transport layer error reporting.

### Rules

- **R-CONSOLE-001** MUST: Fatal server-level errors MUST be logged using console.error with the prefix 'Fatal error:' followed by the error object.

### Verify

```bash
# Verify fatal error logging is present
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify tool error logging with context
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify tool resolution pattern
grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All fatal error handlers log to console.error with 'Fatal error:' prefix before process termination
- All tool execution error paths include console.error calls with tool name context
- Tool resolution using tools.find pattern is followed by error handling with captured tool name
- Error log output format and content are validated by integration tests

<enforcement>
Claude Code MUST NOT skip or defer verification. All three grep commands must return results confirming fatal error logging, tool error logging, and tool resolution patterns are present in the codebase.
</enforcement>
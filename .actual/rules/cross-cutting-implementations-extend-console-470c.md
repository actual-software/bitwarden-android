# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Implementations Extend Console

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, particularly tool execution error handling within the server capabilities boundary and fatal error conditions that terminate server operation.

### Rules

- **R-CONSOLE-001** MAY: Implementations MAY extend console.error logging with structured error objects for enhanced debugging.

### Verify

```bash
# Verify tool execution error paths include console.error with tool name context
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal error handlers log to console.error before process termination
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify tool resolution using tools.find pattern is followed by error handling
grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All tool execution error paths include console.error calls with tool name context (e.g., 'Tool error ({name}):')
- Fatal error handlers log to console.error before process termination
- Tool resolution using tools.find pattern is followed by error handling with captured tool name
- Error messages include tool name or error category as structured prefixes for basic parsing

<enforcement>
Claude Code MUST NOT skip or defer verification. All three grep commands must return results confirming console.error usage in error handling paths before accepting implementation.
</enforcement>
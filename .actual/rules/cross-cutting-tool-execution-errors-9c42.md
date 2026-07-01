# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Tool Execution Errors

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, specifically for tool execution error handling within the server capabilities boundary and fatal error conditions that terminate server operation.

### Rules

- **R-MCP-001** MUST: Tool execution errors MUST be logged using console.error with tool name context in the format 'Tool error ({name}): {message}'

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
Claude Code MUST NOT skip or defer verification. All tool execution error handling MUST include console.error logging with tool name context before propagating or handling errors.
</enforcement>
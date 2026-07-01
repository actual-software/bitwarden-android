# Adopt Console-Based Error Logging with Tool-Scoped Context in MCP Servers: Tool Lookup Operations

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, particularly tool execution error handling within the server capabilities boundary and stdio-based transport layer error reporting.

### Rules

- **R-MCP-001** SHOULD: Tool lookup operations using `tools.find(t => t.name === name)` SHOULD log errors when tool resolution fails.
- **R-MCP-002** MUST: All tool execution error paths MUST include `console.error` calls with tool name context using the prefix pattern `'Tool error ({name}):'`.
- **R-MCP-003** MUST: Fatal error handlers MUST log to `console.error` with the prefix `'Fatal error:'` before process termination.
- **R-MCP-004** MUST: Tool name MUST be captured from `tools.find(t => t.name === name)` result before execution to guarantee availability in error context.

### Verify

```bash
# Verify tool error logging with name context
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal error logging
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify tool resolution pattern usage
grep -r "tools\.find.*name" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All tool execution error paths include `console.error` calls with tool name context
- Fatal error handlers log to `console.error` before process termination
- Tool resolution using `tools.find` pattern is followed by error handling with captured tool name
- Error messages follow the established prefix patterns (`'Tool error ({name}):'` and `'Fatal error:'`)

<enforcement>
Claude Code MUST NOT skip or defer verification. All grep-based verification commands MUST pass before accepting changes to tool lookup and error handling code paths.
</enforcement>
# Adopt @modelcontextprotocol/sdk for MCP Server Implementation with Console-Based Error Logging: Mcp Servers Import

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, including tool execution error handling, fatal error reporting, and stdio-based server communication.

### Rules

- **R-MCP-001** MUST: MCP servers MUST import from @modelcontextprotocol/sdk/server/index.js, @modelcontextprotocol/sdk/server/stdio.js, and @modelcontextprotocol/sdk/types.js for server infrastructure.
- **R-MCP-002** MUST: All tool execution errors MUST be logged using console.error with the format 'Tool error ({toolName}): {error.message}'.
- **R-MCP-003** MUST: Fatal server errors MUST be logged using console.error with the format 'Fatal error: {error}'.
- **R-MCP-004** MUST: Tool execution MUST be wrapped in try-catch blocks with appropriate error logging.
- **R-MCP-005** MUST: The server MUST use stdio transport from @modelcontextprotocol/sdk/server/stdio.js to maintain separation between protocol messages (stdout) and errors (stderr).

### Verify

```bash
# Verify @modelcontextprotocol/sdk imports are present
grep -r "@modelcontextprotocol/sdk" .claude/mcp/android-device-server/src/index.ts

# Verify tool error logging uses correct prefix
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal error logging uses correct prefix
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/
```

**Accept when:**
- All tool error logging uses console.error with 'Tool error ({name}):' prefix
- Fatal errors are logged with console.error using 'Fatal error:' prefix
- Server imports @modelcontextprotocol/sdk modules for server infrastructure
- Tool execution is wrapped in try-catch blocks
- stdio transport is configured from @modelcontextprotocol/sdk/server/stdio.js

<enforcement>
Claude Code MUST NOT skip or defer verification. All grep-based verification commands MUST pass before accepting MCP server implementations.
</enforcement>
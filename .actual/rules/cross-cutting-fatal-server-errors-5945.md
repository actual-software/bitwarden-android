# Adopt @modelcontextprotocol/sdk for MCP Server Implementation with Console-Based Error Logging: Fatal Server Errors

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, including tool execution error handling within MCP servers, fatal error reporting in server lifecycle, and stdio-based MCP server communication.

### Rules

- **R-MCP-001** MUST: Fatal server errors MUST be logged using console.error with the format 'Fatal error: {error}'.
- **R-MCP-002** MUST: Tool execution errors MUST be logged using console.error with the format 'Tool error ({toolName}): {error.message}'.
- **R-MCP-003** MUST: The server MUST use stdio transport from @modelcontextprotocol/sdk/server/stdio.js to maintain separation between protocol messages (stdout) and errors (stderr).
- **R-MCP-004** MUST: Tool execution MUST be wrapped in try-catch blocks with appropriate error logging.
- **R-MCP-005** MUST: The server MUST import Server and related types from @modelcontextprotocol/sdk/server/index.js and configure with name, version, and capabilities.

### Verify

```bash
# Verify tool error logging uses console.error with 'Tool error' prefix
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal errors are logged with console.error using 'Fatal error' prefix
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify server imports @modelcontextprotocol/sdk modules
grep -r "@modelcontextprotocol/sdk" .claude/mcp/android-device-server/src/index.ts
```

**Accept when:**
- All tool error logging uses console.error with 'Tool error ({name}):' prefix
- Fatal errors are logged with console.error using 'Fatal error:' prefix
- Server imports @modelcontextprotocol/sdk modules for server infrastructure
- Tool execution is wrapped in try-catch blocks
- stdio transport is configured from @modelcontextprotocol/sdk/server/stdio.js

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules must be verified before accepting implementation.
</enforcement>
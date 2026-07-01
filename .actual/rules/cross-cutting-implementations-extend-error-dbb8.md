# Adopt @modelcontextprotocol/sdk for MCP Server Implementation with Console-Based Error Logging: Implementations Extend Error

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, particularly tool execution error handling and fatal error reporting in stdio-based MCP server communication.

### Rules

- **R-MCP-001** MUST: Import Server and related types from @modelcontextprotocol/sdk/server/index.js and configure with name, version, and capabilities.
- **R-MCP-002** MUST: Wrap tool execution in try-catch blocks and log errors using console.error with the format 'Tool error ({toolName}): {error.message}'.
- **R-MCP-003** MUST: Implement top-level error handlers for fatal errors using console.error('Fatal error:', error).
- **R-MCP-004** MUST: Use stdio transport from @modelcontextprotocol/sdk/server/stdio.js to maintain separation between protocol messages (stdout) and errors (stderr).
- **R-MCP-005** MAY: Implementations MAY extend error logging with additional context fields beyond name and message.

### Verify

```bash
# Verify tool error logging uses console.error with 'Tool error ({name}):' prefix
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal errors are logged with console.error using 'Fatal error:' prefix
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify server imports @modelcontextprotocol/sdk modules for server infrastructure
grep -r "@modelcontextprotocol/sdk" .claude/mcp/android-device-server/src/index.ts
```

**Accept when:**
- All tool error logging uses console.error with 'Tool error ({name}):' prefix
- Fatal errors are logged with console.error using 'Fatal error:' prefix
- Server imports @modelcontextprotocol/sdk modules for server infrastructure
- Stdio transport is configured to separate protocol messages (stdout) from errors (stderr)

<enforcement>
Claude Code MUST NOT skip or defer verification. All grep-based verification commands MUST pass before accepting implementation. Code review MUST check for console.error usage patterns. Runtime testing of error scenarios MUST verify stderr output.
</enforcement>
# Adopt @modelcontextprotocol/sdk for MCP Server Implementation with Console-Based Error Logging: Server Implementations Use

These rules are ALWAYS ACTIVE for all MCP server implementations using @modelcontextprotocol/sdk, particularly tool execution error handling and fatal error reporting in stdio-based server communication.

### Rules

- **R-MCP-001** SHOULD: Server implementations SHOULD use the Server constructor with name, version, and capabilities configuration from @modelcontextprotocol/sdk.
- **R-MCP-002** MUST: Tool execution errors MUST be logged using console.error with the format 'Tool error ({toolName}): {error.message}'.
- **R-MCP-003** MUST: Fatal server errors MUST be logged using console.error with the format 'Fatal error: {error}'.
- **R-MCP-004** MUST: Server implementations MUST use stdio transport from @modelcontextprotocol/sdk/server/stdio.js to maintain separation between protocol messages (stdout) and errors (stderr).
- **R-MCP-005** MUST: Tool execution MUST be wrapped in try-catch blocks with appropriate error logging.

### Verify

```bash
# Verify Server constructor usage with name, version, and capabilities
grep -r "new Server" .claude/mcp/android-device-server/src/ | grep -E "name|version|capabilities"

# Verify tool error logging uses correct prefix
grep -r "console\.error.*Tool error" .claude/mcp/android-device-server/src/

# Verify fatal error logging uses correct prefix
grep -r "console\.error.*Fatal error" .claude/mcp/android-device-server/src/

# Verify @modelcontextprotocol/sdk imports
grep -r "@modelcontextprotocol/sdk" .claude/mcp/android-device-server/src/index.ts

# Verify stdio transport usage
grep -r "stdio" .claude/mcp/android-device-server/src/ | grep -i transport

# Verify try-catch blocks around tool execution
grep -r "try" .claude/mcp/android-device-server/src/ | grep -A 5 "catch"
```

**Accept when:**
- Server constructor is initialized with name, version, and capabilities configuration
- All tool error logging uses console.error with 'Tool error ({name}):' prefix
- Fatal errors are logged with console.error using 'Fatal error:' prefix
- Server imports @modelcontextprotocol/sdk modules for server infrastructure
- stdio transport from @modelcontextprotocol/sdk/server/stdio.js is configured
- Tool execution is wrapped in try-catch blocks with error handling
- stderr is reserved for errors while stdout is reserved for protocol messages

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All verification commands MUST pass before accepting MCP server implementations.
</enforcement>
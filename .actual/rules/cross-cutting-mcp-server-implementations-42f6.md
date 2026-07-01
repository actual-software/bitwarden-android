# Adopt Model Context Protocol SDK for Android Device Integration: Mcp Server Implementations

These rules are ALWAYS ACTIVE for all Android device MCP server implementations using the Model Context Protocol for AI model integration.

### Rules

- **R-MCP-001** MUST: MCP server implementations MUST import @modelcontextprotocol/sdk/server/index.js for server construction.
- **R-MCP-002** MUST: Import StdioServerTransport from @modelcontextprotocol/sdk/server/stdio.js and connect to server instance.
- **R-MCP-003** MUST: Import type definitions from @modelcontextprotocol/sdk/types.js for request/response message typing.
- **R-MCP-004** MUST: Implement tool error handling with console.error logging that includes tool name and error message.
- **R-MCP-005** MUST: Initialize server with name 'android-device-mcp' and version metadata in capability declarations.
- **R-MCP-006** MUST: Declare tools support in server capabilities during initialization.
- **R-MCP-007** SHOULD: Organize tool implementations in ./tools/ directory and validation utilities in ./utils/ directory for modularity.

### Verify

```bash
# Verify SDK server imports
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .

# Verify stdio transport imports
grep -r "@modelcontextprotocol/sdk/server/stdio.js" --include="*.ts" --include="*.js" .

# Verify type definitions imports
grep -r "@modelcontextprotocol/sdk/types.js" --include="*.ts" --include="*.js" .

# Verify tool error logging
grep -r "console.error" --include="*.ts" --include="*.js" . | grep -i "tool"

# Verify capabilities declaration with tools support
grep -r "capabilities.*tools" --include="*.ts" --include="*.js" .
```

**Accept when:**
- All MCP server implementations import SDK modules from @modelcontextprotocol/sdk/server/index.js and stdio.js
- Server initialization includes capability declarations with tools support and version metadata
- Tool error handling uses console.error with contextual information (tool name and error message)
- Type definitions from @modelcontextprotocol/sdk/types.js are used for protocol message typing
- Tool implementations are organized in ./tools/ directory and validation utilities in ./utils/ directory

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk import statements is mandatory. Code review verification of server initialization patterns and capability declarations is mandatory. Automated testing of error logging output format and content is mandatory. CI pipeline MUST fail if SDK imports are missing or incorrect. Code review MUST block merge if error handling does not follow console.error patterns.
</enforcement>
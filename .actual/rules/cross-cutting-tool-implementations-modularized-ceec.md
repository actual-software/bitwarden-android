# Adopt Model Context Protocol SDK for Android Device Integration: Tool Implementations Modularized

These rules are ALWAYS ACTIVE for all Android device integration implementations using the Model Context Protocol, including server initialization, tool registration, error handling, and stdio-based transport communication.

### Rules

- **R-MCP-001** SHOULD: Tool implementations SHOULD be modularized by capability domain (e.g., ./tools/capture.js).
- **R-MCP-002** MUST: Import server construction from @modelcontextprotocol/sdk/server/index.js and initialize with name 'android-device-mcp' and version metadata.
- **R-MCP-003** MUST: Import StdioServerTransport from @modelcontextprotocol/sdk/server/stdio.js and connect to server instance.
- **R-MCP-004** MUST: Import type definitions from @modelcontextprotocol/sdk/types.js for request/response message typing.
- **R-MCP-005** MUST: Implement tool error handling with console.error logging that includes tool name and error message.
- **R-MCP-006** MUST: Organize tool implementations in ./tools/ directory and validation utilities in ./utils/ directory for modularity.
- **R-MCP-007** MUST: Include capability declarations with tools support in server initialization.

### Verify

```bash
# Verify SDK imports are present
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .
grep -r "@modelcontextprotocol/sdk/server/stdio.js" --include="*.ts" --include="*.js" .

# Verify error handling patterns
grep -r "console.error.*Tool error" --include="*.ts" --include="*.js" .

# Verify capability declarations
grep -r "capabilities.*tools" --include="*.ts" --include="*.js" .
```

**Accept when:**
- All MCP server implementations import SDK modules from @modelcontextprotocol/sdk/server/index.js and stdio.js
- Server initialization includes capability declarations with tools support
- Tool error handling uses console.error with contextual information (tool name and error message)
- Type definitions from @modelcontextprotocol/sdk/types.js are used for protocol message typing
- Tool implementations are organized in ./tools/ directory by capability domain
- Validation utilities are organized in ./utils/ directory

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk import statements is mandatory. Code review verification of server initialization patterns and capability declarations is mandatory. Automated testing of error logging output format and content is mandatory. CI pipeline MUST fail if SDK imports are missing or incorrect. Code review MUST block merge if error handling does not follow console.error patterns. Runtime monitoring MUST alert on tool execution failures without proper error logging.
</enforcement>
# Adopt Model Context Protocol SDK for Android Device Integration: Type Definitions Imported

These rules are ALWAYS ACTIVE for all Android device MCP server implementations using the Model Context Protocol SDK for stdio-based transport and tool registration.

### Rules

- **R-MCP-001** MUST: Type definitions MUST be imported from @modelcontextprotocol/sdk/types.js to ensure protocol compliance.
- **R-MCP-002** MUST: Server construction MUST be imported from @modelcontextprotocol/sdk/server/index.js and initialized with name 'android-device-mcp' and version metadata.
- **R-MCP-003** MUST: StdioServerTransport MUST be imported from @modelcontextprotocol/sdk/server/stdio.js and connected to the server instance.
- **R-MCP-004** MUST: Tool error handling MUST use console.error logging that includes tool name and error message.
- **R-MCP-005** MUST: Server initialization MUST include capability declarations with tools support.
- **R-MCP-006** SHOULD: Tool implementations SHOULD be organized in ./tools/ directory and validation utilities in ./utils/ directory for modularity.

### Verify

```bash
# Verify SDK server imports
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .

# Verify stdio transport imports
grep -r "@modelcontextprotocol/sdk/server/stdio.js" --include="*.ts" --include="*.js" .

# Verify type definitions imports
grep -r "@modelcontextprotocol/sdk/types.js" --include="*.ts" --include="*.js" .

# Verify tool error logging pattern
grep -r "console.error.*Tool error" --include="*.ts" --include="*.js" .

# Verify capability declarations
grep -r "capabilities.*tools" --include="*.ts" --include="*.js" .
```

**Accept when:**
- All MCP server implementations import SDK modules from @modelcontextprotocol/sdk/server/index.js and stdio.js
- Type definitions from @modelcontextprotocol/sdk/types.js are used for protocol message typing
- Server initialization includes capability declarations with tools support
- Tool error handling uses console.error with contextual information (tool name and error message)
- Tool implementations are organized in ./tools/ directory and validation utilities in ./utils/ directory

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk import statements is mandatory. Code review verification of server initialization patterns and capability declarations is mandatory. Automated testing of error logging output format and content is mandatory. CI pipeline MUST fail if SDK imports are missing or incorrect. Code review MUST block merge if error handling does not follow console.error patterns.
</enforcement>
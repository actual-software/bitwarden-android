# Adopt Model Context Protocol SDK for Android Device Integration: Stdio Transport Imported

These rules are ALWAYS ACTIVE for all Android device MCP server implementations using the Model Context Protocol SDK for stdio-based transport communication.

### Rules

- **R-MCP-001** MUST: Stdio transport MUST be imported from @modelcontextprotocol/sdk/server/stdio.js for communication channel establishment
- **R-MCP-002** MUST: Server construction MUST be imported from @modelcontextprotocol/sdk/server/index.js and initialized with name 'android-device-mcp' and version metadata
- **R-MCP-003** MUST: Type definitions MUST be imported from @modelcontextprotocol/sdk/types.js for request/response message typing
- **R-MCP-004** MUST: Tool error handling MUST use console.error logging that includes tool name and error message
- **R-MCP-005** MUST: Server initialization MUST include capability declarations with tools support
- **R-MCP-006** SHOULD: Tool implementations SHOULD be organized in ./tools/ directory and validation utilities in ./utils/ directory for modularity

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
- Tool implementations are organized in ./tools/ directory and validation utilities in ./utils/ directory

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for @modelcontextprotocol/sdk import statements is mandatory. Code review verification of server initialization patterns and capability declarations is mandatory. Automated testing of error logging output format and content is mandatory. CI pipeline MUST fail if SDK imports are missing or incorrect. Code review MUST block merge if error handling does not follow console.error patterns. Runtime monitoring MUST alert on tool execution failures without proper error logging.
</enforcement>
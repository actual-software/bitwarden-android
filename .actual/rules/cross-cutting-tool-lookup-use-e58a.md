# Adopt Model Context Protocol SDK for Android Device Integration: Tool Lookup Use

These rules are ALWAYS ACTIVE for all Android device integration implementations using the Model Context Protocol, specifically for MCP server implementations, tool registration and capability declaration, stdio-based transport communication, error handling and logging for tool execution, and type-safe protocol message handling.

### Rules

- **R-MCP-001** SHOULD: Tool lookup SHOULD use array find operations on registered tool collections by name.

### Verify

```bash
# Verify SDK imports are present
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .

# Verify stdio transport is imported
grep -r "@modelcontextprotocol/sdk/server/stdio.js" --include="*.ts" --include="*.js" .

# Verify tool error logging pattern
grep -r "console.error.*Tool error" --include="*.ts" --include="*.js" .

# Verify capability declarations with tools support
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
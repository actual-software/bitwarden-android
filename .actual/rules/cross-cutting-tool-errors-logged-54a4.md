# Adopt Model Context Protocol SDK for Android Device Integration: Tool Errors Logged

These rules are ALWAYS ACTIVE for all Android device integration implementations using the Model Context Protocol SDK, particularly MCP server implementations, tool registration patterns, and error handling in stdio-based communication channels.

### Rules

- **R-MCP-001** MUST: Tool errors MUST be logged using console.error with tool name and error message context.

### Verify

```bash
# Verify SDK imports are present
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .

# Verify stdio transport is imported
grep -r "@modelcontextprotocol/sdk/server/stdio.js" --include="*.ts" --include="*.js" .

# Verify console.error logging for tool errors
grep -r "console.error.*Tool error" --include="*.ts" --include="*.js" .

# Verify capabilities with tools support
grep -r "capabilities.*tools" --include="*.ts" --include="*.js" .
```

**Accept when:**
- All MCP server implementations import SDK modules from @modelcontextprotocol/sdk/server/index.js and stdio.js
- Server initialization includes capability declarations with tools support
- Tool error handling uses console.error with contextual information (tool name and error message)
- Type definitions from @modelcontextprotocol/sdk/types.js are used for protocol message typing

<enforcement>
Clause R-MCP-001 verification is mandatory. Claude Code MUST NOT skip or defer verification of tool error logging patterns. CI pipeline MUST fail if SDK imports are missing or incorrect. Code review MUST block merge if error handling does not follow console.error patterns.
</enforcement>
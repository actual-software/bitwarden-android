# Adopt Model Context Protocol SDK for Android Device Integration: Fatal Errors Logged

These rules are ALWAYS ACTIVE for all Android device MCP server implementations using the Model Context Protocol SDK for stdio-based transport and tool registration.

### Rules

- **R-MCP-001** MUST: Fatal errors MUST be logged using console.error with 'Fatal error:' prefix

### Verify

```bash
# Verify SDK imports are present
grep -r "@modelcontextprotocol/sdk/server/index.js" --include="*.ts" --include="*.js" .

# Verify stdio transport import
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
- Fatal errors are logged with 'Fatal error:' prefix using console.error

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. Static analysis scanning, code review verification, and automated testing are mandatory before merge.
</enforcement>
# Adopt Async Handler Pattern for Tool Operations: Handler Functions Not

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all handler functions that serve as entry points for tool invocation and coordinate asynchronous I/O operations.

### Rules

- **R-ASYNC-001** MUST: Handler functions MUST NOT block the Node.js event loop with synchronous I/O operations.

### Verify

```bash
# Count async handler function exports
grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count await statements for adb operations
grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count Zod validation schemas
grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l
```

**Accept when:**
- All tool files in src/tools/ export at least one async handler function
- All handlers that call adb operations use await for process coordination
- All tool modules define Zod validation schemas for input parameters

<enforcement>
Claude Code MUST NOT skip or defer verification. All tool handler functions must be inspected for blocking I/O operations, and violations must be flagged during code review.
</enforcement>
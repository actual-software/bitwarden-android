# Adopt Async Handler Pattern for Tool Operations: Handler Functions Coordinate

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all handler functions that coordinate asynchronous operations including validation, adb process execution, and file system I/O.

### Rules

- **R-HANDLER-001** MUST: Handler functions MUST coordinate asynchronous operations including validation, adb process execution, and file system I/O using async/await patterns.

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
Clause Code MUST NOT skip or defer verification. All tool implementations must be reviewed for compliance with the async handler pattern before merge.
</enforcement>
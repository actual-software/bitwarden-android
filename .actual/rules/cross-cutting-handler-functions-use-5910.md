# Adopt Async Handler Pattern for Tool Operations: Handler Functions Use

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all handler functions that coordinate asynchronous I/O operations with external processes and file systems.

### Rules

- **R-HANDLER-001** SHOULD: Handler functions SHOULD use descriptive names that reflect the tool operation (e.g., capture, tapAt, findElementWithObstruction).
- **R-HANDLER-002** MUST: All tool handler functions that perform I/O operations MUST be declared as async functions.
- **R-HANDLER-003** MUST: All adb process calls within handlers MUST be awaited to prevent event loop blocking.
- **R-HANDLER-004** MUST: All tool modules MUST define Zod validation schemas for input parameters at module level.
- **R-HANDLER-005** MUST: All async handlers MUST include try-catch blocks with meaningful error messages that include operation context.
- **R-HANDLER-006** SHOULD: Validation SHOULD occur before entering async handler logic to enable early input rejection.

### Verify

```bash
# Count async handler function exports
grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count await statements for adb operations
grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count Zod validation schema definitions
grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l
```

**Accept when:**
- All tool files in src/tools/ export at least one async handler function
- All handlers that call adb operations use await for process coordination
- All tool modules define Zod validation schemas for input parameters
- All async handlers include try-catch blocks with contextual error messages
- Handler function names are descriptive and reflect their tool operation

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for tool handler implementations in the android-device-server project.
</enforcement>
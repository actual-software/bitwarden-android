# Adopt Async Handler Pattern for Tool Operations: Input Validation Zod

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all handler functions that coordinate asynchronous operations including adb process execution, file system I/O, and input validation.

### Rules

- **R-ASYNC-001** MUST: Input validation using Zod schemas MUST occur before handler execution begins.
- **R-ASYNC-002** MUST: All tool handler functions that perform I/O operations MUST be declared as async functions.
- **R-ASYNC-003** MUST: All adb operations and file system operations within handlers MUST be awaited to prevent event loop blocking.
- **R-ASYNC-004** MUST: All async handlers MUST include try-catch blocks with meaningful error messages that include operation context.
- **R-ASYNC-005** SHOULD: Zod validation schemas SHOULD be defined at module level and reused across handler invocations.
- **R-ASYNC-006** SHOULD: Long-running adb operations SHOULD implement timeouts to prevent indefinite promise accumulation.

### Verify

```bash
# Count async handler exports in tool implementations
grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l

# Verify adb operations are awaited
grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l

# Verify Zod validation schemas are defined
grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l
```

**Accept when:**
- All tool files in src/tools/ export at least one async handler function
- All handlers that call adb operations use await for process coordination
- All tool modules define Zod validation schemas for input parameters
- All async handlers include try-catch blocks with contextual error messages
- Input validation occurs before handler logic execution begins

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All tool implementations MUST be reviewed against R-ASYNC-001 through R-ASYNC-006 before acceptance.
</enforcement>
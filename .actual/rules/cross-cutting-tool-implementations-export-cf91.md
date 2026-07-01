# Adopt Async Handler Pattern for Tool Operations: Tool Implementations Export

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all files in `src/tools/` that export handler functions for tool operations.

### Rules

- **R-ASYNC-001** MUST: Tool implementations MUST export an async handler function as the primary entry point for tool operations.

### Verify

```bash
# Count async handler exports in tool implementations
grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l

# Verify adb operations use await for process coordination
grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l

# Verify Zod validation schemas are defined
grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l
```

**Accept when:**
- All tool files in `src/tools/` export at least one async handler function
- All handlers that call adb operations use `await` for process coordination
- All tool modules define Zod validation schemas for input parameters

<enforcement>
Clause Code MUST NOT skip or defer verification. All tool implementations must be reviewed for compliance with R-ASYNC-001 before merge.
</enforcement>
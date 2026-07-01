# Adopt Async Handler Pattern for Tool Operations: Tool Modules Separate

These rules are ALWAYS ACTIVE for all tool implementations in the android-device-server MCP service, specifically all files in `src/tools/` that export handler functions for tool operations.

### Rules

- **R-ASYNC-001** SHOULD: Tool modules SHOULD separate validation schemas from handler implementation for clarity and reusability.

### Verify

```bash
# Count async handler function exports
grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count await calls on adb operations
grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l

# Count Zod validation schema definitions
grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l
```

**Accept when:**
- All tool files in `src/tools/` export at least one async handler function
- All handlers that call adb operations use `await` for process coordination
- All tool modules define Zod validation schemas for input parameters

<enforcement>
Clause Code MUST NOT skip or defer verification. All tool implementations must follow the async handler pattern with separated validation schemas before merge.
</enforcement>
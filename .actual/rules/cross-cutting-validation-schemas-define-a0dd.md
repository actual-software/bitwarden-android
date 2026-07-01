# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Validation Schemas Define

These rules are ALWAYS ACTIVE for all tool handlers in android-device-server, XML parsing operations, GitHub automation scripts, public API contracts, and command-line argument parsing that process external inputs.

### Rules

- **R-VAL-001** SHOULD: Validation schemas SHOULD define default values for optional parameters (e.g., .default(true), .default(2)) to ensure predictable behavior.
- **R-VAL-002** MUST: All tool handlers in android-device-server (capture.ts, tap-at.ts) MUST define zod schemas with explicit type constraints before processing inputs.
- **R-VAL-003** MUST: XML parsing operations MUST use fast-xml-parser with error handling for malformed input to prevent injection attacks and malformed data propagation.
- **R-VAL-004** MUST: JSON configuration loading in GitHub automation scripts MUST include exception handling and validation of required fields before accessing.
- **R-VAL-005** MUST: Public API contracts exposed through ToolDefinition interfaces MUST include input validation schemas at API boundaries.
- **R-VAL-006** MUST: Validation errors MUST be sanitized to prevent information disclosure vulnerabilities; detailed errors logged internally, generic messages returned to users.
- **R-VAL-007** SHOULD: Complex nested schemas SHOULD be profiled for performance impact on high-frequency API endpoints and optimized or cached as needed.
- **R-VAL-008** MUST: Validation behavior across TypeScript (zod) and Python (json.load) MUST be verified equivalent through integration tests.

### Verify

```bash
# Count zod schema definitions in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Count fast-xml-parser usage in parsers
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Count json.load usage in GitHub scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation test suite
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML
- Error sanitization layer maps validation errors to generic user-facing messages while logging detailed errors internally
- Integration tests verify equivalent validation behavior across TypeScript and Python language boundaries

<enforcement>
Clause Code MUST NOT skip or defer verification. All pull requests introducing new API endpoints or tool handlers without input validation schemas are blocked in code review. Runtime validation errors must be logged with request context for security monitoring.
</enforcement>
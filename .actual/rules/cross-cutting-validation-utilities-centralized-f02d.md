# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Validation Utilities Centralized

These rules are ALWAYS ACTIVE for all TypeScript tool handlers, XML parsing operations, Python GitHub automation scripts, and public API endpoints that process external inputs including XML hierarchies, tool parameters, JSON configuration files, and command-line arguments.

### Rules

- **R-VAL-001** SHOULD: Validation utilities SHOULD be centralized in dedicated modules (e.g., utils/validation.ts) and reused across tool implementations.
- **R-VAL-002** MUST: All tool handlers in android-device-server (capture.ts, tap-at.ts) MUST define zod schemas with explicit type constraints for all required and optional parameters before processing inputs.
- **R-VAL-003** MUST: XML parsing operations for UI hierarchy extraction MUST use fast-xml-parser with appropriate error handling for malformed input and attribute handling based on UI hierarchy requirements.
- **R-VAL-004** MUST: GitHub automation scripts processing PR metadata and JSON configs MUST wrap json.load() calls in try-except blocks and validate required fields exist before accessing to prevent KeyError exceptions.
- **R-VAL-005** MUST: Public API contracts exposed through ToolDefinition interfaces MUST include input validation at API boundaries using centralized validation utilities.
- **R-VAL-006** MUST: Command-line argument parsing using argparse MUST validate inputs against defined schemas before processing.
- **R-VAL-007** SHOULD: Validation error messages SHOULD be sanitized to prevent information disclosure vulnerabilities, mapping validation errors to generic user-facing messages while logging detailed errors internally.
- **R-VAL-008** MAY: Internal function parameters with compile-time type guarantees MAY be exempted from schema validation when type safety is guaranteed by TypeScript's type system.

### Verify

```bash
# Count zod schema definitions in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Count fast-xml-parser usage in parsers
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Count json.load() calls in GitHub scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation tests
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML
- Error sanitization layer maps validation errors to generic user-facing messages
- Integration tests verify validation error responses for invalid inputs across all public APIs

<enforcement>
Clause Code MUST NOT skip or defer verification. All new API endpoints and tool handlers require zod schema definitions. Pull requests introducing external input processing without input validation schemas are blocked in code review. Quarterly security audits identify unvalidated input paths and create remediation tickets.
</enforcement>
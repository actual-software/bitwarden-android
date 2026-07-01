# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Json Configuration Files

These rules are ALWAYS ACTIVE for all JSON configuration file processing, XML parsing operations, tool handlers in android-device-server, and GitHub automation scripts that accept external inputs.

### Rules

- **R-JSON-001** MUST: JSON configuration files MUST be validated using json.load() with exception handling to catch malformed data before processing.
- **R-JSON-002** MUST: All tool handlers in android-device-server (capture.ts, tap-at.ts) MUST define zod schemas with explicit type constraints for all required and optional parameters before processing inputs.
- **R-JSON-003** MUST: XML parsing operations MUST use fast-xml-parser with error handling configured for attribute handling and text node parsing based on UI hierarchy requirements.
- **R-JSON-004** MUST: GitHub automation scripts processing PR metadata and JSON configs MUST wrap json.load() calls in try-except blocks and validate required fields exist before accessing to prevent KeyError exceptions.
- **R-JSON-005** MUST: All public API contracts exposed through ToolDefinition interfaces MUST include input validation at API boundaries using the validateInput utility from utils/validation.ts.
- **R-JSON-006** SHOULD: Schema validation errors SHOULD be sanitized to map validation errors to generic user-facing messages while logging detailed errors internally to prevent information disclosure vulnerabilities.
- **R-JSON-007** SHOULD: Complex nested schemas with recursive validation SHOULD be profiled on critical paths and consider caching parsed schemas or implementing fast-path validation for common cases.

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
- No unvalidated external inputs are detected in TypeScript modules by static analysis
- Validation error responses are tested for all public APIs with invalid input scenarios

<enforcement>
Clause Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review approval. Pull requests introducing new API endpoints without input validation schemas MUST be blocked. Quarterly security audits MUST identify unvalidated input paths and create remediation tickets.
</enforcement>
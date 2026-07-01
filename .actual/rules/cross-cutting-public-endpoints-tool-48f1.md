# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Public Endpoints Tool

These rules are ALWAYS ACTIVE for all public API endpoints, tool handlers, XML parsing operations, and external input processing across TypeScript and Python modules in the android-device-server MCP components and GitHub automation scripts.

### Rules

- **R-VALIDATION-001** MUST: All public API endpoints and tool handlers MUST validate input parameters using zod schemas with explicit type constraints (z.number(), z.boolean(), z.string()) before processing.
- **R-VALIDATION-002** MUST: XML parsing operations MUST use fast-xml-parser with appropriate error handling configuration to prevent injection attacks and malformed data propagation.
- **R-VALIDATION-003** MUST: JSON configuration loading in Python modules MUST wrap json.load() calls in try-except blocks and validate required fields exist before accessing.
- **R-VALIDATION-004** MUST: Validation schemas MUST be defined adjacent to tool handler implementations using z.object() with explicit type constraints for all required and optional parameters.
- **R-VALIDATION-005** MUST: All validation errors MUST be sanitized to prevent information disclosure, mapping internal validation errors to generic user-facing messages while logging detailed errors internally.
- **R-VALIDATION-006** SHOULD: Use the validateInput utility from utils/validation.ts to apply schemas consistently across tool handlers, ensuring uniform error handling.
- **R-VALIDATION-007** SHOULD: Profile validation overhead on critical paths and consider caching parsed schemas or implementing fast-path validation for common cases on high-frequency API endpoints.

### Verify

```bash
# Count zod schema definitions in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Count fast-xml-parser usage in parsers
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Count json.load() calls in Python scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation test suite
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML
- Error responses for invalid inputs are consistent across all public APIs
- No unvalidated external inputs are detected in code review

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules. All public API endpoints and external input processing MUST comply with R-VALIDATION-001 through R-VALIDATION-007 before merge. Security team review is required for any exceptions.
</enforcement>
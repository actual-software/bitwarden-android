# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Xml Parsing Operations

These rules are ALWAYS ACTIVE for all XML parsing operations, tool handlers in android-device-server, GitHub automation scripts processing external inputs, and public API contracts exposed through ToolDefinition interfaces.

### Rules

- **R-XML-001** MUST: XML parsing operations MUST use fast-xml-parser with parser.parse() to validate structure before extracting UI hierarchy or element data.
- **R-XML-002** MUST: All tool handlers in android-device-server (capture.ts, tap-at.ts) MUST define zod schemas with explicit type constraints for all required and optional parameters before processing inputs.
- **R-XML-003** MUST: JSON configuration loading in GitHub automation scripts MUST include exception handling and validation of required fields before accessing.
- **R-XML-004** SHOULD: Use the validateInput utility from utils/validation.ts to apply schemas consistently, ensuring uniform error handling across tool handlers.
- **R-XML-005** SHOULD: Configure fast-xml-parser with appropriate options for attribute handling and text node parsing based on UI hierarchy requirements.
- **R-XML-006** MAY: Implement error sanitization layer that maps validation errors to generic user-facing messages while logging detailed errors internally.

### Verify

```bash
# Count zod schema definitions in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Count fast-xml-parser usage in parsers
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Count json.load calls in GitHub scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation tests
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML
- No unvalidated external inputs are detected in TypeScript modules via static analysis
- Integration tests verify validation error responses for invalid inputs across all public APIs

<enforcement>
Clause Code MUST NOT skip or defer verification. All XML parsing operations and external input handling MUST conform to these rules before merge. Code review checklist MUST require zod schema definitions for new API endpoints. Pull requests introducing new API endpoints without input validation schemas are blocked. Security team review and approval is required for any API endpoint processing external input without schema validation.
</enforcement>
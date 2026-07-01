# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Additional Validation Constraints

These rules are ALWAYS ACTIVE for all tool handlers in android-device-server, XML parsing operations, GitHub automation scripts, public API contracts, and command-line argument parsing that process external inputs.

### Rules

- **R-VAL-001** MAY: Additional validation constraints MAY be applied for domain-specific requirements such as minimum wait times (z.number().min(0)) or path pattern matching.

### Verify

```bash
# Verify zod schema adoption in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Verify fast-xml-parser usage in XML parsing operations
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Verify json.load validation in GitHub automation scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation test suite
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints before processing inputs
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, missing optional fields, and malformed XML
- Domain-specific constraints (minimum values, pattern matching) are documented in schema definitions

<enforcement>
Clause Code MUST NOT skip or defer verification of input validation schemas. All external inputs processed by tool handlers, XML parsers, and GitHub automation scripts MUST be validated against defined schemas before use. Pull requests introducing new API endpoints or input processing without schema validation MUST be blocked in code review.
</enforcement>
# Adopt Schema-Based Input Validation with zod and fast-xml-parser: Numeric Inputs Representing

These rules are ALWAYS ACTIVE for all files matching the configured scope: tool handlers in android-device-server, XML parsing operations, GitHub automation scripts, public API contracts, and command-line argument parsing.

### Rules

- **R-VALIDATION-001** MUST: Numeric inputs representing coordinates or indices MUST be validated as non-negative integers using `z.number().int().nonnegative()` or equivalent constraints before processing.

### Verify

```bash
# Count zod schema definitions in tool handlers
grep -r "z\.object({" .claude/mcp/android-device-server/src/tools/ | wc -l

# Count fast-xml-parser usage in parsers
grep -r "parser\.parse(" .claude/mcp/android-device-server/src/parsers/ | wc -l

# Count json.load calls in GitHub scripts
grep -r "json\.load(" .github/scripts/ | wc -l

# Run validation test suite
npm test -- --testPathPattern=validation
```

**Accept when:**
- All tool handlers in android-device-server define zod schemas with explicit type constraints for numeric inputs before processing
- Numeric coordinate and index parameters use `z.number().int().nonnegative()` validation
- XML parsing operations use fast-xml-parser with error handling for malformed input
- JSON configuration loading includes exception handling and validation of required fields
- Validation tests pass for boundary cases including negative numbers, zero values, missing optional fields, and malformed XML
- No unvalidated numeric inputs representing coordinates or indices reach business logic

<enforcement>
Clause Code MUST NOT skip or defer verification of numeric input validation schemas. All pull requests introducing new API endpoints or tool handlers accepting numeric coordinates or indices MUST include zod schema definitions with non-negative integer constraints. Violations block code review approval.
</enforcement>
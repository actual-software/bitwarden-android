# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Tests Use Mock

These rules are ALWAYS ACTIVE for all custom kotlinx.serialization serializers, extension functions converting between domain models and SDK types, and JSON encoding/decoding at service and module boundaries.

### Rules

- **R-SER-001** MAY: Tests MAY use mock factory functions (e.g., createMockPolicy) to generate test data consistently.
- **R-SER-002** MUST: All custom serializers have corresponding test classes with @Test methods.
- **R-SER-003** MUST: Serialization tests use buildJsonObject and assertEquals to verify exact JSON structure.
- **R-SER-004** MUST: Tests for versioned schemas validate type discriminator field values.
- **R-SER-005** MUST: Extension function tests cover empty input and multi-item conversion cases.
- **R-SER-006** SHOULD: Use JSON comparison that ignores property order to avoid brittle tests on benign formatting changes.
- **R-SER-007** SHOULD: Extract mock factory functions to shared test utilities for reuse across test classes.

### Verify

```bash
# Count serializer test classes
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject with assertEquals patterns
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find serialization test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'

# Verify type discriminator validation in versioned schema tests
grep -r 'type.*discriminator\|discriminator.*field' app/src/test/kotlin --include='*Test.kt'

# Check for edge case coverage in extension function tests
grep -r 'emptyList\|empty.*input\|multi.*item' app/src/test/kotlin --include='*ExtensionsTest.kt'
```

**Accept when:**
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases
- Mock factory functions are extracted to shared test utilities for reuse
- Test coverage reporting shows serialization packages are adequately tested

<enforcement>
Claude Code MUST NOT skip or defer verification. All custom serializers crossing service boundaries MUST have corresponding unit tests validating exact JSON structure including type discriminators. Pull requests adding serializers without tests MUST be blocked in code review.
</enforcement>
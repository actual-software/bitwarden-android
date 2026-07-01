# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Extension Functions That

These rules are ALWAYS ACTIVE for all custom kotlinx.serialization serializers, extension functions converting between domain models and SDK types, and JSON encoding/decoding at service and module boundaries.

### Rules

- **R-SER-001** SHOULD: Extension functions that convert domain models to SDK types (e.g., toSdkPolicyViews) SHOULD have tests verifying empty input and multi-item conversion.
- **R-SER-002** MUST: All custom serializers MUST have corresponding test classes with @Test methods validating JSON structure.
- **R-SER-003** MUST: Serialization tests MUST use buildJsonObject and assertEquals to verify exact JSON structure including discriminator fields and property mappings.
- **R-SER-004** MUST: Tests for versioned schemas MUST validate type discriminator field values (e.g., 'v1', 'v2') in separate test methods per version.
- **R-SER-005** SHOULD: Mock factory functions (e.g., createMockPolicy) SHOULD be extracted to shared test utilities for reuse across test classes.

### Verify

```bash
# Count serializer test classes
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject with assertEquals patterns
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find serializer and extension test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'
```

**Accept when:**
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases
- Mock factory functions are centralized in shared test utilities

<enforcement>
Claude Code MUST NOT skip or defer verification of serialization test coverage and JSON structure validation. Pull requests adding serializers without tests MUST be blocked in code review.
</enforcement>
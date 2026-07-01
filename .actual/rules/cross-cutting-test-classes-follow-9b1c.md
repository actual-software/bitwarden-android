# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Test Classes Follow

These rules are ALWAYS ACTIVE for all custom kotlinx.serialization serializers, extension functions converting between domain models and SDK types, and JSON encoding/decoding at service and module boundaries.

### Rules

- **R-SERIAL-001** SHOULD: Test classes SHOULD follow naming convention `<TypeUnderTest>Test` for serializers and extension functions.
- **R-SERIAL-002** SHOULD: Serialization tests SHOULD use `buildJsonObject` and `assertEquals` to verify exact JSON structure including discriminator fields and property mappings.
- **R-SERIAL-003** SHOULD: Tests for versioned schemas SHOULD validate type discriminator field values (e.g., 'v1', 'v2') in separate test methods for each version.
- **R-SERIAL-004** SHOULD: Extension function tests SHOULD cover edge cases such as empty lists and multi-item collections.
- **R-SERIAL-005** SHOULD: Mock factory functions (e.g., `createMockPolicy`) SHOULD be extracted to shared test utilities for reuse across test classes.

### Verify

```bash
# Count @Test annotations in serializer test files
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject with assertEquals patterns in test files
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find serializer and extension test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'

# Verify test class naming convention matches <TypeUnderTest>Test pattern
find app/src/test/kotlin -name '*Test.kt' | xargs grep -l 'buildJsonObject' | xargs basename -a | grep -E '^[A-Z][a-zA-Z0-9]*Test\.kt$'
```

**Accept when:**
- All custom serializers have corresponding test classes with `@Test` methods following `<TypeUnderTest>Test` naming convention
- Serialization tests use `buildJsonObject` and `assertEquals` to verify JSON structure
- Tests for versioned schemas validate type discriminator field values in separate test methods
- Extension function tests cover empty input and multi-item conversion cases
- Mock factory functions are extracted to shared test utilities and reused across test classes

<enforcement>
Claude Code MUST NOT skip or defer verification of these serialization testing standards. All custom serializers and extension functions crossing service boundaries MUST have corresponding test classes validating JSON contracts and type discriminators.
</enforcement>
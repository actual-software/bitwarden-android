# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: When Type Discriminators

These rules are ALWAYS ACTIVE for custom kotlinx.serialization serializers for domain models, extension functions converting between domain models and SDK types, JSON encoding/decoding at service and module boundaries, and versioned serialization formats using type discriminators.

### Rules

- **R-SERIAL-001** MUST: When using type discriminators for versioned schemas, tests MUST verify the discriminator field value for each version.

### Verify

```bash
# Count @Test methods in serializer test files
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject + assertEquals patterns in serialization tests
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'
```

**Accept when:**
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases

<enforcement>
Claude Code MUST NOT skip or defer verification of type discriminator field values in serialization tests.
</enforcement>
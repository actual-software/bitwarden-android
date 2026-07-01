# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Custom Kotlinx Serialization

These rules are ALWAYS ACTIVE for all custom kotlinx.serialization serializers, extension functions converting between domain models and SDK types, and JSON encoding/decoding at service and module boundaries.

### Rules

- **R-KSER-001** MUST: All custom kotlinx.serialization serializers MUST have corresponding test classes that verify JSON encoding produces expected structure.
- **R-KSER-002** MUST: Serialization tests MUST use buildJsonObject and assertEquals to verify exact JSON structure including discriminator fields and property mappings.
- **R-KSER-003** MUST: Tests for versioned schemas MUST validate type discriminator field values in separate test methods for each version.
- **R-KSER-004** MUST: Extension function tests (e.g., toSdkPolicyViews) MUST cover edge cases including empty lists and multi-item conversion scenarios.
- **R-KSER-005** SHOULD: Mock factory functions SHOULD be extracted to shared test utilities for reuse across test classes.
- **R-KSER-006** SHOULD: JSON comparison SHOULD ignore property order to avoid brittle tests breaking on benign formatting changes.

### Verify

```bash
# Count @Test methods in serializer test files
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject + assertEquals patterns in serialization tests
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find all serializer and extension test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'
```

**Accept when:**
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases
- Mock factory functions are centralized in shared test utilities where applicable

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests adding serializers without tests MUST be blocked in code review. Coverage reports MUST flag untested serialization code for remediation.
</enforcement>
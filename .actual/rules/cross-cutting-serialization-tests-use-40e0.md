# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Serialization Tests Use

These rules are ALWAYS ACTIVE for all custom kotlinx.serialization serializers, extension functions converting between domain models and SDK types, and JSON encoding/decoding at service and module boundaries.

### Rules

- **R-SER-001** MUST: Serialization tests MUST use buildJsonObject and assertEquals to verify exact JSON output including all properties.
- **R-SER-002** MUST: Tests for versioned schemas MUST validate type discriminator field values in separate test methods for each version.
- **R-SER-003** MUST: Extension function tests (e.g., toSdkPolicyViews) MUST cover edge cases including empty lists and multi-item conversion cases.
- **R-SER-004** MUST: All custom serializers MUST have corresponding test classes with @Test methods.
- **R-SER-005** SHOULD: Mock factory functions (e.g., createMockPolicy) SHOULD be extracted to shared test utilities for reuse across test classes.
- **R-SER-006** SHOULD: JSON comparison SHOULD ignore property order to avoid brittle tests breaking on benign formatting changes.

### Verify

```bash
# Count @Test methods in serializer test files
grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l

# Count buildJsonObject + assertEquals patterns in serialization tests
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l

# Find test files using kotlinx.serialization
find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'

# Verify type discriminator validation in versioned schema tests
grep -r 'discriminator\|v1\|v2' app/src/test/kotlin --include='*Test.kt' | grep -c 'assertEquals'
```

**Accept when:**
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases
- Mock factory functions are centralized in shared test utilities

<enforcement>
Claude Code MUST NOT skip or defer verification. Pull requests adding serializers without tests are blocked in code review. Coverage reports flag untested serialization code for remediation. Architecture review is required for serializers lacking discriminator validation.
</enforcement>
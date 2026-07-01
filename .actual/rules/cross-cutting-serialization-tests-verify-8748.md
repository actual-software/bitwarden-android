# Use JSON Builder DSL for Test Assertion Construction: Serialization Tests Verify

These rules are ALWAYS ACTIVE for all serialization test files in `app/src/test/kotlin` that verify JSON encoding of domain objects using kotlinx.serialization.

### Rules

- **R-SER-001** SHOULD: Serialization tests SHOULD verify type discriminator fields are present in versioned state objects.
- **R-SER-002** MUST: Use buildJsonObject DSL with put operations for constructing expected JSON structures in serialization test assertions.
- **R-SER-003** MUST: Import kotlinx.serialization.json.buildJsonObject and kotlinx.serialization.json.put in test files using this pattern.
- **R-SER-004** SHOULD: Structure buildJsonObject blocks with one put call per line for readability, matching the expected JSON key order.
- **R-SER-005** SHOULD: For versioned state objects, verify the type discriminator field first in the buildJsonObject block.
- **R-SER-006** MUST: Use assertEquals with buildJsonObject as the expected value and json.encodeToJsonElement as the actual value for serialization tests.
- **R-SER-007** MUST NOT: Use raw JSON strings in assertEquals calls for serialization verification.

### Verify

```bash
# Count buildJsonObject usage in test files
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | wc -l

# Verify imports are present
grep -r 'import kotlinx.serialization.json.buildJsonObject' app/src/test/kotlin --include='*Test.kt'

# Run serialization and extensions tests
./gradlew test --tests '*SerializerTest' --tests '*ExtensionsTest'

# Check for raw JSON strings in test assertions (should return no results)
grep -r 'assertEquals.*"\{' app/src/test/kotlin --include='*Test.kt'
```

**Accept when:**
- All serialization test files use buildJsonObject DSL for expected JSON construction
- No raw JSON strings are used in assertEquals calls for serialization verification
- Test suite passes with buildJsonObject assertions matching json.encodeToJsonElement output
- Type discriminator fields are verified first in buildJsonObject blocks for versioned state objects
- All serialization test files have proper imports for buildJsonObject and put functions

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All serialization tests MUST conform to the buildJsonObject DSL pattern before acceptance.
</enforcement>
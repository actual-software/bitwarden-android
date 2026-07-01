# Use JSON Builder DSL for Test Assertion Construction: Tests Use Buildjsonobject

These rules are ALWAYS ACTIVE for all test files in `app/src/test/kotlin/` that verify JSON serialization behavior using kotlinx.serialization.

### Rules

- **R-TEST-JSON-001** MAY: Tests MAY use buildJsonObject for constructing complex nested JSON structures when testing deep object hierarchies.
- **R-TEST-JSON-002** SHOULD: Import kotlinx.serialization.json.buildJsonObject and kotlinx.serialization.json.put in test files using this pattern.
- **R-TEST-JSON-003** SHOULD: Structure buildJsonObject blocks with one put call per line for readability, matching the expected JSON key order.
- **R-TEST-JSON-004** SHOULD: For versioned state objects, always verify the type discriminator field first in the buildJsonObject block.
- **R-TEST-JSON-005** SHOULD: Use assertEquals with buildJsonObject as the expected value and json.encodeToJsonElement as the actual value for serialization tests.

### Verify

```bash
# Count buildJsonObject usage in test files
grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | wc -l

# Verify imports are present
grep -r 'import kotlinx.serialization.json.buildJsonObject' app/src/test/kotlin --include='*Test.kt'

# Run serialization and extensions tests
./gradlew test --tests '*SerializerTest' --tests '*ExtensionsTest'
```

**Accept when:**
- All serialization test files use buildJsonObject DSL for expected JSON construction
- No raw JSON strings are used in assertEquals calls for serialization verification
- Test suite passes with buildJsonObject assertions matching json.encodeToJsonElement output
- Type discriminator fields are verified first in versioned state object tests
- buildJsonObject blocks follow consistent formatting with one put call per line

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules during test file review. Serialization tests MUST use buildJsonObject DSL for JSON structure assertions. Violations MUST be flagged in code review with examples of correct pattern usage.
</enforcement>
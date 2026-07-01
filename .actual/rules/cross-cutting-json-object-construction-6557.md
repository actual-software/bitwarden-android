# Use JSON Builder DSL for Test Assertion Construction: Json Object Construction

These rules are ALWAYS ACTIVE for all test files using kotlinx.serialization for JSON encoding/decoding verification.

### Rules

- **R-JSON-001** MUST: JSON object construction in tests MUST use the `put` function to add key-value pairs within `buildJsonObject` blocks.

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
- All serialization test files use `buildJsonObject` DSL for expected JSON construction
- No raw JSON strings are used in `assertEquals` calls for serialization verification
- Test suite passes with `buildJsonObject` assertions matching `json.encodeToJsonElement` output
- Type discriminator fields are verified first in `buildJsonObject` blocks for versioned state objects

<enforcement>
Claude Code MUST NOT skip or defer verification of R-JSON-001. All test assertions for JSON serialization MUST use the buildJsonObject DSL pattern with put operations.
</enforcement>
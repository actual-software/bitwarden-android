# Use JSON Builder DSL for Test Assertion Construction: Test Methods Verifying

These rules are ALWAYS ACTIVE for all test files verifying JSON serialization using kotlinx.serialization.

### Rules

- **R-JSON-001** SHOULD: Test methods verifying serialization SHOULD use assertEquals to compare buildJsonObject output with json.encodeToJsonElement results.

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
- Type discriminator fields are verified first in buildJsonObject blocks for versioned state objects

<enforcement>
Claude Code MUST NOT skip or defer verification of this rule during test method review.
</enforcement>
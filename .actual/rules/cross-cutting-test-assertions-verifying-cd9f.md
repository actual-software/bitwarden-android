# Use JSON Builder DSL for Test Assertion Construction: Test Assertions Verifying

These rules are ALWAYS ACTIVE for all test files that verify JSON serialization output using kotlinx.serialization.

### Rules

- **R-TEST-ASSERT-001** MUST: Test assertions verifying JSON serialization output MUST use buildJsonObject DSL to construct expected JSON structures.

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
- One put call per line is used for readability in buildJsonObject blocks

<enforcement>
Claude Code MUST NOT skip or defer verification of buildJsonObject DSL usage in serialization tests. Code review and CI pipeline validation are mandatory before accepting changes to test assertion patterns.
</enforcement>
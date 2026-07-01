# Use JSON Builder DSL for Test Assertion Construction: Test Methods Verifying

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Serialization tests require verification that domain objects correctly encode to JSON with specific structure and type discriminators
- The codebase uses kotlinx.serialization for JSON encoding/decoding with custom serializers for versioned state objects
- Test assertions need to compare expected JSON structure against actual serializer output without string-based comparison fragility
- The buildJsonObject DSL with put operations provides type-safe construction of expected JSON structures for assertion matching

## Problem Statement

Test assertions for JSON serialization require a reliable method to construct expected JSON structures that can be compared against actual serializer output. String-based JSON comparison is fragile and difficult to maintain, while manual JsonObject construction is verbose and error-prone. A standardized approach is needed to build expected JSON structures in tests that is both readable and type-safe.

## Decision

1. SHOULD: Test methods verifying serialization SHOULD use assertEquals to compare buildJsonObject output with json.encodeToJsonElement results

## Policy Block

- SHOULD Test methods verifying serialization SHOULD use assertEquals to compare buildJsonObject output with json.encodeToJsonElement results

## Rationale

- The pattern appears in 2 test files with 91.70% confidence, both using buildJsonObject with put operations for JSON assertion construction
- WrappedAccountCryptographicStateSerializerTest demonstrates the pattern for versioned state objects (V1, V2) with type discriminators
- VaultSdkPolicyExtensionsTest shows the pattern applied to SDK policy conversion testing with empty list and multi-item list scenarios
- The kotlinx.serialization.json.buildJsonObject and kotlinx.serialization.json.put functions provide the DSL foundation for this testing approach

## Consequences

Positive:
- Type-safe JSON construction in tests reduces runtime errors from malformed JSON strings
- DSL syntax improves test readability by making JSON structure explicit and self-documenting
- Refactoring serialization logic becomes safer as tests clearly express expected structure
- IDE support for DSL provides autocomplete and type checking during test development

Negative:
- Developers must learn kotlinx.serialization DSL syntax in addition to standard assertion libraries
- Verbose buildJsonObject blocks may increase test code size compared to raw JSON strings
- Pattern creates coupling to kotlinx.serialization library for test infrastructure
- Complex nested JSON structures may become difficult to read despite DSL benefits

## Alternatives

- Use raw JSON strings with Json.parseToJsonElement for expected values (rejected)
  Rejected because: String-based JSON is fragile, lacks type safety, and requires manual escaping of special characters
  When valid: Acceptable for simple one-off tests where JSON structure is trivial and unlikely to change
- Construct JsonObject instances directly using JsonObject constructor (rejected)
  Rejected because: Direct constructor usage is verbose and less readable than DSL syntax, reducing test maintainability
  When valid: Valid when buildJsonObject DSL is unavailable or when programmatic construction is required
- Use snapshot testing to capture serialized JSON output (deferred)
  Rejected because: Not rejected but deferred; snapshot testing complements rather than replaces structural assertions
  When valid: Useful for regression testing of large JSON structures where exact structure verification is needed

## Risks

- DSL syntax changes in kotlinx.serialization updates could break existing tests
  Mitigation: Pin kotlinx.serialization version and review release notes before upgrades; maintain test suite coverage
  Owner: engineering team
- Overuse of buildJsonObject for simple assertions may reduce test clarity
  Mitigation: Establish guidelines for when DSL is appropriate versus simpler assertion methods; code review enforcement
  Owner: engineering team
- New team members unfamiliar with kotlinx.serialization DSL may write inconsistent tests
  Mitigation: Document pattern in testing guidelines; provide examples in test templates; conduct code review training
  Owner: engineering team

## Implementation Notes

- Import kotlinx.serialization.json.buildJsonObject and kotlinx.serialization.json.put in test files using this pattern
- Structure buildJsonObject blocks with one put call per line for readability, matching the expected JSON key order
- For versioned state objects, always verify the type discriminator field first in the buildJsonObject block
- Use assertEquals with buildJsonObject as the expected value and json.encodeToJsonElement as the actual value for serialization tests

## Continuation Context


Verify commands:
- grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | wc -l
- grep -r 'import kotlinx.serialization.json.buildJsonObject' app/src/test/kotlin --include='*Test.kt'
- ./gradlew test --tests '*SerializerTest' --tests '*ExtensionsTest'

Accept when:
- All serialization test files use buildJsonObject DSL for expected JSON construction
- No raw JSON strings are used in assertEquals calls for serialization verification
- Test suite passes with buildJsonObject assertions matching json.encodeToJsonElement output

## Enforcement

- Verified by: Code review checklist requiring buildJsonObject usage in serialization tests
- Verified by: Static analysis or linting rules detecting raw JSON strings in test assertions
- Verified by: CI pipeline test execution validating serialization test coverage
- Violation handling: Code review feedback requesting refactoring to buildJsonObject DSL
- Violation handling: Pull request comments with examples of correct pattern usage
- Violation handling: Test failures flagged for investigation if serialization assertions use non-standard approaches
- Exception process: Document rationale in test comments when alternative assertion method is necessary
- Exception process: Obtain approval from tech lead for exceptions in complex or legacy test scenarios
- Exception process: Track exceptions in testing guidelines document with justification and review date
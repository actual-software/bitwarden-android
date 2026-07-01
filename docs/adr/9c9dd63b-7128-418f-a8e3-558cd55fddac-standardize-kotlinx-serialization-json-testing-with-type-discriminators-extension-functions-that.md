# Standardize Kotlinx Serialization JSON Testing with Type Discriminators: Extension Functions That

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Serialization tests validate JSON encoding/decoding behavior at service boundaries where data crosses module or API boundaries
- The codebase uses kotlinx.serialization for JSON serialization with custom serializers for domain models like WrappedAccountCryptographicState
- Type discriminators (e.g., 'v1', 'v2') enable versioned serialization formats to support backward compatibility and schema evolution
- Tests use buildJsonObject and assertEquals to verify exact JSON structure including discriminator fields and property mappings
- The pattern appears in cryptographic state serialization and policy view conversion, indicating cross-cutting serialization concerns

## Problem Statement

Service boundaries require reliable serialization contracts that can evolve over time without breaking existing clients. Without standardized testing of JSON serialization including type discriminators and property mappings, schema changes may introduce silent data corruption or deserialization failures at runtime.

## Decision

1. SHOULD: Extension functions that convert domain models to SDK types (e.g., toSdkPolicyViews) SHOULD have tests verifying empty input and multi-item conversion

## Policy Block

- SHOULD Extension functions that convert domain models to SDK types (e.g., toSdkPolicyViews) SHOULD have tests verifying empty input and multi-item conversion

In scope:
- Custom kotlinx.serialization serializers for domain models
- Extension functions converting between domain models and SDK types
- JSON encoding/decoding at service and module boundaries
- Versioned serialization formats using type discriminators

Out of scope:
- Internal data transformations that do not cross serialization boundaries
- Third-party library serializers without custom logic
- Binary serialization formats
- Database entity mappings

## Rationale

- The evidence shows consistent use of kotlinx.serialization.json.buildJsonObject and assertEquals patterns across serialization tests, indicating an established testing approach
- Type discriminators ('v1', 'v2') in WrappedAccountCryptographicState tests demonstrate versioning requirements at cryptographic state boundaries
- Tests for toSdkPolicyViews extension function show validation of conversion logic between network models and SDK policy views
- The pattern appears in both data layer (cryptographic state) and vault repository (policy conversion), suggesting cross-cutting serialization concerns requiring standardized testing

## Consequences

Positive:
- Serialization contract changes are caught at test time rather than runtime, preventing data corruption
- Type discriminator validation ensures versioned schemas maintain backward compatibility
- Standardized test structure improves maintainability and makes serialization behavior explicit
- Extension function tests verify boundary conversions handle edge cases like empty lists

Negative:
- Additional test code increases maintenance burden when serialization formats change
- Exact JSON structure assertions are brittle and may require updates for cosmetic changes
- Test duplication across similar serializers may occur without shared test utilities
- Mock factory functions add indirection that may obscure actual test data

## Alternatives

- Use property-based testing to verify serialization round-trips without asserting exact JSON structure (rejected)
  Rejected because: Does not validate exact JSON contract including field names and discriminator values required for external API compatibility
  When valid: Internal serialization where only round-trip fidelity matters, not exact wire format
- Generate serialization tests automatically from schema definitions (deferred)
  Rejected because: Requires additional tooling and schema-first development approach not currently in place
  When valid: When adopting schema-first API design with OpenAPI or JSON Schema definitions
- Rely on integration tests to catch serialization issues (rejected)
  Rejected because: Integration tests are slower, less isolated, and provide poor feedback for serialization contract violations
  When valid: Never as sole verification; integration tests complement but do not replace unit-level serialization tests

## Risks

- Brittle tests that break on benign JSON formatting changes (e.g., property order)
  Mitigation: Use JSON comparison that ignores property order; consider semantic equality checks for non-critical formatting
  Owner: engineering team
- Test coverage gaps for deserialization paths and error handling
  Mitigation: Extend testing standard to include deserialization tests and malformed input handling
  Owner: engineering team
- Type discriminator values may conflict across different serializers
  Mitigation: Establish discriminator naming conventions and maintain registry of used discriminator values
  Owner: architecture team

## Implementation Notes

- Create test classes in src/test/kotlin mirroring the package structure of serializers under test
- Use @Test annotation and assertEquals with buildJsonObject for exact JSON structure validation
- For versioned schemas, create separate test methods for each version verifying the type discriminator field
- When testing extension functions like toSdkPolicyViews, include edge cases such as empty lists and multi-item collections
- Consider extracting mock factory functions (e.g., createMockPolicy) to shared test utilities for reuse across test classes

## Continuation Context


Verify commands:
- grep -r '@Test' app/src/test/kotlin --include='*SerializerTest.kt' | wc -l
- grep -r 'buildJsonObject' app/src/test/kotlin --include='*Test.kt' | grep 'assertEquals' | wc -l
- find app/src/test/kotlin -name '*SerializerTest.kt' -o -name '*ExtensionsTest.kt' | xargs grep -l 'kotlinx.serialization'

Accept when:
- All custom serializers have corresponding test classes with @Test methods
- Serialization tests use buildJsonObject and assertEquals to verify JSON structure
- Tests for versioned schemas validate type discriminator field values
- Extension function tests cover empty input and multi-item conversion cases

## Enforcement

- Verified by: Code review checklist requiring serialization tests for new serializers
- Verified by: CI pipeline test coverage reporting for serialization packages
- Verified by: Static analysis detecting serializers without corresponding test classes
- Violation handling: Pull requests adding serializers without tests are blocked in code review
- Violation handling: Coverage reports flag untested serialization code for remediation
- Violation handling: Architecture review required for serializers lacking discriminator validation
- Exception process: Exceptions require architecture team approval with documented justification
- Exception process: Temporary exceptions must include remediation plan and timeline
- Exception process: Exception requests must demonstrate why alternative testing approach provides equivalent contract validation
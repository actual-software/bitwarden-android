# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Intent Processing Logic

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- Three ViewModel implementations (CredentialProviderViewModel, AuthCallbackViewModel, AutofillCallbackViewModel) consistently use HiltViewModel annotation for dependency injection at public API boundaries handling Android Intent-based interactions
- All three ViewModels extend BaseViewModel and coordinate external API contracts through sealed action types (CredentialProviderAction, AuthCallbackAction) and data classes for Intent processing
- The pattern appears in ViewModels managing authentication flows, credential provider operations, and autofill callbacks, indicating a standardized approach to handling Android system integration points
- Dependencies injected include AuthRepository, BitwardenCredentialManager, and CredentialProviderRequestManager, suggesting a consistent architectural layer for external API coordination

## Problem Statement

Android ViewModels serving as public API boundaries for system integrations (credential providers, authentication callbacks, autofill) require consistent dependency injection to ensure testability, lifecycle management, and separation of concerns. Without a standardized DI approach, these critical integration points risk inconsistent initialization, difficult testing, and tight coupling to Android framework components.

## Decision

1. SHOULD: Intent processing logic SHOULD be coordinated through injected repository or manager components rather than directly in ViewModel

## Policy Block

- SHOULD Intent processing logic SHOULD be coordinated through injected repository or manager components rather than directly in ViewModel

In scope:
- Android ViewModels handling credential provider APIs
- ViewModels processing authentication callback Intents
- ViewModels coordinating autofill service interactions
- Any ViewModel serving as boundary between Android system services and application logic

Out of scope:
- Internal ViewModels not exposed to Android system APIs
- Fragment or Activity ViewModels handling only UI state
- Repository or manager layer components
- Non-Android platform integrations

Exceptions:
- EXC-001: Legacy ViewModels predating Hilt adoption that require gradual migration

## Rationale

- Evidence shows 100% consistency across three distinct public API boundary ViewModels (credential provider, auth callback, autofill), indicating an established architectural pattern with 91.70% confidence
- HiltViewModel annotation provides Android-aware dependency injection that respects ViewModel lifecycle and survives configuration changes, critical for Intent-based system integrations
- Sealed action types and data classes create type-safe contracts that prevent runtime errors at public API boundaries where external systems interact with application logic
- Injected repository and manager components enable testability by allowing mock implementations during unit testing of Intent processing logic

## Consequences

Positive:
- Consistent dependency injection pattern across all public API boundary ViewModels improves maintainability and reduces cognitive load
- HiltViewModel lifecycle management prevents memory leaks and ensures proper cleanup of resources during configuration changes
- Testability improves through constructor injection, enabling unit tests with mock repositories without Android framework dependencies
- Type-safe sealed action contracts prevent runtime errors from malformed Intent data at system integration boundaries

Negative:
- Introduces Hilt framework dependency for all public API ViewModels, increasing build complexity and annotation processing time
- Developers must understand Hilt scoping and lifecycle rules to correctly implement ViewModels at public API boundaries
- Migration of existing ViewModels to HiltViewModel pattern requires refactoring and testing effort
- Sealed action types increase boilerplate code compared to direct Intent parameter passing

## Alternatives

- Use manual ViewModel factory pattern with direct constructor injection (rejected)
  Rejected because: Manual factory pattern requires boilerplate for each ViewModel and does not integrate with Android lifecycle-aware components as seamlessly as Hilt
  When valid: In projects without Hilt or when minimizing annotation processing overhead is critical
- Use Dagger without Hilt for ViewModel injection (rejected)
  Rejected because: Dagger alone requires more boilerplate and manual component management compared to Hilt's Android-specific optimizations
  When valid: In projects with existing Dagger infrastructure where Hilt migration cost is prohibitive
- Use service locator pattern for dependency resolution in ViewModels (rejected)
  Rejected because: Service locator pattern hides dependencies, reduces testability, and creates runtime dependency resolution failures instead of compile-time errors
  When valid: Never recommended for new code; only acceptable in legacy codebases during gradual migration

## Risks

- Hilt annotation processing failures could break builds for all public API ViewModels simultaneously
  Mitigation: Maintain Hilt version compatibility matrix, use Gradle dependency locking, and implement CI build verification for annotation processing
  Owner: Engineering team
- Developers unfamiliar with Hilt may incorrectly scope dependencies, causing memory leaks or premature disposal
  Mitigation: Provide ViewModel dependency injection guidelines, code review checklist, and automated lint rules to detect incorrect scoping
  Owner: Architecture team
- Sealed action types may grow complex as public API contracts evolve, reducing maintainability
  Mitigation: Establish action type design guidelines limiting nesting depth, use composition over inheritance, and refactor when action hierarchies exceed three levels
  Owner: Engineering team

## Implementation Notes

- Annotate all public API boundary ViewModels with @HiltViewModel and ensure constructor parameters are annotated with @Inject
- Define sealed action types in companion objects or separate files to maintain clear contract boundaries between system APIs and application logic
- Use repository or manager layer components for Intent processing logic rather than embedding Android framework calls directly in ViewModel
- Implement unit tests for ViewModels using Hilt testing utilities (HiltAndroidTest) or manual constructor injection with mock dependencies

## Continuation Context


Verify commands:
- grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | grep -E '(CredentialProvider|AuthCallback|Autofill)' | wc -l
- grep -r 'sealed.*Action' app/src/main/kotlin --include='*ViewModel.kt' -A 2 | grep -E '(CredentialProviderAction|AuthCallbackAction)' | wc -l
- find app/src/main/kotlin -name '*ViewModel.kt' -exec grep -l 'BaseViewModel' {} \; | xargs grep -l '@HiltViewModel' | wc -l

Accept when:
- All ViewModels handling Intent-based public API interactions contain @HiltViewModel annotation
- Each public API ViewModel defines sealed action types for type-safe contract enforcement
- All public API ViewModels extend BaseViewModel and inject dependencies through constructor parameters

## Enforcement

- Verified by: Code review checklist requiring HiltViewModel annotation for all public API boundary ViewModels
- Verified by: Custom lint rule detecting ViewModels with Intent parameters lacking @HiltViewModel annotation
- Verified by: CI pipeline verification step running grep commands to validate pattern compliance
- Violation handling: CI build fails if public API ViewModels lack @HiltViewModel annotation
- Violation handling: Code review blocks merge if sealed action types are not used for Intent-based contracts
- Violation handling: Architecture team notified of violations for pattern compliance tracking
- Exception process: Submit exception request to architecture team with justification and migration timeline
- Exception process: Document exception in ADR exceptions registry with approval date and review schedule
- Exception process: Re-evaluate exception quarterly to assess migration feasibility
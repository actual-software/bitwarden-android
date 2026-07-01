# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Dialog Loading States

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is always active for all Android ViewModel implementations in the codebase.

## Context

- The codebase uses Hilt dependency injection framework with Android ViewModels to manage UI state across configuration changes and lifecycle events
- State management requires thread-safe, immutable updates to UI state objects that are observed by composable UI components
- ViewModels coordinate between domain services and UI layers, requiring a consistent pattern for state mutations that preserves immutability
- The pattern uses SavedStateHandle for state restoration and viewModelScope for coroutine lifecycle management tied to ViewModel lifecycle
- Three ViewModels (MasterPasswordHintViewModel, MainViewModel, EnvironmentViewModel) demonstrate consistent use of mutableStateFlow.update with copy operations for state transitions

## Problem Statement

Android ViewModels require a consistent, thread-safe mechanism to update UI state in response to user actions and asynchronous operations while maintaining immutability guarantees, supporting state restoration across process death, and enabling reactive UI updates through observable state flows.

## Decision

1. SHOULD: Dialog and loading states SHOULD be modeled as sealed classes within the state object to enable exhaustive when expressions

## Policy Block

- SHOULD Dialog and loading states SHOULD be modeled as sealed classes within the state object to enable exhaustive when expressions

In scope:
- All Android ViewModel classes in the app module
- UI state management for authentication flows (MasterPasswordHintViewModel, EnvironmentViewModel)
- Application-level state coordination (MainViewModel)
- State objects representing dialog states, loading states, and error states
- Coroutine-based asynchronous operations within ViewModels

Out of scope:
- Repository layer state management
- Domain service implementations
- Compose UI components and their local state
- Non-Android platform code
- Background service state management

Exceptions:
- EXC-001: Legacy ViewModels being migrated from older state management patterns
- EXC-002: ViewModels managing purely ephemeral state that does not require restoration

## Rationale

- The pattern appears consistently across 3 ViewModels with 91.20% confidence, indicating established architectural convention
- MutableStateFlow.update provides atomic compare-and-swap semantics that prevent race conditions in concurrent state updates
- Immutable data classes with copy operations ensure state transitions are predictable and debuggable through state history
- Hilt integration reduces boilerplate and ensures ViewModels receive properly scoped dependencies without manual factory creation
- The pattern aligns with Android Architecture Components best practices and Kotlin coroutines flow APIs

## Consequences

Positive:
- Thread-safe state updates without explicit synchronization or locking mechanisms
- Predictable state transitions through immutable data structures and functional update patterns
- Automatic lifecycle management and coroutine cancellation through viewModelScope
- Simplified dependency injection and testing through Hilt framework integration
- State restoration across process death through Parcelable implementation and SavedStateHandle

Negative:
- Increased memory allocation from creating new state objects on every update operation
- Hilt annotation processing adds build-time overhead and generated code complexity
- Learning curve for developers unfamiliar with Kotlin Flow APIs and functional state update patterns
- Potential performance impact for high-frequency state updates due to copy operations on large state objects

## Alternatives

- Use LiveData with MutableLiveData for state management instead of StateFlow (rejected)
  Rejected because: LiveData is lifecycle-aware but lacks the composability and operator support of Kotlin Flow, and does not integrate as cleanly with coroutines
  When valid: Legacy codebases already heavily invested in LiveData where migration cost outweighs benefits
- Use manual dependency injection with ViewModel factories instead of Hilt (rejected)
  Rejected because: Manual factory creation increases boilerplate and error potential, while Hilt provides compile-time validation and scoping
  When valid: Small applications with minimal dependency graphs where Hilt overhead is not justified
- Use MVI architecture with sealed class actions and reducers for state updates (deferred)
  Rejected because: Not rejected; represents a more structured approach that could be layered on top of current pattern
  When valid: Complex ViewModels with many state transitions that would benefit from explicit action modeling and time-travel debugging

## Risks

- Performance degradation in ViewModels with large state objects or high-frequency updates due to repeated copy operations
  Mitigation: Profile state update performance in critical paths; consider breaking large state objects into smaller, independently updatable flows; use structural sharing libraries if needed
  Owner: Engineering team
- Inconsistent state update patterns if developers bypass mutableStateFlow.update and directly assign value property
  Mitigation: Enforce through code review guidelines and static analysis rules; provide linting rules to detect direct value assignments; document pattern in architecture guidelines
  Owner: Architecture team
- Hilt dependency injection failures at runtime due to missing bindings or scope mismatches
  Mitigation: Leverage Hilt compile-time validation; establish clear module organization conventions; provide troubleshooting documentation for common Hilt errors
  Owner: Platform team

## Implementation Notes

- Annotate ViewModel classes with @HiltViewModel and inject dependencies via @Inject constructor
- Define state as a Parcelable data class with all properties immutable (val); use sealed classes for variant states like dialogs
- Initialize MutableStateFlow with initial state, typically from SavedStateHandle or default values
- Use mutableStateFlow.update { it.copy(property = newValue) } for all state mutations to ensure atomicity
- Launch coroutines within viewModelScope for asynchronous operations; update state in response to results
- Expose state to UI as StateFlow using stateIn or asStateFlow to prevent external mutations
- Test ViewModels by collecting state flow emissions and asserting on state transitions

## Continuation Context


Verify commands:
- grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
- grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
- grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l
- grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

Accept when:
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management

## Enforcement

- Verified by: Code review checklist verification for new ViewModel implementations
- Verified by: Static analysis rules detecting direct MutableStateFlow value assignments
- Verified by: CI pipeline checks for @HiltViewModel annotation presence on ViewModel classes
- Verified by: Unit test coverage requirements for state transition logic
- Violation handling: CI build warnings for ViewModels missing @HiltViewModel annotation
- Violation handling: Code review rejection for state updates not using mutableStateFlow.update pattern
- Violation handling: Architecture review required for ViewModels with non-Parcelable state classes
- Violation handling: Refactoring tickets created for legacy ViewModels not following pattern
- Exception process: Document exception rationale in ADR exception log with EXC-ID reference
- Exception process: Obtain architecture team approval for deviations from core pattern
- Exception process: Add code comments explaining why standard pattern is not applicable
- Exception process: Schedule technical debt review for temporary exceptions with migration timeline
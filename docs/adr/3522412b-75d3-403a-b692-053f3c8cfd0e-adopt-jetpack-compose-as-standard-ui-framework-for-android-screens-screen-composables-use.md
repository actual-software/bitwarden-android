# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Screen Composables Use

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains multiple UI screens in the authentication feature module that require declarative UI composition with state management
- Android UI development has shifted from imperative XML-based layouts to declarative composition patterns for improved maintainability and testability
- The authentication flow includes complex screens (SetupUnlockScreen, ExpiredRegistrationLinkScreen, CompleteRegistrationHandler) that benefit from composable function decomposition
- The project structure indicates a Kotlin-first Android application requiring modern UI framework capabilities for layout composition and event handling

## Problem Statement

Android UI screens require a consistent framework for declarative composition, state management, and layout construction that supports modular screen development, type-safe component hierarchies, and integration with ViewModel architecture patterns across authentication and feature modules.

## Decision

1. MUST: Screen composables MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, fillMaxSize, fillMaxWidth) for layout structure

## Policy Block

- MUST Screen composables MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, fillMaxSize, fillMaxWidth) for layout structure

In scope:
- All UI screens in app/src/main/kotlin/com/x8bit/bitwarden/ui/ module hierarchy
- Authentication feature screens and handlers
- New screen implementations across all feature modules
- Layout composition and state management code

Out of scope:
- Legacy XML-based layouts if present for backward compatibility
- Non-UI Kotlin code (domain logic, data layer, repositories)
- Platform-specific native views that cannot be composed
- Third-party library UI components that do not support Compose integration

Exceptions:
- EXC-001: Integrating third-party Android Views that do not provide Compose wrappers
- EXC-002: Performance-critical rendering scenarios where Compose overhead is measured and unacceptable

## Rationale

- Pattern detection identified 3 files with 92.50% confidence using @Composable annotation and androidx.compose.* APIs, demonstrating established adoption in authentication screens
- Jetpack Compose provides type-safe, declarative UI composition that reduces boilerplate and improves testability compared to imperative View-based approaches
- The detected usage pattern shows consistent integration with ViewModel architecture (CompleteRegistrationViewModel) and action handling, indicating architectural alignment
- Compose's foundation and runtime libraries provide comprehensive layout, state management, and lifecycle integration capabilities required for modern Android UI development

## Consequences

Positive:
- Declarative UI composition reduces boilerplate code and improves screen implementation maintainability
- Type-safe composable functions enable compile-time verification of UI component hierarchies and parameter contracts
- Integration with androidx.compose.runtime provides built-in state management and recomposition optimization
- Modular composable functions improve testability through isolated component testing and preview capabilities

Negative:
- Requires team training and learning curve for developers unfamiliar with declarative composition patterns
- Increases APK size due to Compose runtime and foundation library dependencies
- May introduce performance overhead for complex UI hierarchies requiring recomposition optimization
- Limited interoperability with legacy XML-based layouts requires AndroidView wrappers for migration scenarios

## Alternatives

- Continue using XML-based layouts with View binding and imperative UI updates (rejected)
  Rejected because: XML layouts require more boilerplate, lack type safety, and provide inferior testability compared to Compose's declarative approach. Evidence shows the codebase has already adopted Compose for authentication screens.
  When valid: Only for maintaining existing legacy screens during gradual migration
- Adopt a hybrid approach mixing Compose and XML layouts per feature module (rejected)
  Rejected because: Hybrid approaches increase cognitive load, complicate navigation patterns, and create inconsistent UI implementation patterns across the codebase
  When valid: Temporarily during migration phase with clear timeline to full Compose adoption
- Use third-party declarative UI frameworks (Anko, Litho, Epoxy) (rejected)
  Rejected because: Third-party frameworks lack official Android support, have smaller ecosystems, and introduce additional dependency risk. Jetpack Compose is the official Android UI toolkit with long-term Google support.
  When valid: Not recommended given Compose's official status and ecosystem maturity

## Risks

- Performance degradation in complex UI hierarchies due to excessive recomposition or inefficient state management
  Mitigation: Implement recomposition profiling in development builds, use remember and derivedStateOf appropriately, and establish performance benchmarks for critical screens
  Owner: Android UI team
- Inconsistent Compose adoption patterns across feature modules leading to fragmented architecture
  Mitigation: Establish Compose coding standards, provide reusable composable component library, and conduct code reviews focused on composition patterns
  Owner: Architecture team
- Dependency version conflicts between Compose libraries and other androidx dependencies
  Mitigation: Use Compose BOM (Bill of Materials) for version alignment, maintain dependency update schedule, and test compatibility in CI pipeline
  Owner: Build and infrastructure team

## Implementation Notes

- Use androidx.compose.foundation.layout components (Column, Row, Box, Spacer) as primary layout primitives instead of ConstraintLayout unless complex positioning is required
- Separate screen composables (e.g., SetupUnlockScreen) from handler composables (e.g., CompleteRegistrationHandler) to maintain clear separation between UI composition and event handling logic
- Leverage androidx.compose.runtime.remember for state that should survive recomposition and androidx.compose.runtime.rememberSaveable for state that should survive configuration changes
- Integrate with ViewModel using androidx.lifecycle.viewmodel.compose.viewModel() and observe state using collectAsState() for reactive UI updates
- Use androidx.activity.compose.BackHandler for declarative back navigation handling within composable screens

## Continuation Context


Verify commands:
- grep -r '@Composable' app/src/main/kotlin/com/x8bit/bitwarden/ui/ --include='*.kt' | wc -l
- grep -r 'androidx.compose.foundation.layout' app/src/main/kotlin/ --include='*.kt' | grep -E '(Column|Row|Box|Spacer)' | wc -l
- find app/src/main/kotlin/com/x8bit/bitwarden/ui/ -name '*Screen.kt' -exec grep -L '@Composable' {} \;

Accept when:
- All screen files (*Screen.kt) in the ui/ module contain at least one @Composable function
- Layout composition uses androidx.compose.foundation.layout components rather than XML inflation
- No new XML layout files are created in feature modules covered by this ADR scope

## Enforcement

- Verified by: CI pipeline grep checks for @Composable annotation presence in *Screen.kt files
- Verified by: Code review checklist verification of Compose usage in new UI implementations
- Verified by: Static analysis rules detecting XML layout inflation in new feature modules
- Violation handling: CI build warnings for new screen files without @Composable annotations
- Violation handling: Code review rejection for XML-based layouts in new feature development
- Violation handling: Architecture review required for exception requests with documented justification
- Exception process: Submit exception request to architecture team with technical justification and evidence
- Exception process: Provide performance benchmarks or compatibility constraints requiring alternative approach
- Exception process: Document exception in ADR exceptions log with approval, timeline, and migration plan if applicable
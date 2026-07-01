# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Screen Level Implementations

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Activation

This ADR is active for all UI component development in the Android application codebase.

## Context

- The Android application uses Jetpack Compose as the declarative UI framework, requiring the @Composable annotation to mark functions that emit UI elements
- Three screen implementation files in the auth feature module (SetupUnlockScreen.kt, ExpiredRegistrationLinkScreen.kt, CompleteRegistrationHandler.kt) consistently use @Composable functions with androidx.compose.* foundation and runtime libraries
- The codebase demonstrates a pattern of composing UI hierarchies using androidx.compose.foundation.layout components (Column, Row, Spacer) and androidx.compose.runtime utilities (remember, Composable)
- The detection spans authentication-related UI screens, indicating organization-wide adoption of Compose for user-facing interface construction

## Problem Statement

Android UI development requires a consistent framework for declaring composable UI components that integrate with the Jetpack Compose runtime, ensuring proper recomposition behavior, state management, and layout composition across all screen implementations.

## Decision

1. MUST: Screen-level UI implementations MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, etc.) for layout composition

## Policy Block

- MUST Screen-level UI implementations MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, etc.) for layout composition

In scope:
- All Android UI screen implementations in app/src/main/kotlin UI packages
- Authentication feature module UI components
- Any function that directly or indirectly emits Compose UI elements
- Handler components that coordinate UI composition with ViewModels

Out of scope:
- ViewModel classes and business logic layers
- Data repository and network layer implementations
- Utility functions that do not emit UI
- Android View system components (legacy XML-based UI)
- Unit test files and test utilities

Exceptions:
- EXC-001: Interoperating with legacy Android View system components during migration
- EXC-002: Preview functions for Android Studio Compose preview tooling

## Rationale

- Evidence from 3 files shows consistent use of @Composable annotation with 92.50% confidence, indicating established organizational practice
- Jetpack Compose provides declarative UI construction with automatic recomposition, reducing boilerplate and state synchronization complexity compared to imperative View system
- The androidx.compose.foundation and androidx.compose.runtime libraries form the core dependency set observed across all detected files, establishing a stable API surface
- Standardizing on @Composable annotation ensures compile-time verification of composable function constraints and enables Compose compiler optimizations

## Consequences

Positive:
- Declarative UI composition reduces state management complexity and eliminates manual view updates
- Compose compiler enforces composable function constraints at compile-time, catching errors early
- Consistent use of androidx.compose.* libraries provides a unified API surface for UI development
- Improved developer productivity through reduced boilerplate and better tooling support (preview, inspection)

Negative:
- Requires learning curve for developers familiar with traditional Android View system
- Increases APK size due to Compose runtime library dependencies
- Limited interoperability with legacy View-based components requires AndroidView wrappers
- Compose compiler plugin adds build time overhead for annotation processing

## Alternatives

- Continue using traditional Android View system with XML layouts and findViewById (rejected)
  Rejected because: Imperative View system requires manual state synchronization, increases boilerplate, and lacks compile-time UI verification. Evidence shows organization has already committed to Compose.
  When valid: Only for legacy modules not yet migrated or when specific View components have no Compose equivalent
- Adopt alternative declarative UI frameworks (Flutter, React Native) (rejected)
  Rejected because: Would require complete platform rewrite and abandonment of native Android tooling. Evidence shows deep integration with androidx.compose.* libraries.
  When valid: For new greenfield projects with cross-platform requirements from inception
- Hybrid approach mixing Compose and View system components (deferred)
  Rejected because: Not rejected but deferred as a migration strategy. Evidence shows pure Compose adoption in detected files.
  When valid: During migration period for legacy screens not yet converted to Compose

## Risks

- Compose API instability or breaking changes in androidx.compose.* libraries during version upgrades
  Mitigation: Pin Compose library versions in dependency management, test thoroughly before upgrading, monitor Compose release notes
  Owner: Android platform team
- Performance degradation from excessive recomposition in complex UI hierarchies
  Mitigation: Use remember, derivedStateOf, and key() appropriately, profile with Compose Layout Inspector, follow Compose performance best practices
  Owner: Engineering team
- Developer knowledge gap leading to anti-patterns or misuse of Composable functions
  Mitigation: Provide Compose training, establish code review guidelines, create internal documentation and examples
  Owner: Engineering team and tech leads

## Implementation Notes

- Import androidx.compose.runtime.Composable explicitly in all UI component files
- Use androidx.compose.foundation.layout components (Column, Row, Spacer, Box) as primary layout primitives
- Integrate androidx.compose.runtime.remember for state that should survive recomposition
- Follow naming convention of PascalCase for Composable functions to distinguish from regular functions
- Separate Composable UI functions from ViewModel and business logic to maintain clear architectural boundaries

## Continuation Context


Verify commands:
- grep -r '@Composable' app/src/main/kotlin --include='*.kt' | wc -l
- grep -r 'import androidx.compose.runtime.Composable' app/src/main/kotlin --include='*.kt' | wc -l
- find app/src/main/kotlin -name '*Screen.kt' -exec grep -L '@Composable' {} \;

Accept when:
- All UI screen files (matching *Screen.kt pattern) contain at least one @Composable annotated function
- Grep for @Composable annotation returns matches proportional to UI component count (minimum 3 files as per evidence)
- No UI component files emit visual elements without @Composable annotation (verify via static analysis or code review)

## Enforcement

- Verified by: Automated static analysis via Compose compiler checks during build
- Verified by: Code review checklist requiring @Composable annotation for UI functions
- Verified by: CI pipeline grep verification counting @Composable usage in UI packages
- Violation handling: Build failure if Composable functions violate compiler constraints (e.g., calling composables from non-composable context)
- Violation handling: Code review rejection for UI functions missing @Composable annotation
- Violation handling: Automated linting warnings for missing androidx.compose.runtime.Composable imports
- Exception process: Submit exception request to architecture team with justification for non-Compose UI approach
- Exception process: Document legacy View system usage in migration tracking system
- Exception process: Obtain approval from tech lead for interop scenarios requiring AndroidView wrappers
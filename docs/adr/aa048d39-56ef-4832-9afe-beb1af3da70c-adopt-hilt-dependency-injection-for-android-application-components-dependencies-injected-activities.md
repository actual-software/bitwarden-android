# Adopt Hilt Dependency Injection for Android Application Components: Dependencies Injected Activities

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The codebase contains 8 Android application components (Activities, Application, ViewModels) that require dependency injection for repositories, managers, and platform services
- AndroidX Activity and ViewModel components require lifecycle-aware dependency management with scoped instances
- The application architecture separates presentation logic (ViewModels) from Android framework components (Activities) requiring coordinated dependency graphs
- Multiple feature modules (authentication, autofill, credential provider) share common dependencies that must be consistently injected across component boundaries

## Problem Statement

Android application components require a standardized mechanism to inject dependencies such as repositories, managers, and platform services while respecting Android lifecycle constraints and component scopes. Manual dependency construction leads to boilerplate code, lifecycle management errors, and inconsistent dependency graphs across feature boundaries.

## Decision

1. SHOULD: Dependencies injected into Activities SHOULD use @Inject annotation for field injection rather than constructor injection

## Policy Block

- SHOULD Dependencies injected into Activities SHOULD use @Inject annotation for field injection rather than constructor injection

In scope:
- All Activity subclasses (ComponentActivity, AppCompatActivity)
- All ViewModel implementations extending BaseViewModel
- Application class
- Repository and Manager classes requiring injection
- Feature modules: authentication, autofill, credential provider

Out of scope:
- Composable functions (use parameter injection instead)
- Data classes and value objects
- Utility classes with static methods
- Third-party library components not designed for Hilt

Exceptions:
- EXC-001: Legacy components during migration phase that have not yet been refactored

## Rationale

- Evidence shows consistent use of @AndroidEntryPoint across 4 Activity classes and @HiltViewModel across 3 ViewModel classes, indicating established pattern adoption
- The pattern enables lifecycle-aware dependency management required by Android components while maintaining separation between presentation and framework layers
- Hilt integration with AndroidX components (viewModels delegate, ComponentActivity) provides standardized scoping and reduces boilerplate for dependency graph construction
- Centralized dependency injection improves testability by enabling mock injection and reduces coupling between feature modules

## Consequences

Positive:
- Reduced boilerplate code for dependency instantiation and lifecycle management across 8 detected components
- Improved testability through constructor injection in ViewModels enabling easy mock substitution
- Consistent dependency graph management across feature boundaries (auth, autofill, credentials)
- Automatic lifecycle-aware scoping prevents memory leaks and improves resource management

Negative:
- Increased build time due to annotation processing and code generation for dependency graphs
- Additional learning curve for developers unfamiliar with Hilt annotations and scoping rules
- Compile-time dependency on Hilt framework increases coupling to specific DI implementation
- Debugging dependency injection issues requires understanding generated code and component hierarchy

## Alternatives

- Manual dependency injection through factory patterns and service locators (rejected)
  Rejected because: Requires significant boilerplate code, does not integrate with Android lifecycle, and increases risk of memory leaks through improper scope management
  When valid: Small applications with fewer than 5 components and minimal dependency complexity
- Dagger 2 without Hilt Android extensions (rejected)
  Rejected because: Requires manual component and module setup for each Android component, significantly more boilerplate than Hilt's @AndroidEntryPoint approach
  When valid: Projects requiring fine-grained control over component hierarchy or supporting pre-AndroidX codebases
- Koin dependency injection framework (rejected)
  Rejected because: Runtime dependency resolution increases risk of runtime errors compared to Hilt's compile-time validation, though offers simpler syntax
  When valid: Kotlin-only projects prioritizing simplicity over compile-time safety

## Risks

- Annotation processing failures during build can cause cryptic compilation errors that are difficult to diagnose
  Mitigation: Establish clear documentation for common Hilt errors, enable verbose annotation processing logs in CI, and maintain updated Hilt version
  Owner: Engineering team
- Incorrect scope annotations can lead to memory leaks or premature dependency disposal
  Mitigation: Implement code review checklist for scope validation, use LeakCanary in debug builds, and document scoping rules in architecture guide
  Owner: Engineering team
- Migration of existing components to Hilt may introduce regressions if dependency initialization order changes
  Mitigation: Migrate components incrementally with comprehensive integration tests, validate dependency graphs in staging environment before production deployment
  Owner: Engineering team

## Implementation Notes

- Annotate all Activity classes with @AndroidEntryPoint and use @Inject for field injection of required dependencies
- Annotate all ViewModel classes with @HiltViewModel and use constructor injection with @Inject for all dependencies
- Use androidx.activity.viewModels() delegate in Activities to obtain Hilt-injected ViewModels with proper scoping
- Document dependency scope requirements (Singleton, ActivityScoped, ViewModelScoped) in module provider methods
- Ensure Application class is annotated with @HiltAndroidApp to initialize Hilt dependency graph

## Continuation Context


Verify commands:
- grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l
- grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
- grep -r '@Inject' app/src/main/kotlin --include='*.kt' | grep -E '(constructor|lateinit var)' | wc -l
- ./gradlew assembleDebug --dry-run | grep 'Hilt' || echo 'Hilt not configured'

Accept when:
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle

## Enforcement

- Verified by: Static analysis via custom lint rules checking for @AndroidEntryPoint on Activity subclasses
- Verified by: Code review checklist validation for Hilt annotations on new components
- Verified by: CI build verification ensuring annotation processing completes without errors
- Verified by: Architecture tests validating ViewModel constructor injection patterns
- Violation handling: CI build fails if Activity classes lack @AndroidEntryPoint annotation
- Violation handling: Code review blocks merge if ViewModel classes use field injection instead of constructor injection
- Violation handling: Static analysis warnings escalated to errors for manual dependency instantiation in Hilt-enabled components
- Violation handling: Architecture test failures prevent deployment to staging environment
- Exception process: Submit exception request to architecture team with justification and migration timeline
- Exception process: Document exception in component-level comments with ADR reference and expiration date
- Exception process: Track exceptions in architecture decision log with quarterly review cycle
- Exception process: Require explicit approval from tech lead for exceptions lasting beyond one release cycle
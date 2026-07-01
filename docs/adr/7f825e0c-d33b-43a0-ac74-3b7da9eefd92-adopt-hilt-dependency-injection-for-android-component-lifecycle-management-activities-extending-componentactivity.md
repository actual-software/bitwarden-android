# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Activities Extending Componentactivity

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Context

- The Android application requires dependency injection to manage component lifecycles across Activities, ViewModels, and Application classes
- Hilt provides Android-specific annotations (@AndroidEntryPoint, @HiltViewModel, @Inject) that integrate with the Android component lifecycle
- Eight files across the codebase demonstrate consistent usage of Hilt annotations for Activities (CredentialProviderActivity, AuthCallbackActivity, AutofillCallbackActivity, MainActivity), ViewModels (CredentialProviderViewModel, AuthCallbackViewModel, AutofillCallbackViewModel), and Application (BitwardenApplication)
- The pattern spans critical authentication, autofill, and credential provider flows requiring managed dependencies like AuthRepository, CredentialProviderRequestManager, and BitwardenCredentialManager
- Hilt's compile-time code generation ensures type-safe dependency graphs without runtime reflection overhead

## Problem Statement

Android applications require a dependency injection framework that understands Android component lifecycles, provides compile-time safety, and integrates seamlessly with Activities, ViewModels, and Application classes without manual factory creation or runtime reflection penalties.

## Decision

1. SHOULD: Activities extending ComponentActivity or AppCompatActivity SHOULD use @AndroidEntryPoint for lifecycle-aware injection

## Policy Block

- SHOULD Activities extending ComponentActivity or AppCompatActivity SHOULD use @AndroidEntryPoint for lifecycle-aware injection

In scope:
- Android Activities (ComponentActivity, AppCompatActivity subclasses)
- Android ViewModels (BaseViewModel subclasses)
- Android Application class
- Authentication flows (AuthCallbackActivity, AuthCallbackViewModel)
- Autofill flows (AutofillCallbackActivity, AutofillCallbackViewModel)
- Credential provider flows (CredentialProviderActivity, CredentialProviderViewModel)
- Main application entry point (MainActivity, BitwardenApplication)

Out of scope:
- Non-Android Kotlin classes without lifecycle dependencies
- Pure domain logic classes that can use constructor injection without annotations
- Test fixtures and test doubles
- Third-party library integrations that provide their own DI mechanisms

Exceptions:
- EXC-001: Legacy Activities not yet migrated to Hilt may temporarily use manual dependency construction

## Rationale

- The evidence shows consistent Hilt annotation usage across 8 files spanning Activities, ViewModels, and Application classes, demonstrating an established architectural pattern
- Hilt's Android-specific annotations (@AndroidEntryPoint, @HiltViewModel) provide compile-time code generation that eliminates boilerplate factory code while maintaining type safety
- The pattern appears in critical flows (authentication, autofill, credential provider) requiring managed dependencies like AuthRepository, CredentialProviderRequestManager, and BitwardenCredentialManager
- Hilt's integration with androidx.activity.viewModels and androidx.lifecycle components ensures proper scoping and lifecycle management without manual cleanup

## Consequences

Positive:
- Compile-time dependency graph validation prevents runtime injection failures
- Automatic lifecycle management reduces memory leaks from improper component cleanup
- Reduced boilerplate code through annotation-driven code generation
- Type-safe dependency injection without reflection overhead
- Seamless integration with Android Jetpack components (ViewModels, Activities, Compose)

Negative:
- Increased build time due to annotation processing and code generation
- Additional complexity in build configuration requiring Hilt Gradle plugin and kapt
- Learning curve for developers unfamiliar with Hilt-specific annotations and scoping rules
- Tight coupling to Hilt framework makes migration to alternative DI solutions costly

## Alternatives

- Manual dependency injection through constructor parameters and factory patterns (rejected)
  Rejected because: Requires extensive boilerplate factory code for ViewModels and Activities, lacks compile-time validation, and increases maintenance burden across 8+ component files
  When valid: Valid for small applications with fewer than 5 components requiring injection
- Dagger 2 without Hilt Android extensions (rejected)
  Rejected because: Requires manual component and module setup for each Android component, lacks lifecycle-aware scoping, and demands significantly more boilerplate than Hilt
  When valid: Valid for non-Android Kotlin projects or when maximum control over component graphs is required
- Koin runtime dependency injection framework (rejected)
  Rejected because: Uses runtime reflection instead of compile-time code generation, lacks type-safe dependency resolution, and provides no compile-time validation of dependency graphs
  When valid: Valid for prototypes or applications prioritizing fast build times over runtime safety

## Risks

- Annotation processing failures during build may cause cryptic compilation errors without clear resolution paths
  Mitigation: Establish clear build troubleshooting documentation, enable verbose kapt logging, and maintain Hilt version compatibility with Kotlin compiler
  Owner: Engineering team
- Improper scope usage (e.g., ActivityScoped dependencies in ViewModels) may cause memory leaks or unexpected lifecycle behavior
  Mitigation: Implement code review checklist for Hilt scope annotations, add lint rules to detect scope mismatches, and provide team training on Hilt scoping rules
  Owner: Architecture team
- Increased build times from annotation processing may slow development iteration cycles
  Mitigation: Enable Gradle build caching, use incremental annotation processing, and monitor build performance metrics to identify optimization opportunities
  Owner: DevOps team

## Implementation Notes

- Ensure all Activities requiring injection extend ComponentActivity or AppCompatActivity before applying @AndroidEntryPoint
- Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint
- Configure Hilt Gradle plugin in app/build.gradle.kts and apply kapt for annotation processing
- Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types)
- Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle

## Continuation Context


Verify commands:
- grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l
- grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l
- grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt

Accept when:
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence

## Enforcement

- Verified by: Code review checklist requiring Hilt annotations on new Activities and ViewModels
- Verified by: Automated lint rules detecting Activities/ViewModels with constructor parameters but missing Hilt annotations
- Verified by: CI build pipeline validation ensuring annotation processing completes successfully
- Verified by: Static analysis tools scanning for improper scope usage or missing @AndroidEntryPoint annotations
- Violation handling: Pull requests missing required Hilt annotations on Activities or ViewModels are blocked until corrected
- Violation handling: Build failures from annotation processing errors must be resolved before merge
- Violation handling: Code review identifies manual dependency construction in Android components and requests Hilt migration
- Violation handling: Quarterly architecture reviews audit Hilt usage patterns and identify non-compliant components
- Exception process: Submit exception request to architecture team with justification for manual dependency injection
- Exception process: Document exception rationale in code comments with @SuppressLint("HiltMigration") annotation
- Exception process: Exceptions require approval from two architecture team members
- Exception process: All exceptions must include migration plan with target completion date
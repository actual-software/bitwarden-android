# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Activities Handling System

Status: proposed
Date: 2024-01-15
Deciders: Detection Pipeline (automated)

## Context

- The application requires multiple entry points for different Android system interactions including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI
- Android platform requires Activity subclasses to handle lifecycle events, Intent routing, and system integration points such as ComponentCaller and Bundle state management
- AndroidX libraries provide ComponentActivity and AppCompatActivity as modern base classes that integrate with Jetpack components including ViewModel, Compose, and activity result contracts
- The application uses dependency injection (AndroidEntryPoint, HiltViewModel) requiring framework-aware Activity implementations that support Hilt's code generation and injection lifecycle
- Eight Activity and ViewModel implementations demonstrate consistent patterns of Intent handling, lifecycle management, and integration with androidx.activity.viewModels and androidx.lifecycle.viewModelScope

## Problem Statement

Android applications require structured entry points that integrate with platform lifecycle management, Intent routing, state preservation, and dependency injection while supporting modern Jetpack components including ViewModel, Compose, and activity result contracts across multiple specialized flows such as credential provisioning, authentication callbacks, and autofill services.

## Decision

1. SHOULD: Activities handling system callbacks SHOULD implement specialized flows for credential provider (CredentialProviderActivity), authentication (AuthCallbackActivity), and autofill (AutofillCallbackActivity) to maintain separation of concerns

## Policy Block

- SHOULD Activities handling system callbacks SHOULD implement specialized flows for credential provider (CredentialProviderActivity), authentication (AuthCallbackActivity), and autofill (AutofillCallbackActivity) to maintain separation of concerns

In scope:
- All Activity subclasses serving as application entry points
- ViewModel implementations paired with Activities for state management
- Application class initialization (BitwardenApplication)
- System integration points including credential provider, OAuth callbacks, and autofill services

Out of scope:
- Fragment implementations and their lifecycle management
- Service components and background processing
- BroadcastReceiver implementations
- ContentProvider implementations
- Compose-only UI components without Activity context

Exceptions:
- EXC-001: Legacy Activity implementations may temporarily use android.app.Activity base class during migration to AndroidX

## Rationale

- Evidence shows 8 files consistently using androidx.activity.ComponentActivity and androidx.appcompat.app.AppCompatActivity as base classes, demonstrating established architectural pattern with 92.20% confidence
- AndroidX ComponentActivity provides essential integration points for modern Jetpack components including ViewModel lifecycle scoping, Compose setContent, and ActivityResultContracts that are required across all detected entry points
- Hilt dependency injection framework requires @AndroidEntryPoint annotation on Activity classes to generate proper injection code, as evidenced by consistent annotation usage across CredentialProviderActivity, AuthCallbackActivity, AutofillCallbackActivity, and MainActivity
- Separation of specialized Activity implementations (credential provider, auth callback, autofill callback, main UI) enables clear Intent routing and system integration boundaries while maintaining consistent lifecycle and dependency injection patterns

## Consequences

Positive:
- Standardized Activity base classes ensure consistent lifecycle management, state preservation through Bundle, and ViewModel integration across all application entry points
- AndroidX ComponentActivity compatibility enables seamless integration with Jetpack Compose UI toolkit and modern activity result contracts
- Hilt @AndroidEntryPoint annotation provides compile-time verified dependency injection reducing runtime errors and boilerplate code
- Specialized Activity implementations create clear architectural boundaries for different system integration flows improving maintainability and testability

Negative:
- Dependency on AndroidX libraries creates framework coupling and requires ongoing migration as AndroidX evolves
- Hilt code generation increases build time and adds annotation processing complexity to the build pipeline
- Multiple Activity entry points increase application component count and manifest complexity
- Activity lifecycle complexity requires careful state management and Intent handling to avoid memory leaks and configuration change issues

## Alternatives

- Use single Activity architecture with Navigation component and Fragment-based flows (rejected)
  Rejected because: System integration points (credential provider, autofill service, OAuth callbacks) require distinct Activity entry points declared in AndroidManifest with specific intent filters that cannot be consolidated into single Activity
  When valid: Valid for internal application navigation flows that do not require system-level Intent routing
- Use plain android.app.Activity without AndroidX dependencies (rejected)
  Rejected because: Would lose ViewModel lifecycle integration, Compose compatibility, and modern activity result contracts, requiring significant custom implementation of lifecycle management and state preservation
  When valid: Valid only for minimal applications without ViewModel, Compose, or complex lifecycle requirements
- Use manual dependency injection without Hilt framework (rejected)
  Rejected because: Would require custom dependency graph management, manual lifecycle-aware injection, and increased boilerplate across 8+ Activity and ViewModel implementations
  When valid: Valid for small applications with minimal dependency graphs or when avoiding annotation processing overhead is critical

## Risks

- AndroidX library version conflicts or breaking changes during upgrades may require significant refactoring across all Activity implementations
  Mitigation: Pin AndroidX versions in dependency management, test upgrades in isolated branch, maintain comprehensive integration tests covering Activity lifecycle and Intent handling
  Owner: Engineering team
- Hilt code generation failures or annotation processing errors may block builds with unclear error messages
  Mitigation: Enable Hilt verbose logging, maintain Hilt version compatibility matrix, document common annotation processing issues and resolutions
  Owner: Engineering team
- Activity lifecycle complexity and Intent routing logic may introduce memory leaks or state inconsistencies across configuration changes
  Mitigation: Implement LeakCanary for memory leak detection, use ViewModel for configuration-change-surviving state, add lifecycle logging for debugging, enforce code review for Intent handling
  Owner: Engineering team

## Implementation Notes

- Extend androidx.activity.ComponentActivity for Compose-based Activities or androidx.appcompat.app.AppCompatActivity for View-based Activities with AppCompat theme support
- Annotate Activity classes with @AndroidEntryPoint and ViewModel classes with @HiltViewModel to enable Hilt dependency injection
- Use androidx.activity.viewModels() delegation in Activity onCreate to obtain ViewModel instances with proper lifecycle scoping
- Implement Intent handling in onCreate and onNewIntent methods, routing Intent data to ViewModel through sealed action classes (e.g., IntentReceive, ReceiveFirstIntent)
- Declare Activity entry points in AndroidManifest.xml with appropriate intent filters for system integration (credential provider, autofill, OAuth callback schemes)
- Use BaseViewModel as common parent class for ViewModels to standardize state management patterns and lifecycle handling

## Continuation Context


Verify commands:
- grep -r "extends ComponentActivity\|extends AppCompatActivity" app/src/main/kotlin --include="*Activity.kt" | wc -l
- grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l
- grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l
- grep -r "androidx.activity.viewModels" app/src/main/kotlin --include="*Activity.kt" | wc -l

Accept when:
- All Activity classes extend either androidx.activity.ComponentActivity or androidx.appcompat.app.AppCompatActivity
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes are annotated with @HiltViewModel and obtained through androidx.activity.viewModels delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)

## Enforcement

- Verified by: Static analysis scanning for Activity base class inheritance patterns
- Verified by: Lint rules checking @AndroidEntryPoint annotation presence on Activity classes with @Inject dependencies
- Verified by: Code review verification of ViewModel instantiation using viewModels delegation
- Verified by: CI pipeline checks for AndroidManifest Activity declarations matching implementation files
- Violation handling: CI build fails if Activity classes do not extend approved AndroidX base classes
- Violation handling: Lint warnings escalated to errors for missing @AndroidEntryPoint on Activities with injected dependencies
- Violation handling: Code review blocks merge if ViewModel instantiation bypasses viewModels delegation without documented justification
- Violation handling: Architecture review required for new Activity entry points to ensure proper system integration boundaries
- Exception process: Document exception rationale in ADR amendment or inline code comments with EXCEPTION: prefix
- Exception process: Obtain architecture team approval for Activity implementations using non-standard base classes
- Exception process: Create tracking issue for temporary exceptions with migration plan and target completion date
- Exception process: Review exceptions quarterly to assess migration progress and update enforcement rules
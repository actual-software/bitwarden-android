# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Viewmodels Public Boundaries

These rules are ALWAYS ACTIVE for all Android ViewModels serving as public API boundaries for system integrations, including credential provider APIs, authentication callback Intents, and autofill service interactions.

### Rules

- **R-HILT-001** MUST: ViewModels at public API boundaries MUST extend BaseViewModel to ensure consistent lifecycle and state management.
- **R-HILT-002** MUST: All public API boundary ViewModels MUST be annotated with @HiltViewModel for Android-aware dependency injection.
- **R-HILT-003** MUST: Constructor parameters in @HiltViewModel-annotated ViewModels MUST be annotated with @Inject.
- **R-HILT-004** MUST: Public API boundary ViewModels MUST define sealed action types for type-safe Intent-based contracts.
- **R-HILT-005** SHOULD: Intent processing logic SHOULD be delegated to repository or manager layer components rather than embedded directly in ViewModel.

### Verify

```bash
# Verify @HiltViewModel annotation on public API boundary ViewModels
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | grep -E '(CredentialProvider|AuthCallback|Autofill)' | wc -l

# Verify sealed action types are defined
grep -r 'sealed.*Action' app/src/main/kotlin --include='*ViewModel.kt' -A 2 | grep -E '(CredentialProviderAction|AuthCallbackAction)' | wc -l

# Verify public API ViewModels extend BaseViewModel and use @HiltViewModel
find app/src/main/kotlin -name '*ViewModel.kt' -exec grep -l 'BaseViewModel' {} \; | xargs grep -l '@HiltViewModel' | wc -l
```

**Accept when:**
- All ViewModels handling Intent-based public API interactions contain @HiltViewModel annotation
- Each public API ViewModel defines sealed action types for type-safe contract enforcement
- All public API ViewModels extend BaseViewModel and inject dependencies through constructor parameters annotated with @Inject
- Intent processing logic is delegated to repository or manager layer components

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API boundary ViewModels must pass the verify commands before acceptance.
</enforcement>
# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Viewmodels Handling Android

These rules are ALWAYS ACTIVE for all Android ViewModels handling Intent-based public API interactions, including credential provider APIs, authentication callback processing, and autofill service coordination.

### Rules

- **R-HILT-001** MUST: ViewModels handling Android Intent-based public API interactions MUST use @HiltViewModel annotation for dependency injection.
- **R-HILT-002** MUST: All public API boundary ViewModels MUST extend BaseViewModel and inject dependencies through constructor parameters annotated with @Inject.
- **R-HILT-003** MUST: Each public API ViewModel MUST define sealed action types (e.g., CredentialProviderAction, AuthCallbackAction) for type-safe contract enforcement between system APIs and application logic.
- **R-HILT-004** SHOULD: Use repository or manager layer components for Intent processing logic rather than embedding Android framework calls directly in ViewModel.
- **R-HILT-005** SHOULD: Implement unit tests for ViewModels using Hilt testing utilities (HiltAndroidTest) or manual constructor injection with mock dependencies.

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
- All public API ViewModels extend BaseViewModel and inject dependencies through constructor parameters
- Repository or manager layer components are used for Intent processing logic

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API boundary ViewModels must comply with R-HILT-001 through R-HILT-003 (MUST rules). Violations block CI builds and code review merges.
</enforcement>
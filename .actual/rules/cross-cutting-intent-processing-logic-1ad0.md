# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Intent Processing Logic

These rules are ALWAYS ACTIVE for all Android ViewModels serving as public API boundaries for system integrations, including credential provider APIs, authentication callback handlers, and autofill service interactions.

### Rules

- **R-HILT-001** MUST: All ViewModels handling Intent-based public API interactions MUST be annotated with `@HiltViewModel`.
- **R-HILT-002** MUST: All public API boundary ViewModels MUST inject dependencies through constructor parameters annotated with `@Inject`.
- **R-HILT-003** SHOULD: Intent processing logic SHOULD be coordinated through injected repository or manager components rather than directly in ViewModel.
- **R-HILT-004** SHOULD: Each public API ViewModel SHOULD define sealed action types for type-safe contract enforcement between system APIs and application logic.
- **R-HILT-005** SHOULD: All public API ViewModels SHOULD extend BaseViewModel and use sealed action types (e.g., CredentialProviderAction, AuthCallbackAction) for Intent processing.
- **R-HILT-006** MAY: Legacy ViewModels predating Hilt adoption MAY be exempted from this standard with documented exception (EXC-001) and approved migration timeline.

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
- All ViewModels handling Intent-based public API interactions contain `@HiltViewModel` annotation
- Each public API ViewModel defines sealed action types for type-safe contract enforcement
- All public API ViewModels extend BaseViewModel and inject dependencies through constructor parameters
- Intent processing logic is delegated to injected repository or manager components, not embedded directly in ViewModel

<enforcement>
Clause Code MUST NOT skip or defer verification. All public API boundary ViewModels must pass the verify commands before acceptance. Violations block CI pipeline and require architecture team review.
</enforcement>
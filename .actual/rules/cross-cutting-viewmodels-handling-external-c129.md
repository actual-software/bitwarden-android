# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Viewmodels Handling External

These rules are ALWAYS ACTIVE for all Android ViewModels handling external API contracts at public API boundaries, including credential provider APIs, authentication callback Intents, and autofill service interactions.

### Rules

- **R-HILT-001** MUST: All ViewModels handling external API contracts MUST use the @HiltViewModel annotation for dependency injection.
- **R-HILT-002** MUST: All public API boundary ViewModels MUST extend BaseViewModel and inject dependencies through constructor parameters annotated with @Inject.
- **R-HILT-003** SHOULD: ViewModels handling external API contracts SHOULD use data classes for Intent payload representation.
- **R-HILT-004** SHOULD: ViewModels processing Intent-based contracts SHOULD define sealed action types in companion objects or separate files to maintain clear contract boundaries between system APIs and application logic.
- **R-HILT-005** SHOULD: Intent processing logic SHOULD be delegated to repository or manager layer components rather than embedding Android framework calls directly in ViewModel.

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
- Intent payload data is represented using data classes
- Repository or manager layer components handle Intent processing logic

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for public API boundary ViewModels. Violations must be caught during code review and CI pipeline verification.
</enforcement>
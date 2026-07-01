# Standardize HiltViewModel for Android ViewModel Dependency Injection in Public API Boundaries: Viewmodels Inject Multiple

These rules are ALWAYS ACTIVE for all Android ViewModels serving as public API boundaries for system integrations, including credential provider APIs, authentication callback Intents, and autofill service interactions.

### Rules

- **R-HILT-001** MAY: ViewModels MAY inject multiple repository or manager dependencies when coordinating complex external API workflows.
- **R-HILT-002** MUST: All public API boundary ViewModels handling Intent-based interactions MUST be annotated with @HiltViewModel.
- **R-HILT-003** MUST: All public API ViewModels MUST define sealed action types for type-safe contract enforcement between system APIs and application logic.
- **R-HILT-004** MUST: All public API ViewModels MUST extend BaseViewModel and inject dependencies through constructor parameters annotated with @Inject.
- **R-HILT-005** SHOULD: Repository or manager layer components SHOULD be used for Intent processing logic rather than embedding Android framework calls directly in ViewModel.
- **R-HILT-006** SHOULD: Unit tests for ViewModels SHOULD use Hilt testing utilities (HiltAndroidTest) or manual constructor injection with mock dependencies.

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
- No public API boundary ViewModels lack @HiltViewModel annotation

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for public API boundary ViewModels. Violations block CI pipeline and require architecture team approval for exceptions.
</enforcement>
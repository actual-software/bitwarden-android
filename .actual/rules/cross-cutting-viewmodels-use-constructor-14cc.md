# Adopt Hilt Dependency Injection for Android Application Components: Viewmodels Use Constructor

These rules are ALWAYS ACTIVE for all Android Activity subclasses, ViewModel implementations, Application classes, Repository and Manager classes, and feature modules (authentication, autofill, credential provider) that require dependency injection.

### Rules

- **R-HILT-001** MUST: ViewModels MUST use constructor injection for all dependencies to maintain testability.
- **R-HILT-002** MUST: All Activity classes MUST be annotated with @AndroidEntryPoint.
- **R-HILT-003** MUST: All ViewModel classes MUST be annotated with @HiltViewModel.
- **R-HILT-004** MUST: The Application class MUST be annotated with @HiltAndroidApp to initialize the Hilt dependency graph.
- **R-HILT-005** MUST: Activities MUST use androidx.activity.viewModels() delegate to obtain Hilt-injected ViewModels with proper scoping.
- **R-HILT-006** SHOULD: Dependency scope requirements (Singleton, ActivityScoped, ViewModelScoped) SHOULD be documented in module provider methods.

### Verify

```bash
# Verify @AndroidEntryPoint annotations on Activity classes
grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l

# Verify @HiltViewModel annotations on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Verify @Inject constructor injection usage
grep -r '@Inject' app/src/main/kotlin --include='*.kt' | grep -E '(constructor|lateinit var)' | wc -l

# Verify Hilt is configured in build
./gradlew assembleDebug --dry-run | grep 'Hilt' || echo 'Hilt not configured'
```

**Accept when:**
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle
- No Activity classes use field injection (@Inject on lateinit var) instead of constructor injection
- No ViewModel classes instantiate dependencies manually or use service locators

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for code review and CI/CD pipeline validation.
</enforcement>
# Adopt Hilt Dependency Injection for Android Application Components: Dependencies Injected Activities

These rules are ALWAYS ACTIVE for all Activity subclasses, ViewModel implementations, Application classes, Repository and Manager classes, and feature modules (authentication, autofill, credential provider) within the Android application codebase.

### Rules

- **R-HILT-001** SHOULD: Dependencies injected into Activities SHOULD use @Inject annotation for field injection rather than constructor injection.
- **R-HILT-002** MUST: All Activity classes MUST be annotated with @AndroidEntryPoint to enable Hilt dependency injection.
- **R-HILT-003** MUST: All ViewModel classes MUST be annotated with @HiltViewModel and use constructor injection with @Inject for all dependencies.
- **R-HILT-004** MUST: The Application class MUST be annotated with @HiltAndroidApp to initialize the Hilt dependency graph.
- **R-HILT-005** SHOULD: Activities SHOULD use androidx.activity.viewModels() delegate to obtain Hilt-injected ViewModels with proper scoping.
- **R-HILT-006** SHOULD: Dependency scope requirements (Singleton, ActivityScoped, ViewModelScoped) SHOULD be documented in module provider methods.

### Verify

```bash
# Count @AndroidEntryPoint annotations on Activity classes
grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l

# Count @HiltViewModel annotations on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count @Inject annotations on constructor or field injection
grep -r '@Inject' app/src/main/kotlin --include='*.kt' | grep -E '(constructor|lateinit var)' | wc -l

# Verify Hilt is configured in build
./gradlew assembleDebug --dry-run | grep 'Hilt' || echo 'Hilt not configured'
```

**Accept when:**
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle
- No manual dependency instantiation exists in Hilt-enabled components

<enforcement>
Clause Code MUST NOT skip or defer verification. Static analysis via custom lint rules, code review checklists, CI build verification, and architecture tests are mandatory. Violations result in CI build failures and code review blocks. Exceptions require explicit approval from tech lead with documented justification and expiration date.
</enforcement>
# Adopt Hilt Dependency Injection for Android Application Components: Viewmodel Classes Annotated

These rules are ALWAYS ACTIVE for all Android ViewModel classes and Activity components within the application codebase.

### Rules

- **R-HILT-001** MUST: All ViewModel classes MUST be annotated with @HiltViewModel to enable constructor injection and proper scoping.
- **R-HILT-002** MUST: All Activity subclasses (ComponentActivity, AppCompatActivity) MUST be annotated with @AndroidEntryPoint to enable field injection of required dependencies.
- **R-HILT-003** MUST: The Application class MUST be annotated with @HiltAndroidApp to initialize the Hilt dependency graph.
- **R-HILT-004** MUST: All dependencies in ViewModel classes MUST use constructor injection with @Inject annotation, not field injection.
- **R-HILT-005** SHOULD: Activities SHOULD use androidx.activity.viewModels() delegate to obtain Hilt-injected ViewModels with proper scoping.
- **R-HILT-006** SHOULD: Dependency scope requirements (Singleton, ActivityScoped, ViewModelScoped) SHOULD be documented in module provider methods.

### Verify

```bash
# Verify all Activity classes contain @AndroidEntryPoint annotation
grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l

# Verify all ViewModel classes contain @HiltViewModel annotation
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Verify constructor injection usage with @Inject
grep -r '@Inject' app/src/main/kotlin --include='*.kt' | grep -E '(constructor|lateinit var)' | wc -l

# Verify Hilt is configured in build
./gradlew assembleDebug --dry-run | grep 'Hilt' || echo 'Hilt not configured'
```

**Accept when:**
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application class is annotated with @HiltAndroidApp
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle
- No manual dependency instantiation exists in Hilt-enabled components

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for ViewModel and Activity components. Violations must be caught during code review and CI build verification.
</enforcement>
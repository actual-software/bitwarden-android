# Adopt Hilt Dependency Injection for Android Application Components: Android Activity Components

These rules are ALWAYS ACTIVE for all Android Activity components, ViewModel implementations, Application classes, and related dependency injection patterns across the codebase.

### Rules

- **R-HILT-001** MUST: All Android Activity components MUST be annotated with @AndroidEntryPoint to enable Hilt dependency injection.
- **R-HILT-002** MUST: All ViewModel classes MUST be annotated with @HiltViewModel and use constructor injection with @Inject for all dependencies.
- **R-HILT-003** MUST: The Application class MUST be annotated with @HiltAndroidApp to initialize the Hilt dependency graph.
- **R-HILT-004** MUST: Activities MUST use androidx.activity.viewModels() delegate to obtain Hilt-injected ViewModels with proper scoping.
- **R-HILT-005** SHOULD: Dependency scope requirements (Singleton, ActivityScoped, ViewModelScoped) SHOULD be documented in module provider methods.
- **R-HILT-006** MUST: Manual dependency instantiation in Hilt-enabled components MUST NOT occur; all dependencies MUST be injected.

### Verify

```bash
# Count @AndroidEntryPoint annotations on Activity classes
grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l

# Count @HiltViewModel annotations on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count @Inject annotations on constructors and lateinit vars
grep -r '@Inject' app/src/main/kotlin --include='*.kt' | grep -E '(constructor|lateinit var)' | wc -l

# Verify Hilt is configured in build
./gradlew assembleDebug --dry-run | grep 'Hilt' || echo 'Hilt not configured'

# Verify @HiltAndroidApp on Application class
grep -r '@HiltAndroidApp' app/src/main/kotlin --include='*Application.kt'

# Check for manual dependency instantiation patterns in Hilt components
grep -r 'new.*Repository\|new.*Manager' app/src/main/kotlin --include='*Activity.kt' --include='*ViewModel.kt' | grep -v '//' || echo 'No manual instantiation detected'
```

**Accept when:**
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application class is annotated with @HiltAndroidApp
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle
- No manual dependency instantiation patterns detected in Activity or ViewModel classes
- androidx.activity.viewModels() delegate is used in Activities for ViewModel injection

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for Android Activity components and related dependency injection patterns. Violations MUST be caught during code review and CI build verification.
</enforcement>
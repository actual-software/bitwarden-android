# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Activities Extending Componentactivity

These rules are ALWAYS ACTIVE for all Android Activities extending ComponentActivity or AppCompatActivity, Android ViewModels, and the Android Application class within the scope of authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** SHOULD: Activities extending ComponentActivity or AppCompatActivity SHOULD use @AndroidEntryPoint for lifecycle-aware injection.
- **R-HILT-002** SHOULD: All ViewModel classes requiring dependency injection SHOULD be annotated with @HiltViewModel.
- **R-HILT-003** SHOULD: The Application class SHOULD use @Inject for application-scoped dependencies.
- **R-HILT-004** SHOULD: Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint.
- **R-HILT-005** SHOULD: Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle.
- **R-HILT-006** SHOULD: Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types).

### Verify

```bash
# Count @AndroidEntryPoint annotations on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count @HiltViewModel annotations on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify @Inject usage in Application class
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence
- Annotation processing completes successfully in CI build pipeline
- No manual dependency construction exists in Android components (Activities, ViewModels, Application)

<enforcement>
Claude Code MUST NOT skip or defer verification. All Activities, ViewModels, and Application classes in scope MUST be checked for proper Hilt annotations. Build failures from annotation processing errors MUST be resolved before merge. Code review MUST enforce Hilt annotation requirements on new Android components.
</enforcement>
# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Viewmodels Use Constructor

These rules are ALWAYS ACTIVE for all Android Activities, ViewModels, and Application classes requiring dependency injection across authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** MUST: All Activity classes requiring dependency injection SHALL be annotated with @AndroidEntryPoint.
- **R-HILT-002** MUST: All ViewModel classes requiring dependency injection SHALL be annotated with @HiltViewModel.
- **R-HILT-003** MUST: The Application class SHALL use @Inject for application-scoped dependencies.
- **R-HILT-004** SHOULD: ViewModels SHOULD use constructor injection rather than field injection for testability.
- **R-HILT-005** SHOULD: Hilt modules SHOULD be created for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types).
- **R-HILT-006** SHOULD: Hilt scoping guidelines SHOULD be followed: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle.

### Verify

```bash
# Verify @AndroidEntryPoint annotations on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Verify @HiltViewModel annotations on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify @Inject usage in Application class
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence
- No Activities or ViewModels with constructor parameters lack required Hilt annotations
- Annotation processing completes successfully in CI build pipeline
- No improper scope usage detected (e.g., ActivityScoped dependencies in ViewModels)

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST execute successfully before accepting changes to Android Activities, ViewModels, or Application classes. Code review MUST enforce Hilt annotations on new components. Build failures from annotation processing errors MUST be resolved before merge.
</enforcement>
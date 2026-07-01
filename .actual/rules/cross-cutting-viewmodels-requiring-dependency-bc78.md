# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Viewmodels Requiring Dependency

These rules are ALWAYS ACTIVE for all Android Activities, ViewModels, and Application classes requiring dependency injection across authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** MUST: All ViewModels requiring dependency injection MUST be annotated with @HiltViewModel and use constructor injection.
- **R-HILT-002** MUST: All Activities requiring dependency injection MUST be annotated with @AndroidEntryPoint.
- **R-HILT-003** MUST: The Application class MUST use @Inject for application-scoped dependencies.
- **R-HILT-004** SHOULD: Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint.
- **R-HILT-005** SHOULD: Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle.
- **R-HILT-006** SHOULD: Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types).

### Verify

```bash
# Count @AndroidEntryPoint annotations on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count @HiltViewModel annotations on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify Application class uses @Inject
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence
- Annotation processing completes successfully in CI build pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification. All new Activities and ViewModels requiring dependency injection MUST be validated against these rules before approval. Build failures from annotation processing errors MUST be resolved before merge.
</enforcement>
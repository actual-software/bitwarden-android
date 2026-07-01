# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Application Class Use

These rules are ALWAYS ACTIVE for all Android Application classes, Activities, ViewModels, and related Android component lifecycle management code within the project.

### Rules

- **R-HILT-001** MUST: The Application class MUST use @Inject for field or constructor injection of application-scoped dependencies.
- **R-HILT-002** MUST: All Activity classes requiring dependency injection MUST be annotated with @AndroidEntryPoint.
- **R-HILT-003** MUST: All ViewModel classes requiring dependency injection MUST be annotated with @HiltViewModel.
- **R-HILT-004** SHOULD: Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint.
- **R-HILT-005** SHOULD: Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle.
- **R-HILT-006** SHOULD: Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types).

### Verify

```bash
# Verify @AndroidEntryPoint usage on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Verify @HiltViewModel usage on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify @Inject usage in Application class
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence
- Hilt Gradle plugin is configured in app/build.gradle.kts
- kapt is enabled for annotation processing
- No manual dependency construction exists in Android components that should use Hilt

<enforcement>
Claude Code MUST NOT skip or defer verification. All rules in this file are mandatory for Android component lifecycle management code. Violations must be corrected before code review approval.
</enforcement>
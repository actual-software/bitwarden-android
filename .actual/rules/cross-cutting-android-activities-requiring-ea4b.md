# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Android Activities Requiring

These rules are ALWAYS ACTIVE for all Android Activities, ViewModels, and Application classes requiring dependency injection across authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** MUST: All Android Activities requiring dependency injection MUST be annotated with @AndroidEntryPoint
- **R-HILT-002** MUST: All Android ViewModels requiring dependency injection MUST be annotated with @HiltViewModel
- **R-HILT-003** MUST: The Application class MUST use @Inject for application-scoped dependencies
- **R-HILT-004** MUST: Activities extending ComponentActivity or AppCompatActivity MUST apply @AndroidEntryPoint before using constructor injection
- **R-HILT-005** SHOULD: Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint
- **R-HILT-006** SHOULD: Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle
- **R-HILT-007** MUST: Hilt Gradle plugin MUST be configured in app/build.gradle.kts and kapt MUST be applied for annotation processing
- **R-HILT-008** SHOULD: Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types)

### Verify

```bash
# Count @AndroidEntryPoint annotations on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count @HiltViewModel annotations on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify @Inject usage in Application class
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt

# Verify Hilt plugin configuration
grep -E "id\(.*hilt.*\)" app/build.gradle.kts
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Verification commands return non-zero counts indicating Hilt annotation presence
- Hilt Gradle plugin is configured and kapt is enabled in build configuration
- Annotation processing completes successfully in CI build pipeline

<enforcement>
Claude Code MUST NOT skip or defer verification. All Activities and ViewModels requiring dependency injection MUST be annotated with appropriate Hilt annotations. Build failures from annotation processing errors MUST be resolved before merge. Code review MUST enforce Hilt annotation requirements on new Activities and ViewModels.
</enforcement>
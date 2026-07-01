# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Dependencies Injected Android

These rules are ALWAYS ACTIVE for all Android Activities, ViewModels, and Application classes that require dependency injection across authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** MUST: Dependencies injected into Android components MUST be provided through Hilt modules or constructor injection.
- **R-HILT-002** MUST: All Activity classes requiring dependency injection MUST be annotated with @AndroidEntryPoint.
- **R-HILT-003** MUST: All ViewModel classes requiring dependency injection MUST be annotated with @HiltViewModel.
- **R-HILT-004** MUST: The Application class MUST use @Inject for application-scoped dependencies.
- **R-HILT-005** SHOULD: Use androidx.activity.viewModels() delegate for ViewModel injection in Activities annotated with @AndroidEntryPoint.
- **R-HILT-006** SHOULD: Follow Hilt scoping guidelines: @Singleton for application-wide, @ActivityScoped for Activity lifecycle, @ViewModelScoped for ViewModel lifecycle.
- **R-HILT-007** MUST: Hilt Gradle plugin MUST be configured in app/build.gradle.kts and kapt MUST be applied for annotation processing.
- **R-HILT-008** SHOULD: Create Hilt modules for dependencies that cannot use constructor injection (interfaces, third-party classes, Android framework types).

### Verify

```bash
# Verify @AndroidEntryPoint annotations on Activity classes
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Verify @HiltViewModel annotations on ViewModel classes
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify @Inject usage in Application class
grep -r "@Inject" app/src/main/kotlin/com/x8bit/bitwarden/BitwardenApplication.kt

# Verify Hilt Gradle plugin configuration
grep -E "id\(.*hilt.*\)" app/build.gradle.kts

# Verify kapt configuration
grep -E "kapt|kotlin-kapt" app/build.gradle.kts
```

**Accept when:**
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes requiring dependency injection are annotated with @HiltViewModel
- The Application class uses @Inject for application-scoped dependencies
- Hilt Gradle plugin is configured in app/build.gradle.kts
- kapt is enabled for annotation processing
- Verification commands return non-zero counts indicating Hilt annotation presence
- Build completes successfully with no annotation processing errors

<enforcement>
Claude Code MUST NOT skip or defer verification. All verification commands MUST execute successfully before accepting changes to Android components requiring dependency injection.
</enforcement>
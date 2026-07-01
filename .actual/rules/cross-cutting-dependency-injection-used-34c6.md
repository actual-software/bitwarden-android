# Adopt Hilt Dependency Injection for Android Application Components: Dependency Injection Used

These rules are ALWAYS ACTIVE for all Android application components including Activity subclasses, ViewModel implementations, Application class, Repository and Manager classes, and feature modules (authentication, autofill, credential provider).

### Rules

- **R-DI-001** SHOULD: Dependency injection SHOULD be used for repositories, managers, and platform services across all feature modules.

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
```

**Accept when:**
- All Activity classes contain @AndroidEntryPoint annotation and compile successfully
- All ViewModel classes contain @HiltViewModel annotation with constructor injection
- Application builds without Hilt annotation processing errors
- Integration tests pass with injected dependencies functioning correctly across component lifecycle

<enforcement>
Clause Code MUST NOT skip or defer verification. Static analysis via custom lint rules, code review checklists, CI build verification, and architecture tests are mandatory. Violations result in CI build failures, code review blocks, and architecture test failures preventing staging deployment.
</enforcement>
# Adopt Hilt Dependency Injection for Android Application Components: Application Class Use

These rules are ALWAYS ACTIVE for all Android application components including Activity subclasses, ViewModel implementations, Application class, Repository and Manager classes, and feature modules (authentication, autofill, credential provider).

### Rules

- **R-HILT-001** MUST: Application class MUST use @Inject annotation for field injection of application-scoped dependencies

### Verify

```bash
# Verify @AndroidEntryPoint usage on Activity classes
grep -r '@AndroidEntryPoint' app/src/main/kotlin --include='*Activity.kt' | wc -l

# Verify @HiltViewModel usage on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Verify @Inject usage in constructors and field injection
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
Claude Code MUST NOT skip or defer verification. Static analysis via custom lint rules, code review checklists, CI build verification, and architecture tests are mandatory. Violations result in CI build failures and code review blocks. Exceptions require explicit approval from tech lead with documented justification and expiration date.
</enforcement>
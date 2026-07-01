# Adopt Hilt Dependency Injection for Android Component Lifecycle Management: Components Use Inject

These rules are ALWAYS ACTIVE for all Android Activities, ViewModels, and Application classes requiring dependency injection across authentication, autofill, and credential provider flows.

### Rules

- **R-HILT-001** MAY: Components MAY use @Inject for field injection when constructor injection is not feasible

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
- Annotation processing completes successfully during CI build pipeline validation

<enforcement>
Claude Code MUST NOT skip or defer verification. All Activities, ViewModels, and Application classes must comply with Hilt annotation requirements before code review approval. Build failures from annotation processing errors must be resolved before merge.
</enforcement>
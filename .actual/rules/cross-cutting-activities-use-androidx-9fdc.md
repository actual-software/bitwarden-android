# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Activities Use Androidx

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ACT-001** SHOULD: Activities SHOULD use androidx.activity.viewModels delegation for ViewModel instantiation to ensure proper lifecycle scoping and configuration change survival.

### Verify

```bash
# Count Activity classes extending AndroidX base classes
grep -r "extends ComponentActivity\|extends AppCompatActivity" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count Activity classes annotated with @AndroidEntryPoint
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count ViewModel classes annotated with @HiltViewModel
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Count ViewModel instantiations using androidx.activity.viewModels delegation
grep -r "androidx.activity.viewModels" app/src/main/kotlin --include="*Activity.kt" | wc -l
```

**Accept when:**
- All Activity classes extend either androidx.activity.ComponentActivity or androidx.appcompat.app.AppCompatActivity
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes are annotated with @HiltViewModel and obtained through androidx.activity.viewModels delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for Activity base class inheritance patterns, lint rules checking @AndroidEntryPoint annotation presence, code review verification of ViewModel instantiation, and CI pipeline checks for AndroidManifest Activity declarations are mandatory. Violations result in CI build failure and code review blocks.
</enforcement>
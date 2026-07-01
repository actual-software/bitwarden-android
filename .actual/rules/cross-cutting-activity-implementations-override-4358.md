# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Activity Implementations Override

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ACTIVITY-001** MUST: Activity implementations MUST override onCreate with Bundle parameter and handle Intent routing through android.content.Intent to support system-initiated flows.
- **R-ACTIVITY-002** MUST: All Activity classes requiring dependency injection MUST be annotated with @AndroidEntryPoint to enable Hilt code generation.
- **R-ACTIVITY-003** MUST: All Activity classes MUST extend either androidx.activity.ComponentActivity or androidx.appcompat.app.AppCompatActivity as base classes.
- **R-ACTIVITY-004** MUST: All ViewModel classes paired with Activities MUST be annotated with @HiltViewModel.
- **R-ACTIVITY-005** MUST: ViewModel instances MUST be obtained through androidx.activity.viewModels() delegation in Activity onCreate to ensure proper lifecycle scoping.
- **R-ACTIVITY-006** MUST: Intent data routing MUST be implemented in onCreate and onNewIntent methods, delegating to ViewModel through sealed action classes.
- **R-ACTIVITY-007** MUST: All Activity entry points MUST be declared in AndroidManifest.xml with appropriate intent filters for system integration.
- **R-ACTIVITY-008** SHOULD: ViewModel implementations SHOULD extend BaseViewModel as common parent class to standardize state management patterns.

### Verify

```bash
# Count Activity classes extending approved AndroidX base classes
grep -r "extends ComponentActivity\|extends AppCompatActivity" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count Activity classes annotated with @AndroidEntryPoint
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count ViewModel classes annotated with @HiltViewModel
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Count Activity classes using androidx.activity.viewModels delegation
grep -r "androidx.activity.viewModels" app/src/main/kotlin --include="*Activity.kt" | wc -l
```

**Accept when:**
- All Activity classes extend either androidx.activity.ComponentActivity or androidx.appcompat.app.AppCompatActivity
- All Activity classes requiring dependency injection are annotated with @AndroidEntryPoint
- All ViewModel classes are annotated with @HiltViewModel and obtained through androidx.activity.viewModels delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)
- Intent handling is implemented in onCreate and onNewIntent methods with routing to ViewModel
- All Activity entry points are declared in AndroidManifest.xml with appropriate intent filters

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for Activity base class inheritance patterns, lint rules checking @AndroidEntryPoint annotation presence, code review verification of ViewModel instantiation, and CI pipeline checks for AndroidManifest Activity declarations are mandatory. Violations result in CI build failure and code review blocks.
</enforcement>
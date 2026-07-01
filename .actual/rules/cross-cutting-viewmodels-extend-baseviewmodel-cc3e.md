# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Viewmodels Extend Baseviewmodel

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ENTRY-001** MUST: All Activity subclasses serving as application entry points SHALL extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity`.
- **R-ENTRY-002** MUST: All Activity classes requiring dependency injection SHALL be annotated with `@AndroidEntryPoint`.
- **R-ENTRY-003** SHOULD: ViewModels SHOULD extend `BaseViewModel` and be annotated with `@HiltViewModel` to standardize state management and dependency injection patterns.
- **R-ENTRY-004** MUST: ViewModel instances in Activities SHALL be obtained through `androidx.activity.viewModels()` delegation to ensure proper lifecycle scoping.
- **R-ENTRY-005** MUST: Intent handling logic SHALL be implemented in `onCreate` and `onNewIntent` methods, routing Intent data to ViewModel through sealed action classes.
- **R-ENTRY-006** MUST: Specialized Activity implementations for distinct system integration points (credential provider, auth callback, autofill callback, main UI) SHALL maintain clear architectural boundaries.
- **R-ENTRY-007** MAY: Legacy Activity implementations may temporarily use `android.app.Activity` base class during migration to AndroidX (EXC-001).

### Verify

```bash
# Count Activity classes extending ComponentActivity or AppCompatActivity
grep -r "extends ComponentActivity\|extends AppCompatActivity" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count Activity classes annotated with @AndroidEntryPoint
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Count ViewModel classes annotated with @HiltViewModel
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Count Activity classes using androidx.activity.viewModels delegation
grep -r "androidx.activity.viewModels" app/src/main/kotlin --include="*Activity.kt" | wc -l
```

**Accept when:**
- All Activity classes extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity`
- All Activity classes requiring dependency injection are annotated with `@AndroidEntryPoint`
- All ViewModel classes are annotated with `@HiltViewModel` and obtained through `androidx.activity.viewModels()` delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)
- Intent handling is routed to ViewModels through sealed action classes
- AndroidManifest.xml Activity declarations match implementation files with appropriate intent filters

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for Activity base class inheritance patterns, lint rules checking @AndroidEntryPoint annotation presence, code review verification of ViewModel instantiation, and CI pipeline checks for AndroidManifest Activity declarations are mandatory. Violations result in CI build failure, lint warnings escalated to errors, and code review blocks. Exceptions require architecture team approval and tracking issues with migration plans.
</enforcement>
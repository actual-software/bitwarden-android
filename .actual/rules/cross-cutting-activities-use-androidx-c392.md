# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Activities Use Androidx

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ACT-001** MAY: Activities MAY use androidx.activity.result.contract.ActivityResultContracts for type-safe activity result handling when coordinating with other activities or system pickers.
- **R-ACT-002** MUST: All Activity subclasses serving as application entry points MUST extend either androidx.activity.ComponentActivity or androidx.appcompat.app.AppCompatActivity.
- **R-ACT-003** MUST: All Activity classes requiring dependency injection MUST be annotated with @AndroidEntryPoint.
- **R-ACT-004** MUST: All ViewModel classes paired with Activities MUST be annotated with @HiltViewModel.
- **R-ACT-005** MUST: ViewModel instances MUST be obtained through androidx.activity.viewModels() delegation in Activity implementations.
- **R-ACT-006** MUST: Intent handling MUST be implemented in onCreate and onNewIntent methods, routing Intent data to ViewModel through sealed action classes.
- **R-ACT-007** MUST: Specialized Activity implementations MUST exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI).
- **R-ACT-008** SHOULD: Activity entry points SHOULD be declared in AndroidManifest.xml with appropriate intent filters for system integration.
- **R-ACT-009** SHOULD: ViewModel implementations SHOULD extend BaseViewModel as common parent class to standardize state management patterns and lifecycle handling.

### Verify

```bash
# Count Activity classes extending AndroidX base classes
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
- Intent handling is implemented in onCreate and onNewIntent methods with routing to ViewModel through sealed action classes
- Activity entry points are declared in AndroidManifest.xml with appropriate intent filters

<enforcement>
Claude Code MUST NOT skip or defer verification. All Activity and ViewModel implementations MUST comply with R-ACT-002 through R-ACT-007 (MUST-level rules). Violations block CI pipeline builds. Exceptions require architecture team approval and tracking issues with migration plans.
</enforcement>
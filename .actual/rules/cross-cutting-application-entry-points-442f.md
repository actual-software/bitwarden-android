# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Application Entry Points

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ENTRY-001** MUST: All application entry points MUST extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity` to ensure compatibility with AndroidX lifecycle, ViewModel, and Compose integration.

- **R-ENTRY-002** MUST: All Activity classes requiring dependency injection MUST be annotated with `@AndroidEntryPoint` to enable Hilt dependency injection code generation.

- **R-ENTRY-003** MUST: All ViewModel classes MUST be annotated with `@HiltViewModel` and obtained through `androidx.activity.viewModels()` delegation in Activity implementations.

- **R-ENTRY-004** MUST: Specialized Activity implementations MUST exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI) with appropriate Intent routing and lifecycle management.

- **R-ENTRY-005** SHOULD: Extend `androidx.activity.ComponentActivity` for Compose-based Activities or `androidx.appcompat.app.AppCompatActivity` for View-based Activities with AppCompat theme support.

- **R-ENTRY-006** SHOULD: Implement Intent handling in `onCreate` and `onNewIntent` methods, routing Intent data to ViewModel through sealed action classes (e.g., IntentReceive, ReceiveFirstIntent).

- **R-ENTRY-007** SHOULD: Use `BaseViewModel` as common parent class for ViewModels to standardize state management patterns and lifecycle handling.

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
- All Activity classes extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity`
- All Activity classes requiring dependency injection are annotated with `@AndroidEntryPoint`
- All ViewModel classes are annotated with `@HiltViewModel` and obtained through `androidx.activity.viewModels()` delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)
- AndroidManifest.xml Activity declarations match implementation files with appropriate intent filters

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for Activity base class inheritance patterns, lint rules checking @AndroidEntryPoint annotation presence, code review verification of ViewModel instantiation, and CI pipeline checks for AndroidManifest Activity declarations are mandatory. Violations result in CI build failure and code review blocks.
</enforcement>
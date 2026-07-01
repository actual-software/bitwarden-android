# Adopt Android Activity and AndroidX ComponentActivity as Application Entry Points: Activities Handling System

These rules are ALWAYS ACTIVE for all Activity and ViewModel implementations serving as application entry points, including credential provider flows, OAuth callbacks, autofill callbacks, and main application UI.

### Rules

- **R-ACT-001** MUST: All Activity subclasses serving as application entry points SHALL extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity`.
- **R-ACT-002** MUST: All Activity classes requiring dependency injection SHALL be annotated with `@AndroidEntryPoint`.
- **R-ACT-003** MUST: All ViewModel classes paired with Activities SHALL be annotated with `@HiltViewModel`.
- **R-ACT-004** MUST: ViewModel instances SHALL be obtained through `androidx.activity.viewModels()` delegation in Activity implementations.
- **R-ACT-005** SHOULD: Activities handling system callbacks SHOULD implement specialized flows for credential provider (CredentialProviderActivity), authentication (AuthCallbackActivity), and autofill (AutofillCallbackActivity) to maintain separation of concerns.
- **R-ACT-006** SHOULD: Intent handling logic SHOULD be implemented in `onCreate` and `onNewIntent` methods, routing Intent data to ViewModel through sealed action classes.
- **R-ACT-007** SHOULD: Activity entry points SHOULD be declared in AndroidManifest.xml with appropriate intent filters for system integration (credential provider, autofill, OAuth callback schemes).
- **R-ACT-008** SHOULD: ViewModel implementations SHOULD extend BaseViewModel as common parent class to standardize state management patterns and lifecycle handling.
- **R-ACT-009** MAY: Legacy Activity implementations may temporarily use `android.app.Activity` base class during migration to AndroidX (EXC-001).

### Verify

```bash
# Verify Activity base class inheritance
grep -r "extends ComponentActivity\|extends AppCompatActivity" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Verify @AndroidEntryPoint annotation on Activities
grep -r "@AndroidEntryPoint" app/src/main/kotlin --include="*Activity.kt" | wc -l

# Verify @HiltViewModel annotation on ViewModels
grep -r "@HiltViewModel" app/src/main/kotlin --include="*ViewModel.kt" | wc -l

# Verify androidx.activity.viewModels delegation usage
grep -r "androidx.activity.viewModels" app/src/main/kotlin --include="*Activity.kt" | wc -l
```

**Accept when:**
- All Activity classes extend either `androidx.activity.ComponentActivity` or `androidx.appcompat.app.AppCompatActivity`
- All Activity classes requiring dependency injection are annotated with `@AndroidEntryPoint`
- All ViewModel classes are annotated with `@HiltViewModel` and obtained through `androidx.activity.viewModels()` delegation
- Specialized Activity implementations exist for distinct system integration points (credential provider, auth callback, autofill callback, main UI)
- Activity entry points are declared in AndroidManifest.xml with appropriate intent filters

<enforcement>
Claude Code MUST NOT skip or defer verification. Static analysis scanning for Activity base class inheritance patterns, lint rules checking @AndroidEntryPoint annotation presence, code review verification of ViewModel instantiation, and CI pipeline checks for AndroidManifest Activity declarations are mandatory. Violations result in CI build failure, lint warnings escalated to errors, and code review blocks. Exceptions require architecture team approval and tracking issues with migration plans.
</enforcement>
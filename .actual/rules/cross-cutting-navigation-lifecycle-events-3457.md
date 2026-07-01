# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Navigation Lifecycle Events

These rules are ALWAYS ACTIVE for all UI screens in the authentication feature module and new screen implementations across all feature modules within `app/src/main/kotlin/com/x8bit/bitwarden/ui/`.

### Rules

- **R-COMPOSE-001** SHOULD: Navigation and lifecycle events SHOULD use androidx.activity.compose utilities (BackHandler) when applicable.
- **R-COMPOSE-002** MUST: All screen files (*Screen.kt) in the ui/ module MUST contain at least one @Composable function.
- **R-COMPOSE-003** MUST: Layout composition MUST use androidx.compose.foundation.layout components (Column, Row, Box, Spacer) rather than XML inflation.
- **R-COMPOSE-004** SHOULD: Separate screen composables from handler composables to maintain clear separation between UI composition and event handling logic.
- **R-COMPOSE-005** SHOULD: Leverage androidx.compose.runtime.remember for state that should survive recomposition and androidx.compose.runtime.rememberSaveable for state that should survive configuration changes.
- **R-COMPOSE-006** SHOULD: Integrate with ViewModel using androidx.lifecycle.viewmodel.compose.viewModel() and observe state using collectAsState() for reactive UI updates.

### Verify

```bash
# Count @Composable annotations in ui module
grep -r '@Composable' app/src/main/kotlin/com/x8bit/bitwarden/ui/ --include='*.kt' | wc -l

# Count androidx.compose.foundation.layout component usage
grep -r 'androidx.compose.foundation.layout' app/src/main/kotlin/ --include='*.kt' | grep -E '(Column|Row|Box|Spacer)' | wc -l

# Find screen files without @Composable annotation
find app/src/main/kotlin/com/x8bit/bitwarden/ui/ -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All screen files (*Screen.kt) in the ui/ module contain at least one @Composable function
- Layout composition uses androidx.compose.foundation.layout components rather than XML inflation
- No new XML layout files are created in feature modules covered by this ADR scope
- BackHandler is used for declarative back navigation handling in composable screens

<enforcement>
Claude Code MUST NOT skip or defer verification. CI pipeline grep checks for @Composable annotation presence in *Screen.kt files are mandatory. Code review checklist verification of Compose usage in new UI implementations is required. Static analysis rules detecting XML layout inflation in new feature modules must pass.
</enforcement>
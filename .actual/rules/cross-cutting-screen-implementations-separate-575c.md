# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Screen Implementations Separate

These rules are ALWAYS ACTIVE for all UI screen implementations in the `app/src/main/kotlin/com/x8bit/bitwarden/ui/` module hierarchy and new screen implementations across all feature modules.

### Rules

- **R-COMPOSE-001** SHOULD: Screen implementations SHOULD separate UI composition (Screen composables) from event handling logic (Handler composables).
- **R-COMPOSE-002** MUST: All screen files (*Screen.kt) in the ui/ module MUST contain at least one @Composable function.
- **R-COMPOSE-003** SHOULD: Layout composition SHOULD use androidx.compose.foundation.layout components (Column, Row, Box, Spacer) as primary layout primitives instead of ConstraintLayout unless complex positioning is required.
- **R-COMPOSE-004** SHOULD: Screen composables SHOULD leverage androidx.compose.runtime.remember for state that should survive recomposition and androidx.compose.runtime.rememberSaveable for state that should survive configuration changes.
- **R-COMPOSE-005** SHOULD: Screen implementations SHOULD integrate with ViewModel using androidx.lifecycle.viewmodel.compose.viewModel() and observe state using collectAsState() for reactive UI updates.
- **R-COMPOSE-006** SHOULD: Screen implementations SHOULD use androidx.activity.compose.BackHandler for declarative back navigation handling within composable screens.
- **R-COMPOSE-007** MUST: No new XML layout files MUST be created in feature modules covered by this ADR scope.

### Verify

```bash
# Count @Composable annotations in UI module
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
- Screen implementations demonstrate clear separation between UI composition and event handling logic

<enforcement>
Claude Code MUST NOT skip or defer verification. All screen implementations MUST be checked for @Composable annotations and proper composition patterns before acceptance.
</enforcement>
# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Screen Composables Use

These rules are ALWAYS ACTIVE for all UI screen files in the app/src/main/kotlin/com/x8bit/bitwarden/ui/ module hierarchy, authentication feature screens, handlers, and new screen implementations across all feature modules.

### Rules

- **R-COMPOSE-001** MUST: Screen composables MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, fillMaxSize, fillMaxWidth) for layout structure.
- **R-COMPOSE-002** MUST: All screen files (*Screen.kt) in the ui/ module MUST contain at least one @Composable function.
- **R-COMPOSE-003** MUST: Layout composition MUST use androidx.compose.foundation.layout components rather than XML inflation.
- **R-COMPOSE-004** MUST: New screen implementations MUST NOT create XML layout files in feature modules covered by this ADR scope.
- **R-COMPOSE-005** SHOULD: Separate screen composables from handler composables to maintain clear separation between UI composition and event handling logic.
- **R-COMPOSE-006** SHOULD: Use androidx.compose.runtime.remember for state that should survive recomposition and androidx.compose.runtime.rememberSaveable for state that should survive configuration changes.
- **R-COMPOSE-007** SHOULD: Integrate with ViewModel using androidx.lifecycle.viewmodel.compose.viewModel() and observe state using collectAsState() for reactive UI updates.
- **R-COMPOSE-008** SHOULD: Use androidx.activity.compose.BackHandler for declarative back navigation handling within composable screens.

### Verify

```bash
# Count @Composable annotations in UI module
grep -r '@Composable' app/src/main/kotlin/com/x8bit/bitwarden/ui/ --include='*.kt' | wc -l

# Count androidx.compose.foundation.layout usage
grep -r 'androidx.compose.foundation.layout' app/src/main/kotlin/ --include='*.kt' | grep -E '(Column|Row|Box|Spacer)' | wc -l

# Find screen files without @Composable annotation
find app/src/main/kotlin/com/x8bit/bitwarden/ui/ -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All screen files (*Screen.kt) in the ui/ module contain at least one @Composable function
- Layout composition uses androidx.compose.foundation.layout components rather than XML inflation
- No new XML layout files are created in feature modules covered by this ADR scope
- CI pipeline grep checks confirm @Composable annotation presence in *Screen.kt files
- Code review verification confirms Compose usage in new UI implementations
- Static analysis rules detect no XML layout inflation in new feature modules

<enforcement>
Claude Code MUST NOT skip or defer verification. All screen files must be checked for @Composable annotations and proper use of androidx.compose.foundation.layout components. CI build warnings MUST be issued for violations, and code review rejection is required for XML-based layouts in new feature development.
</enforcement>
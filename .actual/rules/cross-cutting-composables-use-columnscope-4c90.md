# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Composables Use Columnscope

These rules are ALWAYS ACTIVE for all UI screens in the app/src/main/kotlin/com/x8bit/bitwarden/ui/ module hierarchy, authentication feature screens, handlers, and new screen implementations across all feature modules.

### Rules

- **R-COMPOSE-001** MAY: Composables MAY use ColumnScope and other scope-specific APIs for context-aware layout composition.
- **R-COMPOSE-002** MUST: All screen files (*Screen.kt) in the ui/ module contain at least one @Composable function.
- **R-COMPOSE-003** MUST: Layout composition use androidx.compose.foundation.layout components (Column, Row, Box, Spacer) as primary layout primitives instead of ConstraintLayout unless complex positioning is required.
- **R-COMPOSE-004** SHOULD: Separate screen composables from handler composables to maintain clear separation between UI composition and event handling logic.
- **R-COMPOSE-005** SHOULD: Leverage androidx.compose.runtime.remember for state that should survive recomposition and androidx.compose.runtime.rememberSaveable for state that should survive configuration changes.
- **R-COMPOSE-006** SHOULD: Integrate with ViewModel using androidx.lifecycle.viewmodel.compose.viewModel() and observe state using collectAsState() for reactive UI updates.
- **R-COMPOSE-007** SHOULD: Use androidx.activity.compose.BackHandler for declarative back navigation handling within composable screens.
- **R-COMPOSE-008** MUST NOT: Create new XML layout files in feature modules covered by this ADR scope.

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

<enforcement>
Claude Code MUST NOT skip or defer verification. CI build warnings are generated for new screen files without @Composable annotations. Code review rejection occurs for XML-based layouts in new feature development. Architecture review is required for exception requests with documented justification.
</enforcement>
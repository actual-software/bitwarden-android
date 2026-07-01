# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Screen Implementations Use

These rules are ALWAYS ACTIVE for all UI screen implementations in the `app/src/main/kotlin/com/x8bit/bitwarden/ui/` module hierarchy and all new screen implementations across feature modules.

### Rules

- **R-COMPOSE-001** MUST: All UI screen implementations MUST use `@Composable` functions as the primary unit of UI composition.
- **R-COMPOSE-002** MUST: Layout composition MUST use `androidx.compose.foundation.layout` components (Column, Row, Box, Spacer) as primary layout primitives instead of ConstraintLayout unless complex positioning is required.
- **R-COMPOSE-003** MUST: Screen composables (e.g., SetupUnlockScreen) MUST be separated from handler composables (e.g., CompleteRegistrationHandler) to maintain clear separation between UI composition and event handling logic.
- **R-COMPOSE-004** SHOULD: Leverage `androidx.compose.runtime.remember` for state that should survive recomposition and `androidx.compose.runtime.rememberSaveable` for state that should survive configuration changes.
- **R-COMPOSE-005** SHOULD: Integrate with ViewModel using `androidx.lifecycle.viewmodel.compose.viewModel()` and observe state using `collectAsState()` for reactive UI updates.
- **R-COMPOSE-006** SHOULD: Use `androidx.activity.compose.BackHandler` for declarative back navigation handling within composable screens.
- **R-COMPOSE-007** MUST NOT: New XML layout files MUST NOT be created in feature modules covered by this ADR scope.

### Verify

```bash
# Count @Composable functions in UI module
grep -r '@Composable' app/src/main/kotlin/com/x8bit/bitwarden/ui/ --include='*.kt' | wc -l

# Count androidx.compose.foundation.layout component usage
grep -r 'androidx.compose.foundation.layout' app/src/main/kotlin/ --include='*.kt' | grep -E '(Column|Row|Box|Spacer)' | wc -l

# Find screen files without @Composable annotation
find app/src/main/kotlin/com/x8bit/bitwarden/ui/ -name '*Screen.kt' -exec grep -L '@Composable' {} \;

# Detect new XML layout files in feature modules
find app/src/main/kotlin/com/x8bit/bitwarden/ui/ -name '*.xml' -type f
```

**Accept when:**
- All screen files (`*Screen.kt`) in the `ui/` module contain at least one `@Composable` function
- Layout composition uses `androidx.compose.foundation.layout` components rather than XML inflation
- No new XML layout files are created in feature modules covered by this ADR scope
- Screen and handler composables are logically separated with clear responsibility boundaries

<enforcement>
Claude Code MUST NOT skip or defer verification. All new UI screen implementations MUST be verified against these rules before acceptance.
</enforcement>
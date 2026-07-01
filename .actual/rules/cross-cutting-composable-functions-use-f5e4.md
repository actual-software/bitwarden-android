# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Composable Functions Use

These rules are ALWAYS ACTIVE for all Android UI screen implementations in `app/src/main/kotlin` UI packages, authentication feature module UI components, and any function that directly or indirectly emits Compose UI elements.

### Rules

- **R-COMPOSE-001** MUST: All UI screen implementations and handler components that emit Compose UI elements SHALL be annotated with `@Composable`.
- **R-COMPOSE-002** MUST: Import `androidx.compose.runtime.Composable` explicitly in all UI component files that declare composable functions.
- **R-COMPOSE-003** SHOULD: Use `androidx.compose.foundation.layout` components (Column, Row, Spacer, Box) as primary layout primitives for UI composition.
- **R-COMPOSE-004** SHOULD: Integrate `androidx.compose.runtime.remember` for state that should survive recomposition cycles.
- **R-COMPOSE-005** SHOULD: Follow PascalCase naming convention for Composable functions to distinguish them from regular functions.
- **R-COMPOSE-006** SHOULD: Maintain clear architectural boundaries by separating Composable UI functions from ViewModel and business logic layers.
- **R-COMPOSE-007** MAY: Composable functions MAY use `androidx.activity.compose` utilities (e.g., BackHandler) for platform integration when appropriate.

### Verify

```bash
# Count @Composable annotations in UI packages
grep -r '@Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Count explicit imports of androidx.compose.runtime.Composable
grep -r 'import androidx.compose.runtime.Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Find UI screen files missing @Composable annotation
find app/src/main/kotlin -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All UI screen files (matching `*Screen.kt` pattern) contain at least one `@Composable` annotated function
- Grep for `@Composable` annotation returns matches proportional to UI component count (minimum 3 files as baseline evidence)
- No UI component files emit visual elements without `@Composable` annotation
- All files declaring composable functions explicitly import `androidx.compose.runtime.Composable`

<enforcement>
Claude Code MUST NOT skip or defer verification of @Composable annotation presence and proper imports in UI component files.
</enforcement>
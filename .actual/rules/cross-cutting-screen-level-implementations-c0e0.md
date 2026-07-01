# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Screen Level Implementations

These rules are ALWAYS ACTIVE for all Android UI screen implementations in app/src/main/kotlin UI packages, authentication feature module UI components, and any function that directly or indirectly emits Compose UI elements.

### Rules

- **R-COMPOSE-001** MUST: Screen-level UI implementations MUST use androidx.compose.foundation.layout components (Column, Row, Spacer, etc.) for layout composition.
- **R-COMPOSE-002** MUST: All UI component files that emit visual elements MUST include the @Composable annotation on functions that compose UI.
- **R-COMPOSE-003** MUST: Import androidx.compose.runtime.Composable explicitly in all UI component files.
- **R-COMPOSE-004** SHOULD: Use androidx.compose.runtime.remember for state that should survive recomposition.
- **R-COMPOSE-005** SHOULD: Follow PascalCase naming convention for Composable functions to distinguish from regular functions.
- **R-COMPOSE-006** SHOULD: Separate Composable UI functions from ViewModel and business logic to maintain clear architectural boundaries.

### Verify

```bash
# Count @Composable annotations in UI packages
grep -r '@Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Count explicit imports of Composable annotation
grep -r 'import androidx.compose.runtime.Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Find UI screen files missing @Composable annotation
find app/src/main/kotlin -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All UI screen files (matching *Screen.kt pattern) contain at least one @Composable annotated function
- Grep for @Composable annotation returns matches proportional to UI component count (minimum 3 files as per evidence)
- No UI component files emit visual elements without @Composable annotation
- All UI component files contain explicit imports of androidx.compose.runtime.Composable

<enforcement>
Claude Code MUST NOT skip or defer verification. Build failure occurs if Composable functions violate compiler constraints. Code review rejection is required for UI functions missing @Composable annotation. Automated linting warnings flag missing androidx.compose.runtime.Composable imports.
</enforcement>
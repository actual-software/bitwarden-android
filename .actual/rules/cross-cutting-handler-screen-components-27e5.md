# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Handler Screen Components

These rules are ALWAYS ACTIVE for all Android UI screen implementations in app/src/main/kotlin UI packages, authentication feature module UI components, and any function that directly or indirectly emits Compose UI elements.

### Rules

- **R-COMPOSE-001** SHOULD: Handler and screen components SHOULD separate UI composition logic from business logic using ViewModel integration patterns.
- **R-COMPOSE-002** MUST: All UI component files MUST import androidx.compose.runtime.Composable explicitly.
- **R-COMPOSE-003** MUST: All functions that emit Compose UI elements MUST be annotated with @Composable.
- **R-COMPOSE-004** SHOULD: Composable functions SHOULD use PascalCase naming convention to distinguish from regular functions.
- **R-COMPOSE-005** SHOULD: UI composition SHOULD use androidx.compose.foundation.layout components (Column, Row, Spacer, Box) as primary layout primitives.
- **R-COMPOSE-006** SHOULD: State management SHOULD integrate androidx.compose.runtime.remember for state that should survive recomposition.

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
- All UI component files contain explicit androidx.compose.runtime.Composable imports

<enforcement>
Claude Code MUST NOT skip or defer verification. Build failure occurs if Composable functions violate compiler constraints. Code review rejection is required for UI functions missing @Composable annotation. Automated linting warnings flag missing androidx.compose.runtime.Composable imports.
</enforcement>
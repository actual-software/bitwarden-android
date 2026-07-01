# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Composable Files Import

These rules are ALWAYS ACTIVE for all Android UI screen implementations in app/src/main/kotlin UI packages, authentication feature module UI components, and any function that directly or indirectly emits Compose UI elements.

### Rules

- **R-COMPOSE-001** MUST: Composable UI files MUST import androidx.compose.runtime.Composable explicitly rather than relying on wildcard imports.

### Verify

```bash
# Count total @Composable annotations in UI packages
grep -r '@Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Count explicit imports of androidx.compose.runtime.Composable
grep -r 'import androidx.compose.runtime.Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Find UI component files missing @Composable annotation
find app/src/main/kotlin -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All UI screen files (matching *Screen.kt pattern) contain at least one @Composable annotated function
- Grep for @Composable annotation returns matches proportional to UI component count (minimum 3 files as per evidence)
- No UI component files emit visual elements without @Composable annotation
- Explicit imports of androidx.compose.runtime.Composable are present in all Composable UI files

<enforcement>
Claude Code MUST NOT skip or defer verification. Build failure occurs if Composable functions violate compiler constraints. Code review rejection is required for UI functions missing @Composable annotation. Automated linting warnings flag missing androidx.compose.runtime.Composable imports.
</enforcement>
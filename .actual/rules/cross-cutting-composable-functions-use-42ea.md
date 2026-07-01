# Adopt Jetpack Compose @Composable Annotation for UI Component Declaration: Composable Functions Use

These rules are ALWAYS ACTIVE for all Android UI screen implementations in app/src/main/kotlin UI packages, authentication feature module UI components, and any function that directly or indirectly emits Compose UI elements.

### Rules

- **R-COMPOSE-001** SHOULD: Composable functions SHOULD use androidx.compose.runtime.remember for state preservation across recompositions.

### Verify

```bash
# Count @Composable annotations in UI packages
grep -r '@Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Verify explicit imports of Composable annotation
grep -r 'import androidx.compose.runtime.Composable' app/src/main/kotlin --include='*.kt' | wc -l

# Find UI screen files missing @Composable annotation
find app/src/main/kotlin -name '*Screen.kt' -exec grep -L '@Composable' {} \;
```

**Accept when:**
- All UI screen files (matching *Screen.kt pattern) contain at least one @Composable annotated function
- Grep for @Composable annotation returns matches proportional to UI component count (minimum 3 files)
- No UI component files emit visual elements without @Composable annotation
- androidx.compose.runtime.Composable is explicitly imported in all UI component files

<enforcement>
Claude Code MUST NOT skip or defer verification. Automated static analysis via Compose compiler checks during build is mandatory. Code review checklist must require @Composable annotation for UI functions. CI pipeline grep verification must count @Composable usage in UI packages.
</enforcement>
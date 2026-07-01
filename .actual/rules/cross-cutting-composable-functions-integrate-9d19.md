# Adopt Jetpack Compose as Standard UI Framework for Android Screens: Composable Functions Integrate

These rules are ALWAYS ACTIVE for all UI screens in the app/src/main/kotlin/com/x8bit/bitwarden/ui/ module hierarchy, authentication feature screens, handlers, and new screen implementations across all feature modules.

### Rules

- **R-COMPOSE-001** MUST: Composable functions MUST integrate with androidx.compose.runtime utilities (remember, Composable annotation) for state management.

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

<enforcement>
Clause Code MUST NOT skip or defer verification. CI pipeline grep checks for @Composable annotation presence in *Screen.kt files are mandatory. Code review checklist verification of Compose usage in new UI implementations is required. Static analysis rules detecting XML layout inflation in new feature modules must pass.
</enforcement>
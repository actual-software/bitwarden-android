# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: State Updates Use

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the app module that manage UI state across configuration changes and lifecycle events.

### Rules

- **R-HILT-001** MUST: State updates MUST use mutableStateFlow.update with copy operations to ensure atomic, thread-safe state transitions.

### Verify

```bash
# Count @HiltViewModel annotations on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count mutableStateFlow.update usages
grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count Parcelable state classes
grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l

# Count viewModelScope usages for lifecycle management
grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
```

**Accept when:**
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management

<enforcement>
Claude Code MUST NOT skip or defer verification. All state update patterns in ViewModels must conform to the mutableStateFlow.update pattern with copy operations. Code review rejection is required for violations.
</enforcement>
# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Viewmodels Extend Baseviewmodel

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the app module, including UI state management for authentication flows, application-level state coordination, and state objects representing dialog states, loading states, and error states.

### Rules

- **R-HILT-VM-001** SHOULD: ViewModels SHOULD extend BaseViewModel when common functionality is required across multiple ViewModels.
- **R-HILT-VM-002** MUST: All ViewModel classes MUST be annotated with @HiltViewModel and use constructor injection for dependencies.
- **R-HILT-VM-003** MUST: State MUST be defined as immutable Parcelable data classes with all properties declared as val.
- **R-HILT-VM-004** MUST: All state mutations MUST use mutableStateFlow.update { it.copy(property = newValue) } pattern to ensure atomicity and prevent direct value assignment.
- **R-HILT-VM-005** MUST: Asynchronous operations MUST execute within viewModelScope for proper lifecycle management and coroutine cancellation.
- **R-HILT-VM-006** MUST: State MUST be exposed to UI as StateFlow using stateIn or asStateFlow to prevent external mutations.
- **R-HILT-VM-007** SHOULD: State classes SHOULD implement Parcelable interface for restoration support across process death.
- **R-HILT-VM-008** SHOULD: Complex state transitions SHOULD use sealed classes for variant states like dialogs and loading states.

### Verify

```bash
# Count @HiltViewModel annotations
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count mutableStateFlow.update usages
grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count Parcelable state classes
grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l

# Count viewModelScope usages
grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Detect direct MutableStateFlow value assignments (anti-pattern)
grep -r 'mutableStateFlow\.value\s*=' app/src/main/kotlin --include='*ViewModel.kt'
```

**Accept when:**
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management
- No direct MutableStateFlow value assignments are detected in the codebase

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All ViewModel implementations MUST comply with R-HILT-VM-002, R-HILT-VM-004, R-HILT-VM-005, and R-HILT-VM-006 as mandatory requirements. Violations MUST be flagged during code review and CI pipeline checks.
</enforcement>
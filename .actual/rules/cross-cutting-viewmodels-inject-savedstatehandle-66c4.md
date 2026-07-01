# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Viewmodels Inject Savedstatehandle

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the app module, including UI state management for authentication flows, application-level state coordination, and state objects representing dialog states, loading states, and error states.

### Rules

- **R-HILT-VM-001** MAY: ViewModels MAY inject SavedStateHandle to access navigation arguments and persist state across process death.
- **R-HILT-VM-002** MUST: All ViewModel classes MUST be annotated with @HiltViewModel and use constructor injection for dependencies.
- **R-HILT-VM-003** MUST: State MUST be defined as immutable Parcelable data classes with all properties declared as val.
- **R-HILT-VM-004** MUST: All state mutations MUST use mutableStateFlow.update { it.copy(property = newValue) } pattern to ensure atomicity and prevent direct value assignments.
- **R-HILT-VM-005** MUST: Asynchronous operations MUST execute within viewModelScope for proper lifecycle management and coroutine cancellation.
- **R-HILT-VM-006** MUST: State exposed to UI MUST be as StateFlow using stateIn or asStateFlow to prevent external mutations.
- **R-HILT-VM-007** SHOULD: Complex state transitions SHOULD use sealed classes for variant states such as dialogs and loading states.
- **R-HILT-VM-008** SHOULD: ViewModels SHOULD initialize MutableStateFlow with initial state from SavedStateHandle or default values.

### Verify

```bash
# Verify @HiltViewModel annotation presence
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Verify mutableStateFlow.update pattern usage
grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Verify Parcelable state classes
grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l

# Verify viewModelScope usage
grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
```

**Accept when:**
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management
- State exposed to UI is declared as StateFlow, not MutableStateFlow
- No direct assignments to mutableStateFlow.value property are present

<enforcement>
Claude Code MUST NOT skip or defer verification of these rules. All ViewModel implementations MUST comply with R-HILT-VM-002, R-HILT-VM-003, R-HILT-VM-004, R-HILT-VM-005, and R-HILT-VM-006 before code review approval.
</enforcement>
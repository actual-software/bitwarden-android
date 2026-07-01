# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Viewmodels Annotated Hiltviewmodel

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the app module, including UI state management for authentication flows, application-level state coordination, and state objects representing dialog states, loading states, and error states.

### Rules

- **R-HILT-VM-001** MUST: All ViewModels MUST be annotated with @HiltViewModel to enable dependency injection through Hilt framework.
- **R-HILT-VM-002** MUST: State updates MUST use mutableStateFlow.update with copy operations rather than direct value assignment to ensure atomicity and thread-safety.
- **R-HILT-VM-003** MUST: State classes MUST implement Parcelable interface for restoration support across process death.
- **R-HILT-VM-004** MUST: Asynchronous operations MUST execute within viewModelScope for proper lifecycle management and coroutine cancellation.
- **R-HILT-VM-005** SHOULD: State SHOULD be exposed to UI as StateFlow using stateIn or asStateFlow to prevent external mutations.
- **R-HILT-VM-006** SHOULD: State SHOULD be defined as immutable data classes (val properties) with sealed classes for variant states like dialogs.

### Verify

```bash
# Count @HiltViewModel annotations in ViewModel files
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count mutableStateFlow.update usages
grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count Parcelable state classes
grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l

# Count viewModelScope usages
grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
```

**Accept when:**
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules during code review and CI pipeline checks.
</enforcement>
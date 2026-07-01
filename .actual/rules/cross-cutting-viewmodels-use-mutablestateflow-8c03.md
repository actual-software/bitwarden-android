# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Viewmodels Use Mutablestateflow

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the codebase, specifically targeting UI state management for authentication flows, application-level state coordination, and state objects representing dialog states, loading states, and error states.

### Rules

- **R-HILT-VM-001** MUST: ViewModels MUST use MutableStateFlow to hold UI state and expose it as immutable StateFlow to UI consumers.
- **R-HILT-VM-002** MUST: Annotate ViewModel classes with @HiltViewModel and inject dependencies via @Inject constructor.
- **R-HILT-VM-003** MUST: Define state as a Parcelable data class with all properties immutable (val); use sealed classes for variant states like dialogs.
- **R-HILT-VM-004** MUST: Use mutableStateFlow.update { it.copy(property = newValue) } for all state mutations to ensure atomicity.
- **R-HILT-VM-005** MUST: Launch coroutines within viewModelScope for asynchronous operations; update state in response to results.
- **R-HILT-VM-006** MUST: Expose state to UI as StateFlow using stateIn or asStateFlow to prevent external mutations.
- **R-HILT-VM-007** SHOULD: Implement state classes with Parcelable interface for restoration support across process death.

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
Clause Code MUST NOT skip or defer verification. Violations detected by static analysis rules or code review must be addressed before merge.
</enforcement>
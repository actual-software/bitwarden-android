# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: State Classes Implemented

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the codebase, specifically for UI state management in authentication flows, application-level state coordination, and state objects representing dialog states, loading states, and error states.

### Rules

- **R-HILT-001** MUST: State classes MUST be implemented as Parcelable data classes to support state restoration via SavedStateHandle.
- **R-HILT-002** MUST: All ViewModel classes MUST be annotated with @HiltViewModel and use constructor injection for dependencies.
- **R-HILT-003** MUST: State updates MUST use mutableStateFlow.update with copy operations rather than direct value assignment to ensure atomicity.
- **R-HILT-004** MUST: All state properties MUST be immutable (val) within state data classes.
- **R-HILT-005** MUST: Asynchronous operations within ViewModels MUST execute within viewModelScope for proper lifecycle management.
- **R-HILT-006** SHOULD: State SHOULD be exposed to UI as StateFlow using stateIn or asStateFlow to prevent external mutations.
- **R-HILT-007** SHOULD: Complex state variants like dialogs SHOULD use sealed classes for type-safe representation.

### Verify

```bash
# Count @HiltViewModel annotations on ViewModel classes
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
- State classes define all properties as immutable (val)
- State is exposed to UI as StateFlow to prevent external mutations

<enforcement>
Clause Code MUST NOT skip or defer verification of these rules during code review and CI pipeline checks. Violations MUST result in build warnings for missing @HiltViewModel annotations, code review rejection for non-compliant state updates, and architecture review requirements for non-Parcelable state classes.
</enforcement>
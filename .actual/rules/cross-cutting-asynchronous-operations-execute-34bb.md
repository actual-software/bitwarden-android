# Adopt Hilt ViewModel with MutableStateFlow Update Pattern for State Management: Asynchronous Operations Execute

These rules are ALWAYS ACTIVE for all Android ViewModel implementations in the codebase that manage UI state through Hilt dependency injection and MutableStateFlow patterns.

### Rules

- **R-ASYNC-001** MUST: Asynchronous operations MUST execute within viewModelScope to ensure proper lifecycle management and cancellation.

### Verify

```bash
# Count @HiltViewModel annotations on ViewModel classes
grep -r '@HiltViewModel' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count mutableStateFlow.update usages for state mutations
grep -r 'mutableStateFlow\.update' app/src/main/kotlin --include='*ViewModel.kt' | wc -l

# Count Parcelable state classes
grep -r ': Parcelable' app/src/main/kotlin --include='*State.kt' | wc -l

# Count viewModelScope usages for async operations
grep -r 'viewModelScope' app/src/main/kotlin --include='*ViewModel.kt' | wc -l
```

**Accept when:**
- All ViewModel classes contain @HiltViewModel annotation and use constructor injection
- State updates use mutableStateFlow.update with copy operations rather than direct value assignment
- State classes implement Parcelable interface for restoration support
- Asynchronous operations execute within viewModelScope for proper lifecycle management

<enforcement>
Clause Code MUST NOT skip or defer verification of R-ASYNC-001 compliance. All asynchronous operations in ViewModels must be scoped to viewModelScope to guarantee proper cancellation and lifecycle alignment.
</enforcement>
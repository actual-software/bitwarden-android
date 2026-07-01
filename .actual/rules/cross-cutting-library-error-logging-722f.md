# Standardize console.error and Response.error for Error Logging in Libraries: Library Error Logging

These rules are ALWAYS ACTIVE for library modules in TypeScript (Node.js environments) and Kotlin (Retrofit-based HTTP clients) that serve as integration points and are designed for reuse across multiple applications or services.

### Rules

- **R-LIB-ERR-001** MUST_NOT: Library error logging MUST NOT depend on application-specific logging frameworks or configurations that would create tight coupling between library and consumer.

### Verify

```bash
# Check for console.error usage in TypeScript libraries
grep -r "console\.error" --include="*.ts" --include="*.js" src/ | grep -v "node_modules"

# Check for Response.error usage in Kotlin libraries
grep -r "Response\.error" --include="*.kt" src/ | head -20

# Verify no external logging framework imports in library code
grep -r "import.*logging" --include="*.ts" --include="*.kt" src/ | grep -v "obs.logging" | wc -l
```

**Accept when:**
- Library code uses console.error (TypeScript) or Response.error (Kotlin) for error logging without importing external logging frameworks
- Error log statements include contextual information (operation name, error type, or source identifier)
- No dependencies on external logging libraries (winston, pino, log4j, slf4j) appear in library package manifests or import statements
- For TypeScript libraries: error messages use descriptive prefixes identifying library name, operation, and error category (e.g., 'Tool error (${toolName}):', 'Fatal error:')
- For Kotlin libraries: Response.error uses appropriate HTTP status codes and JSON-formatted error messages

<enforcement>
Clause R-LIB-ERR-001 verification is mandatory. Code review MUST check for platform-native error logging mechanisms. CI pipeline MUST flag external logging framework dependencies in library modules. Violations require removal of external logging dependencies and migration to platform-native mechanisms. Exceptions require technical lead or architecture review approval and documentation in library README.
</enforcement>
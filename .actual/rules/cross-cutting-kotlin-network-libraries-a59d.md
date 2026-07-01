# Standardize console.error and Response.error for Error Logging in Libraries: Kotlin Network Libraries

These rules are ALWAYS ACTIVE for library modules in TypeScript (Node.js environments) and Kotlin (Retrofit-based network layers) designed for reuse across multiple applications or services.

### Rules

- **R-20-001** SHOULD: Kotlin network libraries SHOULD use Response.error with appropriate HTTP status codes and JSON-formatted error messages for API-layer error responses.
- **R-20-002** SHOULD: TypeScript libraries SHOULD use console.error with descriptive prefixes that identify the library name, operation, and error category (e.g., 'Tool error (${toolName}):', 'Fatal error:').
- **R-20-003** MUST: Library error messages MUST include sufficient context to enable debugging without requiring source code access: operation identifiers, input validation failures, exception types, and error codes.
- **R-20-004** MUST: Library modules MUST NOT introduce external logging framework dependencies (winston, pino, log4j, slf4j) for error logging.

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
- Error messages include actionable context such as operation name, input parameters, or error codes

<enforcement>
Clause Code MUST NOT skip or defer verification. Dependency analysis in CI pipeline MUST flag external logging framework dependencies in library modules. Code review MUST verify use of platform-native error logging mechanisms and presence of contextual information in error messages.
</enforcement>
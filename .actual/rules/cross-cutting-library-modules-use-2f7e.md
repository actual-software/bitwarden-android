# Standardize console.error and Response.error for Error Logging in Libraries: Library Modules Use

These rules are ALWAYS ACTIVE for library modules in TypeScript (Node.js environments) and Kotlin (Retrofit-based HTTP clients) that serve as integration points or are designed for reuse across multiple applications or services.

### Rules

- **R-20-001** MUST: Library modules MUST use platform-native error logging mechanisms (console.error for TypeScript/Node.js, Response.error for Kotlin/Retrofit) rather than introducing external logging framework dependencies.

### Verify

```bash
# Check for console.error usage in TypeScript library code
grep -r "console\.error" --include="*.ts" --include="*.js" src/ | grep -v "node_modules"

# Check for Response.error usage in Kotlin library code
grep -r "Response\.error" --include="*.kt" src/ | head -20

# Verify no external logging framework imports in library modules
grep -r "import.*logging" --include="*.ts" --include="*.kt" src/ | grep -v "obs.logging" | wc -l
```

**Accept when:**
- Library code uses console.error (TypeScript) or Response.error (Kotlin) for error logging without importing external logging frameworks
- Error log statements include contextual information (operation name, error type, or source identifier)
- No dependencies on external logging libraries (winston, pino, log4j, slf4j) appear in library package manifests or import statements
- Error messages include actionable context such as operation identifiers, input validation failures, exception types, and error codes

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist and CI pipeline dependency analysis are mandatory before accepting library code changes.
</enforcement>
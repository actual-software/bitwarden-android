# Standardize console.error and Response.error for Error Logging in Libraries: Typescript Libraries Use

These rules are ALWAYS ACTIVE for TypeScript library modules running in Node.js environments and Kotlin libraries using Retrofit for HTTP client functionality, designed for reuse across multiple applications or services.

### Rules

- **R-20-001** SHOULD: TypeScript libraries SHOULD use console.error with descriptive prefixes (e.g., 'Tool error (${name}):', 'Fatal error:') to distinguish error severity and context.

### Verify

```bash
# Check for console.error usage in TypeScript library code
grep -r "console\.error" --include="*.ts" --include="*.js" src/ | grep -v "node_modules"

# Check for Response.error usage in Kotlin code
grep -r "Response\.error" --include="*.kt" src/ | head -20

# Verify no external logging framework imports in library code
grep -r "import.*logging" --include="*.ts" --include="*.kt" src/ | grep -v "obs.logging" | wc -l
```

**Accept when:**
- Library code uses console.error (TypeScript) or Response.error (Kotlin) for error logging without importing external logging frameworks
- Error log statements include contextual information (operation name, error type, or source identifier)
- No dependencies on external logging libraries (winston, pino, log4j, slf4j) appear in library package manifests or import statements
- Error messages include descriptive prefixes identifying library name, operation, and error category

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist must verify use of platform-native error logging mechanisms. Dependency analysis in CI pipeline must flag external logging framework dependencies in library modules. Grep-based verification commands must check for console.error and Response.error patterns in library code.
</enforcement>
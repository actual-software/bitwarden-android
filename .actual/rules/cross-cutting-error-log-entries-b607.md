# Standardize console.error and Response.error for Error Logging in Libraries: Error Log Entries

These rules are ALWAYS ACTIVE for library modules in TypeScript (Node.js environments) and Kotlin (Retrofit-based HTTP clients) that implement error logging using platform-native error reporting mechanisms.

### Rules

- **R-20-001** MUST: Error log entries MUST include contextual information identifying the error source (tool name, operation type, or error category).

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

<enforcement>
Claude Code MUST NOT skip or defer verification. Code review checklist and CI pipeline dependency analysis are mandatory before acceptance.
</enforcement>
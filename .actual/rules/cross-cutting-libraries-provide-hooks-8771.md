# Standardize console.error and Response.error for Error Logging in Libraries: Libraries Provide Hooks

These rules are ALWAYS ACTIVE for library modules in TypeScript (Node.js environments) and Kotlin (Retrofit-based HTTP clients) that serve as integration points across multiple applications or services.

### Rules

- **R-20-005** MAY: Libraries MAY provide hooks or callbacks for consumers to integrate custom logging implementations while maintaining default platform-native error logging.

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
- Error messages include actionable context such as operation identifiers, input validation failures, exception types, and error codes

<enforcement>
Code review MUST verify use of platform-native error logging mechanisms. Dependency analysis in CI pipeline MUST flag external logging framework dependencies in library modules. Violations require code review feedback requesting removal of external logging dependencies and migration to platform-native mechanisms. Architecture review is required for libraries that cannot use platform-native error logging due to runtime constraints. Approved exceptions MUST be documented in library README with justification.
</enforcement>
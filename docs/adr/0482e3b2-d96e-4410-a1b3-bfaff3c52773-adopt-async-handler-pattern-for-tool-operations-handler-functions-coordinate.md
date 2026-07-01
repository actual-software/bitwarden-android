# Adopt Async Handler Pattern for Tool Operations: Handler Functions Coordinate

Status: proposed
Date: 2024-01-09
Deciders: Detection Pipeline (automated)

## Activation

This ADR is ACTIVE for all tool implementations in the android-device-server MCP service.

## Context

- The android-device-server MCP service implements multiple tool operations (capture, tap-at, find-element-pipeline) that interact with external Android Debug Bridge (adb) processes and file system operations
- Tool operations require coordination of asynchronous I/O including process execution, file reads/writes, and validation steps that cannot block the event loop
- Each tool exports a handler function that serves as the primary entry point for tool invocation, establishing a consistent interface pattern across the codebase
- The codebase uses Zod for input validation schemas and node:path/node:fs for file system operations, requiring async coordination between validation and execution phases

## Problem Statement

Tool operations in the android-device-server require a consistent concurrency model that coordinates asynchronous validation, external process execution, and file system operations without blocking the Node.js event loop, while maintaining a uniform interface pattern across all tool implementations.

## Decision

1. MUST: Handler functions MUST coordinate asynchronous operations including validation, adb process execution, and file system I/O using async/await patterns

## Policy Block

- MUST Handler functions MUST coordinate asynchronous operations including validation, adb process execution, and file system I/O using async/await patterns

In scope:
- All tool implementations in the android-device-server/src/tools directory
- Handler functions that coordinate adb process execution
- Operations involving file system reads/writes via node:fs
- Tool entry points exported for MCP service consumption

Out of scope:
- Utility functions that do not serve as tool entry points
- Synchronous helper functions for data transformation
- Type definitions and interface declarations
- Test harness and mock implementations

Exceptions:
- EXC-001: Pure computational functions that perform synchronous transformations without I/O

## Rationale

- The evidence shows consistent use of async handler functions (capture, tapAt, findElementWithObstruction) across 3 tool implementations, indicating an established pattern for coordinating asynchronous operations
- All detected tools import adb utilities and validation modules, requiring async coordination between validation, process execution, and result handling
- The handler pattern provides a uniform interface for tool invocation while encapsulating the complexity of async I/O coordination with external processes and file systems
- Using async/await patterns prevents event loop blocking and enables proper error propagation in the Node.js runtime environment

## Consequences

Positive:
- Consistent interface pattern across all tool implementations improves code maintainability and developer onboarding
- Non-blocking async operations ensure the MCP service remains responsive during long-running adb operations
- Separation of validation and execution phases enables early input rejection before expensive I/O operations
- Async/await syntax provides clear error handling and control flow compared to callback-based patterns

Negative:
- Async handler pattern adds complexity compared to synchronous implementations for simple operations
- Requires developers to understand Promise semantics and async/await error handling
- Potential for unhandled promise rejections if error handling is not properly implemented
- Debugging async call stacks can be more challenging than synchronous execution flows

## Alternatives

- Synchronous handler functions with blocking I/O operations (rejected)
  Rejected because: Blocking I/O would freeze the Node.js event loop during adb process execution and file operations, making the service unresponsive to concurrent requests
  When valid: Only appropriate for pure computational functions without I/O dependencies
- Callback-based asynchronous pattern using Node.js callback conventions (rejected)
  Rejected because: Callback patterns lead to nested callback hell and more complex error handling compared to async/await syntax available in modern Node.js
  When valid: Legacy codebases or when targeting very old Node.js versions without async/await support
- Event emitter pattern for tool operations (rejected)
  Rejected because: Event emitters add unnecessary complexity for request-response tool operations that have clear start and end points
  When valid: Appropriate for streaming operations or long-running processes with multiple intermediate events

## Risks

- Unhandled promise rejections in handler functions could crash the Node.js process or leave operations in inconsistent states
  Mitigation: Implement comprehensive try-catch blocks in all async handlers and configure Node.js to log unhandled rejections. Add integration tests that verify error handling paths.
  Owner: Engineering team
- Long-running adb operations could accumulate pending promises and exhaust memory if not properly managed
  Mitigation: Implement timeouts for all adb operations and add monitoring for pending promise counts. Consider implementing operation queuing with concurrency limits.
  Owner: Engineering team
- Inconsistent error handling patterns across handlers could lead to unpredictable failure modes
  Mitigation: Establish standard error handling patterns and document them. Create shared error handling utilities that all handlers can use.
  Owner: Engineering team

## Implementation Notes

- All new tool implementations should follow the pattern: export an async function that accepts validated parameters and returns a Promise of the operation result
- Use Zod schemas defined at module level for input validation, and validate before entering the async handler logic
- Import adb utilities and file system operations from their respective modules (../adb/adb.js, node:fs, node:path) and await their results
- Ensure all async handlers have proper error handling with try-catch blocks and meaningful error messages that include context about the failed operation

## Continuation Context


Verify commands:
- grep -r 'export.*async.*function' .claude/mcp/android-device-server/src/tools/ | wc -l
- grep -r 'await.*adb\.' .claude/mcp/android-device-server/src/tools/ | wc -l
- grep -r 'z\.object({' .claude/mcp/android-device-server/src/tools/ | wc -l

Accept when:
- All tool files in src/tools/ export at least one async handler function
- All handlers that call adb operations use await for process coordination
- All tool modules define Zod validation schemas for input parameters

## Enforcement

- Verified by: Code review checklist requiring async handler pattern for new tools
- Verified by: ESLint rules detecting synchronous I/O operations in tool handlers
- Verified by: Integration tests verifying non-blocking behavior under concurrent load
- Violation handling: Code review rejection for synchronous I/O in handler functions
- Violation handling: CI pipeline failure on ESLint violations for blocking operations
- Violation handling: Automated comments on PRs identifying missing async/await patterns
- Exception process: Document exception rationale in ADR amendment or inline code comments
- Exception process: Obtain tech lead approval for synchronous operations in tool handlers
- Exception process: Add exception to ESLint configuration with justification comment
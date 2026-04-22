# Command Line Executor

<cite>
**Referenced Files in This Document**
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [security.md](file://docs/en/security.md)
- [permission-system.md](file://docs/en/permission-system.md)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the Command Line Executor responsible for safe, controlled execution of external commands. It covers command parsing and validation, environment and working directory handling, process isolation, timeouts, output capture, and security controls against command injection and privilege escalation. Practical usage patterns are included for executing system commands, capturing stdout/stderr, interactive-like workflows, lifecycle management, error handling, monitoring, and debugging.

## Project Structure
The Command Line Executor resides in the core library and integrates with permission and logging systems. It is invoked by tools and exposed via a simple web controller for status reporting.

```mermaid
graph TB
subgraph "Core Executors"
CL["CommandLineExecutor.cs"]
EB["ExecutorBase.cs"]
ER["ExecutorRequest.cs"]
ERes["ExecutorResult.cs"]
end
subgraph "Security"
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
ACL["GlobalACL.cs"]
SL["ServiceLocator.cs"]
end
subgraph "Logging"
LM["LogManager.cs"]
end
subgraph "Integration"
ST["SystemTool.cs"]
EC["ExecutorController.cs"]
end
ST --> CL
CL --> PM
PM --> ACL
CL --> LM
CL --> SL
EB -. "base for other executors" .- CL
EC --> |"status"| CL
```

**Diagram sources**
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [LogManager.cs:21-343](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L343)
- [SystemTool.cs:23-259](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L259)
- [ExecutorController.cs:17-61](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L17-L61)

**Section sources**
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [SystemTool.cs:23-259](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L259)
- [ExecutorController.cs:17-61](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L17-L61)

## Core Components
- CommandLineExecutor: Static executor that validates commands, enforces timeouts, captures outputs, and runs commands via platform shells.
- ExecutorRequest: Unified request model carrying caller identity, resource path (command), operation type, and parameters.
- ExecutorResult: Unified result model with success flag, output, error message, and exit code.
- PermissionManager and GlobalACL: Permission enforcement pipeline for command execution.
- ServiceLocator: Central registry for services and per-being PermissionManager instances.
- LogManager: Centralized logging infrastructure used by the executor.

**Section sources**
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [LogManager.cs:21-343](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L343)

## Architecture Overview
The Command Line Executor is invoked by tools (e.g., SystemTool) which construct an ExecutorRequest and call the static Execute method. The executor validates the command, checks permissions, spawns a subprocess, captures outputs, enforces timeouts, and returns a unified result.

```mermaid
sequenceDiagram
participant Tool as "SystemTool"
participant Exec as "CommandLineExecutor"
participant Perm as "PermissionManager"
participant Proc as "Process"
participant Log as "LogManager"
Tool->>Exec : Execute(request, timeout?)
Exec->>Perm : CheckPermission(callerId, CommandLine, command)
Perm-->>Exec : Allowed/Denied
alt Allowed
Exec->>Proc : Start(cmd.exe or bash, redirect stdout/stderr)
Proc-->>Exec : StandardOutput, StandardError
Exec->>Exec : WaitForExit(timeout)
alt Timed out
Exec->>Proc : Kill()
Exec-->>Tool : ExecutorResult.Failed("timed out")
else Completed
Exec-->>Tool : ExecutorResult.Successful(output, exitCode)
end
else Denied
Exec-->>Tool : ExecutorResult.Failed("denied")
end
Exec->>Log : Log.Info/Warn/Error(...)
```

**Diagram sources**
- [SystemTool.cs:76-115](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L115)
- [CommandLineExecutor.cs:36-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L133)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

## Detailed Component Analysis

### Command Parsing and Validation
- Input validation: Rejects empty or whitespace-only commands.
- Injection prevention: Scans for dangerous separators that could enable multi-command execution. If found, the operation fails immediately with a warning log.
- Cross-platform shell selection: Uses cmd.exe on Windows and bash on Unix-like systems. The command is passed as a single argument to the shell to avoid shell metacharacter interpretation.

```mermaid
flowchart TD
Start(["Receive command"]) --> Empty{"Empty or whitespace?"}
Empty --> |Yes| FailEmpty["Return Failed('Command is empty')"]
Empty --> |No| Scan["Scan for dangerous separators"]
Scan --> Found{"Dangerous separator found?"}
Found --> |Yes| LogWarn["Log warning"] --> Deny["Return Failed(dangerous separator)"]
Found --> |No| Shell["Select shell (cmd.exe or bash)"]
Shell --> Run["Start process with redirected stdout/stderr"]
Run --> Exit(["Return result"])
```

**Diagram sources**
- [CommandLineExecutor.cs:56-101](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L101)
- [CommandLineExecutor.cs:135-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L135-L150)

**Section sources**
- [CommandLineExecutor.cs:56-101](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L101)
- [CommandLineExecutor.cs:135-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L135-L150)

### Argument Validation and Environment Management
- Arguments are passed as a single command string to the shell. There is no explicit argument splitting; the shell interprets the command according to its own rules.
- Environment variables are inherited from the current process context. The executor does not modify environment variables.
- Working directory is inherited from the current process context. The executor does not change the working directory.

Practical notes:
- To safely pass arguments, quote and escape appropriately within the command string.
- If a specific working directory is required, set it in the command itself (e.g., cd and then run the command) or manage it externally.

**Section sources**
- [CommandLineExecutor.cs:77-101](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L77-L101)

### Process Isolation, Resource Limits, and Timeouts
- Process isolation: The executor starts a separate process per command and redirects stdout/stderr. It does not impose CPU/memory quotas.
- Timeouts: Two timeout mechanisms:
  - Outer timeout via Task.Wait(timeout) in Execute.
  - Inner wait via WaitForExit(timeout) when collecting outputs. If exceeded, the process is terminated.
- Output capture: Captures both stdout and stderr, concatenating them into a single output string with precedence rules.

```mermaid
flowchart TD
A["Start process"] --> B["Read stdout/stderr"]
B --> C["WaitForExit(timeout)"]
C --> D{"Exited within timeout?"}
D --> |Yes| E["Assemble output<br/>ExitCode=0?"]
D --> |No| F["Kill process"]
F --> G["Return Failed('timed out')"]
E --> H["Return Successful/Failure"]
```

**Diagram sources**
- [CommandLineExecutor.cs:103-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L103-L133)

**Section sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:109-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L109-L133)

### Security Considerations
- Command injection prevention: Detects dangerous separators and rejects commands containing them.
- Path validation: Not implemented in the executor; rely on higher-level policies and callbacks.
- Privilege escalation protection: The executor does not elevate privileges; it runs under the effective identity of the hosting process.
- Permission gating: The executor consults the caller’s PermissionManager, which follows a multi-level policy (frequency cache, callback, curator IM, global ACL).

```mermaid
classDiagram
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
+Owner : SiliconBeingBase
+IsCurator : bool
+GlobalAcl : GlobalACL
}
class GlobalACL {
+Query(type, resource) PermissionResult?
+AddRule(rule)
+RemoveRule(type, prefix)
}
class ServiceLocator {
+GetPermissionManager(beingId) PermissionManager?
}
class CommandLineExecutor {
-CheckPermission(request) bool
}
CommandLineExecutor --> PermissionManager : "queries"
PermissionManager --> GlobalACL : "fallback when needed"
ServiceLocator --> PermissionManager : "provides"
```

**Diagram sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [ServiceLocator.cs:108-119](file://src/SiliconLife.Core/ServiceLocator.cs#L108-L119)
- [CommandLineExecutor.cs:152-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L152-L160)

**Section sources**
- [CommandLineExecutor.cs:65-71](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L65-L71)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [security.md:90-119](file://docs/en/security.md#L90-L119)

### Practical Examples

#### Executing a system command
- Construct an ExecutorRequest with Type set to the operation identifier and ResourcePath as the command string.
- Call CommandLineExecutor.Execute(request, optional timeout).
- Inspect ExecutorResult.Success, Output, Error, and ExitCode.

Example usage path:
- [SystemTool.cs:107-115](file://src/SiliconLife.Default/Tools/SystemTool.cs#L107-L115)

**Section sources**
- [SystemTool.cs:76-115](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L115)
- [ExecutorResult.cs:49-63](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L49-L63)

#### Capturing stdout and stderr
- The executor reads both streams and merges them into a single output string. If both are present, they are combined with a newline separator.
- Exit code is captured and returned.

Example usage path:
- [CommandLineExecutor.cs:106-117](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L106-L117)

**Section sources**
- [CommandLineExecutor.cs:106-117](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L106-L117)

#### Interactive processes
- The executor does not support interactive stdin. For interactive needs, orchestrate a wrapper or use a different mechanism outside the executor’s scope.

**Section sources**
- [CommandLineExecutor.cs:80-101](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L80-L101)

#### Managing process lifecycles
- The executor starts the process, waits for completion up to a timeout, and kills the process if it exceeds the timeout.
- Logs are emitted at Info/Warn/Error levels depending on outcome.

Example usage path:
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

**Section sources**
- [CommandLineExecutor.cs:109-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L109-L133)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

### Permission Pipeline and Enforcement
- PermissionManager evaluates decisions across multiple layers: frequency cache, callback, curator IM, and global ACL.
- For command-line operations, PermissionType.CommandLine is used.
- The executor calls CheckPermission and proceeds only if allowed.

```mermaid
flowchart TD
Req["PermissionManager.CheckPermission(callerId, CommandLine, command)"]
FC["UserFrequencyCache query"]
CB["IPermissionCallback Evaluate"]
CU["Curator -> IPermissionAskHandler"]
GA["GlobalACL Query"]
DENY["Deny by default"]
Req --> FC
FC --> |Allowed/Denied| Done
FC --> |Undecided| CB
CB --> |Allowed/Denied| Done
CB --> |AskUser| CU
CU --> |Allowed/Denied| Done
CU --> |No handler| GA
GA --> |Allowed/Denied| Done
GA --> |No match| DENY
Done["Decision"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Dependency Analysis
- CommandLineExecutor depends on:
  - PermissionManager via ServiceLocator for permission checks.
  - LogManager for structured logging.
  - System.Diagnostics.Process for spawning and controlling child processes.
- SystemTool depends on CommandLineExecutor to implement system queries.
- ExecutorController exposes a status endpoint for executors.

```mermaid
graph LR
ST["SystemTool.cs"] --> CL["CommandLineExecutor.cs"]
CL --> PM["PermissionManager.cs"]
PM --> SL["ServiceLocator.cs"]
CL --> LM["LogManager.cs"]
EC["ExecutorController.cs"] --> CL
```

**Diagram sources**
- [SystemTool.cs:76-115](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L115)
- [CommandLineExecutor.cs:152-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L152-L160)
- [ServiceLocator.cs:108-119](file://src/SiliconLife.Core/ServiceLocator.cs#L108-L119)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

**Section sources**
- [SystemTool.cs:76-115](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L115)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

## Performance Considerations
- Timeout tuning: Adjust the Execute(timeout) parameter to balance responsiveness and long-running tasks.
- Output size: Very large outputs are truncated in logs; consider streaming or limiting command output.
- Concurrency: The executor is single-threaded per invocation; avoid overlapping heavy commands to prevent contention.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Operation timed out: Increase timeout or optimize the underlying command. The executor kills the process upon timeout.
- Command failed with non-zero exit code: Inspect Error and ExitCode in the result; verify command correctness and permissions.
- Permission denied: Review the permission pipeline (frequency cache, callback, curator, global ACL).
- Unexpected output: Ensure the command is properly quoted; remember the executor passes the command as a single argument to the shell.

Debugging steps:
- Enable appropriate log levels to capture Info/Warn/Error messages from the executor.
- Verify the command string and confirm it does not contain dangerous separators.
- Confirm the caller’s PermissionManager allows the operation.

**Section sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:109-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L109-L133)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)

## Conclusion
The Command Line Executor provides a secure, timeout-controlled pathway for executing external commands. It enforces strict input validation, integrates with a robust permission pipeline, and offers predictable output capture. By combining these capabilities with careful command construction and permission configuration, you can reliably and safely execute system commands within the system’s security boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- Execute(request, timeout?): Executes a command with timeout and returns a unified result.
- ExecutorRequest: Holds CallerId, ResourcePath (command), Type, and Parameters.
- ExecutorResult: Holds Success, Output, Error, and ExitCode.

**Section sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
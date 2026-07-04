# Command Line Executor

<cite>
**Referenced Files in This Document**
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [ForbiddenProcessPlugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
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
This document explains the CommandLineExecutor, a secure and controlled mechanism for executing external command-line processes initiated by AI tools. It covers process isolation, parameter validation, environment constraints, resource limits (time), monitoring, graceful termination, output capture, and the security model including permission checks and injection protection. It also provides usage examples and guidance on preventing arbitrary code execution and protecting system resources.

## Project Structure
The CommandLineExecutor is part of the core executor subsystem and integrates with the permission and service infrastructure:
- Executors define safe boundaries for AI-initiated operations.
- The permission system enforces access control via per-being PermissionManager and Global ACLs.
- Tools such as SystemTool demonstrate safe usage patterns through the executor.

```mermaid
graph TB
subgraph "Executors"
CLE["CommandLineExecutor"]
EB["ExecutorBase"]
ERQ["ExecutorRequest"]
ERR["ExecutorResult"]
end
subgraph "Security"
PM["PermissionManager"]
GACL["GlobalACL"]
PT["PermissionType"]
end
subgraph "Services"
SL["ServiceLocator"]
end
subgraph "Consumers"
ST["SystemTool"]
DEMO["ForbiddenProcessPlugin (demo)"]
end
ST --> CLE
DEMO -.-> CLE
CLE --> SL
SL --> PM
PM --> GACL
PM --> PT
EB --> ERQ
EB --> ERR
```

**Diagram sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [ForbiddenProcessPlugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [ForbiddenProcessPlugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)

## Core Components
- CommandLineExecutor: Static entry point to execute commands safely with timeout enforcement, output capture, and dangerous separator detection.
- ExecutorRequest: Unified request model carrying caller identity, operation type, resource path, and parameters.
- ExecutorResult: Standardized result with success flag, output, error message, and exit code.
- ExecutorBase: Base class providing common execution semantics (timeout, queueing, lifecycle) for executors.
- PermissionManager and GlobalACL: Enforce per-being permissions and global allow/deny rules.
- ServiceLocator: Central registry used to obtain the caller’s PermissionManager.

Key responsibilities:
- Validate inputs and reject unsafe constructs.
- Execute under a controlled shell with redirected I/O.
- Enforce timeouts and terminate long-running processes.
- Return structured results for consumers.

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

## Architecture Overview
The executor sits between AI tools and the OS shell. It validates requests, applies permission checks, executes commands in isolated shells, captures outputs, and returns standardized results.

```mermaid
sequenceDiagram
participant Tool as "SystemTool"
participant Exec as "CommandLineExecutor"
participant SL as "ServiceLocator"
participant PM as "PermissionManager"
participant Shell as "OS Shell"
participant Proc as "External Process"
Tool->>Exec : Execute(request, timeout?)
Exec->>SL : GetPermissionManager(callerId)
SL-->>Exec : PermissionManager?
Exec->>PM : CheckPermission(callerId, CommandLine, ResourcePath)
PM-->>Exec : Allowed/Denied
alt Allowed
Exec->>Shell : Start with /c or -c and redirected I/O
Shell->>Proc : Launch external command
Proc-->>Shell : stdout/stderr streams
Shell-->>Exec : Output captured
Exec->>Exec : Wait with timeout; Kill if exceeded
Exec-->>Tool : ExecutorResult(success, output/error, exitCode)
else Denied
Exec-->>Tool : ExecutorResult(failed, "Denied")
end
```

**Diagram sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)

## Detailed Component Analysis

### CommandLineExecutor
Responsibilities:
- Input validation: rejects empty commands and detects dangerous separators that could enable multi-command execution or injection.
- Execution: spawns a platform-appropriate shell (cmd.exe on Windows, /bin/bash on Unix) with redirected standard streams and no UI window.
- Timeouts: enforces an overall timeout at the API level and a process-level wait; kills the process if it exceeds the limit.
- Output capture: reads stdout and stderr, merges them into a single output string when both are present.
- Result mapping: returns success when exit code is zero; otherwise returns failure with error details and exit code.
- Logging: logs warnings/errors for suspicious input, timeouts, and failures.

Security controls:
- Dangerous separator detection prevents chaining commands using operators like ||, &&, |, &, ;.
- No direct exposure of ProcessStartInfo configuration to callers; only a simple command string is accepted.
- Permission check helper exists to integrate with the permission system (see Security Model section).

Resource limits:
- Time: enforced via Task.Wait and process WaitForExit with a default timeout value.
- CPU/memory: not enforced by this component; rely on OS/container policies if needed.

Environment variables:
- Inherits the host environment by default; there is no explicit whitelist or restriction implemented here.

Working directory:
- Not explicitly set; inherits the current working directory from the host process.

Examples of usage:
- See SystemTool for building ExecutorRequest and calling Execute with a timeout.
- See ForbiddenProcessPlugin demo for correct usage patterns versus forbidden ones.

```mermaid
flowchart TD
Start(["Execute(request, timeout?)"]) --> Validate["Validate command<br/>Reject empty"]
Validate --> DetectSep{"Dangerous separator?"}
DetectSep --> |Yes| DenySep["Return Failed<br/>(injection risk)"]
DetectSep --> |No| BuildPSI["Build ProcessStartInfo<br/>Platform-specific shell"]
BuildPSI --> Run["Start process<br/>Redirect stdout/stderr"]
Run --> ReadIO["Read stdout and stderr"]
ReadIO --> Wait["WaitForExit(timeout)"]
Wait --> TimedOut{"Timed out?"}
TimedOut --> |Yes| Kill["Kill process<br/>Return Failed"]
TimedOut --> |No| ExitCheck{"Exit code == 0?"}
ExitCheck --> |Yes| Success["Return Successful(output, exitCode)"]
ExitCheck --> |No| Fail["Return Failed(error, exitCode)"]
```

**Diagram sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

### ExecutorRequest and ExecutorResult
- ExecutorRequest carries CallerId, ResourcePath (the command string), Type, and Parameters.
- ExecutorResult encapsulates Success, Output, Error, and ExitCode, with factory methods for success/failure.

These types provide a consistent contract across all executors.

**Section sources**
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)

### ExecutorBase
Provides shared behavior for executors:
- Default timeout handling and synchronous Execute wrapper.
- Background queue processing for asynchronous workloads.
- Lifecycle management (Start/Stop) and disposal.

While CommandLineExecutor is static and does not derive from ExecutorBase, the base illustrates the intended execution model and timeout semantics.

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

### Security Model and Permissions
- PermissionManager evaluates requests using a priority chain: frequency cache, callback, then either user prompt (for curators) or GlobalACL (for non-curators).
- GlobalACL supports prefix-based allow/deny rules persisted to storage.
- PermissionType.CommandLine identifies command-line operations.
- ServiceLocator provides access to the caller’s PermissionManager by GUID.

Integration points:
- CommandLineExecutor exposes a helper to check permissions via the caller’s PermissionManager.
- Consumers should ensure a PermissionManager is registered for the caller before invoking command execution.

```mermaid
classDiagram
class PermissionManager {
+bool CheckPermission(callerId, permissionType, resource)
+PermissionResult EvaluatePermission(callerId, permissionType, resource)
}
class GlobalACL {
+PermissionResult? Query(permissionType, resource)
+void AddRule(rule)
+int RemoveRule(permissionType, resourcePrefix)
}
class PermissionType {
<<enum>>
}
class ServiceLocator {
+GetPermissionManager(beingId) PermissionManager?
}
class CommandLineExecutor {
+Execute(request, timeout) ExecutorResult
-CheckPermission(request) bool
}
CommandLineExecutor --> ServiceLocator : "uses"
ServiceLocator --> PermissionManager : "returns"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> PermissionType : "uses"
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)

### Usage Examples and Patterns
- Safe command execution: build an ExecutorRequest with a simple command string and call Execute with a reasonable timeout.
- Handling timeouts: pass a TimeSpan to override the default; the executor will return a failed result if exceeded.
- Capturing output: read ExecutorResult.Output for combined stdout/stderr; use ExecutorResult.Error and ExitCode for diagnostics.

References:
- SystemTool demonstrates constructing ExecutorRequest and invoking Execute with a timeout.
- ForbiddenProcessPlugin shows correct usage patterns and contrasts with forbidden direct process APIs.

**Section sources**
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [ForbiddenProcessPlugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)

## Dependency Analysis
- CommandLineExecutor depends on logging, OS process primitives, and optionally the permission system via ServiceLocator.
- Consumers depend on ExecutorRequest/ExecutorResult contracts.
- PermissionManager depends on GlobalACL and PermissionType.

```mermaid
graph LR
CLE["CommandLineExecutor"] --> SL["ServiceLocator"]
CLE --> Log["ILogger"]
CLE --> OS["System.Diagnostics.Process"]
ST["SystemTool"] --> CLE
PM["PermissionManager"] --> GACL["GlobalACL"]
PM --> PT["PermissionType"]
```

**Diagram sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

## Performance Considerations
- Timeouts: Always specify a reasonable timeout to prevent indefinite hangs.
- Output size: Large outputs can increase memory usage; consider limiting tool actions that produce massive output.
- Concurrency: Each Execute runs on a background task; avoid overwhelming the system with many concurrent long-running commands.
- CPU/memory limits: Not enforced by this component; apply OS/container-level limits where necessary.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Operation timed out: Indicates the command exceeded the specified timeout. Reduce workload or increase timeout if appropriate.
- Command contains dangerous separator: The input includes operators that could chain commands. Sanitize or rewrite the command to a single safe invocation.
- Command execution failed: Review ExecutorResult.Error and ExitCode for details. Ensure the command exists and has required permissions.
- Permission denied: Verify that a PermissionManager is registered for the caller and that GlobalACL or callbacks allow the requested command.

Operational tips:
- Use short-lived commands and limit output volume.
- Prefer built-in tools (e.g., SystemTool) over ad-hoc commands when possible.
- Monitor logs for warnings about timeouts and rejected commands.

**Section sources**
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

## Conclusion
CommandLineExecutor provides a secure, auditable, and time-bounded gateway for executing external commands from AI tools. It protects against command injection, enforces timeouts, captures outputs, and integrates with the permission system to enforce least-privilege execution. For robust deployments, combine these safeguards with OS/container resource limits and careful command design.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Best Practices
- Always validate and sanitize command strings; avoid dynamic concatenation of untrusted inputs.
- Restrict allowed commands via GlobalACL rules and callbacks.
- Limit output sizes and prefer structured data formats.
- Apply OS-level resource quotas for CPU, memory, and disk I/O.
- Avoid relying solely on environment variable whitelisting within the executor; manage environment at the process/host level.

[No sources needed since this section provides general guidance]
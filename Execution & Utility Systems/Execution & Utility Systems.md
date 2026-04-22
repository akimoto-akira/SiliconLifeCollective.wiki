# Execution & Utility Systems

<cite>
**Referenced Files in This Document**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [ExecutorViewModel.cs](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs)
- [ExecutorView.cs](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs)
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
This document explains the execution and utility systems that handle external operations in the platform. It focuses on the ExecutorBase architecture, the unified ExecutorRequest/ExecutorResult patterns, and three specialized executors: NetworkExecutor, DiskExecutor, and CommandLineExecutor. The guide covers execution workflows, result processing, error handling, resource management, security validation, timeout handling, performance optimization, and practical examples for building custom executors and integrating with external systems.

## Project Structure
The execution system resides primarily under the Core Executors namespace and integrates with security and tooling layers:
- Executors define the base and specialized executors for network, disk, and command-line operations.
- Security components enforce permission checks via PermissionManager and ServiceLocator.
- Tools consume executors to expose capabilities to AI agents.
- Web controllers and views surface executor status and UI.

```mermaid
graph TB
subgraph "Executors"
EB["ExecutorBase"]
NE["NetworkExecutor"]
DE["DiskExecutor"]
CE["CommandLineExecutor"]
end
subgraph "Security"
PM["PermissionManager"]
SL["ServiceLocator"]
end
subgraph "Tools"
DT["DiskTool"]
NT["NetworkTool"]
end
subgraph "Web"
EC["ExecutorController"]
EVm["ExecutorViewModel"]
EV["ExecutorView"]
end
DT --> DE
NT --> NE
NE --> PM
DE --> PM
CE --> PM
PM --> SL
EC --> EVm
EVm --> EV
```

**Diagram sources**
- [ExecutorBase.cs:18-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L18-L166)
- [NetworkExecutor.cs:18-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L18-L144)
- [DiskExecutor.cs:16-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L16-L288)
- [CommandLineExecutor.cs:18-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L18-L162)
- [PermissionManager.cs:16-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L190)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)
- [DiskTool.cs:18-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L18-L335)
- [NetworkTool.cs:19-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L19-L140)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ExecutorViewModel.cs:16-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L19)
- [ExecutorView.cs:16-37](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L16-L37)

**Section sources**
- [ExecutorBase.cs:18-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L18-L166)
- [NetworkExecutor.cs:18-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L18-L144)
- [DiskExecutor.cs:16-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L16-L288)
- [CommandLineExecutor.cs:18-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L18-L162)
- [PermissionManager.cs:16-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L190)
- [ServiceLocator.cs:16-147](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L147)
- [DiskTool.cs:18-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L18-L335)
- [NetworkTool.cs:19-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L19-L140)
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)
- [ExecutorViewModel.cs:16-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L19)
- [ExecutorView.cs:16-37](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L16-L37)

## Core Components
- ExecutorBase: Abstract base class providing a worker-threaded queue, synchronous Execute with timeout, and asynchronous Enqueue support. Derived executors implement ExecuteCore.
- ExecutorRequest: Unified request model carrying CallerId, ResourcePath, Type, and Parameters.
- ExecutorResult: Unified result model with Success, Output, Error, and ExitCode, plus factory methods Successful and Failed.

Key behaviors:
- Timeout enforcement via Task.Wait(timeout) in synchronous Execute.
- Background queue processing with BlockingCollection and a dedicated worker thread.
- Logging via LogManager.Instance.GetLogger<T>().

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

## Architecture Overview
The executors form a security boundary for AI-initiated operations. Tools construct ExecutorRequest objects and delegate execution to specialized executors. Executions are validated against the caller’s PermissionManager via ServiceLocator. Results are returned as ExecutorResult, which tools convert to ToolResult for agent consumption.

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant Tool as "ITool (e.g., DiskTool)"
participant Req as "ExecutorRequest"
participant Exec as "Executor (e.g., DiskExecutor)"
participant Sec as "PermissionManager"
participant Svc as "ServiceLocator"
Agent->>Tool : "Invoke tool with parameters"
Tool->>Req : "Construct request (CallerId, ResourcePath, Type, Parameters)"
Tool->>Exec : "Execute(request)"
Exec->>Sec : "CheckPermission(CallerId, PermissionType, ResourcePath)"
Sec->>Svc : "GetPermissionManager(CallerId)"
Svc-->>Sec : "PermissionManager instance"
Sec-->>Exec : "Allowed/Denied"
alt Allowed
Exec->>Exec : "ExecuteCore(request)"
Exec-->>Tool : "ExecutorResult"
Tool-->>Agent : "ToolResult"
else Denied
Exec-->>Tool : "ExecutorResult.Failed('Permission denied')"
Tool-->>Agent : "ToolResult.Failed"
end
```

**Diagram sources**
- [DiskTool.cs:88-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L88-L293)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Detailed Component Analysis

### ExecutorBase
ExecutorBase defines the shared execution infrastructure:
- DefaultTimeout property controls synchronous Execute timeouts.
- Execute(request, timeout?) runs ExecuteCore asynchronously and waits up to the specified timeout.
- Enqueue(request) adds requests to a bounded BlockingCollection for background processing.
- Start/Stop manage the worker thread lifecycle.
- ExecuteCore is abstract and implemented by specialized executors.

```mermaid
classDiagram
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+Execute(request, timeout?) ExecutorResult
+Enqueue(request) bool
+Start() void
+Stop() void
+Dispose() void
#ExecuteCore(request) ExecutorResult
}
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

### ExecutorRequest
ExecutorRequest encapsulates a single operation:
- CallerId identifies the silicon being initiating the request.
- ResourcePath is the target resource (URL, file path, or command).
- Type describes the operation (e.g., read_file, http_get).
- Parameters carries typed arguments for the operation.

**Section sources**
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)

### ExecutorResult
ExecutorResult standardizes outcomes:
- Success indicates whether the operation succeeded.
- Output contains the result payload (e.g., file content, HTTP response).
- Error captures failure messages.
- ExitCode reflects command exit codes.

Factory methods:
- Successful(output?, exitCode?)
- Failed(error, exitCode?)

**Section sources**
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

### NetworkExecutor
Static executor for HTTP requests:
- Validates permissions via PermissionManager retrieved from ServiceLocator.
- Supports GET/POST/PUT/PATCH with JSON body and custom headers.
- Uses a shared HttpClient with a default timeout.
- Implements timeout via Task.Wait(timeout) around ExecuteCore.
- Returns ExecutorResult with HTTP status code on failure.

```mermaid
flowchart TD
Start(["Execute(request, timeout?)"]) --> CheckPerm["CheckPermission(request)"]
CheckPerm --> |Denied| Deny["Return Failed('Permission denied')"]
CheckPerm --> |Allowed| RunTask["Run ExecuteCore in Task"]
RunTask --> Wait["Wait(actualTimeout)"]
Wait --> |TimedOut| Timeout["Return Failed('Operation timed out')"]
Wait --> |Success| Done["Return ExecutorResult"]
```

**Diagram sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)

**Section sources**
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

### DiskExecutor
Static executor for file system operations:
- Validates permissions via PermissionManager.
- Normalizes paths and supports read_file, write_file, append_file, delete_file, list_directory, create_directory, exists, get_file_info.
- Implements timeout via Task.Wait(timeout).
- Logs and returns appropriate ExecutorResult for each operation.

```mermaid
flowchart TD
Start(["Execute(request, timeout?)"]) --> CheckPerm["CheckPermission(request)"]
CheckPerm --> |Denied| Deny["Return Failed('Permission denied')"]
CheckPerm --> |Allowed| Normalize["Normalize path"]
Normalize --> SwitchOp{"Type switch"}
SwitchOp --> |read_file| Read["ReadAllText(path)"]
SwitchOp --> |write_file| Write["WriteAllText(path, content)"]
SwitchOp --> |append_file| Append["AppendAllText(path, content)"]
SwitchOp --> |delete_file| Delete["Delete or Rmdir(path, recursive)"]
SwitchOp --> |list_directory| List["Enumerate dirs/files"]
SwitchOp --> |create_directory| MkDir["CreateDirectory(path)"]
SwitchOp --> |exists| Exists["File or Dir exists?"]
SwitchOp --> |get_file_info| Info["FileInfo/DirectoryInfo"]
Read --> Result["Return ExecutorResult"]
Write --> Result
Append --> Result
Delete --> Result
List --> Result
MkDir --> Result
Exists --> Result
Info --> Result
```

**Diagram sources**
- [DiskExecutor.cs:30-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L79)
- [DiskExecutor.cs:81-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L276)

**Section sources**
- [DiskExecutor.cs:21-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L288)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

### CommandLineExecutor
Static executor for command-line operations:
- Validates commands for dangerous separators to prevent injection.
- Spawns platform-appropriate shells (cmd.exe on Windows, bash on Unix-like).
- Captures stdout/stderr, enforces timeout, and returns exit code.
- Implements timeout via Process.WaitForExit and optional kill.

```mermaid
flowchart TD
Start(["Execute(request, timeout?)"]) --> Normalize["Normalize command"]
Normalize --> CheckSep["DetectDangerousSeparator(command)"]
CheckSep --> |Found| Deny["Return Failed('Dangerous separator')"]
CheckSep --> |None| Spawn["Start Process (platform shell)"]
Spawn --> Run["WaitForExit(timeout)"]
Run --> |Timeout| Kill["Kill process if alive"] --> Timeout["Return Failed('Command timed out')"]
Run --> |Exit| Collect["Read stdout/stderr"]
Collect --> Exit0{"ExitCode == 0?"}
Exit0 --> |Yes| Ok["Return Successful(output, exitCode)"]
Exit0 --> |No| Fail["Return Failed(error, exitCode)"]
```

**Diagram sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)

**Section sources**
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

### Tools Integration
- DiskTool constructs ExecutorRequest with action-specific parameters and delegates to DiskExecutor, converting ExecutorResult to ToolResult.
- NetworkTool validates URL scheme, builds request parameters, and delegates to NetworkExecutor.

```mermaid
sequenceDiagram
participant Tool as "DiskTool"
participant Req as "ExecutorRequest"
participant Exec as "DiskExecutor"
participant Res as "ExecutorResult"
Tool->>Req : "Build request (action, path, params)"
Tool->>Exec : "Execute(request)"
Exec-->>Tool : "ExecutorResult"
Tool->>Tool : "Map to ToolResult (truncate long outputs)"
Tool-->>Tool : "Return ToolResult"
```

**Diagram sources**
- [DiskTool.cs:108-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L108-L293)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)

**Section sources**
- [DiskTool.cs:23-335](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L335)
- [NetworkTool.cs:24-140](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L140)

### Web Integration
- ExecutorController exposes a simple UI page and a status endpoint returning idle status and queue counts for executors.
- ExecutorViewModel and ExecutorView render the executor page.

**Section sources**
- [ExecutorController.cs:17-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L17-L62)
- [ExecutorViewModel.cs:16-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L19)
- [ExecutorView.cs:16-37](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L16-L37)

## Dependency Analysis
- Executors depend on:
  - PermissionManager for access control.
  - ServiceLocator for retrieving PermissionManager instances.
  - LogManager for logging.
- Tools depend on executors and convert results to ToolResult.
- Web layer depends on models and views for rendering.

```mermaid
graph LR
DT["DiskTool"] --> DE["DiskExecutor"]
NT["NetworkTool"] --> NE["NetworkExecutor"]
NE --> PM["PermissionManager"]
DE --> PM
CE["CommandLineExecutor"] --> PM
PM --> SL["ServiceLocator"]
EC["ExecutorController"] --> EVm["ExecutorViewModel"]
EVm --> EV["ExecutorView"]
```

**Diagram sources**
- [DiskTool.cs:88-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L88-L293)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [ExecutorController.cs:30-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L30-L60)
- [ExecutorViewModel.cs:16-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L19)
- [ExecutorView.cs:18-34](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L18-L34)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Performance Considerations
- Timeout handling:
  - Executors enforce timeouts via Task.Wait(timeout) in synchronous Execute.
  - NetworkExecutor and DiskExecutor also rely on underlying client timeouts and process wait semantics.
- Concurrency:
  - ExecutorBase uses a background worker thread and a bounded BlockingCollection queue to serialize work.
  - CommandLineExecutor enforces per-process timeouts and kills hanging processes.
- Logging overhead:
  - Logging is performed at debug/info/warn/error levels; excessive logging can impact throughput.
- Output truncation:
  - Tools truncate long outputs to avoid memory pressure and UI bottlenecks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied:
  - Verify the caller’s PermissionManager and rules. Check ServiceLocator registration of PermissionManager for the caller.
- Operation timed out:
  - Increase timeout in Execute(request, timeout?) or adjust DefaultTimeout for executors.
  - For command-line operations, ensure the process exits cleanly and is not blocked by interactive prompts.
- Network errors:
  - Validate URL scheme and headers. Inspect HTTP status codes captured in ExecutorResult.
- Disk errors:
  - Confirm normalized paths and existence. Check directory creation and file permissions.
- Command injection attempts:
  - Dangerous separators are detected and rejected. Avoid passing untrusted commands.

**Section sources**
- [NetworkExecutor.cs:103-117](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L103-L117)
- [DiskExecutor.cs:83-98](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L83-L98)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Conclusion
The execution and utility systems provide a secure, unified framework for AI-initiated external operations. ExecutorBase offers a robust foundation for timeout handling, queueing, and logging. Specialized executors encapsulate domain-specific logic with strict permission checks and resource management. Tools integrate seamlessly with executors to deliver capabilities to agents, while the web layer surfaces status and UI. Following the patterns documented here enables safe, performant, and maintainable extensions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Implementing a custom executor:
  - Derive from ExecutorBase and implement ExecuteCore to handle a specific operation type.
  - Respect DefaultTimeout and return ExecutorResult.Successful or ExecutorResult.Failed.
  - Integrate permission checks via ServiceLocator and PermissionManager.

- Configuring execution parameters:
  - Pass a timeout override to Execute(request, timeout?).
  - For NetworkExecutor, supply method, body, and headers in Parameters.
  - For DiskExecutor, supply content for write/append operations.

- Handling asynchronous operations:
  - Use Enqueue(request) to queue work for background processing.
  - Monitor QueueCount and IsRunning to track executor health.

- Integrating with external systems:
  - NetworkExecutor supports HTTP methods and headers; validate inputs and handle errors gracefully.
  - DiskExecutor normalizes paths and performs safe file operations; ensure adequate permissions.
  - CommandLineExecutor enforces safety checks and timeouts; avoid multi-command injection.

[No sources needed since this section provides general guidance]
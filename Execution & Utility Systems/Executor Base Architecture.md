# Executor Base Architecture

<cite>
**Referenced Files in This Document**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [ExecutorView.cs](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs)
- [ExecutorViewModel.cs](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs)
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
This document explains the ExecutorBase architecture and core execution patterns used to safely orchestrate AI-initiated operations such as disk IO, network requests, and command-line execution. It covers the abstract base class design, thread-safe queue processing, timeout handling, lifecycle management, and the ExecutorRequest/ExecutorResult patterns. It also documents worker thread implementation, blocking collection usage, graceful shutdown, and practical examples for extending ExecutorBase, handling concurrent requests, and managing resource cleanup. Performance considerations, thread safety, and debugging techniques are included to help developers build robust executor implementations.

## Project Structure
The executors live under the SiliconLife.Core Executores namespace and are complemented by security and service infrastructure that enforces permissions and resolves runtime services.

```mermaid
graph TB
subgraph "Executors"
EB["ExecutorBase.cs"]
ER["ExecutorRequest.cs"]
ERes["ExecutorResult.cs"]
DEx["DiskExecutor.cs"]
NEx["NetworkExecutor.cs"]
CEx["CommandLineExecutor.cs"]
end
subgraph "Security"
SL["ServiceLocator.cs"]
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
PR["PermissionResult.cs"]
end
subgraph "Web UI"
EC["ExecutorController.cs"]
EV["ExecutorView.cs"]
EVM["ExecutorViewModel.cs"]
end
EB --> ER
EB --> ERes
DEx --> PM
NEx --> PM
CEx --> PM
PM --> SL
EC --> EV
EV --> EVM
```

**Diagram sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [PermissionType.cs:1-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L36)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [ExecutorController.cs:1-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L1-L62)
- [ExecutorView.cs:1-93](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L1-L93)
- [ExecutorViewModel.cs:1-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L1-L19)

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [PermissionType.cs:1-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L36)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [ExecutorController.cs:1-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L1-L62)
- [ExecutorView.cs:1-93](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L1-L93)
- [ExecutorViewModel.cs:1-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L1-L19)

## Core Components
- ExecutorBase: Abstract base class providing a thread-safe queue, worker thread, timeout handling, and lifecycle management for derived executors.
- ExecutorRequest: Immutable request model carrying caller identity, target resource, operation type, and parameters.
- ExecutorResult: Immutable result model capturing success, output, error, and exit code semantics.

Key responsibilities:
- ExecutorBase: Enqueue requests, start/stop worker thread, process queue with ExecuteCore, enforce timeouts, and dispose resources.
- ExecutorRequest: Validates presence of caller, resource path, and operation type; parameters are optional dictionary.
- ExecutorResult: Factory methods for success/failure; carries structured output/error/exit code.

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

## Architecture Overview
The executors form a unified, secure pipeline for AI-initiated operations. Derived executors implement ExecuteCore to handle specific IO domains. Each executor maintains an internal queue and a background worker thread. Requests are validated for permissions before execution. Results are returned via ExecutorResult, and timeouts are enforced consistently.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant ExecBase as "ExecutorBase"
participant Worker as "Worker Thread"
participant Impl as "Derived Executor<br/>ExecuteCore"
participant Sec as "PermissionManager"
Caller->>ExecBase : "Execute(request, timeout?)"
ExecBase->>ExecBase : "Task.Run(ExecuteCore)"
ExecBase->>Sec : "CheckPermission(...)"
Sec-->>ExecBase : "Allowed/Denied"
alt "Allowed"
ExecBase->>Worker : "Enqueue(request) if async"
Worker->>Impl : "ExecuteCore(request)"
Impl-->>ExecBase : "ExecutorResult"
ExecBase-->>Caller : "ExecutorResult"
else "Denied"
ExecBase-->>Caller : "ExecutorResult.Failed(...)"
end
```

**Diagram sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:93-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L103)
- [ExecutorBase.cs:139-153](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L139-L153)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Detailed Component Analysis

### ExecutorBase: Abstract Base Class
ExecutorBase encapsulates:
- Thread-safe queue: BlockingCollection<ExecutorRequest> with configurable capacity.
- Worker thread: Background thread consuming the queue via GetConsumingEnumerable.
- Lifecycle: Start/Stop/Dispose with graceful shutdown and Join(timeout).
- Timeout handling: Execute wraps ExecuteCore in Task.Run with Wait(timeout).
- Derived contract: ExecuteCore(request) must be implemented by subclasses.

Thread-safety highlights:
- _isRunning flag guarded by volatile semantics.
- BlockingCollection ensures thread-safe Add/CompleteAdding/Enumeration.
- Logger and Dispose guard against reentrancy.

Graceful shutdown:
- Stop sets _isRunning=false, CompleteAdding signals the queue, and worker thread exits loop.
- Dispose stops the worker and disposes the queue.

```mermaid
classDiagram
class ExecutorBase {
-BlockingCollection~ExecutorRequest~ _requestQueue
-Thread _workerThread
-bool _isRunning
-bool _disposed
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
class ExecutorRequest {
+Guid CallerId
+string ResourcePath
+string Type
+Dictionary~string,object~ Parameters
}
class ExecutorResult {
+bool Success
+string Output
+string Error
+int ExitCode
+Successful(output?, exitCode?) ExecutorResult
+Failed(error, exitCode?) ExecutorResult
}
ExecutorBase --> ExecutorRequest : "enqueues/consumes"
ExecutorBase --> ExecutorResult : "produces"
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

### ExecutorRequest Pattern
ExecutorRequest is a simple immutable DTO:
- CallerId identifies the silicon being initiating the request.
- ResourcePath is the target resource (URL, file path, command).
- Type describes the operation (e.g., "read_file", "http_get").
- Parameters is a dictionary of arbitrary key-value pairs for operation-specific data.

Validation expectations:
- ResourcePath must not be empty/null for most operations.
- Type must be recognized by the executor implementation.
- Parameters may be required for certain operations (e.g., write/append content).

**Section sources**
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)

### ExecutorResult Pattern
ExecutorResult provides a uniform response model:
- Success indicates whether the operation succeeded.
- Output captures stdout/body/content depending on the operation.
- Error captures failure messages.
- ExitCode reflects process exit codes or HTTP status codes.

Factory helpers:
- Successful(output?, exitCode=0) for positive outcomes.
- Failed(error, exitCode=-1) for failures.

Serialization note:
- The result model is suitable for JSON serialization/deserialization by callers.

**Section sources**
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

### DiskExecutor
DiskExecutor demonstrates:
- Permission enforcement via ServiceLocator and PermissionManager.
- Operation dispatch based on ExecutorRequest.Type.
- Parameter validation (e.g., "content" for write/append).
- Safe path normalization and directory creation.
- Comprehensive logging and error propagation.

Common operations:
- read_file, write_file, append_file, delete_file, list_directory, create_directory, exists, get_file_info.

```mermaid
flowchart TD
Start(["Execute(request)"]) --> Perm["CheckPermission(callerId, FileAccess, path)"]
Perm --> Allowed{"Allowed?"}
Allowed --> |No| Deny["Return Failed('Permission denied')"]
Allowed --> |Yes| Dispatch["Switch Type -> Execute*"]
Dispatch --> Read["read_file"]
Dispatch --> Write["write_file (requires 'content')"]
Dispatch --> Append["append_file (requires 'content')"]
Dispatch --> Delete["delete_file"]
Dispatch --> List["list_directory"]
Dispatch --> Mkdir["create_directory"]
Dispatch --> Exists["exists"]
Dispatch --> Info["get_file_info"]
Read --> Result["Return ExecutorResult"]
Write --> Result
Append --> Result
Delete --> Result
List --> Result
Mkdir --> Result
Exists --> Result
Info --> Result
Deny --> End(["Exit"])
Result --> End
```

**Diagram sources**
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [DiskExecutor.cs:55-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L55-L79)
- [DiskExecutor.cs:81-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L276)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### NetworkExecutor
NetworkExecutor:
- Enforces permissions for outbound network access.
- Supports GET/POST/PUT/PATCH with optional JSON body and headers.
- Uses a shared HttpClient with a default timeout.
- Handles timeout, HTTP errors, and generic exceptions.

Key behaviors:
- Extracts method, body, and headers from Parameters.
- Logs request/response metadata.
- Returns success for 2xx, otherwise returns failure with status and body.

**Section sources**
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### CommandLineExecutor
CommandLineExecutor:
- Enforces a whitelist of dangerous separators to prevent injection.
- Cross-platform command execution via cmd.exe (Windows) or bash (non-Windows).
- Captures stdout/stderr and exit codes.
- Applies a default timeout and kills the process if needed.

Security checks:
- Rejects commands containing separators like "||", "&&", "|", "&", ";".
- Logs warnings and returns failure when dangerous separators are detected.

**Section sources**
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

### Extending ExecutorBase
To implement a custom executor:
- Derive from ExecutorBase and implement ExecuteCore(request).
- Initialize with a reasonable DefaultTimeout and queue capacity.
- Use Enqueue for asynchronous processing and Start/Stop to manage the worker thread.
- Validate request parameters and return ExecutorResult.Successful or ExecutorResult.Failed.

Example pattern:
- Validate request.Type and required Parameters.
- Perform IO with timeouts and cancellation support.
- Log outcomes and propagate errors via ExecutorResult.

Lifecycle checklist:
- Start before enqueuing requests.
- Stop to signal completion and join worker thread.
- Dispose to release resources.

**Section sources**
- [ExecutorBase.cs:52-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L52-L166)

## Dependency Analysis
The executors depend on:
- Permission system: ServiceLocator resolves PermissionManager per silicon being.
- Security policies: PermissionManager evaluates permissions via frequency cache, callbacks, and ACLs.
- Logging: Executors use LogManager for structured logs.

```mermaid
graph LR
DEx["DiskExecutor"] --> PM["PermissionManager"]
NEx["NetworkExecutor"] --> PM
CEx["CommandLineExecutor"] --> PM
PM --> SL["ServiceLocator"]
EB["ExecutorBase"] --> ER["ExecutorRequest"]
EB --> ERes["ExecutorResult"]
```

**Diagram sources**
- [DiskExecutor.cs:281-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L287)
- [NetworkExecutor.cs:123-129](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L129)
- [CommandLineExecutor.cs:155-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L161)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [ExecutorBase.cs:26-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L26-L56)

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [PermissionType.cs:1-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L36)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)

## Performance Considerations
- Queue sizing: Choose queueCapacity to balance throughput and memory usage. Large queues increase latency under bursty loads.
- Timeout tuning: Set DefaultTimeout appropriate to the operation (e.g., disk/network/command). Too short risks premature cancellations; too long blocks workers.
- Worker thread: Background threads avoid blocking app shutdown. Ensure ExecuteCore is non-blocking except for IO-bound waits.
- Concurrency: ExecutorBase serializes ExecuteCore per derived executor. For parallelism, consider partitioning work or using async IO within ExecuteCore.
- Logging overhead: Excessive logging can impact performance. Use appropriate log levels and truncate large outputs.
- Permission checks: PermissionManager caches frequent decisions; minimize repeated checks by batching requests when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Timeout failures: Verify DefaultTimeout and operation-specific timeouts. Check logs for “Operation timed out” and inspect underlying IO behavior.
- Permission denials: Confirm ServiceLocator registration of PermissionManager for the caller and PermissionManager policy evaluation. Review audit logs.
- Queue backlog: Monitor QueueCount and worker thread status. Increase capacity or tune DefaultTimeout.
- Worker thread not processing: Ensure Start() is called and _isRunning remains true. Check Stop/Dispose sequences.
- Command injection attempts: CommandLineExecutor rejects dangerous separators; review logs for warnings and sanitize inputs.

Debugging tips:
- Enable debug logs around ExecuteCore and permission checks.
- Capture ExecutorResult.Success/Error/ExitCode for precise failure diagnosis.
- Use small test payloads to reproduce timing-sensitive issues.

**Section sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:131-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L131-L137)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Conclusion
ExecutorBase provides a robust foundation for secure, timeout-aware, and lifecycle-managed execution of AI-initiated operations. By leveraging ExecutorRequest/ExecutorResult, enforcing permissions, and using a thread-safe queue with a background worker, the system ensures predictable behavior and safe resource management. Derived executors can focus on domain-specific logic while inheriting consistent error handling, logging, and lifecycle controls.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Extending ExecutorBase:
  - Derive a new executor, initialize DefaultTimeout and queue capacity in the constructor.
  - Implement ExecuteCore(request) to validate Type and Parameters, perform IO, and return ExecutorResult.
  - Call Start() before enqueuing, and Stop()/Dispose() during shutdown.

- Implementing custom execution logic:
  - For disk operations, normalize paths and validate existence/permissions.
  - For network operations, parse method/body/headers from Parameters and handle HTTP errors.
  - For command-line operations, detect and reject dangerous separators and enforce timeouts.

- Handling concurrent requests:
  - Use Enqueue to offload processing to the worker thread.
  - Ensure ExecuteCore is thread-safe and avoids shared mutable state.

- Managing resource cleanup:
  - Stop() signals the worker thread to finish processing.
  - Dispose() releases the queue and prevents further enqueues.

**Section sources**
- [ExecutorBase.cs:52-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L52-L166)
- [DiskExecutor.cs:55-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L55-L79)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)

### Web UI Integration
The web UI exposes executor status and renders a grid of executors. While the current implementation shows placeholders, it demonstrates how front-end components can poll status and render executor cards.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Controller as "ExecutorController"
participant View as "ExecutorView"
participant Model as "ExecutorViewModel"
Browser->>Controller : "GET /api/executors/status"
Controller-->>Browser : "JSON status array"
Browser->>View : "Render page"
View->>Model : "Bind ViewModel"
View-->>Browser : "HTML with scripts"
```

**Diagram sources**
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)
- [ExecutorView.cs:84-91](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L84-L91)
- [ExecutorViewModel.cs:16-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L16-L19)

**Section sources**
- [ExecutorController.cs:1-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L1-L62)
- [ExecutorView.cs:1-93](file://src/SiliconLife.Default/Web/Views/ExecutorView.cs#L1-L93)
- [ExecutorViewModel.cs:1-19](file://src/SiliconLife.Default/Web/Models/ExecutorViewModel.cs#L1-L19)
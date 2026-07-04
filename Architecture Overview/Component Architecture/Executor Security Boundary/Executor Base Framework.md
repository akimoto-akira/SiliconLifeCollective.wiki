# Executor Base Framework

<cite>
**Referenced Files in This Document**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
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
This document explains the Executor base framework that provides a secure, consistent foundation for executing AI-initiated operations such as file I/O, network requests, and command-line invocations. It focuses on:
- The abstract ExecutorBase class with thread-safe request queue management, timeout handling, and lifecycle methods (Start/Stop).
- The ExecutorRequest and ExecutorResult models and their usage patterns.
- Synchronous Execute with timeout control and asynchronous Enqueue for background processing.
- The core execution pattern used by concrete executors.
- Guidance for implementing custom executors, handling exceptions, and managing resources properly.

## Project Structure
The executor framework is implemented under the SiliconLife.Core project, with additional usage examples in the application layer.

```mermaid
graph TB
subgraph "Core Executors"
EB["ExecutorBase.cs"]
ERQ["ExecutorRequest.cs"]
ERR["ExecutorResult.cs"]
DE["DiskExecutor.cs"]
NE["NetworkExecutor.cs"]
CLE["CommandLineExecutor.cs"]
PSF["PermissionedStreamFactory.cs"]
end
subgraph "App Usage"
CC["ChatController.cs"]
end
EB --> ERQ
EB --> ERR
DE --> ERQ
DE --> ERR
NE --> ERQ
NE --> ERR
CLE --> ERQ
CLE --> ERR
CC --> DE
CC --> ERQ
CC --> ERR
PSF --> ERR
```

**Diagram sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [ChatController.cs:520-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L520-L589)

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [ChatController.cs:520-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L520-L589)

## Core Components
- ExecutorBase: Abstract base providing synchronous Execute with timeout, asynchronous Enqueue with a thread-safe queue, lifecycle Start/Stop, and a protected ExecuteCore to be implemented by derived classes.
- ExecutorRequest: Immutable request model carrying caller identity, resource path, operation type, and parameters.
- ExecutorResult: Result model indicating success/failure, output content, error message, and exit code.

Key responsibilities:
- Thread-safe queueing via BlockingCollection.
- Timeout enforcement for synchronous calls.
- Background worker loop for queued work.
- Resource disposal and safe shutdown.

Usage patterns:
- Synchronous: Create an ExecutorRequest, call Execute(request, optionalTimeout), then inspect ExecutorResult.Success/Output/Error/ExitCode.
- Asynchronous: Start the executor, enqueue requests via Enqueue, and handle results within ExecuteCore or downstream components.

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)

## Architecture Overview
The framework separates concerns between orchestration (ExecutorBase) and domain-specific logic (DiskExecutor, NetworkExecutor, CommandLineExecutor). Concrete executors may also integrate permission checks and logging.

```mermaid
classDiagram
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+Execute(request, timeout) ExecutorResult
+Enqueue(request) bool
+Start() void
+Stop() void
#ExecuteCore(request) ExecutorResult
+Dispose() void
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
+Successful(output, exitCode) ExecutorResult
+Failed(error, exitCode) ExecutorResult
}
class DiskExecutor {
+Execute(request, timeout) ExecutorResult
}
class NetworkExecutor {
+Execute(request, timeout) ExecutorResult
}
class CommandLineExecutor {
+Execute(request, timeout) ExecutorResult
}
ExecutorBase <|-- DiskExecutor : "uses"
ExecutorBase <|-- NetworkExecutor : "uses"
ExecutorBase <|-- CommandLineExecutor : "uses"
ExecutorBase --> ExecutorRequest : "consumes"
ExecutorBase --> ExecutorResult : "produces"
DiskExecutor --> ExecutorRequest
DiskExecutor --> ExecutorResult
NetworkExecutor --> ExecutorRequest
NetworkExecutor --> ExecutorResult
CommandLineExecutor --> ExecutorRequest
CommandLineExecutor --> ExecutorResult
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [CommandLineExecutor.cs:36-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L133)

## Detailed Component Analysis

### ExecutorBase: Lifecycle, Queue, and Execution
- Properties:
  - DefaultTimeout: default timeout for synchronous Execute.
  - IsRunning: indicates if the background worker is active.
  - QueueCount: number of pending requests.
- Constructor:
  - Accepts default timeout and queue capacity; initializes a bounded BlockingCollection.
- Synchronous Execute:
  - Runs ExecuteCore on a task and waits up to the specified timeout.
  - Returns ExecutorResult.Failed on timeout or AggregateException wrapping inner errors.
- Asynchronous Enqueue:
  - Requires executor to be running; attempts TryAdd into the queue.
- Lifecycle:
  - Start: creates a background worker thread named after the derived type and begins consuming the queue.
  - Stop: marks not running, completes adding, and joins the worker with a timeout.
  - Dispose: ensures Stop and disposes the queue.
- Internal ProcessQueue:
  - Iterates GetConsumingEnumerable; executes ExecuteCore per request; catches exceptions to keep the processor alive.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Base as "ExecutorBase"
participant Worker as "Background Thread"
participant Impl as "Derived ExecuteCore"
Client->>Base : Execute(request, timeout?)
Base->>Base : resolve actualTimeout
Base->>Worker : Task.Run(Impl.ExecuteCore(request))
alt Completed before timeout
Worker-->>Base : ExecutorResult
Base-->>Client : ExecutorResult
else Timed out
Base-->>Client : ExecutorResult.Failed("Operation timed out")
end
Note over Base,Worker : For Enqueue, Start must be called first
```

**Diagram sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)
- [ExecutorBase.cs:139-153](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L139-L153)

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

### ExecutorRequest Model
- Purpose: Unified request envelope for all executor operations.
- Fields:
  - CallerId: identifies the silicon being initiating the request.
  - ResourcePath: target resource (URL, file path, command string).
  - Type: operation discriminator (e.g., "read_file", "http_get", "run_command").
  - Parameters: typed dictionary for operation-specific options.

Usage patterns:
- Construct with required fields and optional parameters.
- Use Type to route to specific handlers in ExecuteCore implementations.

**Section sources**
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)

### ExecutorResult Model
- Purpose: Standardized result representation across executors.
- Fields:
  - Success: boolean status.
  - Output: textual output (stdout, response body, file listing).
  - Error: failure reason when Success is false.
  - ExitCode: numeric exit code for process-like operations.
- Factories:
  - Successful(output, exitCode): create success result.
  - Failed(error, exitCode): create failure result.

Common patterns:
- Return ExecutorResult.Successful(...) on success.
- Return ExecutorResult.Failed(...) on validation failures, timeouts, or exceptions.

**Section sources**
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)

### Concrete Executors: Patterns and Examples

#### DiskExecutor
- Role: Secure wrapper for file system operations with permission checks and rich operations (read/write/append/delete/list/create/exists/get info/search).
- Key behaviors:
  - Permission check via ServiceLocator and PermissionManager before any operation.
  - Timeouts enforced around core operations.
  - Robust encoding detection for text files.
  - Recursive search utilities with safety limits.

```mermaid
flowchart TD
Start(["DiskExecutor.Execute"]) --> CheckPerm["CheckPermission(callerId, path)"]
CheckPerm --> |Denied| FailPerm["Return Failed('Permission denied')"]
CheckPerm --> |Allowed| Resolve["Resolve path and dispatch by Type"]
Resolve --> Read["read_file -> read content"]
Resolve --> Write["write_file -> write content"]
Resolve --> Append["append_file -> append content"]
Resolve --> Delete["delete_file -> delete file/dir"]
Resolve --> List["list_directory -> list entries"]
Resolve --> Exists["exists -> true/false"]
Resolve --> Info["get_file_info -> metadata"]
Resolve --> SearchContent["search_content -> recursive search"]
Resolve --> SearchFiles["search_files -> name search"]
Read --> Done(["Return ExecutorResult"])
Write --> Done
Append --> Done
Delete --> Done
List --> Done
Exists --> Done
Info --> Done
SearchContent --> Done
SearchFiles --> Done
```

**Diagram sources**
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [DiskExecutor.cs:85-104](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L85-L104)
- [DiskExecutor.cs:227-252](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L227-L252)
- [DiskExecutor.cs:254-279](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L254-L279)
- [DiskExecutor.cs:281-306](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L306)
- [DiskExecutor.cs:308-342](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L308-L342)
- [DiskExecutor.cs:344-357](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L344-L357)
- [DiskExecutor.cs:359-363](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L359-L363)
- [DiskExecutor.cs:365-402](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L365-L402)
- [DiskExecutor.cs:408-450](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L408-L450)
- [DiskExecutor.cs:521-562](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L521-L562)

**Section sources**
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [DiskExecutor.cs:85-104](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L85-L104)
- [DiskExecutor.cs:227-252](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L227-L252)
- [DiskExecutor.cs:254-279](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L254-L279)
- [DiskExecutor.cs:281-306](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L306)
- [DiskExecutor.cs:308-342](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L308-L342)
- [DiskExecutor.cs:344-357](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L344-L357)
- [DiskExecutor.cs:359-363](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L359-L363)
- [DiskExecutor.cs:365-402](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L365-L402)
- [DiskExecutor.cs:408-450](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L408-L450)
- [DiskExecutor.cs:521-562](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L521-L562)

#### NetworkExecutor
- Role: Secure HTTP client wrapper with permission checks and timeout control.
- Key behaviors:
  - Permission check via ServiceLocator and PermissionManager.
  - Supports method, body, and headers from request parameters.
  - Returns ExecutorResult with HTTP status as exit code on success or failure.

```mermaid
sequenceDiagram
participant App as "Caller"
participant Net as "NetworkExecutor"
participant PM as "PermissionManager"
participant HTTP as "HttpClient"
App->>Net : Execute(request, timeout?)
Net->>PM : CheckPermission(callerId, url)
alt Denied
Net-->>App : Failed("Permission denied")
else Allowed
Net->>HTTP : SendAsync(method, url, body, headers)
HTTP-->>Net : HttpResponseMessage
alt SuccessStatusCode
Net-->>App : Successful(responseBody, statusCode)
else FailureStatusCode
Net-->>App : Failed(statusLine, statusCode)
end
end
```

**Diagram sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

**Section sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

#### CommandLineExecutor
- Role: Secure command execution with cross-platform shell invocation, output capture, and dangerous separator detection.
- Key behaviors:
  - Detects dangerous separators to prevent multi-command injection.
  - Uses cmd.exe on Windows and bash on other platforms.
  - Captures stdout/stderr and returns combined output.
  - Enforces timeout and kills processes that exceed it.

```mermaid
flowchart TD
Start(["CommandLineExecutor.Execute"]) --> Validate["Validate command not empty"]
Validate --> Detect["DetectDangerousSeparator(command)"]
Detect --> |Found| Deny["Return Failed('dangerous separator')"]
Detect --> |None| Spawn["Spawn platform shell with /c or -c"]
Spawn --> Capture["Read stdout/stderr"]
Capture --> Wait["WaitForExit(timeout)"]
Wait --> |TimedOut| Kill["Kill process and return Failed('timed out')"]
Wait --> |Exited| Code{"ExitCode == 0?"}
Code --> |Yes| Ok["Return Successful(combined output, exitCode)"]
Code --> |No| Err["Return Failed('exit code N', exitCode)"]
```

**Diagram sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

**Section sources**
- [CommandLineExecutor.cs:36-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

### Integration Example: Application Using DiskExecutor
The application constructs ExecutorRequest objects and uses DiskExecutor to validate file existence and retrieve metadata before further processing.

```mermaid
sequenceDiagram
participant Web as "ChatController"
participant Req as "ExecutorRequest"
participant Disk as "DiskExecutor"
participant Res as "ExecutorResult"
Web->>Req : new ExecutorRequest(userId, fullPath, "exists")
Web->>Disk : Execute(Req)
Disk-->>Web : Res
alt Not found
Web-->>Web : RenderJson(failure)
else Found
Web->>Req : new ExecutorRequest(userId, fullPath, "get_file_info")
Web->>Disk : Execute(Req)
Disk-->>Web : Res
alt Success
Web-->>Web : ParseFileInfo and continue
else Failure
Web-->>Web : RenderJson(failure)
end
end
```

**Diagram sources**
- [ChatController.cs:524-539](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L524-L539)
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)

**Section sources**
- [ChatController.cs:524-539](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L524-L539)

## Dependency Analysis
- ExecutorBase depends on:
  - ExecutorRequest and ExecutorResult for input/output contracts.
  - Logging infrastructure for diagnostics.
  - System.Threading and System.Collections.Concurrent primitives for concurrency.
- Concrete executors depend on:
  - ServiceLocator and PermissionManager for authorization.
  - Platform APIs (System.IO, System.Net.Http, System.Diagnostics.Process).
- PermissionedStreamFactory integrates with the same permission model and produces PermissionedStream wrappers for secure file access.

```mermaid
graph LR
EB["ExecutorBase"] --> ERQ["ExecutorRequest"]
EB --> ERR["ExecutorResult"]
DE["DiskExecutor"] --> EB
NE["NetworkExecutor"] --> EB
CLE["CommandLineExecutor"] --> EB
DE --> Perm["PermissionManager"]
NE --> Perm
CLE --> Perm
PSF["PermissionedStreamFactory"] --> Perm
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:700-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L700-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)

**Section sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [DiskExecutor.cs:700-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L700-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)

## Performance Considerations
- Synchronous Execute uses Task.Run and Wait with a timeout; avoid long-running blocking calls on critical paths. Prefer Enqueue for background workloads.
- Queue capacity is bounded; monitor QueueCount and tune constructor capacity to expected load.
- NetworkExecutor reuses HttpClient; ensure appropriate timeout configuration at the client level.
- DiskExecutor performs heavy operations like recursive searches; use max_results and max_file_size parameters to limit resource consumption.
- CommandLineExecutor spawns processes; prefer lightweight commands and enforce strict timeouts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Operation timed out:
  - Increase timeout parameter or DefaultTimeout.
  - Investigate slow I/O or remote service latency.
- Permission denied:
  - Ensure the caller has proper permissions configured in PermissionManager.
  - Verify ResourcePath normalization and allowed scopes.
- Empty or invalid parameters:
  - Validate ExecutorRequest.Type and Parameters before calling Execute.
- Background processing not starting:
  - Call Start before Enqueue; verify IsRunning.
- Exceptions swallowed in queue processing:
  - Review logs; executor continues after exceptions but does not propagate them to callers using Enqueue.

**Section sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:139-153](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L139-L153)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Conclusion
The Executor base framework standardizes how AI-initiated operations are executed safely and consistently. ExecutorBase provides robust synchronization, timeout control, and lifecycle management, while ExecutorRequest and ExecutorResult define clear contracts. Concrete executors encapsulate domain-specific logic and security checks. By following the documented patterns—constructing ExecutorRequest objects, using Execute for synchronous calls, and Enqueue for background work—you can implement custom executors that integrate seamlessly with the permission and audit systems.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing a Custom Executor Extending ExecutorBase
Steps:
- Derive from ExecutorBase and implement ExecuteCore(request) to perform your operation and return ExecutorResult.
- Optionally override Start/Stop to manage custom resources.
- Use DefaultTimeout and expose properties for monitoring (e.g., QueueCount).
- Handle exceptions inside ExecuteCore and return ExecutorResult.Failed with meaningful messages.
- Integrate with ServiceLocator and PermissionManager for authorization where applicable.

Example references:
- See DiskExecutor, NetworkExecutor, and CommandLineExecutor for patterns of permission checks, timeouts, and result construction.

**Section sources**
- [ExecutorBase.cs:110-110](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L110-L110)
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [CommandLineExecutor.cs:36-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L133)

### Handling Exceptions and Managing Resources
- Always wrap external calls in try/catch and return ExecutorResult.Failed with concise error messages.
- For background executors, ensure Stop is called during shutdown to complete the queue and join the worker thread.
- Dispose resources in Dispose overrides; ExecutorBase already disposes the queue.

**Section sources**
- [ExecutorBase.cs:131-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L131-L137)
- [ExecutorBase.cs:158-164](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L158-L164)
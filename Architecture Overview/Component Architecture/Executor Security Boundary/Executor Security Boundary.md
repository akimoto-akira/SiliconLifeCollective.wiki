# Executor Security Boundary

<cite>
**Referenced Files in This Document**
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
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
This document explains the Executor system that acts as the security boundary for all I/O operations initiated by AI tools. It covers:
- The base executor and specialized executors for disk, network, and command-line operations
- Permission validation flow through the permission system
- Request execution with timeout control and exception isolation
- Audit logging of permission decisions
- Circuit breaker status and guidance for implementation
- How to create custom executors and configure permissions

The goal is to provide both a high-level understanding and detailed code-level insights for developers integrating or extending the Executor system.

## Project Structure
The Executor system resides under the core module and integrates tightly with the permission subsystem. Key areas:
- Executors: unified request/response model and specialized executors
- Security: permission manager, ACL, frequency cache, audit logger, and interfaces
- Stream factory and safe path utilities for secure file access

```mermaid
graph TB
subgraph "Executors"
EB["ExecutorBase"]
DE["DiskExecutor"]
NE["NetworkExecutor"]
CE["CommandLineExecutor"]
ER["ExecutorRequest"]
ERes["ExecutorResult"]
PSF["PermissionedStreamFactory"]
end
subgraph "Security"
PM["PermissionManager"]
PT["PermissionType"]
IFc["IPermissionCallback"]
IA["IPermissionAskHandler"]
UFC["UserFrequencyCache"]
ACL["GlobalACL"]
AUD["AuditLogger"]
end
EB --> ER
EB --> ERes
DE --> ER
DE --> ERes
NE --> ER
NE --> ERes
CE --> ER
CE --> ERes
DE --> PM
NE --> PM
CE --> PM
PM --> PT
PM --> IFc
PM --> IA
PM --> UFC
PM --> ACL
PM --> AUD
PSF --> PM
```

**Diagram sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)

## Core Components
- ExecutorBase: Abstract base providing common lifecycle (start/stop), synchronous execute with timeout, and background queue processing. Implements exception isolation and basic logging.
- DiskExecutor: Static executor for file system operations with permission checks, encoding detection, search helpers, and robust error handling.
- NetworkExecutor: Static executor for HTTP requests with timeout, header/body support, and permission checks.
- CommandLineExecutor: Static executor for cross-platform command execution with dangerous separator detection, output capture, and timeout enforcement.
- ExecutorRequest/ExecutorResult: Unified request and result models used across executors.
- PermissionedStreamFactory and SafePath: Secure stream creation and path utilities with integrated permission checks.

Key responsibilities:
- Enforce permission checks before any external I/O
- Provide consistent timeout behavior
- Isolate exceptions to prevent failures from propagating into callers
- Log audit entries for permission decisions

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)

## Architecture Overview
The Executor system enforces a strict security boundary around external I/O. All operations must pass through an executor, which validates permissions via the PermissionManager before performing the operation. Decisions are audited and can be influenced by user frequency caching, domain-specific callbacks, and global ACL rules.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Exec as "Executor (e.g., DiskExecutor)"
participant Perm as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant Ask as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant Audit as "AuditLogger"
Caller->>Exec : Execute(request, timeout?)
Exec->>Perm : CheckPermission(callerId, type, resource)
Perm->>Cache : Query(type, resource)
alt Cache hit
Cache-->>Perm : Result
Perm->>Audit : Log(result, reason="Frequency cache")
Perm-->>Exec : Allowed/Denied
else No cache hit
Perm->>Callback : Evaluate(callerId, type, resource)
alt Callback returns Allow/Deny
Callback-->>Perm : Result
Perm->>Audit : Log(result, reason="Callback")
Perm-->>Exec : Allowed/Denied
else Callback returns AskUser or no callback
Perm->>Perm : Branch on curator?
alt Curator
Perm->>Ask : AskUser(callerId, type, resource)
Ask-->>Perm : Decision (+cache options)
Perm->>Cache : Record(result, addToCache, duration)
Perm->>Audit : Log(result, reason="User decision (curator)")
Perm-->>Exec : Allowed/Denied
else Non-curator
Perm->>ACL : Query(type, resource)
ACL-->>Perm : Result or null
alt Match found
Perm->>Audit : Log(result, reason="Global ACL")
Perm-->>Exec : Allowed/Denied
else No match
Perm->>Audit : Log(DENY, reason="No matching rule, default deny")
Perm-->>Exec : Denied
end
end
end
end
Exec->>Exec : ExecuteCore(request) if allowed
Exec-->>Caller : ExecutorResult
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Detailed Component Analysis

### ExecutorBase
Responsibilities:
- Provides a uniform interface for executing operations with timeout
- Runs background worker thread for queued requests
- Isolates exceptions and logs outcomes
- Manages lifecycle (Start/Stop/Dispose)

Key behaviors:
- Execute(request, timeout?): runs ExecuteCore on a task and waits up to the specified timeout; returns ExecutorResult.Failed on timeout or AggregateException
- Enqueue(request): adds to BlockingCollection when running
- Start()/Stop(): manages background thread and graceful shutdown
- ProcessQueue(): consumes items and executes them, catching errors without crashing the processor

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
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

### DiskExecutor
Responsibilities:
- Performs file read/write/delete/list/search operations
- Validates permissions using PermissionManager
- Detects file encodings with BOM and heuristics
- Safely searches content and files with size and access controls

Key behaviors:
- Execute(request, timeout?): checks permission, then runs ExecuteCore with timeout
- ExecuteCore: dispatches by Type to specific handlers
- SearchContentRecursive/SearchFilesRecursive: recursive traversal with UnauthorizedAccessException and IOException handling, text-only filtering, and max results

```mermaid
flowchart TD
Start(["DiskExecutor.Execute"]) --> PermCheck["CheckPermission via PermissionManager"]
PermCheck --> |Denied| ReturnDenied["Return Failed('Permission denied')"]
PermCheck --> |Allowed| RunCore["Run ExecuteCore with timeout"]
RunCore --> Dispatch{"Operation Type"}
Dispatch --> Read["read_file"]
Dispatch --> Write["write_file"]
Dispatch --> Append["append_file"]
Dispatch --> Delete["delete_file"]
Dispatch --> List["list_directory"]
Dispatch --> CreateDir["create_directory"]
Dispatch --> Exists["exists"]
Dispatch --> Info["get_file_info"]
Dispatch --> SearchContent["search_content"]
Dispatch --> SearchFiles["search_files"]
Dispatch --> Unknown["Unknown -> Failed"]
Read --> Done(["Return ExecutorResult"])
Write --> Done
Append --> Done
Delete --> Done
List --> Done
CreateDir --> Done
Exists --> Done
Info --> Done
SearchContent --> Done
SearchFiles --> Done
Unknown --> Done
```

**Diagram sources**
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [DiskExecutor.cs:408-450](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L408-L450)
- [DiskExecutor.cs:521-562](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L521-L562)

**Section sources**
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [DiskExecutor.cs:85-104](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L85-L104)
- [DiskExecutor.cs:110-192](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L110-L192)
- [DiskExecutor.cs:227-252](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L227-L252)
- [DiskExecutor.cs:254-279](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L254-L279)
- [DiskExecutor.cs:281-306](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L306)
- [DiskExecutor.cs:308-342](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L308-L342)
- [DiskExecutor.cs:344-357](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L344-L357)
- [DiskExecutor.cs:359-402](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L359-L402)
- [DiskExecutor.cs:408-450](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L408-L450)
- [DiskExecutor.cs:456-515](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L456-L515)
- [DiskExecutor.cs:521-562](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L521-L562)
- [DiskExecutor.cs:567-605](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L567-L605)
- [DiskExecutor.cs:610-665](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L610-L665)
- [DiskExecutor.cs:698-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L698-L705)

### NetworkExecutor
Responsibilities:
- Executes HTTP requests with method, body, and headers
- Applies timeout and permission checks
- Returns success/failure with status codes and messages

Key behaviors:
- Execute(request, timeout?): checks permission, then sends request via HttpClient with timeout
- Supports JSON bodies and dynamic headers
- Handles network errors and timeouts

```mermaid
sequenceDiagram
participant C as "Caller"
participant N as "NetworkExecutor"
participant P as "PermissionManager"
participant H as "HttpClient"
C->>N : Execute(request, timeout?)
N->>P : CheckPermission(NetworkAccess, URL)
alt Denied
P-->>N : false
N-->>C : Failed("Permission denied")
else Allowed
P-->>N : true
N->>H : SendAsync(method, url, headers, body)
H-->>N : HttpResponseMessage
N-->>C : Successful(responseBody, statusCode) or Failed(error)
end
```

**Diagram sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

**Section sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

### CommandLineExecutor
Responsibilities:
- Executes commands safely with platform-specific shells
- Prevents multi-command injection via dangerous separators
- Captures stdout/stderr and enforces timeout

Key behaviors:
- Execute(request, timeout?): validates input, detects dangerous separators, runs process, captures output, and returns result
- Uses cmd.exe on Windows and bash on other platforms

```mermaid
flowchart TD
Start(["CommandLineExecutor.Execute"]) --> Validate["Validate command not empty"]
Validate --> DetectSep["DetectDangerousSeparator"]
DetectSep --> |Found| Deny["Return Failed('dangerous separator')"]
DetectSep --> |Not Found| Spawn["Spawn process (cmd.exe/bash)"]
Spawn --> Capture["Read stdout/stderr"]
Capture --> Wait["WaitForExit(timeout)"]
Wait --> |Timed out| Kill["Kill process"] --> Timeout["Return Failed('timed out')"]
Wait --> ExitCode{"Exit code == 0?"}
ExitCode --> |Yes| Success["Return Successful(output)"]
ExitCode --> |No| Fail["Return Failed('exit code', stderr)"]
```

**Diagram sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

**Section sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

### Permission System Integration
- PermissionManager orchestrates decisions using priority:
  1) UserFrequencyCache (prefix-based, memory-only)
  2) IPermissionCallback (domain-specific rules)
  3) If AskUser or no callback:
     - Curator: IPermissionAskHandler prompts user; optionally caches decision
     - Non-curator: GlobalACL prefix-matching rules; default deny if no match
- AuditLogger records every decision with reason and persists via ITimeStorage when available
- Executors call PermissionManager.CheckPermission with appropriate PermissionType and resource

```mermaid
classDiagram
class PermissionManager {
+bool CheckPermission(callerId, permissionType, resource) bool
+PermissionResult EvaluatePermission(callerId, permissionType, resource)
+SetCustomCallback(callback)
+ResetCallback()
}
class UserFrequencyCache {
+Record(type, resource, result, addToCache, customExpiration)
+Query(type, resource) PermissionResult?
+Remove(type, resourcePrefix) bool
+Clear()
+GetAll() List<CachedPermission>
}
class GlobalACL {
+AddRule(rule)
+RemoveRule(type, prefix) int
+GetAllRules() List<AclRule>
+Query(type, resource) PermissionResult?
}
class AuditLogger {
+Log(callerId, type, resource, result, reason)
+Query(range) List<AuditEntry>
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, type, resource) AskPermissionResult
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "uses"
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> IPermissionAskHandler : "uses"
PermissionManager --> AuditLogger : "logs"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:91-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:91-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

### Secure File Access Utilities
- PermissionedStreamFactory: Creates read/write/read-write streams only after permission checks; wraps streams in PermissionedStream for typed binary reads/writes
- SafePath: Emulates System.IO.Path with permission checks for operations that touch the filesystem (e.g., GetFullPath, GetTempPath, GetDirectoryInfo, GetFileInfo)

```mermaid
classDiagram
class PermissionedStreamFactory {
+CreateReadStream(callerId, path) PermissionedStream?
+CreateWriteStream(callerId, path, append) PermissionedStream?
+CreateReadWriteStream(callerId, path) PermissionedStream?
}
class PermissionedStream {
+ReadBigEndianInt32() short
+WriteLittleEndian(int) void
+ReadString(length) string
+WriteString(value, fixedLength) void
+ReadVarInt() ulong
+WriteVarInt(ulong) void
}
class SafePath {
+GetFullPath(callerId, path) string?
+GetTempPath(callerId) string?
+GetDirectoryInfo(callerId, path) DirectoryInfo?
+GetFileInfo(callerId, path) FileInfo?
}
PermissionedStreamFactory --> PermissionedStream : "creates"
PermissionedStreamFactory --> PermissionManager : "checks"
SafePath --> PermissionManager : "checks"
```

**Diagram sources**
- [PermissionedStreamFactory.cs:351-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L486)
- [PermissionedStreamFactory.cs:493-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L493-L779)

**Section sources**
- [PermissionedStreamFactory.cs:351-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L486)
- [PermissionedStreamFactory.cs:493-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L493-L779)

## Dependency Analysis
- Executors depend on:
  - ExecutorRequest/ExecutorResult for data contracts
  - PermissionManager for authorization
  - Logging infrastructure for diagnostics
- PermissionManager depends on:
  - UserFrequencyCache for fast repeated decisions
  - IPermissionCallback for domain-specific policies
  - IPermissionAskHandler for user prompts (curators)
  - GlobalACL for non-curator fallback rules
  - AuditLogger for persistent audit trails
- Stream utilities depend on PermissionManager for path-scoped permissions

```mermaid
graph LR
ER["ExecutorRequest"] --> DE["DiskExecutor"]
ER --> NE["NetworkExecutor"]
ER --> CE["CommandLineExecutor"]
ERes["ExecutorResult"] --> DE
ERes --> NE
ERes --> CE
DE --> PM["PermissionManager"]
NE --> PM
CE --> PM
PM --> UFC["UserFrequencyCache"]
PM --> ACL["GlobalACL"]
PM --> IFc["IPermissionCallback"]
PM --> IA["IPermissionAskHandler"]
PM --> AUD["AuditLogger"]
PSF["PermissionedStreamFactory"] --> PM
SP["SafePath"] --> PM
```

**Diagram sources**
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [DiskExecutor.cs:698-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L698-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)

**Section sources**
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)

## Performance Considerations
- Timeouts: All executors enforce timeouts to prevent long-running operations from blocking callers. Tune DefaultTimeout per executor based on workload characteristics.
- Queuing: ExecutorBase supports background queue processing; ensure queue capacity matches expected concurrency to avoid backpressure.
- Frequency cache: High-frequency decisions are cached with prefix matching; consider expiration durations to balance freshness and performance.
- Network pooling: NetworkExecutor uses a shared HttpClient; reuse connections efficiently and set appropriate timeouts.
- File I/O: DiskExecutor filters binary files during content search and limits max file sizes to reduce overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied: Verify callerId has correct PermissionManager configured and that GlobalACL or callback allows the requested resource. Check audit logs for reasons.
- Timed out operations: Increase executor timeout or optimize underlying operations (e.g., reduce search scope).
- Command injection detected: Avoid dangerous separators in commands; use parameterized approaches where possible.
- Stream creation failed: Ensure paths exist and permissions allow access; check SafePath and PermissionedStreamFactory logs.

**Section sources**
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Conclusion
The Executor system centralizes and secures all external I/O operations through a layered permission model, consistent timeout handling, and comprehensive audit logging. Specialized executors encapsulate domain-specific logic while relying on a robust permission pipeline. For future enhancements, implement circuit breaker patterns at the executor level to protect against cascading failures and integrate advanced rate limiting and retry strategies.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating Custom Executors
Steps:
- Define a new static executor class with an Execute(request, timeout?) method
- Perform permission checks via PermissionManager using the appropriate PermissionType
- Implement ExecuteCore to perform the actual operation with proper error handling and logging
- Return ExecutorResult.Successful or ExecutorResult.Failed consistently

Example references:
- See DiskExecutor pattern for permission checking and operation dispatch
- See NetworkExecutor pattern for HTTP request handling
- See CommandLineExecutor pattern for process execution and safety checks

**Section sources**
- [DiskExecutor.cs:32-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L83)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

### Configuring Executor Permissions
- Set up GlobalACL rules for broad allow/deny policies by permission type and resource prefix
- Implement IPermissionCallback for domain-specific logic (e.g., whitelisting domains or paths)
- Configure IPermissionAskHandler for curator-driven user prompts
- Use UserFrequencyCache to cache frequent user decisions with optional expiration

References:
- GlobalACL.AddRule for policy management
- IPermissionCallback.Evaluate for custom rules
- IPermissionAskHandler.AskUser for user prompts
- PermissionManager.EvaluatePermission for pre-evaluation without prompting

**Section sources**
- [GlobalACL.cs:119-127](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L127)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

### Circuit Breaker Pattern Status
Current state:
- NetworkExecutor explicitly notes that circuit breaker is not implemented yet
- Recommendation: Add failure counting, threshold-based tripping, and recovery windows per endpoint or service to prevent cascading failures

[No sources needed since this section provides general guidance]
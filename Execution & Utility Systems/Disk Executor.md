# Disk Executor

<cite>
**Referenced Files in This Document**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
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
This document describes the DiskExecutor system responsible for safe file system operations initiated by AI tools. It covers supported operations, permission checks, path normalization, logging, timeouts, and practical usage patterns such as uploads/downloads, batch operations, recursive directory processing, and streaming considerations. It also documents concurrency, error recovery, and debugging techniques.

## Project Structure
The DiskExecutor resides in the core executors subsystem and integrates with the permission and logging frameworks. The default implementation exposes a DiskTool that demonstrates typical usage patterns.

```mermaid
graph TB
subgraph "Executors"
DE["DiskExecutor.cs"]
EB["ExecutorBase.cs"]
ER["ExecutorRequest.cs"]
ERes["ExecutorResult.cs"]
end
subgraph "Security"
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
SL["ServiceLocator.cs"]
end
subgraph "Tools"
DT["DiskTool.cs"]
end
subgraph "Logging"
LM["LogManager.cs"]
IL["ILogger.cs"]
end
subgraph "Config"
CFG["Config.cs"]
CDB["ConfigDataBase.cs"]
DCFG["DefaultConfigData.cs"]
end
DT --> DE
DE --> PM
DE --> SL
DE --> LM
EB --> LM
CFG --> DCFG
```

**Diagram sources**
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs:1-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L1-L50)
- [ExecutorResult.cs:1-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L1-L65)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [PermissionType.cs:1-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L36)
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [DiskTool.cs:1-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L1-L518)
- [LogManager.cs:1-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L1-L344)
- [ILogger.cs:1-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L1-L161)
- [Config.cs:1-115](file://src/SiliconLife.Core/Config/Config.cs#L1-L115)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [DefaultConfigData.cs:1-194](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L194)

**Section sources**
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [DiskTool.cs:1-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L1-L518)

## Core Components
- DiskExecutor: Static executor that validates permissions, normalizes paths, and dispatches to operation handlers. It logs reads/writes and surfaces failures with structured results.
- ExecutorRequest/ExecutorResult: Unified request/result models used across executors.
- PermissionManager/ServiceLocator: Permission enforcement and per-being permission manager retrieval.
- DiskTool: Demonstrates practical usage (read, write, list, search, replace, etc.) and truncates long outputs for safety.

Key behaviors:
- Path normalization: Uses absolute path resolution to avoid ambiguous paths.
- Permission gating: Requires explicit FileAccess permission per caller.
- Timeout handling: Wraps synchronous execution in a Task with timeout.
- Logging: Emits informational and error logs for all operations.

**Section sources**
- [DiskExecutor.cs:21-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L288)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [DiskTool.cs:23-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L518)

## Architecture Overview
The DiskExecutor sits behind a permission boundary. Tools construct ExecutorRequests and call DiskExecutor.Execute, which:
- Validates caller permission via PermissionManager resolved by ServiceLocator
- Normalizes the path
- Dispatches to operation-specific handlers
- Returns structured results and logs outcomes

```mermaid
sequenceDiagram
participant Tool as "DiskTool"
participant Exec as "DiskExecutor"
participant Perm as "PermissionManager"
participant SL as "ServiceLocator"
participant FS as "File System"
Tool->>Exec : Execute(ExecutorRequest)
Exec->>SL : GetPermissionManager(callerId)
SL-->>Exec : PermissionManager
Exec->>Perm : CheckPermission(callerId, FileAccess, path)
Perm-->>Exec : Allowed/Denied
alt Allowed
Exec->>FS : Perform operation (read/write/list/etc.)
FS-->>Exec : Result or Exception
Exec-->>Tool : ExecutorResult
else Denied
Exec-->>Tool : ExecutorResult(Failed)
end
```

**Diagram sources**
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)

## Detailed Component Analysis

### DiskExecutor Operation Matrix
Supported operations and behaviors:
- read_file: Reads entire file content as text; logs size; fails if missing.
- write_file: Writes content to file; ensures parent directory exists; logs size.
- append_file: Appends content; ensures parent directory exists; logs size.
- delete_file: Deletes file or recursively deletes directory; logs action.
- list_directory: Lists directories and files with sizes; handles empty directories.
- create_directory: Ensures directory exists.
- exists: Tests presence of file or directory.
- get_file_info: Reports metadata for files/directories.

Buffer management and encoding:
- Operations use text-based APIs; no explicit encoding parameter is exposed. The platform default encoding applies implicitly.

Atomicity:
- Individual operations are not atomic across multiple steps (e.g., read-modify-write sequences). For true atomicity, use separate atomic write helpers outside this executor.

Path validation and traversal prevention:
- Path normalization converts to absolute form, reducing relative-path ambiguity.
- Permission checks occur before any filesystem access, acting as a primary defense against unauthorized traversal.

Timeout and concurrency:
- Execute wraps the core logic in a Task and waits up to a timeout (default 30 seconds).
- Asynchronous background processing is available via ExecutorBase-derived executors (not DiskExecutor), which maintain a worker thread and a bounded queue.

Practical examples (usage patterns):
- Upload/download: Use write_file/read_file with appropriate parameters.
- Batch operations: Issue multiple ExecutorRequests sequentially or via DiskTool actions.
- Recursive directory processing: Use list_directory with recursion in higher-level logic (e.g., DiskTool search actions).
- Stream handling: Current operations are text-based and load entire content into memory; for large streams, consider chunked approaches outside this executor.

**Section sources**
- [DiskExecutor.cs:55-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L55-L276)
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)

### Permission and Security Model
- PermissionType.FileAccess governs all file operations.
- PermissionManager resolves decisions via:
  - High-frequency cache
  - Domain-specific callback
  - Curator user ask handler
  - Global ACL fallback
- ServiceLocator provides per-being PermissionManager instances.

Security restrictions:
- Without a PermissionManager for the caller, checks default to false (no implicit bootstrap bypass).
- UnauthorizedAccessException and similar exceptions are surfaced as failures.

Path traversal prevention:
- Absolute path normalization reduces risk from malicious relative paths.
- Additional policy enforcement can be implemented in callbacks or ACLs.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)

### Logging and Debugging
- DiskExecutor logs informational events for successful operations and error events for failures.
- LogManager provides centralized logging with configurable minimum levels and multiple providers.
- ILogger exposes standard log levels and formatting helpers.

Debugging tips:
- Increase global minimum log level to capture more detail.
- Inspect executor logs around the time of failures.
- Use DiskTool’s truncation-aware output to inspect results safely.

**Section sources**
- [DiskExecutor.cs:23-24](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L24)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ILogger.cs:19-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L161)
- [Config.cs:36-46](file://src/SiliconLife.Core/Config/Config.cs#L36-L46)
- [ConfigDataBase.cs:66-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L66-L70)

### Timeouts and Concurrency
- DiskExecutor default timeout is 30 seconds; callers can override per-call.
- ExecutorBase provides asynchronous processing with a bounded queue and background worker thread.
- DiskExecutor itself executes synchronously within a Task and waits for completion up to the timeout.

Operational notes:
- For long-running operations, consider using ExecutorBase-derived executors or adjusting timeouts.
- Queue-based executors support enqueuing multiple requests and processing them sequentially.

**Section sources**
- [DiskExecutor.cs:24-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L24-L53)
- [ExecutorBase.cs:35-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L35-L86)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)

### Practical Examples and Workflows

#### File Upload/Download
- Upload: Construct an ExecutorRequest with type "write_file" and a "content" parameter; call DiskExecutor.Execute.
- Download: Construct an ExecutorRequest with type "read_file"; call DiskExecutor.Execute and read the Output.

```mermaid
sequenceDiagram
participant Tool as "DiskTool"
participant Exec as "DiskExecutor"
participant FS as "File System"
Tool->>Exec : Execute(write_file, path, content)
Exec->>FS : WriteAllText(path, content)
FS-->>Exec : Success/Failure
Exec-->>Tool : ExecutorResult
Tool->>Exec : Execute(read_file, path)
Exec->>FS : ReadAllText(path)
FS-->>Exec : Content or Exception
Exec-->>Tool : ExecutorResult(Output)
```

**Diagram sources**
- [DiskTool.cs:141-312](file://src/SiliconLife.Default/Tools/DiskTool.cs#L141-L312)
- [DiskExecutor.cs:101-126](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L101-L126)
- [DiskExecutor.cs:81-99](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L99)

#### Batch Operations
- Issue multiple ExecutorRequests for read/write/list operations.
- DiskTool demonstrates combining read_file and write_file to implement replace_text and replace_text_all.

```mermaid
flowchart TD
Start(["Start Batch"]) --> R1["read_file(path1)"]
R1 --> W1["write_file(path1, updated)"]
W1 --> R2["read_file(path2)"]
R2 --> W2["write_file(path2, updated)"]
W2 --> End(["End Batch"])
```

**Diagram sources**
- [DiskTool.cs:182-218](file://src/SiliconLife.Default/Tools/DiskTool.cs#L182-L218)
- [DiskTool.cs:220-257](file://src/SiliconLife.Default/Tools/DiskTool.cs#L220-L257)

#### Recursive Directory Processing
- Use list_directory to enumerate entries; implement recursion in higher-level logic (as shown by DiskTool search actions).

```mermaid
flowchart TD
Enter(["Enter Directory"]) --> Enum["Enumerate Entries"]
Enum --> IsDir{"Is Directory?"}
IsDir --> |Yes| Push["Push to Stack/Queue"]
IsDir --> |No| Report["Report File Info"]
Push --> Enum
Report --> Enum
Enum --> Done{"Done?"}
Done --> |No| Enum
Done --> |Yes| Exit(["Exit"])
```

**Diagram sources**
- [DiskTool.cs:368-434](file://src/SiliconLife.Default/Tools/DiskTool.cs#L368-L434)
- [DiskTool.cs:436-516](file://src/SiliconLife.Default/Tools/DiskTool.cs#L436-L516)

#### Stream Handling
- Current operations are text-based and load entire content into memory. For large streams, consider:
  - Chunked read/write loops
  - Using lower-level streams outside this executor
  - Implementing custom executor variants with streaming semantics

[No sources needed since this section provides general guidance]

## Dependency Analysis
```mermaid
classDiagram
class DiskExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-ExecuteReadFile(path) ExecutorResult
-ExecuteWriteFile(path, parameters) ExecutorResult
-ExecuteAppendFile(path, parameters) ExecutorResult
-ExecuteDeleteFile(path) ExecutorResult
-ExecuteListDirectory(path) ExecutorResult
-ExecuteCreateDirectory(path) ExecutorResult
-ExecuteExists(path) ExecutorResult
-ExecuteGetFileInfo(path) ExecutorResult
-CheckPermission(request) bool
}
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
}
class ServiceLocator {
+GetPermissionManager(beingId) PermissionManager
}
class DiskTool {
+Execute(callerId, parameters) ToolResult
}
DiskTool --> DiskExecutor : "calls"
DiskExecutor --> PermissionManager : "checks"
PermissionManager --> ServiceLocator : "resolved via"
```

**Diagram sources**
- [DiskExecutor.cs:30-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L286)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)

**Section sources**
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)

## Performance Considerations
- Text-based operations load entire files into memory; for large files, consider chunked processing or streaming alternatives.
- Directory enumeration lists all entries; for very large directories, paginate or filter results.
- Logging overhead is minimal but can be tuned via global minimum log level.
- Timeouts prevent hangs; adjust per-operation as needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied: Verify the caller’s PermissionManager allows FileAccess for the target path.
- Path not found: Ensure the path is normalized and exists; use exists to probe before operations.
- Operation timed out: Increase timeout or split work into smaller chunks.
- UnauthorizedAccessException: Check directory/file permissions and ACL rules.
- Large output truncated: DiskTool truncates outputs beyond a threshold; retrieve via programmatic means for full content.

Debugging steps:
- Enable detailed logging and review executor logs.
- Confirm ServiceLocator returns a PermissionManager for the caller.
- Validate path normalization and existence prior to invoking operations.

**Section sources**
- [DiskExecutor.cs:32-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L53)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ServiceLocator.cs:112-119](file://src/SiliconLife.Core/ServiceLocator.cs#L112-L119)
- [DiskTool.cs:316-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L316-L326)

## Conclusion
DiskExecutor provides a secure, unified interface for file system operations initiated by AI tools. It enforces permissions, normalizes paths, and offers a concise set of operations with robust logging and timeout handling. For advanced scenarios (streaming, atomic updates, concurrency), extend or compose with additional executor variants and careful policy enforcement.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Supported Operation Types
- read_file: Retrieve entire file content.
- write_file: Write content to a file (ensures parent directory).
- append_file: Append content to a file (ensures parent directory).
- delete_file: Delete a file or recursively delete a directory.
- list_directory: List directory entries with sizes.
- create_directory: Ensure a directory exists.
- exists: Check presence of file or directory.
- get_file_info: Retrieve metadata for files/directories.

**Section sources**
- [DiskExecutor.cs:67-78](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L67-L78)

### Timeout and Configuration Notes
- Default timeout: 30 seconds for DiskExecutor.Execute.
- Global minimum log level is configurable and influences log verbosity.
- ExecutorBase supports asynchronous processing with a background worker and bounded queue.

**Section sources**
- [DiskExecutor.cs:24-25](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L24-L25)
- [Config.cs:36-46](file://src/SiliconLife.Core/Config/Config.cs#L36-L46)
- [ConfigDataBase.cs:66-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L66-L70)
- [ExecutorBase.cs:35-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L35-L56)
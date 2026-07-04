# Disk I/O Executor

<cite>
**Referenced Files in This Document**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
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
This document explains the Disk I/O Executor that handles all file system operations initiated by AI tools. It covers permission checks, path normalization and validation, directory traversal prevention, file size limits, supported operation types, audit logging, and security considerations such as path traversal protection, file type restrictions, and quota management strategies. It also provides examples for configuring disk permissions and handling file operation errors.

## Project Structure
The Disk I/O execution pipeline is implemented across a small set of focused components:
- Disk tool exposes user-facing actions to AI callers and delegates to the executor.
- DiskExecutor performs permission checks, path normalization, and executes file operations with timeouts and logging.
- PermissionManager orchestrates the permission decision chain (frequency cache, callback, curator ask or Global ACL).
- AuditLogger records permission decisions for compliance and auditing.
- Supporting types define request models, permission types/results, and stream-level access controls.

```mermaid
graph TB
subgraph "AI Tool Layer"
DT["DiskTool"]
end
subgraph "Execution Layer"
DE["DiskExecutor"]
ER["ExecutorRequest"]
end
subgraph "Security Layer"
PM["PermissionManager"]
PACB["IPermissionCallback"]
GACL["GlobalACL"]
AL["AuditLogger"]
end
subgraph "IO Abstractions"
PSF["PermissionedStreamFactory"]
end
DT --> DE
DE --> ER
DE --> PM
PM --> PACB
PM --> GACL
PM --> AL
PSF --> PM
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [security.md](file://docs/en/security.md)
- [permission-system.md](file://docs/en/permission-system.md)

## Core Components
- DiskTool: Exposes actions like read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info, search_files, search_content, plus text-centric helpers (count_lines, read_lines, replace_text, etc.). It validates parameters, enforces text-only constraints where appropriate, and forwards requests to DiskExecutor.
- DiskExecutor: Centralized, permission-checked file system operations with timeout control, path normalization, encoding detection, recursive search with safeguards, and comprehensive logging.
- PermissionManager: Implements the three-tier permission decision process (frequency cache → callback → curator ask or Global ACL), with audit logging integration.
- AuditLogger: Persists and queries permission decisions for auditability.
- PermissionedStreamFactory: Provides permission-checked streams and SafePath utilities for lower-level IO with integrated permission checks.

Key responsibilities:
- Path normalization and traversal prevention via absolute path resolution.
- Text-only enforcement for read-oriented actions at the tool layer.
- File size limits for content searches and configurable max results.
- Timeout enforcement for long-running operations.
- Audit logging for all permission decisions.

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)

## Architecture Overview
The execution flow ensures every disk operation passes through a strict permission gate before touching the filesystem.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant Tool as "DiskTool"
participant Exec as "DiskExecutor"
participant Perm as "PermissionManager"
participant Callback as "IPermissionCallback"
participant ACL as "GlobalACL"
participant Audit as "AuditLogger"
Caller->>Tool : action + parameters
Tool->>Exec : ExecutorRequest(callerId, path, type, params)
Exec->>Perm : CheckPermission(callerId, FileAccess, path)
Perm->>Perm : Query frequency cache
alt cached decision
Perm-->>Exec : Allowed/Denied
else no cache
Perm->>Callback : Evaluate(...)
alt Allowed/Denied
Perm-->>Exec : Allowed/Denied
else AskUser
alt Curator
Perm->>Perm : AskUser via handler
Perm-->>Exec : Allowed/Denied
else Non-curator
Perm->>ACL : Query(type, resource)
alt matched rule
Perm-->>Exec : Allowed/Denied
else no match
Perm-->>Exec : Denied
end
end
end
end
Exec->>Exec : Execute operation (read/write/list/search/etc.)
Exec-->>Tool : ExecutorResult
Tool-->>Caller : ToolResult
Note over Perm,Audit : All decisions are logged by AuditLogger
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Detailed Component Analysis

### DiskTool
Responsibilities:
- Validates required parameters per action.
- Enforces text-only constraints for read-like actions using a shared helper.
- Delegates to DiskExecutor for actual IO.
- Truncates large outputs to protect UI and logs.

Notable behaviors:
- Actions requiring a path validate presence and non-empty values.
- Search actions accept keyword/pattern/max_results/case_sensitive and optional directory.
- Text helpers (count_lines, read_lines, replace_text, replace_text_all, replace_lines, clear_file) perform pre-checks and then call DiskExecutor.

Error handling:
- Returns descriptive failures for missing parameters, invalid ranges, or unsupported file types.

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

### DiskExecutor
Responsibilities:
- Entry point for all disk operations initiated by AI tools.
- Performs permission checks, normalizes paths, applies timeouts, and executes operations safely.
- Supports operations: read_file, write_file, append_file, delete_file, list_directory, create_directory, exists, get_file_info, search_content, search_files.

Security and safety features:
- Permission gating via PermissionManager before any IO.
- Path normalization to absolute form to mitigate traversal risks.
- Text-only enforcement for read operations at the tool layer; executor supports binary metadata via get_file_info.
- Content search includes:
  - Only text/code files based on extension heuristics.
  - Max file size limit (default 10 MB) to prevent heavy reads.
  - Max results cap to avoid excessive output.
  - Graceful handling of UnauthorizedAccessException and IOException during recursion.
- Encoding detection for reads: explicit parameter > BOM detection > UTF-8 default. Includes GBK heuristic fallback.

Timeouts and error handling:
- Default timeout enforced around core execution.
- Aggregate exceptions unwrapped to return meaningful messages.
- Comprehensive logging for success and failure cases.

```mermaid
flowchart TD
Start(["Execute(request)"]) --> CheckPerm["CheckPermission(callerId, FileAccess, path)"]
CheckPerm --> |Denied| FailPerm["Return Failed: Permission denied"]
CheckPerm --> |Allowed| Normalize["Normalize path to absolute"]
Normalize --> Dispatch{"Operation Type"}
Dispatch --> |read_file| ReadFile["Read with encoding detection"]
Dispatch --> |write_file| WriteFile["Write with dir creation if needed"]
Dispatch --> |append_file| AppendFile["Append with dir creation if needed"]
Dispatch --> |delete_file| DeleteFile["Delete file or directory recursively"]
Dispatch --> |list_directory| ListDir["List entries with sizes"]
Dispatch --> |create_directory| MkDir["Create directory tree"]
Dispatch --> |exists| Exists["Check existence"]
Dispatch --> |get_file_info| FileInfo["Get file/directory info"]
Dispatch --> |search_content| SearchContent["Recursive content search<br/>text-only, size caps, result caps"]
Dispatch --> |search_files| SearchFiles["Recursive name search"]
Dispatch --> |unknown| Unknown["Return Failed: unknown type"]
ReadFile --> LogRead["Log success/failure"]
WriteFile --> LogWrite["Log success/failure"]
AppendFile --> LogAppend["Log success/failure"]
DeleteFile --> LogDelete["Log success/failure"]
ListDir --> LogList["Log success/failure"]
MkDir --> LogMkDir["Log success/failure"]
Exists --> ReturnExists["Return boolean string"]
FileInfo --> LogInfo["Log success/failure"]
SearchContent --> LogSearchC["Log success/failure"]
SearchFiles --> LogSearchF["Log success/failure"]
Unknown --> End(["Exit"])
LogRead --> End
LogWrite --> End
LogAppend --> End
LogDelete --> End
LogList --> End
LogMkDir --> End
ReturnExists --> End
LogInfo --> End
LogSearchC --> End
LogSearchF --> End
```

**Diagram sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

**Section sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)

### Permission Manager Integration
Decision chain:
1. Frequency cache (per-being, memory-only).
2. Custom callback (IPermissionCallback).
3. Branch:
   - Curator: AskUser via handler.
   - Non-curator: GlobalACL prefix rules; default deny if no match.

All decisions are audited via AuditLogger.

```mermaid
classDiagram
class PermissionManager {
+CheckPermission(callerId, permissionType, resource) bool
+EvaluatePermission(callerId, permissionType, resource) PermissionResult
-AuditLog(callerId, permissionType, resource, result, reason) void
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class GlobalACL {
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
}
class AuditLogger {
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> AuditLogger : "logs"
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

### Stream-Level Access Controls
For lower-level IO, PermissionedStreamFactory and SafePath enforce permission checks consistently:
- CreateReadStream, CreateWriteStream, CreateReadWriteStream normalize paths and check permissions before opening streams.
- SafePath.GetFullPath resolves absolute paths and verifies permissions.

These abstractions ensure plugins and other subsystems cannot bypass the permission model.

**Section sources**
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)

## Dependency Analysis
High-level dependencies:
- DiskTool depends on DiskExecutor and uses shared text-file detection.
- DiskExecutor depends on PermissionManager and ServiceLocator for permission checks and logging.
- PermissionManager composes UserFrequencyCache (internal), IPermissionCallback, GlobalACL, and AuditLogger.
- PermissionedStreamFactory integrates with PermissionManager for stream-level checks.

```mermaid
graph LR
DT["DiskTool"] --> DE["DiskExecutor"]
DE --> PM["PermissionManager"]
PM --> PACB["IPermissionCallback"]
PM --> GACL["GlobalACL"]
PM --> AL["AuditLogger"]
PSF["PermissionedStreamFactory"] --> PM
```

**Diagram sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)

## Performance Considerations
- Timeouts: DiskExecutor wraps operations with a default timeout to prevent indefinite blocking.
- Output truncation: DiskTool truncates very large outputs to reduce payload size.
- Search limits: Content and file searches support max_results and max_file_size to bound CPU and I/O usage.
- Text-only filtering: Content search skips binary files to avoid expensive decoding and scanning.
- Queueing and isolation: Executors follow a consistent pattern with independent scheduling and exception isolation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied:
  - Ensure the caller has an active PermissionManager and matching ACL or callback rule.
  - Review frequency cache behavior and curator vs non-curator branching.
- Path not found or traversal blocked:
  - Verify path normalization and that the target exists under allowed prefixes.
- Operation timed out:
  - Increase timeout or optimize underlying IO; review long-running searches.
- Large output truncated:
  - Adjust expectations or use paginated actions (e.g., read_lines) instead of full reads.
- Binary file read rejected:
  - Use get_file_info for binary metadata; text-only actions require text/code files.

Operational references:
- Permission decision flow and defaults are documented in the security and permission system guides.

**Section sources**
- [security.md](file://docs/en/security.md)
- [permission-system.md](file://docs/en/permission-system.md)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

## Conclusion
The Disk I/O Executor centralizes and secures all file system operations initiated by AI tools. It enforces permission checks, normalizes paths, limits resource consumption, and provides robust audit trails. Together with the permission manager and stream-level guards, it offers a strong defense-in-depth posture against unsafe disk access while remaining flexible for legitimate workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Supported Disk Operations
- read_file: Reads text files with encoding detection.
- write_file: Writes content, creating directories as needed.
- append_file: Appends content, creating directories as needed.
- delete_file: Deletes files or directories recursively.
- list_directory: Lists files and directories with sizes.
- create_directory: Creates directory trees.
- exists: Checks existence of file or directory.
- get_file_info: Retrieves metadata for files or directories.
- search_files: Recursively finds files by name with filters.
- search_content: Recursively searches text/code file contents with filters.

**Section sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

### Security Considerations
- Path traversal prevention: Absolute path normalization reduces traversal risk.
- File type restrictions: Read-oriented actions enforce text-only via extension heuristics.
- Quota management: Use Global ACL rules to restrict broad paths; apply max_file_size and max_results for scans.
- Audit logging: All permission decisions are recorded for traceability.

**Section sources**
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [security.md](file://docs/en/security.md)

### Examples: Configuring Disk Permissions
- Add a Global ACL rule allowing project directory access:
  - Set a rule for FileAccess with a resource prefix matching your project root.
- Use a custom callback to implement domain-specific logic (e.g., time-based allowances).
- For curator workflows, configure the ask handler to prompt users when needed.

References:
- Global ACL structure and persistence.
- Permission evaluation and ask flows.

**Section sources**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [permission-system.md](file://docs/en/permission-system.md)

### Example: Handling File Operation Errors
- Missing parameters: Validate inputs early in DiskTool and return clear failures.
- Permission denied: Surface the denial message from DiskExecutor.
- Not found: Distinguish between file and directory not found scenarios.
- Timed out: Report timeout and consider adjusting timeouts or optimizing operations.

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
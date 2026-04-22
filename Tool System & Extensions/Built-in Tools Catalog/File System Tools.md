# File System Tools

<cite>
**Referenced Files in This Document**
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Default/Tools/DatabaseTool.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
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

## Introduction
This document provides comprehensive documentation for file system and database tools in the project. It focuses on:
- DiskTool for file operations including read/write, directory management, and file system navigation
- DatabaseTool for database connectivity, query execution, and data manipulation

It covers parameter schemas, security considerations, permission enforcement, error handling, and practical integration patterns. The goal is to help both developers and operators understand how these tools work, how to configure them safely, and how to integrate them into automated workflows.

## Project Structure
The tools are implemented as part of the default application package and rely on shared core infrastructure for execution, permissions, and result handling.

```mermaid
graph TB
subgraph "Default Tools"
DT["DiskTool.cs"]
DBT["DatabaseTool.cs"]
end
subgraph "Core Infrastructure"
TM["ToolManager.cs"]
IT["ITool.cs"]
TD["ToolDefinition.cs"]
ER["ExecutorRequest.cs"]
EXR["ExecutorResult.cs"]
TR["ToolResult.cs"]
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
SMA["SiliconManagerOnlyAttribute.cs"]
end
DT --> TM
DBT --> TM
DT --> ER
DBT --> ER
ER --> EXR
DT --> PM
DBT --> SMA
TM --> IT
TM --> TD
TM --> TR
```

**Diagram sources**
- [DiskTool.cs:23-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L327)
- [DatabaseTool.cs:26-307](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L307)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [PermissionManager.cs:27-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L188)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)

**Section sources**
- [DiskTool.cs:23-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L327)
- [DatabaseTool.cs:26-307](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L307)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

## Core Components
- DiskTool: Provides a JSON Schema-based parameter interface and orchestrates file/directory operations via DiskExecutor. It supports actions such as read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info, count_lines, read_lines, clear_file, replace_lines, replace_text, replace_text_all, list_drives, search_files, and search_content.
- DatabaseTool: Provides a JSON Schema-based parameter interface for database operations. It supports actions query, manage, and list_connections. It includes safety checks against destructive SQL and masking of sensitive connection string parts. Access is restricted to Silicon Curator or via explicit permission callback.

Key result and request abstractions:
- ExecutorRequest: Unified request model for executors.
- ExecutorResult: Result of executor operations.
- ToolResult: Result of tool executions.
- ToolDefinition: Tool metadata for AI function definitions.

**Section sources**
- [DiskTool.cs:41-112](file://src/SiliconLife.Default/Tools/DiskTool.cs#L41-L112)
- [DatabaseTool.cs:43-105](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L43-L105)
- [ExecutorRequest.cs:20-49](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L49)
- [ExecutorResult.cs:19-64](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L64)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

## Architecture Overview
The tools are invoked through ToolManager, which resolves tools by name and delegates execution to the tool’s Execute method. DiskTool uses DiskExecutor for actual file system operations, enforcing permissions via PermissionManager. DatabaseTool currently returns placeholder results and is annotated as SiliconManagerOnly.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TM as "ToolManager"
participant Tool as "ITool (DiskTool/DatabaseTool)"
participant Exec as "DiskExecutor (for DiskTool)"
participant Perm as "PermissionManager"
Caller->>TM : ExecuteTool(name, callerId, params)
TM->>Tool : Execute(callerId, params)
alt DiskTool
Tool->>Exec : Execute(ExecutorRequest)
Exec->>Perm : CheckPermission(callerId, FileAccess, path)
Perm-->>Exec : Allowed/Denied
alt Allowed
Exec-->>Tool : ExecutorResult.Successful
Tool-->>TM : ToolResult.Successful
else Denied
Exec-->>Tool : ExecutorResult.Failed("Permission denied")
Tool-->>TM : ToolResult.Failed
end
else DatabaseTool
Tool-->>TM : ToolResult.Successful/Failed (placeholder)
end
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [DatabaseTool.cs:107-123](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L107-L123)

## Detailed Component Analysis

### DiskTool
DiskTool exposes a JSON Schema describing supported actions and parameters. It validates inputs, constructs ExecutorRequest objects, and routes operations to DiskExecutor. It also implements specialized logic for counting lines, reading line ranges, replacing text/lines, clearing files, listing drives, and searching files/content.

- Parameter schema highlights:
  - Required: action
  - Optional parameters vary by action (e.g., path, content, start_line, line_count, old_text, new_text, keyword, directory, pattern, max_results, case_sensitive)
- Specialized behaviors:
  - count_lines: Reads file content and counts newline-separated lines
  - read_lines: Validates 1-based start_line and positive line_count, then returns a slice of lines
  - replace_text: Requires unique occurrence of old_text; replaces exactly once
  - replace_text_all: Counts occurrences and replaces all; logs match count
  - replace_lines: Replaces lines starting at a 1-based index with provided content
  - clear_file: Writes empty content to a file
  - list_drives: Enumerates drives with type, capacity, and readiness
  - search_files/search_content: Recursive directory traversal with configurable pattern, max_results, and case sensitivity; handles UnauthorizedAccessException and IOException per directory

```mermaid
flowchart TD
Start(["Execute DiskTool"]) --> CheckAction["Validate 'action' parameter"]
CheckAction --> Action{"Action type?"}
Action --> |list_drives| ListDrives["List drives with type/capacity"]
Action --> |search_files| SearchFiles["Validate keyword/dir/pattern<br/>Traverse directories recursively<br/>Return matches up to max_results"]
Action --> |search_content| SearchContent["Validate keyword/dir/pattern<br/>Read files and scan for keyword<br/>Return matches with line context"]
Action --> |count_lines| CountLines["Read file and split by newline<br/>Return line count"]
Action --> |read_lines| ReadLines["Validate start_line and line_count<br/>Return sliced lines"]
Action --> |replace_text| ReplaceText["Validate old_text/new_text<br/>Ensure unique occurrence<br/>Replace once"]
Action --> |replace_text_all| ReplaceTextAll["Validate old_text/new_text<br/>Count occurrences<br/>Replace all"]
Action --> |replace_lines| ReplaceLines["Validate start_line and content<br/>Overlay/append lines"]
Action --> |clear_file| ClearFile["Write empty content"]
Action --> |other| Route["Build ExecutorRequest and route to DiskExecutor"]
ListDrives --> End(["Return ToolResult"])
SearchFiles --> End
SearchContent --> End
CountLines --> End
ReadLines --> End
ReplaceText --> End
ReplaceTextAll --> End
ReplaceLines --> End
ClearFile --> End
Route --> End
```

**Diagram sources**
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)

**Section sources**
- [DiskTool.cs:41-112](file://src/SiliconLife.Default/Tools/DiskTool.cs#L41-L112)
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)

### DiskExecutor
DiskExecutor is a static executor that:
- Normalizes paths
- Enforces permissions via PermissionManager
- Executes operations with a timeout
- Returns structured results

Supported operations include read_file, write_file, append_file, delete_file, list_directory, create_directory, exists, and get_file_info.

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
+CheckPermission(callerId, permissionType, resource) bool
}
DiskExecutor --> PermissionManager : "checks permissions"
```

**Diagram sources**
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [DiskExecutor.cs:55-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L55-L79)
- [DiskExecutor.cs:81-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L276)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### DatabaseTool
DatabaseTool defines a JSON Schema for database operations with actions:
- query: Execute SQL with optional parameters and max_rows limit
- manage: Perform create_table, insert, update, delete operations
- list_connections: Placeholder for listing configured connections

Security measures:
- Dangerous SQL detection (e.g., DROP, TRUNCATE, SHUTDOWN, EXEC/EXECUTE)
- Connection string masking for sensitive parts
- Delete operations require a where_clause to prevent accidental full-table deletions
- Access restricted to Silicon Curator via [SiliconManagerOnly] attribute

```mermaid
flowchart TD
Start(["Execute DatabaseTool"]) --> CheckAction["Validate 'action' parameter"]
CheckAction --> Action{"Action type?"}
Action --> |query| Query["Validate connection_string and sql<br/>Check for dangerous SQL<br/>Return placeholder result"]
Action --> |manage| Manage["Validate connection_string and operation<br/>Dispatch to create_table/insert/update/delete"]
Manage --> CT["create_table: Validate table_name and schema"]
Manage --> INS["insert: Validate table_name and data"]
Manage --> UPD["update: Validate table_name and data"]
Manage --> DEL["delete: Require where_clause"]
Action --> |list_connections| LC["Return placeholder for connections"]
Query --> End(["Return ToolResult"])
CT --> End
INS --> End
UPD --> End
DEL --> End
LC --> End
```

**Diagram sources**
- [DatabaseTool.cs:107-307](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L107-L307)

**Section sources**
- [DatabaseTool.cs:43-105](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L43-L105)
- [DatabaseTool.cs:107-307](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L107-L307)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)

### ToolManager and ToolResult/ToolDefinition
- ToolManager registers tools, scans assemblies, and executes tools by name. It supports curator-only scanning and maintains a thread-safe registry.
- ToolDefinition encapsulates tool metadata for AI function definitions.
- ToolResult wraps success/failure messages and optional structured data.

```mermaid
classDiagram
class ToolManager {
+RegisterTool(tool) void
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
+GetTool(name) ITool?
+HasTool(name) bool
+GetToolNames() string[]
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolResult {
+bool Success
+string Message
+object Data
}
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "returns"
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolManager.cs:57-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L57-L114)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Dependency Analysis
- DiskTool depends on DiskExecutor for IO operations and on PermissionManager for access control.
- DatabaseTool is annotated as SiliconManagerOnly and currently returns placeholder results.
- ToolManager provides a unified entry point for tool invocation and metadata exposure.

```mermaid
graph LR
DT["DiskTool"] --> DE["DiskExecutor"]
DE --> PM["PermissionManager"]
DBT["DatabaseTool"] --> SMA["SiliconManagerOnly"]
TM["ToolManager"] --> DT
TM --> DBT
TM --> IT["ITool"]
TM --> TD["ToolDefinition"]
TM --> TR["ToolResult"]
```

**Diagram sources**
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [DatabaseTool.cs:26-27](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L26-L27)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

**Section sources**
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)

## Performance Considerations
- DiskTool truncates very long file outputs to avoid overwhelming responses.
- DiskExecutor enforces a default timeout for operations and logs errors for failures.
- DiskTool’s search_files and search_content traverse directories recursively; consider limiting max_results and using appropriate patterns to reduce overhead.
- DatabaseTool placeholders indicate that actual database connectivity is not implemented yet; avoid heavy operations until real connectivity is added.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing required parameters: Both DiskTool and DatabaseTool validate required parameters and return descriptive failures.
- Permission denied: DiskExecutor checks permissions via PermissionManager; ensure the caller has FileAccess permission for the target path.
- Dangerous SQL operations: DatabaseTool blocks destructive operations; adjust SQL statements to avoid blocked patterns.
- Delete without where_clause: DatabaseTool requires a where_clause for delete operations; add a restrictive condition.
- Timeout or exceptions: DiskExecutor applies timeouts and catches exceptions; review logs for underlying causes.

**Section sources**
- [DiskTool.cs:116-138](file://src/SiliconLife.Default/Tools/DiskTool.cs#L116-L138)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [DatabaseTool.cs:149-153](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L149-L153)
- [DatabaseTool.cs:288-292](file://src/SiliconLife.Default/Tools/DatabaseTool.cs#L288-L292)

## Conclusion
DiskTool and DatabaseTool provide a robust, permission-enforced framework for file system and database operations. DiskTool offers extensive file and directory capabilities with safety checks and search features. DatabaseTool introduces strong safeguards against destructive operations and restricts access to trusted curators. Together with ToolManager and shared executors, they form a secure and extensible foundation for AI-driven automation.
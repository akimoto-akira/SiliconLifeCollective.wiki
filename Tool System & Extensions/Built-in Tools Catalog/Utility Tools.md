# Utility Tools

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [LogTool.cs](file://src/SiliconLife.Default/Tools/LogTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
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
This document describes the utility tools that provide system-level functionality for silicon beings. It focuses on three categories:
- SystemTool: retrieves host system information and performs OS-level queries (processes, environment variables, system info, resource usage).
- LogTool: queries historical operation records, tool call history, conversation history, and exports logs.
- SearchTool: content search capabilities across files and directories.

For each tool, we document parameter schemas, return value formats, usage examples, integration patterns, security considerations, performance implications, and best practices.

## Project Structure
The tool framework is defined in the core library and implemented in the default package. Tools adhere to a common interface and are managed by a central ToolManager. Each tool defines a JSON Schema describing its parameters and returns a standardized ToolResult.

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
ToolManager["ToolManager.cs"]
ToolDefinition["ToolDefinition.cs"]
ToolResult["ToolResult.cs"]
end
subgraph "Default Tools"
SystemTool["SystemTool.cs"]
LogTool["LogTool.cs"]
DiskTool["DiskTool.cs"]
NetworkTool["NetworkTool.cs"]
PermissionTool["PermissionTool.cs"]
CalendarTool["CalendarTool.cs"]
TaskTool["TaskTool.cs"]
TimerTool["TimerTool.cs"]
end
ITool --> ToolManager
ToolManager --> SystemTool
ToolManager --> LogTool
ToolManager --> DiskTool
ToolManager --> NetworkTool
ToolManager --> PermissionTool
ToolManager --> CalendarTool
ToolManager --> TaskTool
ToolManager --> TimerTool
ToolDefinition --> ToolManager
ToolResult --> ToolManager
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [LogTool.cs:23-298](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L298)
- [DiskTool.cs:23-574](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L574)
- [NetworkTool.cs:24-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L139)
- [PermissionTool.cs:25-457](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L457)
- [CalendarTool.cs:23-367](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L367)
- [TaskTool.cs:22-368](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L368)
- [TimerTool.cs:22-438](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L438)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

## Core Components
- ITool: Defines the contract for all tools, including name, description, localized display name, parameter schema, and execution method.
- ToolManager: Central registry and executor for tools. Scans assemblies for ITool implementations, exposes tool definitions for AI, and executes tools with caller identity and parameters.
- ToolDefinition: Lightweight DTO containing tool metadata for AI function definitions.
- ToolResult: Standardized result container with success flag, message, and optional structured data.

Key behaviors:
- Parameter schemas are JSON Schema objects with top-level type "object".
- ToolManager locks internal collections for thread safety.
- ToolManager scans assemblies and filters by [SiliconManagerOnly] attribute depending on mode.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-241](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L241)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Architecture Overview
The tool invocation flow is:
1. AI requests a tool call with parameters.
2. ToolManager resolves the tool by name and validates parameters against its JSON Schema.
3. ToolManager invokes Tool.Execute with callerId and parameters.
4. Tool performs the operation and returns ToolResult.
5. ToolManager logs and returns the result.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant T as "ITool"
participant Exec as "Executors"
AI->>TM : "ExecuteTool(name, callerId, params)"
TM->>TM : "Lookup tool and validate schema"
TM->>T : "Execute(callerId, params)"
alt "Tool needs system ops"
T->>Exec : "Execute(request)"
Exec-->>T : "ExecutorResult"
end
T-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:50-51](file://src/SiliconLife.Core/Tools/ITool.cs#L50-L51)

## Detailed Component Analysis

### SystemTool
Purpose: Query host OS information and environment variables, list and search processes, and report system resource usage.

Parameters (JSON Schema):
- action: string, required. One of list_processes, find_process, get_env, get_env_all, system_info, resource_usage.
- variable: string. Required for get_env.
- pattern: string. Required for find_process; supports ? and * wildcards.
- limit: integer. Optional for list_processes; default 30; -1 means no limit.

Return value: ToolResult with Success, Message, and optional Data. Messages are formatted human-readable strings; Data is not used.

Execution logic:
- list_processes: Executes platform-specific process listing command and optionally truncates output by limit.
- find_process: Lists processes and filters by wildcard-matching process name.
- get_env: Reads a single environment variable.
- get_env_all: Enumerates and sorts all environment variables, truncating output.
- system_info: Returns OS, machine, .NET runtime, processor count, working directory, and bitness.
- resource_usage: On Windows, samples GlobalMemoryStatusEx and aggregates CPU usage across all processes; on Unix-like, reads /proc/meminfo and /proc/stat.

Security considerations:
- Uses CommandLineExecutor with caller identity; ensure executor pipeline is secured.
- Wildcard matching avoids shell injection risks.
- Resource sampling may require elevated privileges on some platforms.

Performance considerations:
- list_processes and find_process may be slow on systems with many processes.
- resource_usage samples CPU over ~500ms; memory usage is instantaneous on Windows, sampled on Unix.

Integration patterns:
- Call with action=list_processes and limit to constrain output.
- Use find_process with pattern to locate services or applications.
- Use get_env/get_env_all for diagnostics and configuration checks.
- Use system_info and resource_usage for health monitoring.

Usage examples:
- List top 50 processes: action=list_processes, limit=50
- Find processes by pattern: action=find_process, pattern=dotnet*
- Get a specific environment variable: action=get_env, variable=PATH
- Get all environment variables: action=get_env_all
- Get system info: action=system_info
- Get CPU and memory usage: action=resource_usage

```mermaid
flowchart TD
Start(["Execute(action)"]) --> CheckAction{"action"}
CheckAction --> |list_processes| LP["Build command<br/>Run CLI<br/>Parse CSV/PS"]
CheckAction --> |find_process| FP["List processes<br/>Wildcard match name"]
CheckAction --> |get_env| GE["Read env var"]
CheckAction --> |get_env_all| GA["Enumerate vars<br/>Sort and truncate"]
CheckAction --> |system_info| SI["Gather OS/.NET info"]
CheckAction --> |resource_usage| RU["Windows: memory+CPU sample<br/>Unix: /proc parsing"]
LP --> Out["Return formatted message"]
FP --> Out
GE --> Out
GA --> Out
SI --> Out
RU --> Out
```

**Diagram sources**
- [SystemTool.cs:76-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L398)

**Section sources**
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)

### LogTool
Purpose: Query historical operation records, tool call history, conversation history, and export logs for a silicon being.

Parameters (JSON Schema):
- action: string, required. One of query_operations, query_tool_calls, query_conversations, export.
- since/until: string (ISO 8601). Optional for query_operations.
- action_filter: string. Optional for query_operations.
- max_count: integer. Optional, default 50.
- tool_name: string. Optional for query_tool_calls.
- success_only: boolean. Optional for query_tool_calls.
- session_id: string. Optional for query_conversations.
- keyword: string. Optional for query_conversations.
- format: string. Required for export, enum json or text.
- time_range: object. Optional for export; contains since and until.

Return value: ToolResult with Success, Message, and optional Data. Current implementation returns placeholder messages indicating partial implementation.

Execution logic:
- query_operations: Placeholder; collects parameters and returns a note that operation logs are not fully implemented.
- query_tool_calls: Placeholder; collects filters and returns a note that tool call history is not fully implemented.
- query_conversations: Placeholder; collects filters and returns a note that conversation history is not fully implemented.
- export: Placeholder; validates format and returns a note that export is not fully implemented.

Security considerations:
- Access is scoped to the caller’s silicon being identity.
- No sensitive data is returned in current placeholders.

Performance considerations:
- Placeholder logic avoids heavy operations; future implementations should add pagination and filtering.

Integration patterns:
- Use max_count to bound results.
- Use filters to narrow results for each query action.

Usage examples:
- Query recent operations: action=query_operations, since=2026-01-01T00:00:00Z, until=2026-01-02T00:00:00Z, max_count=100
- Query tool calls: action=query_tool_calls, tool_name=disk, success_only=true, max_count=50
- Query conversations: action=query_conversations, session_id=..., keyword=searchTerm, max_count=50
- Export logs: action=export, format=json, time_range={"since":"2026-01-01T00:00:00Z","until":"2026-01-02T00:00:00Z"}

```mermaid
flowchart TD
Start(["Execute(action)"]) --> CheckAction{"action"}
CheckAction --> |query_operations| QO["Collect since/until/action_filter/max_count<br/>Placeholder note"]
CheckAction --> |query_tool_calls| QC["Collect tool_name/success_only/max_count<br/>Placeholder note"]
CheckAction --> |query_conversations| QV["Collect session_id/keyword/max_count<br/>Placeholder note"]
CheckAction --> |export| EX["Validate format<br/>Optional time_range<br/>Placeholder note"]
QO --> Out["Return message"]
QC --> Out
QV --> Out
EX --> Out
```

**Diagram sources**
- [LogTool.cs:109-298](file://src/SiliconLife.Default/Tools/LogTool.cs#L109-L298)

**Section sources**
- [LogTool.cs:23-298](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L298)

### SearchTool
Note: The file SearchTool.cs is not present in the repository. Based on the project structure and the presence of DiskTool with search capabilities, it appears that content search is provided by DiskTool.search_content and DiskTool.search_files. Therefore, this document consolidates search-related functionality under DiskTool.

Parameters (JSON Schema subset for search actions):
- action: string, required. One of search_files, search_content.
- keyword: string, required for both actions.
- directory: string. Optional; defaults to current directory.
- pattern: string. Optional; defaults to "*.*".
- max_results: integer. Optional; default 50.
- case_sensitive: boolean. Optional; default false.

Return value: ToolResult with Success, Message, and optional Data. Messages describe counts and matched items.

Execution logic:
- search_files: Recursively enumerates files, filters by filename containing keyword (case-insensitive by default), and truncates results.
- search_content: Recursively enumerates files, reads content, and reports lines containing the keyword with context.

Security considerations:
- Directory traversal is constrained by enumeration; unauthorizedAccessException and IOException are handled per-directory.
- Large files are skipped if unreadable.

Performance considerations:
- Recursive directory traversal can be expensive; tune directory, pattern, and max_results.
- search_content reads entire files; consider limiting scope and using case-sensitive search when appropriate.

Integration patterns:
- Use directory and pattern to narrow scope.
- Use case_sensitive=false for broad matches; true for precise matches.
- Use max_results to cap output.

Usage examples:
- Search filenames: action=search_files, keyword=.cs, directory=/src, pattern=*.cs, max_results=100
- Search content: action=search_content, keyword=TODO, directory=/src, case_sensitive=false, max_results=50

```mermaid
flowchart TD
Start(["Execute(action)"]) --> CheckAction{"action"}
CheckAction --> |search_files| SF["Validate keyword<br/>Set defaults<br/>Enumerate files recursively<br/>Filter by name"]
CheckAction --> |search_content| SC["Validate keyword<br/>Set defaults<br/>Enumerate files recursively<br/>Read and scan content"]
SF --> Out["Return count and matches"]
SC --> Out
```

**Diagram sources**
- [DiskTool.cs:369-574](file://src/SiliconLife.Default/Tools/DiskTool.cs#L369-L574)

**Section sources**
- [DiskTool.cs:23-574](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L574)

## Dependency Analysis
- ToolManager depends on ITool implementations and uses reflection to discover tools.
- SystemTool depends on CommandLineExecutor and OS-specific APIs.
- LogTool depends on ServiceLocator to access being-specific logs and history.
- DiskTool depends on DiskExecutor and file system APIs.
- NetworkTool depends on NetworkExecutor and HTTP stack.
- PermissionTool depends on PermissionManager and GlobalACL.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
ST["SystemTool"] --> CE["CommandLineExecutor"]
LT["LogTool"] --> SL["ServiceLocator"]
DT["DiskTool"] --> DE["DiskExecutor"]
NT["NetworkTool"] --> NE["NetworkExecutor"]
PT["PermissionTool"] --> PM["PermissionManager"]
PT --> GA["GlobalACL"]
```

**Diagram sources**
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [SystemTool.cs:107-146](file://src/SiliconLife.Default/Tools/SystemTool.cs#L107-L146)
- [LogTool.cs:149-280](file://src/SiliconLife.Default/Tools/LogTool.cs#L149-L280)
- [DiskTool.cs:142-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L142-L327)
- [NetworkTool.cs:105-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L119)
- [PermissionTool.cs:147-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L147-L456)

**Section sources**
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [SystemTool.cs:107-146](file://src/SiliconLife.Default/Tools/SystemTool.cs#L107-L146)
- [LogTool.cs:149-280](file://src/SiliconLife.Default/Tools/LogTool.cs#L149-L280)
- [DiskTool.cs:142-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L142-L327)
- [NetworkTool.cs:105-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L119)
- [PermissionTool.cs:147-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L147-L456)

## Performance Considerations
- SystemTool.list_processes and find_process: On large systems, process enumeration and CSV parsing can be costly. Use limit and pattern to constrain scope.
- SystemTool.resource_usage: CPU sampling takes ~500ms; memory sampling is immediate on Windows, otherwise requires I/O.
- LogTool: Current placeholders avoid heavy operations; future implementations should implement pagination and indexing.
- DiskTool.search_files/search_content: Recursive directory traversal and file reads are expensive. Narrow directory, pattern, and max_results; prefer case-sensitive search when appropriate.
- NetworkTool: Responses are truncated after 5000 characters to prevent excessive memory usage.

Best practices:
- Always set max_count and limit parameters to reasonable values.
- Use case_sensitive=false for broad searches; enable case_sensitive for precision.
- Scope searches to specific directories and patterns.
- Avoid exporting large time ranges; use time_range to limit scope.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: ToolManager logs warnings and returns a failed ToolResult. Verify tool name and registration.
- Execution failures: ToolManager wraps exceptions and returns a failed ToolResult with error details. Check executor pipeline and permissions.
- Missing parameters: Tools validate required parameters and return failure messages. Ensure action and required fields are provided.
- UnauthorizedAccessException/IOException: DiskTool handles these per-directory and continues scanning. Review directory permissions and file accessibility.

**Section sources**
- [ToolManager.cs:184-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L201)
- [SystemTool.cs:114-116](file://src/SiliconLife.Default/Tools/SystemTool.cs#L114-L116)
- [LogTool.cs:151-154](file://src/SiliconLife.Default/Tools/LogTool.cs#L151-L154)
- [DiskTool.cs:409-414](file://src/SiliconLife.Default/Tools/DiskTool.cs#L409-L414)
- [NetworkTool.cs:118-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L118-L119)

## Conclusion
The utility tools provide essential system-level capabilities for silicon beings:
- SystemTool offers OS introspection and diagnostics.
- LogTool enables self-audit and review of past activities.
- DiskTool delivers robust file and content search.

Adhering to the documented parameter schemas, return formats, and best practices ensures secure and efficient usage. As indicated by placeholder implementations, further enhancements are expected for logging and export functionalities.
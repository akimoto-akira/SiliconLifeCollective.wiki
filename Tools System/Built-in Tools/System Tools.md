# System Tools

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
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
This document describes the system-level tools that enable silicon beings to interact with the host system’s infrastructure and operational capabilities. It covers four primary tools:
- SystemTool: Host system information retrieval, process listing/searching, environment variables, and resource usage.
- DiskTool: File and directory operations, content search, and encoding-aware reading/writing.
- NetworkTool: HTTP GET/POST requests with header support and response truncation.
- DatabaseTool: Structured database query and management actions (placeholder in this repository).

For each tool, we document available commands, parameter schemas, execution contexts, response formats, security permissions, error handling patterns, and performance considerations. Practical examples show how to query system metrics, perform file operations, execute network requests, and manage database connections.

## Project Structure
The tools are implemented as pluggable components that adhere to a common interface and are orchestrated by a central ToolManager. Executors encapsulate secure, permission-checked operations for disk, network, and command-line access.

```mermaid
graph TB
subgraph "Core Interfaces"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolResult["ToolResult.cs"]
ExecBase["ExecutorBase.cs"]
end
subgraph "Executors"
Cmd["CommandLineExecutor.cs"]
Disk["DiskExecutor.cs"]
Net["NetworkExecutor.cs"]
end
subgraph "Tools"
Sys["SystemTool.cs"]
Dsk["DiskTool.cs"]
Ntw["NetworkTool.cs"]
Db["DatabaseTool.cs"]
end
subgraph "Orchestration"
TM["ToolManager.cs"]
end
TM --> Sys
TM --> Dsk
TM --> Ntw
TM --> Db
Sys --> Cmd
Dsk --> Disk
Ntw --> Net
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L412)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [SystemTool.cs:1-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L401)
- [DiskTool.cs:1-593](file://src/SiliconLife.Common/Tools/DiskTool.cs#L1-L593)
- [NetworkTool.cs:1-142](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L1-L142)
- [DatabaseTool.cs:1-385](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L1-L385)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

## Core Components
- ITool: Defines the contract for tools, including name, description, localized display name, parameter schema (JSON Schema), and execution method.
- ToolDefinition: Encapsulates tool metadata for AI function definitions.
- ToolManager: Discovers, registers, and executes tools; converts parameters and records execution history.
- ToolResult: Standardized result container for tool outcomes.
- Executors: Secure wrappers around disk, network, and command-line operations with timeouts and permission checks.

Key behaviors:
- Parameter conversion: ToolManager converts JSON values to native types before invoking tools.
- Execution recording: On success/failure, ToolManager records summaries to the silicon being’s memory.
- Permission gating: Executors consult PermissionManager via ServiceLocator for file, network, and command-line access.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Architecture Overview
The tool invocation flow:
1. AI requests a tool call with parameters.
2. ToolManager resolves the tool by name and validates parameters against JSON Schema.
3. ToolManager invokes Tool.Execute, which delegates to executors for privileged operations.
4. Executors enforce timeouts, permission checks, and platform-specific behaviors.
5. Results are returned to ToolManager, which records execution to memory.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "Executor"
participant OS as "Host OS"
AI->>TM : "ExecuteTool(name, params)"
TM->>TM : "ConvertParameters()"
TM->>Tool : "Execute(callerId, convertedParams)"
alt Tool needs OS ops
Tool->>Exec : "Execute(request, timeout)"
Exec->>OS : "Run privileged operation"
OS-->>Exec : "Result/Exception"
Exec-->>Tool : "ExecutorResult"
else Local computation
Tool-->>TM : "ToolResult"
end
TM->>TM : "Record execution to memory"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)
- [DiskTool.cs:121-345](file://src/SiliconLife.Common/Tools/DiskTool.cs#L121-L345)
- [NetworkTool.cs:75-122](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L75-L122)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)

## Detailed Component Analysis

### SystemTool
Purpose: Query host system information, list and search processes, read environment variables, and fetch resource usage.

Available commands and parameters:
- list_processes
  - limit: integer (optional; default up to internal cap; -1 means no limit)
- find_process
  - pattern: string (required; supports ? and * wildcards)
- get_env
  - variable: string (required)
- get_env_all
  - (no parameters)
- system_info
  - (no parameters)
- resource_usage
  - (no parameters)

Execution context:
- Uses CommandLineExecutor to run platform-appropriate commands.
- On Windows: tasklist; on Unix-like systems: ps aux.
- Resource usage sampling uses platform-specific APIs and /proc files.

Response format:
- Textual summary for most actions; truncated output when too long.
- Success messages include counts and formatted data; failures include error details.

Security and permissions:
- Requires permission for command-line operations via PermissionManager.
- Validates command safety by rejecting dangerous separators.

Error handling:
- Returns ToolResult.Failed with descriptive messages for missing parameters, invalid actions, permission denials, and executor failures.

Practical examples:
- List top 20 processes: action=list_processes, limit=20
- Find processes by pattern: action=find_process, pattern=chrome*
- Get a specific environment variable: action=get_env, variable=PATH
- Get all environment variables: action=get_env_all
- Get OS and runtime info: action=system_info
- Get CPU and memory usage: action=resource_usage

**Section sources**
- [SystemTool.cs:45-76](file://src/SiliconLife.Common/Tools/SystemTool.cs#L45-L76)
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)
- [SystemTool.cs:99-132](file://src/SiliconLife.Common/Tools/SystemTool.cs#L99-L132)
- [SystemTool.cs:134-168](file://src/SiliconLife.Common/Tools/SystemTool.cs#L134-L168)
- [SystemTool.cs:202-236](file://src/SiliconLife.Common/Tools/SystemTool.cs#L202-L236)
- [SystemTool.cs:238-249](file://src/SiliconLife.Common/Tools/SystemTool.cs#L238-L249)
- [SystemTool.cs:251-299](file://src/SiliconLife.Common/Tools/SystemTool.cs#L251-L299)
- [SystemTool.cs:301-344](file://src/SiliconLife.Common/Tools/SystemTool.cs#L301-L344)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

### DiskTool
Purpose: Perform file and directory operations, read/write content with encoding detection, search files by name/content, and list drives.

Available commands and parameters:
- read_file
  - path: string (required)
  - encoding: string (optional; auto-detected if omitted)
- write_file
  - path: string (required)
  - content: string (required)
- append_file
  - path: string (required)
  - content: string (required)
- delete_file
  - path: string (required)
- list_directory
  - path: string (required)
- create_directory
  - path: string (required)
- exists
  - path: string (required)
- get_file_info
  - path: string (required)
- count_lines
  - path: string (required)
- read_lines
  - path: string (required)
  - start_line: integer (required; 1-based)
  - line_count: integer (required; positive)
- clear_file
  - path: string (required)
- replace_lines
  - path: string (required)
  - start_line: integer (required; 1-based)
  - content: string (required)
- replace_text
  - path: string (required)
  - old_text: string (required; must be unique)
  - new_text: string (required)
- replace_text_all
  - path: string (required)
  - old_text: string (required)
  - new_text: string (required)
- list_drives
  - (no parameters)
- search_files
  - keyword: string (required)
  - directory: string (optional; default current directory)
  - pattern: string (optional; default *.*)
  - max_results: integer (optional; default 50)
  - case_sensitive: boolean (optional; default false)
- search_content
  - keyword: string (required)
  - directory: string (optional; default current directory)
  - pattern: string (optional; default *.*)
  - max_results: integer (optional; default 50)
  - case_sensitive: boolean (optional; default false)

Execution context:
- Delegates to DiskExecutor for all operations.
- Encoding detection prioritizes explicit parameter, then BOM/content heuristics, then UTF-8 fallback.

Response format:
- Textual output for most actions; truncated for very long reads.
- Success includes operation-specific details; failures include error messages.

Security and permissions:
- Requires permission for file access via PermissionManager.
- Throws permission-denied results when unauthorized.

Error handling:
- Validates required parameters and returns ToolResult.Failed for missing or invalid inputs.
- Handles exceptions during file IO and directory traversal.

Practical examples:
- Read a file with GB2312 encoding: action=read_file, path=/path/to/file.txt, encoding=gb2312
- Write content to a file: action=write_file, path=/tmp/test.txt, content=Hello world
- Replace a single occurrence safely: action=replace_text, path=/tmp/test.txt, old_text=foo, new_text=bar
- Search files by keyword: action=search_files, keyword=.cs, directory=/src, max_results=100
- List mounted drives: action=list_drives

**Section sources**
- [DiskTool.cs:43-119](file://src/SiliconLife.Common/Tools/DiskTool.cs#L43-L119)
- [DiskTool.cs:121-345](file://src/SiliconLife.Common/Tools/DiskTool.cs#L121-L345)
- [DiskTool.cs:347-385](file://src/SiliconLife.Common/Tools/DiskTool.cs#L347-L385)
- [DiskTool.cs:387-441](file://src/SiliconLife.Common/Tools/DiskTool.cs#L387-L441)
- [DiskTool.cs:486-591](file://src/SiliconLife.Common/Tools/DiskTool.cs#L486-L591)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [DiskExecutor.cs:108-190](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L108-L190)

### NetworkTool
Purpose: Make HTTP requests to URLs with GET/POST support, optional headers, and JSON body.

Available commands and parameters:
- url: string (required; must start with http:// or https://)
- method: string (optional; GET or POST; default GET)
- body: string (optional; sent as application/json for POST)
- headers: object (optional; key-value pairs flattened to strings)

Execution context:
- Delegates to NetworkExecutor for HTTP operations.
- Uses HttpClient with a default timeout.

Response format:
- Plain-text response body; truncated if too long (>5000 characters).
- Success includes response content; failures include HTTP status or transport errors.

Security and permissions:
- Requires permission for network access via PermissionManager.

Error handling:
- Validates presence of URL and scheme.
- Returns ToolResult.Failed for invalid inputs, timeouts, and HTTP errors.

Practical examples:
- Fetch a webpage: action=GET, url=https://example.com
- Submit JSON data: action=POST, url=https://api.example.com/data, body={"key":"value"}, headers={"Authorization":"Bearer ..."}

**Section sources**
- [NetworkTool.cs:42-73](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L42-L73)
- [NetworkTool.cs:75-122](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L75-L122)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)

### DatabaseTool
Purpose: Query and manage structured databases (placeholder in this repository). Intended for trusted administrators.

Available commands and parameters:
- action: string (required; query, manage, list_connections)
- For query:
  - connection_string: string (required)
  - sql: string (required)
  - max_rows: integer (optional; default 100)
- For manage:
  - connection_string: string (required)
  - operation: string (required; create_table, insert, update, delete)
  - table_name: string (required for create_table/insert/update/delete)
  - schema: object (required for create_table)
  - data: object (required for insert/update)
  - where_clause: string (required for delete)
- For list_connections:
  - (no parameters)

Execution context:
- Placeholder implementation returns informative messages indicating database connectivity is not implemented yet.
- Includes safety checks to prevent destructive SQL operations.

Response format:
- Success returns a summary including masked connection string and parameters.
- Failures return descriptive messages for missing parameters or unsafe operations.

Security and permissions:
- Marked as SiliconManagerOnly, restricting availability to silicon curators or via explicit permission callback.

Error handling:
- Validates required parameters and rejects potentially dangerous SQL and delete operations without a WHERE clause.

Practical examples:
- Query with limits: action=query, connection_string=..., sql=SELECT 1, max_rows=50
- Insert data: action=manage, operation=insert, table_name=users, data={"id":1,"name":"Alice"}
- Delete with WHERE: action=manage, operation=delete, table_name=logs, where_clause=id>1000

**Section sources**
- [DatabaseTool.cs:45-107](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L45-L107)
- [DatabaseTool.cs:109-170](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L109-L170)
- [DatabaseTool.cs:172-301](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L172-L301)
- [DatabaseTool.cs:303-309](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L303-L309)
- [DatabaseTool.cs:314-347](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L314-L347)
- [DatabaseTool.cs:352-383](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L352-L383)

## Dependency Analysis
- ToolManager depends on ITool implementations and orchestrates parameter conversion and execution recording.
- Tools depend on executors for privileged operations and on PermissionManager via ServiceLocator.
- Executors encapsulate platform specifics and enforce timeouts and safety checks.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() List
+ExecuteTool(name, parameters, being) ToolResult
+HasTool(name) bool
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+Execute(request, timeout) ExecutorResult
+Start()
+Stop()
+Dispose()
}
class CommandLineExecutor
class DiskExecutor
class NetworkExecutor
class SystemTool
class DiskTool
class NetworkTool
class DatabaseTool
ITool <|.. SystemTool
ITool <|.. DiskTool
ITool <|.. NetworkTool
ITool <|.. DatabaseTool
ToolManager --> ITool : "invokes"
SystemTool --> CommandLineExecutor : "uses"
DiskTool --> DiskExecutor : "uses"
NetworkTool --> NetworkExecutor : "uses"
ExecutorBase <|-- CommandLineExecutor
ExecutorBase <|-- DiskExecutor
ExecutorBase <|-- NetworkExecutor
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [DiskExecutor.cs:23-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L412)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [SystemTool.cs:25-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L401)
- [DiskTool.cs:25-593](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L593)
- [NetworkTool.cs:26-142](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L142)
- [DatabaseTool.cs:27-385](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L27-L385)

**Section sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [DiskExecutor.cs:405-410](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L405-L410)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)

## Performance Considerations
- Timeouts: Executors enforce default timeouts for command-line, disk, and network operations to avoid hangs.
- Output truncation: Tools truncate long outputs to keep responses manageable.
- Encoding detection: Disk operations auto-detect encodings to avoid misreads; consider specifying encoding explicitly for large files to reduce detection overhead.
- Search limits: DiskTool search actions cap results to prevent excessive scanning.
- Resource sampling: SystemTool’s resource usage samples CPU/memory over short intervals to minimize overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing parameters: Ensure required fields (e.g., action, path, url) are present.
- Permission denied:
  - DiskTool: Adjust file access permissions via PermissionManager.
  - NetworkTool: Confirm network access permissions for the caller.
  - SystemTool: Verify command-line permissions.
- Command injection prevention: SystemTool rejects commands containing dangerous separators.
- Network timeouts: Retry with shorter payloads or adjust timeouts externally if supported by the executor.
- Large outputs: Expect truncation; retrieve smaller chunks or use targeted operations.

**Section sources**
- [ToolManager.cs:194-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L194-L213)
- [DiskExecutor.cs:405-410](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L405-L410)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:65-71](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L65-L71)
- [SystemTool.cs:116-118](file://src/SiliconLife.Common/Tools/SystemTool.cs#L116-L118)

## Conclusion
These system tools provide a secure, extensible foundation for silicon beings to interact with host system capabilities. They enforce permissions, apply timeouts, and offer robust parameter validation. While DatabaseTool is currently a placeholder, the framework supports future database connectivity with strong safeguards against dangerous operations.
# Built-in Tools

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)
- [LogTool.cs](file://src/SiliconLife.Default/Tools/LogTool.cs)
- [HelpTool.cs](file://src/SiliconLife.Default/Tools/HelpTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Default/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Default/Tools/ProjectTaskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)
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
This document describes all built-in tools available in the Silicon Life system. It organizes tools by category, explains each tool’s purpose, parameter schema, execution behavior, and result format, and provides practical usage examples, permission requirements, security considerations, and performance implications. It also highlights tool interdependencies and offers guidance for selecting the right tool for different scenarios.

## Project Structure
The tool framework is defined in the core library and implemented in the default package. Tools implement a common interface and are managed by a central ToolManager. Many tools delegate to specialized executors or services (e.g., system commands, disk I/O, network requests, chat, calendar, project/task systems).

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
ToolManager["ToolManager.cs"]
ToolDef["ToolDefinition.cs"]
ToolResult["ToolResult.cs"]
end
subgraph "Default Tools"
Sys["SystemTool.cs"]
Dsk["DiskTool.cs"]
Net["NetworkTool.cs"]
Ch["ChatTool.cs"]
Cal["CalendarTool.cs"]
Cfg["ConfigTool.cs"]
Lg["LogTool.cs"]
Hlp["HelpTool.cs"]
Prj["ProjectTool.cs"]
PrjT["ProjectTaskTool.cs"]
Wn["WorkNoteTool.cs"]
K["KnowledgeTool.cs"]
Perm["PermissionTool.cs"]
Cur["CuratorTool.cs"]
end
ToolManager --> ITool
ToolManager --> ToolDef
ToolManager --> ToolResult
Sys --> ToolManager
Dsk --> ToolManager
Net --> ToolManager
Ch --> ToolManager
Cal --> ToolManager
Cfg --> ToolManager
Lg --> ToolManager
Hlp --> ToolManager
Prj --> ToolManager
PrjT --> ToolManager
Wn --> ToolManager
K --> ToolManager
Perm --> ToolManager
Cur --> ToolManager
```

**Diagram sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [SystemTool.cs:1-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L1-L401)
- [DiskTool.cs:1-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L1-L593)
- [NetworkTool.cs:1-142](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L1-L142)
- [ChatTool.cs:1-180](file://src/SiliconLife.Default/Tools/ChatTool.cs#L1-L180)
- [CalendarTool.cs:1-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L1-L371)
- [ConfigTool.cs:1-263](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L1-L263)
- [LogTool.cs:1-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L1-L698)
- [HelpTool.cs:1-195](file://src/SiliconLife.Default/Tools/HelpTool.cs#L1-L195)
- [ProjectTool.cs:1-348](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L1-L348)
- [ProjectTaskTool.cs:1-418](file://src/SiliconLife.Default/Tools/ProjectTaskTool.cs#L1-L418)
- [WorkNoteTool.cs](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)

**Section sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

## Core Components
- ITool: Defines the contract for all tools: name, description, localized display name, parameter schema (JSON Schema), and execution method returning a ToolResult.
- ToolManager: Discovers, registers, and executes tools; converts JSON parameters to native types; records execution results to memory; exposes tool definitions for AI.
- ToolDefinition: Lightweight DTO for tool metadata (name, description, parameters).
- ToolResult: Encapsulates execution outcome (success flag, message, optional structured data).

Key behaviors:
- Parameter conversion: ToolManager converts System.Text.Json JsonElement values to native .NET types before invoking tool.Execute.
- Execution logging: ToolManager records successful and failed executions to the caller’s memory.
- Reflection-based discovery: ToolManager scans assemblies for ITool implementations and respects a curator-only attribute to filter registrations.

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)

## Architecture Overview
The tool invocation flow:
1. AI requests a tool call with a name and parameters.
2. ToolManager resolves the tool and converts parameters.
3. ToolManager invokes tool.Execute and records the result.
4. Tool returns ToolResult with a message and optional structured data.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant T as "ITool"
participant S as "Services/Executors"
AI->>TM : "ExecuteTool(name, params)"
TM->>TM : "ConvertParameters()"
TM->>T : "Execute(callerId, convertedParams)"
T->>S : "Delegate work (executors/services)"
S-->>T : "Result"
T-->>TM : "ToolResult"
TM->>TM : "Record to memory"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:170-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L170-L214)
- [ITool.cs:45-51](file://src/SiliconLife.Core/Tools/ITool.cs#L45-L51)

## Detailed Component Analysis

### System Tools

#### SystemTool
- Purpose: Query host OS information, environment variables, running processes, and resource usage.
- Categories: System introspection and diagnostics.
- Parameter schema:
  - action: enum ["list_processes","find_process","get_env","get_env_all","system_info","resource_usage"]
  - variable: string (for get_env)
  - pattern: string (wildcard pattern for find_process)
  - limit: integer (for list_processes)
- Execution behavior:
  - list_processes: runs platform-specific process listing; truncates output by limit.
  - find_process: lists processes and filters by wildcard pattern.
  - get_env/get_env_all: reads environment variables.
  - system_info: returns OS, machine, .NET runtime, processor count, working directory, bitness.
  - resource_usage: samples CPU and memory usage (platform-specific).
- Result format: Human-readable summary or truncated output; errors reported via ToolResult.Failed.
- Practical usage examples:
  - Find a process by pattern: action=find_process, pattern="dotnet*"
  - Get memory/CPU usage: action=resource_usage
  - List top 20 processes: action=list_processes, limit=20
- Permissions/security: No special permissions; executes via command-line executor; output is truncated to prevent excessive data exposure.
- Performance: Resource sampling is bounded; process listing is limited by parameters.

**Section sources**
- [SystemTool.cs:1-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L1-L401)

#### DiskTool
- Purpose: File and directory operations, search, and text replacement.
- Categories: File system operations.
- Parameter schema:
  - action: enum ["read_file","write_file","list_directory","delete_file","create_directory","exists","get_file_info","count_lines","read_lines","clear_file","replace_lines","replace_text","replace_text_all","list_drives","search_files","search_content"]
  - path: string (required for most actions)
  - content: string (write_file)
  - start_line/line_count: integers (read_lines)
  - old_text/new_text: strings (replace_text/replace_text_all)
  - keyword/directory/pattern/max_results/case_sensitive: strings/booleans (search actions)
  - encoding: string (read operations)
- Execution behavior:
  - Delegates to DiskExecutor for most actions.
  - read_lines: validates ranges and returns a slice of lines.
  - replace_text: enforces uniqueness of the target substring.
  - replace_text_all: replaces all occurrences and writes back.
  - search_files/search_content: recursive directory traversal with access-control handling.
  - list_drives: enumerates drives with type, capacity, and readiness.
- Result format: Success message or truncated content; errors via ToolResult.Failed.
- Practical usage examples:
  - Replace a single occurrence safely: action=replace_text, path="...", old_text="...", new_text="..."
  - Search files by keyword: action=search_files, keyword="README"
  - Read a range of lines: action=read_lines, path="...", start_line=10, line_count=5
- Permissions/security: Depends on filesystem permissions; unauthorized access is handled gracefully; sensitive content is truncated in results.
- Performance: Search operations can traverse large directory trees; consider max_results and case sensitivity to bound cost.

**Section sources**
- [DiskTool.cs:1-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L1-L593)

#### NetworkTool
- Purpose: Make HTTP requests (GET/POST) to arbitrary URLs.
- Categories: Web integration.
- Parameter schema:
  - url: string (required)
  - method: enum ["GET","POST"]
  - body: string (JSON for POST)
  - headers: object (key-value)
- Execution behavior:
  - Validates URL scheme.
  - Constructs ExecutorRequest and delegates to NetworkExecutor.
  - Truncates long responses.
- Result format: Response body or error message.
- Practical usage examples:
  - Fetch JSON API: action=network, url="https://api.example.com/data"
  - POST JSON payload: action=network, url="https://api.example.com/submit", method=POST, body="{...}"
- Permissions/security: No special permissions; ensure URLs are trusted; consider rate limiting and timeouts at the executor layer.
- Performance: Response truncation prevents memory pressure.

**Section sources**
- [NetworkTool.cs:1-142](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L1-L142)

#### ChatTool
- Purpose: Send messages to other silicon beings/users or mark pending messages as read.
- Categories: Inter-being communication.
- Parameter schema:
  - action: enum ["send","mark_read"]
  - target_id: string (GUID)
  - message: string (required for send)
- Execution behavior:
  - send: persists message via ChatSystem and pushes via IMManager for real-time delivery.
  - mark_read: marks all pending messages from target as read for the caller.
- Result format: Success confirmation or error message.
- Practical usage examples:
  - Send a message: action=send, target_id="...", message="Hello"
  - Acknowledge without replying: action=mark_read, target_id="..."
- Permissions/security: Requires ChatSystem availability; target_id must be a valid GUID; relies on session management.
- Performance: Real-time delivery via IMManager; minimal overhead otherwise.

**Section sources**
- [ChatTool.cs:1-180](file://src/SiliconLife.Default/Tools/ChatTool.cs#L1-L180)

#### CalendarTool
- Purpose: Date/time retrieval, formatting, arithmetic, and conversions across calendar systems.
- Categories: Temporal computation.
- Parameter schema:
  - action: enum ["now","format","add_days","diff","list_calendars","get_components","get_now_components","convert"]
  - calendar/calendar2: string (calendar system IDs)
  - date/date2: string (ISO-like)
  - days: integer (add_days)
- Execution behavior:
  - Builds a registry of calendar systems from CalendarBase-derived classes.
  - Supports parsing native calendar formats and converting between systems.
- Result format: Formatted date/time strings and component breakdowns.
- Practical usage examples:
  - Convert Gregorian to Chinese lunar: action=convert, calendar="gregorian", calendar2="chinese_lunar", date="2026-01-01"
  - Add days: action=add_days, calendar="gregorian", date="2026-01-01", days=30
- Permissions/security: No special permissions; deterministic computations.
- Performance: Calendar conversions are lightweight; avoid excessive conversions in tight loops.

**Section sources**
- [CalendarTool.cs:1-371](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L1-L371)

### AI Tools

#### ChatTool (already documented above)
- Purpose: Inter-being messaging and acknowledgment.
- Parameter schema and execution behavior identical to “ChatTool” under System Tools.

**Section sources**
- [ChatTool.cs:1-180](file://src/SiliconLife.Default/Tools/ChatTool.cs#L1-L180)

### Utility Tools

#### ConfigTool
- Purpose: Read system configuration (curator-only).
- Categories: System administration.
- Parameter schema:
  - action: enum ["get_all","get_group","get_field","get_enum_values"]
  - group/field/enum_field: strings
- Execution behavior:
  - Reflects on Config.Instance.Data to enumerate groups and fields.
  - Respects [ConfigIgnore] attributes.
- Result format: Structured configuration dump or specific field value.
- Practical usage examples:
  - List all fields: action=get_all
  - Get enum values: action=get_enum_values, enum_field="Language"
- Permissions/security: Requires [SiliconManagerOnly]; intended for curators.
- Performance: Reflection-based enumeration; negligible overhead.

**Section sources**
- [ConfigTool.cs:1-263](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L1-L263)

#### LogTool
- Purpose: Query operation logs, tool call history, conversations, export logs, and get system info.
- Categories: Auditing and self-audit.
- Parameter schema:
  - action: enum ["query_operations","query_tool_calls","query_conversations","export","get_system_info"]
  - since/until: timestamps
  - action_filter/max_count/tool_name/success_only: filters
  - other_id/my_id: identifiers
  - keyword/format/time_range/include_details: controls
- Execution behavior:
  - Uses AuditLogger, LogManager, and ChatSystem to gather data.
  - Supports exporting to JSON or text with optional time ranges.
- Result format: Human-readable summaries or structured exports.
- Practical usage examples:
  - Export last day’s tool calls: action=export, format=json, time_range={"since":"...","until":"..."}
  - Get system info: action=get_system_info, include_details=true
- Permissions/security: Access is scoped to the caller; sensitive fields are omitted by design.
- Performance: Queries may fetch large histories; use filters and max_count to constrain.

**Section sources**
- [LogTool.cs:1-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L1-L698)

#### HelpTool
- Purpose: Search and retrieve help documentation.
- Categories: Self-service knowledge.
- Parameter schema:
  - action: enum ["list","search","get"]
  - query: string (topic ID or keywords)
- Execution behavior:
  - Lists topic IDs, searches by keywords, retrieves full content by ID.
- Result format: Topic listings or document content.
- Practical usage examples:
  - List topics: action=list
  - Search by keyword: action=search, query="permission"
  - Get specific topic: action=get, query="getting-started"
- Permissions/security: No special permissions.
- Performance: Lightweight reflection-based content retrieval.

**Section sources**
- [HelpTool.cs:1-195](file://src/SiliconLife.Default/Tools/HelpTool.cs#L1-L195)

### Project Management Tools

#### ProjectTool
- Purpose: Manage project spaces (curator-only).
- Categories: System administration.
- Parameter schema:
  - action: enum ["create","archive","restore","destroy","list","get","assign","remove","update"]
  - name/description: strings
  - project_id/being_id: GUIDs
  - include_archived: boolean
- Execution behavior:
  - Delegates to IProjectManager; validates caller is curator.
- Result format: Success messages or structured project data.
- Practical usage examples:
  - Create project: action=create, name="Alpha", description="Team Alpha"
  - Assign being: action=assign, project_id="...", being_id="..."
- Permissions/security: Requires [SiliconManagerOnly].
- Performance: Minimal overhead; depends on underlying storage.

**Section sources**
- [ProjectTool.cs:1-348](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L1-L348)

#### ProjectTaskTool
- Purpose: Manage tasks within project spaces.
- Categories: Project/task orchestration.
- Parameter schema:
  - action: enum ["create","list","get","update","assign","remove_assignee","start","complete","fail","cancel","delete","stats"]
  - project_id/task_id: GUIDs
  - title/description/priority: strings/integers
  - assignee_id/status/error: identifiers/strings
- Execution behavior:
  - Uses ProjectTaskSystem from IProjectManager; enforces status transitions.
- Result format: Success messages or structured task data.
- Practical usage examples:
  - Create task: action=create, project_id="...", title="Build docs"
  - Start task: action=start, task_id="..."
  - Get stats: action=stats
- Permissions/security: Access controlled by project membership and status rules.
- Performance: Task operations are lightweight; avoid excessive polling.

**Section sources**
- [ProjectTaskTool.cs:1-418](file://src/SiliconLife.Default/Tools/ProjectTaskTool.cs#L1-L418)

#### WorkNoteTool
- Purpose: Manage work notes within project spaces.
- Categories: Knowledge capture and collaboration.
- Parameter schema: Defined by the tool’s GetParameterSchema.
- Execution behavior: Delegates to WorkNoteSystem and storage.
- Result format: Success messages or note content.
- Permissions/security: Access governed by project membership.
- Performance: I/O-bound; batch operations when possible.

**Section sources**
- [WorkNoteTool.cs](file://src/SiliconLife.Default/Tools/WorkNoteTool.cs)

### Knowledge Tools

#### KnowledgeTool
- Purpose: Query and manage knowledge graph entries/triples.
- Categories: Knowledge graph operations.
- Parameter schema: Defined by the tool’s GetParameterSchema.
- Execution behavior: Delegates to IKnowledgeNetwork.
- Result format: Human-readable summaries or structured triples.
- Permissions/security: Access governed by permissions.
- Performance: Graph traversals can be expensive; use filters and limits.

**Section sources**
- [KnowledgeTool.cs](file://src/SiliconLife.Default/Tools/KnowledgeTool.cs)

### Administrative Tools

#### PermissionTool
- Purpose: Manage permissions and access control.
- Categories: Security administration.
- Parameter schema: Defined by the tool’s GetParameterSchema.
- Execution behavior: Delegates to PermissionManager and ACL.
- Result format: Success messages or permission state.
- Permissions/security: Requires elevated privileges; handle with care.
- Performance: Minimal overhead; avoid frequent updates.

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)

#### CuratorTool
- Purpose: Curator-specific administrative operations.
- Categories: System administration.
- Parameter schema: Defined by the tool’s GetParameterSchema.
- Execution behavior: Curator-only operations.
- Result format: Success messages or structured data.
- Permissions/security: Requires [SiliconManagerOnly].
- Performance: Depends on operations performed.

**Section sources**
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)

## Dependency Analysis
- ToolManager depends on:
  - ITool implementations for capability discovery and execution.
  - Executors/services (CommandLineExecutor, DiskExecutor, NetworkExecutor) for delegated work.
  - ServiceLocator for runtime services (ChatSystem, IMManager, BeingManager, AuditLogger, Project managers).
- Tool interdependencies:
  - ChatTool depends on ChatSystem and IMManager.
  - LogTool depends on AuditLogger and LogManager.
  - ProjectTool and ProjectTaskTool depend on IProjectManager and TaskSystem.
  - CalendarTool depends on CalendarBase registry.
  - SystemTool/DiskTool/NetworkTool depend on their respective executors.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
TM --> CS["ChatSystem"]
TM --> IM["IMManager"]
TM --> BM["BeingManager"]
TM --> AL["AuditLogger"]
TM --> PM["IProjectManager"]
TM --> LG["LogManager"]
ST["SystemTool"] --> CE["CommandLineExecutor"]
DT["DiskTool"] --> DE["DiskExecutor"]
NT["NetworkTool"] --> NE["NetworkExecutor"]
CT["ChatTool"] --> CS
LT["LogTool"] --> AL
PT["ProjectTool"] --> PM
PTT["ProjectTaskTool"] --> PM
CAL["CalendarTool"] --> CB["CalendarBase registry"]
```

**Diagram sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ChatTool.cs:70-112](file://src/SiliconLife.Default/Tools/ChatTool.cs#L70-L112)
- [LogTool.cs:122-140](file://src/SiliconLife.Default/Tools/LogTool.cs#L122-L140)
- [ProjectTool.cs:94-144](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L94-L144)
- [ProjectTaskTool.cs:108-162](file://src/SiliconLife.Default/Tools/ProjectTaskTool.cs#L108-L162)
- [CalendarTool.cs:94-133](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L94-L133)
- [SystemTool.cs:78-97](file://src/SiliconLife.Default/Tools/SystemTool.cs#L78-L97)
- [DiskTool.cs:121-140](file://src/SiliconLife.Default/Tools/DiskTool.cs#L121-L140)
- [NetworkTool.cs:75-122](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L75-L122)

**Section sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)

## Performance Considerations
- Parameter conversion: ToolManager converts JSON values to native types; keep parameter sets minimal.
- Output truncation: Tools truncate long outputs (e.g., network responses, file contents) to reduce memory footprint.
- Resource sampling: SystemTool samples CPU/memory briefly; avoid frequent invocations in tight loops.
- Directory traversal: DiskTool search operations can be expensive; use max_results, case_sensitive, and narrow patterns.
- Log queries: LogTool can fetch large histories; apply time ranges and max_count filters.
- Calendar conversions: Lightweight but avoid repeated conversions in hot paths.

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure ToolManager has scanned the correct assembly and the tool name matches exactly.
- Missing parameters: Verify required fields per tool schema; many tools enforce required keys.
- Invalid GUIDs: Several tools require valid GUIDs (e.g., target_id, project_id, being_id).
- Access denied or unauthorized: Some tools require curator privileges ([SiliconManagerOnly]) or specific project membership.
- Excessive output: Use truncation-friendly tools or limit parameters (e.g., limit, max_count, time_range).
- Executor failures: SystemTool/DiskTool/NetworkTool rely on executors; check executor logs and environment.

**Section sources**
- [ToolManager.cs:170-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L170-L214)
- [SystemTool.cs:78-97](file://src/SiliconLife.Default/Tools/SystemTool.cs#L78-L97)
- [DiskTool.cs:121-140](file://src/SiliconLife.Default/Tools/DiskTool.cs#L121-L140)
- [NetworkTool.cs:75-122](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L75-L122)
- [ProjectTool.cs:94-144](file://src/SiliconLife.Default/Tools/ProjectTool.cs#L94-L144)
- [ProjectTaskTool.cs:108-162](file://src/SiliconLife.Default/Tools/ProjectTaskTool.cs#L108-L162)

## Conclusion
The Silicon Life tool ecosystem provides a robust, extensible framework for silicon beings to interact with system resources, collaborate, manage projects/tasks, and audit their activities. Tools are designed with clear schemas, safe defaults, and performance-conscious behaviors. Select tools based on intent (system diagnostics, file operations, web integration, messaging, calendar math, project management, knowledge graph, auditing, help, and administration) and ensure proper permissions and parameters for reliable outcomes.

## Appendices

### Tool Selection Guide
- System diagnostics: Use SystemTool for OS/process/env/resource insights.
- File operations: Use DiskTool for reads/writes, searches, and replacements.
- Web integration: Use NetworkTool for HTTP requests.
- Messaging: Use ChatTool for inter-being communication.
- Temporal operations: Use CalendarTool for date/time computations and conversions.
- Administration: Use ConfigTool/ProjectTool/ProjectTaskTool/WorkNoteTool/KnowledgeTool/PermissionTool/CuratorTool depending on scope.
- Self-audit: Use LogTool to review operations, tool calls, and conversations.
- Help: Use HelpTool to discover documentation.

### Parameter Validation Quick Reference
- Required fields: Each tool defines required parameters in its schema; missing fields cause immediate failure.
- Types: Parameters are validated against schema types; numeric and boolean fields are parsed carefully.
- Enums: Many tools restrict values to predefined enums; invalid values are rejected.
- GUIDs: Several tools require valid GUIDs; invalid formats are rejected.
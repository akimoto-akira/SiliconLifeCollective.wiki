# Built-in Tools Catalog

<cite>
**Referenced Files in This Document**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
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
This catalog documents all built-in tools provided by the system. Each tool’s purpose, parameters, execution behavior, and security considerations are described. Tools integrate with the broader runtime via the ToolManager and ToolResult abstractions, and leverage specialized executors or subsystems (e.g., DiskTool with DiskExecutor, NetworkTool with NetworkExecutor). Many tools are restricted to specific callers (e.g., Silicon Curator) and include safeguards against misuse.

## Project Structure
The tools are implemented as classes in the Common assembly under the Tools namespace. Each tool implements the ITool interface and is decorated with attributes indicating allowed actions, scenarios, and access restrictions.

```mermaid
graph TB
subgraph "Common Tools"
CT["ChatTool"]
CFT["ConfigTool"]
DBT["DatabaseTool"]
DKT["DiskTool"]
ECT["ExecuteCodeTool"]
KNT["KnowledgeTool"]
LGT["LogTool"]
MMT["MemoryTool"]
NET["NetworkTool"]
PT["PermissionTool"]
PJT["ProjectTool"]
TKT["TaskTool"]
TIM["TimerTool"]
WNT["WorkNoteTool"]
end
TM["ToolManager"]
TR["ToolResult"]
EXEC["Executors<br/>DiskExecutor / NetworkExecutor / ..."]
TM --> CT & CFT & DBT & DKT & ECT & KNT & LGT & MMT & NET & PT & PJT & TKT & TIM & WNT
CT --> EXEC
DKT --> EXEC
NET --> EXEC
ECT --> EXEC
PT --> EXEC
```

**Diagram sources**
- [ChatTool.cs:25-28](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L28)
- [DiskTool.cs:25-27](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L27)
- [NetworkTool.cs:26-28](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L28)
- [ExecuteCodeTool.cs:27-30](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L30)
- [PermissionTool.cs:26-29](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L29)

**Section sources**
- [ChatTool.cs:18-45](file://src/SiliconLife.Common/Tools/ChatTool.cs#L18-L45)
- [DiskTool.cs:18-47](file://src/SiliconLife.Common/Tools/DiskTool.cs#L18-L47)
- [NetworkTool.cs:19-46](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L19-L46)
- [ExecuteCodeTool.cs:20-56](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L20-L56)
- [PermissionTool.cs:25-48](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L25-L48)

## Core Components
- ITool: Contract defining Name, Description, GetDisplayName, GetParameterSchema, and Execute.
- ToolResult: Standardized result container for success/failure with messages and optional payload.
- ToolManager: Orchestrates tool discovery, permission checks, and invocation.
- Executors: Specialized executors (DiskExecutor, NetworkExecutor) encapsulate IO and network operations.

Key behaviors:
- Parameter validation via JSON Schema-like dictionaries.
- Action dispatch per tool-specific allowed actions.
- Access control via attributes and permission systems.
- Logging and auditing integrated across tools.

**Section sources**
- [ChatTool.cs:28-78](file://src/SiliconLife.Common/Tools/ChatTool.cs#L28-L78)
- [LogTool.cs:28-122](file://src/SiliconLife.Common/Tools/LogTool.cs#L28-L122)

## Architecture Overview
The tool invocation flow:

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "Executor/Subsystem"
Caller->>TM : Invoke tool with parameters
TM->>Tool : Validate action and parameters
alt Tool requires special executor
Tool->>Exec : Execute(request)
Exec-->>Tool : Result
else Direct operation
Tool->>Tool : Perform operation
end
Tool-->>TM : ToolResult
TM-->>Caller : Result
```

**Diagram sources**
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [DiskTool.cs:361-383](file://src/SiliconLife.Common/Tools/DiskTool.cs#L361-L383)
- [NetworkTool.cs:77-124](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L124)

## Detailed Component Analysis

### ChatTool
Purpose:
- Enable inter-beings messaging and acknowledgment without replies.

Parameters:
- action: "send" or "mark_read"
- chat_type: "single" or "group"
- target_id: GUID of recipient or group
- message: required for "send"

Execution behavior:
- "send": Creates a ChatMessage and persists it; pushes via IMManager for real-time delivery.
- "mark_read": Marks pending messages from target as read for caller.

Security considerations:
- Requires ChatSystem availability.
- Validates GUIDs and chat types.
- Uses mention parsing for group chats.

Example usage patterns:
- Send a single-message to another being.
- Acknowledge all unread messages from a group without replying.

Integration scenarios:
- Real-time chat UI updates via IMManager.
- Group collaboration with mentions.

**Section sources**
- [ChatTool.cs:25-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L134)

### ConfigTool
Purpose:
- Read system configuration (curator-only).

Parameters:
- action: "get_all", "get_group", "get_field", "get_enum_values"
- group: config group name
- field: property name
- enum_field: enum property name

Execution behavior:
- Enumerates config groups and fields respecting [ConfigIgnore].
- Returns formatted config listings or specific values.

Security considerations:
- Restricted to Silicon Curator via attribute.
- Respects [ConfigIgnore] to hide internal fields.

Example usage patterns:
- Dump all config for diagnostics.
- Inspect a specific enum’s allowed values.

Integration scenarios:
- Self-audit of runtime settings.
- Automated configuration validation.

**Section sources**
- [ConfigTool.cs:26-206](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L206)

### DatabaseTool
Purpose:
- Query and manage structured databases (curator-only).

Parameters:
- action: "query", "manage", "list_connections"
- connection_string: DB connection string
- sql: SQL statement (query)
- parameters: parameterized values (query)
- max_rows: limit rows (query)
- operation: "create_table", "insert", "update", "delete" (manage)
- schema: table schema (create_table)
- data: row data (insert/update)
- table_name: target table
- where_clause: WHERE condition (delete)

Execution behavior:
- Validates SQL for destructive operations.
- Placeholder responses indicate future DB connectivity.

Security considerations:
- Prevents DROP/TRUNCATE and similar operations.
- Masks credentials in connection strings.

Example usage patterns:
- Run SELECT queries with limits.
- Plan DDL/DML operations safely.

Integration scenarios:
- Data maintenance workflows.
- Auditing and reporting.

**Section sources**
- [DatabaseTool.cs:27-386](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L27-L386)

### DiskTool
Purpose:
- File and directory operations via DiskExecutor.

Parameters:
- action: "read_file", "write_file", "list_directory", "delete_file", "create_directory", "exists", "get_file_info", "count_lines", "read_lines", "clear_file", "replace_lines", "replace_text", "replace_text_all", "list_drives", "search_files", "search_content"
- path: file or directory
- content: write payload
- start_line, line_count: read_lines
- old_text, new_text: replace_* actions
- keyword, directory, pattern, max_results, case_sensitive, max_depth, max_file_size: search_* actions

Execution behavior:
- Validates text files for read/replace operations.
- Uses DiskExecutor for all IO.
- Truncates long outputs.

Security considerations:
- Rejects non-text files for text-only operations.
- Encodes/decodes content appropriately.

Example usage patterns:
- Replace a single occurrence in a file.
- Search for keywords across directories.

Integration scenarios:
- Code editing assistants.
- System maintenance scripts.

**Section sources**
- [DiskTool.cs:25-479](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L479)

### ExecuteCodeTool
Purpose:
- Compile and execute C# code with security scanning (curator-only).

Parameters:
- action: "run_script"
- code: C# script body
- timeout: seconds (default 30)

Execution behavior:
- Wraps code into a class with an Execute method.
- Compiles via DynamicCompilationExecutor with security scanning.
- Executes with cancellation after timeout.

Security considerations:
- Requires Silicon Curator.
- Compilation and security violations reported clearly.

Example usage patterns:
- Quick prototyping and automation.
- Batch transformations.

Integration scenarios:
- Controlled sandboxed scripting.

**Section sources**
- [ExecuteCodeTool.cs:27-221](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L221)

### KnowledgeTool
Purpose:
- Operate the knowledge graph (triples, paths, statistics).

Parameters:
- action: "add", "query", "update", "delete", "search", "get_path", "get_neighbors", "get_degree", "degree_distribution", "traverse", "has_cycle", "validate", "stats"
- subject, predicate, object: triple components
- entry_id: knowledge entry ID
- search_term: text to search
- start_entity, end_entity: path endpoints
- confidence, source, category, tags: add metadata
- max_results: search limit
- entity: node for neighbors/degree/traverse
- max_hops: neighbor radius
- direction: "outgoing", "incoming", "both"
- traverse_method: "bfs", "dfs"

Execution behavior:
- Delegates to IKnowledgeNetwork.
- Returns structured results with counts and entries.

Security considerations:
- Validates parameters and returns safe defaults on errors.

Example usage patterns:
- Add validated facts to the graph.
- Find shortest paths between entities.

Integration scenarios:
- AI reasoning and retrieval.
- Graph analytics.

**Section sources**
- [KnowledgeTool.cs:25-616](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L25-L616)

### LogTool
Purpose:
- Query historical operation records, tool call logs, and conversations; export logs; get system info.

Parameters:
- action: "query_operations", "query_tool_calls", "query_conversations", "export", "get_system_info"
- since, until: time window
- action_filter: filter by action type
- max_count: result limit
- tool_name: filter by tool
- success_only: include only successes/failures
- other_id, my_id: participant identifiers
- keyword: conversation search
- format: "json" or "text"
- time_range: {"since","until"}
- include_details: include extra system info

Execution behavior:
- Queries AuditLogger, LogManager, and ChatSystem.
- Builds human-readable or structured exports.

Security considerations:
- Restricts access to caller’s own logs and conversations.
- Validates GUIDs and time formats.

Example usage patterns:
- Audit tool calls for a period.
- Export logs for incident review.

Integration scenarios:
- Compliance and forensics.
- Self-auditing.

**Section sources**
- [LogTool.cs:26-698](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L698)

### MemoryTool
Purpose:
- Manage silicon being memory/notes.

Parameters:
- action: "add", "recent", "query", "stats"
- content: memory text (add)
- max_results: limits for recent/query
- year, month, day, hour, minute, second: query time range

Execution behavior:
- Adds entries, retrieves recent or time-bounded entries, computes statistics.

Security considerations:
- Requires Memory subsystem availability.

Example usage patterns:
- Journal daily insights.
- Retrieve memories for reflection.

Integration scenarios:
- Personal knowledge base.
- Mindfulness and recall.

**Section sources**
- [MemoryTool.cs:23-240](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L240)

### NetworkTool
Purpose:
- Make HTTP requests (GET/POST) via NetworkExecutor.

Parameters:
- url: target URL (required)
- method: "GET" or "POST"
- body: request payload (JSON) for POST
- headers: key-value pairs

Execution behavior:
- Validates URL scheme.
- Sends request via NetworkExecutor.
- Truncates long responses.

Security considerations:
- Requires http/https scheme.
- Exposes raw executor behavior.

Example usage patterns:
- Fetch API responses.
- Submit JSON payloads.

Integration scenarios:
- Integrations and web scraping (permitted domains).

**Section sources**
- [NetworkTool.cs:26-143](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L143)

### PermissionTool
Purpose:
- Query and manage permissions and ACL rules (curator-only).

Parameters:
- action: "query_permission", "manage_acl"
- being_id: target being (empty for caller)
- permission_type: "network", "command", "filesystem", "function", "data"
- resource: target resource
- acl_action: "add_rule", "remove_rule", "list_rules"
- resource_prefix: ACL prefix
- acl_result: "allow" or "deny"
- description: ACL description

Execution behavior:
- Evaluates permission with PermissionManager.
- Manages GlobalACL rules.

Security considerations:
- Curator-only.
- Provides resolved resource paths and cache hints.

Example usage patterns:
- Check if a file path is permitted.
- Add allow-list rules for external APIs.

Integration scenarios:
- Policy enforcement and dynamic access control.

**Section sources**
- [PermissionTool.cs:26-376](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L376)

### ProjectTool
Purpose:
- Manage project spaces (curator-only).

Parameters:
- action: "create", "archive", "restore", "destroy", "list", "get", "assign", "remove", "update", "list-workflow-templates", "assign_role", "remove_role", "list_roles"
- name, description: project metadata
- project_id: GUID
- being_id: silicon being GUID
- include_archived: list filter
- workflow_template: template name
- role_name: role to assign/remove

Execution behavior:
- CRUD on projects, assign/remove beings, manage roles, list templates.

Security considerations:
- Only curators can use.

Example usage patterns:
- Create a project with a workflow template.
- Assign roles to team members.

Integration scenarios:
- Team collaboration and workflow orchestration.

**Section sources**
- [ProjectTool.cs:25-548](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L25-L548)

### TaskTool
Purpose:
- Manage silicon being tasks.

Parameters:
- action: "create", "list", "get", "complete", "fail", "cancel", "delete", "update_priority", "add_dependency", "submit_for_review", "stats"
- title, description, priority: create/update
- task_id: GUID
- status: filter for list
- dependency_id: GUID
- error: failure reason

Execution behavior:
- Full lifecycle management with status transitions and dependencies.

Security considerations:
- Prevents changing terminal states.
- Validates preconditions (e.g., pending before cancel).

Example usage patterns:
- Create a task, start it, and complete upon finish.
- Add dependencies to enforce ordering.

Integration scenarios:
- Personal productivity and project task tracking.

**Section sources**
- [TaskTool.cs:24-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L459)

### TimerTool
Purpose:
- Manage timers and alarms with calendar-based scheduling.

Parameters:
- action: "create_once", "create_recurring", "list", "get", "pause", "resume", "cancel", "delete", "stats", "tick"
- name, calendar_id, calendar_conditions, description: create*
- timer_id: GUID
- status: filter for list

Execution behavior:
- One-shot and recurring timers with human-readable conditions.
- Tick triggers timers and reports results.

Security considerations:
- Validates calendar conditions and statuses.

Example usage patterns:
- Daily reminders using Gregorian conditions.
- Recurring maintenance tasks.

Integration scenarios:
- Automation and scheduling.

**Section sources**
- [TimerTool.cs:25-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L443)

### WorkNoteTool
Purpose:
- Manage page-based work notes (personal by default).

Parameters:
- action: "create", "read", "update", "delete", "list", "directory", "search"
- page_number: 1-based index
- note_id: GUID
- summary, content, keywords: create/update
- keyword, max_results: search

Execution behavior:
- CRUD on note pages, listing, directory generation, and keyword search.

Security considerations:
- Requires WorkNoteSystem initialization.

Example usage patterns:
- Keep a personal journal of thoughts and ideas.
- Search across notes for insights.

Integration scenarios:
- Personal knowledge management.

**Section sources**
- [WorkNoteTool.cs:24-376](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L376)

## Dependency Analysis
- ToolManager orchestrates tool selection and execution.
- Tools depend on ServiceLocator for runtime services (ChatSystem, BeingManager, PermissionManager, etc.).
- DiskTool, NetworkTool, ExecuteCodeTool rely on specialized executors.
- PermissionTool integrates with GlobalACL and PermissionManager.
- KnowledgeTool delegates to IKnowledgeNetwork.
- LogTool aggregates data from AuditLogger, LogManager, and ChatSystem.

```mermaid
graph LR
TM["ToolManager"] --> CT["ChatTool"]
TM --> DKT["DiskTool"]
TM --> NET["NetworkTool"]
TM --> ECT["ExecuteCodeTool"]
TM --> PT["PermissionTool"]
TM --> KNT["KnowledgeTool"]
TM --> LGT["LogTool"]
TM --> PJT["ProjectTool"]
TM --> TKT["TaskTool"]
TM --> TIM["TimerTool"]
TM --> WNT["WorkNoteTool"]
CT --> CS["ChatSystem"]
DKT --> DX["DiskExecutor"]
NET --> NX["NetworkExecutor"]
ECT --> DCX["DynamicCompilationExecutor"]
PT --> PM["PermissionManager"]
KNT --> KNS["IKnowledgeNetwork"]
LGT --> AL["AuditLogger"]
LGT --> LM["LogManager"]
PJT --> PMgr["IProjectManager"]
TKT --> TS["TaskSystem"]
TIM --> TiS["TimerSystem"]
WNT --> WNS["WorkNoteSystem"]
```

**Diagram sources**
- [ChatTool.cs:82-86](file://src/SiliconLife.Common/Tools/ChatTool.cs#L82-L86)
- [DiskTool.cs:361-369](file://src/SiliconLife.Common/Tools/DiskTool.cs#L361-L369)
- [NetworkTool.cs:109-110](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L109-L110)
- [ExecuteCodeTool.cs:127-129](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L127-L129)
- [PermissionTool.cs:161-165](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L161-L165)
- [KnowledgeTool.cs:48-53](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L48-L53)
- [LogTool.cs:173-177](file://src/SiliconLife.Common/Tools/LogTool.cs#L173-L177)
- [ProjectTool.cs:110-114](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L110-L114)
- [TaskTool.cs:105-109](file://src/SiliconLife.Common/Tools/TaskTool.cs#L105-L109)
- [TimerTool.cs:110-114](file://src/SiliconLife.Common/Tools/TimerTool.cs#L110-L114)
- [WorkNoteTool.cs:124-133](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L124-L133)

**Section sources**
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [DiskTool.cs:361-383](file://src/SiliconLife.Common/Tools/DiskTool.cs#L361-L383)
- [NetworkTool.cs:77-124](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L124)
- [ExecuteCodeTool.cs:99-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L99-L203)
- [PermissionTool.cs:117-231](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L117-L231)
- [KnowledgeTool.cs:193-232](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L193-L232)
- [LogTool.cs:124-142](file://src/SiliconLife.Common/Tools/LogTool.cs#L124-L142)
- [ProjectTool.cs:108-162](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L108-L162)
- [TaskTool.cs:103-140](file://src/SiliconLife.Common/Tools/TaskTool.cs#L103-L140)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [WorkNoteTool.cs:108-151](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L108-L151)

## Performance Considerations
- Output truncation: DiskTool truncates long file contents; NetworkTool truncates long responses; ChatTool truncates long messages.
- Limits: DatabaseTool supports max_rows; LogTool supports max_count; WorkNoteTool supports max_results.
- Validation overhead: Parameter validation and GUID parsing occur per invocation.
- Executor batching: Prefer fewer, larger operations when possible to reduce executor overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing parameters: Tools return explicit failures when required parameters are absent.
- Invalid GUIDs: Tools validate GUIDs and return descriptive errors.
- Access denied: PermissionTool evaluates permissions and indicates ALLOWED/DENIED/ASK_USER.
- Execution errors: ExecuteCodeTool surfaces compilation and runtime exceptions.
- Not available subsystems: Tools check for required services (e.g., ChatSystem, TaskSystem) and return failures when missing.

**Section sources**
- [ChatTool.cs:88-109](file://src/SiliconLife.Common/Tools/ChatTool.cs#L88-L109)
- [PermissionTool.cs:174-210](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L174-L210)
- [ExecuteCodeTool.cs:195-202](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L195-L202)
- [TaskTool.cs:267-273](file://src/SiliconLife.Common/Tools/TaskTool.cs#L267-L273)
- [LogTool.cs:166-170](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L170)

## Conclusion
The built-in tools provide a comprehensive toolkit for silicon beings to interact with the system, manage tasks, notes, knowledge, and schedules, and to perform secure operations like code execution and configuration inspection. Each tool includes robust parameter validation, clear error reporting, and appropriate security controls. Integrations with executors and subsystems enable powerful automation while maintaining safety and auditability.
# Built-in Tools Reference

<cite>
**Referenced Files in This Document**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document provides a comprehensive reference for all built-in tools available in SiliconLifeCollective. It covers each tool’s purpose, parameters, return values, permission requirements, and common use cases. The tools span calendar operations, messaging, data persistence, file operations, HTTP requests, agent memory, project management, system information, task scheduling, timed operations, knowledge base access, logging, permissions, configuration, and curator administration.

## Project Structure
The tools are implemented as classes that implement the ITool interface and are annotated with attributes to declare their actions, scenarios, and permission constraints. Each tool exposes:
- A name and description
- A parameter schema (JSON-like dictionary describing required and optional fields)
- An Execute method that processes calls and returns ToolResult objects

```mermaid
graph TB
subgraph "Common Tools"
CT["CalendarTool"]
CHAT["ChatTool"]
DBT["DatabaseTool"]
DSK["DiskTool"]
NET["NetworkTool"]
MEM["MemoryTool"]
PROJ["ProjectTool"]
SYS["SystemTool"]
TASK["TaskTool"]
TIMER["TimerTool"]
KNOW["KnowledgeTool"]
LOG["LogTool"]
PERM["PermissionTool"]
CFG["ConfigTool"]
CUR["CuratorTool"]
end
CT --> |"uses"| CalReg["CalendarBase registry"]
CHAT --> |"uses"| ChatSys["ChatSystem"]
DSK --> |"uses"| DiskExec["DiskExecutor"]
NET --> |"uses"| NetExec["NetworkExecutor"]
SYS --> |"uses"| CmdExec["CommandLineExecutor"]
MEM --> |"uses"| BeingMgr["SiliconBeingManager"]
TASK --> |"uses| Timer --> |"uses"| BeingMgr
PROJ --> |"uses"| ProjMgr["IProjectManager"]
KNOW --> |"uses"| KnowNet["IKnowledgeNetwork"]
LOG --> |"uses"| AuditLogger["AuditLogger"]
LOG --> |"uses"| LogMgr["LogManager"]
PERM --> |"uses"| PermMgr["PermissionManager"]
PERM --> |"uses"| GlobalACL["GlobalAcl"]
CFG --> |"uses"| Config["Config.Instance.Data"]
CUR --> |"uses| BeingMgr
```

**Diagram sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Core Components
Each tool implements ITool and is annotated with:
- [ToolAction(...)] to declare supported actions
- [ToolScenario(...)] to indicate where it can be used (e.g., chat, task, timer, project)
- Optional [SiliconManagerOnly] or [ChatOnly] to restrict usage

Key responsibilities:
- Validate parameters using GetParameterSchema()
- Dispatch action handling in Execute()
- Return ToolResult.Successful(...) or ToolResult.Failed(...)

Examples of core behaviors:
- CalendarTool builds a registry of calendar systems and supports now/format/add_days/diff/list_calendars/get_components/get_now_components/convert.
- ChatTool sends messages and marks read status via ChatSystem.
- DatabaseTool defines query/manage/list_connections actions with SQL safety checks.
- DiskTool performs file/dir operations through DiskExecutor with text-only safeguards.
- NetworkTool executes GET/POST via NetworkExecutor with URL scheme validation.
- MemoryTool manages per-being memories with add/recent/query/stats.
- ProjectTool manages project spaces (create/archive/restore/destroy/list/get/assign/remove/update/roles).
- SystemTool queries OS info, environment variables, and resource usage.
- TaskTool manages tasks (create/list/get/complete/fail/cancel/delete/update_priority/add_dependency/submit_for_review/stats).
- TimerTool schedules one-shot and recurring timers using calendar-based conditions.
- KnowledgeTool operates on a knowledge graph (add/query/update/delete/search/path/neighbors/degree/traverse/cycle/validate/stats).
- LogTool queries audit logs, tool call history, conversations, and exports.
- PermissionTool evaluates permissions and manages global ACL rules.
- ConfigTool reads runtime configuration (curator only).
- CuratorTool lists, creates, inspects code, and resets beings (curator only).

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Architecture Overview
The tool execution flow is consistent across tools:
- Caller invokes a tool with an action and parameters
- Tool validates inputs and dispatches to action handlers
- Handlers interact with services (e.g., ChatSystem, DiskExecutor, NetworkExecutor, BeingManager)
- Results are returned as ToolResult

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "ITool.Execute"
participant Service as "Service/Executor"
participant Result as "ToolResult"
Client->>Tool : "action + parameters"
Tool->>Tool : "Validate parameters"
alt "Success path"
Tool->>Service : "Perform operation"
Service-->>Tool : "Operation result"
Tool-->>Client : "Successful(result)"
else "Failure path"
Tool-->>Client : "Failed(error message)"
end
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### CalendarTool
Purpose: Date/time operations across multiple calendar systems.

Actions:
- now: current date/time components and ISO/localized formats
- format: localize and format a given date
- add_days: add/subtract days from a date
- diff: difference between two dates in days
- list_calendars: list supported calendars and their components
- get_components: list component definitions for a calendar
- get_now_components: current date/time broken into components
- convert: convert a date from one calendar to another

Parameters:
- action (required): string enum
- calendar (optional): source calendar id; defaults to gregorian
- calendar2 (optional): target calendar id for convert
- date (optional): ISO or native parseable date string
- date2 (optional): second date for diff
- days (optional): integer for add_days

Return values:
- Successful(string) with human-readable results
- Failed(string) with error details

Permissions:
- No special restrictions; available in all scenarios

Common use cases:
- Displaying localized dates
- Calculating durations
- Converting between Gregorian and lunar calendars

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)

### ChatTool
Purpose: Inter-being messaging and read acknowledgments.

Actions:
- send: send a message to a single being or group session
- mark_read: mark pending messages from a target as read without replying

Parameters:
- action (required): "send" | "mark_read"
- chat_type (required): "single" | "group"
- target_id (required): GUID of target being or group session
- message (required for send): string content

Return values:
- Successful(string) confirmation
- Failed(string) with validation or service errors

Permissions:
- Restricted to chat scenario; requires ChatSystem availability

Common use cases:
- Posting updates to users or other beings
- Acknowledging incoming messages without responding

**Section sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)

### DatabaseTool
Purpose: Query and manage structured databases.

Actions:
- query: execute SQL with optional parameters and max rows
- manage: create_table, insert, update, delete
- list_connections: list configured connections

Parameters:
- action (required)
- connection_string (required for query/manage)
- sql (required for query)
- parameters (optional): parameterized query params
- max_rows (optional): default 100
- operation (required for manage): create_table | insert | update | delete
- table_name (required for manage)
- schema (required for create_table)
- data (required for insert/update)
- where_clause (required for delete)

Return values:
- Successful(string) with masked connection info and placeholders
- Failed(string) with validation/security errors

Security:
- Blocks dangerous SQL patterns (DROP/TRUNCATE/etc.)
- Requires WHERE clause for delete operations

Permissions:
- Curator-only ([SiliconManagerOnly])

Common use cases:
- Running safe read-only queries
- Managing tables and records under strict controls

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)

### DiskTool
Purpose: File and directory operations via DiskExecutor.

Actions:
- read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info
- count_lines, read_lines, clear_file
- replace_lines, replace_text, replace_text_all
- list_drives
- search_files, search_content

Parameters:
- action (required)
- path (required except list_drives/search_*): string
- content (for write_file, replace_lines, clear_file)
- start_line, line_count (for read_lines)
- old_text, new_text (for replace_text[_all])
- keyword, directory, pattern, max_results, case_sensitive, max_depth, max_file_size (for search*)

Return values:
- Successful(string) with truncated outputs when large
- Failed(string) with detailed errors

Text-only safeguards:
- Enforces text/code files for read/count/replace operations

Common use cases:
- Reading/writing config or log files
- Searching codebases by name or content
- Listing drives and capacities

**Section sources**
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

### NetworkTool
Purpose: HTTP requests via NetworkExecutor.

Actions:
- GET, POST

Parameters:
- url (required): must start with http:// or https://
- method (optional): GET | POST
- body (optional): request body for POST
- headers (optional): key-value pairs

Return values:
- Successful(string) response body (truncated if long)
- Failed(string) with network errors

Common use cases:
- Fetching web content or API responses
- Sending JSON payloads to endpoints

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

### MemoryTool
Purpose: Manage silicon being memory entries.

Actions:
- add: add a new memory entry
- recent: get recent memories with optional max_results
- query: query by time range (year, month, day, hour, minute, second)
- stats: get memory statistics

Parameters:
- action (required)
- content (required for add)
- max_results (optional)
- year/month/day/hour/minute/second (optional for query)

Return values:
- Successful(string) listing entries or stats
- Failed(string) with validation errors

Common use cases:
- Logging events into being memory
- Reviewing recent activity or querying by date ranges

**Section sources**
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)

### ProjectTool
Purpose: Manage project spaces and roles.

Actions:
- create, archive, restore, destroy, list, get
- assign, remove, update
- list-workflow-templates
- assign_role, remove_role, list_roles

Parameters:
- action (required)
- name, description (for create/update)
- project_id (GUID) (for most actions)
- being_id (GUID) (for assign/remove/role actions)
- include_archived (boolean) (for list)
- workflow_template (string) (for create)
- role_name (string) (for role actions)

Return values:
- Successful(string) with slim project summaries
- Failed(string) with detailed errors

Permissions:
- Curator-only ([SiliconManagerOnly])

Common use cases:
- Creating projects with workflow templates
- Assigning beings to roles and managing lifecycle

**Section sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)

### SystemTool
Purpose: Host OS information and resource usage.

Actions:
- list_processes: list running processes with optional limit
- find_process: search process names with wildcard support
- get_env: retrieve a specific environment variable
- get_env_all: list all environment variables (limited)
- system_info: OS, .NET, machine details
- resource_usage: CPU and memory usage sampling

Parameters:
- action (required)
- variable (for get_env)
- pattern (for find_process)
- limit (for list_processes)

Return values:
- Successful(string) with formatted output
- Failed(string) with errors

Common use cases:
- Diagnosing host environment issues
- Monitoring CPU/memory usage

**Section sources**
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

### TaskTool
Purpose: Manage silicon being tasks.

Actions:
- create, list, get
- complete, fail, cancel, delete
- update_priority, add_dependency, submit_for_review
- stats

Parameters:
- action (required)
- title, description, priority (for create)
- task_id (GUID) (for most actions)
- status (filter for list)
- dependency_id (for add_dependency)
- error (for fail)

Return values:
- Successful(string) confirmations
- Failed(string) with validation/state errors

Common use cases:
- Creating and tracking tasks with dependencies
- Submitting work for review and completing workflows

**Section sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)

### TimerTool
Purpose: Schedule one-shot and recurring timers using calendar-based conditions.

Actions:
- create_once, create_recurring
- list, get
- pause, resume, cancel, delete
- stats, tick

Parameters:
- action (required)
- name (for create actions)
- calendar_id (for create actions): e.g., gregorian, chinese_lunar, interval
- calendar_conditions (object): key=componentId, value=int
- description (optional)
- timer_id (GUID) (for get/pause/resume/cancel/delete)
- status (filter for list)

Return values:
- Successful(string) with next trigger times and descriptions
- Failed(string) with validation errors

Common use cases:
- Setting alarms at specific calendar times
- Recurring jobs based on intervals or lunar dates

**Section sources**
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)

### KnowledgeTool
Purpose: Operate on a knowledge graph (triples, paths, neighbors, traversal).

Actions:
- add, query, update, delete, search
- get_path, get_neighbors, get_degree
- degree_distribution, traverse, has_cycle, validate, stats

Parameters:
- action (required)
- subject, predicate, object (for add/query/update)
- entry_id (for update/delete/validate)
- search_term, max_results (for search)
- start_entity, end_entity, max_depth (for get_path)
- confidence, source, category, tags (for add)
- entity, max_hops, direction (for get_neighbors)
- traverse_method (for traverse)

Return values:
- Successful(string) with structured JSON-like summaries
- Failed(string) with errors

Common use cases:
- Building and querying knowledge graphs
- Analyzing relationships and detecting cycles

**Section sources**
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)

### LogTool
Purpose: Query historical operations, tool calls, conversations, and export logs.

Actions:
- query_operations: filter by time range and action type
- query_tool_calls: filter by tool name and success flag
- query_conversations: filter by participants and keywords
- export: export in json or text format with time range
- get_system_info: basic system and being info

Parameters:
- action (required)
- since, until, action_filter, max_count (for query_operations)
- tool_name, success_only (for query_tool_calls)
- other_id, my_id, keyword (for query_conversations)
- format, time_range (for export)
- include_details (for get_system_info)

Return values:
- Successful(string) with formatted logs or exported data
- Failed(string) with errors

Common use cases:
- Auditing tool usage and permissions
- Exporting logs for analysis

**Section sources**
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)

### PermissionTool
Purpose: Evaluate permissions and manage global ACL rules.

Actions:
- query_permission: evaluate three-state result (Allowed/Denied/AskUser)
- manage_acl: add_rule, remove_rule, list_rules

Parameters:
- action (required)
- being_id (optional; defaults to caller)
- permission_type: network | command | filesystem | function | data
- resource (for query_permission)
- acl_action (for manage_acl)
- resource_prefix, acl_result, description (for add_rule)

Return values:
- Successful(string) with evaluation context and guidance
- Failed(string) with errors

Permissions:
- Curator-only ([SiliconManagerOnly])

Common use cases:
- Checking whether an operation is allowed before proceeding
- Adding allow/deny rules for resources

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

### ConfigTool
Purpose: Read runtime configuration (curator only).

Actions:
- get_all: dump all configuration groups and fields
- get_group: fields in a specific group
- get_field: a single field by name
- get_enum_values: available values for an enum field

Parameters:
- action (required)
- group (for get_group)
- field (for get_field)
- enum_field (for get_enum_values)

Return values:
- Successful(string) with grouped configuration
- Failed(string) with errors

Permissions:
- Curator-only ([SiliconManagerOnly])

Common use cases:
- Inspecting current settings and enumerating enums

**Section sources**
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)

### CuratorTool
Purpose: Manage silicon beings (list, create, inspect code, reset).

Actions:
- list_beings: list all beings with status
- create_being: create a new being with name and soul
- get_code: view a being's custom source code
- reset: revert a being to default implementation

Parameters:
- action (required)
- being_id (required for get_code/reset)
- name, soul (required for create_being)

Return values:
- Successful(string) with creation or inspection results
- Failed(string) with errors

Permissions:
- Curator-only ([SiliconManagerOnly])

Common use cases:
- Onboarding new beings
- Debugging custom implementations

**Section sources**
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)

## Dependency Analysis
High-level dependencies among tools and services:

```mermaid
graph LR
ChatTool --> ChatSystem
DiskTool --> DiskExecutor
NetworkTool --> NetworkExecutor
SystemTool --> CommandLineExecutor
MemoryTool --> BeingManager
TaskTool --> BeingManager
TimerTool --> BeingManager
ProjectTool --> IProjectManager
KnowledgeTool --> IKnowledgeNetwork
LogTool --> AuditLogger
LogTool --> LogManager
PermissionTool --> PermissionManager
PermissionTool --> GlobalAcl
ConfigTool --> Config
CuratorTool --> BeingManager
CalendarTool --> CalendarBase
```

**Diagram sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)

**Section sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)

## Performance Considerations
- Output truncation: DiskTool and NetworkTool truncate large outputs to avoid overwhelming callers.
- Sampling windows: SystemTool uses short sampling intervals for CPU/memory metrics.
- Pagination limits: Many tools accept max_results/max_count to bound output size.
- Text-only enforcement: DiskTool avoids binary reads for text-specific actions.
- Security filters: DatabaseTool blocks destructive SQL patterns and enforces WHERE clauses for deletes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing parameters: Ensure required fields like action, path, url, or IDs are provided.
- Invalid types: Verify integers, booleans, and GUIDs match expected formats.
- Permission denied: For curator-only tools, ensure the caller is the Silicon Curator.
- Service unavailable: Some tools require ChatSystem, DiskExecutor, NetworkExecutor, or BeingManager to be initialized.
- Dangerous operations blocked: DatabaseTool prevents DROP/TRUNCATE and requires WHERE for deletes.
- Non-text files: DiskTool rejects binary files for text operations; use get_file_info instead.

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

## Conclusion
The built-in tools provide a robust, secure, and extensible toolkit for Silicon Life agents. They enforce strong parameter schemas, scenario-based availability, and curator-only controls for sensitive operations. By leveraging these tools, agents can perform date/time calculations, communicate, persist data, operate on files and networks, manage tasks and timers, explore knowledge graphs, audit logs, and administer the system safely.
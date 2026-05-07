# Built-in Tools Reference

<cite>
**Referenced Files in This Document**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [HotReloadTool.cs](file://src/SiliconLife.Common/Tools/HotReloadTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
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
This document provides a comprehensive reference for all built-in tools in the Silicon Beings ecosystem. Each tool is documented with its purpose, parameters, return values, usage patterns, and integration notes. Special attention is given to security considerations, rate limits, and performance characteristics where applicable.

## Project Structure
The tools are implemented as individual classes under the SiliconLife.Common/Tools namespace, each implementing the ITool interface. They are registered and invoked through the ToolManager and ToolDefinition infrastructure, with parameters validated against JSON Schema dictionaries returned by GetParameterSchema().

```mermaid
graph TB
subgraph "Tools Namespace"
CT["ChatTool"]
KT["KnowledgeTool"]
PT["ProjectTool"]
TT["TaskTool"]
MT["MemoryTool"]
CFT["ConfigTool"]
ST["SystemTool"]
CAL["CalendarTool"]
CUR["CuratorTool"]
DBT["DatabaseTool"]
DKT["DiskTool"]
DCT["DynamicCompileTool"]
ECT["ExecuteCodeTool"]
HRT["HotReloadTool"]
LOG["LogTool"]
NET["NetworkTool"]
end
SM["ServiceLocator"]
TM["ToolManager"]
SM --> TM
TM --> CT
TM --> KT
TM --> PT
TM --> TT
TM --> MT
TM --> CFT
TM --> ST
TM --> CAL
TM --> CUR
TM --> DBT
TM --> DKT
TM --> DCT
TM --> ECT
TM --> HRT
TM --> LOG
TM --> NET
```

**Diagram sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [ProjectTool.cs:26-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L398)
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [MemoryTool.cs:23-239](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L239)
- [ConfigTool.cs:27-263](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L27-L263)
- [SystemTool.cs:25-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L401)
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [CuratorTool.cs:27-279](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L279)
- [DatabaseTool.cs:28-385](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L28-L385)
- [DiskTool.cs:25-695](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L695)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [LogTool.cs:26-697](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L697)
- [NetworkTool.cs:26-142](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L142)

**Section sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [KnowledgeTool.cs:26-461](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L26-L461)
- [ProjectTool.cs:26-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L398)
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [MemoryTool.cs:23-239](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L239)
- [ConfigTool.cs:27-263](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L27-L263)
- [SystemTool.cs:25-401](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L401)
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [CuratorTool.cs:27-279](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L27-L279)
- [DatabaseTool.cs:28-385](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L28-L385)
- [DiskTool.cs:25-695](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L695)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [ExecuteCodeTool.cs:28-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L28-L220)
- [HotReloadTool.cs:30-284](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L284)
- [LogTool.cs:26-697](file://src/SiliconLife.Common/Tools/LogTool.cs#L26-L697)
- [NetworkTool.cs:26-142](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L142)

## Core Components
Each tool implements:
- Name: Unique tool identifier
- Description: Human-readable purpose
- GetParameterSchema(): JSON Schema defining parameters
- Execute(callerId, parameters): Execution logic returning ToolResult

Common patterns:
- Validation of required parameters
- ServiceLocator-based dependency resolution
- ToolResult.Successful/Failed wrappers for consistent responses
- Security checks for privileged operations (SiliconManagerOnly attribute)

**Section sources**
- [ChatTool.cs:29-75](file://src/SiliconLife.Common/Tools/ChatTool.cs#L29-L75)
- [KnowledgeTool.cs:34-162](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L34-L162)
- [ProjectTool.cs:29-96](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L29-L96)
- [TaskTool.cs:27-98](file://src/SiliconLife.Common/Tools/TaskTool.cs#L27-L98)
- [MemoryTool.cs:26-102](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L26-L102)
- [ConfigTool.cs:29-77](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L29-L77)
- [SystemTool.cs:27-76](file://src/SiliconLife.Common/Tools/SystemTool.cs#L27-L76)
- [CalendarTool.cs:28-92](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L28-L92)
- [CuratorTool.cs:29-76](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L29-L76)
- [DatabaseTool.cs:30-107](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L30-L107)
- [DiskTool.cs:27-124](file://src/SiliconLife.Common/Tools/DiskTool.cs#L27-L124)
- [DynamicCompileTool.cs:24-64](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L24-L64)
- [ExecuteCodeTool.cs:37-79](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L37-L79)
- [HotReloadTool.cs:42-100](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L42-L100)
- [LogTool.cs:28-120](file://src/SiliconLife.Common/Tools/LogTool.cs#L28-L120)
- [NetworkTool.cs:28-73](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L28-L73)

## Architecture Overview
The tool invocation flow follows a consistent pattern: ToolManager receives a ToolCall, resolves the tool by name, validates parameters via JSON Schema, executes the tool, and returns a standardized ToolResult.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant Tool as "ITool"
participant SL as "ServiceLocator"
Caller->>TM : ToolCall(name, parameters)
TM->>TM : Validate parameters (JSON Schema)
TM->>SL : Resolve tool instance
SL-->>TM : ITool instance
TM->>Tool : Execute(callerId, parameters)
Tool->>SL : Access services (optional)
Tool-->>TM : ToolResult
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ChatTool.cs:77-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L131)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [LogTool.cs:122-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L122-L140)

**Section sources**
- [ChatTool.cs:77-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L131)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [LogTool.cs:122-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L122-L140)

## Detailed Component Analysis

### ChatTool
Purpose: Inter-being and user messaging, message acknowledgment.

Parameters:
- action: "send" | "mark_read"
- chat_type: "single" | "group"
- target_id: GUID
- message: string (required for "send")

Return values:
- Success: "Message sent to [being|group] [id]"
- Success: "Marked [count] message(s) from [being|group] [id] as read"
- Failure: Validation or execution errors

Usage patterns:
- Send messages to single beings or group sessions
- Acknowledge pending messages without replying

Security considerations:
- Requires ChatSystem and IMManager availability
- Validates GUIDs and chat types

Performance characteristics:
- Uses streaming IM delivery for real-time updates

```mermaid
flowchart TD
Start(["Execute ChatTool"]) --> Validate["Validate parameters<br/>action, chat_type, target_id"]
Validate --> Action{"Action"}
Action --> |"send"| Send["Resolve session<br/>Create ChatMessage<br/>Persist to ChatSystem<br/>Push via IMManager"]
Action --> |"mark_read"| Mark["Resolve session<br/>Get pending messages<br/>Mark as read"]
Send --> Success1["Return success"]
Mark --> Success2["Return success"]
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [ChatTool.cs:77-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L131)
- [ChatTool.cs:136-180](file://src/SiliconLife.Common/Tools/ChatTool.cs#L136-L180)
- [ChatTool.cs:186-225](file://src/SiliconLife.Common/Tools/ChatTool.cs#L186-L225)

**Section sources**
- [ChatTool.cs:29-75](file://src/SiliconLife.Common/Tools/ChatTool.cs#L29-L75)
- [ChatTool.cs:77-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L131)
- [ChatTool.cs:136-180](file://src/SiliconLife.Common/Tools/ChatTool.cs#L136-L180)
- [ChatTool.cs:186-225](file://src/SiliconLife.Common/Tools/ChatTool.cs#L186-L225)

### KnowledgeTool
Purpose: Knowledge graph operations (add, query, update, delete, search, path finding, validation, stats).

Parameters:
- action: "add" | "query" | "update" | "delete" | "search" | "get_path" | "validate" | "stats"
- subject, predicate, object: string (for add/query/update)
- entry_id: string (GUID for update/delete/validate)
- search_term: string (for search)
- start_entity, end_entity: string (for get_path)
- max_depth: integer (default 5)
- confidence: number (0.0-1.0, default 1.0)
- source, category: string (for add)
- tags: array[string] (for add)
- max_results: integer (default 50)

Return values:
- Success: Structured payload depending on action
- Failure: Error messages

Usage patterns:
- Add knowledge triples with metadata
- Query by subject/predicate/object
- Search across knowledge base
- Find relationships between entities
- Validate entries
- Retrieve statistics

Security considerations:
- Requires IKnowledgeNetwork service
- Validates action values

Performance characteristics:
- Search and query operations support result limiting

```mermaid
flowchart TD
Start(["Execute KnowledgeTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"add"| Add["Parse triple<br/>Create KnowledgeEntry<br/>Add to network"]
Action --> |"query"| Query["Query by filters<br/>Return entries"]
Action --> |"update"| Update["Validate entry_id<br/>Update triple"]
Action --> |"delete"| Delete["Validate entry_id<br/>Delete entry"]
Action --> |"search"| Search["Parse search_term<br/>Limit results"]
Action --> |"get_path"| Path["Find paths between entities<br/>Respect max_depth"]
Action --> |"validate"| Validate["Set validation flag"]
Action --> |"stats"| Stats["Compute statistics"]
Add --> Success["Return success with payload"]
Query --> Success
Update --> Success
Delete --> Success
Search --> Success
Path --> Success
Validate --> Success
Stats --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L201)
- [KnowledgeTool.cs:206-241](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L206-L241)
- [KnowledgeTool.cs:246-271](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L246-L271)
- [KnowledgeTool.cs:276-301](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L276-L301)
- [KnowledgeTool.cs:306-317](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L306-L317)
- [KnowledgeTool.cs:322-351](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L322-L351)
- [KnowledgeTool.cs:356-381](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L356-L381)
- [KnowledgeTool.cs:386-397](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L386-L397)
- [KnowledgeTool.cs:402-415](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L402-L415)

**Section sources**
- [KnowledgeTool.cs:34-162](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L34-L162)
- [KnowledgeTool.cs:167-201](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L167-L201)
- [KnowledgeTool.cs:206-241](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L206-L241)
- [KnowledgeTool.cs:246-271](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L246-L271)
- [KnowledgeTool.cs:276-301](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L276-L301)
- [KnowledgeTool.cs:306-317](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L306-L317)
- [KnowledgeTool.cs:322-351](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L322-L351)
- [KnowledgeTool.cs:356-381](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L356-L381)
- [KnowledgeTool.cs:386-397](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L386-L397)
- [KnowledgeTool.cs:402-415](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L402-L415)

### ProjectTool
Purpose: Project space management for curators.

Parameters:
- action: "create" | "archive" | "restore" | "destroy" | "list" | "get" | "assign" | "remove" | "update" | "list-workflow-templates"
- name, description: string (for create, update)
- project_id: string (GUID, for archive, restore, destroy, get, assign, remove, update)
- being_id: string (GUID, for assign, remove)
- include_archived: boolean (for list)
- workflow_template: string (for create)

Return values:
- Success: Structured project info or status messages
- Failure: Error messages

Usage patterns:
- Create projects with workflow templates
- Archive/restore/destroy projects
- List projects with filtering
- Get project details
- Assign/remove beings from projects
- Update project metadata
- List workflow templates

Security considerations:
- Requires SiliconManagerOnly attribute
- Requires curator role

Performance characteristics:
- List operations support archived inclusion toggle

```mermaid
flowchart TD
Start(["Execute ProjectTool"]) --> Validate["Validate caller is curator"]
Validate --> Action{"Action"}
Action --> |"create"| Create["Create project<br/>Apply workflow template"]
Action --> |"archive"| Archive["Set project status to archived"]
Action --> |"restore"| Restore["Set project status to active"]
Action --> |"destroy"| Destroy["Clean up associated data"]
Action --> |"list"| List["List projects<br/>Filter by archived"]
Action --> |"get"| Get["Retrieve project details"]
Action --> |"assign"| Assign["Add being to project"]
Action --> |"remove"| Remove["Remove being from project"]
Action --> |"update"| Update["Update name/description"]
Action --> |"list-workflow-templates"| Templates["List available templates"]
Create --> Success["Return success with project info"]
Archive --> Success
Restore --> Success
Destroy --> Success
List --> Success
Get --> Success
Assign --> Success
Remove --> Success
Update --> Success
Templates --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [ProjectTool.cs:99-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L99-L150)
- [ProjectTool.cs:152-189](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L152-L189)
- [ProjectTool.cs:191-204](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L191-L204)
- [ProjectTool.cs:206-219](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L206-L219)
- [ProjectTool.cs:221-234](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L221-L234)
- [ProjectTool.cs:236-263](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L236-L263)
- [ProjectTool.cs:265-304](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L265-L304)
- [ProjectTool.cs:306-344](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L306-L344)
- [ProjectTool.cs:346-371](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L346-L371)
- [ProjectTool.cs:373-396](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L373-L396)

**Section sources**
- [ProjectTool.cs:29-96](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L29-L96)
- [ProjectTool.cs:99-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L99-L150)
- [ProjectTool.cs:152-189](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L152-L189)
- [ProjectTool.cs:191-204](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L191-L204)
- [ProjectTool.cs:206-219](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L206-L219)
- [ProjectTool.cs:236-263](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L236-L263)
- [ProjectTool.cs:265-304](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L265-L304)
- [ProjectTool.cs:306-344](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L306-L344)
- [ProjectTool.cs:346-371](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L346-L371)
- [ProjectTool.cs:373-396](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L373-L396)

### TaskTool
Purpose: Task lifecycle management for silicon beings.

Parameters:
- action: "create" | "list" | "get" | "complete" | "fail" | "cancel" | "delete" | "update_priority" | "add_dependency" | "stats"
- title: string (for create)
- description: string (for create)
- priority: integer (for create, update_priority)
- task_id: string (GUID, for get, complete, fail, cancel, delete, update_priority, add_dependency)
- status: "pending" | "running" | "completed" | "failed" | "cancelled" | "all" (for list)
- dependency_id: string (GUID, for add_dependency)
- error: string (for fail)

Return values:
- Success: Status messages or structured task info
- Failure: Error messages

Usage patterns:
- Create tasks with priorities
- List tasks with status filtering
- Get task details
- Complete/fail/cancel tasks
- Delete tasks
- Update priorities
- Add dependencies with cycle detection
- View statistics

Security considerations:
- Requires TaskSystem availability
- Prevents changing terminal states

Performance characteristics:
- List operations limit results and sort by priority

```mermaid
flowchart TD
Start(["Execute TaskTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"create"| Create["Create task<br/>Set priority"]
Action --> |"list"| List["Filter by status<br/>Sort by priority"]
Action --> |"get"| Get["Retrieve task details"]
Action --> |"complete"| Complete["Auto-start if pending<br/>Mark as completed"]
Action --> |"fail"| Fail["Auto-start if pending<br/>Mark as failed with error"]
Action --> |"cancel"| Cancel["Only pending tasks"]
Action --> |"delete"| Delete["Ensure not running/not found"]
Action --> |"update_priority"| Priority["Validate pending state"]
Action --> |"add_dependency"| Dependency["Detect cycles<br/>Add dependency"]
Action --> |"stats"| Stats["Aggregate counts"]
Create --> Success["Return success"]
List --> Success
Get --> Success
Complete --> Success
Fail --> Success
Cancel --> Success
Delete --> Success
Priority --> Success
Dependency --> Success
Stats --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [TaskTool.cs:159-177](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L177)
- [TaskTool.cs:179-210](file://src/SiliconLife.Common/Tools/TaskTool.cs#L179-L210)
- [TaskTool.cs:212-245](file://src/SiliconLife.Common/Tools/TaskTool.cs#L212-L245)
- [TaskTool.cs:247-278](file://src/SiliconLife.Common/Tools/TaskTool.cs#L247-L278)
- [TaskTool.cs:280-312](file://src/SiliconLife.Common/Tools/TaskTool.cs#L280-L312)
- [TaskTool.cs:314-334](file://src/SiliconLife.Common/Tools/TaskTool.cs#L314-L334)
- [TaskTool.cs:336-352](file://src/SiliconLife.Common/Tools/TaskTool.cs#L336-L352)
- [TaskTool.cs:354-375](file://src/SiliconLife.Common/Tools/TaskTool.cs#L354-L375)
- [TaskTool.cs:377-403](file://src/SiliconLife.Common/Tools/TaskTool.cs#L377-L403)
- [TaskTool.cs:405-421](file://src/SiliconLife.Common/Tools/TaskTool.cs#L405-L421)

**Section sources**
- [TaskTool.cs:27-98](file://src/SiliconLife.Common/Tools/TaskTool.cs#L27-L98)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [TaskTool.cs:159-177](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L177)
- [TaskTool.cs:179-210](file://src/SiliconLife.Common/Tools/TaskTool.cs#L179-L210)
- [TaskTool.cs:212-245](file://src/SiliconLife.Common/Tools/TaskTool.cs#L212-L245)
- [TaskTool.cs:247-278](file://src/SiliconLife.Common/Tools/TaskTool.cs#L247-L278)
- [TaskTool.cs:280-312](file://src/SiliconLife.Common/Tools/TaskTool.cs#L280-L312)
- [TaskTool.cs:314-334](file://src/SiliconLife.Common/Tools/TaskTool.cs#L314-L334)
- [TaskTool.cs:336-352](file://src/SiliconLife.Common/Tools/TaskTool.cs#L336-L352)
- [TaskTool.cs:354-375](file://src/SiliconLife.Common/Tools/TaskTool.cs#L354-L375)
- [TaskTool.cs:377-403](file://src/SiliconLife.Common/Tools/TaskTool.cs#L377-L403)
- [TaskTool.cs:405-421](file://src/SiliconLife.Common/Tools/TaskTool.cs#L405-L421)

### MemoryTool
Purpose: Persistent memory/notes management.

Parameters:
- action: "add" | "recent" | "query" | "stats"
- content: string (for add)
- max_results: integer (for recent, query)
- year, month, day, hour, minute, second: integers (for query)

Return values:
- Success: Status messages or formatted memory lists
- Failure: Error messages

Usage patterns:
- Add memory entries
- Retrieve recent memories
- Query memories by time range
- View statistics

Security considerations:
- Requires Memory subsystem
- Localized error messages

Performance characteristics:
- Query operations support result limiting
- Date parsing with validation

```mermaid
flowchart TD
Start(["Execute MemoryTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"add"| Add["Create MemoryEntry"]
Action --> |"recent"| Recent["Fetch recent entries<br/>Limit by max_results"]
Action --> |"query"| Query["Parse date range<br/>Query by range<br/>Limit results"]
Action --> |"stats"| Stats["Compute statistics"]
Add --> Success["Return success"]
Recent --> Success
Query --> Success
Stats --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [MemoryTool.cs:134-141](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L134-L141)
- [MemoryTool.cs:143-159](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L143-L159)
- [MemoryTool.cs:161-206](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L161-L206)
- [MemoryTool.cs:208-221](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L208-L221)

**Section sources**
- [MemoryTool.cs:26-102](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L26-L102)
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [MemoryTool.cs:134-141](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L134-L141)
- [MemoryTool.cs:143-159](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L143-L159)
- [MemoryTool.cs:161-206](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L161-L206)
- [MemoryTool.cs:208-221](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L208-L221)

### ConfigTool
Purpose: System configuration reading (curator-only).

Parameters:
- action: "get_all" | "get_group" | "get_field" | "get_enum_values"
- group: string (for get_group)
- field: string (for get_field)
- enum_field: string (for get_enum_values)

Return values:
- Success: Formatted configuration output
- Failure: Error messages

Usage patterns:
- List all configuration fields
- Retrieve specific groups
- Get individual fields
- Enumerate enum values

Security considerations:
- Requires SiliconManagerOnly attribute
- Respects [ConfigIgnore] attributes

Performance characteristics:
- Reflection-based property enumeration

```mermaid
flowchart TD
Start(["Execute ConfigTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"get_all"| GetAll["Enumerate all properties<br/>Group by attributes"]
Action --> |"get_group"| GetGroup["Filter by group name"]
Action --> |"get_field"| GetField["Resolve property<br/>Check [ConfigIgnore]"]
Action --> |"get_enum_values"| GetEnum["Resolve enum type<br/>List values"]
GetAll --> Success["Return formatted output"]
GetGroup --> Success
GetField --> Success
GetEnum --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [ConfigTool.cs:79-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L79-L98)
- [ConfigTool.cs:100-115](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L100-L115)
- [ConfigTool.cs:117-137](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L117-L137)
- [ConfigTool.cs:139-161](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L139-L161)
- [ConfigTool.cs:163-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L163-L204)

**Section sources**
- [ConfigTool.cs:29-77](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L29-L77)
- [ConfigTool.cs:79-98](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L79-L98)
- [ConfigTool.cs:100-115](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L100-L115)
- [ConfigTool.cs:117-137](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L117-L137)
- [ConfigTool.cs:139-161](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L139-L161)
- [ConfigTool.cs:163-204](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L163-L204)

### SystemTool
Purpose: Host system information and process/environment queries.

Parameters:
- action: "list_processes" | "find_process" | "get_env" | "get_env_all" | "system_info" | "resource_usage"
- variable: string (for get_env)
- pattern: string (for find_process)
- limit: integer (for list_processes)

Return values:
- Success: Process lists, environment variables, system info, resource usage
- Failure: Error messages

Usage patterns:
- List running processes
- Search processes by pattern
- Query environment variables
- Get system information
- Monitor resource usage

Security considerations:
- Executes OS commands via CommandLineExecutor
- Wildcard matching for process names
- Resource usage sampling

Performance characteristics:
- Process listing with result limiting
- CPU sampling with 500ms window
- Memory usage via platform-specific APIs

```mermaid
flowchart TD
Start(["Execute SystemTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"list_processes"| List["Execute OS command<br/>Parse CSV/PS output<br/>Limit results"]
Action --> |"find_process"| Find["List processes<br/>Filter by pattern<br/>Wildcard matching"]
Action --> |"get_env"| GetEnv["Read specific env var"]
Action --> |"get_env_all"| GetAll["Enumerate all env vars<br/>Sort and limit"]
Action --> |"system_info"| SysInfo["Gather OS/runtime info"]
Action --> |"resource_usage"| Resources["Sample CPU/memory usage"]
List --> Success["Return formatted output"]
Find --> Success
GetEnv --> Success
GetAll --> Success
SysInfo --> Success
Resources --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)
- [SystemTool.cs:99-132](file://src/SiliconLife.Common/Tools/SystemTool.cs#L99-L132)
- [SystemTool.cs:134-168](file://src/SiliconLife.Common/Tools/SystemTool.cs#L134-L168)
- [SystemTool.cs:202-218](file://src/SiliconLife.Common/Tools/SystemTool.cs#L202-L218)
- [SystemTool.cs:220-236](file://src/SiliconLife.Common/Tools/SystemTool.cs#L220-L236)
- [SystemTool.cs:238-249](file://src/SiliconLife.Common/Tools/SystemTool.cs#L238-L249)
- [SystemTool.cs:251-299](file://src/SiliconLife.Common/Tools/SystemTool.cs#L251-L299)

**Section sources**
- [SystemTool.cs:27-76](file://src/SiliconLife.Common/Tools/SystemTool.cs#L27-L76)
- [SystemTool.cs:78-97](file://src/SiliconLife.Common/Tools/SystemTool.cs#L78-L97)
- [SystemTool.cs:99-132](file://src/SiliconLife.Common/Tools/SystemTool.cs#L99-L132)
- [SystemTool.cs:134-168](file://src/SiliconLife.Common/Tools/SystemTool.cs#L134-L168)
- [SystemTool.cs:202-218](file://src/SiliconLife.Common/Tools/SystemTool.cs#L202-L218)
- [SystemTool.cs:220-236](file://src/SiliconLife.Common/Tools/SystemTool.cs#L220-L236)
- [SystemTool.cs:238-249](file://src/SiliconLife.Common/Tools/SystemTool.cs#L238-L249)
- [SystemTool.cs:251-299](file://src/SiliconLife.Common/Tools/SystemTool.cs#L251-L299)

### CalendarTool
Purpose: Multi-calendar date/time operations.

Parameters:
- action: "now" | "format" | "add_days" | "diff" | "list_calendars" | "get_components" | "get_now_components" | "convert"
- calendar: string (calendar ID, default "gregorian")
- calendar2: string (target calendar for convert)
- date: string (ISO date)
- date2: string (second date for diff)
- days: integer (for add_days)

Return values:
- Success: Formatted dates, calendar info, conversions
- Failure: Error messages

Usage patterns:
- Get current date/time in various calendars
- Format dates
- Add/subtract days
- Calculate differences
- List supported calendars
- Get calendar components
- Convert between calendars

Security considerations:
- Calendar registry validation
- Date parsing with fallbacks

Performance characteristics:
- Calendar conversion via component mapping
- Component localization support

```mermaid
flowchart TD
Start(["Execute CalendarTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"list_calendars"| List["Build calendar registry<br/>List IDs and components"]
Action --> |"convert"| Convert["Parse date in source calendar<br/>Convert to target calendar"]
Action --> |"now"| Now["Get current date/time<br/>Format in selected calendar"]
Action --> |"format"| Format["Parse date<br/>Localize and format"]
Action --> |"add_days"| Add["Parse date<br/>Add/subtract days"]
Action --> |"diff"| Diff["Parse dates<br/>Calculate difference"]
Action --> |"get_components"| Components["List calendar components"]
Action --> |"get_now_components"| NowComponents["Get current components"]
List --> Success["Return formatted output"]
Convert --> Success
Now --> Success
Format --> Success
Add --> Success
Diff --> Success
Components --> Success
NowComponents --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [CalendarTool.cs:94-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L133)
- [CalendarTool.cs:188-197](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L188-L197)
- [CalendarTool.cs:287-312](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L287-L312)
- [CalendarTool.cs:199-212](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L199-L212)
- [CalendarTool.cs:214-222](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L214-L222)
- [CalendarTool.cs:224-239](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L224-L239)
- [CalendarTool.cs:241-258](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L241-L258)
- [CalendarTool.cs:260-267](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L260-L267)
- [CalendarTool.cs:269-285](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L269-L285)

**Section sources**
- [CalendarTool.cs:28-92](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L28-L92)
- [CalendarTool.cs:94-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L133)
- [CalendarTool.cs:188-197](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L188-L197)
- [CalendarTool.cs:287-312](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L287-L312)
- [CalendarTool.cs:199-212](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L199-L212)
- [CalendarTool.cs:214-222](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L214-L222)
- [CalendarTool.cs:224-239](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L224-L239)
- [CalendarTool.cs:241-258](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L241-L258)
- [CalendarTool.cs:260-267](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L260-L267)
- [CalendarTool.cs:269-285](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L269-L285)

### CuratorTool
Purpose: Silicon being management for curators.

Parameters:
- action: "list_beings" | "create_being" | "get_code" | "reset"
- being_id: string (GUID, for get_code, reset)
- name: string (for create_being)
- soul: string (for create_being)

Return values:
- Success: Being lists, creation info, code previews
- Failure: Error messages

Usage patterns:
- List all beings with status
- Create new beings with souls
- View custom code
- Reset beings to defaults

Security considerations:
- Requires SiliconManagerOnly attribute
- File encryption/decryption for code
- Memory logging for audit trail

Performance characteristics:
- Code preview truncation for large outputs

```mermaid
flowchart TD
Start(["Execute CuratorTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"list_beings"| List["Enumerate all beings<br/>Show status and activity"]
Action --> |"create_being"| Create["Create being instance<br/>Save soul content<br/>Register in manager"]
Action --> |"get_code"| GetCode["Load encrypted code<br/>Decrypt and return"]
Action --> |"reset"| Reset["Delete saved code<br/>Replace with default"]
List --> Success["Return formatted list"]
Create --> Success["Return creation info"]
GetCode --> Success["Return code preview"]
Reset --> Success["Confirm reset"]
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [CuratorTool.cs:78-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L129)
- [CuratorTool.cs:171-196](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L171-L196)
- [CuratorTool.cs:131-169](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L169)
- [CuratorTool.cs:198-233](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L198-L233)
- [CuratorTool.cs:235-259](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L235-L259)

**Section sources**
- [CuratorTool.cs:29-76](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L29-L76)
- [CuratorTool.cs:78-129](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L78-L129)
- [CuratorTool.cs:171-196](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L171-L196)
- [CuratorTool.cs:131-169](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L131-L169)
- [CuratorTool.cs:198-233](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L198-L233)
- [CuratorTool.cs:235-259](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L235-L259)

### DatabaseTool
Purpose: Structured database operations (placeholder implementation).

Parameters:
- action: "query" | "manage" | "list_connections"
- connection_string: string
- sql: string (for query)
- parameters: object (for query)
- max_rows: integer (for query)
- operation: "create_table" | "insert" | "update" | "delete" (for manage)
- schema: object (for create_table)
- data: object (for insert/update)
- table_name: string (for manage)
- where_clause: string (for manage)

Return values:
- Success: Placeholder responses indicating requested operations
- Failure: Error messages

Usage patterns:
- Query with parameterization
- Manage tables and data
- List connections

Security considerations:
- Dangerous SQL detection (DROP, TRUNCATE, etc.)
- Connection string masking
- WHERE clause enforcement for deletes

Performance characteristics:
- Placeholder responses (database connectivity not implemented)

```mermaid
flowchart TD
Start(["Execute DatabaseTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"query"| Query["Validate connection_string/sql<br/>Check for dangerous SQL<br/>Return placeholder"]
Action --> |"manage"| Manage["Validate connection_string/operation<br/>Route to operation handler"]
Action --> |"list_connections"| Connections["Return placeholder"]
Query --> Success["Return placeholder with masked connection"]
Manage --> Success
Connections --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [DatabaseTool.cs:109-125](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L109-L125)
- [DatabaseTool.cs:127-170](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L127-L170)
- [DatabaseTool.cs:172-209](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L172-L209)
- [DatabaseTool.cs:303-309](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L303-L309)

**Section sources**
- [DatabaseTool.cs:30-107](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L30-L107)
- [DatabaseTool.cs:109-125](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L109-L125)
- [DatabaseTool.cs:127-170](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L127-L170)
- [DatabaseTool.cs:172-209](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L172-L209)
- [DatabaseTool.cs:303-309](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L303-L309)

### DiskTool
Purpose: File and directory operations.

Parameters:
- action: "read_file" | "write_file" | "list_directory" | "delete_file" | "create_directory" | "exists" | "get_file_info" | "count_lines" | "read_lines" | "clear_file" | "replace_lines" | "replace_text" | "replace_text_all" | "list_drives" | "search_files" | "search_content"
- path: string (for most actions)
- content: string (for write_file)
- start_line, line_count: integers (for read_lines)
- old_text, new_text: strings (for replace operations)
- keyword: string (for search actions)
- directory: string (for search actions)
- pattern: string (for search actions)
- max_results: integer (for search actions)
- case_sensitive: boolean (for search actions)
- max_depth: integer (for search actions)
- max_file_size: integer (for search_content)

Return values:
- Success: File contents, directory listings, search results
- Failure: Error messages

Usage patterns:
- Read/write files with encoding support
- List directories and drives
- Search files by name/content
- Replace text/lines safely
- Count lines and get file info

Security considerations:
- Text file validation for read/replace operations
- Binary file detection for safety
- Recursive search with access control

Performance characteristics:
- Text file extension whitelist
- Result limiting for searches
- Large file truncation

```mermaid
flowchart TD
Start(["Execute DiskTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"list_drives"| Drives["Enumerate drives<br/>Report types and sizes"]
Action --> |"search_files"| SearchFiles["Recursively search by name<br/>Handle access exceptions"]
Action --> |"search_content"| SearchContent["Recursively search by content<br/>Skip binary files"]
Action --> |"count_lines"| Count["Verify text file<br/>Count newline characters"]
Action --> |"read_lines"| ReadLines["Verify text file<br/>Extract specified lines"]
Action --> |"replace_text"| ReplaceOne["Verify text file<br/>Ensure unique match"]
Action --> |"replace_text_all"| ReplaceAll["Verify text file<br/>Replace all occurrences"]
Action --> |"replace_lines"| ReplaceLines["Verify text file<br/>Overlay new lines"]
Action --> |"clear_file"| Clear["Verify text file<br/>Write empty content"]
Action --> |"read_file"| Read["Verify text file<br/>Return content"]
Action --> |"write_file"| Write["Write content to file"]
Drives --> Success["Return formatted output"]
SearchFiles --> Success
SearchContent --> Success
Count --> Success
ReadLines --> Success
ReplaceOne --> Success
ReplaceAll --> Success
ReplaceLines --> Success
Clear --> Success
Read --> Success
Write --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [DiskTool.cs:126-132](file://src/SiliconLife.Common/Tools/DiskTool.cs#L126-L132)
- [DiskTool.cs:134-144](file://src/SiliconLife.Common/Tools/DiskTool.cs#L134-L144)
- [DiskTool.cs:383-421](file://src/SiliconLife.Common/Tools/DiskTool.cs#L383-L421)
- [DiskTool.cs:423-477](file://src/SiliconLife.Common/Tools/DiskTool.cs#L423-L477)
- [DiskTool.cs:522-575](file://src/SiliconLife.Common/Tools/DiskTool.cs#L522-L575)
- [DiskTool.cs:166-180](file://src/SiliconLife.Common/Tools/DiskTool.cs#L166-L180)
- [DiskTool.cs:182-209](file://src/SiliconLife.Common/Tools/DiskTool.cs#L182-L209)
- [DiskTool.cs:211-252](file://src/SiliconLife.Common/Tools/DiskTool.cs#L211-L252)
- [DiskTool.cs:254-296](file://src/SiliconLife.Common/Tools/DiskTool.cs#L254-L296)
- [DiskTool.cs:298-343](file://src/SiliconLife.Common/Tools/DiskTool.cs#L298-L343)
- [DiskTool.cs:345-381](file://src/SiliconLife.Common/Tools/DiskTool.cs#L345-L381)

**Section sources**
- [DiskTool.cs:27-124](file://src/SiliconLife.Common/Tools/DiskTool.cs#L27-L124)
- [DiskTool.cs:126-132](file://src/SiliconLife.Common/Tools/DiskTool.cs#L126-L132)
- [DiskTool.cs:134-144](file://src/SiliconLife.Common/Tools/DiskTool.cs#L134-L144)
- [DiskTool.cs:383-421](file://src/SiliconLife.Common/Tools/DiskTool.cs#L383-L421)
- [DiskTool.cs:423-477](file://src/SiliconLife.Common/Tools/DiskTool.cs#L423-L477)
- [DiskTool.cs:522-575](file://src/SiliconLife.Common/Tools/DiskTool.cs#L522-L575)
- [DiskTool.cs:166-180](file://src/SiliconLife.Common/Tools/DiskTool.cs#L166-L180)
- [DiskTool.cs:182-209](file://src/SiliconLife.Common/Tools/DiskTool.cs#L182-L209)
- [DiskTool.cs:211-252](file://src/SiliconLife.Common/Tools/DiskTool.cs#L211-L252)
- [DiskTool.cs:254-296](file://src/SiliconLife.Common/Tools/DiskTool.cs#L254-L296)
- [DiskTool.cs:298-343](file://src/SiliconLife.Common/Tools/DiskTool.cs#L298-L343)
- [DiskTool.cs:345-381](file://src/SiliconLife.Common/Tools/DiskTool.cs#L345-L381)

### DynamicCompileTool
Purpose: Dynamic code compilation and activation for silicon beings.

Parameters:
- action: "compile" | "save" | "self_replace" | "activate" | "preview_saved" | "clear_saved"
- code: string (for compile/save/self_replace)

Return values:
- Success: Compilation results, activation confirmations
- Failure: Error messages

Usage patterns:
- Validate code without saving
- Compile and save encrypted code
- Self-replace with new code
- Activate saved code
- Preview saved code
- Clear saved code

Security considerations:
- Encryption/decryption for code storage
- Compilation with security scanning
- Memory logging for audit trail

Performance characteristics:
- Code preview truncation for large outputs

```mermaid
flowchart TD
Start(["Execute DynamicCompileTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"compile"| Compile["Compile code<br/>Run security scan"]
Action --> |"save"| Save["Compile code<br/>Encrypt and save"]
Action --> |"self_replace"| SelfReplace["Compile code<br/>Encrypt and replace being"]
Action --> |"activate"| Activate["Load saved code<br/>Compile and replace being"]
Action --> |"preview_saved"| Preview["Load and decrypt saved code"]
Action --> |"clear_saved"| Clear["Delete saved code"]
Compile --> Success["Return compilation result"]
Save --> Success
SelfReplace --> Success
Activate --> Success
Preview --> Success
Clear --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [DynamicCompileTool.cs:66-85](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L85)
- [DynamicCompileTool.cs:87-110](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L87-L110)
- [DynamicCompileTool.cs:112-153](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L112-L153)
- [DynamicCompileTool.cs:155-206](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L155-L206)
- [DynamicCompileTool.cs:208-264](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L208-L264)
- [DynamicCompileTool.cs:266-301](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L266-L301)
- [DynamicCompileTool.cs:303-319](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L303-L319)

**Section sources**
- [DynamicCompileTool.cs:24-64](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L24-L64)
- [DynamicCompileTool.cs:66-85](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L85)
- [DynamicCompileTool.cs:87-110](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L87-L110)
- [DynamicCompileTool.cs:112-153](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L112-L153)
- [DynamicCompileTool.cs:155-206](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L155-L206)
- [DynamicCompileTool.cs:208-264](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L208-L264)
- [DynamicCompileTool.cs:266-301](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L266-L301)
- [DynamicCompileTool.cs:303-319](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L303-L319)

### ExecuteCodeTool
Purpose: C# code execution with security scanning (curator-only).

Parameters:
- action: "run_script"
- code: string (required)
- timeout: integer (seconds, default 30)

Return values:
- Success: Execution output
- Failure: Error messages

Usage patterns:
- Compile and execute C# scripts
- Apply security scanning
- Controlled execution with timeouts

Security considerations:
- Requires SiliconManagerOnly attribute
- Security scanning during compilation
- Timeout protection

Performance characteristics:
- Default 30-second timeout
- Wrapped execution in compiled class

```mermaid
flowchart TD
Start(["Execute ExecuteCodeTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Run["Wrap code in class<br/>Compile with security scan"]
Run --> Compile{"Compilation success?"}
Compile --> |No| Fail["Return compilation errors"]
Compile --> |Yes| Execute["Create instance<br/>Invoke Execute method<br/>Apply timeout"]
Execute --> Success["Return execution output"]
Validate --> |Invalid| Fail
```

**Diagram sources**
- [ExecuteCodeTool.cs:81-95](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L81-L95)
- [ExecuteCodeTool.cs:97-123](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L97-L123)
- [ExecuteCodeTool.cs:125-201](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L125-L201)

**Section sources**
- [ExecuteCodeTool.cs:37-79](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L37-L79)
- [ExecuteCodeTool.cs:81-95](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L81-L95)
- [ExecuteCodeTool.cs:97-123](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L97-L123)
- [ExecuteCodeTool.cs:125-201](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L125-L201)

### HotReloadTool
Purpose: Self-development capability for curators.

Parameters:
- action: "execute" | "build_only"
- project_path: string (default SiliconLife.Fast.csproj)
- source_path: string (default bin/Debug)
- hot_reload_exe: string (default tools/HotReload)
- port: integer (default 8080)
- configuration: "Debug" | "Release" (default "Debug")

Return values:
- Success: Build status and restart instructions
- Failure: Error messages

Usage patterns:
- Full build + hot-reload flow
- Build-only mode

Security considerations:
- External process execution
- Path validation and existence checks
- Graceful restart coordination

Performance characteristics:
- 3-minute build timeout
- Detached process execution

```mermaid
flowchart TD
Start(["Execute HotReloadTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"execute"| Full["Build project<br/>Validate paths<br/>Launch HotReload.exe"]
Action --> |"build_only"| Build["Build project only"]
Full --> Success["Return success with instructions"]
Build --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [HotReloadTool.cs:102-121](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L102-L121)
- [HotReloadTool.cs:123-195](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L123-L195)
- [HotReloadTool.cs:197-252](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L197-L252)

**Section sources**
- [HotReloadTool.cs:42-100](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L42-L100)
- [HotReloadTool.cs:102-121](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L102-L121)
- [HotReloadTool.cs:123-195](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L123-L195)
- [HotReloadTool.cs:197-252](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L197-L252)

### LogTool
Purpose: Historical operation record and conversation logging.

Parameters:
- action: "query_operations" | "query_tool_calls" | "query_conversations" | "export" | "get_system_info"
- since, until: string (ISO timestamps)
- action_filter: string (for query_operations)
- max_count: integer (default 50)
- tool_name: string (for query_tool_calls)
- success_only: boolean (for query_tool_calls)
- other_id, my_id: string (GUIDs for conversations)
- keyword: string (for query_conversations)
- format: "json" | "text" (for export)
- time_range: object (for export)
- include_details: boolean (for get_system_info)

Return values:
- Success: Formatted logs, exports, system info
- Failure: Error messages

Usage patterns:
- Query operation logs with filtering
- Review tool call history
- Search conversations
- Export logs in JSON/text
- Get system information

Security considerations:
- Caller ID filtering
- Optional cross-user queries
- Detailed system info availability

Performance characteristics:
- Result limiting for queries
- Export aggregation across log types

```mermaid
flowchart TD
Start(["Execute LogTool"]) --> Validate["Validate 'action' parameter"]
Validate --> Action{"Action"}
Action --> |"query_operations"| Ops["Query audit logs<br/>Filter by caller/time/action"]
Action --> |"query_tool_calls"| Calls["Read application logs<br/>Filter by tool/message"]
Action --> |"query_conversations"| Conv["Query ChatSystem<br/>Filter by participants/keyword"]
Action --> |"export"| Export["Aggregate logs<br/>Serialize to JSON/text"]
Action --> |"get_system_info"| Info["Gather system IDs/settings<br/>Optionally list all beings"]
Ops --> Success["Return formatted logs"]
Calls --> Success
Conv --> Success
Export --> Success
Info --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [LogTool.cs:122-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L122-L140)
- [LogTool.cs:142-234](file://src/SiliconLife.Common/Tools/LogTool.cs#L142-L234)
- [LogTool.cs:236-298](file://src/SiliconLife.Common/Tools/LogTool.cs#L236-L298)
- [LogTool.cs:300-427](file://src/SiliconLife.Common/Tools/LogTool.cs#L300-L427)
- [LogTool.cs:429-538](file://src/SiliconLife.Common/Tools/LogTool.cs#L429-L538)
- [LogTool.cs:540-599](file://src/SiliconLife.Common/Tools/LogTool.cs#L540-L599)

**Section sources**
- [LogTool.cs:28-120](file://src/SiliconLife.Common/Tools/LogTool.cs#L28-L120)
- [LogTool.cs:122-140](file://src/SiliconLife.Common/Tools/LogTool.cs#L122-L140)
- [LogTool.cs:142-234](file://src/SiliconLife.Common/Tools/LogTool.cs#L142-L234)
- [LogTool.cs:236-298](file://src/SiliconLife.Common/Tools/LogTool.cs#L236-L298)
- [LogTool.cs:300-427](file://src/SiliconLife.Common/Tools/LogTool.cs#L300-L427)
- [LogTool.cs:429-538](file://src/SiliconLife.Common/Tools/LogTool.cs#L429-L538)
- [LogTool.cs:540-599](file://src/SiliconLife.Common/Tools/LogTool.cs#L540-L599)

### NetworkTool
Purpose: HTTP requests to external resources.

Parameters:
- url: string (required)
- method: "GET" | "POST" (default "GET")
- body: string (for POST)
- headers: object (key-value pairs)

Return values:
- Success: Response body
- Failure: Error messages

Usage patterns:
- Fetch web content
- Call REST APIs
- Submit JSON payloads

Security considerations:
- URL scheme validation (http/https)
- Header flattening for execution
- Response truncation for large bodies

Performance characteristics:
- Truncated responses (>5000 chars)
- JSON header support

```mermaid
flowchart TD
Start(["Execute NetworkTool"]) --> Validate["Validate 'url' parameter<br/>Check scheme"]
Validate --> Method{"Method"}
Method --> |"GET"| Get["Execute GET request"]
Method --> |"POST"| Post["Execute POST with body/headers"]
Get --> Success["Return truncated response"]
Post --> Success
Validate --> |Invalid| Fail["Return failure"]
```

**Diagram sources**
- [NetworkTool.cs:75-76](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L75-L76)
- [NetworkTool.cs:84-89](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L84-L89)
- [NetworkTool.cs:91-94](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L91-L94)
- [NetworkTool.cs:107-122](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L107-L122)

**Section sources**
- [NetworkTool.cs:28-73](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L28-L73)
- [NetworkTool.cs:75-76](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L75-L76)
- [NetworkTool.cs:84-89](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L84-L89)
- [NetworkTool.cs:91-94](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L91-L94)
- [NetworkTool.cs:107-122](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L107-L122)

## Dependency Analysis
The tools share common patterns and dependencies:
- ServiceLocator for runtime service resolution
- ToolResult for standardized responses
- JSON Schema for parameter validation
- Localization for user-facing messages

```mermaid
graph TB
SL["ServiceLocator"]
TR["ToolResult"]
JS["JSON Schema"]
LOC["Localization"]
TS["ToolSystem"]
SL --> CT["ChatTool"]
SL --> KT["KnowledgeTool"]
SL --> PT["ProjectTool"]
SL --> TT["TaskTool"]
SL --> MT["MemoryTool"]
SL --> CFT["ConfigTool"]
SL --> ST["SystemTool"]
SL --> CAL["CalendarTool"]
SL --> CUR["CuratorTool"]
SL --> DBT["DatabaseTool"]
SL --> DKT["DiskTool"]
SL --> DCT["DynamicCompileTool"]
SL --> ECT["ExecuteCodeTool"]
SL --> HRT["HotReloadTool"]
SL --> LOG["LogTool"]
SL --> NET["NetworkTool"]
TR --> CT
TR --> KT
TR --> PT
TR --> TT
TR --> MT
TR --> CFT
TR --> ST
TR --> CAL
TR --> CUR
TR --> DBT
TR --> DKT
TR --> DCT
TR --> ECT
TR --> HRT
TR --> LOG
TR --> NET
JS --> CT
JS --> KT
JS --> PT
JS --> TT
JS --> MT
JS --> CFT
JS --> ST
JS --> CAL
JS --> CUR
JS --> DBT
JS --> DKT
JS --> DCT
JS --> ECT
JS --> HRT
JS --> LOG
JS --> NET
LOC --> CT
LOC --> KT
LOC --> PT
LOC --> TT
LOC --> MT
LOC --> CFT
LOC --> ST
LOC --> CAL
LOC --> CUR
LOC --> DBT
LOC --> DKT
LOC --> DCT
LOC --> ECT
LOC --> HRT
LOC --> LOG
LOC --> NET
TS --> CT
TS --> KT
TS --> PT
TS --> TT
TS --> MT
TS --> CFT
TS --> ST
TS --> CAL
TS --> CUR
TS --> DBT
TS --> DKT
TS --> DCT
TS --> ECT
TS --> HRT
TS --> LOG
TS --> NET
```

**Diagram sources**
- [ChatTool.cs:27-41](file://src/SiliconLife.Common/Tools/ChatTool.cs#L27-L41)
- [KnowledgeTool.cs:28-69](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L28-L69)
- [ProjectTool.cs:101-111](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L101-L111)
- [TaskTool.cs:102-106](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L106)
- [MemoryTool.cs:106-110](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L106-L110)
- [ConfigTool.cs:84-86](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L84-L86)
- [SystemTool.cs:79-85](file://src/SiliconLife.Common/Tools/SystemTool.cs#L79-L85)
- [CalendarTool.cs:106-116](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L106-L116)
- [CuratorTool.cs:133-143](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L133-L143)
- [DatabaseTool.cs:129-139](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L129-L139)
- [DiskTool.cs:154-164](file://src/SiliconLife.Common/Tools/DiskTool.cs#L154-L164)
- [DynamicCompileTool.cs:138-144](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L138-L144)
- [ExecuteCodeTool.cs:131-131](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L131-L131)
- [HotReloadTool.cs:130-135](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L130-L135)
- [LogTool.cs:164-175](file://src/SiliconLife.Common/Tools/LogTool.cs#L164-L175)
- [NetworkTool.cs:107-108](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L107-L108)

**Section sources**
- [ChatTool.cs:27-41](file://src/SiliconLife.Common/Tools/ChatTool.cs#L27-L41)
- [KnowledgeTool.cs:28-69](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L28-L69)
- [ProjectTool.cs:101-111](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L101-L111)
- [TaskTool.cs:102-106](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L106)
- [MemoryTool.cs:106-110](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L106-L110)
- [ConfigTool.cs:84-86](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L84-L86)
- [SystemTool.cs:79-85](file://src/SiliconLife.Common/Tools/SystemTool.cs#L79-L85)
- [CalendarTool.cs:106-116](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L106-L116)
- [CuratorTool.cs:133-143](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L133-L143)
- [DatabaseTool.cs:129-139](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L129-L139)
- [DiskTool.cs:154-164](file://src/SiliconLife.Common/Tools/DiskTool.cs#L154-L164)
- [DynamicCompileTool.cs:138-144](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L138-L144)
- [ExecuteCodeTool.cs:131-131](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L131-L131)
- [HotReloadTool.cs:130-135](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L130-L135)
- [LogTool.cs:164-175](file://src/SiliconLife.Common/Tools/LogTool.cs#L164-L175)
- [NetworkTool.cs:107-108](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L107-L108)

## Performance Considerations
- Parameter validation via JSON Schema reduces runtime errors
- Many tools implement result limiting (max_results, max_count) to control output size
- Large file operations are truncated to prevent memory issues
- Network responses are truncated for safety
- CPU/memory sampling uses short windows to minimize overhead
- Disk operations validate file types to avoid heavy binary processing
- Tool execution returns early on validation failures

## Troubleshooting Guide
Common issues and resolutions:
- Missing required parameters: Check JSON Schema requirements
- Invalid GUIDs: Validate format before execution
- Service unavailability: Verify ServiceLocator bindings
- Permission denials: Confirm caller roles (SiliconManagerOnly)
- File operation failures: Check paths and permissions
- Network errors: Validate URLs and connectivity
- Compilation failures: Review error messages from security scanner

**Section sources**
- [ChatTool.cs:79-83](file://src/SiliconLife.Common/Tools/ChatTool.cs#L79-L83)
- [TaskTool.cs:102-106](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L106)
- [DiskTool.cs:362-365](file://src/SiliconLife.Common/Tools/DiskTool.cs#L362-L365)
- [NetworkTool.cs:77-89](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L89)
- [ExecuteCodeTool.cs:133-158](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L133-L158)

## Conclusion
The Silicon Beings ecosystem provides a comprehensive suite of tools covering communication, knowledge management, project orchestration, task automation, persistence, configuration, system introspection, and more. Each tool follows consistent patterns for parameter validation, execution, and result reporting, with built-in security measures and performance considerations. The modular design enables extensibility while maintaining operational safety and auditability.
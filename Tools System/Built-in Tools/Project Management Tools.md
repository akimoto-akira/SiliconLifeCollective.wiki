# Project Management Tools

<cite>
**Referenced Files in This Document**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [WorkNoteTool.cs](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ProjectStatus.cs](file://src/SiliconLife.Collective/ProjectStatus.cs)
- [TaskStatus.cs](file://src/SiliconLife.Collective/TaskStatus.cs)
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
This document describes the project management tools that coordinate silicon being activities and workflows. It covers five tools:
- ProjectTool: project space management (creation, archival, restoration, destruction, listing, retrieval, assignment, removal, updates)
- ProjectTaskTool: lifecycle operations for tasks within project spaces
- WorkNoteTool: personal note-taking and timeline management for silicon beings
- ProjectWorkNoteTool: project-specific note organization and collaboration
- TaskTool: individual task operations for silicon beings

It specifies project context requirements, task state transitions, note formatting standards, workflow patterns, examples, project isolation, permission scoping, collaborative work patterns, and tool coordination with data consistency requirements.

## Project Structure
The tools are implemented as discrete, composable units that rely on shared systems:
- ProjectTool orchestrates project-level operations via IProjectManager
- ProjectTaskTool and TaskTool operate within project and personal contexts respectively
- WorkNoteTool and ProjectWorkNoteTool manage page-based notes with summaries, content, and keywords
- All tools return structured ToolResult responses and use a unified parameter schema

```mermaid
graph TB
subgraph "Tools"
PT["ProjectTool"]
PTT["ProjectTaskTool"]
WT["WorkNoteTool"]
PWT["ProjectWorkNoteTool"]
TT["TaskTool"]
end
subgraph "Systems"
PM["IProjectManager"]
PTS["ProjectTaskSystem"]
TS["TaskSystem"]
WNS["WorkNoteSystem"]
end
SL["ServiceLocator"] --> PM
SL --> PTS
SL --> TS
SL --> WNS
PT --> PM
PTT --> PM
PTT --> PTS
TT --> TS
WT --> WNS
PWT --> PM
PWT --> WNS
```

**Diagram sources**
- [ProjectTool.cs:96-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L96-L144)
- [ProjectTaskTool.cs:111-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L111-L162)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)

**Section sources**
- [ProjectTool.cs:26-91](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L91)
- [ProjectTaskTool.cs:25-106](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L106)
- [WorkNoteTool.cs:24-103](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L103)
- [ProjectWorkNoteTool.cs:24-108](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L24-L108)
- [TaskTool.cs:24-98](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L98)

## Core Components
- ProjectTool: curator-only management of project spaces with create/archive/restore/destroy/list/get/assign/remove/update
- ProjectTaskTool: project-scoped task lifecycle with create/list/get/update/assign/remove_assignee/start/complete/fail/cancel/delete/stats
- WorkNoteTool: personal note pages with create/read/update/delete/list/directory/search
- ProjectWorkNoteTool: project-scoped note pages with create/read/update/delete/list/directory/search
- TaskTool: personal task lifecycle with create/list/get/complete/fail/cancel/delete/update_priority/add_dependency/stats

Key behaviors:
- All tools validate required parameters and return ToolResult.Successful or ToolResult.Failed
- ProjectTool enforces curator-only access
- ProjectTaskTool and ProjectWorkNoteTool require project_id context
- WorkNoteTool and ProjectWorkNoteTool support page_number or note_id resolution
- TaskTool auto-starts pending tasks before terminal state changes

**Section sources**
- [ProjectTool.cs:94-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L94-L144)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)

## Architecture Overview
The tools integrate with shared systems through ServiceLocator and IProjectManager. ProjectTaskTool and ProjectWorkNoteTool resolve per-project subsystems, while TaskTool and WorkNoteTool operate on the silicon being’s own systems.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ProjectTaskTool"
participant PM as "IProjectManager"
participant PTS as "ProjectTaskSystem"
Caller->>Tool : Execute(action="create", project_id=GUID, title="...")
Tool->>PM : GetTaskSystem(projectId)
PM-->>Tool : ProjectTaskSystem
Tool->>PTS : Create(title, description, callerId, priority)
PTS-->>Tool : Task
Tool-->>Caller : ToolResult.Successful
```

**Diagram sources**
- [ProjectTaskTool.cs:127-181](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L127-L181)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)

**Section sources**
- [ProjectTaskTool.cs:127-181](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L127-L181)
- [ProjectWorkNoteTool.cs:137-197](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L137-L197)
- [TaskTool.cs:174-177](file://src/SiliconLife.Common/Tools/TaskTool.cs#L174-L177)
- [WorkNoteTool.cs:179-187](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L179-L187)

## Detailed Component Analysis

### ProjectTool
Purpose:
- Manage project spaces with curator-only access
- Actions: create, archive, restore, destroy, list, get, assign, remove, update

Project context requirements:
- Requires IProjectManager service
- Curator-only: silicon being must be IsCurator

Workflow patterns:
- Validate action and required parameters
- Dispatch to action-specific handler
- Return structured ToolResult

Examples:
- Create a project with name and optional description
- Assign a silicon being to a project
- Archive/restore/destroy a project
- List projects with optional archived inclusion

```mermaid
flowchart TD
Start(["Execute"]) --> ValidateAction["Validate 'action'"]
ValidateAction --> CheckCurator{"Is caller curator?"}
CheckCurator --> |No| Fail["Return failure"]
CheckCurator --> |Yes| SwitchAction{"Switch on action"}
SwitchAction --> Create["Create project"]
SwitchAction --> Archive["Archive project"]
SwitchAction --> Restore["Restore project"]
SwitchAction --> Destroy["Destroy project"]
SwitchAction --> List["List projects"]
SwitchAction --> Get["Get project details"]
SwitchAction --> Assign["Assign being to project"]
SwitchAction --> Remove["Remove being from project"]
SwitchAction --> Update["Update project"]
Create --> Done(["Return result"])
Archive --> Done
Restore --> Done
Destroy --> Done
List --> Done
Get --> Done
Assign --> Done
Remove --> Done
Update --> Done
```

**Diagram sources**
- [ProjectTool.cs:94-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L94-L144)
- [ProjectTool.cs:146-346](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L146-L346)

**Section sources**
- [ProjectTool.cs:26-91](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L91)
- [ProjectTool.cs:94-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L94-L144)
- [ProjectTool.cs:146-346](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L146-L346)

### ProjectTaskTool
Purpose:
- Manage tasks within a project space

Project context requirements:
- Requires project_id
- Resolves ProjectTaskSystem via IProjectManager.GetTaskSystem(projectId)

Task state transitions:
- Pending → Running (start)
- Running → Completed (complete)
- Running → Failed (fail)
- Pending → Cancelled (cancel)
- Any → Deleted (delete)

Examples:
- Create a task with title, description, priority
- Assign a silicon being to a task
- Start a task, then mark complete or fail
- List tasks by status filter

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Running : "start"
Pending --> Cancelled : "cancel"
Running --> Completed : "complete"
Running --> Failed : "fail"
Completed --> [*]
Failed --> [*]
Cancelled --> [*]
Pending --> Deleted : "delete"
Running --> Deleted : "delete"
```

**Diagram sources**
- [ProjectTaskTool.cs:324-384](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L324-L384)
- [TaskStatus.cs](file://src/SiliconLife.Collective/TaskStatus.cs)

**Section sources**
- [ProjectTaskTool.cs:25-106](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L106)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [ProjectTaskTool.cs:164-416](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L164-L416)

### WorkNoteTool
Purpose:
- Personal note-taking for silicon beings
- Page-based notes with summaries, content, and keywords

Note formatting standards:
- summary: brief description ≤100 characters
- content: supports text, lists, tables, code blocks
- keywords: comma-separated for search/indexing

Examples:
- Create a note with summary and content
- Update content and/or summary/keywords
- Search by keyword with optional max_results
- Generate directory overview

```mermaid
flowchart TD
Start(["Execute"]) --> ValidateAction["Validate 'action'"]
ValidateAction --> ResolveBeing["Resolve silicon being"]
ResolveBeing --> SwitchAction{"Switch on action"}
SwitchAction --> Create["Create note"]
SwitchAction --> Read["Read note by page_number or note_id"]
SwitchAction --> Update["Update note"]
SwitchAction --> Delete["Delete note by page_number or note_id"]
SwitchAction --> List["List notes"]
SwitchAction --> Directory["Generate directory"]
SwitchAction --> Search["Search by keyword"]
Create --> Done(["Return result"])
Read --> Done
Update --> Done
Delete --> Done
List --> Done
Directory --> Done
Search --> Done
```

**Diagram sources**
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [WorkNoteTool.cs:151-373](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L151-L373)

**Section sources**
- [WorkNoteTool.cs:24-103](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L24-L103)
- [WorkNoteTool.cs:106-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L106-L149)
- [WorkNoteTool.cs:151-373](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L151-L373)

### ProjectWorkNoteTool
Purpose:
- Project-scoped note organization and collaboration

Project context requirements:
- Requires project_id
- Resolves WorkNoteSystem via IProjectManager.GetWorkNoteSystem(projectId)

Examples:
- Create project note with summary and content
- Read/update/delete by page_number or note_id
- List and search within project context
- Generate project directory

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ProjectWorkNoteTool"
participant PM as "IProjectManager"
participant WNS as "WorkNoteSystem"
Caller->>Tool : Execute(action="create", project_id=GUID, summary, content)
Tool->>PM : GetWorkNoteSystem(projectId)
PM-->>Tool : WorkNoteSystem
Tool->>WNS : CreateNote(summary, content, keywords, authorGuid)
WNS-->>Tool : WorkNoteEntry
Tool-->>Caller : ToolResult.Successful
```

**Diagram sources**
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)
- [ProjectWorkNoteTool.cs:161-197](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L161-L197)

**Section sources**
- [ProjectWorkNoteTool.cs:24-108](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L24-L108)
- [ProjectWorkNoteTool.cs:111-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L111-L159)
- [ProjectWorkNoteTool.cs:161-378](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L161-L378)

### TaskTool
Purpose:
- Individual task operations for silicon beings

Task state transitions:
- Pending → Running (auto-start when completing/failing)
- Pending → Cancelled (only pending tasks)
- Any → Deleted (non-terminal constraint)

Examples:
- Create task with title, description, priority
- Update priority and add dependencies (with cycle detection)
- Complete/fail/cancel/delete tasks
- Get task details and statistics

```mermaid
flowchart TD
Start(["Execute"]) --> ValidateAction["Validate 'action'"]
ValidateAction --> ResolveBeing["Resolve silicon being"]
ResolveBeing --> SwitchAction{"Switch on action"}
SwitchAction --> Create["Create task"]
SwitchAction --> List["List tasks (filter by status)"]
SwitchAction --> Get["Get task details"]
SwitchAction --> Complete["Complete task (auto-start if pending)"]
SwitchAction --> Fail["Fail task (auto-start if pending)"]
SwitchAction --> Cancel["Cancel task (only pending)"]
SwitchAction --> Delete["Delete task"]
SwitchAction --> UpdatePriority["Update priority"]
SwitchAction --> AddDependency["Add dependency (cycle check)"]
SwitchAction --> Stats["Get statistics"]
Create --> Done(["Return result"])
List --> Done
Get --> Done
Complete --> Done
Fail --> Done
Cancel --> Done
Delete --> Done
UpdatePriority --> Done
AddDependency --> Done
Stats --> Done
```

**Diagram sources**
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [TaskTool.cs:159-421](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L421)

**Section sources**
- [TaskTool.cs:24-98](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L98)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [TaskTool.cs:159-421](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L421)

## Dependency Analysis
- ProjectTool depends on IProjectManager and silicon being identity checks
- ProjectTaskTool depends on IProjectManager.GetTaskSystem and ProjectTaskSystem
- WorkNoteTool depends on silicon being WorkNoteSystem
- ProjectWorkNoteTool depends on IProjectManager.GetWorkNoteSystem and WorkNoteSystem
- TaskTool depends on silicon being TaskSystem
- All tools return ToolResult and use ToolResult.Successful/Failure semantics

```mermaid
classDiagram
class ProjectTool {
+Execute(callerId, params) ToolResult
}
class ProjectTaskTool {
+Execute(callerId, params) ToolResult
}
class WorkNoteTool {
+Execute(callerId, params) ToolResult
}
class ProjectWorkNoteTool {
+Execute(callerId, params) ToolResult
}
class TaskTool {
+Execute(callerId, params) ToolResult
}
class IProjectManager
class ProjectTaskSystem
class TaskSystem
class WorkNoteSystem
ProjectTool --> IProjectManager : "uses"
ProjectTaskTool --> IProjectManager : "uses"
ProjectTaskTool --> ProjectTaskSystem : "uses"
TaskTool --> TaskSystem : "uses"
WorkNoteTool --> WorkNoteSystem : "uses"
ProjectWorkNoteTool --> IProjectManager : "uses"
ProjectWorkNoteTool --> WorkNoteSystem : "uses"
```

**Diagram sources**
- [ProjectTool.cs:96-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L96-L144)
- [ProjectTaskTool.cs:127-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L127-L162)
- [TaskTool.cs:102-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L136)
- [WorkNoteTool.cs:128-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L128-L149)
- [ProjectWorkNoteTool.cs:137-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L137-L159)

**Section sources**
- [ProjectTool.cs:96-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L96-L144)
- [ProjectTaskTool.cs:127-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L127-L162)
- [TaskTool.cs:102-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L136)
- [WorkNoteTool.cs:128-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L128-L149)
- [ProjectWorkNoteTool.cs:137-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L137-L159)

## Performance Considerations
- Parameter validation short-circuits early to avoid unnecessary system calls
- Listing operations limit visible items (e.g., take 20) to keep responses concise
- Search operations accept max_results to bound workload
- Task statistics provide quick insights without full enumeration

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid parameters: All tools validate required fields and return descriptive failures
- Not initialized systems: Tools check for IProjectManager availability and per-user system initialization
- Permission errors: ProjectTool enforces curator-only access
- Invalid GUIDs: Tools parse GUIDs and return failures for malformed inputs
- State transitions: TaskTool prevents invalid transitions (e.g., cancelling non-pending tasks)

**Section sources**
- [ProjectTool.cs:96-144](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L96-L144)
- [ProjectTaskTool.cs:127-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L127-L162)
- [TaskTool.cs:102-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L102-L136)
- [WorkNoteTool.cs:128-149](file://src/SiliconLife.Common/Tools/WorkNoteTool.cs#L128-L149)
- [ProjectWorkNoteTool.cs:137-159](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs#L137-L159)

## Conclusion
These tools provide a cohesive framework for managing silicon being projects, tasks, and notes. They enforce project isolation via per-project systems, scope permissions appropriately (curator-only for project management), and enable collaborative workflows through shared note systems. Tool coordination relies on consistent parameter schemas, structured results, and shared system abstractions to maintain data consistency across operations.
# Workflow and Task Tools

<cite>
**Referenced Files in This Document**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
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
This document explains the workflow and project management tools that enable task scheduling, timed operations, and project orchestration across silicon beings. It covers:
- Task lifecycle management via TaskTool and TaskSystem
- Timer configurations and calendar-based scheduling via TimerTool and TimerSystem
- Project structures and role-based access via ProjectTool and IProjectManager
- Specialized project tools for tasks, work notes, and curator workflows
- Permission models, scheduling algorithms, and integration with the workflow engine

The goal is to provide both a high-level understanding and code-level insights for integrating these tools into automated workflows.

## Project Structure
The tools are implemented as pluggable components implementing a common tool interface. Each tool exposes actions and parameter schemas consumed by the AI runtime. Underlying systems (task and timer) manage state, persistence, and scheduling logic. Projects encapsulate collaboration boundaries and integrate with workflow templates.

```mermaid
graph TB
subgraph "Tools"
TT["TaskTool"]
TM["TimerTool"]
PT["ProjectTool"]
PTT["ProjectTaskTool"]
PWN["ProjectWorkNoteTool"]
PWT["ProjectWorkTool"]
end
subgraph "Core Systems"
TS["TaskSystem"]
TMS["TimerSystem"]
PM["IProjectManager"]
WF["WorkflowEngine"]
end
IT["ITool Interface"]
TT --> TS
TM --> TMS
PT --> PM
PTT --> PM
PWN --> PM
PWT --> PM
PT --> WF
TT -.implements.-> IT
TM -.implements.-> IT
PT -.implements.-> IT
PTT -.implements.-> IT
PWN -.implements.-> IT
PWT -.implements.-> IT
```

**Diagram sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)

**Section sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)

## Core Components
- Tool abstraction: All tools implement a common interface defining name, description, display name localization, JSON Schema parameters, and execution entry point.
- Task system: Provides task creation, querying, dependency checks, priority ordering, review states, and statistics.
- Timer system: Supports one-shot and recurring timers using calendar-based scheduling, pause/resume/cancel, and tick-driven triggering.
- Project manager: Manages project spaces, membership, roles, and provides per-project task and work note systems.
- Workflow engine: Manages templates and instances, enforces role constraints, and drives state transitions on a periodic tick.

Key responsibilities:
- Tools translate user/AI intent into system calls with validated parameters.
- Systems enforce business rules (e.g., terminal states, circular dependencies).
- Projects isolate data and scope permissions.
- Workflows coordinate multi-step processes with declarative roles and transitions.

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

## Architecture Overview
The architecture separates concerns between user-facing tools and backend systems:
- Tools validate inputs and delegate to systems or managers.
- Systems encapsulate domain logic and persistence.
- Projects act as containers for scoped resources and roles.
- The workflow engine orchestrates long-running processes with role-aware transitions.

```mermaid
sequenceDiagram
participant Caller as "Caller (Guid)"
participant Tool as "ITool implementation"
participant System as "TaskSystem / TimerSystem"
participant PM as "IProjectManager"
participant WF as "WorkflowEngine"
Caller->>Tool : Execute(action, params)
Tool->>Tool : Validate parameters
alt Task operations
Tool->>System : Create/List/Start/Complete/Fail/Cancel/Delete/UpdatePriority/AddDependency/SubmitForReview/Stats
System-->>Tool : Result
else Timer operations
Tool->>System : CreateOneShot/CreateRecurring/List/Get/Pause/Resume/Cancel/Delete/Stats/Tick
System-->>Tool : Result
else Project operations
Tool->>PM : Create/Archive/Restore/Destroy/List/Get/Assign/Remove/Update/RoleOps
PM-->>Tool : Result
Tool->>WF : ListTemplates/GetTemplate (optional)
WF-->>Tool : Templates
end
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

## Detailed Component Analysis

### TaskTool and TaskSystem
TaskTool exposes actions to create, list, get, complete, fail, cancel, delete, update priority, add dependency, submit for review, and get stats. It integrates with TaskSystem which manages task items, statuses, dependencies, and statistics.

Key behaviors:
- Terminal state protection prevents re-completing or re-failing completed/failed/cancelled tasks.
- Auto-start pending tasks before completing/failing when appropriate.
- Circular dependency detection before adding dependencies.
- Review flow supports submitting running tasks for review.

```mermaid
classDiagram
class TaskTool {
+Name : string
+Description : string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class TaskSystem {
+Create(title, description, priority, dependencies, assigneeGuid, executorGuid) TaskItem
+Get(taskId) TaskItem?
+GetAll(status?) TaskItem[]
+Start(taskId) bool
+Complete(taskId) void
+Fail(taskId, error) void
+Cancel(taskId) void
+Delete(taskId) bool
+UpdatePriority(taskId, newPriority) bool
+AddDependency(taskId, dependencyId) bool
+HasCircularDependency(taskId, newDependencyId) bool
+SubmitForReview(taskId) bool
+GetStatistics() TaskStatistics
}
class TaskItem {
+Id : Guid
+Title : string
+Status : TaskStatus
+Priority : int
+Dependencies : Guid[]
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
+SubmitForReview() void
}
TaskTool --> TaskSystem : "uses"
TaskSystem --> TaskItem : "manages"
```

**Diagram sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)

```mermaid
flowchart TD
Start([Action Entry]) --> Validate["Validate action and parameters"]
Validate --> Action{"Action?"}
Action --> |create| Create["Create task with title/description/priority"]
Action --> |list| List["List tasks filtered by status"]
Action --> |get| Get["Get task by ID"]
Action --> |complete| Complete["Check terminal state<br/>Auto-start if pending<br/>Mark completed"]
Action --> |fail| Fail["Check terminal state<br/>Auto-start if pending<br/>Mark failed with error"]
Action --> |cancel| Cancel["Only pending allowed<br/>Mark cancelled"]
Action --> |delete| Delete["Delete if not running"]
Action --> |update_priority| UpdatePri["Update priority if pending"]
Action --> |add_dependency| AddDep["Detect circular dependency<br/>Add dependency if valid"]
Action --> |submit_for_review| Submit["Only running allowed<br/>Submit for review"]
Action --> |stats| Stats["Aggregate counts by status"]
Create --> End([Return result])
List --> End
Get --> End
Complete --> End
Fail --> End
Cancel --> End
Delete --> End
UpdatePri --> End
AddDep --> End
Submit --> End
Stats --> End
```

**Diagram sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)

**Section sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)

### TimerTool and TimerSystem
TimerTool supports creating one-shot and recurring timers, listing/getting details, pausing/resuming/cancelling/deleting, getting statistics, and ticking to trigger timers. TimerSystem uses calendar-based scheduling to compute next occurrences and handles overlap policies and execution cycles.

Key behaviors:
- Calendar conditions define triggers (e.g., gregorian hour/day/month, interval minutes/hours/days).
- Recurring timers advance TriggerTime after each trigger via resolver.
- Pause/Resume may recalculate next occurrence for overdue recurring timers.
- Tick returns triggered timers; one-shot timers transition to triggered state.

```mermaid
classDiagram
class TimerTool {
+Name : string
+Description : string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class TimerSystem {
+CreateOneShot(name, calendarId, componentConditions, metadata) TimerItem?
+CreateRecurring(name, calendarId, componentConditions, metadata) TimerItem?
+Get(timerId) TimerItem?
+GetAll(status?) TimerItem[]
+Pause(timerId) void
+Resume(timerId) void
+Cancel(timerId) void
+Reset(timerId) void
+Tick() TimerItem[]
+GetStatistics() TimerStatistics
}
class TimerItem {
+Id : Guid
+Name : string
+Type : TimerType
+Status : TimerStatus
+TriggerTime : DateTime
+CalendarId : string
+CalendarConditions : Dictionary~string,int~
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+GetTimeUntilNextTrigger() TimeSpan?
}
TimerTool --> TimerSystem : "uses"
TimerSystem --> TimerItem : "manages"
```

**Diagram sources**
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

```mermaid
flowchart TD
Start([Action Entry]) --> Validate["Validate action and parameters"]
Validate --> Action{"Action?"}
Action --> |create_once| OneShot["Resolve next trigger via calendar resolver<br/>Create one-shot timer"]
Action --> |create_recurring| Recurring["Resolve next trigger via calendar resolver<br/>Create recurring timer"]
Action --> |list| List["List timers filtered by status"]
Action --> |get| Get["Get timer by ID"]
Action --> |pause| Pause["Set paused if active"]
Action --> |resume| Resume["Set active; recalc next if overdue"]
Action --> |cancel| Cancel["Set cancelled"]
Action --> |delete| Delete["Delete timer"]
Action --> |stats| Stats["Aggregate counts and next trigger"]
Action --> |tick| Tick["Find pending timers<br/>Trigger and update state"]
OneShot --> End([Return result])
Recurring --> End
List --> End
Get --> End
Pause --> End
Resume --> End
Cancel --> End
Delete --> End
Stats --> End
Tick --> End
```

**Diagram sources**
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

**Section sources**
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

### ProjectTool and Project Management
ProjectTool enables curators to create, archive, restore, destroy, list, get, assign/remove beings, update metadata, list workflow templates, and manage role assignments. It integrates with IProjectManager and optionally the WorkflowEngine to enumerate available templates.

Key behaviors:
- Curator-only access enforced at tool level.
- Role assignment auto-assigns being to project if missing.
- Slim project representation avoids large payloads.
- Lists roles with template-defined min/max and status text.

```mermaid
classDiagram
class ProjectTool {
+Name : string
+Description : string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class IProjectManager {
<<interface>>
+CreateProject(name, description, createdBy, workflowTemplateName) ProjectSpace
+ArchiveProject(projectId) bool
+RestoreProject(projectId) bool
+DestroyProject(projectId) bool
+GetProject(projectId) ProjectSpace?
+ListProjects(includeArchived) ProjectSpace[]
+AssignBeing(projectId, beingId) bool
+RemoveBeing(projectId, beingId) bool
+IsBeingAssigned(projectId, beingId) bool
+UpdateProject(projectId, name?, description?) ProjectSpace?
+GetWorkNoteSystem(projectId) WorkNoteSystem?
+GetTaskSystem(projectId) ProjectTaskSystem?
+AssignRole(projectId, roleName, beingId) bool
+RemoveRole(projectId, roleName, beingId) bool
+GetWorkflowEngine() WorkflowEngine?
}
class WorkflowEngine {
+RegisterTemplate(template) void
+GetTemplate(templateName) WorkflowTemplate?
+GetAllTemplates() WorkflowTemplate[]
}
ProjectTool --> IProjectManager : "uses"
ProjectTool --> WorkflowEngine : "lists templates"
```

**Diagram sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

**Section sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

### ProjectTaskTool
ProjectTaskTool manages tasks within a specific project space. It requires a project_id and supports CRUD-like operations, assignment, start/complete/fail/cancel/delete, and statistics.

Key behaviors:
- Requires project context for all actions.
- Supports optional reviewer and executor fields during creation.
- Enforces status transitions through underlying ProjectTaskSystem.

```mermaid
sequenceDiagram
participant Caller as "Caller (Guid)"
participant Tool as "ProjectTaskTool"
participant PM as "IProjectManager"
participant PTS as "ProjectTaskSystem"
Caller->>Tool : Execute(action, project_id, ...)
Tool->>PM : GetTaskSystem(project_id)
PM-->>Tool : PTS
Tool->>PTS : Create/List/Get/Update/Assign/Start/Complete/Fail/Cancel/Delete/Stats
PTS-->>Tool : Result
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

**Section sources**
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

### ProjectWorkNoteTool
ProjectWorkNoteTool manages page-based work notes within projects. It supports create/read/update/delete/list/directory/search with keyword indexing.

Key behaviors:
- Page numbers and unique note IDs supported for read/delete.
- Directory generation provides an overview of all pages.
- Search supports max_results limiting.

```mermaid
sequenceDiagram
participant Caller as "Caller (Guid)"
participant Tool as "ProjectWorkNoteTool"
participant PM as "IProjectManager"
participant WNS as "WorkNoteSystem"
Caller->>Tool : Execute(action, project_id, ...)
Tool->>PM : GetWorkNoteSystem(project_id)
PM-->>Tool : WNS
Tool->>WNS : Create/Read/Update/Delete/List/Directory/Search
WNS-->>Tool : Result
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

**Section sources**
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

### ProjectWorkTool
ProjectWorkTool provides curator-only project work actions: create-task, assign-task, chat, broadcast, complete, and status. It validates creator-only access and integrates with project chat/broadcast channels.

Key behaviors:
- Creator-only enforcement for project work actions.
- Completing a project requires all tasks to be completed or cancelled.
- Chat and broadcast use project-scoped channels.

```mermaid
sequenceDiagram
participant Caller as "Curator (Guid)"
participant Tool as "ProjectWorkTool"
participant PM as "IProjectManager"
participant Chat as "ChatSystem"
Caller->>Tool : Execute(action, project_id, ...)
Tool->>PM : GetProject(project_id)
PM-->>Tool : ProjectSpace
Tool->>Tool : Verify creator == caller
alt create-task/assign-task
Tool->>PM : GetTaskSystem(project_id)
PM-->>Tool : ProjectTaskSystem
Tool->>ProjectTaskSystem : Create/Assign
else chat/broadcast
Tool->>Chat : AddMessage/Broadcast(channel, content)
else complete
Tool->>PM : ArchiveProject(project_id)
else status
Tool->>PM : GetProject(project_id)
end
Tool-->>Caller : ToolResult
```

**Diagram sources**
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

**Section sources**
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

### Permission Models
- Curator-only tools: ProjectTool and ProjectWorkTool require curator privileges or creator identity.
- Role-based workflow transitions: WorkflowEngine enforces required roles per transition and broadcasts notifications when roles are insufficient.
- Project membership: Being must be assigned to a project before role assignment; ProjectTool can auto-assign when assigning roles.

Integration points:
- ProjectTool lists available workflow templates via WorkflowEngine.
- WorkflowEngine reads project role assignments and sends localized notifications via ChatSystem.

**Section sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

### Scheduling Algorithms
- Task scheduling: Tasks are prioritized by numeric priority (lower = higher), with dependency resolution ensuring prerequisites are completed before running.
- Timer scheduling: Calendar-based resolvers compute next occurrences based on component conditions; recurring timers advance TriggerTime after each trigger; pause/resume recalculates next time if overdue.

Operational implications:
- Use dependency graphs carefully to avoid deadlocks; circular dependency checks prevent invalid configurations.
- Prefer interval timers for simple periodicity; use calendar-specific timers for culturally aware schedules.

**Section sources**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

### Integration Examples with Workflow Engine
- Listing templates: ProjectTool lists available workflow templates to inform project creation choices.
- Creating workflow instances: WorkflowEngine creates instances tied to projects and validates role pools non-blockingly.
- Transition enforcement: WorkflowEngine checks required roles per transition and blocks progress until roles are satisfied, notifying via broadcast.

```mermaid
sequenceDiagram
participant Curator as "Curator"
participant PT as "ProjectTool"
participant PM as "IProjectManager"
participant WF as "WorkflowEngine"
Curator->>PT : list-workflow-templates
PT->>WF : GetAllTemplates()
WF-->>PT : Templates
PT-->>Curator : Template list
Curator->>PT : create (with workflow_template)
PT->>PM : CreateProject(..., workflow_template)
PM-->>PT : ProjectSpace
PT-->>Curator : Project created with template
```

**Diagram sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

**Section sources**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)

## Dependency Analysis
High-level dependencies among core components:
- Tools depend on systems and managers for domain operations.
- Systems encapsulate state and persistence.
- Projects provide scoping and role management.
- Workflow engine coordinates cross-cutting process logic.

```mermaid
graph TB
TT["TaskTool"] --> TS["TaskSystem"]
TM["TimerTool"] --> TMS["TimerSystem"]
PT["ProjectTool"] --> PM["IProjectManager"]
PTT["ProjectTaskTool"] --> PM
PWN["ProjectWorkNoteTool"] --> PM
PWT["ProjectWorkTool"] --> PM
PT --> WF["WorkflowEngine"]
```

**Diagram sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

**Section sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectWorkNoteTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkNoteTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

## Performance Considerations
- Task queries: Filtering by status and limiting results improves responsiveness; rely on built-in statistics for summaries.
- Timer tick frequency: Tune tick intervals to balance promptness and overhead; recurring timers should avoid overly frequent triggers.
- Project operations: Use slim representations for large payloads; persist only modified entities where possible.
- Workflow transitions: Batch processing per tick reduces contention; ensure role checks are efficient and notifications throttled.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing action parameter: Ensure the action field is present and valid for the tool.
- Invalid IDs: Verify GUID formats for task_id, timer_id, project_id, and being_id.
- Terminal state errors: Cannot complete/fail/cancel tasks already in terminal states; check current status first.
- Circular dependencies: Adding a dependency would create a cycle; restructure task graph accordingly.
- Project permission denied: Only curators or creators can perform restricted actions; confirm caller identity.
- Workflow role insufficiency: Assign required roles to the project; monitor broadcasts for missing roles.

**Section sources**
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)

## Conclusion
The workflow and task tools provide a cohesive framework for managing tasks, timers, and projects with robust permission and role controls. By leveraging calendar-based scheduling, dependency-aware task planning, and workflow-driven orchestration, teams can automate complex processes while maintaining clear governance and visibility.

[No sources needed since this section summarizes without analyzing specific files]
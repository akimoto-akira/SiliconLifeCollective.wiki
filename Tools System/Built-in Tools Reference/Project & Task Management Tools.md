# Project & Task Management Tools

<cite>
**Referenced Files in This Document**
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [ProjectManager.cs](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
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
This document provides comprehensive documentation for the project and task management tools within the Silicon Life Collective platform. It covers:
- ProjectTool for project lifecycle management (creation, archiving, restoration, destruction, listing, assignment, updates)
- TaskTool for automated task execution and management for individual silicon beings
- ProjectTaskTool for managing tasks within project spaces and coordinating team workflows
- Integration with the silicon beings workflow engine for state-driven orchestration
- Permissions, task prioritization, and progress tracking mechanisms

The goal is to enable both developers and operators to understand how to set up projects, schedule and automate tasks, manage dependencies, and orchestrate workflows across silicon beings.

## Project Structure
The project management tools are implemented as pluggable tools integrated into the silicon beings runtime. The core components are organized as follows:
- Tools: ProjectTool, TaskTool, ProjectTaskTool implement the ITool interface and expose command-line-like APIs
- Systems: TaskSystem (per-being) and ProjectTaskSystem (per-project) encapsulate task state machines and persistence
- Managers: IProjectManager and ProjectManager coordinate project lifecycle and provide access to systems
- Workflow Engine: WorkflowEngine orchestrates state transitions for project workflows
- Runtime: MainLoop coordinates periodic ticks and system maintenance

```mermaid
graph TB
subgraph "Tools Layer"
PT["ProjectTool"]
TT["TaskTool"]
PTT["ProjectTaskTool"]
end
subgraph "Systems Layer"
TS["TaskSystem (Per-Being)"]
PTS["ProjectTaskSystem (Per-Project)"]
WFE["WorkflowEngine"]
end
subgraph "Managers Layer"
IPM["IProjectManager"]
PM["ProjectManager"]
end
subgraph "Runtime Layer"
ML["MainLoop"]
SB["SiliconBeingBase"]
end
PT --> PM
TT --> SB
PTT --> PM
PM --> PTS
PM --> WFE
TS --> SB
PTS --> PM
WFE --> PM
ML --> PM
ML --> TS
ML --> PTS
```

**Diagram sources**
- [ProjectTool.cs:26-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L150)
- [TaskTool.cs:24-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L136)
- [ProjectTaskTool.cs:25-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L162)
- [TaskSystem.cs:252-309](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L309)
- [ProjectTaskSystem.cs:20-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L64)
- [IProjectManager.cs:21-134](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L134)
- [ProjectManager.cs:23-49](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L49)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

**Section sources**
- [ProjectTool.cs:26-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L150)
- [TaskTool.cs:24-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L136)
- [ProjectTaskTool.cs:25-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L162)
- [TaskSystem.cs:252-309](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L309)
- [ProjectTaskSystem.cs:20-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L64)
- [IProjectManager.cs:21-134](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L134)
- [ProjectManager.cs:23-49](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L49)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

## Core Components
This section introduces the primary components and their responsibilities.

- ProjectTool: Curator-only tool for managing project spaces, including lifecycle operations and assignments
- TaskTool: Individual silicon being tool for creating, listing, updating, and executing tasks with dependencies and priorities
- ProjectTaskTool: Project-scoped tool for managing tasks within a project, including assignees and status transitions
- TaskSystem: Per-being task state machine with dependency resolution, priority ordering, and persistence
- ProjectTaskSystem: Per-project task state machine with assignees, executors, reviewers, and persistence
- IProjectManager/ProjectManager: Project lifecycle manager with storage-backed persistence and system accessors
- WorkflowEngine: State-driven workflow engine that orchestrates project workflows via templates and transitions

**Section sources**
- [ProjectTool.cs:26-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L150)
- [TaskTool.cs:24-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L136)
- [ProjectTaskTool.cs:25-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L162)
- [TaskSystem.cs:252-309](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L309)
- [ProjectTaskSystem.cs:20-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L64)
- [IProjectManager.cs:21-134](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L134)
- [ProjectManager.cs:23-49](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L49)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)

## Architecture Overview
The architecture integrates tools, systems, managers, and the workflow engine around a central runtime loop. The MainLoop coordinates periodic ticks, invoking managers and systems to maintain state and drive progress.

```mermaid
sequenceDiagram
participant Operator as "Operator"
participant PT as "ProjectTool"
participant PM as "ProjectManager"
participant PTS as "ProjectTaskSystem"
participant TT as "TaskTool"
participant TS as "TaskSystem"
participant PTT as "ProjectTaskTool"
participant WFE as "WorkflowEngine"
participant ML as "MainLoop"
Operator->>PT : "Create project"
PT->>PM : "CreateProject(name, description, createdBy)"
PM-->>PT : "ProjectSpace"
PT-->>Operator : "Success response"
Operator->>TT : "Create task"
TT->>TS : "Create(title, description, priority)"
TS-->>TT : "TaskItem"
TT-->>Operator : "Success response"
Operator->>PTT : "Create project task"
PTT->>PTS : "Create(title, description, assignee, executors)"
PTS-->>PTT : "TaskItem"
PTT-->>Operator : "Success response"
ML->>WFE : "TickAsync()"
WFE->>WFE : "TryTransitionAsync(instance)"
WFE-->>ML : "Transition complete"
```

**Diagram sources**
- [ProjectTool.cs:152-189](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L152-L189)
- [TaskTool.cs:159-177](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L177)
- [ProjectTaskTool.cs:164-181](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L164-L181)
- [WorkflowEngine.cs:168-250](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L168-L250)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)

## Detailed Component Analysis

### ProjectTool: Project Lifecycle Management
ProjectTool provides curator-only capabilities to manage project spaces:
- Actions: create, archive, restore, destroy, list, get, assign, remove, update, list-workflow-templates
- Validation: requires curator privileges and proper parameters
- Integration: delegates to IProjectManager for persistence and system access

```mermaid
classDiagram
class ProjectTool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-ExecuteCreate(pm, being, parameters) ToolResult
-ExecuteArchive(pm, parameters) ToolResult
-ExecuteRestore(pm, parameters) ToolResult
-ExecuteDestroy(pm, parameters) ToolResult
-ExecuteList(pm, parameters) ToolResult
-ExecuteGet(pm, parameters) ToolResult
-ExecuteAssign(pm, parameters) ToolResult
-ExecuteRemove(pm, parameters) ToolResult
-ExecuteUpdate(pm, parameters) ToolResult
-ExecuteListWorkflowTemplates() ToolResult
}
class IProjectManager {
+CreateProject(name, description, createdBy, workflowTemplateName) ProjectSpace
+ArchiveProject(projectId) bool
+RestoreProject(projectId) bool
+DestroyProject(projectId) bool
+ListProjects(includeArchived) ProjectSpace[]
+GetProject(projectId) ProjectSpace
+AssignBeing(projectId, beingId) bool
+RemoveBeing(projectId, beingId) bool
+UpdateProject(projectId, name, description) ProjectSpace
+GetTaskSystem(projectId) ProjectTaskSystem
+GetWorkflowEngine() WorkflowEngine
}
ProjectTool --> IProjectManager : "delegates"
```

**Diagram sources**
- [ProjectTool.cs:26-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L398)
- [IProjectManager.cs:21-134](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L134)

Key behaviors:
- Parameter validation and action routing
- Curator-only enforcement
- Project creation with auto-generated identifiers and optional workflow template association
- Assignment and removal of silicon beings to/from projects
- Listing projects with optional inclusion of archived ones
- Retrieving project details and statistics

**Section sources**
- [ProjectTool.cs:26-398](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L26-L398)
- [IProjectManager.cs:21-134](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L134)

### TaskTool: Automated Task Execution for Silicon Beings
TaskTool manages tasks for individual silicon beings:
- Actions: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats
- Priority-based scheduling: lower numbers indicate higher priority
- Dependency management: prevents circular dependencies and enforces completion order
- Terminal state protection: prevents changing completed, failed, or cancelled tasks

```mermaid
classDiagram
class TaskTool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-GetSiliconBeing(callerId) SiliconBeingBase
-ExecuteCreate(being, parameters) ToolResult
-ExecuteList(being, parameters) ToolResult
-ExecuteGet(being, parameters) ToolResult
-ExecuteComplete(being, parameters) ToolResult
-ExecuteFail(being, parameters) ToolResult
-ExecuteCancel(being, parameters) ToolResult
-ExecuteDelete(being, parameters) ToolResult
-ExecuteUpdatePriority(being, parameters) ToolResult
-ExecuteAddDependency(being, parameters) ToolResult
-ExecuteStats(being, parameters) ToolResult
}
class TaskSystem {
+Create(title, description, priority, dependencies) TaskItem
+Get(taskId) TaskItem
+GetAll(status) TaskItem[]
+GetPending() TaskItem[]
+GetRunnableTasks(beingGuid) TaskItem[]
+TryStartNext(beingGuid, out task) bool
+Start(taskId) bool
+Complete(taskId) void
+Fail(taskId, error) void
+Cancel(taskId) void
+UpdatePriority(taskId, priority) bool
+AddDependency(taskId, dependencyId) bool
+RemoveDependency(taskId, dependencyId) void
+Delete(taskId) bool
+Clear(status) void
+GetStatistics() TaskStatistics
+GetDependents(taskId) TaskItem[]
+HasCircularDependency(taskId, newDependencyId) bool
}
class TaskItem {
+Guid Id
+string Title
+string Description
+TaskStatus Status
+int Priority
+DateTime CreatedAt
+DateTime? StartedAt
+DateTime? CompletedAt
+Guid[] Dependencies
+string? ErrorMessage
+Dictionary~string,string~ Metadata
+Guid? ProjectId
+Guid AssigneeGuid
+Guid[] ExecutorGuids
+Guid[] ReviewerGuids
+Guid CreatedByGuid
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
}
TaskTool --> TaskSystem : "uses"
TaskSystem --> TaskItem : "manages"
```

**Diagram sources**
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [TaskSystem.cs:252-731](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L731)

Operational flow for task completion:
```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TT as "TaskTool"
participant TS as "TaskSystem"
participant SB as "SiliconBeingBase"
Caller->>TT : "complete(task_id)"
TT->>TS : "Get(taskId)"
TS-->>TT : "TaskItem"
TT->>TS : "Start(taskId) if pending"
TT->>TS : "Complete(taskId)"
TS-->>TT : "Success"
TT-->>Caller : "Task completed"
```

**Diagram sources**
- [TaskTool.cs:247-278](file://src/SiliconLife.Common/Tools/TaskTool.cs#L247-L278)
- [TaskSystem.cs:478-511](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L478-L511)

**Section sources**
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [TaskSystem.cs:252-731](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L731)

### ProjectTaskTool: Project-Scoped Task Management
ProjectTaskTool manages tasks within project spaces:
- Actions: create, list, get, update, assign, remove_assignee, start, complete, fail, cancel, delete, stats
- Assignees: supports multiple executors and reviewers
- Status transitions: enforces state constraints (pending/running)
- Project isolation: tasks are scoped to a project and persisted separately

```mermaid
classDiagram
class ProjectTaskTool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
-ExecuteCreate(taskSystem, callerId, parameters) ToolResult
-ExecuteList(taskSystem, parameters) ToolResult
-ExecuteGet(taskSystem, parameters) ToolResult
-ExecuteUpdate(taskSystem, parameters) ToolResult
-ExecuteAssign(taskSystem, parameters) ToolResult
-ExecuteRemoveAssignee(taskSystem, parameters) ToolResult
-ExecuteStart(taskSystem, parameters) ToolResult
-ExecuteComplete(taskSystem, parameters) ToolResult
-ExecuteFail(taskSystem, parameters) ToolResult
-ExecuteCancel(taskSystem, parameters) ToolResult
-ExecuteDelete(taskSystem, parameters) ToolResult
-ExecuteStats(taskSystem) ToolResult
}
class ProjectTaskSystem {
+Guid ProjectId
+int Count
+int PendingCount
+int RunningCount
+Create(title, description, assigneeGuid, executorGuids, reviewerGuids, priority, dependencies) TaskItem
+Get(taskId) TaskItem
+GetAll(status) TaskItem[]
+GetPending() TaskItem[]
+Update(taskId, title, description, priority) bool
+Assign(taskId, beingGuid) bool
+RemoveAssignee(taskId, beingGuid) bool
+Start(taskId) bool
+Complete(taskId) bool
+Fail(taskId, error) bool
+Cancel(taskId) bool
+Delete(taskId) bool
+GetStatistics() TaskStatistics
}
ProjectTaskTool --> ProjectTaskSystem : "delegates"
```

**Diagram sources**
- [ProjectTaskTool.cs:25-420](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L420)
- [ProjectTaskSystem.cs:20-386](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L386)

**Section sources**
- [ProjectTaskTool.cs:25-420](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L420)
- [ProjectTaskSystem.cs:20-386](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L386)

### Workflow Engine Integration
The workflow engine orchestrates project workflows via state machines:
- Templates define states, transitions, initial state, and terminal states
- Instances represent live executions bound to projects
- Tick-driven transitions evaluate conditions and execute actions
- Logs track state changes for auditability

```mermaid
classDiagram
class WorkflowEngine {
-Dictionary~string,WorkflowTemplate~ _templates
-Dictionary~Guid,WorkflowInstance~ _instances
-WorkflowLog[] _logs
+RegisterTemplate(template) void
+GetTemplate(templateName) WorkflowTemplate
+GetAllTemplates() WorkflowTemplate[]
+CreateInstanceAsync(projectId, templateName, businessKey, createdBy) WorkflowInstance
+GetInstance(instanceId) WorkflowInstance
+GetProjectInstances(projectId) WorkflowInstance[]
+GetAllInstances() WorkflowInstance[]
+TickAsync() Task
-TryTransitionAsync(instance) Task
-CheckTimeoutAsync(instance, template) Task
+GetInstanceLogs(instanceId) WorkflowLog[]
+GetAllLogs() WorkflowLog[]
}
class WorkflowTemplate {
+string Name
+string Description
+string[] States
+Transition[] Transitions
+string InitialState
+string[] TerminalStates
+Dictionary~string,object~ Metadata
}
class WorkflowInstance {
+Guid Id
+Guid ProjectId
+string TemplateName
+string BusinessKey
+string CurrentState
+string Status
+Guid CreatedBy
+DateTime LastProgressAt
+Dictionary~string,object~ Metadata
+void MarkProgress() void
}
WorkflowEngine --> WorkflowTemplate : "manages"
WorkflowEngine --> WorkflowInstance : "creates/executes"
```

**Diagram sources**
- [WorkflowEngine.cs:24-350](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L350)
- [WorkflowTemplate.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L56)

**Section sources**
- [WorkflowEngine.cs:24-350](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L350)
- [WorkflowTemplate.cs:19-56](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L56)

## Dependency Analysis
This section analyzes dependencies among components and their relationships.

```mermaid
graph TB
PT["ProjectTool"] --> PM["ProjectManager"]
TT["TaskTool"] --> TS["TaskSystem"]
PTT["ProjectTaskTool"] --> PTS["ProjectTaskSystem"]
PM --> PTS
PM --> WFE["WorkflowEngine"]
TS --> SB["SiliconBeingBase"]
PTS --> PM
WFE --> PM
ML["MainLoop"] --> PM
ML --> TS
ML --> PTS
```

**Diagram sources**
- [ProjectTool.cs:99-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L99-L150)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [ProjectManager.cs:23-49](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L49)
- [TaskSystem.cs:252-309](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L309)
- [ProjectTaskSystem.cs:20-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L64)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)

Key observations:
- Tools depend on managers/systems for operations
- Managers provide access to systems and workflow engine
- Systems persist state and enforce constraints
- MainLoop coordinates periodic maintenance and transitions

**Section sources**
- [ProjectTool.cs:99-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L99-L150)
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [ProjectManager.cs:23-49](file://src/SiliconLife.Default/Project/ProjectManager.cs#L23-L49)
- [TaskSystem.cs:252-309](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L252-L309)
- [ProjectTaskSystem.cs:20-64](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L64)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)

## Performance Considerations
- Concurrency control: All systems use locks to ensure thread-safe operations
- Persistence overhead: Frequent saves occur on state changes; batch operations where possible
- Circular dependency detection: BFS traversal to prevent cycles; complexity O(V+E)
- Priority-based scheduling: Sorting by priority and creation time; consider indexing for large task sets
- Workflow transitions: Tick-driven; limit heavy computations per transition
- Storage backends: Ensure efficient IStorage implementations for production deployments

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing or invalid parameters: Tools validate required parameters and return descriptive errors
- Curator-only operations: ProjectTool enforces curator privileges
- Terminal state violations: TaskTool prevents changing completed/failed/cancelled tasks
- Circular dependencies: TaskTool detects cycles before adding dependencies
- Persistence failures: Systems log warnings on save/load errors
- Workflow timeouts: WorkflowEngine tracks progress and logs timeout events

**Section sources**
- [ProjectTool.cs:118-150](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L118-L150)
- [TaskTool.cs:260-312](file://src/SiliconLife.Common/Tools/TaskTool.cs#L260-L312)
- [TaskSystem.cs:697-730](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L697-L730)
- [WorkflowEngine.cs:263-274](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L263-L274)

## Conclusion
The project and task management tools provide a robust foundation for organizing silicon beings into project spaces, automating individual tasks, and coordinating team workflows. The integration with the workflow engine enables state-driven orchestration, while the locking and persistence mechanisms ensure reliability. Proper use of permissions, priorities, and dependency management leads to efficient and predictable task execution across teams.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Workflows and Patterns
- Project setup: Use ProjectTool to create a project with a workflow template, assign curators, and initialize group chat and broadcast channels
- Task automation: Use TaskTool to create tasks with dependencies and priorities; rely on automatic scheduling when tasks become runnable
- Project task coordination: Use ProjectTaskTool to create project tasks with assignees and reviewers; manage status transitions within project contexts
- Progress tracking: Use stats endpoints to monitor task distribution across pending, running, completed, failed, and cancelled states

[No sources needed since this section provides general guidance]
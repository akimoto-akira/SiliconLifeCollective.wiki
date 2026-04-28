# Task System

<cite>
**Referenced Files in This Document**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [TaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs)
- [TaskView.cs](file://src/SiliconLife.Default/Web/Views/TaskView.cs)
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
This document describes the Task System architecture in the SiliconLifeCollective platform. It focuses on two complementary systems:
- TaskSystem: per-being task management for individual work items, including lifecycle, priority, dependencies, and progress tracking.
- ProjectTaskSystem: project-scoped task management supporting assignees, shared ownership, and coordination across multiple silicon beings.

It also documents integration points with work notes, timers, and project spaces, and outlines practical workflows for creation, delegation, automation, and UI exposure.

## Project Structure
The task system spans core domain models, persistence, tools, and UI:
- Domain models and systems: TaskItem, TaskSystem, ProjectTaskSystem, TaskStatus, TaskStatistics
- Persistence: IStorage for tasks and IWorkNoteStorage for work notes
- Work notes: WorkNoteSystem, WorkNoteEntry, WorkNoteOwnerType, WorkNoteVisibility
- Timers: TimerSystem, TimerItem, TimerStatus, TimerType
- Projects: ProjectSpace, IProjectManager
- Tools: TaskTool, ProjectTaskTool for automation and scripting
- Web UI: TaskController, TaskViewModel, TaskView for listing and rendering tasks

```mermaid
graph TB
subgraph "Core Domain"
TS["TaskSystem<br/>per-being tasks"]
PTS["ProjectTaskSystem<br/>project tasks"]
TI["TaskItem<br/>task entity"]
STAT["TaskStatistics"]
end
subgraph "Persistence"
IS["IStorage<br/>JSON key-value"]
WNS["IWorkNoteStorage<br/>work notes"]
end
subgraph "Work Notes"
WNSys["WorkNoteSystem"]
WNE["WorkNoteEntry"]
end
subgraph "Timers"
TIS["TimerSystem"]
TImer["TimerItem"]
end
subgraph "Projects"
PS["ProjectSpace"]
IPM["IProjectManager"]
end
subgraph "Automation"
TT["TaskTool"]
PTT["ProjectTaskTool"]
end
subgraph "Web UI"
TC["TaskController"]
TVM["TaskViewModel"]
TV["TaskView"]
end
TS --> IS
PTS --> IS
WNSys --> WNS
WNSys --> WNE
TIS --> IS
TT --> TS
PTT --> PTS
TC --> TS
TC --> TVM
TVM --> TV
IPM --> PTS
IPM --> PS
```

**Diagram sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [ProjectTaskTool.cs:25-418](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L418)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)
- [TaskView.cs:18-166](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L18-L166)

**Section sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)
- [TaskTool.cs:24-423](file://src/SiliconLife.Common/Tools/TaskTool.cs#L24-L423)
- [ProjectTaskTool.cs:25-418](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L25-L418)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)
- [TaskView.cs:18-166](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L18-L166)

## Core Components
- TaskItem: Immutable identity, lifecycle timestamps, status transitions, priority, dependencies, metadata, project linkage, assignees, and creator.
- TaskSystem: Per-being task manager with CRUD, filtering, priority ordering, dependency-aware runnable selection, and persistence via IStorage.
- ProjectTaskSystem: Project-scoped task manager with assignees, creator attribution, and project-level persistence.
- TaskStatistics: Aggregated counts across statuses.
- WorkNoteSystem: Page-based work notes with owner types, visibility, search, and directory generation.
- TimerSystem: Calendar-condition-driven scheduling for automation and reminders.
- ProjectSpace and IProjectManager: Project isolation, lifecycle, and task/work-note system accessors.

**Section sources**
- [TaskSystem.cs:52-201](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L201)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [ProjectSpace.cs:21-104](file://src/SiliconLife.Core/Project/ProjectSpace.cs#L21-L104)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)

## Architecture Overview
The task systems are layered:
- Domain layer: TaskItem and TaskSystem/ProjectTaskSystem encapsulate business logic.
- Persistence layer: IStorage persists tasks; IWorkNoteStorage persists work notes.
- Automation layer: TaskTool and ProjectTaskTool expose actions to AI agents and scripts.
- Integration layer: IProjectManager provides project-scoped systems; SiliconBeingBase aggregates per-being systems.
- UI layer: TaskController, TaskViewModel, TaskView render tasks in the browser.

```mermaid
classDiagram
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
+Guid[] AssigneeGuids
+Guid CreatedByGuid
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
}
class TaskSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int PendingCount
+int RunningCount
+Create(title, description, priority, dependencies) TaskItem
+Get(taskId) TaskItem?
+GetAll(status?) TaskItem[]
+GetPending() TaskItem[]
+GetRunnableTasks() TaskItem[]
+TryStartNext(out task) bool
+HasPendingTasks() bool
+Start(taskId) bool
+Complete(taskId) void
+Fail(taskId, error) void
+Cancel(taskId) void
+UpdatePriority(taskId, newPriority) bool
+AddDependency(taskId, dependencyId) bool
+RemoveDependency(taskId, dependencyId) void
+Delete(taskId) bool
+Clear(status?) void
+GetStatistics() TaskStatistics
+GetDependents(taskId) TaskItem[]
+HasCircularDependency(taskId, newDependencyId) bool
}
class ProjectTaskSystem {
+Guid ProjectId
+int Count
+int PendingCount
+int RunningCount
+Create(title, description, createdBy, priority, assigneeGuids?, dependencies?) TaskItem
+Get(taskId) TaskItem?
+GetAll(status?) TaskItem[]
+GetPending() TaskItem[]
+Update(taskId, title?, description?, priority?) bool
+Assign(taskId, beingGuid) bool
+RemoveAssignee(taskId, beingGuid) bool
+Start(taskId) bool
+Complete(taskId) bool
+Fail(taskId, error) bool
+Cancel(taskId) bool
+Delete(taskId) bool
+GetStatistics() TaskStatistics
}
class WorkNoteSystem {
+int PageCount
+CreateNote(summary, content, keywords, visibility?, authorGuid) WorkNoteEntry
+ReadNote(pageNumber) WorkNoteEntry?
+ReadNote(noteId) WorkNoteEntry?
+UpdateNote(pageNumber, content?, summary?, keywords?, modifiedByGuid) WorkNoteEntry
+DeleteNote(pageNumber) bool
+ListNotes() WorkNoteEntry[]
+GenerateDirectory() string
+SearchNotes(keyword, maxCount) WorkNoteEntry[]
}
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(name, calendarId, conditions, metadata?) TimerItem?
+CreateRecurring(name, calendarId, conditions, metadata?) TimerItem?
+Get(timerId) TimerItem?
+GetAll(status?) TimerItem[]
+GetActive() TimerItem[]
+HasPendingTimers() bool
+GetPendingTimers() TimerItem[]
+Pause(timerId) void
+Resume(timerId) void
+Cancel(timerId) void
+Save() void
}
class IStorage {
+Read~T~(key) T?
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(noteId) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
TaskSystem --> TaskItem : "manages"
ProjectTaskSystem --> TaskItem : "manages"
TaskSystem --> IStorage : "persists"
ProjectTaskSystem --> IStorage : "persists"
WorkNoteSystem --> IWorkNoteStorage : "uses"
TimerSystem --> IStorage : "persists"
```

**Diagram sources**
- [TaskSystem.cs:52-201](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L201)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)

## Detailed Component Analysis

### TaskSystem: Individual Task Lifecycle and Coordination
- Lifecycle: Pending → Running → Completed | Failed | Cancelled. Timestamps track creation, start, and completion/failure/cancellation.
- Priority: Lower integer indicates higher priority; sorting orders pending tasks accordingly.
- Dependencies: Tasks can declare dependencies by ID; CanRun checks dependency completion; HasCircularDependency prevents cycles.
- Persistence: Uses IStorage with a dedicated key for tasks; Load/Save handle exceptions and defaults.
- Filtering and selection: GetPending, GetRunnableTasks, TryStartNext orchestrate readiness and execution order.
- Safety: Prevents illegal transitions (e.g., completing terminal states, cancelling non-pending tasks).

```mermaid
flowchart TD
Start(["Create Task"]) --> Pending["Set Status = Pending"]
Pending --> CheckDeps{"All Dependencies<br/>Completed?"}
CheckDeps --> |No| Wait["Remain Pending"]
CheckDeps --> |Yes| Runnable["Eligible to Run"]
Runnable --> StartRun["Start Task<br/>Status=Running,<br/>StartedAt=now"]
StartRun --> CompleteOrFail{"Complete or Fail?"}
CompleteOrFail --> |Complete| Done["Status=Completed,<br/>CompletedAt=now"]
CompleteOrFail --> |Fail| Failed["Status=Failed,<br/>CompletedAt=now,<br/>ErrorMessage set"]
Done --> End(["Exit"])
Failed --> End
Wait --> End
```

**Diagram sources**
- [TaskSystem.cs:149-201](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L149-L201)
- [TaskSystem.cs:338-480](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L338-L480)

**Section sources**
- [TaskSystem.cs:52-201](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L201)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)

### ProjectTaskSystem: Project Work Coordination
- Ownership: Tasks belong to a project and may have multiple assignees.
- Creator attribution: CreatedByGuid records who created the task.
- Assignments: Assign/remove assignees; useful for team collaboration.
- Lifecycle: Same status transitions as individual tasks; supports start/complete/fail/cancel/delete.
- Persistence: Separate storage key for project tasks; loaded/saved independently.

```mermaid
sequenceDiagram
participant PM as "IProjectManager"
participant PTS as "ProjectTaskSystem"
participant BE as "Silicon Being"
participant ST as "IStorage"
BE->>PM : GetTaskSystem(projectId)
PM-->>BE : ProjectTaskSystem
BE->>PTS : Create(title, description, createdBy, priority, assigneeGuids?, dependencies?)
PTS->>ST : Write("project-tasks", tasks)
PTS-->>BE : TaskItem
BE->>PTS : Assign(taskId, beingGuid)
PTS->>ST : Write("project-tasks", tasks)
PTS-->>BE : bool
```

**Diagram sources**
- [ProjectTaskSystem.cs:105-133](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L105-L133)
- [ProjectTaskSystem.cs:217-234](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L217-L234)
- [IProjectManager.cs:120-125](file://src/SiliconLife.Core/Project/IProjectManager.cs#L120-L125)

**Section sources**
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [IProjectManager.cs:21-127](file://src/SiliconLife.Core/Project/IProjectManager.cs#L21-L127)

### Work Notes Integration
- WorkNoteSystem provides page-based notes with owner types (SiliconBeing vs Project) and visibility controls.
- Useful for task context, progress logs, and post-mortems.
- Integration points:
  - Create notes during task start/completion for audit trails.
  - Link notes to tasks via metadata or external references.
  - Use directory and search APIs for AI context retrieval.

```mermaid
classDiagram
class WorkNoteSystem {
+int PageCount
+CreateNote(summary, content, keywords, visibility?, authorGuid) WorkNoteEntry
+ReadNote(pageNumber) WorkNoteEntry?
+ReadNote(noteId) WorkNoteEntry?
+UpdateNote(pageNumber, content?, summary?, keywords?, modifiedByGuid) WorkNoteEntry
+DeleteNote(pageNumber) bool
+ListNotes() WorkNoteEntry[]
+GenerateDirectory() string
+SearchNotes(keyword, maxCount) WorkNoteEntry[]
}
class IWorkNoteStorage {
+CreateNote(note) WorkNoteEntry
+ReadNote(noteId) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(noteId) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
WorkNoteSystem --> IWorkNoteStorage : "delegates"
```

**Diagram sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [IWorkNoteStorage.cs:21-95](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L95)

**Section sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

### TimerSystem: Automation and Reminders
- Calendar-driven scheduling: One-shot and recurring timers using calendar condition resolvers.
- Execution state: Stepwise execution tracking with max steps and execution history.
- Integration with tasks:
  - Start tasks automatically when timers trigger.
  - Fail tasks based on timeout or failure conditions.
  - Generate reminders for deadlines.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CB as "OnTimerTriggered"
participant BE as "Silicon Being"
participant TSK as "TaskSystem"
TS->>TS : Tick()
TS->>TS : Evaluate pending timers
TS-->>CB : Raise TimerCallbackInfo
CB->>BE : Invoke automation
BE->>TSK : Start(taskId) or Complete(taskId)
TS->>TS : Save()
```

**Diagram sources**
- [TimerSystem.cs:520-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L520-L550)
- [TimerSystem.cs:718-741](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L718-L741)
- [TaskSystem.cs:465-480](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L465-L480)

**Section sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

### Practical Workflows

#### Creating and Starting a Task
- Use TaskTool to create a task for a being, then auto-start and complete it.
- Alternatively, call TaskSystem.Create and TaskSystem.Start directly.

**Section sources**
- [TaskTool.cs:159-177](file://src/SiliconLife.Common/Tools/TaskTool.cs#L159-L177)
- [TaskSystem.cs:338-359](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L338-L359)
- [TaskSystem.cs:465-480](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L465-L480)

#### Delegating a Project Task
- Use ProjectTaskTool to assign a being to a project task via assign action.

**Section sources**
- [ProjectTaskTool.cs:284-302](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L284-L302)
- [ProjectTaskSystem.cs:217-234](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L217-L234)

#### Automating Task Completion with Timers
- Create a recurring timer to periodically check pending tasks and complete them upon success conditions.

**Section sources**
- [TimerSystem.cs:639-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L639-L668)
- [TaskSystem.cs:486-498](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L486-L498)

#### Integrating Work Notes with Tasks
- Create a work note when a task starts or completes to capture outcomes and decisions.

**Section sources**
- [WorkNoteSystem.cs:70-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L102)

### UI Exposure
- TaskController lists tasks for a being or all beings and renders a simple HTML page with JavaScript to fetch and display tasks.
- TaskViewModel and TaskView define the presentation model and rendering logic.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant TC as "TaskController"
participant SM as "SiliconBeingManager"
participant TS as "TaskSystem"
participant VM as "TaskViewModel"
participant View as "TaskView"
Browser->>TC : GET /api/tasks/list?beingId=...
TC->>SM : GetBeing(beingId)
SM-->>TC : SiliconBeing
TC->>TS : GetAll()
TS-->>TC : List<TaskItem>
TC-->>Browser : JSON tasks
Browser->>View : Render(TaskViewModel)
View-->>Browser : HTML + JS
```

**Diagram sources**
- [TaskController.cs:53-105](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L105)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)
- [TaskView.cs:18-166](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L18-L166)

**Section sources**
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)
- [TaskView.cs:18-166](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L18-L166)

## Dependency Analysis
- Coupling:
  - TaskSystem and ProjectTaskSystem depend on TaskItem and IStorage.
  - WorkNoteSystem depends on IWorkNoteStorage.
  - TimerSystem depends on IStorage and calendar resolvers.
  - TaskTool and ProjectTaskTool depend on managers/services to resolve systems.
- Cohesion:
  - Each system encapsulates a single responsibility: task lifecycle, project coordination, notes, timers, or automation.
- External dependencies:
  - ServiceLocator resolves managers and services for tools and controllers.
  - Logging via LogManager.

```mermaid
graph LR
TT["TaskTool"] --> TS["TaskSystem"]
PTT["ProjectTaskTool"] --> PTS["ProjectTaskSystem"]
TC["TaskController"] --> TS
TS --> IS["IStorage"]
PTS --> IS
WNS["WorkNoteSystem"] --> WNSI["IWorkNoteStorage"]
TIS["TimerSystem"] --> IS
IPM["IProjectManager"] --> PTS
IPM --> PS["ProjectSpace"]
SBB["SiliconBeingBase"] --> TS
SBB --> TIS
SBB --> WNS
```

**Diagram sources**
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [TaskController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L19-L27)
- [SiliconBeingBase.cs:115-127](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L115-L127)
- [IProjectManager.cs:120-125](file://src/SiliconLife.Core/Project/IProjectManager.cs#L120-L125)

**Section sources**
- [TaskTool.cs:100-136](file://src/SiliconLife.Common/Tools/TaskTool.cs#L100-L136)
- [ProjectTaskTool.cs:109-162](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L109-L162)
- [TaskController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L19-L27)
- [SiliconBeingBase.cs:115-127](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L115-L127)
- [IProjectManager.cs:120-125](file://src/SiliconLife.Core/Project/IProjectManager.cs#L120-L125)

## Performance Considerations
- Task enumeration and sorting: GetPending and GetRunnableTasks sort by priority and creation time; consider caching or lazy evaluation for large task sets.
- Dependency resolution: CanRun iterates dependencies; avoid excessive nesting and prefer precomputing dependency maps if needed.
- Persistence: Save operations occur on every mutation; batch operations could reduce I/O overhead.
- UI rendering: TaskController returns JSON for all tasks; pagination or filtering on the server-side could improve scalability.

## Troubleshooting Guide
- Task not starting:
  - Verify dependencies are completed; use GetRunnableTasks to inspect eligibility.
  - Confirm status is Pending before Start.
- Cannot add dependency:
  - Check HasCircularDependency to prevent cycles.
- Task stuck in Pending:
  - Ensure dependencies are resolvable and all completed.
- Persistence failures:
  - Load/Save catch exceptions and log warnings/errors; verify storage availability and permissions.
- UI shows empty tasks:
  - Confirm beingId query parameter and TaskSystem existence.

**Section sources**
- [TaskSystem.cs:410-458](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L410-L458)
- [TaskSystem.cs:684-716](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L684-L716)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

## Conclusion
The Task System provides robust, extensible task management for both individuals and projects. Its design emphasizes clear lifecycle semantics, dependency awareness, and persistence. Integration with work notes and timers enables comprehensive workflows, while tools and UI offer automation and visibility. The architecture supports future enhancements such as deadline tracking, progress monitoring, and resource allocation by extending TaskItem and integrating with project spaces and calendars.

## Appendices

### API Definitions: Tools
- TaskTool
  - Actions: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats
  - Parameters: action (required), title, description, priority, task_id, status, dependency_id, error
- ProjectTaskTool
  - Actions: create, list, get, update, assign, remove_assignee, start, complete, fail, cancel, delete, stats
  - Parameters: action (required), project_id (required), task_id, title, description, priority, assignee_id, status, error

**Section sources**
- [TaskTool.cs:46-98](file://src/SiliconLife.Common/Tools/TaskTool.cs#L46-L98)
- [ProjectTaskTool.cs:49-106](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L49-L106)
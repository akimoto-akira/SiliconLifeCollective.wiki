# Task and Timer Management Controllers

<cite>
**Referenced Files in This Document**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)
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
This document explains the task and timer management controllers and their supporting systems:
- TaskController for listing tasks, viewing execution history, and inspecting messages per cycle.
- TimerController for listing timers, viewing execution history, and inspecting messages per cycle.
- WorkNoteController for work note persistence operations (list, read, directory, search).

It covers task lifecycle management, timer precision via calendar-based scheduling, and work note persistence. It also includes examples of cron-like scheduling using calendar components, task dependencies, progress tracking, concurrency considerations, and cleanup of scheduled operations.

## Project Structure
The controllers are part of the web layer and route to endpoints that expose task, timer, and work note data. The core logic resides in TaskSystem, TaskCenter, TimerSystem, and WorkNoteSystem with storage backends.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router.cs"]
TCtrl["TaskController.cs"]
TCtr["TimerController.cs"]
WCtrl["WorkNoteController.cs"]
end
subgraph "Core Systems"
TSys["TaskSystem.cs"]
TCenter["TaskCenter.cs"]
TimSys["TimerSystem.cs"]
WNSys["WorkNoteSystem.cs"]
end
subgraph "Scheduling & Calendars"
CalRes["CalendarTimerResolvers.cs"]
end
subgraph "Persistence"
FSN["FileSystemWorkNoteStorage.cs"]
SPN["SpeedyWorkNoteStorage.cs"]
end
Router --> TCtrl
Router --> TCtr
Router --> WCtrl
TCtrl --> TSys
TCtrl --> TCenter
TCtr --> TimSys
WCtrl --> WNSys
TimSys --> CalRes
WNSys --> FSN
WNSys --> SPN
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)

## Core Components
- TaskController: Exposes endpoints to list tasks and view execution cycles and messages. It reads from TaskCenter and TaskSystem to present task state and chat history per cycle.
- TimerController: Exposes endpoints to list timers and view execution cycles and messages. It uses TimerSystem and calendar resolvers to compute descriptions and next triggers.
- WorkNoteController: Exposes endpoints to list, read, generate directory, and search work notes via WorkNoteSystem backed by IWorkNoteStorage implementations.

Key responsibilities:
- Task lifecycle: creation, dependency resolution, status transitions, and completion/failure/cancellation.
- Timer scheduling: one-shot and recurring timers driven by calendar conditions; precise trigger computation and overlap handling.
- Work note persistence: page-based notes with versioning, directory generation, and keyword search.

**Section sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)

## Architecture Overview
The controllers act as thin HTTP handlers that delegate to domain systems. TaskController and TimerController both render views and return JSON APIs for lists and execution details. WorkNoteController provides CRUD-like operations over pages of notes.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router.cs"
participant TCtrl as "TaskController.cs"
participant TSys as "TaskSystem.cs"
participant TCenter as "TaskCenter.cs"
Client->>Router : GET /api/tasks/list
Router->>TCtrl : Handle()
TCtrl->>TSys : GetAll()/GetRunnableTasks()
TSys->>TCenter : GetTasksForBeing()/GetRunnableTasks()
TCenter-->>TSys : IEnumerable<TaskItem>
TSys-->>TCtrl : List<TaskItem>
TCtrl-->>Client : JSON tasks
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)

## Detailed Component Analysis

### TaskController Analysis
Responsibilities:
- Route mapping for task UI and API endpoints.
- Listing tasks across beings or a specific being.
- Viewing execution history and messages per cycle.
- Resolving tool display names for richer message rendering.

Key behaviors:
- Lists tasks by querying TaskSystem and aggregating results.
- Execution history is derived from ChatHistoryCycle entries on each task.
- Messages endpoint pairs tool calls with results using ToolCallId.

Concurrency and safety:
- Reads from TaskCenter which uses concurrent collections internally.
- No write operations in this controller; updates occur through TaskSystem/TaskCenter.

Examples:
- Cron-like scheduling is not directly exposed here; it is handled by TimerController and TimerSystem.

```mermaid
classDiagram
class TaskController {
+Handle()
-Index()
-GetList()
-ShowExecutionHistory()
-GetExecutionList()
-ShowExecutionDetail()
-GetExecutionMessages()
-FindTask(taskId)
-FindTaskOwner(taskId)
-GetToolDisplayNames(being)
}
class TaskSystem {
+Create(title, description, priority, dependencies, assigneeGuid, executorGuid)
+Get(taskId)
+GetAll(status)
+GetPending()
+GetRunnableTasks(beingGuid)
+TryStartNext(beingGuid, out task)
+HasPendingTasks(beingGuid)
+Start(taskId)
+Complete(taskId)
+Fail(taskId, error)
+Cancel(taskId)
+SubmitForReview(taskId)
+UpdatePriority(taskId, newPriority)
+AddDependency(taskId, dependencyId)
+RemoveDependency(taskId, dependencyId)
+Delete(taskId)
+Clear(status)
+GetStatistics()
+GetDependents(taskId)
+HasCircularDependency(taskId, newDependencyId)
}
class TaskCenter {
+Initialize(storage)
+AddTask(task)
+UpdateTask(task)
+RemoveTask(taskId)
+GetTask(taskId)
+GetAllTasks()
+GetTasksForBeing(beingId)
+GetRunnableTasks(beingId)
+GetContinuationTasks(beingId)
+HasPendingTasks(beingId)
}
TaskController --> TaskSystem : "reads"
TaskController --> TaskCenter : "reads"
```

**Diagram sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)

**Section sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)

#### Task Lifecycle Flow
```mermaid
flowchart TD
Start(["Task Created"]) --> Pending["Status: Pending"]
Pending --> CanRun{"Dependencies Met?"}
CanRun -- "No" --> Pending
CanRun -- "Yes" --> Running["Status: Running"]
Running --> Success{"Completed?"}
Success -- "Yes" --> Completed["Status: Completed"]
Success -- "No" --> Failed["Status: Failed"]
Running --> Review{"Submit For Review?"}
Review -- "Yes" --> Submitted["Status: SubmittedForReview"]
Submitted --> UnderReview["Status: UnderReview"]
UnderReview --> Rework["Status: Rework"]
Rework --> Running
Pending --> Cancelled["Status: Cancelled"]
```

**Diagram sources**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)

### TimerController Analysis
Responsibilities:
- Route mapping for timer UI and API endpoints.
- Listing timers across beings or a specific being.
- Viewing execution history and messages per cycle.
- Building human-readable calendar descriptions and names.

Precision and scheduling:
- Uses CalendarTimerResolvers to compute next occurrences based on calendar component conditions.
- Supports one-shot and recurring timers; recurring timers advance TriggerTime after each trigger.

Overlap policy:
- TimerItem supports an OverlapPolicy to control behavior when a new trigger occurs while previous execution is still running.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router.cs"
participant TCtr as "TimerController.cs"
participant TimSys as "TimerSystem.cs"
participant CalRes as "CalendarTimerResolvers.cs"
Client->>Router : GET /api/timers/list
Router->>TCtr : Handle()
TCtr->>TimSys : GetAll()
TimSys-->>TCtr : List<TimerItem>
TCtr->>CalRes : Build registry and localize descriptions
CalRes-->>TCtr : Descriptions and names
TCtr-->>Client : JSON timers
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)

**Section sources**
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)

#### Timer Tick and Next Occurrence Logic
```mermaid
flowchart TD
A["Tick() called"] --> B["Filter pending timers"]
B --> C["Trigger(): update LastTriggeredAt, TimesTriggered"]
C --> D{"Type == Once?"}
D -- "Yes" --> E["Set Status = Triggered"]
D -- "No" --> F["Invoke OnTimerTriggered event"]
F --> G["Recurring: compute next TriggerTime via resolver"]
G --> H{"Resolver returns null?"}
H -- "Yes" --> I["Set Status = Cancelled"]
H -- "No" --> J["Advance TriggerTime"]
E --> K["Save()"]
J --> K
I --> K
K --> L["Return triggered list"]
```

**Diagram sources**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

### WorkNoteController Analysis
Responsibilities:
- Route mapping for work note UI and API endpoints.
- Listing notes, reading a note by page number, generating a directory, and searching by keyword.
- Delegates to WorkNoteSystem which abstracts storage via IWorkNoteStorage.

Persistence:
- FileSystemWorkNoteStorage stores all notes in a single JSON file with versioning and timestamps.
- SpeedyWorkNoteStorage provides alternative fast storage with index-based lookups.

```mermaid
classDiagram
class WorkNoteController {
+Handle()
-Index()
-GetList()
-ReadNote()
-GetDirectory()
-Search()
}
class WorkNoteSystem {
+PageCount
+CreateNote(summary, content, keywords, visibility, authorGuid)
+ReadNote(pageNumber)
+ReadNote(noteId)
+UpdateNote(pageNumber, content, summary, keywords, modifiedByGuid)
+DeleteNote(pageNumber)
+ListNotes()
+GenerateDirectory()
+SearchNotes(keyword, maxCount)
}
class IWorkNoteStorage {
<<interface>>
}
class FileSystemWorkNoteStorage
class SpeedyWorkNoteStorage
WorkNoteController --> WorkNoteSystem : "delegates"
WorkNoteSystem --> IWorkNoteStorage : "uses"
IWorkNoteStorage <|.. FileSystemWorkNoteStorage
IWorkNoteStorage <|.. SpeedyWorkNoteStorage
```

**Diagram sources**
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

**Section sources**
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

## Dependency Analysis
- TaskController depends on TaskSystem and TaskCenter for task enumeration and state inspection.
- TimerController depends on TimerSystem and calendar resolvers for scheduling and descriptions.
- WorkNoteController depends on WorkNoteSystem and IWorkNoteStorage implementations.

```mermaid
graph LR
TCtrl["TaskController.cs"] --> TSys["TaskSystem.cs"]
TCtrl --> TCenter["TaskCenter.cs"]
TCtr["TimerController.cs"] --> TimSys["TimerSystem.cs"]
TCtr --> CalRes["CalendarTimerResolvers.cs"]
WCtrl["WorkNoteController.cs"] --> WNSys["WorkNoteSystem.cs"]
WNSys --> FSN["FileSystemWorkNoteStorage.cs"]
WNSys --> SPN["SpeedyWorkNoteStorage.cs"]
```

**Diagram sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

**Section sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemWorkNoteStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemWorkNoteStorage.cs)
- [SpeedyWorkNoteStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyWorkNoteStorage.cs)

## Performance Considerations
- TaskCenter uses ConcurrentDictionary for thread-safe access and lazy loading of tasks from storage. Avoid frequent full scans; prefer filtered queries by being ID or project ID.
- TimerSystem holds an internal lock around critical sections (creation, deletion, tick). Batch operations where possible and avoid excessive Tick() calls.
- WorkNoteSystem delegates to storage implementations. FileSystemWorkNoteStorage loads/saves a single JSON file; consider SpeedyWorkNoteStorage for large datasets due to index-based lookups.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid parameters: Controllers validate query parameters (e.g., taskId, beingId, pageNumber) and return appropriate errors. Check request payloads and ensure GUIDs and integers are valid.
- Missing systems: If a being lacks TaskSystem, TimerSystem, or WorkNoteSystem, endpoints will return empty lists or error responses. Verify being initialization.
- Timer not triggering: Ensure calendar conditions are resolvable and the pending checker returns true. Inspect TriggerTime and LastTriggeredAt to prevent duplicate triggers.
- Circular dependencies: Use HasCircularDependency before adding dependencies to avoid deadlocks in task scheduling.
- Storage failures: Watch for exceptions during Save/Load in TimerSystem and WorkNoteSystem. Confirm storage backend availability and permissions.

**Section sources**
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)

## Conclusion
The controllers provide clear, consistent APIs for managing tasks, timers, and work notes. TaskController focuses on task lifecycle and execution history; TimerController leverages calendar-based scheduling for precise timing; WorkNoteController ensures robust persistence and retrieval of page-based notes. Proper use of dependencies, overlap policies, and storage backends enables scalable and reliable automation within the system.

[No sources needed since this section summarizes without analyzing specific files]
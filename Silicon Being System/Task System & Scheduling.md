# Task System & Scheduling

<cite>
**Referenced Files in This Document**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [TaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs)
- [TaskView.cs](file://src/SiliconLife.Default/Web/Views/TaskView.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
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
This document explains the silicon being task system and scheduling mechanism. It covers how tasks are created, prioritized, executed, and managed within silicon beings, including task queues, priority algorithms, execution scheduling, task types, dependencies, concurrency patterns, persistence and recovery, task history tracking, integration with decision-making and timers, resource allocation, completion monitoring, and task-based learning/adaptation patterns.

## Project Structure
The task system spans core runtime, default implementations, and web UI:
- Core task model and scheduler: TaskSystem and TaskItem
- Tool interface for task operations: TaskTool
- Web API and UI for task listing and display: TaskController, TaskView, TaskViewModel
- Integration with silicon being lifecycle: DefaultSiliconBeing and SiliconBeingBase
- Persistence: FileSystemStorage
- Runtime orchestration: MainLoop
- Related scheduling: TimerSystem

```mermaid
graph TB
subgraph "Core Runtime"
TS["TaskSystem<br/>TaskItem"]
SB["SiliconBeingBase"]
ML["MainLoop"]
FS["FileSystemStorage"]
TM["TimerSystem"]
end
subgraph "Default Implementation"
DSB["DefaultSiliconBeing"]
TT["TaskTool"]
TC["TaskController"]
TV["TaskView"]
TVM["TaskViewModel"]
end
SB --> TS
DSB --> SB
DSB --> TM
TS --> FS
TT --> TS
TC --> TS
TV --> TVM
ML --> DSB
```

**Diagram sources**
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskView.cs:16-164](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L16-L164)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

**Section sources**
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskView.cs:16-164](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L16-L164)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

## Core Components
- TaskItem: Encapsulates task metadata, status, priority, timestamps, dependencies, and lifecycle transitions (create/start/complete/fail/cancel).
- TaskSystem: Central scheduler managing task lists, persistence, runnable task discovery, and state transitions.
- TaskTool: CLI-style tool exposing task operations (create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats).
- TaskController and TaskView: Web API endpoint and UI rendering for task listing across beings.
- DefaultSiliconBeing: Integrates task scheduling into the being’s decision loop, selecting runnable tasks and invoking brain logic.
- FileSystemStorage: JSON-backed persistence for tasks and timers.
- TimerSystem: Separate calendar-aware scheduler for time-based triggers; complements task scheduling.

Key capabilities:
- Priority-based ordering: pending tasks sorted by priority then creation time.
- Dependency graph enforcement: tasks can only run when all dependencies are completed.
- Atomic state transitions guarded by locks and persisted immediately.
- Circular dependency detection prevents deadlocks.
- Statistics and filtering for operational visibility.

**Section sources**
- [TaskSystem.cs:52-186](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L186)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskView.cs:16-164](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L16-L164)
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

## Architecture Overview
The task system integrates tightly with silicon being lifecycle and runtime orchestration. At each tick, the being checks for pending timers and tasks, selects the highest-priority runnable task, and delegates execution to the brain via a context manager.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant BE as "DefaultSiliconBeing"
participant TS as "TaskSystem"
participant BR as "ContextManager"
ML->>BE : Tick(deltaTime)
BE->>TS : HasPendingTasks()
alt Pending tasks exist
BE->>TS : GetRunnableTasks()
TS-->>BE : Sorted runnable tasks
BE->>BR : ThinkOnTask(task)
BR-->>BE : Response (may include tool calls)
else No pending tasks
BE->>BE : Continue other scenes (chat/timers/memory)
end
```

**Diagram sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [TaskSystem.cs:395-430](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L395-L430)

## Detailed Component Analysis

### TaskItem and TaskSystem
- TaskItem fields: Id, Title, Description, Status, Priority, CreatedAt, StartedAt, CompletedAt, Dependencies, ErrorMessage, Metadata.
- Lifecycle methods: Start, Complete, Fail, Cancel; CanRun validates status and dependency completion.
- TaskSystem operations:
  - Create(title, description, priority, dependencies)
  - Get, GetAll, GetPending, GetRunnableTasks
  - TryStartNext(out task)
  - Complete(taskId), Fail(taskId, error), Cancel(taskId)
  - UpdatePriority(taskId, newPriority), AddDependency(taskId, dependencyId), RemoveDependency(taskId, dependencyId)
  - Delete(taskId), Clear(status)
  - GetStatistics, GetDependents(taskId)
  - HasCircularDependency(taskId, newDependencyId)

Priority and ordering:
- Pending tasks are ordered by Priority ascending, then CreatedAt ascending.

Dependency enforcement:
- CanRun ensures all dependency tasks are completed before allowing a task to run.

Persistence:
- Load/Save backed by IStorage; JSON serialization via System.Text.Json.

Concurrency:
- All public APIs are synchronized with a lock to ensure thread-safe operations.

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
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
}
class TaskSystem {
-SiliconBeingBase _owner
-IStorage _storage
-string _storageKey
-object _lock
-TaskItem[] _tasks
+Create(...)
+Get(taskId)
+GetAll(status)
+GetPending()
+GetRunnableTasks()
+TryStartNext(out task)
+HasPendingTasks() bool
+Complete(taskId)
+Fail(taskId,error)
+Cancel(taskId)
+UpdatePriority(taskId,newPriority) bool
+AddDependency(taskId,dependencyId) bool
+RemoveDependency(taskId,dependencyId)
+Delete(taskId) bool
+Clear(status)
+GetStatistics() TaskStatistics
+GetDependents(taskId)
+HasCircularDependency(taskId,newDependencyId) bool
+Save() void
}
TaskSystem --> TaskItem : "manages"
```

**Diagram sources**
- [TaskSystem.cs:52-186](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L186)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

**Section sources**
- [TaskSystem.cs:52-186](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L186)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

### TaskTool: Task Operations API
- Actions: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats.
- Parameter validation and error handling.
- Integration with TaskSystem via the caller’s silicon being.

Operational highlights:
- Create supports title, description, priority, optional dependencies.
- Stats returns totals per status.
- add_dependency checks for circular dependencies before adding.

**Section sources**
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)

### Web Task Management
- TaskController GET /api/tasks/list aggregates tasks from one being or all beings.
- TaskView renders a simple list UI with status badges and metadata.

**Section sources**
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TaskView.cs:16-164](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L16-L164)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)

### Integration with Silicon Being Lifecycle
- DefaultSiliconBeing.Tick prioritizes scenes: continuation, chat, timers, tasks, memory compression.
- When tasks are pending, GetRunnableTasks orders by priority/age and invokes ThinkOnTask on the brain.
- Being.IsIdle reflects non-processing state.

```mermaid
flowchart TD
Start(["Tick Entry"]) --> CheckAI["Check AI config change"]
CheckAI --> |Changed| Rebuild["Rebuild AI client"] --> End
CheckAI --> |No change| Sessions["Build chat sessions"]
Sessions --> HasCont{"Has continuation?"}
HasCont --> |Yes| ThinkCont["ThinkContinuation"] --> End
HasCont --> |No| HasMsgs{"Has pending messages?"}
HasMsgs --> |Yes| ThinkChat["ThinkOnChat"] --> End
HasMsgs --> |No| HasTimers{"Has pending timers?"}
HasTimers --> |Yes| TickTimers["TimerSystem.Tick()"] --> ThinkTimer["ThinkOnTimer"] --> End
HasTimers --> |No| HasTasks{"HasPendingTasks()?"}
HasTasks --> |Yes| Runnable["GetRunnableTasks()"] --> ThinkTask["ThinkOnTask(task)"] --> End
HasTasks --> |No| MemComp{"Should compress memory?"}
MemComp --> |Yes| ThinkMem["ThinkOnMemoryCompress"] --> End
MemComp --> |No| End(["Tick Exit"])
```

**Diagram sources**
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [TaskSystem.cs:435-439](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L435-L439)

**Section sources**
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)

### Persistence and Recovery
- TaskSystem.Load reads tasks from storage on construction; defaults to empty list on failure.
- TaskSystem.Save writes the entire task list on each mutation.
- FileSystemStorage persists each key as a single-line JSON file; safe key normalization prevents path traversal.

Recovery characteristics:
- On startup, tasks are restored from disk.
- If storage fails, the system continues with an in-memory empty list and logs warnings.

**Section sources**
- [TaskSystem.cs:286-313](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L286-L313)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

### Execution Scheduling and Concurrency
- Priority algorithm: pending tasks are ordered by Priority ascending, then CreatedAt ascending.
- Runnable selection: GetRunnableTasks filters tasks whose dependencies are all completed.
- Concurrency: All TaskSystem APIs are synchronized with a lock; Save is invoked after each state change.
- Timers: TimerSystem provides calendar-aware scheduling; it complements task scheduling by triggering brain scenes independently.

**Section sources**
- [TaskSystem.cs:379-405](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L379-L405)
- [TaskSystem.cs:412-429](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L412-L429)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

### Task Types, Dependencies, and Concurrent Execution Patterns
- Task types: Pending, Running, Completed, Failed, Cancelled.
- Dependencies: Directed edges among tasks; CanRun enforces completion before execution.
- Circular dependency prevention: HasCircularDependency performs BFS to detect cycles before adding a dependency.
- Concurrent execution: The being executes one brain scene per tick; tasks are scheduled but not parallelized within a single being.

**Section sources**
- [TaskSystem.cs:21-47](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L21-L47)
- [TaskSystem.cs:134-147](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L134-L147)
- [TaskSystem.cs:647-679](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L647-L679)

### Practical Workflows and Automation Examples
- Creating a task with dependencies:
  - Use TaskTool action create with title, description, priority, and optional dependencies.
  - The system persists the task immediately and logs creation.
- Scheduling and execution:
  - DefaultSiliconBeing.Tick detects runnable tasks and invokes ThinkOnTask on the brain.
  - The brain may issue tool calls or decisions based on the task context.
- Monitoring and reporting:
  - Use TaskTool action stats to get counts per status.
  - Use TaskController /api/tasks/list to fetch aggregated task lists for dashboards.

Note: The above steps describe the process flow; refer to the referenced files for exact API signatures and behavior.

**Section sources**
- [TaskTool.cs:157-175](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L175)
- [DefaultSiliconBeing.cs:217-227](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L217-L227)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

### Task History Tracking and Statistics
- TaskItem timestamps: CreatedAt, StartedAt, CompletedAt.
- TaskStatistics: Totals and per-status counts exposed by TaskSystem.GetStatistics.
- Web UI displays formatted timestamps and status badges.

**Section sources**
- [TaskSystem.cs:191-222](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L191-L222)
- [TaskSystem.cs:612-626](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L612-L626)
- [TaskView.cs:92-162](file://src/SiliconLife.Default/Web/Views/TaskView.cs#L92-L162)

### Integration with Decision-Making, Resource Allocation, and Completion Monitoring
- Decision-making: DefaultSiliconBeing.Tick prioritizes scenes; tasks are considered after continuations and chat, enabling task-based automation to integrate with broader decision logic.
- Resource allocation: Priority field allows explicit workload shaping; lower numeric values indicate higher priority.
- Completion monitoring: TaskTool records memory events upon completion/failure; TaskController exposes task lists for external monitoring.

**Section sources**
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [TaskTool.cs:145-155](file://src/SiliconLife.Default/Tools/TaskTool.cs#L145-L155)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

### Task-Based Learning and Adaptation Patterns
- The system does not include built-in machine learning; however, task-based automation enables:
  - Iterative refinement of priorities and dependencies based on outcomes.
  - Historical review via TaskStatistics and timestamps to adapt future scheduling.
  - Integration with brain scenes to incorporate feedback loops into task execution decisions.

[No sources needed since this section provides conceptual guidance]

## Dependency Analysis
- TaskSystem depends on:
  - SiliconBeingBase (owner identity)
  - IStorage (persistence)
  - FileSystemStorage (default implementation)
- DefaultSiliconBeing depends on:
  - TaskSystem for scheduling
  - TimerSystem for time-based triggers
  - ContextManager for brain scenes
- TaskTool depends on:
  - ServiceLocator to resolve being and memory
  - TaskSystem for operations
- TaskController depends on:
  - ServiceLocator for being manager and skins
  - TaskSystem for listing tasks

```mermaid
graph LR
TS["TaskSystem"] --> SB["SiliconBeingBase"]
TS --> FS["FileSystemStorage"]
DSB["DefaultSiliconBeing"] --> TS
DSB --> TM["TimerSystem"]
TT["TaskTool"] --> TS
TC["TaskController"] --> TS
```

**Diagram sources**
- [TaskSystem.cs:227-284](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L284)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

**Section sources**
- [TaskSystem.cs:227-284](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L284)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [TaskTool.cs:22-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L369)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

## Performance Considerations
- Lock contention: All TaskSystem APIs are synchronized; keep operations fast and avoid long-running work inside locked sections.
- JSON serialization: FileSystemStorage writes entire lists on each change; consider batching or throttling frequent updates if needed.
- Dependency resolution: GetRunnableTasks iterates all tasks; for very large task sets, prefer structured dependency management and periodic cleanup.
- UI responsiveness: TaskController returns aggregated lists; pagination or filtering can improve performance for large datasets.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Cannot add dependency: The system reports “would create a circular dependency.” Use HasCircularDependency to validate before adding.
- Cannot update priority: Only pending tasks can have priority updated.
- Cannot delete task: Running tasks cannot be deleted; cancel or wait until completion.
- Storage failures: Load/Save log warnings; tasks revert to in-memory state if read/write fails.
- No tasks executed: Verify HasPendingTasks and GetRunnableTasks order; ensure dependencies are completed.

**Section sources**
- [TaskSystem.cs:506-520](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L506-L520)
- [TaskSystem.cs:571-585](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L571-L585)
- [TaskSystem.cs:647-679](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L647-L679)
- [TaskSystem.cs:286-313](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L286-L313)

## Conclusion
The task system provides a robust, persistent, and prioritized scheduling mechanism integrated into silicon being decision-making. It supports dependency modeling, circular dependency detection, and immediate persistence for reliability. Combined with the brain’s context manager and timer system, it enables practical task-based automation, monitoring, and adaptation patterns.

## Appendices

### API Reference: TaskTool Actions
- create: title, description, priority, dependencies
- list: status filter
- get: task_id
- complete: task_id
- fail: task_id, error
- cancel: task_id
- delete: task_id
- update_priority: task_id, priority
- add_dependency: task_id, dependency_id
- stats: none

**Section sources**
- [TaskTool.cs:44-96](file://src/SiliconLife.Default/Tools/TaskTool.cs#L44-L96)
- [TaskTool.cs:157-369](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L369)
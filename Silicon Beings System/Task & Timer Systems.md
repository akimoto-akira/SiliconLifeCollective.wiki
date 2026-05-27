# Task & Timer Systems

<cite>
**Referenced Files in This Document**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TaskEnumerator.cs](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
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
This document explains the task and timer management systems that coordinate agent activities across individual, collaborative, and personal scopes. It covers:
- TaskSystem for individual agent task execution
- TaskCenter for centralized task coordination
- TaskEnumerator for filtered task access
- TimerSystem for calendar-aware scheduled operations
- ProjectTaskSystem for collaborative project work
- WorkNoteSystem for personal and project task tracking

It also documents task prioritization, dependency resolution, concurrent execution patterns, examples of task creation and timer scheduling, and integration between systems that enable agents to balance multiple responsibilities.

## Project Structure
The task and timer systems live in the SiliconLife.Core project under SiliconBeing. They share a central coordination hub (TaskCenter) and integrate with storage abstractions for persistence. Timers rely on calendar resolvers and converters for scheduling. Work notes provide a page-based persistence layer for personal/project knowledge.

```mermaid
graph TB
subgraph "SiliconLife.Core/SiliconBeing"
TS["TaskSystem.cs"]
TC["TaskCenter.cs"]
TE["TaskEnumerator.cs"]
TIS["TimerSystem.cs"]
PTS["ProjectTaskSystem.cs"]
WNS["WorkNoteSystem.cs"]
WNE["WorkNoteEntry.cs"]
end
TS --> TC
TE --> TC
PTS --> TC
TIS --> TC
WNS --> WNE
```

**Diagram sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

**Section sources**
- [TaskSystem.cs:1-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L1-L631)
- [TaskCenter.cs:1-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L1-L302)
- [TaskEnumerator.cs:1-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L1-L301)
- [TimerSystem.cs:1-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L990)
- [ProjectTaskSystem.cs:1-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L1-L208)
- [WorkNoteSystem.cs:1-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L1-L226)
- [WorkNoteEntry.cs:1-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L1-L140)

## Core Components
- TaskSystem: Per-agent orchestration of task lifecycle (create, start, complete, fail, cancel, review, priority, dependencies).
- TaskCenter: Centralized, persisted task registry with filtering, dependency checks, and runnable task computation.
- TaskEnumerator: Filtered, owner-scoped enumerators for tasks (by status, priority, assignee, tool requirement, date range, search).
- TimerSystem: Calendar-aware scheduler supporting one-shot and recurring timers, with execution state tracking and callback hooks.
- ProjectTaskSystem: Project-scoped task creation, assignment, and lifecycle management.
- WorkNoteSystem: Page-based personal/project knowledge management with create/read/update/delete/search/list and directory generation.

**Section sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Architecture Overview
The systems are loosely coupled around TaskCenter as the central coordinator. TaskSystem and ProjectTaskSystem create and mutate tasks via TaskCenter. TaskEnumerator provides filtered views. TimerSystem persists and schedules operations independently but integrates via callbacks. WorkNoteSystem persists knowledge pages.

```mermaid
classDiagram
class TaskItem
class TaskStatistics
class TaskSystem
class TaskCenter
class TaskEnumerator
class TimerItem
class TimerStatistics
class TimerSystem
class ProjectTaskSystem
class WorkNoteSystem
class WorkNoteEntry
TaskSystem --> TaskCenter : "adds/updates/removes"
TaskEnumerator --> TaskCenter : "queries"
ProjectTaskSystem --> TaskCenter : "adds/updates/removes"
TimerSystem --> TaskCenter : "no direct ops"
TaskCenter --> TaskItem : "stores"
TaskSystem --> TaskStatistics : "reports"
TimerSystem --> TimerItem : "stores"
TimerSystem --> TimerStatistics : "reports"
WorkNoteSystem --> WorkNoteEntry : "persists"
```

**Diagram sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

## Detailed Component Analysis

### TaskSystem: Individual Agent Task Execution
- Responsibilities:
  - Create tasks with priority and optional dependencies
  - Start, complete, fail, cancel, submit for review, and rework tasks
  - Update priority and manage dependencies
  - Enumerate tasks for the owning being and compute runnable tasks
  - Track statistics and detect circular dependencies
- Key behaviors:
  - TaskItem encapsulates status, priority, dependencies, timestamps, and chat history cycles
  - TaskSystem delegates persistence and filtering to TaskCenter
  - Runnable tasks are determined by pending status and completed dependencies
  - ChatHistory cycles track transitions for audit/tracing

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant TSys as "TaskSystem"
participant TC as "TaskCenter"
Agent->>TSys : Create(title, description, priority, deps, assignee, executor)
TSys->>TC : AddTask(task)
TC-->>TSys : ok
Agent->>TSys : TryStartNext(beingId)
TSys->>TSys : GetRunnableTasks(beingId)
TSys->>TC : GetRunnableTasks(beingId)
TC-->>TSys : List<TaskItem>
TSys->>TSys : Pick first
TSys->>TC : UpdateTask(task.Start())
TC-->>TSys : ok
TSys-->>Agent : started
```

**Diagram sources**
- [TaskSystem.cs:297-388](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L297-L388)
- [TaskCenter.cs:243-257](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L243-L257)

**Section sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)

### TaskCenter: Centralized Task Coordination
- Responsibilities:
  - Persist tasks to storage and maintain in-memory cache
  - Provide filtered enumerations (by being, project, status, pending)
  - Compute runnable tasks considering dependencies
  - Expose continuation tasks for ongoing executions
- Design:
  - Uses concurrent dictionaries for thread-safe access
  - Loads tasks lazily from storage
  - Enforces dependency completeness before marking runnable

```mermaid
flowchart TD
Start(["Compute Runnable Tasks"]) --> Fetch["Fetch tasks for being"]
Fetch --> ForEach{"For each task"}
ForEach --> CheckStatus{"Status == Pending?"}
CheckStatus --> |No| Skip["Skip"]
CheckStatus --> |Yes| CheckDeps["Check dependencies completed"]
CheckDeps --> |No| Skip
CheckDeps --> |Yes| Add["Add to runnable list"]
Add --> Next["Next task"]
Skip --> Next
Next --> Sort["Sort by priority"]
Sort --> End(["Return runnable"])
```

**Diagram sources**
- [TaskCenter.cs:243-283](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L243-L283)

**Section sources**
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)

### TaskEnumerator: Filtered Task Access
- Responsibilities:
  - Provide owner-scoped enumerations (being or project)
  - Filter by status, priority, assignee, tool requirement, date range, and free-text search
  - Compute counts and statistics
- Usage:
  - TaskEnumeratorType distinguishes being vs project ownership
  - Internal dependency checks mirror TaskCenter logic

```mermaid
classDiagram
class TaskEnumerator {
+EnumerateAll() IEnumerable<TaskItem>
+EnumerateRunnable() IEnumerable<TaskItem>
+EnumerateByPriority(maxPriority) IEnumerable<TaskItem>
+EnumerateByStatus(status) IEnumerable<TaskItem>
+EnumeratePending() IEnumerable<TaskItem>
+EnumerateCompleted() IEnumerable<TaskItem>
+EnumerateFailed() IEnumerable<TaskItem>
+EnumerateTasksRequiringTool(toolName) IEnumerable<TaskItem>
+EnumerateByAssignee(assigneeId) IEnumerable<TaskItem>
+EnumerateByDateRange(start, end) IEnumerable<TaskItem>
+Search(text) IEnumerable<TaskItem>
+GetTaskCount() int
+GetPendingTaskCount() int
+GetRunnableTaskCount() int
+HasPendingTasks() bool
+HasRunnableTasks() bool
+GetHighPriorityTasks() IEnumerable<TaskItem>
+GetOverdueTasks() IEnumerable<TaskItem>
+GetStatistics() TaskStatistics
}
TaskEnumerator --> TaskCenter : "queries"
```

**Diagram sources**
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)

**Section sources**
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)

### TimerSystem: Calendar-Aware Scheduled Operations
- Responsibilities:
  - Create one-shot and recurring timers with calendar conditions
  - Persist timers and compute next occurrences via calendar resolver
  - Tick to trigger pending timers and advance recurring ones
  - Track execution state and chat history cycles per timer
  - Expose statistics and pending timers
- Integration:
  - Relies on injected calendar resolver and converter
  - Emits callback events with enriched calendar metadata

```mermaid
sequenceDiagram
participant Owner as "SiliconBeing"
participant T as "TimerSystem"
participant CR as "Calendar Resolver"
participant CC as "Calendar Converter"
participant CB as "Callbacks"
Owner->>T : CreateRecurring(name, calendarId, conditions)
T->>CR : Resolve next occurrence
CR-->>T : triggerTime
T->>T : Save()
Note over T : Active timers accumulate
Owner->>T : Tick()
T->>T : Find pending via pendingChecker
T->>T : Trigger()
T->>CC : Convert DateTime to components
CC-->>T : components
T->>CB : OnTimerTriggered(info)
T->>CR : Advance next occurrence (recurring)
T->>T : Save()
```

**Diagram sources**
- [TimerSystem.cs:577-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L948)

**Section sources**
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

### ProjectTaskSystem: Collaborative Project Work
- Responsibilities:
  - Create project tasks with assignee, executor, reviewer, priority, and dependencies
  - Update, assign/remove assignees, start, complete, fail, cancel, delete tasks
  - Report project-level statistics
- Integration:
  - All operations go through TaskCenter for persistence and filtering

```mermaid
sequenceDiagram
participant PM as "Project Manager"
participant PTS as "ProjectTaskSystem"
participant TC as "TaskCenter"
PM->>PTS : Create(title, description, assignee, executor, reviewer, priority, deps)
PTS->>TC : AddTask(task)
TC-->>PTS : ok
PM->>PTS : Assign(taskId, beingGuid)
PTS->>TC : UpdateTask(task.executor = beingGuid)
TC-->>PTS : ok
PM->>PTS : Start(taskId)
PTS->>TC : UpdateTask(task.Start())
TC-->>PTS : ok
```

**Diagram sources**
- [ProjectTaskSystem.cs:33-142](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L33-L142)
- [TaskCenter.cs:152-187](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L152-L187)

**Section sources**
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)

### WorkNoteSystem: Personal Task Tracking and Knowledge
- Responsibilities:
  - Create, read, update, delete, list, and search work note pages
  - Generate directory summaries for context
  - Enforce owner type and visibility semantics
- Data model:
  - WorkNoteEntry captures page-level metadata, content, authorship, and keywords

```mermaid
classDiagram
class WorkNoteSystem {
+PageCount int
+CreateNote(summary, content, keywords, visibility, authorGuid) WorkNoteEntry
+ReadNote(pageNumber) WorkNoteEntry?
+ReadNote(noteId) WorkNoteEntry?
+UpdateNote(pageNumber, content?, summary?, keywords?, modifiedByGuid) WorkNoteEntry
+DeleteNote(pageNumber) bool
+ListNotes() WorkNoteEntry[]
+GenerateDirectory() string
+SearchNotes(keyword, maxCount) WorkNoteEntry[]
}
class WorkNoteEntry {
+Id Guid
+PageNumber int
+Summary string
+Content string
+OwnerType WorkNoteOwnerType
+OwnerId string
+Visibility WorkNoteVisibility
+AuthorGuid Guid
+ModifiedByGuid Guid
+Version int
+Keywords string
}
WorkNoteSystem --> WorkNoteEntry : "persists/queries"
```

**Diagram sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

**Section sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

## Dependency Analysis
- TaskSystem and ProjectTaskSystem both depend on TaskCenter for persistence and filtering.
- TaskEnumerator depends on TaskCenter for queries and mirrors dependency logic.
- TimerSystem does not mutate tasks but relies on TaskCenter for task-related integrations (e.g., continuation tasks).
- WorkNoteSystem is independent of tasks and timers; it manages knowledge pages.

```mermaid
graph LR
TS["TaskSystem"] --> TC["TaskCenter"]
PTS["ProjectTaskSystem"] --> TC
TE["TaskEnumerator"] --> TC
TIS["TimerSystem"] -.-> TC
WNS["WorkNoteSystem"] -.-> WNE["WorkNoteEntry"]
```

**Diagram sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

**Section sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TaskCenter.cs:18-302](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L302)
- [TaskEnumerator.cs:20-301](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L301)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [ProjectTaskSystem.cs:16-208](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L208)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

## Performance Considerations
- TaskCenter uses concurrent collections for thread-safe access; ensure minimal contention by batching updates and avoiding frequent scans.
- Task enumeration filters are LINQ-based; prefer narrowing filters early (e.g., by status or owner) to reduce dataset sizes.
- TimerSystem ticks iterate pending timers; keep the number of active timers reasonable and leverage pendingChecker to minimize unnecessary processing.
- WorkNoteSystem operations are I/O bound; batch reads/writes and avoid excessive directory scans.

## Troubleshooting Guide
- Task creation fails silently:
  - Verify TaskCenter initialization and storage availability.
  - Check TaskSystem.Create logs for errors during AddTask.
- Cannot start a task:
  - Confirm dependencies are completed; use TaskCenter.GetRunnableTasks and TaskSystem.HasPendingTasks.
  - Ensure the being is the executor and task status is Pending.
- Circular dependency detected:
  - Use TaskSystem.HasCircularDependency to validate before adding; TaskEnumerator exposes AreDependenciesMet for project-level checks.
- Timer not triggering:
  - Confirm TimerStatus is Active and TriggerTime is in the past; use GetPendingTimers and Tick().
  - Validate calendar resolver and converter configuration.
- Work note not found:
  - Verify page number and owner type; use ReadNote(pageNumber) or ReadNote(noteId).
  - Ensure storage is initialized and accessible.

**Section sources**
- [TaskSystem.cs:595-629](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L595-L629)
- [TaskCenter.cs:243-293](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L243-L293)
- [TimerSystem.cs:696-719](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L696-L719)
- [WorkNoteSystem.cs:109-127](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L109-L127)

## Conclusion
The task and timer systems provide a cohesive framework for agent activity coordination:
- TaskSystem and ProjectTaskSystem manage lifecycle and collaboration
- TaskCenter centralizes persistence and filtering
- TaskEnumerator offers flexible, owner-scoped queries
- TimerSystem schedules operations using calendar-aware logic
- WorkNoteSystem supports personal and project knowledge management

Agents can balance multiple responsibilities by leveraging prioritization, dependency resolution, and filtered enumerations, while timers automate recurring operations and integrate with task execution through callbacks.
# Task and Timer Systems

<cite>
**Referenced Files in This Document**
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TaskCenter.cs](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs)
- [TaskEnumerator.cs](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [ProjectTaskTool.cs](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs)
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
This document explains the task and timer systems used by silicon beings to create, schedule, coordinate, and monitor asynchronous work. It covers:
- TaskSystem for creating and managing tasks with dependencies, priorities, and lifecycle transitions
- TimerSystem for calendar-based scheduling of one-shot and recurring operations
- TaskCenter as a centralized repository and coordinator for all tasks
- TaskEnumerator for filtered access to tasks by being or project scope
It also documents how beings use tools to interact with these systems, including examples for background tasks, recurring schedules, coordination across multiple concurrent operations, monitoring, error handling, and resource management.

## Project Structure
The task and timer subsystems are implemented in the core module and exposed via common tools:
- Core models and orchestration live under SiliconLife.Core/SiliconBeing
- Tools that expose actions to callers (including AI agents) live under SiliconLife.Common/Tools

```mermaid
graph TB
subgraph "Core"
TS["TaskSystem"]
TC["TaskCenter"]
TE["TaskEnumerator"]
PTS["ProjectTaskSystem"]
TMS["TimerSystem"]
end
subgraph "Common Tools"
TT["TaskTool"]
PTT["ProjectTaskTool"]
TM["TimerTool"]
end
TT --> TS
PTT --> PTS
TM --> TMS
TS --> TC
PTS --> TC
TE --> TC
```

**Diagram sources**
- [TaskSystem.cs:279-639](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L279-L639)
- [TaskCenter.cs:18-301](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L301)
- [TaskEnumerator.cs:20-288](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L288)
- [ProjectTaskSystem.cs:16-207](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L207)
- [TimerSystem.cs:455-989](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L989)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [ProjectTaskTool.cs:27-439](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L27-L439)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)

**Section sources**
- [TaskSystem.cs:279-639](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L279-L639)
- [TimerSystem.cs:455-989](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L989)
- [TaskCenter.cs:18-301](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L301)
- [TaskEnumerator.cs:20-288](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L288)
- [ProjectTaskSystem.cs:16-207](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L207)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)
- [ProjectTaskTool.cs:27-439](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L27-L439)

## Core Components
- TaskItem and TaskStatus define the task model and lifecycle states (Pending, Running, SubmittedForReview, UnderReview, Rework, Completed, Failed, Cancelled). Tasks support dependencies, priority ordering, timestamps, metadata, and chat history cycles for auditability.
- TaskSystem provides per-being APIs to create, query, start, complete, fail, cancel, update priority, manage dependencies, and submit for review. It delegates persistence and cross-being visibility to TaskCenter.
- TaskCenter is a singleton that persists tasks to storage, tracks known IDs, loads on demand, and computes runnable sets based on assignment and dependency completion.
- TaskEnumerator offers scoped queries (by being or project), filtering by status/priority/date range, search, and statistics.
- TimerSystem manages timers with calendar-based scheduling. Timers can be one-shot or recurring, support pause/resume/cancel/reset, and advance next trigger times using a calendar resolver. Tick() triggers pending timers and raises an event with enriched metadata.
- ProjectTaskSystem provides project-scoped task management (create, assign, start, complete, fail, cancel, delete) backed by TaskCenter.
- Tools (TaskTool, ProjectTaskTool, TimerTool) expose user-friendly actions for beings and external callers to interact with these systems.

**Section sources**
- [TaskSystem.cs:18-275](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L18-L275)
- [TaskCenter.cs:18-301](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L301)
- [TaskEnumerator.cs:20-288](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L288)
- [TimerSystem.cs:138-448](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L138-L448)
- [ProjectTaskSystem.cs:16-207](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L207)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)
- [ProjectTaskTool.cs:27-439](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L27-L439)

## Architecture Overview
High-level flow:
- Beings call Tool actions (TaskTool/ProjectTaskTool/TimerTool) which delegate to TaskSystem/ProjectTaskSystem/TimerSystem.
- TaskSystem and ProjectTaskSystem persist and coordinate tasks through TaskCenter.
- TimerSystem uses a calendar resolver and converter to compute next occurrences and raise OnTimerTriggered events when timers become due.

```mermaid
sequenceDiagram
participant Caller as "Caller (AI/Agent)"
participant Tool as "TaskTool / ProjectTaskTool"
participant TS as "TaskSystem / ProjectTaskSystem"
participant TC as "TaskCenter"
participant Storage as "IStorage"
Caller->>Tool : action=create/list/get/...
Tool->>TS : Create(...)/GetAll()/Start(...)
TS->>TC : AddTask()/UpdateTask()/GetRunnableTasks(...)
TC->>Storage : Write/Read/Delete
TC-->>TS : TaskItem(s)
TS-->>Tool : Result
Tool-->>Caller : Success/Failure response
```

**Diagram sources**
- [TaskTool.cs:103-140](file://src/SiliconLife.Common/Tools/TaskTool.cs#L103-L140)
- [ProjectTaskTool.cs:111-164](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L111-L164)
- [TaskSystem.cs:306-331](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L306-L331)
- [ProjectTaskSystem.cs:33-58](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L33-L58)
- [TaskCenter.cs:152-187](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L152-L187)

## Detailed Component Analysis

### Task System (TaskItem, TaskSystem, TaskCenter)
Key responsibilities:
- TaskItem encapsulates state transitions, dependency checks, and chat history cycles for auditing.
- TaskSystem exposes per-being operations: create, get, list, start, complete, fail, cancel, update priority, add/remove dependency, submit for review, and statistics.
- TaskCenter centralizes persistence, lazy loading, and runnable computation across all beings.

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
+Guid AssigneeGuid
+Guid ExecutorGuid
+Guid? ReviewerGuid
+string[] RequiredTools
+Guid CreatedByGuid
+ChatHistoryCycle[] ChatHistory
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
+SubmitForReview() void
+StartReview() void
+ReworkTask() void
}
class TaskSystem {
+Create(title, description, priority, dependencies, assigneeGuid, executorGuid) TaskItem
+Get(taskId) TaskItem?
+GetAll(status) TaskItem[]
+GetPending() TaskItem[]
+GetRunnableTasks(beingGuid) TaskItem[]
+TryStartNext(beingGuid, out task) bool
+HasPendingTasks(beingGuid) bool
+Start(taskId) bool
+Complete(taskId) void
+Fail(taskId, error) void
+Cancel(taskId) void
+SubmitForReview(taskId) bool
+UpdatePriority(taskId, newPriority) bool
+AddDependency(taskId, dependencyId) bool
+RemoveDependency(taskId, dependencyId) void
+Delete(taskId) bool
+Clear(status) void
+GetStatistics() TaskStatistics
+GetDependents(taskId) TaskItem[]
+HasCircularDependency(taskId, newDependencyId) bool
}
class TaskCenter {
+Initialize(storage) void
+AddTask(task) bool
+UpdateTask(task) bool
+RemoveTask(taskId) bool
+GetTask(taskId) TaskItem?
+GetAllTasks() IEnumerable~TaskItem~
+GetTasksForBeing(beingId) IEnumerable~TaskItem~
+GetTasksForProject(projectId) IEnumerable~TaskItem~
+GetPersonalTasks(beingId) IEnumerable~TaskItem~
+GetProjectTasks(projectId) IEnumerable~TaskItem~
+GetRunnableTasks(beingId) TaskItem[]
+GetContinuationTasks(beingId) TaskItem[]
+GetTasksByStatus(status) IEnumerable~TaskItem~
+HasPendingTasks(beingId) bool
+TaskCount int
+GetPendingTaskCount(beingId) int
}
TaskSystem --> TaskCenter : "uses"
ProjectTaskSystem --> TaskCenter : "uses"
TaskEnumerator --> TaskCenter : "queries"
```

**Diagram sources**
- [TaskSystem.cs:78-261](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L78-L261)
- [TaskSystem.cs:279-639](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L279-L639)
- [TaskCenter.cs:18-301](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L18-L301)
- [ProjectTaskSystem.cs:16-207](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L207)
- [TaskEnumerator.cs:20-288](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L288)

Lifecycle and priority handling:
- Lifecycle transitions: Pending -> Running -> (SubmittedForReview -> UnderReview -> Rework)* -> Completed | Failed | Cancelled. Submitting for review seals the current cycle and starts a new one.
- Priority: lower values mean higher priority; runnable tasks are ordered by priority then creation time.
- Dependencies: a task is runnable only if all dependencies are completed; circular dependency detection is provided.
- Cancellation: only pending tasks can be cancelled; running tasks cannot be cancelled directly via TaskSystem.Cancel.
- Results processing: results are captured via task completion/failure and persisted; chat history cycles record execution phases.

Error handling and resource management:
- Failures set status to Failed with an error message and timestamp.
- Deletions are blocked while tasks are running.
- TaskCenter persists each task individually and lazily loads them from storage.

Concrete usage patterns:
- Creating a background task: call TaskSystem.Create with title, description, optional priority and dependencies. The tool TaskTool wraps this via action=create.
- Starting work: call TryStartNext or Start to transition to Running.
- Completing or failing: call Complete or Fail to finalize.
- Coordinating multiple operations: use dependencies to enforce order; use GetDependents to understand impact.

**Section sources**
- [TaskSystem.cs:177-261](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L177-L261)
- [TaskSystem.cs:306-331](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L306-L331)
- [TaskSystem.cs:383-426](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L383-L426)
- [TaskSystem.cs:432-472](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L432-L472)
- [TaskSystem.cs:474-522](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L474-L522)
- [TaskSystem.cs:539-572](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L539-L572)
- [TaskCenter.cs:243-283](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L243-L283)
- [TaskTool.cs:163-181](file://src/SiliconLife.Common/Tools/TaskTool.cs#L163-L181)
- [TaskTool.cs:254-319](file://src/SiliconLife.Common/Tools/TaskTool.cs#L254-L319)
- [TaskTool.cs:321-341](file://src/SiliconLife.Common/Tools/TaskTool.cs#L321-L341)
- [TaskTool.cs:361-410](file://src/SiliconLife.Common/Tools/TaskTool.cs#L361-L410)

### Timer System (TimerItem, TimerSystem)
Key responsibilities:
- TimerItem represents a scheduled operation with type (Once/Recurring), status (Active/Paused/Triggered/Cancelled), calendar conditions, and execution state tracking.
- TimerSystem creates one-shot and recurring timers, persists them, and advances next occurrence using a calendar resolver. Tick() triggers pending timers, updates state, and raises OnTimerTriggered with enriched metadata.

```mermaid
flowchart TD
Start([Tick Entry]) --> FindPending["Find timers where pendingChecker(timer) is true"]
FindPending --> ForEach{"Any pending?"}
ForEach --> |No| End([Return empty])
ForEach --> |Yes| Trigger["timer.Trigger()<br/>Record LastTriggeredAt, TimesTriggered++"]
Trigger --> EmitEvent["Invoke OnTimerTriggered(info)<br/>Enrich metadata with calendar components"]
EmitEvent --> RecurringCheck{"Type == Recurring<br/>and Status == Active?"}
RecurringCheck --> |Yes| Advance["nextTime = _calendarResolver(TriggerTime, CalendarId, Conditions)"]
Advance --> NextTimeFound{"nextTime.HasValue?"}
NextTimeFound --> |Yes| SetNext["Set TriggerTime = nextTime"]
NextTimeFound --> |No| CancelTimer["Set Status = Cancelled"]
RecurringCheck --> |No| SaveState["Persist changes"]
SetNext --> SaveState
CancelTimer --> SaveState
SaveState --> ReturnTriggered["Return triggered list"]
ReturnTriggered --> End
```

**Diagram sources**
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [TimerSystem.cs:256-375](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L256-L375)

Scheduling and recurrence:
- One-shot timers transition to Triggered after firing.
- Recurring timers advance their next TriggerTime using the calendar resolver; if unresolvable, they are cancelled.
- Pause/Resume controls activation; Resume recalculates next occurrence if overdue.

Monitoring and error handling:
- Statistics provide counts by status and next trigger time.
- Errors during callback invocation are swallowed to avoid breaking the tick loop.
- Persistence errors are logged without halting operations.

Concrete usage patterns:
- Scheduling a one-shot alarm: use TimerTool action=create_once with calendar_id and calendar_conditions.
- Scheduling recurring operations: use TimerTool action=create_recurring with calendar conditions.
- Checking triggers: call TimerTool action=tick to process pending timers.

**Section sources**
- [TimerSystem.cs:577-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L646)
- [TimerSystem.cs:725-772](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L725-L772)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:345-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L345-L361)

### Task Center (Centralized Coordination)
Responsibilities:
- Singleton registry of tasks with persistent storage via IStorage.
- Lazy loading of tasks by ID; scanning known IDs at initialization.
- Filtering by being/project and computing runnable sets based on assignment and dependency completion.

Operational notes:
- AddTask/UpdateTask/RemoveTask persist immediately.
- GetRunnableTasks returns tasks assigned to a being that are Pending and have all dependencies Completed, ordered by priority.
- HasPendingTasks and GetPendingTaskCount support quick checks.

**Section sources**
- [TaskCenter.cs:51-84](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L51-L84)
- [TaskCenter.cs:152-204](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L152-L204)
- [TaskCenter.cs:243-283](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L243-L283)

### Task Enumerator (Filtered Access)
Responsibilities:
- Scoped enumeration for a being or project.
- Filters by status, priority, date range, required tools, assignee, and free-text search.
- Provides convenience methods like GetHighPriorityTasks and GetOverdueTasks.

Usage:
- Construct TaskEnumerator for a being or project and use Enumerate* methods to retrieve subsets efficiently.

**Section sources**
- [TaskEnumerator.cs:20-288](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L20-L288)

### Project Task System
Responsibilities:
- Project-scoped task creation, assignment, lifecycle control, and statistics.
- Persists changes via TaskCenter.

Use cases:
- Create tasks within a project space, assign executors/reviewers, and track progress.

**Section sources**
- [ProjectTaskSystem.cs:16-207](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L16-L207)

## Dependency Analysis
Component relationships:
- TaskTool and ProjectTaskTool depend on TaskSystem and ProjectTaskSystem respectively.
- Both TaskSystem and ProjectTaskSystem depend on TaskCenter for persistence and cross-entity visibility.
- TaskEnumerator depends on TaskCenter for querying.
- TimerTool depends on TimerSystem for scheduling and triggering.

```mermaid
graph LR
TT["TaskTool"] --> TS["TaskSystem"]
PTT["ProjectTaskTool"] --> PTS["ProjectTaskSystem"]
TS --> TC["TaskCenter"]
PTS --> TC
TE["TaskEnumerator"] --> TC
TM["TimerTool"] --> TMS["TimerSystem"]
```

**Diagram sources**
- [TaskTool.cs:103-140](file://src/SiliconLife.Common/Tools/TaskTool.cs#L103-L140)
- [ProjectTaskTool.cs:111-164](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L111-L164)
- [TaskSystem.cs:306-331](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L306-L331)
- [ProjectTaskSystem.cs:33-58](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L33-L58)
- [TaskCenter.cs:152-187](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L152-L187)
- [TaskEnumerator.cs:55-84](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L55-L84)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerSystem.cs:577-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L646)

**Section sources**
- [TaskTool.cs:103-140](file://src/SiliconLife.Common/Tools/TaskTool.cs#L103-L140)
- [ProjectTaskTool.cs:111-164](file://src/SiliconLife.Common/Tools/ProjectTaskTool.cs#L111-L164)
- [TaskSystem.cs:306-331](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L306-L331)
- [ProjectTaskSystem.cs:33-58](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L33-L58)
- [TaskCenter.cs:152-187](file://src/SiliconLife.Core/SiliconBeing/TaskCenter.cs#L152-L187)
- [TaskEnumerator.cs:55-84](file://src/SiliconLife.Core/SiliconBeing/TaskEnumerator.cs#L55-L84)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerSystem.cs:577-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L646)

## Performance Considerations
- TaskCenter lazy-loads tasks by ID and scans known IDs at initialization to avoid loading all tasks into memory upfront.
- Runnable task computation filters by assignment and dependency completion; consider indexing or caching strategies if the number of tasks grows large.
- TimerSystem Tick() iterates active timers and invokes callbacks; ensure callbacks are lightweight and handle exceptions gracefully to prevent blocking subsequent timers.
- Persisting every change (tasks and timers) ensures durability but may incur I/O overhead; batch operations where possible at higher layers.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Task not found: Ensure the task exists and belongs to the caller’s scope. Use TaskTool get or TaskEnumerator Search to verify.
- Cannot cancel a non-pending task: Only Pending tasks can be cancelled. Transition to Running first if necessary.
- Circular dependency detected: Use TaskSystem.HasCircularDependency before adding dependencies to avoid deadlocks.
- Timer not triggering: Verify calendar_id and calendar_conditions resolve to a valid next occurrence; check TimerSystem.GetStatistics().NextTrigger and logs.
- Timer resume advanced unexpectedly: If a recurring timer is resumed past its TriggerTime, it will be rescheduled to the next valid occurrence.

**Section sources**
- [TaskTool.cs:321-341](file://src/SiliconLife.Common/Tools/TaskTool.cs#L321-L341)
- [TaskTool.cs:384-410](file://src/SiliconLife.Common/Tools/TaskTool.cs#L384-L410)
- [TimerTool.cs:278-287](file://src/SiliconLife.Common/Tools/TimerTool.cs#L278-L287)
- [TimerSystem.cs:745-772](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L745-L772)
- [TimerSystem.cs:954-973](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L954-L973)

## Conclusion
The task and timer systems provide a robust foundation for asynchronous work and scheduled operations. TaskSystem and ProjectTaskSystem offer clear lifecycles, dependency management, and prioritization, while TaskCenter centralizes coordination and persistence. TimerSystem enables precise calendar-based scheduling with rich metadata and extensibility. Together with the tools, they allow beings to create background tasks, schedule recurring operations, coordinate complex workflows, and monitor outcomes effectively.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Concrete Examples

- Background task creation and completion:
  - Create a task via TaskTool action=create with title and optional priority.
  - Start the task using TaskSystem.Start or TryStartNext.
  - Mark as completed or failed using TaskTool actions complete/fail.

- Scheduling recurring operations:
  - Use TimerTool action=create_recurring with calendar_id and calendar_conditions to define periodic triggers.
  - Monitor upcoming triggers via TimerTool stats or TimerSystem.GetStatistics.
  - Process triggers by calling TimerTool action=tick.

- Coordinating multiple concurrent operations:
  - Define dependencies between tasks to enforce ordering.
  - Use TaskSystem.GetDependents to assess downstream impact.
  - Leverage TaskEnumerator to filter tasks by status, priority, or assignee for dashboards and automation.

- Monitoring and resource management:
  - Use TaskSystem.GetStatistics and TaskEnumerator.GetStatistics for overview metrics.
  - Use TimerSystem.GetStatistics to track active timers and next trigger.
  - Handle failures by recording error messages and transitioning to terminal states.

[No sources needed since this section provides general guidance]
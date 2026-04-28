# Timer System

<cite>
**Referenced Files in This Document**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
The Timer System provides robust, calendar-aware scheduling for timed events, recurring tasks, and time-based automation across silicon beings. It supports flexible date handling via calendar systems and an interval-based resolver, integrates with task management and work notes, and exposes a web controller and tool interface for administration and monitoring. The system emphasizes correctness, resilience, and extensibility through pluggable resolvers and converters.

## Project Structure
The Timer System spans several assemblies:
- Core scheduling and execution logic in the Core assembly
- Calendar resolution and conversion utilities in the Common assembly
- Web UI and API in the Default assembly
- Tool integration in the Common Tools assembly
- Supporting systems for tasks and work notes in the Core assembly
- Runtime orchestration in the Core assembly

```mermaid
graph TB
subgraph "Core"
TS["TimerSystem.cs"]
TI["TimerItem"]
TE["TimerExecution"]
IDS["IncompleteDate.cs"]
TSK["TaskSystem.cs"]
WNS["WorkNoteSystem.cs"]
ML["MainLoop.cs"]
SBM["SiliconBeingManager.cs"]
end
subgraph "Common"
CTR["CalendarTimerResolvers.cs"]
TT["TimerTool.cs"]
end
subgraph "Default"
TC["TimerController.cs"]
TVM["TimerViewModel.cs"]
end
TS --> CTR
TT --> TS
TC --> TS
SBM --> TS
ML --> SBM
TS --> TSK
TS --> WNS
```

**Diagram sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

**Section sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

## Core Components
- TimerItem: Encapsulates a single timer’s state, conditions, and execution metadata.
- TimerSystem: Central scheduler coordinating creation, persistence, ticking, and callbacks.
- TimerExecution: Per-trigger execution record with messages and state.
- CalendarNextOccurrenceResolver: Pluggable resolver for computing next occurrences across calendars and intervals.
- CalendarDateTimeConverter: Extracts calendar components for contextual metadata.
- TimerPendingChecker: Standard predicate for determining pending timers.
- IncompleteDate: Flexible date/time abstraction supporting partial specifications and range expansion.
- TimerTool: CLI-like tool for timer operations.
- TimerController: Web API/controller for listing timers and execution history.
- TaskSystem and WorkNoteSystem: Related systems for task-based automation and knowledge-backed notes.

**Section sources**
- [TimerSystem.cs: TimerItem:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs: TimerSystem:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerSystem.cs: TimerExecution:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Architecture Overview
The Timer System is integrated into the runtime loop and managed by the SiliconBeingManager. Each being hosts its own TimerSystem instance. Creation and scheduling rely on pluggable resolvers and converters. Execution triggers callbacks that can coordinate with other systems (tasks, work notes). The web layer surfaces timer lists and execution details.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant BE as "SiliconBeingBase"
participant TS as "TimerSystem"
participant RES as "CalendarNextOccurrenceResolver"
participant CB as "OnTimerTriggered"
ML->>SBM : "Tick(deltaTime)"
SBM->>BE : "Execute(deltaTime)"
BE->>TS : "Tick()"
TS->>TS : "Evaluate pending timers"
TS->>RES : "Resolve next occurrence (recurring)"
RES-->>TS : "Next DateTime or null"
TS->>CB : "Invoke with TimerCallbackInfo"
CB-->>TS : "Handled"
TS-->>BE : "Return triggered timers"
BE-->>SBM : "Done"
SBM-->>ML : "Done"
```

**Diagram sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)

## Detailed Component Analysis

### TimerSystem
- Responsibilities:
  - Create one-shot and recurring timers with calendar-based conditions.
  - Persist timers to storage and restore on startup.
  - Tick method evaluates pending timers, triggers them, and advances recurring timers.
  - Expose statistics and next-trigger queries.
  - Manage pause/resume/cancel/reset/update/delete operations.
- Key behaviors:
  - Uses a pending checker to determine readiness.
  - Uses a resolver to compute next trigger time for recurring timers.
  - Emits a callback with enriched calendar metadata for downstream consumers.
  - Prevents duplicate triggers within the same cycle via LastTriggeredAt.

```mermaid
classDiagram
class TimerItem {
+Guid Id
+string Name
+string? Description
+TimerType Type
+TimerStatus Status
+DateTime TriggerTime
+string CalendarId
+Dictionary~string,int~ CalendarConditions
+int TimesTriggered
+DateTime CreatedAt
+DateTime? LastTriggeredAt
+Dictionary~string,string~ Metadata
+TimerExecutionState ExecutionState
+int CurrentStep
+int MaxSteps
+string? CurrentExecutionFile
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+Reset() void
+GetTimeUntilNextTrigger() TimeSpan?
+GetExecutionHistory() TimerExecution[]
+GetExecution(Guid) TimerExecution?
}
class TimerSystem {
-SiliconBeingBase _owner
-IStorage _storage
-string _storageKey
-object _lock
-CalendarNextOccurrenceResolver _calendarResolver
-CalendarDateTimeConverter _calendarConverter
-TimerPendingChecker _pendingChecker
-TimerItem[] _timers
-Action[] _callbacks
+CreateOneShot(...)
+CreateRecurring(...)
+Get(Guid) TimerItem?
+GetAll(TimerStatus?) TimerItem[]
+GetActive() TimerItem[]
+HasPendingTimers() bool
+GetPendingTimers() TimerItem[]
+Pause(Guid) void
+Resume(Guid) void
+Cancel(Guid) void
+Reset(Guid) void
+UpdateTriggerTime(Guid, DateTime) bool
+Delete(Guid) bool
+Clear(TimerStatus?) void
+Tick() TimerItem[]
+GetStatistics() TimerStatistics
+GetNextTimer() TimerItem?
+Save() void
}
class TimerExecution {
+Guid ExecutionId
+Guid TimerId
+string TimerName
+DateTime TriggeredAt
+DateTime? CompletedAt
+TimerExecutionState State
+int CurrentStep
+ChatMessage[] Messages
+string FilePath
+Load(string) TimerExecution?
+Save() void
}
TimerSystem --> TimerItem : "manages"
TimerSystem --> TimerExecution : "creates/loads"
```

**Diagram sources**
- [TimerSystem.cs:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerSystem.cs:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)

**Section sources**
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:976-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L976-L1011)

### Timer Resolution Mechanism
- CalendarNextOccurrenceResolver:
  - Supports “interval” calendar for fixed time spans.
  - Delegates to CalendarBase.FromDateTime for real calendars.
  - Separates time-of-day conditions from date conditions and searches day-by-day.
- CalendarDateTimeConverter:
  - Extracts calendar components for metadata enrichment.
- TimerPendingChecker:
  - Standard predicate checks Active status and ShouldTrigger.

```mermaid
flowchart TD
Start(["Anchor Time"]) --> CheckCal["Check calendarId"]
CheckCal --> |interval| Interval["Compute interval TimeSpan<br/>Add to anchor"]
CheckCal --> |real calendar| Calendar["Build registry"]
Calendar --> TimeOnly{"Time-only conditions?"}
TimeOnly --> |Yes| TodayOrNext["Today at TOD if > anchor else tomorrow"]
TimeOnly --> |No| Search["Day-by-day search<br/>Match date conditions"]
Search --> Found{"Match found?"}
Found --> |Yes| Combine["Combine matched date + time-of-day"]
Found --> |No| Limit{"Exceeded limit?"}
Limit --> |No| NextDay["Advance candidate by 1 day"] --> Search
Limit --> |Yes| ReturnNull["Return null"]
Interval --> ReturnDT["Return DateTime"]
TodayOrNext --> ReturnDT
Combine --> ReturnDT
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:96-110](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L110)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)

### IncompleteDate Integration
- IncompleteDate allows flexible date specifications (year required; month/day/hour/minute/second optional).
- Useful for expressing recurring patterns like “first day of month at 8:00” or “every 30 minutes”.
- Supports range computation and expansion to finer granularity for exploration or UI rendering.

Practical usage patterns:
- Monthly recurrences: specify year and month; use TimerSystem with a calendar resolver to compute next occurrence.
- Daily at specific time: specify hour/minute/second; use time-only resolver path.
- Interval-based automation: use calendarId “interval” with days/hours/minutes/seconds.

**Section sources**
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)

### Timer Creation and Scheduling Algorithms
- One-shot timers:
  - Compute first trigger via resolver.
  - Set Type to Once and Status to Active.
- Recurring timers:
  - Compute first trigger via resolver.
  - Set Type to Recurring; after each trigger, compute next occurrence via resolver.
- Pending evaluation:
  - Uses TimerPendingChecker to filter Active timers whose TriggerTime has been reached and cycle has not yet triggered.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TS as "TimerSystem"
participant RES as "CalendarNextOccurrenceResolver"
Caller->>TS : "CreateOneShot(name, calendarId, conditions)"
TS->>RES : "Resolve(anchor=now, calendarId, conditions)"
RES-->>TS : "DateTime?"
TS-->>Caller : "TimerItem or null"
Caller->>TS : "CreateRecurring(name, calendarId, conditions)"
TS->>RES : "Resolve(anchor=now, calendarId, conditions)"
RES-->>TS : "DateTime?"
TS-->>Caller : "TimerItem or null"
```

**Diagram sources**
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)

**Section sources**
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)

### Execution Coordination and Callbacks
- OnTick:
  - Evaluates pending timers and triggers them.
  - Collects triggered timers and advances recurring ones using resolver.
  - Emits OnTimerTriggered with enriched metadata (calendar components).
- TimerExecution:
  - Persists execution context and messages for auditing and replay.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant RES as "CalendarNextOccurrenceResolver"
participant CB as "OnTimerTriggered"
TS->>TS : "Tick()"
TS->>TS : "For each pending : Trigger()"
TS->>RES : "Resolve(nextAfter=TriggerTime, calendarId, conditions)"
RES-->>TS : "Next DateTime or null"
TS->>CB : "Invoke(TimerCallbackInfo with calendar metadata)"
TS-->>TS : "Save() if triggered"
```

**Diagram sources**
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:917-943](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L917-L943)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)

**Section sources**
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)

### Web Integration and Tooling
- TimerTool:
  - Provides actions: create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick.
  - Parses calendar_conditions and maps to integer dictionaries.
- TimerController:
  - Lists timers across beings or a specific being.
  - Renders execution history and messages for a timer execution.

```mermaid
sequenceDiagram
participant Client as "Client"
participant TC as "TimerController"
participant SBM as "SiliconBeingManager"
participant TS as "TimerSystem"
Client->>TC : "GET /api/timers/list?beingId=..."
TC->>SBM : "GetBeing(beingId)"
SBM-->>TC : "SiliconBeingBase"
TC->>TS : "GetAll()"
TS-->>TC : "List<TimerItem>"
TC-->>Client : "JSON timers"
```

**Diagram sources**
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerTool.cs:106-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L142)

**Section sources**
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)

### Integration with Task Management and Work Notes
- TaskSystem:
  - Complements timers by providing task dependencies, priorities, and execution states.
  - Timer triggers can coordinate with task scheduling (e.g., start a task on trigger).
- WorkNoteSystem:
  - Enables time-stamped notes and knowledge-backed automation around timer events.

```mermaid
graph LR
TS["TimerSystem"] -- "triggered" --> TSK["TaskSystem"]
TS -- "triggered" --> WNS["WorkNoteSystem"]
TSK --> WNS
```

**Diagram sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

**Section sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Dependency Analysis
- Coupling:
  - TimerSystem depends on IStorage for persistence and on pluggable delegates for resolution and conversion.
  - TimerTool and TimerController depend on TimerSystem and the calendar registry.
- Cohesion:
  - TimerSystem encapsulates scheduling logic; CalendarTimerResolvers encapsulate calendar-specific logic.
- External dependencies:
  - CalendarBase registry for calendar conversions.
  - Storage abstractions for persistence.

```mermaid
graph TB
TS["TimerSystem.cs"] --> RES["CalendarTimerResolvers.cs"]
TS --> ST["IStorage"]
TT["TimerTool.cs"] --> TS
TC["TimerController.cs"] --> TS
SBM["SiliconBeingManager.cs"] --> TS
ML["MainLoop.cs"] --> SBM
TS --> TSK["TaskSystem.cs"]
TS --> WNS["WorkNoteSystem.cs"]
```

**Diagram sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

**Section sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)

## Performance Considerations
- Locking:
  - TimerSystem uses a dedicated lock for thread-safe operations on timer lists and persistence.
- Persistence:
  - Save occurs after batched ticks and on state changes to minimize IO overhead.
- Resolution:
  - Calendar resolution performs day-by-day search with a bounded limit; interval resolution is O(1).
- Runtime integration:
  - MainLoop executes Tick on temporary threads with timeouts and circuit breakers to prevent starvation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Resolver returns null:
  - Indicates conditions cannot be satisfied (e.g., invalid interval, impossible date/time combination).
  - Check calendarId and component conditions.
- Duplicate triggers:
  - Ensure LastTriggeredAt prevents re-triggering within the same cycle.
- Timer not triggering:
  - Verify Active status and that TriggerTime has passed.
  - Confirm pending checker logic and ShouldTrigger behavior.
- Execution persistence:
  - TimerExecution persists to JSON; ensure directory exists and file writes succeed.

**Section sources**
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)

## Conclusion
The Timer System offers a flexible, extensible foundation for time-based automation across calendars and intervals. Its pluggable resolvers enable diverse scheduling semantics, while tight integration with task management and work notes supports comprehensive time-driven workflows. The web and tool interfaces provide practical operational capabilities, and the runtime integration ensures robust, monitored execution.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- One-shot timer (Gregorian):
  - Conditions: month=1, day=1, hour=8
  - Create via TimerTool or TimerSystem with calendarId “gregorian”
  - Trigger: Jan 1st at 08:00 (next occurrence computed by resolver)

- Recurring timer (Chinese lunar):
  - Conditions: month=1, day=1, hour=8
  - Create via TimerTool or TimerSystem with calendarId “chinese_lunar”
  - Trigger: Lunar New Year at 08:00; next occurrence auto-computed

- Interval timer:
  - Conditions: days=2, hours=1
  - Create via TimerTool or TimerSystem with calendarId “interval”
  - Trigger: Every 2 days and 1 hour

- Pause/resume:
  - Pause a timer, then resume; if overdue, next occurrence recomputed

- Web UI:
  - Navigate to timers list; view execution history and messages for a specific execution

**Section sources**
- [TimerTool.cs:153-201](file://src/SiliconLife.Common/Tools/TimerTool.cs#L153-L201)
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerController.cs:169-234](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L169-L234)
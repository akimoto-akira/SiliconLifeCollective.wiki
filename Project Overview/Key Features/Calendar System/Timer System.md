# Timer System

<cite>
**Referenced Files in This Document**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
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
This document explains the Timer System that powers calendar-aware scheduling for silicon beings. It covers how timers resolve against different calendar systems, how timers integrate with silicon beings’ autonomous operations, and how the TimerTool and Web UI enable creation, management, and inspection of timers. Practical examples demonstrate setting one-shot and recurring timers, configuring recurring schedules across calendars, and understanding timer accuracy and performance characteristics.

## Project Structure
The Timer System spans three layers:
- Core model and logic: TimerSystem, TimerItem, TimerExecution, and supporting enums.
- Calendar integration: CalendarTimerResolvers and CalendarBase define resolvers, converters, and calendar registries.
- Tooling and UI: TimerTool exposes CLI-like operations; TimerController and views render the Web UI for timer management.

```mermaid
graph TB
subgraph "Core"
TS["TimerSystem.cs"]
TI["TimerItem.cs"]
TE["TimerExecution.cs"]
end
subgraph "Calendar Integration"
CTR["CalendarTimerResolvers.cs"]
CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"]
CL["ChineseLunarCalendar.cs"]
end
subgraph "Tooling & UI"
TT["TimerTool.cs"]
TC["TimerController.cs"]
TVM["TimerViewModel.cs"]
TV["TimerView.cs"]
end
TS --> CTR
CTR --> CB
CB --> GC
CB --> CL
TT --> TS
TC --> TS
TC --> CB
TV --> TC
TVM --> TC
```

**Diagram sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)
- [TimerView.cs:18-226](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L18-L226)

**Section sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)
- [TimerView.cs:18-226](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L18-L226)

## Core Components
- TimerItem: Encapsulates a single timer’s identity, schedule, status, and execution metadata. It determines readiness to trigger and updates state upon firing.
- TimerSystem: Central scheduler that persists timers, resolves next occurrences via calendar resolvers, and raises events for triggered timers.
- TimerExecution: Captures per-run execution context, messages, and state for auditing and replay.
- TimerTool: Command-style tool for creating, listing, pausing/resuming, cancelling, deleting, and checking timers.
- Web UI: TimerController and views expose listing, execution history, and message inspection for timer runs.

Key capabilities:
- One-shot and recurring timers.
- Calendar-aware scheduling via resolvers and converters.
- Pending-checking logic and robust Tick() orchestration.
- Execution history and message pairing for tool calls/results.

**Section sources**
- [TimerSystem.cs: TimerItem:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs: TimerSystem:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerSystem.cs: TimerExecution:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [TimerView.cs:18-226](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L18-L226)

## Architecture Overview
The TimerSystem delegates calendar resolution to pluggable delegates injected at construction. These delegates:
- CalendarNextOccurrenceResolver: Computes the next DateTime satisfying conditions from an anchor time.
- CalendarDateTimeConverter: Produces calendar component values for the current moment.
- TimerPendingChecker: Decides if a timer qualifies as pending.

```mermaid
classDiagram
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(...)
+CreateRecurring(...)
+GetAll(status)
+GetActive()
+HasPendingTimers()
+GetPendingTimers()
+Pause(resume, cancel, delete, reset)
+UpdateTriggerTime(...)
+Tick() TimerItem[]
+GetStatistics()
+GetNextTimer()
}
class TimerItem {
+Guid Id
+string Name
+TimerType Type
+TimerStatus Status
+DateTime TriggerTime
+string CalendarId
+Dictionary~string,int~ CalendarConditions
+int TimesTriggered
+DateTime CreatedAt
+DateTime? LastTriggeredAt
+Dictionary~string,string~ Metadata
+ShouldTrigger() bool
+Trigger()
+Pause()
+Resume()
+Cancel()
+Reset()
+GetTimeUntilNextTrigger() TimeSpan?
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
+Save()
+static Load(filePath) TimerExecution?
}
class CalendarNextOccurrenceResolver
class CalendarDateTimeConverter
class TimerPendingChecker
TimerSystem --> TimerItem : "manages"
TimerSystem --> TimerExecution : "records"
TimerSystem --> CalendarNextOccurrenceResolver : "uses"
TimerSystem --> CalendarDateTimeConverter : "uses"
TimerSystem --> TimerPendingChecker : "uses"
```

**Diagram sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerSystem.cs:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)

## Detailed Component Analysis

### TimerSystem Implementation
- Construction: Requires owner, storage, and three delegates. Loads persisted timers and normalizes triggered recurring timers back to active.
- Creation: CreateOneShot and CreateRecurring compute the first TriggerTime using the resolver and add the timer to storage.
- Tick orchestration: Identifies pending timers, marks them triggered, enriches callback metadata with calendar components, invokes subscribers, and for recurring timers, computes the next TriggerTime.
- Persistence: Save/Load to/from storage keyed by a stable storage key.
- Utilities: GetNextTimer, GetStatistics, and various mutation APIs (Pause, Resume, Cancel, Delete, Reset, UpdateTriggerTime).

```mermaid
sequenceDiagram
participant Core as "TimerSystem"
participant Resolver as "CalendarNextOccurrenceResolver"
participant Converter as "CalendarDateTimeConverter"
participant Sub as "OnTimerTriggered Subscriber"
Core->>Core : "HasPendingTimers()"
Core->>Core : "GetPendingTimers()"
loop For each pending timer
Core->>Core : "timer.Trigger()"
Core->>Converter : "FromDateTime(now)"
Converter-->>Core : "calendarComponents"
Core->>Sub : "OnTimerTriggered(info)"
end
alt Recurring timer
Core->>Resolver : "Resolve(next occurrence)"
Resolver-->>Core : "nextTime"
Core->>Core : "Update TriggerTime"
end
Core->>Core : "Save()"
```

**Diagram sources**
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:917-943](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L917-L943)
- [TimerSystem.cs:947-961](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L947-L961)

**Section sources**
- [TimerSystem.cs:523-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L523-L550)
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:976-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L976-L1011)

### Timer Resolution Mechanisms and Calendar Integration
- CalendarNextOccurrenceResolver: For “interval” calendar, computes next occurrence from TimeSpan conditions. For real calendars, performs day-by-day search using CalendarBase.FromDateTime and matches date-level components while applying time-of-day offsets.
- CalendarDateTimeConverter: Converts the current DateTime into calendar components for metadata enrichment.
- TimerPendingChecker: Standard logic checks Active status and ShouldTrigger().

```mermaid
flowchart TD
Start(["Anchor Time"]) --> CheckCal["Is calendarId 'interval'?"]
CheckCal --> |Yes| Interval["Compute interval from days/hours/minutes/seconds"]
CheckCal --> |No| Registry["Build calendar registry"]
Registry --> Lookup["Lookup calendar by ID"]
Lookup --> |Not found| Null["Return null"]
Lookup --> |Found| TimeOnly["Are conditions only time components?"]
TimeOnly --> |Yes| TodayTOD["Set candidate to today at time-of-day"]
TodayTOD --> |Later than anchor| Done["Return todayTOD"]
TodayTOD --> |Else| NextDay["Set candidate to tomorrow at time-of-day"]
TimeOnly --> |No| Search["Iterate days from anchor"]
Search --> Limit["Up to a safe limit"]
Limit --> Match["Match date-level components via FromDateTime"]
Match --> Found["Return candidate.Date + time-of-day"]
Found --> Done
Null --> Done
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:96-110](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L110)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [CalendarTimerResolvers.cs:148-156](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L148-L156)
- [CalendarTimerResolvers.cs:158-175](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L158-L175)

**Section sources**
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [GregorianCalendar.cs:63-72](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L63-L72)
- [ChineseLunarCalendar.cs:142-156](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L142-L156)

### TimerTool Functionality and User Interface
- Tool definition: Exposes actions for creating one-shot/recurring timers, listing, retrieving, pausing/resuming, cancelling, deleting, viewing statistics, and ticking.
- Parameter schema: Enumerates calendar IDs from the registry and documents condition semantics per calendar.
- Human-readable descriptions: Uses calendar Localize or interval phrase builder for friendly summaries.
- Web UI: TimerController lists timers across beings or a specific being, renders calendar names and descriptions, and provides execution history and message streams. TimerView renders cards with status badges and links to execution details.

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "TimerTool"
participant Being as "SiliconBeingBase"
participant TS as "TimerSystem"
User->>Tool : "Execute(action=create_recurring, params...)"
Tool->>Being : "Get TimerSystem"
Tool->>TS : "CreateRecurring(name, calendar_id, conditions)"
TS-->>Tool : "TimerItem?"
Tool-->>User : "Success with ID and next trigger"
```

**Diagram sources**
- [TimerTool.cs:106-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L142)
- [TimerTool.cs:178-201](file://src/SiliconLife.Common/Tools/TimerTool.cs#L178-L201)
- [TimerSystem.cs:639-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L639-L668)

**Section sources**
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)
- [TimerView.cs:18-226](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L18-L226)

### Practical Examples

- Set a one-shot timer in the Gregorian calendar:
  - Conditions: hour and minute (e.g., daily at 8:00).
  - Action: create_once with calendar_id “gregorian” and conditions.
  - Outcome: Timer triggers once at the next matching time.

- Create a recurring timer for a Chinese lunar date:
  - Conditions: month and day (e.g., first day of first lunar month).
  - Action: create_recurring with calendar_id “chinese_lunar” and conditions.
  - Outcome: Timer repeats yearly on the lunar new year date.

- Configure an interval-based recurring timer:
  - Conditions: days, hours, minutes, seconds (e.g., every 2 hours).
  - Action: create_recurring with calendar_id “interval” and conditions.
  - Outcome: Timer fires at fixed intervals.

- Manage timer execution across calendars:
  - Use the Web UI to inspect calendar descriptions and localized conditions.
  - Navigate to execution history and messages to review tool call/result pairs.

**Section sources**
- [TimerTool.cs:76-84](file://src/SiliconLife.Common/Tools/TimerTool.cs#L76-L84)
- [TimerController.cs:126-151](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L126-L151)
- [TimerView.cs:186-224](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L186-L224)

## Dependency Analysis
- TimerSystem depends on:
  - CalendarNextOccurrenceResolver and CalendarDateTimeConverter for scheduling and metadata.
  - TimerPendingChecker for pending evaluation.
  - Storage for persistence.
- TimerTool depends on:
  - TimerSystem for operations.
  - CalendarBase registry for available calendar IDs and localization.
- Web UI depends on:
  - TimerController for data retrieval.
  - CalendarBase for localized calendar names and descriptions.

```mermaid
graph LR
TT["TimerTool.cs"] --> TS["TimerSystem.cs"]
TC["TimerController.cs"] --> TS
TC --> CB["CalendarBase.cs"]
TS --> CTR["CalendarTimerResolvers.cs"]
CTR --> CB
CB --> GC["GregorianCalendar.cs"]
CB --> CL["ChineseLunarCalendar.cs"]
TV["TimerView.cs"] --> TC
TVM["TimerViewModel.cs"] --> TC
```

**Diagram sources**
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [TimerView.cs:18-226](file://src/SiliconLife.Default/Web/Views/TimerView.cs#L18-L226)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)

**Section sources**
- [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- [TimerTool.cs:25-442](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:18-492](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L492)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

## Performance Considerations
- Tick complexity: Linear in the number of pending timers. Pending evaluation is O(1) per timer; resolver invocation occurs only for recurring timers post-trigger.
- Calendar resolution cost:
  - Interval calendar: constant-time arithmetic.
  - Real calendars: day-by-day search bounded by a safe limit to avoid excessive iterations.
- Storage I/O: Save/load operations occur on creation, update, and after Tick; batching operations inside a lock minimizes contention.
- Accuracy:
  - Gregorian timers align with standard calendar semantics.
  - Chinese lunar timers rely on precomputed lunar data tables; precision depends on the underlying conversion routines.
  - Interval timers provide deterministic periodicity.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Resolver returns null:
  - Symptom: Cannot create timer; resolver returned null for calendar.
  - Cause: Conditions cannot be satisfied (e.g., invalid component values).
  - Fix: Adjust calendar_conditions to valid values for the chosen calendar.

- Timer not triggering:
  - Verify status is Active and ShouldTrigger() conditions are met.
  - Confirm LastTriggeredAt is not masking the current cycle.

- Recurring timer stuck:
  - After Resume, if TriggerTime is in the past, the system recomputes next occurrence; if unresolved, the timer is cancelled.

- Execution history missing:
  - Ensure TimerItem.CurrentExecutionFile is set and JSON files exist; the system scans for execution records.

**Section sources**
- [TimerSystem.cs:603-608](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L603-L608)
- [TimerSystem.cs:777-789](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L777-L789)
- [TimerSystem.cs:231-258](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L231-L258)
- [TimerSystem.cs:265-297](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L265-L297)

## Conclusion
The Timer System provides a flexible, calendar-aware scheduling engine integrated into silicon beings’ autonomy. Through pluggable resolvers and converters, it supports diverse calendars and interval-based scheduling. TimerTool and the Web UI offer practical ways to manage timers and inspect execution details. Correct configuration of calendar conditions and awareness of resolution limits ensure reliable, accurate timer behavior across different calendar contexts.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API and Operation Reference
- TimerTool actions:
  - create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick.
- Parameters:
  - action, name, calendar_id, calendar_conditions, timer_id, status.
- Calendar IDs:
  - Derived from CalendarBase registry plus “interval”.

**Section sources**
- [TimerTool.cs:47-104](file://src/SiliconLife.Common/Tools/TimerTool.cs#L47-L104)
- [TimerTool.cs:433-440](file://src/SiliconLife.Common/Tools/TimerTool.cs#L433-L440)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
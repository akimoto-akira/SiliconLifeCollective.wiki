# Timer and Resolver System

<cite>
**Referenced Files in This Document**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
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
This document explains the timer and resolver system that powers time-based scheduling and automation across multiple calendar systems. It covers how timers are created, managed, and triggered; how calendar-specific resolvers compute next occurrences; and how the system integrates with silicon being routines, project deadlines, and work note timelines. Practical examples demonstrate recurring events, one-time triggers, and conditional scheduling. The document also addresses performance, memory management, scalability, and common scheduling scenarios such as daily routines, monthly reviews, and cultural festival celebrations.

## Project Structure
The timer system spans three layers:
- Core: TimerSystem and related types define the scheduling engine and persistence.
- Common: Calendar infrastructure defines calendar abstractions and resolvers.
- Default: Tools and web controllers expose APIs and UI for managing timers.

```mermaid
graph TB
subgraph "Core"
TS["TimerSystem.cs"]
TI["TimerItem"]
TStats["TimerStatistics"]
TCB["TimerCallbackInfo"]
end
subgraph "Common"
CB["CalendarBase.cs"]
GCal["GregorianCalendar.cs"]
CLun["ChineseLunarCalendar.cs"]
CHist["ChineseHistoricalCalendar.cs"]
CRT["CalendarTimerResolvers.cs"]
end
subgraph "Default"
TT["TimerTool.cs"]
TC["TimerController.cs"]
end
TS --> CRT
CRT --> CB
CB --> GCal
CB --> CLun
CB --> CHist
TT --> TS
TC --> TS
```

**Diagram sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [TimerTool.cs:25-442](file://src/SiliconLife.Default/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:19-493](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L19-L493)

**Section sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [TimerTool.cs:25-442](file://src/SiliconLife.Default/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:19-493](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L19-L493)

## Core Components
- TimerItem: Encapsulates a single timer’s state, conditions, and execution metadata.
- TimerSystem: Manages creation, persistence, pending detection, and triggering of timers.
- CalendarNextOccurrenceResolver: Computes the next DateTime that satisfies calendar conditions.
- CalendarDateTimeConverter: Converts a DateTime into calendar component values for context.
- TimerPendingChecker: Determines if a timer qualifies as pending.
- TimerTool and TimerController: Provide CLI-like tool actions and web endpoints for timer management.

Key capabilities:
- One-shot and recurring timers.
- Calendar-agnostic condition matching via resolvers.
- Execution history and stepwise processing.
- Persistence and concurrency protection via locking.

**Section sources**
- [TimerSystem.cs:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [TimerTool.cs:25-442](file://src/SiliconLife.Default/Tools/TimerTool.cs#L25-L442)
- [TimerController.cs:19-493](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L19-L493)

## Architecture Overview
The system separates concerns across layers:
- Core TimerSystem orchestrates scheduling and persistence.
- Common Calendar infrastructure provides calendar abstraction and resolver logic.
- Default layer exposes management via tools and web controllers.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "TimerTool"
participant Being as "SiliconBeingBase"
participant Sys as "TimerSystem"
participant Res as "CalendarNextOccurrenceResolver"
participant Cal as "CalendarBase"
Caller->>Tool : "create_recurring" with {name, calendar_id, calendar_conditions}
Tool->>Being : resolve TimerSystem
Tool->>Sys : CreateRecurring(name, calendar_id, conditions)
Sys->>Res : Compute next trigger time
Res->>Cal : ResolveCalendar(...)
Cal-->>Res : next DateTime
Res-->>Sys : next DateTime
Sys-->>Tool : TimerItem
Tool-->>Caller : success response
```

**Diagram sources**
- [TimerTool.cs:178-201](file://src/SiliconLife.Default/Tools/TimerTool.cs#L178-L201)
- [TimerSystem.cs:639-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L639-L668)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

## Detailed Component Analysis

### TimerSystem: Scheduling Engine
Responsibilities:
- Create one-shot and recurring timers with calendar conditions.
- Persist timers to storage and reload on startup.
- Detect pending timers and trigger them.
- Manage pause/resume/cancel/reset lifecycle.
- Provide statistics and execution history access.

Processing logic highlights:
- Pending check combines active status, trigger time, and last-trigger guard.
- Recurring timers defer advancing TriggerTime to the resolver during Tick.
- Execution history scanning supports both new and legacy file naming.

```mermaid
classDiagram
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(name, calendarId, conditions)
+CreateRecurring(name, calendarId, conditions)
+GetAll(status)
+GetActive()
+HasPendingTimers()
+GetPendingTimers()
+Pause(timerId)
+Resume(timerId)
+Cancel(timerId)
+Save()
+Tick()
+GetStatistics()
}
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
+ShouldTrigger()
+Trigger()
+Pause()
+Resume()
+Cancel()
+Reset()
+GetTimeUntilNextTrigger()
+GetExecutionHistory()
+GetExecution(executionId)
}
class TimerStatistics {
+int Total
+int Active
+int Paused
+int Triggered
+int Cancelled
+DateTime? NextTrigger
+Dictionary~string,int~ ByCalendar
}
class TimerCallbackInfo {
+Guid TimerId
+string TimerName
+string CalendarId
+int TimesTriggered
+Dictionary~string,string~ Metadata
}
TimerSystem --> TimerItem : "manages"
TimerSystem --> TimerStatistics : "produces"
TimerSystem --> TimerCallbackInfo : "emits"
```

**Diagram sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [TimerSystem.cs:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)
- [TimerSystem.cs:402-470](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L402-L470)

**Section sources**
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerSystem.cs:718-741](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L718-L741)
- [TimerSystem.cs:747-794](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L747-L794)
- [TimerSystem.cs:315-343](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L315-L343)

### CalendarTimerResolvers: Resolver and Converter Factory
Responsibilities:
- Provide CalendarNextOccurrenceResolver that resolves next occurrence for any calendar.
- Provide CalendarDateTimeConverter that converts DateTime to calendar components.
- Provide TimerPendingChecker with standard pending logic.
- Support virtual “interval” calendar for fixed time intervals.

Resolver behavior:
- Interval calendar: computes next trigger by adding TimeSpan derived from conditions.
- Real calendars: performs day-by-day search using CalendarBase.FromDateTime and checks date-level conditions; time-of-day is applied from hour/minute/second conditions.

```mermaid
flowchart TD
Start(["ResolveCalendar(anchor, calendar, conditions)"]) --> CheckTimeOnly{"Time-only conditions?"}
CheckTimeOnly --> |Yes| TodayTOD["Compute today@TOD"]
TodayTOD --> TodayTODgtAnchor{"today@TOD > anchor?"}
TodayTODgtAnchor --> |Yes| ReturnToday["Return today@TOD"]
TodayTODgtAnchor --> |No| ReturnTomorrow["Return tomorrow@TOD"]
CheckTimeOnly --> |No| Search["candidate = anchor.Date + 1<br/>limit = anchor.Date + 400 days"]
Search --> Loop{"candidate <= limit?"}
Loop --> |Yes| GetComps["components = calendar.FromDateTime(candidate)"]
GetComps --> Match{"Matches date conditions?"}
Match --> |Yes| ApplyTOD["Return candidate.Date + TOD"]
Match --> |No| Advance["candidate = candidate.AddDays(1)"]
Advance --> Loop
Loop --> |No| Null["Return null"]
```

**Diagram sources**
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [CalendarTimerResolvers.cs:148-175](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L148-L175)

**Section sources**
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:63-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L63-L79)
- [CalendarTimerResolvers.cs:85-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L85-L94)
- [CalendarTimerResolvers.cs:96-110](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L110)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)

### CalendarBase and Built-in Calendars
CalendarBase defines the contract for calendar systems and builds a registry of supported calendars. Gregorian, Chinese Lunar, and Chinese Historical calendars are among those included.

Highlights:
- GregorianCalendar: year, month, day, hour, minute, second, weekday.
- ChineseLunarCalendar: year, month, day, isLeap, plus time components.
- ChineseHistoricalCalendar: year, month, day, plus dynasty/era metadata and time components.

These calendars are consumed by resolvers to convert dates and localize conditions.

**Section sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

### TimerTool: Management Actions
Provides CLI-like actions for timer management:
- create_once, create_recurring
- list, get
- pause, resume, cancel, delete
- stats, tick

It parses calendar_conditions, validates parameters, and calls TimerSystem methods. It also localizes calendar descriptions for user-friendly output.

**Section sources**
- [TimerTool.cs:25-442](file://src/SiliconLife.Default/Tools/TimerTool.cs#L25-L442)
- [TimerTool.cs:153-201](file://src/SiliconLife.Default/Tools/TimerTool.cs#L153-L201)
- [TimerTool.cs:203-263](file://src/SiliconLife.Default/Tools/TimerTool.cs#L203-L263)
- [TimerTool.cs:316-359](file://src/SiliconLife.Default/Tools/TimerTool.cs#L316-L359)

### TimerController: Web API and UI
Exposes endpoints for listing timers, viewing execution history, and inspecting execution messages. It aggregates timers across beings and renders localized calendar descriptions.

Key routes:
- GET /api/timers/list
- GET /timer-executions/{timerId}
- GET /api/timer-executions/list
- GET /timer-execution/{executionId}
- GET /api/timer-execution/messages

**Section sources**
- [TimerController.cs:64-125](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L64-L125)
- [TimerController.cs:170-235](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L170-L235)
- [TimerController.cs:237-441](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L237-L441)

## Dependency Analysis
The system exhibits clean separation of concerns:
- TimerSystem depends on IStorage for persistence and delegates calendar resolution to injected resolvers.
- CalendarTimerResolvers depend on CalendarBase registry to resolve real calendars and on interval logic for virtual calendars.
- TimerTool and TimerController depend on TimerSystem and use CalendarBase for localization.

```mermaid
graph LR
TS["TimerSystem.cs"] --> CRT["CalendarTimerResolvers.cs"]
CRT --> CB["CalendarBase.cs"]
CB --> GCal["GregorianCalendar.cs"]
CB --> CLun["ChineseLunarCalendar.cs"]
CB --> CHist["ChineseHistoricalCalendar.cs"]
TT["TimerTool.cs"] --> TS
TC["TimerController.cs"] --> TS
```

**Diagram sources**
- [TimerSystem.cs:533-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L550)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [TimerTool.cs:106-142](file://src/SiliconLife.Default/Tools/TimerTool.cs#L106-L142)
- [TimerController.cs:64-92](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L64-L92)

**Section sources**
- [TimerSystem.cs:533-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L550)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [TimerTool.cs:106-142](file://src/SiliconLife.Default/Tools/TimerTool.cs#L106-L142)
- [TimerController.cs:64-92](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L64-L92)

## Performance Considerations
- Resolution bounds: Calendar resolution searches up to a fixed number of days to avoid excessive computation.
- Pending evaluation: Pending checker short-circuits inactive timers and uses precise ShouldTrigger logic.
- Concurrency: TimerSystem uses a lock around mutating operations to prevent race conditions.
- Persistence: Save/load operations are explicit and guarded by try/catch to avoid runtime failures.
- Execution history: Scanning execution files is optimized by sorting and early termination; legacy filename support is retained with fallback scanning.

Recommendations:
- Prefer interval calendar for high-frequency, simple periodic tasks to minimize per-tick computation.
- Use targeted calendar conditions to reduce search windows (e.g., specify month/day along with time).
- Batch operations (list, stats) by filtering status to reduce overhead.
- Monitor NextTrigger statistics to identify hotspots and adjust scheduling.

**Section sources**
- [CalendarTimerResolvers.cs:130-131](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L130-L131)
- [TimerSystem.cs:718-741](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L718-L741)
- [TimerSystem.cs:577-587](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L587)

## Troubleshooting Guide
Common issues and resolutions:
- Resolver returns null: Indicates conditions cannot be met (e.g., impossible date/time combination). Verify calendar_id and conditions.
- Timer not triggering: Check Status, TriggerTime, and LastTriggeredAt. Use GetPendingTimers and stats to diagnose.
- Resume with missed occurrences: For recurring timers, resume recomputes next trigger if past due; otherwise cancels if unresolved.
- Execution history missing: Ensure CurrentExecutionFile is set and JSON files exist; legacy filenames are supported with fallback scanning.

Operational tips:
- Use TimerTool stats and list to inspect system health.
- Inspect execution messages via TimerController endpoints for detailed logs.
- Validate calendar conditions against the target calendar’s component set.

**Section sources**
- [TimerSystem.cs:644-648](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L644-L648)
- [TimerSystem.cs:777-794](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L777-L794)
- [TimerSystem.cs:227-297](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L227-L297)
- [TimerController.cs:202-235](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L202-L235)

## Conclusion
The timer and resolver system provides a flexible, extensible foundation for time-based automation across diverse calendar systems. Its modular design allows new calendars to be integrated via CalendarBase, while CalendarTimerResolvers encapsulate resolution logic. The combination of TimerSystem, TimerTool, and TimerController delivers robust management and observability for silicon being routines, project deadlines, and work note timelines.

## Appendices

### Practical Examples and Scenarios
- Daily routine (Gregorian): Set hour/minute for a recurring timer to run at a specific time each day.
- Monthly review (Gregorian): Set month/day with hour/minute for a recurring timer on a specific calendar date.
- Lunar festival (Chinese Lunar): Use chinese_lunar calendar with month/day conditions; leap month is supported.
- Cultural anniversary (Chinese Historical): Use chinese_historical calendar with appropriate dynasty/era context.
- Fixed interval maintenance (interval): Use days/hours/minutes/seconds to schedule periodic tasks.

Integration touchpoints:
- Silicon being routines: Use recurring timers to orchestrate tool calls and workflows.
- Project deadlines: Create one-shot timers to trigger deadline reminders or cleanup tasks.
- Work note timelines: Track execution history and messages for auditability and debugging.

**Section sources**
- [TimerTool.cs:406-431](file://src/SiliconLife.Default/Tools/TimerTool.cs#L406-L431)
- [TimerController.cs:127-168](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L127-L168)
- [ChineseLunarCalendar.cs:68-77](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L68-L77)
- [ChineseHistoricalCalendar.cs:54-64](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L54-L64)
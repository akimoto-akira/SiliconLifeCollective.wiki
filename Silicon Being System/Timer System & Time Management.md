# Timer System & Time Management

<cite>
**Referenced Files in This Document**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs)
- [CalendarBase.cs](file://src/SiliconLife.Default/Calendar/CalendarBase.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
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
This document explains the silicon being timer system and temporal management. It covers how timers enable time-based scheduling, periodic actions, and temporal awareness across silicon beings. It documents the TimerSystem class, timer creation and scheduling algorithms, temporal event handling, timer types (one-shot, recurring), precision and accuracy characteristics, persistence and drift considerations, synchronization across multiple beings, integration with external time systems and cultural calendars, and how temporal awareness influences behavior and decision-making.

## Project Structure
The timer system spans core runtime and default calendar/storage implementations:
- Core runtime and abstractions: TimerSystem, MainLoop, TickObject, SiliconBeingBase, IncompleteDate
- Default calendar integration: CalendarBase and CalendarTimerResolvers
- Persistence: ITimeStorage and FileSystemStorage/FileSystemTimeStorage
- Tooling: TimerTool for user/operator interaction
- Temporal context: Calendar components and interval-based scheduling

```mermaid
graph TB
subgraph "Core Runtime"
TS["TimerSystem<br/>TimerItem, TimerStatistics"]
ML["MainLoop<br/>TickObject"]
SB["SiliconBeingBase"]
ID["IncompleteDate"]
end
subgraph "Default Calendar"
CB["CalendarBase"]
CR["CalendarTimerResolvers"]
end
subgraph "Persistence"
IS["ITimeStorage"]
FS["FileSystemStorage"]
FTS["FileSystemTimeStorage"]
end
subgraph "Tooling"
TT["TimerTool"]
end
TS --> CR
CR --> CB
TS --> IS
IS --> FS
IS --> FTS
TS --> SB
TS --> ML
TT --> TS
ID --> IS
```

**Diagram sources**
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingBase.cs:19-41](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L41)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)

**Section sources**
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingBase.cs:19-41](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L41)
- [IncompleteDate.cs:27-169](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L169)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)

## Core Components
- TimerSystem: Central scheduler for calendar-aware timers per silicon being. Supports one-shot and recurring timers, persistence, pause/resume/cancel/reset, and event callbacks.
- TimerItem: Encapsulates timer identity, type, status, trigger time, calendar context, and lifecycle metadata.
- TimerStatistics: Aggregated metrics for monitoring timer health and workload.
- TimerCallbackInfo: Event payload enriched with calendar context for downstream handlers.
- CalendarTimerResolvers: Bridges TimerSystem with calendar systems via resolvers and converters; supports interval-based timers and generic calendar resolution.
- CalendarBase: Abstraction for calendar systems; provides component mapping, localization, and formatting.
- TimerTool: Operator-facing tool to create/list/manage timers and inspect statistics.
- Persistence: IStorage/ITimeStorage with FileSystemStorage and FileSystemTimeStorage for durable timer state and time-indexed records.
- MainLoop/TickObject: Execution backbone; timers are checked during tick cycles.

Key capabilities:
- Calendar-aware scheduling: Gregorian, Chinese lunar, and interval calendars supported.
- Precision and accuracy: Determined by underlying clock and scheduling cadence; timers avoid duplicate triggers via LastTriggeredAt.
- Temporal context: Calendar components are injected into trigger events for richer behavior.
- Multi-being synchronization: Each being maintains its own TimerSystem instance; cross-being coordination requires explicit inter-beings communication.

**Section sources**
- [TimerSystem.cs:102-270](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L102-L270)
- [TimerSystem.cs:275-343](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L275-L343)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [TimerTool.cs:22-439](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L439)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)

## Architecture Overview
The timer system is integrated into the main tick loop and calendar subsystem, with persistence layered beneath.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "TimerTool"
participant Being as "SiliconBeingBase"
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant Cal as "CalendarBase"
participant Store as "IStorage"
Caller->>Tool : "create_once/create_recurring"
Tool->>TS : "CreateOneShot/CreateRecurring(name, calendarId, conditions)"
TS->>CR : "calendarResolver(now, calendarId, conditions)"
CR->>Cal : "ResolveCalendar/ResolveInterval"
Cal-->>CR : "next DateTime?"
CR-->>TS : "next DateTime"
TS->>Store : "Save()"
TS-->>Tool : "TimerItem"
Tool-->>Caller : "Success response"
Note over TS,Cal : "During Tick() : TS checks pending timers and triggers via calendar resolver"
```

**Diagram sources**
- [TimerTool.cs:150-198](file://src/SiliconLife.Default/Tools/TimerTool.cs#L150-L198)
- [TimerSystem.cs:472-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L472-L541)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)

**Section sources**
- [TimerTool.cs:150-198](file://src/SiliconLife.Default/Tools/TimerTool.cs#L150-L198)
- [TimerSystem.cs:472-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L472-L541)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [FileSystemStorage.cs:74-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L74-L84)

## Detailed Component Analysis

### TimerSystem: Scheduling and Lifecycle
- Responsibilities:
  - Create one-shot and recurring timers with calendar conditions.
  - Persist timers to storage and restore on initialization.
  - Compute pending timers and trigger them deterministically.
  - Advance recurring timers using calendar resolvers.
  - Emit OnTimerTriggered with enriched calendar context.
  - Manage pause/resume/cancel/reset/update/delete operations.
- Scheduling algorithm:
  - Pending check uses a TimerPendingChecker that verifies Active status, trigger time, and prevents duplicate triggers via LastTriggeredAt.
  - Recurring timers update TriggerTime after each trigger using the calendar resolver anchored at the previous trigger time.
- Precision and accuracy:
  - Accuracy depends on the underlying clock and MainLoop cadence. Duplicate-trigger prevention ensures idempotency within a single cycle.
- Temporal context:
  - Calendar components are injected into TimerCallbackInfo metadata for downstream handlers to make culturally aware decisions.

```mermaid
classDiagram
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(name, calendarId, conditions) TimerItem?
+CreateRecurring(name, calendarId, conditions) TimerItem?
+Get(id) TimerItem?
+GetAll(status) List<TimerItem>
+GetActive() List<TimerItem>
+HasPendingTimers() bool
+GetPendingTimers() List<TimerItem>
+Pause(id) void
+Resume(id) void
+Cancel(id) void
+Reset(id) void
+UpdateTriggerTime(id, time) bool
+Delete(id) bool
+Clear(status) void
+Tick() List<TimerItem>
+GetStatistics() TimerStatistics
+GetNextTimer() TimerItem?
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
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+Reset() void
+GetTimeUntilNextTrigger() TimeSpan?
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
- [TimerSystem.cs:102-270](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L102-L270)
- [TimerSystem.cs:275-343](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L275-L343)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

**Section sources**
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [TimerSystem.cs:102-270](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L102-L270)
- [TimerSystem.cs:275-343](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L275-L343)

### Timer Types and Creation
- One-shot timers:
  - Trigger once when calendar conditions are met from the current time forward.
  - After trigger, status transitions to Triggered and the timer remains persisted.
- Recurring timers:
  - Trigger repeatedly; after each trigger, the next occurrence is computed via the calendar resolver anchored at the previous trigger time.
  - If the resolver cannot compute the next time, the timer is cancelled.

```mermaid
flowchart TD
Start(["Create Timer"]) --> ChooseType{"Timer Type?"}
ChooseType --> |One-shot| CreateOnce["Compute next trigger via resolver"]
ChooseType --> |Recurring| CreateRecur["Compute next trigger via resolver"]
CreateOnce --> SaveOnce["Persist and save"]
CreateRecur --> SaveRecur["Persist and save"]
SaveOnce --> End(["Ready"])
SaveRecur --> End
```

**Diagram sources**
- [TimerSystem.cs:472-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L472-L541)
- [TimerSystem.cs:772-842](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L772-L842)

**Section sources**
- [TimerSystem.cs:472-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L472-L541)
- [TimerSystem.cs:772-842](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L772-L842)

### Calendar-Based Scheduling and Resolvers
- Resolver responsibilities:
  - CalendarNextOccurrenceResolver: Given an anchor time and calendar conditions, returns the next DateTime satisfying the conditions.
  - CalendarDateTimeConverter: Converts a DateTime into calendar components for context enrichment.
  - TimerPendingChecker: Standard logic checks Active status and ShouldTrigger().
- Implementation highlights:
  - Interval calendar: Directly computes next occurrence from time-span conditions (days/hours/minutes/seconds).
  - Real calendars: Day-by-day search using CalendarBase.FromDateTime to match date-level components; time-of-day is applied to the matched date.

```mermaid
flowchart TD
A["Anchor Time + Conditions"] --> B{"calendarId == 'interval'?"}
B --> |Yes| C["ResolveInterval: add TimeSpan"]
B --> |No| D["ResolveCalendar: day-by-day search"]
D --> E{"Matches date conditions?"}
E --> |Yes| F["Apply time-of-day -> next DateTime"]
E --> |No| G["Advance day and repeat"]
C --> H["Return next DateTime"]
F --> H
G --> D
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarTimerResolvers.cs:96-110](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L96-L110)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L112-L146)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)

### Persistence and Storage
- TimerSystem persists all timers under a dedicated storage key and restores them on initialization.
- ITimeStorage extends IStorage with time-indexed writes and IncompleteDate support for range queries.
- FileSystemStorage stores single-line JSON per key; FileSystemTimeStorage organizes time-indexed entries by year/month/day/hour/minute/second.

```mermaid
classDiagram
class IStorage {
<<interface>>
+Read~T~(key) T?
+Write(key, data) void
+Exists(key) bool
+Delete(key) void
}
class ITimeStorage {
<<interface>>
+Write(key, DateTime, data) void
+Write(key, IncompleteDate, data) void
}
class FileSystemStorage {
-string _baseDirectory
+Read~T~(key) T?
+Write(key, data) void
+Exists(key) bool
+Delete(key) void
}
class FileSystemTimeStorage {
-string _baseDirectory
+Write(key, DateTime, data) void
+Write(key, IncompleteDate, data) void
+Read~T~(key, start, end) IEnumerable~T~
+Delete(key, start, end) void
}
ITimeStorage <|.. FileSystemTimeStorage
IStorage <|.. FileSystemStorage
IStorage <|.. ITimeStorage
```

**Diagram sources**
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)

**Section sources**
- [TimerSystem.cs:425-460](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L425-L460)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)

### Temporal Automation and Decision Making
- Temporal context enrichment:
  - TimerCallbackInfo includes calendarId and calendar.{component} metadata for downstream handlers to adapt behavior according to cultural or astronomical calendars.
- Practical examples:
  - Daily/weekly/monthly reminders aligned with local calendars.
  - Recurring maintenance windows respecting holiday calendars.
  - Behavior adjustments based on seasonal or era-specific components.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant Handler as "Timer Callback Handler"
participant CalCtx as "Calendar Context"
TS->>TS : "Tick() evaluates pending timers"
TS->>TS : "Trigger() updates state"
TS->>Handler : "OnTimerTriggered(TimerCallbackInfo)"
Handler->>CalCtx : "Read calendarId and calendar.{component} metadata"
Handler-->>Handler : "Make decisions based on calendar context"
```

**Diagram sources**
- [TimerSystem.cs:790-816](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L790-L816)

**Section sources**
- [TimerSystem.cs:790-816](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L790-L816)

### Integration with External Time Systems and Cultural Calendars
- External time systems:
  - Timers are scheduled against wall-clock time; calendar resolvers translate logical conditions into concrete instants.
- Cultural calendars:
  - Gregorian, Chinese lunar, and many others are supported via CalendarBase implementations and registry-driven resolution.
- Temporal context awareness:
  - Handlers receive calendar components enabling culturally appropriate behavior (e.g., honoring local holidays or seasonal observances).

**Section sources**
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [TimerSystem.cs:790-816](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L790-L816)

### Temporal Awareness and Behavior Influence
- Temporal awareness allows silicon beings to:
  - Schedule meaningful activities aligned with cultural or astronomical cycles.
  - React to recurring events (e.g., festivals, seasons) with context-aware responses.
  - Coordinate with other beings by aligning schedules to shared calendars.
- Decision-making:
  - Handlers can branch logic based on calendar components (e.g., weekday vs weekend, month-specific observances).

[No sources needed since this section synthesizes behavioral implications without analyzing specific files]

## Dependency Analysis
The timer system exhibits clean separation of concerns:
- TimerSystem depends on:
  - CalendarTimerResolvers for scheduling logic.
  - IStorage for persistence.
  - SiliconBeingBase for owner identity.
- CalendarTimerResolvers depend on CalendarBase registry for calendar-specific resolution.
- TimerTool orchestrates user operations and delegates to TimerSystem.
- MainLoop drives Tick() invocations that process pending timers.

```mermaid
graph LR
TT["TimerTool"] --> TS["TimerSystem"]
TS --> CR["CalendarTimerResolvers"]
CR --> CB["CalendarBase"]
TS --> IS["IStorage"]
TS --> SB["SiliconBeingBase"]
ML["MainLoop"] --> TS
TS --> TC["TimerCallbackInfo"]
```

**Diagram sources**
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)
- [TimerSystem.cs:350-423](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L423)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [MainLoop.cs:266-268](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L266-L268)

**Section sources**
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)
- [TimerSystem.cs:350-423](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L423)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [MainLoop.cs:266-268](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L266-L268)

## Performance Considerations
- Tick cadence:
  - MainLoop determines how often TimerSystem.Tick() runs; frequent ticks increase scheduling responsiveness but may raise overhead.
- Pending evaluation:
  - Pending timers are filtered using a simple predicate; keep condition sets minimal and avoid excessive timers for predictable performance.
- Calendar resolution:
  - Real-calendar resolution performs day-by-day search; complex conditions or long-range searches can be more expensive.
- Concurrency:
  - TimerSystem uses a lock around operations; keep handler logic fast to minimize contention.
- Persistence:
  - Save operations occur on create/pause/resume/cancel/reset/delete/trigger; batch operations where possible to reduce I/O.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Timer not triggering:
  - Verify status is Active and TriggerTime is in the past; check LastTriggeredAt to ensure no duplicate-trigger prevention is active.
  - Confirm calendar conditions are resolvable; resolver may return null for invalid or impossible combinations.
- Recurring timer stuck:
  - If resolver returns null after a trigger, the timer is cancelled; recreate with valid conditions.
- Persistence failures:
  - Inspect storage exceptions during Save(); ensure storage path and permissions are valid.
- Drift and synchronization:
  - Timers rely on wall-clock time; consider resuming paused recurring timers to recompute next occurrences if significant delays occurred.

**Section sources**
- [TimerSystem.cs:188-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L188-L200)
- [TimerSystem.cs:650-662](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L650-L662)
- [TimerSystem.cs:450-460](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L450-L460)
- [TimerSystem.cs:820-833](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L820-L833)

## Conclusion
The timer system provides robust, calendar-aware scheduling for silicon beings with strong persistence, clear lifecycle management, and contextual enrichment. By leveraging calendar resolvers and a tick-driven execution model, it supports precise temporal automation and culturally aware behavior. Proper configuration of calendars, careful handling of recurring timers, and efficient persistence strategies ensure reliable temporal orchestration across multiple beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Workflows
- Creating a daily reminder at 8 AM (Gregorian):
  - Use CreateRecurring with calendarId "gregorian" and conditions {"hour": 8}.
- Scheduling a monthly event on the 1st:
  - Use CreateRecurring with calendarId "gregorian" and conditions {"day": 1}.
- Setting an hourly interval:
  - Use CreateRecurring with calendarId "interval" and conditions {"hours": 1}.
- Monitoring timers:
  - Use TimerTool stats to observe totals, active counts, and next triggers.
- Handling triggers:
  - Subscribe to OnTimerTriggered and read calendarId and calendar.{component} metadata to tailor responses.

**Section sources**
- [TimerTool.cs:64-81](file://src/SiliconLife.Default/Tools/TimerTool.cs#L64-L81)
- [TimerTool.cs:313-338](file://src/SiliconLife.Default/Tools/TimerTool.cs#L313-L338)
- [TimerSystem.cs:790-816](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L790-L816)

### Precision, Accuracy, and Drift Correction
- Precision:
  - Determined by underlying clock and MainLoop cadence; timers avoid duplicate triggers within a cycle via LastTriggeredAt.
- Accuracy:
  - Calendar resolution accuracy depends on the calendar implementation; interval timers offer deterministic increments.
- Drift correction:
  - For recurring timers, resume paused timers to recompute next occurrences; this mitigates drift caused by extended pauses.

**Section sources**
- [TimerSystem.cs:188-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L188-L200)
- [TimerSystem.cs:650-662](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L650-L662)

### Temporal Context Awareness
- Calendar components are injected into TimerCallbackInfo metadata, enabling handlers to:
  - Adapt behavior to cultural or astronomical contexts.
  - Honor local holidays and seasonal observances.
  - Align actions with era-specific or zodiac-based cycles.

**Section sources**
- [TimerSystem.cs:790-816](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L790-L816)
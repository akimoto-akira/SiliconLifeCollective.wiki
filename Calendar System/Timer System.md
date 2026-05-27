# Timer System

<cite>
**Referenced Files in This Document**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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
This document explains the timer system architecture and implementation in the SiliconLifeCollective platform. It focuses on the TimerSystem class that provides clock-driven scheduling, the TimerTool that exposes timer management to silicon beings and users, and the integration with calendar systems for time-based automation. It also covers persistence, recovery, and performance considerations, along with practical examples for configuring timers for silicon being activities and system maintenance tasks.

## Project Structure
The timer system spans three layers:
- Core runtime and scheduling: TimerSystem, MainLoop, SiliconBeingManager
- Calendar integration: CalendarTimerResolvers and multiple calendar implementations
- Tooling and UI: TimerTool, TimerController, and view models

```mermaid
graph TB
subgraph "Core Runtime"
ML["MainLoop<br/>clock-driven scheduler"]
SBM["SiliconBeingManager<br/>sequential ticking"]
TSB["SiliconBeingBase<br/>per-being container"]
TS["TimerSystem<br/>scheduling + persistence"]
end
subgraph "Calendar Layer"
CTR["CalendarTimerResolvers<br/>resolver/converter/checker"]
GC["GregorianCalendar"]
CHC["ChineseHistoricalCalendar"]
end
subgraph "Tooling/UI"
TT["TimerTool<br/>CLI-like tool"]
TC["TimerController<br/>web API + views"]
TVM["TimerViewModel<br/>UI model"]
end
ML --> SBM --> TSB --> TS
TS --> CTR
CTR --> GC
CTR --> CHC
TT --> TS
TC --> TS
TC --> TVM
```

**Diagram sources**
- [MainLoop.cs:18-200](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L200)
- [SiliconBeingManager.cs:163-200](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L200)
- [SiliconBeingBase.cs:170-176](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L170-L176)
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)
- [CalendarTimerResolvers.cs:25-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L86)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [TimerTool.cs:27-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L144)
- [TimerController.cs:19-477](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L19-L477)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

**Section sources**
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)
- [CalendarTimerResolvers.cs:25-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L86)
- [TimerTool.cs:27-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L144)
- [TimerController.cs:19-477](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L19-L477)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)
- [SiliconBeingManager.cs:163-200](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L200)
- [MainLoop.cs:18-200](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L200)
- [SiliconBeingBase.cs:170-176](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L170-L176)

## Core Components
- TimerSystem: Clock-driven scheduler that manages timers, persists state, resolves calendar occurrences, and dispatches trigger events.
- TimerTool: A tool interface enabling silicon beings and users to create, manage, and inspect timers via natural-language actions.
- CalendarTimerResolvers: Factory for calendar-based resolvers, converters, and pending checkers, bridging TimerSystem with CalendarBase implementations.
- TimerController and TimerViewModel: Web API and UI model for listing timers, viewing execution history, and rendering timer details.

Key responsibilities:
- Timer creation (one-shot and recurring) with calendar conditions
- Pending timer detection and Tick-based triggering
- Persistence to storage and recovery on startup
- Calendar-aware scheduling and human-readable descriptions
- Web UI for monitoring and diagnostics

**Section sources**
- [TimerSystem.cs:567-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L567-L646)
- [TimerSystem.cs:696-719](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L696-L719)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [CalendarTimerResolvers.cs:39-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L86)
- [TimerController.cs:64-125](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L64-L125)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

## Architecture Overview
The timer system is clock-driven:
- MainLoop runs a dedicated background thread and invokes periodic ticks.
- SiliconBeingManager orchestrates per-being ticking with timeouts and circuit breakers.
- Each silicon being has its own TimerSystem instance that checks pending timers and triggers them.
- CalendarTimerResolvers provide calendar-aware resolution and conversion for scheduling.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant BE as "SiliconBeingBase"
participant TS as "TimerSystem"
participant CTR as "CalendarTimerResolvers"
ML->>SBM : "tick delta"
SBM->>BE : "Execute(delta)"
BE->>TS : "Tick()"
TS->>TS : "Find pending timers"
TS->>CTR : "Resolve next occurrence"
CTR-->>TS : "DateTime?"
TS->>TS : "Trigger timers and raise OnTimerTriggered"
TS->>TS : "Advance recurring timers"
TS->>TS : "Save to storage"
```

**Diagram sources**
- [MainLoop.cs:180-200](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L200)
- [SiliconBeingManager.cs:47-103](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L103)
- [SiliconBeingBase.cs:170-176](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L170-L176)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [CalendarTimerResolvers.cs:39-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L86)

## Detailed Component Analysis

### TimerSystem: Clock-driven scheduling, persistence, and event dispatch
- Responsibilities:
  - Create one-shot and recurring timers with calendar conditions
  - Persist timers to storage and recover on startup
  - Detect pending timers and trigger them on Tick
  - Advance recurring timers using calendar resolvers
  - Dispatch OnTimerTriggered with enriched metadata
  - Manage timer lifecycle (pause, resume, cancel, reset, delete)

- Data model:
  - TimerItem: encapsulates scheduling, status, execution state, and chat history for diagnostics
  - TimerStatistics: aggregates counts and next trigger time
  - TimerCallbackInfo: event payload with metadata including calendar components

- Scheduling pipeline:
  - Pending checker determines eligibility
  - Resolver computes next occurrence based on calendarId and conditions
  - Converter enriches trigger events with calendar components

- Persistence:
  - Load on construction and Save on changes
  - Recovery logic resets triggered recurring timers to active

```mermaid
classDiagram
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(name, calendarId, conditions, metadata) TimerItem?
+CreateRecurring(name, calendarId, conditions, metadata) TimerItem?
+Get(timerId) TimerItem?
+GetAll(status) TimerItem[]
+GetActive() TimerItem[]
+HasPendingTimers() bool
+GetPendingTimers() TimerItem[]
+Pause(timerId) void
+Resume(timerId) void
+Cancel(timerId) void
+Reset(timerId) void
+UpdateTriggerTime(timerId, newTime) bool
+Delete(timerId) bool
+Clear(status) void
+Tick() TimerItem[]
+GetStatistics() TimerStatistics
+GetNextTimer() TimerItem?
-Load() void
-Save() void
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
+ChatHistoryCycle[] ChatHistory
+TimerOverlapPolicy OverlapPolicy
+TimerExecutionState ExecutionState
+int CurrentRound
+int MaxRounds
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+Reset() void
+GetTimeUntilNextTrigger() TimeSpan?
+GetCurrentCycle() ChatHistoryCycle
+SealCurrentCycle(endStatus) void
+AppendNewCycle(triggerTime) void
+IsCurrentCycleSealed() bool
+NeedsContinuation() bool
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
TimerSystem --> TimerCallbackInfo : "dispatches"
```

**Diagram sources**
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

**Section sources**
- [TimerSystem.cs:567-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L567-L646)
- [TimerSystem.cs:696-719](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L696-L719)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [TimerSystem.cs:530-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L530-L550)
- [TimerSystem.cs:954-988](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L954-L988)

### TimerTool: Creating, managing, and executing scheduled tasks
- Exposes a tool interface with actions:
  - create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick
- Parses calendar_conditions into integer maps and validates parameters
- Delegates to the owning silicon being’s TimerSystem
- Provides human-readable descriptions for calendar conditions

```mermaid
sequenceDiagram
participant Caller as "Caller (silicon being)"
participant TT as "TimerTool"
participant TS as "TimerSystem"
Caller->>TT : "Execute(action=params)"
TT->>TT : "Parse parameters"
alt "create_once"
TT->>TS : "CreateOneShot(name, calendarId, conditions)"
TS-->>TT : "TimerItem?"
else "create_recurring"
TT->>TS : "CreateRecurring(name, calendarId, conditions)"
TS-->>TT : "TimerItem?"
else "list/get/pause/resume/cancel/delete/stats/tick"
TT->>TS : "Delegate action"
TS-->>TT : "Result"
end
TT-->>Caller : "ToolResult"
```

**Diagram sources**
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:205-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L205-L361)

**Section sources**
- [TimerTool.cs:27-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L144)
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:205-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L205-L361)

### Calendar integration: Resolvers, converters, and calendar systems
- CalendarTimerResolvers:
  - CreateResolver: bridges TimerSystem with CalendarBase registry
  - CreateConverter: converts DateTime to calendar components
  - CreatePendingChecker: standard pending logic
  - Special-case “interval” calendar for fixed time intervals
- GregorianCalendar: standard solar calendar with weekday support
- ChineseHistoricalCalendar: historical dynastic and era-based calendar

```mermaid
flowchart TD
Start(["Anchor DateTime + calendarId + conditions"]) --> CheckInterval{"calendarId == 'interval'?"}
CheckInterval --> |Yes| Interval["Compute TimeSpan from days/hours/minutes/seconds"]
CheckInterval --> |No| Registry["Build CalendarBase registry"]
Registry --> Lookup{"calendarId found?"}
Lookup --> |No| Null["Return null"]
Lookup --> |Yes| Resolve["ResolveCalendar: day-by-day search + time-of-day"]
Interval --> Done(["Next DateTime"])
Resolve --> Done
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L86)
- [CalendarTimerResolvers.cs:96-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L146)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

**Section sources**
- [CalendarTimerResolvers.cs:25-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L86)
- [CalendarTimerResolvers.cs:96-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L146)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

### Web UI and API: Viewing timers and execution history
- TimerController:
  - Lists timers across beings or for a specific being
  - Renders human-readable calendar descriptions
  - Provides execution history and message pairing for tool calls/results
- TimerViewModel:
  - Presents timer data for UI rendering

```mermaid
sequenceDiagram
participant Client as "Browser"
participant TC as "TimerController"
participant SBM as "SiliconBeingManager"
participant TS as "TimerSystem"
Client->>TC : "GET /api/timers/list?beingId=..."
TC->>SBM : "GetBeing(beingId) or GetAllBeings()"
SBM-->>TC : "Being instances"
TC->>TS : "GetAll()/GetActive()"
TS-->>TC : "TimerItems"
TC-->>Client : "JSON timers with calendar descriptions"
```

**Diagram sources**
- [TimerController.cs:64-125](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L64-L125)
- [TimerController.cs:127-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L127-L168)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

**Section sources**
- [TimerController.cs:64-125](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L64-L125)
- [TimerController.cs:127-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L127-L168)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

## Dependency Analysis
- TimerSystem depends on:
  - SiliconBeingBase (owner identity)
  - IStorage (persistence)
  - CalendarNextOccurrenceResolver, CalendarDateTimeConverter, TimerPendingChecker (calendar integration)
- TimerTool depends on:
  - ServiceLocator to resolve SiliconBeingManager
  - TimerSystem on the caller’s being
- TimerController depends on:
  - SiliconBeingManager to enumerate beings
  - CalendarBase registry for localization and descriptions

```mermaid
graph LR
TT["TimerTool"] --> TS["TimerSystem"]
TC["TimerController"] --> TS
TS --> CTR["CalendarTimerResolvers"]
CTR --> GC["GregorianCalendar"]
CTR --> CHC["ChineseHistoricalCalendar"]
TS --> ST["IStorage"]
TS --> SB["SiliconBeingBase"]
TC --> VM["TimerViewModel"]
```

**Diagram sources**
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerController.cs:25-30](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L25-L30)
- [TimerSystem.cs:511-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L511-L528)
- [CalendarTimerResolvers.cs:39-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L86)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

**Section sources**
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerController.cs:25-30](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L25-L30)
- [TimerSystem.cs:511-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L511-L528)
- [CalendarTimerResolvers.cs:39-86](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L86)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L16-L39)

## Performance Considerations
- Tick frequency and timeout:
  - MainLoop drives periodic ticks; each silicon being’s Tick is executed on a temporary thread with configurable timeout and circuit breaker thresholds.
- Timer scanning cost:
  - Pending timers are filtered by a simple predicate; keep condition sets minimal to reduce overhead.
- Calendar resolution:
  - Gregorian resolution performs day-by-day search with a bounded window; avoid overly broad conditions to limit iterations.
- Concurrency:
  - TimerSystem uses a lock around mutable state; keep operations short and offload heavy work to tool actions.
- Persistence:
  - Save operations occur on state changes; batch operations where possible to reduce IO.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Resolver returns null:
  - Occurs when calendarId is unknown or conditions cannot be satisfied within the search window. Verify calendarId and adjust conditions.
- Timer not triggering:
  - Ensure status is Active and TriggerTime is in the past; check LastTriggeredAt to avoid duplicate triggers.
- Timer stuck in triggered state:
  - One-shot timers transition to Triggered after first trigger; recreate if needed.
- Resume with missed recurrences:
  - On resume, the system recomputes the next occurrence; if unresolved, the timer is cancelled.
- Web UI shows unexpected calendar descriptions:
  - Confirm calendar registry availability and localization resources.

**Section sources**
- [TimerSystem.cs:581-604](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L581-L604)
- [TimerSystem.cs:755-771](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L755-L771)
- [TimerSystem.cs:934-938](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L934-L938)
- [TimerController.cs:127-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L127-L168)

## Conclusion
The timer system provides robust, calendar-aware scheduling integrated with silicon beings’ lifecycle. It supports one-shot and recurring timers, persistent state, and rich diagnostics via execution history. The modular design with CalendarTimerResolvers enables extensibility across diverse calendar systems, while TimerTool and TimerController offer flexible management and visibility for both automation and administration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical examples

- Create a one-shot timer for a specific time in a calendar:
  - Use TimerTool with action create_once and specify calendar_id and calendar_conditions (e.g., month/day/hour for Gregorian).
  - The system resolves the next occurrence and saves the timer.

- Create a recurring timer for a cultural festival:
  - Use TimerTool with action create_recurring and specify a calendar (e.g., ChineseHistoricalCalendar) with appropriate conditions.
  - The system advances the trigger time after each trigger using the calendar resolver.

- Set up maintenance tasks:
  - Create recurring timers with interval calendar conditions (days/hours/minutes/seconds) for periodic maintenance.
  - Use TimerController to list and review execution history.

- Event handling patterns:
  - Subscribe to OnTimerTriggered in TimerSystem to receive TimerCallbackInfo with enriched metadata.
  - Use TimerController to view execution cycles and paired tool calls/results.

**Section sources**
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:205-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L205-L361)
- [TimerSystem.cs:895-921](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L895-L921)
- [TimerController.cs:170-232](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L170-L232)
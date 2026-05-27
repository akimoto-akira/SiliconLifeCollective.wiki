# Scheduling Workflows

<cite>
**Referenced Files in This Document**
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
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
This document explains how scheduling workflows and time-based automation are implemented in the Silicon Life Collective. It focuses on how calendars integrate with the timer system to create complex scheduling scenarios, how CalendarTimerResolvers resolve calendar-specific timing requirements, and how workflow patterns apply to silicon beings. It also covers multi-calendar scheduling, timezone-awareness, cultural calendar considerations, performance optimization, error handling, recovery, and integration with external systems. Finally, it describes how scheduling affects silicon being behavior and evolution cycles.

## Project Structure
The scheduling system spans three layers:
- Common calendar abstractions and resolvers
- Core timer system and silicon being integration
- Workflow engine and UI/API for inspection and control

```mermaid
graph TB
subgraph "Common Layer"
CB["CalendarBase"]
CTR["CalendarTimerResolvers"]
end
subgraph "Core Layer"
TS["TimerSystem"]
SB["SiliconBeingBase"]
ML["MainLoop"]
end
subgraph "Workflow Layer"
WE["WorkflowEngine"]
WT["WorkflowTemplate"]
WI["WorkflowInstance"]
WO["WorkflowTickObject"]
end
subgraph "App Layer"
TC["TimerController"]
TT["TimerTool"]
end
CTR --> TS
CB --> CTR
TS --> SB
ML --> TS
ML --> WE
WO --> WE
TT --> TS
TC --> TS
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [TimerTool.cs:27-444](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L444)
- [TimerController.cs:19-477](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L19-L477)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [TimerTool.cs:27-444](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L444)
- [TimerController.cs:19-477](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L19-L477)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

## Core Components
- CalendarTimerResolvers: Factory for creating calendar-aware timer resolvers, converters, and pending-checkers. Bridges the core timer system with calendar registries.
- CalendarBase: Abstract base for calendar systems; provides registry building and localization.
- TimerSystem: Per-being scheduler that stores timers, computes next occurrences, and triggers callbacks. Integrates with calendar resolvers and converters.
- TimerTool and TimerController: Tool and API/UI for creating, listing, inspecting, and controlling timers.
- WorkflowEngine and WorkflowTickObject: Tick-driven workflow engine that advances state machines at fixed intervals; integrates with MainLoop.
- SiliconBeingBase: Defines silicon being capabilities and current activity, including Timer activity.

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [TimerSystem.cs:140-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L140-L990)
- [TimerTool.cs:27-444](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L444)
- [TimerController.cs:19-477](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L19-L477)
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [SiliconBeingBase.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)

## Architecture Overview
The architecture couples calendar-aware scheduling with silicon being lifecycle and workflow automation. Timers are owned by individual silicon beings and persisted per being. The MainLoop periodically ticks both TimerSystem and WorkflowEngine. CalendarTimerResolvers encapsulate calendar-specific logic and are injected into TimerSystem to resolve next occurrences deterministically.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant BE as "SiliconBeingBase"
participant TS as "TimerSystem"
participant CTR as "CalendarTimerResolvers"
participant CB as "CalendarBase Registry"
ML->>BE : Tick(deltaTime)
BE->>TS : Tick()
TS->>CTR : _pendingChecker(timer)
alt Pending
TS->>TS : Trigger()
TS->>CB : _calendarConverter(now, timer.calendarId)
TS-->>BE : OnTimerTriggered(info)
end
ML->>TS : Tick() (recurring)
TS->>CTR : _calendarResolver(lastTriggerTime, calendarId, conditions)
CTR->>CB : calendar.FromDateTime(candidate)
TS-->>TS : Update TriggerTime or Cancel
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingBase.cs:258-258](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L258-L258)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [CalendarTimerResolvers.cs:39-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L177)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Detailed Component Analysis

### CalendarTimerResolvers
CalendarTimerResolvers provides:
- Resolver: Computes next occurrence from an anchor time given calendarId and component conditions.
- Converter: Converts a DateTime to calendar components for enrichment.
- Pending checker: Standard logic to determine if a timer is pending.

Key behaviors:
- Special-case “interval” calendar for fixed time intervals.
- For real calendars, performs day-by-day search using CalendarBase.FromDateTime.
- Supports time-only conditions (hour/minute/second) vs. combined date+time conditions.
- Uses a whitelist of time component keys to separate date-level vs. time-level conditions.

```mermaid
flowchart TD
Start(["Resolve(anchor, calendarId, conditions)"]) --> CheckInterval{"calendarId == 'interval'?"}
CheckInterval --> |Yes| Interval["Compute TimeSpan from days/hours/minutes/seconds<br/>Return anchor + interval"]
CheckInterval --> |No| Lookup["Lookup calendar in registry"]
Lookup --> Found{"Found?"}
Found --> |No| Null["Return null"]
Found --> |Yes| TimeOnly{"All conditions are time-only?"}
TimeOnly --> |Yes| TodayOrTomorrow["Compute todayAtTod or tomorrowAtTod"]
TimeOnly --> |No| Search["Day-by-day search from anchor<br/>Match components via MatchesDateConditions"]
TodayOrTomorrow --> Done(["Return DateTime"])
Search --> Candidate{"Within limit?"}
Candidate --> |No| Null
Candidate --> |Yes| Match{"Matches date conditions?"}
Match --> |Yes| ReturnCandidate["Return candidate.Date + tod"]
Match --> |No| NextDay["candidate += 1 day"] --> Search
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L177)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)

### TimerSystem
TimerSystem encapsulates:
- TimerItem model with status, type, calendarId, conditions, trigger time, execution state, and chat history.
- Creation APIs for one-shot and recurring timers.
- Pending evaluation and Tick orchestration.
- Callback emission with enriched calendar metadata.
- Recurring advancement via resolver.

Important behaviors:
- ShouldTrigger enforces Active status, time boundary, and cycle guard (LastTriggeredAt).
- Tick triggers pending timers, emits OnTimerTriggered, and for recurring timers, recomputes TriggerTime using resolver.
- Persists timers to storage on changes.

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
+DateTime? LastTriggeredAt
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+Reset() void
}
class TimerSystem {
+CreateOneShot(name, calendarId, conditions) TimerItem?
+CreateRecurring(name, calendarId, conditions) TimerItem?
+Get(id) TimerItem?
+GetAll(status) TimerItem[]
+GetActive() TimerItem[]
+HasPendingTimers() bool
+GetPendingTimers() TimerItem[]
+Tick() TimerItem[]
+GetStatistics() TimerStatistics
}
TimerSystem --> TimerItem : "manages"
```

**Diagram sources**
- [TimerSystem.cs:140-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L140-L990)

**Section sources**
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

### CalendarBase and Multi-Calendar Scheduling
CalendarBase builds a registry of supported calendars and exposes:
- Component definitions and localization.
- Conversion to/from DateTime.
- Human-readable formatting and parsing.

Multi-calendar scheduling:
- Use calendarId to select a calendar system (e.g., “gregorian”, “chinese_lunar”, “islamic”, “interval”).
- Conditions combine date-level components (e.g., month, day, era) and time-level components (hour, minute, second).
- Interval calendar supports fixed periods (days/hours/minutes/seconds).

**Section sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

### TimerTool and TimerController
TimerTool provides a tool interface for:
- Creating one-shot and recurring timers with calendar conditions.
- Listing, retrieving, pausing, resuming, cancelling, deleting, and statistics.
- Manual Tick invocation.

TimerController provides:
- Web API endpoints to list timers across beings or a specific being.
- Execution history and message inspection for timer-triggered cycles.

```mermaid
sequenceDiagram
participant User as "User"
participant TT as "TimerTool"
participant TS as "TimerSystem"
participant CTR as "CalendarTimerResolvers"
participant CB as "CalendarBase Registry"
User->>TT : Execute(action=create_recurring, params)
TT->>TS : CreateRecurring(name, calendarId, conditions)
TS->>CTR : _calendarResolver(now, calendarId, conditions)
CTR->>CB : calendar.FromDateTime(candidate)
TS-->>TT : TimerItem
TT-->>User : Success response
```

**Diagram sources**
- [TimerTool.cs:108-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L203)
- [TimerSystem.cs:618-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L618-L646)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

**Section sources**
- [TimerTool.cs:27-444](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L444)
- [TimerController.cs:64-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L64-L168)

### Workflow Patterns for Silicon Beings
WorkflowEngine and WorkflowTickObject enable:
- State machines with declarative transitions and conditions.
- Role-based gating and broadcasting notifications.
- Timeout detection and blocking with metadata.
- Persistence of instances and logs.

Integration with scheduling:
- Timers can trigger tool calls and AI steps inside silicon being execution cycles.
- Workflow engine runs independently at fixed intervals (default 60s), decoupled from calendar timers.
- Both systems share the silicon being’s chat history for execution cycles.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant WO as "WorkflowTickObject"
participant WE as "WorkflowEngine"
participant WI as "WorkflowInstance"
participant TS as "TimerSystem"
ML->>WO : Tick()
WO->>WE : TickAsync()
WE->>WI : TryTransitionAsync()
alt Timeout
WE->>WI : Mark blocked, set metadata
end
TS-->>TS : Tick() triggers timers
TS-->>WE : Timers can cause tool/AI steps
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [WorkflowTickObject.cs:43-53](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L43-L53)
- [WorkflowEngine.cs:241-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L241-L380)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)

**Section sources**
- [WorkflowEngine.cs:24-571](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L571)
- [WorkflowTemplate.cs:19-103](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs#L19-L103)
- [WorkflowInstance.cs:19-96](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs#L19-L96)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

### Silicon Being Activity and Evolution Cycles
SiliconBeingBase defines BeingActivity, including Timer, which reflects that a being is actively processing a scheduled timer. TimerItem maintains a ChatHistory list of cycles, each with start/end status and message counts. This allows:
- Step-by-step execution tracking for timer-triggered automation.
- Tool-call/result pairing and round limits to prevent infinite loops.

**Section sources**
- [SiliconBeingBase.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)
- [TimerSystem.cs:339-375](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L339-L375)

## Dependency Analysis
- TimerSystem depends on CalendarTimerResolvers for scheduling decisions and CalendarBase for component conversions.
- TimerTool and TimerController depend on TimerSystem and expose calendar-aware operations to callers.
- MainLoop registers and ticks TimerSystem and WorkflowEngine.
- WorkflowEngine depends on ITimeStorage and IServiceProvider for persistence and role validation.

```mermaid
graph LR
CTR["CalendarTimerResolvers"] --> TS["TimerSystem"]
CB["CalendarBase"] --> CTR
TT["TimerTool"] --> TS
TC["TimerController"] --> TS
ML["MainLoop"] --> TS
ML --> WE["WorkflowEngine"]
WO["WorkflowTickObject"] --> WE
WE --> IT["ITimeStorage"]
WE --> SP["IServiceProvider"]
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [TimerSystem.cs:511-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L511-L528)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerController.cs:64-92](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L64-L92)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [WorkflowEngine.cs:37-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L37-L41)
- [WorkflowTickObject.cs:32-36](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L32-L36)

**Section sources**
- [TimerSystem.cs:511-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L511-L528)
- [WorkflowEngine.cs:37-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L37-L41)

## Performance Considerations
- Timer resolution complexity:
  - Interval calendar: constant-time arithmetic.
  - Real calendars: linear search bounded by a safe limit; avoid overly broad date conditions.
- Concurrency:
  - TimerSystem uses a lock around all operations; keep resolver computations fast.
- Tick safety:
  - MainLoop applies timeouts and circuit breakers to tick objects; ensure Tick() completes within configured limits.
- Storage:
  - TimerSystem persists on changes; batch operations where possible to reduce write frequency.
- Workflow:
  - WorkflowTickObject runs at fixed intervals; keep transition conditions lightweight and avoid heavy synchronous operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Resolver returns null:
  - Indicates conditions cannot be satisfied (e.g., invalid calendarId or impossible date/time combination). Verify calendarId and conditions.
- Timer not triggering:
  - Check status is Active, TriggerTime reached, and LastTriggeredAt not masking the current cycle.
- Recurring timer stuck:
  - If resolver returns null on next occurrence, timer is cancelled; adjust conditions or calendarId.
- Workflow timeout:
  - Engine marks instance as blocked after timeout; review transition conditions and role assignments.
- UI/API shows unexpected calendar descriptions:
  - Ensure localization is available; fallback to raw component values if localization fails.

**Section sources**
- [TimerSystem.cs:256-268](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L256-L268)
- [TimerSystem.cs:923-938](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L923-L938)
- [WorkflowEngine.cs:335-380](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L335-L380)

## Conclusion
The scheduling system combines calendar-aware resolvers with a per-being timer subsystem and a tick-driven workflow engine. CalendarTimerResolvers encapsulate complex scheduling logic, while TimerSystem and TimerTool provide robust APIs for creation, inspection, and control. WorkflowEngine complements scheduling by advancing state machines at fixed intervals. Together, these components enable sophisticated automation patterns for silicon beings, including periodic tasks, conditional scheduling, and event-driven workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Best Practices
- Prefer interval calendar for simple periodic tasks; use real calendars for culturally significant events.
- Keep calendar conditions minimal and precise to improve resolution performance.
- Use metadata to annotate timers for observability and debugging.
- Implement overlap policies for recurring timers to manage concurrent executions.
- Monitor timer statistics and workflow logs for operational insights.

[No sources needed since this section provides general guidance]
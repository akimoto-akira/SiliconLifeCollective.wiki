# Calendar Architecture

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [calendar-system.md](file://docs/en/calendar-system.md)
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
This document explains the Calendar Architecture in the SiliconLifeCollective system. It focuses on the CalendarBase abstraction layer that underpins all calendar implementations, the timer resolver system that powers time-based scheduling across calendars, and the architectural patterns used. It also provides practical guidance for extending the calendar system and integrating timer-based operations, and outlines the relationship between calendar implementations and the broader silicon life system.

## Project Structure
The calendar system spans two assemblies:
- SiliconLife.Common: Defines the CalendarBase abstraction and concrete calendar implementations, plus the timer resolver factory.
- SiliconLife.Core: Hosts the TimerSystem that consumes calendar resolvers and converters to schedule and trigger events.

```mermaid
graph TB
subgraph "SiliconLife.Common"
CB["CalendarBase.cs"]
CRT["CalendarTimerResolvers.cs"]
GC["GregorianCalendar.cs"]
CLC["ChineseLunarCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
end
subgraph "SiliconLife.Core"
TS["TimerSystem.cs"]
end
CRT --> CB
GC --> CB
CLC --> CB
CHC --> CB
TS --> CRT
TS --> CB
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)
- [TimerSystem.cs:523-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L523-L550)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [TimerSystem.cs:523-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L523-L550)

## Core Components
- CalendarBase: An abstract base class that defines the contract for calendar systems, including component identification, conversion to/from DateTime, localization, and registry building.
- Concrete calendars: Implementations such as GregorianCalendar, ChineseLunarCalendar, and ChineseHistoricalCalendar that inherit from CalendarBase and provide calendar-specific logic.
- CalendarTimerResolvers: A factory that produces delegates for resolving next occurrences, converting DateTime to calendar components, and checking pending timers. It bridges TimerSystem with CalendarBase via generic component matching.
- TimerSystem: The runtime scheduler that manages timers, evaluates pending states, triggers callbacks, and advances recurring timers using the provided resolvers.

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-94)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)

## Architecture Overview
The calendar architecture follows a layered pattern:
- Abstraction Layer: CalendarBase defines a uniform interface for calendar operations.
- Implementation Layer: Concrete calendars encapsulate calendar-specific algorithms and localization.
- Resolver Layer: CalendarTimerResolvers injects calendar-aware scheduling logic into TimerSystem.
- Runtime Layer: TimerSystem orchestrates timer lifecycle and integrates with calendars for scheduling.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(string,int,out string?)
+string Format(Dictionary~string,int~)
+Dictionary~string,int~ Parse(string)
+string Localize(Dictionary~string,int~)
+Dictionary~string,CalendarBase~ BuildCalendarRegistry()
}
class GregorianCalendar
class ChineseLunarCalendar
class ChineseHistoricalCalendar
class CalendarTimerResolvers {
+CalendarNextOccurrenceResolver CreateResolver(Func~Dictionary~string,CalendarBase~~)
+CalendarDateTimeConverter CreateConverter(Func~Dictionary~string,CalendarBase~~)
+TimerPendingChecker CreatePendingChecker()
}
class TimerSystem {
-CalendarNextOccurrenceResolver _calendarResolver
-CalendarDateTimeConverter _calendarConverter
-TimerPendingChecker _pendingChecker
+CreateOneShot(...)
+CreateRecurring(...)
+Tick()
}
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseLunarCalendar
CalendarBase <|-- ChineseHistoricalCalendar
CalendarTimerResolvers --> CalendarBase : "uses registry"
TimerSystem --> CalendarTimerResolvers : "creates delegates"
TimerSystem --> CalendarBase : "consumes components"
```

**Diagram sources**
- [CalendarBase.cs:23-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L126)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)

## Detailed Component Analysis

### CalendarBase Abstraction Layer
CalendarBase defines:
- Identity: CalendarId and CalendarName
- Component model: GetComponents(), FromDateTime(), and component localization
- Formatting and parsing: Format(), Parse(), Localize()
- Registry: BuildCalendarRegistry() registers all supported calendars and resolves localization

Key responsibilities:
- Provide a uniform interface for calendar operations
- Encapsulate component semantics per calendar
- Centralize localization and formatting logic
- Offer a registry mechanism for discoverability

Practical implications:
- Extensibility: New calendars only need to implement the abstract members and register themselves
- Consistency: All calendars expose the same component model and formatting hooks

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

### Concrete Calendar Implementations
- GregorianCalendar: Solar calendar with year, month, day, hour, minute, second, weekday. Provides localized month/day/hour/minute/second/weekday formatting and a standard yyyy-MM-dd HH:mm:ss format.
- ChineseLunarCalendar: Lunar calendar with leap month support, year/month/day/isLeap, plus time components. Uses a fixed data table for lunar cycles and converts Gregorian dates to lunar equivalents.
- ChineseHistoricalCalendar: Historical calendar supporting dynastic eras and Common Era/ROC transitions. Exposes year/month/day plus dynasty/era metadata and localizes historical month/day names.

These implementations demonstrate:
- Calendar-specific algorithms (e.g., leap month detection, lunar-to-Gregorian conversions)
- Component modeling tailored to cultural contexts
- Localization integration for readable outputs

**Section sources**
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [GregorianCalendar.cs:51-130](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L51-L130)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseLunarCalendar.cs:68-218](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L68-L218)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)
- [ChineseHistoricalCalendar.cs:67-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L130)

### Timer Resolver System
CalendarTimerResolvers provides three delegate factories:
- CreateResolver: Produces a CalendarNextOccurrenceResolver that finds the next DateTime satisfying calendar component conditions. It supports:
  - Real calendars: Iterates day-by-day using CalendarBase.FromDateTime()
  - Virtual "interval" calendar: Computes next occurrence from days/hours/minutes/seconds
- CreateConverter: Produces a CalendarDateTimeConverter that maps DateTime to calendar components for contextual metadata enrichment
- CreatePendingChecker: Produces a TimerPendingChecker that determines if a timer is eligible to trigger

Algorithm highlights:
- Time-only conditions: If only hour/minute/second are specified, resolve to the next matching time-of-day
- Date-and-time conditions: Search forward up to a bounded horizon, matching date-level components via CalendarBase.FromDateTime()
- Interval calendar: Direct computation from TimeSpan conditions

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant REG as "CalendarBase.BuildCalendarRegistry()"
participant CAL as "CalendarBase"
TS->>CR : CreateResolver(registryFactory)
CR-->>TS : CalendarNextOccurrenceResolver
TS->>CR : CreateConverter(registryFactory)
CR-->>TS : CalendarDateTimeConverter
TS->>CR : CreatePendingChecker()
CR-->>TS : TimerPendingChecker
TS->>REG : registryFactory()
REG-->>TS : Dictionary<string, CalendarBase>
TS->>TS : CreateOneShot/CreateRecurring
TS->>CR : resolver(anchor, calendarId, conditions)
alt calendarId == "interval"
CR-->>TS : anchor + interval
else real calendar
CR->>REG : lookup(calendarId)
REG-->>CR : CalendarBase
CR->>CAL : FromDateTime(candidate)
CAL-->>CR : components
CR-->>TS : next DateTime or null
end
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [TimerSystem.cs:599-667](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L667)

**Section sources**
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [CalendarTimerResolvers.cs:96-176](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L176)
- [TimerSystem.cs:599-667](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L667)

### TimerSystem Integration
TimerSystem composes:
- CalendarNextOccurrenceResolver: Computes first and subsequent trigger times
- CalendarDateTimeConverter: Enriches callback metadata with calendar components
- TimerPendingChecker: Filters timers eligible to trigger

Lifecycle:
- Creation: CreateOneShot and CreateRecurring compute initial TriggerTime using the resolver
- Tick: Evaluate pending timers, trigger them, and for recurring timers, compute the next TriggerTime
- Persistence: Timers are saved to storage and reloaded on initialization

```mermaid
flowchart TD
Start(["TimerSystem.Tick"]) --> Pending["Filter pending timers via TimerPendingChecker"]
Pending --> Trigger["Trigger each pending timer<br/>Update TimesTriggered and LastTriggeredAt"]
Trigger --> Enrich["Convert DateTime to calendar components via CalendarDateTimeConverter"]
Enrich --> Callback["Raise OnTimerTriggered with enriched metadata"]
Callback --> Recur{"TimerType == Recurring?"}
Recur --> |Yes| Advance["Compute next TriggerTime via CalendarNextOccurrenceResolver"]
Recur --> |No| Skip["No advancement"]
Advance --> Save["Save timers to storage"]
Skip --> Save
Save --> End(["Done"])
```

**Diagram sources**
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [TimerSystem.cs:917-943](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L917-L943)

**Section sources**
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)

### Extending the Calendar System
To add a new calendar:
1. Implement a new class inheriting from CalendarBase and override all abstract members (identity, components, conversion, localization, format, parse, localize).
2. Register the calendar in CalendarBase.BuildCalendarRegistry() so it becomes discoverable.
3. Ensure localization resources are available for component labels and values.
4. Optionally integrate with TimerSystem by relying on CalendarTimerResolvers’ generic resolver, which uses CalendarBase.FromDateTime() for day-by-day matching.

Example extension outline:
- Define CalendarId and CalendarName
- Implement GetComponents() to expose component IDs and localized labels
- Implement FromDateTime() to map DateTime to calendar components
- Implement TryGetComponentValueLocalization() for localized display
- Implement Format(), Parse(), and Localize() for presentation and round-tripping
- Add registration in BuildCalendarRegistry()

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

### Practical Examples of Timer-Based Operations
- One-shot timer: Create a timer that triggers when a specific combination of calendar components occurs (e.g., “first day of first month at 08:00”).
- Recurring timer: Create a timer that repeats according to calendar conditions (e.g., “every first day of the month at midnight”).
- Interval timer: Use calendarId "interval" to schedule relative to the anchor time (e.g., “every 30 minutes”).

These examples leverage CalendarTimerResolvers’ CreateResolver and CreateConverter to compute next occurrences and enrich callback metadata.

**Section sources**
- [TimerSystem.cs:599-667](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L667)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)

## Dependency Analysis
- CalendarBase is the central dependency for all calendars and the resolver system.
- TimerSystem depends on CalendarTimerResolvers for scheduling delegates and on CalendarBase for component-based scheduling.
- Concrete calendars depend on CalendarBase and localization providers for display.

```mermaid
graph LR
TS["TimerSystem.cs"] --> CRT["CalendarTimerResolvers.cs"]
CRT --> CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"] --> CB
CLC["ChineseLunarCalendar.cs"] --> CB
CHC["ChineseHistoricalCalendar.cs"] --> CB
```

**Diagram sources**
- [TimerSystem.cs:523-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L523-L550)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)

**Section sources**
- [TimerSystem.cs:523-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L523-L550)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Performance Considerations
- Resolver search bounds: The resolver limits the search window to avoid excessive iterations when computing next occurrences for real calendars.
- Component separation: Distinguishing time-only vs. date-only conditions allows optimized resolution (direct time-of-day vs. day-by-day scanning).
- Interval calendar shortcut: The virtual "interval" calendar avoids calendar-specific computations by direct TimeSpan arithmetic.
- Registry caching: BuildCalendarRegistry() constructs a dictionary mapping calendar IDs to instances, enabling fast lookups.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Resolver returns null: Indicates conditions cannot be satisfied within the search horizon or unknown calendarId. Verify calendarId and conditions.
- Invalid date in certain calendars: Some calendars have leap months or different month lengths. Validate inputs against the target calendar’s constraints.
- Localization missing: Ensure localization resources are present for component labels and values.
- Timer not advancing: For recurring timers, if the resolver returns null on advancement, the timer is cancelled. Review conditions and calendar boundaries.

**Section sources**
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [TimerSystem.cs:949-960](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L949-L960)

## Conclusion
The Calendar Architecture centers on CalendarBase as a robust abstraction for calendar operations, with concrete calendars encapsulating cultural and historical nuances. CalendarTimerResolvers bridge this abstraction into TimerSystem, enabling flexible, calendar-aware scheduling. This design cleanly separates concerns, supports extensibility, and integrates seamlessly with the broader silicon life system.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API and Behavior References
- CalendarBase contract and registry: [CalendarBase.cs:23-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L126)
- Timer resolver delegates and algorithms: [CalendarTimerResolvers.cs:25-176](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L176)
- TimerSystem lifecycle and scheduling: [TimerSystem.cs:477-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1011)
- Documentation overview and examples: [calendar-system.md:1-330](file://docs/en/calendar-system.md#L1-L330)
# Calendar System

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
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
This document explains the multi-calendar architecture and scheduling mechanisms in the SiliconLifeCollective calendar system. It covers the CalendarBase abstract class, built-in calendar implementations (Gregorian, Chinese Historical, Buddhist, Islamic, Hebrew, Chinese Lunar, and many others), the era database for historical Chinese dating, and the TimerSystem for clock-driven scheduling. It also documents TimerTool for creating and managing scheduled tasks, practical examples of calendar calculations and conversions, scheduling workflows, cultural calendar considerations, historical date computations, and integration with silicon beings for time-based task execution and automated scheduling.

## Project Structure
The calendar system spans two assemblies:
- SiliconLife.Common: Calendar abstractions, implementations, and resolvers
- SiliconLife.Core: TimerSystem and related runtime scheduling logic
- SiliconLife.Common.Tools: TimerTool for user-facing task orchestration

```mermaid
graph TB
subgraph "SiliconLife.Common"
CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
CHE["ChineseHistoricalEraDatabase.cs"]
CLC["ChineseLunarCalendar.cs"]
BC["BuddhistCalendar.cs"]
IC["IslamicCalendar.cs"]
HC["HebrewCalendar.cs"]
CTR["CalendarTimerResolvers.cs"]
end
subgraph "SiliconLife.Core"
TS["TimerSystem.cs"]
end
subgraph "SiliconLife.Common.Tools"
TT["TimerTool.cs"]
end
CB --> GC
CB --> CHC
CB --> CLC
CB --> BC
CB --> IC
CB --> HC
CHC --> CHE
CTR --> CB
TT --> TS
TS --> CTR
```

**Diagram sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [GregorianCalendar.cs:1-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L1-L131)
- [ChineseHistoricalCalendar.cs:1-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L1-L233)
- [ChineseHistoricalEraDatabase.cs:1-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L800)
- [ChineseLunarCalendar.cs:1-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L1-L220)
- [BuddhistCalendar.cs:1-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L1-L100)
- [IslamicCalendar.cs:1-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L1-L138)
- [HebrewCalendar.cs:1-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L1-L193)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [TimerSystem.cs:1-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L990)
- [TimerTool.cs:1-444](file://src/SiliconLife.Common/Tools/TimerTool.cs#L1-L444)

**Section sources**
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)
- [TimerSystem.cs:500-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L500-L528)

## Core Components
- CalendarBase: Abstract base defining the calendar contract, including component extraction, localization, formatting, parsing, and registry building.
- Built-in calendars: Gregorian, Chinese Historical, Chinese Lunar, Buddhist, Islamic, Hebrew, and many others, each implementing CalendarBase.
- Chinese Historical era database: Comprehensive era records for dynastic and republican periods enabling historical date computations.
- CalendarTimerResolvers: Factory for calendar-aware resolvers, converters, and pending checkers bridging TimerSystem and CalendarBase.
- TimerSystem: Clock-driven scheduler that manages timers, computes next occurrences, and triggers events with calendar context.
- TimerTool: Tool wrapper exposing timer lifecycle actions (create, list, get, pause, resume, cancel, delete, stats, tick) to silicon beings.

**Section sources**
- [CalendarBase.cs:23-82](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L82)
- [ChineseHistoricalEraDatabase.cs:42-88](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L42-L88)
- [CalendarTimerResolvers.cs:25-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L94)
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)
- [TimerTool.cs:27-48](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L48)

## Architecture Overview
The calendar system is designed around a registry pattern and a resolver-based scheduling pipeline:
- Registry: CalendarBase.BuildCalendarRegistry registers all calendars and exposes them by ID.
- Resolvers: CalendarTimerResolvers provide:
  - CalendarNextOccurrenceResolver: Computes next trigger time given an anchor time, calendar ID, and component conditions.
  - CalendarDateTimeConverter: Converts a DateTime to calendar components for event metadata enrichment.
  - TimerPendingChecker: Determines if a timer is pending.
- TimerSystem: Owns timers, persists them, and drives Tick() to trigger events and advance recurring timers using resolvers.
- TimerTool: Exposes actions to manage timers and trigger checks for silicon beings.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "TimerTool"
participant Being as "SiliconBeing"
participant Sys as "TimerSystem"
participant Resolver as "CalendarNextOccurrenceResolver"
participant Converter as "CalendarDateTimeConverter"
Caller->>Tool : "create_recurring" with {name, calendar_id, calendar_conditions}
Tool->>Being : Get TimerSystem
Tool->>Sys : CreateRecurring(name, calendar_id, conditions)
Sys->>Resolver : Compute first trigger time
Resolver-->>Sys : DateTime?
Sys-->>Tool : TimerItem or null
Tool-->>Caller : Result
Note over Sys : At Tick()
Sys->>Sys : Evaluate pending timers
Sys->>Converter : Convert trigger time to components
Converter-->>Sys : {calendar.*}
Sys-->>Caller : OnTimerTriggered with enriched metadata
```

**Diagram sources**
- [TimerTool.cs:108-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L203)
- [TimerSystem.cs:618-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L618-L646)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)

## Detailed Component Analysis

### CalendarBase and Registry
CalendarBase defines the contract for calendar implementations and builds a registry of all calendars. The registry includes Gregorian, Buddhist, Juche, Republic of China, Chula Sakarat, Julian, Khmer, Zoroastrian, French Republican, Coptic, Ethiopian, Islamic, Hebrew, Persian, Indian, Saka, Vikram Samvat, Javanese, Mongolian, Tibetan, Mayan, Cherokee, Inuit, Roman, Chinese Lunar, Vietnamese, Japanese, Sexagenary, Yi, Dai, Dehong Dai calendars.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
+static Dictionary~string,CalendarBase~ BuildCalendarRegistry()
}
```

**Diagram sources**
- [CalendarBase.cs:23-82](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L82)

**Section sources**
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)

### Gregorian Calendar
GregorianCalendar implements a standard solar calendar with year, month, day, hour, minute, second, and weekday components. It formats dates as yyyy-MM-dd HH:mm:ss and localizes components via DefaultLocalizationBase.

```mermaid
classDiagram
class GregorianCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
GregorianCalendar --|> CalendarBase
```

**Diagram sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)

**Section sources**
- [GregorianCalendar.cs:44-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L44-L131)

### Chinese Historical Calendar
ChineseHistoricalCalendar supports dynastic and republican eras with components including year, month, day, hour, minute, second, plus dynasty and era metadata. It uses ChineseHistoricalEraDatabase to map eras and compute Gregorian-to-historical conversions, including special handling for ROC (1912–1949) and PRC (1949–present).

```mermaid
classDiagram
class ChineseHistoricalCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
-ChineseHistoricalEraDatabase _eraDatabase
}
ChineseHistoricalCalendar --|> CalendarBase
class ChineseHistoricalEraDatabase {
+EraData GetEra(dynastyKey, eraKey)
+EraData GetEraByGregorianDate(year, month, day)
+EraData[] GetErasByDynasty(dynastyKey)
+string[] GetAllDynastyKeys()
+bool HasDynasty(dynastyKey)
}
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:42-88](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L42-L88)

**Section sources**
- [ChineseHistoricalCalendar.cs:67-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L199)
- [ChineseHistoricalEraDatabase.cs:125-177](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L125-L177)

### Chinese Lunar Calendar
ChineseLunarCalendar implements the traditional Chinese lunar calendar for years 1900–2100 using a compact bit-packed data table. It supports leap month detection and converts Gregorian dates to lunar components.

```mermaid
classDiagram
class ChineseLunarCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
ChineseLunarCalendar --|> CalendarBase
```

**Diagram sources**
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)

**Section sources**
- [ChineseLunarCalendar.cs:142-218](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L142-L218)

### Buddhist, Islamic, and Hebrew Calendars
- BuddhistCalendar: Adds a fixed offset to the Gregorian year and localizes components accordingly.
- IslamicCalendar: Implements a tabular Hijri calendar using epoch-based conversions and Gregorian-to-JDN transformations.
- HebrewCalendar: Implements a lunisolar Hebrew calendar with leap year rules, month lengths, and JDN conversions.

```mermaid
classDiagram
class BuddhistCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
BuddhistCalendar --|> CalendarBase
class IslamicCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
IslamicCalendar --|> CalendarBase
class HebrewCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
HebrewCalendar --|> CalendarBase
```

**Diagram sources**
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)

**Section sources**
- [BuddhistCalendar.cs:50-98](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L50-L98)
- [IslamicCalendar.cs:73-136](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L73-L136)
- [HebrewCalendar.cs:128-191](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L128-L191)

### CalendarTimerResolvers
CalendarTimerResolvers provides factory methods to create:
- CalendarNextOccurrenceResolver: Computes next occurrence for a given anchor time and calendar conditions. For "interval" calendar, computes directly from time-span conditions. For real calendars, performs day-by-day search using CalendarBase.FromDateTime.
- CalendarDateTimeConverter: Converts DateTime to calendar components for event metadata.
- TimerPendingChecker: Standard pending-check logic.

```mermaid
flowchart TD
Start(["ResolveCalendar(anchor, calendar, conditions)"]) --> CheckTimeOnly{"Time-only conditions?"}
CheckTimeOnly --> |Yes| TodayAtTod["Compute todayAtTod = anchor.Date + tod"]
TodayAtTod --> TodayAtTodGTAnchor{"todayAtTod > anchor?"}
TodayAtTodGTAnchor --> |Yes| ReturnToday["Return todayAtTod"]
TodayAtTodGTAnchor --> |No| ReturnTomorrow["Return anchor.Date.AddDays(1) + tod"]
CheckTimeOnly --> |No| InitCandidate["candidate = anchor.Date.AddDays(1)"]
InitCandidate --> Limit["limit = anchor.Date.AddDays(400)"]
Limit --> Loop{"candidate <= limit?"}
Loop --> |Yes| Extract["components = calendar.FromDateTime(candidate)"]
Extract --> Match["MatchesDateConditions(components, conditions)?"]
Match --> |Yes| ReturnCandidate["Return candidate.Date + tod"]
Match --> |No| Inc["candidate = candidate.AddDays(1)"] --> Loop
Loop --> |No| ReturnNull["Return null"]
```

**Diagram sources**
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)

**Section sources**
- [CalendarTimerResolvers.cs:39-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L94)
- [CalendarTimerResolvers.cs:112-176](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L176)

### TimerSystem
TimerSystem manages timers with calendar-based scheduling:
- TimerItem: Encapsulates trigger time, calendar ID, conditions, status, overlap policy, execution state, and chat history.
- Lifecycle: CreateOneShot/CreateRecurring, Get/Pause/Resume/Cancel/Delete/Reset, Tick(), statistics, and next-timer retrieval.
- Tick(): Evaluates pending timers, triggers them, enriches metadata with calendar components, invokes OnTimerTriggered, and advances recurring timers using the resolver.

```mermaid
sequenceDiagram
participant Sys as "TimerSystem"
participant Pending as "TimerPendingChecker"
participant Conv as "CalendarDateTimeConverter"
participant On as "OnTimerTriggered"
Sys->>Sys : Tick()
Sys->>Pending : Evaluate pending
Pending-->>Sys : Pending timers
Sys->>Sys : Trigger() each pending
Sys->>Conv : Convert trigger time to components
Conv-->>Sys : {calendar.*}
Sys-->>On : Invoke with enriched metadata
alt Recurring
Sys->>Sys : Advance TriggerTime via resolver
end
```

**Diagram sources**
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)
- [TimerSystem.cs:421-448](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L421-L448)

**Section sources**
- [TimerSystem.cs:140-375](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L140-L375)
- [TimerSystem.cs:567-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L567-L646)
- [TimerSystem.cs:877-948](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L877-L948)

### TimerTool
TimerTool exposes a unified interface for timer management:
- Actions: create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick.
- Parameter schema validates calendar IDs and conditions.
- Human-readable descriptions leverage calendar Localize() or interval phrasing.

```mermaid
flowchart TD
A["Execute(action)"] --> B{"Action type"}
B --> |create_once| C["Parse name, calendar_id, conditions<br/>CreateOneShot -> TimerItem"]
B --> |create_recurring| D["Parse name, calendar_id, conditions<br/>CreateRecurring -> TimerItem"]
B --> |list| E["GetAll(status?) -> list"]
B --> |get| F["Get(timer_id) -> details"]
B --> |pause/resume/cancel/delete| G["Mutate TimerItem via TimerSystem"]
B --> |stats| H["GetStatistics()"]
B --> |tick| I["Tick() -> triggered timers"]
```

**Diagram sources**
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:205-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L205-L361)

**Section sources**
- [TimerTool.cs:49-106](file://src/SiliconLife.Common/Tools/TimerTool.cs#L49-L106)
- [TimerTool.cs:155-203](file://src/SiliconLife.Common/Tools/TimerTool.cs#L155-L203)
- [TimerTool.cs:318-361](file://src/SiliconLife.Common/Tools/TimerTool.cs#L318-L361)

## Dependency Analysis
- CalendarBase is the central abstraction consumed by all calendars and the registry.
- CalendarTimerResolvers depend on CalendarBase for generic resolution and on DefaultLocalizationBase for component localization.
- TimerSystem depends on CalendarTimerResolvers for scheduling logic and on IStorage for persistence.
- TimerTool depends on TimerSystem and exposes actions to silicon beings.

```mermaid
graph LR
CB["CalendarBase"] --> GC["GregorianCalendar"]
CB --> CHC["ChineseHistoricalCalendar"]
CB --> CLC["ChineseLunarCalendar"]
CB --> BC["BuddhistCalendar"]
CB --> IC["IslamicCalendar"]
CB --> HC["HebrewCalendar"]
CTR["CalendarTimerResolvers"] --> CB
TS["TimerSystem"] --> CTR
TT["TimerTool"] --> TS
```

**Diagram sources**
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)
- [CalendarTimerResolvers.cs:39-79](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L79)
- [TimerSystem.cs:500-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L500-L528)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)

**Section sources**
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)
- [TimerSystem.cs:500-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L500-L528)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)

## Performance Considerations
- Calendar resolution for real calendars uses day-by-day search up to a bounded horizon; keep conditions minimal and specific to reduce iterations.
- Chinese Historical conversions rely on era database lookups; ensure era data is loaded once and reused.
- TimerSystem saves timers after mutations; batch operations within a lock to minimize IO.
- Use TimerTool’s stats to monitor active timers and adjust schedules proactively.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Cannot create timer: resolver returned null for calendar ID. Verify calendar ID exists in registry and conditions are valid.
- Timer not triggering: ensure status is Active, TriggerTime is in the past, and LastTriggeredAt does not block the current cycle.
- Recurring timer stuck: if resolver returns null on advancement, timer is cancelled; review conditions and calendar compatibility.
- Interval timers: ensure at least one of days/hours/minutes/seconds is positive.

**Section sources**
- [TimerSystem.cs:581-604](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L581-L604)
- [TimerSystem.cs:927-938](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L927-L938)
- [TimerTool.cs:170-177](file://src/SiliconLife.Common/Tools/TimerTool.cs#L170-L177)

## Conclusion
The calendar system provides a robust, extensible framework for multi-calendar scheduling. CalendarBase and the registry enable seamless addition of new calendars. CalendarTimerResolvers decouple scheduling logic from calendar specifics. TimerSystem and TimerTool integrate tightly with silicon beings to automate time-based workflows across diverse cultural and historical calendars.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Gregorian daily alarm at 8:00 AM
  - Conditions: {"hour": 8, "minute": 0, "second": 0}
  - Calendar: "gregorian"
  - Result: Daily at 8:00 AM in Gregorian calendar

- Chinese Lunar New Year at 8:00 AM
  - Conditions: {"month": 1, "day": 1, "hour": 8}
  - Calendar: "chinese_lunar"
  - Result: Every lunar New Year at 8:00 AM

- Islamic Eid at 5:00 PM
  - Conditions: {"month": 10, "day": 1, "hour": 17}
  - Calendar: "islamic"
  - Result: Every Hijri month 10 day 1 at 17:00

- Hebrew Sabbath at sunset (approximate)
  - Conditions: {"weekday": 6, "hour": 17}
  - Calendar: "hebrew"
  - Result: Every Friday at 17:00

- Interval: every 2 hours
  - Conditions: {"hours": 2}
  - Calendar: "interval"
  - Result: Every 2 hours

- Chinese Historical date (Qing Kangxi era)
  - Conditions: {"year": 1, "month": 1, "day": 1} (era year 1 of Kangxi)
  - Calendar: "chinese_historical"
  - Result: Gregorian equivalent mapped via era database

**Section sources**
- [TimerTool.cs:78-81](file://src/SiliconLife.Common/Tools/TimerTool.cs#L78-L81)
- [ChineseHistoricalCalendar.cs:135-163](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L135-L163)
- [ChineseHistoricalEraDatabase.cs:146-177](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L146-L177)

### Cultural and Historical Notes
- Chinese Historical calendar supports dynastic eras and republican/common-era periods; era mapping requires localization-aware era database.
- Chinese Lunar calendar includes leap month handling and fixed-range data for 1900–2100.
- Islamic and Hebrew calendars use epoch-based conversions; ensure correct month numbering and leap rules.
- Gregorian calendar serves as the baseline for time-of-day conditions and interval timers.

**Section sources**
- [ChineseHistoricalCalendar.cs:25-31](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L25-L31)
- [ChineseLunarCalendar.cs:19-21](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L19-L21)
- [IslamicCalendar.cs:20-21](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L20-L21)
- [HebrewCalendar.cs:18-21](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L18-L21)

### Integration with Silicon Beings
- TimerTool integrates with silicon beings to create, manage, and inspect timers.
- TimerSystem persists timers and emits OnTimerTriggered with calendar context metadata for downstream automation.

**Section sources**
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)
- [TimerSystem.cs:895-912](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L895-L912)
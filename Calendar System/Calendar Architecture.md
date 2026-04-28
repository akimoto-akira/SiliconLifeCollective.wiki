# Calendar Architecture

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [architecture.md](file://docs/de-DE/architecture.md)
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
This document explains the calendar architecture system in the SiliconLifeCollective project. It focuses on the CalendarBase abstract class that defines a common interface for all calendar implementations, the component model (IDs, value mappings, localization), and the timer resolver architecture that powers time-based scheduling and event triggering. It also connects the calendar system to the broader silicon life ecosystem, including integration with the TimerSystem, project management, work notes, and silicon being routines.

## Project Structure
The calendar system spans two assemblies:
- SiliconLife.Common: Defines the calendar abstraction, concrete calendars, and localization helpers for historical calendars.
- SiliconLife.Core: Provides the TimerSystem that consumes calendar resolvers to schedule and trigger events.

```mermaid
graph TB
subgraph "SiliconLife.Common"
CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
CHER["ChineseHistoricalEraDatabase.cs"]
CHLB["ChineseHistoricalLocalizationBase.cs"]
CTR["CalendarTimerResolvers.cs"]
end
subgraph "SiliconLife.Core"
TS["TimerSystem.cs"]
end
CB --> GC
CB --> CHC
CHC --> CHER
CHC --> CHLB
CTR --> CB
TS --> CTR
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Core Components
- CalendarBase: Abstract base class defining the contract for calendar systems, including component IDs, value mappings, localization, parsing/formatting, and a registry builder.
- Concrete calendars: Implementations such as GregorianCalendar and ChineseHistoricalCalendar that expose their component sets and localize values.
- Timer resolvers: Factory that produces delegates to resolve next occurrences and convert datetimes to calendar components, bridging TimerSystem and CalendarBase.
- TimerSystem: Core scheduling engine that manages timers, evaluates pending triggers, and invokes callbacks.

Key responsibilities:
- CalendarBase: Define component IDs, map DateTime to component values, localize values, format/localize output, and build a registry of calendars.
- Timer resolvers: Separate date conditions (e.g., month/day) from time-of-day conditions (hour/minute/second), and compute next occurrences or component views.
- TimerSystem: Store and manage timers, persist state, and orchestrate trigger evaluation and callback invocation.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Architecture Overview
The calendar architecture centers on CalendarBase and integrates with TimerSystem via resolvers. The resolvers encapsulate calendar-specific logic while keeping TimerSystem agnostic of individual calendar implementations.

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
class GregorianCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(...)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
class ChineseHistoricalCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(...)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
class CalendarTimerResolvers {
+CreateResolver(registryFactory) CalendarNextOccurrenceResolver
+CreateConverter(registryFactory) CalendarDateTimeConverter
+CreatePendingChecker() TimerPendingChecker
}
class TimerSystem {
+CreateOneShot(name, calendarId, conditions, metadata)
+CreateRecurring(name, calendarId, conditions, metadata)
+HasPendingTimers()
+GetPendingTimers()
+OnTimerTriggered
}
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
CalendarTimerResolvers --> CalendarBase : "uses registry"
TimerSystem --> CalendarTimerResolvers : "injects resolvers"
TimerSystem --> CalendarBase : "converts components"
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Detailed Component Analysis

### CalendarBase: Abstract Foundation
CalendarBase defines a uniform interface for calendar systems:
- Component model: Each calendar exposes a set of component IDs (e.g., year, month, day, hour, minute, second, weekday) with localized labels.
- Conversion: FromDateTime maps a DateTime to component values keyed by component ID.
- Localization: TryGetComponentValueLocalization resolves localized strings for component values.
- Formatting: Format converts component dictionaries to a string representation; Localize produces human-readable strings.
- Registry: BuildCalendarRegistry instantiates and registers all calendars, enabling resolver lookup by calendar ID.

Practical implications:
- Extensibility: New calendars implement CalendarBase and register via BuildCalendarRegistry.
- Consistency: All calendars share the same API surface for consumers (e.g., TimerSystem).

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)

### GregorianCalendar: Concrete Implementation
GregorianCalendar demonstrates the canonical calendar implementation:
- Component IDs include year, month, day, hour, minute, second, and weekday.
- Localization delegates to DefaultLocalizationBase for month names, weekdays, and formatted values.
- Parsing supports yyyy-MM-dd and extended datetime formats.

Integration points:
- Used as the default calendar in registry and by TimerSystem when calendarId equals "gregorian".
- Provides a baseline for component semantics shared across calendars.

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)

### ChineseHistoricalCalendar: Advanced Implementation
ChineseHistoricalCalendar extends CalendarBase to represent Chinese historical dating:
- Component IDs include year, month, day, dynasty, era, plus time components.
- Localization leverages ChineseHistoricalLocalizationBase for dynasty and era names and day formatting.
- Era mapping powered by ChineseHistoricalEraDatabase, which catalogs dynasties and era names with start/end Gregorian years.

Highlights:
- Era-aware conversion: FromGregorian determines dynasty/era context and calculates era year.
- Localization integration: Uses localized dynasty and era names for human-readable output.

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

### Timer Resolver Architecture
CalendarTimerResolvers bridge TimerSystem and CalendarBase:
- Resolver: Computes the next occurrence after an anchor DateTime given calendarId and component conditions. It treats "interval" as a special virtual calendar for raw time spans.
- Converter: Translates a DateTime into calendar-specific components for context enrichment.
- Pending checker: Evaluates whether a timer is eligible to trigger based on status and timing.

Algorithm highlights:
- Time-only conditions: If only hour/minute/second are specified, the resolver targets the next occurrence of that time-of-day on or after the anchor.
- Date-only conditions: Searches forward day-by-day using CalendarBase.FromDateTime to match date-level components.
- Mixed conditions: Applies date matching first, then attaches time-of-day to produce the final trigger DateTime.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant REG as "CalendarBase.BuildCalendarRegistry()"
participant CAL as "CalendarBase"
TS->>CR : CreateResolver(registryFactory)
CR->>REG : registryFactory()
REG-->>CR : Dictionary<string, CalendarBase>
TS->>CR : resolver(anchor, calendarId, conditions)
alt calendarId == "interval"
CR-->>TS : ResolveInterval(anchor, conditions)
else calendar-specific
CR->>REG : lookup calendar
CR->>CAL : FromDateTime(candidate)
CAL-->>CR : components
CR-->>TS : ResolveCalendar(anchor, calendar, conditions)
end
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

### TimerSystem: Scheduling Engine
TimerSystem orchestrates calendar-based scheduling:
- TimerItem: Holds trigger time, calendarId, component conditions, status, and execution metadata.
- Creation: CreateOneShot and CreateRecurring compute initial TriggerTime using the injected resolver.
- Evaluation: HasPendingTimers and GetPendingTimers use a pending checker to select timers ready to trigger.
- Persistence: Timers are saved to and loaded from storage, with state transitions managed per timer lifecycle.

```mermaid
flowchart TD
Start(["TimerSystem Tick"]) --> CheckActive["Iterate timers<br/>Filter by Active status"]
CheckActive --> ComputePending["Apply TimerPendingChecker"]
ComputePending --> Found{"Any pending?"}
Found --> |No| End(["Idle"])
Found --> |Yes| Trigger["Invoke OnTimerTriggered<br/>with TimerCallbackInfo"]
Trigger --> UpdateState["TimerItem.Trigger()<br/>Update TimesTriggered/LastTriggeredAt"]
UpdateState --> Recur{"Type == Recurring?"}
Recur --> |Yes| NextOccurrence["calendarResolver(now, calendarId, conditions)"]
NextOccurrence --> SetNext["Set TriggerTime"]
Recur --> |No| Complete["Mark as Triggered"]
SetNext --> Persist["Save()"]
Complete --> Persist
Persist --> End
```

**Diagram sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

**Section sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Dependency Analysis
- CalendarBase is the central abstraction consumed by TimerSystem via resolvers.
- Concrete calendars depend on localization providers to render human-readable strings.
- ChineseHistoricalCalendar relies on ChineseHistoricalEraDatabase and ChineseHistoricalLocalizationBase for era and dynasty metadata.
- TimerSystem depends on CalendarTimerResolvers for calendar-agnostic scheduling logic.

```mermaid
graph LR
TS["TimerSystem.cs"] --> CTR["CalendarTimerResolvers.cs"]
CTR --> CB["CalendarBase.cs"]
CB --> GC["GregorianCalendar.cs"]
CB --> CHC["ChineseHistoricalCalendar.cs"]
CHC --> CHER["ChineseHistoricalEraDatabase.cs"]
CHC --> CHLB["ChineseHistoricalLocalizationBase.cs"]
```

**Diagram sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Performance Considerations
- Resolver search window: The resolver iterates up to a bounded number of days when searching for date conditions; ensure conditions are as specific as needed to minimize iterations.
- Component conversion cost: Converting DateTime to components is lightweight, but repeated conversions in tight loops should be cached if necessary.
- Registry construction: BuildCalendarRegistry instantiates all calendars; consider lazy initialization if registry size grows significantly.
- Timer evaluation: Pending checks and sorting by trigger time scale linearly with active timer count; batch operations where possible.

## Troubleshooting Guide
Common issues and resolutions:
- Resolver returns null: Indicates conditions cannot be satisfied (e.g., impossible date or time combination). Verify calendarId and component conditions.
- Timer not triggering: Confirm TimerItem status is Active, TriggerTime has passed, and LastTriggeredAt is not masking the current cycle.
- Incorrect localization: Ensure the localization provider is correctly configured and that calendar-specific localization resources are present.
- Historical era mismatch: For ChineseHistoricalCalendar, verify dynasty/era keys and that the era database includes the requested period.

**Section sources**
- [CalendarTimerResolvers.cs:96-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L146)
- [TimerSystem.cs:315-343](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L315-L343)

## Conclusion
The calendar architecture provides a robust, extensible foundation for diverse calendar systems integrated with a powerful timer-driven scheduling engine. CalendarBase ensures a consistent interface, while TimerSystem and CalendarTimerResolvers enable flexible, calendar-agnostic scheduling. The system’s design supports localization, historical era awareness, and seamless integration with silicon life routines.

## Appendices

### Practical Examples

- Implementing a custom calendar:
  - Derive from CalendarBase and implement component IDs, FromDateTime, localization, formatting, parsing, and Localize.
  - Register the calendar in BuildCalendarRegistry alongside existing calendars.

- Extending base functionality:
  - Override localization behavior to integrate domain-specific terminology.
  - Add new component IDs to reflect cultural or historical nuances.

- Integrating with the timer system:
  - Use CalendarTimerResolvers.CreateResolver to inject a resolver into TimerSystem.
  - Create timers with CreateOneShot or CreateRecurring, specifying calendarId and component conditions.
  - Subscribe to OnTimerTriggered to handle scheduled events.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)

### Calendar Catalog Reference
The system includes multiple calendar implementations. The following table summarizes supported calendars and their IDs, derived from the German documentation.

- Calendar catalog (selection):
  - BuddhistCalendar: buddhist
  - CherokeeCalendar: cherokee
  - ChineseLunarCalendar: lunar
  - ChineseHistoricalCalendar: chinese_historical
  - ChulaSakaratCalendar: chula_sakarat
  - CopticCalendar: coptic
  - DaiCalendar: dai
  - DehongDaiCalendar: dehong_dai
  - EthiopianCalendar: ethiopian
  - FrenchRepublicanCalendar: french_republican
  - GregorianCalendar: gregorian
  - HebrewCalendar: hebrew
  - IndianCalendar: indian
  - InuitCalendar: inuit
  - IslamicCalendar: islamic
  - JapaneseCalendar: japanese
  - JavaneseCalendar: javanese
  - JucheCalendar: juche
  - JulianCalendar: julian
  - KhmerCalendar: khmer
  - MayanCalendar: mayan
  - MongolianCalendar: mongolian
  - PersianCalendar: persian
  - RepublicOfChinaCalendar: roc
  - RomanCalendar: roman
  - SakaCalendar: saka
  - SexagenaryCalendar: sexagenary
  - TibetanCalendar: tibetan
  - VietnameseCalendar: vietnamese
  - VikramSamvatCalendar: vikram_samvat
  - YiCalendar: yi
  - ZoroastrianCalendar: zoroastrian

**Section sources**
- [architecture.md:362-399](file://docs/de-DE/architecture.md#L362-L399)
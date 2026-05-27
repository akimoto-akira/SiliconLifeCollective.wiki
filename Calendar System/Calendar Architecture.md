# Calendar Architecture

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [ZhCN.cs](file://src/SiliconLife.Common/Localization/ZhCN.cs)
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

## Introduction
This document explains the calendar architecture used in the project, focusing on the CalendarBase abstract class design, the calendar registry system, and the component-based calendar model. It also covers how calendars integrate with the localization framework to present calendar names and component values in multiple languages, and how to implement and register custom calendars.

## Project Structure
The calendar system spans three main areas:
- Calendar core abstractions and implementations
- Timer integration for scheduling and triggering
- Localization support for calendar names and component values

```mermaid
graph TB
subgraph "Calendar Core"
CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
CHR["ChineseHistoricalLocalizationBase.cs"]
end
subgraph "Timer Integration"
CTR["CalendarTimerResolvers.cs"]
TC["TimerController.cs"]
TVM["TimerViewModel.cs"]
end
subgraph "Localization"
DLoc["DefaultLocalizationBase.cs"]
ZHCN["ZhCN.cs"]
end
CB --> GC
CB --> CHC
CHC --> CHR
CTR --> CB
TC --> CB
CB --> DLoc
DLoc --> ZHCN
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [TimerViewModel.cs:23-38](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L23-L38)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [ZhCN.cs:22-200](file://src/SiliconLife.Common/Localization/ZhCN.cs#L22-L200)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [TimerViewModel.cs:23-38](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L23-L38)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [ZhCN.cs:22-200](file://src/SiliconLife.Common/Localization/ZhCN.cs#L22-L200)

## Core Components
- CalendarBase: Defines the contract for calendar systems, including identifiers, component metadata, conversion methods, parsing/formatting, and localization hooks. It also provides a registry builder and a localization provider accessor.
- Concrete calendars: Implement CalendarBase to define their own component sets, conversion logic, and localized formatting.
- Timer integration: CalendarTimerResolvers bridges the TimerSystem with CalendarBase, enabling calendar-aware scheduling and resolution.
- Localization: DefaultLocalizationBase and language-specific implementations supply localized strings for calendar names and component values.

Key responsibilities:
- CalendarBase: Declares CalendarId, CalendarName, GetComponents, FromDateTime, TryGetComponentValueLocalization, Format, Parse, Localize, BuildCalendarRegistry, and GetLocalization.
- GregorianCalendar: Demonstrates a standard solar calendar with year, month, day, hour, minute, second, weekday components and localized formatting.
- ChineseHistoricalCalendar: Extends the component model to include dynasty and era, integrates with a historical era database, and localizes components accordingly.
- CalendarTimerResolvers: Provides resolvers and converters that use CalendarBase.FromDateTime generically, with special handling for an “interval” calendar.
- TimerController: Consumes the registry to render calendar names and localized descriptions for timers.
- DefaultLocalizationBase and ZhCN: Supply localized strings for calendar names and component labels.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [ZhCN.cs:22-200](file://src/SiliconLife.Common/Localization/ZhCN.cs#L22-L200)

## Architecture Overview
The calendar architecture centers on CalendarBase and a registry-driven discovery mechanism. Calendars are instantiated with a localization provider and registered statically. TimerSystem delegates use CalendarTimerResolvers to compute next occurrences and convert between date/time and calendar components. UI and controllers consume the registry to present localized calendar names and descriptions.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+GetComponents() Dictionary~string,string~
+FromDateTime(dateTime) Dictionary~string,int~
+TryGetComponentValueLocalization(id,value,out result) bool
+Format(components) string
+Parse(value) Dictionary~string,int~
+Localize(components) string
+BuildCalendarRegistry() Dictionary~string,CalendarBase~
+GetLocalization() DefaultLocalizationBase
}
class GregorianCalendar {
+CalendarId
+CalendarName
+GetComponents()
+FromDateTime(dateTime)
+TryGetComponentValueLocalization(id,value,out result)
+Format(components)
+Parse(value)
+Localize(components)
}
class ChineseHistoricalCalendar {
+CalendarId
+CalendarName
+GetComponents()
+FromDateTime(dateTime)
+TryGetComponentValueLocalization(id,value,out result)
+Format(components)
+Parse(value)
+Localize(components)
}
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

## Detailed Component Analysis

### CalendarBase: Abstract Contract and Registry
- Purpose: Define a uniform interface for calendar systems and provide a centralized registry builder.
- Core members:
  - CalendarId: Unique identifier for the calendar (e.g., “gregorian”, “chinese_historical”).
  - CalendarName: Human-readable name localized via the localization provider.
  - GetComponents(): Returns a dictionary mapping component IDs to localized component names.
  - FromDateTime(dateTime): Converts a DateTime to a dictionary of component IDs to numeric values.
  - TryGetComponentValueLocalization(id, value, out result): Retrieves localized names for component values when applicable.
  - Format(components): Produces a formatted string representation of the date.
  - Parse(value): Parses a string into component values.
  - Localize(components): Produces a human-readable localized string for the date.
  - BuildCalendarRegistry(): Registers all supported calendars and returns a lookup by CalendarId.
  - GetLocalization(): Obtains the current DefaultLocalizationBase instance from the LocalizationManager.

Implementation highlights:
- Registry construction enumerates all calendar types and registers them by CalendarId.
- Localization retrieval selects the current language from configuration and falls back to a default if unavailable.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)

### GregorianCalendar: Standard Solar Calendar Example
- Components: year, month, day, hour, minute, second, weekday.
- Localization: Uses DefaultLocalizationBase to fetch localized names for month, weekday, and formatted values for year/day/hour/minute/second.
- Formatting: Outputs an ISO-like string including time components.
- Parsing: Accepts date-only or date-time strings and converts to components.

Integration points:
- CalendarId and CalendarName are provided by the localization provider.
- Localize delegates to DefaultLocalizationBase for a full human-readable representation.

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [ZhCN.cs:22-200](file://src/SiliconLife.Common/Localization/ZhCN.cs#L22-L200)

### ChineseHistoricalCalendar: Historical Dynasty and Era Calendar
- Extended components: year, month, day, hour, minute, second, plus dynasty and era placeholders.
- Localization: Uses DefaultLocalizationBase for month/day/time formatting and a separate ChineseHistoricalLocalizationBase for dynasty and era names.
- Conversion: Bridges Gregorian dates to dynasty-era years using an internal era database and handles ROC/PRC modern periods.
- Formatting and parsing: Emits a compact date string and parses date-only formats.
- Localize: Constructs a readable string combining year, month name, and day name.

Design notes:
- Components for dynasty and era are intentionally stored as metadata placeholders in this implementation, with localization deferred to higher layers or metadata.
- Era determination leverages a lunar-year approximation for historical accuracy.

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)

### CalendarTimerResolvers: Timer Integration Layer
- Resolvers:
  - CreateResolver: Builds a next-occurrence resolver that uses CalendarBase.FromDateTime for real calendars and direct computation for the “interval” calendar.
  - CreateConverter: Converts DateTime to calendar components via CalendarBase.FromDateTime.
  - CreatePendingChecker: Standard logic to determine if a timer is pending.
- Resolution algorithm:
  - For time-only conditions, compares against the time-of-day component.
  - Otherwise iterates days until a match against calendar components is found, bounded by a safe limit.
- Interval calendar:
  - Computes next occurrence by adding a configured TimeSpan.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant REG as "CalendarBase.BuildCalendarRegistry()"
participant CAL as "CalendarBase"
TS->>CR : CreateResolver(factory)
CR->>REG : factory()
REG-->>CR : registry
TS->>CR : Resolve(anchor, calendarId, conditions)
alt calendarId == "interval"
CR-->>TS : ResolveInterval()
else
CR->>REG : registry.TryGetValue(calendarId)
REG-->>CR : calendar
CR->>CAL : FromDateTime(candidate)
CAL-->>CR : components
CR-->>TS : next occurrence or null
end
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)

### TimerController: UI Consumption of Calendar Registry
- Builds the calendar registry once per request.
- Retrieves localized calendar names and descriptions for timers.
- Falls back to raw condition rendering if localization fails.

```mermaid
flowchart TD
Start(["GetTimersFromSystem"]) --> BuildReg["BuildCalendarRegistry()"]
BuildReg --> Iterate["Iterate timers"]
Iterate --> Desc["GetCalendarDescription(id, conditions, registry)"]
Desc --> Interval{"id == 'interval'?"}
Interval --> |Yes| LocalizeInterval["LocalizeIntervalDescription(...)"]
Interval --> |No| LookupCal["registry.TryGetValue(id)"]
LookupCal --> |Found| LocalizeCal["calendar.Localize(conditions)"]
LookupCal --> |Not Found| Fallback["Join conditions as fallback"]
LocalizeInterval --> Next["GetCalendarName(...)"]
LocalizeCal --> Next
Fallback --> Next
Next --> End(["Return list"])
```

**Diagram sources**
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

**Section sources**
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [TimerViewModel.cs:23-38](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs#L23-L38)

### Localization Framework Integration
- DefaultLocalizationBase: Supplies localized strings for calendar names and component labels.
- Language selection: CalendarBase.GetLocalization chooses the current language from configuration and falls back to a default if needed.
- Concrete language implementations (e.g., ZhCN) provide localized strings for UI and calendar-related terms.

Practical effects:
- CalendarName reflects the localized calendar display name.
- Component labels (e.g., year, month, day) are localized.
- Component value localization (e.g., month names, weekday names) is delegated to TryGetComponentValueLocalization.

**Section sources**
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [CalendarBase.cs:129-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L129-L141)
- [GregorianCalendar.cs:75-89](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L75-L89)
- [ChineseHistoricalCalendar.cs:84-97](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L84-L97)
- [ZhCN.cs:22-200](file://src/SiliconLife.Common/Localization/ZhCN.cs#L22-L200)

## Dependency Analysis
- CalendarBase depends on:
  - DefaultLocalizationBase for localized calendar names and component labels.
  - Calendar implementations depend on CalendarBase and optionally on specialized localization bases (e.g., ChineseHistoricalLocalizationBase).
- TimerController depends on CalendarBase.BuildCalendarRegistry and CalendarBase.GetLocalization.
- CalendarTimerResolvers depends on CalendarBase.FromDateTime and encapsulates scheduling logic.

```mermaid
graph LR
DLoc["DefaultLocalizationBase"] --> CB["CalendarBase"]
CB --> GC["GregorianCalendar"]
CB --> CHC["ChineseHistoricalCalendar"]
CHC --> CHR["ChineseHistoricalLocalizationBase"]
CTR["CalendarTimerResolvers"] --> CB
TC["TimerController"] --> CB
```

**Diagram sources**
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalLocalizationBase.cs:28-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L800)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [TimerController.cs:94-168](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L94-L168)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)

## Performance Considerations
- Registry building: CalendarBase.BuildCalendarRegistry constructs all calendar instances once and stores them in a dictionary keyed by CalendarId. This avoids repeated instantiation during runtime.
- Timer resolution: CalendarTimerResolvers performs a bounded iteration over days to find matches. For calendars with many constraints, consider optimizing by precomputing candidate windows or caching component mappings.
- Localization: Localization lookups are O(1) dictionary-style operations; keep localization resources minimal and avoid heavy computations inside TryGetComponentValueLocalization.

## Troubleshooting Guide
Common issues and resolutions:
- Unknown calendar ID: If a timer references a calendar not present in the registry, TimerController falls back to raw condition rendering. Verify CalendarBase.BuildCalendarRegistry includes the intended calendar.
- Localization errors: If Localize fails, TimerController catches exceptions and falls back to raw conditions. Ensure DefaultLocalizationBase has entries for calendar names and component labels.
- Interval calendar: For “interval” calendar, CalendarTimerResolvers computes next occurrence directly from time-span conditions. Confirm conditions include days/hours/minutes/seconds as needed.
- ChineseHistoricalCalendar era lookup: If era data is missing for a given date, conversion throws an exception. Validate era database coverage and input dynasty/era keys.

**Section sources**
- [TimerController.cs:127-152](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L127-L152)
- [CalendarTimerResolvers.cs:96-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L96-L146)
- [ChineseHistoricalCalendar.cs:135-163](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L135-L163)

## Conclusion
The calendar architecture provides a robust, extensible foundation for multiple calendar systems. CalendarBase defines a consistent interface and a centralized registry, while CalendarTimerResolvers enables calendar-aware scheduling. Localization is integrated at multiple levels to ensure calendar names and component values are presented in the user’s preferred language. Implementing a new calendar involves extending CalendarBase, registering it in the registry, and supplying localized strings via DefaultLocalizationBase.
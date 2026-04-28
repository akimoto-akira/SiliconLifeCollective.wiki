# Calendar System

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [SiliconBeing.SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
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
This document describes the Calendar System within the Silicon Life Collective platform. It explains the multi-calendar architecture centered on the CalendarBase abstraction, the historical calendar implementations (with emphasis on the Chinese Historical Calendar), and the timer resolver system that powers time-based scheduling. It also covers the Chinese Historical Calendar’s era database, cultural calendar integration, localization support, timer resolution mechanisms, calendar conversion algorithms, and time-based scheduling. Practical examples demonstrate calendar configuration, timer setup, and cultural calendar usage, along with integration points for silicon beings and the web interface for calendar management.

## Project Structure
The Calendar System spans two primary areas:
- Core abstractions and resolvers in SiliconLife.Common
- Cultural and historical calendar implementations and localization in SiliconLife.Common/Calendar and SiliconLife.Common/Calendar/ChineseHistorical
- Integration points in SiliconLife.Core (TimerSystem) and SiliconLife.Default (web UI and configuration)

```mermaid
graph TB
subgraph "Core Abstractions"
CB["CalendarBase.cs"]
CTR["CalendarTimerResolvers.cs"]
end
subgraph "Cultural Calendars"
CHC["ChineseHistoricalCalendar.cs"]
CLC["ChineseLunarCalendar.cs"]
GC["GregorianCalendar.cs"]
end
subgraph "Chinese Historical Details"
CHE["ChineseHistoricalEraDatabase.cs"]
CHLB["ChineseHistoricalLocalizationBase.cs"]
CHEN["ChineseHistoricalEnUS.cs"]
end
subgraph "Integration"
TS["SiliconBeing.TimerSystem.cs"]
SBM["SiliconBeing.SiliconBeingManager.cs"]
WC["Web.TimerController.cs"]
WTV["Web.TimerViewModel.cs"]
WV["Web.TimerView.cs"]
CFG["DefaultConfigData.cs"]
DLB["DefaultLocalizationBase.cs"]
end
CB --> CHC
CB --> CLC
CB --> GC
CHC --> CHE
CHC --> CHLB
CHLB --> CHEN
CTR --> TS
CTR --> SBM
WC --> TS
WTV --> WC
WV --> WC
CFG --> CB
DLB --> CB
```

**Diagram sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [ChineseHistoricalCalendar.cs:1-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L1-L233)
- [ChineseHistoricalEraDatabase.cs:1-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L1144)
- [ChineseHistoricalLocalizationBase.cs:1-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L1-L1013)
- [ChineseHistoricalEnUS.cs:1-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L1-L596)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [SiliconBeing.SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)

**Section sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [ChineseHistoricalCalendar.cs:1-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L1-L233)
- [ChineseHistoricalEraDatabase.cs:1-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L1144)
- [ChineseHistoricalLocalizationBase.cs:1-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L1-L1013)
- [ChineseHistoricalEnUS.cs:1-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L1-L596)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [SiliconBeing.SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)

## Core Components
- CalendarBase: Defines the contract for calendar systems, including component extraction, formatting, parsing, localization, and registry building.
- CalendarTimerResolvers: Bridges calendar conversions and scheduling by providing resolvers for next occurrence computation, date-time conversion, and pending checks.
- ChineseHistoricalCalendar: Implements a historical Chinese calendar with dynasty and era awareness, integrating with an era database and localization.
- ChineseHistoricalEraDatabase: Maintains a comprehensive database of dynasties and era names with start/end years and localization metadata.
- ChineseHistoricalLocalizationBase and concrete localizations: Provide localized dynasty and era names for display and user-facing strings.
- GregorianCalendar and ChineseLunarCalendar: Additional calendar implementations demonstrating the extensible architecture.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)

## Architecture Overview
The Calendar System follows a layered design:
- Abstraction Layer: CalendarBase defines the interface for calendar operations.
- Implementation Layer: Specific calendars (e.g., Gregorian, Chinese Historical, Chinese Lunar) implement CalendarBase.
- Data Layer: ChineseHistoricalEraDatabase stores historical era data and supports era lookup by dynasty and date.
- Integration Layer: CalendarTimerResolvers integrates with TimerSystem for scheduling and with web UI for management.
- Localization Layer: DefaultLocalizationBase and ChineseHistoricalLocalizationBase provide localized strings for calendar components and era names.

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
+static DefaultLocalizationBase GetLocalization()
}
class ChineseHistoricalCalendar {
-ChineseHistoricalEraDatabase _eraDatabase
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
}
class ChineseHistoricalEraDatabase {
+EraData GetEra(dynastyKey, eraKey)
+EraData GetEraByGregorianDate(year, month, day)
+EraData[] GetErasByDynasty(dynastyKey)
+string[] GetAllDynastyKeys()
+bool HasDynasty(dynastyKey)
}
class ChineseHistoricalLocalizationBase {
<<abstract>>
+string EraXiaDynasty
+string EraQinShiHuang
+string EraQianlong
+...
}
CalendarBase <|-- ChineseHistoricalCalendar
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
ChineseHistoricalCalendar --> ChineseHistoricalLocalizationBase : "localization"
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

## Detailed Component Analysis

### CalendarBase Abstraction
- Purpose: Provide a uniform interface for calendar operations across diverse calendar systems.
- Responsibilities:
  - Define calendar identity and display name.
  - Expose calendar components (year, month, day, hour, minute, second, dynasty, era).
  - Convert DateTime to calendar components and vice versa.
  - Localize component values and produce formatted/localized strings.
  - Build a registry of available calendars and resolve localization instances.

Key behaviors:
- Registry construction registers numerous calendars, including Gregorian, Buddhist, Chinese Lunar, and others.
- Localization retrieval selects the appropriate DefaultLocalizationBase based on configuration.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)

### CalendarTimerResolvers: Timer Resolution Mechanism
- Purpose: Bridge calendar-based scheduling with TimerSystem by providing resolvers and converters.
- Resolver types:
  - Next occurrence resolver: Computes the next valid occurrence given an anchor DateTime, calendar ID, and condition map.
  - Date-time converter: Converts a DateTime into calendar components for a given calendar ID.
  - Pending checker: Determines if a timer is pending based on status and trigger conditions.
- Behavior:
  - For the virtual “interval” calendar, resolves directly from time-span conditions.
  - For real calendars, iterates up to a bounded limit (default ~400 days) using CalendarBase.FromDateTime to match date conditions.
  - Supports time-only conditions (hour/minute/second) by adjusting the candidate time-of-day.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant REG as "Calendar Registry"
participant CAL as "CalendarBase"
TS->>CR : CreateResolver(registryFactory)
TS->>CR : CreateConverter(registryFactory)
TS->>CR : CreatePendingChecker()
Note over TS,CR : Timer scheduling
TS->>CR : ResolveNextOccurrence(anchor, calendarId, conditions)
CR->>REG : registryFactory()
REG-->>CR : Dictionary<string, CalendarBase>
CR->>CAL : FromDateTime(candidate) for each candidate
CAL-->>CR : components
CR->>CR : Match date conditions
CR-->>TS : next occurrence DateTime or null
Note over TS,CAL : Date-time conversion
TS->>CR : ConvertToCalendarComponents(dateTime, calendarId)
CR->>REG : registryFactory()
REG-->>CR : CalendarBase
CR->>CAL : FromDateTime(dateTime)
CAL-->>CR : components
CR-->>TS : components
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)

### ChineseHistoricalCalendar: Historical Calendar Implementation
- Purpose: Represent Chinese historical dates using dynasty and era names alongside Gregorian components.
- Features:
  - Components include year, month, day, hour, minute, second, plus dynasty and era placeholders.
  - Converts DateTime to components and formats a compact representation.
  - Localizes month names and day formatting using localization helpers.
  - Era determination logic:
    - ROC (1912–1949) and PRC (1949-present) handled as special cases.
    - Historical dynasties require era names; era data retrieved from the era database.
    - Lunar year approximation used to locate eras for pre-ROC dates.

```mermaid
flowchart TD
Start(["FromGregorian Entry"]) --> CheckPRC["Check PRC period (>= 1949-10-01)"]
CheckPRC --> |Yes| ReturnPRC["Return (year, month, day, 'PRC', null)"]
CheckPRC --> |No| CheckROC["Check ROC period (1912-1949-09-30)"]
CheckROC --> |Yes| CalcROC["rocYear = year - 1911<br/>Return (rocYear, month, day, 'ROC', null)"]
CheckROC --> |No| LunarYear["Get lunar year approximation"]
LunarYear --> FindEra["Find era by Gregorian date"]
FindEra --> EraFound{"Era found?"}
EraFound --> |Yes| CalcEraYear["eraYear = firstYear + (lunarYear - startYear)"]
CalcEraYear --> ReturnEra["Return (eraYear, month, day, dynastyKey, eraKey)"]
EraFound --> |No| ReturnUnknown["Return (year, month, day, 'Unknown', null)"]
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:168-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L168-L199)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

### ChineseHistoricalEraDatabase: Era Data Management
- Purpose: Maintain a comprehensive database of Chinese dynasties and era names with precise start/end Gregorian years.
- Data model:
  - EraData records include dynasty key, era key, localized names, start/end years, first year offset, and notes.
- Capabilities:
  - Lookup by dynasty and era keys.
  - Lookup by Gregorian date (year-only for pre-ROC; full date for post-ROC).
  - Retrieve all eras for a dynasty and check dynasty existence.

Implementation highlights:
- Initializes from localization data and populates era entries for ancient dynasties, Qin, Han (including Xin and Eastern Han), Three Kingdoms, Jin, Southern/Northern Dynasties, Sui, Tang, Five Dynasties and Ten Kingdoms, Song, Yuan, Ming, Qing, ROC, and PRC.
- Uses a service locator pattern to obtain DefaultLocalizationBase and ChineseHistoricalLocalizationBase for localized names.

**Section sources**
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)

### Localization Support for Chinese Historical Calendar
- ChineseHistoricalLocalizationBase defines abstract properties for all dynasties and era names, ensuring complete coverage for 28 dynasties and 296+ eras.
- Concrete localizations (e.g., ChineseHistoricalEnUS) provide English translations for dynasty and era names, notes, and period labels.
- Integration:
  - CalendarBase retrieves DefaultLocalizationBase based on configuration.
  - ChineseHistoricalCalendar uses localization for month names, day formatting, and component labels.
  - ChineseHistoricalEraDatabase uses localized names during initialization.

**Section sources**
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [CalendarBase.cs:129-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L129-L140)

### Additional Calendar Implementations
- GregorianCalendar: Standard proleptic Gregorian calendar implementation.
- ChineseLunarCalendar: Lunar calendar variant for comparison and demonstration of the extensible architecture.

These implementations follow the same CalendarBase contract, enabling seamless registration and usage within the registry.

**Section sources**
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)

## Dependency Analysis
- CalendarBase depends on:
  - DefaultLocalizationBase for localized calendar names and component labels.
  - Registry construction pulls in numerous calendar implementations.
- ChineseHistoricalCalendar depends on:
  - ChineseHistoricalEraDatabase for era lookups.
  - ChineseHistoricalLocalizationBase for localized dynasty and era names.
- CalendarTimerResolvers depends on:
  - CalendarBase registry factory for calendar-specific resolution.
  - TimerSystem for scheduling operations.
- Web integration depends on:
  - TimerController, TimerViewModel, and TimerView for calendar management UI.
  - DefaultConfigData and DefaultLocalizationBase for configuration and localization.

```mermaid
graph TB
CB["CalendarBase"] --> DLB["DefaultLocalizationBase"]
CB --> REG["Calendar Registry"]
CHC["ChineseHistoricalCalendar"] --> CHE["ChineseHistoricalEraDatabase"]
CHC --> CHLB["ChineseHistoricalLocalizationBase"]
CTR["CalendarTimerResolvers"] --> CB
CTR --> TS["TimerSystem"]
WC["TimerController"] --> TS
WTV["TimerViewModel"] --> WC
WV["TimerView"] --> WC
CFG["DefaultConfigData"] --> CB
```

**Diagram sources**
- [CalendarBase.cs:83-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L140)
- [ChineseHistoricalCalendar.cs:45-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L45-L233)
- [ChineseHistoricalEraDatabase.cs:96-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L118)
- [CalendarTimerResolvers.cs:39-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L94)
- [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)

**Section sources**
- [CalendarBase.cs:83-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L140)
- [ChineseHistoricalCalendar.cs:45-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L45-L233)
- [ChineseHistoricalEraDatabase.cs:96-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L118)
- [CalendarTimerResolvers.cs:39-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L94)
- [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)

## Performance Considerations
- Calendar registry construction enumerates many calendar implementations; keep the registry factory lazy or cached to avoid repeated instantiation overhead.
- CalendarTimerResolvers performs iterative date scanning up to a fixed limit; tuning this limit can balance accuracy and performance for long-range schedules.
- ChineseHistoricalCalendar era lookups rely on linear scans through era lists; consider indexing by start/end year ranges for improved lookup performance in future iterations.
- Localization retrieval occurs per calendar operation; cache localization instances where feasible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Unknown era or dynasty errors:
  - Symptom: ArgumentException indicating unknown era or missing era name for historical dynasties.
  - Cause: Attempting to convert a date without specifying an era for historical periods.
  - Resolution: Ensure era metadata is present in the era database and that localization is configured correctly.
- Incorrect historical date conversion:
  - Symptom: Unexpected dynasty/era mapping for pre-ROC dates.
  - Cause: Incorrect lunar year approximation or era boundary misalignment.
  - Resolution: Verify era database boundaries and lunar year calculation logic.
- Timer scheduling not triggering:
  - Symptom: Timers remain pending despite meeting conditions.
  - Cause: Conditions mismatch or candidate date limit reached.
  - Resolution: Review condition keys (date vs. time-only), adjust candidate window, and confirm calendar conversion results.
- Localization issues:
  - Symptom: Calendar names or era labels appear as keys instead of localized text.
  - Cause: Localization not selected or missing translation.
  - Resolution: Confirm language configuration and ensure DefaultLocalizationBase and ChineseHistoricalLocalizationBase are properly registered.

**Section sources**
- [ChineseHistoricalCalendar.cs:152-158](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L158)
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)
- [CalendarBase.cs:129-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L129-L140)

## Conclusion
The Calendar System provides a robust, extensible framework for multi-calendar operations. CalendarBase establishes a consistent interface, while CalendarTimerResolvers enables powerful time-based scheduling. The Chinese Historical Calendar demonstrates deep cultural integration through an extensive era database and localization support. Together with web UI and configuration layers, the system supports practical calendar configuration, timer setup, and cultural calendar usage for silicon beings and users alike.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Calendar configuration
  - Select language and localization:
    - Configure language in DefaultConfigData to influence CalendarBase.GetLocalization.
    - Ensure DefaultLocalizationBase is registered so calendars can retrieve localized names.
  - Reference paths:
    - [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
    - [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
    - [CalendarBase.cs:129-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L129-L140)

- Timer setup with calendar resolvers
  - Create resolver and converter delegates using CalendarTimerResolvers with a registry factory.
  - Compute next occurrence using conditions (date and/or time components).
  - Reference paths:
    - [CalendarTimerResolvers.cs:39-94](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L94)
    - [SiliconBeing.TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)

- Using the Chinese Historical Calendar
  - Convert a Gregorian date to a Chinese historical date with dynasty and era:
    - Call ChineseHistoricalCalendar.FromDateTime to obtain components.
    - Localize using TryGetComponentValueLocalization and Localize for display.
  - Reference paths:
    - [ChineseHistoricalCalendar.cs:67-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L130)
    - [ChineseHistoricalEraDatabase.cs:126-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L126-L178)

- Web interface for calendar management
  - Manage timers and calendar views via TimerController, TimerViewModel, and TimerView.
  - Reference paths:
    - [Web.TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
    - [Web.TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
    - [Web.TimerView.cs](file://src/SiliconLife.Default/Web/Views/TimerView.cs)
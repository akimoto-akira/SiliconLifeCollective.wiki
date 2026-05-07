# Calendar Architecture

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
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

## Introduction
This document explains the Calendar System architecture, focusing on the abstract CalendarBase design, inheritance patterns, and shared interface contracts. It documents the timer resolution system for calendar-based scheduling, date parsing utilities, and incomplete date handling mechanisms. It also describes the extensibility framework for adding new calendar types and integrates the localization framework so calendars adapt to different cultural contexts.

## Project Structure
The calendar system is primarily located under the Common library’s Calendar namespace and leverages the Localization framework for cultural adaptation. Supporting types for scheduling and partial date handling live in the Core library.

```mermaid
graph TB
subgraph "SiliconLife.Common"
CB["CalendarBase.cs"]
GCal["GregorianCalendar.cs"]
BCal["BuddhistCalendar.cs"]
ICal["IslamicCalendar.cs"]
CHCal["ChineseHistoricalCalendar.cs"]
CHDb["ChineseHistoricalEraDatabase.cs"]
CTR["CalendarTimerResolvers.cs"]
DLoc["DefaultLocalizationBase.cs"]
end
subgraph "SiliconLife.Core"
LocMgr["LocalizationManager.cs"]
Incomp["IncompleteDate.cs"]
end
CB --> GCal
CB --> BCal
CB --> ICal
CB --> CHCal
CHCal --> CHDb
CTR --> CB
CTR --> LocMgr
CB --> DLoc
DLoc --> LocMgr
Incomp -. "used by scheduling" .-> CTR
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L800)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

**Section sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [IncompleteDate.cs:1-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L269)

## Core Components
- CalendarBase: Defines the contract for calendar implementations, including component identification, conversion from DateTime, parsing/localization, and a registry builder.
- Concrete calendars: Gregorian, Buddhist, Islamic, and Chinese Historical calendars implement CalendarBase and localize via DefaultLocalizationBase.
- CalendarTimerResolvers: Bridges calendar logic with the TimerSystem by providing resolvers, converters, and pending checks using CalendarBase.FromDateTime generically.
- Localization framework: DefaultLocalizationBase supplies localized strings for calendar components and dates; LocalizationManager manages localization instances.
- IncompleteDate: Represents partial date/time ranges and supports expansion and comparison for flexible scheduling.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

## Architecture Overview
The calendar system follows a plugin-like architecture:
- CalendarBase defines a common interface and a static registry builder that instantiates and registers calendars.
- Calendar implementations depend on DefaultLocalizationBase for localized labels and values.
- CalendarTimerResolvers consumes the registry to resolve next occurrences and convert dates for scheduling.
- IncompleteDate supports flexible date matching and range computation for scheduling and filtering.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(string,int,out string)
+string Format(Dictionary~string,int~)
+Dictionary~string,int~ Parse(string)
+string Localize(Dictionary~string,int~)
+static Dictionary~string,CalendarBase~ BuildCalendarRegistry()
+static DefaultLocalizationBase GetLocalization()
}
class GregorianCalendar
class BuddhistCalendar
class IslamicCalendar
class ChineseHistoricalCalendar
class DefaultLocalizationBase
class LocalizationManager
class CalendarTimerResolvers {
+CreateResolver(Func~Dictionary~string,CalendarBase~~)
+CreateConverter(Func~Dictionary~string,CalendarBase~~)
+CreatePendingChecker()
}
class IncompleteDate
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- ChineseHistoricalCalendar
GregorianCalendar --> DefaultLocalizationBase
BuddhistCalendar --> DefaultLocalizationBase
IslamicCalendar --> DefaultLocalizationBase
ChineseHistoricalCalendar --> DefaultLocalizationBase
CalendarTimerResolvers --> CalendarBase : "uses registry"
CalendarTimerResolvers --> LocalizationManager : "via CalendarBase.GetLocalization()"
IncompleteDate .. CalendarTimerResolvers : "used by scheduling"
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

## Detailed Component Analysis

### CalendarBase: Abstract Contract and Registry
- Responsibilities:
  - Define the calendar contract: identifiers, component mapping, conversions, parsing, localization, and formatting.
  - Provide a static registry builder that instantiates and registers calendars.
  - Provide a localization accessor that selects the appropriate DefaultLocalizationBase based on the configured language.
- Extensibility:
  - New calendars only need to implement the abstract members and be registered in the static builder.
- Localization integration:
  - Uses LocalizationManager and Config to select the current language and fetch a DefaultLocalizationBase instance.

```mermaid
sequenceDiagram
participant App as "Caller"
participant Base as "CalendarBase"
participant LocMgr as "LocalizationManager"
participant Cal as "Concrete Calendar"
App->>Base : BuildCalendarRegistry()
Base->>Base : GetLocalization()
Base->>LocMgr : TryGetLocalization(language)
LocMgr-->>Base : DefaultLocalizationBase
Base->>Cal : new ConcreteCalendar(localization)
Base-->>App : Dictionary<string, CalendarBase>
```

**Diagram sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [LocalizationManager.cs:67-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L103)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)

### Gregorian Calendar Implementation
- Components: year, month, day, hour, minute, second, weekday.
- Localization: Uses DefaultLocalizationBase for component labels and localized formatting of year, month, day, and time units.
- Parsing/Formatting: Supports standard ISO-like formats for date and datetime.

```mermaid
classDiagram
class GregorianCalendar {
-DefaultLocalizationBase _localization
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(...)
+string Format(...)
+Dictionary~string,int~ Parse(string)
+string Localize(...)
}
GregorianCalendar --> DefaultLocalizationBase
```

**Diagram sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)

### Chinese Historical Calendar
- Purpose: Encodes Chinese dynastic and era names alongside Gregorian dates.
- Features:
  - Converts Gregorian dates to a “year within era” plus dynasty/era metadata.
  - Supports ROC and PRC eras directly.
  - Employs ChineseHistoricalEraDatabase for era start/end years and localized names.
- Localization: Uses DefaultLocalizationBase and a specialized localization base for Chinese historical context.

```mermaid
classDiagram
class ChineseHistoricalCalendar {
-ChineseHistoricalEraDatabase _eraDatabase
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(...)
+string Format(...)
+Dictionary~string,int~ Parse(string)
+string Localize(...)
}
class ChineseHistoricalEraDatabase {
+EraData GetEra(string,string)
+EraData GetEraByGregorianDate(int,int,int)
+string[] GetAllDynastyKeys()
}
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L800)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-800](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L800)

### Other Calendar Implementations
- BuddhistCalendar: Adds a fixed offset to the Gregorian year and localizes accordingly.
- IslamicCalendar: Implements tabular Hijri conversion via Julian Day Number calculations.

**Section sources**
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)

### Timer Resolution System
- CalendarTimerResolvers bridges scheduling with calendar logic:
  - Resolver: Given an anchor DateTime, calendar id, and condition map, finds the next occurrence by scanning days until conditions match via CalendarBase.FromDateTime.
  - Converter: Converts a DateTime to calendar components using the registry.
  - Pending checker: Standard logic to determine if a timer is eligible to trigger.
  - Special-case interval calendar: Computes next occurrence directly from time-span conditions.

```mermaid
flowchart TD
Start(["ResolveCalendar(anchor, calendar, conditions)"]) --> Init["Initialize candidate = anchor+1 day<br/>limit = anchor+400 days"]
Init --> Loop{"candidate <= limit?"}
Loop --> |Yes| Get["components = calendar.FromDateTime(candidate)"]
Get --> Match{"MatchesDateConditions(components, conditions)?"}
Match --> |Yes| AddTOD["return candidate.Date + TimeOfDay"]
Match --> |No| Inc["candidate = candidate + 1 day"] --> Loop
Loop --> |No| None["return null"]
```

**Diagram sources**
- [CalendarTimerResolvers.cs:112-146](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L112-L146)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)

### Date Parsing Utilities and Incomplete Date Handling
- IncompleteDate represents partial date/time with nullable components. It supports:
  - Matching a concrete DateTime against non-null components.
  - Computing inclusive start/end ranges for unspecified components.
  - Comparisons and ordering by expanding nulls to minimum values.
  - Expansion to finer granularity for scheduling and UI rendering.
- Integration with scheduling:
  - Used by CalendarTimerResolvers to scan candidates and by UI/tooling to present flexible date selections.

```mermaid
flowchart TD
A["Instantiate IncompleteDate(year, month?, day?, hour?, minute?, second?)"] --> B["Validate ranges"]
B --> C{"Matches(target)?"}
C --> |Yes| D["True if all non-null components equal"]
C --> |No| E["False"]
D --> F["GetRange(refMonth) -> (Start, End)"]
E --> F
F --> G["Expand(expandToSecond?) -> array of IncompleteDate"]
```

**Diagram sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

**Section sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

### Localization Framework Integration
- DefaultLocalizationBase provides localized strings for calendar components and formatted dates.
- CalendarBase.GetLocalization obtains the current DefaultLocalizationBase via LocalizationManager and Config.
- Concrete calendars call localization methods to render human-readable strings and component labels.

```mermaid
sequenceDiagram
participant Cal as "CalendarBase"
participant LM as "LocalizationManager"
participant L as "DefaultLocalizationBase"
Cal->>LM : TryGetLocalization(language)
LM-->>Cal : DefaultLocalizationBase
Cal->>L : Get localized component names and formats
Cal-->>Cal : Use L for Localize/Format/TryGetComponentValueLocalization
```

**Diagram sources**
- [CalendarBase.cs:125-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L125-L141)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [LocalizationManager.cs:67-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L103)

**Section sources**
- [CalendarBase.cs:125-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L125-L141)
- [DefaultLocalizationBase.cs:23-800](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L800)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)

## Dependency Analysis
- CalendarBase depends on:
  - DefaultLocalizationBase for localized component names and values.
  - LocalizationManager indirectly via CalendarBase.GetLocalization.
- Concrete calendars depend on DefaultLocalizationBase for rendering.
- CalendarTimerResolvers depends on CalendarBase registry and uses CalendarBase.FromDateTime generically.
- IncompleteDate is consumed by scheduling logic and UI components.

```mermaid
graph LR
CalendarBase --> DefaultLocalizationBase
GregorianCalendar --> DefaultLocalizationBase
BuddhistCalendar --> DefaultLocalizationBase
IslamicCalendar --> DefaultLocalizationBase
ChineseHistoricalCalendar --> DefaultLocalizationBase
CalendarTimerResolvers --> CalendarBase
CalendarTimerResolvers --> DefaultLocalizationBase
IncompleteDate -. "consumed by" .-> CalendarTimerResolvers
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

## Performance Considerations
- Calendar resolution scans up to a bounded horizon (e.g., 400 days) to find the next occurrence; keep condition sets minimal to reduce iterations.
- Using the interval calendar avoids scanning by computing a direct TimeSpan addition.
- IncompleteDate expansion can grow combinatorially; use expandToSecond judiciously and cache expanded arrays when reused.

## Troubleshooting Guide
- No DefaultLocalizationBase registered:
  - Ensure a DefaultLocalizationBase instance is available for the selected language via LocalizationManager.
- Calendar not found by id:
  - Verify the calendar id is registered in CalendarBase.BuildCalendarRegistry and matches the id returned by the calendar.
- Parsing failures:
  - Confirm input strings match supported formats in calendar Parse methods.
- Incorrect localization:
  - Check Config language selection and that the corresponding localization factory is registered in LocalizationManager.

**Section sources**
- [CalendarBase.cs:125-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L125-L141)
- [LocalizationManager.cs:67-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L103)
- [GregorianCalendar.cs:108-115](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L108-L115)
- [BuddhistCalendar.cs:83-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L83-L90)
- [IslamicCalendar.cs:118-125](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L118-L125)

## Conclusion
The Calendar System is designed around a clean abstraction (CalendarBase) and a registry-driven discovery mechanism. Concrete calendars encapsulate culture-specific logic and rely on DefaultLocalizationBase for internationalization. CalendarTimerResolvers provides a generic bridge to scheduling, while IncompleteDate enables flexible date handling. This architecture supports easy extension with new calendars and robust localization across cultures.
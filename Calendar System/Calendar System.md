# Calendar System

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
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
This document describes the Calendar System that supports multiple historical and cultural calendar systems. It explains the CalendarBase architecture, individual calendar implementations (Gregorian, Buddhist, Islamic, Hebrew, Chinese Historical, and many others), calendar conversion algorithms, timer resolution system, date parsing utilities, and incomplete date handling. It also documents localization support, timezone handling considerations, leap year calculations, calendar era transitions, and guidance for extending the system with new calendar types and customizing existing ones.

## Project Structure
The Calendar System is organized around a shared base class and per-calendar implementations, with a central registry and localization infrastructure. Supporting components include a timer resolution bridge and a flexible incomplete date model for partial temporal expressions.

```mermaid
graph TB
subgraph "Calendar Base"
CB["CalendarBase.cs"]
end
subgraph "Calendar Implementations"
GC["GregorianCalendar.cs"]
BC["BuddhistCalendar.cs"]
IC["IslamicCalendar.cs"]
HC["HebrewCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
end
subgraph "Chinese Historical Support"
CHERD["ChineseHistoricalEraDatabase.cs"]
CHLB["ChineseHistoricalLocalizationBase.cs"]
end
subgraph "Integration"
CTR["CalendarTimerResolvers.cs"]
ID["IncompleteDate.cs"]
end
subgraph "Localization"
DLoc["DefaultLocalizationBase.cs"]
LM["LocalizationManager.cs"]
Lang["Language.cs"]
end
CB --> GC
CB --> BC
CB --> IC
CB --> HC
CB --> CHC
CHC --> CHERD
CHC --> CHLB
CB --> DLoc
DLoc --> LM
LM --> Lang
CTR --> CB
CTR --> ID
```

**Diagram sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [GregorianCalendar.cs:1-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L1-L131)
- [BuddhistCalendar.cs:1-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L1-L100)
- [IslamicCalendar.cs:1-138](file://src/SiliconLife.Common/Calendar/IsliconLife.Common/Calendar/IslamicCalendar.cs#L1-L138)
- [HebrewCalendar.cs:1-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L1-L193)
- [ChineseHistoricalCalendar.cs:1-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L1-L233)
- [ChineseHistoricalEraDatabase.cs:1-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L1144)
- [ChineseHistoricalLocalizationBase.cs:1-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L1-L1013)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [IncompleteDate.cs:1-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L269)
- [DefaultLocalizationBase.cs:1-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L1-L3111)
- [LocalizationManager.cs:1-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L1-L132)
- [Language.cs:1-171](file://src/SiliconLife.Core/Localization/Language.cs#L1-L171)

**Section sources**
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [CalendarTimerResolvers.cs:1-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L1-L177)
- [IncompleteDate.cs:1-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L1-L269)
- [DefaultLocalizationBase.cs:1-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L1-L3111)
- [LocalizationManager.cs:1-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L1-L132)
- [Language.cs:1-171](file://src/SiliconLife.Core/Localization/Language.cs#L1-L171)

## Core Components
- CalendarBase: Defines the contract for calendar systems, including component extraction, localization, formatting, parsing, and registry building.
- Individual calendars: Implementations for Gregorian, Buddhist, Islamic, Hebrew, and Chinese Historical calendars, plus many others.
- Timer resolvers: Bridge between the TimerSystem and calendar-based scheduling using CalendarBase.
- IncompleteDate: Represents partial temporal expressions with nullable components and range computation.
- Localization: Centralized localization via DefaultLocalizationBase and LocalizationManager with Language enumeration.

**Section sources**
- [CalendarBase.cs:19-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L19-L141)
- [GregorianCalendar.cs:18-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L18-L131)
- [BuddhistCalendar.cs:18-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L18-L100)
- [IslamicCalendar.cs:18-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L18-L138)
- [HebrewCalendar.cs:18-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L18-L193)
- [ChineseHistoricalCalendar.cs:19-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L19-L233)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [IncompleteDate.cs:22-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L22-L269)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)
- [Language.cs:16-171](file://src/SiliconLife.Core/Localization/Language.cs#L16-L171)

## Architecture Overview
The system centers on CalendarBase, which exposes a uniform interface for converting DateTime to calendar components, formatting, parsing, and localization. A registry maps calendar IDs to instances. Timer resolvers use this registry to compute next occurrences and convert times to calendar component sets. Localization is injected into calendar constructors and used for month names, weekdays, and formatted outputs.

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
class GregorianCalendar
class BuddhistCalendar
class IslamicCalendar
class HebrewCalendar
class ChineseHistoricalCalendar
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- ChineseHistoricalCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

## Detailed Component Analysis

### CalendarBase
- Responsibilities:
  - Define calendar identity and display name.
  - Expose component metadata and localization.
  - Convert DateTime to calendar components and back.
  - Format and parse textual representations.
  - Build a registry of calendars and resolve localization.
- Registry:
  - Centralized registration of calendars including Gregorian, Buddhist, Juche, ROC, Chula Sakarat, Julian, Khmer, Zoroastrian, French Republican, Coptic, Ethiopian, Islamic, Hebrew, Persian, Indian, Saka, Vikram Samvat, Javanese, Mongolian, Tibetan, Mayan, Cherokee, Inuit, Roman, Chinese Lunar, Vietnamese, Japanese, Sexagenary, Yi, Dai, Dehong Dai.
- Localization:
  - Retrieves DefaultLocalizationBase based on configured language and falls back to a default if missing.

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)

### Gregorian Calendar
- Components: year, month, day, hour, minute, second, weekday.
- Localization: Uses DefaultLocalizationBase for month names, weekday names, and formatted components.
- Parsing: Supports yyyy-MM-dd and yyyy-MM-dd HH:mm:ss formats.

**Section sources**
- [GregorianCalendar.cs:18-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L18-L131)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Buddhist Calendar
- Implementation: Adds a fixed offset to the Gregorian year.
- Components: year, month, day, hour, minute, second.
- Localization: Uses DefaultLocalizationBase for Buddhist-specific formatting and month names.

**Section sources**
- [BuddhistCalendar.cs:18-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L18-L100)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Islamic Calendar (Hijri)
- Algorithm: Uses a tabular method with a fixed epoch to convert between Gregorian and Islamic dates.
- Components: year, month, day, hour, minute, second.
- Localization: Uses DefaultLocalizationBase for Islamic-specific formatting and month names.

**Section sources**
- [IslamicCalendar.cs:18-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L18-L138)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Hebrew Calendar
- Algorithm: Uses a lunisolar cycle with leap years and month lengths computed from elapsed days.
- Components: year, month, day, hour, minute, second.
- Localization: Uses DefaultLocalizationBase for Hebrew-specific formatting and month names.

**Section sources**
- [HebrewCalendar.cs:18-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L18-L193)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Chinese Historical Calendar
- Purpose: Converts Gregorian dates to a historical Chinese dating system with dynasty and era names.
- Components: year, month, day, hour, minute, second, plus dynasty and era metadata.
- Conversion:
  - From Gregorian: Determines PRC/ROC/Common Era or maps to a historical dynasty-era using a database.
  - To Gregorian: Applies dynasty/era rules and lunar-year approximations for era year calculation.
- Localization:
  - Uses DefaultLocalizationBase for component formatting and month/day names.
  - Uses ChineseHistoricalLocalizationBase for dynasty and era names.

**Section sources**
- [ChineseHistoricalCalendar.cs:19-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L19-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Timer Resolution System
- Resolvers:
  - CreateResolver: Builds a resolver that finds next occurrence for a given calendar and conditions.
  - CreateConverter: Converts a DateTime to calendar components using the registry.
  - CreatePendingChecker: Standard pending timer checking logic.
- Behavior:
  - For real calendars: Searches day-by-day using CalendarBase.FromDateTime until conditions match.
  - For virtual "interval" calendar: Computes next occurrence directly from time-span conditions.

```mermaid
sequenceDiagram
participant TS as "TimerSystem"
participant CR as "CalendarTimerResolvers"
participant REG as "CalendarBase.BuildCalendarRegistry()"
participant CAL as "CalendarBase"
TS->>CR : CreateResolver(registryFactory)
CR->>REG : BuildCalendarRegistry()
REG-->>CR : Dictionary<string, CalendarBase>
TS->>CR : Resolve(anchor, calendarId, conditions)
alt calendarId == "interval"
CR-->>TS : Compute directly from time-span
else real calendar
CR->>CAL : FromDateTime(candidate)
CAL-->>CR : components
CR-->>TS : Next occurrence or null
end
```

**Diagram sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

### Date Parsing Utilities
- Gregorian: Supports yyyy-MM-dd and yyyy-MM-dd HH:mm:ss formats.
- Buddhist: Supports yyyy-MM-dd and yyyy-MM-dd HH:mm:ss formats.
- Islamic: Supports yyyy-MM-dd and yyyy-MM-dd HH:mm:ss formats.
- Hebrew: Supports yyyy-MM-dd and yyyy-MM-dd HH:mm:ss formats.
- Chinese Historical: Supports yyyy-MM-dd and yyyy-M-d formats.

**Section sources**
- [GregorianCalendar.cs:108-115](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L108-L115)
- [BuddhistCalendar.cs:83-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L83-L90)
- [IslamicCalendar.cs:118-125](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L118-L125)
- [HebrewCalendar.cs:173-180](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L173-L180)
- [ChineseHistoricalCalendar.cs:110-117](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L110-L117)

### Incomplete Date Handling
- Purpose: Represent partial temporal expressions (e.g., “April 2026” or “2:30 PM”).
- Components: Year required; month/day/hour/minute/second are nullable.
- Operations:
  - Matches(DateTime): Tests if a concrete DateTime fits the non-null components.
  - GetRange(refMonth): Computes inclusive start/end range by expanding unspecified components.
  - CompareTo: Component-wise comparison treating nulls as minimum values.
  - Expand: Recursively expands to finer granularity (optional second-level expansion).

```mermaid
flowchart TD
Start(["Start"]) --> CheckYear["Check Year"]
CheckYear --> CheckMonth["Check Month (nullable)"]
CheckMonth --> CheckDay["Check Day (nullable)"]
CheckDay --> CheckHour["Check Hour (nullable)"]
CheckHour --> CheckMinute["Check Minute (nullable)"]
CheckMinute --> CheckSecond["Check Second (nullable)"]
CheckSecond --> Done(["Return Match Result"])
```

**Diagram sources**
- [IncompleteDate.cs:83-92](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L83-L92)

**Section sources**
- [IncompleteDate.cs:22-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L22-L269)

### Localization Support
- DefaultLocalizationBase: Supplies UI strings and localized formatting methods used by calendars.
- LocalizationManager: Singleton registry and retrieval of localization instances by Language.
- Language: Enumerates supported locales.

**Section sources**
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)
- [LocalizationManager.cs:19-132](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L132)
- [Language.cs:16-171](file://src/SiliconLife.Core/Localization/Language.cs#L16-L171)

### Timezone Handling
- The calendar system operates on DateTime values and does not include explicit timezone conversion logic. When integrating with external systems, ensure DateTime values are normalized to the intended timezone before conversion.

[No sources needed since this section provides general guidance]

### Leap Year Calculations
- Gregorian: Implemented by DateTime.DaysInMonth and standard leap rules.
- Hebrew: Leap year detection via a 19-year Metonic cycle; month lengths vary accordingly.
- Islamic: Tabular method with accumulated months and fixed average length.

**Section sources**
- [HebrewCalendar.cs:50-97](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L50-L97)
- [IslamicCalendar.cs:50-62](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L50-L62)

### Calendar Era Transitions
- Gregorian: No era transitions; uses proleptic Gregorian.
- Buddhist: Fixed year offset; no era transitions.
- Islamic: Transition from Julian to Hijri epoch; conversion routines handle the shift.
- Hebrew: Era defined by the lunisolar cycle; transitions occur with leap months and year increments.
- Chinese Historical: Era determined by dynasty and era names; transitions align with historical records.

**Section sources**
- [IslamicCalendar.cs:18-21](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L18-L21)
- [HebrewCalendar.cs:19-24](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L19-L24)
- [ChineseHistoricalCalendar.cs:132-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L132-L199)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)

### Extending the System with New Calendar Types
Steps to add a new calendar:
1. Create a new class inheriting from CalendarBase.
2. Implement:
   - CalendarId and CalendarName
   - GetComponents
   - FromDateTime
   - TryGetComponentValueLocalization
   - Format and Parse
   - Localize
3. Inject localization via constructor and use DefaultLocalizationBase for month/day/weekday formatting.
4. Register the calendar in CalendarBase.BuildCalendarRegistry.
5. Add localization strings in DefaultLocalizationBase and ensure LocalizationManager can construct them.

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)

### Customizing Existing Implementations
- Modify component labels and localized strings in DefaultLocalizationBase.
- Adjust parsing formats in Parse methods to support additional patterns.
- Extend TryGetComponentValueLocalization to add new localized formats for components.

**Section sources**
- [GregorianCalendar.cs:75-89](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L75-L89)
- [BuddhistCalendar.cs:60-73](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L60-L73)
- [IslamicCalendar.cs:88-102](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L88-L102)
- [HebrewCalendar.cs:144-157](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L144-L157)
- [ChineseHistoricalCalendar.cs:84-97](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L84-L97)

## Dependency Analysis
- CalendarBase depends on DefaultLocalizationBase for localized component names and formatting.
- Individual calendars depend on DefaultLocalizationBase for month names, weekdays, and formatted outputs.
- Chinese Historical Calendar additionally depends on ChineseHistoricalEraDatabase and ChineseHistoricalLocalizationBase.
- CalendarTimerResolvers depends on CalendarBase registry and uses it generically for all calendars except the virtual "interval" calendar.
- IncompleteDate is independent and integrates with timer logic via Matches and GetRange.

```mermaid
graph LR
DLoc["DefaultLocalizationBase"] --> CB["CalendarBase"]
CB --> GC["GregorianCalendar"]
CB --> BC["BuddhistCalendar"]
CB --> IC["IslamicCalendar"]
CB --> HC["HebrewCalendar"]
CB --> CHC["ChineseHistoricalCalendar"]
CHC --> CHERD["ChineseHistoricalEraDatabase"]
CHC --> CHLB["ChineseHistoricalLocalizationBase"]
CTR["CalendarTimerResolvers"] --> CB
CTR --> ID["IncompleteDate"]
```

**Diagram sources**
- [CalendarBase.cs:14-16](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L14-L16)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)
- [ChineseHistoricalCalendar.cs:14-16](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L14-L16)
- [ChineseHistoricalEraDatabase.cs:1-18](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L18)
- [ChineseHistoricalLocalizationBase.cs:14-15](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L14-L15)
- [CalendarTimerResolvers.cs:14-16](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L14-L16)
- [IncompleteDate.cs:14-16](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L14-L16)

**Section sources**
- [CalendarBase.cs:14-16](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L14-L16)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)
- [ChineseHistoricalCalendar.cs:14-16](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L14-L16)
- [ChineseHistoricalEraDatabase.cs:1-18](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L18)
- [ChineseHistoricalLocalizationBase.cs:14-15](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L14-L15)
- [CalendarTimerResolvers.cs:14-16](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L14-L16)
- [IncompleteDate.cs:14-16](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L14-L16)

## Performance Considerations
- CalendarBase registry construction: Building the registry instantiates all calendar implementations; cache the registry if reused frequently.
- Timer resolution: For non-interval calendars, the resolver performs daily iteration up to a limit; keep condition sets minimal to reduce iterations.
- IncompleteDate range computation: Expanding unspecified components increases computational load; avoid unnecessary expansions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Unknown calendar ID: Ensure the calendar is registered in CalendarBase.BuildCalendarRegistry.
- Parsing failures: Verify input format matches the calendar’s Parse method expectations.
- Localization errors: Confirm DefaultLocalizationBase is available and LocalizationManager is configured for the desired Language.
- Timer resolution timeout: Narrow the condition set or use the "interval" calendar for pure time-of-day scheduling.

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:108-115](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L108-L115)
- [BuddhistCalendar.cs:83-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L83-L90)
- [IslamicCalendar.cs:118-125](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L118-L125)
- [HebrewCalendar.cs:173-180](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L173-L180)
- [DefaultLocalizationBase.cs:19-3111](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L3111)
- [LocalizationManager.cs:67-103](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L67-L103)

## Conclusion
The Calendar System provides a robust, extensible foundation for multiple calendar systems with strong localization support and integrated timer resolution. By leveraging CalendarBase, developers can add new calendars, customize existing ones, and integrate with scheduling and UI components seamlessly.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Converting a Gregorian date to multiple calendars:
  - Use CalendarBase.BuildCalendarRegistry to obtain a registry.
  - Call FromDateTime on each calendar to retrieve component dictionaries.
  - Use Localize to produce human-readable strings.

- Parsing a date string:
  - Choose the appropriate calendar’s Parse method based on expected format.
  - Example formats:
    - Gregorian: "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss"
    - Buddhist: "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss"
    - Islamic: "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss"
    - Hebrew: "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss"
    - Chinese Historical: "yyyy-MM-dd" or "yyyy-M-d"

- Using IncompleteDate:
  - Create an IncompleteDate with only the year to represent “any month/day of that year.”
  - Use GetRange to compute the full range and Matches to test candidate dates.

- Timer scheduling:
  - Use CalendarTimerResolvers.CreateResolver with a registry factory.
  - Provide conditions such as year/month/day and optional time-of-day components.
  - For pure time-of-day triggers, use the "interval" calendar with days/hours/minutes/seconds.

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:108-115](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L108-L115)
- [BuddhistCalendar.cs:83-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L83-L90)
- [IslamicCalendar.cs:118-125](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L118-L125)
- [HebrewCalendar.cs:173-180](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L173-L180)
- [ChineseHistoricalCalendar.cs:110-117](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L110-L117)
- [IncompleteDate.cs:103-124](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L103-L124)
- [CalendarTimerResolvers.cs:39-56](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L39-L56)
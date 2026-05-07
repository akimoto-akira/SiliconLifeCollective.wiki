# Chinese Historical Calendar

<cite>
**Referenced Files in This Document**
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [SexagenaryCalendar.cs](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [ChineseHistoricalDeDE.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs)
- [ChineseHistoricalFrFR.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalFrFR.cs)
- [calendar-system.md](file://docs/en/calendar-system.md)
- [README.md](file://docs/en/README.md)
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
This document explains the Chinese Historical Calendar system implemented in the project, focusing on:
- Converting modern Gregorian dates to Chinese historical dates using dynastic era names
- Supporting the Ganzhi sexagenary cycle alongside dynastic eras
- Managing an extensive era database spanning ancient to modern periods
- Providing localization across multiple languages and regions
- Practical examples for historical conversions, festival calculations, and cultural insights

The system integrates seamlessly with the broader calendar ecosystem, offering precise conversions and rich cultural context.

## Project Structure
The Chinese Historical Calendar resides in the calendar subsystem and leverages a modular design:
- A primary calendar class for historical era conversions
- A sexagenary cycle calendar for Ganzhi year/month/day components
- An era database containing dynastic periods and era names
- Extensive localization classes for multiple languages/regions

```mermaid
graph TB
subgraph "Calendar Subsystem"
CHC["ChineseHistoricalCalendar.cs"]
SEC["SexagenaryCalendar.cs"]
ERADB["ChineseHistoricalEraDatabase.cs"]
LOCBASE["ChineseHistoricalLocalizationBase.cs"]
ENUS["ChineseHistoricalEnUS.cs"]
ZHCN["ChineseHistoricalZhCN.cs"]
DEDE["ChineseHistoricalDeDE.cs"]
FRFR["ChineseHistoricalFrFR.cs"]
end
CHC --> ERADB
CHC --> LOCBASE
LOCBASE --> ENUS
LOCBASE --> ZHCN
LOCBASE --> DEDE
LOCBASE --> FRFR
SEC --> LOCBASE
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [SexagenaryCalendar.cs:23-184](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L23-L184)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [ChineseHistoricalZhCN.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs#L19-L596)
- [ChineseHistoricalDeDE.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs#L19-L596)
- [ChineseHistoricalFrFR.cs:19-587](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalFrFR.cs#L19-L587)

**Section sources**
- [README.md:32-423](file://docs/en/README.md#L32-L423)
- [calendar-system.md:1-330](file://docs/en/calendar-system.md#L1-L330)

## Core Components
- Chinese Historical Calendar: Converts Gregorian dates to dynastic-era dates and formats them with dynasty and era names. It also supports ROC and PRC eras for modern periods.
- Sexagenary Calendar: Computes the Ganzhi (Heavenly Stems + Earthly Branches) cycle for year, month, day, and time components.
- Era Database: Maintains comprehensive dynastic periods, era names, and start/end years for historical accuracy.
- Localization: Provides localized dynasty and era names across multiple languages/regions.

Key capabilities:
- From Gregorian to historical date conversion
- From historical date to Gregorian reverse conversion
- Formatting and localization of dynasty/era names
- Integration with broader calendar tooling

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [SexagenaryCalendar.cs:23-184](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L23-L184)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

## Architecture Overview
The Chinese Historical Calendar architecture combines:
- Calendar logic (conversion, formatting, parsing)
- Era database lookup and filtering
- Localization abstraction and implementations
- Integration with the broader calendar tooling

```mermaid
sequenceDiagram
participant Client as "Client"
participant CHC as "ChineseHistoricalCalendar"
participant DB as "ChineseHistoricalEraDatabase"
participant LOC as "DefaultLocalizationBase"
Client->>CHC : "Convert Gregorian to Historical"
CHC->>DB : "GetEraByGregorianDate(year, month, day)"
DB-->>CHC : "EraData"
CHC->>LOC : "Localize dynasty/era names"
LOC-->>CHC : "Localized strings"
CHC-->>Client : "Historical date components"
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:67-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L199)
- [ChineseHistoricalEraDatabase.cs:140-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L140-L178)

## Detailed Component Analysis

### Chinese Historical Calendar
Responsibilities:
- Exposes calendar components (year, month, day, dynasty, era, time)
- Converts Gregorian dates to historical dynastic-era dates
- Formats and localizes output using localization services
- Supports ROC and PRC eras for modern periods

Algorithm highlights:
- Modern period detection (ROC vs PRC) based on year thresholds
- Historical period mapping using the era database
- Lunar year approximation for era alignment prior to 1912
- Reverse conversion from historical to Gregorian

```mermaid
flowchart TD
Start(["From Gregorian"]) --> CheckModern["Check modern era thresholds"]
CheckModern --> |ROC| ROC["Return ROC year"]
CheckModern --> |PRC| PRC["Return PRC year"]
CheckModern --> |Historical| Lunar["Approximate lunar year"]
Lunar --> Lookup["Lookup era by Gregorian date"]
Lookup --> Found{"Era found?"}
Found --> |Yes| CalcYear["Compute era year"]
Found --> |No| Unknown["Return unknown"]
CalcYear --> FormatOut["Format components"]
ROC --> FormatOut
PRC --> FormatOut
Unknown --> FormatOut
FormatOut --> End(["Return result"])
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:168-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L168-L199)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)

### Sexagenary Calendar
Responsibilities:
- Computes Ganzhi components for year, month, day, and time
- Uses a fixed reference point for year/month Ganzhi and JDN for day Ganzhi
- Integrates with localization for stem/branch names

Algorithm highlights:
- Year Ganzhi based on lunar year offset from a known reference
- Month Ganzhi derived from year Ganzhi and lunar month
- Day Ganzhi computed from a reference JDN and offset
- Gregorian to JDN conversion included

```mermaid
flowchart TD
Start(["FromDateTime"]) --> JDN["GregorianToJDN(year, month, day)"]
Start --> LunarYear["ApproxLunarYear(year, month)"]
Start --> LunarMonth["Use month as lunar month"]
JDN --> DayGanzhi["Compute day Ganzhi from JDN"]
LunarYear --> YearGanzhi["Compute year Ganzhi"]
LunarMonth --> MonthGanzhi["Compute month Ganzhi"]
YearGanzhi --> Components["Assemble components"]
MonthGanzhi --> Components
DayGanzhi --> Components
Components --> End(["Return components"])
```

**Diagram sources**
- [SexagenaryCalendar.cs:99-121](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L99-L121)
- [SexagenaryCalendar.cs:79-93](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L79-L93)

**Section sources**
- [SexagenaryCalendar.cs:23-184](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L23-L184)

### Era Database
Responsibilities:
- Stores comprehensive dynastic periods and era names
- Provides era lookup by dynasty/era keys and by Gregorian date ranges
- Supports era notes and localized names

Design highlights:
- EraData records with start/end years and localized metadata
- Initialization from localization instances
- Lookup by dynasty key/era key and by Gregorian date
- Extensive coverage from ancient Xia/Shang/Zhou to modern ROC/PRC

```mermaid
classDiagram
class ChineseHistoricalEraDatabase {
+EraData[] _eras
+GetEra(dynastyKey, eraKey) EraData?
+GetEraByGregorianDate(year, month, day) EraData?
+GetErasByDynasty(dynastyKey) EraData[]
+GetAllDynastyKeys() string[]
+HasDynasty(dynastyKey) bool
}
class EraData {
+string DynastyKey
+string EraKey
+string LocalizedDynastyName
+string LocalizedEraName
+string LocalizedNotes
+int StartYear
+int EndYear
+int FirstYear
+string Notes
}
ChineseHistoricalEraDatabase --> EraData : "manages"
```

**Diagram sources**
- [ChineseHistoricalEraDatabase.cs:43-79](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L79)
- [ChineseHistoricalEraDatabase.cs:126-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L126-L178)

**Section sources**
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)

### Localization
Responsibilities:
- Provide localized dynasty and era names across languages
- Supply localized Ganzhi names for the sexagenary calendar
- Enable cultural context and readability in multiple locales

Coverage highlights:
- Base localization class defining all required properties
- Implementations for English, Simplified Chinese, German, French, and others
- Comprehensive era name sets for all supported dynasties

```mermaid
classDiagram
class ChineseHistoricalLocalizationBase {
<<abstract>>
+string Xia
+string Shang
+string Zhou
+... (dynasty names)
+string EraXiaDynasty
+string EraQinShiHuang
+... (era names)
+string NoteROC
+string NotePRC
+... (era notes)
}
class ChineseHistoricalEnUS
class ChineseHistoricalZhCN
class ChineseHistoricalDeDE
class ChineseHistoricalFrFR
ChineseHistoricalEnUS --|> ChineseHistoricalLocalizationBase
ChineseHistoricalZhCN --|> ChineseHistoricalLocalizationBase
ChineseHistoricalDeDE --|> ChineseHistoricalLocalizationBase
ChineseHistoricalFrFR --|> ChineseHistoricalLocalizationBase
```

**Diagram sources**
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [ChineseHistoricalZhCN.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs#L19-L596)
- [ChineseHistoricalDeDE.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs#L19-L596)
- [ChineseHistoricalFrFR.cs:19-587](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalFrFR.cs#L19-L587)

**Section sources**
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [ChineseHistoricalZhCN.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs#L19-L596)
- [ChineseHistoricalDeDE.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs#L19-L596)
- [ChineseHistoricalFrFR.cs:19-587](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalFrFR.cs#L19-L587)

## Dependency Analysis
Relationships:
- ChineseHistoricalCalendar depends on ChineseHistoricalEraDatabase for era lookups
- Both calendars depend on localization services for human-readable names
- Localization base defines the contract for all locale-specific implementations

```mermaid
graph LR
CHC["ChineseHistoricalCalendar"] --> ERADB["ChineseHistoricalEraDatabase"]
CHC --> LOC["DefaultLocalizationBase"]
SEC["SexagenaryCalendar"] --> LOC
LOC --> ENUS["ChineseHistoricalEnUS"]
LOC --> ZHCN["ChineseHistoricalZhCN"]
LOC --> DEDE["ChineseHistoricalDeDE"]
LOC --> FRFR["ChineseHistoricalFrFR"]
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-51](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L51)
- [SexagenaryCalendar.cs:23-46](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L23-L46)
- [ChineseHistoricalEraDatabase.cs:96-99](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L99)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-51](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L51)
- [SexagenaryCalendar.cs:23-46](file://src/SiliconLife.Common/Calendar/SexagenaryCalendar.cs#L23-L46)
- [ChineseHistoricalEraDatabase.cs:96-99](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L99)

## Performance Considerations
- Era database initialization occurs once per process lifecycle, minimizing repeated overhead
- Date-to-era lookups are linear scans over a curated list; performance is acceptable for typical usage
- Localization retrieval is resolved via a service locator pattern; ensure efficient caching at higher layers
- Sexagenary computations rely on simple arithmetic and JDN conversion; negligible computational cost

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unknown era for a given date: The system returns an “unknown” result when no matching era is found; verify the date falls within supported historical ranges
- Incorrect dynasty/era mapping: Ensure the localization instance is correctly configured and era database is initialized
- Precision concerns for pre-modern dates: Historical conversions rely on era boundaries; for very early dates, approximate lunar year logic applies

**Section sources**
- [ChineseHistoricalCalendar.cs:189-191](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L189-L191)
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)

## Conclusion
The Chinese Historical Calendar system provides robust, culturally rich date conversions by combining:
- A precise era database spanning millennia
- Flexible localization across multiple languages/regions
- Complementary sexagenary cycle support
- Seamless integration with the broader calendar tooling

This enables accurate historical research, meaningful cultural applications, and multilingual accessibility for diverse user bases.
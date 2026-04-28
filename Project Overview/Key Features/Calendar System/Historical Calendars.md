# Historical Calendars

<cite>
**Referenced Files in This Document**
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs)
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
This document explains the Historical Calendars subsystem with a focus on the ChineseHistoricalCalendar implementation. It covers the era database, historical period calculations, cultural accuracy, localization support across multiple locales, and practical usage patterns. It also clarifies how the calendar integrates with time-aware operations and relates to silicon beings.

## Project Structure
The Historical Calendars subsystem resides in the Common library and is composed of:
- A calendar implementation for Chinese historical dates
- An era database containing dynasties and era names
- A localization abstraction for dynasty and era names
- A default localization base that exposes calendar-related UI strings

```mermaid
graph TB
subgraph "Calendar Layer"
CHC["ChineseHistoricalCalendar.cs"]
DB["ChineseHistoricalEraDatabase.cs"]
LOCBASE["ChineseHistoricalLocalizationBase.cs"]
end
subgraph "Localization Layer"
DLOC["DefaultLocalizationBase.cs"]
end
CHC --> DB
CHC --> LOCBASE
DLOC --> LOCBASE
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-48](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L48)
- [ChineseHistoricalEraDatabase.cs:43-89](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L89)
- [ChineseHistoricalLocalizationBase.cs:28-28](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L28)
- [DefaultLocalizationBase.cs:23-23](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L23)

**Section sources**
- [ChineseHistoricalCalendar.cs:19-48](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L19-L48)
- [ChineseHistoricalEraDatabase.cs:20-42](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L20-L42)
- [ChineseHistoricalLocalizationBase.cs:16-27](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L16-L27)
- [DefaultLocalizationBase.cs:19-27](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L19-L27)

## Core Components
- ChineseHistoricalCalendar: Implements a calendar that converts between Gregorian dates and Chinese historical dates, including dynasty and era names. It supports modern periods (ROC and PRC) and historical dynasties with era names.
- ChineseHistoricalEraDatabase: Maintains a comprehensive list of dynasties and era names with start/end Gregorian years and localized names. It supports lookup by dynasty-era pair and by Gregorian date.
- ChineseHistoricalLocalizationBase: Defines abstract properties for all supported dynasties and era names, enabling localization across languages.
- DefaultLocalizationBase: Provides calendar-related UI strings and integrates with the localization system.

Key capabilities:
- Convert Gregorian date to Chinese historical components (year, month, day, dynasty, era)
- Localize month names and day formatting
- Format and parse historical date strings
- Retrieve localized dynasty and era names via the localization base

**Section sources**
- [ChineseHistoricalCalendar.cs:33-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L130)
- [ChineseHistoricalEraDatabase.cs:43-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L118)
- [ChineseHistoricalLocalizationBase.cs:28-106](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L106)
- [DefaultLocalizationBase.cs:23-23](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L23)

## Architecture Overview
The ChineseHistoricalCalendar orchestrates conversions and localization. The era database supplies historical context, while the localization base provides translated names.

```mermaid
classDiagram
class ChineseHistoricalCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dt)
+bool TryGetComponentValueLocalization(componentId, value, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
-DateTime ToGregorian(year, month, day, dynasty, era)
-(Year, Month, Day, Dynasty, Era) FromGregorian(year, month, day)
-int GetLunarYearForDate(year, month, day)
}
class ChineseHistoricalEraDatabase {
+EraData? GetEra(dynastyKey, eraKey)
+EraData? GetEraByGregorianDate(year, month, day)
+EraData[] GetErasByDynasty(dynastyKey)
+string[] GetAllDynastyKeys()
+bool HasDynasty(dynastyKey)
}
class ChineseHistoricalLocalizationBase {
<<abstract>>
+string Xia
+string Shang
+string Zhou
+string Qin
+string Han
+string Xin
+string Wei
+string Shu
+string Wu
+string Jin
+string NorthernWei
+string EasternWei
+string WesternWei
+string NorthernQi
+string NorthernZhou
+string Sui
+string Tang
+string LaterLiang
+string LaterTang
+string LaterJin
+string LaterHan
+string LaterZhou
+string Song
+string Yuan
+string Ming
+string Qing
+string ROC
+string PRC
... (era name properties)
}
class DefaultLocalizationBase {
<<abstract>>
+string CalendarChineseHistoricalName
+string CalendarComponentYear
+string CalendarComponentMonth
+string CalendarComponentDay
+string CalendarComponentDynasty
+string CalendarComponentEra
+string CalendarComponentHour
+string CalendarComponentMinute
+string CalendarComponentSecond
+string GetChineseHistoricalMonthName(value)
+string FormatChineseHistoricalDay(value)
+string FormatGregorianHour(value)
+string FormatGregorianMinute(value)
+string FormatGregorianSecond(value)
}
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
ChineseHistoricalCalendar --> ChineseHistoricalLocalizationBase : "uses"
DefaultLocalizationBase --> ChineseHistoricalLocalizationBase : "implements"
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [DefaultLocalizationBase.cs:23-23](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L23)

## Detailed Component Analysis

### ChineseHistoricalCalendar
Responsibilities:
- Exposes calendar identity and localized name
- Converts Gregorian dates to historical components and back
- Localizes month names and day formatting
- Formats and parses historical date strings
- Supports modern ROC/PRC and historical dynasties with era names

Implementation highlights:
- FromDateTime: Extracts historical components from a Gregorian DateTime, including dynasty and era metadata
- Localize: Produces a human-readable historical date string using localized month and day names
- ToGregorian: Converts historical year/month/day/dynasty/era to a Gregorian DateTime
- FromGregorian: Determines dynasty/era for a Gregorian date using the era database and lunar year approximation
- GetLunarYearForDate: Approximates lunar year for era-year calculations

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Cal as "ChineseHistoricalCalendar"
participant DB as "ChineseHistoricalEraDatabase"
Caller->>Cal : FromGregorian(year, month, day)
Cal->>Cal : GetLunarYearForDate(year, month, day)
Cal->>DB : GetEraByGregorianDate(lunarYear, month, day)
DB-->>Cal : EraData or null
alt Era found
Cal->>Cal : Compute era year = firstYear + (lunarYear - startYear)
Cal-->>Caller : (eraYear, month, day, dynastyKey, eraKey)
else No era found
Cal-->>Caller : (year, month, day, "Unknown", null)
end
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:168-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L168-L199)
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L130)
- [ChineseHistoricalCalendar.cs:132-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L132-L199)

### ChineseHistoricalEraDatabase
Responsibilities:
- Stores era records with dynasty keys, era keys, localized names, and Gregorian start/end years
- Supports queries by dynasty-era pair and by Gregorian date
- Populates data using the localization base

Key behaviors:
- GetEra: Case-insensitive lookup by dynasty and era keys
- GetEraByGregorianDate: Matches eras by year range for pre-1912 and by full date for post-1912
- Initialization: Adds eras for ancient dynasties, Qin, Han, Xin, Three Kingdoms, Jin, Southern/Northern Dynasties, Sui, Tang, Five Dynasties and Ten Kingdoms, Song, Yuan, Ming, Qing, ROC, and PRC

```mermaid
flowchart TD
Start(["GetEraByGregorianDate"]) --> CheckYear["Is year < 1912?"]
CheckYear --> |Yes| LoopYears["Iterate eras<br/>match year in [start..end]"]
CheckYear --> |No| BuildTarget["Build target date as YYYYMMDD"]
BuildTarget --> LoopDates["Iterate eras<br/>skip pre-1912<br/>match date in [start..end]"]
LoopYears --> Match["Set matchedEra"]
LoopDates --> Match
Match --> End(["Return matchedEra"])
```

**Diagram sources**
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)

**Section sources**
- [ChineseHistoricalEraDatabase.cs:43-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L118)
- [ChineseHistoricalEraDatabase.cs:120-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L120-L178)

### Localization Support
The localization system provides:
- ChineseHistoricalLocalizationBase: Abstract properties for all dynasties and era names, enabling translation across languages
- DefaultLocalizationBase: Exposes calendar-specific UI strings and formatting helpers used by the calendar

How it integrates:
- ChineseHistoricalCalendar uses the localization base to obtain localized month names and day formatting
- The era database uses the localization base to populate localized dynasty and era names during initialization

Supported locales:
- The localization base defines abstract properties for calendar names and components, enabling localization in cs-CZ, de-DE, en-US, es-ES, ja-JP, ko-KR, zh-CN, zh-HK, and others as implemented by concrete localizations.

**Section sources**
- [ChineseHistoricalLocalizationBase.cs:28-106](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L106)
- [DefaultLocalizationBase.cs:23-23](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L23)
- [ChineseHistoricalCalendar.cs:84-97](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L84-L97)

### Historical Date Conversions and Examples
Examples of conversions and era transitions:
- ROC period: 1912-1949-09-30 → 1912-10-01 becomes ROC year 1
- PRC period: 1949-10-01 onward → year remains Gregorian
- Historical dynasties: Use era database to map Gregorian date to dynasty-era year
- Lunar year approximation: Adjusts year boundaries for accurate era-year calculation

Practical usage patterns:
- Parsing historical date strings (yyyy-MM-dd) and converting to components
- Formatting components into localized historical date strings
- Localizing month names and day formatting according to locale

**Section sources**
- [ChineseHistoricalCalendar.cs:170-181](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L170-L181)
- [ChineseHistoricalCalendar.cs:205-214](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L205-L214)
- [ChineseHistoricalCalendar.cs:110-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L110-L130)

### Relationship with Silicon Beings and Time-Aware Operations
- The calendar is part of the Common library and participates in time-aware operations through shared localization and calendar abstractions
- Silicon beings rely on consistent time representations; the ChineseHistoricalCalendar ensures accurate historical date handling for tasks, logs, and scheduling
- Localization enables silicon beings to interpret historical dates in their preferred language

[No sources needed since this section synthesizes integration without analyzing specific files]

## Dependency Analysis
The calendar depends on:
- Era database for historical context
- Localization base for translated names and formatting
- Default localization base for UI strings and helpers

```mermaid
graph LR
DLoc["DefaultLocalizationBase.cs"] --> LocBase["ChineseHistoricalLocalizationBase.cs"]
LocBase --> Cal["ChineseHistoricalCalendar.cs"]
Cal --> DB["ChineseHistoricalEraDatabase.cs"]
```

**Diagram sources**
- [DefaultLocalizationBase.cs:23-23](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L23)
- [ChineseHistoricalLocalizationBase.cs:28-28](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L28)
- [ChineseHistoricalCalendar.cs:33-33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L33)
- [ChineseHistoricalEraDatabase.cs:43-43](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L43)

**Section sources**
- [ChineseHistoricalCalendar.cs:14-15](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L14-L15)
- [ChineseHistoricalEraDatabase.cs:1-16](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L1-L16)

## Performance Considerations
- Era lookup: Linear scan over eras; acceptable for current dataset size
- Date matching: Year-only matching for pre-1912 reduces comparisons
- Lunar year approximation: Constant-time adjustment for era-year calculation
- Recommendations:
  - Index eras by start/end year ranges for faster date queries
  - Cache localization results for frequently used month names and day formats
  - Consider partitioning eras by dynasty for targeted lookups

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unknown era for historical dynasties: Ensure the Gregorian date falls within a known era’s start/end year
- Incorrect dynasty/era mapping: Verify the era database initialization and localization base availability
- Parsing errors: Confirm input format matches supported patterns (yyyy-MM-dd or yyyy-M-d)
- Localization failures: Ensure the localization base is properly resolved and initialized

**Section sources**
- [ChineseHistoricalCalendar.cs:152-158](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L158)
- [ChineseHistoricalEraDatabase.cs:96-101](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L101)

## Conclusion
The Historical Calendars subsystem provides a robust, culturally accurate representation of Chinese historical dates with strong localization support. The ChineseHistoricalCalendar integrates seamlessly with the era database and localization framework, enabling precise historical date conversions and localized presentation across multiple languages. Its design accommodates both modern ROC/PRC periods and extensive historical dynasties and eras, supporting time-aware operations for silicon beings and applications.

## Appendices

### Example Scenarios
- Convert a Gregorian date to a historical date string:
  - Input: Gregorian date within ROC period → Output: ROC year-month-day
  - Input: Gregorian date within PRC period → Output: PRC year-month-day
  - Input: Gregorian date within Qing/Ming/Song/Tang dynasties → Output: dynasty-era-year-month-day
- Localize a historical date:
  - Use localized month names and day formatting per locale
- Parse a historical date string:
  - Accepts yyyy-MM-dd or yyyy-M-d formats and returns components

[No sources needed since this section provides general usage guidance]
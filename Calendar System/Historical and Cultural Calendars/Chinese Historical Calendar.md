# Chinese Historical Calendar

<cite>
**Referenced Files in This Document**
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [calendar-system.md](file://docs/en/calendar-system.md)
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

## Introduction
This document describes the Chinese Historical Calendar system implemented in the SiliconLifeCollective platform. It covers the dynasty-era dating mechanism using historical dynasties (Xia, Shang, Zhou, Qin, Han, Sui, Tang, Song, Yuan, Ming, Qing), the Republic of China (ROC) period, and the People's Republic of China (PRC) era. It explains the era database that maps historical periods to Gregorian dates, including special handling for ROC (1912–1949) and PRC (1949–present). Localization support for multiple languages is documented, along with practical examples of date conversions, era name resolution, and dynasty-specific formatting. Challenges around historical accuracy, lunar year approximations, and integration with the broader calendar system are addressed.

## Project Structure
The Chinese Historical Calendar is implemented as a specialized calendar module within the broader calendar framework. Key elements include:
- A calendar implementation that converts Gregorian dates to dynasty-era dates and vice versa
- An era database containing historical dynasties and era names with precise Gregorian year ranges
- A localization system that supplies translated dynasty and era names for multiple locales
- Integration with the platform’s calendar infrastructure and UI localization

```mermaid
graph TB
subgraph "Calendar Module"
CHC["ChineseHistoricalCalendar"]
DB["ChineseHistoricalEraDatabase"]
LOC["ChineseHistoricalLocalizationBase"]
EN["ChineseHistoricalEnUS"]
ZHCN["ChineseHistoricalZhCN"]
end
subgraph "Platform Integration"
CAL["CalendarBase"]
DLoc["DefaultLocalizationBase"]
end
CHC --> DB
CHC --> LOC
LOC --> EN
LOC --> ZHCN
CHC --> CAL
DLoc --> LOC
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [ChineseHistoricalZhCN.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs#L19-L596)
- [DefaultLocalizationBase.cs:23-2941](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L2941)

**Section sources**
- [ChineseHistoricalCalendar.cs:19-48](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L19-L48)
- [calendar-system.md:22-28](file://docs/en/calendar-system.md#L22-L28)

## Core Components
- ChineseHistoricalCalendar: Implements the calendar interface to convert between Gregorian and Chinese historical dates, manage components (year, month, day, dynasty, era, time), and provide localized formatting.
- ChineseHistoricalEraDatabase: Maintains a comprehensive database of dynasties and era names with start/end Gregorian years, including ROC and PRC periods.
- ChineseHistoricalLocalizationBase and language-specific localizations: Provide translated dynasty and era names and notes for UI display.

Key capabilities:
- Convert Gregorian date to dynasty-era date using the era database
- Resolve era by Gregorian date for historical periods
- Format output with localized dynasty and era names
- Special-case ROC (1912–1949) and PRC (1949–present) periods
- Approximate lunar year for era year calculation before 1912

**Section sources**
- [ChineseHistoricalCalendar.cs:66-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L66-L130)
- [ChineseHistoricalEraDatabase.cs:120-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L120-L178)
- [ChineseHistoricalEraDatabase.cs:817-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L817-L1144)

## Architecture Overview
The Chinese Historical Calendar integrates with the platform’s calendar framework and localization system. The calendar implementation delegates to the era database for historical period resolution and uses the localization system for displaying dynasty and era names.

```mermaid
classDiagram
class CalendarBase {
+string Name
+ConvertFromGregorian(date) CalendarDate
+ConvertToGregorian(date) GregorianDate
+IsLeapYear(year) bool
+GetDaysInMonth(year, month) int
}
class ChineseHistoricalCalendar {
-string Code
-ChineseHistoricalEraDatabase _eraDatabase
+CalendarId string
+CalendarName string
+GetComponents() Dictionary
+FromDateTime(dt) Dictionary
+TryGetComponentValueLocalization(componentId, value) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
-ToGregorian(year, month, day, dynasty, era) DateTime
-FromGregorian(year, month, day) (Year, Month, Day, Dynasty, Era)
-GetLunarYearForDate(year, month, day) int
}
class ChineseHistoricalEraDatabase {
+GetEra(dynastyKey, eraKey) EraData?
+GetEraByGregorianDate(year, month, day) EraData?
+GetErasByDynasty(dynastyKey) List
+GetAllDynastyKeys() List
+HasDynasty(dynastyKey) bool
}
class ChineseHistoricalLocalizationBase {
<<abstract>>
+string Xia
+string Han
+string Qing
+string ROC
+string PRC
+... (296+ era names)
}
CalendarBase <|-- ChineseHistoricalCalendar
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
ChineseHistoricalCalendar --> ChineseHistoricalLocalizationBase : "uses"
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)

## Detailed Component Analysis

### ChineseHistoricalCalendar Implementation
Responsibilities:
- Expose calendar identity and components
- Convert Gregorian dates to dynasty-era dates and back
- Localize month names, day formatting, and time components
- Format and parse date strings
- Handle ROC and PRC special cases and approximate lunar year calculations for pre-1912 dates

Processing logic highlights:
- ToGregorian: Applies ROC offset (year − 1911) for ROC; direct mapping for PRC; otherwise resolves era and computes Gregorian year from era year
- FromGregorian: Determines PRC vs ROC ranges; otherwise finds era by Gregorian date and calculates era year using lunar year approximation
- GetLunarYearForDate: Simple heuristic for pre-1912 era year alignment

```mermaid
sequenceDiagram
participant Client as "Caller"
participant CHC as "ChineseHistoricalCalendar"
participant DB as "ChineseHistoricalEraDatabase"
Client->>CHC : FromDateTime(dateTime)
CHC->>CHC : FromGregorian(year, month, day)
alt PRC period (>= 1949-10-01)
CHC-->>Client : {year, month, day, "PRC", null}
else ROC period (1912-1949-09-30)
CHC-->>Client : {rocYear, month, day, "ROC", null}
else Historical period
CHC->>DB : GetEraByGregorianDate(lunarYear, month, day)
DB-->>CHC : EraData
CHC-->>Client : {eraYear, month, day, dynastyKey, eraKey}
end
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:168-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L168-L199)
- [ChineseHistoricalEraDatabase.cs:140-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L140-L178)

**Section sources**
- [ChineseHistoricalCalendar.cs:132-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L132-L199)

### Era Database Design and Resolution
The era database encapsulates:
- EraData records with dynasty keys, era keys, localized names, and Gregorian year ranges
- Methods to resolve era by dynasty/era key and by Gregorian date
- Initialization via localization providers to populate translated names and notes

Resolution logic:
- GetEra: Case-insensitive lookup by dynasty and era keys
- GetEraByGregorianDate: Filters eras by Gregorian year range; uses year-only comparison for pre-1912; date-range comparison for post-1912

```mermaid
flowchart TD
Start(["Resolve Era by Date"]) --> Pre1912{"Year < 1912?"}
Pre1912 --> |Yes| YearOnly["Iterate eras<br/>match year in range"]
Pre1912 --> |No| FullRange["Build target date<br/>YYYYMMDD"]
FullRange --> Iterate["Iterate eras<br/>match date range"]
YearOnly --> Match["Return matched era"]
Iterate --> Match
Match --> End(["EraData"])
```

**Diagram sources**
- [ChineseHistoricalEraDatabase.cs:140-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L140-L178)

**Section sources**
- [ChineseHistoricalEraDatabase.cs:48-79](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L48-L79)
- [ChineseHistoricalEraDatabase.cs:120-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L120-L178)

### Localization and Supported Languages
The localization system provides:
- A base abstraction for dynasty and era names
- Language-specific implementations (e.g., English US, Simplified Chinese)
- Integration with the platform’s DefaultLocalizationBase for calendar name retrieval

Supported languages in this repository include:
- English (US)
- Simplified Chinese (ZhCN)

Additional languages (e.g., Traditional Chinese, Japanese, Korean, Spanish, Czech, German) are present in the documentation and localization infrastructure, indicating potential future or alternate implementations.

**Section sources**
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [ChineseHistoricalEnUS.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs#L19-L596)
- [ChineseHistoricalZhCN.cs:19-596](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs#L19-L596)
- [DefaultLocalizationBase.cs:23-2941](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L2941)

### Practical Examples and Usage Patterns
- Converting a Gregorian date to a dynasty-era date:
  - Input: Gregorian date within ROC period → Output: ROC year with month/day and dynasty/era metadata
  - Input: Gregorian date within PRC period → Output: Same year/month/day with dynasty “PRC”
  - Input: Gregorian date prior to 1912 → Output: Era year resolved via era database and lunar year approximation
- Resolving era by Gregorian date:
  - Use GetEraByGregorianDate to locate the appropriate dynasty-era pair
- Formatting and localization:
  - Localize month names and day formatting via localization provider
  - Combine year, month, day, dynasty, and era into a human-readable string

These behaviors are implemented in the calendar and era database components and are described in the platform documentation.

**Section sources**
- [calendar-system.md:150-218](file://docs/en/calendar-system.md#L150-L218)
- [ChineseHistoricalCalendar.cs:66-130](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L66-L130)
- [ChineseHistoricalEraDatabase.cs:140-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L140-L178)

## Dependency Analysis
The Chinese Historical Calendar relies on:
- CalendarBase for calendar interface compliance
- ChineseHistoricalEraDatabase for historical period mapping
- ChineseHistoricalLocalizationBase and language-specific localizations for display names
- DefaultLocalizationBase for calendar name retrieval in UI contexts

```mermaid
graph TB
CHC["ChineseHistoricalCalendar"] --> CAL["CalendarBase"]
CHC --> DB["ChineseHistoricalEraDatabase"]
CHC --> LOC["ChineseHistoricalLocalizationBase"]
LOC --> EN["ChineseHistoricalEnUS"]
LOC --> ZHCN["ChineseHistoricalZhCN"]
DLoc["DefaultLocalizationBase"] --> LOC
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [ChineseHistoricalLocalizationBase.cs:28-1013](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs#L28-L1013)
- [DefaultLocalizationBase.cs:23-2941](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L2941)

**Section sources**
- [ChineseHistoricalCalendar.cs:14-16](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L14-L16)
- [ChineseHistoricalEraDatabase.cs:96-99](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L96-L99)

## Performance Considerations
- Era resolution uses linear scans over era entries; the current dataset size is manageable but could benefit from indexing if expanded
- Lunar year approximation is constant-time and lightweight
- Localization lookups are string-based and efficient for typical UI rendering
- Consider caching era lookups by date ranges for frequently accessed historical periods

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unknown era or dynasty:
  - Symptom: ArgumentException when era is not found
  - Cause: Invalid dynasty/era combination or missing localization
  - Resolution: Verify dynasty and era keys; ensure localization provider is initialized
- Invalid date range:
  - Symptom: Null era returned for GetEraByGregorianDate
  - Cause: Date outside supported Gregorian ranges
  - Resolution: Confirm date falls within known historical ranges
- Localization not applied:
  - Symptom: English fallback or missing translations
  - Cause: Missing DefaultLocalizationBase implementation or incorrect language selection
  - Resolution: Ensure DefaultLocalizationBase exposes calendar names and localization provider is active

**Section sources**
- [ChineseHistoricalCalendar.cs:152-158](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L158)
- [ChineseHistoricalEraDatabase.cs:126-138](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L126-L138)
- [DefaultLocalizationBase.cs:23-2941](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L23-L2941)

## Conclusion
The Chinese Historical Calendar provides robust support for converting Gregorian dates to dynasty-era dates, including ROC and PRC periods, and offers localization for multiple languages. The era database enables precise historical period mapping, while the calendar implementation integrates cleanly with the platform’s calendar and localization frameworks. Future enhancements may include refined lunar year calculations, expanded localization coverage, and optimized era resolution for larger datasets.
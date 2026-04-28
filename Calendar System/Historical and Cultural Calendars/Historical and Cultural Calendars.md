# Historical and Cultural Calendars

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [JulianCalendar.cs](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs)
- [PersianCalendar.cs](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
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
This document explains the extensive collection of historical and cultural calendar implementations in the project. It covers the design, component systems, localization, and integration with the timer system. The calendars documented here include Chinese Historical, Buddhist, Islamic, Japanese, Hebrew, Gregorian, Julian, Persian, and others. Practical examples demonstrate date conversions, cultural celebrations, and historical event calculations. The localization support spans multiple languages and regional variations, and the integration with the timer system enables culturally appropriate scheduling.

## Project Structure
The calendar subsystem is organized around a shared base class and individual calendar implementations. A central registry builds a map of calendar IDs to instances, enabling dynamic selection and use across the system. Localization is injected per calendar to provide culturally appropriate names and formats.

```mermaid
graph TB
Registry["CalendarBase.BuildCalendarRegistry()<br/>Registers calendars"] --> Greg["GregorianCalendar"]
Registry --> Bud["BuddhistCalendar"]
Registry --> Iso["IslamicCalendar"]
Registry --> Jap["JapaneseCalendar"]
Registry --> Heb["HebrewCalendar"]
Registry --> Jul["JulianCalendar"]
Registry --> Per["PersianCalendar"]
Registry --> CHC["ChineseHistoricalCalendar"]
CHC --> EraDB["ChineseHistoricalEraDatabase"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:44-49](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L44-L49)
- [BuddhistCalendar.cs:37-38](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L37-L38)
- [IslamicCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L34-L37)
- [JapaneseCalendar.cs:45-48](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L45-L48)
- [HebrewCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L34-L37)
- [JulianCalendar.cs:31-34](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L31-L34)
- [PersianCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L34-L37)
- [ChineseHistoricalCalendar.cs:33-48](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L48)
- [ChineseHistoricalEraDatabase.cs:86-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L86-L118)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Core Components
- CalendarBase: Defines the common interface for all calendars, including component identification, conversion from DateTime, localization of component values, formatting, parsing, and localization of full dates. It also provides a registry builder that instantiates and registers all supported calendars.
- Individual calendars: Implement specific algorithms and cultural conventions (e.g., era systems, leap rules, month names, and epoch references).
- Localization: Each calendar receives a localization provider to supply culturally appropriate names and formats for months, weekdays, era names, and numeric formatting.
- Chinese Historical calendar: Extends the base with dynasty and era awareness, using an era database to resolve historical periods and eras.

Key responsibilities:
- Component model: Each calendar exposes a set of named components (e.g., year, month, day, hour, minute, second, weekday, era) with localized labels.
- Conversion: Bidirectional mapping between Gregorian DateTime and calendar-specific components.
- Localization: Human-readable formatting and parsing for each calendar’s conventions.
- Registry: Centralized discovery and instantiation of calendars.

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Architecture Overview
The calendar system follows a modular architecture:
- Base abstraction: CalendarBase defines the contract.
- Concrete implementations: Each calendar encapsulates its own rules and algorithms.
- Localization injection: Calendars depend on a localization provider for names and formats.
- Registry: A static builder constructs a dictionary of calendar IDs to instances.
- Timer integration: CalendarTimerResolvers bridges calendar-aware scheduling with the timer system.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(id, value, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
+static Dictionary~string,CalendarBase~ BuildCalendarRegistry()
}
class GregorianCalendar
class BuddhistCalendar
class IslamicCalendar
class JapaneseCalendar
class HebrewCalendar
class JulianCalendar
class PersianCalendar
class ChineseHistoricalCalendar
class ChineseHistoricalEraDatabase
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- JapaneseCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- JulianCalendar
CalendarBase <|-- PersianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [JulianCalendar.cs:21-141](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21-L141)
- [PersianCalendar.cs:22-164](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L22-L164)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L118)

## Detailed Component Analysis

### Gregorian Calendar
- Purpose: Solar calendar widely used globally.
- Components: year, month, day, hour, minute, second, weekday.
- Conversion: Direct mapping from DateTime components; weekday computed from DateTime.
- Localization: Uses localization provider for month names, weekday names, and numeric formatting.
- Formatting: yyyy-MM-dd HH:mm:ss; parsing supports both full datetime and date-only.

Practical example:
- Converting a Gregorian date to components and localizing it yields a human-readable string with month and weekday names.

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)

### Julian Calendar
- Purpose: Historical calendar system prior to Gregorian reform.
- Components: year, month, day, hour, minute, second.
- Conversion: Uses Julian Day Number (JDN) arithmetic to convert between Gregorian and Julian dates.
- Localization: Provides localized year, month, and day formatting.

Practical example:
- Converting a Gregorian date to Julian date and back preserves temporal alignment while reflecting the Julian calendar’s structure.

**Section sources**
- [JulianCalendar.cs:21-141](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21-L141)

### Buddhist Calendar
- Purpose: Buddhist Era (BE) calendar; year offset from Gregorian.
- Components: year, month, day, hour, minute, second.
- Conversion: Adds a fixed offset to the Gregorian year; month and day remain unchanged.
- Localization: Uses localization provider for year formatting, month names, and time formatting.

Practical example:
- Converting a Gregorian date to Buddhist year and formatting it produces a localized BE date string.

**Section sources**
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)

### Islamic Calendar
- Purpose: Islamic (Hijri) tabular calendar based on lunar cycles.
- Epoch: Muharram 1, 1 AH corresponds to a specific Julian Day Number.
- Components: year, month, day, hour, minute, second.
- Conversion: Uses tabular rules to compute JDN from Hijri date and vice versa; converts Gregorian to JDN for interop.
- Localization: Provides localized year, month, and day formatting.

Practical example:
- Converting a Gregorian date to Islamic date and localizing it yields a Hijri date string with month names.

**Section sources**
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)

### Hebrew Calendar
- Purpose: Hebrew (Jewish) lunisolar calendar with leap years and month counts.
- Epoch: Reference JDN for calendar computations.
- Components: year, month, day, hour, minute, second.
- Conversion: Implements leap year detection, month lengths, and elapsed days; computes JDN and converts Gregorian to Hebrew date.
- Localization: Provides localized year, month, and day formatting.

Practical example:
- Converting a Gregorian date to Hebrew date and localizing it produces a Hebrew date string with month names.

**Section sources**
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)

### Persian (Solar Hijri) Calendar
- Purpose: Persian (Jalali) solar calendar used in Iran and Afghanistan.
- Epoch: Reference JDN for computations.
- Components: year, month, day, hour, minute, second.
- Conversion: Computes leap years using a 33-year cycle, month lengths, and JDN arithmetic; converts Gregorian to Persian date.
- Localization: Provides localized year, month, and day formatting.

Practical example:
- Converting a Gregorian date to Persian date and localizing it yields a localized Jalali date string.

**Section sources**
- [PersianCalendar.cs:22-164](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L22-L164)

### Japanese Calendar
- Purpose: Japanese era (nengō) calendar using era transitions.
- Components: era index, year within era, month, day, hour, minute, second.
- Conversion: Finds the applicable era for a Gregorian date and computes the year within that era; includes era boundaries.
- Localization: Provides localized era names, year formatting, month names, and time formatting.
- Parsing: Accepts era name followed by date and optional time.

Practical example:
- Converting a Gregorian date to Japanese era date and localizing it produces an era-based date string.

**Section sources**
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)

### Chinese Historical Calendar
- Purpose: Historical Chinese dating using dynasties and era names, plus ROC and PRC eras.
- Components: year, month, day, dynasty, era, hour, minute, second.
- Conversion:
  - From Gregorian: Determines whether the date falls under ROC, PRC, or historical dynastic eras; for historical periods, uses an era database to locate the correct dynasty and era and compute the year within that era.
  - To Gregorian: Applies dynasty-specific rules (e.g., ROC year offset) or uses the era database to map era year to Gregorian year.
- Localization: Provides localized month names, day formatting, and time formatting; dynasty and era names are localized via the localization provider.
- Era database: Maintains comprehensive records of dynasties and eras with start/end Gregorian years and localized names.

Practical example:
- Converting a Gregorian date to Chinese Historical date yields a structure containing dynasty, era, and year/month/day components.
- Localizing the components produces a readable string with dynasty and era names.

```mermaid
sequenceDiagram
participant DT as "DateTime"
participant CHC as "ChineseHistoricalCalendar"
participant DB as "ChineseHistoricalEraDatabase"
DT->>CHC : "FromDateTime(dateTime)"
alt "After 1949-10-01"
CHC-->>DT : "PRC components"
else "Between 1912 and 1949"
CHC-->>DT : "ROC components"
else "Historical period"
CHC->>DB : "GetEraByGregorianDate(year, month, day)"
DB-->>CHC : "EraData (dynasty, era, firstYear)"
CHC-->>DT : "Era year and components"
end
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:168-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L168-L199)
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L118)

## Dependency Analysis
- CalendarBase is the central abstraction; all calendars inherit from it.
- ChineseHistoricalCalendar depends on ChineseHistoricalEraDatabase for dynasty and era resolution.
- All calendars depend on a localization provider for names and formatting.
- CalendarBase.BuildCalendarRegistry aggregates all calendars into a single dictionary keyed by calendar ID.

```mermaid
graph TB
CB["CalendarBase"] --> GC["GregorianCalendar"]
CB --> BC["BuddhistCalendar"]
CB --> IC["IslamicCalendar"]
CB --> JC["JapaneseCalendar"]
CB --> HC["HebrewCalendar"]
CB --> JUC["JulianCalendar"]
CB --> PC["PersianCalendar"]
CB --> CHC["ChineseHistoricalCalendar"]
CHC --> EDB["ChineseHistoricalEraDatabase"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [ChineseHistoricalCalendar.cs:45](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L45)
- [ChineseHistoricalEraDatabase.cs:86-118](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L86-L118)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Performance Considerations
- Conversion algorithms rely on closed-form formulas or iterative searches over JDN ranges. These are efficient for typical date ranges but should be profiled for bulk operations.
- Chinese Historical calendar uses an era database lookup; caching era matches by year range can reduce repeated scans.
- Localization calls occur during formatting and parsing; batching operations can minimize overhead.
- Registry construction occurs once at startup; subsequent lookups are O(1) dictionary accesses.

## Troubleshooting Guide
Common issues and resolutions:
- Unknown era or dynasty: Ensure the era database contains entries for the target period. Verify localization keys and era boundaries.
- Incorrect era year calculation: Confirm the lunar year approximation and era start/end dates align with the intended historical period.
- Parsing failures: Validate input formats match the calendar’s supported formats (e.g., date-only vs. full datetime).
- Localization not applied: Confirm the localization provider is correctly injected and contains localized strings for the requested components.

**Section sources**
- [ChineseHistoricalCalendar.cs:152-158](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L158)
- [ChineseHistoricalEraDatabase.cs:147-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L147-L178)

## Conclusion
The calendar system provides a robust, extensible foundation for historical and cultural date handling. Its modular design, strong localization support, and centralized registry enable seamless integration with scheduling and UI components. The Chinese Historical calendar demonstrates advanced features such as era databases and dynasty-aware conversions, while other calendars implement precise algorithms tailored to their cultural contexts.

## Appendices

### Calendar Components and Localization
- Each calendar exposes a set of component IDs with localized labels via GetComponents.
- TryGetComponentValueLocalization maps component values to localized strings (e.g., month names, era names, numeric formats).
- Format and Localize produce standardized and human-readable representations respectively.

**Section sources**
- [CalendarBase.cs:38-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L38-L77)
- [GregorianCalendar.cs:51-89](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L51-L89)
- [BuddhistCalendar.cs:40-73](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L40-L73)
- [IslamicCalendar.cs:40-102](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L40-L102)
- [JapaneseCalendar.cs:51-119](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L51-L119)
- [HebrewCalendar.cs:40-157](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L40-L157)
- [JulianCalendar.cs:37-105](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L37-L105)
- [PersianCalendar.cs:40-128](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L40-L128)
- [ChineseHistoricalCalendar.cs:54-97](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L54-L97)

### Timer Integration
- CalendarTimerResolvers bridges calendar-aware scheduling with the timer system, enabling culturally appropriate reminders and events aligned with specific calendar systems.

**Section sources**
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
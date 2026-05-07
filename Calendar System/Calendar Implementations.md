# Calendar Implementations

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [EthiopianCalendar.cs](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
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
This document explains the calendar implementations present in the repository, focusing on the Chinese Historical, Buddhist, Islamic, Hebrew, Japanese, Gregorian, Chinese Lunar, and Ethiopian calendars. For each calendar, we describe the algorithmic implementation, leap year handling, month/day mappings, era transitions, localization support, and integration with the broader calendar system. Practical examples of conversions and usage patterns are included, along with guidance for instantiating and using each calendar type.

## Project Structure
The calendar system is built around a shared base class that defines a common contract for all calendar implementations. Each calendar provides its own conversion logic and localization hooks. A central registry builds a map of calendar IDs to instances, enabling dynamic selection and use.

```mermaid
graph TB
CB["CalendarBase<br/>Defines contract and registry"] --> GC["GregorianCalendar"]
CB --> BC["BuddhistCalendar"]
CB --> IC["IslamicCalendar"]
CB --> HC["HebrewCalendar"]
CB --> JC["JapaneseCalendar"]
CB --> CLC["ChineseLunarCalendar"]
CB --> EC["EthiopianCalendar"]
CB --> CHC["ChineseHistoricalCalendar"]
CHC --> CHEDB["ChineseHistoricalEraDatabase"]
CB --> LOC["DefaultLocalizationBase<br/>Provides localized names and formats"]
```

**Diagram sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [EthiopianCalendar.cs:23-153](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L23-L153)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [DefaultLocalizationBase.cs:2177-2867](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2177-L2867)

**Section sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

## Core Components
- CalendarBase: Defines the contract for calendar implementations, including component enumeration, conversion from DateTime, parsing/formatting, localization, and a registry builder.
- Individual calendars: Implement conversion algorithms and localization hooks for their respective systems.
- Localization provider: DefaultLocalizationBase supplies localized names and formats for months, weekdays, era names, and full date-time presentations.

Key responsibilities:
- Component mapping: Each calendar exposes a dictionary of component IDs to localized labels.
- Conversion: FromDateTime converts a Gregorian DateTime into a calendar’s component values.
- Localization: TryGetComponentValueLocalization and Localize produce human-readable strings using the localization provider.
- Registry: CalendarBase.BuildCalendarRegistry registers all supported calendars.

**Section sources**
- [CalendarBase.cs:23-78](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L78)
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [DefaultLocalizationBase.cs:2177-2867](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2177-L2867)

## Architecture Overview
The calendar system follows a modular architecture:
- A single base contract ensures consistent behavior across calendars.
- Each calendar encapsulates its own epoch, leap rules, month lengths, and era transitions.
- Localization is delegated to DefaultLocalizationBase, which provides month names, era names, and formatted strings.
- A registry enables runtime selection of calendars by ID.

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
}
class GregorianCalendar
class BuddhistCalendar
class IslamicCalendar
class HebrewCalendar
class JapaneseCalendar
class ChineseLunarCalendar
class EthiopianCalendar
class ChineseHistoricalCalendar
class ChineseHistoricalEraDatabase
class DefaultLocalizationBase
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- JapaneseCalendar
CalendarBase <|-- ChineseLunarCalendar
CalendarBase <|-- EthiopianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
CalendarBase --> DefaultLocalizationBase : "uses"
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [EthiopianCalendar.cs:23-153](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L23-L153)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [DefaultLocalizationBase.cs:2177-2867](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2177-L2867)

## Detailed Component Analysis

### Gregorian Calendar
- Purpose: Standard civil calendar with year, month, day, hour, minute, second, and weekday.
- Leap year: Standard Gregorian leap year rules.
- Month mapping: 1–12 mapped via localization.
- Localization: Uses DefaultLocalizationBase for month names, weekday names, and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss".
  - Formatting: Produces "yyyy-MM-dd HH:mm:ss".
  - Localization: LocalizeGregorianDateTime for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [DefaultLocalizationBase.cs:2177-2248](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2177-L2248)

### Buddhist Calendar
- Purpose: Buddhist Era (BE) calendar where BE year = CE year + 543.
- Leap year: Not applicable; uses Gregorian leap rules internally.
- Month mapping: 1–12 mapped via localization.
- Localization: Uses DefaultLocalizationBase for month names and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss".
  - Formatting: Produces "yyyy-MM-dd HH:mm:ss".
  - Localization: LocalizeBuddhistDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [BuddhistCalendar.cs:22-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L100)
- [DefaultLocalizationBase.cs:2250-2273](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2250-L2273)

### Islamic Calendar (Hijri)
- Purpose: Islamic tabular calendar with epoch Muharram 1, 1 AH = July 16, 622 CE (Julian day number 1948440).
- Leap year: Determined by a 30-year cycle formula.
- Month mapping: 1–12; uses tabular month lengths.
- Conversion:
  - Gregorian to JDN (Julian Day Number) via standard formula.
  - JDN to Hijri year/month/day via ToJdn and FromJdn.
- Localization: Uses DefaultLocalizationBase for month names and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss".
  - Formatting: Produces "yyyy-MM-dd HH:mm:ss".
  - Localization: LocalizeIslamicDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [IslamicCalendar.cs:22-138](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L138)
- [DefaultLocalizationBase.cs:2526-2547](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2526-L2547)

### Hebrew Calendar
- Purpose: Hebrew calendar with Metonic cycle and intercalated leap years.
- Leap year: Every 3rd, 5th, 8th, 11th, 14th, 17th, and 19th year of 19-year cycle.
- Month mapping: 12-month regular year; 13-month leap year with Adar II (and sometimes special Adars).
- Conversion:
  - Gregorian to JDN via standard formula.
  - JDN to Hebrew year/month/day via ToJdn and FromJdn.
  - DaysInMonth accounts for leap year specifics and variable month lengths.
- Localization: Uses DefaultLocalizationBase for month names and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss".
  - Formatting: Produces "yyyy-MM-dd HH:mm:ss".
  - Localization: LocalizeHebrewDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [DefaultLocalizationBase.cs:2549-2570](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2549-L2570)

### Japanese Calendar (Nengo)
- Purpose: Japanese era (nengo) calendar using era transitions.
- Eras: Reiwa, Heisei, Showa, Taisho, Meiji with precise start/end dates.
- Conversion:
  - FindEra determines the era for a given Gregorian date.
  - Year within era computed as year minus era start year plus one.
- Localization: Uses DefaultLocalizationBase for era names, month names, and formatted components.
- Examples:
  - Parsing: Accepts "EraName YY-MM-DD" or "EraName YY-MM-DD HH:mm:ss".
  - Formatting: Produces "EraName YY-MM-DD HH:mm:ss".
  - Localization: LocalizeJapaneseDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [DefaultLocalizationBase.cs:2849-2867](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2849-L2867)

### Chinese Lunar Calendar
- Purpose: Traditional Chinese lunar calendar for years 1900–2100 using encoded month/day data.
- Leap year: Determined by a leap month embedded in yearly data.
- Month mapping: 1–12 regular months; leap month indicated by a flag.
- Conversion:
  - Gregorian to JDN via standard formula.
  - JDN to lunar year/month/day via FromJdn.
  - DaysInMonth and GetDaysInYear use bitwise data packed in LunarData.
- Localization: Uses DefaultLocalizationBase for month names, day names, and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd", "yyyy-LMM-dd", or datetime variants.
  - Formatting: Produces "yyyy-MM-dd" or "yyyy-LMM-dd" with optional time.
  - Localization: LocalizeChineseLunarDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [DefaultLocalizationBase.cs:2792-2821](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2792-L2821)

### Ethiopian Calendar
- Purpose: Ethiopian calendar with 13 months (12 × 30 + 5 days) and a 4-year cycle for leap years.
- Leap year: Year % 4 == 3.
- Month mapping: 1–12 regular months; 13th month varies by leap year.
- Conversion:
  - Gregorian to JDN via standard formula.
  - JDN to Ethiopian year/month/day via FromJdn using 1461-day cycles.
- Localization: Uses DefaultLocalizationBase for month names and formatted components.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-MM-dd HH:mm:ss".
  - Formatting: Produces "yyyy-MM-dd HH:mm:ss".
  - Localization: LocalizeEthiopianDate for full human-readable output.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [EthiopianCalendar.cs:23-153](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L23-L153)
- [DefaultLocalizationBase.cs:2503-2524](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2503-L2524)

### Chinese Historical Calendar
- Purpose: Historical Chinese dating using dynasties and era names (nianhao), including ROC and PRC eras.
- Eras: Comprehensive database of dynasties and era names with start/end Gregorian years.
- Conversion:
  - FromGregorian selects PRC (1949-10-01 onward), ROC (1912–1949), or historical era by lunar year alignment.
  - ToGregorian handles ROC/PRC offsets and historical era conversions using era data.
  - Lunar year approximation used for era matching.
- Localization: Uses DefaultLocalizationBase for component labels and localized dynasty/era names via GetChineseHistoricalLocalization.
- Examples:
  - Parsing: Accepts "yyyy-MM-dd" or "yyyy-M-d".
  - Formatting: Produces "year-month-day" with localized month/day names.
  - Localization: Localize using component-localized values.

Practical usage:
- Instantiate with a DefaultLocalizationBase instance.
- Convert DateTime to components via FromDateTime.
- Localize using Localize.

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)
- [DefaultLocalizationBase.cs:2346-2373](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2346-L2373)

## Dependency Analysis
- CalendarBase is the central hub:
  - Provides registry of calendars.
  - Supplies localization accessor.
- Each calendar depends on DefaultLocalizationBase for:
  - Component labels (year, month, day, etc.).
  - Month names and formatted components.
  - Full localized date-time strings.
- ChineseHistoricalCalendar additionally depends on ChineseHistoricalEraDatabase for:
  - Era definitions and start/end Gregorian years.
  - Localization of dynasty and era names.

```mermaid
graph LR
LOC["DefaultLocalizationBase"] --> GC["GregorianCalendar"]
LOC --> BC["BuddhistCalendar"]
LOC --> IC["IslamicCalendar"]
LOC --> HC["HebrewCalendar"]
LOC --> JC["JapaneseCalendar"]
LOC --> CLC["ChineseLunarCalendar"]
LOC --> EC["EthiopianCalendar"]
LOC --> CHC["ChineseHistoricalCalendar"]
CHC --> CHEDB["ChineseHistoricalEraDatabase"]
```

**Diagram sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)
- [DefaultLocalizationBase.cs:2177-2867](file://src/SiliconLife.Common/Localization/DefaultLocalizationBase.cs#L2177-L2867)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:43-1144](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L43-L1144)

**Section sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

## Performance Considerations
- Gregorian, Buddhist, Islamic, Hebrew, Ethiopian, and Japanese calendars rely on simple arithmetic and lookup tables, resulting in constant-time conversions.
- Chinese Lunar calendar uses precomputed bitwise data for fast month/day lookups within a fixed range.
- Chinese Historical calendar performs era lookups and approximate lunar year computations; caching era data could improve repeated conversions.
- Localization calls are string-based and generally inexpensive; avoid excessive repeated localizations in tight loops.

## Troubleshooting Guide
- Invalid Japanese era format: Ensure the parsed string begins with a valid era name followed by "YY-MM-DD" or "YY-MM-DD HH:mm:ss".
- Chinese Historical era not found: Verify the Gregorian date falls within supported historical ranges and that the era database contains the specified dynasty/era.
- Islamic/Hebrew/Ethiopian conversions: Confirm the input date is valid and within supported ranges; epoch conversions are sensitive to integer arithmetic.
- Localization failures: Ensure DefaultLocalizationBase is properly initialized and contains localized names for the target language.

**Section sources**
- [JapaneseCalendar.cs:133-151](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L133-L151)
- [ChineseHistoricalCalendar.cs:152-158](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L158)
- [ChineseHistoricalEraDatabase.cs:126-178](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L126-L178)

## Conclusion
The calendar system offers a robust, extensible framework for multiple world calendar systems. Each calendar implements precise conversion logic and integrates seamlessly with localization for rich, culturally appropriate date displays. The registry pattern simplifies discovery and usage, while shared localization interfaces ensure consistent user experiences across calendars.
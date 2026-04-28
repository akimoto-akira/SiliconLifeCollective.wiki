# Cultural Calendars

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [EthiopianCalendar.cs](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs)
- [IndianCalendar.cs](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs)
- [MayanCalendar.cs](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs)
- [TibetanCalendar.cs](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs)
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
This document explains the Cultural Calendars subsystem that integrates multiple historical, regional, and religious calendar systems into the Silicon Life platform. It covers the design and implementation of calendar abstractions, the concrete calendar implementations (Buddhist, Islamic, Japanese, Hebrew, Ethiopian, Indian, Mayan, and Tibetan), and how they interoperate with the global Gregorian calendar. It also documents leap year handling, month calculations, cultural observances, localization, and practical usage patterns for conversions, formatting, and timezone considerations.

## Project Structure
The calendar system is implemented in the Common library and organized around a shared base class and per-calendar implementations. A registry builds a map of calendar identifiers to instances, enabling dynamic selection and localization-aware formatting.

```mermaid
graph TB
CB["CalendarBase<br/>Defines contract and registry"] --> BE["BuddhistCalendar"]
CB --> IC["IslamicCalendar"]
CB --> JC["JapaneseCalendar"]
CB --> HC["HebrewCalendar"]
CB --> ET["EthiopianCalendar"]
CB --> INC["IndianCalendar"]
CB --> MC["MayanCalendar"]
CB --> TC["TibetanCalendar"]
LC["LocalizationManager<br/>Provides DefaultLocalizationBase"] --> CB
CB --> REG["Registry<br/>BuildCalendarRegistry()"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarBase.cs:131-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L131-L140)

**Section sources**
- [CalendarBase.cs:19-78](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L19-L78)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Core Components
- CalendarBase: Defines the calendar contract, including component keys, conversion from DateTime, localization hooks, formatting/parsing, and a registry builder that instantiates all supported calendars using the current localization.
- Localization integration: Each calendar delegates human-readable formatting and month/year name resolution to a DefaultLocalizationBase instance resolved from the active Language setting.

Key responsibilities:
- Component model: Each calendar exposes a fixed set of component IDs (e.g., year, month, day, hour, minute, second) with localized display names.
- Conversion: Convert Gregorian dates to internal components and vice versa.
- Formatting: Provide both machine-friendly and localized textual representations.
- Parsing: Reconstruct component dictionaries from formatted strings.
- Localization: Resolve localized names and number formats for each component.

**Section sources**
- [CalendarBase.cs:23-78](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L78)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarBase.cs:131-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L131-L140)

## Architecture Overview
The calendar architecture centers on a single base class with specialized implementations. The registry ensures discoverability and consistent initialization across languages.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
+static Dictionary~string,CalendarBase~ BuildCalendarRegistry()
+static DefaultLocalizationBase GetLocalization()
}
class BuddhistCalendar
class IslamicCalendar
class JapaneseCalendar
class HebrewCalendar
class EthiopianCalendar
class IndianCalendar
class MayanCalendar
class TibetanCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- JapaneseCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- EthiopianCalendar
CalendarBase <|-- IndianCalendar
CalendarBase <|-- MayanCalendar
CalendarBase <|-- TibetanCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L140)
- [BuddhistCalendar.cs:22-99](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L99)
- [IslamicCalendar.cs:22-137](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L137)
- [JapaneseCalendar.cs:23-162](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L162)
- [HebrewCalendar.cs:22-192](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L192)
- [EthiopianCalendar.cs:23-152](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L23-L152)
- [IndianCalendar.cs:22-161](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L22-L161)
- [MayanCalendar.cs:22-142](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L22-L142)
- [TibetanCalendar.cs:22-132](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L22-L132)

## Detailed Component Analysis

### Buddhist Calendar
- Purpose: Buddhist Era (BE) calendar where year = Gregorian year + 543.
- Components: year, month, day, hour, minute, second.
- Localization: Uses localized year formatting, month names, and Gregorian time units.
- Formatting: yyyy-MM-dd HH:mm:ss; localized variant via localization manager.
- Parsing: Accepts yyyy-MM-dd and yyyy-MM-dd HH:mm:ss.

```mermaid
flowchart TD
Start(["FromDateTime"]) --> AddOffset["Add year offset (+543)"]
AddOffset --> KeepMD["Keep month/day/hour/minute/second"]
KeepMD --> Out(["Return components"])
```

**Diagram sources**
- [BuddhistCalendar.cs:50-58](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L50-L58)

**Section sources**
- [BuddhistCalendar.cs:18-38](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L18-L38)
- [BuddhistCalendar.cs:50-73](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L50-L73)
- [BuddhistCalendar.cs:75-98](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L75-L98)

### Islamic Calendar (Hijri)
- Epoch: Muharram 1, 1 AH corresponds to a fixed Julian Day Number.
- Calculation: Converts Gregorian date to JDN, then computes year/month/day using tabular rules.
- Leap handling: Determined implicitly by the tabular formula.
- Components: year, month, day, hour, minute, second.
- Localization: Uses Islamic-specific year/month/day formatting and Gregorian time units.

```mermaid
flowchart TD
GStart(["FromDateTime(Gregorian)"]) --> GToJ["GregorianToJdn"]
GToJ --> JToYM["FromJdn -> year, month, day"]
JToYM --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [IslamicCalendar.cs:73-86](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L73-L86)
- [IslamicCalendar.cs:50-62](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L50-L62)
- [IslamicCalendar.cs:64-70](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L64-L70)

**Section sources**
- [IslamicCalendar.cs:18-37](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L18-L37)
- [IslamicCalendar.cs:50-102](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L50-L102)
- [IslamicCalendar.cs:107-136](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L107-L136)

### Japanese Calendar (Nengo)
- Purpose: Era-based calendar using modern Japanese eras.
- Eras: Reiwa, Heisei, Showa, Taisho, Meiji with precise start/end boundaries.
- Conversion: Determines era from Gregorian date, then computes era-relative year.
- Components: era index, year within era, month, day, hour, minute, second.
- Localization: Era names and Japanese-specific year/month/day formatting.

```mermaid
flowchart TD
DStart(["FromDateTime"]) --> FindEra["FindEra by date range"]
FindEra --> ComputeYear["eraYear = GregYear - StartYear + 1"]
ComputeYear --> Pack(["Pack eraIndex, eraYear, MD HMS"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [JapaneseCalendar.cs:87-102](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L87-L102)
- [JapaneseCalendar.cs:62-76](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L62-L76)

**Section sources**
- [JapaneseCalendar.cs:18-48](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L18-L48)
- [JapaneseCalendar.cs:62-119](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L62-L119)
- [JapaneseCalendar.cs:121-161](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L121-L161)

### Hebrew Calendar
- Epoch: Fixed JDN epoch; leap year determined by 19-year Metonic cycle.
- Month/day rules: Leap year adds an extra month; specific month lengths vary.
- Conversion: Computes elapsed days and converts via JDN.
- Components: year, month, day, hour, minute, second.
- Localization: Hebrew-specific year/month/day formatting and Gregorian time units.

```mermaid
flowchart TD
HStart(["FromDateTime"]) --> GToJ["GregorianToJdn"]
GToJ --> JToYM["FromJdn -> year, month, day"]
JToYM --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [HebrewCalendar.cs:128-141](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L128-L141)
- [HebrewCalendar.cs:99-117](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L99-L117)

**Section sources**
- [HebrewCalendar.cs:18-37](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L18-L37)
- [HebrewCalendar.cs:50-97](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L50-L97)
- [HebrewCalendar.cs:143-191](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L143-L191)

### Ethiopian Calendar
- Epoch: Fixed JDN epoch; 13 months with 12 months of 30 days and a 5-day/th6-day epagomenal month.
- Leap year: year % 4 == 3.
- Conversion: Iterative decomposition by cycles and months.
- Components: year, month, day, hour, minute, second.
- Localization: Ethiopian-specific year/month/day formatting and Gregorian time units.

```mermaid
flowchart TD
EStart(["FromDateTime"]) --> GToJ["GregorianToJdn"]
GToJ --> Decompose["Decompose by 1461-day cycles and 365-day years"]
Decompose --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [EthiopianCalendar.cs:88-101](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L88-L101)
- [EthiopianCalendar.cs:67-85](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L67-L85)

**Section sources**
- [EthiopianCalendar.cs:18-38](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L18-L38)
- [EthiopianCalendar.cs:51-117](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L51-L117)
- [EthiopianCalendar.cs:119-151](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L119-L151)

### Indian Calendar (Saka)
- Epoch: March 22, 79 CE (JDN epoch); Saka year = Gregorian year - 78.
- Leap year: Aligns with Gregorian leap years.
- Month rules: First month varies by leap year; subsequent months fixed.
- Conversion: Computes New Year JDN and decomposes day-of-year.
- Components: year, month, day, hour, minute, second.
- Localization: Indian-specific year/month/day formatting and Gregorian time units.

```mermaid
flowchart TD
IStart(["FromDateTime"]) --> GToJ["GregorianToJdn"]
GToJ --> NYJ["GetSakaNewYearJdn"]
NYJ --> Decompose["Decompose by months from New Year"]
Decompose --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [IndianCalendar.cs:97-110](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L97-L110)
- [IndianCalendar.cs:70-94](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L70-L94)

**Section sources**
- [IndianCalendar.cs:18-37](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L18-L37)
- [IndianCalendar.cs:50-94](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L50-L94)
- [IndianCalendar.cs:112-160](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L112-L160)

### Mayan Calendar (Long Count)
- Epoch: Fixed JDN epoch; components are baktun, katun, tun, uinal, kin plus time.
- Conversion: Computes total days from epoch and derives each component.
- Components: baktun, katun, tun, uinal, kin, hour, minute, second.
- Localization: Gregorian time units; Mayan components are numeric.

```mermaid
flowchart TD
MStart(["FromDateTime"]) --> GToJ["GregorianToJdn"]
GToJ --> Diff["days = jdn - Epoch"]
Diff --> Split["Divide by 144000, 7200, 360, 20 to derive components"]
Split --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [MayanCalendar.cs:63-83](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L63-L83)
- [MayanCalendar.cs:54-60](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L54-L60)

**Section sources**
- [MayanCalendar.cs:18-39](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L18-L39)
- [MayanCalendar.cs:62-96](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L62-L96)
- [MayanCalendar.cs:98-141](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L98-L141)

### Tibetan Calendar (Lunisolar)
- Epoch: Fixed JDN epoch; approximated using average tropical year/month lengths.
- Conversion: Iterative decomposition using average days per year/month.
- Components: year, month, day, hour, minute, second.
- Localization: Tibetan-specific year/month/day formatting and Gregorian time units.

```mermaid
flowchart TD
TStart(["FromDateTime"]) --> GToJ["GregorianToJdn"]
GToJ --> Decompose["Iterative decomposition by avg year/month lengths"]
Decompose --> Normalize["Normalize overflow to next month/year"]
Normalize --> Pack(["Pack components"])
Pack --> Out(["Return components"])
```

**Diagram sources**
- [TibetanCalendar.cs:74-87](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L74-L87)
- [TibetanCalendar.cs:60-71](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L60-L71)

**Section sources**
- [TibetanCalendar.cs:18-39](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L18-L39)
- [TibetanCalendar.cs:60-103](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L60-L103)
- [TibetanCalendar.cs:105-131](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L105-L131)

## Dependency Analysis
- CalendarBase depends on LocalizationManager to resolve DefaultLocalizationBase based on the active Language.
- Each concrete calendar depends on DefaultLocalizationBase for:
  - Component display names
  - Month names and year/day formatting
  - Human-readable localized strings
- Registry pattern centralizes instantiation and enables runtime selection by CalendarId.

```mermaid
graph LR
LM["LocalizationManager"] --> DLB["DefaultLocalizationBase"]
DLB --> CB["CalendarBase"]
CB --> REG["BuildCalendarRegistry()"]
CB --> CALS["Concrete Calendars"]
```

**Diagram sources**
- [CalendarBase.cs:131-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L131-L140)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarBase.cs:131-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L131-L140)

## Performance Considerations
- Conversion costs: Gregorian-to-JDN conversions and iterative decompositions are O(1) or O(months) depending on the calendar. The most intensive operations occur during FromJdn loops (e.g., Hebrew, Indian, Ethiopian).
- Registry construction: Instantiation cost scales linearly with the number of calendars registered.
- Parsing/formatting: String parsing uses exact-format parsers; formatting uses simple concatenation and padding.
- Recommendations:
  - Cache localization results when repeatedly formatting the same components.
  - Prefer batch conversions for large datasets to amortize overhead.
  - Avoid repeated registry rebuilds; reuse the singleton registry.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid date/time strings:
  - Symptom: Parse exceptions when using calendar-specific formats.
  - Resolution: Ensure input matches documented formats (e.g., yyyy-MM-dd or yyyy-MM-dd HH:mm:ss for Gregorian-derived calendars; era-prefixed formats for Japanese).
- Era boundary mismatches:
  - Symptom: Incorrect era/year reported near era transitions.
  - Resolution: Verify the era definition ranges and Gregorian date falls within the expected window.
- Localization not applied:
  - Symptom: Numeric-only output instead of localized month/year names.
  - Resolution: Confirm the active Language is set and DefaultLocalizationBase is available; check TryGetComponentValueLocalization returns true for component IDs.
- Leap year discrepancies:
  - Symptom: Unexpected month lengths or year totals.
  - Resolution: Review the calendar’s leap rules (e.g., 19-year cycle for Hebrew, year%4==3 for Ethiopian, Gregorian alignment for Indian).

**Section sources**
- [BuddhistCalendar.cs:83-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L83-L90)
- [IslamicCalendar.cs:118-125](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L118-L125)
- [JapaneseCalendar.cs:133-151](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L133-L151)
- [HebrewCalendar.cs:173-180](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L173-L180)
- [EthiopianCalendar.cs:133-140](file://src/SiliconLife.Common/Calendar/EthiopianCalendar.cs#L133-L140)
- [IndianCalendar.cs:142-149](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L142-L149)
- [MayanCalendar.cs:112-130](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L112-L130)
- [TibetanCalendar.cs:115-122](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L115-L122)

## Conclusion
The Cultural Calendars subsystem provides a robust, extensible foundation for supporting diverse calendar systems. By leveraging a common base, precise conversion routines, and strong localization hooks, it enables accurate date conversions, culturally appropriate formatting, and seamless integration with the global Gregorian calendar. The registry pattern simplifies discovery and usage, while the design accommodates future calendar additions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Usage Patterns
- Converting a Gregorian date to multiple calendars:
  - Retrieve the registry from CalendarBase.BuildCalendarRegistry().
  - For each target calendar, call FromDateTime(DateTime) to obtain component values.
  - Use Format(Dictionary<string,int>) for machine-friendly strings or Localize(...) for localized strings.
- Formatting and parsing:
  - Gregorian-derived calendars support yyyy-MM-dd and yyyy-MM-dd HH:mm:ss.
  - Japanese calendar expects era-prefixed input (e.g., EraName YY-MM-DD).
  - Mayan calendar uses dot-separated Long Count with optional time.
- Localization:
  - Use TryGetComponentValueLocalization for component-specific localized names.
  - Use Localize(...) for full human-readable strings.
- Timezone considerations:
  - Calendar components are computed from DateTime values. Ensure input DateTime is in the intended timezone before conversion.
  - When displaying localized strings, consider client-side timezone conversion if needed.

[No sources needed since this section provides general guidance]
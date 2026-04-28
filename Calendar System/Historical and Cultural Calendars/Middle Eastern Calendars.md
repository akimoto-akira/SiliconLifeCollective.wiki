# Middle Eastern and South Asian Calendars

<cite>
**Referenced Files in This Document**
- [calendar-system.md](file://docs/en/calendar-system.md)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [PersianCalendar.cs](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs)
- [ChulaSakaratCalendar.cs](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs)
- [SakaCalendar.cs](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs)
- [VikramSamvatCalendar.cs](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs)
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
This document explains the Middle Eastern and South Asian calendar systems implemented in the project: the Islamic Hijri calendar, the Hebrew calendar, the Persian Solar Hijri calendar, the Chula Sakarat Thai calendar, the Saka calendar, and the Vikram Samvat calendar. It covers astronomical foundations, era calculations, leap rules, religious observances, historical context, and practical integration with global scheduling systems. The goal is to help developers and users understand how these calendars are modeled, how conversions work, and how to apply them in real-world scenarios.

## Project Structure
The calendar system is organized around a shared base class that defines a uniform interface for all calendar implementations. Each calendar registers itself into a central registry and exposes localized formatting and parsing capabilities.

```mermaid
graph TB
CalendarBase["CalendarBase<br/>Defines interface and registry"] --> Islamic["IslamicCalendar.cs"]
CalendarBase --> Hebrew["HebrewCalendar.cs"]
CalendarBase --> Persian["PersianCalendar.cs"]
CalendarBase --> ChulaSakarat["ChulaSakaratCalendar.cs"]
CalendarBase --> Saka["SakaCalendar.cs"]
CalendarBase --> VikramSamvat["VikramSamvatCalendar.cs"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [IslamicCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L34-L37)
- [HebrewCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L34-L37)
- [PersianCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L34-L37)
- [ChulaSakaratCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L34-L37)
- [SakaCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L34-L37)
- [VikramSamvatCalendar.cs:34-37](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L34-L37)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Core Components
- CalendarBase: Defines the common interface for calendar systems, including component identification, conversion to/from Gregorian, localization, and registry building.
- Individual calendars: Implement specific rules for Hijri, Hebrew, Persian Solar Hijri, Chula Sakarat, Saka, and Vikram Samvat.

Key capabilities:
- Component model: Each calendar exposes year, month, day, and optionally hour/minute/second.
- Conversion pipeline: Gregorian date to Julian Day Number (JDN), then to target calendar date.
- Localization: Human-readable formatting and month/day name localization via localization providers.
- Registry: Centralized lookup of calendar implementations by ID.

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Architecture Overview
The calendar system follows a modular architecture:
- A base class defines the contract.
- Each calendar encapsulates its own rules and epoch.
- A registry maps calendar IDs to instances.
- Localization integrates with the broader system for human-readable output.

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
}
class IslamicCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
class HebrewCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
class PersianCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
class ChulaSakaratCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
class SakaCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
class VikramSamvatCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,int~ FromDateTime(dateTime)
+string Localize(components)
}
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- HebrewCalendar
CalendarBase <|-- PersianCalendar
CalendarBase <|-- ChulaSakaratCalendar
CalendarBase <|-- SakaCalendar
CalendarBase <|-- VikramSamvatCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [IslamicCalendar.cs:22-137](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L137)
- [HebrewCalendar.cs:22-192](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L192)
- [PersianCalendar.cs:22-163](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L22-L163)
- [ChulaSakaratCalendar.cs:22-110](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L22-L110)
- [SakaCalendar.cs:22-155](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L22-L155)
- [VikramSamvatCalendar.cs:22-157](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L22-L157)

## Detailed Component Analysis

### Islamic Hijri Calendar
- Purpose: Tabular lunar calendar used widely in Muslim-majority regions.
- Epoch: Muharram 1, 1 AH corresponds to a specific Julian Day Number.
- Conversion: Gregorian → JDN → Hijri year/month/day using tabular rules.
- Leap and month rules: Determined by tabular intercalation cycles.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> ToJDN["GregorianToJdn(year, month, day)"]
ToJDN --> FromJDN["FromJdn(jdn) -> year, month, day"]
FromJDN --> Format["Format(components)"]
Format --> End(["Islamic Date"])
```

**Diagram sources**
- [IslamicCalendar.cs:64-70](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L64-L70)
- [IslamicCalendar.cs:53-62](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L53-L62)
- [IslamicCalendar.cs:107-113](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L107-L113)

Practical notes:
- Hijri dates move approximately 11 days earlier each year relative to the Gregorian solar year.
- Religious observances (e.g., Ramadan, Hajj) depend on lunar visibility; tabular calendars approximate this.

**Section sources**
- [IslamicCalendar.cs:22-137](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L22-L137)

### Hebrew Calendar
- Purpose: Lunisolar calendar with leap months to align with solar cycles.
- Epoch: Defined in JDN; incorporates Metonic cycle rules for leap month placement.
- Conversion: Gregorian → JDN → Hebrew year/month/day using elapsed days and month-day tables.
- Leap year and month rules: Determined by 19-year Metonic cycle; Adar II makes the year leap.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> ToJDN["GregorianToJdn(year, month, day)"]
ToJDN --> Elapsed["ElapsedDays(year)"]
Elapsed --> ToJdn["ToJdn(year, month, day)"]
ToJdn --> FromJdn["FromJdn(jdn) -> year, month, day"]
FromJdn --> Format["Format(components)"]
Format --> End(["Hebrew Date"])
```

**Diagram sources**
- [HebrewCalendar.cs:119-125](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L119-L125)
- [HebrewCalendar.cs:81-97](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L81-L97)
- [HebrewCalendar.cs:99-117](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L99-L117)
- [HebrewCalendar.cs:107-117](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L107-L117)

Practical notes:
- The leap month occurs periodically to keep Passover in spring.
- Observances such as Rosh Hashanah, Yom Kippur, and Sukkot follow lunar-solar cycles.

**Section sources**
- [HebrewCalendar.cs:22-192](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L192)

### Persian (Solar Hijri) Calendar
- Purpose: Solar calendar used officially in Iran and Afghanistan.
- Epoch: Defined in JDN; leap years follow a 33-year cycle pattern.
- Conversion: Gregorian → JDN → Persian year/month/day using cumulative leap counts.
- Leap year rules: Specific years in the 33-year cycle are leap years.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> ToJDN["GregorianToJdn(year, month, day)"]
ToJDN --> FromJdn["FromJdn(jdn) -> year, month, day"]
FromJdn --> Format["Format(components)"]
Format --> End(["Persian Date"])
```

**Diagram sources**
- [PersianCalendar.cs:90-96](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L90-L96)
- [PersianCalendar.cs:79-88](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L79-L88)
- [PersianCalendar.cs:133-139](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L133-L139)

Practical notes:
- New Year (Nowruz) occurs near the spring equinox.
- Celebrations include cultural and agricultural themes aligned with seasonal transitions.

**Section sources**
- [PersianCalendar.cs:22-163](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L22-L163)

### Chula Sakarat Thai Calendar
- Purpose: Historically used in Southeast Asia; offset from Gregorian by a fixed number of years.
- Year offset: CS year = Gregorian year − 638.
- Conversion: Direct arithmetic mapping of year/month/day with time components.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> Compute["yearCS = yearGreg - 638<br/>keep month, day, time"]
Compute --> Format["Format(components)"]
Format --> End(["Chula Sakarat Date"])
```

**Diagram sources**
- [ChulaSakaratCalendar.cs:51-59](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L51-L59)
- [ChulaSakaratCalendar.cs:78-86](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L78-L86)

Practical notes:
- Buddhist contexts often use this calendar for historical or cultural references.
- Useful for aligning regional historical records.

**Section sources**
- [ChulaSakaratCalendar.cs:22-110](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L22-L110)

### Saka Calendar
- Purpose: Used in India and some South Asian contexts; marks the beginning of the Shalivahana era.
- Epoch: Saka year 0 begins on a specific JDN; aligned to the Gregorian leap cycle.
- Conversion: Gregorian → JDN → Saka year/month/day using New Year alignment and monthly lengths.
- Leap year rules: Derived from Gregorian leap years applied to Saka year computation.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> ToJDN["GregorianToJdn(year, month, day)"]
ToJDN --> NewYear["GetSakaNewYearJdn(sakaYear)"]
NewYear --> ToJdn["ToJdn(sakaYear, month, day)"]
ToJdn --> FromJdn["FromJdn(jdn) -> year, month, day"]
FromJdn --> Format["Format(components)"]
Format --> End(["Saka Date"])
```

**Diagram sources**
- [SakaCalendar.cs:62-68](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L62-L68)
- [SakaCalendar.cs:70-75](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L70-L75)
- [SakaCalendar.cs:77-94](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L77-L94)
- [SakaCalendar.cs:129-135](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L129-L135)

Practical notes:
- New Year varies slightly depending on whether the Gregorian year is leap.
- Used in legal and cultural contexts in India and neighboring regions.

**Section sources**
- [SakaCalendar.cs:22-155](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L22-L155)

### Vikram Samvat Calendar
- Purpose: Hindu calendar widely used in northern India for civil and cultural purposes.
- Epoch: VS year = Gregorian year + 57; leap years follow Gregorian rules.
- Conversion: Gregorian → JDN → VS year/month/day using cumulative leap counting and month lengths.
- Leap year rules: Align with Gregorian leap years.
- Localization: Year, month names, and day formatting via localization provider.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> ToJDN["GregorianToJdn(year, month, day)"]
ToJDN --> FromJdn["FromJdn(jdn) -> year, month, day"]
FromJdn --> Format["Format(components)"]
Format --> End(["Vikram Samvat Date"])
```

**Diagram sources**
- [VikramSamvatCalendar.cs:90-96](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L90-L96)
- [VikramSamvatCalendar.cs:79-88](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L79-L88)
- [VikramSamvatCalendar.cs:131-137](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L131-L137)

Practical notes:
- New Year typically falls in late April or early May.
- Important for regional festivals and historical dating in northern India.

**Section sources**
- [VikramSamvatCalendar.cs:22-157](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L22-L157)

## Dependency Analysis
- CalendarBase orchestrates registration and provides a unified interface.
- Each calendar depends on:
  - Gregorian-to-JDN conversion routine.
  - Calendar-specific epoch and inverse conversion routines.
  - Localization provider for human-readable output.
- No circular dependencies among calendars; all derive from CalendarBase.

```mermaid
graph LR
Gregorian["GregorianDate"] --> JDN["JDN Conversion"]
JDN --> Islamic["IslamicCalendar"]
JDN --> Hebrew["HebrewCalendar"]
JDN --> Persian["PersianCalendar"]
JDN --> ChulaSakarat["ChulaSakaratCalendar"]
JDN --> Saka["SakaCalendar"]
JDN --> VikramSamvat["VikramSamvatCalendar"]
Islamic --> Localize["Localization Provider"]
Hebrew --> Localize
Persian --> Localize
ChulaSakarat --> Localize
Saka --> Localize
VikramSamvat --> Localize
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [IslamicCalendar.cs:64-70](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs#L64-L70)
- [HebrewCalendar.cs:119-125](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L119-L125)
- [PersianCalendar.cs:90-96](file://src/SiliconLife.Common/Calendar/PersianCalendar.cs#L90-L96)
- [ChulaSakaratCalendar.cs:51-59](file://src/SiliconLife.Common/Calendar/ChulaSakaratCalendar.cs#L51-L59)
- [SakaCalendar.cs:62-68](file://src/SiliconLife.Common/Calendar/SakaCalendar.cs#L62-L68)
- [VikramSamvatCalendar.cs:90-96](file://src/SiliconLife.Common/Calendar/VikramSamvatCalendar.cs#L90-L96)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Performance Considerations
- Complexity: Conversions are O(1) per calendar after JDN computation, which is constant-time.
- JDN conversion is a closed-form expression; calendar-specific loops are bounded (months ≤ 13).
- Localization adds negligible overhead compared to computation.
- Recommendations:
  - Cache JDN when converting many dates.
  - Use batch processing for multi-calendar queries.
  - Avoid repeated localization lookups by precomputing formatted strings when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid date in a calendar: Some calendars do not have certain day/month combinations (e.g., 30th of certain months). Validate inputs or catch errors during parsing.
- Time zone effects: Date boundaries can shift across time zones; always specify time zone explicitly when boundary-sensitive conversions are required.
- Leap month handling: Hebrew calendar includes a leap month; ensure UI and scheduling logic accounts for leap month variants.
- Localization mismatches: Ensure the localization provider matches the intended language and script.

**Section sources**
- [calendar-system.md:302-320](file://docs/en/calendar-system.md#L302-L320)

## Conclusion
The project provides robust, extensible implementations of six major Middle Eastern and South Asian calendars. Each calendar leverages a shared base with precise conversion routines, epoch handling, and localization support. These implementations enable accurate historical and contemporary date conversions, integrate with global scheduling systems, and accommodate cultural and religious observances across diverse regions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Use Cases
- Converting a Gregorian date to multiple calendars:
  - Use the calendar registry to fetch implementations by ID and convert a given date.
- Formatting and parsing:
  - Use Format to render standardized strings and Parse to recover components from strings.
- Localization:
  - Use Localize to produce human-readable strings in the configured language.

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [calendar-system.md:71-104](file://docs/en/calendar-system.md#L71-L104)
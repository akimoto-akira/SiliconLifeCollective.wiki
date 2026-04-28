# Western and European Calendars

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [JulianCalendar.cs](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs)
- [FrenchRepublicanCalendar.cs](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs)
- [RomanCalendar.cs](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs)
- [IndianCalendar.cs](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs)
- [InuitCalendar.cs](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs)
- [MayanCalendar.cs](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs)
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
This document explains the Western and European calendar systems implemented in the repository: Gregorian calendar, Julian calendar, French Republican calendar, Roman calendar, Indian (Saka) calendar, Inuit traditional calendar, and Mayan Long Count calendar. It covers their historical context, astronomical foundations, cultural significance, and practical integration with modern timekeeping. It also highlights how the system converts between Gregorian dates and each calendar, localizes components, and formats human-readable strings.

## Project Structure
The calendar implementations are organized under a shared abstraction that defines a common interface for all calendar systems. Each concrete calendar extends the base class and encapsulates its own epoch, leap rules, month/day computations, and localization hooks.

```mermaid
graph TB
CB["CalendarBase.cs<br/>Defines interface and registry"] --> GC["GregorianCalendar.cs"]
CB --> JC["JulianCalendar.cs"]
CB --> FRC["FrenchRepublicanCalendar.cs"]
CB --> RC["RomanCalendar.cs"]
CB --> IC["IndianCalendar.cs"]
CB --> INC["InuitCalendar.cs"]
CB --> MC["MayanCalendar.cs"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [JulianCalendar.cs:21](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21)
- [FrenchRepublicanCalendar.cs:24](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L24)
- [RomanCalendar.cs:22](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L22)
- [IndianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L22)
- [InuitCalendar.cs:24](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L24)
- [MayanCalendar.cs:22](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L22)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Core Components
- CalendarBase: Defines the contract for calendar systems, including component retrieval, conversion from DateTime, localization, formatting, parsing, and registry building.
- Gregorian calendar: Solar calendar with year, month, day, hour, minute, second, weekday.
- Julian calendar: Pre-Gregorian reform calendar using a Julian-era algorithm; used here to show historical continuity.
- French Republican calendar: Revolutionary calendar with 12 months of 30 days plus complemental days; leap rule derived from Romme’s proposal.
- Roman calendar: Julian reform calendar used historically (45 BCE); displays year as AUC (Ab Urbe Condita).
- Indian (Saka) calendar: Solar calendar used in India; epoch aligned with AD 79; leap determined by Gregorian leap rules.
- Inuit traditional calendar: 13-month lunar-like cycle with fixed month lengths and leap by Gregorian rules.
- Mayan Long Count: Mesoamerican Long Count system with baktun, katun, tun, uinal, kin; integrates hours/minutes/seconds.

Key capabilities:
- Convert a Gregorian DateTime to any calendar’s components.
- Localize month names, weekdays, and formatted year/day values via localization providers.
- Format and parse human-readable strings for each calendar.

**Section sources**
- [CalendarBase.cs:23-77](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L77)
- [GregorianCalendar.cs:22-130](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L130)
- [JulianCalendar.cs:21-140](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21-L140)
- [FrenchRepublicanCalendar.cs:24-158](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L24-L158)
- [RomanCalendar.cs:22-144](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L22-L144)
- [IndianCalendar.cs:22-161](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L22-L161)
- [InuitCalendar.cs:24-158](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L24-L158)
- [MayanCalendar.cs:22-142](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L22-L142)

## Architecture Overview
The calendar system is built around a single base class that exposes a uniform API. A registry method instantiates and registers all calendars, enabling runtime selection by ID. Each calendar encapsulates its own epoch, leap rules, and conversion routines, while delegating localization to a shared localization provider.

```mermaid
classDiagram
class CalendarBase {
+string CalendarId
+string CalendarName
+GetComponents() Dictionary
+FromDateTime(dateTime) Dictionary
+TryGetComponentValueLocalization(id, value) bool
+Format(components) string
+Parse(value) Dictionary
+Localize(components) string
+BuildCalendarRegistry() Dictionary
+GetLocalization() DefaultLocalizationBase
}
class GregorianCalendar
class JulianCalendar
class FrenchRepublicanCalendar
class RomanCalendar
class IndianCalendar
class InuitCalendar
class MayanCalendar
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- JulianCalendar
CalendarBase <|-- FrenchRepublicanCalendar
CalendarBase <|-- RomanCalendar
CalendarBase <|-- IndianCalendar
CalendarBase <|-- InuitCalendar
CalendarBase <|-- MayanCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [JulianCalendar.cs:21](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21)
- [FrenchRepublicanCalendar.cs:24](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L24)
- [RomanCalendar.cs:22](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L22)
- [IndianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L22)
- [InuitCalendar.cs:24](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L24)
- [MayanCalendar.cs:22](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L22)

## Detailed Component Analysis

### Gregorian Calendar
- Purpose: Modern international civil calendar.
- Epoch: None (directly uses Gregorian components).
- Components: year, month, day, hour, minute, second, weekday.
- Conversion: Extracts components directly from a DateTime.
- Localization: Uses localized month names, weekday names, and formatted number strings.

```mermaid
sequenceDiagram
participant DT as "DateTime"
participant GC as "GregorianCalendar"
participant LOC as "DefaultLocalizationBase"
DT->>GC : FromDateTime(dateTime)
GC-->>DT : {year, month, day, hour, minute, second, weekday}
GC->>LOC : GetGregorianMonthName(month)
LOC-->>GC : localized month name
GC->>LOC : GetGregorianWeekdayName(weekday)
LOC-->>GC : localized weekday name
GC->>LOC : FormatGregorianYear/month/day/hour/minute/second
LOC-->>GC : formatted tokens
GC-->>DT : Localize(components)
```

**Diagram sources**
- [GregorianCalendar.cs:63-129](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L63-L129)

**Section sources**
- [GregorianCalendar.cs:22-130](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L130)

### Julian Calendar
- Purpose: Historical calendar prior to Gregorian reform.
- Epoch: None (converts via Julian algorithm).
- Leap rule: Adds a leap day every 4 years.
- Conversion: Uses Julian-to-Julian-Day Number (JDN) and back conversions; internally converts Gregorian date to JDN then to Julian components.

```mermaid
flowchart TD
Start(["FromDateTime(dateTime)"]) --> GtoJ["GregorianToJdn(year, month, day)"]
GtoJ --> JDN["Compute JDN"]
JDN --> JtoYMD["FromJdn(JDN) -> year, month, day"]
JtoYMD --> Out["Return {year, month, day, hour, minute, second}"]
```

**Diagram sources**
- [JulianCalendar.cs:76-89](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L76-L89)
- [JulianCalendar.cs:67-73](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L67-L73)
- [JulianCalendar.cs:55-65](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L55-L65)

**Section sources**
- [JulianCalendar.cs:21-140](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L21-L140)

### French Republican Calendar (Revolutionary)
- Purpose: During the French Revolution, replaced the Gregorian calendar with a decimal-based, nature-aligned calendar.
- Epoch: JDN 2375840 corresponds to the first day of the first year.
- Months: 12 months of 30 days; complemental five (six in leap years) days appended after month 12.
- Leap rule: Romme’s rule—leap if divisible by 4000 yields non-zero and (divisible by 400 OR (divisible by 100 yields non-zero AND divisible by 4)).

```mermaid
flowchart TD
Start(["FromDateTime(dateTime)"]) --> GtoJ["GregorianToJdn(year, month, day)"]
GtoJ --> JDN["Compute JDN"]
JDN --> SubEpoch["remaining = JDN - EpochJdn"]
SubEpoch --> YearLoop{"Accumulate daysInYear until overflow"}
YearLoop --> MonthLoop{"Accumulate daysInMonth until overflow"}
MonthLoop --> DayCalc["day = remaining + 1"]
DayCalc --> Out["Return {year, month, day, hour, minute, second}"]
```

**Diagram sources**
- [FrenchRepublicanCalendar.cs:94-107](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L94-L107)
- [FrenchRepublicanCalendar.cs:71-91](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L71-L91)
- [FrenchRepublicanCalendar.cs:63-69](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L63-L69)

**Section sources**
- [FrenchRepublicanCalendar.cs:24-158](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L24-L158)

### Roman Calendar (Julian Reform)
- Purpose: Historical calendar introduced by Julius Caesar’s reform (45 BCE), later evolved into the Gregorian calendar.
- Epoch: None (converts via Julian algorithm).
- Year display: AUC (Ab Urbe Condita) — year offset by 753.
- Leap rule: Leap year when divisible by 4.

```mermaid
sequenceDiagram
participant DT as "DateTime"
participant RC as "RomanCalendar"
participant LOC as "DefaultLocalizationBase"
DT->>RC : FromDateTime(dateTime)
RC-->>DT : {year, month, day, hour, minute, second}
RC->>LOC : FormatRomanYear(year)
LOC-->>RC : localized year text
RC->>LOC : GetRomanMonthName(month)
LOC-->>RC : localized month name
RC->>LOC : LocalizeRomanDate(...)
LOC-->>RC : localized string
RC-->>DT : Localize(components)
```

**Diagram sources**
- [RomanCalendar.cs:86-99](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L86-L99)
- [RomanCalendar.cs:137-143](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L137-L143)

**Section sources**
- [RomanCalendar.cs:22-144](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L22-L144)

### Indian (Saka) Calendar
- Purpose: Official calendar of India; epoch aligns with AD 79.
- Epoch: JDN 1749995 (March 22, 79 CE).
- Year: Saka year equals Gregorian year minus 78.
- Leap rule: Determined by Gregorian leap rules applied to Saka year.
- New Year: March 21 (leap year) or March 22 (non-leap year).

```mermaid
flowchart TD
Start(["FromDateTime(dateTime)"]) --> GtoJ["GregorianToJdn(year, month, day)"]
GtoJ --> JDN["Compute JDN"]
JDN --> YearFind["Iterate Saka New Year JDNs to locate year"]
YearFind --> MonthFind["Iterate month boundaries to locate month"]
MonthFind --> DayCalc["day = JDN - ToJdn(year, month, 1) + 1"]
DayCalc --> Out["Return {year, month, day, hour, minute, second}"]
```

**Diagram sources**
- [IndianCalendar.cs:97-110](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L97-L110)
- [IndianCalendar.cs:85-94](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L85-L94)
- [IndianCalendar.cs:70-83](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L70-L83)

**Section sources**
- [IndianCalendar.cs:22-161](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L22-L161)

### Inuit Traditional Calendar
- Purpose: Traditional northern hemisphere calendar with 13 fixed-length months.
- Epoch: JDN 1721426 (January 1, 1 CE).
- Months: First 12 months have 28 days; 13th month has 29 days (30 in leap years).
- Leap rule: Gregorian leap rules apply.

```mermaid
flowchart TD
Start(["FromDateTime(dateTime)"]) --> GtoJ["GregorianToJdn(year, month, day)"]
GtoJ --> JDN["Compute JDN"]
JDN --> SubEpoch["remaining = JDN - Epoch"]
SubEpoch --> YearLoop{"Accumulate daysInYear until overflow"}
YearLoop --> MonthLoop{"Fixed 28-day months, then 29/30 for 13th"}
MonthLoop --> DayCalc["day = remaining + 1"]
DayCalc --> Out["Return {year, month, day, hour, minute, second}"]
```

**Diagram sources**
- [InuitCalendar.cs:100-113](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L100-L113)
- [InuitCalendar.cs:77-97](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L77-L97)
- [InuitCalendar.cs:69-75](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L69-L75)

**Section sources**
- [InuitCalendar.cs:24-158](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L24-L158)

### Mayan Long Count Calendar
- Purpose: Mesoamerican Long Count used for historical and astronomical records.
- Epoch: JDN 584252.
- Components: baktun, katun, tun, uinal, kin (days), plus time fields.
- Conversion: Compute days since epoch, then decompose into Long Count periods.

```mermaid
sequenceDiagram
participant DT as "DateTime"
participant MC as "MayanCalendar"
participant LOC as "DefaultLocalizationBase"
DT->>MC : FromDateTime(dateTime)
MC-->>DT : {baktun, katun, tun, uinal, kin, hour, minute, second}
MC->>LOC : LocalizeMayanDate(...)
LOC-->>MC : localized string
MC-->>DT : Localize(components)
```

**Diagram sources**
- [MayanCalendar.cs:63-83](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L63-L83)
- [MayanCalendar.cs:135-141](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L135-L141)

**Section sources**
- [MayanCalendar.cs:22-142](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L22-L142)

## Dependency Analysis
- CalendarBase depends on a localization provider to supply month names, weekday names, and formatted number strings.
- Each calendar uses a Gregorian-to-JDN conversion routine and reverse JDN-to-calendar computation.
- Registry builds a dictionary mapping calendar IDs to instances, enabling dynamic selection.

```mermaid
graph TB
LOC["DefaultLocalizationBase"] --> CB["CalendarBase"]
CB --> REG["BuildCalendarRegistry()"]
REG --> GC["GregorianCalendar"]
REG --> JC["JulianCalendar"]
REG --> FRC["FrenchRepublicanCalendar"]
REG --> RC["RomanCalendar"]
REG --> IC["IndianCalendar"]
REG --> INC["InuitCalendar"]
REG --> MC["MayanCalendar"]
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarBase.cs:131-140](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L131-L140)

**Section sources**
- [CalendarBase.cs:83-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L141)

## Performance Considerations
- Conversion complexity is generally O(1) for most calendars, except iterative loops in French Republican, Indian, Inuit, and Roman calendars when computing year/month boundaries.
- Iterative searches (e.g., finding Saka New Year JDN or accumulating days) are bounded by small constants (months/years), so negligible in practice.
- Localization calls are string operations and do not impact performance significantly.
- Parsing/formatting rely on standard library DateTime parsing/formatters, which are efficient.

## Troubleshooting Guide
Common issues and resolutions:
- Incorrect component localization: Ensure the localization provider supplies localized month names and formatted numbers for the selected language.
- Parsing failures: Verify input formats match supported patterns (e.g., date-only or date-time with time).
- Epoch mismatches: Confirm the calendar’s epoch and leap rules align with intended historical period.
- Iteration bounds: If boundary calculations appear incorrect, review the iterative accumulation logic for year/month/day.

**Section sources**
- [GregorianCalendar.cs:108-115](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L108-L115)
- [JulianCalendar.cs:121-128](file://src/SiliconLife.Common/Calendar/JulianCalendar.cs#L121-L128)
- [FrenchRepublicanCalendar.cs:139-146](file://src/SiliconLife.Common/Calendar/FrenchRepublicanCalendar.cs#L139-L146)
- [RomanCalendar.cs:127-134](file://src/SiliconLife.Common/Calendar/RomanCalendar.cs#L127-L134)
- [IndianCalendar.cs:142-149](file://src/SiliconLife.Common/Calendar/IndianCalendar.cs#L142-L149)
- [InuitCalendar.cs:141-148](file://src/SiliconLife.Common/Calendar/InuitCalendar.cs#L141-L148)
- [MayanCalendar.cs:112-130](file://src/SiliconLife.Common/Calendar/MayanCalendar.cs#L112-L130)

## Conclusion
The repository provides a modular, extensible framework for Western and European calendars, integrating historical systems with modern localization and timekeeping. Each calendar encapsulates its unique epoch, leap rules, and conversion logic while sharing a common interface. This enables accurate historical conversions, precise astronomical alignment support, and culturally sensitive presentation.
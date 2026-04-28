# Eastern Cultural Calendars

<cite>
**Referenced Files in This Document**
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs)
- [TibetanCalendar.cs](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs)
- [VietnameseCalendar.cs](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs)
- [KhmerCalendar.cs](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs)
- [MongolianCalendar.cs](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs)
- [YiCalendar.cs](file://src/SiliconLife.Common/Calendar/YiCalendar.cs)
- [ZoroastrianCalendar.cs](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs)
- [calendar-system.md](file://docs/en/calendar-system.md)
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
This document explains the implementation and cultural characteristics of several Eastern and related calendar systems integrated into the platform: Buddhist, Japanese, Tibetan, Vietnamese, Khmer, Mongolian, Yi, and Zoroastrian calendars. It covers component systems, era structures, month/day calculations, localization, and practical usage with the timer system for culturally appropriate scheduling. It also highlights the trade-offs between precise astronomical calculations and simplified approximations used in these implementations.

## Project Structure
The calendar implementations reside in a shared library and are localized via a localization base. Each calendar exposes a common interface for converting to/from Gregorian dates, formatting, parsing, and localization. The documentation pages enumerate supported calendars and IDs.

```mermaid
graph TB
subgraph "Common Library"
CB["CalendarBase.cs"]
BC["BuddhistCalendar.cs"]
JC["JapaneseCalendar.cs"]
TC["TibetanCalendar.cs"]
VC["VietnameseCalendar.cs"]
KMC["KhmerCalendar.cs"]
MC["MongolianCalendar.cs"]
YC["YiCalendar.cs"]
ZC["ZoroastrianCalendar.cs"]
end
subgraph "Localization"
LOC["DefaultLocalizationBase.cs"]
end
CB --> BC
CB --> JC
CB --> TC
CB --> VC
CB --> KMC
CB --> MC
CB --> YC
CB --> ZC
BC --> LOC
JC --> LOC
TC --> LOC
VC --> LOC
KMC --> LOC
MC --> LOC
YC --> LOC
ZC --> LOC
```

**Diagram sources**
- [BuddhistCalendar.cs:1-100](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L1-L100)
- [JapaneseCalendar.cs:1-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L1-L163)
- [TibetanCalendar.cs:1-133](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L1-L133)
- [VietnameseCalendar.cs:1-219](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L1-L219)
- [KhmerCalendar.cs:1-111](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L1-L111)
- [MongolianCalendar.cs:1-133](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L1-L133)
- [YiCalendar.cs:1-232](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L1-L232)
- [ZoroastrianCalendar.cs:1-164](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L1-L164)

**Section sources**
- [calendar-system.md:30-70](file://docs/en/calendar-system.md#L30-L70)

## Core Components
Each calendar implements a shared base with the following responsibilities:
- Calendar identification and name retrieval
- Component metadata (labels for year, month, day, hour, minute, second, plus era-specific fields)
- Conversion from Gregorian DateTime to calendar components
- Parsing from formatted strings to components
- Formatting components to standardized strings
- Localized rendering via localization base
- Component value localization (e.g., month names, era names, zodiac names)

Key shared elements:
- Component keys are standardized (e.g., "year", "month", "day", "hour", "minute", "second")
- Some calendars add era, leap-month flag, zodiac, season, or xun fields
- Localization delegates to a DefaultLocalizationBase-derived class to produce culturally accurate labels and formats

**Section sources**
- [BuddhistCalendar.cs:35-98](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L35-L98)
- [JapaneseCalendar.cs:44-161](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L44-L161)
- [TibetanCalendar.cs:35-131](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L35-L131)
- [VietnameseCalendar.cs:61-217](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L61-L217)
- [KhmerCalendar.cs:33-109](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L33-L109)
- [MongolianCalendar.cs:35-130](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L35-L130)
- [YiCalendar.cs:51-230](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L51-L230)
- [ZoroastrianCalendar.cs:37-162](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L37-L162)

## Architecture Overview
The calendars share a common base and rely on a localization layer for human-readable names and formats. Conversions generally proceed through a proleptic Gregorian-to-Julian Day Number (JDN) mapping, then derive calendar year/month/day. Some calendars approximate lunar/solar cycles with fixed averages; others embed era rules or leap-year cycles.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Cal as "Calendar Implementation"
participant Loc as "Localization Base"
Client->>Cal : "FromDateTime(gregorian)"
Cal->>Cal : "GregorianToJdn(year, month, day)"
Cal->>Cal : "Compute calendar year/month/day"
Cal-->>Client : "Dictionary<string,int> components"
Client->>Cal : "Format(components)"
Cal->>Loc : "Localize month/year/zodiac/etc."
Cal-->>Client : "Formatted string"
Client->>Cal : "Parse(formatted)"
Cal-->>Client : "Dictionary<string,int> components"
```

**Diagram sources**
- [BuddhistCalendar.cs:75-90](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L75-L90)
- [JapaneseCalendar.cs:87-151](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L87-L151)
- [TibetanCalendar.cs:73-122](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L73-L122)
- [VietnameseCalendar.cs:142-206](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L142-L206)
- [KhmerCalendar.cs:50-97](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L50-L97)
- [MongolianCalendar.cs:73-121](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L73-L121)
- [YiCalendar.cs:145-220](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L145-L220)
- [ZoroastrianCalendar.cs:98-151](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L98-L151)

## Detailed Component Analysis

### Buddhist Calendar
- Era structure: Adds a fixed offset to Gregorian year; month/day follow Gregorian.
- Components: year (with offset), month, day, hour, minute, second.
- Localization: Uses Buddhist year formatting and month names; time components use Gregorian formatting.
- Practical use: Suitable for regions that adopt BE year numbering alongside Gregorian timekeeping.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> AddOffset["Add fixed year offset"]
AddOffset --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize year/month/day/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [BuddhistCalendar.cs:50-98](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L50-L98)

**Section sources**
- [BuddhistCalendar.cs:22-98](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L22-L98)

### Japanese Calendar (Nengō)
- Era structure: Uses historical eras with start/end boundaries; era name and year-in-era are derived from the Gregorian date.
- Components: era index, year-in-era, month, day, hour, minute, second.
- Localization: Era names and year formatting are localized; month names are Gregorian.
- Parsing: Accepts era-prefixed date strings and splits into components.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant JC as "JapaneseCalendar"
Caller->>JC : "FromDateTime(dt)"
JC->>JC : "FindEra(dt.Year, dt.Month, dt.Day)"
JC->>JC : "Compute year-in-era"
JC-->>Caller : "{era, year, month, day, ...}"
Caller->>JC : "Parse('EraName YY-MM-DD')"
JC-->>Caller : "{era, year, month, day, ...}"
```

**Diagram sources**
- [JapaneseCalendar.cs:87-151](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L87-L151)

**Section sources**
- [JapaneseCalendar.cs:23-161](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L161)

### Tibetan Calendar (Lunisolar Approximation)
- Calculation: Uses epoch and fixed average days per year/month to compute year/month/day from JDN.
- Components: year, month, day, hour, minute, second.
- Localization: Year/month/day formatting localized; time uses Gregorian formatting.
- Notes: Simplified approximation; precise traditional calculations require more sophisticated lunar/solar algorithms.

```mermaid
flowchart TD
G2J["GregorianToJdn(year, month, day)"] --> Compute["Compute year/month/day from epoch and averages"]
Compute --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize year/month/day/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [TibetanCalendar.cs:73-131](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L73-L131)

**Section sources**
- [TibetanCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L22-L131)

### Vietnamese Calendar (Lunar with Cat Zodiac)
- Calculation: Identical lunar data and algorithm as Chinese lunar calendar; zodiac is localized to Cat instead of Rabbit.
- Components: year, month, day, leap-month flag, zodiac index, hour, minute, second.
- Localization: Month names and zodiac names localized; time uses Gregorian formatting.
- Parsing: Supports leap-month notation with an 'L' prefix.

```mermaid
flowchart TD
G2J["GregorianToJdn(year, month, day)"] --> LunarCalc["Compute lunar year/month/day<br/>and leap-month flag"]
LunarCalc --> Zodiac["Compute zodiac index"]
Zodiac --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd' or 'yyyy-LMM-dd'"]
Compose --> Localize["Localize month/zodiac/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [VietnameseCalendar.cs:142-217](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L142-L217)

**Section sources**
- [VietnameseCalendar.cs:22-217](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L22-L217)

### Khmer Calendar (Buddhist Era)
- Era structure: Same as Buddhist calendar (year offset); month/day follow Gregorian.
- Components: year (with offset), month, day, hour, minute, second.
- Localization: Year formatting and month names localized; time uses Gregorian formatting.

```mermaid
flowchart TD
Start(["Gregorian Date"]) --> AddOffset["Add fixed year offset"]
AddOffset --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize year/month/day/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [KhmerCalendar.cs:50-109](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L50-L109)

**Section sources**
- [KhmerCalendar.cs:22-109](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L22-L109)

### Mongolian Calendar (Lunisolar Approximation)
- Calculation: Similar to Tibetan calendar, using epoch and fixed averages for year/month computation.
- Components: year, month, day, hour, minute, second.
- Localization: Year/month/day localized; time uses Gregorian formatting.

```mermaid
flowchart TD
G2J["GregorianToJdn(year, month, day)"] --> Compute["Compute year/month/day from epoch and averages"]
Compute --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize year/month/day/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [MongolianCalendar.cs:73-131](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L73-L131)

**Section sources**
- [MongolianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L22-L131)

### Yi Calendar (Solar with Seasons and Xun)
- Structure: Solar year with 365/366 days; year begins near winter solstice; months 1–10 are grouped into five seasons (Wood, Fire, Earth, Metal, Water), odd/even parity; each 36-day month subdivided into three 12-day xun with animal names.
- Components: year, month, day, season index, xun index, hour, minute, second.
- Localization: Month, season, xun names, and animal names localized; time uses Gregorian formatting.
- Parsing: Computes season/xun internally from parsed month/day.

```mermaid
flowchart TD
G2J["GregorianToJdn(year, month, day)"] --> Estimate["Estimate Gregorian year from JDN"]
Estimate --> WS["Compute winter solstice JDN for Yi year"]
WS --> DaysSinceWS["Compute days since winter solstice"]
DaysSinceWS --> Split["Map to New Year / Months 1-5 / Mid-Year / Months 6-10"]
Split --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize month/season/xun/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [YiCalendar.cs:93-230](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L93-L230)

**Section sources**
- [YiCalendar.cs:35-232](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L35-L232)

### Zoroastrian Calendar (Yazdegerd)
- Structure: 12 months of 30 days, plus a 5-day (6 in leap years) epagomenal month; leap cycle mirrors Persian 128-year cycle with specific remainders.
- Components: year, month, day, hour, minute, second.
- Localization: Year/month/day localized; time uses Gregorian formatting.
- Parsing: Standard date/time parsing into components.

```mermaid
flowchart TD
G2J["GregorianToJdn(year, month, day)"] --> FromJDN["Iteratively subtract days-in-year/month to compute year/month/day"]
FromJDN --> Compose["Compose components dict"]
Compose --> Format["Format 'yyyy-MM-dd HH:mm:ss'"]
Compose --> Localize["Localize year/month/day/time"]
Format --> End(["Output"])
Localize --> End
```

**Diagram sources**
- [ZoroastrianCalendar.cs:98-162](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L98-L162)

**Section sources**
- [ZoroastrianCalendar.cs:24-163](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L24-L163)

## Dependency Analysis
- All calendars depend on a localization base for human-readable names and formats.
- Conversions commonly use a proleptic Gregorian-to-JDN utility and then derive calendar-specific year/month/day.
- Some calendars embed era rules or leap-year cycles directly in code.

```mermaid
graph LR
LOC["DefaultLocalizationBase.cs"] --> BC["BuddhistCalendar.cs"]
LOC --> JC["JapaneseCalendar.cs"]
LOC --> TC["TibetanCalendar.cs"]
LOC --> VC["VietnameseCalendar.cs"]
LOC --> KMC["KhmerCalendar.cs"]
LOC --> MC["MongolianCalendar.cs"]
LOC --> YC["YiCalendar.cs"]
LOC --> ZC["ZoroastrianCalendar.cs"]
```

**Diagram sources**
- [BuddhistCalendar.cs:33-35](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs#L33-L35)
- [JapaneseCalendar.cs:23-23](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L23)
- [TibetanCalendar.cs:22-22](file://src/SiliconLife.Common/Calendar/TibetanCalendar.cs#L22-L22)
- [VietnameseCalendar.cs:22-22](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L22-L22)
- [KhmerCalendar.cs:22-22](file://src/SiliconLife.Common/Calendar/KhmerCalendar.cs#L22-L22)
- [MongolianCalendar.cs:22-22](file://src/SiliconLife.Common/Calendar/MongolianCalendar.cs#L22-L22)
- [YiCalendar.cs:47-49](file://src/SiliconLife.Common/Calendar/YiCalendar.cs#L47-L49)
- [ZoroastrianCalendar.cs:24-24](file://src/SiliconLife.Common/Calendar/ZoroastrianCalendar.cs#L24-L24)

**Section sources**
- [calendar-system.md:30-70](file://docs/en/calendar-system.md#L30-L70)

## Performance Considerations
- Fixed-average calendars (Tibetan, Mongolian) are O(1) conversions and highly efficient.
- Era-based calendars (Japanese) perform a bounded scan over era intervals; negligible overhead.
- Parsing/formatting are string operations with minimal allocations.
- Localization calls add I/O overhead proportional to label lookups; cache frequently used localized strings if needed.
- Precision vs. simplicity: Approximate lunisolar calendars avoid expensive astronomical computations; exactness requires iterative corrections and ephemerides beyond current implementations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Invalid Japanese era format: Ensure the era name matches one of the known eras and the date part follows the expected numeric pattern.
- Parsing leap-month dates: For Vietnamese, use the 'L' prefix for leap months when constructing strings.
- Out-of-range components: Verify month and day values against computed limits for the target calendar.
- Localization failures: Confirm that the localization base provides entries for the requested component IDs and values.

**Section sources**
- [JapaneseCalendar.cs:133-151](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L133-L151)
- [VietnameseCalendar.cs:187-206](file://src/SiliconLife.Common/Calendar/VietnameseCalendar.cs#L187-L206)

## Conclusion
These calendar implementations provide practical, localized date handling for diverse Eastern and related traditions. They balance usability, performance, and cultural fidelity through standardized components, localization, and pragmatic approximations. For precise astronomical events, consider augmenting with external libraries or ephemeral calculations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Use Cases
- Converting a Gregorian date to a localized calendar string:
  - Select the calendar implementation and call the formatting method; localization will render era names, month names, and zodiac/season names as appropriate.
- Parsing a formatted date:
  - Use the calendar’s parse method to reconstruct components; for calendars with leap-month flags or era prefixes, ensure the input format matches expectations.
- Integrating with the timer system:
  - Convert target dates to calendar components, localize for display, and schedule events accordingly. For era-based calendars, include era and year-in-era fields to avoid ambiguity.

[No sources needed since this section provides general guidance]
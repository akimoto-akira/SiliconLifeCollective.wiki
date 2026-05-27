# Built-in Calendars

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [CalendarComponent.cs](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs)
- [TimerView.cs](file://src/SiliconLife.App/Web/Views/TimerView.cs)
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
This document describes the built-in calendar implementations in the system. It covers the common calendar abstraction, the Gregorian calendar, the Chinese Historical calendar (including its era database and historical date computations), and the Chinese Lunar calendar. For each calendar, we explain the unique components, calculation methods, cultural significance, and practical usage patterns. We also address formatting, parsing, localization, and integration points with the broader application.

## Project Structure
The calendar subsystem is organized under a shared abstraction with specialized implementations per calendar system. Registry and localization support enable dynamic discovery and user-facing presentation.

```mermaid
graph TB
subgraph "Calendar Abstraction"
CB["CalendarBase.cs"]
end
subgraph "Concrete Calendars"
GC["GregorianCalendar.cs"]
CHC["ChineseHistoricalCalendar.cs"]
CLC["ChineseLunarCalendar.cs"]
end
subgraph "Chinese Historical Subsystem"
EDB["ChineseHistoricalEraDatabase.cs"]
end
subgraph "Integration"
CTR["CalendarTimerResolvers.cs"]
CC["CalendarComponent.cs"]
TV["TimerView.cs"]
end
CB --> GC
CB --> CHC
CB --> CLC
CHC --> EDB
CTR --> CB
CC --> CB
TV --> CTR
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:42-1143](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L42-L1143)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [CalendarTimerResolvers.cs:24](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L24)
- [CalendarComponent.cs:18](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L18)
- [TimerView.cs:198](file://src/SiliconLife.App/Web/Views/TimerView.cs#L198)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Core Components
- CalendarBase: Defines the contract for all calendar systems, including component enumeration, conversion from DateTime, localization, formatting, parsing, and registry building.
- GregorianCalendar: Implements a standard solar calendar with year, month, day, hour, minute, second, and weekday components.
- ChineseHistoricalCalendar: Implements a historical Chinese calendar supporting dynastic eras, Republic of China (ROC), and Common Era (PRC) periods, with a dedicated era database.
- ChineseLunarCalendar: Implements the traditional Chinese lunar calendar with leap month support and fixed data tables for a supported range.

Key responsibilities:
- Component model: Each calendar exposes a set of named components with localized labels.
- Conversion: Bidirectional mapping between standard DateTime and calendar-specific component dictionaries.
- Localization: Human-readable formatting and value localization for each component.
- Registry: Centralized registration of all calendar implementations for runtime selection.

**Section sources**
- [CalendarBase.cs:23-78](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L78)
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)

## Architecture Overview
The calendar system follows a plugin-like architecture through a central registry. Each calendar extends the base class and contributes itself to the registry. Localization is injected via a localization provider to supply names and formatted strings.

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
class ChineseHistoricalCalendar
class ChineseLunarCalendar
CalendarBase <|-- GregorianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
CalendarBase <|-- ChineseLunarCalendar
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)

## Detailed Component Analysis

### Gregorian Calendar
- Purpose: Standard solar calendar widely used globally.
- Components: year, month, day, hour, minute, second, weekday.
- Calculation method: Direct mapping from DateTime properties to components.
- Formatting: ISO-like pattern including time components.
- Parsing: Accepts date-only or date-time strings.
- Localization: Uses localized month names, weekday names, and numeric formatters.

Practical usage:
- Instantiate with a localization provider.
- Convert DateTime to components via FromDateTime.
- Localize and format using Localize and Format.
- Parse localized or standard strings back to components.

**Section sources**
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)

### Chinese Historical Calendar
- Purpose: Historical Chinese dating incorporating dynastic eras, ROC (1912–1949), and PRC (1949–present).
- Components: year, month, day, dynasty, era, plus time components.
- Calculation method:
  - FromDateTime converts a Gregorian date to a historical year-month-day and determines dynasty/era metadata.
  - ToGregorian converts a historical date (with dynasty/era) to a Gregorian date.
  - Era lookup uses the era database to map historical periods to Gregorian ranges.
- Era database:
  - Comprehensive records of dynasties and eras with start/end Gregorian years and localized names.
  - Includes ancient dynasties, Qin, Han, Three Kingdoms, Jin, Southern and Northern Dynasties, Sui, Tang, Five Dynasties and Ten Kingdoms, Song, Yuan, Ming, Qing, ROC, and PRC.
- Localization: Uses localized dynasty and era names and month/day formatters.

Important notes:
- For dates after 1949-10-01, the calendar switches to PRC era.
- For dates between 1912 and 1949-09-30, the calendar uses ROC era.
- For earlier dates, the system queries the era database by lunar year and Gregorian date to find the appropriate dynasty/era.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CHC as "ChineseHistoricalCalendar"
participant EDB as "ChineseHistoricalEraDatabase"
Caller->>CHC : FromDateTime(dateTime)
CHC->>CHC : Determine period (PRC/ROC/Historical)
alt Historical period
CHC->>EDB : GetEraByGregorianDate(year, month, day)
EDB-->>CHC : EraData?
CHC->>CHC : Compute era year from lunar year and era start
else ROC/PRC
CHC->>CHC : Map year to ROC or PRC
end
CHC-->>Caller : Components {year, month, day, dynasty, era, time}
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs:67-199](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L199)
- [ChineseHistoricalEraDatabase.cs:146-177](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L146-L177)

**Section sources**
- [ChineseHistoricalCalendar.cs:33-233](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33-L233)
- [ChineseHistoricalEraDatabase.cs:42-1143](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L42-L1143)

### Chinese Lunar Calendar
- Purpose: Traditional lunar calendar with leap month support for years 1900–2100.
- Components: year, month, day, isLeap, plus time components.
- Calculation method:
  - Uses a fixed data table encoding leap month and month lengths.
  - Converts Gregorian dates to Julian Day Number and then to lunar year/month/day.
  - Supports leap month detection and variable month lengths.
- Formatting: Adds an “L” prefix for leap months in the formatted string.
- Parsing: Accepts leap month notation (e.g., LMM) and optional time components.

```mermaid
flowchart TD
Start(["FromDateTime"]) --> JDN["Convert Gregorian to JDN"]
JDN --> Year["Iterate years to find lunar year"]
Year --> Leap["Detect leap month for year"]
Leap --> Month["Iterate months to find lunar month"]
Month --> Day["Compute day within month"]
Day --> Out(["Return components"])
```

**Diagram sources**
- [ChineseLunarCalendar.cs:102-156](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L102-L156)

**Section sources**
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)

### Registry and Integration
- Registry: CalendarBase.BuildCalendarRegistry registers all calendar implementations and returns a dictionary keyed by CalendarId.
- Timer integration: CalendarTimerResolvers provides resolvers for timer-related calendar operations.
- UI integration: CalendarComponent and TimerView integrate calendar descriptions and labels into the UI.

```mermaid
sequenceDiagram
participant App as "Application"
participant Reg as "CalendarBase.BuildCalendarRegistry"
participant GC as "GregorianCalendar"
participant CHC as "ChineseHistoricalCalendar"
participant CLC as "ChineseLunarCalendar"
App->>Reg : Build registry
Reg->>GC : new GregorianCalendar(...)
Reg->>CHC : new ChineseHistoricalCalendar(...)
Reg->>CLC : new ChineseLunarCalendar(...)
Reg-->>App : Dictionary<id, CalendarBase>
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [CalendarTimerResolvers.cs:24](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L24)
- [CalendarComponent.cs:18](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L18)
- [TimerView.cs:198](file://src/SiliconLife.App/Web/Views/TimerView.cs#L198)

## Dependency Analysis
- CalendarBase is the central abstraction consumed by all calendars.
- ChineseHistoricalCalendar depends on ChineseHistoricalEraDatabase for historical era resolution.
- GregorianCalendar and ChineseLunarCalendar depend on localization providers for component names and formatting.
- Registry ties all calendars together for runtime selection.
- UI and timer components consume the registry and calendars for display and scheduling.

```mermaid
graph LR
CB["CalendarBase.cs"] --> GC["GregorianCalendar.cs"]
CB --> CHC["ChineseHistoricalCalendar.cs"]
CB --> CLC["ChineseLunarCalendar.cs"]
CHC --> EDB["ChineseHistoricalEraDatabase.cs"]
CTR["CalendarTimerResolvers.cs"] --> CB
CC["CalendarComponent.cs"] --> CB
TV["TimerView.cs"] --> CTR
```

**Diagram sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:22](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22)
- [ChineseHistoricalCalendar.cs:33](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L33)
- [ChineseLunarCalendar.cs:22](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22)
- [ChineseHistoricalEraDatabase.cs:42](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs#L42)
- [CalendarTimerResolvers.cs:24](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs#L24)
- [CalendarComponent.cs:18](file://src/SiliconLife.App/Web/Component/CalendarComponent.cs#L18)
- [TimerView.cs:198](file://src/SiliconLife.App/Web/Views/TimerView.cs#L198)

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)

## Performance Considerations
- Registry construction: Instantiates all calendar implementations once; reuse the returned dictionary to avoid repeated allocations.
- Chinese Historical era lookup: Linear scan over era entries; era counts are bounded by historical coverage. For frequent lookups, consider caching by Gregorian date ranges.
- Chinese Lunar calculations: Fixed data table and iterative loops; suitable for typical UI usage. For bulk conversions, batch operations to reduce overhead.
- Localization: Avoid repeated localization provider lookups by passing a single provider instance to calendars.

## Troubleshooting Guide
- Unknown era or dynasty: ChineseHistoricalCalendar throws when an era is missing for historical dynasties; ensure the era database includes the requested dynasty/era pair.
- Date out of range: ChineseLunarCalendar supports years 1900–2100; dates outside this range are not handled by the fixed data table.
- Parsing failures: Gregorian and Chinese Lunar calendars expect specific formats; ensure input strings match documented patterns.
- Localization issues: If localized names are empty, verify the localization provider is correctly configured and language settings are valid.

**Section sources**
- [ChineseHistoricalCalendar.cs:152-163](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L152-L163)
- [ChineseLunarCalendar.cs:188-206](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L188-L206)

## Conclusion
The calendar subsystem provides a robust, extensible foundation for multiple calendar systems. Gregorian offers global compatibility, Chinese Historical enables historical and dynastic dating, and Chinese Lunar supports traditional lunar computations. The registry and localization infrastructure enable seamless integration into UI and timer workflows.

## Appendices

### Practical Examples and Patterns
- Instantiate a calendar:
  - Gregorian: Construct with a localization provider and use FromDateTime to convert a DateTime to components.
  - Chinese Historical: Construct with a localization provider; use FromDateTime for Gregorian-to-historical conversion; use ToGregorian for historical-to-Gregorian conversion.
  - Chinese Lunar: Construct with a localization provider; use FromDateTime for Gregorian-to-lunar conversion; use Format/Parse for display and input.
- Registry usage:
  - Call CalendarBase.BuildCalendarRegistry to obtain a dictionary of calendars keyed by CalendarId.
- Formatting and localization:
  - Use Format to produce standardized strings.
  - Use Localize to produce human-readable strings with localized names.
  - Use TryGetComponentValueLocalization for per-component localized values.

**Section sources**
- [CalendarBase.cs:83-126](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L126)
- [GregorianCalendar.cs:63-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L63-L131)
- [ChineseHistoricalCalendar.cs:67-131](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs#L67-L131)
- [ChineseLunarCalendar.cs:142-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L142-L220)
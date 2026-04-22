# Cultural Calendar System

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Default/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs)
- [PersianCalendar.cs](file://src/SiliconLife.Default/Calendar/PersianCalendar.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Default/Calendar/BuddhistCalendar.cs)
- [TibetanCalendar.cs](file://src/SiliconLife.Default/Calendar/TibetanCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Default/Calendar/JapaneseCalendar.cs)
- [JucheCalendar.cs](file://src/SiliconLife.Default/Calendar/JucheCalendar.cs)
- [ChulaSakaratCalendar.cs](file://src/SiliconLife.Default/Calendar/ChulaSakaratCalendar.cs)
- [VietnameseCalendar.cs](file://src/SiliconLife.Default/Calendar/VietnameseCalendar.cs)
- [CherokeeCalendar.cs](file://src/SiliconLife.Default/Calendar/CherokeeCalendar.cs)
- [IndianCalendar.cs](file://src/SiliconLife.Default/Calendar/IndianCalendar.cs)
- [RepublicOfChinaCalendar.cs](file://src/SiliconLife.Default/Calendar/RepublicOfChinaCalendar.cs)
- [DefaultLocalizationBase.cs](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs)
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
This document describes the comprehensive cultural calendar system that supports 32+ calendar implementations across major world traditions, regional systems, historical eras, and ethnic calendars. It explains the abstract calendar framework, conversion algorithms, leap year handling, month/day conversions, cultural observances, and the timer resolver pattern that integrates calendars with scheduling. Practical examples demonstrate calendar selection, date calculations, cultural event handling, and timezone considerations. The guide also covers interoperability, conversion utilities, and cultural sensitivity in date/time representations.

## Project Structure
The calendar system is implemented in the Default package with:
- An abstract base class defining the calendar contract
- A factory and resolver for integrating calendars into the timer subsystem
- Many concrete calendar implementations
- A localization base providing component labels and localized formatting

```mermaid
graph TB
subgraph "Calendar Abstraction"
CB["CalendarBase"]
end
subgraph "Concrete Calendars"
GC["GregorianCalendar"]
CLC["ChineseLunarCalendar"]
HC["HebrewCalendar"]
IC["IslamicCalendar"]
PC["PersianCalendar"]
BC["BuddhistCalendar"]
TC["TibetanCalendar"]
JC["JapaneseCalendar"]
JUC["JucheCalendar"]
CSC["ChulaSakaratCalendar"]
VC["VietnameseCalendar"]
CHC["CherokeeCalendar"]
INC["IndianCalendar"]
ROC["RepublicOfChinaCalendar"]
end
subgraph "Timer Integration"
CTR["CalendarTimerResolvers"]
end
subgraph "Localization"
DLoc["DefaultLocalizationBase"]
end
CB --> GC
CB --> CLC
CB --> HC
CB --> IC
CB --> PC
CB --> BC
CB --> TC
CB --> JC
CB --> JUC
CB --> CSC
CB --> VC
CB --> CHC
CB --> INC
CB --> ROC
GC --> DLoc
CLC --> DLoc
HC --> DLoc
IC --> DLoc
PC --> DLoc
BC --> DLoc
TC --> DLoc
JC --> DLoc
JUC --> DLoc
CSC --> DLoc
VC --> DLoc
CHC --> DLoc
INC --> DLoc
ROC --> DLoc
CTR --> CB
```

**Diagram sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)
- [PersianCalendar.cs:20-162](file://src/SiliconLife.Default/Calendar/PersianCalendar.cs#L20-L162)
- [BuddhistCalendar.cs:20-98](file://src/SiliconLife.Default/Calendar/BuddhistCalendar.cs#L20-L98)
- [TibetanCalendar.cs:20-131](file://src/SiliconLife.Default/Calendar/TibetanCalendar.cs#L20-L131)
- [JapaneseCalendar.cs:21-161](file://src/SiliconLife.Default/Calendar/JapaneseCalendar.cs#L21-L161)
- [JucheCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/JucheCalendar.cs#L20-L109)
- [ChulaSakaratCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/ChulaSakaratCalendar.cs#L20-L109)
- [VietnameseCalendar.cs:20-217](file://src/SiliconLife.Default/Calendar/VietnameseCalendar.cs#L20-L217)
- [CherokeeCalendar.cs:22-168](file://src/SiliconLife.Default/Calendar/CherokeeCalendar.cs#L22-L168)
- [IndianCalendar.cs:20-160](file://src/SiliconLife.Default/Calendar/IndianCalendar.cs#L20-L160)
- [RepublicOfChinaCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/RepublicOfChinaCalendar.cs#L20-L109)
- [DefaultLocalizationBase.cs:22-2521](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L2521)

**Section sources**
- [calendar-system.md:1-303](file://docs/en/calendar-system.md#L1-L303)

## Core Components
- CalendarBase: Defines the contract for calendar implementations, including component metadata, conversion from DateTime, localization, formatting, parsing, and localization of component values.
- Calendar implementations: Provide concrete algorithms for converting Gregorian dates to various calendar systems, handling leap years/months, and formatting localized strings.
- CalendarTimerResolvers: Bridges the timer subsystem with calendar logic by generating resolvers and converters that use CalendarBase instances generically, including special handling for an “interval” calendar.

Key capabilities:
- Component abstraction: Each calendar exposes a fixed set of component IDs (e.g., year, month, day, hour, minute, second) plus calendar-specific components (e.g., leap month, era).
- Localization: Calendar implementations rely on DefaultLocalizationBase to provide localized month names, day/year formats, and human-readable strings.
- Timer integration: Resolvers compute next occurrence times based on calendar-aware conditions and time-of-day thresholds.

**Section sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

## Architecture Overview
The calendar system is designed around a shared abstraction and a resolver pattern that decouples scheduling logic from calendar specifics.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Resolver as "CalendarTimerResolvers"
participant Registry as "Calendar Registry"
participant Cal as "CalendarBase"
participant Impl as "Concrete Calendar"
Client->>Resolver : CreateResolver(registryFactory)
Client->>Resolver : CreateConverter(registryFactory)
Client->>Resolver : CreatePendingChecker()
Client->>Resolver : Resolve(anchor, calendarId, conditions)
Resolver->>Registry : registryFactory()
Registry-->>Resolver : Dictionary<string, CalendarBase>
Resolver->>Resolver : Select calendar by calendarId
alt calendarId == "interval"
Resolver-->>Client : ResolveInterval(anchor, conditions)
else
Resolver->>Impl : FromDateTime(candidate)
Impl-->>Resolver : components
Resolver->>Resolver : MatchesDateConditions(components, conditions)
Resolver-->>Client : DateTime? (next occurrence)
end
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L177)
- [CalendarBase.cs:43-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L43-L75)

## Detailed Component Analysis

### CalendarBase: Abstract Contract
- Responsibilities:
  - Expose calendar identity and display name
  - Describe components with localized labels
  - Convert DateTime to calendar components
  - Localize individual component values
  - Format and parse human-readable representations
  - Localize full date strings
- Design:
  - Strong separation between conversion logic and presentation/localization
  - Extensible via concrete calendar classes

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
}
```

**Diagram sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)

**Section sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)

### Gregorian Calendar
- Components: year, month, day, hour, minute, second, weekday
- Conversion: Direct mapping from DateTime
- Localization: Uses DefaultLocalizationBase for month names, weekdays, and time formatting
- Formatting: yyyy-MM-dd HH:mm:ss with optional time components

```mermaid
classDiagram
class GregorianCalendar {
-DefaultLocalizationBase _localization
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(DateTime)
+bool TryGetComponentValueLocalization(string,int,out string)
+string Format(Dictionary~string,int~)
+Dictionary~string,int~ Parse(string)
+string Localize(Dictionary~string,int~)
}
GregorianCalendar --> DefaultLocalizationBase : "uses"
```

**Diagram sources**
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)
- [DefaultLocalizationBase.cs:22-2521](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L2521)

**Section sources**
- [GregorianCalendar.cs:20-129](file://src/SiliconLife.Default/Calendar/GregorianCalendar.cs#L20-L129)

### Chinese Lunar Calendar
- Algorithm:
  - Uses a fixed lunar data table for years 1900–2100
  - Computes leap month presence and days per month
  - Converts Gregorian to Julian Day Number, then to lunar year/month/day
- Leap handling: Supports leap month; formats include L prefix for leap month
- Localization: Provides lunar month/day names and time formatting

```mermaid
flowchart TD
Start(["Gregorian -> JDN"]) --> Compute["Compute lunar year/month/day<br/>with leap month detection"]
Compute --> Format["Format components<br/>with leap marker if needed"]
Format --> End(["Return components"])
```

**Diagram sources**
- [ChineseLunarCalendar.cs:140-154](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L140-L154)

**Section sources**
- [ChineseLunarCalendar.cs:20-218](file://src/SiliconLife.Default/Calendar/ChineseLunarCalendar.cs#L20-L218)

### Hebrew Calendar
- Algorithm:
  - Uses elapsed months and intercalation cycles to compute elapsed days
  - Handles leap years and variable month lengths
  - Converts via JDN with epoch at 347998
- Localization: Provides Hebrew year formatting, month names, and time formatting

```mermaid
flowchart TD
Start(["Gregorian -> JDN"]) --> ToJdn["ToJdn(year, month, day)"]
ToJdn --> FromJdn["FromJdn(jdn)"]
FromJdn --> End(["Return components"])
```

**Diagram sources**
- [HebrewCalendar.cs:97-115](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L97-L115)

**Section sources**
- [HebrewCalendar.cs:20-191](file://src/SiliconLife.Default/Calendar/HebrewCalendar.cs#L20-L191)

### Islamic Calendar (Hijri)
- Algorithm:
  - Tabular arithmetic using a fixed epoch
  - Computes year/month/day from JDN
- Localization: Provides Islamic year formatting, month names, and time formatting

```mermaid
flowchart TD
Start(["Gregorian -> JDN"]) --> ToJdn["ToJdn(year, month, day)"]
ToJdn --> FromJdn["FromJdn(jdn)"]
FromJdn --> End(["Return components"])
```

**Diagram sources**
- [IslamicCalendar.cs:48-60](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L48-L60)

**Section sources**
- [IslamicCalendar.cs:20-136](file://src/SiliconLife.Default/Calendar/IslamicCalendar.cs#L20-L136)

### Persian (Solar Hijri) Calendar
- Algorithm:
  - Leap year detection by modulo rules
  - Computes days per month and cumulative days
  - Converts via JDN with epoch at 1948277
- Localization: Provides Persian year formatting, month names, and time formatting

```mermaid
flowchart TD
Start(["Gregorian -> JDN"]) --> ToJdn["ToJdn(year, month, day)"]
ToJdn --> FromJdn["FromJdn(jdn)"]
FromJdn --> End(["Return components"])
```

**Diagram sources**
- [PersianCalendar.cs:69-86](file://src/SiliconLife.Default/Calendar/PersianCalendar.cs#L69-L86)

**Section sources**
- [PersianCalendar.cs:20-162](file://src/SiliconLife.Default/Calendar/PersianCalendar.cs#L20-L162)

### Buddhist Calendar
- Algorithm:
  - Simple offset: Buddhist year = Gregorian year + 543
  - No leap month support
- Localization: Provides Buddhist year formatting, month names, and time formatting

**Section sources**
- [BuddhistCalendar.cs:20-98](file://src/SiliconLife.Default/Calendar/BuddhistCalendar.cs#L20-L98)

### Tibetan Calendar
- Algorithm:
  - Simplified approximation using average days per year/month
  - Converts via JDN with epoch at 1676438
- Localization: Provides Tibetan year/month/day formatting and time formatting

**Section sources**
- [TibetanCalendar.cs:20-131](file://src/SiliconLife.Default/Calendar/TibetanCalendar.cs#L20-L131)

### Japanese Calendar (Nengo)
- Algorithm:
  - Era-based conversion with predefined eras
  - Determines era by date range and computes era year
- Localization: Provides era names, Japanese year formatting, Gregorian month names, and time formatting

```mermaid
flowchart TD
Start(["FindEra(gregYear, month, day)"]) --> EraFound{"Era found?"}
EraFound --> |Yes| Compute["eraYear = gregYear - startYear + 1"]
EraFound --> |No| Fallback["eraYear = gregYear"]
Compute --> End(["Return components"])
Fallback --> End
```

**Diagram sources**
- [JapaneseCalendar.cs:60-99](file://src/SiliconLife.Default/Calendar/JapaneseCalendar.cs#L60-L99)

**Section sources**
- [JapaneseCalendar.cs:21-161](file://src/SiliconLife.Default/Calendar/JapaneseCalendar.cs#L21-L161)

### Juche Calendar
- Algorithm:
  - Offset-based: Juche year = Gregorian year - 1911
- Localization: Provides Juche year formatting, month names, and time formatting

**Section sources**
- [JucheCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/JucheCalendar.cs#L20-L109)

### Chula Sakarat Calendar
- Algorithm:
  - Offset-based: CS year = Gregorian year - 638
- Localization: Provides Chula Sakarat year formatting, month names, and time formatting

**Section sources**
- [ChulaSakaratCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/ChulaSakaratCalendar.cs#L20-L109)

### Vietnamese Calendar
- Algorithm:
  - Identical lunar calculation to Chinese Lunar
  - Adds Vietnamese zodiac component (12 animals)
- Localization: Provides Vietnamese lunar month names, zodiac names, and time formatting

**Section sources**
- [VietnameseCalendar.cs:20-217](file://src/SiliconLife.Default/Calendar/VietnameseCalendar.cs#L20-L217)

### Cherokee Calendar
- Algorithm:
  - 13-month structure with 28-day months and a 29/30-day 13th month
  - Leap year follows Gregorian rules
- Localization: Provides Cherokee month/year/day formatting and time formatting

**Section sources**
- [CherokeeCalendar.cs:22-168](file://src/SiliconLife.Default/Calendar/CherokeeCalendar.cs#L22-L168)

### Indian (Saka) Calendar
- Algorithm:
  - Epoch at JDN 1749995 (March 22, 79 CE)
  - Leap year aligns with Gregorian leap year
  - Computes New Year and day-of-year offsets
- Localization: Provides Indian year formatting, month names, and time formatting

**Section sources**
- [IndianCalendar.cs:20-160](file://src/SiliconLife.Default/Calendar/IndianCalendar.cs#L20-L160)

### Republic of China (ROC) Calendar
- Algorithm:
  - Offset-based: ROC year = Gregorian year - 1911
- Localization: Provides ROC year formatting, month names, and time formatting

**Section sources**
- [RepublicOfChinaCalendar.cs:20-109](file://src/SiliconLife.Default/Calendar/RepublicOfChinaCalendar.cs#L20-L109)

### Timer Resolver Pattern
- Resolver creation:
  - CreateResolver(registryFactory): Builds a resolver that selects a calendar by ID and resolves next occurrence
  - CreateConverter(registryFactory): Converts DateTime to calendar components
  - CreatePendingChecker(): Standard pending timer check logic
- Resolution logic:
  - Special-case “interval” calendar computes next occurrence directly from time-span conditions
  - For real calendars, performs day-by-day search until conditions match
  - Supports time-only conditions (e.g., trigger at a specific time of day)

```mermaid
flowchart TD
Start(["Resolve(anchor, calendarId, conditions)"]) --> CheckInterval{"calendarId == 'interval'?"}
CheckInterval --> |Yes| Interval["ResolveInterval(anchor, conditions)"]
CheckInterval --> |No| Load["Load registry via factory"]
Load --> Lookup{"calendarId in registry?"}
Lookup --> |No| Null["Return null"]
Lookup --> |Yes| Iterate["Iterate days from anchor"]
Iterate --> Match{"Matches date conditions?"}
Match --> |Yes| TimeOfDay["Attach time-of-day to matched date"]
Match --> |No| NextDay["Advance to next day"]
NextDay --> Limit{"Within reasonable limit?"}
Limit --> |Yes| Iterate
Limit --> |No| Null
TimeOfDay --> End(["Return DateTime"])
Interval --> End
Null --> End
```

**Diagram sources**
- [CalendarTimerResolvers.cs:39-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L39-L177)

**Section sources**
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

## Dependency Analysis
- CalendarBase is the central abstraction; all calendars depend on it.
- Calendar implementations depend on DefaultLocalizationBase for labels and localized formatting.
- CalendarTimerResolvers depends on CalendarBase and uses a registry of calendars to resolve occurrences and convert dates.
- LocalizationBase is extended by DefaultLocalizationBase to provide calendar-specific localization methods.

```mermaid
graph LR
CB["CalendarBase"] --> GC["GregorianCalendar"]
CB --> CLC["ChineseLunarCalendar"]
CB --> HC["HebrewCalendar"]
CB --> IC["IslamicCalendar"]
CB --> PC["PersianCalendar"]
CB --> BC["BuddhistCalendar"]
CB --> TC["TibetanCalendar"]
CB --> JC["JapaneseCalendar"]
CB --> JUC["JucheCalendar"]
CB --> CSC["ChulaSakaratCalendar"]
CB --> VC["VietnameseCalendar"]
CB --> CHC["CherokeeCalendar"]
CB --> INC["IndianCalendar"]
CB --> ROC["RepublicOfChinaCalendar"]
GC --> DLoc["DefaultLocalizationBase"]
CLC --> DLoc
HC --> DLoc
IC --> DLoc
PC --> DLoc
BC --> DLoc
TC --> DLoc
JC --> DLoc
JUC --> DLoc
CSC --> DLoc
VC --> DLoc
CHC --> DLoc
INC --> DLoc
ROC --> DLoc
CTR["CalendarTimerResolvers"] --> CB
```

**Diagram sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [DefaultLocalizationBase.cs:22-2521](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L2521)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

**Section sources**
- [CalendarBase.cs:20-75](file://src/SiliconLife.Default/Calendar/CalendarBase.cs#L20-L75)
- [DefaultLocalizationBase.cs:22-2521](file://src/SiliconLife.Default/Localization/DefaultLocalizationBase.cs#L22-L2521)
- [CalendarTimerResolvers.cs:25-177](file://src/SiliconLife.Default/Calendar/CalendarTimerResolvers.cs#L25-L177)

## Performance Considerations
- Calendar implementations:
  - Gregorian, Buddhist, Juche, Chula Sakarat, Juche, ROC, Indian, and others use constant-time conversions (direct mapping or offset arithmetic).
  - Chinese Lunar, Hebrew, Islamic, Persian, Tibetan, Vietnamese, and Cherokee require iterative or lookup-based computations; ensure date ranges are bounded to avoid excessive iterations.
- Timer resolution:
  - The resolver iterates up to a bounded number of days to find the next occurrence; keep condition sets minimal and specific to reduce search time.
- Localization:
  - Formatting and localization calls are lightweight; caching localized strings at higher layers can reduce repeated formatting costs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Wrong calendar selected:
  - Verify calendarId matches the intended calendar (e.g., “gregorian”, “chinese_lunar”, “hebrew”, “islamic”, “persian”, “japanese”, “tibetan”, “juche”, “roc”, “indian”, “chula_sakarat”, “vietnamese”, “cherokee”).
- Invalid date in target calendar:
  - Some calendars have leap months or different month lengths; confirm the date exists in the target calendar.
- Historical accuracy:
  - For historical dates, note that calendar reforms and epochs vary by region; consult the calendar’s epoch and rules.
- Timezone considerations:
  - Conversions may differ across timezones; anchor the DateTime appropriately for the intended timezone.
- Timer not triggering:
  - Ensure conditions specify valid component IDs and values; time-only conditions are supported; for complex conditions, verify the resolver’s matching logic.

**Section sources**
- [calendar-system.md:272-294](file://docs/en/calendar-system.md#L272-L294)

## Conclusion
The cultural calendar system provides a robust, extensible foundation for multi-calendar support. Its abstract base, concrete implementations, and timer resolver pattern enable accurate conversions, localized formatting, and scheduler integration across diverse cultural and historical contexts. By following best practices—explicitly specifying calendars, validating dates, and accounting for timezones—the system supports reliable, culturally sensitive date/time handling.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Basic conversion:
  - Convert a Gregorian date to Chinese Lunar using the Calendar Tool with action “convert”, specifying fromCalendar and toCalendar.
  - Response includes year, month, day, leapMonth flag, and formatted result.

- Multiple calendar query:
  - Use action “query_all” to return the same date in all 32 calendar systems.

- Calendar selection:
  - Choose calendars by their IDs (e.g., “gregorian”, “chinese_lunar”, “hebrew”, “islamic”, “persian”, “japanese”, “tibetan”, “juche”, “roc”, “indian”, “chula_sakarat”, “vietnamese”, “cherokee”).

- Date calculations:
  - Use FromDateTime to convert a DateTime to calendar components.
  - Use Parse to parse a formatted string back into components.

- Cultural event handling:
  - Schedule events using timer conditions that match calendar components (e.g., specific month/day or era/year).
  - Use Localize to present human-readable strings.

- Timezone considerations:
  - Anchor DateTime in the desired timezone; conversions may vary across timezones.

**Section sources**
- [calendar-system.md:61-95](file://docs/en/calendar-system.md#L61-L95)
- [calendar-system.md:202-234](file://docs/en/calendar-system.md#L202-L234)
- [calendar-system.md:260-269](file://docs/en/calendar-system.md#L260-L269)
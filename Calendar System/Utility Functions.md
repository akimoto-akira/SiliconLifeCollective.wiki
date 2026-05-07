# Utility Functions

<cite>
**Referenced Files in This Document**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [ChineseLunarCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs)
- [JapaneseCalendar.cs](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs)
- [HebrewCalendar.cs](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [IncompleteDateJsonConverter.cs](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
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
This document explains the utility functions and helper classes that power the calendar system. It focuses on:
- CalendarTool: a tool that performs calendar operations, date arithmetic, and cross-calendar conversions.
- CalendarBase and concrete calendars: the extensible calendar framework.
- IncompleteDate: a flexible date/time model for ranges and partial specifications.
- JSON serialization support for IncompleteDate.
- ToolManager integration and error handling patterns.

## Project Structure
The calendar utilities are organized across three layers:
- Common calendar abstractions and implementations live under SiliconLife.Common/Calendar.
- The CalendarTool utility resides under SiliconLife.Common/Tools.
- The IncompleteDate model and its JSON converter reside under SiliconLife.Core/Time and SiliconLife.Default/Storage respectively.
- ToolManager and related tool infrastructure live under SiliconLife.Core/Tools.

```mermaid
graph TB
subgraph "Common"
CB["CalendarBase.cs"]
GC["GregorianCalendar.cs"]
CLC["ChineseLunarCalendar.cs"]
JC["JapaneseCalendar.cs"]
HC["HebrewCalendar.cs"]
CT["CalendarTool.cs"]
end
subgraph "Core"
ID["IncompleteDate.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TR["ToolResult.cs"]
end
subgraph "Default"
IDC["IncompleteDateJsonConverter.cs"]
end
CT --> CB
GC --> CB
CLC --> CB
JC --> CB
HC --> CB
TM --> TD
TM --> TR
IDC --> ID
```

**Diagram sources**
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

**Section sources**
- [CalendarTool.cs:1-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L1-L357)
- [CalendarBase.cs:1-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L141)
- [ToolManager.cs:1-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L430)

## Core Components
- CalendarTool: orchestrates calendar operations (now, format, add_days, diff, list_calendars, get_components, get_now_components, convert) and delegates to CalendarBase-derived calendars.
- CalendarBase: abstract interface for calendar systems, exposing component definitions, conversion to/from DateTime, localization, and parsing/formatting.
- Concrete calendars: Gregorian, Chinese Lunar, Japanese (era), and Hebrew calendars demonstrate diverse calendar mechanics.
- IncompleteDate: a readonly struct representing partial date/time ranges with validation and expansion capabilities.
- IncompleteDateJsonConverter: JSON converter enabling serialization/deserialization of IncompleteDate.
- ToolManager: manages tool registration, discovery, execution, and logging; integrates CalendarTool into the tool ecosystem.
- ToolDefinition and ToolResult: metadata and result containers for tool orchestration.

**Section sources**
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

## Architecture Overview
The calendar system is built around a pluggable calendar abstraction. CalendarTool selects a calendar by ID and executes actions against it. ToolManager discovers and executes tools, converting parameters and recording outcomes.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant CT as "CalendarTool"
participant REG as "Calendar Registry"
participant CAL as "CalendarBase"
Caller->>TM : ExecuteTool("calendar", params)
TM->>CT : Execute(callerId, params)
CT->>REG : BuildCalendarRegistry()
REG-->>CT : {id -> CalendarBase}
CT->>CAL : Resolve calendar by ID
alt action == "convert"
CT->>CAL : Parse(date) -> components
CAL-->>CT : components
CT->>CAL : Format(components) -> ISO
CAL-->>CT : ISO
CT->>CAL : FromDateTime(ISO)
CAL-->>CT : dst components
else action == "now"/"format"/"add_days"/"diff"
CT->>CAL : FromDateTime(DateTime)
CAL-->>CT : components
CT->>CAL : Localize(components)/Format(components)
CAL-->>CT : strings
end
CT-->>TM : ToolResult
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [CalendarTool.cs:94-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L133)
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)

## Detailed Component Analysis

### CalendarTool
CalendarTool exposes a unified interface for calendar operations:
- Actions: now, format, add_days, diff, list_calendars, get_components, get_now_components, convert.
- Parameter schema enumerates supported calendars and validates inputs.
- Execution resolves a calendar by ID, then dispatches to action handlers.
- Date parsing prioritizes native calendar parsing, falling back to standard ISO/common formats.

```mermaid
flowchart TD
Start(["Execute(parameters)"]) --> CheckAction["Read 'action'"]
CheckAction --> |list_calendars| List["Build registry and list calendars"]
CheckAction --> |convert| Convert["Resolve calendar1, calendar2<br/>Parse date via calendar1.Parse()<br/>Format to ISO<br/>FromDateTime for both calendars"]
CheckAction --> |now/format/add_days/diff/get_components/get_now_components| Resolve["Resolve calendar by 'calendar' (default 'gregorian')"]
Resolve --> Dispatch{"Dispatch by action"}
Dispatch --> Now["FromDateTime(now) -> Localize/Format"]
Dispatch --> Format["Parse(date) -> FromDateTime -> Localize/Format"]
Dispatch --> AddDays["Parse(date) -> Add/Subtract days -> Localize/Format"]
Dispatch --> Diff["Parse(date), Parse(date2) -> Timespan -> Days"]
Dispatch --> GetComponents["GetComponents()"]
Dispatch --> GetNowComponents["FromDateTime(now) -> Localize per component"]
List --> Done(["Return ToolResult"])
Convert --> Done
Now --> Done
Format --> Done
AddDays --> Done
Diff --> Done
GetComponents --> Done
GetNowComponents --> Done
```

**Diagram sources**
- [CalendarTool.cs:94-355](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L355)

**Section sources**
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)

### CalendarBase and Concrete Calendars
CalendarBase defines the contract for calendar systems:
- Component definitions and localization.
- Conversion to/from DateTime and parsing/formatting.
- Registry building and localization retrieval.

Concrete calendars illustrate different approaches:
- GregorianCalendar: straightforward mapping to Gregorian components.
- ChineseLunarCalendar: epoch-based conversion with leap month handling.
- JapaneseCalendar: era-based mapping with era boundaries.
- HebrewCalendar: lunisolar algorithm with elapsed days computation.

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
class ChineseLunarCalendar
class JapaneseCalendar
class HebrewCalendar
GregorianCalendar --|> CalendarBase
ChineseLunarCalendar --|> CalendarBase
JapaneseCalendar --|> CalendarBase
HebrewCalendar --|> CalendarBase
```

**Diagram sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)

**Section sources**
- [CalendarBase.cs:23-141](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L23-L141)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)

### IncompleteDate
IncompleteDate models a date/time with optional components. It supports:
- Validation of component ranges.
- Matching a concrete DateTime against the partial specification.
- Computing inclusive start/end ranges with fallback month behavior.
- Comparisons treating unspecified components as minimum values.
- Expansion to finer granularity (year → month → day → hour → minute → second).
- Human-friendly ToString formatting.

```mermaid
classDiagram
class IncompleteDate {
+int Year
+int? Month
+int? Day
+int? Hour
+int? Minute
+int? Second
+bool Matches(dateTime) bool
+(DateTime Start, DateTime End) GetRange(refMonth=1)
+int CompareTo(other) int
+int CompareTo(dateTime) int
+bool Equals(other) bool
+int GetHashCode() int
+string ToString() string
+IncompleteDate[] Expand(expandToSecond=false)
}
```

**Diagram sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

**Section sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

### JSON Serialization for IncompleteDate
The converter enables seamless serialization/deserialization of IncompleteDate instances, handling nullable components and numeric values.

```mermaid
flowchart TD
Start(["Deserialize JSON"]) --> ExpectObj["Expect StartObject"]
ExpectObj --> LoopProps["Read property name/value"]
LoopProps --> Switch{"Property name?"}
Switch --> |Year| SetYear["Set Year"]
Switch --> |Month| SetMonth["Set Month (nullable)"]
Switch --> |Day| SetDay["Set Day (nullable)"]
Switch --> |Hour| SetHour["Set Hour (nullable)"]
Switch --> |Minute| SetMinute["Set Minute (nullable)"]
Switch --> |Second| SetSecond["Set Second (nullable)"]
SetYear --> Next["Next property"]
SetMonth --> Next
SetDay --> Next
SetHour --> Next
SetMinute --> Next
SetSecond --> Next
Next --> LoopProps
LoopProps --> |EndObject| Build["Construct IncompleteDate"]
Build --> End(["Return instance"])
```

**Diagram sources**
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

**Section sources**
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

### ToolManager Integration
ToolManager scans assemblies for ITool implementations, registers them, and executes them with parameter conversion and logging. CalendarTool is discovered automatically and made available to callers.

```mermaid
sequenceDiagram
participant Host as "Host"
participant TM as "ToolManager"
participant Asm as "Assembly"
participant CT as "CalendarTool"
Host->>TM : ScanAssembly(Asm)
TM->>Asm : Enumerate types
Asm-->>TM : Types implementing ITool
TM->>CT : Activator.CreateInstance()
TM->>TM : RegisterTool(CT)
Host->>TM : ExecuteTool("calendar", params)
TM->>CT : Execute(...)
CT-->>TM : ToolResult
TM-->>Host : ToolResult
```

**Diagram sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

**Section sources**
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

## Dependency Analysis
- CalendarTool depends on CalendarBase and concrete calendars to perform operations.
- CalendarBase depends on localization for component labels and localized values.
- IncompleteDate is independent but integrates with JSON converters for persistence.
- ToolManager depends on reflection to discover tools and on ToolDefinition/ToolResult for orchestration.

```mermaid
graph LR
CT["CalendarTool"] --> CB["CalendarBase"]
CB --> GC["GregorianCalendar"]
CB --> CLC["ChineseLunarCalendar"]
CB --> JC["JapaneseCalendar"]
CB --> HC["HebrewCalendar"]
TM["ToolManager"] --> CT
TM --> TD["ToolDefinition"]
TM --> TR["ToolResult"]
IDC["IncompleteDateJsonConverter"] --> ID["IncompleteDate"]
```

**Diagram sources**
- [CalendarTool.cs:106-116](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L106-L116)
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)
- [GregorianCalendar.cs:22-131](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs#L22-L131)
- [ChineseLunarCalendar.cs:22-220](file://src/SiliconLife.Common/Calendar/ChineseLunarCalendar.cs#L22-L220)
- [JapaneseCalendar.cs:23-163](file://src/SiliconLife.Common/Calendar/JapaneseCalendar.cs#L23-L163)
- [HebrewCalendar.cs:22-193](file://src/SiliconLife.Common/Calendar/HebrewCalendar.cs#L22-L193)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [IncompleteDateJsonConverter.cs:24-102](file://src/SiliconLife.Default/Storage/IncompleteDateJsonConverter.cs#L24-L102)

**Section sources**
- [CalendarTool.cs:106-116](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L106-L116)
- [CalendarBase.cs:83-123](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L83-L123)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

## Performance Considerations
- CalendarTool’s GetDateParameter attempts native calendar parsing first, then falls back to standard parsing. Keep native parsing efficient and avoid repeated conversions.
- CalendarBase.BuildCalendarRegistry constructs a dictionary of calendars; cache or reuse registries when invoking multiple operations.
- IncompleteDate.Expand generates arrays of possibilities. Limit recursion depth and consider streaming or batching for large expansions.
- ToolManager.ConvertParameters handles JsonElement-to-native conversions; avoid unnecessary conversions by passing strongly typed parameters when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unknown calendar ID: Ensure the calendar ID exists in the registry built by CalendarBase.BuildCalendarRegistry or CalendarTool.BuildCalendarRegistry.
- Parsing failures: Native parsing may fail for malformed inputs. CalendarTool.GetDateParameter falls back to standard formats; verify input format or supply a recognized native format string.
- Missing parameters: Actions like add_days require a days integer; diff requires both date and date2; convert requires calendar, calendar2, and date.
- Tool execution errors: ToolManager wraps exceptions and records failures to memory. Inspect logs for detailed messages.

**Section sources**
- [CalendarTool.cs:96-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L96-L133)
- [CalendarTool.cs:228-231](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L228-L231)
- [CalendarTool.cs:246-247](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L246-L247)
- [CalendarTool.cs:295-304](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L295-L304)
- [ToolManager.cs:273-281](file://src/SiliconLife.Core/Tools/ToolManager.cs#L273-L281)

## Conclusion
The calendar utilities provide a robust, extensible foundation for multi-calendar operations and flexible date modeling. CalendarTool centralizes common tasks, while CalendarBase and concrete calendars encapsulate diverse calendar mechanics. IncompleteDate enables expressive partial-date semantics with JSON support. ToolManager integrates these utilities into a cohesive tooling framework, ensuring discoverability, validation, and reliable execution.
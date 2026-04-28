# Calendar System

<cite>
**Referenced Files in This Document**
- [CalendarBase.cs](file://src/SiliconLife.Common/Calendar/CalendarBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [ChineseHistoricalZhHK.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhHK.cs)
- [ChineseHistoricalCsCZ.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalCsCZ.cs)
- [ChineseHistoricalDeDE.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs)
- [ChineseHistoricalEsES.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEsES.cs)
- [ChineseHistoricalJaJP.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalJaJP.cs)
- [ChineseHistoricalKoKR.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalKoKR.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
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
This document describes the calendar system that powers multiple cultural calendars and time-based scheduling within the platform. It covers the calendar abstraction layer, historical calendar implementations, timer resolver mechanisms, and integrations with cultural calendars such as Chinese Historical, Buddhist, Islamic, and Western calendars. It also documents the timer system for scheduling silicon being activities, recurring events, and time-based triggers, along with practical examples for configuration, event scheduling, and cultural calendar selection. Finally, it addresses timezone handling, calendar synchronization, and internationalization considerations for global deployments.

## Project Structure
The calendar system spans two assemblies:
- SiliconLife.Common: Defines the calendar abstraction and concrete calendar implementations.
- SiliconLife.Default: Provides UI, tools, and controllers for interacting with timers and calendars, plus storage for persisted time data.

Key areas:
- Calendar abstraction and resolvers in SiliconLife.Common
- Cultural calendar implementations (Chinese Historical, Buddhist, Islamic, Gregorian)
- Timer system and tool/controller bindings in SiliconLife.Default
- Time persistence and incomplete date support

```mermaid
graph TB
subgraph "SiliconLife.Common"
CB["CalendarBase.cs"]
CTR["CalendarTimerResolvers.cs"]
CHC["ChineseHistoricalCalendar.cs"]
BCE["ChineseHistoricalEraDatabase.cs"]
CHLB["ChineseHistoricalLocalizationBase.cs"]
CHEN["ChineseHistoricalEnUS.cs"]
CHZH["ChineseHistoricalZhCN.cs"]
CHHK["ChineseHistoricalZhHK.cs"]
BUD["BuddhistCalendar.cs"]
ISL["IslamicCalendar.cs"]
GREG["GregorianCalendar.cs"]
end
subgraph "SiliconLife.Default"
TS["TimerSystem.cs"]
TT["TimerTool.cs"]
TC["TimerController.cs"]
TVM["TimerViewModel.cs"]
TEM["TimerExecutionViewModel.cs"]
PTS["ProjectTaskSystem.cs"]
WNS["WorkNoteSystem.cs"]
FSTS["FileSystemTimeStorage.cs"]
end
CB --> CHC
CB --> BUD
CB --> ISL
CB --> GREG
CHC --> BCE
CHC --> CHLB
CHLB --> CHEN
CHLB --> CHZH
CHLB --> CHHK
CTR --> TS
TS --> TT
TT --> TC
TC --> TVM
TC --> TEM
TS --> PTS
TS --> WNS
TS --> FSTS
```

**Diagram sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [ChineseHistoricalZhHK.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhHK.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)

**Section sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [ChineseHistoricalZhHK.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhHK.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)

## Core Components
- CalendarBase: Defines the abstract interface for calendar systems, including component extraction, localization, parsing/formatting, and component value localization.
- Calendar implementations: Concrete calendars such as Chinese Historical, Buddhist, Islamic, and Gregorian expose their own component sets and conversion logic.
- TimerSystem: Central scheduler for silicon being activities, recurring events, and time-based triggers, integrating with calendar resolvers.
- TimerTool and TimerController: Provide API endpoints and UI models for timer creation, updates, and execution history.
- Storage: FileSystemTimeStorage persists time-related data, complemented by IncompleteDate for partial dates.

Key capabilities:
- Multi-calendar support via a unified CalendarBase interface
- Localized component rendering and parsing
- Timer-driven scheduling with recurring patterns
- Integration with project tasks and work notes

**Section sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)

## Architecture Overview
The calendar system is layered:
- Abstraction: CalendarBase defines the contract for calendar operations.
- Implementations: Specific calendars implement component extraction and localization.
- Resolvers: CalendarTimerResolvers translate calendar-aware schedules into actionable timer ticks.
- Scheduler: TimerSystem manages timers, executes triggers, and integrates with project/task/work note systems.
- Persistence: FileSystemTimeStorage stores time data; IncompleteDate supports partial dates.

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
}
class ChineseHistoricalCalendar
class BuddhistCalendar
class IslamicCalendar
class GregorianCalendar
CalendarBase <|-- ChineseHistoricalCalendar
CalendarBase <|-- BuddhistCalendar
CalendarBase <|-- IslamicCalendar
CalendarBase <|-- GregorianCalendar
```

**Diagram sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)

## Detailed Component Analysis

### Calendar Abstraction Layer
CalendarBase defines:
- Identity: CalendarId and CalendarName
- Components: A dictionary of component IDs mapped to localized names
- Conversion: FromDateTime converts DateTime to component values
- Localization: TryGetComponentValueLocalization resolves localized component values
- Formatting/Parsing: Format and Parse enable human-readable and structured representations
- Localize: Aggregates localized component values into a readable string

Practical implications:
- Enables uniform handling of diverse calendar systems
- Supports internationalization through component localization
- Allows parsing/persistence of calendar dates in a normalized form

**Section sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)

### Chinese Historical Calendar Implementation
The Chinese Historical calendar is implemented as:
- ChineseHistoricalCalendar: Core implementation with component extraction and era mapping
- ChineseHistoricalEraDatabase: Era database backing historical periods
- ChineseHistoricalLocalizationBase: Base for localized era names and components
- Regional localizations: ChineseHistoricalEnUS, ChineseHistoricalZhCN, ChineseHistoricalZhHK, and others for additional locales

Features:
- Era-based year numbering
- Component localization per region
- Historical era lookup and validation

```mermaid
classDiagram
class ChineseHistoricalCalendar {
+string CalendarId
+string CalendarName
+Dictionary~string,string~ GetComponents()
+Dictionary~string,int~ FromDateTime(dateTime)
+bool TryGetComponentValueLocalization(componentId, componentValue, out result)
+string Format(components)
+Dictionary~string,int~ Parse(value)
+string Localize(components)
}
class ChineseHistoricalEraDatabase {
+GetEraInfo(year) EraInfo
}
class ChineseHistoricalLocalizationBase {
+GetLocalizedEraName(eraId) string
}
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase : "uses"
ChineseHistoricalCalendar --> ChineseHistoricalLocalizationBase : "localizes"
```

**Diagram sources**
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)

**Section sources**
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [ChineseHistoricalEnUS.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEnUS.cs)
- [ChineseHistoricalZhCN.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhCN.cs)
- [ChineseHistoricalZhHK.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalZhHK.cs)
- [ChineseHistoricalCsCZ.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalCsCZ.cs)
- [ChineseHistoricalDeDE.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalDeDE.cs)
- [ChineseHistoricalEsES.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEsES.cs)
- [ChineseHistoricalJaJP.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalJaJP.cs)
- [ChineseHistoricalKoKR.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalKoKR.cs)

### Other Cultural Calendars
- BuddhistCalendar: Implements Buddhist-era calculations and components.
- IslamicCalendar: Supports Hijri-based cycles and months.
- GregorianCalendar: Standard Western calendar for baseline scheduling.

These calendars follow the same CalendarBase contract, enabling consistent integration with the timer system and UI.

**Section sources**
- [BuddhistCalendar.cs](file://src/SiliconLife.Common/Calendar/BuddhistCalendar.cs)
- [IslamicCalendar.cs](file://src/SiliconLife.Common/Calendar/IslamicCalendar.cs)
- [GregorianCalendar.cs](file://src/SiliconLife.Common/Calendar/GregorianCalendar.cs)

### Timer Resolver Mechanisms
CalendarTimerResolvers bridge calendar-aware schedules to actionable timer ticks. The mechanism:
- Interprets calendar-specific component values (e.g., era, year, month, day)
- Converts them into absolute DateTime targets
- Registers timer callbacks to trigger at those moments
- Handles recurring patterns by recalculating next occurrence after each trigger

```mermaid
sequenceDiagram
participant User as "User"
participant TimerTool as "TimerTool"
participant TimerSystem as "TimerSystem"
participant Resolver as "CalendarTimerResolvers"
participant Calendar as "CalendarBase"
participant Callback as "Timer Callback"
User->>TimerTool : "Create timer with calendar schedule"
TimerTool->>TimerSystem : "Schedule(calendarSpec)"
TimerSystem->>Resolver : "Resolve calendarSpec -> DateTime target"
Resolver->>Calendar : "FromDateTime / Parse / Components"
Calendar-->>Resolver : "Component values"
Resolver-->>TimerSystem : "Resolved DateTime"
TimerSystem->>TimerSystem : "Register callback"
TimerSystem-->>Callback : "Trigger at DateTime"
Callback-->>TimerSystem : "Complete"
TimerSystem->>Resolver : "Recompute next occurrence"
```

**Diagram sources**
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)

**Section sources**
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)

### Timer System for Scheduling
TimerSystem orchestrates:
- Creating and updating timers with calendar-aware schedules
- Managing recurring timers and next-run computations
- Integrating with project task system and work note system for context-aware scheduling
- Persisting timer execution history via storage

```mermaid
flowchart TD
Start(["Timer Creation"]) --> Validate["Validate Calendar Spec"]
Validate --> Resolve["Resolve Target DateTime"]
Resolve --> Register["Register Timer Callback"]
Register --> Wait["Wait Until Trigger"]
Wait --> Trigger["Execute Callback"]
Trigger --> Complete{"Completed?"}
Complete --> |Yes| Persist["Persist Execution Record"]
Persist --> Recur{"Recurring?"}
Recur --> |Yes| NextRun["Compute Next Run"]
NextRun --> Register
Recur --> |No| End(["End"])
Complete --> |No| End
```

**Diagram sources**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)

**Section sources**
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)

### Relationship to Project Management, Work Notes, and Silicon Being Routines
- ProjectTaskSystem: Timers can schedule project tasks, aligning calendar events with project milestones.
- WorkNoteSystem: Timer executions can trigger work note entries, capturing outcomes and logs.
- SiliconBeing routines: Timers drive routine actions (e.g., daily reviews, knowledge refreshes) synchronized with chosen calendars.

Integration points:
- Timer callbacks can enqueue project tasks
- Timer completion can create or update work notes
- Calendar-aware timing ensures routines align with cultural observances

**Section sources**
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)

### Practical Examples

- Calendar configuration
  - Select a calendar by ID (e.g., "chinese_historical", "islamic", "buddhist", "gregorian")
  - Retrieve localized component names via GetComponents()
  - Convert a DateTime to components using FromDateTime()

- Event scheduling
  - Define a schedule using calendar components (year, month, day, era)
  - Use TimerTool to create a timer with the calendar spec
  - The system resolves the schedule via CalendarTimerResolvers and registers a callback

- Cultural calendar selection
  - Choose Chinese Historical for era-based events
  - Choose Islamic for Hijri-based monthly observances
  - Choose Buddhist for Buddhist-era celebrations
  - Choose Gregorian for baseline Western scheduling

- Timezone handling
  - Calendar conversions operate on UTC DateTime inputs
  - Localized output respects regional calendars and eras
  - UI displays localized strings while internal storage remains timezone-neutral

- Calendar synchronization
  - Use Localize to render human-readable strings
  - Use Parse to reconstruct component values from stored strings
  - Era databases ensure historical accuracy across regions

- Internationalization considerations
  - Component value localization per region (e.g., era names)
  - Regional calendars support diverse cultural observances
  - UI models present localized calendar views

**Section sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)

## Dependency Analysis
- CalendarBase is the central dependency for all calendar implementations
- Calendar implementations depend on localization bases and era databases where applicable
- TimerSystem depends on CalendarTimerResolvers and calendar implementations
- TimerTool and TimerController depend on TimerSystem for scheduling operations
- Storage depends on IncompleteDate for partial date handling

```mermaid
graph LR
CalendarBase --> ChineseHistoricalCalendar
CalendarBase --> BuddhistCalendar
CalendarBase --> IslamicCalendar
CalendarBase --> GregorianCalendar
ChineseHistoricalCalendar --> ChineseHistoricalEraDatabase
ChineseHistoricalCalendar --> ChineseHistoricalLocalizationBase
TimerSystem --> CalendarTimerResolvers
TimerSystem --> TimerTool
TimerTool --> TimerController
TimerController --> TimerViewModel
TimerController --> TimerExecutionViewModel
TimerSystem --> FileSystemTimeStorage
FileSystemTimeStorage --> IncompleteDate
```

**Diagram sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [ChineseHistoricalCalendar.cs](file://src/SiliconLife.Common/Calendar/ChineseHistoricalCalendar.cs)
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)

**Section sources**
- [CalendarBase.cs:1-75](file://src/SiliconLife.Common/Calendar/CalendarBase.cs#L1-L75)
- [CalendarTimerResolvers.cs](file://src/SiliconLife.Common/Calendar/CalendarTimerResolvers.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)

## Performance Considerations
- Calendar conversions: Keep component parsing and localization caches to avoid repeated lookups
- Timer resolution: Precompute next runs efficiently; reuse resolved component values
- Storage: Batch writes for timer execution history; compress localized strings where appropriate
- UI rendering: Defer heavy localization until display; cache localized strings per session

## Troubleshooting Guide
Common issues and resolutions:
- Incorrect calendar era: Verify era database entries and localization mappings for the selected calendar
- Parsing failures: Ensure the input string matches the calendar's Parse format and component IDs
- Timer not firing: Confirm the resolved DateTime is in the future and timezone handling is correct
- Localization missing: Check regional localization resources and fallbacks

**Section sources**
- [ChineseHistoricalEraDatabase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalEraDatabase.cs)
- [ChineseHistoricalLocalizationBase.cs](file://src/SiliconLife.Common/Calendar/ChineseHistorical/ChineseHistoricalLocalizationBase.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)

## Conclusion
The calendar system provides a robust, extensible foundation for multi-cultural calendaring and time-based scheduling. By adhering to the CalendarBase abstraction, implementing regional calendars, and integrating with the TimerSystem, the platform supports diverse cultural observances, accurate historical dating, and reliable scheduling for silicon beings and project workflows. Proper configuration, localization, and storage strategies ensure global deployments remain accurate and user-friendly.

## Appendices

### Appendix A: API and UI Integration
- TimerTool exposes endpoints for creating and managing timers
- TimerController handles requests and returns TimerViewModel and TimerExecutionViewModel
- UI renders localized calendar views and timer execution histories

**Section sources**
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerExecutionViewModel.cs)

### Appendix B: Documentation References
- The official calendar system documentation is available in multiple languages, including English, German, Czech, Spanish, Japanese, Korean, Simplified Chinese, and Traditional Chinese.

**Section sources**
- [calendar-system.md](file://docs/en/calendar-system.md)
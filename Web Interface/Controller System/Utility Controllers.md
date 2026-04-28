# Utility Controllers

<cite>
**Referenced Files in This Document**
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [TimerViewModel.cs](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs)
- [TaskViewModel.cs](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs)
- [HelpViewModel.cs](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [HelpTopics.cs](file://src/SiliconLife.Default/Help/HelpTopics.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs)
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
This document provides comprehensive documentation for the utility controllers that power specialized functionality across the platform. It covers:
- TimerController for scheduled task management
- TaskController for project task coordination
- MemoryController for cognitive enhancement features
- HelpController for contextual assistance
- InitController for system initialization

It explains integration patterns with domain systems, data models, and user interfaces, and includes examples of timer scheduling, task dependency management, memory enhancement workflows, and help system integration. Performance considerations for background operations, task queuing, and resource management are addressed, along with the relationships between controllers and their supporting services.

## Project Structure
The utility controllers reside in the web layer and coordinate with core domain systems and models:
- Controllers handle HTTP requests, orchestrate domain systems, and render views or JSON responses
- Domain systems (TimerSystem, TaskSystem, Memory) encapsulate business logic and persistence
- Models define view models and data transfer objects for UI rendering and API responses
- Help system integrates localized documentation and topic metadata

```mermaid
graph TB
subgraph "Web Layer"
TC["TimerController"]
TSKC["TaskController"]
MC["MemoryController"]
HC["HelpController"]
IC["InitController"]
end
subgraph "Domain Systems"
TMS["TimerSystem"]
TKS["TaskSystem"]
MEM["Memory"]
BEING["SiliconBeingBase"]
end
subgraph "Models"
TVM["TimerViewModel"]
TSKVM["TaskViewModel"]
MVM["MemoryViewModel"]
HVM["HelpViewModel"]
end
subgraph "Help System"
HT["HelpTopics"]
HLF["HelpLocalizationFactory"]
end
TC --> TMS
TSKC --> TKS
MC --> MEM
TC --> BEING
TSKC --> BEING
MC --> BEING
HC --> HT
HC --> HLF
TC --> TVM
TSKC --> TSKVM
MC --> MVM
HC --> HVM
```

**Diagram sources**
- [TimerController.cs:18-52](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L52)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [MemoryController.cs:17-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L53)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)
- [SiliconBeingBase.cs:107-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L107-L121)
- [TimerSystem.cs:533-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L541)
- [TaskSystem.cs:290-292](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L290-L292)
- [Memory.cs:113-118](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L118)
- [HelpTopics.cs:9-165](file://src/SiliconLife.Default/Help/HelpTopics.cs#L9-L165)
- [HelpLocalizationFactory.cs:11-35](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L11-L35)

**Section sources**
- [TimerController.cs:18-52](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L52)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [MemoryController.cs:17-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L53)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)
- [SiliconBeingBase.cs:107-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L107-L121)

## Core Components
This section outlines the primary responsibilities and capabilities of each utility controller.

- TimerController
  - Manages timer lifecycle and execution history
  - Renders timer lists, execution histories, and execution details
  - Integrates calendar-based scheduling and tool call/result pairing
  - Supports per-being and cross-being timer queries

- TaskController
  - Lists tasks across beings or filtered by a specific being
  - Exposes task status, priority, and timing metrics
  - Provides a lightweight API surface for task coordination

- MemoryController
  - Implements memory listing, timeline generation, statistics, and search
  - Supports filtering by type, date range, and summary/original modes
  - Renders memory cards and builds interactive timelines

- HelpController
  - Serves help index, topic pages, and search results
  - Resolves localization and skin overrides via query parameters
  - Uses HelpTopics metadata and HelpLocalizationFactory for content

- InitController
  - Handles system initialization form rendering and submission
  - Discovers AI client factories and generates configuration UI dynamically
  - Manages language, skin, data directory, and AI client settings

**Section sources**
- [TimerController.cs:31-52](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L31-L52)
- [TaskController.cs:29-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L29-L42)
- [MemoryController.cs:28-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L28-L53)
- [HelpController.cs:26-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L26-L45)
- [InitController.cs:38-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L53)

## Architecture Overview
The controllers follow a layered pattern:
- HTTP entry points delegate to controller methods
- Controllers resolve services via ServiceLocator and interact with domain systems
- Domain systems encapsulate business logic and persistence
- Models carry UI and API payloads
- Help system provides localized documentation metadata

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "TimerController"
participant Manager as "SiliconBeingManager"
participant System as "TimerSystem"
participant Registry as "Calendar Registry"
Client->>Controller : GET /api/timers/list?beingId={guid}
Controller->>Manager : GetBeing(guid)
Manager-->>Controller : SiliconBeingBase
Controller->>System : GetAll()
System-->>Controller : List<TimerItem>
Controller->>Registry : BuildCalendarRegistry()
Controller-->>Client : JSON timers with calendar descriptions
```

**Diagram sources**
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerSystem.cs:533-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L541)

**Section sources**
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerSystem.cs:533-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L541)

## Detailed Component Analysis

### TimerController Analysis
- Responsibilities
  - Index rendering for timer dashboard
  - API endpoints for timer listing, execution history, execution details, and execution messages
  - Calendar-aware timer description and name resolution
  - Tool call/result pairing for execution messages

- Data Models
  - TimerViewModel and TimerItemModel define UI payload structures

- Integration Patterns
  - Resolves SiliconBeingManager and SkinManager
  - Uses CalendarBase registry for calendar descriptions
  - Iterates beings to locate timers and owners

- Examples
  - Timer scheduling: Calendar conditions map to human-readable descriptions and localized names
  - Execution messages: Tool calls are paired with tool results using ToolCallId

```mermaid
classDiagram
class TimerController {
+Handle()
-Index()
-GetList()
-ShowExecutionHistory()
-GetExecutionList()
-ShowExecutionDetail()
-GetExecutionMessages()
-FindTimer(timerId)
-FindTimerOwner(timerId)
-GetToolDisplayNames(being)
}
class TimerSystem {
+GetAll()
+Get(timerId)
+OnTimerTriggered
}
class SiliconBeingManager {
+GetBeing(id)
+GetAllBeings()
}
class CalendarBase {
+BuildCalendarRegistry()
+Localize(conditions)
+CalendarName
}
TimerController --> TimerSystem : "queries"
TimerController --> SiliconBeingManager : "resolves beings"
TimerController --> CalendarBase : "builds registry"
```

**Diagram sources**
- [TimerController.cs:18-491](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L491)
- [TimerSystem.cs:533-541](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L533-L541)
- [SiliconBeingBase.cs:107-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L107-L121)

**Section sources**
- [TimerController.cs:54-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L54-L91)
- [TimerController.cs:126-167](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L126-L167)
- [TimerController.cs:293-440](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L293-L440)
- [TimerViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/TimerViewModel.cs#L16-L39)

### TaskController Analysis
- Responsibilities
  - Index rendering for task dashboard
  - API endpoint to list tasks across beings or filtered by a specific being
  - Aggregates task status, priority, and timing fields

- Integration Patterns
  - Resolves SiliconBeingManager and SkinManager
  - Iterates beings to collect tasks from TaskSystem

- Examples
  - Task dependency management: TaskSystem maintains task lists and statuses; TaskController surfaces consolidated data

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "TaskController"
participant Manager as "SiliconBeingManager"
participant System as "TaskSystem"
Client->>Controller : GET /api/tasks/list?beingId={guid}
Controller->>Manager : GetBeing(guid)
Manager-->>Controller : SiliconBeingBase
Controller->>System : GetAll()
System-->>Controller : List<TaskItem>
Controller-->>Client : JSON tasks
```

**Diagram sources**
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [TaskSystem.cs:290-292](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L290-L292)

**Section sources**
- [TaskController.cs:44-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L44-L79)
- [TaskViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/TaskViewModel.cs#L16-L33)

### MemoryController Analysis
- Responsibilities
  - Memory listing with pagination, filtering, and search
  - Timeline HTML generation with nested grouping (year/month/day/hour)
  - Statistics computation and keyword frequency analysis
  - Summary tracing to reveal original entries

- Data Models
  - MemoryViewModel, MemoryItem, BeingInfo, MemoryStatisticsModel

- Integration Patterns
  - Resolves SiliconBeingManager and SkinManager
  - Uses Memory.QueryAll/Search and Memory.GetStatistics
  - Converts IncompleteDate to DateTime for display

- Examples
  - Memory enhancement workflow: Filtering by type/date range, generating timeline HTML, and computing statistics

```mermaid
flowchart TD
Start(["GetList Entry"]) --> ValidateParams["Validate beingId, page, pageSize"]
ValidateParams --> LoadBeing["Load SiliconBeingBase"]
LoadBeing --> CheckMemory{"Memory available?"}
CheckMemory --> |No| ReturnEmpty["Return empty data"]
CheckMemory --> |Yes| QueryAll["QueryAll()"]
QueryAll --> ApplyKeyword["Apply keyword filter"]
ApplyKeyword --> ApplyType["Apply type filter"]
ApplyType --> ApplyDate["Apply date range filter"]
ApplyDate --> ApplySummary["Apply summary/original filter"]
ApplySummary --> Paginate["Paginate results"]
Paginate --> Convert["Convert to MemoryItem"]
Convert --> ReturnData["Return JSON with pagination"]
ReturnEmpty --> End(["Exit"])
ReturnData --> End
```

**Diagram sources**
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [Memory.cs:281-291](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L281-L291)

**Section sources**
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)
- [MemoryController.cs:403-461](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L403-L461)
- [MemoryViewModel.cs:16-104](file://src/SiliconLife.Default/Web/Models/MemoryViewModel.cs#L16-L104)

### HelpController Analysis
- Responsibilities
  - Index page rendering with help topics
  - Topic-specific page rendering with previous/next navigation
  - Search endpoint returning topic metadata
  - Query parameter overrides for language and skin

- Integration Patterns
  - Uses HelpTopics metadata and HelpLocalizationFactory
  - Resolves localization and skin dynamically

- Examples
  - Help system integration: Topic search, localized content retrieval, and navigation

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "HelpController"
participant Topics as "HelpTopics"
participant Localizer as "HelpLocalizationFactory"
Client->>Controller : GET /help/{topicId}?lang=en-US
Controller->>Controller : ResolveLocalizationFromQuery()
Controller->>Topics : GetById(topicId)
Topics-->>Controller : HelpTopic
Controller->>Localizer : Create(language)
Localizer-->>Controller : HelpLocalizationBase
Controller-->>Client : HTML with content and navigation
```

**Diagram sources**
- [HelpController.cs:97-131](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L97-L131)
- [HelpTopics.cs:198-202](file://src/SiliconLife.Default/Help/HelpTopics.cs#L198-L202)
- [HelpLocalizationFactory.cs:18-35](file://src/SiliconLife.Default/Help/HelpLocalizationFactory.cs#L18-L35)

**Section sources**
- [HelpController.cs:78-131](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L78-L131)
- [HelpViewModel.cs:11-48](file://src/SiliconLife.Default/Web/Models/HelpViewModel.cs#L11-L48)

### InitController Analysis
- Responsibilities
  - Initialization form rendering with language, skin, data directory, and AI client selection
  - Dynamic discovery of AI client factories and generation of configuration fields
  - Browse directory endpoint for selecting data directory
  - Form submission persists configuration and redirects to home

- Integration Patterns
  - Discovers IAIClientFactory implementations via reflection
  - Builds JavaScript for dynamic UI updates (skin preview, AI config fields, help links)
  - Persists configuration via Config.Instance.Data

- Examples
  - System initialization: Collecting user preferences, validating inputs, and saving configuration

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "InitController"
participant Router as "Router"
Client->>Controller : GET /init
Controller-->>Client : HTML form with dynamic fields
Client->>Controller : POST /init (form data)
Controller->>Controller : Validate and parse form
Controller->>Controller : Save Config.Instance.Data
Controller->>Router : NotifyInitialized(curatorName)
Controller-->>Client : Redirect "/"
```

**Diagram sources**
- [InitController.cs:66-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L66-L137)
- [InitController.cs:387-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L387-L441)

**Section sources**
- [InitController.cs:38-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L53)
- [InitController.cs:321-385](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L321-L385)
- [InitController.cs:443-800](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L443-L800)

## Dependency Analysis
This section maps dependencies among controllers, domain systems, and supporting services.

```mermaid
graph TB
TC["TimerController"] --> SBM["SiliconBeingManager"]
TSKC["TaskController"] --> SBM
MC["MemoryController"] --> SBM
TC --> TS["TimerSystem"]
TSKC --> TK["TaskSystem"]
MC --> M["Memory"]
HC["HelpController"] --> HT["HelpTopics"]
HC --> HLF["HelpLocalizationFactory"]
IC["InitController"] --> CFG["Config.Instance.Data"]
IC --> SKM["SkinManager"]
IC --> RT["Router"]
```

**Diagram sources**
- [TimerController.cs:21-29](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L21-L29)
- [TaskController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L19-L27)
- [MemoryController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L19-L26)
- [HelpController.cs:18-24](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L18-L24)
- [InitController.cs:25-36](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L25-L36)

**Section sources**
- [TimerController.cs:21-29](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L21-L29)
- [TaskController.cs:19-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L19-L27)
- [MemoryController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L19-L26)
- [HelpController.cs:18-24](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L18-L24)
- [InitController.cs:25-36](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L25-L36)

## Performance Considerations
- Background operations
  - Controllers rely on domain systems that manage persistence and scheduling; ensure long-running operations are offloaded appropriately
  - TimerController and MemoryController perform filtering and pagination; avoid loading excessive data into memory

- Task queuing
  - TaskSystem maintains counts for pending, running, completed, and failed tasks; use these metrics to balance workload
  - Consider batching API responses (e.g., GetList) to reduce overhead

- Resource management
  - MemoryController’s timeline generation uses nested grouping; limit depth and page sizes to control memory usage
  - HelpController and InitController build dynamic UI via JavaScript; minimize DOM updates and cache computed metadata

- Calendar and time handling
  - TimerController resolves calendar descriptions using CalendarBase registry; cache registry where appropriate
  - MemoryController converts IncompleteDate to DateTime for display; ensure consistent timezone handling if needed

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- TimerController
  - Execution messages pairing: If tool results appear unpaired, verify ToolCallId presence and JSON parsing of toolCallsJson
  - Calendar descriptions: If calendarId is unknown, fallback to condition key-value pairs

- TaskController
  - Empty task lists: Confirm beingId parameter and existence of TaskSystem on the being

- MemoryController
  - Missing beingId parameter: Ensure beingId is provided for list, stats, search, and timeline operations
  - Date range filtering: Validate startDate and endDate parsing before applying filters

- HelpController
  - Topic not found: Verify HelpTopics metadata and localized property names
  - Localization overrides: Ensure language parameter is valid and supported

- InitController
  - AI client factory discovery: Reflection errors indicate missing or inaccessible factory types
  - Form validation: Required fields include nickname, curatorName, and dataDirectory

**Section sources**
- [TimerController.cs:293-440](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L293-L440)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [HelpController.cs:97-131](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L97-L131)
- [InitController.cs:387-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L387-L441)

## Conclusion
The utility controllers provide cohesive, extensible functionality for scheduling, task coordination, memory management, contextual help, and system initialization. They integrate tightly with domain systems while maintaining clean separation of concerns through models and service locators. By following the documented patterns and performance considerations, developers can extend and maintain these controllers effectively across the platform.
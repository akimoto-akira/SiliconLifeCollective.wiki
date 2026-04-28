# Memory and Timer Tools

<cite>
**Referenced Files in This Document**
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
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
This document describes the memory and timer tools that enable silicon beings to manage cognitive memory and temporal operations. It focuses on:
- MemoryTool: memory recall, storage, and cognitive enhancement via summaries and context injection.
- TimerTool: time-based scheduling, recurring tasks, and temporal coordination across calendars.

It explains memory management patterns, timer resolution, scheduling algorithms, and practical workflows for optimization and integration.

## Project Structure
The memory and timer systems are implemented as part of the core runtime and exposed via tools and web controllers:
- Tools: MemoryTool and TimerTool implement the ITool contract for AI-driven orchestration.
- Core systems: Memory and TimerSystem encapsulate storage, querying, and scheduling logic.
- Storage: ITimeStorage and FileSystemTimeStorage provide time-indexed persistence.
- Web controllers: MemoryController and TimerController expose APIs for UI and external clients.

```mermaid
graph TB
subgraph "Tools"
MT["MemoryTool"]
TT["TimerTool"]
end
subgraph "Core Systems"
MEM["Memory"]
TS["TimerSystem"]
SB["SiliconBeingBase"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
subgraph "Web Controllers"
MC["MemoryController"]
TC["TimerController"]
end
MT --> MEM
TT --> TS
MEM --> ITS
TS --> ITS
ITS --> FTS
SB --> MEM
SB --> TS
MC --> MEM
TC --> TS
```

**Diagram sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [TimerTool.cs:25-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L142)
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L150)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)
- [MemoryController.cs:17-68](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L68)
- [TimerController.cs:18-61](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L61)

**Section sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [TimerTool.cs:25-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L142)
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L150)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)
- [MemoryController.cs:17-68](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L68)
- [TimerController.cs:18-61](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L61)

## Core Components
- MemoryTool: orchestrates memory operations (add, recent, query, stats) and exposes a structured parameter schema for AI agents.
- TimerTool: manages timers (one-shot and recurring) with calendar-based scheduling, listing, pausing/resuming, cancellation, deletion, and statistics.
- Memory: time-indexed memory with compression, summaries, and context injection for chat.
- TimerSystem: timer lifecycle, pending detection, trigger advancement, and execution history.
- ITimeStorage and FileSystemTimeStorage: time-indexed persistence with hierarchical file layout and efficient queries.
- IncompleteDate: flexible time-range representation enabling wildcard queries and hierarchical expansion.

**Section sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [TimerTool.cs:25-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L142)
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L150)
- [IncompleteDate.cs:27-185](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L185)

## Architecture Overview
The tools integrate with silicon beings to access Memory and TimerSystem. Memory leverages ITimeStorage for time-indexed persistence, while TimerSystem uses calendar resolvers to compute next occurrences.

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant Tool as "TimerTool"
participant Being as "SiliconBeingBase"
participant TS as "TimerSystem"
participant ITS as "ITimeStorage"
Agent->>Tool : Execute(action="create_recurring", calendar_id, conditions)
Tool->>Being : Get TimerSystem
Tool->>TS : CreateRecurring(name, calendar_id, conditions)
TS->>ITS : Save timer state
TS-->>Tool : TimerItem
Tool-->>Agent : Success response
```

**Diagram sources**
- [TimerTool.cs:106-201](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L201)
- [TimerSystem.cs:639-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L639-L668)
- [ITimeStorage.cs:27-50](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L50)

**Section sources**
- [TimerTool.cs:106-201](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L201)
- [TimerSystem.cs:639-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L639-L668)
- [ITimeStorage.cs:27-50](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L50)

## Detailed Component Analysis

### MemoryTool
- Purpose: Provide memory operations to silicon beings via a tool interface.
- Actions:
  - add: stores a memory entry with current timestamp.
  - recent: retrieves recent entries progressively widening time windows.
  - query: filters by IncompleteDate range with optional max_results.
  - stats: returns total entries and oldest/newest timestamps.
- Parameter schema supports action selection and time range parameters.

```mermaid
flowchart TD
Start(["Execute"]) --> CheckAction["Parse action"]
CheckAction --> Add{"action=add?"}
Add --> |Yes| AddMem["Add memory entry"]
Add --> |No| Recent{"action=recent?"}
Recent --> |Yes| GetRec["Get recent entries"]
Recent --> |No| Query{"action=query?"}
Query --> |Yes| DoQuery["Query by IncompleteDate range"]
Query --> |No| Stats{"action=stats?"}
Stats --> |Yes| GetStats["Get memory statistics"]
Stats --> |No| Unknown["Return unknown action error"]
AddMem --> Done(["Return result"])
GetRec --> Done
DoQuery --> Done
GetStats --> Done
Unknown --> Done
```

**Diagram sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [MemoryTool.cs:134-221](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L134-L221)

**Section sources**
- [MemoryTool.cs:23-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L132)
- [MemoryTool.cs:134-221](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L134-L221)

### Memory System
- Storage: Uses ITimeStorage with a "memory" key and IncompleteDate timestamps.
- Operations:
  - Add/Add with timestamp/AddSummary: create entries and compression summaries.
  - GetRecent: progressive time-window search (today → month → year → all).
  - Query/QueryAll: time-range queries with ordering and limits.
  - Search: keyword-based search across content and keywords.
  - Compression: ShouldCompress/Finding levels and HasSummary to compress older periods.
  - Context for chat: GetMemoryContextForChat loads appropriate summaries for conversational context.
- Statistics: GetStatistics computes totals and boundary timestamps.

```mermaid
classDiagram
class Memory {
+int Count
+Add(content, relatedBeings)
+Add(timestamp, content, relatedBeings)
+AddSummary(level, content)
+GetRecent(count)
+Query(range, count)
+QueryAll(count)
+Search(keyword, count)
+ShouldCompress(out compressData)
+FindLevelToCompress()
+GetMemoryContextForChat()
+GetStatistics()
}
class ITimeStorage {
+Write~T~(key, timestamp, data)
+Read~T~(key, timestamp)
+Query~T~(key, range)
+Query~T~(range)
+Search~T~(key, keyword, maxCount)
+HasSummary~T~(key, timestamp, selector)
+QueryWithLevel~T~(key, level)
+GetEarliestTimestamp(key)
+GetLatestTimestamp(key)
}
class FileSystemTimeStorage
class IncompleteDate
Memory --> ITimeStorage : "uses"
FileSystemTimeStorage ..|> ITimeStorage
Memory --> IncompleteDate : "queries with"
```

**Diagram sources**
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L150)
- [IncompleteDate.cs:27-185](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L185)

**Section sources**
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L150)
- [IncompleteDate.cs:27-185](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L185)

### TimerTool
- Purpose: Manage timers with calendar-aware scheduling.
- Actions:
  - create_once: creates a one-shot timer.
  - create_recurring: creates a recurring timer with calendar conditions.
  - list/get/pause/resume/cancel/delete: lifecycle management.
  - stats: system-wide statistics.
  - tick: triggers pending timers and advances recurring ones.
- Parameter schema enumerates supported calendars and condition semantics.

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant Tool as "TimerTool"
participant Being as "SiliconBeingBase"
participant TS as "TimerSystem"
Agent->>Tool : Execute(action="tick")
Tool->>Being : Get TimerSystem
Tool->>TS : Tick()
TS-->>Tool : List of triggered timers
Tool-->>Agent : Report triggered timers
```

**Diagram sources**
- [TimerTool.cs:106-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L142)
- [TimerTool.cs:343-359](file://src/SiliconLife.Common/Tools/TimerTool.cs#L343-L359)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)

**Section sources**
- [TimerTool.cs:25-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L25-L142)
- [TimerTool.cs:343-359](file://src/SiliconLife.Common/Tools/TimerTool.cs#L343-L359)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)

### TimerSystem
- TimerItem: encapsulates trigger time, type, status, conditions, and execution metadata.
- Pending detection: HasPendingTimers and GetPendingTimers use a TimerPendingChecker.
- Tick: triggers pending timers, invokes callbacks, and advances recurring timers using CalendarNextOccurrenceResolver.
- Execution history: TimerExecution persists per-trigger execution context and messages.

```mermaid
classDiagram
class TimerSystem {
+CreateOneShot(name, calendarId, conditions)
+CreateRecurring(name, calendarId, conditions)
+Get(timerId)
+GetAll(status?)
+GetActive()
+HasPendingTimers()
+GetPendingTimers()
+Pause(timerId)
+Resume(timerId)
+Cancel(timerId)
+Reset(timerId)
+UpdateTriggerTime(timerId, newTime)
+Delete(timerId)
+Clear(status?)
+Tick()
+GetStatistics()
+GetNextTimer()
}
class TimerItem {
+Guid Id
+string Name
+TimerType Type
+TimerStatus Status
+DateTime TriggerTime
+string CalendarId
+Dictionary~string,int~ CalendarConditions
+int TimesTriggered
+DateTime? LastTriggeredAt
+Dictionary~string,string~ Metadata
+bool ShouldTrigger()
+void Trigger()
+void Pause()
+void Resume()
+void Cancel()
+void Reset()
+TimeSpan? GetTimeUntilNextTrigger()
}
class TimerExecution {
+Guid ExecutionId
+Guid TimerId
+string TimerName
+DateTime TriggeredAt
+DateTime? CompletedAt
+TimerExecutionState State
+int CurrentStep
+ChatMessage[] Messages
+static Load(filePath)
+Save()
}
TimerSystem --> TimerItem : "manages"
TimerItem --> TimerExecution : "history"
```

**Diagram sources**
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [TimerSystem.cs:900-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L900-L1011)
- [TimerSystem.cs:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)

**Section sources**
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [TimerSystem.cs:900-1011](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L900-L1011)
- [TimerSystem.cs:1017-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1095)

### Time-Indexed Storage
- ITimeStorage defines write/read/query/search/count and level traversal.
- FileSystemTimeStorage implements a hierarchical file layout {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json.
- Supports wildcard queries via IncompleteDate and efficient level expansion for compression and context loading.

```mermaid
flowchart TD
A["Write<T>(key, IncompleteDate, data)"] --> B["Resolve path by components"]
B --> C["Ensure directory exists"]
C --> D["Serialize and append/write single line"]
D --> E["Read<T>(key, IncompleteDate)"]
E --> F{"Exact second specified?"}
F --> |Yes| G["Read exact file"]
F --> |No| H["Traverse directory tree to match range"]
H --> I["Return first match or all lines"]
```

**Diagram sources**
- [ITimeStorage.cs:27-50](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L50)
- [FileSystemTimeStorage.cs:137-181](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L137-L181)
- [FileSystemTimeStorage.cs:214-278](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L214-L278)

**Section sources**
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:137-181](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L137-L181)
- [FileSystemTimeStorage.cs:214-278](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L214-L278)

### Web Integration
- MemoryController: provides list, detail, stats, search, timeline HTML, and tracing of summary origins.
- TimerController: lists timers, shows execution history and details, and renders human-readable calendar descriptions.

**Section sources**
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)
- [TimerController.cs:63-91](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L63-L91)
- [TimerController.cs:169-291](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L169-L291)

## Dependency Analysis
- MemoryTool depends on SiliconBeingBase.Memory and localization.
- TimerTool depends on SiliconBeingBase.TimerSystem and calendar registry.
- Memory depends on ITimeStorage and IncompleteDate.
- TimerSystem depends on IStorage (via ITimeStorage), calendar resolvers, and converters.
- Web controllers depend on service locators and silicon being managers.

```mermaid
graph LR
MT["MemoryTool"] --> MEM["Memory"]
TT["TimerTool"] --> TS["TimerSystem"]
MEM --> ITS["ITimeStorage"]
TS --> ITS
MEM --> ID["IncompleteDate"]
TS --> CB["CalendarBase"]
MC["MemoryController"] --> MEM
TC["TimerController"] --> TS
```

**Diagram sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [TimerTool.cs:106-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L142)
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [MemoryController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L22-L26)
- [TimerController.cs:24-29](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L24-L29)

**Section sources**
- [MemoryTool.cs:104-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L104-L132)
- [TimerTool.cs:106-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L106-L142)
- [Memory.cs:113-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L320)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [MemoryController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L22-L26)
- [TimerController.cs:24-29](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L24-L29)

## Performance Considerations
- Memory compression and summaries:
  - Hierarchical compression checks levels (year → month → day → hour → minute) to avoid redundant storage.
  - Summaries are tagged and loaded via QueryWithLevel to minimize IO and improve chat context retrieval.
- Time-indexed storage:
  - Hierarchical file layout reduces directory sizes and improves enumeration performance.
  - Single-line JSON per file allows efficient append/upsert and streaming reads.
- Timer scheduling:
  - Pending timers are filtered using a predicate to avoid scanning inactive timers.
  - Recurring timers advance via resolver to avoid tight loops and reduce overhead.
- Query optimization:
  - IncompleteDate.Matches and Expand enable targeted queries and level-wise traversal.
  - Search uses reflection to scan content and keywords; consider indexing strategies for large datasets.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MemoryTool errors:
  - Missing action or content parameters lead to explicit failures.
  - Query parameter validation throws on invalid ranges.
- TimerTool errors:
  - Missing or invalid parameters cause immediate failure.
  - Resolver returning null cancels creation attempts.
- TimerSystem:
  - Resume may cancel a timer if the resolver cannot compute the next occurrence.
  - Tick triggers callbacks and advances recurring timers; failures are caught and logged.
- Storage:
  - File system errors during read/write are surfaced as exceptions; ensure adequate permissions and disk space.

**Section sources**
- [MemoryTool.cs:117-132](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L117-L132)
- [TimerTool.cs:138-142](file://src/SiliconLife.Common/Tools/TimerTool.cs#L138-L142)
- [TimerSystem.cs:777-794](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L777-L794)
- [TimerSystem.cs:936-943](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L936-L943)

## Conclusion
The memory and timer tools provide robust, calendar-aware temporal automation for silicon beings. MemoryTool and TimerTool expose consistent actions and parameters for AI orchestration, while Memory and TimerSystem implement efficient time-indexed storage and scheduling. The architecture supports cognitive enhancement via memory summaries and chat context, and temporal coordination via flexible calendar-based scheduling.
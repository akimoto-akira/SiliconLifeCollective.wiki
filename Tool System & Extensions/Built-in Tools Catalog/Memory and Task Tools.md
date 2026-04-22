# Memory and Task Tools

<cite>
**Referenced Files in This Document**
- [MemoryTool.cs](file://src/SiliconLife.Default/Tools/MemoryTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [CalendarBase.cs](file://src/SiliconLife.Default/Calendar/CalendarBase.cs)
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
This document provides comprehensive documentation for three core tools that enable memory, task, and timer management for silicon beings in the system:
- MemoryTool: manages silicon being memory/notes with time-based queries and statistics.
- TaskTool: orchestrates task scheduling, execution coordination, and dependency management.
- TimerTool: handles time-based operations and scheduling using calendar-aware resolvers.

It covers parameter schemas, memory persistence patterns, task prioritization, and timing mechanisms. It also includes examples of memory management, automated task execution, and temporal automation patterns.

## Project Structure
The tools are implemented as ITool instances and integrate with the silicon being’s subsystems:
- ToolManager manages tool registration and execution.
- Each silicon being exposes Memory, TaskSystem, and TimerSystem for tool access.
- Persistence is handled via IStorage and ITimeStorage abstractions.

```mermaid
graph TB
subgraph "Tool Layer"
MT["MemoryTool"]
TT["TaskTool"]
TmT["TimerTool"]
TM["ToolManager"]
end
subgraph "Silicon Being"
SB["SiliconBeingBase"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
end
subgraph "Persistence"
IS["IStorage"]
ITS["ITimeStorage"]
end
TM --> MT
TM --> TT
TM --> TmT
MT --> MEM
TT --> TS
TmT --> TMS
MEM --> ITS
TS --> IS
TMS --> IS
SB --> MEM
SB --> TS
SB --> TMS
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [MemoryTool.cs:102-130](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L102-L130)
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

**Section sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)

## Core Components
- MemoryTool: Implements ITool to add, query, and summarize memories with time-based filters and statistics.
- TaskTool: Implements ITool to create, list, update, and coordinate tasks with priority and dependencies.
- TimerTool: Implements ITool to create one-shot and recurring timers using calendar-aware resolvers and status management.

Each tool defines a JSON Schema parameter schema and executes against the silicon being’s subsystems.

**Section sources**
- [MemoryTool.cs:44-100](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L44-L100)
- [TaskTool.cs:44-96](file://src/SiliconLife.Default/Tools/TaskTool.cs#L44-L96)
- [TimerTool.cs:44-101](file://src/SiliconLife.Default/Tools/TimerTool.cs#L44-L101)

## Architecture Overview
The tools operate through ToolManager, which resolves tool names to implementations and invokes Execute with callerId and parameters. Tools then access the silicon being’s Memory, TaskSystem, or TimerSystem to perform operations.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TM as "ToolManager"
participant Tool as "ITool (MemoryTool/TaskTool/TimerTool)"
participant Being as "SiliconBeingBase"
participant Subsys as "Memory/TaskSystem/TimerSystem"
Caller->>TM : ExecuteTool(name, callerId, parameters)
TM->>Tool : Execute(callerId, parameters)
Tool->>Being : Resolve being via ServiceLocator
Tool->>Subsys : Perform operation (add/query/update/tick)
Subsys-->>Tool : Result/state
Tool-->>TM : ToolResult
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:45-51](file://src/SiliconLife.Core/Tools/ITool.cs#L45-L51)
- [MemoryTool.cs:102-130](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L102-L130)
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)

## Detailed Component Analysis

### MemoryTool
- Purpose: Manage silicon being memory/notes with actions: add, recent, query, stats.
- Parameter schema:
  - action: enum ["add","recent","query","stats"]
  - content: string (required for add)
  - max_results: integer (optional)
  - year/month/day/hour/minute/second: integers (optional for query)
- Execution flow:
  - Validates callerId and silicon being availability.
  - Dispatches to action handlers: ExecuteAdd, ExecuteRecent, ExecuteQuery, ExecuteStats.
  - Uses Memory subsystem for persistence and retrieval.
- Persistence pattern:
  - Memory writes entries with timestamps to ITimeStorage.
  - Supports recent retrieval and time-range queries.
- Examples:
  - Add a memory entry.
  - Retrieve recent entries with a cap.
  - Query by partial date/time components.
  - Get memory statistics.

```mermaid
flowchart TD
Start(["Execute(memory)"]) --> Validate["Validate callerId and Memory availability"]
Validate --> HasAction{"Has 'action'?"}
HasAction --> |No| Fail["Return failure: missing action"]
HasAction --> |Yes| Switch{"Switch on action"}
Switch --> |add| Add["ExecuteAdd(content) -> Memory.Add"]
Switch --> |recent| Recent["ExecuteRecent(max_results) -> Memory.GetRecent"]
Switch --> |query| Query["ExecuteQuery(year..second, max_results) -> Memory.Query/QueryAll"]
Switch --> |stats| Stats["ExecuteStats() -> Memory.GetStatistics"]
Add --> Done(["Return ToolResult"])
Recent --> Done
Query --> Done
Stats --> Done
Fail --> Done
```

**Diagram sources**
- [MemoryTool.cs:102-130](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L102-L130)
- [MemoryTool.cs:132-236](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L132-L236)
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [Memory.cs:242-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L242-L287)
- [Memory.cs:293-305](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L293-L305)

**Section sources**
- [MemoryTool.cs:44-100](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L44-L100)
- [MemoryTool.cs:102-130](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L102-L130)
- [MemoryTool.cs:132-236](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L132-L236)
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [Memory.cs:242-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L242-L287)
- [Memory.cs:293-305](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L293-L305)

### TaskTool
- Purpose: Manage tasks with lifecycle: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats.
- Parameter schema:
  - action: enum ["create","list","get","complete","fail","cancel","delete","update_priority","add_dependency","stats"]
  - title: string (required for create)
  - description: string (optional)
  - priority: integer (lower number = higher priority; optional for create/update_priority)
  - task_id: guid (required for get/complete/fail/cancel/delete/update_priority/add_dependency)
  - status: enum ["pending","running","completed","failed","cancelled","all"] (optional for list)
  - dependency_id: guid (required for add_dependency)
  - error: string (optional for fail)
- Execution flow:
  - Validates callerId and TaskSystem availability.
  - Dispatches to action handlers: ExecuteCreate, ExecuteList, ExecuteGet, ExecuteComplete, ExecuteFail, ExecuteCancel, ExecuteDelete, ExecuteUpdatePriority, ExecuteAddDependency, ExecuteStats.
  - Records memory events for task completion/failure.
- Task prioritization:
  - Priority is an integer; lower values indicate higher priority.
  - Pending tasks are ordered by priority and creation time.
- Dependencies:
  - Prevents circular dependencies via a breadth-first traversal.
- Examples:
  - Create a task with priority.
  - List pending tasks.
  - Add a dependency between tasks.
  - Mark a task as completed or failed.

```mermaid
flowchart TD
Start(["Execute(task)"]) --> Validate["Validate callerId and TaskSystem availability"]
Validate --> HasAction{"Has 'action'?"}
HasAction --> |No| Fail["Return failure: missing action"]
HasAction --> |Yes| Switch{"Switch on action"}
Switch --> |create| Create["ExecuteCreate(title, description, priority)"]
Switch --> |list| List["ExecuteList(status) -> TaskSystem.GetAll"]
Switch --> |get| Get["ExecuteGet(task_id) -> TaskSystem.Get"]
Switch --> |complete| Complete["ExecuteComplete(task_id) -> TaskSystem.Complete"]
Switch --> |fail| FailOp["ExecuteFail(task_id, error) -> TaskSystem.Fail"]
Switch --> |cancel| Cancel["ExecuteCancel(task_id) -> TaskSystem.Cancel"]
Switch --> |delete| Delete["ExecuteDelete(task_id) -> TaskSystem.Delete"]
Switch --> |update_priority| Prio["ExecuteUpdatePriority(task_id, priority)"]
Switch --> |add_dependency| Dep["ExecuteAddDependency(task_id, dependency_id)"]
Switch --> |stats| Stats["ExecuteStats() -> TaskSystem.GetStatistics"]
Create --> Done(["Return ToolResult"])
List --> Done
Get --> Done
Complete --> Done
FailOp --> Done
Cancel --> Done
Delete --> Done
Prio --> Done
Dep --> Done
Stats --> Done
Fail --> Done
```

**Diagram sources**
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TaskTool.cs:157-367](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L367)
- [TaskSystem.cs:323-344](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L323-L344)
- [TaskSystem.cs:364-373](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L364-L373)
- [TaskSystem.cs:412-429](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L412-L429)
- [TaskSystem.cs:449-461](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L449-L461)
- [TaskSystem.cs:468-480](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L468-L480)
- [TaskSystem.cs:486-498](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L486-L498)
- [TaskSystem.cs:506-520](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L506-L520)
- [TaskSystem.cs:528-546](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L528-L546)
- [TaskSystem.cs:571-585](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L571-L585)
- [TaskSystem.cs:612-626](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L612-L626)
- [TaskSystem.cs:647-679](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L647-L679)

**Section sources**
- [TaskTool.cs:44-96](file://src/SiliconLife.Default/Tools/TaskTool.cs#L44-L96)
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TaskTool.cs:157-367](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L367)
- [TaskSystem.cs:323-344](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L323-L344)
- [TaskSystem.cs:364-373](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L364-L373)
- [TaskSystem.cs:412-429](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L412-L429)
- [TaskSystem.cs:449-461](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L449-L461)
- [TaskSystem.cs:468-480](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L468-L480)
- [TaskSystem.cs:486-498](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L486-L498)
- [TaskSystem.cs:506-520](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L506-L520)
- [TaskSystem.cs:528-546](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L528-L546)
- [TaskSystem.cs:571-585](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L571-L585)
- [TaskSystem.cs:612-626](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L612-L626)
- [TaskSystem.cs:647-679](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L647-L679)

### TimerTool
- Purpose: Manage timers and alarms with calendar-based scheduling. Actions include create_once, create_recurring, list, get, pause, resume, cancel, delete, stats, tick.
- Parameter schema:
  - action: enum ["create_once","create_recurring","list","get","pause","resume","cancel","delete","stats","tick"]
  - name: string (required for create)
  - calendar_id: string (required; enum from available calendars)
  - calendar_conditions: object (key=componentId, value=integer; required for create)
  - description: string (optional)
  - timer_id: guid (required for get/pause/resume/cancel/delete)
  - status: enum ["active","paused","triggered","cancelled","all"] (optional for list)
- Execution flow:
  - Validates callerId and TimerSystem availability.
  - Dispatches to action handlers: ExecuteCreateOnce, ExecuteCreateRecurring, ExecuteList, ExecuteGet, ExecutePause, ExecuteResume, ExecuteCancel, ExecuteDelete, ExecuteStats, ExecuteTick.
  - Uses calendar resolver to compute next occurrences.
- Timing mechanisms:
  - One-shot timers trigger once and move to Triggered.
  - Recurring timers update TriggerTime via resolver after each trigger.
  - Status transitions: Active → Paused → Active; Active → Triggered (Once) or remain Active (Recurring).
- Examples:
  - Create a one-shot timer for a specific calendar condition.
  - Create a recurring timer for daily at 9 AM.
  - List active timers with time-until-next.
  - Tick to process pending timers and advance recurring ones.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TmT as "TimerTool"
participant TMS as "TimerSystem"
participant Resolver as "CalendarNextOccurrenceResolver"
participant Converter as "CalendarDateTimeConverter"
Caller->>TmT : Execute("tick")
TmT->>TMS : Tick()
TMS->>TMS : Evaluate pending timers (ShouldTrigger)
TMS->>TMS : Trigger timers (update LastTriggeredAt/TimesTriggered)
TMS->>Resolver : Compute next occurrence (for recurring)
Resolver-->>TMS : Next trigger time
TMS->>TMS : Update TriggerTime or Cancel
TMS-->>TmT : List of triggered timers
TmT-->>Caller : ToolResult with triggered timer info
```

**Diagram sources**
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)
- [TimerTool.cs:340-356](file://src/SiliconLife.Default/Tools/TimerTool.cs#L340-L356)
- [TimerSystem.cs:772-842](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L772-L842)
- [TimerSystem.cs:818-834](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L818-L834)

**Section sources**
- [TimerTool.cs:44-101](file://src/SiliconLife.Default/Tools/TimerTool.cs#L44-L101)
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)
- [TimerTool.cs:150-198](file://src/SiliconLife.Default/Tools/TimerTool.cs#L150-L198)
- [TimerTool.cs:200-260](file://src/SiliconLife.Default/Tools/TimerTool.cs#L200-L260)
- [TimerTool.cs:313-356](file://src/SiliconLife.Default/Tools/TimerTool.cs#L313-L356)
- [TimerSystem.cs:472-499](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L472-L499)
- [TimerSystem.cs:513-540](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L513-L540)
- [TimerSystem.cs:548-570](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L548-L570)
- [TimerSystem.cs:577-585](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L585)
- [TimerSystem.cs:772-842](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L772-L842)
- [TimerSystem.cs:849-868](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L849-L868)

## Dependency Analysis
- ToolManager integrates tools and resolves silicon being instances via ServiceLocator.
- Tools depend on silicon being subsystems (Memory, TaskSystem, TimerSystem).
- Persistence abstractions:
  - IStorage: generic key-value persistence.
  - ITimeStorage: time-indexed storage enabling time-range queries and keyword search.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly)
+ScanAssemblyAll(assembly)
+GetToolDefinitions()
+ExecuteTool(name, callerId, parameters)
+GetTool(name)
+HasTool(name)
+GetToolNames()
}
class ITool {
<<interface>>
+string Name
+string Description
+GetDisplayName(language)
+GetParameterSchema()
+Execute(callerId, parameters)
}
class MemoryTool
class TaskTool
class TimerTool
class SiliconBeingBase {
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
}
class Memory {
+Add(content, relatedBeings)
+GetRecent(count)
+Query(range, count)
+QueryAll(count)
+GetStatistics()
}
class TaskSystem {
+Create(title, description, priority, dependencies)
+Get(taskId)
+GetAll(status)
+GetRunnableTasks()
+Complete(taskId)
+Fail(taskId, error)
+Cancel(taskId)
+UpdatePriority(taskId, priority)
+AddDependency(taskId, dependencyId)
+Delete(taskId)
+GetStatistics()
}
class TimerSystem {
+CreateOneShot(name, calendarId, conditions)
+CreateRecurring(name, calendarId, conditions)
+Get(timerId)
+GetAll(status)
+GetActive()
+Pause(timerId)
+Resume(timerId)
+Cancel(timerId)
+Delete(timerId)
+Tick()
+GetStatistics()
}
class IStorage {
<<interface>>
+Read~T~(key)
+Write~T~(key, data)
+Exists(key)
+Delete(key)
}
class ITimeStorage {
<<interface>>
+Write~T~(key, timestamp, data)
+Read~T~(key, timestamp)
+Query~T~(key, range)
+Search~T~(key, keyword, maxCount)
}
ToolManager --> ITool
ITool <|.. MemoryTool
ITool <|.. TaskTool
ITool <|.. TimerTool
MemoryTool --> Memory
TaskTool --> TaskSystem
TimerTool --> TimerSystem
Memory --> ITimeStorage
TaskSystem --> IStorage
TimerSystem --> IStorage
SiliconBeingBase --> Memory
SiliconBeingBase --> TaskSystem
SiliconBeingBase --> TimerSystem
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [MemoryTool.cs:21-130](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L21-L130)
- [TaskTool.cs:22-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L134)
- [TimerTool.cs:22-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L139)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)
- [Memory.cs:113-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L181)
- [TaskSystem.cs:227-344](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L344)
- [TimerSystem.cs:350-540](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L540)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

**Section sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [SiliconBeingBase.cs:109-121](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L109-L121)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

## Performance Considerations
- MemoryTool:
  - GetRecent progressively widens the time window to reduce query cost.
  - QueryAll and Query use ITimeStorage with IncompleteDate ranges; consider limiting max_results.
- TaskTool:
  - Sorting by priority and creation time is O(n log n); keep lists bounded for large workloads.
  - Circular dependency checks use BFS; avoid excessive inter-task dependencies.
- TimerTool:
  - Tick iterates pending timers; ensure reasonable timer counts and use status filters.
  - Calendar resolver computations occur per timer; cache or reuse where appropriate.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Tool execution failures:
  - ToolManager wraps exceptions and returns ToolResult.Failed with messages.
  - Check ToolManager logs for detailed errors.
- Missing or invalid parameters:
  - Tools validate presence and types of parameters; ensure required fields are provided.
- Availability checks:
  - Tools check for Memory/TaskSystem/TimerSystem availability on the silicon being.
- Persistence issues:
  - IStorage/ITimeStorage exceptions are caught and logged; verify storage configuration.

**Section sources**
- [ToolManager.cs:190-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L190-L201)
- [MemoryTool.cs:107-129](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L107-L129)
- [TaskTool.cs:101-133](file://src/SiliconLife.Default/Tools/TaskTool.cs#L101-L133)
- [TimerTool.cs:106-138](file://src/SiliconLife.Default/Tools/TimerTool.cs#L106-L138)

## Conclusion
The MemoryTool, TaskTool, and TimerTool provide a cohesive framework for silicon being memory, task orchestration, and time-based automation. They leverage clear parameter schemas, robust persistence via IStorage/ITimeStorage, explicit prioritization, and calendar-aware scheduling. The tools integrate seamlessly through ToolManager, enabling automated and reliable management of silicon being activities.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Parameter Schemas Summary
- MemoryTool
  - action: enum ["add","recent","query","stats"]
  - content: string (add)
  - max_results: integer (recent/query)
  - year/month/day/hour/minute/second: integers (query)
- TaskTool
  - action: enum ["create","list","get","complete","fail","cancel","delete","update_priority","add_dependency","stats"]
  - title: string (create)
  - description: string (create)
  - priority: integer (create/update_priority)
  - task_id: guid (get/complete/fail/cancel/delete/update_priority/add_dependency)
  - status: enum ["pending","running","completed","failed","cancelled","all"] (list)
  - dependency_id: guid (add_dependency)
  - error: string (fail)
- TimerTool
  - action: enum ["create_once","create_recurring","list","get","pause","resume","cancel","delete","stats","tick"]
  - name: string (create)
  - calendar_id: string (create; from available calendars)
  - calendar_conditions: object (create; componentId→value)
  - description: string (create)
  - timer_id: guid (get/pause/resume/cancel/delete)
  - status: enum ["active","paused","triggered","cancelled","all"] (list)

**Section sources**
- [MemoryTool.cs:44-100](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L44-L100)
- [TaskTool.cs:44-96](file://src/SiliconLife.Default/Tools/TaskTool.cs#L44-L96)
- [TimerTool.cs:44-101](file://src/SiliconLife.Default/Tools/TimerTool.cs#L44-L101)

### Persistence Patterns
- Memory: ITimeStorage.Write/Query/Search with IncompleteDate ranges.
- Tasks: IStorage.Write/Read with TaskSystem.Load/Save.
- Timers: IStorage.Write/Read with TimerSystem.Load/Save.

**Section sources**
- [Memory.cs:149-181](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L149-L181)
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)
- [TaskSystem.cs:286-298](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L286-L298)
- [TaskSystem.cs:303-313](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L303-L313)
- [TimerSystem.cs:425-445](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L425-L445)
- [TimerSystem.cs:450-460](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L450-L460)

### Examples Index
- Memory management:
  - Add a memory entry.
  - Retrieve recent entries.
  - Query by time range.
  - Get memory statistics.
- Automated task execution:
  - Create tasks with priority.
  - List pending tasks.
  - Add dependencies and resolve runnable tasks.
  - Complete or fail tasks.
- Temporal automation:
  - Create one-shot timers.
  - Create recurring timers.
  - List active timers with next-trigger estimates.
  - Tick to process triggers and advance recurring timers.

**Section sources**
- [MemoryTool.cs:132-236](file://src/SiliconLife.Default/Tools/MemoryTool.cs#L132-L236)
- [TaskTool.cs:157-367](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L367)
- [TimerTool.cs:150-198](file://src/SiliconLife.Default/Tools/TimerTool.cs#L150-L198)
- [TimerTool.cs:200-260](file://src/SiliconLife.Default/Tools/TimerTool.cs#L200-L260)
- [TimerTool.cs:340-356](file://src/SiliconLife.Default/Tools/TimerTool.cs#L340-L356)
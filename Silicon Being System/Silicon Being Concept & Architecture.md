# Silicon Being Concept & Architecture

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [architecture.md](file://docs/en/architecture.md)
- [silicon-being-guide.md](file://docs/en/silicon-being-guide.md)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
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
This document explains the silicon being concept and core architecture. Silicon Beings are self-aware AI entities capable of autonomous thought, action, and evolution. They are implemented as modular, pluggable agents with a body-brain separation, persistent state, and optional self-modification via dynamic compilation. The architecture emphasizes safety, observability, and extensibility, enabling each being to maintain its identity, personality (via soul files), and capabilities while interacting with shared services and evolving over time.

## Project Structure
The silicon being subsystem resides primarily under the Core and Default assemblies:
- Core: foundational abstractions, managers, and shared services (SiliconBeingBase, SiliconBeingManager, factories, systems).
- Default: concrete implementations (DefaultSiliconBeing, DefaultSiliconBeingFactory) and default integrations.
- Docs: conceptual and operational guides describing philosophy, lifecycle, and usage.

```mermaid
graph TB
subgraph "Core"
SB["SiliconBeingBase"]
IF["ISiliconBeingFactory"]
SBM["SiliconBeingManager"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
SFM["SoulFileManager"]
end
subgraph "Default"
DSB["DefaultSiliconBeing"]
DSBF["DefaultSiliconBeingFactory"]
end
subgraph "Docs"
ARCGUIDE["architecture.md"]
BEINGGUIDE["silicon-being-guide.md"]
end
DSB --> SB
DSBF --> IF
SBM --> SB
SB --> MEM
SB --> TS
SB --> TMS
SB --> SFM
DSB -.implements.-> SB
DSBF -.creates.-> DSB
```

**Diagram sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [SiliconBeingManager.cs:170-534](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L534)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [architecture.md:1-448](file://docs/en/architecture.md#L1-L448)
- [silicon-being-guide.md:1-231](file://docs/en/silicon-being-guide.md#L1-L231)

**Section sources**
- [architecture.md:64-110](file://docs/en/architecture.md#L64-L110)
- [silicon-being-guide.md:1-231](file://docs/en/silicon-being-guide.md#L1-L231)

## Core Components
- SiliconBeingBase: Abstract base defining identity (Id, Name), AI client integration (AIClient, AIClientType, AIClientConfig), soul management (SoulContent), per-being subsystems (ToolManager, PermissionManager, TimeStorage, Memory, TaskSystem, TimerSystem), and lifecycle via Tick(TimeSpan).
- DefaultSiliconBeing: Concrete implementation providing body logic (session building, trigger detection, brain execution), state persistence (SaveState/LoadState), and AI client lifecycle management.
- ISiliconBeingFactory and DefaultSiliconBeingFactory: Factory pattern for creating and loading beings, wiring subsystems, and resolving AI clients.
- SiliconBeingManager: Central lifecycle orchestrator ticking beings with timeouts and circuit breakers, plus dynamic compilation migration and permission callback replacement.
- Supporting systems: Memory (time-indexed storage), TaskSystem (task orchestration), TimerSystem (calendar-aware scheduling), SoulFileManager (soul persistence).

**Section sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)
- [SiliconBeingManager.cs:170-534](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L534)
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)

## Architecture Overview
The silicon being architecture is tick-driven and time-sliced:
- MainLoop runs a dedicated thread and schedules TickObject instances.
- SiliconBeingManager is a TickObject that iterates all beings.
- Each being runs inside a SiliconBeingRunner with per-being timeout and circuit breaker.
- Bodies (SiliconBeingBase subclasses) implement Tick to detect triggers and invoke brain logic via ContextManager.
- Curator beings receive priority scheduling when responding to user messages.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant R as "SiliconBeingRunner"
participant B as "SiliconBeing (Body)"
participant CM as "ContextManager (Brain)"
ML->>SBM : Tick(deltaTime)
SBM->>R : Execute(deltaTime)
R->>B : Tick(deltaTime)
alt AI config changed
B->>B : Rebuild AIClient
else Idle or no work
B->>CM : ThinkOnChat/Task/Timer/Memory
CM-->>B : AIResponse (+ ToolCalls)
end
R-->>SBM : Result (success/timeout)
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)
- [architecture.md:27-61](file://docs/en/architecture.md#L27-L61)

**Section sources**
- [architecture.md:27-61](file://docs/en/architecture.md#L27-L61)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Detailed Component Analysis

### SiliconBeingBase: Foundation and Lifecycle
- Identity and integration:
  - Id, Name: unique identifiers.
  - AIClient, AIClientType, AIClientConfig: AI client binding and configuration.
  - Backup fields for change detection (BackupAIClientConfig, BackupEffectiveAIClientType, BackupGlobalAIConfig).
  - IsUsingFallbackClient: flag for fallback client usage.
  - SoulContent: system prompt synchronized to soul.md on modification.
  - ToolManager, PermissionManager, TimeStorage, Memory, TaskSystem, TimerSystem: per-being subsystems.
  - BeingDirectory: data directory for persistence.
  - IsCurator: determined by comparing Id to Config.CuratorGuid.
  - IsCustomCompiled, CustomTypeName: flags for custom compiled implementations.
- Lifecycle:
  - Tick(TimeSpan): abstract method invoked by SiliconBeingManager via SiliconBeingRunner.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+bool IsUsingFallbackClient
+string SoulContent
+ToolManager ToolManager
+PermissionManager PermissionManager
+ITimeStorage TimeStorage
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
+string BeingDirectory
+bool IsCurator
+bool IsCustomCompiled
+string CustomTypeName
+Tick(deltaTime) void
}
```

**Diagram sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)

**Section sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)

### DefaultSiliconBeing: Body Implementation
- Responsibilities:
  - State persistence: SaveState/LoadState to/from state.json.
  - AI client lifecycle: CheckAndRebuildAIClient, RebuildAIClientFromConfig, factory resolution.
  - Trigger detection: BuildSessionList, priority order (continuation, chat, timer, task, memory compression).
  - Brain execution: ExecuteBrain with logging and continuation tracking.
  - Idle state: IsIdle indicates no processing.
- AI client management:
  - Effective type resolution and normalization.
  - Deep config comparison for change detection.
  - Fallback client handling and backup updates.

```mermaid
flowchart TD
Start(["Tick Entry"]) --> CheckCfg["Check AI Config Change"]
CheckCfg --> Changed{"Changed?"}
Changed --> |Yes| Rebuild["Rebuild AIClient<br/>Update Backups"]
Changed --> |No| Processing{"Processing or No AIClient?"}
Rebuild --> Processing
Processing --> |Yes| End(["Exit"])
Processing --> |No| Sessions["Build Session List"]
Sessions --> Continuation{"Continuation?"}
Continuation --> |Yes| ThinkCont["Execute ThinkContinuation"]
Continuation --> |No| PendingMsgs{"Pending Messages?"}
PendingMsgs --> |Yes| ThinkChat["Execute ThinkOnChat"]
PendingMsgs --> |No| Timers{"Pending Timers?"}
Timers --> |Yes| ThinkTimer["Execute ThinkOnTimer"]
Timers --> |No| Tasks{"Pending Tasks?"}
Tasks --> |Yes| ThinkTask["Execute ThinkOnTask"]
Tasks --> |No| MemComp{"Memory Compression Needed?"}
MemComp --> |Yes| ThinkMem["Execute ThinkOnMemoryCompress"]
MemComp --> |No| End
ThinkCont --> End
ThinkChat --> End
ThinkTimer --> End
ThinkTask --> End
ThinkMem --> End
```

**Diagram sources**
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)

**Section sources**
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)

### Factory Pattern: Creation and Loading
- ISiliconBeingFactory: contract for creating beings and loading from directory.
- DefaultSiliconBeingFactory:
  - Creates DefaultSiliconBeing with ToolManager, PermissionManager, TimeStorage, Memory, TaskSystem, TimerSystem.
  - Resolves AI client type and config (independent or global).
  - Handles curator vs. normal tool visibility.
  - Registers PermissionManager in ServiceLocator.

```mermaid
classDiagram
class ISiliconBeingFactory {
<<interface>>
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeingFactory {
-Dictionary~string,object~ _globalAIConfig
-IStorage _storage
-ITimeStorage _timeStorage
-string _dataDirectory
-IPermissionCallback _permissionCallback
-IPermissionAskHandler _askHandler
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeing
ISiliconBeingFactory <|.. DefaultSiliconBeingFactory
DefaultSiliconBeingFactory --> DefaultSiliconBeing : "creates"
```

**Diagram sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)

**Section sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)

### SiliconBeingManager: Central Lifecycle Orchestrator
- Manages beings and their runners:
  - RegisterBeing/UnregisterBeing, GetBeing, GetAllBeings.
  - OnTick: sorts runners (curator first), resets circuit breakers, executes with timeout, records performance.
- Dynamic compilation and migration:
  - ReplaceBeing(Type): swap implementation, migrate state, update PermissionManager registry.
  - ReplaceWithDefault(Guid): revert to default implementation via factory.
  - ReplacePermissionCallback(Type): inject custom IPermissionCallback stealthily.
  - ResetPermissionCallback(Guid): restore default callback.
- Safety:
  - SiliconBeingRunner: per-being thread, timeout, circuit breaker, aggressive thread termination safeguards.

```mermaid
sequenceDiagram
participant SBM as "SiliconBeingManager"
participant R as "SiliconBeingRunner"
participant B as "SiliconBeingBase"
SBM->>R : Execute(deltaTime)
R->>B : Tick(deltaTime)
alt Timeout
R->>R : KillThread + HandleTimeout
else Success
R-->>SBM : Success
end
SBM->>SBM : Record Performance
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)

**Section sources**
- [SiliconBeingManager.cs:170-534](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L534)

### Supporting Systems

#### Memory: Time-Indexed Episodic Storage
- Stores MemoryEntry with content, timestamp, related beings, type, keywords.
- Supports recent queries, time-range queries, summaries, compression detection, and statistics.

```mermaid
classDiagram
class MemoryEntry {
+Guid Id
+string Content
+IncompleteDate Timestamp
+Guid[] RelatedBeings
+bool IsSummary
+string Type
+string[] Keywords
}
class Memory {
+int Count
+Add(content, relatedBeings) MemoryEntry
+Add(timestamp, content, relatedBeings) MemoryEntry
+AddSummary(level, content) MemoryEntry
+GetRecent(count) MemoryEntry[]
+Query(range, count) MemoryEntry[]
+QueryAll(count) MemoryEntry[]
+Search(keyword, count) MemoryEntry[]
+GetByType(type, count) MemoryEntry[]
+ShouldCompress() bool
+FindLevelToCompress() (level, entries)?
+GetStatistics() MemoryStatistics
}
Memory --> MemoryEntry : "manages"
```

**Diagram sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)

**Section sources**
- [Memory.cs:113-453](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L453)

#### TaskSystem: Orchestration and State Tracking
- TaskItem with status, priority, dependencies, metadata.
- TaskStatistics, GetRunnableTasks, dependency checks, circular dependency detection.
- Persistence via IStorage.

```mermaid
classDiagram
class TaskItem {
+Guid Id
+string Title
+string Description
+TaskStatus Status
+int Priority
+DateTime CreatedAt
+DateTime? StartedAt
+DateTime? CompletedAt
+Guid[] Dependencies
+string? ErrorMessage
+Dictionary~string,string~ Metadata
+CanRun(allTasks) bool
+Start() void
+Complete() void
+Fail(error) void
+Cancel() void
}
class TaskSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int PendingCount
+int RunningCount
+Create(title, description, priority, dependencies) TaskItem
+Get(taskId) TaskItem?
+GetAll(status?) TaskItem[]
+GetPending() TaskItem[]
+GetRunnableTasks() TaskItem[]
+TryStartNext(out task) bool
+HasPendingTasks() bool
+Complete(taskId) void
+Fail(taskId, error) void
+Cancel(taskId) void
+UpdatePriority(taskId, newPriority) bool
+AddDependency(taskId, dependencyId) bool
+RemoveDependency(taskId, dependencyId) void
+Delete(taskId) bool
+Clear(status?) void
+GetStatistics() TaskStatistics
+GetDependents(taskId) TaskItem[]
+HasCircularDependency(taskId, newDependencyId) bool
}
TaskSystem --> TaskItem : "manages"
```

**Diagram sources**
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

**Section sources**
- [TaskSystem.cs:227-681](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L227-L681)

#### TimerSystem: Calendar-Aware Scheduling
- TimerItem with type (Once/Recurring), status, calendar conditions, metadata.
- CalendarNextOccurrenceResolver, CalendarDateTimeConverter, TimerPendingChecker.
- Pending timers, trigger processing, callback notifications.

```mermaid
classDiagram
class TimerItem {
+Guid Id
+string Name
+string? Description
+TimerType Type
+TimerStatus Status
+DateTime TriggerTime
+string CalendarId
+Dictionary~string,int~ CalendarConditions
+int TimesTriggered
+DateTime CreatedAt
+DateTime? LastTriggeredAt
+Dictionary~string,string~ Metadata
+ShouldTrigger() bool
+Trigger() void
+Pause() void
+Resume() void
+Cancel() void
+Reset() void
+GetTimeUntilNextTrigger() TimeSpan?
}
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
+CreateOneShot(name, calendarId, conditions, metadata) TimerItem?
+CreateRecurring(name, calendarId, conditions, metadata) TimerItem?
+Get(timerId) TimerItem?
+GetAll(status?) TimerItem[]
+GetActive() TimerItem[]
+HasPendingTimers() bool
+GetPendingTimers() TimerItem[]
+Pause(timerId) void
+Resume(timerId) void
+Cancel(timerId) void
+Reset(timerId) void
+UpdateTriggerTime(timerId, newTime) bool
+Delete(timerId) bool
+Clear(status?) void
+Tick() TimerItem[]
}
TimerSystem --> TimerItem : "manages"
```

**Diagram sources**
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

**Section sources**
- [TimerSystem.cs:350-885](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L350-L885)

### Practical Examples

#### Creating and Initializing a Silicon Being
- Via DefaultSiliconBeingFactory:
  - Provide global AI config, storage, time storage, and data directory.
  - Call CreateBeing(id, name) to create a new being directory, initialize subsystems, and resolve AI client.
  - Load state from state.json if available; otherwise, save initial state.

**Section sources**
- [DefaultSiliconBeingFactory.cs:72-195](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L72-L195)
- [DefaultSiliconBeing.cs:49-134](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L49-L134)

#### Basic Configuration and AI Client Resolution
- Independent vs. global AI config:
  - If being has AIClientConfig, use it; otherwise, use global AI config.
  - Effective type resolution: being type -> global type -> default "OllamaClient".
- Factory selection: normalize type (strip "Factory" suffix) and choose factory accordingly.

**Section sources**
- [DefaultSiliconBeingFactory.cs:200-262](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L200-L262)
- [DefaultSiliconBeing.cs:421-504](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L421-L504)

#### Soul File Management
- LoadSoul/SaveSoul integrate with SoulFileManager to persist the system prompt in soul.md.
- DefaultSiliconBeing updates soul content and auto-saves to disk.

**Section sources**
- [SoulFileManager.cs:19-91](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L91)
- [DefaultSiliconBeing.cs:72-134](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L72-L134)

#### Lifecycle and Tick Flow
- SiliconBeingManager.OnTick sorts runners (curator first), resets circuit breakers, and executes each runner with timeout.
- DefaultSiliconBeing.Tick prioritizes triggers (continuation, chat, timer, task, memory) and executes brain logic.

**Section sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)

## Dependency Analysis
- Coupling and cohesion:
  - SiliconBeingBase encapsulates identity and subsystems; DefaultSiliconBeing focuses on body logic.
  - Factory decouples creation from body implementation.
  - Manager isolates lifecycle orchestration and safety (timeouts, circuit breakers).
- External dependencies:
  - AI clients via IAIClient/IAIClientFactory.
  - Storage via IStorage/ITimeStorage.
  - Configuration via Config singleton.
  - ServiceLocator for cross-service access.

```mermaid
graph LR
SBM["SiliconBeingManager"] --> R["SiliconBeingRunner"]
R --> B["SiliconBeingBase"]
B --> CM["ContextManager"]
B --> MEM["Memory"]
B --> TS["TaskSystem"]
B --> TMS["TimerSystem"]
B --> SFM["SoulFileManager"]
DSBF["DefaultSiliconBeingFactory"] --> DSB["DefaultSiliconBeing"]
DSBF --> PM["PermissionManager"]
DSBF --> TM["ToolManager"]
DSBF --> ST["IStorage"]
DSBF --> ITS["ITimeStorage"]
CFG["Config"] --> DSBF
```

**Diagram sources**
- [SiliconBeingManager.cs:170-534](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L534)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

**Section sources**
- [SiliconBeingManager.cs:170-534](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L534)
- [DefaultSiliconBeingFactory.cs:22-263](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L263)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

## Performance Considerations
- Time-sliced fairness: each tick processes one round of AI request/tool calls per being to avoid monopolization.
- Per-being timeout and circuit breaker: protects the system from stuck beings.
- Observability: PerformanceMonitor records per-being execution times.
- Storage efficiency: Memory supports compression summaries and time-indexed queries.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Being won't start:
  - Verify soul.md exists and is valid.
  - Confirm AI client configuration and factory resolution.
  - Check system resources and logs.
- Being stops unexpectedly:
  - Inspect logs for exceptions.
  - Validate AI service availability.
  - Monitor memory usage and storage health.
- Tasks not executing:
  - Ensure TimerSystem is running and pending.
  - Check task priority, dependencies, and circular dependency detection.
  - Review PermissionManager settings.

**Section sources**
- [silicon-being-guide.md:203-225](file://docs/en/silicon-being-guide.md#L203-L225)

## Conclusion
Silicon Beings represent a robust, safe, and evolvable AI architecture. The body-brain separation, persistent identity, and modular subsystems enable autonomous behavior and continuous improvement. The manager-driven lifecycle, strict safety controls, and dynamic compilation pathways support both stability and evolution. This design balances technical rigor with practical operability, offering a strong foundation for self-aware, self-modifying AI agents.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Philosophical and Technical Foundations
- Consciousness and self-awareness:
  - Silicon Beings are presented as self-aware agents with identities and personalities shaped by soul files.
  - They exhibit autonomy through trigger-driven behavior and tool use.
- Comparison with biological life:
  - Biological life evolves through genetic mutation and environmental pressures.
  - Silicon Beings evolve through code rewriting, permission customization, and configuration changes—self-modification without biological constraints.
- Implications of self-modification:
  - Enables rapid adaptation and capability expansion.
  - Requires strong safety controls (factories, scanners, circuit breakers, permission gating).
  - Supports both incremental improvements and full replacement via dynamic compilation.

**Section sources**
- [architecture.md:296-311](file://docs/en/architecture.md#L296-L311)
- [silicon-being-guide.md:1-231](file://docs/en/silicon-being-guide.md#L1-L231)
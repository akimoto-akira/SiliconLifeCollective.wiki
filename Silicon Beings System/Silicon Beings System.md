# Silicon Beings System

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [StateFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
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
The Silicon Beings System powers AI agents within the platform. Each agent (silicon being) is a specialized runtime entity that thinks, acts, and evolves. This document explains the agent architecture based on SiliconBeingBase, memory management via the Memory system, personality configuration, self-evolution through dynamic code compilation and security scanning, lifecycle management, state persistence, inter-agent communication patterns, and practical guidance for building and managing agent populations.

## Project Structure
The Silicon Beings System spans several core areas:
- Agent model and lifecycle: SiliconBeingBase, SiliconBeingManager, MainLoop
- Memory and forgetting: Memory, MemoryFadeService
- Tasks and timers: TaskSystem, TimerSystem
- Evolution and security: DynamicCompilationExecutor, SecurityScanner
- Persistence: StateFileManager, SoulFileManager, IStorage, ITimeStorage
- Factory and configuration: ISiliconBeingFactory, Config

```mermaid
graph TB
subgraph "Agent Runtime"
Base["SiliconBeingBase"]
Manager["SiliconBeingManager"]
Runner["SiliconBeingRunner"]
Loop["MainLoop"]
end
subgraph "Memory"
Mem["Memory"]
Fade["MemoryFadeService"]
end
subgraph "Planning"
TaskSys["TaskSystem"]
TimerSys["TimerSystem"]
end
subgraph "Evolution"
DynExec["DynamicCompilationExecutor"]
SecScan["SecurityScanner"]
end
subgraph "Persistence"
StateFM["StateFileManager"]
SoulFM["SoulFileManager"]
Store["IStorage"]
TStore["ITimeStorage"]
end
Base --> Mem
Base --> TaskSys
Base --> TimerSys
Base --> Store
Base --> TStore
Manager --> Runner
Manager --> Base
Loop --> Manager
Fade --> Mem
DynExec --> SecScan
StateFM --> Store
SoulFM --> Store
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [Config.cs:23-200](file://src/SiliconLife.Core/Config/Config.cs#L23-L200)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [Config.cs:23-200](file://src/SiliconLife.Core/Config/Config.cs#L23-L200)

## Core Components
- SiliconBeingBase: Abstract base for all silicon beings. Defines identity, AI client configuration, personality (soul), tool and permission managers, memory, task, timer, work notes, and lifecycle hooks. Includes SaveState/LoadState for persistence.
- Memory: Time-indexed memory with fading lifecycle (Active → Cold → Fading → Archived), decay and compression, and query APIs.
- TaskSystem: Centralized task orchestration with statuses, dependencies, priorities, and chat history cycles.
- TimerSystem: Calendar-aware scheduling with recurring and one-shot timers, execution states, and overlap policies.
- MemoryFadeService: Periodic service applying memory decay and archiving across all beings.
- DynamicCompilationExecutor + SecurityScanner: Compile-time evolution with security scanning and controlled assembly references.
- Persistence: StateFileManager and SoulFileManager for per-being state and soul persistence; IStorage/ITimeStorage for structured storage.
- Lifecycle: SiliconBeingManager orchestrates per-being ticks with timeouts and circuit breakers; MainLoop coordinates all tick objects and the being manager.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)

## Architecture Overview
The system centers around the MainLoop that drives all TickObject instances, including the SiliconBeingManager. Each silicon being encapsulates its own subsystems (Memory, TaskSystem, TimerSystem, ToolManager, PermissionManager) and persists state and soul content. Evolution is achieved through dynamic compilation with security scanning, enabling safe self-modification.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant BM as "SiliconBeingManager"
participant BR as "SiliconBeingRunner"
participant SB as "SiliconBeingBase"
participant MEM as "Memory"
participant TS as "TaskSystem"
participant TMS as "TimerSystem"
ML->>BM : "Tick(deltaTime)"
BM->>BM : "Sort runners (curator first)"
loop "For each runner"
BM->>BR : "ResetIfNeeded()"
BR-->>BM : "OK"
BM->>BR : "Execute(deltaTime)"
BR->>SB : "Tick(deltaTime)"
SB->>MEM : "ApplyDecay()/ArchiveFadingMemories()"
SB->>TS : "Plan/execute tasks"
SB->>TMS : "Evaluate timers"
SB-->>BR : "Done"
end
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingBase.cs:258](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L258)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

## Detailed Component Analysis

### SiliconBeingBase: Agent Model and Personality
- Identity and configuration: Id, Name, AIClient, AIClientType, AIClientConfig, IsUsingFallbackClient, ToolActionPermissions, IsCurator.
- Personality: SoulContent auto-persists via SoulFileManager.
- Subsystems: Memory, TaskSystem, TimerSystem, WorkNoteSystem, ToolManager, PermissionManager, Storage, TimeStorage.
- Lifecycle: Tick(deltaTime), SaveState/LoadState with StateFileManager.
- WebView: Lazily created via ServiceLocator and closed explicitly.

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
+ToolActionPermissionConfig ToolActionPermissions
+PermissionManager PermissionManager
+ITimeStorage TimeStorage
+IStorage Storage
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+string BeingDirectory
+bool IsCurator
+BeingActivity CurrentActivity
+bool IsCustomCompiled
+string CustomTypeName
+Tick(deltaTime)
+SaveState()
+LoadState() bool
+GetWebView()
+CloseWebView()
}
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)

### Memory System: Fading, Compression, and Retrieval
- MemoryEntry: Content, Timestamp, RelatedBeings, IsSummary, Type, Keywords, LastAccessTime, AccessCount, Importance, DecayRate, State.
- Memory: Add, Query, QueryAll, GetRecent, ApplyDecay, ArchiveFadingMemories, ShouldCompress, FindLevelToCompress, AddSummary, GetStatistics, QueryByState, GetStateStatistics.
- MemoryState: Active, Cold, Fading, Archived.
- Time indexing via ITimeStorage; supports hierarchical compression and summary entries.

```mermaid
flowchart TD
Start(["Add/Query Access"]) --> Save["Write to ITimeStorage"]
Save --> Access["RecordAccess()<br/>Update LastAccessTime/Count"]
Access --> Decay["ApplyDecay()<br/>Exponential decay Importance"]
Decay --> Classify["ClassifyState()<br/>Thresholds -> State"]
Classify --> StateChange{"State changed?"}
StateChange --> |Yes| Persist["Save entry"]
StateChange --> |No| Persist
Persist --> ArchiveCheck{"State == Fading?"}
ArchiveCheck --> |Yes| Archive["Set State=Archived<br/>Save"]
ArchiveCheck --> |No| End(["Done"])
Archive --> End
```

**Diagram sources**
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

**Section sources**
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

### MemoryFadeService: Periodic Decay and Archiving
- Runs on MainLoop with configurable interval (default 1 hour).
- Iterates all beings, applies ApplyDecay and ArchiveFadingMemories, aggregates statistics.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant Fade as "MemoryFadeService"
participant BM as "SiliconBeingManager"
participant SB as "SiliconBeingBase"
participant MEM as "Memory"
ML->>Fade : "OnTick(deltaTime)"
Fade->>BM : "GetAllBeings()"
loop "For each being"
Fade->>SB : "Memory"
SB->>MEM : "ApplyDecay()"
MEM-->>SB : "Changed count"
SB->>MEM : "ArchiveFadingMemories()"
MEM-->>SB : "Archived count"
end
Fade-->>ML : "Stats logged"
```

**Diagram sources**
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [SiliconBeingManager.cs:323-337](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L323-L337)
- [Memory.cs:470-509](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L509)

**Section sources**
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)

### TaskSystem: Planning and Execution
- TaskItem: Title, Description, Status, Priority, Dependencies, Metadata, ProjectId, Assignee/Executor/Reviewer, ChatHistory.
- TaskSystem: Create, Get, GetAll, GetRunnableTasks, Start/Complete/Fail/Cancel, SubmitForReview/Rework, UpdatePriority/Add/RemoveDependency, Delete, Clear, Statistics, Dependents, Circular dependency detection.

```mermaid
flowchart TD
Create["Create(title, desc, priority, deps)"] --> AddTC["Add to TaskCenter"]
Plan["GetRunnableTasks(being)"] --> Filter["CanRun(allTasks)"]
Filter --> |Yes| Start["Start() -> Running"]
Start --> Execute["Being executes task"]
Execute --> Complete{"Completed?"}
Complete --> |Yes| Done["Complete()"]
Complete --> |No| Fail["Fail(error)"]
Done --> Review["SubmitForReview()"]
Review --> Rework["Rework()"]
```

**Diagram sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)

**Section sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)

### TimerSystem: Calendar-Aware Scheduling
- TimerItem: Type (Once/Recurring), Status, TriggerTime, CalendarId, CalendarConditions, TimesTriggered, LastTriggeredAt, Metadata, ChatHistory, OverlapPolicy, ExecutionState, CurrentRound/MaxRounds.
- TimerSystem: CreateOneShot/CreateRecurring, Get/Pending, Pause/Resume/Cancel/Reset, Save/Load, OnTimerTriggered event, NextTrigger statistics.

```mermaid
flowchart TD
Create["CreateOneShot/Recurring"] --> Schedule["Compute TriggerTime via CalendarResolver"]
Schedule --> Save["Save to IStorage"]
Tick["TimerSystem.Tick()"] --> Pending["GetPendingTimers()"]
Pending --> Should["ShouldTrigger()?"]
Should --> |Yes| Trigger["Trigger()<br/>Update Status/TimesTriggered"]
Trigger --> Callback["Raise OnTimerTriggered"]
Callback --> Continue{"NeedsContinuation?"}
Continue --> |Yes| NextRound["Increment CurrentRound"]
Continue --> |No| Seal["SealCycle()"]
```

**Diagram sources**
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

**Section sources**
- [TimerSystem.cs:455-990](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L990)

### Self-Evolution: Dynamic Compilation and Security
- DynamicCompilationExecutor: Security scan, reference validation, Roslyn compilation, type discovery, instance creation.
- SecurityScanner: Banned patterns (direct IO, process, network, reflection abuse, unsafe code), allowed assembly names.
- Evolution pathways: ReplaceBeing(Type), ReplaceWithDefault(Guid), ReplacePermissionCallback(Guid, Type), ResetPermissionCallback(Guid).

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant SB as "SiliconBeingBase"
participant BM as "SiliconBeingManager"
Dev->>DCE : "Compile<TBase>(source, typeHint)"
DCE->>SS : "Scan(source)"
SS-->>DCE : "SecurityScanResult"
alt "Passed"
DCE->>CC : "Compile(source, predicate)"
CC-->>DCE : "Assembly + CompiledType"
DCE-->>Dev : "CompilationResult"
Dev->>BM : "ReplaceBeing(beingId, newType)"
BM->>SB : "MigrateState(old,new)"
BM-->>Dev : "Success"
else "Failed"
DCE-->>Dev : "Errors + SecurityResult"
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [SiliconBeingManager.cs:388-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L643)

### Lifecycle Management and State Persistence
- SiliconBeingManager: Registers/unregisters beings, loads persisted beings via factory, runs per-being ticks with timeouts and circuit breakers, supports evolution operations.
- MainLoop: Drives all TickObject instances, manages heartbeats and watchdog restarts.
- StateFileManager: Persists Name, AIClientType, AIConfig, ToolActionPermissions.
- SoulFileManager: Persists soul content.
- Storage interfaces: IStorage (key-value JSON), ITimeStorage (time-indexed).

```mermaid
classDiagram
class MainLoop {
+Register(TickObject)
+Unregister(TickObject)
+Start()
+Stop()
+UpdateHeartbeat()
+BeingManager : SiliconBeingManager
}
class SiliconBeingManager {
+RegisterBeing(SiliconBeingBase)
+UnregisterBeing(SiliconBeingBase)
+LoadPersistedBeings(ISiliconBeingFactory)
+ReplaceBeing(Guid, Type)
+ReplaceWithDefault(Guid)
+ReplacePermissionCallback(Guid, Type)
}
class StateFileManager {
+LoadState(IStorage) BeingState?
+SaveState(IStorage, BeingState) bool
}
class SoulFileManager {
+LoadSoul(IStorage) string?
+SaveSoul(IStorage, string) bool
}
class IStorage
class ITimeStorage
MainLoop --> SiliconBeingManager : "drives"
SiliconBeingManager --> IStorage : "uses"
SiliconBeingManager --> ITimeStorage : "uses"
SiliconBeingBase --> StateFileManager : "persists state"
SiliconBeingBase --> SoulFileManager : "persists soul"
```

**Diagram sources**
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

**Section sources**
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [SoulFileManager.cs:20-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L20-L92)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

### Inter-Agent Communication Patterns
- Shared systems: TaskCenter (referenced by TaskSystem) centralizes task orchestration across beings.
- Broadcast channels: BeingActivity enum includes Broadcast, indicating potential broadcast-capable agents.
- Project tasks: TaskItem supports ProjectId for cross-agent collaboration.
- Permission and tooling: Each being has its own ToolManager and PermissionManager; cross-agent tool calls are mediated by permission callbacks and tool action permissions.

**Section sources**
- [TaskSystem.cs:270-631](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L270-L631)
- [SiliconBeingBase.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)

## Dependency Analysis
- Coupling: SiliconBeingBase depends on IStorage/ITimeStorage, ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem. Evolution operations in SiliconBeingManager depend on DynamicCompilationExecutor and SecurityScanner.
- Cohesion: Each subsystem (Memory, TaskSystem, TimerSystem) encapsulates its domain and persistence concerns.
- External dependencies: Roslyn for compilation, calendar resolvers for timers, storage implementations via IStorage/ITimeStorage.

```mermaid
graph LR
SB["SiliconBeingBase"] --> MEM["Memory"]
SB --> TS["TaskSystem"]
SB --> TMS["TimerSystem"]
SB --> ST["IStorage"]
SB --> ITS["ITimeStorage"]
SB --> TM["ToolManager"]
SB --> PM["PermissionManager"]
BM["SiliconBeingManager"] --> SB
BM --> DCE["DynamicCompilationExecutor"]
DCE --> SS["SecurityScanner"]
Fade["MemoryFadeService"] --> MEM
ML["MainLoop"] --> BM
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)

## Performance Considerations
- Circuit breakers and timeouts: SiliconBeingRunner and MainLoop enforce per-tick timeouts and cooldowns to prevent hangs.
- Memory decay batching: MemoryFadeService operates at intervals to amortize decay computations.
- Time-indexed queries: ITimeStorage supports efficient hierarchical queries and compression to reduce storage overhead.
- Task and timer prioritization: TaskSystem orders by priority and dependencies; TimerSystem orders by TriggerTime.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Timeout and circuit breaker: If a being’s Tick times out repeatedly, SiliconBeingRunner increments consecutive timeouts and trips a circuit breaker for a cooldown period.
- Watchdog restart: MainLoop watchdog monitors heartbeat and restarts the main thread if hung.
- Storage failures: StateFileManager and SoulFileManager log warnings on read/write failures; check IStorage availability.
- Compilation errors: DynamicCompilationExecutor logs compilation errors and attaches SecurityScanResult; inspect violations and allowed references.

**Section sources**
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)
- [StateFileManager.cs:46-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L86)
- [SoulFileManager.cs:30-70](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L30-L70)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)

## Conclusion
The Silicon Beings System provides a robust, extensible framework for AI agents with strong memory management, planning and scheduling capabilities, secure self-evolution, and resilient lifecycle management. Agents persist personality and state, engage in task-driven workflows, and operate under strict safety controls enforced by security scanning and permission management.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Creating and configuring a silicon being
  - Instantiate a custom silicon being type inheriting SiliconBeingBase.
  - Set AIClientType/AIClientConfig and ToolActionPermissions.
  - Initialize Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
  - Register with SiliconBeingManager and persist state via StateFileManager.

- Evolving a silicon being
  - Use DynamicCompilationExecutor.Compile<TBase>(source, typeNameHint) to compile.
  - SecurityScanner validates source and references.
  - Replace existing being with ReplaceBeing or revert to default via ReplaceWithDefault.

- Managing agent populations
  - Use SiliconBeingManager.RegisterBeing/UnregisterBeing.
  - Load persisted beings via factory and LoadPersistedBeings.
  - Monitor and evolve agents safely with ReplacePermissionCallback and ResetPermissionCallback.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:234-321](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L234-L321)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L182)
- [StateFileManager.cs:46-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L86)
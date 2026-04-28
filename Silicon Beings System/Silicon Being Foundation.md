# Silicon Being Foundation

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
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
This document explains the silicon being foundation: the abstract base class SiliconBeingBase and its core responsibilities, the factory pattern used to instantiate silicon beings, and the tick-based execution model. It also documents the fundamental properties (Id, Name, AIClient integration), system components (ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem), the IsCurator and IsIdle abstractions, and practical examples of creation, configuration, and lifecycle management. Finally, it outlines the relationship between silicon beings and the broader system architecture.

## Project Structure
The silicon being foundation spans the core runtime and common implementations:
- Core abstractions and managers live under SiliconLife.Core/SiliconBeing
- Default implementations and factories live under SiliconLife.Common/SiliconBeing
- Runtime tick orchestration is provided by SiliconLife.Core/Runtime
- Configuration and service location are provided by SiliconLife.Core/Config and SiliconLife.Core/ServiceLocator

```mermaid
graph TB
subgraph "Core"
SB["SiliconBeingBase"]
IF["ISiliconBeingFactory"]
SBM["SiliconBeingManager"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
WNS["WorkNoteSystem"]
TO["TickObject"]
end
subgraph "Common"
DSBF["DefaultSiliconBeingFactory"]
DSB["DefaultSiliconBeing"]
end
subgraph "Runtime"
CFG["Config"]
SL["ServiceLocator"]
end
DSBF --> SB
DSB --> SB
SBM --> SB
SB --> MEM
SB --> TS
SB --> TMS
SB --> WNS
SBM --> TO
SBM --> CFG
SBM --> SL
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [TaskSystem.cs:242-299](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L299)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)

## Core Components
This section documents the essential building blocks of the silicon being foundation.

- SiliconBeingBase: Abstract base class defining identity (Id, Name), AI client integration (AIClient, AIClientType, AIClientConfig), soul management (SoulContent), and system components (ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem). It exposes IsCurator and IsIdle abstractions and defines the Tick contract for the tick-based execution model.

- DefaultSiliconBeing: Concrete implementation of SiliconBeingBase that orchestrates per-tick logic, including AI client change detection and rebuild, session-based chat processing, timer step execution, task execution, and memory compression.

- ISiliconBeingFactory and DefaultSiliconBeingFactory: Factory interface and default implementation that create silicon beings, configure their ToolManager and PermissionManager, build AI clients, and initialize per-being storage and systems.

- SiliconBeingManager: Central manager that registers beings, executes their Tick on a temporary thread per invocation with timeout handling, and supports dynamic compilation replacement and migration.

- System components:
  - Memory: Time-indexed memory storage with compression and retrieval.
  - TaskSystem: Task lifecycle management with dependencies, priorities, and persistence.
  - TimerSystem: Calendar-aware timer scheduling with recurring and one-shot timers.
  - WorkNoteSystem: Page-based work notes with CRUD, listing, directory generation, and search.

- Runtime and configuration:
  - TickObject: Base class for tickable objects integrated with MainLoop.
  - Config: Singleton configuration manager.
  - ServiceLocator: Central registry for services and per-being PermissionManager instances.

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [TaskSystem.cs:242-299](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L299)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

## Architecture Overview
The silicon being foundation follows a modular, factory-driven architecture with a tick-based execution model. Each silicon being is an autonomous actor with its own systems and state, orchestrated by the SiliconBeingManager. The factory ensures consistent initialization of tools, permissions, storage, and AI clients. The runtime integrates with MainLoop via TickObject, while configuration and service location provide centralized access to shared resources.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant R as "SiliconBeingRunner"
participant B as "SiliconBeingBase"
participant CFG as "Config"
ML->>SBM : "Tick(deltaTime)"
SBM->>SBM : "Sort by IsCurator"
loop "For each runner"
SBM->>R : "Execute(deltaTime)"
R->>CFG : "Read TickTimeout/MaxTimeoutCount"
R->>B : "Tick(deltaTime)"
B-->>R : "Return after timeout or completion"
R-->>SBM : "Result"
end
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingBase.cs:173-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L173-L174)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [TickObject.cs:54-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L54-L76)

## Detailed Component Analysis

### SiliconBeingBase: Abstract Base Class
Responsibilities:
- Identity: Id and Name are immutable after construction.
- AI integration: AIClient, AIClientType, AIClientConfig, and IsUsingFallbackClient enable flexible AI client selection and change detection.
- Soul management: SoulContent auto-saves to disk via SoulFileManager when modified.
- System components: Each silicon being owns ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
- Curator identification: IsCurator compares Id to Config.CuratorGuid.
- Lifecycle: IsIdle is abstract; Tick(deltaTime) is the per-tick hook executed by SiliconBeingManager.

Key properties and methods:
- Id, Name, AIClient, AIClientType, AIClientConfig, IsUsingFallbackClient, SoulContent, ToolManager, PermissionManager, TimeStorage, Memory, TaskSystem, TimerSystem, WorkNoteSystem, BeingDirectory, IsCurator, IsIdle, Tick(TimeSpan).

Change detection and backups:
- BackupAIClientConfig, BackupEffectiveAIClientType, BackupGlobalAIConfig track previous values to detect AI configuration changes.

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)

### DefaultSiliconBeing: Concrete Implementation
Responsibilities:
- Implements IsIdle as the inverse of an internal _isProcessing flag.
- Orchestrates per-tick logic with a strict priority order: AI config change rebuild, continuation, chat, timer step, task, memory compression.
- Manages AI client lifecycle: checks for configuration changes, rebuilds clients, and handles fallback restoration.
- Builds session lists across chat sessions with the user and other beings.
- Executes brain scenes via ContextManager and logs outcomes.
- Provides WebView access on demand for browser operations.

Per-tick flow:
- CheckAndRebuildAIClient: early exit if client was rebuilt.
- _isProcessing guard: skip if busy or no AI client.
- Build session list and process in priority order.
- Timer processing: one timer per tick with step-by-step execution.
- Task processing: runnable tasks prioritized by priority and creation time.
- Memory compression: triggers compression when needed.

AI client change detection:
- Deep comparison of dictionaries and effective client type resolution.
- Rebuilds client from either independent or global configuration.

**Section sources**
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [DefaultSiliconBeing.cs:352-482](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L352-L482)

### Factory Pattern: ISiliconBeingFactory and DefaultSiliconBeingFactory
Responsibilities:
- CreateBeing(id, name): Ensures a per-being directory, loads or saves state, creates AI client, ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
- LoadBeing(beingDirectory): Loads a being from disk, restoring state and AI client configuration.
- Tool scanning: Curators receive all tools; others receive non-curator tools.
- AI client creation: Chooses factory based on effective client type (independent or global), with normalization of type names.

Factory initialization:
- Accepts global AI configuration, storage, time storage, and optional permission callback and ask handler.
- Creates per-being storage and time storage directories.

**Section sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [DefaultSiliconBeingFactory.cs:206-268](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L206-L268)

### SiliconBeingManager: Tick-Based Orchestration
Responsibilities:
- Registers and unregisters silicon beings.
- Executes Tick on each being sequentially, with curator-first priority.
- Wraps each Tick in a SiliconBeingRunner that:
  - Runs on a temporary thread.
  - Applies timeout based on Config.TickTimeout.
  - Implements a circuit breaker after MaxTimeoutCount consecutive timeouts.
  - Records performance metrics via MainLoop.PerformanceMonitor.
- Supports dynamic compilation replacement and migration:
  - ReplaceBeing(type): replaces implementation with a compiled type and migrates state.
  - ReplaceWithDefault(factory): reverts to default implementation via factory.
  - ReplacePermissionCallback(type): injects a compiled IPermissionCallback stealthily.
  - ResetPermissionCallback(): resets to system default.

State migration:
- Copies AIClient, SoulContent, ToolManager, and selected systems from old to new being.
- Replaces PermissionManager with a new instance preserving ACL, custom callback, and ask handler.

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)
- [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)

### System Components

#### Memory
- Stores MemoryEntry objects with timestamps, related beings, type, and keywords.
- Provides recent retrieval, time-range queries, statistics, and compression detection.
- Compression operates hierarchically by year, month, day, hour, minute levels, using summary entries to reduce storage.

Key capabilities:
- Add(content, relatedBeings), Add(timestamp, content, relatedBeings), AddSummary(level, content).
- Query(range, count), QueryAll(count), GetRecent(count).
- ShouldCompress(out compressData), FindLevelToCompress().
- GetMemoryContextForChat() for injecting compressed context into chat.

**Section sources**
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [Memory.cs:312-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L320)
- [Memory.cs:328-536](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L328-L536)
- [Memory.cs:616-676](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L676)

#### TaskSystem
- Manages TaskItem lifecycles: Pending, Running, Completed, Failed, Cancelled.
- Supports dependencies, priorities, assignees, metadata, and project scoping.
- Provides runnable task discovery, statistics, and circular dependency detection.

Key capabilities:
- Create(title, description, priority, dependencies), Get(id), GetAll(status), GetPending(), GetRunnableTasks().
- TryStartNext(out task), Start(id), Complete(id), Fail(id, error), Cancel(id).
- UpdatePriority(id, newPriority), AddDependency(id, dependencyId), RemoveDependency(id, dependencyId), Delete(id).
- Clear(status), GetDependents(id), HasCircularDependency(id, newDependencyId).

**Section sources**
- [TaskSystem.cs:242-299](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L299)
- [TaskSystem.cs:410-458](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L410-L458)
- [TaskSystem.cs:670-717](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L670-L717)

#### TimerSystem
- Schedules timers using calendar-based conditions via resolvers, converters, and pending checkers.
- Supports OneShot and Recurring timers with execution state tracking and step limits.
- Emits OnTimerTriggered events enriched with calendar context.

Key capabilities:
- CreateOneShot(name, calendarId, componentConditions, metadata), CreateRecurring(name, calendarId, componentConditions, metadata).
- Get(id), GetAll(status), GetActive(), GetPendingTimers(), HasPendingTimers().
- Pause(id), Resume(id), Cancel(id), Reset(id), UpdateTriggerTime(id, newTime), Delete(id), Clear(status).
- Tick(): returns triggered timers and advances recurring timers.

**Section sources**
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [TimerSystem.cs:599-668](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L599-L668)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)

#### WorkNoteSystem
- Manages page-based work notes with CRUD, listing, directory generation, and keyword search.
- Supports owner types (SiliconBeing vs Project) and visibility levels (Private, Public, Shared).
- Relies on IWorkNoteStorage for persistence.

Key capabilities:
- CreateNote(summary, content, keywords, visibility, authorGuid), ReadNote(pageNumber/id), UpdateNote(pageNumber, ...), DeleteNote(pageNumber).
- ListNotes(), GenerateDirectory(), SearchNotes(keyword, maxCount).

**Section sources**
- [WorkNoteSystem.cs:21-59](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L59)
- [WorkNoteSystem.cs:70-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L102)
- [WorkNoteSystem.cs:195-224](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L195-L224)
- [WorkNoteEntry.cs:20-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L102)

### Tick-Based Execution Model
- TickObject: Base class that accumulates deltaTime and invokes OnTick when the configured interval elapses. Constructors can auto-register with MainLoop.
- SiliconBeingManager: Extends TickObject and implements OnTick to iterate registered beings, sort by IsCurator, and execute each with a runner that enforces timeouts and circuit breaking.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime) void
#OnTick(deltaTime) void
}
class SiliconBeingManager {
+Start() void
+Stop() void
+RegisterBeing(being) void
+UnregisterBeing(being) void
+GetBeing(beingId) SiliconBeingBase
+GetAllBeings() SiliconBeingBase[]
#OnTick(deltaTime) void
}
class SiliconBeingBase {
+Guid Id
+string Name
+bool IsCurator
+bool IsIdle
+void Tick(deltaTime)
}
SiliconBeingManager --|> TickObject
SiliconBeingManager --> SiliconBeingBase : "executes"
```

**Diagram sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)

**Section sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

### Practical Examples

- Creating a silicon being:
  - Use DefaultSiliconBeingFactory.CreateBeing(id, name) to create a new being with a dedicated directory, AI client, ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
  - The factory scans assemblies to populate tools, respecting curator privileges.

- Loading a silicon being:
  - Use DefaultSiliconBeingFactory.LoadBeing(beingDirectory) to restore a being from disk, including state and AI configuration.

- Configuring AI client:
  - Set AIClientConfig and AIClientType on the being; DefaultSiliconBeingFactory resolves effective client type and builds the appropriate IAIClientFactory.
  - DefaultSiliconBeing periodically rebuilds the AI client when configuration changes.

- Managing tasks and timers:
  - Use TaskSystem to create, prioritize, and execute tasks; TaskSystem.GetRunnableTasks() determines next actions.
  - Use TimerSystem to schedule OneShot and Recurring timers; TimerSystem.Tick() returns triggered timers and advances recurring ones.

- Using Memory and WorkNotes:
  - Memory.Add(...) and Memory.Query(...) manage time-indexed memory; Memory.ShouldCompress(...) drives periodic compression.
  - WorkNoteSystem.CreateNote(...), ReadNote(...), UpdateNote(...), and SearchNotes(...) manage page-based notes.

- Lifecycle management:
  - Register beings with SiliconBeingManager.RegisterBeing(being) and let SiliconBeingManager handle Tick execution.
  - ReplaceWithDefault or ReplaceBeing to migrate to a new implementation while preserving state.
  - ReplacePermissionCallback to inject a compiled permission callback for a specific being.

**Section sources**
- [DefaultSiliconBeingFactory.cs:74-89](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L89)
- [DefaultSiliconBeingFactory.cs:96-115](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L96-L115)
- [DefaultSiliconBeingFactory.cs:206-268](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L206-L268)
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)
- [TaskSystem.cs:410-458](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L410-L458)
- [TimerSystem.cs:899-970](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L899-L970)
- [Memory.cs:160-210](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L160-L210)
- [WorkNoteSystem.cs:70-102](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L70-L102)
- [SiliconBeingManager.cs:216-238](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L238)
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)

## Dependency Analysis
The silicon being foundation exhibits clear separation of concerns:
- SiliconBeingBase defines the contract and shared properties.
- DefaultSiliconBeingFactory encapsulates creation and configuration logic.
- DefaultSiliconBeing implements the tick logic and orchestrates subsystems.
- SiliconBeingManager coordinates execution and lifecycle transitions.
- System components (Memory, TaskSystem, TimerSystem, WorkNoteSystem) are owned by each being and rely on storage abstractions.
- Runtime and configuration (TickObject, Config, ServiceLocator) provide cross-cutting infrastructure.

```mermaid
graph LR
DSBF["DefaultSiliconBeingFactory"] --> DSB["DefaultSiliconBeing"]
DSBF --> SB["SiliconBeingBase"]
DSB --> MEM["Memory"]
DSB --> TS["TaskSystem"]
DSB --> TMS["TimerSystem"]
DSB --> WNS["WorkNoteSystem"]
SBM["SiliconBeingManager"] --> DSB
SBM --> CFG["Config"]
SBM --> SL["ServiceLocator"]
TO["TickObject"] --> SBM
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

**Section sources**
- [DefaultSiliconBeingFactory.cs:24-201](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L201)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Performance Considerations
- Timeout enforcement: SiliconBeingRunner enforces per-being timeouts and applies a circuit breaker to avoid runaway executions.
- Per-being isolation: Each being has its own systems and storage, reducing contention but increasing resource usage.
- Memory compression: Hierarchical compression reduces storage footprint and improves query performance over time.
- Timer scheduling: Calendar-based resolvers compute next occurrences efficiently; avoid excessive recurring timers to minimize overhead.
- Task prioritization: Lower priority values increase execution frequency; tune priorities to balance throughput and latency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- AI client failures:
  - Symptoms: Being cannot initialize or rebuild AI client.
  - Actions: Verify AIClientConfig and AIClientType; check factory resolution; inspect logs for exceptions.
  - References: [DefaultSiliconBeingFactory.cs:206-268](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L206-L268), [DefaultSiliconBeing.cs:352-482](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L352-L482)

- Timeout and circuit breaker:
  - Symptoms: Repeated timeouts and skipped ticks.
  - Actions: Increase TickTimeout or MaxTimeoutCount; investigate long-running tasks; review logs for warnings.
  - References: [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

- Permission callback injection:
  - Symptoms: Permission errors after injection.
  - Actions: Ensure constructor signature accepts app data directory; verify callback type implements IPermissionCallback.
  - References: [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

- State migration:
  - Symptoms: Lost state after dynamic replacement.
  - Actions: Confirm MigrateState copies required properties and systems; verify PermissionManager recreation preserves ACL and callbacks.
  - References: [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)

**Section sources**
- [DefaultSiliconBeingFactory.cs:206-268](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L206-L268)
- [DefaultSiliconBeing.cs:352-482](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L352-L482)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)
- [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)

## Conclusion
The silicon being foundation provides a robust, extensible framework for autonomous digital entities. SiliconBeingBase defines a clear contract, DefaultSiliconBeingFactory standardizes instantiation and configuration, and SiliconBeingManager orchestrates tick-based execution with resilience and dynamic capability replacement. The integrated systems (Memory, TaskSystem, TimerSystem, WorkNoteSystem) enable rich, time-aware behavior, while runtime and configuration utilities ensure scalability and maintainability.
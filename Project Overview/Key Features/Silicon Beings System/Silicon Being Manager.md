# Silicon Being Manager

<cite>
**Referenced Files in This Document**
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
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
This document explains the Silicon Being Manager system: how it orchestrates silicon beings, registers and manages their lifecycle, schedules ticks, and integrates with the main loop. It also documents the factory pattern for creating default and custom compiled beings, the entity discovery and memory/resource management, concurrency controls, and performance monitoring. Practical examples show how to register new beings, handle concurrent operations safely, and manage state transitions.

## Project Structure
The Silicon Being Manager resides in the core runtime layer and coordinates with factories, compilation utilities, and the main loop. Key areas:
- SiliconBeing: Manager, Base, Factory, Default Implementation, Systems (Memory, Task, Timer)
- Runtime: MainLoop and PerformanceMonitor integration
- Compilation: Dynamic compilation and loader for custom beings and permission callbacks

```mermaid
graph TB
subgraph "Silicon Being Layer"
SBM["SiliconBeingManager"]
SBB["SiliconBeingBase"]
DSBF["DefaultSiliconBeingFactory"]
DSB["DefaultSiliconBeing"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
end
subgraph "Runtime"
ML["MainLoop"]
PM["PerformanceMonitor"]
end
subgraph "Compilation"
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
end
ML --> SBM
SBM --> SBB
SBB --> DSB
DSBF --> DSB
DSB --> MEM
DSB --> TS
DSB --> TMS
SBM -.-> DCE
SBM -.-> DBL
ML --> PM
```

**Diagram sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [DefaultSiliconBeingFactory.cs:24-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L206)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [TaskSystem.cs:242-299](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L299)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)

## Core Components
- SiliconBeingManager: Orchestrates beings, executes ticks, handles timeouts and circuit breakers, supports dynamic replacement/migration, and integrates with the main loop’s performance monitor.
- SiliconBeingBase: Abstract base defining identity, soul content, tool/permission managers, memory/task/timer systems, and the Tick contract.
- DefaultSiliconBeingFactory: Factory that creates default beings, configures systems, and loads/saves state.
- DefaultSiliconBeing: Concrete default implementation with AI client lifecycle, session building, and tick prioritization.
- DynamicCompilationExecutor and DynamicBeingLoader: Compile-time and runtime loaders for custom beings and permission callbacks with security scanning and encryption.
- MainLoop: Central scheduler that invokes manager ticks and other tickable objects with timeouts and circuit breakers.
- Memory/Task/Timer Systems: Per-being subsystems for memory compression, task scheduling, and calendar-aware timers.

**Section sources**
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

## Architecture Overview
The Silicon Being Manager is a central orchestrator that:
- Registers beings and assigns each a runner with timeout/circuit-breaker protection.
- Executes beings’ ticks sequentially in the manager’s OnTick, with curator-first priority.
- Records performance metrics per being via the main loop’s performance monitor.
- Supports dynamic replacement of beings with compiled types and migration of state.
- Integrates with the main loop for scheduling and safety (timeouts, watchdog).

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant R as "SiliconBeingRunner"
participant B as "SiliconBeingBase"
ML->>SBM : "Tick(deltaTime)"
SBM->>SBM : "Sort runners (curator first)"
loop "For each runner"
SBM->>R : "ResetIfNeeded()"
alt "Not tripped"
SBM->>R : "Execute(deltaTime)"
R->>B : "Tick(deltaTime) on temp thread"
B-->>R : "Return"
R-->>SBM : "Success/Failure"
SBM->>ML : "UpdateHeartbeat()"
SBM->>ML : "Record Performance"
else "Tripped"
SBM->>SBM : "Skip runner"
end
end
```

**Diagram sources**
- [MainLoop.cs:250-307](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L307)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingManager.cs:47-100](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L100)

**Section sources**
- [MainLoop.cs:250-307](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L307)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

## Detailed Component Analysis

### Silicon Being Manager Orchestration
Responsibilities:
- Registration and unregistration of beings with thread-safe lists and runners.
- Priority-based tick execution (curator first).
- Timeout handling per being with a temporary thread per tick.
- Circuit breaker to protect against stuck beings.
- Dynamic replacement of beings with compiled types and migration of state.
- Permission callback replacement for stealth injection.

Concurrency and safety:
- Uses a lock for thread-safe access to beings and runners.
- Each runner executes Tick on a dedicated background thread with Join(timeout).
- Aggressive thread termination with Interrupt/Abort fallback and logging.

Performance monitoring:
- Records per-being execution time via MainLoop.PerformanceMonitor.

Entity discovery and lifecycle:
- Curator identification via Config.CuratorGuid.
- State migration preserves mutable properties and selected systems.

Practical examples:
- Registering a new being: call RegisterBeing with a SiliconBeingBase instance.
- Managing concurrent operations: rely on per-being runner threads and circuit breakers.
- Handling state transitions: ReplaceBeing or ReplaceWithDefault to swap implementations; ReplacePermissionCallback to inject a compiled callback.

**Section sources**
- [SiliconBeingManager.cs:198-238](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L198-L238)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)
- [SiliconBeingManager.cs:429-504](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L504)
- [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)

### Factory Pattern: Default and Custom Compiled Beings
Factory pattern:
- ISiliconBeingFactory defines CreateBeing and LoadBeing.
- DefaultSiliconBeingFactory constructs a DefaultSiliconBeing, configures ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem, and wires storage/time storage factories from ServiceLocator.

Default silicon being:
- Implements Tick with a priority-driven pipeline: AI config change > continuation > chat > timer > task > memory compression.
- Manages AI client lifecycle and falls back gracefully.
- Provides WebView access on demand.

Custom compiled beings:
- DynamicCompilationExecutor performs security scanning and compiles source code to a Type inheriting SiliconBeingBase.
- DynamicBeingLoader reads encrypted code.enc, validates references, compiles, and persists code with encryption.
- Supports preview compilation and permission callback compilation.

```mermaid
classDiagram
class ISiliconBeingFactory {
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeingFactory {
-globalAIConfig
-storage
-timeStorage
-dataDirectory
-permissionCallback
-askHandler
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string SoulContent
+ToolManager ToolManager
+PermissionManager PermissionManager
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+Tick(deltaTime) void
}
class DefaultSiliconBeing {
+SaveState() void
+LoadState() bool
+Tick(deltaTime) void
}
class DynamicCompilationExecutor {
+Compile~TBase~(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
}
class DynamicBeingLoader {
+LoadBeingType(beingId, beingDirectory) Type
+SaveBeingCode(beingId, beingDirectory, sourceCode) bool
+CompileBeing(sourceCode, beingId) CompilationResult
+LoadPermissionCallback(beingId, beingDirectory) CompilationResult
+SavePermissionCallback(beingId, beingDirectory, sourceCode) bool
}
DefaultSiliconBeingFactory ..|> ISiliconBeingFactory
DefaultSiliconBeing --|> SiliconBeingBase
DefaultSiliconBeingFactory --> DefaultSiliconBeing : "creates"
DynamicCompilationExecutor --> SiliconBeingBase : "compiles type"
DynamicBeingLoader --> SiliconBeingBase : "loads/compiles type"
```

**Diagram sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:24-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L206)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)

**Section sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:74-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L206)
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicBeingLoader.cs:104-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L158)

### Entity Discovery, Memory Allocation, and Resource Management
Entity discovery:
- DefaultSiliconBeingFactory discovers and loads a being from its directory, creating state if absent and initializing systems.

Memory allocation and management:
- Memory stores entries with timestamps and keywords, supports compression and hierarchical summaries, and provides context for chat.
- TaskSystem tracks tasks with dependencies, priorities, and statuses, and persists to storage.
- TimerSystem manages calendar-aware timers with recurring and one-shot modes, execution states, and stepwise processing.

Resource management:
- Each being owns its systems (Memory, TaskSystem, TimerSystem, WorkNoteSystem) and storage/time storage instances.
- PermissionManager is owned by each being and can be replaced with a compiled callback.

```mermaid
flowchart TD
Start(["Load Being"]) --> CheckDir["Check/Ensure Being Directory"]
CheckDir --> LoadState["Load State (name, AI config)"]
LoadState --> CreateAIClient["Create AI Client (global or independent config)"]
CreateAIClient --> ConfigureTools["Create ToolManager (curator vs normal)"]
ConfigureTools --> CreatePM["Create PermissionManager (Global ACL + optional callback)"]
CreatePM --> CreateStorages["Create TimeStorage and Storage Factories"]
CreateStorages --> CreateSystems["Create Memory, TaskSystem, TimerSystem, WorkNoteSystem"]
CreateSystems --> End(["Being Ready"])
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:96-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L96-L206)
- [DefaultSiliconBeing.cs:81-139](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L81-L139)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [TaskSystem.cs:242-299](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L299)
- [TimerSystem.cs:477-550](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L550)

**Section sources**
- [DefaultSiliconBeingFactory.cs:96-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L96-L206)
- [DefaultSiliconBeing.cs:81-139](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L81-L139)
- [Memory.cs:312-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L320)
- [TaskSystem.cs:394-420](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L394-L420)
- [TimerSystem.cs:718-741](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L718-L741)

### Integration with Main Loop and Performance Monitoring
- MainLoop registers and schedules tick objects, applies timeouts and circuit breakers, and restarts the main thread if hung (watchdog).
- SiliconBeingManager is ticked directly by MainLoop’s ExecuteTick, and each runner’s execution time is recorded via MainLoop.PerformanceMonitor.

Operational highlights:
- Heartbeat updates per being tick to avoid watchdog false positives.
- Pre/post callbacks around tick execution.
- Centralized timeout and circuit breaker logic for all tick objects.

**Section sources**
- [MainLoop.cs:250-307](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L307)
- [MainLoop.cs:54-57](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L54-L57)
- [SiliconBeingManager.cs:294-297](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L297)

## Dependency Analysis
Key dependencies and relationships:
- SiliconBeingManager depends on SiliconBeingBase instances and SiliconBeingRunner for execution.
- DefaultSiliconBeingFactory depends on ServiceLocator for storage/time storage factories and creates ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
- DynamicCompilationExecutor and DynamicBeingLoader depend on CompilationCore and SecurityScanner for safe compilation and encryption.
- MainLoop depends on PerformanceMonitor and manages timeouts/circuit breakers for all TickObject instances.

```mermaid
graph LR
ML["MainLoop"] --> SBM["SiliconBeingManager"]
SBM --> SBB["SiliconBeingBase"]
SBB --> DSB["DefaultSiliconBeing"]
DSBF["DefaultSiliconBeingFactory"] --> DSB
DSBF --> TM["ToolManager"]
DSBF --> PM["PermissionManager"]
DSBF --> MEM["Memory"]
DSBF --> TS["TaskSystem"]
DSBF --> TMS["TimerSystem"]
DCE["DynamicCompilationExecutor"] --> SBB
DBL["DynamicBeingLoader"] --> SBB
ML --> PM["PerformanceMonitor"]
```

**Diagram sources**
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [DefaultSiliconBeingFactory.cs:164-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L164-L206)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)

**Section sources**
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [DefaultSiliconBeingFactory.cs:164-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L164-L206)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)

## Performance Considerations
- Per-being timeout and circuit breaker: Each runner enforces a timeout and increments a counter; after threshold, the runner enters a cooldown.
- Main loop watchdog: Restarts the main thread if heartbeat stops, preventing hangs.
- PerformanceMonitor: Records per-being execution durations to identify hotspots.
- Memory compression: Hierarchical compression reduces storage and improves query performance.
- Thread-per-tick: Ensures isolation but increases overhead; consider batching or reducing frequency for many beings.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Being stuck or slow: Observe circuit breaker tripping logs; the manager skips the being until cooldown. Investigate the being’s Tick logic and external dependencies.
- Timeout failures: Verify TickTimeout and MaxTimeoutCount in configuration; reduce workload or split tasks.
- Permission callback errors: Use ReplacePermissionCallback with a compiled type; ensure constructor accepts the data directory string and passes security scan.
- Dynamic compilation failures: Check security scan violations and unauthorized assembly references; validate references and recompile.
- Memory growth: Enable ShouldCompress and review compression levels; ensure summaries are persisted.

**Section sources**
- [SiliconBeingManager.cs:138-162](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L138-L162)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [DynamicBeingLoader.cs:123-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L123-L158)
- [Memory.cs:312-320](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L312-L320)

## Conclusion
The Silicon Being Manager provides robust orchestration for silicon beings with strong safety nets (timeouts, circuit breakers, watchdog), flexible factory-based creation, and powerful dynamic compilation support. Its integration with the main loop ensures predictable scheduling and performance visibility. The per-being systems (memory, tasks, timers) enable rich, autonomous behavior while maintaining clear resource boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Registering a new default being:
  - Use DefaultSiliconBeingFactory.CreateBeing to create and configure a new being with ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
  - Register the being with SiliconBeingManager.RegisterBeing.
  - Start the manager and observe ticks in the main loop.

- Managing concurrent operations:
  - Each being runs on its own runner thread with timeout; the manager serializes ticks and respects circuit breakers.
  - Avoid heavy synchronous work inside Tick; offload to async operations or tools.

- Handling entity state transitions:
  - ReplaceWithDefault to revert to the default implementation while preserving state.
  - ReplaceBeing to swap with a compiled type; state is migrated to the new instance.
  - ReplacePermissionCallback to inject a compiled permission callback; stealth channel with constructor accepting data directory.

- Integrating with the main loop:
  - Ensure the manager is started and registered with MainLoop if needed; it is ticked directly by MainLoop.ExecuteTick.
  - Use PerformanceMonitor to track per-being execution times and optimize bottlenecks.

**Section sources**
- [DefaultSiliconBeingFactory.cs:74-115](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L115)
- [SiliconBeingManager.cs:216-238](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L238)
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:429-504](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L504)
- [MainLoop.cs:266-268](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L266-L268)
- [MainLoop.cs:294-299](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L294-L299)
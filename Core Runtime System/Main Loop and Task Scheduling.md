# Main Loop and Task Scheduling

<cite>
**Referenced Files in This Document**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [Plugin.cs (19-TickObject Demo)](file://PluginDemo/19-TickObject/Plugin.cs)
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
This document explains the MainLoop orchestration system that drives periodic execution, manages silicon being lifecycles, and coordinates task scheduling via the TickObject pattern. It covers registration mechanisms for services and components, including MemoryFadeService integration, the execution model and timing mechanisms, how different components participate in the main loop, and practical guidance for creating custom TickObjects, registering services with MainLoop, understanding execution priorities, performance implications, threading model, and debugging techniques.

## Project Structure
The MainLoop is part of the core runtime and integrates with several subsystems:
- Runtime orchestration: MainLoop, TickObject, CoreHost, CoreHostBuilder
- Silicon being lifecycle: SiliconBeingManager and its runner
- Periodic services: MemoryFadeService, WorkflowTickObject
- Performance monitoring: PerformanceMonitor
- Example usage: PluginDemo 19-TickObject

```mermaid
graph TB
subgraph "Runtime"
ML["MainLoop"]
TO["TickObject"]
CH["CoreHost"]
CHB["CoreHostBuilder"]
PM["PerformanceMonitor"]
end
subgraph "Silicon Being"
SBM["SiliconBeingManager"]
MFS["MemoryFadeService"]
end
subgraph "Workflow"
WFTO["WorkflowTickObject"]
end
subgraph "Demo"
DEMO["19-TickObject Plugin"]
end
CH --> ML
CH --> MFS
ML --> SBM
ML --> TO
SBM --> PM
WFTO --> ML
DEMO --> TO
```

**Diagram sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [CoreHost.cs:58-158](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L158)
- [CoreHostBuilder.cs:171-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L191)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [Plugin.cs (19-TickObject Demo):45-121](file://PluginDemo/19-TickObject/Plugin.cs#L45-L121)

**Section sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [CoreHost.cs:58-158](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L158)
- [CoreHostBuilder.cs:171-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L191)

## Core Components
- MainLoop: Central orchestrator that runs a background thread, executes pre/post tick callbacks, ticks SiliconBeingManager, iterates registered TickObjects with timeout protection and circuit breaker, and monitors heartbeat.
- TickObject: Base class for periodic tasks; accumulates elapsed time and invokes OnTick when Interval elapses; supports Priority ordering and auto/manual registration.
- SiliconBeingManager: Manages all silicon beings, prioritizes curator, executes each being on a temporary thread with timeout and per-being circuit breaker, updates heartbeat and performance metrics.
- MemoryFadeService: A TickObject that periodically applies memory decay across all beings.
- WorkflowTickObject: Drives workflow engine on a regular interval.
- CoreHost: Bootstraps services, starts MainLoop, registers MemoryFadeService, and manages graceful shutdown.
- PerformanceMonitor: Records execution times for named operations and computes rolling statistics.

**Section sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [CoreHost.cs:58-158](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L158)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

## Architecture Overview
The MainLoop runs a dedicated background thread and a watchdog thread. Each tick:
- Updates heartbeat
- Executes pre-tick callbacks
- Ticks SiliconBeingManager (which ticks each being on a temporary thread with timeout and circuit breaker)
- Iterates registered TickObjects sorted by Priority, executing each with timeout and circuit breaker
- Executes post-tick callbacks

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant TO as "Registered TickObjects"
participant PM as "PerformanceMonitor"
Host->>ML : Start()
Note over ML : Background thread + Watchdog thread started
loop Every frame
ML->>ML : UpdateHeartbeat()
ML->>ML : Execute pre-tick callbacks
ML->>SBM : Tick(deltaTime)
SBM->>SBM : Sort runners (curator first)
SBM->>PM : Record("SiliconBeing-{id}", elapsed)
SBM-->>ML : Done
ML->>TO : For each TickObject (sorted by Priority)
TO-->>ML : OnTick(deltaTime) with timeout/circuit-breaker
ML->>ML : Execute post-tick callbacks
end
```

**Diagram sources**
- [CoreHost.cs:127-158](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L127-L158)
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [PerformanceMonitor.cs:60-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L105)

## Detailed Component Analysis

### MainLoop Orchestration
- Lifecycle: Start creates background threads; Stop cancels tokens and joins threads; Watchdog detects hung or dead main thread and restarts it.
- Registration: Register/Unregister manage TickObject list and associated timeout/circuit-breaker state. Pre/Post tick callbacks can be registered/unregistered.
- Execution: ExecuteTick copies lists to avoid concurrent modification, runs pre-callbacks, ticks SiliconBeingManager directly (without circuit breaker), then iterates TickObjects with timeout and circuit breaker logic, and finally runs post-callbacks.
- Timeout handling: ExecuteWithTimeout spawns a worker thread per action, enforces timeout, cancels and interrupts if needed, and logs warnings/errors.

```mermaid
flowchart TD
Start(["ExecuteTick"]) --> CopyLists["Copy tick objects and callbacks"]
CopyLists --> PreCallbacks["Run pre-tick callbacks with timeout"]
PreCallbacks --> BeingTick["Tick SiliconBeingManager (no circuit breaker)"]
BeingTick --> IterateTO["Iterate TickObjects sorted by Priority"]
IterateTO --> CBCheck{"Circuit breaker active?"}
CBCheck --> |Yes| SkipTO["Skip this TickObject"]
CBCheck --> |No| ExecTO["Execute With Timeout"]
ExecTO --> Success{"Completed within timeout?"}
Success --> |Yes| ResetCounts["Reset consecutive timeouts"]
Success --> |No| IncTimeout["Increment consecutive timeouts"]
IncTimeout --> Threshold{">= maxTimeoutCount?"}
Threshold --> |Yes| TripCB["Trip circuit breaker (1 min cooldown)"]
Threshold --> |No| NextTO["Next TickObject"]
ResetCounts --> NextTO
SkipTO --> NextTO
NextTO --> PostCallbacks["Run post-tick callbacks with timeout"]
PostCallbacks --> End(["Done"])
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [MainLoop.cs:347-397](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L347-L397)

**Section sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [MainLoop.cs:347-397](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L347-L397)

### TickObject Pattern
- Purpose: Provide a unified mechanism for periodic tasks integrated into MainLoop.
- Behavior: Accumulates elapsed time; if Interval is zero, OnTick is called every update; otherwise, OnTick is invoked when accumulated time reaches Interval.
- Registration: Constructor can auto-register to MainLoop or allow manual registration later.
- Priority: Lower values execute earlier.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime) void
#OnTick(deltaTime) void
}
class WorkflowTickObject {
-WorkflowEngine _engine
+WorkflowTickObject(engine, interval)
#OnTick(deltaTime) void
}
class MemoryFadeService {
+int DecayCycleCount
+int TotalStateChangedEntries
+TriggerDecayNow() void
+GetAllBeingsStateStatistics() Dictionary
#OnTick(deltaTime) void
}
class SiliconBeingManager {
+Start() void
+Stop() void
+RegisterBeing(being) void
+UnregisterBeing(being) void
+LoadPersistedBeings(factory) int
+GetCuratorBeing() SiliconBeingBase?
#OnTick(deltaTime) void
}
WorkflowTickObject --|> TickObject
MemoryFadeService --|> TickObject
SiliconBeingManager --|> TickObject
```

**Diagram sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)

**Section sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)

### Silicon Being Lifecycle Management
- Manager: SiliconBeingManager is a TickObject with priority 0 to ensure early execution. It sorts runners so the curator runs first.
- Runner: Each being is executed on a temporary thread with timeout and per-being circuit breaker. Heartbeat is updated before each being execution.
- Dynamic replacement: ReplaceBeing and ReplaceWithDefault support hot-swapping implementations while migrating state.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant Runner as "SiliconBeingRunner"
participant PM as "PerformanceMonitor"
ML->>SBM : Tick(deltaTime)
SBM->>SBM : Sort runners (curator first)
loop For each runner
SBM->>Runner : ResetIfNeeded()
alt Circuit breaker tripped
SBM-->>ML : Skip being
else Normal execution
SBM->>ML : UpdateHeartbeat()
SBM->>Runner : Execute(deltaTime)
Runner-->>SBM : Completed or timed out
SBM->>PM : Record("SiliconBeing-{id}", elapsed)
end
end
```

**Diagram sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [PerformanceMonitor.cs:60-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L105)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)

### MemoryFadeService Integration
- Role: Applies memory importance decay and archives fading memories across all beings on a configurable interval (default 1 hour).
- Registration: Registered explicitly by CoreHost after MainLoop starts.
- Usage: Can trigger decay manually and provide statistics summaries.

```mermaid
sequenceDiagram
participant CH as "CoreHost"
participant ML as "MainLoop"
participant MFS as "MemoryFadeService"
participant SBM as "SiliconBeingManager"
CH->>ML : SetConfig(config)
CH->>ML : Start()
CH->>ML : Register(MemoryFadeService.Instance)
loop Every hour
ML->>MFS : OnTick(deltaTime)
MFS->>SBM : GetAllBeings()
MFS->>MFS : ApplyDecay(), ArchiveFadingMemories()
MFS-->>ML : Cycle completed
end
```

**Diagram sources**
- [CoreHost.cs:142-148](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L148)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [SiliconBeingManager.cs:331-337](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L331-L337)

**Section sources**
- [CoreHost.cs:142-148](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L148)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)

### Creating Custom TickObjects
- Basic timer: Inherit TickObject, set Interval and optionally Priority, implement OnTick. Use autoRegister=true to register automatically or false and call MainLoop.Register manually.
- Manual registration: Useful for controlled lifecycle; unregister in cleanup.
- Priority: Lower numbers run earlier; useful for ensuring critical tasks execute before others.

Example references:
- Auto-registration and manual registration patterns are demonstrated in the plugin demo.
- Priority examples show high vs low priority timers.

**Section sources**
- [Plugin.cs (19-TickObject Demo):45-121](file://PluginDemo/19-TickObject/Plugin.cs#L45-L121)
- [Plugin.cs (19-TickObject Demo):127-195](file://PluginDemo/19-TickObject/Plugin.cs#L127-L195)

### Service Registration with MainLoop
- Services that need periodic execution should inherit from TickObject and either auto-register or be registered explicitly.
- CoreHost registers MemoryFadeService after starting MainLoop.
- Other services can use MainLoop.RegisterPreTickCallback and MainLoop.RegisterPostTickCallback for cross-cutting concerns.

**Section sources**
- [CoreHost.cs:142-148](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L148)
- [MainLoop.cs:89-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L89-L125)

## Dependency Analysis
- MainLoop depends on:
  - Configuration for timeouts and watchdog settings
  - SiliconBeingManager for being lifecycle
  - PerformanceMonitor for metrics
  - Logger for diagnostics
- SiliconBeingManager depends on:
  - Config for timeouts
  - PerformanceMonitor for metrics
  - ServiceLocator for permission manager updates during dynamic replacement
- MemoryFadeService depends on:
  - MainLoop.BeingManager to iterate beings
- WorkflowTickObject depends on:
  - WorkflowEngine to drive workflows

```mermaid
graph LR
ML["MainLoop"] --> SBM["SiliconBeingManager"]
ML --> PM["PerformanceMonitor"]
ML --> CFG["ConfigDataBase"]
SBM --> PM
SBM --> SL["ServiceLocator"]
MFS["MemoryFadeService"] --> SBM
WFTO["WorkflowTickObject"] --> WE["WorkflowEngine"]
```

**Diagram sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)

**Section sources**
- [MainLoop.cs:18-154](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L154)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)

## Performance Considerations
- Threading model:
  - MainLoop runs on a single background thread; TickObjects execute sequentially in priority order.
  - Each TickObject’s OnTick is executed on a temporary worker thread with timeout enforcement.
  - SiliconBeingManager executes each being on a separate temporary thread with timeout and per-being circuit breaker.
- Timing mechanisms:
  - TickObject accumulates elapsed time and triggers OnTick when Interval is reached; zero Interval means every update.
  - MainLoop uses Stopwatch-based delta time calculation.
- Circuit breakers:
  - MainLoop trips a 1-minute cooldown for TickObjects exceeding timeout thresholds consecutively.
  - SiliconBeingManager has per-being circuit breaker with similar behavior.
- Performance monitoring:
  - PerformanceMonitor records rolling statistics for named operations (e.g., per-being execution times).
- Recommendations:
  - Keep OnTick work minimal and offload heavy tasks to background workers.
  - Tune TickTimeout and MaxTimeoutCount based on workload characteristics.
  - Use lower Priority for critical tasks to ensure they run earlier.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and techniques:
- Hung main loop:
  - Watchdog monitors heartbeat and thread liveness; if no heartbeat or dead thread, it attempts restart.
  - Long-running operations should call UpdateHeartbeat to prevent false positives.
- Timeouts and circuit breakers:
  - If TickObject or being execution exceeds TickTimeout, consecutive timeouts trip a 1-minute cooldown.
  - Check logs for “Execution timed out” and “Circuit breaker tripped” messages.
- Debugging:
  - Use PerformanceMonitor to inspect average/min/max execution times and counts for specific operations.
  - Enable detailed logging levels to trace registration, unregistration, and tick flows.
- Graceful shutdown:
  - Ensure plugins unregister their TickObjects in OnStop to avoid dangling references.

**Section sources**
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)
- [MainLoop.cs:347-397](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L347-L397)
- [SiliconBeingManager.cs:123-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L123-L156)
- [PerformanceMonitor.cs:86-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L127)

## Conclusion
The MainLoop provides a robust, deterministic orchestration layer for periodic tasks and silicon being lifecycles. Through the TickObject pattern, developers can integrate custom periodic logic with clear priorities, built-in timeout protection, and circuit breaker safeguards. The architecture ensures resilience via watchdog monitoring, heartbeat tracking, and per-component isolation. Proper use of registration, priorities, and performance monitoring enables scalable and maintainable systems.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and References
- Creating a custom TickObject:
  - See the plugin demo for auto-registration, manual registration, and priority examples.
- Registering services with MainLoop:
  - CoreHost demonstrates explicit registration of MemoryFadeService after starting MainLoop.
- Understanding execution priorities:
  - Lower Priority values execute earlier; see demo timers illustrating high vs low priority.

**Section sources**
- [Plugin.cs (19-TickObject Demo):45-121](file://PluginDemo/19-TickObject/Plugin.cs#L45-L121)
- [CoreHost.cs:142-148](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L148)
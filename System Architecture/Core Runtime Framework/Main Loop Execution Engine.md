# Main Loop Execution Engine

<cite>
**Referenced Files in This Document**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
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
This document describes the Main Loop Execution Engine that powers continuous operation in Silicon Life Collective. The engine is implemented by the MainLoop static class and orchestrates time-based execution through the TickObject pattern. It provides deterministic scheduling, priority-based ordering, timeout protection, and watchdog supervision to keep the system responsive and resilient. The document explains how to initialize the loop, register tick objects, coordinate system components, and handle timing-sensitive operations safely.

## Project Structure
The runtime engine resides in the core library and integrates with the hosting infrastructure:
- Runtime engine: MainLoop, TickObject, SiliconBeingManager, PerformanceMonitor
- Hosting: CoreHost, CoreHostBuilder
- Configuration: ConfigDataBase, DefaultConfigData

```mermaid
graph TB
subgraph "Runtime"
ML["MainLoop"]
TO["TickObject"]
SBM["SiliconBeingManager"]
PM["PerformanceMonitor"]
end
subgraph "Hosting"
CH["CoreHost"]
CHB["CoreHostBuilder"]
end
subgraph "Config"
CDB["ConfigDataBase"]
DCD["DefaultConfigData"]
end
CH --> ML
CHB --> CH
ML --> TO
ML --> SBM
ML --> PM
ML --> CDB
CDB --> DCD
```

**Diagram sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L170-L303)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [ConfigDataBase.cs:32-62](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L32-L62)
- [DefaultConfigData.cs:32-160](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L32-L160)

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [ConfigDataBase.cs:32-62](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L32-L62)
- [DefaultConfigData.cs:32-160](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L32-L160)

## Core Components
- MainLoop: Central scheduler that runs continuously, measures delta time, executes pre/post callbacks, ticks registered TickObject instances, and supervises health via a watchdog thread.
- TickObject: Base class for time-driven components. Implements interval accumulation and priority ordering.
- SiliconBeingManager: Specialized TickObject that coordinates silicon beings’ execution with per-being timeouts and circuit breakers.
- PerformanceMonitor: Tracks execution times for named operations and exposes rolling statistics.
- CoreHost/CoreHostBuilder: Application lifecycle host that registers services, starts MainLoop, and manages graceful shutdown.
- ConfigDataBase/DefaultConfigData: Provides runtime configuration for tick timeouts, max timeout counts, and watchdog behavior.

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L170-L303)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [ConfigDataBase.cs:32-62](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L32-L62)
- [DefaultConfigData.cs:32-160](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L32-L160)

## Architecture Overview
The MainLoop operates a continuous tick cycle:
- Measures elapsed time and computes delta time
- Updates heartbeat to prevent watchdog false positives
- Executes pre-tick callbacks
- Invokes SiliconBeingManager.Tick (directly, no circuit breaker)
- Iterates registered TickObject instances in priority order
- Applies per-object timeout protection and circuit breaker logic
- Executes post-tick callbacks
- Monitors thread health via a separate watchdog thread

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SW as "Stopwatch"
participant SBM as "SiliconBeingManager"
participant TO as "TickObject[]"
participant CB as "Callbacks"
ML->>SW : Start timer
loop Continuous
ML->>ML : Compute deltaTime
ML->>ML : UpdateHeartbeat()
ML->>CB : Pre-tick callbacks
ML->>SBM : Tick(deltaTime)
ML->>TO : Iterate in priority order
alt Within timeout
ML->>TO : Execute Tick(deltaTime)
else Timeout exceeded
ML->>ML : Increment timeout count
ML->>ML : Apply circuit breaker if threshold met
end
ML->>CB : Post-tick callbacks
end
```

**Diagram sources**
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L260-L303)

## Detailed Component Analysis

### MainLoop: Continuous Execution Engine
Responsibilities:
- Initialize and run the main loop thread and a watchdog thread
- Measure delta time per tick and propagate it to components
- Manage registration/unregistration of TickObject instances
- Coordinate pre/post tick callbacks
- Enforce per-tick timeout limits and circuit breaker behavior
- Provide heartbeat updates and thread restart capability

Key behaviors:
- Delta-time computation: Uses a Stopwatch to compute current elapsed time and delta since last tick.
- Priority ordering: Registered TickObject instances are sorted by Priority (lower value = higher priority).
- Timeout enforcement: Each TickObject and callback is executed on a temporary thread with configurable timeout.
- Circuit breaker: After repeated timeouts, a per-object cooldown period prevents overload.
- Watchdog supervision: Monitors heartbeat and restarts the main thread if hung.

```mermaid
flowchart TD
Start(["Start MainLoop"]) --> InitThreads["Initialize main and watchdog threads"]
InitThreads --> Loop{"Running?"}
Loop --> |Yes| Measure["Measure elapsed time<br/>Compute deltaTime"]
Measure --> Heartbeat["Update heartbeat"]
Heartbeat --> Pre["Execute pre-tick callbacks"]
Pre --> SBMTick["SiliconBeingManager.Tick(deltaTime)"]
SBMTick --> ForEach["Iterate registered TickObjects (priority)"]
ForEach --> CheckCB{"Circuit breaker active?"}
CheckCB --> |Yes| Skip["Skip tick for this object"]
CheckCB --> |No| Exec["Execute Tick(deltaTime) with timeout"]
Exec --> Timeout{"Timed out?"}
Timeout --> |No| ResetCount["Reset consecutive timeout count"]
Timeout --> |Yes| IncCount["Increment consecutive timeout count"]
IncCount --> Threshold{"Count >= MaxTimeoutCount?"}
Threshold --> |Yes| CBTrip["Trip circuit breaker (cooldown)"]
Threshold --> |No| NextObj["Next object"]
ResetCount --> NextObj
Skip --> NextObj
NextObj --> Post["Execute post-tick callbacks"]
Post --> Loop
Loop --> |No| Stop(["Stop MainLoop"])
```

**Diagram sources**
- [MainLoop.cs:126-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L308)

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)

### TickObject: Time-Based Operation Pattern
Purpose:
- Encapsulate periodic or continuous work with configurable intervals and priorities
- Accumulate elapsed time and trigger OnTick when interval elapses
- Auto-register to MainLoop during construction (unless disabled)

Implementation highlights:
- Priority determines execution order among registered objects
- Interval of zero means every tick
- OnTick receives the accumulated elapsed time for interval-based operations

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime)
<<abstract>> +OnTick(deltaTime)
}
class MainLoop {
+Register(tickObject)
+Unregister(tickObject)
+Start()
+Stop()
+UpdateHeartbeat()
}
TickObject --> MainLoop : "auto-registers (optional)"
```

**Diagram sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [MainLoop.cs:64-86](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L86)

**Section sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)

### SiliconBeingManager: Integrated Tick Coordinator
Role:
- Inherits TickObject but runs independently of the MainLoop tick cycle
- Executes all registered silicon beings sequentially on each MainLoop tick
- Applies per-being timeout and circuit breaker logic
- Prioritizes the Curator being

Behavior:
- Sorts runners so the Curator being runs first
- Resets circuit breaker state when cooldown expires
- Records performance metrics per being via PerformanceMonitor

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant R1 as "SiliconBeingRunner A"
participant R2 as "SiliconBeingRunner B"
ML->>SBM : Tick(deltaTime)
SBM->>SBM : Sort runners (Curator first)
loop For each runner
SBM->>SBM : ResetIfNeeded()
alt Circuit breaker not tripped
SBM->>ML : UpdateHeartbeat()
SBM->>R1 : Execute(deltaTime)
SBM->>SBM : Record performance
else Tripped
SBM->>SBM : Skip runner
end
end
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L260-L303)
- [MainLoop.cs:293-298](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L293-L298)

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L170-L303)

### PerformanceMonitor: Execution Metrics
Capabilities:
- Records execution time samples for named operations
- Maintains rolling window of up to a fixed number of samples
- Computes average, min, max, and count for each operation
- Exposes snapshots and aggregated records

Usage:
- SiliconBeingManager records per-being execution times
- Can be queried for diagnostics and monitoring

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### CoreHost and CoreHostBuilder: Lifecycle Management
CoreHost:
- Registers services into ServiceLocator
- Sets configuration into MainLoop
- Starts MainLoop and optional IM manager
- Handles graceful shutdown and cleanup

CoreHostBuilder:
- Fluent builder for assembling CoreHost with configured components
- Validates presence of required services before building

**Section sources**
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)

## Dependency Analysis
The MainLoop orchestrates several subsystems with explicit dependencies and minimal coupling:
- MainLoop depends on:
  - TickObject registry and priority sorting
  - Pre/post tick callbacks
  - SiliconBeingManager (direct tick invocation)
  - PerformanceMonitor (metrics recording)
  - ConfigDataBase (runtime parameters)
- SiliconBeingManager depends on:
  - Individual silicon beings and per-being runners
  - ConfigDataBase for timeouts and thresholds
  - MainLoop for heartbeat updates and performance monitoring

```mermaid
graph LR
ML["MainLoop"] --> TO["TickObject[]"]
ML --> SBM["SiliconBeingManager"]
ML --> PM["PerformanceMonitor"]
ML --> CFG["ConfigDataBase"]
SBM --> BEINGS["SiliconBeingBase[]"]
SBM --> CFG
SBM --> ML
```

**Diagram sources**
- [MainLoop.cs:64-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L308)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L170-L303)
- [ConfigDataBase.cs:32-62](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L32-L62)

**Section sources**
- [MainLoop.cs:64-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L308)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/Runtime/SiliconBeingManager.cs#L170-L303)
- [ConfigDataBase.cs:32-62](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L32-L62)

## Performance Considerations
- Tick frequency and delta time:
  - MainLoop computes deltaTime from a Stopwatch, ensuring accurate time progression regardless of tick overhead.
  - Configure TickTimeout and MaxTimeoutCount to balance responsiveness and stability.
- Priority scheduling:
  - Lower Priority values run earlier; use carefully to avoid starvation of lower-priority tasks.
- Timeout and circuit breaker:
  - Per-object timeout protects the system from slow or blocked operations.
  - Circuit breaker prevents cascading failures by temporarily skipping problematic components.
- Watchdog supervision:
  - WatchdogTimeout defines the maximum allowed silence before restart; tune for workload characteristics.
- Metrics:
  - Use PerformanceMonitor to track hotspots and adjust priorities/timeouts accordingly.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Loop appears frozen:
  - Verify heartbeat updates; long-running operations should call MainLoop.UpdateHeartbeat periodically.
  - Check WatchdogTimeout; if too short, watchdog may restart prematurely.
- Frequent timeouts:
  - Increase TickTimeout or reduce workload per tick.
  - Investigate slow TickObject implementations; consider breaking work into smaller chunks.
- Circuit breaker activation:
  - Inspect logs for warnings indicating tripped breakers.
  - Allow cooldown to expire or refactor offending components.
- Unexpected execution order:
  - Confirm Priority values; lower values execute first.
  - Ensure TickObject instances are registered before starting MainLoop.
- Diagnostics:
  - Query PerformanceMonitor for operation-specific stats.
  - Enable appropriate logging levels for MainLoop and related components.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [PerformanceMonitor.cs:86-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L127)

## Conclusion
The Main Loop Execution Engine provides a robust foundation for continuous, time-sliced operation in Silicon Life Collective. Through the TickObject pattern, priority scheduling, timeout enforcement, and watchdog supervision, it ensures predictable behavior and resilience. Proper configuration of timeouts, circuit breaker thresholds, and watchdog intervals, combined with performance monitoring, enables efficient and safe operation across diverse system components.
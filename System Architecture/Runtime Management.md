# Runtime Management

<cite>
**Referenced Files in This Document**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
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
This document explains the runtime management system centered on the MainLoop execution engine and the temporal coordination model. MainLoop is the central scheduler that orchestrates all system operations in a clock-driven manner. It coordinates:
- TickObject-based time-based execution
- Agent lifecycle management via SiliconBeingManager
- Periodic maintenance tasks such as memory fade
- Performance monitoring and observability
- Temporal modeling with flexible incomplete dates
- Integration with timers and workflows

The runtime emphasizes predictability, resilience, and fairness through a single-threaded tick loop, timeouts, circuit breakers, and watchdog supervision.

## Project Structure
The runtime management resides primarily under the Runtime namespace, with supporting components in SiliconBeing, Workflow, and Time. The CoreHost composes services and starts MainLoop.

```mermaid
graph TB
subgraph "Runtime"
ML["MainLoop"]
TO["TickObject"]
PM["PerformanceMonitor"]
CH["CoreHost"]
CHB["CoreHostBuilder"]
end
subgraph "Agents"
SBM["SiliconBeingManager"]
MFS["MemoryFadeService"]
end
subgraph "Temporal"
ID["IncompleteDate"]
WT["WorkflowTickObject"]
TS["TimerSystem"]
end
subgraph "Config"
CFG["ConfigDataBase"]
end
CH --> ML
CHB --> CH
ML --> TO
ML --> SBM
ML --> PM
SBM --> MFS
WT --> ML
TS --> ML
ML --> CFG
TS --> ID
```

**Diagram sources**
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)

**Section sources**
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)

## Core Components
- MainLoop: Central scheduler that runs a dedicated thread, periodically invoking registered TickObject instances and the SiliconBeingManager. It includes watchdog supervision, heartbeat updates, timeout enforcement, and circuit breaker logic.
- TickObject: Base class for time-based components; accumulates delta time and triggers OnTick when the configured interval elapses.
- SiliconBeingManager: Manages agent lifecycles, executes each agent’s Tick on a temporary thread with timeout and circuit breaker, and supports dynamic compilation/migration.
- MemoryFadeService: Periodic service that decays and archives memories for all agents.
- PerformanceMonitor: Records execution times for named operations and computes rolling statistics.
- CoreHost/CoreHostBuilder: Compose services, register MainLoop, and manage lifecycle.
- TimerSystem: Per-agent timer subsystem with calendar-aware scheduling and overlap policies.
- WorkflowTickObject: TickObject wrapper for the workflow engine.
- IncompleteDate: Flexible temporal model allowing partial specification of date/time ranges.

**Section sources**
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

## Architecture Overview
MainLoop operates as a single-threaded scheduler with:
- Pre/post tick callbacks
- Ordered TickObject execution by priority
- Direct SiliconBeingManager tick
- Timeout enforcement per TickObject and per agent
- Circuit breaker for degraded components
- Watchdog to detect and recover from hangs

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant Pre as "Pre-Tick Callbacks"
participant SBM as "SiliconBeingManager"
participant TO as "TickObjects"
participant Post as "Post-Tick Callbacks"
ML->>ML : "Run() loop"
ML->>ML : "Compute deltaTime"
ML->>Pre : "Invoke pre-tick callbacks"
Pre-->>ML : "Completed or timeout"
ML->>SBM : "Tick(deltaTime)"
SBM-->>ML : "Per-agent ticks completed"
ML->>TO : "Iterate sorted by priority"
TO-->>ML : "OnTick(deltaTime) or timeout"
ML->>Post : "Invoke post-tick callbacks"
Post-->>ML : "Completed or timeout"
ML->>ML : "Update heartbeat"
```

**Diagram sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

**Section sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

## Detailed Component Analysis

### MainLoop: Central Scheduler and Resilience
- Thread model: Dedicated background thread runs the loop; a separate watchdog thread monitors health.
- Heartbeat: Updated on each tick and at agent execution points to avoid watchdog false positives.
- Tick orchestration: Pre-tick callbacks, SiliconBeingManager.Tick, ordered TickObject execution, post-tick callbacks.
- Timeout and circuit breaker: Each TickObject and agent execution runs on a temporary thread with timeout; repeated timeouts trigger a 1-minute cooldown.
- Watchdog: Restarts the main thread if it becomes unresponsive or dies.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> ComputeDelta["Compute deltaTime"]
ComputeDelta --> PreTick["Execute pre-tick callbacks with timeout"]
PreTick --> SBMTick["SiliconBeingManager.Tick(deltaTime)"]
SBMTick --> ForEachTO{"For each TickObject (sorted by priority)"}
ForEachTO --> CBCheck["Check circuit breaker cooldown"]
CBCheck --> |Cooldown| NextTO["Skip"]
CBCheck --> |OK| ExecTO["Execute Tick(deltaTime) with timeout"]
ExecTO --> Timeout{"Timed out?"}
Timeout --> |No| ClearCount["Reset consecutive timeout count"]
Timeout --> |Yes| IncCount["Increment consecutive timeout count"]
IncCount --> Threshold{"Count >= MaxTimeoutCount?"}
Threshold --> |Yes| Cooldown["Trip circuit breaker for 1 minute"]
Threshold --> |No| NextTO
ClearCount --> NextTO
NextTO --> PostTick["Execute post-tick callbacks with timeout"]
PostTick --> HB["Update heartbeat"]
HB --> ComputeDelta
```

**Diagram sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)

**Section sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)

### TickObject: Time-Based Execution Pattern
- Accumulates deltaTime until Interval is reached, then calls OnTick with the accumulated elapsed time.
- Priority controls ordering; lower numeric value means higher priority.
- Optional auto-registration to MainLoop during construction.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime)
#OnTick(deltaTime)
}
class WorkflowTickObject {
+WorkflowEngine engine
+OnTick(deltaTime)
}
class MemoryFadeService {
+int DecayCycleCount
+int TotalStateChangedEntries
+OnTick(deltaTime)
}
WorkflowTickObject --|> TickObject
MemoryFadeService --|> TickObject
```

**Diagram sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)

### SiliconBeingManager: Agent Lifecycle and Execution
- Manages a list of agents and runs their Tick sequentially on temporary threads with timeout and circuit breaker.
- Curator agent receives priority.
- Supports dynamic compilation/migration and permission callback replacement.
- Records performance metrics per agent.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant R as "SiliconBeingRunner"
participant B as "SiliconBeingBase"
ML->>SBM : "Tick(deltaTime)"
SBM->>SBM : "Sort runners (curator first)"
SBM->>R : "ResetIfNeeded()"
R-->>SBM : "OK"
SBM->>R : "Execute(deltaTime)"
R->>B : "Tick(deltaTime) on temp thread"
B-->>R : "Completed or exception"
R-->>SBM : "Success or timeout"
SBM->>ML : "Record performance metric"
```

**Diagram sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

**Section sources**
- [SiliconBeingManager.cs:163-643](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L643)

### MemoryFadeService: Periodic Maintenance
- Runs on a configurable interval (default hourly) to decay and archive memories for all agents.
- Tracks decay cycle counts and state changes.
- Provides manual trigger and statistics retrieval.

```mermaid
flowchart TD
Start(["OnTick(deltaTime)"]) --> Iterate["Iterate all beings"]
Iterate --> CheckMem{"Has Memory?"}
CheckMem --> |No| NextB["Next being"]
CheckMem --> |Yes| Apply["ApplyDecay() and ArchiveFadingMemories()"]
Apply --> Stats["Accumulate stats"]
Stats --> NextB
NextB --> Done(["Increment cycle count"])
```

**Diagram sources**
- [MemoryFadeService.cs:49-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L49-L82)

**Section sources**
- [MemoryFadeService.cs:20-119](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L119)

### PerformanceMonitor: Observability
- Records execution times for named operations with a rolling window of up to 100 samples.
- Exposes aggregated records and allows clearing.

```mermaid
classDiagram
class PerformanceMonitor {
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary
+Clear()
}
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
PerformanceMonitor --> PerformanceRecord : "produces"
```

**Diagram sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### CoreHost and CoreHostBuilder: Composition and Startup
- CoreHostBuilder configures services and builds CoreHost.
- CoreHost registers services, starts MainLoop, registers MemoryFadeService, and starts IMManager if present.
- Provides graceful shutdown with cancellation and cleanup.

```mermaid
sequenceDiagram
participant CHB as "CoreHostBuilder"
participant CH as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant MFS as "MemoryFadeService"
CHB->>CH : "Build()"
CH->>SL : "Register services"
CH->>ML : "SetConfig() and Start()"
CH->>ML : "Register(MemoryFadeService)"
CH->>CH : "StartAsync() returns"
```

**Diagram sources**
- [CoreHostBuilder.cs:171-190](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L190)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)

**Section sources**
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)

### TimerSystem and WorkflowTickObject: Temporal Coordination
- TimerSystem: Per-agent timer management with calendar-aware scheduling, overlap policies, and event notifications.
- WorkflowTickObject: Drives the workflow engine on a regular interval via MainLoop.

```mermaid
classDiagram
class TimerSystem {
+Guid OwnerId
+string OwnerName
+bool IsCurator
+int Count
+int ActiveCount
+event OnTimerTriggered
}
class WorkflowTickObject {
+WorkflowEngine engine
+OnTick(deltaTime)
}
WorkflowTickObject --|> TickObject
```

**Diagram sources**
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

**Section sources**
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

### IncompleteDate: Flexible Temporal Modeling
- Represents year-required, month/day/hour/minute/second nullable components to describe time ranges.
- Provides matching against concrete DateTime, range computation, comparison, and expansion to finer granularity.

```mermaid
classDiagram
class IncompleteDate {
+int Year
+int? Month
+int? Day
+int? Hour
+int? Minute
+int? Second
+Matches(dateTime) bool
+GetRange(refMonth) (Start,End)
+CompareTo(other) int
+ToString() string
+Expand(expandToSecond) IncompleteDate[]
}
```

**Diagram sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

**Section sources**
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)

## Dependency Analysis
- MainLoop depends on:
  - ConfigDataBase for TickTimeout, MaxTimeoutCount, WatchdogTimeout
  - SiliconBeingManager for agent tick execution
  - PerformanceMonitor for metrics recording
  - MemoryFadeService for periodic maintenance
  - Registered TickObject instances for scheduled work
- SiliconBeingManager depends on:
  - ConfigDataBase for timeouts and thresholds
  - Individual agents via runners
  - PerformanceMonitor for per-agent metrics
- TimerSystem integrates with calendars and schedules timers for each agent.
- WorkflowTickObject depends on WorkflowEngine and MainLoop.

```mermaid
graph LR
CFG["ConfigDataBase"] --> ML["MainLoop"]
ML --> SBM["SiliconBeingManager"]
ML --> PM["PerformanceMonitor"]
ML --> MFS["MemoryFadeService"]
ML --> TO["TickObjects"]
SBM --> PM
SBM --> BAgent["SiliconBeingBase*"]
WT["WorkflowTickObject"] --> ML
TS["TimerSystem"] --> ML
TS --> ID["IncompleteDate"]
```

**Diagram sources**
- [MainLoop.cs:60-63](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L60-L63)
- [SiliconBeingManager.cs:179-180](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L179-L180)
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

**Section sources**
- [MainLoop.cs:60-63](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L60-L63)
- [SiliconBeingManager.cs:179-180](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L179-L180)
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [IncompleteDate.cs:29-269](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L29-L269)
- [WorkflowTickObject.cs:22-55](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L55)

## Performance Considerations
- Tick intervals: Configure TickTimeout and WatchdogTimeout to balance responsiveness and stability.
- Priority ordering: Lower numeric Priority runs earlier; use carefully to avoid starvation.
- Circuit breaker: Prevents cascading failures; tune MaxTimeoutCount to match workload stability.
- Metrics: Use PerformanceMonitor to track hotspots and adjust priorities or intervals.
- Agent concurrency: Each agent runs on a temporary thread; avoid long synchronous operations inside agent Tick.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop appears stuck:
  - Check WatchdogTimeout; ensure UpdateHeartbeat is called during long operations.
  - Review logs for “Main thread hung” and “Watchdog: Main thread is dead”.
- Repeated timeouts for a component:
  - Verify TickTimeout and MaxTimeoutCount in configuration.
  - Inspect circuit breaker cooldown and logs for “Circuit breaker tripped”.
- Agent not responding:
  - Confirm agent is registered with SiliconBeingManager.
  - Check SiliconBeingRunner logs for “Being tick timed out” and “Circuit breaker tripped”.

**Section sources**
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [SiliconBeingManager.cs:131-142](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L131-L142)

## Conclusion
The runtime management system centers on a robust, clock-driven MainLoop that ensures predictable, fair, and observable operation across agents, timers, workflows, and maintenance tasks. Through timeouts, circuit breakers, watchdog supervision, and performance monitoring, it maintains system responsiveness and reliability. The TickObject pattern, agent lifecycle management, and flexible temporal modeling via IncompleteDate enable precise control over execution cadence and scheduling.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Examples and How-To

- Tick scheduling
  - Register a TickObject: [MainLoop.cs:65-76](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L76)
  - Define interval and priority in TickObject constructor: [TickObject.cs:39-46](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L46)
  - Drive workflow engine: [WorkflowTickObject.cs:32-38](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L32-L38)

- Performance metrics collection
  - Record metrics in agent code: [SiliconBeingManager.cs:377-380](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L377-L380)
  - Query aggregated records: [PerformanceMonitor.cs:86-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L105)

- Temporal event handling
  - Calendar-aware timers: [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
  - Flexible date/time ranges: [IncompleteDate.cs:83-124](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L83-L124)

- Relationship between runtime timing, agent execution cycles, and system responsiveness
  - MainLoop heartbeat and watchdog: [MainLoop.cs:55-58](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L55-L58), [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
  - Agent execution cycle and metrics: [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

**Section sources**
- [MainLoop.cs:55-58](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L55-L58)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [MainLoop.cs:65-76](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L76)
- [TickObject.cs:39-46](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L46)
- [WorkflowTickObject.cs:32-38](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L32-L38)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [PerformanceMonitor.cs:86-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L105)
- [TimerSystem.cs:455-511](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L511)
- [IncompleteDate.cs:83-124](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L83-L124)
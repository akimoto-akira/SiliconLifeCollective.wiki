# Main Loop and Scheduling System

<cite>
**Referenced Files in This Document**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [MemoryFadeService.cs](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [Plugin.cs (19-TickObject)](file://PluginDemo/19-TickObject/Plugin.cs)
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
This document explains the clock-driven execution model, priority-based scheduling, and orchestration of silicon beings through the Main Loop. It covers the TickObject mechanism, timeout handling, circuit breaker patterns, performance monitoring, curator priority response, and how user interactions can interrupt normal scheduling. Examples are provided for creating custom tick objects and understanding the scheduling algorithm.

## Project Structure
The Main Loop and scheduling system is implemented primarily under the Runtime and SiliconBeing modules:
- Main loop engine and lifecycle: MainLoop, CoreHost, CoreHostBuilder
- Scheduling primitive: TickObject
- Orchestration of beings: SiliconBeingManager and SiliconBeingRunner
- Built-in ticked services: MemoryFadeService, WorkflowTickObject
- Performance monitoring: PerformanceMonitor
- Timer subsystem: TimerSystem (calendar-based timers owned by beings)
- Example plugin demonstrating TickObject usage

```mermaid
graph TB
subgraph "Runtime"
ML["MainLoop"]
TO["TickObject"]
PM["PerformanceMonitor"]
CH["CoreHost"]
CHB["CoreHostBuilder"]
end
subgraph "Silicon Being"
SBM["SiliconBeingManager"]
SBR["SiliconBeingRunner"]
MFS["MemoryFadeService"]
WFTO["WorkflowTickObject"]
TS["TimerSystem"]
end
subgraph "Plugin Demo"
DEMO["19-TickObject Plugin"]
end
CH --> ML
CH --> SBM
CH --> MFS
ML --> PM
ML --> TO
SBM --> SBR
SBM --> TS
WFTO --> ML
MFS --> ML
DEMO --> TO
```

**Diagram sources**
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHostBuilder.cs:171-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L191)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)
- [Plugin.cs (19-TickObject):45-121](file://PluginDemo/19-TickObject/Plugin.cs#L45-L121)

**Section sources**
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHostBuilder.cs:171-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L191)

## Core Components
- MainLoop: Clock-driven loop that executes pre-tick callbacks, ticks the being manager, runs registered TickObjects with timeouts and circuit breakers, then post-tick callbacks. Provides heartbeat updates and a watchdog thread to detect hangs and restart the main thread.
- TickObject: Base class for periodic or per-frame tasks. Supports Interval accumulation and Priority ordering. Auto-registration is optional.
- SiliconBeingManager: A TickObject that orchestrates all silicon beings. Sorts runners so the curator runs first, enforces per-being timeouts and circuit breakers, and records performance metrics.
- SiliconBeingRunner: Executes a single being’s Tick on a temporary thread with timeout and circuit breaker logic.
- MemoryFadeService: A background TickObject that periodically applies memory decay across all beings.
- WorkflowTickObject: Drives the workflow engine at a regular interval.
- PerformanceMonitor: Thread-safe rolling statistics for named operations.
- TimerSystem: Calendar-based timer management owned by each being; integrates with the being’s lifecycle but not directly part of the Main Loop tick sequence.

**Section sources**
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)

## Architecture Overview
The Main Loop drives the system using a single-threaded clock. Each frame it:
- Updates heartbeat
- Runs pre-tick callbacks
- Ticks the SiliconBeingManager (which itself is a TickObject with highest priority)
- Iterates all registered TickObjects sorted by Priority
- Applies timeout enforcement and circuit breaker logic
- Runs post-tick callbacks

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant ML as "MainLoop"
participant Pre as "PreTickCallbacks"
participant SBM as "SiliconBeingManager"
participant TO as "Registered TickObjects"
participant Post as "PostTickCallbacks"
Host->>ML : Start()
loop Every Frame
ML->>ML : UpdateHeartbeat()
ML->>Pre : ExecuteWithTimeout(callback)
ML->>SBM : Tick(deltaTime)
SBM-->>ML : Beings executed with per-being timeouts
ML->>TO : For each TickObject (sorted by Priority)
TO-->>ML : OnTick(deltaTime) with timeout/circuit-breaker
ML->>Post : ExecuteWithTimeout(callback)
end
```

**Diagram sources**
- [CoreHost.cs:127-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L127-L159)
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

## Detailed Component Analysis

### MainLoop: Clock-driven execution, timeouts, and circuit breakers
- Execution model: Single background thread loops continuously, computing deltaTime from an internal Stopwatch.
- Heartbeat: Updated every frame; watchdog monitors staleness and can restart the main thread if hung.
- Callbacks: PreTick and PostTick hooks allow cross-cutting work around each frame.
- Being orchestration: Directly calls SiliconBeingManager.Tick without circuit breaker protection; heartbeats are updated before each being execution.
- TickObject execution: Copies lists for safe iteration, sorts by Priority, checks circuit breaker cooldown, executes with timeout, tracks consecutive timeouts, and trips breaker for 1-minute cooldown when threshold exceeded.
- Timeout enforcement: Each action runs on a temporary background thread; Join(timeout) determines success; cancellation and interruption are used to terminate runaway threads.

```mermaid
flowchart TD
Start(["Frame Entry"]) --> HB["Update Heartbeat"]
HB --> Pre["Run PreTick Callbacks"]
Pre --> Beings["Tick SiliconBeingManager"]
Beings --> Copy["Copy TickObjects and Callbacks"]
Copy --> Sort["Sort by Priority"]
Sort --> Iterate{"For each TickObject"}
Iterate --> CBCheck{"Circuit Breaker Active?"}
CBCheck --> |Yes| Skip["Skip this TickObject"]
CBCheck --> |No| Exec["ExecuteWithTimeout(Tick)"]
Exec --> Success{"Completed within timeout?"}
Success --> |Yes| ResetCount["Reset consecutive timeout count"]
Success --> |No| IncCount["Increment consecutive timeout count"]
IncCount --> Threshold{">= MaxTimeoutCount?"}
Threshold --> |Yes| Trip["Trip Circuit Breaker (1 min cooldown)"]
Threshold --> |No| Next["Next TickObject"]
ResetCount --> Next
Skip --> Next
Next --> Post["Run PostTick Callbacks"]
Post --> End(["Frame Exit"])
```

**Diagram sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)

**Section sources**
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [MainLoop.cs:347-397](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L347-L397)

### TickObject: Interval accumulation and priority
- Priority: Lower value means higher priority; MainLoop sorts registered TickObjects by this property.
- Interval: If zero, OnTick is called every frame; otherwise, elapsed time accumulates until Interval is reached, then OnTick is invoked and accumulator resets.
- Registration: Can auto-register via constructor or manually via MainLoop.Register.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime) void
#OnTick(deltaTime) void
}
class MainLoop {
+Register(tickObject) void
+Unregister(tickObject) void
-ExecuteTick(deltaTime) void
}
TickObject <.. MainLoop : "registered and sorted by Priority"
```

**Diagram sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)

**Section sources**
- [TickObject.cs:19-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L76)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)

### SiliconBeingManager: Curator priority and per-being safeguards
- Manager as TickObject: Registered with Priority=0 to run early in each frame.
- Curator priority: During OnTick, runners are sorted so the configured curator being executes first.
- Per-being execution: Each being runs on a temporary thread with timeout; failures increment consecutive timeouts and trip a 1-minute circuit breaker.
- Performance recording: After each being execution, elapsed time is recorded into PerformanceMonitor under a unique name.

```mermaid
classDiagram
class SiliconBeingManager {
+Start() void
+Stop() void
+RegisterBeing(being) void
+UnregisterBeing(being) void
+LoadPersistedBeings(factory) int
+GetCuratorBeing() SiliconBeingBase?
#OnTick(deltaTime) void
}
class SiliconBeingRunner {
+Execute(deltaTime) bool
+IsCircuitBreakerTripped bool
+ResetIfNeeded() void
}
class PerformanceMonitor {
+Record(name, elapsed) void
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
SiliconBeingManager --> PerformanceMonitor : "records stats"
```

**Diagram sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)

### MemoryFadeService and WorkflowTickObject: Background scheduled tasks
- MemoryFadeService: Periodically applies memory decay and archiving across all beings.
- WorkflowTickObject: Drives the workflow engine at a configurable interval.

```mermaid
classDiagram
class MemoryFadeService {
+TriggerDecayNow() void
+GetAllBeingsStateStatistics() Dictionary
#OnTick(deltaTime) void
}
class WorkflowTickObject {
#OnTick(deltaTime) void
}
MemoryFadeService --|> TickObject
WorkflowTickObject --|> TickObject
```

**Diagram sources**
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)

**Section sources**
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)

### TimerSystem: Calendar-based timers owned by beings
- Ownership: Each being has its own TimerSystem instance tied to the owner identity.
- Creation: One-shot and recurring timers computed via calendar resolvers.
- Triggering: Pending timers determined by a pluggable checker; triggers update state and persist changes.
- Integration: Not directly driven by MainLoop; beings use TimerSystem to schedule their own actions.

```mermaid
flowchart TD
Create["Create Timer (OneShot/Recurring)"] --> Resolve["Resolve next trigger via calendar resolver"]
Resolve --> Persist["Persist to storage"]
Persist --> CheckPending["HasPendingTimers / GetPendingTimers"]
CheckPending --> Trigger["Trigger and update state"]
Trigger --> Save["Save updated timers"]
```

**Diagram sources**
- [TimerSystem.cs:577-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L646)
- [TimerSystem.cs:696-719](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L696-L719)

**Section sources**
- [TimerSystem.cs:455-528](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L455-L528)
- [TimerSystem.cs:577-646](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L577-L646)
- [TimerSystem.cs:696-719](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L696-L719)

### Curator priority response and user interaction interruption
- Curator priority: The SiliconBeingManager sorts runners so the configured curator executes first each frame.
- User message behavior: When a user sends a message to the curator, the current being completes its round without interruption; the remaining queue is skipped; the loop restarts from the curator to ensure immediate responsiveness.

```mermaid
sequenceDiagram
participant User as "User"
participant IM as "IM Layer"
participant SBM as "SiliconBeingManager"
participant Curator as "Curator Being"
participant Others as "Other Beings"
User->>IM : Send message to Curator
IM->>SBM : Notify Curator message
SBM->>Others : Allow current being to finish its round
SBM->>SBM : Skip remaining queue
SBM->>Curator : Execute immediately (restart loop from Curator)
```

**Diagram sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

**Section sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

### Creating custom TickObjects and understanding scheduling
- Basic pattern: Inherit TickObject, implement OnTick(TimeSpan), set Interval and Priority, optionally control auto-registration.
- Manual registration: Use MainLoop.Register in plugin startup; unregister in plugin stop.
- Priority effects: Lower values execute earlier; demonstrated with high and low priority examples.
- Circuit breaker awareness: Long-running or failing OnTick may be tripped for 1 minute after exceeding max consecutive timeouts.

```mermaid
flowchart TD
Define["Define class : TickObject"] --> Ctor["Constructor(interval, autoRegister)"]
Ctor --> Register{"Auto-register?"}
Register --> |Yes| DoneA["Registered automatically"]
Register --> |No| Manual["Call MainLoop.Register(...)"]
DoneA --> Loop["MainLoop sorts by Priority"]
Manual --> Loop
Loop --> Accumulate["Accumulate elapsedTime"]
Accumulate --> Fire{"elapsedTime >= Interval?"}
Fire --> |Yes| OnTick["Invoke OnTick(deltaTime)"]
Fire --> |No| Wait["Wait for next frame"]
```

**Diagram sources**
- [TickObject.cs:39-69](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L69)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)
- [Plugin.cs (19-TickObject):127-194](file://PluginDemo/19-TickObject/Plugin.cs#L127-L194)

**Section sources**
- [TickObject.cs:39-69](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L69)
- [Plugin.cs (19-TickObject):45-121](file://PluginDemo/19-TickObject/Plugin.cs#L45-L121)
- [Plugin.cs (19-TickObject):127-194](file://PluginDemo/19-TickObject/Plugin.cs#L127-L194)

## Dependency Analysis
- CoreHost initializes configuration and starts MainLoop; registers MemoryFadeService and other services.
- MainLoop depends on Configuration for timeouts and thresholds, logs via LogManager, and uses PerformanceMonitor for metrics.
- SiliconBeingManager depends on Config for curator GUID and timeouts, and on ServiceLocator for dynamic replacement features.
- WorkflowTickObject depends on WorkflowEngine and self-registers with MainLoop.
- MemoryFadeService depends on MainLoop.BeingManager to iterate beings.

```mermaid
graph TB
CH["CoreHost"] --> ML["MainLoop"]
CH --> MFS["MemoryFadeService"]
ML --> PM["PerformanceMonitor"]
ML --> SBM["SiliconBeingManager"]
SBM --> SBR["SiliconBeingRunner"]
WFTO["WorkflowTickObject"] --> ML
MFS --> SBM
```

**Diagram sources**
- [CoreHost.cs:127-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L127-L159)
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [WorkflowTickObject.cs:22-54](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs#L22-L54)
- [MemoryFadeService.cs:20-82](file://src/SiliconLife.Core/SiliconBeing/MemoryFadeService.cs#L20-L82)

**Section sources**
- [CoreHost.cs:127-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L127-L159)
- [MainLoop.cs:18-199](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L199)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)

## Performance Considerations
- Rolling statistics: PerformanceMonitor maintains a fixed-size window of recent samples per operation to compute average/min/max and counts.
- Overhead: Recording occurs after each being execution; keep names stable and avoid excessive churn.
- Timeouts: Configure TickTimeout and MaxTimeoutCount to balance responsiveness and resilience; long-running tasks should cooperate with cancellation/interruption.
- Watchdog: Ensure heartbeat is updated during long operations to prevent false-positive hang detection.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop not progressing:
  - Verify Start was called and IsRunning is true.
  - Check watchdog logs for hang detection and restart events.
- TickObject not firing:
  - Confirm registration and non-zero Interval semantics.
  - Inspect Priority ordering and whether circuit breaker is tripped.
- Being not executing:
  - Check per-being timeout and circuit breaker status in SiliconBeingRunner.
  - Review PerformanceMonitor records for timing anomalies.
- Curator not responding quickly:
  - Ensure curator GUID is configured and SiliconBeingManager sorts runners accordingly.
  - Validate that user messages route to the curator and that the queue skip behavior is active.

**Section sources**
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)

## Conclusion
The Main Loop provides a deterministic, clock-driven execution model with robust safeguards: priority-based scheduling, per-action timeouts, and circuit breaker protection. Silicon beings are orchestrated with curator-first execution and graceful recovery from failures. Built-in services like MemoryFadeService and WorkflowTickObject demonstrate extensibility via TickObject. PerformanceMonitor offers actionable insights into runtime behavior. Together, these components deliver a resilient and responsive scheduling foundation for silicon beings and system-wide tasks.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Key configuration points referenced by the system
- TickTimeout: Maximum allowed duration for a single tick action.
- MaxTimeoutCount: Consecutive timeouts before circuit breaker trips.
- WatchdogTimeout: Duration without heartbeat before watchdog considers the main loop hung.
- CuratorGuid: Identifier of the curator being for priority response.

**Section sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:179-181](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L179-L181)
- [SiliconBeingManager.cs:197-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L197-L214)
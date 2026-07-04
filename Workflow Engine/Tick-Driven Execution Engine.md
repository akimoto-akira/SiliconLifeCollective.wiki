# Tick-Driven Execution Engine

<cite>
**Referenced Files in This Document**
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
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
This document explains the tick-driven execution model used by the engine to process active workflow instances every 60 seconds, evaluate transition conditions, and manage concurrent workflow execution. It covers timeout handling, error recovery, logging mechanisms, examples of custom tick objects, performance optimization strategies, debugging techniques for long-running workflows, scalability considerations, and monitoring approaches.

The system is built around a single-threaded main loop that periodically invokes registered TickObjects. A dedicated WorkflowTickObject drives the WorkflowEngine on a fixed interval (default 60 seconds). The engine evaluates transitions for all active instances, enforces role constraints, handles timeouts, persists state changes, and logs events.

## Project Structure
At runtime, the following components participate in the tick-driven execution:
- MainLoop orchestrates the global update cycle, manages TickObject registration, priority ordering, pre/post callbacks, circuit breaker logic, and watchdog-based restarts.
- TickObject provides a base class for periodic or per-frame tasks with configurable intervals and priorities.
- WorkflowTickObject integrates the WorkflowEngine into the main loop at a default 60-second interval.
- WorkflowEngine manages templates and instances, executes one transition per tick per instance, checks timeouts, and persists state and logs.
- Configuration exposes runtime parameters such as tick timeout, max consecutive timeouts, and watchdog timeout.

```mermaid
graph TB
ML["MainLoop<br/>Global scheduler"] --> TO["TickObject<br/>Base class"]
TO --> WFTO["WorkflowTickObject<br/>Interval=60s"]
WFTO --> WE["WorkflowEngine<br/>TickAsync()"]
WE --> WI["WorkflowInstance<br/>State + Metadata"]
WE --> WT["WorkflowTemplate<br/>States + Transitions"]
WE --> WL["WorkflowLog<br/>Audit trail"]
ML --> PM["PerformanceMonitor<br/>Execution stats"]
ML --> CFG["ConfigDataBase<br/>Runtime settings"]
```

**Diagram sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

**Section sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

## Core Components
- TickObject: Base class for periodic tasks; supports Interval accumulation and Priority ordering.
- MainLoop: Single-threaded scheduler with heartbeat, watchdog, circuit breaker, pre/post callbacks, and per-action timeout enforcement.
- WorkflowTickObject: Drives WorkflowEngine.TickAsync() every 60 seconds by default.
- WorkflowEngine: Manages templates and instances; selects applicable transitions, enforces roles, executes actions, persists state, logs transitions, and checks timeouts.
- Transition: Declarative rule with condition/action, optional TimeoutDays, Priority, RequiredRoles, and Metadata.
- WorkflowInstance: Holds current state, status, timestamps, metadata, and progress tracking.
- PerformanceMonitor: Rolling window statistics for named operations.
- ConfigDataBase: Runtime configuration including TickTimeout, MaxTimeoutCount, WatchdogTimeout.

Key behaviors:
- MainLoop sorts TickObjects by Priority and calls Tick(deltaTime) each frame.
- WorkflowTickObject uses a 60-second interval to call WorkflowEngine.TickAsync().
- WorkflowEngine iterates active instances, attempts one transition per instance per tick, then checks timeout.
- Timeouts are enforced via per-transition TimeoutDays; blocked instances are marked and notified.
- Circuit breaker protects against repeated timeouts by skipping problematic TickObjects for a cooldown period.

**Section sources**
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

## Architecture Overview
The tick-driven architecture centers on a deterministic, single-threaded loop that coordinates all scheduled work. Workflow processing is decoupled from the core loop through WorkflowTickObject, enabling predictable scheduling and isolation.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant WFTO as "WorkflowTickObject"
participant WE as "WorkflowEngine"
participant INST as "WorkflowInstance"
participant TPL as "WorkflowTemplate"
participant TR as "Transition"
participant LOG as "WorkflowLog"
ML->>WFTO : OnTick(deltaTime) every 60s
WFTO->>WE : TickAsync()
WE->>WE : Collect active instances
loop For each instance
WE->>TPL : Get template by name
WE->>TR : Find applicable transitions (FromState == CurrentState)
WE->>TR : Evaluate Condition(instance, services)
alt Condition true and roles satisfied
WE->>INST : Update CurrentState, MarkProgress()
WE->>TR : Execute Action(instance, services)
WE->>LOG : Add log entry
WE->>WE : Save instance
alt ToState is terminal
WE->>INST : Set Status = Completed
end
else Condition false or roles missing
WE->>WE : Skip transition
end
WE->>WE : CheckTimeoutAsync(instance, template)
end
```

**Diagram sources**
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)

## Detailed Component Analysis

### MainLoop: Global Scheduler and Resilience
Responsibilities:
- Maintain a sorted list of TickObjects by Priority.
- Execute pre/post callbacks, BeingManager ticks, and TickObject ticks within a single thread.
- Enforce per-action timeouts using temporary worker threads and cancellation/interrupt.
- Track consecutive timeouts and apply circuit breaker cooldowns.
- Monitor heartbeat and restart the main thread if hung.

Key features:
- Heartbeat updates ensure watchdog detects liveness.
- ExecuteWithTimeout wraps each action with a configurable timeout and safe termination.
- Pre/post callbacks allow instrumentation and metrics collection.

```mermaid
flowchart TD
Start(["ExecuteTick"]) --> CopyLists["Copy lists: tickObjects, preCallbacks, postCallbacks"]
CopyLists --> RunPre["Run preCallbacks with timeout"]
RunPre --> BeingTick["BeingManager.Tick(deltaTime)"]
BeingTick --> LoopTO{"For each TickObject"}
LoopTO --> CBCheck{"Circuit breaker active?"}
CBCheck --> |Yes| SkipTO["Skip this TickObject"] --> NextTO["Next TickObject"]
CBCheck --> |No| ExecTick["ExecuteWithTimeout(tickObject.Tick)"]
ExecTick --> Result{"Completed within timeout?"}
Result --> |Yes| ResetCounts["Reset consecutive timeout count"] --> NextTO
Result --> |No| IncCounts["Increment consecutive timeout count"]
IncCounts --> Threshold{">= MaxTimeoutCount?"}
Threshold --> |Yes| TripCB["Trip circuit breaker (cooldown)"] --> NextTO
Threshold --> |No| NextTO
NextTO --> RunPost["Run postCallbacks with timeout"]
RunPost --> End(["End"])
```

**Diagram sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

**Section sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

### TickObject: Periodic Task Abstraction
- Supports Interval accumulation; when elapsed time reaches Interval, OnTick is invoked.
- Auto-registration to MainLoop is optional; Priority controls execution order.
- Zero Interval means OnTick runs every frame.

Use cases:
- Timers, background workers, health checks, periodic cleanup.

**Section sources**
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)

### WorkflowTickObject: Integrating Workflows into the Main Loop
- Default interval is 60 seconds.
- Wraps WorkflowEngine.TickAsync() with try/catch and logs errors.
- Sets Priority lower than beings but higher than background tasks.

**Section sources**
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

### WorkflowEngine: State Machine and Transition Orchestration
Responsibilities:
- Manage templates and instances.
- Select applicable transitions based on FromState and Priority.
- Evaluate async conditions and enforce required roles.
- Execute transition actions, persist state, and record logs.
- Check timeouts per transition and mark instances as Blocked when exceeded.

Concurrency and safety:
- Uses locks to protect internal collections during reads/writes.
- One transition per instance per tick ensures determinism.

Role validation:
- Checks project role assignments against RequiredRoles.
- Sends throttled broadcast notifications when roles are insufficient.

Timeout handling:
- If no progress exceeds TimeoutDays, marks instance as Blocked and notifies curator being.

Persistence:
- Saves instances and logs to storage with error handling.

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)

### Custom Tick Objects: Examples and Patterns
The demo plugin shows how to create custom TickObjects:
- Auto-registering timers with specific intervals and priorities.
- Manual registration/unregistration lifecycle management.
- Demonstrating priority ordering and cleanup.

Best practices:
- Use meaningful intervals to avoid excessive CPU usage.
- Keep OnTick lightweight; offload heavy work to asynchronous services or background tasks.
- Unregister TickObjects during plugin stop to prevent leaks.

**Section sources**
- [Plugin.cs (19-TickObject Demo)](file://PluginDemo/19-TickObject/Plugin.cs)

## Dependency Analysis
High-level dependencies:
- MainLoop depends on TickObject implementations and Configuration for runtime behavior.
- WorkflowTickObject depends on WorkflowEngine and Logging.
- WorkflowEngine depends on ITimeStorage, IServiceProvider, and various workflow models.
- PerformanceMonitor is used by MainLoop to track operation timings.

```mermaid
classDiagram
class MainLoop {
+Register(TickObject)
+Unregister(TickObject)
+Start()
+Stop()
-ExecuteTick(deltaTime)
-ExecuteWithTimeout(action, deltaTime, timeout) bool
}
class TickObject {
+Priority int
+Interval TimeSpan
+Tick(deltaTime) void
#OnTick(deltaTime) void
}
class WorkflowTickObject {
+OnTick(deltaTime) void
}
class WorkflowEngine {
+CreateInstanceAsync(...)
+TickAsync()
-TryTransitionAsync(instance)
-CheckTimeoutAsync(instance, template)
-SaveInstance(instance)
-AddLog(log)
}
class WorkflowInstance
class WorkflowTemplate
class Transition
class WorkflowLog
class PerformanceMonitor {
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary
}
class ConfigDataBase {
+TickTimeout TimeSpan
+MaxTimeoutCount int
+WatchdogTimeout TimeSpan
}
MainLoop --> TickObject : "manages"
WorkflowTickObject --|> TickObject
WorkflowTickObject --> WorkflowEngine : "drives"
WorkflowEngine --> WorkflowInstance : "manages"
WorkflowEngine --> WorkflowTemplate : "uses"
WorkflowEngine --> Transition : "evaluates/executes"
WorkflowEngine --> WorkflowLog : "records"
MainLoop --> PerformanceMonitor : "tracks"
MainLoop --> ConfigDataBase : "reads"
```

**Diagram sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowInstance.cs](file://src/SiliconLife.Core/Workflow/WorkflowInstance.cs)
- [WorkflowTemplate.cs](file://src/SiliconLife.Core/Workflow/WorkflowTemplate.cs)
- [Transition.cs](file://src/SiliconLife.Core/Workflow/Transition.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

**Section sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

## Performance Considerations
- Deterministic single-threaded loop reduces contention and simplifies debugging.
- Per-action timeout prevents any single TickObject from blocking the entire loop.
- Circuit breaker avoids cascading failures by temporarily skipping problematic TickObjects.
- Rolling performance samples enable detection of slow operations without persistent overhead.

Optimization strategies:
- Tune TickTimeout and MaxTimeoutCount to balance responsiveness and resilience.
- Prefer longer intervals for non-critical tasks; use zero Interval only for high-frequency, lightweight operations.
- Offload heavy I/O or network calls to asynchronous services and return quickly from OnTick.
- Use RoleValidation throttling to reduce notification noise.

Monitoring approaches:
- Use PerformanceMonitor to track named operations and review average/min/max times.
- Inspect workflow logs for transition history and timeout events.
- Observe MainLoop heartbeat and watchdog logs for liveness and restarts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Workflow not progressing:
  - Verify transition conditions and RequiredRoles are satisfied.
  - Check Instance.Status and Metadata for role check status and blocked transitions.
  - Review WorkflowLog entries for failed transitions or timeouts.
- Long-running workflows stuck:
  - Ensure LastProgressAt is updated by calling MarkProgress after meaningful work.
  - Confirm TimeoutDays is configured appropriately for critical transitions.
- High CPU or unresponsiveness:
  - Check for TickObjects with zero Interval performing heavy work.
  - Inspect circuit breaker trips and timeout counts for problematic TickObjects.
  - Validate TickTimeout and MaxTimeoutCount settings.
- Watchdog restarts:
  - Investigate heartbeat updates and long-running operations that may block the main loop.
  - Reduce blocking operations or increase WatchdogTimeout cautiously.

Logging and diagnostics:
- Use ILogger across components to capture warnings, errors, and informational messages.
- Query WorkflowEngine logs for detailed transition histories and timeout events.
- Use PerformanceMonitor snapshots to identify slow operations.

**Section sources**
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [WorkflowLog.cs](file://src/SiliconLife.Core/Workflow/WorkflowLog.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

## Conclusion
The tick-driven execution model provides a robust, deterministic framework for managing workflow lifecycles. By combining a single-threaded scheduler, configurable intervals, strict timeout enforcement, and comprehensive logging, the system ensures reliable progression of workflows while protecting against failures and resource exhaustion. Scalability is achieved through careful design of transitions, role validation, and observability via performance metrics and logs.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Options Relevant to Tick-Driven Execution
- TickTimeout: Maximum duration allowed for each tick action before timing out.
- MaxTimeoutCount: Consecutive timeouts before circuit breaker activation.
- WatchdogTimeout: Duration without heartbeat before watchdog considers the main loop hung.

**Section sources**
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)

### Example Custom Tick Object Pattern
- Inherit TickObject and implement OnTick(TimeSpan deltaTime).
- Choose an appropriate Interval and Priority.
- Optionally auto-register in constructor or register manually via MainLoop.Register.
- Unregister in plugin stop to clean up resources.

**Section sources**
- [Plugin.cs (19-TickObject Demo)](file://PluginDemo/19-TickObject/Plugin.cs)
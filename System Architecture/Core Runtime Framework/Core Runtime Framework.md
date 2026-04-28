# Core Runtime Framework

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [TestTickObject.cs](file://src/SiliconLife.Default/Runtime/TestTickObject.cs)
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
This document describes the core runtime framework that orchestrates the entire Silicon Life Collective system. It focuses on the CoreHost class as the central application lifecycle manager, the CoreHostBuilder pattern for configuring and constructing the host, the MainLoop execution engine as the heart of continuous operation, the TickObject pattern for time-based operations, and the PerformanceMonitor for system health tracking. Practical examples demonstrate host initialization, service registration workflows, and graceful shutdown procedures, along with threading considerations, error handling strategies, and integration patterns.

## Project Structure
The core runtime resides in the SiliconLife.Core project under the Runtime namespace, with supporting components in ServiceLocator and SiliconBeing. The default implementation demonstrates end-to-end initialization and integration in Program.cs.

```mermaid
graph TB
subgraph "SiliconLife.Core"
Runtime["Runtime<br/>CoreHost, CoreHostBuilder, MainLoop, TickObject, PerformanceMonitor"]
Service["ServiceLocator"]
Being["SiliconBeingManager"]
end
subgraph "SiliconLife.Default"
Program["Program.cs<br/>Application entry point"]
TestTick["TestTickObject.cs<br/>Example TickObject"]
end
Program --> Runtime
Program --> Service
Runtime --> Service
Runtime --> Being
TestTick --> Runtime
```

**Diagram sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [SiliconBeingManager.cs:170-316](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L316)
- [Program.cs:28-332](file://src/SiliconLife.Default/Program.cs#L28-L332)
- [TestTickObject.cs:21-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L21-L43)

**Section sources**
- [CoreHost.cs:14-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L14-L152)
- [CoreHostBuilder.cs:14-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L14-L180)
- [MainLoop.cs:16-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L16-L375)
- [ServiceLocator.cs:14-147](file://src/SiliconLife.Core/ServiceLocator.cs#L14-L147)
- [Program.cs:28-332](file://src/SiliconLife.Default/Program.cs#L28-L332)

## Core Components
- CoreHost: Central application lifecycle manager that registers services, starts MainLoop, and coordinates graceful shutdown.
- CoreHostBuilder: Fluent builder pattern for constructing CoreHost with configured services and dependencies.
- MainLoop: Static execution engine that drives continuous operation via tick-based scheduling, with watchdog monitoring and circuit breakers.
- TickObject: Base class for time-based operations with interval-based ticking and priority ordering.
- PerformanceMonitor: Thread-safe recorder and aggregator for operation execution times with rolling statistics.
- ServiceLocator: Central registry for core services and per-being permission managers.

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

## Architecture Overview
The runtime architecture centers around CoreHost and CoreHostBuilder for composition, ServiceLocator for dependency registration, MainLoop for continuous execution, and PerformanceMonitor for health tracking. SiliconBeingManager integrates with MainLoop for being lifecycle management.

```mermaid
classDiagram
class CoreHost {
+StartAsync()
+StopAsync()
+ChatSystem
+IMManager
+BeingManager
+Config
+Storage
}
class CoreHostBuilder {
+SetConfig(config)
+SetStorage(storage)
+SetTimeStorage(timeStorage)
+SetChatSystem(chatSystem)
+SetAuditLogger(auditLogger)
+SetGlobalACL(globalAcl)
+SetIMProvider(provider)
+SetIMManager(imManager)
+SetBeingFactory(factory)
+SetDynamicBeingLoader(loader)
+SetTokenUsageAuditManager(manager)
+SetStreamCancellationManager(manager)
+Build()
}
class MainLoop {
+Start()
+Stop()
+Register(tickObject)
+Unregister(tickObject)
+RegisterPreTickCallback(callback)
+RegisterPostTickCallback(callback)
+UpdateHeartbeat()
+PerformanceMonitor
+BeingManager
+IsRunning
}
class TickObject {
+Priority
+Interval
+Tick(deltaTime)
#OnTick(deltaTime)
}
class PerformanceMonitor {
+Record(name, executionTime)
+GetRecord(name)
+GetAllRecords()
+Clear()
}
class ServiceLocator {
+Register<T>(service)
+Get<T>()
+Clear()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
}
class SiliconBeingManager {
+RegisterBeing(being)
+UnregisterBeing(being)
+Tick(deltaTime)
}
CoreHost --> CoreHostBuilder : "constructed by"
CoreHost --> ServiceLocator : "registers services"
CoreHost --> MainLoop : "starts"
MainLoop --> TickObject : "drives"
MainLoop --> PerformanceMonitor : "tracks"
MainLoop --> SiliconBeingManager : "manages"
ServiceLocator --> CoreHost : "provides services"
```

**Diagram sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [SiliconBeingManager.cs:170-316](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L316)

## Detailed Component Analysis

### CoreHost: Application Lifecycle Manager
CoreHost orchestrates the application lifecycle:
- Service Registration: Registers configured services into ServiceLocator, including ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IIMProvider, TokenUsageAuditManager, and StreamCancellationManager.
- Startup Sequence: Sets configuration into MainLoop, starts MainLoop, and starts IMManager asynchronously if present.
- Graceful Shutdown: Cancels, stops MainLoop, awaits IMManager completion, and clears ServiceLocator.

```mermaid
sequenceDiagram
participant App as "Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant IM as "IMManager"
App->>Builder : Configure services
App->>Builder : Build()
Builder-->>App : CoreHost
App->>Host : StartAsync()
Host->>Locator : Register services
Host->>Loop : SetConfig(config)
Host->>Loop : Start()
alt IMManager configured
Host->>IM : StartAsync()
end
App-->>App : Running
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [Program.cs:120-137](file://src/SiliconLife.Default/Program.cs#L120-L137)

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [Program.cs:120-137](file://src/SiliconLife.Default/Program.cs#L120-L137)

### CoreHostBuilder: Fluent Configuration Pattern
CoreHostBuilder enables fluent configuration of all runtime services:
- Setters for Config, Storage, TimeStorage, ChatSystem, AuditLogger, GlobalACL, IMProvider, IMManager, ISiliconBeingFactory, DynamicBeingLoader, TokenUsageAuditManager, and StreamCancellationManager.
- Build returns a CoreHost instance with the configured components.
- Debug logging tracks each Set* call and final component count.

```mermaid
flowchart TD
Start(["Start Builder"]) --> SetConfig["SetConfig(...)"]
SetConfig --> SetStorage["SetStorage(...)"]
SetStorage --> SetTimeStorage["SetTimeStorage(...)"]
SetTimeStorage --> SetChatSystem["SetChatSystem(...)"]
SetChatSystem --> SetAuditLogger["SetAuditLogger(...)"]
SetAuditLogger --> SetGlobalACL["SetGlobalACL(...)"]
SetGlobalACL --> SetIMProvider["SetIMProvider(...)"]
SetIMProvider --> SetIMManager["SetIMManager(...)"]
SetIMManager --> SetBeingFactory["SetBeingFactory(...)"]
SetBeingFactory --> SetDynamicBeingLoader["SetDynamicBeingLoader(...)"]
SetDynamicBeingLoader --> SetTokenUsageAuditManager["SetTokenUsageAuditManager(...)"]
SetTokenUsageAuditManager --> SetStreamCancellationManager["SetStreamCancellationManager(...)"]
SetStreamCancellationManager --> Build["Build() -> CoreHost"]
Build --> End(["CoreHost ready"])
```

**Diagram sources**
- [CoreHostBuilder.cs:61-155](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L61-L155)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)

**Section sources**
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)

### MainLoop: Continuous Execution Engine
MainLoop is the heart of continuous operation:
- Threading: Runs on a dedicated background thread and a watchdog thread. Uses CancellationTokenSource for controlled shutdown.
- Heartbeat: Maintains a heartbeat timestamp updated by long-running operations to prevent watchdog false positives.
- Tick Execution: Executes pre-tick callbacks, ticks SiliconBeingManager directly, iterates registered TickObject instances in priority order, and executes post-tick callbacks.
- Timeout Protection: Each tick operation runs on a temporary thread with configurable timeout; failures increment consecutive timeout counts and trigger circuit breaker cooldown.
- Watchdog: Monitors heartbeat and thread liveness; restarts the main thread if hung or dead.
- Performance Monitoring: Provides access to PerformanceMonitor for recording tick execution times.

```mermaid
sequenceDiagram
participant Loop as "MainLoop.Run()"
participant Watch as "MainLoop.WatchdogRun()"
participant Pre as "Pre-tick callbacks"
participant BM as "SiliconBeingManager"
participant TO as "TickObject instances"
participant Post as "Post-tick callbacks"
participant PM as "PerformanceMonitor"
Loop->>Loop : UpdateHeartbeat()
Loop->>Pre : ExecuteWithTimeout(callback, deltaTime, timeout)
Loop->>BM : Tick(deltaTime)
Loop->>TO : Iterate by priority
TO->>TO : ExecuteWithTimeout(Tick, deltaTime, timeout)
TO->>PM : Record(name, elapsed)
Loop->>Post : ExecuteWithTimeout(callback, deltaTime, timeout)
Watch->>Watch : Check heartbeat and thread liveness
alt Thread hung or dead
Watch->>Loop : RestartMainThread()
end
```

**Diagram sources**
- [MainLoop.cs:172-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L375)
- [SiliconBeingManager.cs:291-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L291-L303)

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-316](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L316)

### TickObject: Time-Based Operations
TickObject defines the interface for time-based operations:
- Priority: Lower values indicate higher priority; MainLoop sorts registered TickObject instances accordingly.
- Interval: If zero, OnTick is invoked on every update; otherwise, accumulation occurs until the interval elapses.
- Auto-registration: Can automatically register to MainLoop during construction.
- OnTick: Abstract method implemented by derived classes to handle tick events.

```mermaid
flowchart TD
Start(["Tick(deltaTime)"]) --> IntervalCheck{"Interval == 0?"}
IntervalCheck --> |Yes| OnTick["OnTick(deltaTime)"]
IntervalCheck --> |No| Accumulate["elapsedTime += deltaTime"]
Accumulate --> Threshold{"elapsedTime >= Interval?"}
Threshold --> |Yes| OnTick2["OnTick(elapsedTime)<br/>elapsedTime = 0"]
Threshold --> |No| Wait["Wait for next tick"]
OnTick --> End(["Done"])
OnTick2 --> End
Wait --> End
```

**Diagram sources**
- [TickObject.cs:54-76](file://src/SiliconLife.Core/Runtime/TickObject.cs#L54-L76)

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

### PerformanceMonitor: System Health Tracking
PerformanceMonitor captures and aggregates execution times:
- Rolling Window: Maintains up to MaxSamples (100) recent execution times per operation name.
- Recording: Adds new samples and discards oldest when exceeding capacity.
- Aggregation: Computes average, min, max, and count for each operation.
- Thread Safety: Uses locks to protect concurrent access.

```mermaid
flowchart TD
Start(["Record(name, executionTime)"]) --> Lookup["Lookup samples for name"]
Lookup --> Add["Add sample to list"]
Add --> Overflow{"Count > MaxSamples?"}
Overflow --> |Yes| Discard["Remove oldest sample"]
Overflow --> |No| Log["Log debug message"]
Discard --> Log
Log --> End(["Done"])
```

**Diagram sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### ServiceLocator: Central Registry
ServiceLocator provides a thread-safe singleton registry:
- Service Registration: Register<T>(service) stores instances keyed by type.
- Service Retrieval: Get<T>() retrieves registered services; returns null if not found.
- Permission Managers: Separate registry for per-being PermissionManager instances.
- Cleanup: Clear() removes all services and permission managers during shutdown.

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

### Practical Examples

#### Host Initialization and Startup
- Program.cs constructs services, registers some via ServiceLocator, builds CoreHost via CoreHostBuilder, and starts it.
- Example path: [Program.cs:64-137](file://src/SiliconLife.Default/Program.cs#L64-L137)

#### Service Registration Workflow
- CoreHost.StartAsync registers ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IIMProvider, TokenUsageAuditManager, and StreamCancellationManager into ServiceLocator.
- Example path: [CoreHost.cs:61-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L111)

#### Shutdown Procedure
- CoreHost.StopAsync cancels, stops MainLoop, awaits IMManager completion, and clears ServiceLocator.
- Example path: [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)

#### TickObject Usage
- TestTickObject demonstrates interval-based ticking with automatic registration.
- Example path: [TestTickObject.cs:21-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L21-L43)

**Section sources**
- [Program.cs:64-137](file://src/SiliconLife.Default/Program.cs#L64-L137)
- [CoreHost.cs:61-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L111)
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [TestTickObject.cs:21-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L21-L43)

## Dependency Analysis
The runtime components exhibit clear separation of concerns:
- CoreHost depends on CoreHostBuilder for construction and ServiceLocator for service registration.
- MainLoop depends on TickObject for scheduling, PerformanceMonitor for metrics, and SiliconBeingManager for being lifecycle.
- ServiceLocator provides loose coupling for cross-component access.
- Program.cs composes all pieces and coordinates startup/shutdown.

```mermaid
graph TB
Program["Program.cs"] --> CoreHostBuilder
Program --> ServiceLocator
CoreHostBuilder --> CoreHost
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> TickObject
MainLoop --> PerformanceMonitor
MainLoop --> SiliconBeingManager
```

**Diagram sources**
- [Program.cs:120-137](file://src/SiliconLife.Default/Program.cs#L120-L137)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:64-86](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L86)

**Section sources**
- [Program.cs:120-137](file://src/SiliconLife.Default/Program.cs#L120-L137)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:64-86](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L86)

## Performance Considerations
- MainLoop uses a dedicated background thread and a watchdog thread to ensure responsiveness and detect hangs.
- ExecuteWithTimeout runs each tick operation on a temporary thread with configurable timeout to prevent stalls.
- Circuit breaker protects against repeated timeouts by skipping failing TickObject instances for a cooldown period.
- PerformanceMonitor maintains a rolling window of execution times to track hotspots without memory growth.
- Heartbeat updates help distinguish between long-running operations and system hangs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop Hangs: Watchdog detects lack of heartbeat and attempts to interrupt/restart the main thread. Review long-running operations and call MainLoop.UpdateHeartbeat periodically.
- Timeout Failures: If a TickObject consistently times out, it will trip the circuit breaker and be skipped for a cooldown period. Investigate heavy computations or blocking I/O.
- Shutdown Delays: Ensure IMManager.StartAsync completes and that ServiceLocator.Clear is called to release resources.
- Service Not Found: Verify CoreHost.StartAsync registered all intended services into ServiceLocator.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [ServiceLocator.cs:137-145](file://src/SiliconLife.Core/ServiceLocator.cs#L137-L145)

## Conclusion
The core runtime framework establishes a robust foundation for the Silicon Life Collective system. CoreHost and CoreHostBuilder provide a clean composition model, MainLoop delivers resilient continuous execution with watchdog monitoring and circuit breakers, TickObject enables structured time-based operations, and PerformanceMonitor offers actionable insights into system performance. Together, these components support scalable, maintainable, and observable system behavior.
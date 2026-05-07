# Core Runtime

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Program.cs](file://src/SiliconLife.Fast/Program.cs)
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
This document describes the Core Runtime system that powers the Silicon Life platform. It focuses on the CoreHost architecture as the central runtime engine, the MainLoop that orchestrates continuous execution, the TickObject pattern for time-sliced operations, the ServiceLocator pattern for dependency injection and service discovery, and the performance monitoring and safety mechanisms that keep the system stable and scalable. It also explains how subsystems register with CoreHost and participate in the main execution cycle, along with startup and shutdown procedures and error handling.

## Project Structure
The Core Runtime resides primarily under the SiliconLife.Core project, with supporting components in other modules:
- Runtime: CoreHost, CoreHostBuilder, MainLoop, TickObject, PerformanceMonitor
- Service discovery: ServiceLocator
- Subsystems integrated into the runtime: SiliconBeingManager, WorkflowTickObject
- Plugin system: PluginLoader
- Example host bootstrap: Program.cs (Fast profile)

```mermaid
graph TB
subgraph "Core Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
TO["TickObject"]
PMon["PerformanceMonitor"]
SL["ServiceLocator"]
end
subgraph "Subsystems"
SBM["SiliconBeingManager"]
WFO["WorkflowTickObject"]
end
subgraph "Integration"
PL["PluginLoader"]
PRG["Program (Fast)"]
end
CHB --> CH
CH --> SL
CH --> ML
ML --> SBM
ML --> TO
ML --> PMon
SBM --> TO
WFO --> TO
CH --> PL
PRG --> CH
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Program.cs](file://src/SiliconLife.Fast/Program.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Program.cs](file://src/SiliconLife.Fast/Program.cs)

## Core Components
- CoreHost: Central host that owns lifecycle, registers services into ServiceLocator, starts MainLoop, and manages graceful shutdown.
- CoreHostBuilder: Fluent builder to configure and construct CoreHost with services and storages.
- MainLoop: Continuous execution engine that schedules TickObject instances, manages callbacks, and monitors health via a watchdog.
- TickObject: Base class for time-sliced operations with interval-based ticking and priority ordering.
- PerformanceMonitor: Rolling statistics recorder for named operations to track execution times.
- ServiceLocator: Thread-safe singleton registry for core services and per-being permission managers.
- SiliconBeingManager: Manages silicon beings’ lifecycle and executes their ticks with timeouts and circuit breakers.
- WorkflowTickObject: Example TickObject that drives workflow engine on a periodic schedule.
- PluginLoader: Secure plugin loader that scans, validates, and loads plugins with isolation and lifecycle hooks.

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

## Architecture Overview
The Core Runtime follows a centralized, event-driven model:
- CoreHost orchestrates startup and shutdown, registering services and delegating to MainLoop.
- MainLoop continuously iterates, computing delta time, invoking pre/post-tick callbacks, driving SiliconBeingManager, and iterating through registered TickObject instances with priority and circuit-breaker protections.
- ServiceLocator provides centralized access to services and per-being permission managers.
- PerformanceMonitor captures timing metrics for operations, including beings’ ticks.
- PluginLoader integrates third-party extensions safely with lifecycle hooks.

```mermaid
sequenceDiagram
participant App as "Application"
participant CH as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant TO as "TickObject"
participant PM as "PerformanceMonitor"
App->>CH : Build via CoreHostBuilder<br/>Set services and storages
App->>CH : StartAsync()
CH->>SL : Register services
CH->>ML : SetConfig + Start
ML->>SBM : Tick(deltaTime)
ML->>TO : Tick(deltaTime) per priority
TO-->>PM : Record(name, elapsed)
ML-->>App : Running with watchdog and callbacks
App->>CH : StopAsync()
CH->>ML : Stop()
CH->>SL : Clear()
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Detailed Component Analysis

### CoreHost and CoreHostBuilder
CoreHost is the root container that:
- Registers services into ServiceLocator (chat system, IM manager, silicon being manager, audit logger, global ACL, factories, loaders, providers, token usage audit manager, stream cancellation manager).
- Starts MainLoop and optionally starts IMManager asynchronously.
- Supports graceful shutdown by signaling cancellation, stopping MainLoop, awaiting IMManager, clearing ServiceLocator, and unloading plugins.

CoreHostBuilder provides a fluent API to attach configuration, storages, chat system, audit logger, global ACL, IM provider, IM manager, silicon being factory, dynamic being loader, token usage audit manager, stream cancellation manager, and plugin directory.

```mermaid
classDiagram
class CoreHostBuilder {
+ConfigDataBase Config
+IStorage Storage
+ITimeStorage TimeStorage
+ChatSystem ChatSystem
+AuditLogger AuditLogger
+GlobalACL GlobalAcl
+IIMProvider IMProvider
+IMManager IMManager
+ISiliconBeingFactory BeingFactory
+DynamicBeingLoader DynamicBeingLoader
+TokenUsageAuditManager TokenUsageAuditManager
+StreamCancellationManager StreamCancellationManager
+string PluginDirectory
+SetConfig(ConfigDataBase)
+SetStorage(IStorage)
+SetTimeStorage(ITimeStorage)
+SetChatSystem(ChatSystem)
+SetAuditLogger(AuditLogger)
+SetGlobalACL(GlobalACL)
+SetIMProvider(IIMProvider)
+SetIMManager(IMManager)
+SetBeingFactory(ISiliconBeingFactory)
+SetDynamicBeingLoader(DynamicBeingLoader)
+SetTokenUsageAuditManager(TokenUsageAuditManager)
+SetStreamCancellationManager(StreamCancellationManager)
+SetPluginDirectory(string)
+Build() CoreHost
}
class CoreHost {
-CoreHostBuilder _builder
+StartAsync() Task
+StopAsync() Task
+ChatSystem ChatSystem
+IMManager IMManager
+BeingManager SiliconBeingManager
+Config ConfigDataBase
+Storage IStorage
}
CoreHostBuilder --> CoreHost : "Build()"
```

**Diagram sources**
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)

### MainLoop: Continuous Execution Engine
MainLoop drives the runtime with:
- A dedicated loop that measures delta time and invokes ExecuteTick.
- Pre-tick and post-tick callback registration for cross-cutting concerns.
- A watchdog thread that monitors heartbeat and restarts the main thread if hung.
- Priority-sorted TickObject iteration with per-object circuit breaker and timeout handling.
- Direct, unprotected tick of SiliconBeingManager to ensure timely being updates.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure current time and delta"]
Measure --> Heartbeat["Update heartbeat"]
Heartbeat --> PreCB["Invoke pre-tick callbacks"]
PreCB --> Being["SiliconBeingManager.Tick(deltaTime)"]
Being --> Iterate["Iterate registered TickObject with priority"]
Iterate --> CBCheck{"Circuit breaker tripped?"}
CBCheck --> |Yes| Next["Skip tick"]
CBCheck --> |No| Timeout["Execute with timeout"]
Timeout --> Success{"Completed?"}
Success --> |Yes| Reset["Reset timeout counter"]
Success --> |No| Inc["Increment consecutive timeout count"]
Inc --> Threshold{"Reached max timeout count?"}
Threshold --> |Yes| Trip["Trip circuit breaker (cooldown)"]
Threshold --> |No| Next
Trip --> Next
Reset --> PostCB["Invoke post-tick callbacks"]
PostCB --> LoopBack["Repeat while not cancelled"]
```

**Diagram sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

**Section sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)

### TickObject Pattern: Time-Sliced Operations
TickObject defines a base class for time-sliced work:
- Priority controls ordering among registered objects.
- Interval determines tick cadence; zero means every tick.
- Auto-registration to MainLoop upon construction.
- OnTick receives the elapsed time since last tick (or accumulated time if interval-based).

```mermaid
classDiagram
class TickObject {
-TimeSpan _elapsedTime
+int Priority
+TimeSpan Interval
+Tick(deltaTime)
<<abstract>> +OnTick(deltaTime)
}
class WorkflowTickObject {
-WorkflowEngine _engine
+WorkflowTickObject(engine, interval?)
+OnTick(deltaTime)
}
TickObject <|-- WorkflowTickObject
```

**Diagram sources**
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

**Section sources**
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)

### ServiceLocator: Dependency Injection and Discovery
ServiceLocator is a thread-safe singleton registry:
- Registers and retrieves services by type.
- Provides convenience getters for common services (chat system, IM manager, audit logger, global ACL, factories, storage factories, project manager, etc.).
- Manages per-being PermissionManager instances keyed by UUID.
- Supports clearing on shutdown.

```mermaid
classDiagram
class ServiceLocator {
-Dictionary~Type,object~ _services
-Dictionary~Guid,PermissionManager~ _permissionManagers
+Register~T~(T)
+Get~T~() T
+RegisterPermissionManager(Guid, PermissionManager)
+GetPermissionManager(Guid) PermissionManager
+UnregisterPermissionManager(Guid)
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

**Section sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

### Performance Monitoring
PerformanceMonitor tracks rolling statistics for named operations:
- Records execution times and maintains a fixed-size window of samples.
- Computes average, min, max, count, and last execution timestamp.
- Provides aggregated records and supports clearing.

```mermaid
classDiagram
class PerformanceMonitor {
-Dictionary~string,TimeSpan[]~ _executionTimes
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string,PerformanceRecord~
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
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

**Section sources**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)

### SiliconBeingManager: Being Lifecycle and Safety
SiliconBeingManager:
- Manages silicon beings and executes their ticks sequentially on dedicated runners.
- Each runner enforces per-being timeout and circuit breaker logic.
- Prioritizes the curator being and records performance via PerformanceMonitor.
- Supports dynamic replacement/migration of beings and permission callback updates.

```mermaid
classDiagram
class SiliconBeingRunner {
-SiliconBeingBase _being
-int _consecutiveTimeoutCount
-bool _circuitBreakerTripped
-DateTime _circuitBreakerResetTime
+Execute(deltaTime) bool
+IsCircuitBreakerTripped bool
+ResetIfNeeded()
}
class SiliconBeingManager {
-SiliconBeingBase[] _beings
-Dictionary~SiliconBeingBase,SiliconBeingRunner~ _runners
+RegisterBeing(being)
+UnregisterBeing(being)
+GetBeing(Guid) SiliconBeingBase?
+GetAllBeings() SiliconBeingBase[]
+ReplaceBeing(Guid, Type) bool
+ReplaceWithDefault(Guid)
+ReplacePermissionCallback(Guid, Type)
+ResetPermissionCallback(Guid)
+OnTick(deltaTime)
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
```

**Diagram sources**
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

**Section sources**
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

### Plugin System Integration
PluginLoader:
- Scans plugin directories and loads assemblies in isolated contexts.
- Enforces strict security rules: forbidden namespaces/types/members, unsafe markers, and string-based bypass detection.
- Invokes plugin lifecycle hooks: OnLoad, OnStart, OnStop, OnUnload.
- Integrates with CoreHost via CoreHostBuilder.SetPluginDirectory and CoreHost registers PluginLoader into ServiceLocator.

```mermaid
sequenceDiagram
participant CH as "CoreHost"
participant CHB as "CoreHostBuilder"
participant PL as "PluginLoader"
participant P as "IPlugin"
CHB->>CHB : SetPluginDirectory(path)
CH->>PL : new PluginLoader(path)
CH->>PL : LoadAll()
PL->>P : OnLoad()
CH->>PL : NotifyAllStarted()
PL->>P : OnStart()
CH->>PL : NotifyAllStopping()
PL->>P : OnStop()
CH->>PL : UnloadAll()
PL->>P : OnUnload()
```

**Diagram sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)

**Section sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)

### Startup and Shutdown Procedures
Startup:
- CoreHostBuilder constructs CoreHost with configured services and storages.
- CoreHost.StartAsync registers services into ServiceLocator, sets configuration into MainLoop, starts MainLoop, notifies plugins, and starts IMManager if present.

Shutdown:
- CoreHost.StopAsync signals cancellation, stops MainLoop, awaits IMManager, clears ServiceLocator, and unloads plugins.

```mermaid
sequenceDiagram
participant App as "Application"
participant CH as "CoreHost"
participant ML as "MainLoop"
participant SL as "ServiceLocator"
participant PL as "PluginLoader"
App->>CH : StartAsync()
CH->>SL : Register services
CH->>ML : SetConfig + Start
CH->>PL : NotifyAllStarted()
App-->>CH : Running
App->>CH : StopAsync()
CH->>PL : NotifyAllStopping()
CH->>ML : Stop()
CH->>SL : Clear()
CH->>PL : UnloadAll()
```

**Diagram sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

### Examples of Subsystem Participation
- WorkflowTickObject: Implements TickObject to periodically tick the workflow engine with a configurable interval and lower-than-beings priority.
- SiliconBeingManager: Inherits TickObject but intentionally not auto-registered; MainLoop ticks it directly to ensure timely being updates.
- PluginLoader: Integrated via CoreHostBuilder.SetPluginDirectory and registered into ServiceLocator; CoreHost notifies plugins on start/stop/unload.

**Section sources**
- [WorkflowTickObject.cs](file://src/SiliconLife.Core/Workflow/WorkflowTickObject.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)

## Dependency Analysis
- CoreHost depends on CoreHostBuilder for configuration and on ServiceLocator for service registration.
- MainLoop depends on TickObject instances, PerformanceMonitor for metrics, and SiliconBeingManager for beings’ ticks.
- ServiceLocator is used by CoreHost, SiliconBeingManager, and ToolManager to resolve services and per-being permission managers.
- PluginLoader is optional and integrated through CoreHostBuilder and CoreHost.

```mermaid
graph LR
CHB["CoreHostBuilder"] --> CH["CoreHost"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
ML --> PM["PerformanceMonitor"]
ML --> SBM["SiliconBeingManager"]
ML --> TO["TickObject"]
SBM --> TO
CH --> PL["PluginLoader"]
```

**Diagram sources**
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

**Section sources**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

## Performance Considerations
- Time-sliced scheduling: TickObject intervals and priorities ensure predictable CPU sharing among subsystems.
- Circuit breakers: Both MainLoop and SiliconBeingRunner enforce per-object and per-being timeouts with cooldown windows to protect stability.
- Watchdog: Prevents hangs by detecting lack of heartbeat and restarting the main loop thread.
- Metrics: PerformanceMonitor captures rolling statistics for operational visibility and tuning.
- Scalability: MainLoop sorts TickObjects by priority, allowing critical subsystems to preempt background tasks. PluginLoader’s isolation prevents unstable plugins from affecting the core.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop hangs: Watchdog detects missing heartbeat and restarts the main thread; investigate long-running operations that fail to call heartbeat updates.
- TickObject or being timeouts: Circuit breaker trips after repeated timeouts; verify resource contention, blocking operations, or excessive work per tick.
- Plugin failures: PluginLoader rejects assemblies violating security rules; review forbidden namespaces/types/members and unsafe markers.
- Shutdown delays: Ensure IMManager is awaited and ServiceLocator is cleared; confirm cancellation tokens are respected by subsystems.

**Section sources**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)

## Conclusion
The Core Runtime system centers on CoreHost and MainLoop to orchestrate a safe, observable, and extensible execution environment. The TickObject pattern enables fair, time-sliced participation from subsystems, while ServiceLocator and PluginLoader enable modular composition and secure extension. PerformanceMonitor and watchdogs provide observability and resilience. Together, these components deliver a robust foundation for the Silicon Life platform.
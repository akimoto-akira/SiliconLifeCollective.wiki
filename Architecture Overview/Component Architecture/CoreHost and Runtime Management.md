# CoreHost and Runtime Management

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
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
This document explains the CoreHost component, which acts as the central orchestrator for the Silicon Life Collective runtime. It covers how CoreHost assembles and manages core services, registers them into a service locator, initializes and coordinates MainLoop, integrates configuration, and manages lifecycle events from startup to graceful shutdown. It also documents the builder pattern used by CoreHostBuilder, configuration loading patterns, initialization sequences, and provides guidance on extending CoreHost with custom services.

## Project Structure
The runtime is implemented primarily under SiliconLife.Core/Runtime and related subsystems:
- Core orchestration: CoreHost, CoreHostBuilder
- Execution loop: MainLoop, TickObject, PerformanceMonitor
- Service registry: ServiceLocator
- Configuration: Config, ConfigDataBase (used via concrete implementations in app projects)
- Application entry points demonstrate typical assembly and wiring: Default and Fast programs

```mermaid
graph TB
subgraph "Runtime Core"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
SL["ServiceLocator"]
CFG["Config"]
PM["PerformanceMonitor"]
TO["TickObject"]
end
subgraph "Application Entry Points"
DEF["Program.cs (Default)"]
FAST["Program.cs (Fast)"]
end
DEF --> CHB
FAST --> CHB
CHB --> CH
CH --> SL
CH --> ML
CH --> CFG
ML --> PM
ML --> TO
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)

## Core Components
- CoreHost: Root host that owns application lifecycle, wires services into ServiceLocator, starts MainLoop, and manages IM manager and plugin lifecycle hooks.
- CoreHostBuilder: Fluent builder that collects configured components and builds a CoreHost instance.
- ServiceLocator: Thread-safe singleton registry for services, permission managers, and tool assemblies.
- MainLoop: Central execution loop with tick scheduling, pre/post callbacks, watchdog monitoring, circuit breaker protection, and performance monitoring.
- Config: Singleton configuration manager that loads/saves typed configuration data and updates logging levels.
- PerformanceMonitor: Tracks rolling statistics for named operations.
- TickObject: Base class for periodic or per-frame updateable objects integrated with MainLoop.

Key responsibilities:
- Assembly and registration: CoreHost uses CoreHostBuilder properties to register services into ServiceLocator.
- Lifecycle management: StartAsync sets up services and starts MainLoop; StopAsync performs graceful teardown.
- Coordination: CoreHost interacts with MainLoop (tick loop), IMManager (IM provider integration), and plugins (load/start/stop/unload).

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)

## Architecture Overview
CoreHost sits at the center of the runtime, coordinating service registration, MainLoop activation, and IM manager lifecycle. The builder pattern decouples configuration from instantiation, while ServiceLocator provides global access to registered services.

```mermaid
classDiagram
class CoreHost {
+StartAsync() Task
+StopAsync() Task
+ChatSystem ChatSystem?
+IMManager IMManager?
+BeingManager SiliconBeingManager?
+Config ConfigDataBase?
+Storage IStorage?
}
class CoreHostBuilder {
+SetConfig(ConfigDataBase) CoreHostBuilder
+SetStorage(IStorage) CoreHostBuilder
+SetTimeStorage(ITimeStorage) CoreHostBuilder
+SetChatSystem(ChatSystem) CoreHostBuilder
+SetAuditLogger(AuditLogger) CoreHostBuilder
+SetGlobalACL(GlobalACL) CoreHostBuilder
+SetIMProvider(IIMProvider) CoreHostBuilder
+SetIMManager(IMManager) CoreHostBuilder
+SetBeingFactory(ISiliconBeingFactory) CoreHostBuilder
+SetDynamicBeingLoader(DynamicBeingLoader) CoreHostBuilder
+SetTokenUsageAuditManager(TokenUsageAuditManager) CoreHostBuilder
+SetStreamCancellationManager(StreamCancellationManager) CoreHostBuilder
+SetPluginDirectories(string[]) CoreHostBuilder
+Build() CoreHost
}
class ServiceLocator {
+Register<T>(T) void
+Get<T>() T?
+Clear() void
+TypeRegistry ITypeRegistry?
+ObjectFactory IObjectFactory?
}
class MainLoop {
+Start() void
+Stop() void
+Register(TickObject) void
+Unregister(TickObject) void
+SetConfig(ConfigDataBase) void
+UpdateHeartbeat() void
+BeingManager SiliconBeingManager
+PerformanceMonitor PerformanceMonitor
}
class Config {
+Initialize(ConfigDataBase) void
+LoadConfig() void
+SaveConfig() void
+Reload() void
+Data ConfigDataBase
}
CoreHostBuilder --> CoreHost : "Build()"
CoreHost --> ServiceLocator : "Registers services"
CoreHost --> MainLoop : "Start/Stop"
CoreHost --> Config : "Uses ConfigDataBase"
MainLoop --> Config : "Reads timeouts"
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Detailed Component Analysis

### CoreHost: Orchestrator and Lifecycle Manager
CoreHost is constructed via CoreHostBuilder and exposes high-level accessors to key services. Its primary responsibilities:
- Register configured services into ServiceLocator (e.g., ChatSystem, IMManager, BeingManager, AuditLogger, GlobalACL, factories, dynamic loader, token usage audit, stream cancellation manager).
- Ensure base registries are present (ITypeRegistry, IObjectFactory) if not already provided.
- Optionally load plugins from configured directories and register PluginLoader.
- Configure MainLoop with ConfigDataBase and start it.
- Register MemoryFadeService to MainLoop.
- Notify plugins of host start and start IMManager asynchronously.
- On StopAsync: signal cancellation, notify plugins stopping, stop MainLoop, await IMManager task, clear ServiceLocator, unload plugins.

```mermaid
sequenceDiagram
participant App as "Application Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant IM as "IMManager"
participant Plugins as "PluginLoader"
App->>Builder : Set* methods
App->>Builder : Build()
Builder-->>App : CoreHost
App->>Host : StartAsync()
Host->>Locator : Register services (ChatSystem, IMManager, etc.)
Host->>Locator : Ensure TypeRegistry/ObjectFactory
Host->>Plugins : LoadAll() (if directories set)
Host->>Locator : Register PluginLoader
Host->>Loop : SetConfig(ConfigDataBase)
Host->>Loop : Start()
Host->>Loop : Register(MemoryFadeService)
Host->>Plugins : NotifyAllStarted()
Host->>IM : StartAsync() (if configured)
App->>Host : StopAsync()
Host->>Plugins : NotifyAllStopping()
Host->>Loop : Stop()
Host->>IM : Await task completion
Host->>Locator : Clear()
Host->>Plugins : UnloadAll()
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)
- [Program.cs (Default):174-191](file://src/SiliconLife.Default/Program.cs#L174-L191)
- [Program.cs (Fast):204-221](file://src/SiliconLife.Fast/Program.cs#L204-L221)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)

### CoreHostBuilder: Fluent Configuration and Dependency Injection Setup
CoreHostBuilder encapsulates all configurable components and exposes fluent Set* methods. It does not perform DI resolution itself; instead, it holds references to fully constructed instances and passes them to CoreHost during Build(). Typical usage:
- Create concrete services (storage, chat system, audit logger, ACL, IM provider/manager, being factory, dynamic loader, token usage audit manager, stream cancellation manager).
- Configure plugin directories for auto-discovery.
- Call Build() to produce CoreHost.

Key behaviors:
- Logging of each Set* call for diagnostics.
- Build() counts configured components and constructs CoreHost with the builder instance.

Extension points:
- Add new Set* methods to support additional services.
- Provide default values or validation within Set* methods.

**Section sources**
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)

### ServiceLocator: Central Registry and Per-Being Permission Managers
ServiceLocator is a thread-safe singleton providing:
- Generic registration and retrieval of services by type.
- Convenience accessors for common services (ChatSystem, IMManager, AuditLogger, GlobalACL, BeingFactory, BeingManager, DynamicBeingLoader, TokenUsageAudit).
- Factories for storage types and path resolvers.
- Per-being PermissionManager mapping keyed by Guid.
- Tool assembly registration for discovery by ToolManager.
- Clear() for cleanup during shutdown.

Integration with CoreHost:
- CoreHost registers core services into ServiceLocator during StartAsync.
- Applications may register additional services before building CoreHost (e.g., TypeRegistry, ObjectFactory, storage factories).

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Program.cs (Default):62-109](file://src/SiliconLife.Default/Program.cs#L62-L109)
- [Program.cs (Fast):82-136](file://src/SiliconLife.Fast/Program.cs#L82-L136)

### MainLoop: Execution Engine, Watchdog, and Circuit Breaker
MainLoop is a static execution engine responsible for:
- Running a background thread that executes ticks.
- Maintaining a list of TickObject instances sorted by priority.
- Executing pre/post tick callbacks around each tick.
- Calling BeingManager.Tick(deltaTime) directly without circuit breaker protection.
- Protecting TickObject executions with timeout enforcement and circuit breaker cooldown after repeated timeouts.
- Monitoring heartbeat and restarting main thread if hung or dead.
- Providing PerformanceMonitor for tracking operation timings.

Initialization and coordination:
- CoreHost calls MainLoop.SetConfig(ConfigDataBase) and MainLoop.Start().
- CoreHost registers MemoryFadeService to MainLoop.
- Applications can register additional TickObjects (e.g., WorkflowTickObject).

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> UpdateHB["Update Heartbeat"]
UpdateHB --> ExecuteTick["ExecuteTick(deltaTime)"]
ExecuteTick --> PreCallbacks["Run PreTick Callbacks"]
PreCallbacks --> BeingTick["BeingManager.Tick(deltaTime)"]
BeingTick --> TickObjects["Iterate TickObjects"]
TickObjects --> CBCheck{"Circuit Breaker Active?"}
CBCheck --> |Yes| SkipTick["Skip Tick"]
CBCheck --> |No| ExecWithTimeout["ExecuteWithTimeout(Tick)"]
ExecWithTimeout --> TimeoutResult{"Completed Within Timeout?"}
TimeoutResult --> |Yes| ResetCounters["Reset Consecutive Counters"]
TimeoutResult --> |No| IncrementCount["Increment Consecutive Counters"]
IncrementCount --> Threshold{"Exceeded MaxTimeoutCount?"}
Threshold --> |Yes| TripCB["Trip Circuit Breaker (Cooldown)"]
Threshold --> |No| Continue["Continue"]
ResetCounters --> PostCallbacks["Run PostTick Callbacks"]
TripCB --> PostCallbacks
Continue --> PostCallbacks
PostCallbacks --> NextTick["Next Iteration"]
NextTick --> UpdateHB
```

**Diagram sources**
- [MainLoop.cs:180-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L341)
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)

**Section sources**
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

### Config: Configuration Loading and Global Updates
Config is a singleton managing typed configuration data:
- Initialize(ConfigDataBase) sets the active configuration and updates logging minimum level.
- LoadConfig/SaveConfig/Reload delegate to the underlying ConfigDataBase implementation.
- Uses ReaderWriterLockSlim for optimized read/write concurrency.

Integration with CoreHost:
- CoreHost receives ConfigDataBase via CoreHostBuilder and passes it to MainLoop.SetConfig.
- Applications initialize Config early in program startup and load configuration before building CoreHost.

**Section sources**
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [Program.cs (Default):55-57](file://src/SiliconLife.Default/Program.cs#L55-L57)
- [Program.cs (Fast):75-77](file://src/SiliconLife.Fast/Program.cs#L75-L77)

### Example Initialization Sequences (Default and Fast Programs)
Both Default and Fast programs demonstrate consistent patterns:
- Register localizations and config type converter.
- Initialize Config with DefaultConfigData and load configuration.
- Register TypeRegistry and ObjectFactory before plugin loading.
- Resolve plugin directories and load plugins.
- Construct core services (storage, time storage, chat system, audit logger, ACL, IM provider/manager, being factory, dynamic loader, token usage audit manager, stream cancellation manager).
- Build CoreHost using CoreHostBuilder and call StartAsync.
- Notify plugins started, create curator if configured, load persisted beings, start web server.

These examples illustrate how to extend CoreHost functionality by adding more Set* configurations and registering additional services into ServiceLocator prior to building CoreHost.

**Section sources**
- [Program.cs (Default):174-191](file://src/SiliconLife.Default/Program.cs#L174-L191)
- [Program.cs (Fast):204-221](file://src/SiliconLife.Fast/Program.cs#L204-L221)

## Dependency Analysis
CoreHost depends on:
- CoreHostBuilder for configuration.
- ServiceLocator for service registration and retrieval.
- MainLoop for execution loop control.
- Optional PluginLoader for plugin lifecycle.
- IMManager for IM integration.

MainLoop depends on:
- ConfigDataBase for timeouts and thresholds.
- BeingManager for being lifecycle ticks.
- PerformanceMonitor for timing metrics.
- TickObject for extensible periodic tasks.

ServiceLocator depends on:
- Registered services and factories.
- PermissionManager instances per being.
- Tool assemblies for discovery.

```mermaid
graph LR
CH["CoreHost"] --> CHB["CoreHostBuilder"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
CH --> PL["PluginLoader"]
CH --> IM["IMManager"]
ML --> CFG["ConfigDataBase"]
ML --> BM["BeingManager"]
ML --> PM["PerformanceMonitor"]
ML --> TO["TickObject"]
SL --> SVC["Registered Services"]
SL --> PMGR["PermissionManagers"]
SL --> TA["ToolAssemblies"]
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)

## Performance Considerations
- MainLoop enforces per-tick timeouts and circuit breaker cooldowns to prevent long-running or failing TickObjects from degrading overall performance.
- PerformanceMonitor tracks rolling statistics for named operations, aiding in identifying bottlenecks.
- Use appropriate TickObject intervals to balance responsiveness and CPU usage.
- Avoid heavy work inside TickObject.Tick; offload to background tasks where possible.
- Monitor watchdog logs for heartbeats and restarts to detect hangs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Services not found: Ensure CoreHost.StartAsync has been called and required services were registered via CoreHostBuilder or ServiceLocator before building CoreHost.
- MainLoop not ticking: Verify MainLoop.Start was invoked and no exceptions occurred in ExecuteWithTimeout; check logs for timeout warnings and circuit breaker trips.
- Watchdog restarts: If MainLoop watchdog triggers, inspect long-running operations and ensure UpdateHeartbeat is called appropriately by long-running tasks.
- IMManager not starting: Confirm IMManager is set via CoreHostBuilder and StartAsync completes; check logs for IM manager start messages.
- Plugin lifecycle problems: Ensure NotifyAllStarted and NotifyAllStopping are called at correct times; verify plugin directories are correctly resolved and loaded.

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)
- [Program.cs (Default):174-191](file://src/SiliconLife.Default/Program.cs#L174-L191)
- [Program.cs (Fast):204-221](file://src/SiliconLife.Fast/Program.cs#L204-L221)

## Conclusion
CoreHost serves as the central orchestrator for the Silicon Life Collective runtime, leveraging CoreHostBuilder for declarative configuration, ServiceLocator for centralized service access, and MainLoop for robust execution with safeguards. By following the documented initialization patterns and extension points, developers can integrate custom services, manage lifecycles gracefully, and maintain high reliability through timeouts, circuit breakers, and watchdog monitoring.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Extending CoreHost Functionality
To add custom services:
- Implement your service interfaces and constructors.
- In your application’s Program, construct the service and pass it to CoreHostBuilder via a new Set* method (extend CoreHostBuilder accordingly).
- Ensure CoreHost.StartAsync registers the service into ServiceLocator.
- Optionally register additional factories or paths in ServiceLocator before building CoreHost.

Example reference patterns:
- Default and Fast programs show comprehensive wiring of storage, chat, audit, ACL, IM, being factory, dynamic loader, token usage audit, and stream cancellation manager.

**Section sources**
- [Program.cs (Default):174-191](file://src/SiliconLife.Default/Program.cs#L174-L191)
- [Program.cs (Fast):204-221](file://src/SiliconLife.Fast/Program.cs#L204-L221)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
# Core System Design

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the foundational architecture of Silicon Life Collective, focusing on the CoreHost pattern as the central application lifecycle manager. It details how CoreHost orchestrates service registration through ServiceLocator, manages the MainLoop execution cycle, and coordinates plugin lifecycle events. It also documents the CoreHostBuilder configuration pattern and the service locator pattern implementation, providing practical examples of service registration, lifecycle management, and component initialization. The relationships among CoreHost, MainLoop, and ServiceLocator are mapped to show how they form the backbone of the system's clock-driven scheduling and dependency management.

## Project Structure
The core runtime and infrastructure live primarily under src/SiliconLife.Core, with application-specific bootstrap logic under src/SiliconLife.Default. The structure emphasizes separation of concerns:
- Runtime orchestration: CoreHost, CoreHostBuilder, MainLoop
- Dependency management: ServiceLocator
- Scheduling primitives: TickObject, PerformanceMonitor
- Plugin system: PluginLoader
- Application bootstrap: Program.cs

```mermaid
graph TB
subgraph "Core Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
SL["ServiceLocator"]
TO["TickObject"]
PM["PerformanceMonitor"]
PL["PluginLoader"]
end
subgraph "Application Bootstrap"
PRG["Program (Default App)"]
end
PRG --> CHB
CHB --> CH
CH --> SL
CH --> ML
CH --> PL
ML --> TO
ML --> PM
SL --> TO
```

**Diagram sources**
- [CoreHost.cs:22-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L191)
- [CoreHostBuilder.cs:21-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L191)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [ServiceLocator.cs:22-206](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L206)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [PluginLoader.cs:22-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L168)
- [Program.cs:32-396](file://src/SiliconLife.Default/Program.cs#L32-L396)

**Section sources**
- [CoreHost.cs:14-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L14-L191)
- [CoreHostBuilder.cs:14-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L14-L191)
- [MainLoop.cs:14-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L14-L399)
- [ServiceLocator.cs:14-206](file://src/SiliconLife.Core/ServiceLocator.cs#L14-L206)
- [TickObject.cs:14-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L14-L77)
- [PerformanceMonitor.cs:14-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L14-L140)
- [PluginLoader.cs:14-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L14-L168)
- [Program.cs:32-396](file://src/SiliconLife.Default/Program.cs#L32-L396)

## Core Components
This section introduces the primary building blocks of the core system and their roles:
- CoreHost: Central lifecycle manager that registers services, starts MainLoop, and coordinates shutdown.
- CoreHostBuilder: Fluent builder for constructing CoreHost with configured components.
- ServiceLocator: Thread-safe singleton registry for core services and per-being permission managers.
- MainLoop: Static scheduler that runs TickObject instances, manages timing, and applies safety mechanisms.
- TickObject: Base class for time-driven components with priority and interval semantics.
- PerformanceMonitor: Rolling statistics recorder for named operations.
- PluginLoader: Secure plugin discovery, loading, and lifecycle notification.

**Section sources**
- [CoreHost.cs:22-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L191)
- [CoreHostBuilder.cs:21-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L191)
- [ServiceLocator.cs:22-206](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L206)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [PluginLoader.cs:22-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L168)

## Architecture Overview
The system follows a clock-driven scheduling model with centralized dependency management:
- CoreHostBuilder constructs CoreHost with configured services and backends.
- CoreHost registers services into ServiceLocator, initializes essential factories, loads plugins, starts MainLoop, and activates IM manager.
- MainLoop maintains a sorted list of TickObject instances by priority, executes pre/post callbacks, ticks SiliconBeingManager, and iterates registered TickObject instances with timeout protection and circuit breaker logic.
- ServiceLocator provides a central registry for services and per-being permission managers, enabling loose coupling and controlled access.
- PluginLoader discovers and loads plugins securely, notifying them of lifecycle events.

```mermaid
sequenceDiagram
participant App as "Application"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant Plugins as "PluginLoader"
App->>Builder : Configure components
Builder-->>App : CoreHost
App->>Host : StartAsync()
Host->>Locator : Register services
Host->>Loop : SetConfig + Start
Host->>Plugins : LoadAll + Register
Plugins-->>Host : NotifyAllStarted
Note over Loop,Host : MainLoop executes TickObjects<br/>with timeouts and circuit breakers
App->>Host : StopAsync()
Host->>Plugins : NotifyAllStopping + UnloadAll
Host->>Loop : Stop
Host->>Locator : Clear
```

**Diagram sources**
- [CoreHostBuilder.cs:64-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L64-L191)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:86-204](file://src/SiliconLife.Core/ServiceLocator.cs#L86-L204)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [PluginLoader.cs:35-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L35-L168)

## Detailed Component Analysis

### CoreHost: Central Lifecycle Manager
CoreHost orchestrates the application lifecycle:
- Registers configured services into ServiceLocator (ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IMProvider, TokenUsageAuditManager, StreamCancellationManager).
- Ensures ITypeRegistry and IObjectFactory are registered if missing.
- Loads plugins via PluginLoader and notifies them when the host is fully started.
- Starts MainLoop and registers MemoryFadeService to the loop.
- Starts IMManager asynchronously if present.
- Provides graceful StopAsync with cancellation, plugin notifications, MainLoop stop, and ServiceLocator cleanup.

Practical examples:
- Service registration: CoreHost registers ChatSystem, IMManager, and other services during StartAsync.
- Lifecycle management: CoreHost coordinates plugin lifecycle via PluginLoader notifications.
- Component initialization: CoreHost ensures essential factories are registered before plugins load.

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)

### CoreHostBuilder: Configuration Pattern
CoreHostBuilder provides a fluent API to configure components:
- Setters for Config, Storage, TimeStorage, ChatSystem, AuditLogger, GlobalACL, IMProvider, IMManager, ISiliconBeingFactory, DynamicBeingLoader, TokenUsageAuditManager, StreamCancellationManager, and PluginDirectory.
- Build returns a CoreHost instance with the configured components.
- Logs component counts and build actions for observability.

Practical examples:
- Configuration flow: Program.cs demonstrates chaining Set* methods and calling Build.
- Component selection: Only non-null components are registered by CoreHost.

**Section sources**
- [CoreHostBuilder.cs:64-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L64-L191)
- [Program.cs:160-174](file://src/SiliconLife.Default/Program.cs#L160-L174)

### ServiceLocator: Central Registry
ServiceLocator is a thread-safe singleton registry:
- Provides typed getters for registered services (ChatSystem, IMManager, AuditLogger, GlobalACL, ISiliconBeingFactory, SiliconBeingManager, DynamicBeingLoader, TokenUsageAuditManager, IProjectManager, ITypeRegistry, IObjectFactory).
- Supports registering and retrieving services by type.
- Manages per-being PermissionManager instances keyed by Guid.
- Tracks additional tool assemblies for ToolManager discovery.
- Supports clearing all registrations during shutdown.

Practical examples:
- Registration: Program.cs registers TypeRegistry, ObjectFactory, storage factories, ProjectManager, and WorkflowEngine.
- Resolution: Components retrieve services via ServiceLocator.Instance.GetService<T>() or property accessors.

**Section sources**
- [ServiceLocator.cs:36-204](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L204)
- [Program.cs:64-112](file://src/SiliconLife.Default/Program.cs#L64-L112)

### MainLoop: Clock-Driven Scheduler
MainLoop is a static scheduler that:
- Maintains a sorted list of TickObject instances by priority.
- Computes delta time and executes ExecuteTick per iteration.
- Executes pre/post callbacks, ticks SiliconBeingManager directly, and iterates TickObjects with timeout protection.
- Implements a watchdog thread that monitors heartbeat and restarts the main thread if hung.
- Applies circuit breaker logic to skip failing TickObjects temporarily.

Practical examples:
- TickObject registration: Components inherit from TickObject and are auto-registered; MainLoop sorts by Priority.
- Timeout protection: ExecuteWithTimeout runs callbacks on temporary threads with configurable timeouts.
- Watchdog: WatchdogRun monitors heartbeat and restarts the main thread if needed.

**Section sources**
- [MainLoop.cs:127-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L399)
- [TickObject.cs:39-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L77)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### TickObject: Time-Driven Components
TickObject defines the base class for time-driven components:
- Priority controls execution order; lower values have higher priority.
- Interval semantics: If zero, OnTick fires on every update; otherwise accumulates deltaTime and fires when threshold is reached.
- Auto-registration to MainLoop via constructor when autoRegister is true.
- Tick(deltaTime) accumulates time and triggers OnTick when interval elapses.

Practical examples:
- Subclassing: Components inherit TickObject and implement OnTick.
- Registration: Constructor can auto-register to MainLoop.

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

### PerformanceMonitor: Statistics Recorder
PerformanceMonitor records execution times for named operations:
- Stores rolling samples with a fixed maximum size.
- Computes average, min, max execution times and invocation count.
- Provides GetRecord and GetAllRecords for reporting.

Practical examples:
- Recording: Components can record performance metrics for operations.
- Reporting: Applications can query aggregated statistics.

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### PluginLoader: Secure Plugin System
PluginLoader manages plugin discovery and lifecycle:
- Discovers plugin directories and loads assemblies with security scanning.
- Enforces capability declarations and security rules to prevent forbidden operations.
- Notifies plugins of lifecycle events: OnLoad, OnStart, OnStop, OnUnload.
- Supports unloading collectible contexts for safe removal.

Practical examples:
- Loading: Program.cs initializes PluginLoader and loads plugins.
- Notifications: CoreHost and Program notify plugins when the host is started/stopping.

**Section sources**
- [PluginLoader.cs:35-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L35-L168)
- [CoreHost.cs:134-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L134-L150)
- [Program.cs:69-73](file://src/SiliconLife.Default/Program.cs#L69-L73)

## Dependency Analysis
The following diagram shows key dependencies among core components:

```mermaid
classDiagram
class CoreHost {
+StartAsync() Task
+StopAsync() Task
+ChatSystem
+IMManager
+BeingManager
+Config
+Storage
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
+SetPluginDirectory(string) CoreHostBuilder
+Build() CoreHost
}
class ServiceLocator {
+Register~T~(T) void
+Get~T~() T?
+Clear() void
+ChatSystem
+IMManager
+BeingManager
+BeingFactory
+DynamicBeingLoader
+TokenUsageAuditManager
+ProjectManager
+TypeRegistry
+ObjectFactory
}
class MainLoop {
+Start() void
+Stop() void
+Register(TickObject) void
+Unregister(TickObject) void
+SetConfig(ConfigDataBase) void
+BeingManager
+PerformanceMonitor
}
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime) void
<<abstract>> +OnTick(deltaTime) void
}
class PluginLoader {
+LoadAll() void
+NotifyAllStarted() void
+NotifyAllStopping() void
+UnloadAll() void
}
CoreHost --> CoreHostBuilder : "constructed by"
CoreHost --> ServiceLocator : "registers services"
CoreHost --> MainLoop : "starts"
CoreHost --> PluginLoader : "loads"
MainLoop --> TickObject : "registers/sorts"
ServiceLocator --> TickObject : "resolves"
```

**Diagram sources**
- [CoreHost.cs:22-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L191)
- [CoreHostBuilder.cs:21-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L191)
- [ServiceLocator.cs:22-206](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L206)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PluginLoader.cs:22-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L168)

**Section sources**
- [CoreHost.cs:22-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L191)
- [CoreHostBuilder.cs:21-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L191)
- [ServiceLocator.cs:22-206](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L206)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PluginLoader.cs:22-168](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L168)

## Performance Considerations
- MainLoop timeout protection: ExecuteWithTimeout runs callbacks on temporary threads with configurable timeouts to prevent stalls from blocking the main loop.
- Circuit breaker: Failing TickObjects are skipped for a cooldown period after exceeding a consecutive timeout threshold.
- Watchdog: A separate watchdog thread monitors heartbeat and restarts the main thread if it becomes unresponsive.
- Rolling statistics: PerformanceMonitor maintains a fixed-size rolling window of execution times for named operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- MainLoop hangs: The watchdog thread detects lack of heartbeat and restarts the main thread. Review logs for warnings about timeouts and circuit breaker tripping.
- Plugin load failures: PluginLoader scans for forbidden namespaces/types/members and logs violations. Ensure plugins declare capabilities appropriately and avoid forbidden APIs.
- Service not found: Verify that services are registered in ServiceLocator before attempting to resolve them. Use GetService<T>() or property accessors.
- Graceful shutdown: CoreHost.StopAsync cancels the main loop, waits for IMManager, clears ServiceLocator, and unloads plugins. Ensure all components respect cancellation tokens.

**Section sources**
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)
- [PluginLoader.cs:453-543](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L453-L543)
- [ServiceLocator.cs:107-118](file://src/SiliconLife.Core/ServiceLocator.cs#L107-L118)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)

## Conclusion
Silicon Life Collective’s core system is built around the CoreHost pattern as the central lifecycle manager, coordinating service registration via ServiceLocator, and driving execution through MainLoop’s clock-driven scheduling. CoreHostBuilder provides a flexible configuration mechanism, while ServiceLocator enables centralized dependency management. The system’s robustness is reinforced by MainLoop’s timeout protection, circuit breaker logic, and watchdog monitoring, along with PluginLoader’s secure plugin lifecycle management. Together, these components form a cohesive foundation for scalable, maintainable, and secure application behavior.
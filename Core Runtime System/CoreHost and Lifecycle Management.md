# CoreHost and Lifecycle Management

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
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
This document explains the CoreHost system as the root application lifecycle manager. It covers:
- Initialization via the CoreHostBuilder pattern
- Registration of services into ServiceLocator
- Graceful shutdown procedures
- The StartAsync and StopAsync methods
- How services like ChatSystem, IMManager, SiliconBeingManager, and PluginLoader are registered and managed
- Concrete examples of host configuration, startup sequences, and cleanup processes
- Error handling during startup, dependency resolution order, and extension points for custom service registration

## Project Structure
The CoreHost is part of the core runtime layer and integrates with several subsystems:
- Core runtime: CoreHost, CoreHostBuilder, MainLoop
- Service registry: ServiceLocator
- Plugins: PluginLoader
- Domain services: ChatSystem, IMManager, SiliconBeingManager
- Application entry points: Program classes that wire everything together

```mermaid
graph TB
subgraph "Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
SL["ServiceLocator"]
PL["PluginLoader"]
end
subgraph "Domain Services"
CS["ChatSystem"]
IMM["IMManager"]
SBM["SiliconBeingManager"]
end
subgraph "Applications"
PDef["Program (Default)"]
PFas["Program (Fast)"]
end
CHB --> CH
CH --> SL
CH --> ML
CH --> PL
CH --> IMM
CH --> CS
CH --> SBM
PDef --> CHB
PFas --> CHB
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

## Core Components
- CoreHost: Root lifecycle manager; registers services, starts MainLoop, activates IMManager, coordinates plugin lifecycle.
- CoreHostBuilder: Fluent builder to configure and build a CoreHost instance.
- ServiceLocator: Thread-safe singleton registry for services and per-being permission managers.
- MainLoop: Central tick loop with watchdog, circuit breaker, and pre/post tick callbacks.
- PluginLoader: Discovers, loads, scans, and manages plugins; exposes OnStart/OnStop/OnUnload lifecycle hooks.
- ChatSystem: In-memory session management backed by time-series storage.
- IMManager: Bridges external IM providers to ChatSystem and orchestrates message processing queues.
- SiliconBeingManager: Manages silicon beings, their runners, and persistence loading.

Key responsibilities:
- Dependency wiring and ordering
- Startup and shutdown orchestration
- Extension points for custom services and plugins

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)

## Architecture Overview
The CoreHost orchestrates the entire application lifecycle. It uses CoreHostBuilder to collect configured components, then wires them into ServiceLocator, initializes MainLoop, and finally starts IMManager and plugins.

```mermaid
sequenceDiagram
participant App as "Application Entry"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant Loader as "PluginLoader"
participant IM as "IMManager"
App->>Builder : Configure services (Set*)
App->>Builder : Build() -> CoreHost
App->>Host : StartAsync()
Host->>Locator : Register services (ChatSystem, IMManager, BeingManager, etc.)
Host->>Loop : SetConfig() + Start()
Host->>Loader : LoadAll() if directories provided
Host->>Loader : NotifyAllStarted()
Host->>IM : StartAsync()
App-->>App : Host ready
App->>Host : StopAsync()
Host->>Loader : NotifyAllStopping()
Host->>Loop : Stop()
Host->>IM : await task completion
Host->>Locator : Clear()
Host->>Loader : UnloadAll()
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)
- [CoreHostBuilder.cs:171-190](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L190)
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)
- [PluginLoader.cs:156-205](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L156-L205)
- [IMManager.cs:171-186](file://src/SiliconLife.Core/IM/IMManager.cs#L171-L186)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)

## Detailed Component Analysis

### CoreHost
Role:
- Root lifecycle owner
- Registers configured services into ServiceLocator
- Starts MainLoop and MemoryFadeService
- Activates IMManager and plugin lifecycle

StartAsync flow:
- Logs start
- Conditionally registers ChatSystem, IMManager, BeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IIMProvider, TokenUsageAuditManager, StreamCancellationManager
- Ensures TypeRegistry and ObjectFactory are present
- Loads plugins from configured directories and registers PluginLoader
- Sets config on MainLoop, starts it, registers MemoryFadeService
- Notifies plugins started
- Starts IMManager asynchronously

StopAsync flow:
- Cancels shutdown token
- Notifies plugins stopping
- Stops MainLoop
- Awaits IMManager task completion
- Clears ServiceLocator
- Unloads all plugins

Error handling:
- Uses logging throughout; exceptions in plugin lifecycle are caught and logged without halting other steps
- Conditional checks prevent null references when optional services are not configured

Extension points:
- Add new services by setting them on CoreHostBuilder and registering them in StartAsync
- Provide custom factories or registries via ServiceLocator before building the host

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)

### CoreHostBuilder
Responsibilities:
- Fluent API to set configuration, storage, chat system, audit logger, ACL, IM provider/manager, being factory, dynamic loader, token usage audit, stream cancellation manager, and plugin directories
- Build method constructs CoreHost with current configuration

Usage:
- Applications construct a builder, call multiple Set* methods, then Build() to obtain CoreHost

**Section sources**
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)

### ServiceLocator
Responsibilities:
- Singleton registry for services and per-being PermissionManager instances
- Provides typed accessors for common services
- Supports tool assembly registration for discovery

Startup behavior:
- CoreHost ensures TypeRegistry and ObjectFactory are registered if missing
- Applications may register additional services before building the host

Shutdown behavior:
- CoreHost calls Clear() to remove all registrations

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:114-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L132)

### MainLoop
Responsibilities:
- Central tick loop with watchdog and circuit breaker
- Executes TickObject instances and pre/post tick callbacks
- Exposes BeingManager and PerformanceMonitor

Integration:
- CoreHost sets config and starts MainLoop
- CoreHost registers MemoryFadeService as a TickObject

**Section sources**
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [MainLoop.cs:180-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L399)
- [CoreHost.cs:142-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L142-L147)

### PluginLoader
Responsibilities:
- Discovers plugins from configured directories
- Performs security scanning and capability auditing
- Instantiates IPlugin implementations and invokes lifecycle methods
- Supports CS source mode compilation and scanning

Lifecycle:
- LoadAll(): Scans directories, loads DLLs or compiles CS sources, calls OnLoad(), records capabilities
- NotifyAllStarted(): Calls OnStart() for each loaded plugin
- NotifyAllStopping(): Calls OnStop() for each loaded plugin
- UnloadAll(): Calls OnUnload() for each loaded plugin and clears internal state

Security:
- Enforces forbidden namespaces/types/members
- Whitelists trusted assemblies and transitive exemptions
- Scans IL metadata and user string heap for bypass attempts

**Section sources**
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)
- [PluginLoader.cs:156-205](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L156-L205)
- [PluginLoader.cs:216-306](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L216-L306)
- [PluginLoader.cs:775-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L775-L800)

### ChatSystem
Responsibilities:
- Manages single and group chat sessions
- Persists messages using time-series storage
- Provides broadcast channels for system-wide notifications

Integration:
- Registered into ServiceLocator during host startup
- Consumed by IMManager to route incoming messages

**Section sources**
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [CoreHost.cs:62-66](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L62-L66)

### IMManager
Responsibilities:
- Bridges external IM providers to ChatSystem
- Queues messages per channel to avoid concurrent AI processing
- Sends streaming chunks and tool updates through the provider

Integration:
- Configured via CoreHostBuilder and started by CoreHost
- Uses ChatSystem and SiliconBeingManager to resolve receivers and process messages

**Section sources**
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [CoreHost.cs:67-71](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L67-L71)
- [CoreHost.cs:151-155](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L151-L155)

### SiliconBeingManager
Responsibilities:
- Manages silicon beings and their runners
- Loads persisted beings from storage
- Ticks beings sequentially with priority for curator

Integration:
- Exposed via MainLoop.BeingManager and registered into ServiceLocator by CoreHost
- Used by IMManager to determine default receivers

**Section sources**
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [CoreHost.cs:72-76](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L72-L76)
- [MainLoop.cs:35-42](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L42)

### Application Entry Points (Configuration Examples)
Both Default and Fast applications demonstrate how to:
- Initialize configuration and logging
- Register TypeRegistry and ObjectFactory early
- Resolve plugin directories and load plugins
- Create storage backends and register factories
- Initialize domain services (ChatSystem, AuditLogger, TokenUsageAuditManager, KnowledgeNetwork, GlobalACL, StreamCancellationManager)
- Configure IM provider and IMManager
- Build CoreHost via CoreHostBuilder and call StartAsync
- After host start, notify plugins started, create curator if needed, load persisted beings, and start web server

Shutdown sequence:
- Stop web server
- Stop CoreHost
- Notify plugins stopping and unload them
- Dispose resources

**Section sources**
- [Program.cs (Default):46-221](file://src/SiliconLife.Default/Program.cs#L46-L221)
- [Program.cs (Default):223-248](file://src/SiliconLife.Default/Program.cs#L223-L248)
- [Program.cs (Fast):65-303](file://src/SiliconLife.Fast/Program.cs#L65-L303)
- [Program.cs (Fast):305-348](file://src/SiliconLife.Fast/Program.cs#L305-L348)

## Dependency Analysis
CoreHost depends on:
- CoreHostBuilder for configuration
- ServiceLocator for service resolution
- MainLoop for tick execution and being management
- PluginLoader for plugin discovery and lifecycle
- IMManager for external messaging integration
- ChatSystem for message routing
- SiliconBeingManager for being orchestration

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
+SetConfig()
+SetStorage()
+SetTimeStorage()
+SetChatSystem()
+SetAuditLogger()
+SetGlobalACL()
+SetIMProvider()
+SetIMManager()
+SetBeingFactory()
+SetDynamicBeingLoader()
+SetTokenUsageAuditManager()
+SetStreamCancellationManager()
+SetPluginDirectories()
+Build()
}
class ServiceLocator {
+Register<T>()
+Get<T>()
+Clear()
+TypeRegistry
+ObjectFactory
}
class MainLoop {
+SetConfig()
+Start()
+Stop()
+Register(TickObject)
+BeingManager
}
class PluginLoader {
+LoadAll()
+NotifyAllStarted()
+NotifyAllStopping()
+UnloadAll()
}
class ChatSystem
class IMManager {
+StartAsync()
+StopAsync()
}
class SiliconBeingManager
CoreHostBuilder --> CoreHost : "builds"
CoreHost --> ServiceLocator : "registers"
CoreHost --> MainLoop : "starts"
CoreHost --> PluginLoader : "manages"
CoreHost --> IMManager : "activates"
CoreHost --> ChatSystem : "uses"
CoreHost --> SiliconBeingManager : "exposes"
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [ChatSystem.cs:1-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L464)
- [IMManager.cs:1-187](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)

## Performance Considerations
- MainLoop watchdog monitors heartbeat and can restart the main thread if hung.
- Circuit breaker prevents repeatedly timing out TickObjects from consuming resources.
- ExecuteWithTimeout isolates long-running operations and enforces timeouts.
- IMManager queues messages per channel to serialize AI processing and reduce contention.
- PluginLoader performs security scanning which adds startup overhead but improves safety.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Missing TypeRegistry or ObjectFactory: CoreHost will register defaults if absent; ensure they are not already registered incorrectly.
- Plugin failures: PluginLoader logs violations and errors; check plugin directory structure and cs.txt whitelist if using CS source mode.
- IMManager not starting: Verify IMProvider is configured and IMManager.StartAsync completes without exceptions.
- BeingManager not available: Ensure MainLoop has started and BeingManager is accessible via MainLoop.BeingManager.
- Shutdown hangs: Confirm IMManager task completes and plugins implement OnStop/OnUnload correctly.

**Section sources**
- [CoreHost.cs:114-132](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L132)
- [PluginLoader.cs:156-205](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L156-L205)
- [IMManager.cs:171-186](file://src/SiliconLife.Core/IM/IMManager.cs#L171-L186)
- [MainLoop.cs:203-281](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L281)

## Conclusion
CoreHost serves as the central orchestrator for application lifecycle, leveraging CoreHostBuilder for configuration, ServiceLocator for dependency resolution, MainLoop for runtime execution, and PluginLoader for extensibility. Its StartAsync and StopAsync methods provide robust initialization and graceful shutdown, integrating ChatSystem, IMManager, and SiliconBeingManager seamlessly. Applications can extend functionality by registering additional services and implementing plugins within the defined lifecycle constraints.
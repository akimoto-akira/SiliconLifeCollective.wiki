# Core Runtime System

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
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
10. [Appendices](#appendices)

## Introduction
This document explains the core runtime system of SiliconLife, focusing on:
- CoreHost initialization and lifecycle orchestration
- Service registration patterns and dependency injection via ServiceLocator
- MainLoop scheduling for silicon being lifecycle management and task execution
- Configuration management with Config classes, converters, and attribute-based configuration
- Concrete examples from the codebase showing service registration, configuration loading, and startup sequences
- Relationships with other components and extension points
- Performance considerations and best practices for custom services

## Project Structure
The core runtime is implemented primarily under src/SiliconLife.Core/Runtime and src/SiliconLife.Core/Config, with concrete application entry points in src/SiliconLife.Default and src/SiliconLife.Fast.

```mermaid
graph TB
subgraph "Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
TO["TickObject"]
PM["PerformanceMonitor"]
end
subgraph "Services"
SL["ServiceLocator"]
end
subgraph "Configuration"
CFG["Config"]
CDB["ConfigDataBase"]
CDBC["ConfigDataBaseConverter"]
DCD["DefaultConfigData"]
end
subgraph "Applications"
PDEF["Program.cs (Default)"]
PFST["Program.cs (Fast)"]
end
PDEF --> CHB
PFST --> CHB
CHB --> CH
CH --> SL
CH --> ML
ML --> PM
ML --> TO
CFG --> CDB
CDB --> CDBC
DCD --> CDB
PDEF --> CFG
PFST --> CFG
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DefaultConfigData.cs:1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DefaultConfigData.cs:1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

## Core Components
- CoreHost: Root host that owns lifecycle, registers services into ServiceLocator, starts MainLoop, and manages graceful shutdown.
- CoreHostBuilder: Fluent builder to configure and build CoreHost with optional components.
- ServiceLocator: Thread-safe singleton registry for services, factories, and per-being permission managers.
- MainLoop: Central scheduler running a background thread with watchdog, pre/post tick callbacks, circuit breaker protection, and heartbeat monitoring.
- TickObject: Base class for periodic tasks integrated with MainLoop.
- PerformanceMonitor: Rolling statistics for named operations used by MainLoop.
- Config and ConfigDataBase: Singleton configuration manager and abstract data model with attribute-driven grouping and ignore semantics.
- ConfigDataBaseConverter: Polymorphic JSON converter for config types.

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [TickObject.cs:1-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L1-L77)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)

## Architecture Overview
High-level runtime architecture shows how applications bootstrap the host, register services, start the loop, and manage beings and plugins.

```mermaid
sequenceDiagram
participant App as "Application Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant IM as "IMManager"
participant PL as "PluginLoader"
App->>Builder : Configure components (Set*)
App->>Builder : Build()
Builder-->>App : CoreHost
App->>Host : StartAsync()
Host->>SL : Register services (ChatSystem, IMManager, etc.)
Host->>ML : SetConfig(config)
Host->>ML : Start()
Host->>PL : LoadAll() and NotifyAllStarted()
Host->>IM : StartAsync()
App-->>App : Beings loaded and web UI started
```

**Diagram sources**
- [Program.cs (Default):174-221](file://src/SiliconLife.Default/Program.cs#L174-L221)
- [Program.cs (Fast):204-237](file://src/SiliconLife.Fast/Program.cs#L204-L237)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHostBuilder.cs:171-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L171-L191)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)

## Detailed Component Analysis

### CoreHost Initialization and Lifecycle
CoreHost orchestrates:
- Registration of configured services into ServiceLocator
- Starting MainLoop and registering MemoryFadeService
- Loading and notifying plugins
- Starting IMManager if present
- Graceful shutdown with cancellation, stopping MainLoop, clearing ServiceLocator, and unloading plugins

Key behaviors:
- Conditional registration based on builder properties
- Ensures ITypeRegistry and IObjectFactory are available
- Integrates plugin lifecycle hooks

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L191)

### Service Registration Patterns and Dependency Injection
ServiceLocator provides:
- Type-keyed service registration and retrieval
- Per-being PermissionManager mapping
- Additional tool assembly scanning for discovery
- Factory registrations for storages and WebView creation

Common patterns:
- Register singletons during host startup
- Register Func<> factories for per-being or per-path instantiation
- Register type registries and object factories early so plugins can use them

**Section sources**
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)

### MainLoop Orchestration and Task Scheduling
MainLoop responsibilities:
- Background main thread with heartbeat updates
- Watchdog thread detecting hung or dead threads and restarting
- Pre/post tick callbacks
- Circuit breaker for failing tick objects
- Timeout enforcement per action via temporary worker threads
- Integration with SiliconBeingManager for being lifecycle ticks

Execution flow:
- Each tick computes deltaTime, executes pre-callbacks, ticks BeingManager, iterates registered TickObjects with timeout and circuit breaker, then post-callbacks.

**Section sources**
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [MainLoop.cs:180-197](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L180-L197)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [MainLoop.cs:347-397](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L347-L397)

#### TickObject Model
TickObject encapsulates:
- Priority ordering
- Interval-based accumulation and OnTick invocation
- Optional auto-registration to MainLoop

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

#### Performance Monitoring
PerformanceMonitor maintains rolling samples for named operations and exposes aggregated stats.

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### Configuration Management
Configuration system includes:
- Config singleton managing ConfigDataBase instance with ReaderWriterLockSlim
- ConfigDataBase abstract base defining common fields and persistence contract
- Attribute-based grouping and ignore semantics for UI exposure
- Polymorphic JSON conversion via ConfigDataBaseConverter

Key features:
- Grouping via ConfigGroupAttribute with order and display keys
- Hiding internal fields via ConfigIgnoreAttribute
- Polymorphic deserialization using a discriminator property

Concrete example:
- DefaultConfigData implements file-based persistence and integrates converters for enums, Guid, DirectoryInfo, and polymorphic config types.

**Section sources**
- [Config.cs:23-89](file://src/SiliconLife.Core/Config/Config.cs#L23-L89)
- [Config.cs:112-145](file://src/SiliconLife.Core/Config/Config.cs#L112-L145)
- [ConfigDataBase.cs:19-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L127)
- [ConfigDataBaseConverter.cs:25-77](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L25-L77)
- [DefaultConfigData.cs:24-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L24-L127)

### Startup Sequences in Applications
Both Default and Fast programs demonstrate:
- Registering localizations and config type mappings
- Initializing Config and loading configuration
- Setting up logging providers
- Registering TypeRegistry and ObjectFactory before plugin load
- Resolving plugin directories and loading plugins
- Creating storage backends and registering factories
- Initializing project manager, workflow engine, chat system, audit logger, token usage audit, knowledge network, global ACL, stream cancellation manager
- Building CoreHost with all components and starting it
- Managing curator being and persisted beings
- Starting web server and handling exit

**Section sources**
- [Program.cs (Default):46-221](file://src/SiliconLife.Default/Program.cs#L46-L221)
- [Program.cs (Fast):65-303](file://src/SiliconLife.Fast/Program.cs#L65-L303)

## Dependency Analysis
Core dependencies and relationships:
- CoreHost depends on CoreHostBuilder for configuration and on ServiceLocator for runtime resolution
- MainLoop depends on Configuration for timeouts and watchdog settings
- Application Programs depend on both CoreHost and ServiceLocator to wire components
- Configuration subsystem depends on attributes and converters for extensibility

```mermaid
classDiagram
class CoreHost {
+StartAsync()
+StopAsync()
}
class CoreHostBuilder {
+Build()
+Set*()
}
class ServiceLocator {
+Register<T>()
+Get<T>()
+RegisterPermissionManager()
+RegisterToolAssembly()
}
class MainLoop {
+Start()
+Stop()
+Register(TickObject)
+SetConfig(ConfigDataBase)
}
class Config {
+Initialize(ConfigDataBase)
+LoadConfig()
+SaveConfig()
}
class ConfigDataBase
class DefaultConfigData
CoreHost --> CoreHostBuilder : "constructed from"
CoreHost --> ServiceLocator : "registers services"
CoreHost --> MainLoop : "starts and configures"
MainLoop --> Config : "reads timeouts/watchdog"
Config --> ConfigDataBase : "wraps"
DefaultConfigData --|> ConfigDataBase
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [DefaultConfigData.cs:1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [ConfigDataBase.cs:1-127](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L127)
- [DefaultConfigData.cs:1-127](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L127)

## Performance Considerations
- Use short Tick implementations; MainLoop enforces per-action timeouts and circuit breakers to protect stability.
- Prefer interval-based TickObject over busy-wait loops; set appropriate intervals to reduce overhead.
- Keep ServiceLocator lookups minimal at hot paths; cache references where possible.
- Avoid heavy work in pre/post tick callbacks; offload to background tasks when necessary.
- Monitor performance via PerformanceMonitor for critical operations and tune timeouts accordingly.
- Ensure watchdog timeout aligns with expected worst-case tick durations to avoid false restarts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- MainLoop not updating heartbeat: watchdog may restart the main thread; check long-running operations and ensure UpdateHeartbeat is called appropriately.
- Tick timeouts and circuit breaker trips: review failing TickObject implementations and adjust TickTimeout/MaxTimeoutCount in configuration.
- Missing services: verify ServiceLocator registrations during startup; ensure required factories are registered before being creation.
- Configuration load failures: confirm config path existence and correct polymorphic type registration via ConfigDataBaseConverter.RegisterConfigType.

**Section sources**
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [Config.cs:112-145](file://src/SiliconLife.Core/Config/Config.cs#L112-L145)
- [ConfigDataBaseConverter.cs:48-67](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L48-L67)

## Conclusion
The core runtime provides a robust foundation for SiliconLife through:
- A clear host lifecycle managed by CoreHost
- Flexible service registration and DI via ServiceLocator
- A resilient MainLoop with watchdog, timeouts, and circuit breakers
- Extensible configuration with attributes and polymorphic serialization
- Practical startup patterns demonstrated in Default and Fast applications

Adhering to the recommended patterns ensures maintainability, performance, and reliability across extensions and custom services.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Service Registration and Startup Sequence
- Default program demonstrates full wiring including storage factories, project manager, workflow engine, chat system, audit logger, token usage audit, knowledge network, global ACL, stream cancellation manager, IM provider/manager, being factory, dynamic loader, and CoreHost startup.
- Fast program mirrors the same pattern with SpeedyPack-backed storage and tray integration.

**Section sources**
- [Program.cs (Default):99-221](file://src/SiliconLife.Default/Program.cs#L99-L221)
- [Program.cs (Fast):116-303](file://src/SiliconLife.Fast/Program.cs#L116-L303)
# Core Framework Architecture

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [TestTickObject.cs](file://src/SiliconLife.Default/Runtime/TestTickObject.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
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
This document describes the core framework architecture of the SiliconLife project, focusing on the unified host system, dependency injection pattern, and tick-based scheduling mechanism. It explains how the CoreHostBuilder pattern initializes components, how the MainLoop coordinates time-sliced execution, and how the ServiceLocator enables centralized service access. It also documents the separation between the core framework (SiliconLife.Core) and default implementations (SiliconLife.Default), including component lifecycle management and service registration patterns.

## Project Structure
The project is organized into two primary assemblies:
- SiliconLife.Core: The foundational framework containing runtime orchestration, scheduling, logging, configuration, and core abstractions.
- SiliconLife.Default: Default implementations and application entry points that wire up concrete services and start the host.

```mermaid
graph TB
subgraph "SiliconLife.Core"
CoreHost["CoreHost"]
CoreHostBuilder["CoreHostBuilder"]
MainLoop["MainLoop"]
ServiceLocator["ServiceLocator"]
TickObject["TickObject"]
PerformanceMonitor["PerformanceMonitor"]
SiliconBeingManager["SiliconBeingManager"]
LogManager["LogManager"]
ConfigDataBase["ConfigDataBase"]
IStorage["IStorage"]
end
subgraph "SiliconLife.Default"
Program["Program"]
TestTickObject["TestTickObject"]
FileSystemStorage["FileSystemStorage"]
ConsoleLoggerProvider["ConsoleLoggerProvider"]
CalendarTool["CalendarTool"]
end
Program --> CoreHostBuilder
CoreHostBuilder --> CoreHost
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> SiliconBeingManager
SiliconBeingManager --> TickObject
Program --> FileSystemStorage
Program --> ConsoleLoggerProvider
Program --> CalendarTool
```

**Diagram sources**
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [Program.cs:23-295](file://src/SiliconLife.Default/Program.cs#L23-L295)
- [TestTickObject.cs:21-43](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L21-L43)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ConsoleLoggerProvider.cs:22-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L171)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)

**Section sources**
- [CoreHost.cs:14-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L14-L147)
- [CoreHostBuilder.cs:14-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L14-L168)
- [MainLoop.cs:16-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L16-L375)
- [ServiceLocator.cs:14-147](file://src/SiliconLife.Core/ServiceLocator.cs#L14-L147)
- [Program.cs:23-295](file://src/SiliconLife.Default/Program.cs#L23-L295)

## Core Components
This section introduces the primary building blocks of the framework and their responsibilities.

- CoreHost: The root orchestrator that registers services into the ServiceLocator, starts the MainLoop, and manages graceful shutdown.
- CoreHostBuilder: A fluent builder that configures and constructs a CoreHost with optional components (storage, chat system, audit logger, ACL, IM provider, IM manager, being factory, dynamic loader, token usage audit manager).
- MainLoop: A static scheduler that drives time-sliced execution, manages TickObject registrations, and enforces timeouts and circuit breakers.
- TickObject: An abstract base for time-sliced tasks with interval-based ticking and priority ordering.
- ServiceLocator: A thread-safe singleton registry for core services and per-being permission managers.
- PerformanceMonitor: Records and aggregates performance metrics for named operations.
- SiliconBeingManager: A specialized TickObject that manages silicon beings, executes their ticks with timeouts, and supports dynamic compilation and migration.
- LogManager: Centralized logging infrastructure with providers and global minimum level control.
- ConfigDataBase: Abstract configuration contract with runtime tuning parameters (tick timeout, max timeout count, watchdog timeout, minimum log level).
- IStorage: Abstraction for key-value persistence with JSON serialization.

**Section sources**
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

## Architecture Overview
The framework follows a layered design:
- Application entry point (SiliconLife.Default.Program) constructs configuration, logging providers, storage, and services.
- CoreHostBuilder composes a CoreHost with configured components.
- CoreHost registers services into ServiceLocator and starts MainLoop.
- MainLoop schedules TickObject instances, including SiliconBeingManager, with timeouts and circuit breakers.
- ServiceLocator provides centralized access to services and per-being permission managers.

```mermaid
sequenceDiagram
participant App as "Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
App->>Builder : Configure components (Set* methods)
Builder-->>App : Build() returns CoreHost
App->>Host : StartAsync()
Host->>Locator : Register services
Host->>Loop : SetConfig() and Start()
Loop-->>Host : Running
App-->>App : Application continues
```

**Diagram sources**
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [MainLoop.cs:126-153](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L153)

## Detailed Component Analysis

### CoreHost Unified Host System
CoreHost encapsulates application lifecycle management:
- Registration: Registers ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IMProvider, and TokenUsageAuditManager into ServiceLocator.
- Startup: Sets configuration, starts MainLoop, and asynchronously starts IMManager if present.
- Shutdown: Signals cancellation, stops MainLoop, waits for IMManager, and clears ServiceLocator.

```mermaid
classDiagram
class CoreHost {
-CoreHostBuilder _builder
-CancellationTokenSource _shutdownCts
-Task _imManagerTask
+StartAsync() Task
+StopAsync() Task
+ChatSystem ChatSystem?
+IMManager IMManager?
+BeingManager SiliconBeingManager?
+Config ConfigDataBase?
+Storage IStorage?
}
class CoreHostBuilder {
+ConfigDataBase? Config
+IStorage? Storage
+ITimeStorage? TimeStorage
+ChatSystem? ChatSystem
+AuditLogger? AuditLogger
+GlobalACL? GlobalAcl
+IIMProvider? IMProvider
+IMManager? IMManager
+ISiliconBeingFactory? BeingFactory
+DynamicBeingLoader? DynamicBeingLoader
+TokenUsageAuditManager? TokenUsageAuditManager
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
+Build() CoreHost
}
CoreHostBuilder --> CoreHost : "Build()"
```

**Diagram sources**
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)

**Section sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [CoreHost.cs:127-145](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L127-L145)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)

### ServiceLocator Dependency Injection Pattern
ServiceLocator provides a centralized registry for services and per-being permission managers:
- Register<T>: Registers a service instance under its concrete type.
- Get<T>: Retrieves a registered service or null.
- RegisterPermissionManager and GetPermissionManager: Manage per-being permission managers keyed by GUID.
- Clear: Clears all services and permission managers during shutdown.

```mermaid
classDiagram
class ServiceLocator {
-Dictionary~Type, object~ _services
-Dictionary~Guid, PermissionManager~ _permissionManagers
+Instance ServiceLocator
+Register~T~(T) void
+Get~T~() T?
+RegisterPermissionManager(Guid, PermissionManager) void
+GetPermissionManager(Guid) PermissionManager?
+UnregisterPermissionManager(Guid) void
+Clear() void
}
```

**Diagram sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

**Section sources**
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [ServiceLocator.cs:99-131](file://src/SiliconLife.Core/ServiceLocator.cs#L99-L131)
- [ServiceLocator.cs:137-145](file://src/SiliconLife.Core/ServiceLocator.cs#L137-L145)

### MainLoop Tick-Based Scheduling Mechanism
MainLoop coordinates time-sliced execution with the following features:
- Threaded execution: Dedicated main loop thread and a watchdog thread.
- Heartbeat monitoring: Prevents hangs via periodic updates and restarts if needed.
- TickObject management: Maintains a sorted list by priority and executes registered objects with timeouts.
- Pre/post tick callbacks: Extensible hooks around tick execution.
- Circuit breaker: Skips failing tick objects temporarily after repeated timeouts.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure delta time"]
Measure --> Heartbeat["Update heartbeat"]
Heartbeat --> PreCallbacks["Execute pre-tick callbacks with timeout"]
PreCallbacks --> BeingManager["SiliconBeingManager.OnTick(deltaTime)"]
BeingManager --> TickObjects["Iterate registered TickObjects"]
TickObjects --> SkipCB{"Circuit breaker cooldown?"}
SkipCB --> |Yes| NextTick["Skip tick"]
SkipCB --> |No| Execute["Execute Tick with timeout"]
Execute --> Timeout{"Timed out?"}
Timeout --> |No| ResetCount["Reset consecutive timeout count"]
Timeout --> |Yes| IncCount["Increment consecutive timeout count"]
IncCount --> Tripped{"Exceeded max timeout count?"}
Tripped --> |No| NextTick
Tripped --> |Yes| Cooldown["Set cooldown (1 minute)"]
ResetCount --> PostCallbacks["Execute post-tick callbacks with timeout"]
Cooldown --> PostCallbacks
NextTick --> TickObjects
PostCallbacks --> End(["Loop until cancellation"])
```

**Diagram sources**
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)

**Section sources**
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)

### TickObject Architecture for Time-Sliced Execution
TickObject defines the base for time-sliced tasks:
- Priority: Lower values indicate higher priority.
- Interval: Zero means every tick; non-zero accumulates deltaTime and triggers OnTick when reached.
- Auto-registration: Can automatically register to MainLoop during construction.

```mermaid
classDiagram
class TickObject {
-TimeSpan _elapsedTime
+int Priority
+TimeSpan Interval
+Tick(TimeSpan) void
#OnTick(TimeSpan) void*
}
class SiliconBeingManager {
+OnTick(TimeSpan) void
}
TickObject <|-- SiliconBeingManager
```

**Diagram sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

**Section sources**
- [TickObject.cs:39-75](file://src/SiliconLife.Core/Runtime/TickObject.cs#L39-L75)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

### CoreHostBuilder Pattern for Component Initialization
CoreHostBuilder provides a fluent API to configure components:
- Set* methods for each component type.
- Build returns a CoreHost instance pre-populated with the configured components.
- Logging tracks component counts and registration steps.

```mermaid
sequenceDiagram
participant App as "Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
App->>Builder : SetConfig/SetStorage/SetChatSystem...
Builder-->>App : Returns self (fluent)
App->>Builder : Build()
Builder-->>App : CoreHost
App->>Host : StartAsync()
```

**Diagram sources**
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)
- [CoreHostBuilder.cs:58-144](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L58-L144)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)

**Section sources**
- [CoreHostBuilder.cs:58-144](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L58-L144)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)

### SiliconBeingManager Lifecycle and Execution
SiliconBeingManager manages silicon beings with:
- Sequential ticking with curator-first priority.
- Per-being runner with timeout handling and circuit breaker.
- Dynamic compilation and migration support.
- State migration and permission callback replacement.

```mermaid
classDiagram
class SiliconBeingRunner {
-SiliconBeingBase _being
-int _maxTimeoutCount
-int _consecutiveTimeoutCount
-bool _circuitBreakerTripped
-DateTime _circuitBreakerResetTime
+Execute(TimeSpan) bool
+IsCircuitBreakerTripped bool
+ResetIfNeeded() void
}
class SiliconBeingManager {
-SiliconBeingBase[] _beings
-Dictionary~SiliconBeingBase, SiliconBeingRunner~ _runners
+RegisterBeing(SiliconBeingBase) void
+UnregisterBeing(SiliconBeingBase) void
+ReplaceBeing(Guid, Type) bool
+ReplaceWithDefault(Guid) void
+ReplacePermissionCallback(Guid, Type) void
+ResetPermissionCallback(Guid) void
+OnTick(TimeSpan) void
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
```

**Diagram sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

**Section sources**
- [SiliconBeingManager.cs:216-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L303)
- [SiliconBeingManager.cs:315-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L420)
- [SiliconBeingManager.cs:429-504](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L504)

### Logging Infrastructure
LogManager provides centralized logging:
- Providers: Console, file system, and others.
- Global minimum level: Controlled by configuration.
- Distribution: Forwards log entries to all enabled providers.

```mermaid
classDiagram
class LogManager {
-ILoggerProvider[] _providers
-Dictionary~string, ILogger~ _loggers
+AddProvider(ILoggerProvider) LogManager
+RemoveProvider(ILoggerProvider) bool
+GetLogger(string) ILogger
+GetLogger~T~() ILogger
+GetLogger(Type) ILogger
+DistributeLog(LogEntry) void
+Flush() void
+Clear() void
}
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

### Configuration and Storage Abstractions
- ConfigDataBase: Defines runtime parameters such as TickTimeout, MaxTimeoutCount, WatchdogTimeout, and MinimumLogLevel.
- IStorage: Provides key-value persistence with JSON serialization.

```mermaid
classDiagram
class ConfigDataBase {
<<abstract>>
+string ConfigType
+DirectoryInfo DataDirectory
+Guid CuratorGuid
+Language Language
+TimeSpan TickTimeout
+int MaxTimeoutCount
+TimeSpan WatchdogTimeout
+LogLevel MinimumLogLevel
+string UserGuid
+string BroadcastChannelGuid
+string UserNickname
+string AIClientType
+Dictionary~string, object~ AIConfig
+GetConfigPath() string
+LoadConfig() void
+SaveConfig() void
}
class IStorage {
<<interface>>
+Read~T~(string) T?
+Write~T~(string, T) void
+Exists(string) bool
+Delete(string) void
}
```

**Diagram sources**
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

**Section sources**
- [ConfigDataBase.cs:48-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L48-L70)
- [IStorage.cs:27-48](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L48)

### Separation Between Core Framework and Default Implementations
The default assembly demonstrates how to compose the framework:
- Program initializes configuration, logging providers, storage, chat system, audit logger, token usage audit manager, global ACL, IM provider, IM manager, being factory, and dynamic loader via CoreHostBuilder.
- ServiceLocator is used to register UI-related services (router, skin manager, code browser).
- Default implementations include FileSystemStorage, ConsoleLoggerProvider, and CalendarTool.

```mermaid
graph TB
Program["Program"]
Config["Config"]
Storage["FileSystemStorage"]
Chat["ChatSystem"]
Audit["AuditLogger"]
TokenAudit["TokenUsageAuditManager"]
ACL["GlobalACL"]
IMProvider["WebUIProvider"]
IMManager["IMManager"]
Factory["DefaultSiliconBeingFactory"]
Loader["DynamicBeingLoader"]
Locator["ServiceLocator"]
Program --> Config
Program --> Storage
Program --> Chat
Program --> Audit
Program --> TokenAudit
Program --> ACL
Program --> IMProvider
Program --> IMManager
Program --> Factory
Program --> Loader
Program --> Locator
```

**Diagram sources**
- [Program.cs:43-109](file://src/SiliconLife.Default/Program.cs#L43-L109)
- [Program.cs:165-170](file://src/SiliconLife.Default/Program.cs#L165-L170)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ConsoleLoggerProvider.cs:22-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L171)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)

**Section sources**
- [Program.cs:43-109](file://src/SiliconLife.Default/Program.cs#L43-L109)
- [Program.cs:165-170](file://src/SiliconLife.Default/Program.cs#L165-L170)

## Dependency Analysis
The following diagram shows key dependencies among core components and their relationship to default implementations.

```mermaid
graph TB
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> SiliconBeingManager
SiliconBeingManager --> TickObject
MainLoop --> PerformanceMonitor
Program --> CoreHostBuilder
CoreHostBuilder --> CoreHost
Program --> FileSystemStorage
Program --> ConsoleLoggerProvider
Program --> CalendarTool
FileSystemStorage --> IStorage
```

**Diagram sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [ConsoleLoggerProvider.cs:22-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L171)
- [CalendarTool.cs:23-368](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L368)

**Section sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [MainLoop.cs:64-86](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L64-L86)
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)

## Performance Considerations
- Tick timeouts: Configurable via ConfigDataBase.TickTimeout; enforced by MainLoop with ExecuteWithTimeout to prevent stalls.
- Circuit breakers: Both MainLoop and SiliconBeingManager implement circuit breakers to isolate failing components temporarily.
- Heartbeat monitoring: Watchdog ensures liveness; MainLoop.UpdateHeartbeat should be called by long-running operations.
- Performance monitoring: PerformanceMonitor records execution times for named operations and maintains rolling windows.

**Section sources**
- [ConfigDataBase.cs:48-63](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L48-L63)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:47-100](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L100)
- [PerformanceMonitor.cs:60-104](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L104)

## Troubleshooting Guide
Common operational issues and remedies:
- MainLoop hangs: Watchdog detects lack of heartbeat and attempts to restart the main thread; ensure long-running operations call MainLoop.UpdateHeartbeat.
- TickObject timeouts: Excessive timeouts trigger circuit breakers; review component logic and increase ConfigDataBase.MaxTimeoutCount if appropriate.
- Service not found: Verify CoreHost registered the service into ServiceLocator and that Get<T>() is used correctly.
- Storage failures: Confirm IStorage implementation paths and permissions; FileSystemStorage creates directories as needed.
- Logging not appearing: Check LogManager.GlobalMinimumLevel and provider enablement; ensure providers are added before logging.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:314-373](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L314-L373)
- [ServiceLocator.cs:82-92](file://src/SiliconLife.Core/ServiceLocator.cs#L82-L92)
- [FileSystemStorage.cs:43-46](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L43-L46)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)

## Conclusion
The SiliconLife core framework provides a robust foundation for time-sliced execution, centralized service management, and modular composition. CoreHost and CoreHostBuilder orchestrate component assembly, ServiceLocator enables flexible dependency access, and MainLoop ensures reliable scheduling with built-in resilience. The separation between SiliconLife.Core and SiliconLife.Default allows applications to swap implementations while preserving the core architecture and lifecycle management patterns.
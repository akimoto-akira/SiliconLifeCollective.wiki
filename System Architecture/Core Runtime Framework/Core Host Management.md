# Core Host Management

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Audit/AuditLogger.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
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
This document explains the Core Host Management system that orchestrates the application lifecycle. It focuses on the CoreHost class as the root orchestrator, the CoreHostBuilder pattern for configuration, the ServiceLocator-based service registration, the startup and shutdown lifecycle, and the integration of services such as ChatSystem, IMManager, and SiliconBeingManager. It also covers threading, cancellation token management, error handling, and resource cleanup.

## Project Structure
The Core Host Management resides in the SiliconLife.Core project under Runtime and integrates with several subsystems:
- Runtime: CoreHost, CoreHostBuilder, MainLoop, TickObject
- ServiceLocator: central registry for services and permission managers
- Chat: ChatSystem, StreamCancellationManager
- IM: IMManager, IIMProvider
- SiliconBeing: SiliconBeingManager, ISiliconBeingFactory, DynamicBeingLoader
- Security: GlobalACL, AuditLogger
- Audit: TokenUsageAuditManager

```mermaid
graph TB
subgraph "Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
TO["TickObject"]
end
subgraph "Services"
SL["ServiceLocator"]
CBS["ChatSystem"]
IM["IMManager"]
SBM["SiliconBeingManager"]
ACL["GlobalACL"]
AL["AuditLogger"]
SC["StreamCancellationManager"]
FAC["ISiliconBeingFactory"]
DYN["DynamicBeingLoader"]
TUA["TokenUsageAuditManager"]
end
CHB --> CH
CH --> SL
CH --> ML
ML --> SBM
CH --> CBS
CH --> IM
CH --> ACL
CH --> AL
CH --> SC
CH --> FAC
CH --> DYN
CH --> TUA
SL --> CBS
SL --> IM
SL --> SBM
SL --> ACL
SL --> AL
SL --> SC
SL --> FAC
SL --> DYN
SL --> TUA
```

**Diagram sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Audit/AuditLogger.cs#L63-L164)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [CoreHost.cs:14-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L14-L152)
- [CoreHostBuilder.cs:14-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L14-L180)
- [ServiceLocator.cs:14-159](file://src/SiliconLife.Core/ServiceLocator.cs#L14-L159)
- [MainLoop.cs:14-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L14-L375)
- [TickObject.cs:14-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L14-L77)

## Core Components
- CoreHost: Root orchestrator that registers services into ServiceLocator, starts MainLoop, and optionally starts IMManager. It coordinates graceful shutdown by signaling cancellation, stopping MainLoop, awaiting IM shutdown, and clearing ServiceLocator.
- CoreHostBuilder: Fluent builder that configures dependencies (ChatSystem, IMManager, IMProvider, GlobalACL, AuditLogger, Storage, TimeStorage, BeingFactory, DynamicBeingLoader, TokenUsageAuditManager, StreamCancellationManager) and produces CoreHost.
- ServiceLocator: Thread-safe singleton registry for core services and per-being PermissionManager instances. Used by CoreHost to register and later retrieve services.
- MainLoop: Central tick scheduler that runs on dedicated threads, supports watchdog monitoring, executes pre/post-tick callbacks, and drives SiliconBeingManager and TickObject registrations.
- TickObject: Base class for time-driven components; MainLoop ticks registered instances with timeouts and circuit breaker behavior.

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

## Architecture Overview
CoreHost acts as the application’s root controller. It builds the host via CoreHostBuilder, registers services into ServiceLocator, starts MainLoop, and optionally starts IMManager. MainLoop periodically ticks registered components and drives SiliconBeingManager. ServiceLocator provides centralized access to services and per-being permission managers.

```mermaid
sequenceDiagram
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant Manager as "SiliconBeingManager"
participant IM as "IMManager"
Builder->>Host : "Build()"
Host->>Locator : "Register services"
Host->>Loop : "SetConfig() + Start()"
Loop->>Manager : "Direct Tick() on each being"
alt IMManager configured
Host->>IM : "StartAsync()"
end
Note over Host,Loop : "Startup complete"
```

**Diagram sources**
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

## Detailed Component Analysis

### CoreHost
Responsibilities:
- Registration: Registers ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IIMProvider, TokenUsageAuditManager, and StreamCancellationManager into ServiceLocator.
- Startup: Sets configuration into MainLoop, starts MainLoop, and starts IMManager asynchronously if present.
- Shutdown: Signals cancellation, stops MainLoop, awaits IMManager task, and clears ServiceLocator.

Lifecycle highlights:
- StartAsync logs registration steps and transitions to running state.
- StopAsync ensures deterministic teardown and cleans up resources.

Threading and cancellation:
- Uses a CancellationTokenSource for coordinated shutdown.
- IMManager is started asynchronously and awaited during shutdown.

Error handling:
- Logs warnings and continues when components are absent.
- Clears ServiceLocator to release references.

Practical examples:
- Initialization: Configure CoreHostBuilder with desired services, call Build, then StartAsync.
- Shutdown: Call StopAsync to gracefully terminate.

**Section sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)

### CoreHostBuilder
Responsibilities:
- Fluent setters for all major services and storages.
- Build returns a CoreHost instance pre-populated with configured components.
- Tracks component count for diagnostics.

Integration:
- Supplies all dependencies to CoreHost for registration and startup.

**Section sources**
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)

### ServiceLocator
Responsibilities:
- Thread-safe registration and retrieval of services keyed by concrete type.
- Per-being PermissionManager registry and removal.
- Clear to release all services and permission managers.

Usage:
- CoreHost registers services during startup.
- Other components retrieve services via typed getters.

**Section sources**
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)

### MainLoop
Responsibilities:
- Dedicated threads for main loop and watchdog.
- Heartbeat updates and watchdog restarts if hung.
- Executes pre/post-tick callbacks and SiliconBeingManager tick.
- Times out individual tick operations and applies circuit breakers.

Threading model:
- Main thread runs the loop; watchdog thread monitors health.
- Worker threads execute callbacks and beings with timeouts.

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)

### SiliconBeingManager
Responsibilities:
- Manages silicon beings lifecycle and execution.
- Executes beings sequentially with timeouts and circuit breakers.
- Supports dynamic replacement and migration of beings and permission callbacks.

Integration:
- Directly ticked by MainLoop; not auto-registered as a TickObject.

**Section sources**
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

### ChatSystem
Responsibilities:
- Central chat orchestration across single and group sessions.
- Persistence via ITimeStorage and broadcast channels.
- Pending message tracking and metrics.

Integration:
- Registered by CoreHost; accessed via ServiceLocator.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### IMManager
Responsibilities:
- Bridges external IM provider events to internal ChatSystem.
- Queues messages per channel and notifies queue status.
- Sends messages and streaming chunks via IIMProvider.

Integration:
- Requires IIMProvider and ChatSystem; optionally started by CoreHost.

**Section sources**
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [IIMProvider.cs:16-217](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L217)

### StreamCancellationManager
Responsibilities:
- Manages cancellation tokens per channel for active AI streams.
- Supports cancellation, completion, and bulk cancellation.

Integration:
- Registered by CoreHost; used by chat and AI processing flows.

**Section sources**
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

### GlobalACL and AuditLogger
Responsibilities:
- GlobalACL: Prefix-matching rule evaluation across all beings.
- AuditLogger: Records permission decisions and queries historical entries.

Integration:
- Both registered by CoreHost and retrieved via ServiceLocator.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Audit/AuditLogger.cs#L63-L164)

### TokenUsageAuditManager
Responsibilities:
- Records and queries token usage for AI clients and beings.
- Summarizes usage across configurable dimensions.

Integration:
- Registered by CoreHost; provides ITokenUsageAudit abstraction.

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

### ISiliconBeingFactory and DynamicBeingLoader
Responsibilities:
- Factory for creating default beings.
- Loader for dynamic compilation and persistence of custom beings and permission callbacks.

Integration:
- CoreHost registers ISiliconBeingFactory and DynamicBeingLoader; used by SiliconBeingManager for replacements.

**Section sources**
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

## Architecture Overview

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
+Build() CoreHost
}
class ServiceLocator {
+Register~T~(T)
+Get~T~() T?
+Clear()
}
class MainLoop {
+Start()
+Stop()
+SetConfig(ConfigDataBase)
+BeingManager SiliconBeingManager
}
class SiliconBeingManager {
+RegisterBeing(SiliconBeingBase)
+UnregisterBeing(SiliconBeingBase)
+ReplaceBeing(Guid, Type) bool
+ReplaceWithDefault(Guid)
+ReplacePermissionCallback(Guid, Type)
}
class ChatSystem
class IMManager
class GlobalACL
class AuditLogger
class StreamCancellationManager
class ISiliconBeingFactory
class DynamicBeingLoader
class TokenUsageAuditManager
CoreHostBuilder --> CoreHost : "builds"
CoreHost --> ServiceLocator : "registers"
CoreHost --> MainLoop : "starts"
MainLoop --> SiliconBeingManager : "ticks"
CoreHost --> ChatSystem
CoreHost --> IMManager
CoreHost --> GlobalACL
CoreHost --> AuditLogger
CoreHost --> StreamCancellationManager
CoreHost --> ISiliconBeingFactory
CoreHost --> DynamicBeingLoader
CoreHost --> TokenUsageAuditManager
```

**Diagram sources**
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Audit/AuditLogger.cs#L63-L164)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Detailed Component Analysis

### Service Registration Workflow
CoreHost registers services in a specific order during StartAsync:
- ChatSystem
- IMManager
- SiliconBeingManager (from MainLoop)
- AuditLogger
- GlobalACL
- ISiliconBeingFactory
- DynamicBeingLoader
- IIMProvider (instance)
- TokenUsageAuditManager (both ITokenUsageAudit and concrete)
- StreamCancellationManager

Registration uses ServiceLocator.Instance.Register<T>(instance) or Register(providerInstance). After registration, services become retrievable via typed getters.

```mermaid
flowchart TD
Start(["CoreHost.StartAsync"]) --> CheckCS{"ChatSystem set?"}
CheckCS --> |Yes| RegCS["ServiceLocator.Register(ChatSystem)"]
CheckCS --> |No| SkipCS["Skip"]
RegCS --> CheckIM{"IMManager set?"}
SkipCS --> CheckIM
CheckIM --> |Yes| RegIM["ServiceLocator.Register(IMManager)"]
CheckIM --> |No| SkipIM["Skip"]
RegIM --> RegSBM["ServiceLocator.Register(SiliconBeingManager)"]
SkipIM --> RegSBM
RegSBM --> CheckAL{"AuditLogger set?"}
CheckAL --> |Yes| RegAL["ServiceLocator.Register(AuditLogger)"]
CheckAL --> |No| SkipAL["Skip"]
RegAL --> CheckACL{"GlobalACL set?"}
SkipAL --> CheckACL
CheckACL --> |Yes| RegACL["ServiceLocator.Register(GlobalACL)"]
CheckACL --> |No| SkipACL["Skip"]
RegACL --> CheckBF{"BeingFactory set?"}
SkipACL --> CheckBF
CheckBF --> |Yes| RegBF["ServiceLocator.Register(ISiliconBeingFactory)"]
CheckBF --> |No| SkipBF["Skip"]
RegBF --> CheckDBL{"DynamicBeingLoader set?"}
SkipBF --> CheckDBL
CheckDBL --> |Yes| RegDBL["ServiceLocator.Register(DynamicBeingLoader)"]
CheckDBL --> |No| SkipDBL["Skip"]
RegDBL --> CheckIP{"IMProvider set?"}
SkipDBL --> CheckIP
CheckIP --> |Yes| RegIP["ServiceLocator.Register(IIMProvider)"]
CheckIP --> |No| SkipIP["Skip"]
RegIP --> CheckTUA{"TokenUsageAuditManager set?"}
SkipIP --> CheckTUA
CheckTUA --> |Yes| RegTUA["ServiceLocator.Register(ITokenUsageAudit)<br/>ServiceLocator.Register(TokenUsageAuditManager)"]
CheckTUA --> |No| SkipTUA["Skip"]
RegTUA --> CheckSC{"StreamCancellationManager set?"}
SkipTUA --> CheckSC
CheckSC --> |Yes| RegSC["ServiceLocator.Register(StreamCancellationManager)"]
CheckSC --> |No| SkipSC["Skip"]
RegSC --> SetCfg["MainLoop.SetConfig(config)"]
SkipSC --> SetCfg
SetCfg --> StartML["MainLoop.Start()"]
StartML --> CheckIM2{"IMManager set?"}
CheckIM2 --> |Yes| StartIM["IMManager.StartAsync()"]
CheckIM2 --> |No| End(["Startup complete"])
StartIM --> End
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:80-104](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L104)
- [MainLoop.cs:59-153](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L59-L153)

**Section sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:80-104](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L104)

### Startup Lifecycle
- CoreHost.StartAsync:
  - Registers services into ServiceLocator.
  - Sets configuration into MainLoop and starts it.
  - Optionally starts IMManager asynchronously.
- MainLoop:
  - Starts two background threads: main loop and watchdog.
  - Executes pre/post-tick callbacks and SiliconBeingManager tick.
  - Applies timeouts and circuit breakers to tick operations.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Loc as "ServiceLocator"
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant IM as "IMManager"
Host->>Loc : "Register services"
Host->>ML : "SetConfig + Start"
ML->>SBM : "Direct Tick(deltaTime)"
alt IMManager configured
Host->>IM : "StartAsync()"
end
Note over Host,ML : "Startup complete"
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

**Section sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

### Shutdown Lifecycle
- CoreHost.StopAsync:
  - Signals cancellation via CancellationTokenSource.
  - Stops MainLoop and waits for threads to join.
  - Awaits IMManager task if started.
  - Clears ServiceLocator to release references.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant ML as "MainLoop"
participant IM as "IMManager"
participant Loc as "ServiceLocator"
Host->>ML : "Stop()"
ML-->>Host : "Joined threads"
alt IMManager started
Host->>IM : "Await task"
IM-->>Host : "Stopped"
end
Host->>Loc : "Clear()"
Host-->>Host : "Shutdown complete"
```

**Diagram sources**
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [MainLoop.cs:155-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L155-L170)

**Section sources**
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)

### Threading and Cancellation
- CoreHost uses a CancellationTokenSource for coordinated shutdown.
- MainLoop uses separate threads for the main loop and watchdog; heartbeat is updated regularly.
- Worker threads execute callbacks and beings with timeouts; exceptions are caught and logged.
- IMManager is started asynchronously and awaited during shutdown.

Best practices:
- Always pass cancellation tokens to long-running operations.
- Use watchdog to detect and recover from stuck threads.
- Ensure all async tasks are awaited during shutdown.

**Section sources**
- [CoreHost.cs:26-27](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L26-L27)
- [MainLoop.cs:26-36](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L26-L36)
- [MainLoop.cs:172-189](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L189)
- [IMManager.cs:171-186](file://src/SiliconLife.Core/IM/IMManager.cs#L171-L186)

### Practical Examples

- Host initialization and service configuration:
  - Use CoreHostBuilder.Set* methods to attach ChatSystem, IMManager, IMProvider, GlobalACL, AuditLogger, Storage, TimeStorage, BeingFactory, DynamicBeingLoader, TokenUsageAuditManager, StreamCancellationManager.
  - Call Build to create CoreHost, then StartAsync to initialize services and start MainLoop.

- Proper shutdown sequence:
  - Call StopAsync to signal cancellation, stop MainLoop, await IMManager task, and clear ServiceLocator.

- Integration patterns:
  - Retrieve services from ServiceLocator via typed getters (e.g., ChatSystem, IMManager).
  - Register factories and loaders for dynamic being management.

**Section sources**
- [CoreHostBuilder.cs:62-155](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L62-L155)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:33-73](file://src/SiliconLife.Core/ServiceLocator.cs#L33-L73)

## Dependency Analysis

```mermaid
graph LR
CHB["CoreHostBuilder"] --> CH["CoreHost"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
ML --> SBM["SiliconBeingManager"]
CH --> CBS["ChatSystem"]
CH --> IM["IMManager"]
CH --> ACL["GlobalACL"]
CH --> AL["AuditLogger"]
CH --> SC["StreamCancellationManager"]
CH --> FAC["ISiliconBeingFactory"]
CH --> DYN["DynamicBeingLoader"]
CH --> TUA["TokenUsageAuditManager"]
```

**Diagram sources**
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:80-104](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L104)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

**Section sources**
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:80-104](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L104)

## Performance Considerations
- MainLoop employs per-tick timeouts and circuit breakers to protect against slow or blocked operations.
- Worker threads are used for time-bound executions; aggressive termination is attempted with safe fallbacks.
- Heartbeat updates and watchdog ensure responsiveness and automatic recovery from hangs.
- Token usage auditing and metrics help track resource consumption.

Recommendations:
- Keep TickObject work minimal and cooperative.
- Use cancellation tokens in long-running tasks.
- Monitor watchdog logs for frequent restarts indicating performance issues.

**Section sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)

## Troubleshooting Guide
Common issues and resolutions:
- Services not available after startup:
  - Verify CoreHost.StartAsync registered the intended services in ServiceLocator.
  - Check that builder setters were invoked before Build.

- IM integration problems:
  - Ensure IIMProvider is set and IMManager is configured.
  - Confirm IMManager.StartAsync completes without errors.

- Stuck or hung threads:
  - Watchdog will restart the main thread if heartbeat is missing beyond the configured timeout.
  - Investigate long-running TickObject implementations.

- Shutdown not completing:
  - Ensure StopAsync is awaited and IMManager task is awaited.
  - Verify ServiceLocator.Clear is called.

Logging and diagnostics:
- CoreHost and MainLoop emit detailed logs during startup, shutdown, and error conditions.
- AuditLogger and TokenUsageAuditManager provide visibility into permission decisions and token usage.

**Section sources**
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Audit/AuditLogger.cs#L93-L122)
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)

## Conclusion
The Core Host Management system provides a robust, centralized lifecycle controller for the application. CoreHost orchestrates service registration via ServiceLocator, starts MainLoop and optional IMManager, and ensures graceful shutdown. The CoreHostBuilder pattern enables flexible configuration of dependencies. Threading and cancellation are handled with watchdog monitoring and timeouts, while error handling and diagnostics are supported through logging and audit mechanisms. Integrating services such as ChatSystem, IMManager, and SiliconBeingManager follows a consistent pattern of registration and retrieval via ServiceLocator.
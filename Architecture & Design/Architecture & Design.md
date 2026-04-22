# Architecture & Design

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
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
This document describes the architectural design of Silicon Life Collective. The platform follows a modular service-oriented design centered around a core runtime and a default implementation package. The system orchestrates long-running tasks via a deterministic main loop, manages services through a lightweight ServiceLocator, and exposes a browser-based UI via a simple embedded HTTP server. Extensibility is achieved through pluggable components (storage, logging, AI clients, calendars, skins, tools) and dynamic compilation of silicon beings.

## Project Structure
The repository is organized into two primary projects:
- SiliconLife.Core: The core framework containing runtime orchestration, service abstractions, and domain capabilities (chat, beings, tools, security, storage, logging).
- SiliconLife.Default: The default implementation providing concrete services (logging, storage, web UI, tools, permission handling, and a program entrypoint).

```mermaid
graph TB
subgraph "Core Framework (SiliconLife.Core)"
CORE_RUNTIME["Runtime<br/>CoreHost, CoreHostBuilder, MainLoop, TickObject, PerformanceMonitor"]
CORE_CHAT["Chat<br/>ChatSystem"]
CORE_BEINGS["SiliconBeing<br/>SiliconBeingManager"]
CORE_STORAGE["Storage<br/>IStorage"]
CORE_LOGGING["Logging<br/>LogManager"]
CORE_CONFIG["Config<br/>ConfigDataBase"]
end
subgraph "Default Implementation (SiliconLife.Default)"
DEFAULT_PROGRAM["Program.cs"]
DEFAULT_WEB["WebHost, Router"]
DEFAULT_TOOLS["Tools<br/>DynamicCompileTool"]
end
DEFAULT_PROGRAM --> CORE_RUNTIME
DEFAULT_PROGRAM --> DEFAULT_WEB
DEFAULT_PROGRAM --> DEFAULT_TOOLS
DEFAULT_WEB --> CORE_CHAT
DEFAULT_WEB --> CORE_BEINGS
DEFAULT_TOOLS --> CORE_BEINGS
```

**Diagram sources**
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [Program.cs:23-295](file://src/SiliconLife.Default/Program.cs#L23-L295)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

**Section sources**
- [Program.cs:23-295](file://src/SiliconLife.Default/Program.cs#L23-L295)
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

## Core Components
- CoreHost: Application lifecycle host that registers services into ServiceLocator, starts MainLoop, and manages graceful shutdown.
- CoreHostBuilder: Fluent builder to assemble CoreHost with configured components (chat, storage, IM, ACL, being factory, audit).
- MainLoop: Central scheduler that ticks registered TickObject instances, manages timeouts/circuit breakers, and provides a watchdog.
- ServiceLocator: Thread-safe singleton registry for core services and per-being permission managers.
- SiliconBeingManager: Manages silicon beings’ lifecycle, executes per-being ticks with isolation and safety, supports dynamic replacement and migration.
- ChatSystem: Centralized chat/session management with persistence via ITimeStorage and broadcast channels.
- IStorage: Abstraction for key-value persistence with JSON serialization.
- LogManager: Central logging manager distributing logs to providers and respecting global minimum level.
- ConfigDataBase: Abstract configuration base with runtime tuning knobs (tick timeout, watchdog, log level).
- WebHost/Router: Embedded HTTP server and routing for the browser UI.
- DynamicCompileTool: Tool enabling dynamic compilation and activation of silicon being code.

**Section sources**
- [CoreHost.cs:22-147](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L147)
- [CoreHostBuilder.cs:21-168](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L168)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ConfigDataBase.cs:19-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L19-L119)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

## Architecture Overview
The system is designed as a service-oriented runtime with a deterministic main loop. The default Program constructs and wires components, then starts CoreHost and the WebHost. Services are registered centrally and retrieved by components that need them. The Web layer routes requests to controllers that interact with core services.

```mermaid
graph TB
Program["Program.cs<br/>Builds and starts services"] --> CoreHostBuilder["CoreHostBuilder"]
CoreHostBuilder --> CoreHost["CoreHost"]
CoreHost --> ServiceLocator["ServiceLocator"]
CoreHost --> MainLoop["MainLoop"]
MainLoop --> SiliconBeingManager["SiliconBeingManager"]
MainLoop --> PerformanceMonitor["PerformanceMonitor"]
Program --> WebHost["WebHost"]
WebHost --> Router["Router"]
Router --> Controllers["Controllers"]
Controllers --> ServiceLocator
Controllers --> ChatSystem["ChatSystem"]
Controllers --> SiliconBeingManager
```

**Diagram sources**
- [Program.cs:98-138](file://src/SiliconLife.Default/Program.cs#L98-L138)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)

## Detailed Component Analysis

### CoreHost Orchestration and Lifecycle
CoreHost encapsulates application startup and shutdown. It registers services into ServiceLocator, initializes MainLoop, optionally starts IMManager, and cleans up on shutdown.

```mermaid
sequenceDiagram
participant App as "Program.cs"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
participant Loop as "MainLoop"
participant IM as "IMManager"
App->>Builder : Configure components
App->>Host : Build()
App->>Host : StartAsync()
Host->>Locator : Register services
Host->>Loop : SetConfig() + Start()
alt IMManager configured
Host->>IM : StartAsync()
end
App-->>App : Running...
App->>Host : StopAsync()
Host->>Loop : Stop()
Host->>IM : Await completion
Host->>Locator : Clear()
```

**Diagram sources**
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

**Section sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [CoreHostBuilder.cs:149-166](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L149-L166)
- [Program.cs:98-114](file://src/SiliconLife.Default/Program.cs#L98-L114)

### ServiceLocator Dependency Injection Pattern
ServiceLocator acts as a lightweight DI container for core services and per-being permission managers. It is populated by CoreHost and consumed by components.

```mermaid
classDiagram
class ServiceLocator {
+Instance
+Register(service)
+Get<T>()
+GetService<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
+Clear()
}
class CoreHost {
+StartAsync()
+StopAsync()
}
class ChatSystem
class IMManager
class SiliconBeingManager
class AuditLogger
class GlobalACL
class ISiliconBeingFactory
class DynamicBeingLoader
class TokenUsageAuditManager
CoreHost --> ServiceLocator : "registers services"
ServiceLocator --> ChatSystem : "Get<T>()"
ServiceLocator --> IMManager : "Get<T>()"
ServiceLocator --> SiliconBeingManager : "Get<T>()"
ServiceLocator --> AuditLogger : "Get<T>()"
ServiceLocator --> GlobalACL : "Get<T>()"
ServiceLocator --> ISiliconBeingFactory : "Get<T>()"
ServiceLocator --> DynamicBeingLoader : "Get<T>()"
ServiceLocator --> TokenUsageAuditManager : "Get<T>()"
```

**Diagram sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [CoreHost.cs:61-106](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L106)

**Section sources**
- [ServiceLocator.cs:68-145](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L145)
- [CoreHost.cs:61-106](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L106)

### Main Loop Scheduling Mechanism
MainLoop is a deterministic scheduler that:
- Runs a dedicated thread with a tight loop measuring delta time.
- Invokes pre-tick and post-tick callbacks.
- Executes SiliconBeingManager directly and iterates registered TickObject instances.
- Applies per-object timeouts and circuit breaker logic.
- Monitors liveness via a watchdog thread.

```mermaid
flowchart TD
Start(["MainLoop.Start()"]) --> Spawn["Spawn MainThread + WatchdogThread"]
Spawn --> Loop{"Running?"}
Loop --> |Yes| Measure["Measure deltaTime"]
Measure --> Heartbeat["UpdateHeartbeat()"]
Heartbeat --> Pre["Execute Pre-Tick Callbacks"]
Pre --> Being["SiliconBeingManager.OnTick(deltaTime)"]
Being --> ForEach["Iterate Registered TickObjects"]
ForEach --> Timeout{"ExecuteWithTimeout()"}
Timeout --> |Success| ResetCB["Reset timeout count"]
Timeout --> |Timeout| Inc["Increment timeout count"]
Inc --> CB{"Count >= MaxTimeoutCount?"}
CB --> |Yes| Trip["Trip circuit breaker for 1 min"]
CB --> |No| Next["Next TickObject"]
Trip --> Next
ResetCB --> Next
Next --> Post["Execute Post-Tick Callbacks"]
Post --> Loop
Loop --> |No| Stop(["Stop()"])
```

**Diagram sources**
- [MainLoop.cs:126-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

**Section sources**
- [MainLoop.cs:126-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)

### SiliconBeingManager and Per-Being Safety
SiliconBeingManager orchestrates per-being execution with:
- Per-being runners that execute on temporary threads with timeouts.
- Circuit breaker to isolate misbehaving beings.
- State migration when replacing implementations.
- Priority scheduling with the curator first.

```mermaid
sequenceDiagram
participant Loop as "MainLoop"
participant Manager as "SiliconBeingManager"
participant Runner as "SiliconBeingRunner"
participant Being as "SiliconBeingBase"
Loop->>Manager : OnTick(deltaTime)
Manager->>Manager : Sort by curator-first
loop For each runner
Manager->>Runner : ResetIfNeeded()
alt Not tripped
Manager->>Runner : Execute(deltaTime)
Runner->>Being : Tick(deltaTime)
Runner-->>Manager : Success/Failure
Manager->>Loop : UpdateHeartbeat()
else Tripped
Manager->>Manager : Skip
end
end
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [MainLoop.cs:293-298](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L293-L298)

**Section sources**
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [MainLoop.cs:293-298](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L293-L298)

### MVC-like Web Architecture
The default web layer provides a minimal MVC-like routing and controller pattern:
- Router maps HTTP methods and paths to controller factories.
- Controllers receive HttpListenerContext and render responses.
- WebHost wraps an HttpListener and delegates to Router.
- Program registers router, controllers, and UI-related services into ServiceLocator.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant WebHost as "WebHost"
participant Router as "Router"
participant Controller as "Controller"
participant Services as "ServiceLocator"
Client->>WebHost : HTTP Request
WebHost->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router->>Controller : Factory()
Controller->>Services : Resolve dependencies
Controller->>Controller : Handle()
Controller-->>Client : HTTP Response
```

**Diagram sources**
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

**Section sources**
- [WebHost.cs:41-147](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L147)
- [Router.cs:31-205](file://src/SiliconLife.Default/Web/Router.cs#L31-L205)
- [Program.cs:159-214](file://src/SiliconLife.Default/Program.cs#L159-L214)

### Plugin Systems and Extensibility
Extensibility points include:
- Storage: Implement IStorage for persistence.
- Logging: Add ILoggerProvider via LogManager.
- AI Clients: Pluggable AI client implementations (default packages show factories).
- Calendars: Extensible calendar implementations in default package.
- Tools: Implement ITool and register with ToolManager.
- Skins: Discoverable UI skins via assembly scanning.
- Dynamic Compilation: Compile and activate silicon being code at runtime.

```mermaid
graph TB
IStorage["IStorage"] --> FileSystemStorage["FileSystemStorage (Default)"]
LogManager["LogManager"] --> ConsoleLoggerProvider["ConsoleLoggerProvider"]
LogManager --> FileSystemLoggerProvider["FileSystemLoggerProvider"]
ToolManager["ToolManager"] --> DynamicCompileTool["DynamicCompileTool"]
Router --> Controllers["Controllers"]
Router --> Skins["Skins (discovered)"]
```

**Diagram sources**
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [LogManager.cs:71-102](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L102)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [Router.cs:163-166](file://src/SiliconLife.Default/Web/Router.cs#L163-L166)

**Section sources**
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [LogManager.cs:71-102](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L102)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [Router.cs:163-166](file://src/SiliconLife.Default/Web/Router.cs#L163-L166)

## Dependency Analysis
The following diagram highlights key dependencies among core components and default services.

```mermaid
graph TB
Program["Program.cs"] --> CoreHostBuilder
CoreHostBuilder --> CoreHost
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> SiliconBeingManager
MainLoop --> PerformanceMonitor
ServiceLocator --> ChatSystem
ServiceLocator --> IMManager
ServiceLocator --> GlobalACL
ServiceLocator --> ISiliconBeingFactory
ServiceLocator --> DynamicBeingLoader
ServiceLocator --> TokenUsageAuditManager
WebHost --> Router
Router --> Controllers
Controllers --> ServiceLocator
Controllers --> ChatSystem
Controllers --> SiliconBeingManager
```

**Diagram sources**
- [Program.cs:98-138](file://src/SiliconLife.Default/Program.cs#L98-L138)
- [CoreHost.cs:61-106](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L106)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)

**Section sources**
- [Program.cs:98-138](file://src/SiliconLife.Default/Program.cs#L98-L138)
- [CoreHost.cs:61-106](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L106)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)

## Performance Considerations
- MainLoop’s ExecuteWithTimeout ensures no single component blocks the scheduler indefinitely. Circuit breakers protect the system from runaway components.
- SiliconBeingRunner isolates each being on its own thread with timeout and optional circuit breaker.
- PerformanceMonitor tracks rolling stats for named operations to detect hotspots.
- Watchdog monitors heartbeat and restarts the main thread if it becomes unresponsive.
- Recommendations:
  - Tune TickTimeout and MaxTimeoutCount via ConfigDataBase to balance responsiveness and stability.
  - Monitor PerformanceMonitor records to identify slow components.
  - Keep pre/post tick callbacks lightweight to avoid delaying the tick cycle.

**Section sources**
- [MainLoop.cs:250-373](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L373)
- [SiliconBeingManager.cs:47-162](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L162)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [ConfigDataBase.cs:48-63](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L48-L63)

## Troubleshooting Guide
Common operational issues and remedies:
- Web server fails to start: HttpListener requires elevated privileges or port reservations. The listener logs actionable guidance.
- Port conflicts: Adjust DefaultConfigData.WebPort or run with administrative rights.
- Watchdog restarts main loop: Indicates a component did not update heartbeat or exceeded timeout. Review logs and reduce workload or increase timeouts.
- Permission denied or blocked: Verify GlobalACL and IMPermissionAskHandler configuration.
- Dynamic compilation failures: Inspect compilation errors returned by DynamicCompileTool and ensure code passes security checks.

**Section sources**
- [WebHost.cs:51-60](file://src/SiliconLife.Default/Web/WebHost.cs#L51-L60)
- [MainLoop.cs:213-222](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L213-L222)
- [DynamicCompileTool.cs:95-107](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L95-L107)

## Conclusion
Silicon Life Collective employs a robust, modular architecture with a deterministic main loop, centralized service registration, and a simple embedded web server. The design emphasizes safety (timeouts, circuit breakers), observability (logging, performance monitoring), and extensibility (pluggable storage, tools, skins). The separation between core framework and default implementations enables customization while maintaining a consistent runtime and orchestration model.

## Appendices

### System Boundaries and Data Flows
- Core runtime boundary: CoreHost, MainLoop, ServiceLocator, SiliconBeingManager.
- Web boundary: WebHost and Router manage HTTP requests and delegate to controllers.
- Persistence boundary: IStorage implementations handle key-value persistence.
- Chat boundary: ChatSystem coordinates sessions and broadcasts.

```mermaid
graph TB
subgraph "Core Runtime"
CoreHost
MainLoop
ServiceLocator
SiliconBeingManager
end
subgraph "Web Layer"
WebHost
Router
end
subgraph "Persistence"
IStorage
end
subgraph "Chat"
ChatSystem
end
WebHost --> Router
Router --> Controllers
Controllers --> ServiceLocator
Controllers --> ChatSystem
Controllers --> SiliconBeingManager
ServiceLocator --> IStorage
```

**Diagram sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
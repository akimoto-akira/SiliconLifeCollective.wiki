# System Architecture

<cite>
**Referenced Files in This Document**
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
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
This document describes the system architecture of Silicon Life Collective. It explains the layered architecture (presentation, business logic, data access, integration), the runtime framework (CoreHost orchestration, MainLoop execution engine, ServiceLocator dependency injection), the MVC-like web architecture (controllers, views, routing), and the design patterns used (factory, singleton, observer). It also documents component interactions, data flows, integration points, cross-cutting concerns (security, monitoring, performance), and scalability considerations.

## Project Structure
The solution is organized into:
- Presentation layer: Web host, router, controllers, views, skins, and tooling helpers.
- Business logic layer: Runtime orchestration (CoreHost, MainLoop), permissioning, chat, knowledge, tools, and silicon being systems.
- Data access layer: Storage abstractions and implementations (filesystem-based).
- Integration layer: IM provider, AI client factories, executors, and web UI provider.

```mermaid
graph TB
subgraph "Presentation Layer"
Pgm["Program<br/>Startup & Composition"]
WH["WebHost<br/>HTTP Listener"]
R["Router<br/>Route Matching"]
Ctl["Controller<br/>Base & Actions"]
V["ViewBase<br/>HTML Rendering"]
end
subgraph "Business Logic Layer"
CHost["CoreHost<br/>Orchestration"]
MLoop["MainLoop<br/>Tick Engine"]
SL["ServiceLocator<br/>DI Container"]
PM["PermissionManager<br/>Policy Engine"]
CSvc["IChatService<br/>Chat Abstraction"]
end
subgraph "Integration Layer"
IM["IMManager<br/>IM Orchestration"]
Prov["IIMProvider<br/>WebUIProvider"]
end
subgraph "Data Access Layer"
Store["IStorage / ITimeStorage<br/>Abstractions"]
FS["FileSystem*<br/>Implementations"]
end
Pgm --> WH
WH --> R
R --> Ctl
Ctl --> V
Pgm --> CHost
CHost --> MLoop
CHost --> SL
MLoop --> PM
MLoop --> CSvc
Pgm --> IM
IM --> Prov
Pgm --> Store
Store --> FS
```

**Diagram sources**
- [Program.cs:37-157](file://src/SiliconLife.Default/Program.cs#L37-L157)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ViewBase.cs:19-23](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L23)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)

**Section sources**
- [Program.cs:37-157](file://src/SiliconLife.Default/Program.cs#L37-L157)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ViewBase.cs:19-23](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L23)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)

## Core Components
- CoreHost orchestrates startup by registering services into ServiceLocator, starting MainLoop, and launching IMManager if configured.
- MainLoop is a deterministic tick engine that executes TickObject instances, pre/post-tick callbacks, and a SiliconBeingManager tick, with watchdog and circuit-breaker protections.
- ServiceLocator is a thread-safe singleton DI container for core services and per-being permission managers.
- Router maps HTTP requests to controller factories and handles static file detection, SSE, and initialization redirects.
- Controller base encapsulates request/response handling, JSON/HTML rendering, cookies, headers, and AJAX detection.
- ViewBase provides HTML rendering helpers, CSS builders, and page scaffolding.
- PermissionManager implements a layered policy evaluation (frequency cache, callback, curator ask handler, global ACL) with audit logging.
- IChatService defines chat message retrieval, processing, and channel operations.

**Section sources**
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L170)
- [ServiceLocator.cs:20-92](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L92)
- [Router.cs:22-260](file://src/SiliconLife.Default/Web/Router.cs#L22-L260)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)
- [ViewBase.cs:19-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L78)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)

## Architecture Overview
Silicon Life Collective follows a layered architecture:
- Presentation: WebHost + Router + Controller + ViewBase
- Business Logic: CoreHost + MainLoop + ServiceLocator + PermissionManager + IChatService
- Data Access: IStorage/ITimeStorage abstractions with filesystem implementations
- Integration: IMManager + IIMProvider + AI client factories

```mermaid
graph TB
Client["Browser / Client"]
WH["WebHost"]
R["Router"]
Ctl["Controller"]
VM["ViewModels"]
V["ViewBase"]
SL["ServiceLocator"]
CHost["CoreHost"]
MLoop["MainLoop"]
PM["PermissionManager"]
CSvc["IChatService"]
Client --> WH --> R --> Ctl --> VM --> V
Ctl --> SL
SL --> PM
SL --> CSvc
CHost --> MLoop
MLoop --> PM
MLoop --> CSvc
```

**Diagram sources**
- [Program.cs:178-233](file://src/SiliconLife.Default/Program.cs#L178-L233)
- [WebHost.cs:19-68](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L68)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ViewBase.cs:19-23](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L23)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)

## Detailed Component Analysis

### Runtime Orchestration: CoreHost and MainLoop
CoreHost registers services into ServiceLocator, starts MainLoop, and optionally starts IMManager. MainLoop runs a dedicated thread and a watchdog thread, ticking registered TickObject instances with timeouts and circuit-breaker behavior. It supports pre/post-tick callbacks and updates heartbeats to detect hangs.

```mermaid
sequenceDiagram
participant P as "Program"
participant CH as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant IM as "IMManager"
P->>CH : "StartAsync()"
CH->>SL : "Register services"
CH->>ML : "SetConfig + Start"
alt IMManager configured
CH->>IM : "StartAsync()"
end
Note over ML : "Run loop with watchdog"
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [Program.cs:116-133](file://src/SiliconLife.Default/Program.cs#L116-L133)

**Section sources**
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L170)

### Dependency Injection: ServiceLocator
ServiceLocator is a thread-safe singleton that registers and resolves services by type, and maintains per-being PermissionManager instances. It is used by CoreHost during startup and by components throughout the system.

```mermaid
classDiagram
class ServiceLocator {
+Instance
+Register(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+Clear()
}
class CoreHost {
+StartAsync()
+StopAsync()
}
class MainLoop {
+BeingManager
+PerformanceMonitor
}
class PermissionManager
class IChatService
CoreHost --> ServiceLocator : "registers services"
ServiceLocator --> PermissionManager : "per-being"
ServiceLocator --> IChatService : "resolves"
MainLoop --> ServiceLocator : "access"
```

**Diagram sources**
- [ServiceLocator.cs:20-145](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L145)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:34-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L34-L47)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)

**Section sources**
- [ServiceLocator.cs:20-145](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L145)

### MVC-like Web Architecture: Router, Controller, Views
The web stack uses a minimal MVC-like pattern:
- Router matches HTTP paths/methods to controller factories and extracts parameters.
- Controller base exposes request/response helpers and renders HTML/JSON.
- ViewBase composes HTML with CSS/JS builders and shell layout.

```mermaid
sequenceDiagram
participant CL as "Client"
participant WH as "WebHost"
participant RT as "Router"
participant CTL as "Controller"
participant VW as "ViewBase"
CL->>WH : "HTTP Request"
WH->>RT : "HandleRequest(context)"
RT->>RT : "MatchRoute(path, method)"
RT-->>WH : "(controllerFactory, params)"
WH->>CTL : "SetContext + Handle()"
CTL->>VW : "Render(...)"
CTL-->>CL : "Response"
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [ViewBase.cs:35-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L35-L78)

**Section sources**
- [Router.cs:22-260](file://src/SiliconLife.Default/Web/Router.cs#L22-L260)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)
- [ViewBase.cs:19-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L78)

### Factory Pattern: Pluggable Components
Pluggable components are instantiated via factories and registered into ServiceLocator or CoreHostBuilder:
- DefaultSiliconBeingFactory produces silicon beings with AI configs, storage, and permission handlers.
- DashScope/Ollama client factories (in Default) provide AI clients.
- FileSystemStorage/TimeStorage implement storage abstractions.

These factories enable runtime composition and substitution of implementations.

**Section sources**
- [Program.cs:106-128](file://src/SiliconLife.Default/Program.cs#L106-L128)

### Singleton Patterns: Configuration and Logging
- Config is a singleton managing configuration data and persistence.
- LogManager is a singleton managing logger providers and distributing log entries globally.

These singletons centralize cross-cutting concerns and ensure consistent behavior across the system.

**Section sources**
- [Config.cs:21-114](file://src/SiliconLife.Core/Config/Config.cs#L21-L114)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

### Observer Pattern: Event-Driven Communication
- IMManager subscribes to IIMProvider events (e.g., exit requests) and coordinates IM-related tasks.
- Router exposes an event/callback for first-run initialization completion.
- ServiceLocator stores per-being PermissionManager instances, enabling targeted permission queries.

These mechanisms decouple components and support reactive behavior.

**Section sources**
- [Program.cs:97-99](file://src/SiliconLife.Default/Program.cs#L97-L99)
- [Router.cs:144-173](file://src/SiliconLife.Default/Web/Router.cs#L144-L173)
- [ServiceLocator.cs:99-131](file://src/SiliconLife.Core/ServiceLocator.cs#L99-L131)

### Security and Permissions
PermissionManager evaluates permissions using:
- UserFrequencyCache for high-frequency decisions
- IPermissionCallback for domain-specific rules
- Curator path via IPermissionAskHandler (IM)
- GlobalACL fallback for non-curators
- Audit logging via AuditLogger

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Found| Audit1["AuditLog + Return"]
Cache --> |Not Found| Callback["Evaluate IPermissionCallback"]
Callback --> |Allowed/Denied| Audit2["AuditLog + Return"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record in FrequencyCache"]
Record --> Audit3["AuditLog + Return"]
Curator --> |No| ACL["Query GlobalACL"]
ACL --> |Found| Audit4["AuditLog + Return"]
ACL --> |Not Found| Deny["Default Deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)

### Data Flow Patterns
- Startup: Program initializes config, logging, storage, services, and builds CoreHost and WebHost.
- Web request: WebHost accepts requests, Router matches routes, Controller handles actions, ViewBase renders output.
- Runtime: MainLoop ticks registered components, updates heartbeats, applies timeouts and circuit breakers.

```mermaid
sequenceDiagram
participant P as "Program"
participant CFG as "Config"
participant LM as "LogManager"
participant SL as "ServiceLocator"
participant CH as "CoreHost"
participant ML as "MainLoop"
participant WH as "WebHost"
participant RT as "Router"
P->>CFG : "Initialize + LoadConfig"
P->>LM : "AddProvider"
P->>SL : "Register services"
P->>CH : "Build + StartAsync"
CH->>ML : "Start"
P->>WH : "StartAsync"
WH->>RT : "HandleRequest"
```

**Diagram sources**
- [Program.cs:44-133](file://src/SiliconLife.Default/Program.cs#L44-L133)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)

**Section sources**
- [Program.cs:44-133](file://src/SiliconLife.Default/Program.cs#L44-L133)

## Dependency Analysis
Key dependencies and relationships:
- Program composes and wires all subsystems (logging, config, storage, services, CoreHost, WebHost).
- CoreHost depends on ServiceLocator and MainLoop; MainLoop depends on TickObject and PerformanceMonitor.
- Router depends on Controller factories; Controller depends on ServiceLocator for services.
- PermissionManager depends on UserFrequencyCache, GlobalACL, and optional ask handler.

```mermaid
graph LR
Program --> CoreHost
Program --> WebHost
Program --> ServiceLocator
CoreHost --> ServiceLocator
CoreHost --> MainLoop
MainLoop --> TickObject
MainLoop --> PerformanceMonitor
WebHost --> Router
Router --> Controller
Controller --> ServiceLocator
Controller --> ViewBase
MainLoop --> PermissionManager
PermissionManager --> GlobalACL
PermissionManager --> UserFrequencyCache
```

**Diagram sources**
- [Program.cs:116-133](file://src/SiliconLife.Default/Program.cs#L116-L133)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ViewBase.cs:19-23](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L23)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

**Section sources**
- [Program.cs:116-133](file://src/SiliconLife.Default/Program.cs#L116-L133)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ViewBase.cs:19-23](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L23)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

## Performance Considerations
- MainLoop uses a watchdog to detect and restart stuck threads, with per-tick timeouts and circuit breakers to protect slow components.
- PerformanceMonitor tracks rolling statistics for named operations to surface hotspots.
- Router performs static file detection to avoid unnecessary controller overhead.
- Controller rendering uses UTF-8 encoding and streaming output to minimize memory footprint.

Recommendations:
- Monitor PerformanceMonitor records for hotspots and tune TickObject intervals.
- Apply rate limiting and caching for frequently accessed endpoints.
- Consider asynchronous I/O for storage and AI client calls.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [Router.cs:150-161](file://src/SiliconLife.Default/Web/Router.cs#L150-L161)
- [Controller.cs:35-74](file://src/SiliconLife.Default/Web/Controller.cs#L35-L74)

## Troubleshooting Guide
- Web server startup failures: Verify port availability and privileges; WebHost logs actionable hints.
- Route not found: Router logs unmatched routes and returns 404; ensure controllers are registered.
- Permission denials: PermissionManager audits decisions; check frequency cache, callback, and GlobalACL.
- Hangs or unresponsive loops: MainLoop watchdog restarts the thread; inspect long-running TickObject implementations.
- Logging issues: LogManager distributes to providers; ensure providers are added and flushed appropriately.

**Section sources**
- [WebHost.cs:51-60](file://src/SiliconLife.Default/Web/WebHost.cs#L51-L60)
- [Router.cs:256-260](file://src/SiliconLife.Default/Web/Router.cs#L256-L260)
- [PermissionManager.cs:231-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L231-L235)
- [MainLoop.cs:213-222](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L213-L222)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

## Conclusion
Silicon Life Collective employs a clean layered architecture with strong separation of concerns. The runtime framework centers on CoreHost and MainLoop, while ServiceLocator enables loose coupling. The web layer follows an MVC-like pattern with explicit routing and rendering. Design patterns like factory, singleton, and observer support modularity and event-driven behavior. Cross-cutting concerns are addressed through centralized logging, configuration, security, and performance monitoring, enabling scalable and maintainable evolution.

## Appendices
- Scalability: Use MainLoop priorities and intervals to balance workloads; offload heavy tasks to background workers; leverage caching and streaming.
- Security: Enforce permission policies at boundaries; audit sensitive operations; restrict IM provider exposure.
- Monitoring: Track PerformanceMonitor metrics; configure log levels via Config; integrate additional providers as needed.
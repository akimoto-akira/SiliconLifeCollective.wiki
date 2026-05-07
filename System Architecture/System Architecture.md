# System Architecture

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
- [architecture.md](file://docs/en/architecture.md)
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
This document describes the system architecture of Silicon Life Collective. It explains the Core Host runtime, the main execution loop, the service locator pattern, and the web application layer. It documents component interactions, data flows, and integration patterns among the core runtime, web interface, and plugin systems. It also covers the modular architecture with separate assemblies for Core, App, Common, and specialized implementations (Default, Fast, Speedy), along with infrastructure requirements, scalability considerations, deployment topology, cross-cutting concerns (security, logging, performance monitoring), technology stack, dependency injection patterns, and extension points.

## Project Structure
The solution is organized into layered and feature-based assemblies:
- Core: foundational runtime, scheduling, services, security, tools, AI, logging, storage, and workflow.
- App: web hosting, routing, controllers, views, skins, and web-specific components.
- Common: AI client implementations, calendars, localization, security helpers, tools, and web view integrations.
- Specialized Implementations:
  - Default: console-based runtime with file system storage and standard logging.
  - Fast: Windows Forms tray-enabled runtime with SpeedyPack storage and optimized logging.
  - Speedy: high-performance storage package (.spk) with transaction support and crash-consistent writes.

```mermaid
graph TB
subgraph "Core"
CH["CoreHost"]
ML["MainLoop"]
SL["ServiceLocator"]
PM["PermissionManager"]
TM["ToolManager"]
IA["IAIClient"]
end
subgraph "App"
WH["WebHost"]
RT["Router"]
end
subgraph "Common"
DS["DashScopeClient"]
LOG["ILogger"]
end
subgraph "Specialized Implementations"
DEF["Default Program"]
FAST["Fast Program"]
SPD["SpeedyPack"]
end
DEF --> CH
FAST --> CH
CH --> ML
CH --> SL
WH --> RT
SL --> PM
SL --> TM
SL --> IA
IA --> DS
DEF --> WH
FAST --> WH
DEF --> SPD
FAST --> SPD
```

**Diagram sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Program.cs (Default):31-373](file://src/SiliconLife.Default/Program.cs#L31-L373)
- [Program.cs (Fast):32-499](file://src/SiliconLife.Fast/Program.cs#L32-L499)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)

**Section sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Program.cs (Default):31-373](file://src/SiliconLife.Default/Program.cs#L31-L373)
- [Program.cs (Fast):32-499](file://src/SiliconLife.Fast/Program.cs#L32-L499)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)

## Core Components
- Core Host runtime: orchestrates service registration, starts the main loop, and manages lifecycle events. It uses a fluent builder to assemble components and a service locator for runtime access.
- Main Loop: deterministic tick scheduler with watchdog, circuit breaker, and timeout enforcement for tick objects and pre/post callbacks.
- Service Locator: thread-safe singleton registry for core services and per-being permission managers.
- Web Hosting: HTTP listener-based web server with router-driven controller dispatch.
- Plugin System: isolated loading with security scanning, lifecycle hooks, and tool discovery.
- AI Client Abstraction: pluggable AI clients supporting chat, streaming, and tool calling.
- Security and Permissions: per-being permission manager with callback, frequency cache, and global ACL.
- Tools: reflection-based discovery and execution with parameter conversion and memory recording.
- Storage: modular storage backends with specialized implementations (Default FS, Fast SpeedyPack, SpeedyPack).

**Section sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)

## Architecture Overview
The system follows a layered architecture:
- Runtime Layer: CoreHost and MainLoop manage lifecycle and deterministic scheduling.
- Service Layer: ServiceLocator centralizes service access and per-being permission managers.
- Web Layer: WebHost hosts HTTP endpoints routed to controllers.
- Plugin Layer: PluginLoader scans and loads plugins in isolation with security checks.
- AI Layer: IAIClient abstraction enables pluggable AI providers.
- Storage Layer: Modular storage backends enable different performance and durability characteristics.

```mermaid
graph TB
CH["CoreHost"] --> ML["MainLoop"]
CH --> SL["ServiceLocator"]
SL --> PM["PermissionManager"]
SL --> TM["ToolManager"]
SL --> IA["IAIClient"]
IA --> DS["DashScopeClient"]
CH --> WH["WebHost"]
WH --> RT["Router"]
CH --> PL["PluginLoader"]
PL --> TM
```

**Diagram sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)

## Detailed Component Analysis

### Core Host Runtime and Main Loop
- CoreHostBuilder constructs the CoreHost by setting configuration, storage, chat system, audit logger, global ACL, IM provider, IM manager, silicon being factory, dynamic loader, token usage audit manager, stream cancellation manager, and optional plugin directory. It then builds and returns a CoreHost instance.
- CoreHost registers services into ServiceLocator, starts MainLoop, notifies plugin loaders, and optionally starts IMManager. It supports graceful shutdown by signaling cancellation, stopping the loop, awaiting IM manager, clearing the service locator, and unloading plugins.
- MainLoop runs a dedicated thread with a background watchdog thread. It maintains a sorted list of TickObject instances by priority, executes pre/post callbacks, ticks the SiliconBeingManager directly, and iterates registered tick objects with per-object timeouts and circuit breaker protection. It uses temporary threads for tick execution with cooperative cancellation and timeout enforcement.

```mermaid
sequenceDiagram
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant PL as "PluginLoader"
Builder->>Host : Build()
Host->>SL : Register services
Host->>ML : SetConfig + Start()
Host->>PL : LoadAll + Register
Host->>ML : NotifyAllStarted
Host->>Host : StopAsync()
Host->>ML : Stop()
Host->>PL : NotifyAllStopping + UnloadAll
Host->>SL : Clear()
```

**Diagram sources**
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)

**Section sources**
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)

### Service Locator Pattern
- ServiceLocator is a thread-safe singleton registry keyed by type. It exposes typed getters for core services and factories for storage/time/worknote, and maintains per-being PermissionManager instances. It supports registration, retrieval, and clearing.

```mermaid
classDiagram
class ServiceLocator {
+Instance ServiceLocator
+Register(service)
+Get<T>()
+Clear()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
}
```

**Diagram sources**
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)

**Section sources**
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)

### Web Application Layer
- WebHost wraps HttpListener, binds to a configurable port, and routes requests through Router. It handles startup/shutdown with proper exception handling and response status reporting.
- Router is constructed by the web host and populated with controllers during application initialization. Controllers are registered and invoked by the router.

```mermaid
sequenceDiagram
participant App as "Program"
participant WH as "WebHost"
participant RT as "Router"
participant Ctrl as "Controllers"
App->>WH : StartAsync()
WH->>WH : ListenAsync()
WH->>RT : HandleRequest(context)
RT->>Ctrl : Dispatch
Ctrl-->>RT : ViewModel/Result
RT-->>WH : Response
WH-->>App : Running
```

**Diagram sources**
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Program.cs (Default):219-272](file://src/SiliconLife.Default/Program.cs#L219-L272)
- [Program.cs (Fast):254-319](file://src/SiliconLife.Fast/Program.cs#L254-L319)

**Section sources**
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Program.cs (Default):219-272](file://src/SiliconLife.Default/Program.cs#L219-L272)
- [Program.cs (Fast):254-319](file://src/SiliconLife.Fast/Program.cs#L254-L319)

### Plugin System and Tool Integration
- PluginLoader scans plugin directories, performs security scanning (forbidden namespaces, types, members, IL strings), and loads plugins in isolated contexts. It supports lifecycle notifications (OnLoad, OnStart, OnStop, OnUnload) and tool discovery via ToolManager.
- ToolManager discovers ITool implementations via reflection, honors [SiliconManagerOnly] filtering, and executes tools with parameter conversion and memory recording.

```mermaid
flowchart TD
Start(["PluginLoader.LoadAll"]) --> ScanDirs["Scan plugin directories"]
ScanDirs --> PreScan["Pre-scan: security rules"]
PreScan --> |Pass| Isolate["Isolated load via AssemblyLoadContext"]
PreScan --> |Fail| Reject["Reject plugin"]
Isolate --> Instantiate["Instantiate IPlugin"]
Instantiate --> NotifyStart["Notify OnStart"]
NotifyStart --> DiscoverTools["ToolManager.ScanAllPluginAssemblies"]
DiscoverTools --> RegisterTools["Register ITool implementations"]
Reject --> End(["Done"])
RegisterTools --> End
```

**Diagram sources**
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)

**Section sources**
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [architecture.md:654-710](file://docs/en/architecture.md#L654-L710)

### AI Client Integration
- IAIClient defines the contract for AI clients, including chat, async chat, streaming chat, and generation methods. DashScopeClient implements the interface with OpenAI-compatible request/response mapping, tool call support, streaming parsing, rate control, and retry logic.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool? StreamingMode
+Chat(request)
+ChatAsync(request)
+ChatStreamAsync(request, cancellationToken)
+Chat(userMessage)
+ChatAsync(userMessage)
+Chat(systemPrompt, userMessage)
+ChatAsync(systemPrompt, userMessage)
+Generate(prompt)
+GenerateAsync(prompt)
+Generate(systemPrompt, prompt)
+GenerateAsync(systemPrompt, prompt)
}
class DashScopeClient {
+Endpoint
+DefaultModel
+StreamingMode
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
}
IAIClient <|.. DashScopeClient
```

**Diagram sources**
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)

**Section sources**
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)

### Storage Backends and Performance
- Default implementation uses file system storage for general and time-series data.
- Fast implementation uses SpeedyPack for storage, time-series, and work notes, enabling compact transactions and crash-consistent writes.
- SpeedyPack provides atomic write operations via IPackTransaction, write-ahead logging, directory map, entry cache, and compact operations.

```mermaid
classDiagram
class SpeedyPack {
+Open(filePath, options)
+Create(filePath, options)
+Write(path, data)
+Write~T~(path, value)
+Read~T~(path)
+Delete(path)
+BeginTransaction()
+FlushAsync()
+CompactAsync()
+Dispose()
}
```

**Diagram sources**
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)

**Section sources**
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)

### Security, Logging, and Permissions
- Security scanning includes forbidden namespaces, types, members, IL string prefixes, and unsafe markers. Plugins are loaded in isolated contexts and can be unloaded.
- Logging is centralized via ILogger with multiple providers (console, file, speedy) and categorized by being ID.
- PermissionManager enforces a multi-tier policy: frequency cache, domain-specific callback, curator IM ask handler, global ACL, and default deny.

```mermaid
flowchart TD
Req["Permission Request"] --> Cache["UserFrequencyCache"]
Cache --> |Hit| Audit1["AuditLogger"]
Cache --> |Miss| Callback["IPermissionCallback"]
Callback --> |Allowed/Denied| Audit2["AuditLogger"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler"]
Ask --> CacheStore["Record to FrequencyCache"]
CacheStore --> Audit3["AuditLogger"]
Curator --> |No| Global["GlobalACL"]
Global --> |Allowed/Denied| Audit4["AuditLogger"]
Global --> |None| Deny["Default Deny"]
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)

## Dependency Analysis
- CoreHost depends on CoreHostBuilder for composition and ServiceLocator for service registration. It starts MainLoop and optionally IMManager.
- MainLoop depends on TickObject registrations, SiliconBeingManager, and configuration for timeouts and watchdog behavior.
- ServiceLocator depends on LogManager for logging and stores core services and per-being permission managers.
- WebHost depends on Router and HttpListener for request handling.
- PluginLoader depends on reflection metadata scanning and AssemblyLoadContext for isolation.
- ToolManager depends on ServiceLocator to discover PluginLoader and scan plugin assemblies.

```mermaid
graph LR
CH["CoreHost"] --> CHB["CoreHostBuilder"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
CH --> WH["WebHost"]
WH --> RT["Router"]
SL --> PM["PermissionManager"]
SL --> TM["ToolManager"]
SL --> IA["IAIClient"]
IA --> DS["DashScopeClient"]
CH --> PL["PluginLoader"]
PL --> TM
```

**Diagram sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)

**Section sources**
- [CoreHost.cs:22-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L169)
- [CoreHostBuilder.cs:21-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L192)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [PluginLoader.cs:22-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L770)
- [ToolManager.cs:24-430](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L430)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [DashScopeClient.cs:97-835](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L835)

## Performance Considerations
- MainLoop uses a dedicated thread with a watchdog to detect hangs and restart the main thread if needed. Each tick executes within a timeout with a temporary worker thread and cooperative cancellation.
- ToolManager converts JSON values to native types efficiently and records tool execution outcomes to memory for observability.
- SpeedyPack provides asynchronous writes, write-ahead logging, and compact operations to maintain performance and durability.
- DashScopeClient implements rate control and retry logic to handle server-side throttling and transient failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Web server startup failures: WebHost logs detailed errors when binding to ports and provides guidance to run with elevated privileges or reserve the port.
- Plugin loading failures: PluginLoader logs security violations and unload attempts; review forbidden namespaces/types/members and ensure whitelisted dependencies.
- Permission denials: PermissionManager audits decisions; verify frequency cache, callback rules, curator ask handler, and global ACL configuration.
- Logging: Configure multiple providers via LogManager and adjust minimum levels for targeted diagnostics.

**Section sources**
- [WebHost.cs:39-94](file://src/SiliconLife.App/Web/WebHost.cs#L39-L94)
- [PluginLoader.cs:447-521](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L447-L521)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)

## Conclusion
Silicon Life Collective employs a modular, layered architecture centered on a deterministic runtime (CoreHost + MainLoop), a service locator for runtime services, and a web application layer with isolated plugin loading and security scanning. The system integrates AI clients, permission management, tool execution, and pluggable storage backends. Specialized implementations (Default, Fast, Speedy) demonstrate scalability and performance trade-offs, while cross-cutting concerns (logging, security, monitoring) are addressed through dedicated components and patterns.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Technology Stack and Extension Points
- Technology stack: C#, .NET, HttpListener, MessagePack, JSON, Windows Forms (Fast), AssemblyLoadContext isolation.
- Extension points:
  - Service registration via ServiceLocator.
  - Plugin system with IPlugin lifecycle and ITool discovery.
  - AI client abstraction via IAIClient.
  - Storage factories via ServiceLocator registrations.
  - Permission callback customization and global ACL configuration.

**Section sources**
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [PluginLoader.cs:114-144](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L114-L144)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [PermissionManager.cs:98-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L98-L112)

### Deployment Topology and Scalability
- Default implementation: console-hosted with file system storage.
- Fast implementation: console-hosted with SpeedyPack storage and Windows Forms tray.
- Scalability considerations:
  - Use MainLoop priorities and circuit breakers to protect long-running tasks.
  - Employ plugin isolation to contain third-party code risks.
  - Choose storage backends based on performance and durability requirements (FS vs. SpeedyPack).
  - Monitor token usage and audit logs for cost control and compliance.

**Section sources**
- [Program.cs (Default):45-193](file://src/SiliconLife.Default/Program.cs#L45-L193)
- [Program.cs (Fast):46-212](file://src/SiliconLife.Fast/Program.cs#L46-L212)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SpeedyPack.cs:37-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L37-L576)
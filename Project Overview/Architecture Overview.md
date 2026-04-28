# Architecture Overview

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [architecture.md](file://docs/en/architecture.md)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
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
10. [Appendices](#appendices)

## Introduction
This document presents the architecture of Silicon Life Collective, a .NET 9 multi-agent collaboration platform. The system is organized around a layered design with presentation, business logic, and data access layers. At its core is a runtime framework composed of CoreHost orchestration, a deterministic MainLoop execution engine, and ServiceLocator dependency injection. Pluggable components are enabled through factory patterns, with singleton patterns applied to configuration and logging. Event-driven communication is implemented via observer-style mechanisms (callbacks and handlers). Cross-cutting concerns include security, monitoring, and audit logging. The document also outlines system boundaries, scalability considerations, deployment topology, and technology stack choices.

## Project Structure
The repository is organized into:
- docs: Multilingual documentation including architecture, security, and usage guides
- src/SiliconLife.Core: Core runtime, services, and foundational abstractions
- src/SiliconLife.Default: Default implementations, factories, UI, and application entry point
- src/SiliconLife.Common: Shared utilities and AI clients

High-level structure and boundaries:
- Presentation Layer: Web UI (controllers, views, skins), IM providers, and browser automation
- Business Logic Layer: Silicon beings, managers, schedulers, executors, tools, and knowledge systems
- Data Access Layer: Storage interfaces and implementations, time-series storage, and persistence

```mermaid
graph TB
subgraph "Presentation Layer"
Web["Web UI<br/>Controllers, Views, Skins"]
IM["IM Providers"]
end
subgraph "Business Logic Layer"
Host["CoreHost"]
ML["MainLoop"]
SL["ServiceLocator"]
SBM["SiliconBeingManager"]
PM["PermissionManager"]
Exec["Executors"]
Tools["Tools"]
Chat["ChatSystem"]
Know["KnowledgeNetwork"]
end
subgraph "Data Access Layer"
IStore["IStorage"]
ITStore["ITimeStorage"]
FSStore["FileSystemStorage"]
FSTStore["FileSystemTimeStorage"]
end
Web --> Host
IM --> Host
Host --> SL
Host --> ML
ML --> SBM
SBM --> PM
SL --> Exec
SL --> Tools
SL --> Chat
SL --> Know
SL --> IStore
SL --> ITStore
IStore --> FSStore
ITStore --> FSTStore
```

**Diagram sources**
- [Program.cs:120-136](file://src/SiliconLife.Default/Program.cs#L120-L136)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)

**Section sources**
- [README.md:1-35](file://README.md#L1-L35)
- [architecture.md:66-115](file://docs/en/architecture.md#L66-L115)

## Core Components
- CoreHost: Orchestrates startup/shutdown, registers services into ServiceLocator, starts MainLoop, and activates IM manager if present.
- CoreHostBuilder: Fluent builder for assembling CoreHost with configurable components.
- MainLoop: Deterministic tick engine with watchdog, circuit breakers, and timeout enforcement.
- ServiceLocator: Thread-safe singleton registry for core services and per-being PermissionManager instances.
- PerformanceMonitor: Rolling statistics for named operations to support observability.
- Config: Singleton configuration manager with JSON serialization and reload capability.
- LogManager: Centralized logging with providers, global minimum level, and read support.
- IAIClientFactory: Factory abstraction for pluggable AI clients.
- IStorage: Key-value storage interface for internal persistence.
- PermissionManager: Per-being permission evaluation with callback, cache, and ACL fallback.

**Section sources**
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Architecture Overview
The system employs a layered architecture with clear separation of concerns:
- Presentation: Web UI controllers, skins, and IM integrations
- Business Logic: Core runtime, silicon beings, schedulers, executors, tools, and knowledge
- Data Access: Storage abstractions and filesystem-backed implementations

Runtime framework highlights:
- CoreHost orchestrates lifecycle and service registration
- MainLoop executes TickObject-based components deterministically with timeouts and circuit breakers
- ServiceLocator provides centralized DI and per-being permission manager registry
- Observability: PerformanceMonitor and logging pipeline
- Security: Executors as the only I/O boundary, PermissionManager with callback/cache/ACL, and compile-time/static analysis for self-evolution

```mermaid
graph TB
subgraph "Runtime Framework"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
TO["TickObject"]
SL["ServiceLocator"]
PMon["PerformanceMonitor"]
end
CH --> CHB
CH --> SL
CH --> ML
ML --> TO
ML --> PMon
SL --> |"Registers"| Services["Core Services"]
SL --> |"Per-being"| PMS["PermissionManager Registry"]
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [ServiceLocator.cs:68-137](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L137)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

## Detailed Component Analysis

### CoreHost Orchestration
CoreHost is the root host that:
- Registers services into ServiceLocator (ChatSystem, IMManager, SiliconBeingManager, AuditLogger, GlobalACL, ISiliconBeingFactory, DynamicBeingLoader, IMProvider, TokenUsageAuditManager, StreamCancellationManager)
- Sets configuration into MainLoop and starts it
- Starts IMManager asynchronously if present
- Handles graceful shutdown with cancellation, watchdog stop, IM manager await, and ServiceLocator clear

```mermaid
sequenceDiagram
participant App as "Program.Main"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant IM as "IMManager"
App->>Builder : Configure components
Builder-->>App : Build CoreHost
App->>Host : StartAsync()
Host->>SL : Register<T>(services)
Host->>ML : SetConfig(config)
Host->>ML : Start()
alt IMManager configured
Host->>IM : StartAsync()
end
App-->>App : Running
```

**Diagram sources**
- [Program.cs:120-136](file://src/SiliconLife.Default/Program.cs#L120-L136)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [MainLoop.cs:113-115](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L113-L115)

**Section sources**
- [CoreHost.cs:22-151](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L151)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [Program.cs:120-136](file://src/SiliconLife.Default/Program.cs#L120-L136)

### MainLoop Execution Engine
MainLoop is a deterministic tick engine:
- Dedicated background thread runs the main loop
- Watchdog thread monitors heartbeat and restarts the main thread if hung
- Executes pre/post-tick callbacks and TickObject instances in priority order
- Implements per-tick timeout enforcement via temporary threads
- Circuit breaker: skips failing TickObjects for cooldown after repeated timeouts
- Heartbeat updates and performance monitoring integration

```mermaid
flowchart TD
Start(["Start MainLoop"]) --> Init["Initialize threads and config"]
Init --> Loop{"Running?"}
Loop --> |Yes| Measure["Measure delta time"]
Measure --> PreCB["Execute pre-tick callbacks"]
PreCB --> TickMgr["SiliconBeingManager.Tick(deltaTime)"]
TickMgr --> ForEach["Iterate registered TickObjects (sorted by priority)"]
ForEach --> CBCheck{"Circuit breaker cooldown?"}
CBCheck --> |Yes| Skip["Skip TickObject"]
CBCheck --> |No| Timeout["Execute with timeout on temp thread"]
Timeout --> Result{"Completed?"}
Result --> |Yes| ClearCount["Reset consecutive timeout count"]
Result --> |No| IncCount["Increment consecutive timeout count"]
IncCount --> Threshold{"Count >= MaxTimeoutCount?"}
Threshold --> |Yes| Cooldown["Set cooldown (1 minute)"]
Threshold --> |No| Next["Next TickObject"]
ClearCount --> Next
Cooldown --> Next
Skip --> Next
Next --> PostCB["Execute post-tick callbacks"]
PostCB --> Loop
Loop --> |No| Stop(["Stop MainLoop"])
```

**Diagram sources**
- [MainLoop.cs:126-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L375)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [MainLoop.cs:18-375](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L375)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### ServiceLocator Dependency Injection
ServiceLocator is a thread-safe singleton registry:
- Registers and retrieves services by concrete type
- Maintains per-being PermissionManager instances keyed by GUID
- Supports clearing on shutdown

```mermaid
classDiagram
class ServiceLocator {
+Instance
+Register<T>(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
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
class ChatSystem
class IMManager
class AuditLogger
class GlobalACL
class ISiliconBeingFactory
class DynamicBeingLoader
class IStorage
class ITimeStorage
CoreHost --> ServiceLocator : "registers services"
ServiceLocator --> ChatSystem : "provides"
ServiceLocator --> IMManager : "provides"
ServiceLocator --> AuditLogger : "provides"
ServiceLocator --> GlobalACL : "provides"
ServiceLocator --> ISiliconBeingFactory : "provides"
ServiceLocator --> DynamicBeingLoader : "provides"
ServiceLocator --> IStorage : "provides"
ServiceLocator --> ITimeStorage : "provides"
MainLoop --> ServiceLocator : "reads BeingManager"
```

**Diagram sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:34-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L34-L46)

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)

### Factory Pattern for Pluggable Components
The system uses factory abstractions to enable pluggable components:
- IAIClientFactory: Creates AI client instances and provides configuration metadata and options for UI
- Default implementations exist in SiliconLife.Default for Ollama and DashScope clients

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, currentConfig, language) Dictionary
}
class OllamaClientFactory
class DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
IAIClientFactory <|.. DashScopeClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)

**Section sources**
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)

### Singleton Patterns for Configuration and Logging
- Config: Singleton configuration manager with lazy initialization, JSON serialization, and reload capability
- LogManager: Singleton log manager with providers, global minimum level resolution from Config, and read support

```mermaid
classDiagram
class Config {
+Instance
+Data
+Initialize(data)
+LoadConfig()
+SaveConfig()
+Reload()
}
class LogManager {
+Instance
+GlobalMinimumLevel
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category)
+Flush()
+Clear()
+ReadLogs(...)
}
Config --> LogManager : "resolves minimum level"
```

**Diagram sources**
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

**Section sources**
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

### Observer Pattern for Event-Driven Communication
- PermissionManager evaluates permissions and can trigger user prompts via IPermissionAskHandler, enabling observer-style event-driven behavior
- MainLoop supports pre/post-tick callbacks, acting as observers for timing events

```mermaid
sequenceDiagram
participant Being as "SiliconBeing"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant Handler as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Being->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Found in cache
Cache-->>PM : PermissionResult
PM-->>Being : Allowed/Denied
else Not cached
PM->>Callback : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
Callback-->>PM : Result
PM-->>Being : Allowed/Denied
else AskUser
PM->>Handler : AskUser(callerId, type, resource)
Handler-->>PM : AskPermissionResult
PM->>Cache : Record(type, resource, result, addToCache, duration)
PM-->>Being : Allowed/Denied
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [MainLoop.cs:88-124](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L88-L124)

### Component Relationships and Data Flow
- Application entry point initializes configuration, logging, storage, chat, audit, token usage, knowledge, ACL, stream cancellation manager, IM provider, IM manager, silicon being factory, and dynamic loader
- CoreHostBuilder composes these into CoreHost, which registers them into ServiceLocator and starts MainLoop
- MainLoop periodically invokes TickObject instances and SiliconBeingManager, with performance monitoring and watchdog supervision
- ServiceLocator provides access to shared services and per-being permission managers

```mermaid
graph TB
Program["Program.Main"] --> Config["Config"]
Program --> Log["LogManager"]
Program --> Store["IStorage"]
Program --> TStore["ITimeStorage"]
Program --> Chat["ChatSystem"]
Program --> Audit["AuditLogger"]
Program --> Token["TokenUsageAuditManager"]
Program --> Know["KnowledgeNetwork"]
Program --> ACL["GlobalACL"]
Program --> Stream["StreamCancellationManager"]
Program --> IMProv["IIMProvider"]
Program --> IMgr["IMManager"]
Program --> Factory["ISiliconBeingFactory"]
Program --> Loader["DynamicBeingLoader"]
Program --> Builder["CoreHostBuilder"]
Builder --> Host["CoreHost"]
Host --> SL["ServiceLocator"]
Host --> ML["MainLoop"]
ML --> TO["TickObject"]
```

**Diagram sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

**Section sources**
- [Program.cs:41-161](file://src/SiliconLife.Default/Program.cs#L41-L161)
- [CoreHostBuilder.cs:21-179](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L179)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

## Dependency Analysis
- Coupling: CoreHost depends on CoreHostBuilder and ServiceLocator; MainLoop depends on ServiceLocator for BeingManager and PerformanceMonitor; ServiceLocator depends on LogManager for logging
- Cohesion: Each module encapsulates a focused responsibility (runtime orchestration, scheduling, DI, logging, configuration)
- External dependencies: .NET 9 runtime, filesystem storage, and optional AI clients via factories

```mermaid
graph LR
CH["CoreHost"] --> CHB["CoreHostBuilder"]
CH --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
ML --> PMon["PerformanceMonitor"]
SL --> PM["PermissionManager"]
SL --> IStore["IStorage"]
SL --> ITStore["ITimeStorage"]
SL --> Chat["ChatSystem"]
SL --> IMgr["IMManager"]
SL --> Know["KnowledgeNetwork"]
SL --> Exec["Executors"]
SL --> Tools["Tools"]
Config["Config"] --> Log["LogManager"]
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [MainLoop.cs:34-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L34-L46)
- [ServiceLocator.cs:68-137](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L137)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

**Section sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:34-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L34-L46)
- [ServiceLocator.cs:68-137](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L137)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

## Performance Considerations
- Deterministic scheduling: MainLoop executes TickObjects deterministically with priority and interval controls
- Timeout enforcement: Each tick and callback run on temporary threads with timeout; failures trigger circuit breakers
- Observability: PerformanceMonitor records rolling statistics for named operations
- Scalability: Executors isolate I/O-bound tasks; circuit breakers prevent cascading failures; watchdog ensures liveness
- Storage: IStorage is an instance class, not static, enabling testability and future backend substitution

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop hangs or becomes unresponsive:
  - Watchdog detects missing heartbeat and interrupts/restarts the main thread
  - Review timeout and max timeout count configuration
- TickObject timeouts:
  - Exceeding timeout increments consecutive count; after threshold, circuit breaker cools the object
  - Investigate heavy operations and split workloads
- Permission denials:
  - Check UserFrequencyCache, IPemrissionCallback, and GlobalACL rules
  - Verify IPermissionAskHandler availability for curators
- Logging:
  - Global minimum level is resolved from Config; ensure providers are added and flushed appropriately
  - Use ReadLogs for querying filtered entries

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [LogManager.cs:35-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L35-L48)
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)

## Conclusion
Silicon Life Collective’s architecture balances determinism and extensibility. The runtime framework—CoreHost, MainLoop, and ServiceLocator—provides robust orchestration and scheduling with strong observability and resilience. Pluggable factories and singleton patterns enable flexible configurations, while the permission and executor layers enforce strict security boundaries. The layered design, combined with clear integration points, supports scalable deployments and continuous evolution.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### System Boundaries and Deployment Topology
- System boundaries:
  - Internal persistence via IStorage/ITimeStorage
  - Executors as the sole I/O boundary
  - Web UI and IM providers as presentation integrations
- Deployment topology:
  - Single-process runtime with integrated web server
  - Optional browser automation per silicon being (isolated instances)
  - Filesystem-based storage for chat, audit, token usage, knowledge, and souls

**Section sources**
- [architecture.md:511-528](file://docs/en/architecture.md#L511-L528)
- [Program.cs:182-237](file://src/SiliconLife.Default/Program.cs#L182-L237)

### Technology Stack Choices and Architectural Decisions
- .NET 9: Modern runtime with strong threading, async/await, and JSON ecosystem
- Deterministic scheduling: MainLoop with watchdog and circuit breakers for reliability
- Pluggable AI clients: Factory pattern decouples providers and enables dynamic configuration
- Storage as instance class: Separates framework internals from AI tool I/O
- Executors as security boundary: Centralized permission checks and audit logs
- Self-evolution safeguards: Compile-time allowed assemblies and runtime static analysis

**Section sources**
- [architecture.md:302-350](file://docs/en/architecture.md#L302-L350)
- [Program.cs:64-67](file://src/SiliconLife.Default/Program.cs#L64-L67)
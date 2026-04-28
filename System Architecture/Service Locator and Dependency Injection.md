# Service Locator and Dependency Injection

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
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
This document explains the Service Locator pattern implementation that provides centralized dependency injection across the Silicon Life Collective system. It describes how the ServiceLocator maintains a registry of service instances, enabling loose coupling between components through constructor injection and runtime resolution. It documents the service registration process during CoreHost startup, including singleton patterns for configuration, logging, and core managers. It also covers service resolution mechanisms, practical examples of registering custom services, resolving dependencies, and implementing factory patterns. Finally, it addresses service lifecycle management, circular dependency prevention, and best practices for maintaining clean architectural boundaries.

## Project Structure
The dependency injection and service location infrastructure spans several core modules:
- ServiceLocator: central registry for services and per-being PermissionManager instances
- CoreHost and CoreHostBuilder: orchestrate application lifecycle and register services
- MainLoop: provides a singleton manager instance used by CoreHost
- Program: bootstraps configuration, logging, and registers additional services
- Config and LogManager: singleton configuration and logging facilities
- Controllers and Factories: demonstrate runtime factory usage and dynamic resolution

```mermaid
graph TB
Program["Program<br/>Bootstrapper"] --> CoreHostBuilder["CoreHostBuilder<br/>Fluent builder"]
CoreHostBuilder --> CoreHost["CoreHost<br/>Start/Stop lifecycle"]
CoreHost --> ServiceLocator["ServiceLocator<br/>Registry + Per-being PM"]
CoreHost --> MainLoop["MainLoop<br/>Singleton manager"]
Program --> ServiceLocator
Program --> Config["Config<br/>Singleton config"]
Program --> LogManager["LogManager<br/>Singleton logger"]
Controllers["Web Controllers"] --> ServiceLocator
Controllers --> IAIClientFactory["IAIClientFactory<br/>Factory interface"]
```

**Diagram sources**
- [Program.cs:120-134](file://src/SiliconLife.Default/Program.cs#L120-L134)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [MainLoop.cs:18-41](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L41)
- [Config.cs:21-36](file://src/SiliconLife.Core/Config/Config.cs#L21-L36)
- [LogManager.cs:21-31](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L31)

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-41](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L41)
- [Program.cs:28-134](file://src/SiliconLife.Default/Program.cs#L28-L134)
- [Config.cs:21-36](file://src/SiliconLife.Core/Config/Config.cs#L21-L36)
- [LogManager.cs:21-31](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L31)

## Core Components
- ServiceLocator
  - Thread-safe singleton registry keyed by concrete type
  - Provides strongly-typed getters for common services
  - Maintains per-being PermissionManager instances
  - Supports registration, retrieval, and clearing
- CoreHost and CoreHostBuilder
  - Fluent builder composes components
  - Registers services into ServiceLocator during StartAsync
  - Manages graceful shutdown and ServiceLocator cleanup
- MainLoop
  - Singleton manager instance exposed statically for registration
- Program
  - Bootstraps configuration and logging
  - Registers additional services (e.g., ProjectManager, KnowledgeNetwork)
  - Demonstrates runtime factory usage and controller integration
- Config and LogManager
  - Singleton patterns for configuration and logging
  - Used throughout the system for consistent behavior

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [MainLoop.cs:18-41](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L41)
- [Program.cs:28-134](file://src/SiliconLife.Default/Program.cs#L28-L134)
- [Config.cs:21-36](file://src/SiliconLife.Core/Config/Config.cs#L21-L36)
- [LogManager.cs:21-31](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L31)

## Architecture Overview
The Service Locator pattern centralizes dependency management:
- Construction phase: CoreHostBuilder composes components; CoreHost registers them into ServiceLocator
- Runtime phase: Components resolve dependencies via ServiceLocator.Get<T>()
- Lifecycle phase: CoreHost.StopAsync clears ServiceLocator and shuts down subsystems

```mermaid
sequenceDiagram
participant Boot as "Program"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
Boot->>Builder : Configure components
Builder-->>Boot : CoreHost
Boot->>Host : Build()
Boot->>Host : StartAsync()
Host->>SL : Register<T>(services...)
Host->>ML : Start()
Note over Host,SL : Services available via SL.Get<T>()
Boot->>Host : StopAsync()
Host->>SL : Clear()
```

**Diagram sources**
- [Program.cs:120-134](file://src/SiliconLife.Default/Program.cs#L120-L134)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)

## Detailed Component Analysis

### ServiceLocator: Central Registry and Resolution
- Responsibilities
  - Maintain a thread-safe registry of service instances keyed by type
  - Provide convenience properties for frequently accessed services
  - Manage per-being PermissionManager instances
  - Support registration, retrieval, and clearing
- Thread-safety
  - Uses a private lock object around registry operations
  - Ensures safe concurrent access during registration and resolution
- Resolution mechanism
  - Get<T>() returns the registered instance or null
  - Convenience properties delegate to Get<T>()
- Lifecycle
  - Clear() removes all services and per-being managers

```mermaid
classDiagram
class ServiceLocator {
-Dictionary~Type,object~ _services
-Dictionary~Guid,PermissionManager~ _permissionManagers
-object _lock
+Instance : ServiceLocator
+ChatSystem : ChatSystem?
+IMManager : IMManager?
+AuditLogger : AuditLogger?
+GlobalAcl : GlobalACL?
+BeingFactory : ISiliconBeingFactory?
+BeingManager : SiliconBeingManager?
+DynamicBeingLoader : DynamicBeingLoader?
+TokenUsageAudit : ITokenUsageAudit?
+TokenUsageAuditManager : TokenUsageAuditManager?
+Register~T~(service)
+Get~T~() T?
+GetService~T~() T?
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId)
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

### CoreHost and CoreHostBuilder: Registration and Lifecycle
- CoreHostBuilder
  - Fluent setters for configuration, storage, chat system, audit logger, global ACL, IM provider, IM manager, silicon-being factory, dynamic being loader, token usage audit manager, and stream cancellation manager
  - Build() returns a CoreHost instance with the configured components
- CoreHost
  - StartAsync() registers services into ServiceLocator and starts MainLoop
  - StopAsync() cancels, stops MainLoop, awaits IM manager, and clears ServiceLocator

```mermaid
sequenceDiagram
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant SL as "ServiceLocator"
Builder->>Host : Build()
Host->>SL : Register<ChatSystem>(chat)
Host->>SL : Register<IMManager>(imManager)
Host->>SL : Register<SiliconBeingManager>(beingManager)
Host->>SL : Register<AuditLogger>(auditLogger)
Host->>SL : Register<GlobalACL>(globalAcl)
Host->>SL : Register<ISiliconBeingFactory>(beingFactory)
Host->>SL : Register<DynamicBeingLoader>(dynamicBeingLoader)
Host->>SL : Register(ITokenUsageAudit, TokenUsageAuditManager)
Host->>SL : Register<TokenUsageAuditManager>(tokenUsageAuditManager)
Host->>SL : Register<StreamCancellationManager>(streamCancellationManager)
```

**Diagram sources**
- [CoreHostBuilder.cs:62-155](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L62-L155)
- [CoreHost.cs:57-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L111)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)

**Section sources**
- [CoreHostBuilder.cs:21-180](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L180)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)

### MainLoop: Singleton Manager Instance
- Provides a static singleton SiliconBeingManager instance
- CoreHost registers this instance into ServiceLocator during startup
- This enables loose coupling: components depend on the manager via ServiceLocator rather than direct construction

**Section sources**
- [MainLoop.cs:18-41](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L41)
- [CoreHost.cs:71-75](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L71-L75)

### Program: Bootstrapping and Additional Registrations
- Initializes configuration and logging
- Creates and registers services such as ProjectManager and KnowledgeNetwork
- Demonstrates runtime factory usage and controller integration
- Registers additional services (e.g., SkinManager, WebCodeBrowser, Router) for web UI

```mermaid
flowchart TD
Start(["Program.Main"]) --> InitConfig["Initialize Config + Load"]
InitConfig --> InitLogging["Add Providers to LogManager"]
InitLogging --> CreateServices["Create Services (Storage, ChatSystem, AuditLogger, TokenUsageAuditManager, KnowledgeNetwork, GlobalACL, StreamCancellationManager)"]
CreateServices --> RegisterSL["Register Services in ServiceLocator"]
RegisterSL --> BuildHost["Build CoreHost via CoreHostBuilder"]
BuildHost --> StartHost["Start CoreHost"]
StartHost --> RegisterWeb["Register Web Services (SkinManager, Router, CodeBrowser)"]
RegisterWeb --> Run(["Run Application Loop"])
```

**Diagram sources**
- [Program.cs:41-134](file://src/SiliconLife.Default/Program.cs#L41-L134)
- [ServiceLocator.cs:68-92](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L92)
- [CoreHostBuilder.cs:160-178](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L160-L178)

**Section sources**
- [Program.cs:28-134](file://src/SiliconLife.Default/Program.cs#L28-L134)

### Factory Patterns and Runtime Resolution
- IAIClientFactory defines the contract for creating AI client instances and metadata
- Controllers dynamically discover and instantiate factories at runtime
- DefaultSiliconBeing demonstrates runtime resolution of configuration and factory usage

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class ConfigController {
+CreateAIClientFactory(clientType) IAIClientFactory?
}
class BeingController {
+CreateFactoryByType(clientType) IAIClientFactory
}
class InitController {
+CreateFactoryByType(clientType) IAIClientFactory
}
class DefaultSiliconBeing {
+RebuildAIClientFromConfig()
}
ConfigController --> IAIClientFactory : "creates"
BeingController --> IAIClientFactory : "creates"
InitController --> IAIClientFactory : "creates"
DefaultSiliconBeing --> IAIClientFactory : "resolves"
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ConfigController.cs:510-530](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L510-L530)
- [BeingController.cs:235-248](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L235-L248)
- [InitController.cs:306-319](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L306-L319)
- [DefaultSiliconBeing.cs:440-469](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L440-L469)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ConfigController.cs:510-530](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L510-L530)
- [BeingController.cs:235-248](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L235-L248)
- [InitController.cs:306-319](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L306-L319)
- [DefaultSiliconBeing.cs:440-469](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L440-L469)

### Service Resolution Examples
- Constructor injection via ServiceLocator
  - Components can resolve dependencies using ServiceLocator.Instance.Get<T>()
  - Example: resolving ChatSystem, IMManager, AuditLogger, GlobalACL, BeingFactory, BeingManager, DynamicBeingLoader, TokenUsageAudit, TokenUsageAuditManager
- Practical registration examples
  - CoreHost registers services during StartAsync
  - Program registers ProjectManager and KnowledgeNetwork after creation
- Factory pattern integration
  - Controllers discover and instantiate factories dynamically
  - DefaultSiliconBeing rebuilds AI clients using the factory resolved from configuration

**Section sources**
- [ServiceLocator.cs:33-58](file://src/SiliconLife.Core/ServiceLocator.cs#L33-L58)
- [CoreHost.cs:61-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L111)
- [Program.cs:70-91](file://src/SiliconLife.Default/Program.cs#L70-L91)
- [ConfigController.cs:510-530](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L510-L530)
- [DefaultSiliconBeing.cs:440-469](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L440-L469)

### Service Lifecycle Management and Shutdown
- CoreHost.StopAsync orchestrates graceful shutdown
  - Cancels operations, stops MainLoop, awaits IM manager, and clears ServiceLocator
- ServiceLocator.Clear removes all registered services and per-being managers
- This ensures deterministic cleanup and prevents resource leaks

**Section sources**
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [ServiceLocator.cs:137-145](file://src/SiliconLife.Core/ServiceLocator.cs#L137-L145)

### Circular Dependency Prevention
- ServiceLocator does not enforce circular dependency detection
- Best practice: avoid cycles by designing services with single-responsibility and minimal coupling
- Use interfaces and loosely-coupled references; rely on ServiceLocator for runtime resolution rather than compile-time tight coupling

[No sources needed since this section provides general guidance]

## Dependency Analysis
The Service Locator pattern introduces controlled coupling:
- Positive
  - Loose coupling between components
  - Centralized registration and resolution
  - Easy testing and mocking via registration
- Risk
  - Hidden dependencies at runtime
  - Potential for ambiguous or missing registrations
  - Overuse can obscure design intent

```mermaid
graph TB
SL["ServiceLocator"] --> ChatSystem["ChatSystem"]
SL --> IMManager["IMManager"]
SL --> AuditLogger["AuditLogger"]
SL --> GlobalACL["GlobalACL"]
SL --> BeingFactory["ISiliconBeingFactory"]
SL --> BeingManager["SiliconBeingManager"]
SL --> DynamicBeingLoader["DynamicBeingLoader"]
SL --> TokenUsageAudit["ITokenUsageAudit"]
SL --> TokenUsageAuditManager["TokenUsageAuditManager"]
SL --> StreamCancellationManager["StreamCancellationManager"]
```

**Diagram sources**
- [ServiceLocator.cs:33-58](file://src/SiliconLife.Core/ServiceLocator.cs#L33-L58)
- [CoreHost.cs:61-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L111)

**Section sources**
- [ServiceLocator.cs:33-58](file://src/SiliconLife.Core/ServiceLocator.cs#L33-L58)
- [CoreHost.cs:61-111](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L61-L111)

## Performance Considerations
- Thread-safety
  - ServiceLocator uses a private lock around registry operations; keep registrations minimal during steady state
- Resolution cost
  - Dictionary lookup is O(1); negligible overhead for typical usage
- Logging
  - Use appropriate log levels to avoid excessive I/O during high-frequency operations
- Factory instantiation
  - Avoid frequent reflection-based factory creation; cache instances when feasible

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Service not found
  - Symptom: Get<T>() returns null
  - Cause: Service was not registered or not built by CoreHostBuilder
  - Resolution: Verify registration in Program or CoreHost.StartAsync; ensure builder includes the component
- Thread safety warnings
  - Symptom: Concurrent access issues
  - Cause: Manual modifications outside ServiceLocator methods
  - Resolution: Use ServiceLocator.Register and Get exclusively; avoid direct dictionary manipulation
- Shutdown artifacts
  - Symptom: Resources not released
  - Cause: Missing CoreHost.StopAsync invocation
  - Resolution: Ensure StopAsync is awaited and ServiceLocator.Clear is called
- Factory resolution failures
  - Symptom: Controllers cannot instantiate factories
  - Cause: Missing or incorrect factory type discovery
  - Resolution: Confirm factory types are discoverable and implement IAIClientFactory

**Section sources**
- [ServiceLocator.cs:81-92](file://src/SiliconLife.Core/ServiceLocator.cs#L81-L92)
- [CoreHost.cs:132-150](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L132-L150)
- [ConfigController.cs:510-530](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L510-L530)

## Conclusion
The Service Locator pattern in Silicon Life Collective provides a pragmatic, centralized approach to dependency management. CoreHost and CoreHostBuilder coordinate service registration during startup, while ServiceLocator offers thread-safe runtime resolution. Program extends registration for domain services, and controllers leverage factory patterns for dynamic capability discovery. Proper lifecycle management and best practices ensure maintainable, testable, and robust architecture.
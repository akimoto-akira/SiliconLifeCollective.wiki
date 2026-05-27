# System Architecture

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs)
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
This document describes the system architecture of Silicon Life Collective, focusing on the layered design across Core, Common, App, Default, Fast, and Speedy components. It explains the service locator pattern, runtime lifecycle management, plugin architecture, AI client factory system, and tool registration mechanisms. It also covers the dual-version deployment strategy (Default vs Fast), performance monitoring, and cross-cutting concerns such as security, monitoring, and scalability.

## Project Structure
The solution is organized into layered projects:
- Core: foundational runtime, services, configuration, AI interfaces, tools, and plugins
- Common: AI client factories, tool implementations, localization, and shared utilities
- App: web UI, controllers, views, skins, and IM providers
- Default: console-based deployment variant with filesystem storage
- Fast: desktop deployment variant with Avalonia UI and SpeedyPack storage
- Speedy: high-performance storage implementation and manager application

```mermaid
graph TB
subgraph "Core Layer"
SL["ServiceLocator"]
CHB["CoreHostBuilder"]
CH["CoreHost"]
ML["MainLoop"]
PM["PerformanceMonitor"]
TM["ToolManager"]
IF["IAIClientFactory"]
PL["PluginLoader"]
CFG["Config"]
end
subgraph "Common Layer"
DSF["DashScopeClientFactory"]
OF["OllamaClientFactory"]
IT["ITool"]
end
subgraph "App Layer"
WEB["WebHost<br/>Controllers<br/>Views"]
IM["IMManager<br/>WebUIProvider"]
end
subgraph "Deployment Variants"
DEF["Default Program"]
FAST["Fast Program"]
end
DEF --> CHB
DEF --> WEB
DEF --> IM
DEF --> CFG
DEF --> SL
FAST --> CHB
FAST --> WEB
FAST --> IM
FAST --> CFG
FAST --> SL
CHB --> CH
CH --> SL
CH --> ML
CH --> TM
CH --> PL
CH --> IF
CH --> CFG
TM --> IT
IF --> DSF
IF --> OF
```

**Diagram sources**
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

**Section sources**
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

## Core Components
- Service Locator: central registry for core services and per-being permission managers, enabling loose coupling and runtime composition.
- Core Host and Builder: fluent builder constructs the host, registers services, starts MainLoop, and coordinates lifecycle events.
- Main Loop: deterministic tick scheduler with watchdog, timeouts, and circuit breaker protection for stability.
- Tool Manager: reflection-based discovery and permission-filtered execution of tools with schema-driven AI integration.
- Plugin Loader: secure, metadata-driven plugin loading with capability declarations and safety scans.
- AI Client Factory: pluggable factory interface for creating AI clients with dynamic configuration metadata and options.
- Configuration: thread-safe singleton configuration manager with JSON serialization and converters.

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)

## Architecture Overview
The system follows a layered architecture:
- Core provides runtime, services, configuration, AI interfaces, tools, and plugins
- Common provides AI client factories and tool implementations
- App provides web UI, controllers, and IM integrations
- Default and Fast are deployment variants with different UI and storage backends
- Speedy provides high-performance storage and a manager application

```mermaid
graph TB
subgraph "Default Deployment"
DEF["Default Program"]
FS["FileSystemStorage"]
FST["FileSystemTimeStorage"]
FSWNS["FileSystemWorkNoteStorage"]
end
subgraph "Fast Deployment"
FAST["Fast Program"]
SP["SpeedyStorage"]
SPTS["SpeedyTimeStorage"]
SPWNS["SpeedyWorkNoteStorage"]
end
CORE["Core Services<br/>ServiceLocator<br/>CoreHost<br/>MainLoop"]
COMMON["Common AI Factories<br/>DashScopeClientFactory<br/>OllamaClientFactory"]
APP["App Web/UI<br/>Controllers<br/>IM"]
DEF --> CORE
DEF --> APP
DEF --> FS
DEF --> FST
DEF --> FSWNS
FAST --> CORE
FAST --> APP
FAST --> SP
FAST --> SPTS
FAST --> SPWNS
CORE --> COMMON
```

**Diagram sources**
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)

## Detailed Component Analysis

### Service Locator Pattern
The Service Locator centralizes service registration and retrieval, enabling:
- Singleton access to core services (e.g., ChatSystem, IMManager, SiliconBeingManager)
- Per-being PermissionManager registry
- Tool assembly registration for reflection-based discovery
- Thread-safe operations with internal locking

```mermaid
classDiagram
class ServiceLocator {
+Instance
+Register(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+RegisterToolAssembly(assembly)
+ToolAssemblies
+Clear()
}
class CoreHost {
+StartAsync()
+StopAsync()
}
class CoreHostBuilder {
+SetConfig(config)
+SetStorage(storage)
+SetChatSystem(chatSystem)
+SetIMManager(imManager)
+SetBeingFactory(factory)
+SetDynamicBeingLoader(loader)
+SetTokenUsageAuditManager(manager)
+SetStreamCancellationManager(manager)
+SetPluginDirectory(path)
+Build()
}
ServiceLocator <.. CoreHost : "registers services"
CoreHost ..> CoreHostBuilder : "constructed by"
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)

### Runtime Lifecycle Management
The lifecycle spans initialization, startup, steady-state operation, and shutdown:
- Program initializes logging, configuration, storage factories, and services
- CoreHostBuilder composes components and CoreHost registers them into ServiceLocator
- CoreHost starts MainLoop, registers tick objects, and notifies plugins
- MainLoop executes periodic ticks with watchdog, timeouts, and circuit breaker
- Shutdown stops web host, CoreHost, unloads plugins, and clears ServiceLocator

```mermaid
sequenceDiagram
participant P as "Program"
participant CHB as "CoreHostBuilder"
participant CH as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant PL as "PluginLoader"
P->>SL : Register TypeRegistry, ObjectFactory
P->>PL : LoadAll()
P->>CHB : Set components
CHB-->>P : Build()
P->>CH : StartAsync()
CH->>SL : Register services
CH->>ML : Start()
CH->>PL : NotifyAllStarted()
P->>P : Run until exit
P->>CH : StopAsync()
CH->>ML : Stop()
CH->>SL : Clear()
CH->>PL : NotifyAllStopping()/UnloadAll()
```

**Diagram sources**
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)

**Section sources**
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)

### Plugin Architecture and Security
Plugins are loaded from a directory, scanned for security, and notified of lifecycle events:
- LoadAll enumerates subdirectories and loads plugin assemblies
- Security scan validates TypeRefs, ExportedTypes, MemberRefs, unsafe markers, and IL strings
- Plugin capability declarations relax certain scan rules
- OnLoad/OnStart/OnStop/OnUnload hooks enable plugin lifecycle integration

```mermaid
flowchart TD
Start(["LoadAll"]) --> CheckDir["Check plugin directory exists"]
CheckDir --> ForEachSub["For each subdirectory"]
ForEachSub --> FindDLL["Find plugin DLL"]
FindDLL --> Scan["ScanForbidddenReferences<br/>TypeRef/ExportedType/MemberRef/Unsafe/ILString"]
Scan --> Passed{"Scan passed?"}
Passed --> |No| Reject["Reject plugin"]
Passed --> |Yes| CreateCtx["Create Collectible AssemblyLoadContext"]
CreateCtx --> LoadAsm["Load assembly"]
LoadAsm --> FindImpl["Find IPlugin implementation"]
FindImpl --> Notify["OnLoad()"]
Notify --> Register["Register with PluginLoader"]
Register --> End(["Ready"])
```

**Diagram sources**
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)

**Section sources**
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)

### AI Client Factory System
The AI client factory abstraction enables pluggable AI providers:
- IAIClientFactory defines CreateClient and metadata/options APIs
- DashScopeClientFactory and OllamaClientFactory implement provider-specific logic
- Factories supply localized configuration metadata and dynamic options

```mermaid
classDiagram
class IAIClientFactory {
<<interface>>
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)

**Section sources**
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)

### Tool Registration and Execution
ToolManager supports:
- Reflection-based discovery of ITool implementations
- ToolAction-level permission filtering and schema filtering
- Execution with caller identity, parameter conversion, and memory recording
- Scenario-based tool definition retrieval

```mermaid
sequenceDiagram
participant TM as "ToolManager"
participant SL as "ServiceLocator"
participant PL as "PluginLoader"
participant T as "ITool"
TM->>SL : GetService<PluginLoader>()
SL-->>TM : PluginLoader
TM->>PL : Plugins
PL-->>TM : IPlugin[]
TM->>PL : ScanAssembly(plugin.GetType().Assembly)
TM->>T : Execute(callerId, parameters)
T-->>TM : ToolResult
TM->>TM : RecordToolExecutionToMemory()
```

**Diagram sources**
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

**Section sources**
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

### Dual-Version Deployment Strategy
Two deployment variants share the same Core and Common layers but differ in UI and storage:
- Default: console-based with filesystem storage and web UI
- Fast: desktop UI (Avalonia) with SpeedyPack storage and tray integration

```mermaid
graph TB
CORE["Core Services"]
COMMON["Common AI/Tools"]
DEF["Default Program"]
FAST["Fast Program"]
FS["FileSystemStorage"]
SP["SpeedyStorage"]
DEF --> CORE
DEF --> COMMON
DEF --> FS
FAST --> CORE
FAST --> COMMON
FAST --> SP
```

**Diagram sources**
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

## Dependency Analysis
The following diagram highlights key dependencies among core components:

```mermaid
graph LR
SL["ServiceLocator"] --> CH["CoreHost"]
CHB["CoreHostBuilder"] --> CH
CH --> ML["MainLoop"]
CH --> TM["ToolManager"]
CH --> PL["PluginLoader"]
CH --> CFG["Config"]
TM --> IT["ITool"]
IF["IAIClientFactory"] --> DSF["DashScopeClientFactory"]
IF --> OF["OllamaClientFactory"]
DEF["Default Program"] --> CHB
FAST["Fast Program"] --> CHB
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [DashScopeClientFactory.cs:1-224](file://src/SiliconLife.Common/AI/DashScopeClientFactory.cs#L1-L224)
- [OllamaClientFactory.cs:1-166](file://src/SiliconLife.Common/AI/OllamaClientFactory.cs#L1-L166)
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

## Performance Considerations
- MainLoop watchdog prevents hangs by interrupting and restarting the main thread when heartbeat is missing beyond a timeout threshold
- Circuit breaker protects slow tick objects by skipping them after consecutive timeouts and cooling them down
- PerformanceMonitor records rolling statistics for named operations, supporting targeted optimization
- Dual deployment variants offer different storage backends: filesystem (Default) and SpeedyPack (Fast), enabling performance tuning per environment

**Section sources**
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)
- [Program.cs (Default):1-396](file://src/SiliconLife.Default/Program.cs#L1-L396)
- [Program.cs (Fast):1-585](file://src/SiliconLife.Fast/Program.cs#L1-L585)

## Troubleshooting Guide
- Plugin loading failures: review forbidden references and capability declarations; ensure only one IPlugin implementation per plugin directory
- Tool execution errors: check ToolManager permission filtering and action enum filtering; verify ToolActionPermissionConfig
- Configuration issues: use Config singleton to load/save/reload configuration safely with ReaderWriterLockSlim
- Performance problems: inspect PerformanceMonitor records and adjust tick timeouts or circuit breaker thresholds

**Section sources**
- [PluginLoader.cs:1-976](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L976)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [Config.cs:1-200](file://src/SiliconLife.Core/Config/Config.cs#L1-L200)
- [PerformanceMonitor.cs:1-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L1-L140)

## Conclusion
Silicon Life Collective employs a robust layered architecture with a central Service Locator, a deterministic MainLoop with watchdog and circuit breaker, and a flexible plugin system with strong security guarantees. The dual deployment strategy (Default and Fast) demonstrates scalable adaptation to different environments, while the AI client factory and tool management systems enable extensible AI integration. Cross-cutting concerns such as security, monitoring, and performance are addressed through dedicated components and patterns.

## Appendices
- Security scanning rules include namespace and type blacklists, member-level restrictions, unsafe markers, and IL string prefixes
- Configuration supports JSON serialization with custom converters and thread-safe access
- Tool schema filtering ensures AI sees only permitted actions per being’s permissions

[No sources needed since this section summarizes without analyzing specific files]
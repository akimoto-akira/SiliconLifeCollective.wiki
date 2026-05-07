# Plugin System

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [DefaultConfigData.cs (Default)](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [DefaultConfigData.cs (Fast)](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [ConfigDataBaseConverter.cs](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SpeedyPack.cs](file://src/SiliconLife.Speedy/SpeedyPack.cs)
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
This document explains the Plugin System architecture that powers the application. The system is designed around a modular runtime where functionality is separated into distinct assemblies:
- Core (runtime): Host lifecycle, service registration, and orchestration
- App (web interface): Web server, controllers, views, and skins
- Common (shared utilities): AI clients, tools, localization, and shared components
- Specialized implementations: Default, Fast, and Speedy, each providing alternative storage backends and configurations

The Plugin System enables dynamic loading of plugins from a dedicated directory, enforcing strict security scanning and isolation via a custom AssemblyLoadContext. Plugins integrate with the host through a lifecycle (OnLoad, OnStart, OnStop, OnUnload) and can register services into the central ServiceLocator. The configuration system supports pluggable implementations (Default vs Fast) and polymorphic deserialization to switch between storage backends and behaviors.

## Project Structure
The repository organizes the system by functional domains and implementations:
- Core runtime and contracts live under SiliconLife.Core
- Specialized implementations live under SiliconLife.Default, SiliconLife.Fast, and SiliconLife.Speedy
- Shared utilities and cross-cutting concerns live under SiliconLife.Common
- App web stack lives under SiliconLife.App

```mermaid
graph TB
subgraph "Core"
SL["ServiceLocator.cs"]
CH["CoreHost.cs"]
PL["PluginLoader.cs"]
CFG["ConfigDataBase.cs"]
CDF["ConfigDataBaseConverter.cs"]
IST["IStorage.cs"]
end
subgraph "Default Implementation"
PD["Program.cs (Default)"]
DCD["DefaultConfigData.cs (Default)"]
end
subgraph "Fast Implementation"
PF["Program.cs (Fast)"]
FCD["DefaultConfigData.cs (Fast)"]
end
subgraph "Speedy Backend"
SP["SpeedyPack.cs"]
end
PD --> CH
PF --> CH
CH --> SL
CH --> PL
PD --> DCD
PF --> FCD
DCD --> CFG
FCD --> CFG
CDF --> CFG
IST --> PD
IST --> PF
SP --> PF
```

**Diagram sources**
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)

**Section sources**
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)

## Core Components
- ServiceLocator: Central registry for services and per-being permission managers. Provides thread-safe registration and retrieval, and exposes typed getters for major subsystems.
- CoreHost: Builds and runs the host, registering services, starting the main loop, and coordinating plugin lifecycle notifications and unloading.
- PluginLoader: Discovers plugin directories, performs security scans, loads plugins into isolated contexts, and notifies them of host lifecycle events.
- Config system: Abstract ConfigDataBase with polymorphic converter, enabling implementations like Default and Fast to persist and load configuration differently.
- Storage interfaces: IStorage defines a generic key-value abstraction; specialized implementations are provided by Default and Fast, with Speedy offering a high-performance pack format.

**Section sources**
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)

## Architecture Overview
The Plugin System is layered:
- Host layer (CoreHost) orchestrates startup, service registration, and plugin lifecycle
- Plugin layer (PluginLoader) discovers, validates, and loads plugins into isolated contexts
- Implementation layer (Default/Fast) initializes services and storage backends
- Configuration layer (ConfigDataBase + converter) enables pluggable config persistence
- Storage layer (IStorage + implementations) abstracts persistence

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant PL as "PluginLoader"
participant Ctx as "PluginLoadContext"
participant Impl as "Implementation (Default/Fast)"
participant Store as "Storage Backend"
Impl->>Host : Build CoreHost with services
Host->>SL : Register services (ChatSystem, IMManager, etc.)
Host->>PL : Create PluginLoader(pluginDir)
PL->>PL : LoadAll() discover subdirs
PL->>Ctx : Create isolated context
PL->>Ctx : Load assembly
PL->>PL : Find IPlugin impl
PL->>PL : Instantiate and OnLoad()
Host->>PL : NotifyAllStarted()
PL->>PL : OnStart() for each plugin
Impl->>Store : Initialize storage factories
Impl->>SL : Register storage factories
Host-->>Impl : StartAsync completed
```

**Diagram sources**
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

## Detailed Component Analysis

### Plugin Loading and Lifecycle
- Discovery: PluginLoader scans a plugins directory and expects a subdirectory named like the target assembly (e.g., MyPlugin/MyPlugin.dll).
- Security: The loader performs a comprehensive metadata scan across TypeRef, ExportedType, MemberRef, attributes, and IL string heap to detect forbidden namespaces/types/members and unsafe markers.
- Isolation: Each plugin is loaded into a PluginLoadContext that prefers shared assemblies from the main context and falls back to plugin-local dependencies.
- Lifecycle: After successful load, plugins receive OnLoad; CoreHost triggers NotifyAllStarted and NotifyAllStopping; finally, OnUnload is invoked and contexts are disposed.

```mermaid
flowchart TD
Start(["LoadAll()"]) --> CheckDir["Check plugin directory exists"]
CheckDir --> |No| Warn["Log warning and return"]
CheckDir --> |Yes| Iterate["Iterate subdirectories"]
Iterate --> FindDLL["Find *.dll matching subdir name"]
FindDLL --> |None| Skip["Warn and skip directory"]
FindDLL --> Scan["Scan for forbidden refs and markers"]
Scan --> |Fail| Reject["Reject plugin and unload context"]
Scan --> |Pass| LoadCtx["Create PluginLoadContext"]
LoadCtx --> LoadAsm["Load assembly"]
LoadAsm --> FindImpl{"Find IPlugin impl"}
FindImpl --> |None| Unload["Unload context and skip"]
FindImpl --> |One| Create["Instantiate plugin"]
Create --> OnLoad["Call OnLoad()"]
OnLoad --> Record["Record loaded plugin"]
Record --> Done(["Done"])
```

**Diagram sources**
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)

**Section sources**
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)

### Service Registration and Factory Patterns
- ServiceLocator centralizes service registration and retrieval. It exposes typed getters for major subsystems and stores factories for storage backends.
- Implementations register storage factories for IStorage, ITimeStorage, and IWorkNoteStorage, enabling runtime selection of backends.
- Example registrations:
  - Default registers FileSystem-based storage factories
  - Fast registers Speedy-based storage factories and a relative-path normalization scheme

```mermaid
classDiagram
class ServiceLocator {
+Register(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+Clear()
}
class IStorage {
+Read<T>(key) T[]
+Write<T>(key, data)
+Exists(key) bool
+Delete(key)
+ListKeys(prefix) IEnumerable<string>
}
class Default_Program {
+Register storage factories
+Initialize services
}
class Fast_Program {
+Register Speedy storage factories
+Initialize services
}
Default_Program --> ServiceLocator : "registers"
Fast_Program --> ServiceLocator : "registers"
ServiceLocator --> IStorage : "stores factories"
```

**Diagram sources**
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

**Section sources**
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

### Configuration System and Implementation Switching
- ConfigDataBase defines the contract for configuration, including metadata and persistence hooks.
- ConfigDataBaseConverter enables polymorphic deserialization keyed by a discriminator field, allowing the system to choose the correct implementation type.
- DefaultConfigData (Default) persists to a JSON file; DefaultConfigData (Fast) persists to a SpeedyPack-backed registry.
- Programs register the concrete config type with the converter before initializing Config.Instance.

```mermaid
sequenceDiagram
participant App as "App Program"
participant Conv as "ConfigDataBaseConverter"
participant Cfg as "Config"
participant Impl as "Concrete ConfigData"
App->>Conv : RegisterConfigType("Default", typeof(DefaultConfigData))
App->>Cfg : Initialize(new DefaultConfigData())
Cfg->>Cfg : LoadConfig()
Cfg->>Impl : Deserialize with discriminator "Default"
Impl-->>Cfg : Instance ready
```

**Diagram sources**
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

**Section sources**
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

### Storage Backends and Specialized Implementations
- Default implementation uses filesystem-based storage for general data, time-series chat logs, and work notes.
- Fast implementation uses SpeedyPack for high-throughput storage, with a registry that manages a single-pack file and optional WAL for crash consistency.
- Both implementations register storage factories into ServiceLocator, enabling runtime selection of backends.

```mermaid
classDiagram
class IStorage {
+Read<T>(key) T[]
+Write<T>(key, data)
+Exists(key) bool
+Delete(key)
+ListKeys(prefix) IEnumerable<string>
}
class FileSystemStorage
class FileSystemTimeStorage
class FileSystemWorkNoteStorage
class SpeedyPack {
+Open(filePath, options)
+Create(filePath, options)
+Write(path, data)
+Read<T>(path)
+Delete(path)
+FlushAsync()
+CompactAsync()
}
class SpeedyStorage
class SpeedyTimeStorage
class SpeedyWorkNoteStorage
IStorage <|.. FileSystemStorage
IStorage <|.. SpeedyStorage
FileSystemTimeStorage ..|> IStorage
FileSystemWorkNoteStorage ..|> IStorage
SpeedyTimeStorage ..|> IStorage
SpeedyWorkNoteStorage ..|> IStorage
SpeedyStorage --> SpeedyPack : "uses"
```

**Diagram sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)

### Extending the System with Custom Plugins
- Create a plugin project targeting the same IPlugin contract and build a DLL named after the plugin folder.
- Place the plugin folder under the plugins directory; PluginLoader will discover and load it.
- Implement OnLoad/OnStart/OnStop/OnUnload to integrate with the host lifecycle.
- Optionally register services or factories into ServiceLocator during OnLoad or OnStart.

**Section sources**
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)

### Extending Storage Backends
- Implement IStorage and related interfaces (ITimeStorage, IWorkNoteStorage) to support a new backend.
- Register storage factories into ServiceLocator so the host can construct storage instances by key or context.
- Ensure thread-safety and performance characteristics align with the intended workload.

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)

## Dependency Analysis
The Plugin System exhibits low coupling and high cohesion:
- CoreHost depends on ServiceLocator and PluginLoader to orchestrate services and plugins
- PluginLoader encapsulates security scanning and assembly loading, minimizing impact on the host
- Implementations depend on the configuration and storage abstractions, enabling easy substitution
- Storage backends depend on IStorage contracts, isolating filesystem or pack-based implementations

```mermaid
graph LR
CH["CoreHost.cs"] --> SL["ServiceLocator.cs"]
CH --> PL["PluginLoader.cs"]
PL --> CTX["PluginLoadContext (in PluginLoader.cs)"]
PD["Program.cs (Default)"] --> CH
PF["Program.cs (Fast)"] --> CH
PD --> DCD["DefaultConfigData.cs (Default)"]
PF --> FCD["DefaultConfigData.cs (Fast)"]
DCD --> CFG["ConfigDataBase.cs"]
FCD --> CFG
CFG --> CDF["ConfigDataBaseConverter.cs"]
PD --> IST["IStorage.cs"]
PF --> IST
PF --> SP["SpeedyPack.cs"]
```

**Diagram sources**
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)

**Section sources**
- [CoreHost.cs:1-169](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L169)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [Program.cs (Default):1-373](file://src/SiliconLife.Default/Program.cs#L1-L373)
- [Program.cs (Fast):1-499](file://src/SiliconLife.Fast/Program.cs#L1-L499)
- [DefaultConfigData.cs (Default):1-117](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L1-L117)
- [DefaultConfigData.cs (Fast):1-72](file://src/SiliconLife.Fast/Config/DefaultConfigData.cs#L1-L72)
- [ConfigDataBase.cs:1-119](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L1-L119)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [SpeedyPack.cs:1-576](file://src/SiliconLife.Speedy/SpeedyPack.cs#L1-L576)

## Performance Considerations
- Plugin isolation via PluginLoadContext reduces contention and enables unloading; however, loading many plugins increases startup time. Consider lazy loading for optional plugins.
- Storage backends differ significantly in throughput and latency. Default uses filesystem; Fast uses SpeedyPack with WAL and write queues for durability and performance.
- ServiceLocator’s dictionary-based lookups are O(1) average-case; ensure minimal contention by avoiding frequent re-registration during runtime.
- Configuration persistence: Default uses file I/O; Fast uses SpeedyPack for lower-latency reads/writes and compaction for long-term health.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Plugin rejected due to security scan: Review forbidden namespaces/types/members and adjust dependencies or remove unsafe usages. Trusted assemblies are whitelisted to reduce false positives.
- Plugin fails to load: Verify the plugin directory layout and DLL naming; ensure only one IPlugin implementation exists per plugin.
- Storage initialization errors: Confirm storage factories are registered into ServiceLocator and that the chosen backend is compatible with the host configuration.
- Configuration load/save failures: Validate the discriminator and converter registration; ensure the concrete config type is registered before initialization.

**Section sources**
- [PluginLoader.cs:1-770](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L770)
- [ServiceLocator.cs:1-162](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L162)
- [ConfigDataBaseConverter.cs:1-78](file://src/SiliconLife.Core/Config/ConfigDataBaseConverter.cs#L1-L78)

## Conclusion
The Plugin System provides a secure, extensible foundation for the application. CoreHost coordinates lifecycle and service registration, PluginLoader enforces strict security and isolation, and the configuration/storage abstractions enable flexible implementations. By following the documented extension points, developers can add plugins, integrate new tooling, and swap storage backends while maintaining system stability and performance.
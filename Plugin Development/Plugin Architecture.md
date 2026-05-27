# Plugin Architecture

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [architecture.md](file://docs/en/architecture.md)
- [security.md](file://docs/en/security.md)
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [README.md](file://PluginDemo/08-ForbiddenNetwork/README.md)
- [README.md](file://PluginDemo/09-ForbiddenProcess/README.md)
- [README.md](file://PluginDemo/10-ForbiddenReflection/README.md)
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
This document explains the plugin architecture in Silicon Life Collective. It covers plugin-based extensibility, AssemblyLoadContext isolation, lifecycle phases (OnLoad, OnStart, OnStop, OnUnload), security scanning and permission enforcement, and the ServiceLocator pattern that enables plugins to contribute services to the host. It also includes architectural diagrams showing plugin–host interactions and data flow patterns.

## Project Structure
The plugin system is centered around a core interface that all plugins implement, a controlled type registry, and a service locator that exposes core services to plugins. Demos illustrate practical usage of the type registry and object factory, and security documentation explains the sandbox enforced by the loader.

```mermaid
graph TB
subgraph "Host Core"
SL["ServiceLocator"]
TL["ToolManager"]
PL["PluginLoader"]
end
subgraph "Plugin Space"
P1["IPlugin"]
TR["ITypeRegistry"]
OF["IObjectFactory"]
end
SL --> TR
SL --> OF
TL --> P1
PL --> P1
P1 --> TR
P1 --> OF
```

**Diagram sources**
- [architecture.md:661-716](file://docs/en/architecture.md#L661-L716)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)

**Section sources**
- [architecture.md:661-716](file://docs/en/architecture.md#L661-L716)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)

## Core Components
- IPlugin: Defines the plugin contract and lifecycle methods.
- ITypeRegistry: Controlled type discovery and registration, replacing unsafe reflection.
- IObjectFactory: Controlled instance creation, replacing Activator.CreateInstance.
- ServiceLocator: Central registry for core services and per-being permission managers.
- PluginLoader: Loads plugins in isolation and enforces security scanning.

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [architecture.md:682-701](file://docs/en/architecture.md#L682-L701)

## Architecture Overview
The host composes shared services via ServiceLocator and orchestrates plugins through PluginLoader. Plugins implement IPlugin and can contribute tools and services. The type registry and object factory provide safe, controlled access to types and instances.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant Plugin as "IPlugin"
participant Registry as "ITypeRegistry"
participant Factory as "IObjectFactory"
participant Services as "ServiceLocator"
Host->>Loader : Initialize and scan plugin directory
Loader->>Plugin : Instantiate plugin (isolated AssemblyLoadContext)
Loader->>Plugin : OnLoad()
Plugin->>Services : Get ITypeRegistry/IObjectFactory
Plugin->>Registry : Register types
Plugin->>Factory : Register factories
Loader->>Plugin : OnStart()
Plugin->>Registry : Discover types
Plugin->>Factory : Create instances
Host-->>Host : Runtime operation
Host->>Loader : Shutdown
Loader->>Plugin : OnStop()
Loader->>Plugin : OnUnload()
```

**Diagram sources**
- [architecture.md:682-701](file://docs/en/architecture.md#L682-L701)
- [IPlugin.cs:52-73](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L73)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [ServiceLocator.cs:86-118](file://src/SiliconLife.Core/ServiceLocator.cs#L86-L118)

## Detailed Component Analysis

### IPlugin Lifecycle
- OnLoad: One-time initialization when the plugin DLL is loaded. Use to validate configuration, register types, and prepare resources.
- OnStart: Called after the host has fully started and all plugins are loaded. Safe to interact with other plugins and shared services.
- OnStop: Graceful shutdown hook. Release resources, flush buffers, and save state.
- OnUnload: Final cleanup when the plugin is unloaded.

```mermaid
flowchart TD
Start(["Plugin Loaded"]) --> OnLoad["OnLoad()"]
OnLoad --> OnStart["OnStart()"]
OnStart --> Running["Running"]
Running --> OnStop["OnStop()"]
OnStop --> OnUnload["OnUnload()"]
OnUnload --> End(["Unloaded"])
```

**Diagram sources**
- [IPlugin.cs:52-73](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L73)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)

**Section sources**
- [IPlugin.cs:52-73](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L73)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)
- [Plugin.cs:35-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L35-L68)

### AssemblyLoadContext Isolation and Security
- Plugins are loaded in an isolated AssemblyLoadContext to prevent interference between plugins and enable resource release on unload.
- PluginLoader performs strict security scanning:
  - Forbidden namespace checks (e.g., System.IO, System.Net.Http, System.Net.WebSockets, System.Net.Sockets, Microsoft.CodeAnalysis)
  - Trusted assembly whitelist
  - Forbidden type/member checks
  - IL-level scanning to detect string-based reflection attempts

```mermaid
flowchart TD
Scan["PluginLoader Scanning"] --> NS["Forbidden Namespace Check"]
Scan --> WH["Trusted Assembly Whitelist"]
Scan --> FT["Forbidden Type Check"]
Scan --> FM["Forbidden Member Check"]
Scan --> IL["IL String Scanning"]
NS --> Reject{"Rejected?"}
WH --> Reject
FT --> Reject
FM --> Reject
IL --> Reject
Reject --> |Yes| Block["Block Plugin"]
Reject --> |No| Load["Load in Isolated ALContext"]
```

**Diagram sources**
- [security.md:320-351](file://docs/en/security.md#L320-L351)
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:241-255](file://PluginDemo/08-ForbiddenNetwork/README.md#L241-L255)
- [README.md:184-200](file://PluginDemo/09-ForbiddenProcess/README.md#L184-L200)

**Section sources**
- [security.md:320-351](file://docs/en/security.md#L320-L351)
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:241-255](file://PluginDemo/08-ForbiddenNetwork/README.md#L241-L255)
- [README.md:184-200](file://PluginDemo/09-ForbiddenProcess/README.md#L184-L200)

### ServiceLocator and Plugin Contributions
- ServiceLocator provides access to core services and per-being PermissionManager instances.
- Plugins can obtain ITypeRegistry and IObjectFactory from ServiceLocator during OnLoad to register types and factories.
- Plugins can also register additional tool assemblies for discovery by ToolManager.

```mermaid
classDiagram
class ServiceLocator {
+ChatSystem
+IMManager
+AuditLogger
+GlobalACL
+BeingFactory
+BeingManager
+DynamicBeingLoader
+TokenUsageAudit
+TokenUsageAuditManager
+TypeRegistry
+ObjectFactory
+Register(service)
+Get<T>()
+RegisterToolAssembly(assembly)
}
class IPlugin {
+Id
+GetName(language)
+Version
+GetDescription(language)
+GetAuthor(language)
+OnLoad()
+OnStart()
+OnStop()
+OnUnload()
}
class ITypeRegistry {
+RegisterType(type)
+RegisterTypes(types)
+RegisterFromAssembly(assembly, baseType)
+FindType(fullName)
+FindSubtypesOf(baseType)
+FindImplementationsOf(interfaceType)
}
class IObjectFactory {
+RegisterFactory(type, factory)
+RegisterFactory<T>(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args)
+CreateInstance<T>(args)
+IsRegistered(type)
}
IPlugin --> ITypeRegistry : "registers types"
IPlugin --> IObjectFactory : "registers factories"
ServiceLocator --> ITypeRegistry : "provides"
ServiceLocator --> IObjectFactory : "provides"
```

**Diagram sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [README.md:6-20](file://PluginDemo/02-TypeRegistryUsage/README.md#L6-L20)
- [README.md:5-20](file://PluginDemo/03-ObjectFactoryUsage/README.md#L5-L20)

### Type Registry Usage
- Plugins register types during OnLoad and later discover them in OnStart.
- This replaces unsafe reflection across AppDomain and confines type discovery to a controlled registry.

```mermaid
sequenceDiagram
participant Plugin as "TypeRegistryUsagePlugin"
participant SL as "ServiceLocator"
participant TR as "ITypeRegistry"
Plugin->>SL : GetService<ITypeRegistry>()
Plugin->>TR : RegisterType(GreetingTool)
Plugin->>TR : RegisterType(FarewellTool)
Plugin->>TR : RegisterType(StatusTool)
Plugin->>TR : FindSubtypesOf(DemoTool)
TR-->>Plugin : Enumerate tool types
```

**Diagram sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)

**Section sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [README.md:6-20](file://PluginDemo/02-TypeRegistryUsage/README.md#L6-L20)

### Object Factory Usage
- Plugins register factories during OnLoad and create instances in OnStart.
- This prevents arbitrary type instantiation and enforces a whitelist model.

```mermaid
sequenceDiagram
participant Plugin as "ObjectFactoryUsagePlugin"
participant SL as "ServiceLocator"
participant OF as "IObjectFactory"
Plugin->>SL : GetService<IObjectFactory>()
Plugin->>OF : RegisterAutoFactory(SimpleService)
Plugin->>OF : RegisterAutoFactory(ConfiguredService)
Plugin->>OF : CreateInstance(typeof(SimpleService))
Plugin->>OF : CreateInstance<ConfiguredService>("DemoPlugin")
```

**Diagram sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)

**Section sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [README.md:5-20](file://PluginDemo/03-ObjectFactoryUsage/README.md#L5-L20)

### Security Model and Permission Enforcement
- All I/O operations must go through executors, which enforce permission checks before execution.
- Each Silicon Being has its own private PermissionManager, and decisions follow a defined flow with frequency caching and user prompts.
- Plugin tools are subject to the same permission system and cannot bypass the permission verification chain.

```mermaid
flowchart TD
ToolCall["Tool Call"] --> Executor["Executor"]
Executor --> PM["Private PermissionManager"]
PM --> FC["Frequency Cache"]
FC --> |Match| Result1["Allowed/Denied"]
FC --> |No Match| CB["Permission Callback"]
CB --> |AskUser| User["User Prompt"]
User --> Result2["Allowed/Denied/AskUser"]
PM --> Branch{"IsCurator?"}
Branch --> |Yes| Handler["IPermissionAskHandler"]
Branch --> |No| ACL["Global ACL"]
Handler --> Result3["Allowed/Denied"]
ACL --> Result4["Allowed/Denied"]
```

**Diagram sources**
- [security.md:49-94](file://docs/en/security.md#L49-L94)
- [security.md:167-221](file://docs/en/security.md#L167-L221)
- [security.md:346-351](file://docs/en/security.md#L346-L351)

**Section sources**
- [security.md:49-94](file://docs/en/security.md#L49-L94)
- [security.md:167-221](file://docs/en/security.md#L167-L221)
- [security.md:346-351](file://docs/en/security.md#L346-L351)

## Dependency Analysis
- IPlugin depends on ServiceLocator for obtaining ITypeRegistry and IObjectFactory.
- ITypeRegistry and IObjectFactory are provided by ServiceLocator and consumed by plugins.
- ToolManager scans plugin assemblies for ITool implementations, integrating plugin tools into the tool call loop.

```mermaid
graph LR
SL["ServiceLocator"] --> TR["ITypeRegistry"]
SL --> OF["IObjectFactory"]
P["IPlugin"] --> TR
P --> OF
TM["ToolManager"] --> P
```

**Diagram sources**
- [ServiceLocator.cs:80-84](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L84)
- [architecture.md:702-709](file://docs/en/architecture.md#L702-L709)

**Section sources**
- [ServiceLocator.cs:80-84](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L84)
- [architecture.md:702-709](file://docs/en/architecture.md#L702-L709)

## Performance Considerations
- AssemblyLoadContext isolation prevents cross-plugin interference and enables clean resource release.
- Controlled type and instance creation minimize reflection overhead and avoid unsafe scans.
- Executors enforce thread isolation and per-request queuing to maintain system stability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Plugin rejected during load: Review forbidden namespace/type/member violations detected by PluginLoader.
- Type not found: Ensure types are registered in ITypeRegistry during OnLoad.
- Instance creation fails: Verify factories are registered via IObjectFactory and arguments match constructor signatures.
- Permission denied: Confirm tool permissions and Global ACL rules; consult audit logs.

**Section sources**
- [security.md:320-351](file://docs/en/security.md#L320-L351)
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:241-255](file://PluginDemo/08-ForbiddenNetwork/README.md#L241-L255)
- [README.md:184-200](file://PluginDemo/09-ForbiddenProcess/README.md#L184-L200)

## Conclusion
Silicon Life Collective’s plugin architecture balances extensibility with strong security. Through AssemblyLoadContext isolation, controlled type and instance creation, and a centralized ServiceLocator, plugins can safely contribute tools and services. The PluginLoader’s multi-layer security scanning and the host’s permission enforcement ensure that third-party code cannot bypass safeguards, protecting the host system from malicious plugins.
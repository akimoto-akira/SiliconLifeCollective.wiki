# Basic Plugin Examples

<cite>
**Referenced Files in This Document**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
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
This tutorial introduces basic plugin development using three foundational examples:
- 01-MinimalPlugin: Understand the IPlugin interface and lifecycle methods (OnLoad, OnStart, OnStop, OnUnload).
- 02-TypeRegistryUsage: Learn type registration patterns for cross-plugin communication via ITypeRegistry.
- 03-ObjectFactoryUsage: Create plugin-specific objects with dependency injection through IObjectFactory.

You will learn plugin metadata, localization support, initialization patterns, resource management, and best practices for structuring plugins safely within the host environment.

## Project Structure
The examples are organized as separate folders under PluginDemo, each containing a single Plugin.cs implementation and a README.md explaining concepts and flows.

```mermaid
graph TB
A["PluginDemo"] --> B["01-MinimalPlugin<br/>Plugin.cs + README.md"]
A --> C["02-TypeRegistryUsage<br/>Plugin.cs + README.md"]
A --> D["03-ObjectFactoryUsage<br/>Plugin.cs + README.md"]
E["SiliconLife.Core<br/>Interfaces"] --> F["IPlugin.cs"]
E --> G["ITypeRegistry.cs"]
E --> H["IObjectFactory.cs"]
E --> I["ServiceLocator.cs"]
```

**Diagram sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

**Section sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)

## Core Components
- IPlugin: The contract every plugin must implement, including metadata properties and lifecycle hooks.
- ITypeRegistry: A controlled registry to register and discover types across plugins without reflection scanning.
- IObjectFactory: A controlled factory to create instances only from registered factories, replacing unsafe direct instantiation.
- ServiceLocator: Provides access to core services like ITypeRegistry and IObjectFactory during plugin initialization.

Key responsibilities:
- Metadata and localization: Id, Version, GetName, GetDescription, GetAuthor accept Language to return localized strings.
- Lifecycle: OnLoad → OnStart → OnStop → OnUnload.
- Type discovery: Register types explicitly; query subtypes or implementations later.
- Object creation: Register factories; create instances with arguments matched by constructor parameter types.

**Section sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Architecture Overview
The host loads plugins into an isolated context and calls lifecycle methods. Plugins use ServiceLocator to obtain core services and perform safe operations.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "IPlugin"
participant SL as "ServiceLocator"
participant TR as "ITypeRegistry"
participant OF as "IObjectFactory"
Host->>Plugin : OnLoad()
Plugin->>SL : GetService<ITypeRegistry>()
SL-->>Plugin : ITypeRegistry
Plugin->>TR : RegisterType / RegisterFromAssembly(...)
Host->>Plugin : OnStart()
Plugin->>TR : FindSubtypesOf(...)
Plugin->>SL : GetService<IObjectFactory>()
SL-->>Plugin : IObjectFactory
Plugin->>OF : RegisterAutoFactory(...)
Plugin->>OF : CreateInstance(...)
Host->>Plugin : OnStop()
Host->>Plugin : OnUnload()
```

**Diagram sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Detailed Component Analysis

### Minimal Plugin (01-MinimalPlugin)
Purpose:
- Introduce IPlugin and its lifecycle.
- Demonstrate metadata and localization via Language.

Key points:
- Implement IPlugin with stable Id and semantic Version.
- Provide localized Name, Description, Author using Language.
- Lifecycle order: OnLoad → OnStart → OnStop → OnUnload.
- Use OnLoad for validation and registration; OnStart for interactions after all plugins are loaded; OnStop for graceful shutdown tasks; OnUnload for final cleanup.

Best practices:
- Keep OnLoad lightweight; defer heavy work to OnStart if it requires other plugins.
- Avoid long-running blocking operations in lifecycle methods.
- Store references to injected services in fields for reuse.

Security note:
- Plugins run in an isolated AssemblyLoadContext and are scanned for forbidden namespaces.

**Section sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)

### Type Registry Usage (02-TypeRegistryUsage)
Purpose:
- Show how to register custom types and discover them across plugins safely.

Implementation highlights:
- Define a base class DemoTool and concrete subtypes (GreetingTool, FarewellTool, StatusTool).
- In OnLoad, get ITypeRegistry from ServiceLocator and register types individually or via RegisterFromAssembly.
- In OnStart, query FindSubtypesOf(typeof(DemoTool)) to enumerate available tools.

Patterns:
- Explicit registration over reflection scanning.
- Use RegisterFromAssembly to reduce boilerplate when many subtypes share a base.

Common pitfalls:
- Do not use AppDomain.CurrentDomain.GetAssemblies() or Assembly.GetTypes().
- Ensure base type is abstract and non-generic for FindSubtypesOf to work reliably.

**Section sources**
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

#### Sequence Diagram: Type Registration and Discovery
```mermaid
sequenceDiagram
participant P as "TypeRegistryUsagePlugin"
participant SL as "ServiceLocator"
participant TR as "ITypeRegistry"
P->>SL : GetService<ITypeRegistry>()
SL-->>P : ITypeRegistry
P->>TR : RegisterType(GreetingTool)
P->>TR : RegisterType(FarewellTool)
P->>TR : RegisterType(StatusTool)
Note over P,TR : Alternative : RegisterFromAssembly(assembly, DemoTool)
P->>TR : FindSubtypesOf(DemoTool)
TR-->>P : IEnumerable<Type> {GreetingTool, FarewellTool, StatusTool}
```

**Diagram sources**
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

### Object Factory Usage (03-ObjectFactoryUsage)
Purpose:
- Demonstrate safe object creation via IObjectFactory with dependency injection by constructor parameters.

Implementation highlights:
- Define SimpleService (parameterless) and ConfiguredService (constructor with string name).
- In OnLoad, get IObjectFactory from ServiceLocator and call RegisterAutoFactory for each type.
- In OnStart, create instances using CreateInstance(Type, args) and CreateInstance<T>(args), passing constructor arguments.

How RegisterAutoFactory works:
- Analyzes constructors and matches parameters by type.
- Parameterless constructors require no arguments at creation time.
- Abstract/interface types are rejected.

Security rationale:
- Replaces Activator.CreateInstance to enforce a whitelist model. Only registered factories can be used.

**Section sources**
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

#### Flowchart: Auto Factory Creation Logic
```mermaid
flowchart TD
Start(["RegisterAutoFactory(type)"]) --> Inspect["Inspect constructors of type"]
Inspect --> HasParamless{"Has parameterless constructor?"}
HasParamless --> |Yes| GenNoArgs["Generate factory: args => new T()"]
HasParamless --> |No| MatchParams["Match constructor params by type"]
MatchParams --> GenWithArgs["Generate factory: args => new T((T1)args[0], ...)"]
GenNoArgs --> Done(["Registered"])
GenWithArgs --> Done
```

**Diagram sources**
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)

## Dependency Analysis
The examples depend on core interfaces and ServiceLocator. There are no circular dependencies among the examples themselves.

```mermaid
graph LR
P1["MinimalPlugin (IPlugin)"] --> CoreIF["IPlugin.cs"]
P2["TypeRegistryUsage (IPlugin)"] --> CoreIF
P2 --> TR["ITypeRegistry.cs"]
P3["ObjectFactoryUsage (IPlugin)"] --> CoreIF
P3 --> OF["IObjectFactory.cs"]
P2 --> SL["ServiceLocator.cs"]
P3 --> SL
```

**Diagram sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

**Section sources**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Performance Considerations
- Keep OnLoad minimal; avoid heavy I/O or network calls.
- Prefer batch registrations (e.g., RegisterFromAssembly) when registering many types.
- Cache results of expensive lookups (e.g., resolved types) if needed in OnStart.
- Avoid synchronous blocking in lifecycle methods; offload long-running work to background tasks started in OnStart.

## Troubleshooting Guide
Common issues and resolutions:
- Null service from ServiceLocator: Ensure the host has initialized and exposed the requested service before calling GetService.
- Type not found: Verify that types were registered in OnLoad and that you query the correct base type or interface.
- Instance creation fails: Confirm that the target type has a registered factory and that constructor argument types match the provided args.
- Localization returns unexpected values: Ensure the Language parameter corresponds to supported locales and that your implementation returns appropriate strings.

Operational tips:
- Log messages in OnStart for visibility during development.
- Validate configuration early in OnLoad and fail fast with clear errors.
- Release resources in OnStop and finalize cleanup in OnUnload.

**Section sources**
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)

## Conclusion
These three examples provide a solid foundation for building plugins:
- Implement IPlugin and respect lifecycle semantics.
- Use ITypeRegistry for explicit, secure type discovery.
- Use IObjectFactory for controlled instance creation with constructor-based dependency injection.
Follow best practices for metadata, localization, initialization, and resource management to build robust, maintainable plugins.
# Plugin Interfaces

<cite>
**Referenced Files in This Document**
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/22-CSSourceMode/Plugin.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [README.md](file://PluginDemo/10-ForbiddenReflection/README.md)
- [README.md](file://PluginDemo/11-ForbiddenPInvoke/README.md)
- [development-guide.md](file://docs/en/development-guide.md)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document provides detailed API documentation for plugin development interfaces, focusing on the IPlugin interface and its lifecycle methods (Initialize/OnLoad, Dispose/OnUnload), extension points, registration mechanisms, assembly loading, dependency injection integration, discovery patterns, version compatibility checks, security sandboxing, isolation, memory management, and troubleshooting. It consolidates information from the repository’s demo plugins and core services to guide developers in building secure, maintainable plugins.

## Project Structure
The plugin system is demonstrated through multiple examples under PluginDemo, each illustrating a specific aspect: minimal lifecycle, type registry usage, object factory usage, capability-based permissions, forbidden operations, CS source mode loading, and more. The host integrates with these plugins via a loader that enforces security scanning and isolation.

```mermaid
graph TB
subgraph "Host"
Loader["PluginLoader"]
SL["ServiceLocator"]
end
subgraph "Plugins"
P1["MinimalPlugin<br/>IPlugin"]
P2["TypeRegistryUsagePlugin<br/>IPlugin + ITypeRegistry"]
P3["ObjectFactoryUsagePlugin<br/>IPlugin + IObjectFactory"]
P4["CSSourceModePlugin<br/>IPlugin (CS source)"]
end
Loader --> P1
Loader --> P2
Loader --> P3
Loader --> P4
P2 --> SL
P3 --> SL
```

**Diagram sources**
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [Plugin.cs:39-79](file://PluginDemo/22-CSSourceMode/Plugin.cs#L39-L79)
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)

**Section sources**
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [Plugin.cs:39-79](file://PluginDemo/22-CSSourceMode/Plugin.cs#L39-L79)
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)

## Core Components
- IPlugin: The primary contract every plugin must implement. It exposes identity metadata and lifecycle hooks.
- ITypeRegistry: A controlled discovery mechanism replacing reflection-based scanning; plugins register types explicitly and discover them safely.
- IObjectFactory: A controlled instantiation mechanism replacing Activator.CreateInstance; plugins register factories and create instances through it.
- ServiceLocator: Provides access to runtime services such as ITypeRegistry and IObjectFactory.

Key responsibilities:
- IPlugin: Lifecycle management and metadata exposure.
- ITypeRegistry: Explicit type registration and safe lookup.
- IObjectFactory: Controlled instance creation with registered factories.
- ServiceLocator: Centralized service resolution for plugins.

**Section sources**
- [README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [README.md:1-32](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L32)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)

## Architecture Overview
The plugin architecture centers around a loader that discovers and loads plugins into an isolated context, enforces security scanning, and invokes lifecycle methods. Plugins interact with the host via ServiceLocator to obtain ITypeRegistry and IObjectFactory for safe discovery and instantiation.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant ALContext as "AssemblyLoadContext"
participant Plugin as "IPlugin"
participant SL as "ServiceLocator"
participant TR as "ITypeRegistry"
participant OF as "IObjectFactory"
Host->>Loader : Discover plugins
Loader->>ALContext : Load plugin assembly (isolated)
ALContext-->>Loader : Assembly loaded
Loader->>Plugin : Instantiate IPlugin
Loader->>Plugin : OnLoad()
Plugin->>SL : GetService<ITypeRegistry>()
SL-->>Plugin : ITypeRegistry
Plugin->>TR : RegisterType / RegisterFromAssembly
Loader->>Plugin : OnStart()
Plugin->>SL : GetService<IObjectFactory>()
SL-->>Plugin : IObjectFactory
Plugin->>OF : CreateInstance(...)
Host->>Loader : Shutdown
Loader->>Plugin : OnStop()
Loader->>Plugin : OnUnload()
```

**Diagram sources**
- [Plugin.cs:35-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L35-L69)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)

## Detailed Component Analysis

### IPlugin Interface and Lifecycle
IPlugin defines identity and lifecycle hooks. The host calls lifecycle methods in a strict order: OnLoad → OnStart → [running] → OnStop → OnUnload.

- Identity properties: Id, Version, GetName(Language), GetDescription(Language), GetAuthor(Language).
- Lifecycle methods:
  - OnLoad(): Validate configuration, register types, prepare resources.
  - OnStart(): Interact with other plugins and shared services after full startup.
  - OnStop(): Release resources, flush buffers, save state during graceful shutdown.
  - OnUnload(): Final cleanup when the plugin is being unloaded.

```mermaid
classDiagram
class IPlugin {
+string Id
+string Version
+GetName(language) string
+GetDescription(language) string
+GetAuthor(language) string
+OnLoad() void
+OnStart() void
+OnStop() void
+OnUnload() void
}
class MinimalPlugin {
+Id : string
+Version : string
+GetName(language) : string
+GetDescription(language) : string
+GetAuthor(language) : string
+OnLoad() : void
+OnStart() : void
+OnStop() : void
+OnUnload() : void
}
IPlugin <|.. MinimalPlugin
```

**Diagram sources**
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)

**Section sources**
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)

### Type Discovery with ITypeRegistry
ITypeRegistry replaces reflection-based scanning. Plugins register their exposed types during OnLoad and discover them later using FindSubtypesOf or FindImplementationsOf.

- Registration:
  - RegisterType(Type)
  - RegisterTypes(IEnumerable<Type>)
  - RegisterFromAssembly(Assembly, Type)
- Discovery:
  - FindType(string fullName)
  - FindSubtypesOf(Type baseType)
  - FindImplementationsOf(Type interfaceType)

```mermaid
flowchart TD
Start(["OnLoad"]) --> GetRegistry["Get ITypeRegistry from ServiceLocator"]
GetRegistry --> RegisterTypes["RegisterType / RegisterFromAssembly"]
RegisterTypes --> End(["Ready for discovery"])
Start2(["OnStart"]) --> Query["FindSubtypesOf / FindImplementationsOf"]
Query --> UseTypes["Use discovered types via IObjectFactory"]
UseTypes --> End2(["Done"])
```

**Diagram sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)

**Section sources**
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)

### Object Creation with IObjectFactory
IObjectFactory replaces Activator.CreateInstance. Plugins register factories during OnLoad and create instances via CreateInstance overloads.

- Registration:
  - RegisterFactory(Type, Func<object?[], object>)
  - RegisterFactory<T>(Func<object?[], T>)
  - RegisterAutoFactory(Type)
  - RegisterAutoFactoryFromAssembly(Assembly, Type)
- Creation:
  - CreateInstance(Type, params object?[])
  - CreateInstance<T>(params object?[])
  - IsRegistered(Type)

```mermaid
sequenceDiagram
participant Plugin as "IPlugin"
participant SL as "ServiceLocator"
participant OF as "IObjectFactory"
Plugin->>SL : GetService<IObjectFactory>()
SL-->>Plugin : IObjectFactory
Plugin->>OF : RegisterAutoFactory(typeof(SimpleService))
Plugin->>OF : RegisterAutoFactory(typeof(ConfiguredService))
Plugin->>OF : CreateInstance(typeof(SimpleService))
Plugin->>OF : CreateInstance<ConfiguredService>("DemoPlugin")
```

**Diagram sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [README.md:1-32](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L32)

**Section sources**
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [README.md:1-32](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L32)

### Plugin Registration and Assembly Loading
- DLL-based loading: Place compiled DLLs in the plugins directory; PluginLoader automatically loads them.
- CS source mode: If no DLL is found, PluginLoader compiles .cs files (whitelisted by cs.txt or all *.cs), scans for forbidden references, and loads the resulting assembly.

```mermaid
flowchart TD
A["PluginLoader scans plugin directory"] --> B{"DLL present?"}
B -- Yes --> C["Load assembly via AssemblyLoadContext"]
B -- No --> D["Enter CS source mode"]
D --> E["Collect .cs files (cs.txt whitelist or all *.cs)"]
E --> F["Compile via CompilationCore (restricted)"]
F --> G["Scan with ScanForbiddenReferences"]
G --> H{"Scan passes?"}
H -- Yes --> I["Load assembly from bytes and find IPlugin"]
H -- No --> J["Reject plugin with violations"]
C --> K["Instantiate IPlugin and call OnLoad/OnStart"]
I --> K
```

**Diagram sources**
- [Plugin.cs:19-79](file://PluginDemo/22-CSSourceMode/Plugin.cs#L19-L79)
- [development-guide.md:208-250](file://docs/en/development-guide.md#L208-L250)

**Section sources**
- [Plugin.cs:19-79](file://PluginDemo/22-CSSourceMode/Plugin.cs#L19-L79)
- [development-guide.md:208-250](file://docs/en/development-guide.md#L208-L250)

### Security Sandboxing and Forbidden Operations
Security is enforced at multiple layers:
- Namespace restrictions: Default blocks System.IO, System.Net.Http, etc., unless capabilities are declared.
- Reflection restrictions: Type.GetType, Activator.CreateInstance, Assembly.Load/LoadFile/LoadFrom are blocked.
- P/Invoke and unsafe code: Hard prohibitions with no safe alternative; cannot be exempted by capabilities.
- Multi-layer scanning: MemberRef, TypeRef, IL string scanning (#US heap), and rejection with detailed errors.

```mermaid
flowchart TD
Start(["Plugin assembly"]) --> Scan1["MemberRef scan"]
Scan1 --> Scan2["TypeRef scan"]
Scan2 --> Scan3["IL string scan (#US heap)"]
Scan3 --> Decision{"Violations found?"}
Decision -- Yes --> Reject["Reject plugin with error details"]
Decision -- No --> Allow["Allow loading"]
```

**Diagram sources**
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:1-182](file://PluginDemo/11-ForbiddenPInvoke/README.md#L1-L182)

**Section sources**
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:1-182](file://PluginDemo/11-ForbiddenPInvoke/README.md#L1-L182)
- [development-guide.md:208-250](file://docs/en/development-guide.md#L208-L250)

### Capability-Based Permissions
Plugins can declare required capabilities (Network, FileIO, Process, AI) via attributes to relax security scanning rules accordingly. Non-declarable capabilities (P/Invoke, Unsafe, Reflection Emit) remain always blocked.

- Example capabilities: Network, FileIO, Process, AI.
- Stacked capabilities: Multiple capabilities can be combined.
- Denied capabilities: Some capabilities are not allowed even if declared.

**Section sources**
- [development-guide.md:208-250](file://docs/en/development-guide.md#L208-L250)

### Practical Examples
- Implementing custom plugins: Follow the minimal example structure and implement IPlugin.
- Registering tools within plugins: Use ITypeRegistry to register tool types and IObjectFactory to create instances.
- Handling plugin-specific configuration: Perform validation and preparation in OnLoad.

**Section sources**
- [Plugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

## Dependency Analysis
Plugins depend on core services provided by ServiceLocator. The loader orchestrates assembly loading and lifecycle invocation.

```mermaid
graph TB
SL["ServiceLocator"] --> TR["ITypeRegistry"]
SL --> OF["IObjectFactory"]
P2["TypeRegistryUsagePlugin"] --> SL
P3["ObjectFactoryUsagePlugin"] --> SL
```

**Diagram sources**
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)

**Section sources**
- [ServiceLocator.cs:29-56](file://src/SiliconLife.Core/ServiceLocator.cs#L29-L56)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

## Performance Considerations
- Prefer explicit registration (ITypeRegistry/IObjectFactory) over reflection to reduce overhead and improve determinism.
- Avoid heavy work in OnLoad; defer expensive initialization to OnStart where possible.
- Reuse created instances via factories rather than recreating objects frequently.
- Be mindful of CS source mode compilation costs; prefer pre-compiled DLLs for production deployments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Reflection violations: Ensure you use ITypeRegistry.FindType and IObjectFactory.CreateInstance instead of Type.GetType or Activator.CreateInstance.
- Assembly loading failures: Verify dependencies are placed in the plugin directory and scanned by PluginLoader; avoid dynamic loading via Assembly.Load/LoadFile/LoadFrom.
- P/Invoke or unsafe code: These are hard prohibitions; refactor to use permitted APIs or trusted assemblies whitelisted by the loader.
- Capability misconfiguration: Declare only necessary capabilities; non-declarable ones cannot be enabled.

**Section sources**
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)
- [README.md:1-182](file://PluginDemo/11-ForbiddenPInvoke/README.md#L1-L182)
- [development-guide.md:208-250](file://docs/en/development-guide.md#L208-L250)

## Conclusion
The plugin system provides a robust, secure, and extensible framework centered on IPlugin, ITypeRegistry, and IObjectFactory. By adhering to the prescribed lifecycle, using controlled discovery and instantiation, and respecting security constraints, developers can build reliable plugins that integrate seamlessly with the host while maintaining isolation and safety.

[No sources needed since this section summarizes without analyzing specific files]
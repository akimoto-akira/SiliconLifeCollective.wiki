# Type Registry System

<cite>
**Referenced Files in This Document**
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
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
The Type Registry system provides a controlled, cross-plugin type sharing mechanism that replaces unrestricted reflection scanning. Plugins explicitly register their types during the plugin lifecycle and discover them through a central registry. This approach improves security, predictability, and performance by limiting type discovery to an opt-in surface.

Key goals:
- Enable safe cross-plugin type sharing without exposing AppDomain or arbitrary assembly scanning.
- Provide registration APIs for single types, multiple types, and whole assemblies filtered by base types.
- Offer robust lookup APIs including generic type name resolution and interface implementation discovery.
- Support namespace organization patterns and clear boundaries between registration and usage phases.

## Project Structure
This document focuses on the core Type Registry components and the demo that exercises them.

```mermaid
graph TB
subgraph "Core"
ITR["ITypeRegistry.cs"]
TR["TypeRegistry.cs"]
SL["ServiceLocator.cs"]
CH["CoreHost.cs"]
end
subgraph "Demo"
DEMO_PLUG["Plugin.cs (02-TypeRegistryUsage)"]
DEMO_README["README.md (02-TypeRegistryUsage)"]
end
CH --> SL
SL --> ITR
SL --> TR
DEMO_PLUG --> SL
DEMO_PLUG --> ITR
DEMO_README -.-> DEMO_PLUG
```

**Diagram sources**
- [ITypeRegistry.cs:1-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L1-L69)
- [TypeRegistry.cs:1-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L1-L133)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:110-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L110-L192)
- [Plugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [README.md:1-80](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L80)

**Section sources**
- [ITypeRegistry.cs:1-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L1-L69)
- [TypeRegistry.cs:1-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L1-L133)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [CoreHost.cs:110-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L110-L192)
- [Plugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [README.md:1-80](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L80)

## Core Components
- ITypeRegistry: The public contract for registering and discovering types across plugins. It exposes methods for single-type registration, bulk registration, assembly-wide registration filtered by a base type, and lookups by full name, base type subtypes, and interface implementations.
- TypeRegistry: A thread-safe implementation backed by a dictionary keyed by full names and a list of all registered types. It supports generic type name resolution and filters out abstract/interface types from discovery queries.
- ServiceLocator: Central service container that exposes a typed accessor for ITypeRegistry.
- CoreHost: Initializes and registers the default TypeRegistry into the ServiceLocator before loading plugins.
- Demo Plugin (02-TypeRegistryUsage): Demonstrates OnLoad registration and OnStart discovery using FindSubtypesOf.

Practical highlights:
- Registration occurs in OnLoad; discovery occurs in OnStart after all plugins are loaded.
- RegisterFromAssembly scans a specific assembly and registers only non-abstract subtypes of a given base type.
- FindType supports generic type name strings like “MyType`1[SomeArg]”.

**Section sources**
- [ITypeRegistry.cs:1-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L1-L69)
- [TypeRegistry.cs:1-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L1-L133)
- [ServiceLocator.cs:70-85](file://src/SiliconLife.Core/ServiceLocator.cs#L70-L85)
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)
- [README.md:1-80](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L80)

## Architecture Overview
The Type Registry is initialized early by the host and then used by plugins to share types safely.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant TR as "TypeRegistry"
participant P as "Plugin (OnLoad)"
participant Q as "Plugin (OnStart)"
Host->>SL : Register<ITypeRegistry>(new TypeRegistry())
Note over SL,TR : Default registry available to all plugins
P->>SL : GetService<ITypeRegistry>()
SL-->>P : ITypeRegistry instance
P->>TR : RegisterType / RegisterTypes / RegisterFromAssembly(...)
Host->>Q : NotifyAllStarted()
Q->>SL : GetService<ITypeRegistry>()
SL-->>Q : ITypeRegistry instance
Q->>TR : FindSubtypesOf / FindImplementationsOf / FindType(...)
```

**Diagram sources**
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)
- [ServiceLocator.cs:80-85](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L85)
- [TypeRegistry.cs:28-64](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L28-L64)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

## Detailed Component Analysis

### ITypeRegistry API
Responsibilities:
- Registration:
  - RegisterType(Type): Add a single type.
  - RegisterTypes(IEnumerable<Type>): Batch add multiple types.
  - RegisterFromAssembly(Assembly, Type): Scan an assembly and register all non-abstract subtypes of the specified base type.
- Discovery:
  - FindType(string): Resolve a type by its full name; supports generic type name syntax.
  - FindSubtypesOf(Type): Enumerate all non-abstract subtypes of a base type.
  - FindImplementationsOf(Type): Enumerate all non-abstract types implementing an interface.

Design notes:
- All discovery methods exclude abstract and interface types.
- FindType supports generic type name resolution by parsing backtick arity and bracketed arguments.

**Section sources**
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)

### TypeRegistry Implementation
Data structures:
- Dictionary<string, Type> keyed by full name for O(1) lookups.
- List<Type> for iteration-based discovery.
- Object lock for thread safety.

Registration behavior:
- RegisterType adds to both collections if FullName is not null.
- RegisterFromAssembly iterates assembly.GetTypes(), filters out abstract/interface types, and checks assignability against the provided base type.

Lookup behavior:
- FindType first tries exact match, then parses generic names and constructs via MakeGenericType with recursively resolved arguments.
- FindSubtypesOf and FindImplementationsOf filter _allTypes by predicate.

Thread safety:
- All mutations and reads are protected by a lock.

Logging:
- Debug logs registrations; warnings logged when generic construction fails.

Complexity:
- RegisterType: O(1).
- RegisterFromAssembly: O(N) where N is number of types in the assembly.
- FindType: O(1) average for exact; O(G + K) for generics where G is arity parsing and K is recursive argument resolution.
- FindSubtypesOf/FindImplementationsOf: O(M) where M is total registered types.

**Section sources**
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)

### ServiceLocator Integration
- Exposes a typed property for ITypeRegistry.
- Provides Get<T>() and Register<T>() for services.

Initialization:
- CoreHost ensures a default TypeRegistry is registered unless already present.

**Section sources**
- [ServiceLocator.cs:80-85](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L85)
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)

### Demo: TypeRegistryUsage
What it demonstrates:
- In OnLoad, retrieves ITypeRegistry and registers concrete types derived from a custom base class.
- In OnStart, discovers all subtypes of the base class and enumerates them.
- Shows alternative RegisterFromAssembly usage to auto-register all subtypes from the current assembly.

Lifecycle alignment:
- Registration in OnLoad ensures types are available before other plugins start.
- Discovery in OnStart runs after all plugins have been loaded.

Security note:
- The demo emphasizes that plugins must not use direct reflection to enumerate assemblies; they should rely on ITypeRegistry.

**Section sources**
- [Plugin.cs:18-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L18-L107)
- [README.md:1-80](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L80)

#### Class Diagram (Demo Types)
```mermaid
classDiagram
class DemoTool {
+string Name
+string Execute()
}
class GreetingTool {
+string Name
+string Execute()
}
class FarewellTool {
+string Name
+string Execute()
}
class StatusTool {
+string Name
+string Execute()
}
class TypeRegistryUsagePlugin {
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
GreetingTool --|> DemoTool
FarewellTool --|> DemoTool
StatusTool --|> DemoTool
TypeRegistryUsagePlugin ..> DemoTool : "discovers subtypes"
```

**Diagram sources**
- [Plugin.cs:18-45](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L18-L45)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)

#### Sequence Diagram (Demo Flow)
```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant TR as "TypeRegistry"
participant Plug as "TypeRegistryUsagePlugin"
Host->>SL : Register<ITypeRegistry>(new TypeRegistry())
Plug->>SL : GetService<ITypeRegistry>()
SL-->>Plug : ITypeRegistry
Plug->>TR : RegisterType(typeof(GreetingTool))
Plug->>TR : RegisterType(typeof(FarewellTool))
Plug->>TR : RegisterType(typeof(StatusTool))
Host->>Plug : OnStart()
Plug->>TR : FindSubtypesOf(typeof(DemoTool))
TR-->>Plug : IEnumerable<Type>
Plug->>Plug : Iterate and log found types
```

**Diagram sources**
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)
- [ServiceLocator.cs:80-85](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L85)
- [TypeRegistry.cs:28-64](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L28-L64)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

#### Flowchart (Generic Type Resolution)
```mermaid
flowchart TD
Start(["FindType(fullName)"]) --> CheckEmpty["Is fullName empty?"]
CheckEmpty --> |Yes| ReturnNull["Return null"]
CheckEmpty --> |No| TryExact["Try exact key lookup"]
TryExact --> Found{"Found?"}
Found --> |Yes| ReturnExact["Return exact type"]
Found --> |No| ParseBacktick["Parse '`' for arity"]
ParseBacktick --> HasBracket{"Has '[' ?"}
HasBracket --> |No| ReturnNull
HasBracket --> |Yes| ExtractDef["Extract generic definition name"]
ExtractDef --> LookupDef["Lookup generic def in registry"]
LookupDef --> DefFound{"Def found?"}
DefFound --> |No| ReturnNull
DefFound --> |Yes| ParseArgs["Parse type arguments recursively"]
ParseArgs --> ArgsOK{"All args resolved?"}
ArgsOK --> |No| WarnFail["Warn and return null"]
ArgsOK --> |Yes| MakeGeneric["MakeGenericType(args)"]
MakeGeneric --> Success["Return constructed generic type"]
```

**Diagram sources**
- [TypeRegistry.cs:66-114](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L66-L114)

## Dependency Analysis
High-level dependencies:
- CoreHost depends on ServiceLocator to register ITypeRegistry.
- Plugins depend on ServiceLocator to obtain ITypeRegistry.
- TypeRegistry depends on logging infrastructure for diagnostics.

```mermaid
graph LR
CH["CoreHost.cs"] --> SL["ServiceLocator.cs"]
SL --> ITR["ITypeRegistry.cs"]
SL --> TR["TypeRegistry.cs"]
DEMO["Plugin.cs (02-TypeRegistryUsage)"] --> SL
DEMO --> ITR
```

**Diagram sources**
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)
- [ServiceLocator.cs:80-85](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L85)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-42](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L42)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

**Section sources**
- [CoreHost.cs:114-122](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L114-L122)
- [ServiceLocator.cs:80-85](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L85)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-42](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L42)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

## Performance Considerations
- Prefer RegisterFromAssembly when registering many related types to reduce boilerplate and ensure consistent filtering.
- Keep the set of registered types minimal and scoped to actual needs to minimize enumeration cost in discovery calls.
- Avoid repeated discovery loops in hot paths; cache results if appropriate at the plugin level.
- Generic type resolution involves parsing and recursion; prefer stable, compile-time known types when possible.

## Troubleshooting Guide
Common issues and resolutions:
- Type not found by FindType:
  - Ensure the type was registered in OnLoad before any OnStart discovery.
  - Verify the full name matches exactly, including namespace and assembly-qualified parts if needed.
  - For generic types, confirm the arity and each argument type are registered.
- Empty results from FindSubtypesOf or FindImplementationsOf:
  - Confirm the base type or interface is itself registered or accessible to the plugin.
  - Ensure implementations are non-abstract and were registered.
- Duplicate registrations:
  - RegisterType overwrites entries by full name; be mindful of collisions across plugins.
- Thread-safety concerns:
  - All registry operations are synchronized; avoid holding long-running locks around registry calls.

Operational tips:
- Use RegisterFromAssembly to simplify bulk registration and keep consistency.
- Log registration counts and discovered type names during development to validate setup.

**Section sources**
- [TypeRegistry.cs:28-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L28-L133)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

## Conclusion
The Type Registry system offers a secure, efficient, and developer-friendly way to share types across plugins. By centralizing registration and providing targeted discovery APIs, it eliminates unsafe reflection while enabling powerful extensibility patterns such as base-type and interface-based discovery. The demo illustrates best practices for registration timing, discovery, and safe usage.

## Appendices

### Practical Examples from the Demo
- Registration in OnLoad:
  - Retrieve ITypeRegistry from ServiceLocator.
  - Register individual types or use RegisterFromAssembly to scan the current assembly for subtypes of a base type.
- Discovery in OnStart:
  - Use FindSubtypesOf to enumerate all registered subtypes of a base type.
  - Use FindImplementationsOf to find all registered implementations of an interface.
  - Use FindType to resolve a type by full name, including generic forms.

For step-by-step guidance and diagrams, see the demo documentation.

**Section sources**
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)
- [README.md:32-63](file://PluginDemo/02-TypeRegistryUsage/README.md#L32-L63)
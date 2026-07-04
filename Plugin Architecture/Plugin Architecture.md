# Plugin Architecture

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/02-TypeRegistryUsage/README.md)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
- [README.md](file://PluginDemo/10-ForbiddenReflection/README.md)
- [Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [security.md](file://docs/es-ES/security.md)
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
This document explains the plugin architecture system with a focus on:
- IPlugin interface implementation and lifecycle management
- Assembly loading and isolation mechanisms
- TypeRegistry for cross-plugin type sharing
- ObjectFactory for controlled, plugin-specific object creation
- Security model, dependency management, distribution strategies
- Versioning, compatibility checks, and error handling patterns
- Concrete examples from PluginDemo projects

The goal is to provide both high-level understanding and code-level details so that developers can build secure, maintainable plugins.

## Project Structure
At the core of the plugin system are three key components:
- IPlugin: The contract every plugin must implement
- TypeRegistry: A controlled registry for discovering types across plugins
- ObjectFactory: A whitelist-based factory for creating plugin objects safely

These components live under src/SiliconLife.Core/Plugins and are used by demo plugins under PluginDemo.

```mermaid
graph TB
subgraph "Core"
IPlugin["IPlugin<br/>Contract"]
TypeRegistry["TypeRegistry<br/>Cross-plugin type registry"]
ObjectFactory["ObjectFactory<br/>Controlled instantiation"]
end
subgraph "Plugin Demos"
Minimal["MinimalPlugin<br/>Lifecycle basics"]
TypeRegDemo["TypeRegistryUsage<br/>Register + discover types"]
ObjFactoryDemo["ObjectFactoryUsage<br/>Register factories + create instances"]
ForbiddenRef["ForbiddenReflection<br/>Security violations & safe alternatives"]
end
IPlugin --> Minimal
IPlugin --> TypeRegDemo
IPlugin --> ObjFactoryDemo
IPlugin --> ForbiddenRef
TypeRegDemo --> TypeRegistry
ObjFactoryDemo --> ObjectFactory
ForbiddenRef --> TypeRegistry
ForbiddenRef --> ObjectFactory
```

**Diagram sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [TypeRegistry.cs:1-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L1-L133)
- [ObjectFactory.cs:1-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L1-L151)
- [README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)
- [README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)

**Section sources**
- [IPlugin.cs:1-75](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L1-L75)
- [TypeRegistry.cs:1-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L1-L133)
- [ObjectFactory.cs:1-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L1-L151)
- [README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)
- [README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)

## Core Components
- IPlugin defines the plugin contract including identity, metadata, and lifecycle hooks (OnLoad, OnStart, OnStop, OnUnload).
- TypeRegistry provides a thread-safe, controlled mechanism for registering and discovering types without exposing AppDomain scanning.
- ObjectFactory enforces a whitelist model for object creation, replacing unsafe Activator.CreateInstance usage.

Key responsibilities:
- Lifecycle orchestration via IPlugin methods
- Controlled type discovery via TypeRegistry
- Safe instance creation via ObjectFactory

**Section sources**
- [IPlugin.cs:16-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L16-L74)
- [TypeRegistry.cs:16-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L16-L133)
- [ObjectFactory.cs:16-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L16-L151)

## Architecture Overview
The plugin system follows a strict separation between host and plugin code:
- Plugins implement IPlugin and register types/factories during OnLoad.
- Host loads plugins into isolated contexts and scans them for forbidden references.
- Plugins use TypeRegistry and ObjectFactory for safe cross-plugin interactions.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant ALContext as "AssemblyLoadContext"
participant Plugin as "IPlugin"
participant Reg as "TypeRegistry"
participant Factory as "ObjectFactory"
Host->>Loader : Load plugin assembly
Loader->>ALContext : Create isolated context
ALContext-->>Loader : Loaded assembly
Loader->>Plugin : Construct IPlugin
Loader->>Plugin : OnLoad()
Plugin->>Reg : RegisterType / RegisterFromAssembly
Plugin->>Factory : RegisterAutoFactory / RegisterFactory
Loader->>Plugin : OnStart()
Plugin->>Reg : FindSubtypesOf / FindImplementationsOf
Plugin->>Factory : CreateInstance<T>()
Host->>Plugin : OnStop()
Host->>Plugin : OnUnload()
```

**Diagram sources**
- [IPlugin.cs:52-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L74)
- [TypeRegistry.cs:28-64](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L28-L64)
- [ObjectFactory.cs:28-113](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L28-L113)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)

## Detailed Component Analysis

### IPlugin Interface and Lifecycle Management
- Identity and metadata: Id, Version, GetName, GetDescription, GetAuthor
- Lifecycle order: OnLoad → OnStart → [running] → OnStop → OnUnload
- Typical uses:
  - OnLoad: validate configuration, register types and factories
  - OnStart: interact with other plugins, start background tasks
  - OnStop: release resources, flush buffers, save state
  - OnUnload: final cleanup

```mermaid
flowchart TD
Start([Plugin Loaded]) --> OnLoad["OnLoad()<br/>Validate config, register types/factories"]
OnLoad --> OnStart["OnStart()<br/>Interact with other plugins, start tasks"]
OnStart --> Running["Running"]
Running --> OnStop["OnStop()<br/>Release resources, flush buffers"]
OnStop --> OnUnload["OnUnload()<br/>Final cleanup"]
OnUnload --> End([Unloaded])
```

**Diagram sources**
- [IPlugin.cs:52-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L74)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)

**Section sources**
- [IPlugin.cs:16-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L16-L74)
- [README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [Plugin.cs:1-35](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L35)

### TypeRegistry for Cross-Plugin Type Sharing
- Purpose: Replace unsafe reflection scanning with explicit registration and controlled lookup.
- Registration APIs:
  - RegisterType(Type)
  - RegisterTypes(IEnumerable<Type>)
  - RegisterFromAssembly(Assembly, baseType)
- Lookup APIs:
  - FindType(string fullName) — supports generic type name resolution
  - FindSubtypesOf(Type baseType)
  - FindImplementationsOf(Type interfaceType)

```mermaid
classDiagram
class TypeRegistry {
- Dictionary~string, Type~ _typesByName
- Type[] _allTypes
- object _lock
- ILogger _logger
+ RegisterType(type) void
+ RegisterTypes(types) void
+ RegisterFromAssembly(assembly, baseType) void
+ FindType(fullName) Type?
+ FindSubtypesOf(baseType) IEnumerable~Type~
+ FindImplementationsOf(interfaceType) IEnumerable~Type~
}
```

**Diagram sources**
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)

**Section sources**
- [TypeRegistry.cs:16-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L16-L133)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)

### ObjectFactory for Plugin-Specific Object Creation
- Purpose: Enforce a whitelist model for instantiation; replace Activator.CreateInstance.
- Registration APIs:
  - RegisterFactory(Type, Func<object?[], object>)
  - RegisterFactory<T>(Func<object?[], T>)
  - RegisterAutoFactory(Type)
  - RegisterAutoFactoryFromAssembly(Assembly, baseType)
- Creation APIs:
  - CreateInstance(Type, params object?[] args)
  - CreateInstance<T>(params object?[] args)
  - IsRegistered(Type)

```mermaid
classDiagram
class ObjectFactory {
- Dictionary~Type, Func~object?[], object~~ _factories
- object _lock
- ILogger _logger
+ RegisterFactory(type, factory) void
+ RegisterFactory~T~(factory) void
+ RegisterAutoFactory(type) void
+ RegisterAutoFactoryFromAssembly(assembly, baseType) void
+ CreateInstance(type, args) object?
+ CreateInstance~T~(args) T?
+ IsRegistered(type) bool
}
```

**Diagram sources**
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

**Section sources**
- [ObjectFactory.cs:16-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L16-L151)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)

### Plugin Demo Examples

#### Minimal Plugin
- Demonstrates basic IPlugin implementation with hardcoded metadata and empty lifecycle methods.
- Use this as a starting point to understand lifecycle timing and structure.

**Section sources**
- [README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [Plugin.cs:1-35](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L35)

#### Type Registry Usage
- Shows how to register custom types in OnLoad and discover them in OnStart using FindSubtypesOf or FindImplementationsOf.
- Emphasizes that only explicitly registered types are visible to the runtime.

**Section sources**
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)

#### Object Factory Usage
- Demonstrates registering factories in OnLoad and creating instances in OnStart via CreateInstance<T>.
- Highlights why Activator.CreateInstance is replaced by a controlled factory pattern.

**Section sources**
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)

#### Advanced Patterns and Security Violations
- Demonstrates forbidden reflection patterns and their replacements using TypeRegistry and ObjectFactory.
- Explains multi-layer defense: MemberRef scanning, TypeRef scanning, IL string scanning, and rejection with detailed errors.

**Section sources**
- [README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)
- [Plugin.cs:145-166](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L145-L166)
- [Plugin.cs:207-230](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L207-L230)

## Dependency Analysis
- IPlugin depends on Language for localization (metadata retrieval).
- TypeRegistry depends on logging via LogManager.Instance.GetLogger<TypeRegistry>().
- ObjectFactory depends on logging via LogManager.Instance.GetLogger<ObjectFactory>().
- Demos depend on IPlugin and may use TypeRegistry and ObjectFactory for advanced functionality.

```mermaid
graph LR
IPlugin["IPlugin"] --> Language["Language"]
TypeRegistry["TypeRegistry"] --> Logger["LogManager.Instance"]
ObjectFactory["ObjectFactory"] --> Logger
Minimal["MinimalPlugin"] --> IPlugin
TypeRegDemo["TypeRegistryUsage"] --> TypeRegistry
ObjFactoryDemo["ObjectFactoryUsage"] --> ObjectFactory
ForbiddenRef["ForbiddenReflection"] --> TypeRegistry
ForbiddenRef --> ObjectFactory
```

**Diagram sources**
- [IPlugin.cs:16-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L16-L74)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [README.md:1-56](file://PluginDemo/01-MinimalPlugin/README.md#L1-L56)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)
- [README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)

**Section sources**
- [IPlugin.cs:16-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L16-L74)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

## Performance Considerations
- TypeRegistry:
  - Registration is O(1) per type for dictionary insertion; overall O(n) for bulk registration.
  - Lookup by full name is O(1); generic type resolution involves parsing and MakeGenericType which adds overhead proportional to type parameter count.
  - Subtype/implementation queries iterate over all registered types; consider caching results if frequently queried.
- ObjectFactory:
  - Registration is O(1) per factory.
  - Auto-factory generation inspects constructors once; subsequent invocations use delegates for fast instantiation.
  - CreateInstance performs dictionary lookup and delegate invocation; exceptions are logged and return null.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No factory registered for type:
  - Ensure RegisterFactory or RegisterAutoFactory is called in OnLoad before CreateInstance.
  - Check logs for warnings indicating missing registrations.
- Abstract/interface auto-registration rejected:
  - RegisterAutoFactory ignores abstract/interface types; register concrete implementations instead.
- Type not found in registry:
  - Verify RegisterType/RegisterFromAssembly was called in OnLoad.
  - For generic types, ensure base definition and arguments are registered and names match expected format.
- Security violations during load:
  - Forbidden reflection patterns (e.g., Assembly.Load, Activator.CreateInstance) cause rejection.
  - Use TypeRegistry and ObjectFactory as documented.

**Section sources**
- [ObjectFactory.cs:42-99](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L42-L99)
- [ObjectFactory.cs:115-136](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L115-L136)
- [TypeRegistry.cs:52-64](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L52-L64)
- [TypeRegistry.cs:66-114](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L66-L114)
- [README.md:158-179](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L179)

## Conclusion
The plugin architecture emphasizes safety and control:
- IPlugin standardizes lifecycle and metadata.
- TypeRegistry centralizes type discovery while preventing unsafe reflection.
- ObjectFactory enforces a whitelist model for instantiation.
- Demos illustrate minimal setup, type registry usage, factory patterns, and security best practices.
Adopt these patterns to build robust, secure, and extensible plugins.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Assembly Loading and Isolation Mechanisms
- Plugins are loaded into an isolated AssemblyLoadContext to prevent interference between plugins and host.
- Security scanning occurs at load time:
  - Capability declarations allow certain restricted namespaces when explicitly granted.
  - Always-blocked capabilities include P/Invoke, Unsafe code, Reflection Emit, and compiler APIs.
  - Trusted assembly list permits specific libraries.
  - Prohibited type/member scanning rejects unsafe plugins early.

```mermaid
flowchart TD
Start([Load Plugin]) --> Scan["Scan for forbidden types/members"]
Scan --> Capabilities{"Capabilities declared?"}
Capabilities --> |Yes| AllowList["Check against allowed capabilities"]
Capabilities --> |No| DefaultPolicy["Apply default policy"]
AllowList --> Reject{"Any violations?"}
DefaultPolicy --> Reject
Reject --> |Yes| Deny["Reject plugin with error details"]
Reject --> |No| Isolate["Load into isolated AssemblyLoadContext"]
Isolate --> Ready([Plugin ready])
Deny --> End([Abort])
Ready --> End
```

**Diagram sources**
- [security.md:322-351](file://docs/es-ES/security.md#L322-L351)

**Section sources**
- [security.md:322-351](file://docs/es-ES/security.md#L322-L351)

### Dependency Management and Distribution Strategies
- Dependencies should be placed within the plugin directory and scanned by the loader.
- Prefer static references known at compile-time; avoid dynamic loading at runtime.
- Use TypeRegistry.RegisterFromAssembly to expose your own types safely.
- Distribute plugins as self-contained assemblies with clear versioning and metadata.

**Section sources**
- [README.md:130-142](file://PluginDemo/10-ForbiddenReflection/README.md#L130-L142)
- [README.md:1-30](file://PluginDemo/02-TypeRegistryUsage/README.md#L1-L30)

### Versioning and Compatibility Checks
- Provide stable Id and semantic Version in IPlugin.
- Hosts can compare versions to enforce compatibility policies.
- Avoid breaking changes to public interfaces exposed via TypeRegistry and ObjectFactory.

**Section sources**
- [IPlugin.cs:23-50](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L23-L50)
- [README.md:24-33](file://PluginDemo/01-MinimalPlugin/README.md#L24-L33)
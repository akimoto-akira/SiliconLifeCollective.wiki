# Object Factory Pattern

<cite>
**Referenced Files in This Document**
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [README.md](file://PluginDemo/03-ObjectFactoryUsage/README.md)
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
This document explains the ObjectFactory pattern used to control object creation in a plugin architecture. It focuses on:
- Implementing custom object factories and registering them
- Creating instances through factory methods with parameter injection
- Managing instance lifecycle and scoping strategies
- Advanced scenarios such as async factory methods, composition, and error handling
- Concrete examples from PluginDemo/03-ObjectFactoryUsage

The pattern replaces arbitrary instantiation (e.g., Activator.CreateInstance) with a controlled registration model, improving security and predictability.

## Project Structure
At the core are the interface and implementation for the factory, plus a demo plugin that shows how to register and use factories.

```mermaid
graph TB
subgraph "Core"
IF["IObjectFactory.cs"]
IMPL["ObjectFactory.cs"]
SL["ServiceLocator.cs"]
end
subgraph "Demo"
DEMO_PLUG["Plugin.cs<br/>03-ObjectFactoryUsage"]
DEMO_README["README.md<br/>03-ObjectFactoryUsage"]
end
DEMO_PLUG --> IF
DEMO_PLUG --> SL
SL --> IF
IF --> IMPL
```

**Diagram sources**
- [IObjectFactory.cs:1-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L1-L86)
- [ObjectFactory.cs:1-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L1-L151)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)

**Section sources**
- [IObjectFactory.cs:1-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L1-L86)
- [ObjectFactory.cs:1-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L1-L151)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)

## Core Components
- IObjectFactory: Defines the contract for registering factory delegates and creating instances safely.
- ObjectFactory: Thread-safe implementation that stores registered factories and performs constructor matching for auto-factories.
- ServiceLocator: Provides access to IObjectFactory during plugin initialization.
- Demo plugin: Demonstrates registration and usage patterns.

Key responsibilities:
- Registration: RegisterFactory, RegisterAutoFactory, RegisterAutoFactoryFromAssembly
- Creation: CreateInstance (non-generic and generic)
- Inspection: IsRegistered

**Section sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)

## Architecture Overview
The factory is obtained via ServiceLocator during plugin OnLoad, then used to create instances in OnStart. Auto-registration inspects constructors and generates delegates; explicit registration allows full control over construction logic.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "ObjectFactoryUsagePlugin"
participant Locator as "ServiceLocator"
participant Factory as "IObjectFactory"
participant Impl as "ObjectFactory"
Host->>Plugin : OnLoad()
Plugin->>Locator : GetService<IObjectFactory>()
Locator-->>Plugin : IObjectFactory
Plugin->>Factory : RegisterAutoFactory(typeof(SimpleService))
Plugin->>Factory : RegisterAutoFactory(typeof(ConfiguredService))
Host->>Plugin : OnStart()
Plugin->>Factory : CreateInstance(typeof(SimpleService))
Factory->>Impl : CreateInstance(Type, args)
Impl-->>Factory : instance or null
Factory-->>Plugin : instance or null
Plugin->>Factory : CreateInstance<ConfiguredService>("DemoPlugin")
Factory->>Impl : CreateInstance(Type, args)
Impl-->>Factory : instance or null
Factory-->>Plugin : instance or null
```

**Diagram sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:115-141](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L115-L141)

## Detailed Component Analysis

### Interface: IObjectFactory
Defines the public API for controlled object creation.

- Registration
  - RegisterFactory(Type, Func<object?[], object>)
  - RegisterFactory<T>(Func<object?[], T>)
  - RegisterAutoFactory(Type)
  - RegisterAutoFactoryFromAssembly(Assembly, Type)
- Creation
  - CreateInstance(Type, params object?[])
  - CreateInstance<T>(params object?[])
- Inspection
  - IsRegistered(Type)

Notes:
- All creation goes through registered delegates only.
- Auto-factory supports parameterless constructors and type-based parameter matching.

**Section sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)

### Implementation: ObjectFactory
Thread-safe dictionary-backed registry of delegates.

Highlights:
- Registration uses a lock to protect concurrent updates.
- Auto-factory generation:
  - Rejects abstract/interface types
  - Chooses parameterless constructor when no arguments provided
  - Matches constructor parameters by assignability against provided arguments
  - Falls back to parameterless if exact match not found
- Creation:
  - Looks up delegate by type
  - Catches exceptions and logs errors, returning null on failure
- Logging:
  - Uses ILogger for debug/warn/error messages

Complexity:
- Registration: O(1) average insert into dictionary
- Auto-factory scan: O(C) where C is number of constructors
- Creation: O(1) lookup + O(P) parameter matching where P is number of parameters

**Section sources**
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

### Usage Example: PluginDemo/03-ObjectFactoryUsage
Demonstrates typical flow:
- In OnLoad: obtain IObjectFactory from ServiceLocator and register types using RegisterAutoFactory
- In OnStart: create instances using CreateInstance and CreateInstance<T>

```mermaid
flowchart TD
Start(["OnLoad"]) --> GetFactory["Get IObjectFactory from ServiceLocator"]
GetFactory --> RegSimple["RegisterAutoFactory(typeof(SimpleService))"]
RegSimple --> RegConfig["RegisterAutoFactory(typeof(ConfiguredService))"]
RegConfig --> EndLoad(["End OnLoad"])
Start2(["OnStart"]) --> CreateSimple["CreateInstance(typeof(SimpleService))"]
CreateSimple --> UseSimple["Use created instance"]
UseSimple --> CreateConfig["CreateInstance<ConfiguredService>(\"DemoPlugin\")"]
CreateConfig --> UseConfig["Use created instance"]
UseConfig --> EndStart(["End OnStart"])
```

**Diagram sources**
- [Plugin.cs:71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [README.md:68-83](file://PluginDemo/03-ObjectFactoryUsage/README.md#L68-L83)

**Section sources**
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)
- [README.md:1-98](file://PluginDemo/03-ObjectFactoryUsage/README.md#L1-L98)

### Custom Factory Delegates
When you need complex construction logic, register a custom delegate:
- RegisterFactory(Type, Func<object?[], object>)
- RegisterFactory<T>(Func<object?[], T>)

Use cases:
- Validation and normalization of constructor arguments
- Resolving dependencies from other services
- Applying configuration or context at creation time

Example pattern (conceptual):
- Register a factory that validates inputs and composes multiple dependencies before constructing the target type.

**Section sources**
- [IObjectFactory.cs:27-42](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L27-L42)
- [ObjectFactory.cs:28-40](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L28-L40)

### Parameter Injection and Dependency Resolution
- Auto-factory matches constructor parameters by type assignability against provided arguments.
- For precise control, provide explicit arguments when calling CreateInstance<T>(params).
- For dependency resolution, prefer composing dependencies inside a custom factory delegate rather than relying on reflection.

Best practices:
- Keep constructor signatures stable and minimal
- Prefer interfaces for dependencies to enable testability
- Validate and convert arguments in the factory delegate

**Section sources**
- [ObjectFactory.cs:42-99](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L42-L99)
- [Plugin.cs:85-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L85-L100)

### Instance Lifecycle Management and Scoping
Current behavior:
- Each CreateInstance call invokes the registered delegate, producing a new instance unless your delegate caches it.
- The factory itself does not implement built-in caching or scoping.

Recommended strategies:
- Singleton per process: cache the instance in a static field or a shared service container within your plugin.
- Per-plugin scope: store instances in a field of the plugin class.
- Per-request scope: cache in a request-scoped holder (e.g., per HTTP request or per workflow invocation).
- Per-beeing scope: associate instances with a being identifier and store in a map keyed by that identifier.

Lifecycle hooks:
- Initialize resources in the factory or immediately after creation
- Dispose or release resources in plugin OnStop or dedicated cleanup routines

**Section sources**
- [ObjectFactory.cs:115-141](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L115-L141)
- [Plugin.cs:102-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L102-L110)

### Error Handling in Object Creation
- If no factory is registered for a type, CreateInstance returns null and logs a warning.
- If the factory throws an exception, it is caught, logged, and null is returned.

Guidance:
- Always check for null results from CreateInstance
- Provide meaningful validation in custom factories to fail fast with clear messages
- Log contextual information (type names, argument summaries) without leaking sensitive data

**Section sources**
- [ObjectFactory.cs:115-141](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L115-L141)

### Advanced Scenarios

#### Async Factory Methods
- The current interface exposes synchronous delegates. To support asynchronous creation:
  - Wrap async work in a synchronous facade that blocks (use cautiously)
  - Or extend the interface with async variants and update the implementation accordingly
- Ensure thread-safety and avoid long-running blocking calls in hot paths.

[No sources needed since this section provides general guidance]

#### Factory Composition
- Compose multiple factories to build complex objects:
  - Register small, focused factories for components
  - A higher-level factory composes these components into a final object
- This improves modularity and testability.

[No sources needed since this section provides general guidance]

#### Assembly-Wide Registration
- Use RegisterAutoFactoryFromAssembly to register all non-abstract subtypes of a base type in an assembly.
- Useful for plugin discovery and bulk registration.

**Section sources**
- [IObjectFactory.cs:54-60](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L54-L60)
- [ObjectFactory.cs:101-113](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L101-L113)

## Dependency Analysis
The demo plugin depends on IObjectFactory and obtains it via ServiceLocator. The implementation depends on logging infrastructure.

```mermaid
classDiagram
class IObjectFactory {
+RegisterFactory(type, factory)
+RegisterFactory~T~(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args)
+CreateInstance~T~(args)
+IsRegistered(type) bool
}
class ObjectFactory {
-_factories : Dictionary<Type, Func<object?[], object>>
-_lock : object
-_logger : ILogger
+RegisterFactory(...)
+RegisterAutoFactory(...)
+RegisterAutoFactoryFromAssembly(...)
+CreateInstance(...)
+IsRegistered(...)
}
class ServiceLocator {
+ObjectFactory : IObjectFactory
+Get<T>()
}
class ObjectFactoryUsagePlugin {
+OnLoad()
+OnStart()
+OnStop()
+OnUnload()
}
ObjectFactory ..|> IObjectFactory
ObjectFactoryUsagePlugin --> IObjectFactory : "uses"
ServiceLocator --> IObjectFactory : "provides"
```

**Diagram sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)

**Section sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [ServiceLocator.cs:80-120](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L120)
- [Plugin.cs:49-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L111)

## Performance Considerations
- Registration cost:
  - RegisterAutoFactory scans constructors once; keep constructor counts reasonable.
- Creation cost:
  - Lookup is O(1); parameter matching is O(P).
  - Avoid heavy work in factory delegates; precompute where possible.
- Threading:
  - Registration is protected by a lock; prefer batch registration during OnLoad.
- Caching:
  - Implement application-level caching for expensive-to-create objects.
- Logging:
  - Excessive logging can impact performance; use appropriate log levels.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Null result from CreateInstance:
  - No factory registered for the requested type; ensure registration occurs in OnLoad.
  - Factory threw an exception; review logs for error details.
- Constructor mismatch:
  - Arguments do not match constructor parameter types; adjust arguments or provide a custom factory.
- Abstract/interface types:
  - Auto-registration rejects abstract/interface types; register concrete implementations instead.
- Missing dependencies:
  - Resolve dependencies inside a custom factory delegate or pass them explicitly.

Operational checks:
- Verify IsRegistered before creation in critical paths.
- Inspect logs for warnings/errors around registration and creation.

**Section sources**
- [ObjectFactory.cs:42-99](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L42-L99)
- [ObjectFactory.cs:115-141](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L115-L141)

## Conclusion
The ObjectFactory pattern centralizes and secures object creation in the plugin system. By registering factories during OnLoad and creating instances through CreateInstance, plugins gain predictable, auditable, and maintainable construction flows. Combine auto-factories for simple cases with custom delegates for complex scenarios, and apply scoping and caching strategies tailored to your runtime needs.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- Registration
  - RegisterFactory(Type, Func<object?[], object>)
  - RegisterFactory<T>(Func<object?[], T>)
  - RegisterAutoFactory(Type)
  - RegisterAutoFactoryFromAssembly(Assembly, Type)
- Creation
  - CreateInstance(Type, params object?[])
  - CreateInstance<T>(params object?[])
- Inspection
  - IsRegistered(Type)

**Section sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
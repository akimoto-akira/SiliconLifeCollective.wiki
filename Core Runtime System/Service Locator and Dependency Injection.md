# Service Locator and Dependency Injection

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Plugin.cs (TypeRegistryUsage)](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs (ObjectFactoryUsage)](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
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
This document explains the Service Locator implementation and its integration with the controlled Type Registry and Object Factory for cross-plugin type sharing and safe object creation. It covers service registration patterns, type resolution, singleton management, lifetime considerations, thread safety, and best practices for custom implementations. The design emphasizes a secure plugin model where plugins explicitly register types and factories rather than using unrestricted reflection or activation APIs.

## Project Structure
The Service Locator is part of the core runtime and exposes typed accessors for key services. Plugins use it to obtain ITypeRegistry and IObjectFactory during their lifecycle. The Type Registry and Object Factory are implemented as thread-safe, lock-guarded containers that replace unsafe reflection and arbitrary instantiation.

```mermaid
graph TB
SL["ServiceLocator<br/>singleton registry"] --> TR["ITypeRegistry / TypeRegistry<br/>controlled type lookup"]
SL --> OF["IObjectFactory / ObjectFactory<br/>controlled instance creation"]
P1["Plugin: TypeRegistryUsage<br/>OnLoad registers types"] --> TR
P2["Plugin: ObjectFactoryUsage<br/>OnLoad registers factories"] --> OF
TR --> |FindSubtypesOf / FindImplementationsOf| P1
OF --> |CreateInstance<T>| P2
```

**Diagram sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [Plugin.cs (TypeRegistryUsage):52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs (ObjectFactoryUsage):49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [Plugin.cs (TypeRegistryUsage):52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs (ObjectFactoryUsage):49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

## Core Components
- ServiceLocator: A thread-safe singleton providing a central registry for core services and per-being PermissionManager instances. It offers typed convenience properties for common services and generic Get<T>/Register<T> methods. It also tracks additional tool assemblies for discovery by ToolManager.
- ITypeRegistry / TypeRegistry: A controlled type registry replacing unrestricted reflection scanning. Plugins register types explicitly; the runtime discovers subtypes and interface implementations only from registered types. Supports generic type name resolution.
- IObjectFactory / ObjectFactory: A controlled factory replacing Activator.CreateInstance. Plugins register explicit factory delegates (or auto-register via constructor analysis). Only registered factories can create instances.

Key responsibilities:
- Registration: Register<T>(T), RegisterType(Type), RegisterAutoFactory(Type)
- Resolution: Get<T>(), FindType(string), FindSubtypesOf(Type), FindImplementationsOf(Type), CreateInstance(Type/T)
- Lifecycle helpers: Clear(), UnregisterPermissionManager(Guid), RegisterToolAssembly(Assembly)

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

## Architecture Overview
The Service Locator acts as the composition root for core services and provides access to the Type Registry and Object Factory. Plugins use these facilities during OnLoad to register types and factories, and during OnStart to discover and instantiate them safely.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "IPlugin"
participant SL as "ServiceLocator"
participant TR as "TypeRegistry"
participant OF as "ObjectFactory"
Host->>Plugin : OnLoad()
Plugin->>SL : GetService<ITypeRegistry>()
SL-->>Plugin : ITypeRegistry
Plugin->>TR : RegisterType(...) / RegisterFromAssembly(...)
Plugin->>SL : GetService<IObjectFactory>()
SL-->>Plugin : IObjectFactory
Plugin->>OF : RegisterAutoFactory(...)
Host->>Plugin : OnStart()
Plugin->>TR : FindSubtypesOf(...)
Plugin->>OF : CreateInstance<T>(...)
OF-->>Plugin : Instance
```

**Diagram sources**
- [ServiceLocator.cs:80-87](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L87)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [Plugin.cs (TypeRegistryUsage):69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [Plugin.cs (ObjectFactoryUsage):71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)

## Detailed Component Analysis

### ServiceLocator
Responsibilities:
- Singleton access via Instance
- Generic registration and retrieval: Register<T>, Get<T>
- Typed convenience properties for core services (e.g., ChatSystem, IMManager, GlobalAcl, BeingFactory, Storage factories, TypeRegistry, ObjectFactory)
- Per-being PermissionManager mapping: Register/Get/Unregister
- Additional tool assembly tracking for ToolManager discovery
- Clearing all state on shutdown

Thread safety:
- All mutable state is guarded by a single lock object.
- Logging occurs outside locks to avoid deadlocks.

Lifetime:
- Singleton managed by Lazy initialization.
- Clear() resets internal dictionaries and lists.

Common usage patterns:
- Register concrete instances early (host startup).
- Retrieve services via Get<T> or typed properties.
- Use RegisterToolAssembly to extend tool discovery beyond core assemblies.

```mermaid
classDiagram
class ServiceLocator {
+static Instance : ServiceLocator
+ChatSystem : ChatSystem?
+IMManager : IMManager?
+AuditLogger : AuditLogger?
+GlobalAcl : GlobalACL?
+BeingFactory : ISiliconBeingFactory?
+BeingManager : SiliconBeingManager?
+DynamicBeingLoader : DynamicBeingLoader?
+TokenUsageAudit : ITokenUsageAudit?
+TokenUsageAuditManager : TokenUsageAuditManager?
+TimeStorageFactory : Func<string, ITimeStorage>?
+StorageFactory : Func<string, IStorage>?
+WorkNoteStorageFactory : Func<string, IWorkNoteStorage>?
+BeingPathResolver : Func<Guid, string>?
+WebViewFactory : Func<SiliconBeingBase, object>?
+ProjectManager : IProjectManager?
+TypeRegistry : ITypeRegistry?
+ObjectFactory : IObjectFactory?
+Register<T>(service) void
+Get<T>() T?
+RegisterPermissionManager(beingId, manager) void
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId) void
+RegisterToolAssembly(assembly) void
+ToolAssemblies : IReadOnlyList<Assembly>
+Clear() void
}
```

**Diagram sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)

### TypeRegistry and ITypeRegistry
Purpose:
- Replace unrestricted reflection scanning with an explicit allowlist of types.
- Provide controlled discovery of subtypes and interface implementations.
- Support generic type name resolution for dynamic scenarios.

Registration:
- RegisterType(Type): add a single type
- RegisterTypes(IEnumerable<Type>): batch registration
- RegisterFromAssembly(Assembly, baseType): scan and register non-abstract subtypes of baseType

Resolution:
- FindType(string): exact match or generic definition with arguments resolved recursively
- FindSubtypesOf(Type): non-abstract subtypes of baseType
- FindImplementationsOf(Type): non-abstract implementers of interfaceType

Thread safety:
- Internal dictionary and list protected by a lock.
- Enumeration returns a snapshot to avoid concurrent modification issues.

```mermaid
classDiagram
class ITypeRegistry {
<<interface>>
+RegisterType(type) void
+RegisterTypes(types) void
+RegisterFromAssembly(assembly, baseType) void
+FindType(fullName) Type?
+FindSubtypesOf(baseType) IEnumerable~Type~
+FindImplementationsOf(interfaceType) IEnumerable~Type~
}
class TypeRegistry {
-_typesByName : Dictionary~string, Type~
-_allTypes : Type[]
-_lock : object
+RegisterType(type) void
+RegisterTypes(types) void
+RegisterFromAssembly(assembly, baseType) void
+FindType(fullName) Type?
+FindSubtypesOf(baseType) IEnumerable~Type~
+FindImplementationsOf(interfaceType) IEnumerable~Type~
}
ITypeRegistry <|.. TypeRegistry
```

**Diagram sources**
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

**Section sources**
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

### ObjectFactory and IObjectFactory
Purpose:
- Replace Activator.CreateInstance with a controlled factory model.
- Enforce explicit registration of creation logic per type.
- Provide auto-registration convenience based on constructor analysis.

Registration:
- RegisterFactory(Type, delegate) / RegisterFactory<T>(delegate)
- RegisterAutoFactory(Type): analyze constructors and generate a matching delegate
- RegisterAutoFactoryFromAssembly(Assembly, baseType): auto-register all non-abstract subtypes of baseType

Creation:
- CreateInstance(Type, args) / CreateInstance<T>(args)
- IsRegistered(Type): check if a factory exists

Auto-factory behavior:
- If no arguments provided, prefer parameterless constructor; otherwise fall back to first available constructor or Activator fallback.
- With arguments, match by length and assignability; nulls allowed for reference types and nullable value types.

Thread safety:
- Factories dictionary protected by a lock.
- Creation path acquires lock only for lookup; invocation happens outside lock.

```mermaid
classDiagram
class IObjectFactory {
<<interface>>
+RegisterFactory(type, factory) void
+RegisterFactory<T>(factory) void
+RegisterAutoFactory(type) void
+RegisterAutoFactoryFromAssembly(assembly, baseType) void
+CreateInstance(type, args) object?
+CreateInstance<T>(args) T?
+IsRegistered(type) bool
}
class ObjectFactory {
-_factories : Dictionary~Type, Func<object?[], object>~
-_lock : object
+RegisterFactory(type, factory) void
+RegisterFactory<T>(factory) void
+RegisterAutoFactory(type) void
+RegisterAutoFactoryFromAssembly(assembly, baseType) void
+CreateInstance(type, args) object?
+CreateInstance<T>(args) T?
+IsRegistered(type) bool
}
IObjectFactory <|.. ObjectFactory
```

**Diagram sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

**Section sources**
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

### Plugin Integration Examples

#### Type Discovery via TypeRegistry
- In OnLoad, retrieve ITypeRegistry from ServiceLocator and register concrete types or scan an assembly for subtypes of a base type.
- In OnStart, query discovered types via FindSubtypesOf or FindImplementationsOf.

```mermaid
sequenceDiagram
participant P as "TypeRegistryUsagePlugin"
participant SL as "ServiceLocator"
participant TR as "TypeRegistry"
P->>SL : GetService<ITypeRegistry>()
SL-->>P : ITypeRegistry
P->>TR : RegisterType(GreetingTool)
P->>TR : RegisterType(FarewellTool)
P->>TR : RegisterType(StatusTool)
P->>TR : FindSubtypesOf(DemoTool)
TR-->>P : IEnumerable<Type>
```

**Diagram sources**
- [Plugin.cs (TypeRegistryUsage):69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [ServiceLocator.cs:80-87](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L87)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

**Section sources**
- [Plugin.cs (TypeRegistryUsage):52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [ServiceLocator.cs:80-87](file://src/SiliconLife.Core/ServiceLocator.cs#L80-L87)
- [ITypeRegistry.cs:24-68](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L68)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

#### Safe Object Creation via ObjectFactory
- In OnLoad, retrieve IObjectFactory from ServiceLocator and register factories (auto or manual).
- In OnStart, create instances using CreateInstance or CreateInstance<T>.

```mermaid
sequenceDiagram
participant P as "ObjectFactoryUsagePlugin"
participant SL as "ServiceLocator"
participant OF as "ObjectFactory"
P->>SL : GetService<IObjectFactory>()
SL-->>P : IObjectFactory
P->>OF : RegisterAutoFactory(SimpleService)
P->>OF : RegisterAutoFactory(ConfiguredService)
P->>OF : CreateInstance(typeof(SimpleService))
OF-->>P : SimpleService
P->>OF : CreateInstance<ConfiguredService>("DemoPlugin")
OF-->>P : ConfiguredService
```

**Diagram sources**
- [Plugin.cs (ObjectFactoryUsage):71-100](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L71-L100)
- [ServiceLocator.cs:83-87](file://src/SiliconLife.Core/ServiceLocator.cs#L83-L87)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

**Section sources**
- [Plugin.cs (ObjectFactoryUsage):49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [ServiceLocator.cs:83-87](file://src/SiliconLife.Core/ServiceLocator.cs#L83-L87)
- [IObjectFactory.cs:25-85](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L85)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

### Lifetime Management and Singletons
- ServiceLocator.Instance is a singleton created lazily. Services retrieved via Get<T> are returned as-is; there is no built-in per-request scoping.
- For shared state across the process, register a single instance once (e.g., during host startup).
- For per-being state, use RegisterPermissionManager/GetPermissionManager to associate managers with being IDs.
- To reset state (e.g., during tests or host restart), call Clear().

Best practices:
- Prefer registering interfaces to concrete types for flexibility.
- Keep registrations idempotent; overwrites are possible with Register<T>.
- Avoid long-lived references to transient objects; consider factories for short-lived dependencies.

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)

## Dependency Analysis
High-level relationships:
- ServiceLocator depends on core services and exposes ITypeRegistry and IObjectFactory.
- Plugins depend on ServiceLocator to obtain registries/factories.
- TypeRegistry and ObjectFactory are independent, thread-safe containers used by plugins.

```mermaid
graph LR
SL["ServiceLocator"] --> TR["TypeRegistry"]
SL --> OF["ObjectFactory"]
P_TR["TypeRegistryUsagePlugin"] --> SL
P_OF["ObjectFactoryUsagePlugin"] --> SL
P_TR --> TR
P_OF --> OF
```

**Diagram sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [Plugin.cs (TypeRegistryUsage):52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs (ObjectFactoryUsage):49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

**Section sources**
- [ServiceLocator.cs:22-205](file://src/SiliconLife.Core/ServiceLocator.cs#L22-L205)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [Plugin.cs (TypeRegistryUsage):52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs (ObjectFactoryUsage):49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

## Performance Considerations
- Registration cost:
  - TypeRegistry.RegisterFromAssembly scans an assembly and filters types; do this once in OnLoad.
  - ObjectFactory.RegisterAutoFactory inspects constructors; batch via RegisterAutoFactoryFromAssembly when appropriate.
- Lookup cost:
  - ServiceLocator.Get<T> uses a dictionary lookup under a lock; O(1) average.
  - TypeRegistry.FindSubtypesOf and FindImplementationsOf filter _allTypes under a lock; cache results if queried frequently.
  - TypeRegistry.FindType supports generic name parsing; precompute and cache known generic names at startup if used often.
- Concurrency:
  - All public methods are thread-safe via locking. Minimize lock contention by batching registrations and avoiding frequent hot-path lookups inside tight loops.
- Memory:
  - ServiceLocator holds references to all registered services; ensure they are not unnecessarily large or long-lived.
  - TypeRegistry stores all registered types; keep the registry scoped to what is needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Service not found:
  - Ensure Register<T> was called before Get<T>.
  - Verify the exact type used for registration matches the requested type.
- Type not discovered:
  - Confirm types were registered via RegisterType or RegisterFromAssembly in OnLoad.
  - Check that baseType/interfaceType constraints match the registered types.
- Object creation fails:
  - Ensure a factory is registered for the requested type (manual or auto).
  - For auto-factory, verify constructor signatures and argument types align with CreateInstance calls.
- Thread-safety concerns:
  - Do not mutate registries after startup unless necessary; use Clear() only during shutdown or test teardown.
- Cleanup:
  - Call ServiceLocator.Clear() during host shutdown to release references and prevent leaks.

**Section sources**
- [ServiceLocator.cs:94-118](file://src/SiliconLife.Core/ServiceLocator.cs#L94-L118)
- [TypeRegistry.cs:28-131](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L28-L131)
- [ObjectFactory.cs:28-149](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L28-L149)

## Conclusion
The Service Locator provides a simple, thread-safe, singleton-based registry for core services, while ITypeRegistry and IObjectFactory enforce a secure, explicit model for type discovery and object creation. Plugins should register types and factories during OnLoad and resolve/create them during OnStart. This approach improves security, maintainability, and predictability across a dynamic plugin ecosystem.

[No sources needed since this section summarizes without analyzing specific files]
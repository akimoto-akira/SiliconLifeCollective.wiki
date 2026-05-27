# Plugin Development

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [MinimalPlugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [TypeRegistryUsage.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [ObjectFactoryUsage.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [SafeSystemIO.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [ForbiddenReflection.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [security.md](file://docs/en/security.md)
- [development-guide.md](file://docs/en/development-guide.md)
- [permission-system.md](file://docs/en/permission-system.md)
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
This document explains how to develop plugins for Silicon Life Collective. It covers the IPlugin interface, secure plugin loading and scanning, AssemblyLoadContext isolation, plugin lifecycle, and integration with the core system. It also documents TypeRegistry and ObjectFactory usage patterns, security constraints, permission requirements, deployment, testing, and debugging strategies.

## Project Structure
The plugin system lives in the core assembly and is demonstrated by multiple examples under PluginDemo. The core pieces are:
- IPlugin: the plugin contract
- PluginLoader: loads plugins in isolated contexts, enforces security rules, and orchestrates lifecycle
- TypeRegistry: safe type registration and lookup
- ObjectFactory: safe instance creation via registered factories

```mermaid
graph TB
subgraph "Core"
IPlugin["IPlugin.cs"]
Loader["PluginLoader.cs"]
TypeReg["TypeRegistry.cs"]
ObjFactory["ObjectFactory.cs"]
end
subgraph "Examples"
Min["01-MinimalPlugin/Plugin.cs"]
TRU["02-TypeRegistryUsage/Plugin.cs"]
OFU["03-ObjectFactoryUsage/Plugin.cs"]
IO["04-SafeSystemIO/Plugin.cs"]
FR["10-ForbiddenReflection/Plugin.cs"]
end
Loader --> IPlugin
TRU --> TypeReg
OFU --> ObjFactory
Min --> IPlugin
IO --> IPlugin
FR --> IPlugin
```

**Diagram sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [MinimalPlugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)
- [TypeRegistryUsage.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [ObjectFactoryUsage.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [SafeSystemIO.cs:31-117](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L31-L117)
- [ForbiddenReflection.cs:52-186](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L52-L186)

**Section sources**
- [IPlugin.cs:16-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L16-L74)
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)
- [TypeRegistry.cs:16-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L16-L132)
- [ObjectFactory.cs:16-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L16-L150)

## Core Components
- IPlugin defines the plugin contract: identity, localization hooks, and lifecycle callbacks.
- PluginLoader manages plugin discovery, isolation, security scanning, and lifecycle notifications.
- TypeRegistry enables plugins to register and discover types safely without exposing AppDomain.
- ObjectFactory enables plugins to register factory delegates and create instances safely.

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

## Architecture Overview
The plugin system isolates each plugin in its own AssemblyLoadContext and scans it for forbidden namespaces, types, members, and unsafe markers. After approval, the loader instantiates the plugin and invokes lifecycle methods.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant Context as "AssemblyLoadContext"
participant Plugin as "IPlugin"
Host->>Loader : LoadAll()
Loader->>Loader : Enumerate plugin directories
Loader->>Loader : ScanForbiddenReferences(dll)
alt Allowed
Loader->>Context : Create collectible context
Loader->>Context : LoadFromAssemblyPath(dll)
Context-->>Loader : Assembly
Loader->>Loader : Find IPlugin impl
Loader->>Plugin : Activator.CreateInstance()
Loader->>Plugin : OnLoad()
Loader-->>Host : LoadedPlugin
else Rejected
Loader-->>Host : Log violations
end
```

**Diagram sources**
- [PluginLoader.cs:35-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L35-L117)

**Section sources**
- [PluginLoader.cs:35-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L35-L117)

## Detailed Component Analysis

### IPlugin Lifecycle and Implementation Patterns
- Identity and metadata: Id, Version, GetName, GetDescription, GetAuthor.
- Lifecycle: OnLoad (validation, registration), OnStart (interactions), OnStop (graceful shutdown), OnUnload (final cleanup).
- Example: MinimalPlugin demonstrates the simplest valid implementation with documented call order.

```mermaid
flowchart TD
Start(["OnLoad"]) --> Validate["Validate config<br/>Register tools/types"]
Validate --> Ready["Ready for OnStart"]
Ready --> StartEvt["OnStart"]
StartEvt --> Interact["Interact with other plugins/services"]
Interact --> StopEvt["OnStop"]
StopEvt --> Cleanup["Release resources"]
Cleanup --> UnloadEvt["OnUnload"]
UnloadEvt --> End(["Done"])
```

**Diagram sources**
- [IPlugin.cs:52-73](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L52-L73)
- [MinimalPlugin.cs:35-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L35-L68)

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [MinimalPlugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)

### Secure Plugin Loading and AssemblyLoadContext Isolation
- Discovery: PluginLoader scans a plugin directory for a DLL whose name matches the folder name (or any DLL).
- Isolation: Each plugin is loaded into a collectible AssemblyLoadContext to support unloading.
- Security scanning: Multi-layer detection of forbidden namespaces, types, members, unsafe markers, and IL strings.
- Capability declarations: Plugins can declare capabilities to relax certain scan rules; loader reads attributes from metadata.

```mermaid
classDiagram
class PluginLoader {
+LoadAll()
+NotifyAllStarted()
+NotifyAllStopping()
+UnloadAll()
-ScanForbiddenReferences(...)
-CollectTrustedTypeRefs(...)
}
class PluginLoadContext {
+LoadFromAssemblyPath(path)
+Unload()
}
class IPlugin {
+Id
+Version
+GetName(language)
+GetDescription(language)
+GetAuthor(language)
+OnLoad()
+OnStart()
+OnStop()
+OnUnload()
}
PluginLoader --> PluginLoadContext : "creates collectible"
PluginLoader --> IPlugin : "instantiates"
```

**Diagram sources**
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)

**Section sources**
- [PluginLoader.cs:51-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L51-L117)

### TypeRegistry Usage Patterns
- Registration: Register individual types or discover subtypes from an assembly.
- Lookup: Find types by full name (including generics), subtypes of a base, or implementations of an interface.
- Thread-safety: Internal locking ensures safe concurrent access.

```mermaid
classDiagram
class ITypeRegistry {
+RegisterType(type)
+RegisterTypes(types)
+RegisterFromAssembly(assembly, baseType)
+FindType(fullName) Type?
+FindSubtypesOf(baseType) IEnumerable~Type~
+FindImplementationsOf(interfaceType) IEnumerable~Type~
}
class TypeRegistry {
-Dictionary~string,Type~ typesByName
-Type[] allTypes
-object lock
+RegisterType(...)
+RegisterFromAssembly(...)
+FindType(...)
+FindSubtypesOf(...)
+FindImplementationsOf(...)
}
ITypeRegistry <|.. TypeRegistry
```

**Diagram sources**
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

**Section sources**
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [TypeRegistryUsage.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)

### ObjectFactory Usage Patterns
- Factory registration: Register custom factories or auto-generate factories from constructors.
- Instance creation: Create instances via registered factories (non-generic and generic overloads).
- Safety: Prevents arbitrary instantiation via Activator.CreateInstance.

```mermaid
classDiagram
class IObjectFactory {
+RegisterFactory(type, factory)
+RegisterFactory~T~(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args) object?
+CreateInstance~T~(args) T?
+IsRegistered(type) bool
}
class ObjectFactory {
-Dictionary~Type,Func~ factories
-object lock
+RegisterFactory(...)
+RegisterAutoFactory(...)
+RegisterAutoFactoryFromAssembly(...)
+CreateInstance(...)
+CreateInstance~T~(...)
+IsRegistered(...)
}
IObjectFactory <|.. ObjectFactory
```

**Diagram sources**
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

**Section sources**
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)
- [ObjectFactoryUsage.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

### Security Constraints, Permissions, and Safe Execution Practices
- Forbidden namespaces and types: File I/O, networking, compilation/emission, process control, P/Invoke, unsafe code markers.
- Forbidden members: Reflection-based dynamic loading (Type.GetType, Activator.CreateInstance, Assembly.Load*), Environment.Exit/FailFast, expression compilation.
- System.IO whitelist: Certain in-memory types (e.g., MemoryStream, BinaryReader/Writer, GZipStream) are allowed; file operations require PermissionedStreamFactory.
- Safe patterns: Use ITypeRegistry and IObjectFactory; avoid string-based type resolution; rely on declared capabilities for relaxed rules.

```mermaid
flowchart TD
A["Plugin DLL"] --> B["TypeRef scan"]
A --> C["ExportedType scan"]
A --> D["MemberRef scan"]
A --> E["Unsafe markers"]
A --> F["IL string scan"]
B --> G{"Allowed?"}
C --> G
D --> G
E --> G
F --> G
G --> |Yes| H["Load in collectible context"]
G --> |No| I["Reject with violations"]
```

**Diagram sources**
- [PluginLoader.cs:453-543](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L453-L543)

**Section sources**
- [PluginLoader.cs:215-386](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L215-L386)
- [PluginLoader.cs:453-543](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L453-L543)
- [SafeSystemIO.cs:31-117](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L31-L117)
- [ForbiddenReflection.cs:52-186](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L52-L186)

## Dependency Analysis
- PluginLoader depends on:
  - Assembly metadata APIs for scanning
  - AssemblyLoadContext for isolation
  - IPlugin implementations discovered in plugin assemblies
- TypeRegistry and ObjectFactory are consumed by plugins via ServiceLocator during OnLoad/OnStart.
- Examples show how plugins integrate these services to register tools and create instances.

```mermaid
graph LR
Loader["PluginLoader.cs"] --> IPlugin["IPlugin.cs"]
Loader --> Context["AssemblyLoadContext"]
TRU["TypeRegistryUsage.cs"] --> TypeReg["TypeRegistry.cs"]
OFU["ObjectFactoryUsage.cs"] --> ObjFactory["ObjectFactory.cs"]
TRU --> IPlugin
OFU --> IPlugin
```

**Diagram sources**
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)
- [TypeRegistryUsage.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [ObjectFactoryUsage.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

**Section sources**
- [PluginLoader.cs:22-117](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L117)
- [TypeRegistryUsage.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [ObjectFactoryUsage.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

## Performance Considerations
- Collectible AssemblyLoadContext enables unload and garbage collection of plugin assemblies, reducing long-term memory pressure.
- Scanning is performed once per plugin load; keep plugin assemblies lean and avoid unnecessary dependencies.
- TypeRegistry and ObjectFactory use internal locking; minimize contention by registering types and factories once in OnLoad.

## Troubleshooting Guide
Common issues and remedies:
- Plugin rejected during load:
  - Review forbidden namespace/type/member violations reported by the loader.
  - Ensure only allowed System.IO types are used; file operations require PermissionedStreamFactory.
  - Replace Activator.CreateInstance and string-based reflection with IObjectFactory and ITypeRegistry.
- Lifecycle errors:
  - Verify OnLoad completes registration without throwing; OnStart runs after all plugins are loaded.
  - Ensure OnStop and OnUnload release resources and do not block.
- Testing and debugging:
  - Use console logging in demos as a reference pattern.
  - Run with verbose logs to inspect security audit entries and capability declarations.

**Section sources**
- [PluginLoader.cs:113-116](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L113-L116)
- [PluginLoader.cs:128-131](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L128-L131)
- [PluginLoader.cs:160-167](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L160-L167)
- [PluginLoader.cs:453-543](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L453-L543)

## Conclusion
Silicon Life Collective’s plugin system provides a secure, isolated, and extensible framework. By implementing IPlugin, leveraging TypeRegistry and ObjectFactory, adhering to security constraints, and following lifecycle best practices, developers can build robust plugins that integrate seamlessly with the core system.

## Appendices

### Step-by-Step Tutorial: Creating a Minimal Plugin
- Create a class implementing IPlugin with minimal properties and empty lifecycle methods.
- Place the compiled DLL in a dedicated plugin folder whose name matches the DLL (or include the DLL inside the folder).
- Start the host; PluginLoader will scan, isolate, instantiate, and notify lifecycle events.

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [MinimalPlugin.cs:22-69](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L69)

### Step-by-Step Tutorial: Registering Tools with TypeRegistry
- Retrieve ITypeRegistry from ServiceLocator in OnLoad.
- Register tool types individually or discover subtypes from your assembly.
- In OnStart, query registered types and interact with them.

**Section sources**
- [TypeRegistryUsage.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [TypeRegistry.cs:21-132](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L132)

### Step-by-Step Tutorial: Using ObjectFactory to Create Instances
- Retrieve IObjectFactory from ServiceLocator in OnLoad.
- Register factories for your types (auto-factory analyzes constructors).
- In OnStart, create instances via CreateInstance (non-generic or generic).

**Section sources**
- [ObjectFactoryUsage.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [ObjectFactory.cs:22-150](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L150)

### Step-by-Step Tutorial: Extending Web Controllers (Conceptual)
- Controllers live in the Web layer; plugins typically contribute tools and services.
- To extend web functionality, register tool actions and permissions; the Web layer can surface them according to permissions and scenarios.
- Follow permission and capability guidance to ensure safe exposure.

**Section sources**
- [permission-system.md](file://docs/en/permission-system.md)
- [development-guide.md](file://docs/en/development-guide.md)

### Deployment, Testing, and Debugging
- Deployment:
  - Package plugin DLLs and all required dependencies into the plugin directory.
  - Ensure dependencies are scanned and whitelisted where appropriate.
- Testing:
  - Use the demo plugins as templates; adapt their patterns to your needs.
  - Validate security scanning by avoiding forbidden members/namespaces.
- Debugging:
  - Inspect host logs for PluginLoader audit and rejection messages.
  - Confirm capability declarations and exemptions appear in security audit logs.

**Section sources**
- [PluginLoader.cs:105-106](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L105-L106)
- [security.md](file://docs/en/security.md)
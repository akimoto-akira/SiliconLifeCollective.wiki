# IPlugin Interface Implementation

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [README.zh-CN.md](file://PluginDemo/01-MinimalPlugin/README.zh-CN.md)
- [README.de-DE.md](file://PluginDemo/01-MinimalPlugin/README.de-DE.md)
- [README.it-IT.md](file://PluginDemo/01-MinimalPlugin/README.it-IT.md)
- [README.es-ES.md](file://PluginDemo/01-MinimalPlugin/README.es-ES.md)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [architecture.md](file://docs/en/architecture.md)
- [architecture.md](file://docs/fr-FR/architecture.md)
- [architecture.md](file://docs/de-DE/architecture.md)
- [architecture.md](file://docs/es-ES/architecture.md)
- [architecture.md](file://docs/it-IT/architecture.md)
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
This document explains how to implement the IPlugin interface in the SiliconLife ecosystem. It covers each method’s contract, metadata requirements, localization support, lifecycle management, resource cleanup, error handling, and best practices for naming, versioning, and backward compatibility. The guide references the canonical interface definition and a minimal implementation example, along with additional demos that show practical usage of related services during plugin lifecycle events.

## Project Structure
The plugin system is defined in the core library and demonstrated through multiple examples in the PluginDemo folder. The IPlugin interface resides in the core project, while the MinimalPlugin demo shows a baseline implementation. Additional demos illustrate integrating with type and object factories during lifecycle events.

```mermaid
graph TB
subgraph "Core"
IPlugin["IPlugin.cs<br/>Defines plugin interface"]
Language["Language.cs<br/>Localization enum"]
end
subgraph "Demo"
Minimal["01-MinimalPlugin/Plugin.cs<br/>Minimal IPlugin implementation"]
TypeReg["02-TypeRegistryUsage/Plugin.cs<br/>Type registry usage"]
ObjFact["03-ObjectFactoryUsage/Plugin.cs<br/>Object factory usage"]
end
IPlugin --> Minimal
Language --> Minimal
IPlugin --> TypeReg
IPlugin --> ObjFact
```

**Diagram sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [Language.cs:18-20](file://src/SiliconLife.Core/Localization/Language.cs#L18-L20)
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

**Section sources**
- [IPlugin.cs:14-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L14-L74)
- [Plugin.cs:14-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L14-L68)

## Core Components
This section documents the IPlugin interface and the minimal implementation pattern, focusing on method contracts, metadata fields, and lifecycle semantics.

- Id: Unique, stable identifier across versions. Example value is provided in the minimal demo.
- Version: Semantic version string. Example value is provided in the minimal demo.
- GetName(Language): Human-readable display name, localized by the Language enum.
- GetDescription(Language): Short description localized by the Language enum.
- GetAuthor(Language): Author or organization name, localized by the Language enum.
- OnLoad(): One-time initialization when the plugin DLL is loaded.
- OnStart(): Called after the host has fully started; safe to interact with other plugins and services.
- OnStop(): Called during graceful shutdown; release resources and flush buffers.
- OnUnload(): Called when the plugin is being unloaded; perform final cleanup.

These contracts are defined in the core interface and exemplified in the minimal demo.

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)

## Architecture Overview
The plugin system loads each plugin DLL in an isolated context and enforces a strict lifecycle. The host calls OnLoad, OnStart, and then OnStop followed by OnUnload during shutdown. Security scanning prevents forbidden namespaces and types.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant Plugin as "IPlugin"
Host->>Loader : "Discover and load plugin DLLs"
Loader->>Plugin : "Instantiate plugin"
Loader->>Plugin : "OnLoad()"
Loader->>Host : "Notify host all plugins loaded"
Host-->>Plugin : "OnStart()"
Host-->>Plugin : "OnStop()"
Loader->>Plugin : "OnUnload()"
Loader-->>Host : "Complete shutdown"
```

**Diagram sources**
- [architecture.md:685-717](file://docs/en/architecture.md#L685-L717)
- [architecture.md:685-717](file://docs/fr-FR/architecture.md#L685-L717)
- [architecture.md:685-717](file://docs/de-DE/architecture.md#L685-L717)
- [architecture.md:687-719](file://docs/es-ES/architecture.md#L687-L719)
- [architecture.md:685-717](file://docs/it-IT/architecture.md#L685-L717)

**Section sources**
- [architecture.md:685-717](file://docs/en/architecture.md#L685-L717)
- [architecture.md:685-717](file://docs/fr-FR/architecture.md#L685-L717)
- [architecture.md:685-717](file://docs/de-DE/architecture.md#L685-L717)
- [architecture.md:687-719](file://docs/es-ES/architecture.md#L687-L719)
- [architecture.md:685-717](file://docs/it-IT/architecture.md#L685-L717)

## Detailed Component Analysis

### IPlugin Interface Contract
The interface defines the plugin contract, including metadata getters and lifecycle hooks. All methods are essential for host integration and user-facing presentation.

```mermaid
classDiagram
class IPlugin {
+string Id
+string Version
+string GetName(language)
+string GetDescription(language)
+string GetAuthor(language)
+void OnLoad()
+void OnStart()
+void OnStop()
+void OnUnload()
}
```

**Diagram sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)

### Minimal IPlugin Implementation
The minimal demo implements IPlugin with hardcoded metadata and empty lifecycle methods, demonstrating the simplest viable plugin.

```mermaid
classDiagram
class MinimalPlugin {
+string Id
+string Version
+string GetName(language)
+string GetDescription(language)
+string GetAuthor(language)
+void OnLoad()
+void OnStart()
+void OnStop()
+void OnUnload()
}
MinimalPlugin ..|> IPlugin : "implements"
```

**Diagram sources**
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)

**Section sources**
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)
- [README.zh-CN.md:34-47](file://PluginDemo/01-MinimalPlugin/README.zh-CN.md#L34-L47)

### Type Registry Integration During Lifecycle
This demo shows registering types in OnLoad and discovering them in OnStart using a type registry service.

```mermaid
sequenceDiagram
participant Plugin as "TypeRegistryUsagePlugin"
participant Registry as "ITypeRegistry"
participant Host as "Host"
Plugin->>Registry : "Register types in OnLoad()"
Host-->>Plugin : "OnStart()"
Plugin->>Registry : "Find subtypes and enumerate in OnStart()"
Plugin->>Plugin : "OnStop()/OnUnload() cleanup"
```

**Diagram sources**
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)

**Section sources**
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)

### Object Factory Integration During Lifecycle
This demo shows registering factories in OnLoad and creating instances in OnStart using an object factory service.

```mermaid
sequenceDiagram
participant Plugin as "ObjectFactoryUsagePlugin"
participant Factory as "IObjectFactory"
participant Host as "Host"
Plugin->>Factory : "RegisterAutoFactory in OnLoad()"
Host-->>Plugin : "OnStart()"
Plugin->>Factory : "CreateInstance(...) in OnStart()"
Plugin->>Plugin : "OnStop()/OnUnload() cleanup"
```

**Diagram sources**
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

**Section sources**
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)

### Localization Support
The interface requires localized strings for display name, description, and author. The Language enum drives localization. The minimal demo returns fixed strings, while the READMEs demonstrate how localized content is presented.

```mermaid
flowchart TD
Start(["Plugin Metadata Request"]) --> GetLang["Receive Language argument"]
GetLang --> GetName["GetName(language)"]
GetLang --> GetDesc["GetDescription(language)"]
GetLang --> GetAuthor["GetAuthor(language)"]
GetName --> ReturnName["Return localized name"]
GetDesc --> ReturnDesc["Return localized description"]
GetAuthor --> ReturnAuthor["Return localized author"]
ReturnName --> End(["Done"])
ReturnDesc --> End
ReturnAuthor --> End
```

**Diagram sources**
- [IPlugin.cs:29-50](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L29-L50)
- [Language.cs:18-20](file://src/SiliconLife.Core/Localization/Language.cs#L18-L20)

**Section sources**
- [IPlugin.cs:29-50](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L29-L50)
- [Language.cs:18-20](file://src/SiliconLife.Core/Localization/Language.cs#L18-L20)
- [README.md:24-32](file://PluginDemo/01-MinimalPlugin/README.md#L24-L32)
- [README.zh-CN.md:24-32](file://PluginDemo/01-MinimalPlugin/README.zh-CN.md#L24-L32)
- [README.de-DE.md:24-32](file://PluginDemo/01-MinimalPlugin/README.de-DE.md#L24-L32)
- [README.it-IT.md:24-32](file://PluginDemo/01-MinimalPlugin/README.it-IT.md#L24-L32)
- [README.es-ES.md:24-32](file://PluginDemo/01-MinimalPlugin/README.es-ES.md#L24-L32)

## Dependency Analysis
Plugins depend on the core IPlugin contract and may integrate with host services via the service locator during lifecycle events. The loader enforces security and isolation.

```mermaid
graph TB
IPlugin["IPlugin.cs"]
Minimal["01-MinimalPlugin/Plugin.cs"]
TypeReg["02-TypeRegistryUsage/Plugin.cs"]
ObjFact["03-ObjectFactoryUsage/Plugin.cs"]
Loader["PluginLoader (docs/architecture.md)"]
IPlugin --> Minimal
IPlugin --> TypeReg
IPlugin --> ObjFact
Loader --> Minimal
Loader --> TypeReg
Loader --> ObjFact
```

**Diagram sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [Plugin.cs:52-106](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L106)
- [Plugin.cs:49-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L49-L110)
- [architecture.md:685-717](file://docs/en/architecture.md#L685-L717)

**Section sources**
- [architecture.md:685-717](file://docs/en/architecture.md#L685-L717)

## Performance Considerations
- Keep OnLoad lightweight: avoid heavy work in OnLoad; defer expensive operations to OnStart.
- Use OnStop to flush buffers and release resources promptly to minimize shutdown latency.
- Avoid blocking operations in lifecycle methods; use asynchronous patterns where appropriate.
- Cache frequently accessed services obtained from the service locator to reduce repeated lookups.

## Troubleshooting Guide
Common issues and strategies:
- Lifecycle order violations: Ensure you follow the strict OnLoad → OnStart → OnStop → OnUnload sequence.
- Resource leaks: Implement cleanup in OnStop and OnUnload; set service references to null to aid garbage collection.
- Localization mismatches: Verify that your Language argument handling returns sensible fallbacks when a requested locale is unavailable.
- Forbidden APIs: The loader scans for forbidden namespaces; avoid System.IO, System.Net.* types in your plugin code.

**Section sources**
- [README.md:53-56](file://PluginDemo/01-MinimalPlugin/README.md#L53-L56)
- [architecture.md:694-704](file://docs/en/architecture.md#L694-L704)

## Conclusion
Implementing IPlugin involves fulfilling a clear contract: stable metadata, localized strings, and disciplined lifecycle management. The minimal demo provides a solid foundation, while the TypeRegistry and ObjectFactory demos show how to integrate with host services safely. Follow the outlined best practices for naming, versioning, and backward compatibility to ensure robust, maintainable plugins.

## Appendices

### Step-by-Step Implementation Guide
1. Define a class that implements IPlugin.
2. Provide stable Id and semantic Version.
3. Implement GetName, GetDescription, GetAuthor to return localized strings.
4. In OnLoad, validate configuration and register types/services via host services.
5. In OnStart, interact with other plugins and start background tasks.
6. In OnStop, release resources and flush buffers.
7. In OnUnload, perform final cleanup and null out references.
8. Localize metadata by handling the Language argument consistently.
9. Test lifecycle ordering and resource cleanup during shutdown.
10. Verify security scanning passes by avoiding forbidden namespaces.

**Section sources**
- [IPlugin.cs:21-74](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L21-L74)
- [Plugin.cs:22-68](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L22-L68)
- [README.md:34-47](file://PluginDemo/01-MinimalPlugin/README.md#L34-L47)

### Best Practices for Naming, Versioning, and Backward Compatibility
- Naming: Use reverse-domain-style identifiers for Id to ensure uniqueness.
- Versioning: Follow semantic versioning; increment major for breaking changes, minor for backward-compatible features, patch for fixes.
- Backward compatibility: Avoid removing or renaming public members; introduce new members instead of changing existing ones.
- Localization: Provide meaningful fallbacks for unsupported languages; keep localized strings concise and readable.

**Section sources**
- [IPlugin.cs:23-38](file://src/SiliconLife.Core/Plugins/IPlugin.cs#L23-L38)
- [README.md:24-32](file://PluginDemo/01-MinimalPlugin/README.md#L24-L32)
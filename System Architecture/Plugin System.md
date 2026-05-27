# Plugin System

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [04-SafeSystemIO Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [07-ForbiddenFileIO Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [10-ForbiddenReflection Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [12-ForbiddenStringBypass Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)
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
This document explains the plugin system architecture, focusing on secure plugin loading, dynamic compilation, and extensibility. It covers the IPlugin interface contract, PluginLoader security measures, and the dynamic compilation pipeline using Roslyn. It details the plugin lifecycle from discovery to activation, including security sandboxing and permission validation. It also describes the relationship between plugins and the main application, including service registration and inter-plugin communication, and provides practical examples, deployment guidance, and troubleshooting tips.

## Project Structure
The plugin system spans two primary areas:
- Core plugin contracts and loaders under src/SiliconLife.Core/Plugins
- Dynamic compilation and security scanning under src/SiliconLife.Core/Compilation
- Example plugins under PluginDemo

```mermaid
graph TB
subgraph "Core Plugins"
IPlugin["IPlugin.cs"]
Loader["PluginLoader.cs"]
Types["ITypeRegistry.cs"]
Objects["IObjectFactory.cs"]
ObjImpl["ObjectFactory.cs"]
Cap["Capability.cs"]
Attr["PluginCapabilityAttribute.cs"]
end
subgraph "Dynamic Compilation"
SecScan["SecurityScanner.cs"]
DynExec["DynamicCompilationExecutor.cs"]
CompCore["CompilationCore.cs"]
DynBeing["DynamicBeingLoader.cs"]
end
subgraph "Examples"
DemoMin["01-MinimalPlugin/Plugin.cs"]
DemoIO["04-SafeSystemIO/Plugin.cs"]
DemoWF["05-WorkflowPlugin/Plugin.cs"]
DemoFIO["07-ForbiddenFileIO/Plugin.cs"]
DemoNet["08-ForbiddenNetwork/Plugin.cs"]
DemoProc["09-ForbiddenProcess/Plugin.cs"]
DemoRefl["10-ForbiddenReflection/Plugin.cs"]
DemoStr["12-ForbiddenStringBypass/Plugin.cs"]
end
Loader --> IPlugin
Loader --> Cap
Loader --> Attr
DynExec --> CompCore
DynExec --> SecScan
DynBeing --> CompCore
DynBeing --> SecScan
Objects --> ObjImpl
Types --> Objects
DemoMin --> IPlugin
DemoIO --> IPlugin
DemoWF --> IPlugin
DemoFIO --> IPlugin
DemoNet --> IPlugin
DemoProc --> IPlugin
DemoRefl --> IPlugin
DemoStr --> IPlugin
```

**Diagram sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [04-SafeSystemIO Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [07-ForbiddenFileIO Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [10-ForbiddenReflection Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [12-ForbiddenStringBypass Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)

**Section sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)

## Core Components
- IPlugin: Defines the plugin contract with lifecycle hooks and localization-aware metadata.
- PluginLoader: Discovers plugin directories, performs security scans, loads assemblies into isolated contexts, validates capabilities, and invokes lifecycle hooks.
- ITypeRegistry and IObjectFactory: Provide controlled, explicit registration and instantiation mechanisms to replace unsafe reflection and Activator patterns.
- ObjectFactory: Thread-safe implementation of IObjectFactory with automatic factory generation.
- Capability and PluginCapabilityAttribute: Define and declare runtime capabilities that relax specific security rules during scanning.
- DynamicCompilationExecutor and CompilationCore: Provide Roslyn-based in-memory compilation with pre-compilation security scanning and controlled references.
- SecurityScanner: Static source-code scanning and assembly reference validation for dynamic compilation.
- DynamicBeingLoader: Manages encryption, compilation, and persistence of custom silicon being code and permission callbacks.

**Section sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

## Architecture Overview
The plugin system separates concerns across discovery, security, isolation, and lifecycle management. Plugins are discovered from plugin directories, scanned for forbidden constructs, loaded into collectible contexts, and then initialized through lifecycle hooks. Dynamic compilation is gated by security scanners and constrained references, ensuring safe in-memory compilation.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Loader as "PluginLoader"
participant FS as "File System"
participant Scanner as "Security Scanner"
participant ALContext as "AssemblyLoadContext"
participant Plugin as "IPlugin"
Host->>Loader : LoadAll()
Loader->>FS : Enumerate plugin directories
loop For each plugin dir
Loader->>FS : Locate *.dll
Loader->>Scanner : Scan PE metadata and IL
Scanner-->>Loader : Pass/Fail + violations
alt Pass
Loader->>ALContext : Create collectible context
Loader->>ALContext : Load assembly
ALContext-->>Loader : Assembly
Loader->>Plugin : Instantiate IPlugin
Loader->>Plugin : OnLoad()
Loader-->>Host : Loaded plugin
else Fail
Loader-->>Host : Reject plugin (violation logs)
end
end
```

**Diagram sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

## Detailed Component Analysis

### IPlugin Contract and Lifecycle
- Responsibilities: Provide identity, localization-aware metadata, and lifecycle hooks.
- Lifecycle order: OnLoad → OnStart → [running] → OnStop → OnUnload.
- Discovery: Hosts call lifecycle methods in a strict sequence; plugins must be prepared for cross-plugin interactions during OnStart.

```mermaid
flowchart TD
Start(["Plugin Loaded"]) --> OnLoad["OnLoad()<br/>Validate config, register types"]
OnLoad --> OnStart["OnStart()<br/>Interact with other plugins, start tasks"]
OnStart --> Running["Running"]
Running --> OnStop["OnStop()<br/>Release resources, flush buffers"]
OnStop --> OnUnload["OnUnload()<br/>Final cleanup"]
OnUnload --> End(["Unloaded"])
```

**Diagram sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)

**Section sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)

### PluginLoader Security and Isolation
- Directory discovery: Iterates subdirectories under the configured plugin directory and expects a DLL named after the directory or any DLL present.
- Security scanning:
  - Whitelisting: Trusted open-source assemblies pass without further checks.
  - Transitive exemption: TypeRefs from whitelisted assemblies are exempted to avoid false positives.
  - TypeRef, ExportedType, MemberRef, unsafe markers, and IL string (#US heap) scanning detect forbidden constructs and reflection bypasses.
  - Capability declarations relax specific rules but do not override undeclarable categories (e.g., P/Invoke, unsafe, dynamic IL, dynamic loading, Windows Registry, Roslyn, dangerous reflection).
- Assembly isolation: Uses a collectible AssemblyLoadContext to enable unload.
- Capability auditing: Logs declared capabilities and reasons at load time.

```mermaid
flowchart TD
A["LoadPluginFromDirectory"] --> B["Locate DLL"]
B --> C["Collect Trusted TypeRefs"]
C --> D["ScanForbiddenReferences"]
D --> E{"Pass?"}
E -- No --> F["Reject and log violations"]
E -- Yes --> G["Create collectible context"]
G --> H["Load assembly and find IPlugin impl"]
H --> I["Instantiate plugin"]
I --> J["Audit capabilities"]
J --> K["OnLoad()"]
K --> L["Track LoadedPlugin"]
```

**Diagram sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

**Section sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

### Controlled Type and Object Factories
- ITypeRegistry: Replaces unsafe reflection scanning by requiring explicit registration of types and providing lookup APIs.
- IObjectFactory: Replaces Activator.CreateInstance with registered factory delegates, enabling controlled instantiation and argument validation.
- ObjectFactory: Thread-safe implementation with automatic factory generation based on constructor signatures.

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
class IObjectFactory {
+RegisterFactory(type, factory)
+RegisterFactory_T_(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args) object?
+CreateInstance_T_(args) T?
+IsRegistered(type) bool
}
class ObjectFactory {
-Dictionary~Type, Func~object[]~, object~~ _factories
-object _lock
+RegisterFactory(...)
+RegisterFactory_T_(...)
+RegisterAutoFactory(...)
+RegisterAutoFactoryFromAssembly(...)
+CreateInstance(...)
+CreateInstance_T_(...)
+IsRegistered(...)
}
IObjectFactory <|.. ObjectFactory
ITypeRegistry <|.. ObjectFactory : "complementary safety"
```

**Diagram sources**
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)

**Section sources**
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)

### Capabilities and Permission Validation
- Capability enum defines Network, FileIO, Process, and AI.
- PluginCapabilityAttribute allows declaring capabilities with human-readable reasons; these are read from PE metadata before scanning and relax corresponding rules.
- Undeclarable categories remain forbidden regardless of declarations.

```mermaid
classDiagram
class Capability {
<<enum>>
+Network
+FileIO
+Process
+AI
}
class PluginCapabilityAttribute {
+Capability Capability
+string Reason
}
class PluginLoader {
-ScanForbiddenReferences(...)
-ReadDeclaredCapabilities(...)
}
PluginCapabilityAttribute --> Capability : "declares"
PluginLoader --> PluginCapabilityAttribute : "reads metadata"
PluginLoader --> Capability : "relaxes rules"
```

**Diagram sources**
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

**Section sources**
- [Capability.cs](file://src/SiliconLife.Core/Plugins/Capability.cs)
- [PluginCapabilityAttribute.cs](file://src/SiliconLife.Core/Plugins/PluginCapabilityAttribute.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)

### Dynamic Compilation Pipeline Using Roslyn
- DynamicCompilationExecutor:
  - Performs security scanning and assembly reference validation before compilation.
  - Delegates compilation to CompilationCore.
  - Supports compiling to base types and IPermissionCallback implementations.
- CompilationCore:
  - Provides in-memory compilation with controlled metadata references.
  - Emits a dynamically linked library and loads it for type selection.
- SecurityScanner:
  - Detects dangerous patterns and validates referenced assemblies.
- DynamicBeingLoader:
  - Manages encryption, persistence, and compilation of custom silicon being code and permission callbacks.
  - Validates references and compiles using CompilationCore without repeating security scanning.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DynExec as "DynamicCompilationExecutor"
participant Sec as "SecurityScanner"
participant Core as "CompilationCore"
participant Roslyn as "Roslyn Compiler"
Caller->>DynExec : Compile<TBase>(sourceCode, typeNameHint?)
DynExec->>Sec : Scan(sourceCode)
Sec-->>DynExec : SecurityScanResult
alt Pass
DynExec->>Core : Compile(sourceCode, typeFilter, refs)
Core->>Roslyn : Parse + Emit
Roslyn-->>Core : Assembly bytes
Core-->>DynExec : CompilationResult
DynExec-->>Caller : CompilationResult
else Fail
DynExec-->>Caller : CompilationResult (failed)
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)

**Section sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

### Plugin Examples and Anti-Patterns
- MinimalPlugin: Demonstrates the IPlugin contract and lifecycle.
- SafeSystemIO: Shows safe alternatives to direct IO using PermissionedStreamFactory.
- WorkflowPlugin: Demonstrates workflow-based plugin usage.
- ForbiddenFileIO, ForbiddenNetwork, ForbiddenProcess, ForbiddenReflection, ForbiddenStringBypass: Demonstrate anti-patterns and why they are flagged by scanners.

**Section sources**
- [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [04-SafeSystemIO Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [07-ForbiddenFileIO Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [10-ForbiddenReflection Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
- [12-ForbiddenStringBypass Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)

## Dependency Analysis
- PluginLoader depends on:
  - PE metadata scanning (TypeRef, ExportedType, MemberRef, #US heap)
  - Capability declarations and exemptions
  - Collectible AssemblyLoadContext for isolation
- DynamicCompilationExecutor depends on:
  - SecurityScanner for pre-compilation validation
  - CompilationCore for Roslyn compilation
- DynamicBeingLoader depends on:
  - CompilationCore for compilation
  - SecurityScanner for validation
  - CodeEncryption utilities for persistence

```mermaid
graph LR
Loader["PluginLoader"] --> PE["PE Metadata Scanner"]
Loader --> ACL["AssemblyLoadContext"]
Loader --> Cap["Capability"]
DynExec["DynamicCompilationExecutor"] --> Sec["SecurityScanner"]
DynExec --> Core["CompilationCore"]
DynBeing["DynamicBeingLoader"] --> Core
DynBeing --> Sec
```

**Diagram sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

**Section sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

## Performance Considerations
- Collectible AssemblyLoadContext enables unloading and memory reuse across plugin lifecycles.
- Whitelisting and transitive exemption reduce false positives and scanning overhead.
- In-memory compilation avoids disk I/O but consumes CPU and memory; cache compiled assemblies when feasible.
- Controlled factories and type registries minimize reflection overhead and improve predictability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Plugin rejected due to forbidden references:
  - Review the logged violations and adjust dependencies or use allowed APIs (e.g., PermissionedStreamFactory for IO).
- Multiple IPlugin implementations:
  - Ensure only one concrete IPlugin class exists per plugin directory.
- Capability violations:
  - Declare required capabilities with clear reasons; note that certain categories are undeclarable.
- Dynamic compilation failures:
  - Fix security violations reported by SecurityScanner and ensure referenced assemblies are in the allowed list.
- Assembly reference errors:
  - Verify referenced assembly names match the allowed set.

**Section sources**
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

## Conclusion
The plugin system balances flexibility and security through explicit contracts, controlled factories, metadata-driven capability declarations, and robust scanning. PluginLoader ensures isolation and auditability, while DynamicCompilationExecutor and CompilationCore provide safe, in-memory compilation with strong safeguards. Together, these components enable a secure, extensible ecosystem for plugins and dynamic code.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Developing a minimal plugin:
  - Implement IPlugin and follow the lifecycle order.
  - Reference: [01-MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md), [01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)

- Using safe IO:
  - Prefer PermissionedStreamFactory and allowed types; see [04-SafeSystemIO Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)

- Working with workflows:
  - Reference: [05-WorkflowPlugin Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)

- Understanding forbidden patterns:
  - Review anti-pattern demos: [07-ForbiddenFileIO Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs), [08-ForbiddenNetwork Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs), [09-ForbiddenProcess Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs), [10-ForbiddenReflection Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs), [12-ForbiddenStringBypass Plugin.cs](file://PluginDemo/12-ForbiddenStringBypass/Plugin.cs)

- Deployment checklist:
  - Place plugin DLLs under a dedicated plugin directory with a matching subdirectory name.
  - Ensure dependencies are either whitelisted or explicitly allowed.
  - Declare required capabilities with reasons.
  - Validate dynamic compilation constraints before saving custom code.

[No sources needed since this section aggregates examples without analyzing specific files]
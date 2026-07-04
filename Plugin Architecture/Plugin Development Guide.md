# Plugin Development Guide

<cite>
**Referenced Files in This Document**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [MinimalPlugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [MinimalPlugin README.md](file://PluginDemo/01-MinimalPlugin/README.md)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [TypeRegistryUsagePlugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [ObjectFactoryUsagePlugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [WorkflowPlugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [TrustedDependencyPlugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [TickObjectPlugin.cs](file://PluginDemo/19-TickObject/Plugin.cs)
- [CS Source Mode README.md](file://PluginDemo/22-CSSourceMode/README.md)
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
10. Appendices

## Introduction
This guide explains how to develop plugins for the system by implementing the IPlugin interface and integrating with core services such as ServiceLocator, ToolManager, and PermissionManager. It covers plugin metadata, lifecycle methods (OnLoad, OnStart, OnStop, OnUnload), service registration patterns, tool registration, permission integration, step-by-step creation, project structure recommendations, build configuration, debugging techniques, versioning strategies, dependency management, and error handling patterns.

## Project Structure
A typical plugin is a separate .NET project that references the core interfaces and types from SiliconLife.Collective. The repository includes multiple demo plugins under PluginDemo that illustrate different capabilities: minimal implementation, type registry usage, object factory usage, workflow extension, trusted dependencies, tick-based periodic tasks, and CS source mode loading.

```mermaid
graph TB
subgraph "Core"
SL["ServiceLocator"]
TM["ToolManager"]
PM["PermissionManager"]
IT["ITool"]
end
subgraph "Plugin Demos"
P1["MinimalPlugin"]
P2["TypeRegistryUsagePlugin"]
P3["ObjectFactoryUsagePlugin"]
P5["WorkflowPlugin"]
P6["TrustedDependencyPlugin"]
P19["TickObjectPlugin"]
end
P1 --> SL
P2 --> SL
P3 --> SL
P5 --> SL
P6 --> SL
P19 --> SL
TM --> IT
PM --> SL
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [WorkflowPlugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [TrustedDependencyPlugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

**Section sources**
- [MinimalPlugin README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)

## Core Components
- IPlugin interface defines plugin identity, metadata, and lifecycle hooks.
- ServiceLocator provides centralized access to core services and per-being PermissionManager instances.
- ToolManager manages discovery and registration of tools implementing ITool.
- PermissionManager controls permissions and integrates with global ACL and frequency caching.

Key responsibilities:
- IPlugin: Provide Id, Version, localized Name/Description/Author, and implement OnLoad/OnStart/OnStop/OnUnload.
- ServiceLocator: Register and retrieve services; manage tool assemblies; register per-being PermissionManager instances.
- ToolManager: Register tools, scan assemblies for ITool implementations, track scenarios/actions/chat-only flags.
- PermissionManager: Evaluate permissions, integrate with ask handlers and callbacks, maintain frequency cache.

**Section sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

## Architecture Overview
The host loads plugins that implement IPlugin. During startup, the host calls OnLoad then OnStart. Plugins use ServiceLocator to obtain services like IObjectFactory or ITypeRegistry, register tools via ToolManager, and integrate with PermissionManager for secure operations.

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "IPlugin Implementation"
participant SL as "ServiceLocator"
participant TM as "ToolManager"
participant PM as "PermissionManager"
Host->>Plugin : OnLoad()
Plugin->>SL : GetService<IObjectFactory>()
Plugin->>SL : GetService<ITypeRegistry>()
Plugin->>TM : RegisterTool(...)
Plugin-->>Host : OnLoad complete
Host->>Plugin : OnStart()
Plugin->>PM : Use permissions / ask handler
Plugin-->>Host : OnStart complete
Host->>Plugin : OnStop()
Plugin-->>Host : OnStop complete
Host->>Plugin : OnUnload()
Plugin-->>Host : OnUnload complete
```

**Diagram sources**
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)

## Detailed Component Analysis

### IPlugin Interface and Lifecycle
Implement IPlugin to define your plugin’s identity and behavior across its lifecycle. Metadata includes Id, Version, GetName, GetDescription, and GetAuthor. Lifecycle order is strict: OnLoad → OnStart → [running] → OnStop → OnUnload.

Recommended practices:
- Keep Id stable across versions.
- Use semantic version strings for Version.
- Provide localized Name/Description/Author using Language parameter.
- Perform resource preparation in OnLoad; interact with other plugins/services in OnStart; release resources and save state in OnStop; finalize cleanup in OnUnload.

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
class MinimalPlugin
class TypeRegistryUsagePlugin
class ObjectFactoryUsagePlugin
class WorkflowPlugin
class TrustedDependencyPlugin
class TickObjectPlugin
MinimalPlugin ..|> IPlugin
TypeRegistryUsagePlugin ..|> IPlugin
ObjectFactoryUsagePlugin ..|> IPlugin
WorkflowPlugin ..|> IPlugin
TrustedDependencyPlugin ..|> IPlugin
TickObjectPlugin ..|> IPlugin
```

**Diagram sources**
- [IPlugin.cs](file://src/SiliconLife.Core/Plugins/IPlugin.cs)
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [WorkflowPlugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [TrustedDependencyPlugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

**Section sources**
- [MinimalPlugin README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)

### Service Registration Patterns with ServiceLocator
Use ServiceLocator.Instance.GetService<T>() to obtain core services during OnLoad or OnStart. Examples include IObjectFactory and ITypeRegistry. You can also register additional tool assemblies for scanning by ToolManager via ServiceLocator.RegisterToolAssembly.

Patterns:
- Retrieve services safely and guard against null returns.
- Register factories or types in OnLoad; create instances or perform actions in OnStart.
- Clear references in OnUnload to avoid leaks.

```mermaid
flowchart TD
Start(["OnLoad"]) --> GetFactory["GetService<IObjectFactory>()"]
GetFactory --> FactoryNull{"Factory available?"}
FactoryNull --> |No| End(["Exit"])
FactoryNull --> |Yes| RegisterTypes["RegisterAutoFactory / RegisterType"]
RegisterTypes --> OnStartPhase["OnStart"]
OnStartPhase --> CreateInstances["CreateInstance / FindSubtypesOf"]
CreateInstances --> End
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)

### Tool Registration through ToolManager
Tools are classes implementing ITool with Name, Description, GetDisplayName, GetParameterSchema, and Execute. ToolManager supports manual registration and assembly scanning for ITool implementations. It tracks attributes like ToolScenarioAttribute, ToolActionAttribute, and ChatOnlyAttribute.

Steps:
- Implement ITool in your plugin.
- In OnLoad or OnStart, call ToolManager.RegisterTool(yourTool).
- Optionally, ensure ToolManager scans relevant assemblies (including those registered via ServiceLocator.RegisterToolAssembly).

```mermaid
sequenceDiagram
participant Plugin as "IPlugin"
participant TM as "ToolManager"
participant IT as "ITool"
Plugin->>TM : RegisterTool(ITool instance)
TM->>TM : Record scenario/action/chat-only flags
TM-->>Plugin : Tool registered
```

**Diagram sources**
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

**Section sources**
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

### Permission Integration with PermissionManager
PermissionManager evaluates permissions for operations, integrates with GlobalACL, and supports custom callbacks and user-ask handlers. It maintains a frequency cache for external access throttling.

Integration points:
- Obtain PermissionManager via ServiceLocator.GetPermissionManager(beingId) when needed.
- Use PermissionManager APIs to check permissions and handle AskUser responses via IPermissionAskHandler.
- Leverage GlobalACL and UserFrequencyCache for consistent policy enforcement.

```mermaid
flowchart TD
A["Operation Request"] --> B["Lookup PermissionManager for beingId"]
B --> C{"Permission granted?"}
C --> |Yes| D["Proceed with operation"]
C --> |No| E["Invoke callback / ask handler"]
E --> F["Update frequency cache / ACL"]
F --> G["Deny or prompt user"]
```

**Diagram sources**
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

### Workflow Extension Pattern
Some plugins implement both IPlugin and IWorkflowPlugin to contribute templates and inject transitions into existing workflows. RegisterTemplates returns new templates; InjectTransitions extends existing ones.

```mermaid
sequenceDiagram
participant Host as "WorkflowEngine"
participant WP as "IWorkflowPlugin"
participant WT as "WorkflowTemplate"
Host->>WP : RegisterTemplates()
WP-->>Host : List<WorkflowTemplate>
Host->>WP : InjectTransitions(WT)
WP-->>Host : Extended template
```

**Diagram sources**
- [WorkflowPlugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

**Section sources**
- [WorkflowPlugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

### Periodic Tasks with TickObject
For periodic logic, inherit TickObject and implement OnTick(TimeSpan deltaTime). Control execution order via Priority and manage registration/unregistration with MainLoop.

```mermaid
flowchart TD
Ctor["Constructor(interval, autoRegister)"] --> Reg["MainLoop.Register(this)"]
Reg --> Loop["MainLoop.Tick accumulates elapsedTime"]
Loop --> Trigger{"Interval reached?"}
Trigger --> |Yes| OnTick["OnTick(deltaTime)"]
Trigger --> |No| Loop
OnTick --> Cleanup["OnStop: MainLoop.Unregister(this)"]
```

**Diagram sources**
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

**Section sources**
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

### Trusted Dependencies and Security Scanning
If your plugin uses libraries that rely on reflection or dynamic resolution (e.g., Newtonsoft.Json), they may be whitelisted as trusted assemblies. TrustedAssemblies bypass security scanner checks for direct and transitive references.

Guidance:
- Prefer trusted dependencies where possible.
- If using non-trusted libraries, ensure they pass ScanForbiddenReferences.
- Demonstrate safe serialization/deserialization patterns without violating security policies.

**Section sources**
- [TrustedDependencyPlugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)

### CS Source Mode Loading
When no DLL is found in a plugin directory, the loader enters CS source mode. It compiles listed .cs files (via cs.txt whitelist) into an in-memory DLL, performs security scanning, and instantiates IPlugin.

```mermaid
flowchart TD
S["Scan plugin dir"] --> NoDLL{"DLL found?"}
NoDLL --> |No| SrcMode["Enter CS source mode"]
SrcMode --> ReadCsTxt["Read cs.txt (optional)"]
ReadCsTxt --> Compile["Compile .cs to in-memory DLL"]
Compile --> Scan["ScanForbiddenReferences"]
Scan --> Pass{"Pass?"}
Pass --> |Yes| Load["Find IPlugin and instantiate"]
Pass --> |No| Fail["Reject plugin"]
```

**Diagram sources**
- [CS Source Mode README.md:1-36](file://PluginDemo/22-CSSourceMode/README.md#L1-L36)

**Section sources**
- [CS Source Mode README.md:1-36](file://PluginDemo/22-CSSourceMode/README.md#L1-L36)

## Dependency Analysis
Plugins depend on core interfaces and services exposed by SiliconLife.Collective. The following diagram shows key relationships between plugin demos and core components.

```mermaid
graph LR
P1["MinimalPlugin"] --> SL["ServiceLocator"]
P2["TypeRegistryUsagePlugin"] --> SL
P3["ObjectFactoryUsagePlugin"] --> SL
P5["WorkflowPlugin"] --> SL
P6["TrustedDependencyPlugin"] --> SL
P19["TickObjectPlugin"] --> SL
TM["ToolManager"] --> IT["ITool"]
PM["PermissionManager"] --> SL
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [WorkflowPlugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [TrustedDependencyPlugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

## Performance Considerations
- Prefer deterministic timing via TickObject over independent timers to simplify scheduling and reduce thread contention.
- Avoid heavy work in OnLoad; defer expensive initialization to OnStart or background tasks managed by MainLoop.
- Use ServiceLocator caches and factories judiciously; reuse instances where appropriate.
- Respect permission frequency caches to prevent excessive external calls.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Service not found: Ensure ServiceLocator has registered the required service before retrieval; guard against null returns.
- Tool not discovered: Verify ToolManager scanning includes the correct assemblies and that ITool implementations are non-abstract with suitable constructors.
- Permission denied: Check GlobalACL rules, custom callbacks, and ask handler configurations; review frequency cache settings.
- CS source mode failures: Confirm cs.txt lists intended files; ensure non-trusted dependencies pass ScanForbiddenReferences.

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
- [CS Source Mode README.md:1-36](file://PluginDemo/22-CSSourceMode/README.md#L1-L36)

## Conclusion
By implementing IPlugin and leveraging ServiceLocator, ToolManager, and PermissionManager, you can build robust, secure, and extensible plugins. Follow lifecycle best practices, adopt clear versioning and dependency strategies, and use provided patterns for tools, workflows, and periodic tasks to deliver high-quality integrations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Step-by-Step Plugin Creation Process
- Create a new .NET project referencing SiliconLife.Collective.
- Implement IPlugin with stable Id, Version, and localized metadata.
- In OnLoad, retrieve services via ServiceLocator and register types/factories.
- In OnStart, initialize runtime interactions, register tools, and start periodic tasks if needed.
- In OnStop, release resources and unregister periodic tasks.
- In OnUnload, perform final cleanup.

**Section sources**
- [MinimalPlugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [ObjectFactoryUsagePlugin.cs:1-110](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L110)
- [TypeRegistryUsagePlugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)
- [TickObjectPlugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

### Project Structure Recommendations
- One plugin per project for isolation and clarity.
- Separate concerns: plugin entry (IPlugin), tools (ITool), workflows (IWorkflowPlugin), utilities.
- Include README and localization resources for Name/Description/Author.

[No sources needed since this section provides general guidance]

### Build Configuration
- Target compatible .NET framework as required by the host.
- For CS source mode, provide cs.txt to control compilation inputs.
- Ensure dependencies are either trusted or pass security scanning.

**Section sources**
- [CS Source Mode README.md:1-36](file://PluginDemo/22-CSSourceMode/README.md#L1-L36)

### Debugging Techniques
- Use logging within lifecycle methods to trace execution flow.
- Validate ServiceLocator registrations early in OnLoad.
- Inspect ToolManager registrations and attribute flags.
- Review permission decisions and ask handler prompts.

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [ToolManager.cs:31-108](file://src/SiliconLife.Core/Tools/ToolManager.cs#L31-L108)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)

### Versioning Strategies
- Use semantic versioning for Version property.
- Keep Id constant across major/minor/patch updates.
- Document breaking changes and migration steps in plugin documentation.

**Section sources**
- [MinimalPlugin README.md:1-47](file://PluginDemo/01-MinimalPlugin/README.md#L1-L47)

### Dependency Management
- Prefer trusted assemblies to avoid security scanner violations.
- Minimize external dependencies; document required libraries.
- Validate non-trusted dependencies against ScanForbiddenReferences.

**Section sources**
- [TrustedDependencyPlugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)
- [CS Source Mode README.md:1-36](file://PluginDemo/22-CSSourceMode/README.md#L1-L36)

### Error Handling Patterns
- Guard against null service retrievals.
- Catch and log exceptions in lifecycle methods to avoid host instability.
- Use permission callbacks and ask handlers to gracefully handle denials.

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [PermissionManager.cs:31-95](file://src/SiliconLife.Core/Security/PermissionManager.cs#L31-L95)
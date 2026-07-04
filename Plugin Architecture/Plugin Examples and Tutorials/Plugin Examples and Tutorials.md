# Plugin Examples and Tutorials

<cite>
**Referenced Files in This Document**
- [01-MinimalPlugin/Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [02-TypeRegistryUsage/Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
- [03-ObjectFactoryUsage/Plugin.cs](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs)
- [04-SafeSystemIO/Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [05-WorkflowPlugin/Plugin.cs](file://PluginDemo/05-WorkflowPlugin/Plugin.cs)
- [06-TrustedDependency/Plugin.cs](file://PluginDemo/06-TrustedDependency/Plugin.cs)
- [13-CapabilityNetwork/Plugin.cs](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)
- [14-CapabilityFileIO/Plugin.cs](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)
- [19-TickObject/Plugin.cs](file://PluginDemo/19-TickObject/Plugin.cs)
- [20-SpeedyPack/Plugin.cs](file://PluginDemo/20-SpeedyPack/Plugin.cs)
- [21-WorkflowTemplate/Plugin.cs](file://PluginDemo/21-WorkflowTemplate/Plugin.cs)
- [22-CSSourceMode/Plugin.cs](file://PluginDemo/22-CSSourceMode/Plugin.cs)
- [22-CSSourceMode/cs.txt](file://PluginDemo/22-CSSourceMode/cs.txt)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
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
This tutorial provides a comprehensive walkthrough of all 22 plugin demonstration projects, progressing from basic plugins to advanced scenarios such as workflow integration, tick-driven periodic tasks, high-performance storage, workflow templates, and CS source mode loading. Each example includes code-level explanations, key concepts, practical usage patterns, common anti-patterns, and migration guidance between different plugin architectures.

## Project Structure
The repository organizes each demo as a self-contained folder with a single primary implementation file (Plugin.cs) and optional supporting files. The demos are numbered to reflect increasing complexity:
- 01–04: Basic plugin lifecycle, type registry, object factory, and safe System.IO usage
- 05: Workflow integration via IWorkflowPlugin
- 06: Trusted dependencies bypassing security scans
- 07–12: Forbidden capabilities (security examples)
- 13–18: Capability declarations for network, file IO, process, AI, stacked/denied capabilities
- 19: TickObject-based periodic tasks integrated with MainLoop
- 20: SpeedyPack structured data storage without capability declarations
- 21: Full business workflow template with roles, timeouts, and transitions
- 22: CS source mode loading instead of pre-compiled DLLs

```mermaid
graph TB
subgraph "Demos"
D01["01-MinimalPlugin"]
D02["02-TypeRegistryUsage"]
D03["03-ObjectFactoryUsage"]
D04["04-SafeSystemIO"]
D05["05-WorkflowPlugin"]
D06["06-TrustedDependency"]
D13["13-CapabilityNetwork"]
D14["14-CapabilityFileIO"]
D19["19-TickObject"]
D20["20-SpeedyPack"]
D21["21-WorkflowTemplate"]
D22["22-CSSourceMode"]
end
subgraph "Core Runtime"
Host["CoreHost"]
Builder["CoreHostBuilder"]
end
D01 --> Host
D02 --> Host
D03 --> Host
D04 --> Host
D05 --> Host
D06 --> Host
D13 --> Host
D14 --> Host
D19 --> Host
D20 --> Host
D21 --> Host
D22 --> Host
Host --> Builder
```

**Diagram sources**
- [CoreHost.cs:1-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L191)
- [CoreHostBuilder.cs:164-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L164-L191)

**Section sources**
- [CoreHost.cs:1-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L191)
- [CoreHostBuilder.cs:164-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L164-L191)

## Core Components
- IPlugin: The fundamental interface every plugin must implement, exposing identity, metadata, and lifecycle methods (OnLoad, OnStart, OnStop, OnUnload).
- IWorkflowPlugin: Extends plugin capabilities by registering workflow templates and injecting transitions into existing templates.
- TickObject: Base class for periodic tasks driven by the host’s MainLoop, providing deterministic execution order and circuit breaker behavior.
- SpeedyPack: High-performance structured storage API that requires no capability declaration, supports caching, WAL, transactions, and typed reads/writes.
- Capability system: Declares permissions (e.g., Network, FileIO) to relax security scanning rules for specific namespaces or types.
- TrustedAssemblies: Whitelisted libraries (e.g., Newtonsoft.Json) whose internal references are exempted during security scanning.

Key lifecycle call order:
- OnLoad → OnStart → [running] → OnStop → OnUnload

Common patterns:
- Register services/types in OnLoad; use them in OnStart.
- Use capabilities judiciously and prefer safer alternatives (SpeedyPack, PermissionedStreamFactory).
- Prefer TickObject over background threads for deterministic scheduling.

Anti-patterns:
- Performing heavy work in OnLoad/OnStart blocking the main loop.
- Using raw System.IO without capability or permissioned access when safer APIs exist.
- Overusing reflection or dynamic IL emission (blocked by default).

Migration guides:
- From raw System.IO to SpeedyPack: Replace direct file operations with structured pack writes/reads and transactions.
- From custom timers to TickObject: Migrate to MainLoop-driven ticks for determinism and circuit breaker protection.
- From ad-hoc workflows to IWorkflowPlugin: Model states, roles, transitions, and conditions declaratively.

**Section sources**
- [01-MinimalPlugin/Plugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [05-WorkflowPlugin/Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [19-TickObject/Plugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)
- [20-SpeedyPack/Plugin.cs:1-199](file://PluginDemo/20-SpeedyPack/Plugin.cs#L1-L199)
- [13-CapabilityNetwork/Plugin.cs:1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [14-CapabilityFileIO/Plugin.cs:1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [06-TrustedDependency/Plugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)

## Architecture Overview
The host orchestrates plugin loading, lifecycle management, and runtime services. Plugins integrate through well-defined interfaces and mechanisms.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Loader as "PluginLoader"
participant P as "IPlugin"
participant WL as "Security Scanner"
participant ML as "MainLoop"
participant WF as "WorkflowEngine"
Host->>Loader : Build and start
Loader->>WL : Scan plugin assembly (and cs.txt if CS source)
WL-->>Loader : Pass/Fail
Loader->>P : Instantiate IPlugin
Loader->>P : OnLoad()
Loader->>WF : Collect templates (if IWorkflowPlugin)
Loader->>WF : Inject transitions (if IWorkflowPlugin)
Host->>ML : Start MainLoop
Host->>P : OnStart()
Note over P,ML : Plugins may register TickObjects here
Host->>P : OnStop()
Host->>P : OnUnload()
```

**Diagram sources**
- [CoreHost.cs:1-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L191)
- [05-WorkflowPlugin/Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)
- [19-TickObject/Plugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

## Detailed Component Analysis

### 01-MinimalPlugin
Purpose: Demonstrates the minimal IPlugin implementation and lifecycle semantics.

Key concepts:
- Identity and metadata properties (Id, Version, GetName, GetDescription, GetAuthor).
- Lifecycle methods: OnLoad, OnStart, OnStop, OnUnload.
- Typical responsibilities per method:
  - OnLoad: Validate configuration, register types/services.
  - OnStart: Interact with other plugins and shared services.
  - OnStop: Release resources, flush buffers, save state.
  - OnUnload: Final cleanup.

Practical usage patterns:
- Keep OnLoad lightweight; defer heavy initialization to OnStart.
- Avoid long-running synchronous operations in lifecycle methods.

Anti-patterns:
- Blocking calls in OnLoad/OnStart.
- Storing mutable global state without cleanup in OnUnload.

Migration guide:
- From this minimal pattern to richer integrations: add ITypeRegistry/IObjectFactory usage (see 02/03), declare capabilities (see 13/14), or integrate workflows (see 05/21).

**Section sources**
- [01-MinimalPlugin/Plugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)

### 02-TypeRegistryUsage
Purpose: Demonstrates registering and discovering custom types via ITypeRegistry.

Key concepts:
- Register types in OnLoad using RegisterType or RegisterFromAssembly.
- Discover subtypes at runtime using FindSubtypesOf.
- Useful for plugin-based tool discovery and extensibility.

Practical usage patterns:
- Define an abstract base type for discoverable tools/services.
- Register concrete implementations in OnLoad; query in OnStart.

Anti-patterns:
- Heavy reflection in hot paths; cache discovered types where appropriate.

Migration guide:
- Combine with ObjectFactory for instantiation (see 03).

**Section sources**
- [02-TypeRegistryUsage/Plugin.cs:1-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L1-L107)

### 03-ObjectFactoryUsage
Purpose: Demonstrates IObjectFactory registration and instance creation.

Key concepts:
- RegisterAutoFactory analyzes constructors and matches parameters by type.
- CreateInstance supports both non-generic and generic overloads.
- Enables decoupled instantiation with dependency injection-like behavior.

Practical usage patterns:
- Register auto factories for parameterless and parameterized constructors.
- Resolve instances in OnStart after registration is complete.

Anti-patterns:
- Creating instances directly with new in hot paths; prefer factory resolution.

Migration guide:
- Pair with TypeRegistry to discover and instantiate multiple implementations dynamically.

**Section sources**
- [03-ObjectFactoryUsage/Plugin.cs:1-111](file://PluginDemo/03-ObjectFactoryUsage/Plugin.cs#L1-L111)

### 04-SafeSystemIO
Purpose: Demonstrates using whitelisted System.IO types that perform in-memory operations without direct filesystem access.

Key concepts:
- Types like MemoryStream, BinaryReader/Writer, GZipStream are allowed without capability declarations.
- Safe pipeline: string → BinaryWriter → MemoryStream → GZipStream → compressed MemoryStream → decompress → original string.

Practical usage patterns:
- Prefer in-memory streams for transformations and compression.
- Reserve direct filesystem access for cases requiring explicit capability or permissioned access.

Anti-patterns:
- Using FileStream or path-based StreamReader/StreamWriter without proper capability or permissioned access.

Migration guide:
- For persistent storage, migrate to SpeedyPack (see 20) for structured, transactional, cached storage.

**Section sources**
- [04-SafeSystemIO/Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)

### 05-WorkflowPlugin
Purpose: Demonstrates implementing IWorkflowPlugin to contribute workflow templates and inject transitions.

Key concepts:
- IWorkflowPlugin.PluginId must match IPlugin.Id.
- RegisterTemplates returns new workflow templates for the engine.
- InjectTransitions extends existing templates with additional transitions.
- Transitions define FromState, ToState, Priority, TimeoutDays, RequiredRoles, Condition, Action.

Practical usage patterns:
- Use RequiredRoles for role-based gating.
- Implement async Condition and Action delegates for complex logic.
- Mark progress via StageOutputs and instance.MarkProgress().

Anti-patterns:
- Long-running actions in transition handlers; offload to background tasks if necessary.
- Overly complex conditions; keep conditions focused on boolean checks.

Migration guide:
- For more comprehensive workflows, see 21-WorkflowTemplate which models a full business process.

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
class IWorkflowPlugin {
+string PluginId
+RegisterTemplates() WorkflowTemplate[]
+InjectTransitions(template) void
}
class WorkflowTemplate {
+string Name
+string Description
+string[] States
+string[] TerminalStates
+Dictionary~string, RoleDefinition~ RoleDefinitions
+Dictionary~string, object~ Metadata
+Transition[] Transitions
}
class Transition {
+string TransitionName
+string FromState
+string ToState
+int Priority
+int TimeoutDays
+string[] RequiredRoles
+Condition(instance, serviceProvider) Task~bool~
+Action(instance, serviceProvider) Task
}
IWorkflowPlugin --> WorkflowTemplate : "creates"
WorkflowTemplate --> Transition : "contains"
```

**Diagram sources**
- [05-WorkflowPlugin/Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

**Section sources**
- [05-WorkflowPlugin/Plugin.cs:1-249](file://PluginDemo/05-WorkflowPlugin/Plugin.cs#L1-L249)

### 06-TrustedDependency
Purpose: Demonstrates using trusted assemblies (e.g., Newtonsoft.Json) that rely on reflection and dynamic type resolution.

Key concepts:
- TrustedAssemblies whitelist allows libraries to bypass security scanner restrictions.
- Layer 0 whitelist skips entire trusted DLL scanning.
- Layer 0.5 transitive exemption exempts plugin’s own references to types used by trusted libraries.

Practical usage patterns:
- Serialize/deserialize objects using JsonConvert/JObject safely.
- Query JSON structures with LINQ-to-JSON.

Anti-patterns:
- Assuming all third-party libraries are safe; only those in TrustedAssemblies are exempted.

Migration guide:
- If you need similar functionality without trust, consider structured serialization via SpeedyPack (see 20).

**Section sources**
- [06-TrustedDependency/Plugin.cs:1-144](file://PluginDemo/06-TrustedDependency/Plugin.cs#L1-L144)

### 13-CapabilityNetwork
Purpose: Demonstrates declaring Capability.Network to access System.Net.* types.

Key concepts:
- [PluginCapability(Capability.Network, Reason = "...")] exempts specific namespaces from security scanning.
- Exemptions include System.Net.Http, WebSockets, Sockets, Mail, NetworkInformation, Security, and per-type bans.
- Undeclarable capabilities (P/Invoke, Unsafe, Reflection.Emit) remain blocked.

Practical usage patterns:
- Initialize HttpClient in OnLoad; make requests in OnStart.
- Provide clear Reasons for capability declarations to aid auditability.

Anti-patterns:
- Over-declaring capabilities; only request what you need.
- Ignoring still-forbidden categories even with declared capabilities.

Migration guide:
- Prefer higher-level abstractions or proxy services when possible to minimize direct network usage.

**Section sources**
- [13-CapabilityNetwork/Plugin.cs:1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)

### 14-CapabilityFileIO
Purpose: Demonstrates declaring Capability.FileIO for direct System.IO access.

Key concepts:
- [PluginCapability(Capability.FileIO, Reason = "...")] exempts the entire System.IO namespace beyond built-in whitelists.
- ILString exemptions allow strings starting with "System.IO." to pass scanning.
- Recommended alternatives: SpeedyPack and PermissionedStreamFactory.

Practical usage patterns:
- Use File/Directory/FileStream when absolutely necessary.
- Always provide clear Reasons for capability declarations.

Anti-patterns:
- Bypassing permissioned access and audit trails.
- Not disposing streams properly.

Migration guide:
- Migrate to SpeedyPack for structured, transactional, auditable storage without capability requirements.

**Section sources**
- [14-CapabilityFileIO/Plugin.cs:1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)

### 19-TickObject
Purpose: Demonstrates integrating periodic tasks via TickObject and MainLoop.

Key concepts:
- Inherit TickObject, implement OnTick(TimeSpan deltaTime).
- Constructor specifies Interval and autoRegister; Priority controls execution order.
- MainLoop accumulates elapsedTime and triggers OnTick when Interval reached.
- Circuit breaker: consecutive timeouts trip a cooldown period.

Practical usage patterns:
- Auto-register in constructor or manually register in OnStart.
- Unregister in OnStop to avoid leaks.
- Use lower Priority values for higher priority execution.

Anti-patterns:
- Long-running OnTick logic; risk tripping circuit breaker.
- Using independent threads/timers instead of unified MainLoop.

Migration guide:
- Replace System.Threading.Timer or Task.Delay loops with TickObject for determinism and safety.

```mermaid
flowchart TD
Start(["Plugin OnLoad"]) --> CreateTimers["Create TickObject instances<br/>with Interval and Priority"]
CreateTimers --> OnStart["Plugin OnStart"]
OnStart --> Register["MainLoop.Register (auto or manual)"]
Register --> Loop["MainLoop.Tick loop"]
Loop --> Accumulate["Accumulate elapsedTime"]
Accumulate --> CheckInterval{"Interval reached?"}
CheckInterval --> |Yes| OnTick["Call OnTick(deltaTime)"]
CheckInterval --> |No| Loop
OnTick --> UpdateState["Update internal state / outputs"]
UpdateState --> Loop
OnStop["Plugin OnStop"] --> Unregister["MainLoop.Unregister"]
Unregister --> End(["Cleanup complete"])
```

**Diagram sources**
- [19-TickObject/Plugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

**Section sources**
- [19-TickObject/Plugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)

### 20-SpeedyPack
Purpose: Demonstrates high-performance structured data storage without any capability declaration.

Key concepts:
- No Capability.FileIO needed; recommended for plugins.
- Built-in caching, configurable maxCacheSize.
- Write-Ahead Log (WAL) for crash recovery.
- Transaction support via IPackTransaction.
- Thread-safe and supports structured serialization of arbitrary objects.

Practical usage patterns:
- Open a pack, write/read keys, delete entries, check existence.
- Use Read<T>/Write<T> for typed access.
- Wrap related writes in BeginTransaction for atomicity.
- Configure SpeedyPackOptions for performance tuning.

Anti-patterns:
- Neglecting to Dispose SpeedyPack instances.
- Large unbounded caches without configuring MaxCacheSize.

Migration guide:
- From raw System.IO or PermissionedStreamFactory to SpeedyPack for structured, transactional, cached storage.

```mermaid
sequenceDiagram
participant P as "Plugin"
participant SP as "SpeedyPack"
participant TX as "IPackTransaction"
P->>SP : Open("data.spk", options?)
P->>SP : Write(key, value)
P->>SP : Read<T>(key)
P->>SP : Delete(key)
P->>SP : Contains(key)
P->>SP : BeginTransaction()
SP-->>P : TX
P->>TX : Write/Delete queued ops
alt Commit
P->>TX : Commit()
else Rollback
P->>TX : Rollback()
end
P->>SP : Dispose()
```

**Diagram sources**
- [20-SpeedyPack/Plugin.cs:1-199](file://PluginDemo/20-SpeedyPack/Plugin.cs#L1-L199)

**Section sources**
- [20-SpeedyPack/Plugin.cs:1-199](file://PluginDemo/20-SpeedyPack/Plugin.cs#L1-L199)

### 21-WorkflowTemplate
Purpose: Demonstrates a complete business workflow using WorkflowTemplate with roles, timeouts, and transitions.

Key concepts:
- Full state machine flow with realistic stages and terminal states.
- Multiple transitions with async Condition and Action delegates.
- RoleDefinitions with MinCount/MaxCount constraints.
- RequiredRoles for declarative role-based gating.
- TimeoutDays for stale-state detection.
- InjectTransitions to extend existing workflows.

Practical usage patterns:
- Model multi-stage processes with clear entry/exit conditions.
- Use stage outputs to record results and timestamps.
- Leverage metadata for cross-stage decision-making.

Anti-patterns:
- Complex monolithic conditions; split into smaller reusable checks.
- Ignoring timeouts; ensure timely transitions or escalation logic.

Migration guide:
- From simple workflow (05) to comprehensive business process (21): add roles, coverage thresholds, and staged outputs.

```mermaid
stateDiagram-v2
[*] --> Submitted
Submitted --> Screening : "BeginScreening"
Screening --> Testing : "PassScreening"
Screening --> Rejected : "FailScreening"
Testing --> Approved : "ApprovePlugin"
Testing --> Rejected : "FailTesting"
Approved --> [*]
Rejected --> [*]
```

**Diagram sources**
- [21-WorkflowTemplate/Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)

**Section sources**
- [21-WorkflowTemplate/Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)

### 22-CSSourceMode
Purpose: Demonstrates loading a plugin from raw .cs source files instead of a pre-compiled DLL.

Key concepts:
- When no DLL is found, PluginLoader enters CS source mode.
- cs.txt whitelist selects which .cs files to compile.
- Compilation via restricted mode; scan with forbidden reference checks.
- Functionally equivalent to DLL-loaded plugins once compiled.

Practical usage patterns:
- Use cs.txt to selectively include files.
- Prefer DLL mode for production due to performance and lack of Roslyn overhead.

Anti-patterns:
- Including large helper files not listed in cs.txt expecting compilation.
- Relying on CS source mode for deployment.

Migration guide:
- From CS source mode (development iteration) to DLL mode (production deployment).

```mermaid
flowchart TD
A["PluginLoader scans directory"] --> B{"DLL found?"}
B --> |Yes| C["Standard DLL load path"]
B --> |No| D["Enter CS source mode"]
D --> E["Read cs.txt whitelist"]
E --> F["Compile selected .cs files via CompilationCore"]
F --> G["Scan with forbidden references"]
G --> H{"Scan passes?"}
H --> |Yes| I["Load assembly and find IPlugin"]
H --> |No| J["Reject plugin"]
I --> K["Instantiate CSSourceModePlugin"]
```

**Diagram sources**
- [22-CSSourceMode/Plugin.cs:1-112](file://PluginDemo/22-CSSourceMode/Plugin.cs#L1-L112)
- [22-CSSourceMode/cs.txt](file://PluginDemo/22-CSSourceMode/cs.txt)

**Section sources**
- [22-CSSourceMode/Plugin.cs:1-112](file://PluginDemo/22-CSSourceMode/Plugin.cs#L1-L112)
- [22-CSSourceMode/cs.txt](file://PluginDemo/22-CSSourceMode/cs.txt)

## Dependency Analysis
Plugins depend on core runtime components and may declare capabilities or use trusted assemblies. The following diagram shows representative relationships among demos and core components.

```mermaid
graph TB
subgraph "Core"
CH["CoreHost"]
CB["CoreHostBuilder"]
end
subgraph "Demos"
D01["01-MinimalPlugin"]
D02["02-TypeRegistryUsage"]
D03["03-ObjectFactoryUsage"]
D04["04-SafeSystemIO"]
D05["05-WorkflowPlugin"]
D06["06-TrustedDependency"]
D13["13-CapabilityNetwork"]
D14["14-CapabilityFileIO"]
D19["19-TickObject"]
D20["20-SpeedyPack"]
D21["21-WorkflowTemplate"]
D22["22-CSSourceMode"]
end
D01 --> CH
D02 --> CH
D03 --> CH
D04 --> CH
D05 --> CH
D06 --> CH
D13 --> CH
D14 --> CH
D19 --> CH
D20 --> CH
D21 --> CH
D22 --> CH
CH --> CB
```

**Diagram sources**
- [CoreHost.cs:1-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L191)
- [CoreHostBuilder.cs:164-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L164-L191)

**Section sources**
- [CoreHost.cs:1-191](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L191)
- [CoreHostBuilder.cs:164-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L164-L191)

## Performance Considerations
- Prefer SpeedyPack for structured storage: built-in caching, WAL, and transactions reduce overhead and improve reliability.
- Use TickObject for periodic tasks: deterministic scheduling and circuit breaker prevent runaway CPU usage.
- Avoid heavy work in OnLoad/OnStart: keep initialization fast; defer expensive operations to background tasks or lazy initialization.
- Limit capability scope: declare only required capabilities to minimize attack surface and scanning overhead.
- Prefer trusted assemblies for complex serialization needs to avoid reinventing secure parsing logic.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Plugin rejected by security scanner:
  - Ensure required capabilities are declared with clear Reasons (see 13/14).
  - Verify cs.txt contents for CS source mode (see 22).
- Unexpected behavior in workflows:
  - Review transition priorities and conditions; ensure RequiredRoles are satisfied.
  - Check timeout configurations and stale-state handling.
- Periodic tasks not firing:
  - Confirm TickObject registration and intervals; verify circuit breaker status.
- Storage inconsistencies:
  - Use transactions for atomic updates; dispose SpeedyPack instances promptly.

**Section sources**
- [13-CapabilityNetwork/Plugin.cs:1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [14-CapabilityFileIO/Plugin.cs:1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [22-CSSourceMode/Plugin.cs:1-112](file://PluginDemo/22-CSSourceMode/Plugin.cs#L1-L112)
- [19-TickObject/Plugin.cs:1-195](file://PluginDemo/19-TickObject/Plugin.cs#L1-L195)
- [20-SpeedyPack/Plugin.cs:1-199](file://PluginDemo/20-SpeedyPack/Plugin.cs#L1-L199)
- [21-WorkflowTemplate/Plugin.cs:1-349](file://PluginDemo/21-WorkflowTemplate/Plugin.cs#L1-L349)

## Conclusion
These 22 plugin demonstrations cover the essential patterns and advanced scenarios for building robust, secure, and high-performance plugins within the SiliconLife ecosystem. By adhering to lifecycle best practices, leveraging capabilities judiciously, adopting structured storage, and modeling workflows declaratively, developers can create reliable extensions that integrate seamlessly with the host runtime.

[No sources needed since this section summarizes without analyzing specific files]
# System Design Principles

<cite>
**Referenced Files in This Document**
- [README.md](file://README.md)
- [architecture.md](file://docs/en/architecture.md)
- [security.md](file://docs/en/security.md)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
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
This document explains Silicon Life Collective’s core design principles and architecture: a microkernel pattern with plugin-based extensibility, a single-process runtime, and a dual-version deployment model (Default vs Fast). It details the separation of concerns across Core, Common, App, and Fast layers; system boundaries; component isolation strategies; and key decisions such as dynamic compilation via Roslyn and a permission-based security model.

## Project Structure
The repository is organized into layered packages that enforce clear responsibilities:
- Core: Microkernel runtime, service locator, scheduling, tooling, executors, security primitives, and dynamic compilation infrastructure.
- Common: Shared implementations for AI clients, calendars, localization, tools, web view abstraction, and default security callbacks.
- App: Application-specific integrations including Web UI, IM provider, help, and platform-agnostic controllers/views.
- Default: Console host wiring using file-system storage and console logging.
- Fast: Desktop host wiring using SpeedyPack storage, tray/status window, and optimized logging.

```mermaid
graph TB
subgraph "Core"
CL["CoreHost / Builder"]
SL["ServiceLocator"]
PL["PluginLoader"]
DM["DynamicBeingLoader"]
SS["SecurityScanner"]
PM["PermissionManager"]
PSF["PermissionedStreamFactory"]
end
subgraph "Common"
AIC["AI Clients & Factories"]
CAL["Calendar System"]
LOC["Localization"]
TOLS["Tools"]
WV["WebView Abstraction"]
end
subgraph "App"
WEB["Web Host / Router / Controllers"]
IM["IM Provider"]
end
subgraph "Default"
DProg["Console Program"]
DFST["Filesystem Storage"]
end
subgraph "Fast"
FProg["Desktop Program"]
SPK["SpeedyPack Storage"]
end
DProg --> CL
FProg --> CL
CL --> SL
CL --> PL
CL --> DM
CL --> PM
CL --> PSF
DProg --> WEB
FProg --> WEB
WEB --> IM
DProg --> DFST
FProg --> SPK
AIC --> CL
TOLS --> CL
WV --> CL
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

**Section sources**
- [README.md:1-49](file://README.md#L1-L49)
- [architecture.md:1-800](file://docs/en/architecture.md#L1-L800)

## Core Components
- Microkernel host: CoreHost orchestrates lifecycle, registers services, starts MainLoop, and manages plugins and IM.
- Service Locator: Thread-safe singleton registry for core services and per-being PermissionManager instances.
- Plugin Loader: Discovers and loads plugins from configured directories with strict metadata scanning and capability-based allowances.
- Dynamic Being Loader: Manages encrypted, dynamically compiled custom being types and permission callbacks.
- Security Scanner: Static analysis of source code to detect dangerous patterns and validate allowed assembly references.
- Permission Manager: Per-being permission evaluation with frequency cache, callback, curator ask handler, and global ACL fallback.
- Permissioned Stream Factory: Secure stream creation enforcing path-level permissions.

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)

## Architecture Overview
Silicon Life Collective follows a microkernel architecture:
- The kernel (Core) provides minimal but essential capabilities: lifecycle, service discovery, scheduling, security, and extensibility points.
- Features are added via plugins and by composing application-specific components in Default/Fast hosts.
- All external I/O flows through executors and permission checks, ensuring a strong security boundary.

```mermaid
sequenceDiagram
participant User as "User"
participant Web as "Web UI"
participant IM as "IMProvider"
participant Host as "CoreHost"
participant PM as "PermissionManager"
participant Exec as "Executor"
participant Store as "Storage"
User->>Web : "Send message / request"
Web->>IM : "Route via IMProvider"
IM->>Host : "Deliver to being manager"
Host->>PM : "CheckPermission(type, resource)"
alt Allowed
PM-->>Host : "Allowed"
Host->>Exec : "Execute operation"
Exec->>Store : "Read/Write via secure channel"
Exec-->>Host : "Result"
Host-->>Web : "Response"
else AskUser
PM-->>Host : "AskUser"
Host->>IM : "Prompt user"
IM-->>Host : "Decision + cache option"
Host->>PM : "Record decision"
Host->>Exec : "Execute operation"
Exec->>Store : "Read/Write via secure channel"
Exec-->>Host : "Result"
Host-->>Web : "Response"
else Denied
PM-->>Host : "Denied"
Host-->>Web : "Error response"
end
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

## Detailed Component Analysis

### Microkernel Host and Lifecycle
- CoreHost builds and wires services via CoreHostBuilder, registers them in ServiceLocator, starts MainLoop, initializes MemoryFadeService, notifies plugins, and optionally starts IMManager.
- Graceful shutdown cancels tokens, stops MainLoop, awaits IMManager, clears ServiceLocator, and unloads plugins.

```mermaid
classDiagram
class CoreHost {
+StartAsync()
+StopAsync()
+ChatSystem
+IMManager
+BeingManager
+Config
+Storage
}
class CoreHostBuilder {
+SetConfig()
+SetStorage()
+SetTimeStorage()
+SetChatSystem()
+SetAuditLogger()
+SetGlobalACL()
+SetIMProvider()
+SetIMManager()
+SetBeingFactory()
+SetDynamicBeingLoader()
+SetTokenUsageAuditManager()
+SetStreamCancellationManager()
+Build()
}
class ServiceLocator {
+Register<T>()
+Get<T>()
+RegisterPermissionManager()
+GetPermissionManager()
+Clear()
}
CoreHostBuilder --> CoreHost : "builds"
CoreHost --> ServiceLocator : "registers services"
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [CoreHostBuilder.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L1-L192)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

### Plugin-Based Extensibility Model
- PluginLoader scans configured directories, supports both precompiled DLLs and CS source mode (compiles on-the-fly), enforces security rules, and manages lifecycle hooks (OnLoad/OnStart/OnStop/OnUnload).
- Capability declarations relax specific scan rules; trusted assemblies bypass certain checks; forbidden namespaces/types/members are blocked.

```mermaid
flowchart TD
Start(["LoadAll"]) --> ScanDirs["Scan plugin directories"]
ScanDirs --> FoundDLL{"DLL found?"}
FoundDLL -- "Yes" --> PreloadScan["Preload scan<br/>forbidden refs + trusted whitelist"]
PreloadScan --> Pass{"Passes?"}
Pass -- "No" --> Reject["Reject plugin"]
Pass -- "Yes" --> LoadAssembly["Load in isolated context"]
LoadAssembly --> Instantiate["Find IPlugin implementation"]
Instantiate --> OnLoad["Call OnLoad()"]
FoundDLL -- "No" --> SourceMode["Collect .cs files (whitelist or all)"]
SourceMode --> CompileRoslyn["Compile via Roslyn (restricted refs)"]
CompileRoslyn --> TempDll["Write temp DLL for scan"]
TempDll --> PreloadScan
OnLoad --> NotifyStarted["NotifyAllStarted()"]
NotifyStarted --> End(["Ready"])
```

**Diagram sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)

**Section sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)

### Single-Process Runtime and Dual-Version Architecture
- Both Default and Fast share the same kernel and composition logic; they differ in storage backends and host UX.
- Default: Console app, file-system JSON storage, suitable for safety-first scenarios.
- Fast: Desktop app with tray/status window, SpeedyPack in-memory storage with async batch persistence, optimized for high concurrency and low latency.

```mermaid
graph LR
Kernel["Core Kernel (CoreHost, ServiceLocator, Plugins)"]
Default["Default Host<br/>Console + Filesystem Storage"]
Fast["Fast Host<br/>Desktop + SpeedyPack Storage"]
Kernel --> Default
Kernel --> Fast
```

**Diagram sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [architecture.md:1-800](file://docs/en/architecture.md#L1-L800)

**Section sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [architecture.md:1-800](file://docs/en/architecture.md#L1-L800)

### Separation of Concerns Across Layers
- Core: Microkernel, scheduling, security primitives, executors, dynamic compilation, tool framework.
- Common: Cross-cutting features (AI clients, calendars, localization, tools, WebView abstraction).
- App: Web UI, IM provider, help, controllers/views.
- Default/Fast: Host wiring and storage selection.

```mermaid
graph TB
Core["Core"]
Common["Common"]
App["App"]
Default["Default"]
Fast["Fast"]
Default --> Core
Default --> Common
Default --> App
Fast --> Core
Fast --> Common
Fast --> App
```

[No sources needed since this section doesn't analyze specific files]

### Dynamic Compilation via Roslyn and Self-Evolution
- DynamicBeingLoader reads encrypted code, validates allowed references, compiles via Roslyn, and replaces the running type atomically.
- SecurityScanner performs static analysis to block dangerous patterns; CodeEncryption secures persisted code with AES-256 keyed by being GUID.

```mermaid
sequenceDiagram
participant Curator as "Curator"
participant DBL as "DynamicBeingLoader"
participant SS as "SecurityScanner"
participant CE as "CodeEncryption"
participant Mgr as "BeingManager"
Curator->>DBL : "SaveBeingCode(guid, storage, source)"
DBL->>SS : "Scan(source)"
SS-->>DBL : "Passed/Failed"
alt Passed
DBL->>CE : "Encrypt(source, guid)"
CE-->>DBL : "Encrypted bytes"
DBL->>Mgr : "Persist encrypted code"
else Failed
DBL-->>Curator : "Reject save"
end
Curator->>DBL : "LoadBeingType(guid, storage)"
DBL->>CE : "Decrypt -> source"
DBL->>SS : "Validate references"
DBL->>DBL : "Compile via Roslyn"
DBL-->>Mgr : "ReplaceBeing(new Type)"
```

**Diagram sources**
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)

**Section sources**
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)

### Permission-Based Security Model
- Executors are the sole path for I/O; each executor enforces per-being permission checks.
- PermissionManager evaluates requests with priority: frequency cache → callback → curator ask handler or global ACL.
- PermissionedStreamFactory ensures file access goes through explicit permission checks.

```mermaid
flowchart TD
Enter(["CheckPermission(callerId, type, resource)"]) --> Cache["Query Frequency Cache"]
Cache --> |Hit| ReturnCache["Return cached result"]
Cache --> |Miss| Callback["Invoke IPermissionCallback"]
Callback --> |Allowed/Denied| ReturnCB["Return result"]
Callback --> |AskUser| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser()"]
Ask --> Record["Record decision + cache option"]
Record --> ReturnAsk["Return decision"]
Branch --> |No| ACL["GlobalACL.Query()"]
ACL --> ReturnACL["Return ACL result"]
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [PermissionedStreamFactory.cs:1-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L1-L779)
- [security.md:1-382](file://docs/en/security.md#L1-L382)

## Dependency Analysis
- Core depends on no host-specific implementations; it exposes interfaces and abstractions.
- Common implements shared functionality used by both Default and Fast.
- App integrates Web UI and IM providers, depending on Core and Common.
- Default and Fast depend on Core, Common, and App, selecting storage and UI specifics.

```mermaid
graph TB
Core["Core"]
Common["Common"]
App["App"]
Default["Default"]
Fast["Fast"]
Default --> Core
Default --> Common
Default --> App
Fast --> Core
Fast --> Common
Fast --> App
```

**Diagram sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

**Section sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

## Performance Considerations
- Fast version uses SpeedyPack in-memory storage with asynchronous batch persistence, achieving significant read/write performance improvements over file-based JSON storage.
- Scheduling isolates execution per being with timeouts and circuit breakers to prevent monopolization and cascading failures.
- Executors run on independent threads with queues and timeouts, improving throughput and fault isolation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If a plugin fails to load, review security scan violations and capability declarations; ensure only allowed references are used.
- If dynamic compilation fails, verify allowed assembly references and check static analysis results; inspect encryption/decryption errors tied to being GUID.
- For permission prompts not appearing, confirm IM provider wiring and ask handler registration; verify frequency cache behavior and Global ACL rules.

**Section sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

## Conclusion
Silicon Life Collective’s architecture centers on a robust microkernel with strong isolation, extensibility, and security. The dual-version approach balances simplicity and performance while maintaining consistent semantics. Dynamic compilation enables self-evolution safely, and the permission-based model ensures controlled access to sensitive resources. Together, these principles deliver a secure, scalable, and extensible runtime for autonomous AI agents.
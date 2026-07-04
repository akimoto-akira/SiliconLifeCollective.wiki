# Architecture Overview

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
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
This document describes the high-level architecture of Silicon Life Collective’s system design. It focuses on:
- Microkernel pattern with a minimal core and extensible plugins
- Single-process runtime model driven by a main loop
- Separation of concerns across Core, Common, App, and Fast layers
- Data flow from user input through AI processing to tool execution
- Key architectural decisions: dynamic compilation via Roslyn, permission-based security model, and storage abstraction
- Technology stack choices and trade-offs

## Project Structure
The repository is organized into layered assemblies:
- Core: microkernel runtime, service locator, main loop, plugin loader, security, chat, AI context, tools, workflows, and storage abstractions
- Common: shared implementations for AI clients, calendars, localization, tools, web view, and silicon being base utilities
- App: application-specific features such as Web UI, IM provider, help, and app-scoped tools
- Default: default bootstrapping using file-system storage and console logging
- Fast: performance-oriented bootstrapping using SpeedyPack storage and Avalonia tray UI
- PluginDemo: example plugins demonstrating capabilities and security rules

```mermaid
graph TB
subgraph "Runtime"
CL["CoreHost"]
ML["MainLoop"]
SL["ServiceLocator"]
end
subgraph "App Layer"
APP["SiliconLife.App (Web UI, IM, Tools)"]
DEF["SiliconLife.Default (File Storage)"]
FAST["SiliconLife.Fast (SpeedyPack + Tray)"]
end
subgraph "Common"
COM["SiliconLife.Common (AI Clients, Tools, WebView)"]
end
subgraph "Core"
CORE["SiliconLife.Core (Microkernel)"]
end
PL["PluginLoader"] --> CL
CL --> ML
CL --> SL
DEF --> CL
FAST --> CL
APP --> CL
COM --> CORE
CORE --> SL
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)

**Section sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

## Core Components
- CoreHost: owns lifecycle, registers services, starts MainLoop, manages IM manager and plugin lifecycle
- MainLoop: single-process tick engine with watchdog, circuit breaker, pre/post tick hooks, and BeingManager integration
- ServiceLocator: thread-safe singleton registry for services, per-being PermissionManager instances, and tool assembly discovery
- PluginLoader: scans directories, loads IPlugin implementations, enforces security rules, supports CS source mode with Roslyn
- PermissionManager: per-being permission evaluation with frequency cache, callback chain, curator ask handler, and GlobalACL fallback
- DynamicBeingLoader: secure compile/load pipeline for custom being code and permission callbacks
- ChatSystem: session management, message persistence, pending messages, broadcast channels
- ContextManager: AI request builder, token-budget trimming, tool call loop orchestration, memory/knowledge injection
- Storage Abstraction: IStorage interface with FileSystemStorage implementation; Fast uses SpeedyPack-backed storage

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)

## Architecture Overview
The system follows a microkernel pattern:
- CoreHost initializes and wires subsystems, then delegates runtime control to MainLoop
- MainLoop drives periodic ticks, orchestrates beings, and enforces timeouts and resilience
- ServiceLocator provides centralized access to services and per-being contexts
- Plugins extend behavior safely via capability declarations and static analysis
- Two runtimes share the same core: Default (console + file storage) and Fast (tray + SpeedyPack)

```mermaid
sequenceDiagram
participant User as "User"
participant WebUI as "Web UI (App)"
participant IM as "IMManager"
participant Host as "CoreHost"
participant Loop as "MainLoop"
participant Being as "SiliconBeingBase"
participant Ctx as "ContextManager"
participant AI as "IAIClient"
participant Tools as "ToolManager"
participant Perm as "PermissionManager"
participant Store as "IStorage"
User->>WebUI : Send message / request
WebUI->>IM : Deliver message
IM->>Host : Enqueue via ChatSystem
Host->>Loop : StartAsync()
Loop->>Being : Tick(deltaTime)
Being->>Ctx : BuildRequest()
Ctx->>AI : Call API (with tools)
AI-->>Ctx : Response or ToolCalls
alt ToolCalls
Ctx->>Tools : Execute tools
Tools->>Perm : CheckPermission(...)
Perm-->>Tools : Allowed/Denied/AskUser
Tools-->>Ctx : Results
Ctx->>AI : Continue with results
end
Ctx->>Store : Persist messages/context
Ctx-->>Being : Final response
Being-->>IM : Reply
IM-->>WebUI : Stream/POST result
WebUI-->>User : Display output
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)

## Detailed Component Analysis

### CoreHost and Bootstrapping
CoreHost coordinates initialization:
- Registers services into ServiceLocator (ChatSystem, IMManager, BeingManager, ACL, factories)
- Starts MainLoop and MemoryFadeService
- Loads plugins and notifies lifecycle events
- Manages graceful shutdown and cleanup

Bootstrappers:
- Default: configures file-based storage, logging, project manager, workflow engine, knowledge network, and web server
- Fast: configures SpeedyPack storage, tray UI, and similar services with performance-focused defaults

```mermaid
classDiagram
class CoreHost {
+StartAsync()
+StopAsync()
+Config
+Storage
+IMManager
+BeingManager
}
class MainLoop {
+Start()
+Stop()
+Register(tickObject)
+SetConfig(config)
+BeingManager
}
class ServiceLocator {
+Register<T>(service)
+Get<T>()
+Clear()
+TypeRegistry
+ObjectFactory
}
class Program_Default
class Program_Fast
Program_Default --> CoreHost : "builds & starts"
Program_Fast --> CoreHost : "builds & starts"
CoreHost --> ServiceLocator : "registers services"
CoreHost --> MainLoop : "starts"
```

**Diagram sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

**Section sources**
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)

### MainLoop: Single-Process Runtime Engine
MainLoop implements:
- A background thread running a tight loop with deltaTime
- Pre/post tick callbacks and priority-sorted TickObjects
- Circuit breaker to skip failing tick objects temporarily
- Watchdog thread that monitors heartbeat and restarts the main thread if hung
- Integration with BeingManager for per-being scheduling

```mermaid
flowchart TD
Start(["Start"]) --> Init["Initialize threads<br/>and heartbeats"]
Init --> Loop{"IsRunning?"}
Loop --> |Yes| Tick["ExecuteTick(deltaTime)"]
Tick --> Pre["Run pre-tick callbacks"]
Pre --> BeingTick["BeingManager.Tick(deltaTime)"]
BeingTick --> Objects["For each TickObject:<br/>timeout + circuit breaker"]
Objects --> Post["Run post-tick callbacks"]
Post --> Loop
Loop --> |No| Stop(["Stop"])
```

**Diagram sources**
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)

**Section sources**
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)

### ServiceLocator: Central Registry
ServiceLocator provides:
- Singleton registration and retrieval of services
- Per-being PermissionManager mapping
- Additional tool assembly scanning for discovery
- Clearing on shutdown

```mermaid
classDiagram
class ServiceLocator {
-Dictionary<Type, object> _services
-Dictionary<Guid, PermissionManager> _permissionManagers
-List<Assembly> _toolAssemblies
+Register<T>(T)
+Get<T>() T?
+RegisterPermissionManager(Guid, PermissionManager)
+GetPermissionManager(Guid) PermissionManager?
+RegisterToolAssembly(Assembly)
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

**Section sources**
- [ServiceLocator.cs:1-206](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L206)

### Plugin System and Security Model
PluginLoader:
- Scans configured directories for DLLs or CS source
- For DLLs: collects trusted TypeRefs, performs multi-pass metadata scan, enforces forbidden namespaces/types/members, checks #US string heap, and audits capability declarations
- For CS source: compiles via Roslyn once, writes temp DLL for scanning, then instantiates IPlugin
- Supports transitive exemptions for whitelisted open-source libraries

```mermaid
flowchart TD
Scan(["LoadAll"]) --> Find["Find plugin dirs"]
Find --> Mode{"DLL or CS Source?"}
Mode --> |DLL| LoadDLL["LoadAssembly + find IPlugin"]
Mode --> |CS| Compile["Roslyn compile -> bytes + Assembly"]
Compile --> Temp["Write temp DLL"]
Temp --> ScanRules["ScanForbiddenReferences"]
LoadDLL --> ScanRules
ScanRules --> Pass{"Passed?"}
Pass --> |No| Reject["Reject plugin"]
Pass --> |Yes| Instantiate["Instantiate IPlugin + OnLoad"]
Instantiate --> Done(["Loaded"])
```

**Diagram sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)

**Section sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)

### Permission-Based Security Model
PermissionManager evaluates requests with a clear priority chain:
1. Frequency cache (high-frequency user decisions)
2. Domain-specific callback (IPermissionCallback)
3. Curator vs non-curator branching:
   - Curator: AskUser via IPermissionAskHandler (IM inquiry), with caching options
   - Non-curator: GlobalACL query, else deny by default

```mermaid
flowchart TD
Enter(["CheckPermission(callerId, type, resource)"]) --> Cache["Query frequency cache"]
Cache --> Cached{"Cached result?"}
Cached --> |Yes| AuditCache["AuditLog + return"]
Cached --> |No| Callback["Evaluate via callback"]
Callback --> CBResult{"Callback != AskUser?"}
CBResult --> |Yes| AuditCB["AuditLog + return"]
CBResult --> |No| Branch{"IsCurator?"}
Branch --> |Yes| Ask["AskUser via handler"]
Ask --> Record["Record decision + cache"]
Record --> ReturnAsk["Return decision"]
Branch --> |No| ACL["GlobalACL.Query"]
ACL --> ACLRes{"Has rule?"}
ACLRes --> |Yes| AuditACL["AuditLog + return"]
ACLRes --> |No| Deny["Deny by default"]
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

### Dynamic Compilation via Roslyn
Two paths enable dynamic code:
- Plugin CS source mode: PluginLoader compiles and scans before loading
- Being self-modification: DynamicBeingLoader encrypts/decrypts and compiles being code and permission callbacks, with reference validation and optional preview/activation flows exposed via DynamicCompileTool

```mermaid
sequenceDiagram
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Store as "IStorage"
participant Manager as "SiliconBeingManager"
Tool->>Loader : CompileBeing(sourceCode, beingId)
Loader-->>Tool : CompilationResult
alt Save
Tool->>Store : Write encrypted code
Tool->>Manager : ReplaceBeing(compiledType)
end
```

**Diagram sources**
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)

**Section sources**
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)

### Storage Abstraction
IStorage defines a key-value store with JSON serialization and directory-like listing. Implementations:
- FileSystemStorage: maps keys to files, supports .md raw text and single-line JSON records
- Fast runtime uses SpeedyPack-backed storages registered via factories in ServiceLocator

```mermaid
classDiagram
class IStorage {
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
}
class FileSystemStorage {
-string _baseDirectory
+Read<T>(key) T[]
+Write<T>(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable<string>
}
IStorage <|.. FileSystemStorage
```

**Diagram sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)

**Section sources**
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)

### AI Processing Flow and Tool Execution
ContextManager builds AI requests with layered context and token-budget trimming, executes tool calls, and persists outcomes.

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant Ctx as "ContextManager"
participant Chat as "ChatSystem"
participant AI as "IAIClient"
participant Tools as "ToolManager"
participant Perm as "PermissionManager"
participant Store as "ITimeStorage"
Being->>Ctx : Create(session/timer/task)
Ctx->>Chat : GetPendingMessages()
Ctx->>Ctx : BuildRequest() with token budget
Ctx->>AI : Request(messages, tools)
AI-->>Ctx : Response or ToolCalls
alt ToolCalls
Ctx->>Tools : Execute(toolCall)
Tools->>Perm : CheckPermission(type, resource)
Perm-->>Tools : Decision
Tools-->>Ctx : Result
Ctx->>AI : Continue with results
end
Ctx->>Chat : AddMessage(result)
Ctx->>Store : Persist audit/token usage
```

**Diagram sources**
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

**Section sources**
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)

## Dependency Analysis
High-level dependencies:
- Program entry points depend on CoreHost and register storage, logging, and UI providers
- CoreHost depends on ServiceLocator, MainLoop, and optional IMManager
- MainLoop depends on BeingManager and registered TickObjects
- PluginLoader depends on Roslyn and PE metadata readers
- PermissionManager depends on GlobalACL and IPermissionAskHandler
- DynamicBeingLoader depends on CompilationCore and SecurityScanner
- ChatSystem depends on ITimeStorage
- ContextManager depends on IAIClient, ToolManager, and ServiceLocator

```mermaid
graph LR
Program["Program (Default/Fast)"] --> CoreHost
CoreHost --> ServiceLocator
CoreHost --> MainLoop
CoreHost --> IMManager
MainLoop --> BeingManager
PluginLoader --> CoreHost
PermissionManager --> GlobalACL
PermissionManager --> IPermissionAskHandler
DynamicBeingLoader --> CompilationCore
DynamicBeingLoader --> SecurityScanner
ChatSystem --> ITimeStorage
ContextManager --> IAIClient
ContextManager --> ToolManager
ContextManager --> ServiceLocator
```

**Diagram sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)

**Section sources**
- [Program.cs (Default):1-413](file://src/SiliconLife.Default/Program.cs#L1-L413)
- [Program.cs (Fast):1-601](file://src/SiliconLife.Fast/Program.cs#L1-L601)
- [CoreHost.cs:1-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L1-L192)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)

## Performance Considerations
- MainLoop watchdog and circuit breaker protect against hangs and cascading failures
- Token-budget trimming reduces API costs and latency by prioritizing essential context
- SpeedyPack storage in Fast runtime minimizes disk overhead and improves throughput
- Pre/post tick callbacks allow lightweight housekeeping without blocking the main loop
- Permission frequency cache reduces repeated prompts and IO

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Plugin load failures: review security scan violations and capability declarations; ensure only one IPlugin implementation per plugin
- Hung main loop: check watchdog logs and heartbeat updates; verify long-running operations update heartbeat
- Permission denied unexpectedly: inspect frequency cache entries, callback logic, and GlobalACL rules; confirm curator ask handler wiring
- Dynamic compilation errors: validate allowed references and encryption keys; use preview actions to diagnose issues
- Storage issues: verify base directory existence and key path normalization; ensure correct factory registrations

**Section sources**
- [PluginLoader.cs:1-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L1-L800)
- [MainLoop.cs:1-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L1-L399)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)
- [FileSystemStorage.cs:1-173](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L1-L173)

## Conclusion
Silicon Life Collective’s architecture combines a robust microkernel with a resilient single-process runtime, enabling safe extensibility through plugins and dynamic code while maintaining strong security boundaries. The separation across Core, Common, App, and Fast layers promotes modularity and performance tuning. The permission model, token-aware AI context building, and storage abstraction provide a solid foundation for scalable, secure, and user-friendly AI-driven applications.
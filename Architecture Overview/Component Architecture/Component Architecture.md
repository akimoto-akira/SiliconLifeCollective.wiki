# Component Architecture

<cite>
**Referenced Files in This Document**
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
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
This document describes the component architecture of Silicon Life Collective with a focus on CoreHost, MainLoop, ServiceLocator, and their interactions. It explains the component hierarchy, dependency relationships, communication patterns, service registration and discovery mechanisms, lifecycle management, and orchestration by CoreHost. It also provides system context diagrams that trace data flow from user input through AI processing to tool execution.

## Project Structure
At runtime, the application is orchestrated by CoreHost, which wires services into a central ServiceLocator, starts a global MainLoop, and manages plugin loading and IM integration. The MainLoop drives periodic ticks for registered TickObject components (including SiliconBeingManager), which in turn coordinate AI reasoning via ContextManager and execute tools through ToolManager. ChatSystem persists and routes messages; IMManager bridges external channels into ChatSystem.

```mermaid
graph TB
subgraph "Runtime"
CH["CoreHost"]
SL["ServiceLocator"]
ML["MainLoop"]
SBM["SiliconBeingManager"]
CM["ContextManager"]
TM["ToolManager"]
CS["ChatSystem"]
IMM["IMManager"]
PL["PluginLoader"]
end
CH --> SL
CH --> ML
CH --> PL
CH --> IMM
ML --> SBM
SBM --> CM
CM --> CS
CM --> TM
IMM --> CS
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [ServiceLocator.cs:90-118](file://src/SiliconLife.Core/ServiceLocator.cs#L90-L118)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:106-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L106-L123)
- [ChatSystem.cs:28-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L35)
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [ServiceLocator.cs:90-118](file://src/SiliconLife.Core/ServiceLocator.cs#L90-L118)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:106-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L106-L123)
- [ChatSystem.cs:28-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L35)
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)

## Core Components
- CoreHost: Application root orchestrator. Builds configuration, registers services into ServiceLocator, starts MainLoop, loads plugins, and starts IMManager. Manages graceful shutdown.
- ServiceLocator: Thread-safe singleton registry for core services, per-being PermissionManager instances, and additional tool assemblies. Provides typed accessors and generic Get<T>.
- MainLoop: Global tick engine with watchdog, heartbeat, pre/post tick callbacks, circuit breaker protection for long-running ticks, and timeout enforcement.
- SiliconBeingManager: Orchestrates silicon beings’ lifecycle and ticking. Each being runs with its own runner enforcing timeouts and circuit breakers. Curator being gets priority.
- ContextManager: The “brain” of a being. Loads history, fetches unread messages, builds AI requests (with token-budget or legacy mode), executes tool call loops, records token usage, and persists results.
- ToolManager: Discovers and executes tools. Supports reflection-based scanning, scenario filtering, action-level permission filtering, and parameter conversion.
- ChatSystem: Central message hub managing single/group sessions, persistence via ITimeStorage, pending message tracking, and broadcast channels.
- IMManager: Bridges external IM providers into ChatSystem, queues messages per channel, and streams updates back to clients.
- PluginLoader: Loads plugins from directories (DLL or CS source), enforces security rules, exposes plugin list for tool discovery, and notifies lifecycle hooks.

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:90-118](file://src/SiliconLife.Core/ServiceLocator.cs#L90-L118)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:245-310](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L310)
- [ChatSystem.cs:28-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L35)
- [IMManager.cs:37-46](file://src/SiliconLife.Core/IM/IMManager.cs#L37-L46)
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)

## Architecture Overview
The host bootstraps services, initializes the tick loop, and integrates messaging. Beings are ticked periodically; each tick triggers ContextManager to reason over recent messages and execute tools as needed. Results are persisted and streamed back to users via IMManager.

```mermaid
sequenceDiagram
participant User as "User"
participant IM as "IMManager"
participant CS as "ChatSystem"
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant CM as "ContextManager"
participant TM as "ToolManager"
User->>IM : Send message
IM->>CS : AddMessage(senderId, channelId, content)
Note over CS : Session created/updated, message persisted
ML->>SBM : Tick(deltaTime)
SBM->>CM : Build request + process
CM->>TM : Execute tool(s) if requested
TM-->>CM : ToolResult
CM-->>CS : Persist assistant/tool messages
CM-->>IM : Stream chunks / final response
IM-->>User : Deliver response
```

**Diagram sources**
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

## Detailed Component Analysis

### CoreHost Orchestration
CoreHost composes the runtime:
- Registers ChatSystem, IMManager, BeingManager, AuditLogger, GlobalACL, factories, dynamic loader, token audit, stream cancellation, type/object registries, and PluginLoader into ServiceLocator.
- Starts MainLoop and registers MemoryFadeService.
- Starts IMManager after MainLoop is running.
- On shutdown, signals cancellation, stops MainLoop, awaits IM manager, clears ServiceLocator, unloads plugins.

```mermaid
flowchart TD
Start([StartAsync]) --> RegisterServices["Register services into ServiceLocator"]
RegisterServices --> StartMainLoop["Set config and start MainLoop"]
StartMainLoop --> RegisterFade["Register MemoryFadeService"]
RegisterFade --> NotifyPlugins["NotifyAllStarted()"]
NotifyPlugins --> StartIM["Start IMManager"]
StartIM --> Done([Running])
Done --> StopAsync["StopAsync"]
StopAsync --> Cancel["Cancel shutdown token"]
Cancel --> StopML["Stop MainLoop"]
StopML --> AwaitIM["Await IMManager task"]
AwaitIM --> ClearSL["Clear ServiceLocator"]
ClearSL --> UnloadPL["Unload all plugins"]
UnloadPL --> End([Stopped])
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [CoreHost.cs:166-190](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L166-L190)

### ServiceLocator Registration and Discovery
ServiceLocator acts as the central registry:
- Typed accessors expose ChatSystem, IMManager, BeingManager, etc.
- Generic Register<T>/Get<T> manage service instances.
- Per-being PermissionManager mapping keyed by GUID.
- Additional tool assembly registration for discovery by ToolManager.

```mermaid
classDiagram
class ServiceLocator {
+Register~T~(service)
+Get~T~() T?
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId) PermissionManager?
+UnregisterPermissionManager(beingId)
+RegisterToolAssembly(assembly)
+ToolAssemblies IReadOnlyList~Assembly~
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs:90-118](file://src/SiliconLife.Core/ServiceLocator.cs#L90-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [ServiceLocator.cs:195-204](file://src/SiliconLife.Core/ServiceLocator.cs#L195-L204)

**Section sources**
- [ServiceLocator.cs:90-118](file://src/SiliconLife.Core/ServiceLocator.cs#L90-L118)
- [ServiceLocator.cs:125-157](file://src/SiliconLife.Core/ServiceLocator.cs#L125-L157)
- [ServiceLocator.cs:165-189](file://src/SiliconLife.Core/ServiceLocator.cs#L165-L189)
- [ServiceLocator.cs:195-204](file://src/SiliconLife.Core/ServiceLocator.cs#L195-L204)

### MainLoop and TickObject Lifecycle
MainLoop runs a background thread with a watchdog:
- Heartbeat updated each tick; watchdog restarts main thread if hung.
- Pre/post tick callbacks executed around each tick.
- Circuit breaker skips objects exceeding consecutive timeouts.
- SiliconBeingManager is ticked directly without circuit breaker; it coordinates per-being runners.

```mermaid
flowchart TD
Enter([ExecuteTick]) --> CopyLists["Copy tickObjects, pre/post callbacks"]
CopyLists --> RunPre["Run pre-tick callbacks"]
RunPre --> TickBeing["Tick SiliconBeingManager"]
TickBeing --> ForEachTO["For each TickObject"]
ForEachTO --> CBCheck{"Circuit breaker tripped?"}
CBCheck --> |Yes| Skip["Skip object"]
CBCheck --> |No| Exec["ExecuteWithTimeout(Tick)"]
Exec --> Success{"Completed within timeout?"}
Success --> |Yes| ResetCount["Reset consecutive timeout count"]
Success --> |No| IncCount["Increment count"]
IncCount --> Threshold{">= MaxTimeoutCount?"}
Threshold --> |Yes| Trip["Trip circuit breaker (cooldown)"]
Threshold --> |No| NextObj["Next object"]
ResetCount --> NextObj
Trip --> NextObj
NextObj --> RunPost["Run post-tick callbacks"]
RunPost --> Exit([Done])
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [TickObject.cs:54-69](file://src/SiliconLife.Core/Runtime/TickObject.cs#L54-L69)

**Section sources**
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [TickObject.cs:54-69](file://src/SiliconLife.Core/Runtime/TickObject.cs#L54-L69)

### SiliconBeingManager and Being Execution
SiliconBeingManager:
- Maintains a list of beings and per-being runners.
- Prioritizes curator being.
- Executes each being’s Tick on a temporary thread with timeout and circuit breaker.
- Records performance metrics via MainLoop.PerformanceMonitor.

```mermaid
classDiagram
class SiliconBeingManager {
+RegisterBeing(being)
+UnregisterBeing(being)
+LoadPersistedBeings(factory) int
+GetBeing(id) SiliconBeingBase?
+GetAllBeings() SiliconBeingBase[]
#OnTick(deltaTime) void
}
class SiliconBeingRunner {
+Execute(deltaTime) bool
+IsCircuitBreakerTripped bool
+ResetIfNeeded() void
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
```

**Diagram sources**
- [SiliconBeingManager.cs:234-256](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L234-L256)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingManager.cs:47-103](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L103)

**Section sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingManager.cs:47-103](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L103)

### ContextManager AI Processing Flow
ContextManager:
- Loads history and unread messages, detects continuation needs.
- Builds AIRequest with layered context (system, scenario, knowledge, memory, project info).
- Uses token-budget trimming when model context window is known; otherwise uses legacy behavior.
- Executes tool calls iteratively until plain text response.
- Records token usage and persists messages.

```mermaid
sequenceDiagram
participant SBM as "SiliconBeingManager"
participant CM as "ContextManager"
participant CS as "ChatSystem"
participant TM as "ToolManager"
participant IAIC as "IAIClient"
SBM->>CM : Process (session/timer/task)
CM->>CS : LoadHistoryMessages()
CM->>CS : FetchUnreadMessages()
CM->>CM : BuildRequest(scenario, projectId)
CM->>IAIC : Request(messages, tools)
alt Tool calls returned
CM->>TM : ExecuteTool(name, params)
TM-->>CM : ToolResult
CM->>CS : Persist assistant/tool messages
CM->>IAIC : Continue with results
else Plain text response
CM->>CS : Persist assistant message
CM-->>SBM : Done
end
```

**Diagram sources**
- [ContextManager.cs:106-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L106-L123)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)

**Section sources**
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)

### ToolManager Discovery and Execution
ToolManager:
- Scans assemblies (including plugin assemblies via ServiceLocator.PluginLoader) for ITool implementations.
- Filters by scenario and per-being ToolAction permissions.
- Converts JsonElement parameters to native types before invoking tools.
- Records execution outcomes to being memory.

```mermaid
flowchart TD
Scan["ScanAssembly / ScanAllPluginAssemblies"] --> Register["RegisterTool(tool)"]
Register --> Definitions["GetToolDefinitions(...)"]
Definitions --> FilterActions["Filter action enums by permissions"]
FilterActions --> Execute["ExecuteTool(name, params, being, projectId)"]
Execute --> Record["Record result to memory"]
```

**Diagram sources**
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)
- [ToolManager.cs:245-310](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L310)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)
- [ToolManager.cs:245-310](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L310)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### IMManager Integration
IMManager:
- Subscribes to provider events and enqueues incoming messages per channel.
- Dequeues and adds messages to ChatSystem to trigger AI processing.
- Streams tool updates and final responses back to clients.

```mermaid
sequenceDiagram
participant Provider as "IIMProvider"
participant IMM as "IMManager"
participant CS as "ChatSystem"
Provider-->>IMM : MessageReceived(e)
IMM->>IMM : Enqueue(channelId, msg)
IMM->>IMM : ProcessNextMessage(channelId)
IMM->>CS : AddMessage(senderId, channelId, content)
Note over CS : Triggers AI processing via being tick
IMM-->>Provider : SendStreamChunkAsync / SendToolUpdateAsync
```

**Diagram sources**
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [IMManager.cs:128-166](file://src/SiliconLife.Core/IM/IMManager.cs#L128-L166)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)

**Section sources**
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [IMManager.cs:128-166](file://src/SiliconLife.Core/IM/IMManager.cs#L128-L166)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)

### PluginLoader Security and Discovery
PluginLoader:
- Loads plugins from configured directories (DLL or CS source).
- Performs static analysis and metadata scanning to enforce security rules.
- Exposes loaded plugins for ToolManager to discover tool implementations.
- Notifies lifecycle hooks (OnStart/OnStop/OnUnload).

```mermaid
flowchart TD
Init["Configure directories"] --> LoadAll["LoadAll()"]
LoadAll --> ForEachDir["For each directory"]
ForEachDir --> FindDllOrSource{"DLL exists?"}
FindDllOrSource --> |Yes| LoadFromDll["LoadPluginFromDirectory(dll)"]
FindDllOrSource --> |No| LoadFromSource["LoadPluginFromSource(cs)"]
LoadFromDll --> Security["ScanForbiddenReferences + capabilities"]
LoadFromSource --> Compile["CompileToBytesAndAssembly"]
Compile --> Security
Security --> Instantiate["Instantiate IPlugin and OnLoad()"]
Instantiate --> Notify["NotifyAllStarted() later"]
```

**Diagram sources**
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)
- [PluginLoader.cs:87-154](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L87-L154)
- [PluginLoader.cs:216-306](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L216-L306)
- [PluginLoader.cs:313-391](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L313-L391)

**Section sources**
- [PluginLoader.cs:64-85](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L64-L85)
- [PluginLoader.cs:87-154](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L87-L154)
- [PluginLoader.cs:216-306](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L216-L306)
- [PluginLoader.cs:313-391](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L313-L391)

## Dependency Analysis
High-level dependencies among core components:

```mermaid
graph LR
CoreHost --> ServiceLocator
CoreHost --> MainLoop
CoreHost --> PluginLoader
CoreHost --> IMManager
MainLoop --> SiliconBeingManager
SiliconBeingManager --> ContextManager
ContextManager --> ChatSystem
ContextManager --> ToolManager
ToolManager --> ServiceLocator
IMManager --> ChatSystem
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:181-206](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L206)
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)

## Performance Considerations
- MainLoop watchdog and heartbeat prevent hangs; consider tuning watchdog timeout and tick timeout based on workload.
- Circuit breaker protects against repeated timeouts; adjust max timeout counts and cooldown durations in configuration.
- Token-budget trimming reduces API costs and latency; ensure IAIClient.ContextWindowTokens is set for optimal behavior.
- Tool execution parameter conversion avoids JSON overhead; keep tool schemas minimal where possible.
- Plugin scanning occurs at startup; minimize plugin size and avoid heavy initialization in OnLoad.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If AI does not respond to new messages, verify IMManager queueing and ChatSystem session creation. Check that IMManager enqueues messages and that ChatSystem.AddMessage is invoked.
- If being ticks hang, inspect MainLoop watchdog logs and circuit breaker status. Ensure UpdateHeartbeat is called during long operations.
- If tools fail due to invalid arguments, confirm ToolManager parameter conversion and schema alignment.
- If plugins do not load, review PluginLoader security scan violations and capability declarations.

**Section sources**
- [IMManager.cs:53-85](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L85)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [MainLoop.cs:203-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L203-L248)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [PluginLoader.cs:775-800](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L775-L800)

## Conclusion
CoreHost orchestrates a robust, extensible runtime: ServiceLocator centralizes service resolution, MainLoop guarantees resilient scheduling, and SiliconBeingManager drives AI reasoning and tool use. ContextManager implements a flexible, budget-aware AI pipeline, while ToolManager enables secure, permissioned tool execution. IMManager integrates external channels, and PluginLoader ensures safe extension loading. Together, these components form a cohesive architecture supporting scalable, secure, and observable AI-driven automation.

[No sources needed since this section summarizes without analyzing specific files]
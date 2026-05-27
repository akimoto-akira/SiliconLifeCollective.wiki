# Custom Agent Development

<cite>
**Referenced Files in This Document**
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [OllamaClient.cs](file://src/SiliconLife.Common/AI/OllamaClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Common/AI/DashScopeClient.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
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
This document explains how to develop custom silicon beings and extend the agent ecosystem in the SiliconLife project. It focuses on the DefaultSiliconBeing implementation as a reference example and the DefaultSiliconBeingFactory for agent instantiation. You will learn the development workflow for creating specialized agents with custom behaviors, personalities, and capabilities, along with deployment strategies, performance optimization, and testing approaches. Practical patterns for agent specialization, memory management, security, and maintainability are included.

## Project Structure
The agent ecosystem centers around the silicon being abstraction, a brain (ContextManager), AI clients, tool management, and permission control. Agents are orchestrated by the SiliconBeingManager, which ticks each being on a managed schedule with timeouts and circuit-breaker protection.

```mermaid
graph TB
subgraph "Agent Runtime"
SBM["SiliconBeingManager"]
Runner["SiliconBeingRunner"]
Being["SiliconBeingBase<br/>+ DefaultSiliconBeing"]
end
subgraph "Brain"
CM["ContextManager"]
end
subgraph "AI Layer"
IAIC["IAIClient"]
Ollama["OllamaClient"]
DashScope["DashScopeClient"]
end
subgraph "Capabilities"
TM["ToolManager"]
PM["PermissionManager"]
end
SBM --> Runner --> Being
Being --> CM
CM --> IAIC
IAIC --> Ollama
IAIC --> DashScope
Being --> TM
Being --> PM
```

**Diagram sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [DefaultSiliconBeing.cs:109-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L323)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

## Core Components
- DefaultSiliconBeing: The default agent body that orchestrates brain scenes, manages activity, and coordinates AI interactions and tool execution.
- DefaultSiliconBeingFactory: Creates and configures silicon beings, wiring storage, tools, permissions, timers, and memory.
- ISiliconBeingFactory: Interface contract for agent creation and discovery.
- SiliconBeingBase: Abstract base defining identity, storage, memory, tools, permissions, and the Tick lifecycle.
- SiliconBeingManager: Orchestrates agent lifecycle, ticking, timeouts, and dynamic compilation replacement.
- ContextManager: The “brain” that builds context, invokes AI, executes tools, and manages memory and token usage.
- AI Clients: OllamaClient and DashScopeClient implement IAIClient for function/tool calling and streaming.
- ToolManager: Discovers and registers tools, applies scenario/action permissions, and executes tools safely.
- PermissionManager: Enforces permission policies with callback, cache, and user ask handler.

**Section sources**
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

## Architecture Overview
The system separates concerns across agent bodies, brain logic, AI providers, tools, and permissions. Agents are persistent and stateful, with configurable AI clients and tool action permissions.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+bool IsCurator
+void SaveState()
+bool LoadState()
+void Tick(TimeSpan)
}
class DefaultSiliconBeing {
+BeingActivity CurrentActivity
+void ResetConsecutiveErrorCount()
+override void Tick(TimeSpan)
}
class ISiliconBeingFactory {
+CreateBeing(Guid, string) SiliconBeingBase
+LoadBeing(string) SiliconBeingBase?
+DiscoverPersistedBeingIds() IEnumerable~Guid~
}
class DefaultSiliconBeingFactory {
+CreateBeing(Guid, string) SiliconBeingBase
+LoadBeing(string) SiliconBeingBase?
+DiscoverPersistedBeingIds() IEnumerable~Guid~
}
class SiliconBeingManager {
+RegisterBeing(SiliconBeingBase)
+UnregisterBeing(SiliconBeingBase)
+LoadPersistedBeings(ISiliconBeingFactory)
+protected override void OnTick(TimeSpan)
}
class ContextManager {
+bool HasWork
+AIResponse GetResponse(...)
+Task~AIResponse~ GetResponseAsync(...)
+Task~AIResponse~ GetResponseStreamAsync(...)
}
class IAIClient {
<<interface>>
+Chat(AIRequest) AIResponse
+ChatAsync(AIRequest) Task~AIResponse~
+ChatStreamAsync(AIRequest, CancellationToken) IAsyncEnumerable~AIResponse~
}
class OllamaClient
class DashScopeClient
class ToolManager {
+RegisterTool(ITool)
+ScanAssembly(Assembly) int
+ScanAllPluginAssemblies() int
+GetToolDefinitions(...) ToolDefinition[]
+ExecuteTool(string, Dictionary, ...) ToolResult
}
class PermissionManager {
+CheckPermission(Guid, PermissionType, string) bool
+EvaluatePermission(Guid, PermissionType, string) PermissionResult
}
SiliconBeingBase <|-- DefaultSiliconBeing
ISiliconBeingFactory <|.. DefaultSiliconBeingFactory
SiliconBeingManager --> SiliconBeingBase : "ticks"
DefaultSiliconBeing --> ContextManager : "uses"
ContextManager --> IAIClient : "invokes"
IAIClient <|-- OllamaClient
IAIClient <|-- DashScopeClient
DefaultSiliconBeing --> ToolManager : "uses"
DefaultSiliconBeing --> PermissionManager : "uses"
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

## Detailed Component Analysis

### DefaultSiliconBeing: Agent Body and Tick Logic
DefaultSiliconBeing implements the agent body that:
- Detects trigger scenes across chat, timers, tasks, broadcasts, and memory compression.
- Chooses the highest-priority scene each tick and delegates to ContextManager for reasoning.
- Manages activity state, error handling, and recovery thresholds.
- Integrates AI client reconfiguration and fallback logic.

Key behaviors:
- Scene priority: AI config change > continuation > chat/group chat > timer > task > project > memory compression.
- Activity tracking: maps each scene to a BeingActivity value for UI and monitoring.
- Safety: circuit breaker and consecutive error thresholds prevent runaway processing.
- Group chat reply policy: respects mention semantics and skips replies when appropriate.

```mermaid
flowchart TD
Start(["Tick Entry"]) --> CheckConfig["Check AI config change"]
CheckConfig --> |Changed| Rebuild["Rebuild AI client"]
Rebuild --> ResetErr["Reset error count"]
ResetErr --> EndTick["End tick"]
CheckConfig --> |Unchanged| ErrorThreshold{"Consecutive errors >= threshold?"}
ErrorThreshold --> |Yes| HasPending{"Has pending chat work?"}
HasPending --> |Yes| ProcessPending["Process pending chat work"] --> EndTick
HasPending --> |No| Stop["Set activity to Stopped"] --> EndTick
ErrorThreshold --> |No| Processing{"Already processing or no client?"}
Processing --> |Yes| EndTick
Processing --> |No| BuildSessions["Build session list"]
BuildSessions --> LoopSessions["Iterate sessions"]
LoopSessions --> NeedCont{"Needs continuation?"}
NeedCont --> |Yes| ThinkCont["Execute ThinkContinuation"] --> EndTick
NeedCont --> |No| HasWork{"Has unread messages?"}
HasWork --> |Yes| MarkRead{"Was last response mark_read?"}
MarkRead --> |Yes| CommitRead["Commit messages as read"] --> EndTick
MarkRead --> |No| GroupOrSingle{"Group chat?"}
GroupOrSingle --> |Yes| ReplyPolicy["Should reply in group chat?"]
ReplyPolicy --> |Skip| ContinueLoop["Continue loop"] --> LoopSessions
ReplyPolicy --> |Reply| ThinkGC["Execute ThinkOnGroupChat"] --> EndTick
GroupOrSingle --> |No| ThinkChat["Execute ThinkOnChat"] --> EndTick
HasWork --> |No| Broadcast["Check pending broadcasts"]
Broadcast --> |Found| BroadcastProc["Process broadcasts"] --> EndTick
Broadcast --> |None| Timers["Check timers"]
Timers --> |Found| ThinkTimer["Execute ThinkOnTimer"] --> EndTick
Timers --> |None| Tasks["Check tasks"]
Tasks --> |Continuation| ThinkTaskCont["Execute ThinkOnTask (continuation)"] --> EndTick
Tasks --> |Runnable| Enumerate["Enumerate runnable tasks"] --> ThinkTaskRun["Execute ThinkOnTask (runnable)"] --> EndTick
Tasks --> |None| Projects["Check projects (curator)"]
Projects --> |Need attention| ThinkProj["Execute ThinkOnProject"] --> EndTick
Projects --> |No| Memory["Check memory compression"]
Memory --> |Needed| ThinkMem["Execute ThinkOnMemoryCompress"] --> EndTick
Memory --> |No| Idle["Set activity to Idle"] --> EndTick
```

**Diagram sources**
- [DefaultSiliconBeing.cs:109-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L323)

**Section sources**
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)

### DefaultSiliconBeingFactory: Agent Instantiation and Wiring
DefaultSiliconBeingFactory creates and configures each agent instance:
- Resolves per-being storage paths via ServiceLocator.
- Loads soul, state, and initializes storage/time/memory.
- Creates AI client (per-being or global), tool manager, permission manager, timers, and work notes.
- Scans assemblies for tools (curator vs non-curator), and plugin assemblies.

```mermaid
sequenceDiagram
participant Factory as "DefaultSiliconBeingFactory"
participant SL as "ServiceLocator"
participant Being as "DefaultSiliconBeing"
participant Storage as "IStorage"
participant TimeStorage as "ITimeStorage"
participant WorkNote as "IWorkNoteStorage"
participant AI as "IAIClient"
Factory->>SL : Resolve path resolver
Factory->>SL : Resolve StorageFactory
SL-->>Factory : StorageFactory
Factory->>Storage : storageFactory(beingDirectory)
Factory->>Being : new DefaultSiliconBeing(id, name)
Factory->>Being : BeingDirectory = beingDirectory
Factory->>Being : Storage = storage
Factory->>Being : SoulContent = SoulFileManager.LoadSoul(storage)
Factory->>Being : LoadState()
Factory->>AI : CreateAIClientForBeing(Being)
Factory->>Being : ToolManager.ScanAssembly(...)
Factory->>Being : PermissionManager (GlobalACL + handlers)
Factory->>Being : TimeStorage = TimeStorageFactory(beingDirectory)
Factory->>Being : Memory = new Memory(TimeStorage)
Factory->>Being : TimerSystem = new TimerSystem(...)
Factory->>Being : WorkNoteSystem = new WorkNoteSystem(WorkNoteStorage, id)
Factory-->>Factory : return Being
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)

**Section sources**
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)

### ContextManager: Brain Scenes and Tool Execution
ContextManager orchestrates reasoning and tool loops:
- Loads recent history, detects continuation, fetches unread messages, and records them to memory.
- Builds AI requests with system prompts, knowledge context, and memory context.
- Invokes AI (sync/async/streaming), persists tool-call rounds, and delivers results.
- Records token usage and maintains message persistence across chat, timers, and tasks.

```mermaid
sequenceDiagram
participant Being as "DefaultSiliconBeing"
participant CM as "ContextManager"
participant AI as "IAIClient"
participant TM as "ToolManager"
Being->>CM : new ContextManager(being, session)
CM->>CM : LoadHistoryMessages()
CM->>CM : FetchUnreadMessages()
CM->>CM : DetectContinuationFromHistory()
alt Needs continuation
Being->>CM : ThinkContinuation
else Pending messages
Being->>CM : ThinkOnChat / ThinkOnGroupChat
end
CM->>AI : Chat / ChatAsync / ChatStreamAsync
AI-->>CM : AIResponse (text or tool_calls)
alt Has tool_calls
CM->>TM : ExecuteTool(name, args)
TM-->>CM : ToolResult
CM->>CM : PersistAndDeliverToolCallRound
CM->>AI : Chat again with tool results
else Plain text
CM->>CM : AddAssistantMessage
end
CM->>CM : CommitMessagesAsRead()
```

**Diagram sources**
- [ContextManager.cs:665-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L730)
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ContextManager.cs:665-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L730)
- [ContextManager.cs:740-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L740-L800)

### AI Clients: Function Calling and Streaming
Two AI clients are provided:
- OllamaClient: Native Ollama API with tool/function calling and streaming support.
- DashScopeClient: OpenAI-compatible API with Bearer token auth, tool calling, streaming, and rate control.

Both clients:
- Map core messages and tool definitions to provider-specific formats.
- Support non-streaming and streaming responses.
- Handle model loading delays and connection errors with retries/fallbacks.

**Section sources**
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [OllamaClient.cs:325-477](file://src/SiliconLife.Common/AI/OllamaClient.cs#L325-L477)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [DashScopeClient.cs:280-464](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L280-L464)

### ToolManager: Discovery, Permissions, and Execution
ToolManager:
- Discovers tools via reflection and plugin assemblies.
- Supports scenario-based visibility and action-level permission filtering.
- Converts JSON parameter values to native types and records tool execution in memory.

**Section sources**
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### PermissionManager: Policy Enforcement
PermissionManager enforces policies with:
- UserFrequencyCache for high-frequency decisions.
- IPermissionCallback for domain-specific rules.
- IPermissionAskHandler for user confirmation (curator).
- GlobalACL for non-curator defaults.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Dependency Analysis
Agents depend on a layered stack: base identity/state, brain scenes, AI clients, tools, and permissions. The manager coordinates scheduling and safety.

```mermaid
graph LR
SBM["SiliconBeingManager"] --> SB["SiliconBeingBase"]
SB --> DSB["DefaultSiliconBeing"]
DSB --> CM["ContextManager"]
CM --> IAIC["IAIClient"]
IAIC --> OC["OllamaClient"]
IAIC --> DC["DashScopeClient"]
DSB --> TM["ToolManager"]
DSB --> PM["PermissionManager"]
```

**Diagram sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [OllamaClient.cs:124-167](file://src/SiliconLife.Common/AI/OllamaClient.cs#L124-L167)
- [DashScopeClient.cs:97-156](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L97-L156)
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

## Performance Considerations
- Tick scheduling and timeouts: Each agent runs on a temporary thread with a configurable timeout and circuit breaker to prevent hangs.
- Streaming responses: Prefer streaming for real-time UI and reduced latency.
- Context window: Limit recent messages to bound token usage; rely on memory compression and knowledge context for long-term recall.
- Rate control: DashScope client includes built-in rate limiting and exponential backoff.
- Tool parameter conversion: Normalize JSON values to native types to avoid reflection overhead.
- Memory and storage: Use time-indexed storage for efficient memory queries; compress periodically to reduce context size.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Agent stuck or stopped: Consecutive error threshold triggers a stopped state; external disturbances (pending chat) reset the counter.
- AI client errors: Fallback to global config and retry; monitor logs for connection and model loading errors.
- Tool execution failures: Inspect ToolManager logs and memory entries; verify action permissions and parameters.
- Permission denials: Review PermissionManager evaluation chain and user frequency cache.

**Section sources**
- [DefaultSiliconBeing.cs:118-138](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L118-L138)
- [DefaultSiliconBeing.cs:304-322](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L304-L322)
- [DashScopeClient.cs:173-273](file://src/SiliconLife.Common/AI/DashScopeClient.cs#L173-L273)
- [ToolManager.cs:574-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L574-L593)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Conclusion
The SiliconLife agent ecosystem provides a robust foundation for building custom silicon beings. DefaultSiliconBeing and DefaultSiliconBeingFactory serve as reference implementations for agent bodies and instantiation. By leveraging ContextManager for reasoning, AI clients for inference, ToolManager for capabilities, and PermissionManager for security, you can extend the ecosystem with specialized agents tailored to your workflows. Follow the development and deployment steps below to bring your custom agents to life safely and efficiently.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Development Workflow: Creating a Custom Agent
- Define personality and capabilities:
  - Customize soul content (system prompt) and behavior via tool actions and permissions.
  - Decide on AI client type and configuration (per-being or global).
- Extend the agent body:
  - Derive from SiliconBeingBase and override Tick to implement custom scenes and priorities.
  - Integrate with ContextManager for reasoning and tool execution.
- Wire the factory:
  - Use DefaultSiliconBeingFactory as a template to configure storage, tools, permissions, timers, and memory.
- Test and iterate:
  - Validate tool permissions, memory recording, and error handling.
  - Profile performance and adjust context window and streaming preferences.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ToolManager.cs:25-56](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L56)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

### Deployment Patterns
- Production readiness:
  - Configure AI client type and credentials via global or per-being settings.
  - Enable streaming for responsive UI and monitor token usage.
  - Use permission callbacks and ask handlers for sensitive operations.
- Persistence and recovery:
  - Ensure state and soul files are stored under per-being directories.
  - Use SiliconBeingManager’s persisted being discovery to reload agents after restarts.

**Section sources**
- [DefaultSiliconBeingFactory.cs:74-94](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L94)
- [SiliconBeingManager.cs:265-321](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L265-L321)

### Specialization Patterns
- Personality and behavior:
  - Adjust system prompts and knowledge context injection to steer reasoning.
  - Use group chat reply policies and broadcast handling to tailor social dynamics.
- Capabilities:
  - Add tools via assembly scanning and apply action-level permissions.
  - Restrict tools per scenario (chat, task, timer) for safer operation.
- Security:
  - Enforce domain-specific callbacks and user confirmation for privileged actions.
  - Monitor permission decisions and cache frequent outcomes.

**Section sources**
- [DefaultSiliconBeing.cs:633-703](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L633-L703)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Testing Strategies
- Unit tests for tool logic and parameter conversion.
- Integration tests for AI client connectivity and streaming.
- E2E tests covering agent Tick scenes, tool execution, and memory updates.
- Load tests simulating concurrent agents and high-frequency tool usage.

[No sources needed since this section provides general guidance]

### Best Practices
- Memory management:
  - Keep context windows bounded; rely on memory compression and knowledge context.
  - Record meaningful events to memory for later retrieval.
- Security:
  - Apply least-privilege tool action permissions.
  - Use permission callbacks for domain-specific rules.
- Maintainability:
  - Keep agent logic modular; separate reasoning, tool execution, and persistence.
  - Use streaming for interactive experiences; handle cancellations gracefully.

[No sources needed since this section provides general guidance]
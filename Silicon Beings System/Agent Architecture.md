# Agent Architecture

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [BeingActivity.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [SiliconCurator.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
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

## Introduction
This document explains the Silicon Being architecture that powers AI agents in the system. It focuses on the SiliconBeingBase abstract class as the foundation for all AI agents, detailing how agents integrate with AI clients, track activity, and coordinate lifecycle events. It also documents the factory pattern for agent creation, the manager system for lifecycle coordination, role-based permissions (including curator privileges), and practical examples of instantiation and configuration. Finally, it clarifies the relationship between base classes and concrete implementations, showing how agents inherit core functionality while maintaining individual characteristics.

## Project Structure
The Silicon Being architecture spans several core areas:
- Base agent abstraction and lifecycle management
- Factory and manager for agent creation and orchestration
- AI client integration and configuration
- Permissions and role-based controls
- Runtime orchestration and service location

```mermaid
graph TB
subgraph "Core Runtime"
ML["MainLoop"]
SH["ServiceLocator"]
CH["CoreHost"]
end
subgraph "Agent Layer"
SB["SiliconBeingBase (abstract)"]
DSB["DefaultSiliconBeing (concrete)"]
IF["ISiliconBeingFactory"]
DF["DefaultSiliconBeingFactory"]
SM["SiliconBeingManager"]
end
subgraph "AI Integration"
IAIC["IAIClient"]
IFactory["IAIClientFactory"]
end
subgraph "Permissions"
PM["PermissionManager"]
end
subgraph "System Services"
CFG["Config"]
CM["ContextManager"]
end
CH --> SH
CH --> ML
SH --> SM
SH --> IF
DF --> DSB
IF --> DF
DSB --> SB
DSB --> IAIC
DSB --> PM
DSB --> CM
SM --> DSB
IAIC --> IFactory
CFG --> SH
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:36-118](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L118)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:36-118](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L118)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)

## Core Components
This section introduces the foundational building blocks of the Silicon Being architecture.

- SiliconBeingBase (abstract)
  - Defines identity (Id, Name), AI client integration (AIClient, AIClientType, AIClientConfig), state persistence (SaveState/LoadState), and activity tracking (CurrentActivity).
  - Provides per-being subsystems: ToolManager, PermissionManager, Memory, TaskSystem, TaskEnumerator, TimerSystem, WorkNoteSystem, and TimeStorage.
  - Exposes IsCurator for role-based privileges and a WebView accessor with lazy initialization.
  - Requires derived classes to implement Tick(TimeSpan) and CurrentActivity.

- BeingActivity (enumeration)
  - Enumerates the agent’s current activity state, aligning with brain scenes in ContextManager (Idle, SingleChat, GroupChat, Task, Timer, Broadcast, Project, MemoryCompression, Stopped).

- DefaultSiliconBeing (concrete)
  - Implements the default agent behavior: detects trigger scenes, coordinates with ContextManager, manages AI client lifecycle, and updates CurrentActivity.
  - Handles error thresholds, external disturbances, and streaming vs non-streaming AI responses.

- ISiliconBeingFactory and DefaultSiliconBeingFactory
  - Factory interface defines CreateBeing, LoadBeing, and DiscoverPersistedBeingIds.
  - Factory implementation constructs per-being storage, initializes ToolManager and PermissionManager, builds AI clients, and wires subsystems.

- SiliconBeingManager
  - Orchestrates agent lifecycle: registers/unregisters beings, loads persisted beings, and executes Tick on each agent with timeouts and circuit breakers.
  - Supports dynamic compilation replacement and permission callback replacement.

- PermissionManager
  - Enforces role-based permissions with a three-tier evaluation: UserFrequencyCache, IPermissionCallback, and GlobalACL/IPermissionAskHandler.
  - Supports state migration and stealth channel updates.

- ContextManager
  - Acts as the “brain” of the agent: loads context, invokes AI, executes tools, and persists outcomes.
  - Supports chat, group chat, timer, task, and memory compression scenarios.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [BeingActivity.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)

## Architecture Overview
The Silicon Being architecture follows a layered design:
- Runtime layer: CoreHost registers services, MainLoop drives periodic ticks, and ServiceLocator provides centralized access.
- Agent layer: SiliconBeingBase defines the contract; DefaultSiliconBeing implements behavior; factories and managers coordinate creation and lifecycle.
- AI integration: IAIClient and IAIClientFactory decouple agent logic from provider specifics.
- Permissions: PermissionManager enforces role-based policies with configurable callbacks and handlers.
- Brain coordination: ContextManager orchestrates AI reasoning and tool execution.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient AIClient
+string AIClientType
+Dictionary~string,object~ AIClientConfig
+bool IsUsingFallbackClient
+string SoulContent
+ToolManager ToolManager
+PermissionManager PermissionManager
+ITimeStorage TimeStorage
+IStorage Storage
+Memory Memory
+TaskSystem TaskSystem
+TaskEnumerator TaskEnumerator
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+string BeingDirectory
+bool IsCurator
+BeingActivity CurrentActivity
+bool IsCustomCompiled
+string CustomTypeName
+Tick(deltaTime)
+SaveState()
+LoadState()
}
class DefaultSiliconBeing {
+CurrentActivity
+ResetConsecutiveErrorCount()
+Tick(deltaTime)
}
class ISiliconBeingFactory {
+CreateBeing(id, name)
+LoadBeing(beingDirectory)
+DiscoverPersistedBeingIds()
}
class DefaultSiliconBeingFactory {
+CreateBeing(id, name)
+LoadBeing(beingDirectory)
+DiscoverPersistedBeingIds()
}
class SiliconBeingManager {
+RegisterBeing(being)
+UnregisterBeing(being)
+LoadPersistedBeings(factory)
+ReplaceBeing(beingId, newType)
+ReplaceWithDefault(beingId)
+ReplacePermissionCallback(beingId, callbackType)
+ResetPermissionCallback(beingId)
}
class PermissionManager {
+CheckPermission(callerId, permissionType, resource)
+EvaluatePermission(callerId, permissionType, resource)
+SetCustomCallback(callback)
+ResetCallback()
}
class IAIClient {
+Endpoint
+DefaultModel
+StreamingMode
+SupportsToolCalls
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
}
class IAIClientFactory {
+CreateClient(config)
+GetConfigKeysMetadata(language)
+GetConfigKeyOptions(key, currentConfig, language)
}
class ContextManager {
+HasWork
+Session
+ThinkOnChat()
+ThinkOnGroupChat()
+ThinkOnTask()
+ThinkOnTimer()
+ThinkOnMemoryCompress()
}
SiliconBeingBase <|-- DefaultSiliconBeing
ISiliconBeingFactory <|.. DefaultSiliconBeingFactory
DefaultSiliconBeingFactory --> DefaultSiliconBeing : "creates"
SiliconBeingManager --> SiliconBeingBase : "manages"
DefaultSiliconBeing --> IAIClient : "uses"
DefaultSiliconBeing --> PermissionManager : "owns"
DefaultSiliconBeing --> ContextManager : "coordinates"
IAIClient <|.. IAIClientFactory : "created by"
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)

## Detailed Component Analysis

### SiliconBeingBase: Foundation and Activity Tracking
- Identity and configuration
  - Id and Name uniquely identify each agent.
  - AIClientType and AIClientConfig enable flexible AI client selection and configuration.
  - Backup fields track effective client type and global config to detect changes and rebuild clients as needed.
- Persistence and state
  - SoulContent auto-saves to storage upon modification.
  - SaveState/LoadState persist name, AI client type, AI config, and tool action permissions.
- Subsystems
  - ToolManager, PermissionManager, Memory, TaskSystem, TaskEnumerator, TimerSystem, WorkNoteSystem, and TimeStorage are exposed for agent customization.
- Activity tracking
  - CurrentActivity is an abstract property; derived classes update it to reflect the active brain scene.
- Role and lifecycle
  - IsCurator determines highest privilege level based on comparison with Config.CuratorGuid.
  - Tick(deltaTime) is the per-agent periodic hook executed by SiliconBeingManager.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

### BeingActivity Enumeration and Agent States
- The enumeration maps directly to brain scenes in ContextManager:
  - Idle, SingleChat, GroupChat, Task, Timer, Broadcast, Project, MemoryCompression, Stopped.
- Agents update CurrentActivity during Tick to reflect the active scene, ensuring UI and monitoring stay synchronized.

**Section sources**
- [BeingActivity.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)

### DefaultSiliconBeing: Implementation and Tick Logic
- Scene detection and priority
  - AI config change > continuation > chat > timer > task > project > memory compression.
- Error handling and resilience
  - Tracks consecutive errors; external disturbances reset counters; after threshold, only explicit user input can revive the agent.
- AI client lifecycle
  - Detects changes in AIClientConfig or global config and rebuilds clients accordingly.
  - Supports fallback client restoration and deep comparison of dictionaries for change detection.
- Streaming and tool execution
  - Chooses streaming vs non-streaming based on AI client capabilities.
  - Coordinates tool loops via ContextManager and records tool call outcomes.

```mermaid
flowchart TD
Start(["DefaultSiliconBeing.Tick Entry"]) --> CheckCfg["Check AI Config Change"]
CheckCfg --> Changed{"Config Changed?"}
Changed --> |Yes| Rebuild["Rebuild AI Client<br/>Update Backups"]
Rebuild --> ResetErr["Reset Consecutive Error Count"]
ResetErr --> ReturnEarly["Return Early"]
Changed --> |No| ErrorThreshold{"Consecutive Errors >= Threshold?"}
ErrorThreshold --> |Yes| HasPending["Has Pending Chat Work?"]
HasPending --> |Yes| MarkRead["Commit Messages As Read"]
MarkRead --> ResetErr2["Reset Error Count"]
ResetErr2 --> ReturnEarly
HasPending --> |No| SetStopped["Set Activity = Stopped"]
SetStopped --> ReturnEarly
ErrorThreshold --> |No| Processing{"Already Processing or No AI Client?"}
Processing --> |Yes| ReturnEarly
Processing --> Loop["Build Session List"]
Loop --> Continuation{"Needs Continuation?"}
Continuation --> |Yes| ExecCont["Execute Brain: ThinkContinuation"]
ExecCont --> ReturnEarly
Continuation --> |No| Sessions["Iterate Sessions"]
Sessions --> HasWork{"Has Work?"}
HasWork --> |No| Broadcast["Check Pending Broadcasts"]
Broadcast --> BroadcastFound{"Any Broadcasts?"}
BroadcastFound --> |Yes| MarkBroadcast["Mark Broadcasts As Read"]
MarkBroadcast --> ReturnEarly
BroadcastFound --> |No| Timers["Check Timers"]
Timers --> TimerFound{"Timers To Process?"}
TimerFound --> |Yes| ExecTimer["Execute Brain: ThinkOnTimer"]
ExecTimer --> ReturnEarly
TimerFound --> |No| Tasks["Check Tasks"]
Tasks --> TaskFound{"Task Continuation or Runnable?"}
TaskFound --> |Yes| ExecTask["Execute Brain: ThinkOnTask"]
ExecTask --> ReturnEarly
TaskFound --> |No| Projects{"Is Curator and Projects Need Attention?"}
Projects --> |Yes| ExecProj["Execute Brain: ThinkOnProject"]
ExecProj --> ReturnEarly
Projects --> |No| Memory["Check Memory Compression"]
Memory --> CompressNeeded{"Should Compress?"}
CompressNeeded --> |Yes| ExecMem["Execute Brain: ThinkOnMemoryCompress"]
ExecMem --> ReturnEarly
CompressNeeded --> |No| Idle["Set Activity = Idle"]
Idle --> End(["Exit"])
ReturnEarly --> End
```

**Diagram sources**
- [DefaultSiliconBeing.cs:109-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L323)

**Section sources**
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)

### Factory Pattern: Agent Creation and Configuration
- ISiliconBeingFactory defines the contract for creating, loading, and discovering agents.
- DefaultSiliconBeingFactory implements the factory:
  - Resolves per-being directories via ServiceLocator.BeingPathResolver.
  - Constructs IStorage and ITimeStorage for each agent.
  - Loads soul content and state, initializes ToolManager (curator scans all assemblies; others scan selected), PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
  - Creates AI clients using IAIClientFactory based on per-being or global configuration.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant DF as "DefaultSiliconBeingFactory"
participant SM as "SiliconBeingManager"
participant DSB as "DefaultSiliconBeing"
Host->>SL : Register services (Config, StorageFactory, etc.)
Host->>SM : Start MainLoop and register SiliconBeingManager
SM->>DF : DiscoverPersistedBeingIds()
DF-->>SM : List of GUIDs
loop For each GUID
SM->>DF : LoadBeing(guid)
DF->>DF : CreateAndConfigureBeing(id, name, dir)
DF-->>SM : DefaultSiliconBeing instance
SM->>SM : RegisterBeing(instance)
end
SM->>DSB : Tick(deltaTime) via SiliconBeingRunner
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ServiceLocator.cs:36-118](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L118)
- [SiliconBeingManager.cs:265-321](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L265-L321)
- [DefaultSiliconBeingFactory.cs:74-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L206)
- [DefaultSiliconBeing.cs:61-78](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L61-L78)

**Section sources**
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)

### Manager System: Lifecycle Coordination and Safety
- SiliconBeingManager orchestrates agent lifecycle:
  - Registers and unregisters agents, loads persisted beings, and sorts by priority (curator first).
  - Executes each agent’s Tick on a temporary thread with timeout handling and circuit breakers.
  - Supports dynamic replacement of agent implementations and permission callbacks.
- SiliconBeingRunner encapsulates per-agent execution safety:
  - Enforces per-agent timeout, interrupts stuck threads, and applies circuit breaker logic after repeated timeouts.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SM as "SiliconBeingManager"
participant SR as "SiliconBeingRunner"
participant BE as "SiliconBeingBase"
ML->>SM : Tick(deltaTime)
SM->>SM : Sort runners (curator first)
loop For each runner
SM->>SR : ResetIfNeeded()
alt Circuit Breaker Tripped
SM->>SM : Skip runner
else
SM->>SR : Execute(deltaTime)
SR->>BE : Tick(deltaTime)
alt Timeout
SR->>SR : KillThread + HandleTimeout
else
SR-->>SM : Success
end
end
end
```

**Diagram sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingRunner.cs#L23-L156)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingRunner.cs#L23-L156)

### Role-Based Permissions and Curator Privileges
- PermissionManager enforces a layered policy:
  - UserFrequencyCache for high-frequency decisions.
  - IPermissionCallback for domain-specific rules.
  - Curator path: IPermissionAskHandler (IM inquiry) for user decisions.
  - Non-curator path: GlobalACL for shared rules; defaults to deny.
- IsCurator is derived from Config.CuratorGuid and grants elevated privileges.
- Curator operations are represented by summary and result types for UI and orchestration.

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [SiliconCurator.cs:19-56](file://src/SiliconLife.Core/SiliconBeing/SiliconCurator.cs#L19-L56)

### AI Client Integration and Configuration
- IAIClient abstracts AI providers with streaming and non-streaming capabilities, tool call support, and multiple convenience overloads.
- IAIClientFactory creates clients from configuration dictionaries and exposes metadata for UI forms.
- DefaultSiliconBeingFactory selects the appropriate factory based on AIClientType and resolves effective type from per-being or global config.

**Section sources**
- [IAIClient.cs:19-132](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L132)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DefaultSiliconBeingFactory.cs:208-257](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L208-L257)
- [DefaultSiliconBeing.cs:440-612](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L440-L612)

### Practical Examples: Instantiation, Configuration, and Integration
- Creating a new agent
  - Use DefaultSiliconBeingFactory.CreateBeing to generate a new agent with a unique ID and name. The factory sets up storage, ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem, and initializes an AI client.
- Loading a persisted agent
  - Use DefaultSiliconBeingFactory.LoadBeing with the being’s directory path. The factory reconstructs the agent, loads soul and state, and registers it with SiliconBeingManager.
- Integrating with the broader system
  - CoreHost registers services into ServiceLocator, starts MainLoop, and ensures SiliconBeingManager is available for runtime orchestration.
  - Config provides global settings (e.g., CuratorGuid, AIClientType, AIConfig) consumed by agents and factories.

**Section sources**
- [DefaultSiliconBeingFactory.cs:63-94](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L63-L94)
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [Config.cs:23-74](file://src/SiliconLife.Core/Config/Config.cs#L23-L74)

## Dependency Analysis
The following diagram highlights key dependencies among core components:

```mermaid
graph TB
CFG["Config"] --> DSBF["DefaultSiliconBeingFactory"]
SL["ServiceLocator"] --> DSBF
SL --> SM["SiliconBeingManager"]
DSBF --> DSB["DefaultSiliconBeing"]
DSB --> IAIC["IAIClient"]
DSB --> PM["PermissionManager"]
DSB --> CM["ContextManager"]
SM --> SR["SiliconBeingRunner"]
SR --> DSB
ML["MainLoop"] --> SM
CH["CoreHost"] --> ML
CH --> SL
```

**Diagram sources**
- [Config.cs:23-74](file://src/SiliconLife.Core/Config/Config.cs#L23-L74)
- [ServiceLocator.cs:36-118](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L118)
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [DefaultSiliconBeing.cs:26-323](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L323)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingRunner.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingRunner.cs#L23-L156)
- [MainLoop.cs:65-87](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L65-L87)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)

**Section sources**
- [ServiceLocator.cs:36-118](file://src/SiliconLife.Core/ServiceLocator.cs#L36-L118)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)

## Performance Considerations
- Per-agent timeouts and circuit breakers
  - SiliconBeingRunner enforces per-agent time limits and escalates after repeated timeouts to protect the system.
- MainLoop watchdog
  - MainLoop monitors heartbeats and restarts the main thread if it becomes unresponsive.
- Streaming vs non-streaming
  - DefaultSiliconBeing chooses streaming when supported by the IAIClient to reduce latency and improve responsiveness.
- Context windowing
  - ContextManager limits recent messages to bound token usage, deferring older messages to memory compression and long-term recall.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Agent stuck in Stopped state
  - DefaultSiliconBeing transitions to Stopped after consecutive error threshold; external disturbances (e.g., user messages) reset the counter and allow recovery.
- AI client rebuild failures
  - DefaultSiliconBeing logs errors when rebuilding clients and falls back to using a fallback client if configured.
- Permission denials
  - PermissionManager evaluates permissions via frequency cache, callback, and ACL; review logs and adjust callback or GlobalACL rules.
- Timeout and circuit breaker
  - SiliconBeingRunner logs timeouts and trips circuit breakers; check agent logs and reduce workload or optimize AI client configuration.

**Section sources**
- [DefaultSiliconBeing.cs:118-138](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L118-L138)
- [DefaultSiliconBeing.cs:566-570](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L566-L570)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [SiliconBeingRunner.cs:131-142](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingRunner.cs#L131-L142)

## Conclusion
The Silicon Being architecture centers on SiliconBeingBase as the abstract foundation that standardizes identity, AI integration, subsystems, and activity tracking. DefaultSiliconBeing delivers the default behavior, while DefaultSiliconBeingFactory and SiliconBeingManager coordinate creation, lifecycle, and safety. Role-based permissions via PermissionManager enforce secure operations, and ContextManager orchestrates AI reasoning and tool execution. Together, these components provide a robust, extensible framework for AI agents with strong separation of concerns, resilient execution, and clear pathways for customization and dynamic evolution.
# Silicon Being Base Architecture

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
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
This document describes the Silicon Being Base Architecture that underpins all AI entities in the system. It explains the abstract base class SiliconBeingBase, the factory pattern used to create and load beings, and how persistence is handled via directories and soul files. It also documents the polymorphic Tick() and IsIdle behaviors, the integration with AI clients, memory systems, and tool managers, and provides practical guidance for extending the base class and managing entity lifecycles.

## Project Structure
The Silicon Being architecture spans several core areas:
- SiliconBeing base and factory abstractions
- Default implementation and factory
- Management and lifecycle orchestration
- Persistence for souls and state
- AI client abstraction and factories
- Memory and tool subsystems

```mermaid
graph TB
subgraph "SiliconBeing Core"
SBB["SiliconBeingBase.cs"]
ISBF["ISiliconBeingFactory.cs"]
SBM["SiliconBeingManager.cs"]
SFM["SoulFileManager.cs"]
end
subgraph "Default Implementation"
DSB["DefaultSiliconBeing.cs"]
DSBF["DefaultSiliconBeingFactory.cs"]
end
subgraph "Subsystems"
MEM["Memory.cs"]
TM["ToolManager.cs"]
ITL["ITool.cs"]
TDEF["ToolDefinition.cs"]
end
subgraph "AI Layer"
IAI["IAIClient.cs"]
IFA["IAIClientFactory.cs"]
end
SBB --> DSB
ISBF --> DSBF
SBM --> SBB
DSBF --> SBB
DSBF --> MEM
DSBF --> TM
DSBF --> IAI
DSBF --> SFM
DSB --> MEM
DSB --> TM
DSB --> IAI
DSB --> MEM
TM --> ITL
TM --> TDEF
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [DefaultSiliconBeingFactory.cs:24-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L207)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [ToolManager.cs:24-53](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L53)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)

## Core Components
- SiliconBeingBase: Abstract foundation for all silicon beings. Provides identity (Id, Name), AI client integration (AIClient, AIClientType, AIClientConfig), soul content persistence (SoulContent), subsystems (ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem), and lifecycle hooks (Tick, IsIdle). It also tracks whether the being is a curator and whether it is using a custom compiled implementation.
- ISiliconBeingFactory: Defines CreateBeing and LoadBeing to construct or reconstruct beings with their subsystems and configurations.
- DefaultSiliconBeing: Concrete implementation that orchestrates AI interactions, session-driven decision-making, timer/task processing, memory compression, and state persistence.
- DefaultSiliconBeingFactory: Creates beings with ToolManager, PermissionManager, TimeStorage, Memory, TaskSystem, TimerSystem, and WorkNoteSystem; resolves AI client type and configuration; loads/saves state and soul.
- SiliconBeingManager: Orchestrates lifecycle execution, per-being timeouts/circuit breakers, and dynamic compilation/migration.
- SoulFileManager: Handles loading and saving of soul.md files in each being’s directory.
- Memory: Time-indexed memory storage with compression and retrieval helpers.
- ToolManager: Discovers and executes tools, records execution in memory, and supports both normal and curator-only tool sets.
- IAIClient and IAIClientFactory: Abstractions for AI clients and factories, enabling pluggable providers.

**Section sources**
- [SiliconBeingBase.cs:24-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L24-L175)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [DefaultSiliconBeingFactory.cs:24-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L207)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [ToolManager.cs:24-53](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L53)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Architecture Overview
The architecture follows a layered design:
- Base abstraction defines capabilities and lifecycle
- Factory constructs beings with subsystems and integrates AI clients
- Manager coordinates execution with safety controls
- Persistence and memory subsystems provide state and knowledge
- Tools enable external actions with execution logging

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
+Memory Memory
+TaskSystem TaskSystem
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+string BeingDirectory
+bool IsCurator
+bool IsIdle
+bool IsCustomCompiled
+string CustomTypeName
+Tick(deltaTime)
}
class DefaultSiliconBeing {
+bool IsIdle
+SaveState()
+LoadState()
+Tick(deltaTime)
+GetWebView()
+CloseWebView()
}
class ISiliconBeingFactory {
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeingFactory {
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class SiliconBeingManager {
+RegisterBeing(being)
+UnregisterBeing(being)
+ReplaceBeing(beingId, newType) bool
+ReplaceWithDefault(beingId)
+ReplacePermissionCallback(beingId, callbackType)
+ResetPermissionCallback(beingId)
}
class SoulFileManager {
+LoadSoul(beingDirectory) string
+SaveSoul(beingDirectory, soulContent) bool
+SoulExists(beingDirectory) bool
}
class Memory {
+Add(...)
+Query(...)
+QueryAll(...)
+ShouldCompress(out compressData) bool
+GetMemoryContextForChat() MemoryEntry[]
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class IAIClient {
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
SiliconBeingBase <|-- DefaultSiliconBeing
ISiliconBeingFactory <|.. DefaultSiliconBeingFactory
DefaultSiliconBeingFactory --> IAIClientFactory : "creates"
DefaultSiliconBeingFactory --> Memory : "creates"
DefaultSiliconBeingFactory --> ToolManager : "creates"
DefaultSiliconBeing --> Memory : "uses"
DefaultSiliconBeing --> ToolManager : "uses"
DefaultSiliconBeing --> IAIClient : "uses"
DefaultSiliconBeing --> SoulFileManager : "persists soul"
SiliconBeingManager --> SiliconBeingBase : "manages"
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L207)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [ToolManager.cs:24-53](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L53)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Detailed Component Analysis

### SiliconBeingBase: Foundation and Lifecycle
- Identity and configuration
  - Id and Name uniquely identify each being.
  - AIClientType and AIClientConfig define AI client selection and configuration; Backup* fields track prior values for change detection.
  - IsUsingFallbackClient indicates transient fallback usage.
- Soul content management
  - SoulContent setter persists changes to soul.md in the being’s directory via SoulFileManager.
- Subsystems
  - ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem are owned per being and initialized by the factory.
  - TimeStorage is used by Memory for time-indexed persistence.
- Lifecycle and polymorphism
  - IsIdle is abstract; implementations decide when the being is idle.
  - Tick(TimeSpan) is abstract; SiliconBeingManager invokes it per being on a dedicated thread with timeout and circuit breaker protection.
  - BeingDirectory stores the per-being data directory for persistence.
  - IsCurator determines elevated privileges based on configuration.
  - IsCustomCompiled and CustomTypeName support dynamic compilation and migration.

```mermaid
flowchart TD
Start(["Tick Entry"]) --> CheckConfig["Check AI client config change"]
CheckConfig --> Changed{"Config changed?"}
Changed --> |Yes| Rebuild["Rebuild AI client"]
Rebuild --> SkipTick["Skip this tick"]
Changed --> |No| Proceed["Proceed to processing"]
Proceed --> Sessions["Build session list"]
Sessions --> Continuation{"Needs continuation?"}
Continuation --> |Yes| ThinkCont["Execute ThinkContinuation"]
Continuation --> |No| Pending{"Any pending messages?"}
Pending --> |Yes| ThinkChat["Execute ThinkOnChat"]
Pending --> |No| Timers{"Timers to process?"}
Timers --> |Yes| ThinkTimer["Execute ThinkOnTimerStep"]
Timers --> |No| Tasks{"Pending tasks?"}
Tasks --> |Yes| ThinkTask["Execute ThinkOnTask"]
Tasks --> |No| Compress{"Memory compression needed?"}
Compress --> |Yes| ThinkCompress["Execute ThinkOnMemoryCompress"]
Compress --> |No| End(["End"])
SkipTick --> End
ThinkCont --> End
ThinkChat --> End
ThinkTimer --> End
ThinkTask --> End
ThinkCompress --> End
```

**Diagram sources**
- [SiliconBeingBase.cs:144-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L144-L175)
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)

**Section sources**
- [SiliconBeingBase.cs:24-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L24-L175)
- [DefaultSiliconBeing.cs:37-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L37-L270)

### Factory Pattern: ISiliconBeingFactory and DefaultSiliconBeingFactory
- Responsibilities
  - CreateBeing: Ensures a per-being directory, initializes soul content, saves initial state, builds AI client, and wires subsystems.
  - LoadBeing: Restores a being from its directory, loads state, and reinitializes subsystems.
- Subsystem wiring
  - ToolManager: Curators receive all tools; others receive non-curator-only tools.
  - PermissionManager: Created with global ACL and optional callbacks; registered in ServiceLocator.
  - TimeStorage: Per-being time-indexed storage for memory and timers.
  - Memory, TaskSystem, TimerSystem, WorkNoteSystem: Constructed with appropriate storage and resolvers.
- AI client resolution
  - Prefers being-specific config; falls back to global config; selects factory by type (e.g., OllamaClient, DashScopeClient).

```mermaid
sequenceDiagram
participant Factory as "DefaultSiliconBeingFactory"
participant FS as "File System"
participant SM as "SiliconBeingManager"
participant Being as "DefaultSiliconBeing"
participant AI as "IAIClientFactory"
Factory->>FS : Ensure BeingDirectory exists
Factory->>FS : Load soul.md (optional)
Factory->>AI : Create IAIClient from config
Factory->>Being : Instantiate DefaultSiliconBeing
Factory->>Being : Inject ToolManager, PermissionManager, TimeStorage
Factory->>Being : Inject Memory, TaskSystem, TimerSystem, WorkNoteSystem
Factory->>SM : RegisterBeing(Being)
SM->>Being : Tick(deltaTime) on schedule
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:74-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L207)
- [SiliconBeingManager.cs:216-238](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L238)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:74-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L207)

### Persistence: Soul Files and State
- Soul content
  - Stored in soul.md within the being’s directory.
  - Modified content is auto-saved; loading occurs during factory construction.
- State persistence
  - state.json captures name, AI client type, and AI config; created/updated by the being itself.
- Directory ownership
  - BeingDirectory is the root for all per-being data.

```mermaid
flowchart TD
A["Set SoulContent"] --> B{"BeingDirectory set?"}
B --> |No| C["No-op"]
B --> |Yes| D["Write soul.md in BeingDirectory"]
D --> E["Log success"]
```

**Diagram sources**
- [SiliconBeingBase.cs:72-84](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L72-L84)
- [SoulFileManager.cs:58-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L58-L77)

**Section sources**
- [SiliconBeingBase.cs:72-84](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L72-L84)
- [SoulFileManager.cs:29-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L29-L77)

### AI Client Integration
- IAIClient contract
  - Supports chat, generation, and streaming chat APIs with synchronous and asynchronous variants.
  - StreamingMode indicates preference/support for streaming.
- Factory metadata
  - IAIClientFactory exposes configuration keys and options for UI-driven configuration.
- Resolution and fallback
  - DefaultSiliconBeingFactory resolves client type and config, instantiates the factory, and creates the client.
  - DefaultSiliconBeing detects config changes and rebuilds the client accordingly.

```mermaid
classDiagram
class IAIClient {
+Endpoint string
+DefaultModel string
+StreamingMode bool?
+Chat(...)
+ChatAsync(...)
+ChatStreamAsync(...)
+Generate(...)
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
IAIClientFactory --> IAIClient : "creates"
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [IAIClient.cs:24-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L24-L122)
- [IAIClientFactory.cs:26-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L26-L58)
- [DefaultSiliconBeingFactory.cs:212-243](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L212-L243)
- [DefaultSiliconBeing.cs:352-482](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L352-L482)

### Memory System
- Time-indexed storage
  - Uses ITimeStorage to write and query MemoryEntry items with timestamps.
- Compression and summaries
  - Hierarchical compression checks by year, month, day, hour, minute; writes summary entries when levels are fully covered.
- Retrieval and context
  - Recent entries, keyword search, and chat context aggregation leverage time ranges and summary entries.

```mermaid
flowchart TD
QStart["Query Request"] --> Range["Resolve time range"]
Range --> Storage["Query ITimeStorage"]
Storage --> Order["Order by timestamp desc"]
Order --> Limit{"Limit requested?"}
Limit --> |Yes| Take["Take N entries"]
Limit --> |No| Keep["Return all"]
Take --> QEnd["Return results"]
Keep --> QEnd
```

**Diagram sources**
- [Memory.cs:268-287](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L268-L287)

**Section sources**
- [Memory.cs:113-147](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L147)
- [Memory.cs:328-536](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L328-L536)
- [Memory.cs:616-676](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L616-L676)

### Tool Manager and Tools
- Tool discovery
  - Reflection scans assemblies for ITool implementations; supports curator-only filtering.
- Execution pipeline
  - Converts JSON parameters to native types, executes tools, logs outcomes to memory, and records failures.
- Definitions for AI consumption
  - ToolDefinition aggregates name, description, and parameter schema for function calling.

```mermaid
sequenceDiagram
participant Being as "DefaultSiliconBeing"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Mem as "Memory"
Being->>TM : ExecuteTool(name, parameters, being)
TM->>TM : ConvertParameters()
TM->>Tool : Execute(callerId, convertedParams)
alt success
TM->>Mem : Add "[工具执行] ..." summary
else failure
TM->>Mem : Add "[工具错误] ..." details
end
TM-->>Being : ToolResult
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

**Section sources**
- [ToolManager.cs:24-53](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L53)
- [ToolManager.cs:75-152](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L152)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

### Lifecycle Orchestration: SiliconBeingManager and TickObject
- TickObject base
  - Provides interval-based ticking and priority ordering.
- SiliconBeingManager
  - Maintains lists of beings and per-being runners.
  - Executes Tick sequentially, prioritizing the curator, resetting circuit breakers, and invoking each being’s Tick on a separate thread with timeout.
  - Implements dynamic compilation replacement and state migration between old and new being instances.
  - Supports replacing permission callbacks and reverting to default implementations.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant Run as "SiliconBeingRunner"
participant Being as "SiliconBeingBase"
ML->>SBM : Tick(deltaTime)
SBM->>SBM : Sort by IsCurator priority
loop for each runner
SBM->>Run : ResetIfNeeded()
SBM->>Run : Execute(deltaTime)
Run->>Being : Tick(deltaTime)
end
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingBase.cs:173-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L173-L175)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

**Section sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)
- [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)

## Dependency Analysis
- Coupling and cohesion
  - SiliconBeingBase centralizes shared concerns; DefaultSiliconBeing encapsulates behavior while delegating to subsystems.
  - DefaultSiliconBeingFactory tightly couples subsystem creation and configuration resolution.
  - SiliconBeingManager isolates lifecycle orchestration and safety controls.
- External dependencies
  - AI client factories and implementations are injected via IAIClientFactory.
  - Storage and time storage are resolved via ServiceLocator-provided factories.
- Potential circular dependencies
  - None observed among core components; subsystems are constructed by the factory and injected into beings.

```mermaid
graph LR
SBB["SiliconBeingBase"] --> DSB["DefaultSiliconBeing"]
ISBF["ISiliconBeingFactory"] --> DSBF["DefaultSiliconBeingFactory"]
DSBF --> IAI["IAIClientFactory"]
DSBF --> MEM["Memory"]
DSBF --> TM["ToolManager"]
DSB --> MEM
DSB --> TM
DSB --> IAI
SBM["SiliconBeingManager"] --> SBB
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeing.cs:26-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L270)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L207)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

**Section sources**
- [DefaultSiliconBeingFactory.cs:122-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L122-L207)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

## Performance Considerations
- Threading and timeouts
  - Each being’s Tick runs on a dedicated thread with a configurable timeout; exceeding thresholds triggers circuit breaker logic to prevent runaway execution.
- Memory compression
  - Hierarchical compression reduces storage footprint and improves query performance by summarizing older periods.
- Tool execution logging
  - Recording tool outcomes to memory avoids repeated expensive operations and aids debugging.
- AI client change detection
  - Deep comparison of configs prevents unnecessary client rebuilds; fallback restoration ensures resilience.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- AI client initialization failures
  - Symptoms: Being created without an AI client; subsequent ticks skip processing.
  - Actions: Verify AIClientType and AIClientConfig; ensure factory supports the type; check global AI config availability.
- Soul persistence errors
  - Symptoms: Soul content not saved or loaded.
  - Actions: Confirm BeingDirectory exists and is writable; inspect logs for exceptions during SaveSoul/LoadSoul.
- Tool execution failures
  - Symptoms: Tool errors recorded in memory; ToolResult indicates failure.
  - Actions: Inspect ToolManager logs; validate tool parameters; confirm tool availability and permissions.
- Circuit breaker tripping
  - Symptoms: Being skipped periodically after repeated timeouts.
  - Actions: Review being’s Tick logic; reduce workload or increase timeouts; investigate blocking operations.
- Dynamic compilation migration
  - Symptoms: Unexpected behavior after replacing a being with a compiled type.
  - Actions: Ensure state migration copied AIClient, SoulContent, ToolManager, PermissionManager, and subsystems; verify new type compatibility.

**Section sources**
- [DefaultSiliconBeingFactory.cs:142-149](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L142-L149)
- [SoulFileManager.cs:60-77](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L60-L77)
- [ToolManager.cs:205-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L205-L213)
- [SiliconBeingManager.cs:138-162](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L138-L162)
- [SiliconBeingManager.cs:512-540](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L540)

## Conclusion
The Silicon Being Base Architecture establishes a robust, extensible foundation for AI entities. SiliconBeingBase defines a clear contract for identity, AI integration, persistence, and lifecycle. The factory pattern enables flexible construction and configuration, while SiliconBeingManager ensures safe, controlled execution. The memory, tool, and AI client subsystems integrate seamlessly, supporting rich behaviors and reliable persistence. Extending the base class involves implementing Tick and IsIdle, leveraging the factory for subsystem wiring, and adhering to the lifecycle and safety controls enforced by the manager.
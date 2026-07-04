# Silicon Being Base Architecture

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [StateFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [CuratorTool.cs](file://src/SiliconLife.Common/Tools/CuratorTool.cs)
- [silicon-being-guide.md](file://docs/en/silicon-being-guide.md)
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
This document explains the Silicon Being base architecture, focusing on the SiliconBeingBase abstract class as the foundation for all AI agents. It covers core properties (Id, Name, AIClient), lifecycle methods (Tick, SaveState, LoadState), activity states (BeingActivity enum), and how custom compiled beings relate to default implementations. It also documents curator privileges, being initialization, and provides concrete examples showing how to extend SiliconBeingBase, handle different activities, and manage agent state persistence.

## Project Structure
The Silicon Being system is organized around a clear separation between “body” (agent runtime and lifecycle) and “brain” (AI context and tool orchestration). The key components are:
- Base abstraction and activity model
- Default implementation and factory
- Dynamic compilation loader for custom beings
- State persistence helpers
- Brain orchestrator (ContextManager)

```mermaid
graph TB
subgraph "Core"
SBB["SiliconBeingBase<br/>abstract base"]
BA["BeingActivity<br/>enum"]
CM["ContextManager<br/>brain orchestrator"]
SM["StateFileManager<br/>state persistence"]
DBL["DynamicBeingLoader<br/>custom code loader"]
end
subgraph "Common"
DSB["DefaultSiliconBeing<br/>default body"]
DSF["DefaultSiliconBeingFactory<br/>factory"]
CT["CuratorTool<br/>curator operations"]
end
SBB --> BA
DSB --> SBB
DSF --> DSB
DSF --> SM
DSB --> CM
CT --> DSF
DBL --> SBB
```

**Diagram sources**
- [SiliconBeingBase.cs:14-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L14-L49)
- [DefaultSiliconBeing.cs:26-59](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L59)
- [DefaultSiliconBeingFactory.cs:26-72](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L72)
- [StateFileManager.cs:20-40](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L40)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [ContextManager.cs:30-90](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L90)
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)

**Section sources**
- [SiliconBeingBase.cs:14-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L14-L49)
- [DefaultSiliconBeing.cs:26-59](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L59)
- [DefaultSiliconBeingFactory.cs:26-72](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L72)
- [StateFileManager.cs:20-40](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L40)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [ContextManager.cs:30-90](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L90)
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)

## Core Components
- SiliconBeingBase: Abstract base defining identity, configuration, services, and lifecycle hooks.
- DefaultSiliconBeing: Concrete body that drives Tick, manages activity transitions, and invokes ContextManager scenes.
- ISiliconBeingFactory and DefaultSiliconBeingFactory: Creation, discovery, and loading of beings with per-being storage and service wiring.
- StateFileManager: Persistence of name, AI client type/config, and per-being tool action permissions.
- DynamicBeingLoader: Secure dynamic compilation and instantiation of custom beings from encrypted source.
- ContextManager: Brain layer that loads history, calls AI, executes tools, and persists responses.

Key responsibilities:
- Lifecycle: Tick, SaveState, LoadState
- Identity and privileges: Id, Name, IsCurator
- AI integration: AIClient, AIClientType, AIClientConfig
- Services: ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem, Storage, TimeStorage
- Activity tracking: CurrentActivity via BeingActivity

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-110](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L110)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [DynamicBeingLoader.cs:24-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L157)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Architecture Overview
The Silicon Being architecture follows a body-brain pattern:
- Body (SiliconBeingBase and DefaultSiliconBeing): Manages lifecycle, scheduling, activity state, and service wiring.
- Brain (ContextManager): Orchestrates perception (history/pending messages), thinking (AI calls), acting (tool execution), speaking (response delivery), and remembering (persistence).

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+IAIClient? AIClient
+string? AIClientType
+Dictionary~string,object~? AIClientConfig
+bool IsUsingFallbackClient
+string? SoulContent
+ToolManager? ToolManager
+PermissionManager? PermissionManager
+ITimeStorage? TimeStorage
+IStorage? Storage
+Memory? Memory
+TaskSystem? TaskSystem
+TaskEnumerator? TaskEnumerator
+TimerSystem? TimerSystem
+WorkNoteSystem? WorkNoteSystem
+string? BeingDirectory
+bool IsCurator
+bool IsCustomCompiled
+string? CustomTypeName
+BeingActivity CurrentActivity
+void Tick(deltaTime)
+void SaveState()
+bool LoadState()
}
class DefaultSiliconBeing {
+BeingActivity CurrentActivity
+void Tick(deltaTime)
+void SaveState()
+bool LoadState()
}
class ISiliconBeingFactory {
+CreateBeing(id,name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase?
+DiscoverPersistedBeingIds() IEnumerable~Guid~
}
class DefaultSiliconBeingFactory {
}
class StateFileManager {
+LoadState(storage) BeingState?
+SaveState(storage,state) bool
}
class DynamicBeingLoader {
+LoadBeingType(beingId,storage) Type?
+SaveBeingCode(beingId,storage,source) bool
+CompileBeing(source,beingId) CompilationResult
}
class ContextManager {
+HasWork bool
+ThinkOnChatStreamAsync()
+ThinkOnGroupChatStreamAsync()
+ThinkOnTask(task)
+ThinkOnTimer(timer)
+ThinkOnProject()
+ThinkOnProjectContinue(session)
+ThinkOnMemoryCompress(data)
}
DefaultSiliconBeing --|> SiliconBeingBase
DefaultSiliconBeingFactory ..|> ISiliconBeingFactory
DefaultSiliconBeingFactory --> StateFileManager : "uses"
DefaultSiliconBeing --> ContextManager : "invokes"
DynamicBeingLoader --> SiliconBeingBase : "loads custom types"
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)
- [DefaultSiliconBeingFactory.cs:26-110](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L110)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)
- [DynamicBeingLoader.cs:24-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L157)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

## Detailed Component Analysis

### SiliconBeingBase: Foundation of All Beings
- Identity and Privileges
  - Id, Name uniquely identify a being.
  - IsCurator indicates highest privilege level based on configured CuratorGuid.
- AI Integration
  - AIClient, AIClientType, AIClientConfig allow per-being or global AI client configuration.
  - IsUsingFallbackClient tracks fallback usage during config changes.
- Services and Storage
  - ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, WorkNoteSystem, IStorage, ITimeStorage are wired at creation time.
  - BeingDirectory points to per-being data root; SoulContent auto-saves when modified.
- Lifecycle
  - Tick(deltaTime): abstract hook for processing work.
  - SaveState(): persists Name, AIClientType, AIClientConfig, and ToolActionPermissions.
  - LoadState(): restores persisted fields and initializes backups for change detection.
- WebView support
  - GetWebView()/CloseWebView() provide on-demand browser access.

```mermaid
flowchart TD
Start([Lifecycle Entry]) --> CheckStorage["Check Storage availability"]
CheckStorage --> |No| WarnLog["Warn and return"]
CheckStorage --> |Yes| BuildState["Build BeingState object"]
BuildState --> Persist["Write state.json via IStorage"]
Persist --> Done([Exit])
```

**Diagram sources**
- [SiliconBeingBase.cs:262-287](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L287)
- [StateFileManager.cs:73-86](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L73-L86)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)

### DefaultSiliconBeing: Default Body Implementation
- Activity Management
  - CurrentActivity reflects current brain scene or Idle/Stopped.
  - Error resilience: consecutive error threshold leads to Stopped; external disturbances reset counters.
- Tick Priorities
  - AI config change detection and rebuild
  - Continuation handling
  - Chat (single/group) with mention-aware group logic
  - Broadcast processing
  - Timers
  - Tasks (continuations and runnable enumeration)
  - Projects (curator-only attention checks)
  - Memory compression
- Brain Orchestration
  - ExecuteBrain selects streaming chat flows or other ThinkOnXxx methods.
  - Uses ContextManager to perform perception, thinking, acting, and memory updates.

```mermaid
sequenceDiagram
participant Manager as "SiliconBeingManager"
participant Being as "DefaultSiliconBeing"
participant Brain as "ContextManager"
participant AI as "IAIClient"
Manager->>Being : Tick(deltaTime)
Being->>Being : CheckAndRebuildAIClient()
alt Config changed or null client
Being-->>Manager : Return (rebuild done)
else No pending continuation
Being->>Brain : Detect HasWork / NeedsContinuation
alt Group chat mentioned
Being->>Brain : ThinkOnGroupChatStreamAsync()
else Single chat
Being->>Brain : ThinkOnChatStreamAsync()
end
Brain->>AI : Request with context
AI-->>Brain : Response (+ optional tool_calls)
Brain-->>Being : AIResponse
Being-->>Manager : Update CurrentActivity
else Other triggers (timer/task/project/compression)
Being->>Brain : ThinkOnXxx(...)
Brain-->>Being : AIResponse
Being-->>Manager : Update CurrentActivity
end
```

**Diagram sources**
- [DefaultSiliconBeing.cs:109-341](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L341)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

**Section sources**
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [DefaultSiliconBeing.cs:109-341](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L341)
- [ContextManager.cs:30-123](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L123)

### ISiliconBeingFactory and DefaultSiliconBeingFactory: Initialization and Wiring
- Responsibilities
  - CreateBeing: instantiate a being, resolve per-being directory, load soul, load/save state, create AI client, wire ToolManager and PermissionManager, initialize Memory, TaskSystem, TimerSystem, WorkNoteSystem.
  - LoadBeing: discover persisted being IDs and reconstruct instances.
  - DiscoverPersistedBeingIds: enumerate stored being directories.
- Curator Privileges
  - If being is curator, scan all tool assemblies including plugin assemblies; otherwise restrict scanning scope.
- AI Client Resolution
  - Per-being config takes precedence over global config; supports multiple client factories.

```mermaid
flowchart TD
A["CreateBeing(id,name)"] --> B["Resolve BeingDirectory"]
B --> C["Instantiate DefaultSiliconBeing"]
C --> D["Load SoulContent"]
D --> E["LoadState() or SaveState() if new"]
E --> F["Create IAIClient (per-being or global config)"]
F --> G["Wire ToolManager (curator vs normal)"]
G --> H["Wire PermissionManager"]
H --> I["Initialize Memory, TaskSystem, TimerSystem, WorkNoteSystem"]
I --> J["Return SiliconBeingBase"]
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:63-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L63-L206)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)

**Section sources**
- [DefaultSiliconBeingFactory.cs:26-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L206)
- [ISiliconBeingFactory.cs:19-42](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L42)

### DynamicBeingLoader: Custom Compiled Beings
- Purpose
  - Load, compile, and persist custom SiliconBeingBase-derived types from encrypted source.
  - Provide preview compilation without persistence.
- Security
  - Validates assembly references against an allowed list.
  - Scans source before saving and decrypts using being’s GUID as key.
- Fallback Behavior
  - If custom code fails to load or compile, the system falls back to the default implementation.

```mermaid
flowchart TD
Start([Load Being Type]) --> ReadEnc["Read code.enc"]
ReadEnc --> Exists{"Exists?"}
Exists --> |No| UseDefault["Use DefaultSiliconBeing"]
Exists --> |Yes| Decrypt["Decrypt with beingId"]
Decrypt --> ValidateRefs["Validate allowed references"]
ValidateRefs --> Compile["Compile via CompilationCore"]
Compile --> Success{"Success?"}
Success --> |No| UseDefault
Success --> |Yes| Instantiate["Find subclass of SiliconBeingBase"]
Instantiate --> SetFlags["Set IsCustomCompiled, CustomTypeName"]
SetFlags --> End([Return Type])
```

**Diagram sources**
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)

**Section sources**
- [DynamicBeingLoader.cs:24-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L157)
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)

### StatePersistence: SaveState and LoadState
- What is persisted
  - Name, AIClientType, AIClientConfig, ToolActionPermissions
- How it works
  - SaveState builds BeingState and writes state.json via IStorage.
  - LoadState reads state.json and populates being fields; sets backup configs for change detection.

```mermaid
flowchart TD
LStart([LoadState]) --> CheckStorage["Storage available?"]
CheckStorage --> |No| ReturnFalse["Return false"]
CheckStorage --> |Yes| Read["Read state.json"]
Read --> Found{"Found?"}
Found --> |No| ReturnFalse
Found --> |Yes| Apply["Apply Name, AIClientType, AIClientConfig, ToolActionPermissions"]
Apply --> Backups["Update backup configs"]
Backups --> ReturnTrue["Return true"]
```

**Diagram sources**
- [SiliconBeingBase.cs:289-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L289-L313)
- [StateFileManager.cs:46-65](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L46-L65)

**Section sources**
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)

### Curator Privileges and Being Management
- Curator identification
  - IsCurator compares being Id with configured CuratorGuid.
- Curator-specific behaviors
  - Full tool assembly scanning (including plugins)
  - Access to project management features
- CuratorTool interactions
  - Creating beings, listing beings, updating soul content, and triggering registration.

```mermaid
sequenceDiagram
participant User as "User"
participant Curator as "CuratorTool"
participant Factory as "DefaultSiliconBeingFactory"
participant Manager as "SiliconBeingManager"
User->>Curator : CreateBeing(name, soul)
Curator->>Factory : CreateBeing(id,name)
Factory-->>Curator : SiliconBeingBase
Curator->>Curator : Set SoulContent
Curator->>Curator : SaveState()
Curator->>Manager : RegisterBeing(newBeing)
Manager-->>User : Being created successfully
```

**Diagram sources**
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)

**Section sources**
- [SiliconBeingBase.cs:219-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L219-L224)
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)

### Extending SiliconBeingBase: Practical Examples
- Extend the base class by creating a new class inheriting SiliconBeingBase and implementing Tick, optionally overriding SaveState/LoadState.
- Handle activities by setting CurrentActivity appropriately within Tick and invoking ContextManager scenes as needed.
- Manage persistence by calling SaveState after meaningful state changes and ensuring LoadState restores necessary fields.

Concrete example paths:
- Base class definition and lifecycle hooks: [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- Default implementation patterns: [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- Factory wiring and curator behavior: [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)
- State persistence API: [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [DefaultSiliconBeingFactory.cs:125-206](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L125-L206)
- [StateFileManager.cs:20-108](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L108)

## Dependency Analysis
- Coupling
  - DefaultSiliconBeing depends on ContextManager for brain operations.
  - DefaultSiliconBeingFactory depends on ServiceLocator for storage/time/tool/plugin resolution and wires per-being services.
  - DynamicBeingLoader depends on CompilationCore and SecurityScanner for safe dynamic compilation.
- External Integrations
  - Multiple IAIClientFactory implementations for different AI providers.
  - Storage abstractions (IStorage, ITimeStorage, IWorkNoteStorage) enable pluggable backends.
- Potential Circular Dependencies
  - None observed among core files; dependencies flow from base to implementations and factories.

```mermaid
graph LR
SBB["SiliconBeingBase"] --> CM["ContextManager"]
DSB["DefaultSiliconBeing"] --> SBB
DSF["DefaultSiliconBeingFactory"] --> DSB
DSF --> SM["StateFileManager"]
DBL["DynamicBeingLoader"] --> SBB
CT["CuratorTool"] --> DSF
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [DefaultSiliconBeingFactory.cs:26-110](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L110)
- [StateFileManager.cs:20-40](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L40)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [DefaultSiliconBeing.cs:26-109](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L109)
- [DefaultSiliconBeingFactory.cs:26-110](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L26-L110)
- [StateFileManager.cs:20-40](file://src/SiliconLife.Core/SiliconBeing/StateFileManager.cs#L20-L40)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [CuratorTool.cs:161-194](file://src/SiliconLife.Common/Tools/CuratorTool.cs#L161-L194)

## Performance Considerations
- Tick efficiency
  - Early returns when already processing or no AIClient prevents redundant work.
  - Consecutive error counting avoids busy loops under failure conditions.
- AI client rebuilds
  - Change detection uses deep dictionary comparisons and effective type resolution to minimize unnecessary client recreation.
- Streaming chat
  - Stream-based chat methods reduce latency and improve responsiveness.
- Memory and storage
  - On-demand WebView creation reduces resource usage until needed.
  - State persistence is lightweight and only includes essential fields.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Being won’t start
  - Ensure SoulContent exists and is valid.
  - Verify AI client configuration (per-being or global) and that a compatible IAIClientFactory is available.
- Being stops unexpectedly
  - Check logs for consecutive errors; external disturbances (new chat messages) can reset the counter.
  - Confirm AI service availability and network connectivity.
- Tasks not executing
  - Verify TimerSystem and TaskSystem are initialized and have runnable items.
  - Review permission settings and tool action permissions.
- Custom code issues
  - Inspect security scan results and reference validation.
  - Ensure encryption keys (being GUID) match and code compiles successfully.

**Section sources**
- [DefaultSiliconBeing.cs:109-341](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L109-L341)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [silicon-being-guide.md:658-686](file://docs/en/silicon-being-guide.md#L658-L686)

## Conclusion
SiliconBeingBase provides a robust foundation for AI agents with clear lifecycle hooks, comprehensive service wiring, and flexible AI client configuration. DefaultSiliconBeing implements a resilient tick loop with prioritized scene detection and graceful error handling. The factory and state manager ensure consistent initialization and persistence, while DynamicBeingLoader enables secure customization through dynamic compilation. Curator privileges grant elevated capabilities for system-wide management. Together, these components form a cohesive, extensible architecture for building autonomous silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Activity States Reference
- BeingActivity values map to brain scenes and describe what the being is currently doing.
- Stopped state occurs after repeated failures and can be resumed by external disturbances.

**Section sources**
- [SiliconBeingBase.cs:21-49](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L21-L49)
- [silicon-being-guide.md:99-130](file://docs/en/silicon-being-guide.md#L99-L130)
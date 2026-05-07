# Silicon Being Base Architecture

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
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
This document describes the Silicon Being Base Architecture, focusing on the abstract base class design, core interfaces, and factory pattern implementation. It explains the base functionality including initialization, lifecycle management, and communication protocols. It documents factory methods for creating different silicon being types, default implementations, and extension points. Practical examples show how to extend the base class, implement custom silicon beings, and integrate with the factory system. Thread safety considerations, resource management, and performance optimization techniques are addressed throughout.

## Project Structure
The Silicon Being architecture spans multiple assemblies:
- Core runtime and abstractions live in SiliconLife.Core
- Default implementations and factories live in SiliconLife.Common
- Application and UI components live in SiliconLife.App
- Specialized builds (Fast, Speedy) live in SiliconLife.Fast and SiliconLife.Speedy

Key areas:
- SiliconBeing: base class, manager, systems (Memory, TaskSystem, TimerSystem)
- AI: ContextManager orchestrating brain scenes
- Tools: ToolManager for tool discovery and execution
- Security: PermissionManager and ACL
- Runtime: MainLoop, ServiceLocator, Config
- Factory: ISiliconBeingFactory and DefaultSiliconBeingFactory
- Compilation: DynamicBeingLoader for dynamic compilation and hot-reload

```mermaid
graph TB
subgraph "Core Runtime"
ML["MainLoop"]
SL["ServiceLocator"]
CFG["Config"]
end
subgraph "Silicon Being"
SB["SiliconBeingBase"]
DSB["DefaultSiliconBeing"]
SBM["SiliconBeingManager"]
F["ISiliconBeingFactory"]
DF["DefaultSiliconBeingFactory"]
end
subgraph "Systems"
CM["ContextManager"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
TM["ToolManager"]
PM["PermissionManager"]
end
ML --> SBM
SL --> SBM
SL --> DF
DF --> DSB
SB --> DSB
SBM --> DSB
DSB --> CM
DSB --> MEM
DSB --> TS
DSB --> TMS
DSB --> TM
DSB --> PM
CM --> TM
CM --> PM
```

**Diagram sources**
- [MainLoop.cs:18-75](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L75)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)
- [Memory.cs:113-200](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L200)
- [TaskSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L1-L200)
- [TimerSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L200)
- [ToolManager.cs:24-200](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L200)
- [PermissionManager.cs:27-200](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L200)

**Section sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)
- [MainLoop.cs:18-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L125)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)

## Core Components
- SiliconBeingBase: Abstract base class defining identity, AI client configuration, soul content, and the Tick contract. It exposes per-being systems (Memory, TaskSystem, TimerSystem, WorkNoteSystem) and permission/permission manager.
- DefaultSiliconBeing: Concrete implementation of the base class. Implements the tick loop, AI client change detection, session building, brain scene execution, timer processing, project work detection, memory compression, and WebView lifecycle.
- ISiliconBeingFactory and DefaultSiliconBeingFactory: Factory interface and default implementation that create per-being instances, initialize storage, load/save state, build AI clients, and wire up systems and managers.
- SiliconBeingManager: Lifecycle manager that executes Tick on each being on a temporary thread with timeout protection and circuit breaker logic. Supports dynamic replacement/migration of beings and permission callback updates.
- ContextManager: Brain orchestrator that loads context, detects continuation, executes tool loops, and manages chat/timer/task/project scenes.
- Systems: Memory, TaskSystem, TimerSystem provide specialized capabilities for persistent memory, task orchestration, and calendar-aware timers.
- ToolManager and PermissionManager: Tool discovery and execution, and permission evaluation with frequency caching, callbacks, and ACL.
- ServiceLocator and MainLoop: Central service registry and the runtime tick loop that coordinates all components.

**Section sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)
- [Memory.cs:113-200](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L200)
- [TaskSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L1-L200)
- [TimerSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L200)
- [ToolManager.cs:24-200](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L200)
- [PermissionManager.cs:27-200](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L200)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L125)

## Architecture Overview
The architecture follows a factory-driven lifecycle:
- Factory constructs a DefaultSiliconBeing with per-being storage, AI client, and systems.
- MainLoop periodically invokes SiliconBeingManager, which schedules each being’s Tick on a dedicated thread with timeout/circuit breaker.
- DefaultSiliconBeing’s Tick orchestrates ContextManager brain scenes, handles tool loops, and updates activity state.
- Systems (Memory, TaskSystem, TimerSystem) persist and coordinate long-term and scheduled work.
- ServiceLocator provides centralized access to shared services and per-being PermissionManager registries.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant Runner as "SiliconBeingRunner"
participant Being as "DefaultSiliconBeing"
participant CM as "ContextManager"
ML->>SBM : "OnTick(deltaTime)"
SBM->>Runner : "Execute(deltaTime)"
Runner->>Runner : "Start worker thread"
Runner->>Being : "Tick(deltaTime)"
Being->>CM : "Build session list and detect work"
alt "Continuation or pending messages"
Being->>CM : "ThinkOnChat / ThinkOnChatStreamAsync"
else "Timer"
Being->>CM : "ThinkOnTimerStep"
else "Task"
Being->>CM : "ThinkOnTask"
else "Project"
Being->>CM : "ThinkOnProject"
else "Memory compression"
Being->>CM : "ThinkOnMemoryCompress"
else "Idle"
Being->>Being : "Set CurrentActivity = Idle"
end
Runner-->>SBM : "Return success/failure"
```

**Diagram sources**
- [MainLoop.cs:172-189](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L189)
- [SiliconBeingManager.cs:285-328](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L285-L328)
- [SiliconBeingManager.cs:47-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L163)
- [DefaultSiliconBeing.cs:162-320](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L162-L320)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)

## Detailed Component Analysis

### SiliconBeingBase: Abstract Base Class
- Identity and configuration: Id, Name, AIClient, AIClientType, AIClientConfig, SoulContent, BeingDirectory.
- Per-being subsystems: Memory, TaskSystem, TimerSystem, WorkNoteSystem, ToolManager, PermissionManager, TimeStorage, Storage.
- Activity model: CurrentActivity enum representing brain scenes (Idle, SingleChat, GroupChat, Task, Timer, Project, MemoryCompression, Stopped).
- Lifecycle contract: Tick(TimeSpan deltaTime) abstract method invoked by the manager each tick.

Thread-safety considerations:
- Public properties are generally not guarded; consumers should treat them as read-mostly and avoid concurrent mutation.
- Subsystems (Memory, TaskSystem, TimerSystem) are owned per being and should be accessed consistently within the being’s Tick context.

Resource management:
- AIClient is disposed via factory-created clients; ensure proper disposal when replacing clients.
- Storage and TimeStorage are per-being and should be closed when shutting down a being.

**Section sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)

### DefaultSiliconBeing: Concrete Implementation
Key behaviors:
- Tick prioritizes AI config change detection, then continuation, then chat, timer, task, project, memory compression, and finally idle.
- Maintains activity state via CurrentActivity and a consecutive error counter to detect and recover from failures.
- AI client change detection compares current vs backup configs and rebuilds the client when needed.
- Session building aggregates single chats with the user and other beings.
- Brain scene execution logs, streams chat, and handles tool call loops.
- Timer processing executes one timer per tick with step-by-step state transitions.
- Project work detection checks assigned projects for pending tasks.
- Memory compression is triggered when Memory indicates compression is needed.
- WebView is created on-demand and closed explicitly.

Concurrency and error handling:
- Uses volatile flags and a processing guard to prevent overlapping Tick invocations.
- Wraps execution in try/catch, increments consecutive error count on failure, resets on success.
- Circuit breaker logic prevents runaway threads.

Practical examples:
- To extend: derive a new class from SiliconBeingBase, override Tick, and optionally override SaveState/LoadState to persist custom state.
- To integrate with factory: implement a custom factory that returns your derived type and wires up custom systems.

**Section sources**
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)

### ISiliconBeingFactory and DefaultSiliconBeingFactory
Factory responsibilities:
- CreateBeing: Ensures a unique ID, prepares data directory, and constructs a DefaultSiliconBeing with configured systems and managers.
- LoadBeing: Restores a being from its directory, loading state and soul content.
- AI client creation: Chooses factory by type (OllamaClient, DashScopeClient, VolcengineArkClient) and instantiates clients using either being-level or global config.
- System wiring: Creates Memory, TaskSystem, TimerSystem, WorkNoteSystem, ToolManager, PermissionManager, and per-being storages.

Extension points:
- Custom factory: Implement ISiliconBeingFactory to return your own derived SiliconBeingBase subclass.
- Custom AI clients: Extend IAIClientFactory and register in the factory switch.

**Section sources**
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)

### SiliconBeingManager and SiliconBeingRunner
Lifecycle management:
- Registers beings and assigns runners with configurable timeouts and max timeout counts.
- Executes Tick on a temporary thread per being with Join(timeout) and aggressive kill if needed.
- Circuit breaker: After exceeding MaxTimeoutCount, the runner enters a cooldown period and skips subsequent ticks until reset.

Dynamic replacement:
- ReplaceBeing: Swaps a being with a dynamically compiled type, migrating state and updating PermissionManager registry.
- ReplaceWithDefault: Reverts a being to the default implementation via the factory.
- ReplacePermissionCallback: Applies a custom compiled IPermissionCallback to a specific being without restarting.

State migration:
- Copies AIClient, SoulContent, ToolManager, and selected systems from old to new being.

**Section sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)

### ContextManager: Brain Orchestration
Responsibilities:
- Loads recent messages into context (bounded window), detects continuation, and determines if work exists.
- Executes brain scenes: ThinkOnChat (streaming), ThinkOnTask, ThinkOnTimerStep, ThinkOnProject, ThinkOnMemoryCompress.
- Manages tool call loops: feeds tool results back to AI until a plain text response is produced.
- Persists outcomes and marks messages as read.

Integration:
- Works with DefaultSiliconBeing to drive brain scenes and with ToolManager/PermissionManager for tool execution and permissions.

**Section sources**
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)

### Systems: Memory, TaskSystem, TimerSystem
- Memory: Stores MemoryEntry items with timestamps, related beings, type, and keywords; supports time-indexed queries and compression.
- TaskSystem: Manages TaskItem lifecycles, dependencies, priorities, and project assignments.
- TimerSystem: Manages TimerItem with calendar-aware triggers, execution states, and step-by-step processing.

**Section sources**
- [Memory.cs:113-200](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L200)
- [TaskSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L1-L200)
- [TimerSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L200)

### ToolManager and PermissionManager
- ToolManager: Discovers tools via reflection, supports curator-only vs normal tool visibility, and scans assemblies/plugins.
- PermissionManager: Evaluates permissions with frequency cache, domain-specific callback, curator AskUser path, and Global ACL fallback.

**Section sources**
- [ToolManager.cs:24-200](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L200)
- [PermissionManager.cs:27-200](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L200)

### ServiceLocator and MainLoop
- ServiceLocator: Central registry for services and per-being PermissionManager instances; provides factories for storages and WebView.
- MainLoop: Coordinates tick scheduling, registers/unregisters TickObject instances, and maintains watchdog monitoring.

**Section sources**
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L125)

### Dynamic Compilation Integration
- DynamicBeingLoader: Loads, decrypts, compiles, and instantiates custom silicon being code; falls back to default type on failure.
- Integration: SiliconBeingManager can replace a being with a compiled type or revert to default, migrating state and permissions.

**Section sources**
- [DynamicBeingLoader.cs:24-200](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L200)
- [SiliconBeingManager.cs:330-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L330-L567)

## Dependency Analysis
High-level dependencies:
- DefaultSiliconBeing depends on ContextManager, Memory, TaskSystem, TimerSystem, ToolManager, PermissionManager, and AI client.
- DefaultSiliconBeingFactory depends on ServiceLocator for storages, factories, and project manager; constructs per-being systems.
- SiliconBeingManager depends on MainLoop and Config for timing and limits; uses ServiceLocator for permission manager registry.
- ContextManager depends on ChatSystem, ToolManager, PermissionManager, and AI client.
- ServiceLocator centralizes access to shared services and per-being PermissionManager.

```mermaid
classDiagram
class SiliconBeingBase
class DefaultSiliconBeing
class ISiliconBeingFactory
class DefaultSiliconBeingFactory
class SiliconBeingManager
class SiliconBeingRunner
class ContextManager
class Memory
class TaskSystem
class TimerSystem
class ToolManager
class PermissionManager
class ServiceLocator
class MainLoop
class Config
DefaultSiliconBeing --|> SiliconBeingBase
DefaultSiliconBeingFactory ..> ISiliconBeingFactory
DefaultSiliconBeingFactory --> DefaultSiliconBeing
DefaultSiliconBeing --> ContextManager
DefaultSiliconBeing --> Memory
DefaultSiliconBeing --> TaskSystem
DefaultSiliconBeing --> TimerSystem
DefaultSiliconBeing --> ToolManager
DefaultSiliconBeing --> PermissionManager
SiliconBeingManager --> SiliconBeingRunner
SiliconBeingManager --> DefaultSiliconBeing
MainLoop --> SiliconBeingManager
ServiceLocator --> DefaultSiliconBeingFactory
ServiceLocator --> PermissionManager
Config --> MainLoop
```

**Diagram sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)
- [Memory.cs:113-200](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L200)
- [TaskSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L1-L200)
- [TimerSystem.cs:1-200](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1-L200)
- [ToolManager.cs:24-200](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L200)
- [PermissionManager.cs:27-200](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L200)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L125)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)

**Section sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeing.cs:26-788](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L788)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [SiliconBeingManager.cs:170-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L567)
- [ContextManager.cs:30-200](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L200)
- [ServiceLocator.cs:20-162](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L162)
- [MainLoop.cs:18-125](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L125)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)

## Performance Considerations
- Tick timeout and circuit breaker: Each being runs on a separate thread with a configurable timeout; exceeding MaxTimeoutCount triggers a cooldown to prevent overload.
- Context window: ContextManager limits recent messages to reduce token usage and memory footprint.
- Tool call loop batching: DefaultSiliconBeing processes one timer per tick and one task per tick to bound CPU usage.
- Storage I/O: Per-being storage minimizes contention; ensure async-friendly storage backends where applicable.
- Reflection scanning: ToolManager scans assemblies; cache results and avoid frequent rescan operations.
- WebView lifecycle: DefaultSiliconBeing creates WebView on demand and closes it explicitly to free resources.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- AI client initialization failures: Factory logs warnings and retries on next tick; verify global and per-being AI configurations.
- Being stuck in Stopped: Consecutive error threshold triggers; external disturbances (pending chat) reset the counter and allow recovery.
- Timeout and circuit breaker: If a being exceeds MaxTimeoutCount, it enters cooldown; check for blocking operations or heavy tool calls.
- Permission denials: PermissionManager evaluates frequency cache, callback, and ACL; verify callback and ask handler configuration.
- Dynamic compilation failures: DynamicBeingLoader throws on invalid references or compilation errors; inspect logs and ensure allowed references.

**Section sources**
- [DefaultSiliconBeing.cs:162-320](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L162-L320)
- [DefaultSiliconBeingFactory.cs:218-249](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L218-L249)
- [SiliconBeingManager.cs:47-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L163)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)

## Conclusion
The Silicon Being Base Architecture provides a robust, extensible foundation for autonomous digital beings. The abstract base class defines a clear contract, while the default implementation demonstrates a complete brain pipeline. The factory pattern enables flexible instantiation and dynamic replacement. The manager and runtime ensure safe, monitored execution with timeouts and circuit breakers. Systems and managers encapsulate specialized capabilities, and the service locator centralizes access to shared services. Together, these components support scalable, maintainable, and secure silicon being ecosystems.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Extension Examples
- Extending SiliconBeingBase:
  - Derive a new class and override Tick to implement custom brain logic.
  - Override SaveState/LoadState to persist custom properties.
  - Wire up custom systems in your factory.
- Implementing a custom silicon being:
  - Implement ISiliconBeingFactory.CreateBeing to return your derived type.
  - Configure AI client selection and system wiring similar to DefaultSiliconBeingFactory.
- Integrating with the factory system:
  - Register your factory via ServiceLocator and ensure it is discoverable by SiliconBeingManager.

**Section sources**
- [SiliconBeingBase.cs:51-214](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L51-L214)
- [DefaultSiliconBeingFactory.cs:24-283](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L283)
- [ServiceLocator.cs:78-107](file://src/SiliconLife.Core/ServiceLocator.cs#L78-L107)
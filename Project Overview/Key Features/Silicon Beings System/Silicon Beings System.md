# Silicon Beings System

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [TimerSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [ProjectTaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [WorkNoteEntry.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs)
- [SoulFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs)
- [architecture.md](file://docs/en/architecture.md)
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
The Silicon Beings System is an autonomous AI agent framework that models each agent as a “silicon being” with a distinct identity, personality, and capabilities. The system separates the “body” (runtime lifecycle and trigger detection) from the “brain” (contextual reasoning and tool execution), enabling modular, evolvable, and secure AI agents. Each being maintains its own memory, tasks, timers, and work notes, and can evolve by replacing its implementation at runtime while preserving state.

## Project Structure
The system is organized around a core library (SiliconLife.Core) that defines abstractions and shared infrastructure, and a common library (SiliconLife.Common) that provides default implementations and factories. Documentation is included in docs/en for architecture and user guides.

```mermaid
graph TB
subgraph "Core Library (SiliconLife.Core)"
SB["SiliconBeingBase"]
SBM["SiliconBeingManager"]
IF["ISiliconBeingFactory"]
MEM["Memory"]
TS["TaskSystem"]
TMS["TimerSystem"]
PTS["ProjectTaskSystem"]
WNS["WorkNoteSystem"]
WNE["WorkNoteEntry"]
SFM["SoulFileManager"]
end
subgraph "Common Library (SiliconLife.Common)"
DSB["DefaultSiliconBeing"]
DSBF["DefaultSiliconBeingFactory"]
end
subgraph "Documentation"
DOC_ARCH["architecture.md"]
DOC_GUIDE["silicon-being-guide.md"]
end
DSBF --> DSB
DSBF --> MEM
DSBF --> TS
DSBF --> TMS
DSBF --> WNS
SBM --> SB
SB --> DSB
SB --> MEM
SB --> TS
SB --> TMS
SB --> WNS
DSB --> SB
DSB --> SBM
DSBF --> IF
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)
- [architecture.md:1-528](file://docs/en/architecture.md#L1-L528)
- [silicon-being-guide.md:1-569](file://docs/en/silicon-being-guide.md#L1-L569)

**Section sources**
- [architecture.md:66-115](file://docs/en/architecture.md#L66-L115)
- [silicon-being-guide.md:7-27](file://docs/en/silicon-being-guide.md#L7-L27)

## Core Components
- SiliconBeingBase: Abstract base defining identity, AI client configuration, personality (soul), and subsystems (Memory, TaskSystem, TimerSystem, WorkNoteSystem). It exposes an abstract Tick method and lifecycle hooks.
- DefaultSiliconBeing: Concrete body implementation that orchestrates trigger detection across chat, timers, tasks, and memory compression, and delegates reasoning to the brain (ContextManager).
- SiliconBeingManager: Orchestrator that schedules beings’ Tick on dedicated threads with timeouts and circuit breakers, and supports dynamic replacement of being implementations.
- ISiliconBeingFactory and DefaultSiliconBeingFactory: Factory pattern for creating beings with ToolManager, PermissionManager, and per-being subsystems.
- Memory: Time-indexed memory with compression and retrieval helpers for chat context.
- TaskSystem: Task lifecycle management with dependencies, priorities, and state transitions.
- TimerSystem: Calendar-aware scheduling with recurring and one-shot timers, execution state machine, and step-by-step processing.
- ProjectTaskSystem: Project-scoped task management independent from individual beings.
- WorkNoteSystem: Page-based personal notes with search, directory generation, and visibility controls.
- SoulFileManager: Persists and loads the soul file per being.

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)

## Architecture Overview
The system uses a clock-driven main loop with a SiliconBeingManager proxy that schedules beings’ Tick on temporary threads with timeouts and circuit breakers. The body detects triggers (continuation, chat, timers, tasks, memory compression), while the brain (ContextManager) performs reasoning and tool execution. Beings persist state, memory, tasks, and notes independently.

```mermaid
sequenceDiagram
participant Main as "Main Loop"
participant Manager as "SiliconBeingManager"
participant Runner as "SiliconBeingRunner"
participant Being as "SiliconBeing (Body)"
participant Brain as "ContextManager (Brain)"
Main->>Manager : "OnTick(deltaTime)"
Manager->>Runner : "Execute(deltaTime)"
Runner->>Being : "Tick(deltaTime)"
alt "AI config changed"
Being->>Being : "Rebuild AI client"
else "Has continuation"
Being->>Brain : "ThinkContinuation()"
else "Pending chat"
Being->>Brain : "ThinkOnChat()"
else "Timer work"
Being->>Brain : "ThinkOnTimerStep(timer)"
else "Task work"
Being->>Brain : "ThinkOnTask(task)"
else "Memory compression"
Being->>Brain : "ThinkOnMemoryCompress(level)"
end
Brain-->>Being : "Response (tool calls, text)"
Being-->>Runner : "Complete"
Runner-->>Manager : "Success/Failure"
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)
- [architecture.md:29-63](file://docs/en/architecture.md#L29-L63)

**Section sources**
- [architecture.md:29-63](file://docs/en/architecture.md#L29-L63)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)

## Detailed Component Analysis

### SiliconBeingBase Abstraction
- Identity and personality: Id, Name, SoulContent (auto-saved to soul.md), IsCurator.
- AI configuration: AIClient, AIClientType, AIClientConfig with backup tracking for change detection.
- Subsystems: Memory, TaskSystem, TimerSystem, WorkNoteSystem, ToolManager, PermissionManager, TimeStorage, BeingDirectory.
- Lifecycle: abstract IsIdle and Tick(TimeSpan) for orchestration.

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
```

**Diagram sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)

**Section sources**
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)

### DefaultSiliconBeing (Body)
- Trigger detection order: AI config change > continuation > chat > timer > task > memory compression.
- AI client rebuild on config changes with deep comparison and backup updates.
- WebView support created on demand for browser automation.
- State persistence via SaveState/LoadState and soul.md.

```mermaid
flowchart TD
Start(["Tick Entry"]) --> CheckCfg["Check AI config change"]
CheckCfg --> |Changed| Rebuild["Rebuild AI client"]
CheckCfg --> |No| Processing["_isProcessing?"]
Rebuild --> Processing
Processing --> |Processing| End
Processing --> |Idle| Sessions["Build session list"]
Sessions --> Continuation{"Has continuation?"}
Continuation --> |Yes| ThinkCont["ThinkContinuation"]
Continuation --> |No| Pending{"Has pending messages?"}
Pending --> |Yes| ThinkChat["ThinkOnChat"]
Pending --> |No| Timers{"Timer work?"}
Timers --> |Yes| ThinkTimer["ThinkOnTimerStep"]
Timers --> |No| Tasks{"Task work?"}
Tasks --> |Yes| ThinkTask["ThinkOnTask"]
Tasks --> |No| MemComp{"Memory compression?"}
MemComp --> |Yes| ThinkMem["ThinkOnMemoryCompress"]
MemComp --> |No| End
ThinkCont --> End
ThinkChat --> End
ThinkTimer --> End
ThinkTask --> End
ThinkMem --> End
```

**Diagram sources**
- [DefaultSiliconBeing.cs:170-270](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L170-L270)

**Section sources**
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)

### SiliconBeingManager Orchestration
- Manages beings in a thread-safe list with per-being SiliconBeingRunner.
- Executes Tick on temporary threads with timeout and circuit breaker (after N consecutive timeouts, cooldown).
- Supports dynamic replacement of being implementations and migration of state.
- Provides ReplaceWithDefault and ReplacePermissionCallback for self-evolution.

```mermaid
classDiagram
class SiliconBeingManager {
-SiliconBeingBase[] _beings
-Dictionary~SiliconBeingBase,SiliconBeingRunner~ _runners
+Start()
+Stop()
+RegisterBeing(being)
+UnregisterBeing(being)
+GetBeing(beingId) SiliconBeingBase
+GetAllBeings() SiliconBeingBase[]
+ReplaceBeing(beingId,newType) bool
+ReplaceWithDefault(beingId)
+ReplacePermissionCallback(beingId,callbackType)
+ResetPermissionCallback(beingId)
+OnTick(deltaTime)
}
class SiliconBeingRunner {
-SiliconBeingBase _being
-int _maxTimeoutCount
-ConfigDataBase _config
-int _consecutiveTimeoutCount
-bool _circuitBreakerTripped
-DateTime _circuitBreakerResetTime
+Execute(deltaTime) bool
+IsCircuitBreakerTripped bool
+ResetIfNeeded()
}
SiliconBeingManager --> SiliconBeingRunner : "manages"
```

**Diagram sources**
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

**Section sources**
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)

### Factory Pattern: ISiliconBeingFactory and DefaultSiliconBeingFactory
- Creates per-being ToolManager (curator vs non-curator), PermissionManager, TimeStorage, IStorage, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
- Loads or saves state.json and soul.md, and initializes AI clients based on being-level or global configuration.

```mermaid
classDiagram
class ISiliconBeingFactory {
<<interface>>
+CreateBeing(id,name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeingFactory {
-Dictionary~string,object~ _globalAIConfig
-IStorage _storage
-ITimeStorage _timeStorage
-string _dataDirectory
-IPermissionCallback _permissionCallback
-IPermissionAskHandler _askHandler
+CreateBeing(id,name) SiliconBeingBase
+LoadBeing(beingDirectory) SiliconBeingBase
}
class DefaultSiliconBeing
DefaultSiliconBeingFactory ..|> ISiliconBeingFactory
DefaultSiliconBeingFactory --> DefaultSiliconBeing : "creates"
```

**Diagram sources**
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)

**Section sources**
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)

### Memory Management
- Time-indexed storage with hierarchical compression (year → month → day → hour → minute).
- Query by time range, recent retrieval, and search by keywords.
- Memory context injection for chat via GetMemoryContextForChat.

```mermaid
flowchart TD
A["Add/Query/Search"] --> B["TimeStorage Write/Query"]
B --> C{"Should compress?"}
C --> |Yes| D["FindLevelToCompress()"]
D --> E["AddSummary(level)"]
C --> |No| F["Return entries"]
E --> F
```

**Diagram sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)

**Section sources**
- [Memory.cs:113-696](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L113-L696)

### Task System
- TaskItem lifecycle: Pending → Running → Completed/Failed/Cancelled.
- Dependencies, priority, assignees, and metadata.
- Runnable task selection and circular dependency detection.

```mermaid
stateDiagram-v2
[*] --> Pending
Pending --> Running : "Start"
Running --> Completed : "Complete"
Running --> Failed : "Fail"
Pending --> Cancelled : "Cancel"
```

**Diagram sources**
- [TaskSystem.cs:21-47](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L21-L47)
- [TaskSystem.cs:52-201](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L52-L201)

**Section sources**
- [TaskSystem.cs:242-718](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs#L242-L718)

### Timer System
- TimerItem with calendar-based conditions, execution state machine, and step-by-step processing.
- Pending checker and calendar resolver integrate with multiple calendar systems.

```mermaid
stateDiagram-v2
[*] --> Active
Active --> Paused : "Pause"
Paused --> Active : "Resume"
Active --> Triggered : "Once timer fires"
Active --> Active : "Recurring next occurrence"
Triggered --> Cancelled : "Cancel"
```

**Diagram sources**
- [TimerSystem.cs:18-58](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L18-L58)
- [TimerSystem.cs:133-397](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L133-L397)

**Section sources**
- [TimerSystem.cs:477-1095](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L477-L1095)

### Project Task System
- Project-scoped tasks independent from individual beings, with assignees and shared lifecycle.

**Section sources**
- [ProjectTaskSystem.cs:20-381](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L20-L381)

### Work Note System
- Page-based notes with summary, content, keywords, visibility, and authorship.
- Directory generation and search across content, summary, and keywords.

```mermaid
classDiagram
class WorkNoteSystem {
+int PageCount
+CreateNote(summary,content,keywords,visibility,authorGuid) WorkNoteEntry
+ReadNote(pageNumber) WorkNoteEntry
+ReadNote(noteId) WorkNoteEntry
+UpdateNote(pageNumber,content,summary,keywords,modifiedByGuid) WorkNoteEntry
+DeleteNote(pageNumber) bool
+ListNotes() WorkNoteEntry[]
+GenerateDirectory() string
+SearchNotes(keyword,maxCount) WorkNoteEntry[]
}
class WorkNoteEntry {
+Guid Id
+int PageNumber
+string Summary
+string Content
+WorkNoteOwnerType OwnerType
+string OwnerId
+WorkNoteVisibility Visibility
+DateTime CreatedAt
+DateTime UpdatedAt
+Guid AuthorGuid
+Guid ModifiedByGuid
+int Version
+string Keywords
}
WorkNoteSystem --> WorkNoteEntry : "manages"
```

**Diagram sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

**Section sources**
- [WorkNoteSystem.cs:21-226](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs#L21-L226)
- [WorkNoteEntry.cs:20-140](file://src/SiliconLife.Core/SiliconBeing/WorkNoteEntry.cs#L20-L140)

### Personality Management and Self-Improvement
- Personality and behavior are defined in the soul file (Markdown) and auto-saved when modified.
- Self-evolution via dynamic compilation and replacement of being implementations with state migration.
- Custom permission callbacks can be compiled and injected per being.

```mermaid
sequenceDiagram
participant AI as "AI"
participant Manager as "SiliconBeingManager"
participant Being as "SiliconBeing"
AI->>Manager : "ReplaceBeing(beingId,newType)"
Manager->>Manager : "MigrateState(old,new)"
Manager->>Being : "Unregister old instance"
Manager->>Being : "Register new instance"
AI->>Manager : "ReplacePermissionCallback(beingId,callbackType)"
Manager->>Being : "Inject compiled callback"
```

**Diagram sources**
- [SiliconBeingManager.cs:315-504](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L504)
- [DefaultSiliconBeingFactory.cs:209-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L209-L276)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)

**Section sources**
- [SiliconBeingManager.cs:305-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L305-L544)
- [DefaultSiliconBeingFactory.cs:209-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L209-L276)
- [SoulFileManager.cs:19-92](file://src/SiliconLife.Core/SiliconBeing/SoulFileManager.cs#L19-L92)

## Dependency Analysis
- SiliconBeingBase aggregates subsystems and references shared services (ToolManager, PermissionManager, TimeStorage, IStorage).
- DefaultSiliconBeing depends on ChatSystem sessions, ContextManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.
- SiliconBeingManager depends on Config for timeouts and curators, and orchestrates thread safety and circuit breakers.
- DefaultSiliconBeingFactory constructs per-being subsystems and registers PermissionManagers.

```mermaid
graph LR
DSB["DefaultSiliconBeing"] --> SB["SiliconBeingBase"]
DSB --> SBM["SiliconBeingManager"]
DSB --> MEM["Memory"]
DSB --> TS["TaskSystem"]
DSB --> TMS["TimerSystem"]
DSB --> WNS["WorkNoteSystem"]
DSBF["DefaultSiliconBeingFactory"] --> DSB
DSBF --> MEM
DSBF --> TS
DSBF --> TMS
DSBF --> WNS
SBM --> SB
```

**Diagram sources**
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)

**Section sources**
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)

## Performance Considerations
- Each being’s Tick runs on a temporary thread with a configurable timeout and circuit breaker to prevent starvation.
- Timeouts increment a counter; after threshold, a cooldown prevents immediate retries.
- Memory compression reduces storage and query overhead by summarizing older periods.
- Task and timer systems use efficient sorting and pending checks to minimize unnecessary processing.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Being won’t start: verify soul.md exists and AI client configuration is valid.
- Unexpected stops: inspect logs for errors, AI service availability, and memory usage.
- Tasks not executing: confirm TimerSystem is running, task priority/scheduling, and permissions.

**Section sources**
- [silicon-being-guide.md:541-569](file://docs/en/silicon-being-guide.md#L541-L569)

## Conclusion
The Silicon Beings System provides a robust, modular framework for autonomous AI agents. Its separation of body and brain, factory-based instantiation, and per-being subsystems enable flexible personality definition, task and timer orchestration, persistent memory, and self-evolution. The orchestration layer ensures fairness, resilience, and observability through timeouts, circuit breakers, and performance monitoring.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Personality configuration via soul.md
  - Define personality, capabilities, behavior guidelines, and knowledge domain in Markdown.
  - The system auto-saves soul changes to soul.md in each being’s directory.

- Behavior customization
  - Modify AIClientType and AIClientConfig on the being to switch AI providers or tune parameters.
  - The body detects changes and rebuilds the AI client accordingly.

- Entity lifecycle management
  - Create via DefaultSiliconBeingFactory, register with SiliconBeingManager, and manage via ReplaceBeing/ReplaceWithDefault for self-evolution.
  - Use SaveState/LoadState to persist runtime state.

- Relationship with chat and project management
  - DefaultSiliconBeing builds sessions with the project user and other beings, integrating with ChatSystem.
  - ProjectTaskSystem provides project-scoped tasks independent of individual beings.

**Section sources**
- [silicon-being-guide.md:29-73](file://docs/en/silicon-being-guide.md#L29-L73)
- [DefaultSiliconBeing.cs:54-139](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L54-L139)
- [DefaultSiliconBeingFactory.cs:74-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L207)
- [SiliconBeingManager.cs:216-238](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L216-L238)
- [ProjectTaskSystem.cs:95-133](file://src/SiliconLife.Core/SiliconBeing/ProjectTaskSystem.cs#L95-L133)
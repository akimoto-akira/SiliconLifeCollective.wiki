# AI Agent Framework

<cite>
**Referenced Files in This Document**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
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
This document explains the AI agent framework centered around SiliconBeingBase, dynamic code compilation and loading via DynamicBeingLoader, memory management, context handling, tool execution, and runtime evolution. It also covers security scanning, safe execution environment, lifecycle management, state persistence, and inter-agent communication patterns. Concrete examples reference actual source files to illustrate agent creation, code modification, and runtime replacement.

## Project Structure
The AI agent framework is implemented primarily under src/SiliconLife.Core with key subsystems:
- SiliconBeing: base being, manager, memory, task/timer systems
- Compilation: Roslyn-based dynamic compilation, security scanning, loader
- AI: ContextManager orchestrating conversation flow and tool call loops
- Tools: Tool discovery, permission filtering, execution
- Chat: Session management and message routing

```mermaid
graph TB
subgraph "Agent Core"
SBB["SiliconBeingBase"]
SBM["SiliconBeingManager"]
MEM["Memory"]
end
subgraph "AI Orchestration"
CM["ContextManager"]
CS["ChatSystem"]
end
subgraph "Dynamic Code"
DBL["DynamicBeingLoader"]
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SS["SecurityScanner"]
end
subgraph "Tools"
TM["ToolManager"]
end
SBB --> CM
SBB --> TM
SBB --> MEM
SBM --> SBB
CM --> CS
CM --> TM
DBL --> CC
DCE --> CC
DBL --> SS
DCE --> SS
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)

## Core Components
- SiliconBeingBase: Abstract base for all beings; holds identity, AI client, tools, permissions, memory, timers, tasks, work notes, storage, and WebView. Provides SaveState/LoadState and activity tracking.
- SiliconBeingManager: Lifecycle manager; discovers, registers, ticks beings with timeouts and circuit breakers; supports runtime replacement and migration.
- ContextManager: Orchestrates per-scenario context (chat, timer, task, project), builds AI requests with token-budget trimming, manages tool-call loops, and persists messages.
- Memory: Time-indexed memory system with importance decay, state classification, and hierarchical compression summaries.
- ToolManager: Discovers tools, filters by scenario and action-level permissions, executes tools, records outcomes to memory.
- DynamicBeingLoader: Loads, decrypts, compiles, and instantiates custom being types and permission callbacks from encrypted storage.
- SecurityScanner: Static analysis of source code and assembly references to enforce safe subset.
- DynamicCompilationExecutor: High-level API to compile and instantiate types with security checks.
- CompilationCore: Low-level Roslyn compilation engine used by both executors.
- ChatSystem: Centralized session and broadcast messaging for inter-agent communication.

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)

## Architecture Overview
High-level runtime flow:
- Manager ticks each being on a bounded thread with timeout and circuit breaker.
- Being’s Tick delegates to ContextManager which loads history, fetches pending messages, builds an AI request (with optional token budget), calls IAIClient, handles tool calls, and persists results.
- DynamicBeingLoader enables runtime evolution by compiling and replacing being implementations or permission callbacks.
- SecurityScanner enforces static safety before any compilation/persistence.

```mermaid
sequenceDiagram
participant M as "SiliconBeingManager"
participant B as "SiliconBeingBase"
participant C as "ContextManager"
participant A as "IAIClient"
participant T as "ToolManager"
participant CH as "ChatSystem"
M->>B : Execute Tick(deltaTime)
B->>C : Create/Resume context
C->>CH : Load history + unread messages
C->>C : Build AIRequest (token budget if available)
C->>A : Send request
A-->>C : Response (text or tool_calls)
alt tool_calls present
C->>T : ExecuteTool(name, params)
T-->>C : ToolResult
C->>A : Continue with tool results
end
C->>CH : Persist assistant/tool messages
C-->>B : Final response / next steps
```

**Diagram sources**
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ChatSystem.cs:41-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L101)

## Detailed Component Analysis

### SiliconBeingBase Architecture
- Identity and configuration: Id, Name, AIClient, AIClientType, AIClientConfig, fallback flags.
- Soul content auto-saves to storage when modified.
- Per-being subsystems: ToolManager, PermissionManager, ITimeStorage, IStorage, Memory, TaskSystem, TimerSystem, WorkNoteSystem.
- WebView lazily created via ServiceLocator.
- State persistence: SaveState/LoadState serialize name, AI config, and tool action permissions.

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
+TimerSystem TimerSystem
+WorkNoteSystem WorkNoteSystem
+string BeingDirectory
+bool IsCustomCompiled
+string CustomTypeName
+void Tick(deltaTime)
+void SaveState()
+bool LoadState()
}
```

**Diagram sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

**Section sources**
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)

### Dynamic Code Compilation and Loading Pipeline
- Security scanning: Source code scanned for banned patterns and assembly references validated against allowed list.
- Encryption: Custom code and permission callbacks are stored encrypted per being GUID.
- Compilation: Uses CompilationCore (Roslyn) to compile in-memory and select target type by inheritance/interface.
- Runtime evolution: ReplaceBeing swaps implementation while migrating state; ReplaceWithDefault reverts to built-in.

```mermaid
flowchart TD
Start(["Start"]) --> Scan["SecurityScanner.Scan(sourceCode)"]
Scan --> |Passed| RefCheck["ValidateReferences(allowed assemblies)"]
Scan --> |Failed| Abort["Abort: return failure"]
RefCheck --> |Valid| Compile["CompilationCore.Compile(...)"]
RefCheck --> |Invalid| Abort
Compile --> Select["Select Type by filter<br/>e.g., inherits SiliconBeingBase"]
Select --> Success{"Success?"}
Success --> |Yes| Return["Return CompiledType"]
Success --> |No| Errors["Return errors"]
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### Memory Management System
- MemoryEntry tracks content, timestamp, related beings, importance, decay rate, access count, and fading state.
- Importance decays over time using exponential formula; state transitions Active → Cold → Fading → Archived based on thresholds.
- Hierarchical compression: finds the most precise uncompressed level (minute/hour/day/month/year) and can generate summary entries.
- Query APIs support recent retrieval, full query, and state-based queries.

```mermaid
flowchart TD
Add(["Add MemoryEntry"]) --> Save["Persist via ITimeStorage"]
Decay["ApplyDecay()"] --> Update["Update Importance & State"]
Update --> Classify{"Classify State"}
Classify --> Active["Active"]
Classify --> Cold["Cold"]
Classify --> Fading["Fading"]
Classify --> Archived["Archived"]
Compress["ShouldCompress?"] --> FindLevel["FindLevelToCompress()"]
FindLevel --> Summary["AddSummary(level, text)"]
```

**Diagram sources**
- [Memory.cs:470-523](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L470-L523)
- [Memory.cs:530-754](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L530-L754)
- [Memory.cs:311-324](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L311-L324)

**Section sources**
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)

### Context Handling and Conversation Management
- ContextManager initializes per scenario (single/group chat, timer, task, project think).
- Loads history with sliding window and detects continuation from last tool result.
- Builds AIRequest with layered priorities and token-budget trimming when model provides ContextWindowTokens.
- Manages tool call loop: sends tool_calls, executes via ToolManager, feeds results back until plain text.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant CH as "ChatSystem"
participant TM as "ToolManager"
participant AI as "IAIClient"
CM->>CH : GetMessages(limit)
CM->>CM : DetectContinuationFromHistory()
CM->>CM : BuildRequest(scenario, task, scenarioFlag)
CM->>AI : Request(messages, tools)
AI-->>CM : Response(text or tool_calls)
alt tool_calls
CM->>TM : ExecuteTool(name, params)
TM-->>CM : ToolResult
CM->>AI : Continue with results
end
CM->>CH : AddMessage(Assistant/Tool)
```

**Diagram sources**
- [ContextManager.cs:216-248](file://src/SiliconLife.Core/AI/ContextManager.cs#L216-L248)
- [ContextManager.cs:414-681](file://src/SiliconLife.Core/AI/ContextManager.cs#L414-L681)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ChatSystem.cs:41-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L101)

**Section sources**
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)

### Tool Execution and Permissions
- Tool discovery via reflection and plugin assemblies; supports curator-only filtering.
- Action-level permissions: schema enum filtered at definition time; runtime enforcement merges global and project-level permissions.
- Execution logs success/failure into memory for traceability.

```mermaid
flowchart TD
Lookup["GetTool(name)"] --> Found{"Found?"}
Found --> |No| Fail["Return Failed"]
Found --> |Yes| Perm["Merge effective permissions"]
Perm --> AllDisabled{"All actions disabled?"}
AllDisabled --> |Yes| Deny["Return Denied"]
AllDisabled --> |No| Exec["tool.Execute(params)"]
Exec --> Record["Record to Memory"]
Record --> Result["Return ToolResult"]
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)

### Inter-Agent Communication Patterns
- Single and group sessions managed by ChatSystem; messages persisted via ITimeStorage.
- Broadcast channels provide system-wide announcements; pending messages tracked per reader.
- ContextManager integrates with ChatSystem to load history and mark messages read after successful processing.

```mermaid
graph LR
User["User"] --> CS["ChatSystem"]
CS --> S1["SingleChatSession"]
CS --> G1["GroupChatSession"]
CS --> BC["BroadcastChannel"]
Being["SiliconBeingBase"] --> CM["ContextManager"]
CM --> CS
```

**Diagram sources**
- [ChatSystem.cs:76-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L76-L141)
- [ChatSystem.cs:393-449](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L449)
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)

**Section sources**
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)
- [ContextManager.cs:274-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L274-L327)

### Agent Lifecycle Management and State Persistence
- Registration/unregistration and discovery of persisted beings.
- Tick scheduling with per-being runner enforcing timeout and circuit breaker.
- State save/load includes AI client settings and tool action permissions.

```mermaid
stateDiagram-v2
[*] --> Registered
Registered --> Running : "OnTick"
Running --> Timeout : "Exceeded tick timeout"
Timeout --> Cooldown : "Consecutive timeouts >= threshold"
Cooldown --> Running : "Cooldown elapsed"
Running --> Stopped : "Unregister/Stop"
```

**Diagram sources**
- [SiliconBeingManager.cs:23-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L156)
- [SiliconBeingManager.cs:343-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L343-L386)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:262-313](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L262-L313)

### Runtime Evolution: Agent Creation, Code Modification, and Replacement
- Creating a new being instance via factory and registering it with SiliconBeingManager.
- Modifying behavior by saving encrypted custom code or permission callback; loader validates and compiles.
- Replacing a running being with compiled type while migrating state; reverting to default when needed.

Concrete example paths:
- Agent creation and registration: [RegisterBeing:234-246](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L234-L246)
- Save custom code (encrypted): [SaveBeingCode:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)
- Load and compile custom being type: [LoadBeingType:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- Replace being at runtime: [ReplaceBeing:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- Revert to default implementation: [ReplaceWithDefault:466-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L466-L503)

**Section sources**
- [SiliconBeingManager.cs:398-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L503)
- [DynamicBeingLoader.cs:103-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L192)

## Dependency Analysis
Key dependencies and relationships:
- SiliconBeingManager depends on SiliconBeingBase and Configuration; orchestrates runners and lifecycle.
- ContextManager depends on IAIClient, ToolManager, ChatSystem, and localization services.
- DynamicBeingLoader and DynamicCompilationExecutor depend on CompilationCore and SecurityScanner.
- ToolManager depends on reflection and plugin loader; interacts with ToolAction permissions.
- Memory depends on ITimeStorage for time-indexed persistence.

```mermaid
graph TB
SBM["SiliconBeingManager"] --> SBB["SiliconBeingBase"]
SBB --> CM["ContextManager"]
SBB --> TM["ToolManager"]
SBB --> MEM["Memory"]
CM --> CS["ChatSystem"]
CM --> TM
DBL["DynamicBeingLoader"] --> CC["CompilationCore"]
DCE["DynamicCompilationExecutor"] --> CC
DBL --> SS["SecurityScanner"]
DCE --> SS
```

**Diagram sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [SiliconBeingBase.cs:54-315](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L315)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)

**Section sources**
- [SiliconBeingManager.cs:163-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L386)
- [ContextManager.cs:30-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L800)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [Memory.cs:203-800](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L800)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [ChatSystem.cs:20-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L465)

## Performance Considerations
- Token-budget mode reduces context size by prioritizing system/core layers and trimming older messages when IAIClient exposes ContextWindowTokens.
- Sliding window limits history loaded per request; older messages remain in storage and can be surfaced via memory-context injection.
- Memory decay and compression reduce long-term storage pressure and improve retrieval efficiency.
- Being ticks run on temporary threads with timeouts and circuit breakers to prevent runaway executions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Security scan failures: Check banned patterns and unauthorized assembly references; adjust code to use allowed APIs and executors.
- Compilation errors: Review CompilationResult.Errors; ensure target type exists and implements required interface/base.
- Missing tool definitions: Verify ToolScenarioAttribute and ToolActionAttribute usage; confirm effective permissions allow actions.
- Message not processed: Ensure ContextManager marks messages as read only after successful responses; check pending message collection.
- Being stuck or timing out: Inspect circuit breaker status and timeout counts; consider increasing TickTimeout or investigating blocking operations.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ContextManager.cs:316-327](file://src/SiliconLife.Core/AI/ContextManager.cs#L316-L327)
- [SiliconBeingManager.cs:125-156](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L125-L156)

## Conclusion
The AI agent framework provides a robust foundation for evolving, secure, and persistent silicon beings. Dynamic compilation and strict security scanning enable runtime evolution without compromising safety. Context-aware orchestration, token-budget optimization, and hierarchical memory management deliver scalable performance. The manager ensures stable lifecycle control with timeouts and circuit breakers, while ChatSystem and broadcasts facilitate inter-agent communication. Together, these components form a cohesive platform for building adaptive AI agents.

[No sources needed since this section summarizes without analyzing specific files]
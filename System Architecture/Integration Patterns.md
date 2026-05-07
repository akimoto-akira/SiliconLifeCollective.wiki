# Integration Patterns

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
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
This document explains the integration patterns that power the system’s orchestration, tooling, security, logging, storage, workflows, and runtime. It focuses on:
- ContextManager pattern for AI interaction orchestration and message handling
- ToolManager pattern for dynamic tool registration, execution, and lifecycle management
- GlobalACL pattern for security enforcement and permission management
- Logging integration with LogManager and multiple logger providers
- Storage abstraction via IStorage and specialized storage interfaces
- Workflow integration patterns, event-driven mechanisms, and inter-component communication
- Factory patterns for AI clients, storage backends, and utility services
- Error propagation, retry mechanisms, and graceful degradation strategies

## Project Structure
The system is organized around modular domains:
- AI orchestration and messaging
- Tooling and dynamic capability extension
- Security and permission enforcement
- Logging and observability
- Storage abstractions and persistence
- Workflow engines and tick-driven state machines
- Runtime hosting and service location

```mermaid
graph TB
subgraph "AI"
CM["ContextManager"]
IAIF["IAIClientFactory"]
end
subgraph "Tools"
TM["ToolManager"]
IT["ITool"]
end
subgraph "Security"
PM["PermissionManager"]
ACL["GlobalACL"]
end
subgraph "Logging"
LM["LogManager"]
LP["ILoggerProvider"]
IL["ILogger"]
end
subgraph "Storage"
IS["IStorage"]
IWN["IWorkNoteStorage"]
end
subgraph "Workflow"
WE["WorkflowEngine"]
end
subgraph "Runtime"
SL["ServiceLocator"]
CH["CoreHost"]
EX["ExecutorBase"]
end
CM --> TM
CM --> IAIF
TM --> IT
PM --> ACL
LM --> LP
CM --> IS
WE --> IS
SL --> CM
SL --> TM
SL --> PM
SL --> WE
CH --> SL
EX --> IS
```

**Diagram sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [LogManager.cs:21-64](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L64)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ServiceLocator.cs:20-31](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L31)
- [CoreHost.cs:22-57](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L57)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [LogManager.cs:21-64](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L64)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ServiceLocator.cs:20-31](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L31)
- [CoreHost.cs:22-57](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L57)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

## Core Components
- ContextManager orchestrates AI interactions, maintains context windows, handles tool-call loops, and integrates with chat systems and token usage auditing.
- ToolManager discovers, registers, and executes tools dynamically, converting AI-provided parameters and recording execution outcomes.
- GlobalACL defines a prefix-matching rule table for cross-being permission enforcement with persistence.
- LogManager aggregates multiple logger providers, distributing log entries and supporting read-back from providers that implement reading.
- IStorage and IWorkNoteStorage abstract persistence for generic key-value data and structured work notes respectively.
- WorkflowEngine drives state transitions via a tick mechanism, persists state, and logs transitions.
- ServiceLocator centralizes service registration and retrieval across the runtime.
- CoreHost wires services into ServiceLocator, starts the runtime loop, and coordinates shutdown.
- PermissionManager evaluates permissions using frequency caching, callbacks, and ACLs, with optional user prompts for curators.
- ExecutorBase provides a secure, queue-backed execution boundary for AI-initiated operations.

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [LogManager.cs:21-64](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L64)
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ServiceLocator.cs:20-31](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L31)
- [CoreHost.cs:22-57](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L57)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

## Architecture Overview
The system uses a layered architecture with clear integration points:
- Runtime bootstrap via CoreHost registers services into ServiceLocator
- AI orchestration via ContextManager interacts with ToolManager and AI clients
- Tools execute through a controlled boundary enforced by ExecutorBase
- Permissions evaluated by PermissionManager consult GlobalACL and user prompts
- Logging funneled through LogManager to multiple providers
- Persistence abstracted via IStorage and specialized storages

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant CM as "ContextManager"
participant TM as "ToolManager"
participant IAIC as "IAIClient"
participant ACL as "GlobalACL"
participant PM as "PermissionManager"
Host->>SL : Register services
SL-->>CM : Resolve dependencies
CM->>TM : GetToolDefinitions()
CM->>IAIC : Chat()/ChatAsync()/ChatStreamAsync()
IAIC-->>CM : AIResponse (text or tool_calls)
alt tool_calls present
CM->>TM : ExecuteTool(name, args)
TM-->>CM : ToolResult
CM->>IAIC : Chat() with tool results appended
end
CM->>PM : CheckPermission(...) via ToolManager
PM->>ACL : Query(permission, resource)
ACL-->>PM : Allowed/Denied
```

**Diagram sources**
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [ContextManager.cs:569-593](file://src/SiliconLife.Core/AI/ContextManager.cs#L569-L593)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### ContextManager Pattern
ContextManager is the “brain” of a silicon being:
- Maintains a bounded context window and tracks read/unread messages
- Detects continuation from mid-tool-call rounds
- Builds AI requests with system prompts, memory context, and tool definitions
- Executes tool calls and appends results back to context
- Streams responses and records token usage
- Integrates with chat systems and timers

```mermaid
classDiagram
class ContextManager {
+bool HasWork
+SessionBase Session
+AIResponse GetResponse(scenarioContext)
+Task~AIResponse~ GetResponseAsync(scenarioContext)
+Task~AIResponse~ GetResponseStreamAsync(scenarioContext, cancellationToken)
-void LoadHistoryMessages()
-void FetchUnreadMessages()
-void CommitMessagesAsRead()
-void RecordTokenUsage(response)
-string BuildMemoryContext()
-ChatMessage[] ExecuteToolCalls(toolCalls)
}
class ToolManager {
+int ToolCount
+ToolDefinition[] GetToolDefinitions()
+ToolResult ExecuteTool(name, parameters, being)
}
class AIRequest
class AIResponse
class ChatMessage
ContextManager --> ToolManager : "uses"
ContextManager --> AIRequest : "builds"
ContextManager --> AIResponse : "receives"
ContextManager --> ChatMessage : "manages"
```

**Diagram sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [ContextManager.cs:322-389](file://src/SiliconLife.Core/AI/ContextManager.cs#L322-L389)
- [ContextManager.cs:499-534](file://src/SiliconLife.Core/AI/ContextManager.cs#L499-L534)
- [ToolManager.cs:226-236](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L236)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

**Section sources**
- [ContextManager.cs:125-165](file://src/SiliconLife.Core/AI/ContextManager.cs#L125-L165)
- [ContextManager.cs:318-389](file://src/SiliconLife.Core/AI/ContextManager.cs#L318-L389)
- [ContextManager.cs:495-534](file://src/SiliconLife.Core/AI/ContextManager.cs#L495-L534)
- [ContextManager.cs:569-770](file://src/SiliconLife.Core/AI/ContextManager.cs#L569-L770)

### ToolManager Pattern
ToolManager enables dynamic tool discovery and execution:
- Reflection-based assembly scanning with attribute-aware filtering
- Registration of tools and conversion of AI-provided parameters
- Execution with caller identity and result recording to memory

```mermaid
flowchart TD
Start(["Tool Execution Request"]) --> Lookup["Lookup Tool by Name"]
Lookup --> Found{"Tool Found?"}
Found --> |No| Fail["Return Failed Result"]
Found --> |Yes| Convert["Convert Parameters to Native Types"]
Convert --> Execute["Execute Tool with CallerId"]
Execute --> Success{"Success?"}
Success --> |Yes| RecordOk["Record Success to Memory"]
Success --> |No| RecordErr["Record Error to Memory"]
RecordOk --> Done(["Return ToolResult"])
RecordErr --> Done
Fail --> Done
```

**Diagram sources**
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

**Section sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- [ToolManager.cs:162-220](file://src/SiliconLife.Core/Tools/ToolManager.cs#L162-L220)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### GlobalACL Pattern
GlobalACL provides a shared, prefix-matching rule table:
- Ordered evaluation with first-match-wins semantics
- Optional persistence via IStorage
- Query API returns null when no rule matches

```mermaid
flowchart TD
QStart(["Query(permission, resource)"]) --> Iterate["Iterate Rules in Order"]
Iterate --> Match{"Matches Prefix?"}
Match --> |Yes| ReturnRes["Return Rule Result"]
Match --> |No| Next["Next Rule"]
Next --> Iterate
Iterate --> DoneQ(["Return null if No Match"])
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)

**Section sources**
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

### Logging Integration Patterns
LogManager provides a central hub for logger providers:
- Singleton access with provider registration and removal
- Distribution of log entries to all providers respecting minimum levels
- Read-back support from providers implementing ILogReader
- LoggerImpl delegates to LogManager for distribution

```mermaid
classDiagram
class LogManager {
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category)
+DistributeLog(entry)
+ReadLogs(...)
}
class ILoggerProvider {
<<interface>>
+WriteLog(entry)
+IsEnabled(level)
+Flush()
+Dispose()
}
class ILogger {
<<interface>>
+Log(level, message)
+Trace(...)
+Debug(...)
+Info(...)
+Warn(...)
+Error(...)
+Critical(...)
+IsEnabled(level)
}
LogManager --> ILoggerProvider : "distributes to"
LogManager --> ILogger : "creates"
```

**Diagram sources**
- [LogManager.cs:21-64](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L64)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogger.cs:19-56](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L56)

**Section sources**
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [ILogger.cs:19-56](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L56)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)

### Storage Abstraction Patterns
IStorage offers a generic key-value persistence contract with JSON serialization:
- Read<T>, Write<T>, Exists, Delete, ListKeys
- Specialized interfaces like IWorkNoteStorage add domain-specific operations

```mermaid
classDiagram
class IStorage {
<<interface>>
+Read~T~(key) T[]
+Write~T~(key, data)
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class IWorkNoteStorage {
<<interface>>
+CreateNote(note) WorkNoteEntry
+ReadNote(id) WorkNoteEntry?
+ReadNoteByPage(ownerType, ownerId, pageNumber) WorkNoteEntry?
+UpdateNote(note) WorkNoteEntry
+DeleteNote(id) bool
+ListNotes(ownerType, ownerId) WorkNoteEntry[]
+GenerateDirectory(ownerType, ownerId) string
+SearchNotes(ownerType, ownerId, keyword, maxCount) WorkNoteEntry[]
+GetPageCount(ownerType, ownerId) int
}
```

**Diagram sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

**Section sources**
- [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56)
- [IWorkNoteStorage.cs:21-94](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs#L21-L94)

### Workflow Integration Patterns
WorkflowEngine implements a tick-driven state machine:
- Templates define states and transitions with conditions and actions
- Instances persist to ITimeStorage
- Transitions execute per tick, with timeout handling and logging

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant WE as "WorkflowEngine"
participant Inst as "WorkflowInstance"
participant Tpl as "WorkflowTemplate"
participant Store as "ITimeStorage"
ML->>WE : TickAsync()
WE->>WE : TryTransitionAsync(Inst)
WE->>Tpl : Get Transitions(from=Inst.CurrentState)
Tpl-->>WE : Applicable Transitions
WE->>WE : Evaluate Condition()
alt Condition Met
WE->>Inst : Change State, MarkProgress
WE->>WE : Execute Action()
WE->>Store : SaveInstance(Inst)
WE->>WE : AddLog(...)
else Timeout
WE->>Inst : Metadata["Timeout*"] = ...
WE->>Store : SaveInstance(Inst)
end
```

**Diagram sources**
- [WorkflowEngine.cs:168-250](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L168-L250)
- [WorkflowEngine.cs:314-346](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L314-L346)

**Section sources**
- [WorkflowEngine.cs:45-82](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L45-L82)
- [WorkflowEngine.cs:168-250](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L168-L250)
- [WorkflowEngine.cs:314-346](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L314-L346)

### Factory Patterns
- IAIClientFactory: Creates AI clients from configuration dictionaries and exposes metadata for UI rendering
- ServiceLocator: Holds factories for storage, time storage, work note storage, and web view creation

```mermaid
classDiagram
class IAIClientFactory {
<<interface>>
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(key, currentConfig, language) Dictionary~string,string~?
}
class ServiceLocator {
+StorageFactory Func~string,IStorage~
+TimeStorageFactory Func~string,ITimeStorage~
+WorkNoteStorageFactory Func~string,IWorkNoteStorage~
+WebViewFactory Func~SiliconBeingBase,object~
}
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)

### Inter-Component Communication and Error Handling
- ServiceLocator centralizes service registration and retrieval, enabling decoupled communication
- CoreHost registers services and starts runtime subsystems
- ExecutorBase provides a queue-based, timeout-bound execution boundary for AI-initiated operations
- ContextManager implements fallback strategies for AI connectivity and streaming fallbacks
- LogManager isolates provider failures and supports read-back from providers

```mermaid
graph TB
SL["ServiceLocator"] --> CM["ContextManager"]
SL --> TM["ToolManager"]
SL --> PM["PermissionManager"]
SL --> WE["WorkflowEngine"]
CH["CoreHost"] --> SL
EX["ExecutorBase"] --> IS["IStorage"]
CM --> EX
PM --> ACL["GlobalACL"]
LM["LogManager"] --> LP["ILoggerProvider"]
```

**Diagram sources**
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)
- [ContextManager.cs:627-634](file://src/SiliconLife.Core/AI/ContextManager.cs#L627-L634)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

**Section sources**
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ContextManager.cs:627-634](file://src/SiliconLife.Core/AI/ContextManager.cs#L627-L634)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

## Dependency Analysis
The following diagram highlights key dependencies among core components:

```mermaid
graph LR
CM["ContextManager"] --> TM["ToolManager"]
CM --> IS["IStorage"]
CM --> IAIF["IAIClientFactory"]
TM --> IT["ITool"]
PM["PermissionManager"] --> ACL["GlobalACL"]
WE["WorkflowEngine"] --> IS
SL["ServiceLocator"] --> CM
SL --> TM
SL --> PM
SL --> WE
CH["CoreHost"] --> SL
EX["ExecutorBase"] --> IS
```

**Diagram sources**
- [ContextManager.cs:379-383](file://src/SiliconLife.Core/AI/ContextManager.cs#L379-L383)
- [ToolManager.cs:226-236](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L236)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

**Section sources**
- [ContextManager.cs:379-383](file://src/SiliconLife.Core/AI/ContextManager.cs#L379-L383)
- [ToolManager.cs:226-236](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L236)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [WorkflowEngine.cs:24-41](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L24-L41)
- [ServiceLocator.cs:75-107](file://src/SiliconLife.Core/ServiceLocator.cs#L75-L107)
- [CoreHost.cs:58-136](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L136)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

## Performance Considerations
- Context window sizing: ContextManager limits messages to a bounded window to control token usage; consider tuning the maximum context messages for long sessions.
- Streaming vs. non-streaming: ContextManager’s streaming path falls back to non-streaming when providers do not support streaming; ensure client capabilities are respected to avoid unnecessary fallbacks.
- Tool parameter conversion: ToolManager converts JSON values to native types; avoid excessive conversions by ensuring AI-provided parameters are well-formed.
- Executor timeouts: ExecutorBase enforces timeouts to prevent blocking; configure appropriate defaults for the workload.
- Logging throughput: LogManager distributes to all providers; provider backends should be chosen to balance cost and performance.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and strategies:
- AI client connectivity failures: ContextManager’s async path catches connection errors and attempts fallback using global configuration; verify client configuration and network availability.
- Streaming interruptions: If streaming is not supported or ends prematurely, ContextManager falls back to non-streaming; confirm client capabilities and handle cancellation tokens properly.
- Tool execution failures: ToolManager wraps execution and records failures to memory; inspect ToolResult messages and logs for root causes.
- Permission denials: PermissionManager evaluates frequency cache, callbacks, and ACLs; review GlobalACL rules and user prompts for denied operations.
- Logging provider failures: LogManager isolates provider exceptions; ensure provider health and consider adding resilient providers.

**Section sources**
- [ContextManager.cs:627-634](file://src/SiliconLife.Core/AI/ContextManager.cs#L627-L634)
- [ContextManager.cs:713-735](file://src/SiliconLife.Core/AI/ContextManager.cs#L713-L735)
- [ToolManager.cs:273-281](file://src/SiliconLife.Core/Tools/ToolManager.cs#L273-L281)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [LogManager.cs:172-184](file://src/SiliconLife.Core/Logging/LogManager.cs#L172-L184)

## Conclusion
The system integrates AI orchestration, dynamic tooling, security, logging, storage, and workflows through well-defined patterns:
- ContextManager orchestrates AI interactions with robust tool-call handling and streaming
- ToolManager enables extensibility via reflection and attribute-based filtering
- GlobalACL enforces cross-being permissions with persistence
- LogManager provides flexible, provider-agnostic logging
- IStorage and specialized interfaces abstract persistence
- WorkflowEngine implements event-driven state transitions
- ServiceLocator and CoreHost coordinate runtime services
- ExecutorBase secures AI-initiated operations
These patterns collectively enable scalable, maintainable, and secure integrations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Implementing New Integrations and Extending Patterns
- Adding a new AI client:
  - Implement IAIClient and optionally IAIClientFactory
  - Register the factory via ServiceLocator and use it from ContextManager
  - Reference: [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- Adding a new tool:
  - Implement ITool and optionally mark with SiliconManagerOnly attribute
  - Register via ToolManager.ScanAssembly or ScanAssemblyAll depending on access control needs
  - Reference: [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52), [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- Extending logging:
  - Implement ILoggerProvider and add via LogManager.AddProvider
  - Optionally implement ILogReader for read-back support
  - Reference: [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55), [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
- Adding storage backends:
  - Implement IStorage or specialized interfaces (e.g., IWorkNoteStorage)
  - Register factories via ServiceLocator for runtime instantiation
  - Reference: [IStorage.cs:19-56](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L56), [ServiceLocator.cs:63-70](file://src/SiliconLife.Core/ServiceLocator.cs#L63-L70)
- Defining workflows:
  - Create WorkflowTemplate with states and transitions
  - Use WorkflowEngine to register templates and manage instances
  - Reference: [WorkflowEngine.cs:45-82](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L45-L82)
- Securing operations:
  - Use PermissionManager.CheckPermission to enforce policies
  - Configure GlobalACL rules and user prompts as needed
  - Reference: [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178), [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
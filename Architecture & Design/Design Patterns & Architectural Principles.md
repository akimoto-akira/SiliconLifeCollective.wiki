# Design Patterns & Architectural Principles

<cite>
**Referenced Files in This Document**
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [DashScopeClientFactory.cs](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs)
- [OllamaClientFactory.cs](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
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
This document explains the design patterns and architectural principles that underpin the system. It focuses on:
- Factory pattern for AI clients and silicon beings
- Observer-like messaging and broadcast mechanisms for chat
- Strategy-like selection of executors and calendars
- Command-like tool invocation pipeline
- Principle of storage as instance classes rather than static utilities
- Executor as a security boundary
- Lightweight context managers and per-being composition
- Plugin architecture via interfaces and reflection
- Dependency inversion and extensibility

## Project Structure
The solution is split into a core library (SiliconLife.Core) that defines contracts and shared infrastructure, and a default implementation package (SiliconLife.Default) that provides concrete implementations and plugins. The runtime composes services via a host and a locator.

```mermaid
graph TB
subgraph "Core Contracts"
A["IAIClientFactory.cs"]
B["ISiliconBeingFactory.cs"]
C["IChatService.cs"]
D["IStorage.cs"]
E["ITool.cs"]
F["ExecutorBase.cs"]
end
subgraph "Default Implementations"
G["DashScopeClientFactory.cs"]
H["OllamaClientFactory.cs"]
I["DefaultSiliconBeingFactory.cs"]
J["ChatSystem.cs"]
K["BroadcastChannel.cs"]
L["CommandLineExecutor.cs"]
M["DiskExecutor.cs"]
N["ToolManager.cs"]
end
subgraph "Runtime"
O["CoreHost.cs"]
end
A --> G
A --> H
B --> I
C --> J
C --> K
D --> J
D --> K
E --> N
F --> L
F --> M
O --> J
O --> I
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [DefaultSiliconBeingFactory.cs:22-63](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L63)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [CoreHost.cs:22-146](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L146)

**Section sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)

## Core Components
- Factory abstractions define creation contracts for AI clients and silicon beings.
- Chat system orchestrates sessions and broadcast channels backed by time-indexed storage.
- Executors encapsulate security-sensitive operations behind a unified request/result protocol.
- ToolManager discovers and executes tools via reflection, exposing a command-like interface.
- Storage is modeled as an instance interface for testability and flexibility.

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)

## Architecture Overview
The runtime composes services through a host that registers them into a locator and starts the main loop. Per-being factories create tool managers, permission managers, memory, and timer systems. Chat and broadcast channels persist messages via time storage. Executors enforce security boundaries for disk, network, and command operations.

```mermaid
graph TB
CH["CoreHost.cs<br/>StartAsync/StopAsync"]
SL["ServiceLocator (via CoreHost)"]
CS["ChatSystem.cs"]
BC["BroadcastChannel.cs"]
SB["DefaultSiliconBeingFactory.cs"]
TM["ToolManager.cs"]
EXB["ExecutorBase.cs"]
CL["CommandLineExecutor.cs"]
DK["DiskExecutor.cs"]
CH --> SL
CH --> CS
CH --> SB
CS --> BC
SB --> TM
EXB --> CL
EXB --> DK
```

**Diagram sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [DefaultSiliconBeingFactory.cs:22-195](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L195)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)

## Detailed Component Analysis

### Factory Pattern: AI Clients and Silicon Beings
- AI client factories implement a common interface to produce client instances from configuration dictionaries. They also expose metadata and options for UI-driven configuration.
- The silicon being factory constructs per-being instances, wiring tool managers, permission managers, memory, task, timer, and AI client based on configuration and role (curator vs. normal).

```mermaid
classDiagram
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
class DashScopeClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
class OllamaClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary
+GetConfigKeyOptions(key, config, language) Dictionary
}
IAIClientFactory <|.. DashScopeClientFactory
IAIClientFactory <|.. OllamaClientFactory
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)

```mermaid
classDiagram
class ISiliconBeingFactory {
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(dir) SiliconBeingBase
}
class DefaultSiliconBeingFactory {
+CreateBeing(id, name) SiliconBeingBase
+LoadBeing(dir) SiliconBeingBase
}
ISiliconBeingFactory <|.. DefaultSiliconBeingFactory
```

**Diagram sources**
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:22-63](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L63)

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Factory as "DefaultSiliconBeingFactory"
participant Being as "SiliconBeingBase"
participant TM as "ToolManager"
participant PM as "PermissionManager"
Host->>Factory : CreateBeing(id, name)
Factory->>Being : new DefaultSiliconBeing(id, name)
Factory->>TM : new ToolManager(curatorFlag)
Factory->>PM : new PermissionManager(being, acl, callback, handler)
Factory-->>Host : SiliconBeingBase
```

**Diagram sources**
- [CoreHost.cs:86-90](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L86-L90)
- [DefaultSiliconBeingFactory.cs:72-195](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L72-L195)

**Section sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:62-154](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L62-L154)
- [OllamaClientFactory.cs:30-111](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L30-L111)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:72-195](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L72-L195)

### Observer Pattern: Chat and Communication Systems
- The chat system maintains sessions and broadcast channels. Sessions persist messages via time storage and track pending messages and read receipts.
- Broadcast channels allow dynamic subscription and deliver only messages posted after subscription time.

```mermaid
classDiagram
class ChatSystem {
+AddMessage(...)
+GetOrCreateSession(...)
+CreateGroupSession(...)
+GetPendingMessages(beingId) List
+MarkMessageAsRead(...)
+Broadcast(...)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetPendingMessages(beingId) List
+MarkMessageAsRead(...)
}
class SessionBase
ChatSystem --> BroadcastChannel : "manages"
BroadcastChannel --|> SessionBase
```

**Diagram sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

```mermaid
sequenceDiagram
participant Sender as "Sender"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
participant Store as "ITimeStorage"
Sender->>CS : Broadcast(senderId, channelId, content)
CS->>BC : AddMessage(ChatMessage)
BC->>Store : Write(storageKey, timestamp, message)
BC-->>CS : ok
Note over BC,Store : Messages persisted with timestamps
```

**Diagram sources**
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [BroadcastChannel.cs:108-115](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L115)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

### Strategy Pattern: Executors and Calendar Systems
- Executors follow a common base with specialized implementations for disk, network, and command-line operations. The base provides a uniform request/result contract and background processing.
- The silicon being factory selects an AI client factory based on configuration, enabling pluggable AI providers.

```mermaid
classDiagram
class ExecutorBase {
+Execute(request, timeout) ExecutorResult
+Enqueue(request) bool
+Start()
+Stop()
+Dispose()
#ExecuteCore(request) ExecutorResult
}
class CommandLineExecutor {
<<static>>
+Execute(request, timeout) ExecutorResult
}
class DiskExecutor {
<<static>>
+Execute(request, timeout) ExecutorResult
}
ExecutorBase <|-- CommandLineExecutor
ExecutorBase <|-- DiskExecutor
```

**Diagram sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)

```mermaid
flowchart TD
Start(["Select AI Client"]) --> CheckCfg["Resolve client type from being/global config"]
CheckCfg --> CreateFactory["CreateFactoryByType(type)"]
CreateFactory --> UseFactory["factory.CreateClient(config)"]
UseFactory --> ClientReady["IAIClient instance ready"]
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:224-262](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L224-L262)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)
- [DefaultSiliconBeingFactory.cs:224-262](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L224-L262)

### Command Pattern: Tool Execution
- Tools implement a common interface with a name, description, localized display name, JSON schema for parameters, and an Execute method.
- ToolManager acts as a registry and dispatcher, supporting reflection-based discovery and invocation.

```mermaid
classDiagram
class ITool {
+Name string
+Description string
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() List
+ExecuteTool(name, callerId, params) ToolResult
+HasTool(name) bool
}
ITool <|.. ConcreteTool
ToolManager --> ITool : "manages"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

```mermaid
sequenceDiagram
participant AI as "AI/Caller"
participant TM as "ToolManager"
participant T as "ITool"
AI->>TM : ExecuteTool(name, callerId, params)
TM->>TM : lookup tool by name
TM->>T : Execute(callerId, params)
T-->>TM : ToolResult
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:50-52](file://src/SiliconLife.Core/Tools/ITool.cs#L50-L52)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

### Storage as Instance Class
- Storage is defined by an interface with generic read/write methods, enabling flexible implementations (e.g., filesystem-backed) and test doubles.
- Chat sessions and broadcast channels persist messages using time-indexed storage, ensuring temporal queries and efficient reads.

```mermaid
classDiagram
class IStorage {
+Read~T~(key) T?
+Write~T~(key, data)
+Exists(key) bool
+Delete(key)
}
class ChatSystem {
-ITimeStorage _storage
}
class BroadcastChannel {
-ITimeStorage _storage
}
ChatSystem --> IStorage : "uses"
BroadcastChannel --> IStorage : "uses"
```

**Diagram sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ChatSystem.cs:22-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L22-L32)
- [BroadcastChannel.cs:24-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L24-L58)

**Section sources**
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)
- [ChatSystem.cs:22-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L22-L32)
- [BroadcastChannel.cs:24-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L24-L58)

### Executor as Security Boundary
- Executors encapsulate potentially dangerous operations (disk, network, command execution) behind a unified request/result protocol with timeouts and permission checks.
- Background processing ensures non-blocking orchestration while isolating side effects.

```mermaid
flowchart TD
Req["ExecutorRequest"] --> Enqueue["ExecutorBase.Enqueue"]
Enqueue --> Worker["Background Thread"]
Worker --> Exec["ExecuteCore(request)"]
Exec --> Result["ExecutorResult"]
Result --> Return["Return to caller"]
```

**Diagram sources**
- [ExecutorBase.cs:93-153](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L153)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [DiskExecutor.cs:30-53](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L53)

### Lightweight Context Manager Design
- Per-being factories compose a minimal set of collaborators: storage, time storage, tool manager, permission manager, memory, task system, and timer system.
- This keeps each being self-contained and easily testable.

```mermaid
classDiagram
class DefaultSiliconBeingFactory {
-IStorage _storage
-ITimeStorage _timeStorage
+CreateBeing(id, name) SiliconBeingBase
}
class SiliconBeingBase {
+Memory
+TaskSystem
+TimerSystem
+ToolManager
+PermissionManager
}
DefaultSiliconBeingFactory --> SiliconBeingBase : "creates"
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:22-63](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L63)
- [DefaultSiliconBeingFactory.cs:184-194](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L184-L194)

**Section sources**
- [DefaultSiliconBeingFactory.cs:72-195](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L72-L195)

### Plugin Architecture and Dependency Inversion
- Interfaces define contracts for AI clients, silicon beings, tools, chat services, and executors.
- Implementations are provided in the default package and selected at runtime via factories or configuration.
- Reflection-based scanning in ToolManager enables discovery of tool implementations without hardcoding bindings.

```mermaid
graph LR
IF1["IAIClientFactory.cs"] --> IM1["DashScopeClientFactory.cs"]
IF1 --> IM2["OllamaClientFactory.cs"]
IF2["ISiliconBeingFactory.cs"] --> IM3["DefaultSiliconBeingFactory.cs"]
IT["ITool.cs"] --> TM["ToolManager.cs"]
```

**Diagram sources**
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)
- [DashScopeClientFactory.cs:22-79](file://src/SiliconLife.Default/AI/DashScopeClientFactory.cs#L22-L79)
- [OllamaClientFactory.cs:23-42](file://src/SiliconLife.Default/AI/OllamaClientFactory.cs#L23-L42)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [DefaultSiliconBeingFactory.cs:22-63](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L63)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)

**Section sources**
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [DefaultSiliconBeingFactory.cs:150-160](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L150-L160)

## Dependency Analysis
- CoreHost registers services into ServiceLocator and starts MainLoop, decoupling consumers from construction details.
- ChatSystem depends on ITimeStorage for persistence; BroadcastChannel extends session semantics with subscription tracking.
- ToolManager depends on ITool implementations discovered via reflection, enabling modular tool addition.

```mermaid
graph TB
CH["CoreHost.cs"] --> SL["ServiceLocator"]
CH --> ML["MainLoop"]
CS["ChatSystem.cs"] --> TS["ITimeStorage"]
BC["BroadcastChannel.cs"] --> TS
TM["ToolManager.cs"] --> IT["ITool"]
```

**Diagram sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [ChatSystem.cs:22-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L22-L32)
- [BroadcastChannel.cs:24-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L24-L58)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)

**Section sources**
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [ChatSystem.cs:22-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L22-L32)
- [BroadcastChannel.cs:24-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L24-L58)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)

## Performance Considerations
- Executors use background queues and timeouts to prevent blocking and resource exhaustion.
- Chat and broadcast channels leverage time-indexed storage to efficiently query by time windows.
- ToolManager caches tools in memory and uses reflection only during initialization or scanning.

## Troubleshooting Guide
- If AI client creation fails, verify configuration resolution and factory mapping in the silicon being factory.
- If tool execution fails, check tool registration and parameter schema validation.
- If disk or command operations fail, confirm permission checks and timeouts; inspect executor logs for detailed failure reasons.

**Section sources**
- [DefaultSiliconBeingFactory.cs:200-231](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L200-L231)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)

## Conclusion
The system’s architecture emphasizes separation of concerns, extensibility, and safety:
- Factories and interfaces enable pluggable implementations.
- Executors act as security boundaries for sensitive operations.
- Storage as instance classes improves testability and flexibility.
- ToolManager and reflection-based discovery support a robust plugin model.
- Chat and broadcast channels demonstrate scalable, time-aware messaging.
# Component Interactions & Communication

<cite>
**Referenced Files in This Document**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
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
This document explains how the system’s modules interact and coordinate, focusing on shared services architecture and communication patterns. It covers:
- Shared services via ServiceLocator
- Observer pattern for chat broadcasting
- Command pattern for tool execution
- Strategy-like executor selection
- ContextManager orchestrating AI requests and tool calls
- Permission delegation across components
- Loose coupling enabled by ServiceLocator

## Project Structure
The system is organized around cohesive domains:
- AI orchestration and context management
- Chat and broadcast messaging
- Tool discovery and invocation
- Permission and security enforcement
- Executable operations (disk, network, command-line)
- Shared service registry

```mermaid
graph TB
subgraph "Shared Services"
SL["ServiceLocator"]
end
subgraph "AI"
CM["ContextManager"]
AIF["IAIClientFactory"]
AIC["IAIClient"]
end
subgraph "Chat"
CS["ChatSystem"]
BC["BroadcastChannel"]
end
subgraph "Tools"
TM["ToolManager"]
IT["ITool"]
TD["ToolDefinition"]
TC["ToolCall"]
end
subgraph "Security"
PM["PermissionManager"]
end
subgraph "Executors"
EB["ExecutorBase"]
CE["CommandLineExecutor"]
DE["DiskExecutor"]
NE["NetworkExecutor"]
end
SL --> CS
SL --> PM
SL --> AIF
SL --> CM
CM --> AIC
CM --> TM
CM --> CS
CM --> SL
TM --> IT
TM --> TD
TM --> TC
CS --> BC
PM --> SL
CE --> PM
DE --> PM
NE --> PM
```

**Diagram sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [BroadcastChannel.cs:1-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L217)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [BroadcastChannel.cs:1-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L217)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

## Core Components
- ServiceLocator: Central registry for shared services and per-being PermissionManager instances. Enables loose coupling and runtime retrieval of services.
- ChatSystem: Manages single and group chat sessions and broadcast channels; routes messages and tracks pending items.
- ToolManager: Discovers and registers tools, exposes definitions to AI, and executes tools with caller identity and parameters.
- PermissionManager: Enforces permission checks with a layered policy (frequency cache, callback, curator IM, global ACL).
- ContextManager: Orchestrates AI requests, tool call loops, streaming, persistence, and memory recording.
- Executors: Secure boundaries for disk, network, and command-line operations; each validates permissions via PermissionManager resolved from ServiceLocator.
- AI Interfaces: IAIClient and IAIClientFactory define AI client contracts and factory metadata for configuration and UI rendering.

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [IAIClientFactory.cs:1-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L1-L59)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

## Architecture Overview
The system follows a shared-service hub-and-spoke model:
- ServiceLocator provides centralized access to ChatSystem, PermissionManager, and other core services.
- ContextManager coordinates AI orchestration, tool execution, and chat persistence.
- ToolManager integrates with AI clients to expose tool definitions and execute tool calls.
- PermissionManager mediates access to sensitive operations via executors and callbacks.
- Executors encapsulate unsafe operations behind permission gates and timeouts.

```mermaid
graph TB
SL["ServiceLocator"]
CM["ContextManager"]
CS["ChatSystem"]
TM["ToolManager"]
PM["PermissionManager"]
AIC["IAIClient"]
CE["CommandLineExecutor"]
DE["DiskExecutor"]
NE["NetworkExecutor"]
SL --> CS
SL --> PM
CM --> AIC
CM --> TM
CM --> CS
TM --> AIC
CE --> PM
DE --> PM
NE --> PM
```

**Diagram sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [PermissionManager.cs:1-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L190)
- [IAIClient.cs:1-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L1-L123)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

## Detailed Component Analysis

### Shared Services Architecture and ServiceLocator
- Purpose: Provide loose coupling by centralizing service registration and retrieval.
- Responsibilities:
  - Register and resolve ChatSystem, IMManager, AuditLogger, GlobalACL, ISiliconBeingFactory, SiliconBeingManager, DynamicBeingLoader, ITokenUsageAudit, TokenUsageAuditManager.
  - Register and resolve per-being PermissionManager instances keyed by GUID.
- Coupling benefits:
  - Modules depend on abstractions (interfaces) and ServiceLocator rather than concrete implementations.
  - Enables runtime substitution and testability.

```mermaid
classDiagram
class ServiceLocator {
+Instance
+ChatSystem
+IMManager
+AuditLogger
+GlobalACL
+BeingFactory
+BeingManager
+DynamicBeingLoader
+TokenUsageAudit
+TokenUsageAuditManager
+GetService<T>()
+Register<T>(service)
+Get<T>()
+RegisterPermissionManager(beingId, manager)
+GetPermissionManager(beingId)
+UnregisterPermissionManager(beingId)
+Clear()
}
```

**Diagram sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)

### Observer Pattern for Chat Broadcasting
- BroadcastChannel maintains a fixed channel ID and dynamic subscribers.
- Pending messages are filtered by subscription time and read state.
- ChatSystem aggregates broadcasts across channels for a being.

```mermaid
classDiagram
class ChatSystem {
+GetOrCreateBroadcastChannel(channelId, name)
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetPendingMessages(participantId)
+AddMessage(message)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
ChatSystem --> BroadcastChannel : "manages"
```

**Diagram sources**
- [ChatSystem.cs:280-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L280-L342)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

**Section sources**
- [ChatSystem.cs:280-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L280-L342)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

### Command Pattern for Tool Execution
- ToolManager exposes ExecuteTool(name, callerId, parameters) that resolves a tool and invokes its Execute method.
- ToolDefinition describes tool metadata and parameters for AI clients.
- ToolCall carries tool name and arguments parsed from AI responses.

```mermaid
sequenceDiagram
participant AI as "AI Client"
participant CM as "ContextManager"
participant TM as "ToolManager"
participant Tool as "ITool"
AI->>CM : "AIResponse with ToolCalls"
CM->>TM : "ExecuteTool(name, callerId, args)"
TM->>Tool : "Execute(callerId, parameters)"
Tool-->>TM : "ToolResult"
TM-->>CM : "ToolResult"
CM->>CM : "Persist tool result as Tool message"
```

**Diagram sources**
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:46-51](file://src/SiliconLife.Core/Tools/ITool.cs#L46-L51)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

**Section sources**
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:46-51](file://src/SiliconLife.Core/Tools/ITool.cs#L46-L51)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

### Strategy Pattern for Executor Types
- ExecutorBase defines a common abstraction for executors with queueing and worker threads.
- Concrete executors (DiskExecutor, NetworkExecutor, CommandLineExecutor) implement ExecuteCore with platform-aware logic.
- Strategy-like selection occurs implicitly via tool invocations that route to the appropriate executor.

```mermaid
classDiagram
class ExecutorBase {
+DefaultTimeout
+IsRunning
+QueueCount
+Execute(request, timeout)
+Enqueue(request)
+Start()
+Stop()
#ExecuteCore(request)
}
class DiskExecutor
class NetworkExecutor
class CommandLineExecutor
ExecutorBase <|-- DiskExecutor
ExecutorBase <|-- NetworkExecutor
ExecutorBase <|-- CommandLineExecutor
```

**Diagram sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [NetworkExecutor.cs:24-143](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L143)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [NetworkExecutor.cs:24-143](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L143)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)

### ContextManager Orchestration and AI Request Flow
- Loads history and pending messages, builds AIRequest with system prompt, scenario context, and tool definitions.
- Calls IAIClient.Chat/ChatAsync/ChatStreamAsync; if tool_calls are returned, persists intermediate results and repeats until a text response.
- Records token usage and commits read messages upon success.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AIC as "IAIClient"
participant TM as "ToolManager"
participant CS as "ChatSystem"
CM->>CM : "BuildRequest(scenarioContext)"
CM->>AIC : "Chat/ChatAsync/ChatStreamAsync"
alt "Has tool_calls"
AIC-->>CM : "AIResponse with ToolCalls"
CM->>TM : "ExecuteTool(name, callerId, args)"
TM-->>CM : "ToolResult"
CM->>CS : "AddMessage(intermediate Tool result)"
CM->>AIC : "Retry Chat..."
else "Plain text response"
AIC-->>CM : "AIResponse"
CM->>CS : "AddAssistantMessage(text)"
end
CM->>CM : "RecordTokenUsage()"
```

**Diagram sources**
- [ContextManager.cs:262-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L262-L398)
- [ContextManager.cs:406-435](file://src/SiliconLife.Core/AI/ContextManager.cs#L406-L435)
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [IAIClient.cs:40-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L40-L61)

**Section sources**
- [ContextManager.cs:262-398](file://src/SiliconLife.Core/AI/ContextManager.cs#L262-L398)
- [ContextManager.cs:406-435](file://src/SiliconLife.Core/AI/ContextManager.cs#L406-L435)
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [IAIClient.cs:40-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L40-L61)

### Permission Delegation Flow
- PermissionManager evaluates permissions using:
  1) UserFrequencyCache (fast-path),
  2) IPermissionCallback (domain-specific),
  3) Curator path via IPermissionAskHandler (IM),
  4) GlobalACL for non-curators,
  5) Default deny.
- Executors consult PermissionManager via ServiceLocator to gate operations.

```mermaid
flowchart TD
Start(["Permission Check"]) --> Cache["Check UserFrequencyCache"]
Cache --> |Allowed/Denied| Decision1["Return cached result"]
Cache --> |AskUser| Callback["Evaluate IPermissionCallback"]
Callback --> |Allowed/Denied| Decision2["Return callback result"]
Callback --> |AskUser| Curator{"Is Curator?"}
Curator --> |Yes| AskUser["Ask IPermissionAskHandler (IM)"]
AskUser --> RecordCache["Record in UserFrequencyCache"]
RecordCache --> Decision3["Return user decision"]
Curator --> |No| GlobalACL["Query GlobalACL"]
GlobalACL --> |Found| Decision4["Return ACL decision"]
GlobalACL --> |Not Found| Decision5["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

### AI Client Contracts and Factory Metadata
- IAIClient defines synchronous, asynchronous, and streaming chat and generation APIs.
- IAIClientFactory provides configuration metadata and options for UI rendering.

```mermaid
classDiagram
class IAIClient {
+Endpoint
+DefaultModel
+StreamingMode
+Chat(AIRequest)
+ChatAsync(AIRequest)
+ChatStreamAsync(AIRequest, cancellationToken)
+Chat(...)
+Generate(...)
}
class IAIClientFactory {
+CreateClient(config)
+GetConfigKeysMetadata(language)
+GetConfigKeyOptions(key, currentConfig, language)
}
```

**Diagram sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [IAIClientFactory.cs:19-58](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L58)

## Dependency Analysis
- ServiceLocator decouples modules from concrete implementations and centralizes cross-cutting concerns.
- ContextManager depends on IAIClient, ToolManager, ChatSystem, and ServiceLocator for orchestration.
- ToolManager depends on ITool and ToolDefinition; it is consumed by ContextManager.
- Executors depend on PermissionManager resolved from ServiceLocator.
- ChatSystem composes BroadcastChannel and manages sessions.
- PermissionManager depends on GlobalACL and optional IM ask handler.

```mermaid
graph LR
SL["ServiceLocator"] --> CS["ChatSystem"]
SL --> PM["PermissionManager"]
SL --> CM["ContextManager"]
CM --> AIC["IAIClient"]
CM --> TM["ToolManager"]
CM --> CS
TM --> IT["ITool"]
TM --> TD["ToolDefinition"]
CE["CommandLineExecutor"] --> PM
DE["DiskExecutor"] --> PM
NE["NetworkExecutor"] --> PM
```

**Diagram sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

**Section sources**
- [ServiceLocator.cs:1-147](file://src/SiliconLife.Core/ServiceLocator.cs#L1-L147)
- [ContextManager.cs:1-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L1-L800)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [ToolManager.cs:1-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L243)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-288](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L288)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)

## Performance Considerations
- Asynchronous AI streaming reduces latency and improves UX; ContextManager supports fallback to non-streaming when required.
- Executors enforce timeouts and queue limits to prevent resource exhaustion.
- ChatSystem and BroadcastChannel leverage time-indexed storage to efficiently query pending messages and reduce scan costs.
- PermissionManager caches frequent decisions to minimize callback and ACL overhead.

## Troubleshooting Guide
- AI streaming failures: ContextManager detects missing streaming support or incomplete streams and falls back to non-streaming mode.
- Tool execution errors: ToolManager wraps exceptions and returns structured ToolResult failures; inspect logs for tool name and error messages.
- Permission denials: Executors delegate to PermissionManager; verify user frequency cache, callback rules, curator IM handler, and GlobalACL.
- Broadcast delivery: Ensure subscribers have joined the channel and that messages are posted after subscription time.

**Section sources**
- [ContextManager.cs:428-434](file://src/SiliconLife.Core/AI/ContextManager.cs#L428-L434)
- [ContextManager.cs:503-511](file://src/SiliconLife.Core/AI/ContextManager.cs#L503-L511)
- [ToolManager.cs:196-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L196-L201)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

## Conclusion
The system’s architecture emphasizes shared services, observable messaging, and secure execution boundaries. ServiceLocator enables loose coupling; ContextManager orchestrates AI and tools; ToolManager and executors provide a command-like invocation model; PermissionManager enforces layered policies; and ChatSystem/BroadcastChannel implement an observer-style distribution mechanism. Together, these patterns yield a modular, extensible, and secure framework for silicon beings’ interactions.
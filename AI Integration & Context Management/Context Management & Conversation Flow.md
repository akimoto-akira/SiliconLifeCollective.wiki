# Context Management & Conversation Flow

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Core/AI/IAIClientFactory.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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
This document explains the context management and conversation flow systems used by silicon beings to maintain conversational context across multiple exchanges. It covers how the ContextManager preserves message history, manages context windows, integrates tool calls, and handles streaming and fallback behaviors. It also documents the Message data structure, AIRequest and AIResponse structures, and practical strategies for managing long conversations and optimizing context length for different AI models.

## Project Structure
The context and conversation flow logic spans several core modules:
- AI orchestration: ContextManager, AIRequest, AIResponse, IAIClient, IAIClientFactory
- Chat infrastructure: ChatMessage, SessionBase, SingleChatSession, ChatSystem
- Tooling: ToolCall, ToolResult, ToolDefinition, ToolManager
- Being-level integration: SiliconBeingBase

```mermaid
graph TB
subgraph "AI Orchestration"
CM["ContextManager"]
AIR["AIRequest"]
AIRS["AIResponse"]
AIC["IAIClient"]
AICF["IAIClientFactory"]
end
subgraph "Chat Infrastructure"
CM --> CS["ChatSystem"]
CS --> SS["SingleChatSession"]
SS --> CMs["ChatMessage"]
end
subgraph "Tooling"
CM --> TM["ToolManager"]
TM --> TD["ToolDefinition"]
TM --> TC["ToolCall"]
CM --> TR["ToolResult"]
end
CM --> AIC
CM --> SB["SiliconBeingBase"]
```

**Diagram sources**
- [ContextManager.cs:29-1269](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1269)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)

**Section sources**
- [ContextManager.cs:29-1269](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1269)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)

## Core Components
- ContextManager: Central orchestrator that loads history, detects continuation, builds AI requests, executes tool calls, streams responses, and records outcomes.
- Message and ChatMessage: Define roles, content, timestamps, tool call IDs, and token usage metadata for conversation messages.
- AIRequest and AIResponse: Standardized request/response structures for chat and generation APIs, including tool call support and streaming metadata.
- IAIClient and IAIClientFactory: Abstractions for AI clients and dynamic client creation with configuration metadata.
- ChatSystem, SessionBase, SingleChatSession: Persistent session management with deterministic IDs, unread tracking, and time-indexed storage.
- ToolManager, ToolDefinition, ToolCall, ToolResult: Tool discovery, registration, invocation, and result serialization.

**Section sources**
- [ContextManager.cs:29-1269](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1269)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

## Architecture Overview
The system follows a deterministic, persistent conversation architecture:
- Sessions encapsulate message history with deterministic IDs.
- ContextManager loads prior messages, tracks read/unread, and decides continuation.
- Requests are built with system prompts, scenario context, and tool definitions.
- AI responses may include tool calls; ContextManager executes tools and persists intermediate results.
- Streaming is supported with real-time delivery to the IM layer.
- Outcomes are recorded to memory and token usage is audited.

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant CM as "ContextManager"
participant AIC as "IAIClient"
participant TM as "ToolManager"
participant CS as "ChatSystem"
participant IM as "IMManager"
Being->>CM : "ThinkOnChat()/ThinkOnGroupChat()"
CM->>CS : "LoadHistoryMessages(), GetPendingMessages()"
CM->>CM : "DetectContinuationFromHistory()"
CM->>CM : "BuildRequest(scenarioContext)"
CM->>AIC : "Chat()/ChatAsync()/ChatStreamAsync()"
alt "HasToolCalls"
AIC-->>CM : "AIResponse{ToolCalls}"
CM->>TM : "ExecuteToolCalls()"
TM-->>CM : "List<ToolResult>"
CM->>CS : "PersistAndDeliverToolCallRound()"
CM->>IM : "DeliverToolUpdate()"
CM->>CM : "DetectContinuationFromHistory()"
CM->>AIC : "Retry with updated context"
else "Plain text response"
AIC-->>CM : "AIResponse{Content,Thinking}"
CM->>CS : "AddAssistantMessage()"
CM->>IM : "DeliverOutput()"
end
CM->>CM : "CommitMessagesAsRead()"
```

**Diagram sources**
- [ContextManager.cs:378-599](file://src/SiliconLife.Core/AI/ContextManager.cs#L378-L599)
- [ContextManager.cs:647-688](file://src/SiliconLife.Core/AI/ContextManager.cs#L647-L688)
- [ContextManager.cs:1144-1179](file://src/SiliconLife.Core/AI/ContextManager.cs#L1144-L1179)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ChatSystem.cs:51-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L51-L56)
- [IAIClient.cs:44-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L44-L61)

## Detailed Component Analysis

### ContextManager
Responsibilities:
- Loads historical messages and tracks read/unread per being.
- Detects continuation from mid-tool-call rounds.
- Builds AIRequest with system prompts, scenario context, and tool definitions.
- Executes tool calls, serializes results, and persists intermediate steps.
- Streams responses incrementally and delivers chunks to the IM layer.
- Commits messages as read upon successful processing.
- Integrates token usage auditing and fallback client handling.

Key behaviors:
- History loading deduplicates by message ID and respects session boundaries.
- Continuation detection checks the last message role and content.
- Tool call loop executes until a plain text response is produced.
- Streaming fallback gracefully degrades to non-streaming when unsupported.
- Fallback client triggers a controlled retry on next tick for connection failures.

```mermaid
flowchart TD
Start(["Start"]) --> Load["LoadHistoryMessages()"]
Load --> Pending["FetchUnreadMessages()"]
Pending --> Build["BuildRequest(scenarioContext)"]
Build --> CallAI["AIRequest -> IAIClient.Chat/Async/Stream"]
CallAI --> HasTool{"HasToolCalls?"}
HasTool --> |Yes| ExecTools["ExecuteToolCalls()"]
ExecTools --> Persist["PersistAndDeliverToolCallRound()"]
Persist --> Detect["DetectContinuationFromHistory()"]
Detect --> HasTool
HasTool --> |No| AddMsg["AddAssistantMessage()"]
AddMsg --> Audit["RecordTokenUsage()"]
Audit --> Commit["CommitMessagesAsRead()"]
Commit --> End(["End"])
```

**Diagram sources**
- [ContextManager.cs:87-177](file://src/SiliconLife.Core/AI/ContextManager.cs#L87-L177)
- [ContextManager.cs:262-302](file://src/SiliconLife.Core/AI/ContextManager.cs#L262-L302)
- [ContextManager.cs:308-343](file://src/SiliconLife.Core/AI/ContextManager.cs#L308-L343)
- [ContextManager.cs:1144-1179](file://src/SiliconLife.Core/AI/ContextManager.cs#L1144-L1179)
- [ContextManager.cs:224-256](file://src/SiliconLife.Core/AI/ContextManager.cs#L224-L256)
- [ContextManager.cs:184-192](file://src/SiliconLife.Core/AI/ContextManager.cs#L184-L192)

**Section sources**
- [ContextManager.cs:29-1269](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L1269)

### Message and ChatMessage
Message (AI layer):
- Roles: System, User, Assistant, Tool.
- Fields: Content, Thinking, ToolCallId, ToolCalls.
- Helpers: System(), ToolResultMessage(), AssistantWithToolCalls().

ChatMessage (Persistence layer):
- Rich metadata: Id, SenderId, ChannelId, Content, Timestamp, Type, ReadBy, Role, ToolCallId, ToolCallsJson, Thinking, Tokens.
- Constructors support various initialization patterns.
- Role is explicit for Tool messages to preserve context.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
+System(content) Message
+ToolResultMessage(toolCallId, content) Message
+AssistantWithToolCalls(content, toolCalls, thinking) Message
}
class ChatMessage {
+Guid Id
+Guid SenderId
+Guid ChannelId
+string Content
+DateTime Timestamp
+MessageType Type
+Guid[] ReadBy
+MessageRole Role
+string ToolCallId
+string ToolCallsJson
+string Thinking
+int PromptTokens
+int CompletionTokens
+int TotalTokens
}
Message <|-- ChatMessage : "AI vs Persistence"
```

**Diagram sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

**Section sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

### AIRequest and AIResponse
AIRequest:
- Model, Messages, Tools.
- Helper to add a message with role/content.

AIResponse:
- Model, Content, Thinking, ToolCalls, Tokens, Success, ErrorMessage, IsStreamFinal, HasToolCalls helpers.

```mermaid
classDiagram
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
+AddMessage(role, content) void
}
class AIResponse {
+string Model
+string Content
+string Thinking
+ToolCall[] ToolCalls
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+bool Success
+string ErrorMessage
+bool IsStreamFinal
+HasToolCalls bool
+Successful(content, model) AIResponse
+Failed(errorMessage) AIResponse
}
```

**Diagram sources**
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)

**Section sources**
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)

### IAIClient and IAIClientFactory
IAIClient:
- Unified interface supporting Chat, ChatAsync, ChatStreamAsync, and Generate variants.
- StreamingMode indicates support: true (must stream), false (must not stream), null (prefer streaming).

IAIClientFactory:
- Dynamic client creation from configuration dictionaries.
- Metadata-driven UI support for config keys, labels, and options.

```mermaid
classDiagram
class IAIClient {
+string Endpoint
+string DefaultModel
+bool StreamingMode
+Chat(request) AIResponse
+ChatAsync(request) Task~AIResponse~
+ChatStreamAsync(request, cancellationToken) IAsyncEnumerable~AIResponse~
+Chat(userMessage) AIResponse
+ChatAsync(userMessage) Task~AIResponse~
+Chat(systemPrompt, userMessage) AIResponse
+ChatAsync(systemPrompt, userMessage) Task~AIResponse~
+Generate(prompt) AIResponse
+GenerateAsync(prompt) Task~AIResponse~
+Generate(systemPrompt, prompt) AIResponse
+GenerateAsync(systemPrompt, prompt) Task~AIResponse~
}
class IAIClientFactory {
+CreateClient(config) IAIClient
+GetConfigKeysMetadata(language) Dictionary~string,string~
+GetConfigKeyOptions(configKey, currentConfig, language) Dictionary~string,string~?
}
```

**Diagram sources**
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)

**Section sources**
- [IAIClient.cs:19-123](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L123)
- [IAIClientFactory.cs:19-59](file://src/SiliconLife.Core/AI/IAIClientFactory.cs#L19-L59)

### ChatSystem, SessionBase, SingleChatSession
ChatSystem:
- Central registry of sessions; creates single/group/broadcast channels.
- Routes messages, computes pending lists, and maintains read markers.

SessionBase:
- Abstract base with deterministic ID computation from member GUIDs.
- Defines AddMessage, GetMessages, GetPendingMessages, MarkMessageAsRead, MarkMessagesAsRead.

SingleChatSession:
- Time-indexed persistence via ITimeStorage.
- Yearly partitioning for efficient retrieval and updates.
- Thread-safe operations with locks.

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+GetSessionByChannelId(channelId) SessionBase
+CreateGroupSession(members, name)
+GetSession(sessionId) SessionBase
+GetGroupSession(groupId) SessionBase
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetSessionsForUser(userId, beingIds) SessionBase[]
+GetMessageMetrics(minutes) Dictionary~string,int~
+GetTotalMessageCount() int
}
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
ChatSystem --> SessionBase : "manages"
SingleChatSession --|> SessionBase
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)

### Tooling: ToolManager, ToolDefinition, ToolCall, ToolResult
ToolManager:
- Discovers and registers tools via reflection.
- Exposes GetToolDefinitions() for AI requests and ExecuteTool() for invocations.
- Supports both curated-only and all-tools scanning modes.

ToolDefinition:
- Name, Description, Parameter JSON Schema for tool exposure.

ToolCall and ToolResult:
- Structured representation of tool invocations and results.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
ToolManager --> ToolDefinition : "exposes"
ToolManager --> ToolCall : "consumes"
ToolManager --> ToolResult : "produces"
```

**Diagram sources**
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

**Section sources**
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

### Conversation Scenes and Streaming
- Single chat and group chat: build scenario context, call AI, deliver output, commit reads, record memory.
- Streaming: incremental content/thinking delivery, final chunk aggregation, token usage recording.
- Timer execution: explicit User trigger, tool call loop with max iterations, start/end notifications, memory recording.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AIC as "IAIClient"
participant IM as "IMManager"
participant CS as "ChatSystem"
CM->>CM : "BuildSingleChatScenarioContext()"
CM->>AIC : "ChatStreamAsync()"
AIC-->>CM : "Stream chunks"
CM->>IM : "DeliverStreamChunk()"
AIC-->>CM : "Final chunk with usage"
CM->>CS : "AddAssistantMessage()"
CM->>IM : "DeliverOutput()"
CM->>CM : "CommitMessagesAsRead()"
```

**Diagram sources**
- [ContextManager.cs:647-688](file://src/SiliconLife.Core/AI/ContextManager.cs#L647-L688)
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ContextManager.cs:1034-1048](file://src/SiliconLife.Core/AI/ContextManager.cs#L1034-L1048)
- [ContextManager.cs:1111-1118](file://src/SiliconLife.Core/AI/ContextManager.cs#L1111-L1118)

**Section sources**
- [ContextManager.cs:559-600](file://src/SiliconLife.Core/AI/ContextManager.cs#L559-L600)
- [ContextManager.cs:647-688](file://src/SiliconLife.Core/AI/ContextManager.cs#L647-L688)
- [ContextManager.cs:445-552](file://src/SiliconLife.Core/AI/ContextManager.cs#L445-L552)
- [ContextManager.cs:1034-1048](file://src/SiliconLife.Core/AI/ContextManager.cs#L1034-L1048)
- [ContextManager.cs:1111-1118](file://src/SiliconLife.Core/AI/ContextManager.cs#L1111-L1118)

## Dependency Analysis
- ContextManager depends on IAIClient for model calls, ToolManager for tool execution, ChatSystem for persistence, IMManager for delivery, and ServiceLocator for runtime services.
- ChatSystem depends on ITimeStorage for time-indexed persistence and manages SingleChatSession instances.
- ToolManager depends on reflection to discover ITool implementations and exposes ToolDefinition lists.
- SiliconBeingBase aggregates AIClient, ToolManager, Memory, and other subsystems.

```mermaid
graph LR
CM["ContextManager"] --> AIC["IAIClient"]
CM --> TM["ToolManager"]
CM --> CS["ChatSystem"]
CM --> IM["IMManager"]
CS --> SS["SingleChatSession"]
SS --> TS["ITimeStorage"]
TM --> IT["ITool"]
CM --> SB["SiliconBeingBase"]
```

**Diagram sources**
- [ContextManager.cs:32-70](file://src/SiliconLife.Core/AI/ContextManager.cs#L32-L70)
- [ChatSystem.cs:23-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L23-L32)
- [SingleChatSession.cs:22-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L22-L52)
- [ToolManager.cs:26-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L26-L51)
- [SiliconBeingBase.cs:34-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L34-L91)

**Section sources**
- [ContextManager.cs:32-80](file://src/SiliconLife.Core/AI/ContextManager.cs#L32-L80)
- [ChatSystem.cs:23-32](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L23-L32)
- [SingleChatSession.cs:22-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L22-L52)
- [ToolManager.cs:26-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L26-L51)
- [SiliconBeingBase.cs:34-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L34-L91)

## Performance Considerations
- Streaming reduces perceived latency and enables real-time UI updates; fallback to non-streaming is automatic when unsupported.
- Time-indexed storage partitions messages by year, minimizing scan ranges and improving retrieval performance for long histories.
- Read/unread tracking avoids reprocessing the same messages across ticks.
- Tool call loops are bounded to prevent infinite retries; results are persisted immediately to reduce context rebuild overhead.
- Token usage auditing is optional and performed only when enabled.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Connection failures: ContextManager detects connection errors and marks the being to use a fallback client on the next tick.
- Streaming not implemented: Falls back to non-streaming mode and logs a warning.
- Stream ended without final chunk: Logs a warning and falls back to non-streaming.
- Tool execution failures: Results are serialized as ToolResult with failure details; ContextManager proceeds to next iteration or finalizes response.
- Unread messages not advancing: Ensure CommitMessagesAsRead is called after successful processing; unread messages are filtered by ReadBy membership.

**Section sources**
- [ContextManager.cs:428-435](file://src/SiliconLife.Core/AI/ContextManager.cs#L428-L435)
- [ContextManager.cs:503-511](file://src/SiliconLife.Core/AI/ContextManager.cs#L503-L511)
- [ContextManager.cs:513-521](file://src/SiliconLife.Core/AI/ContextManager.cs#L513-L521)
- [ContextManager.cs:1246-1268](file://src/SiliconLife.Core/AI/ContextManager.cs#L1246-L1268)
- [ContextManager.cs:184-192](file://src/SiliconLife.Core/AI/ContextManager.cs#L184-L192)

## Conclusion
The context management and conversation flow system provides a robust, extensible framework for maintaining conversational context across multiple exchanges. It supports tool call integration, streaming responses, persistence, and fallback mechanisms. By leveraging deterministic sessions, explicit role modeling, and structured request/response abstractions, it enables scalable and maintainable AI-driven interactions for silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Patterns
- Managing long conversations:
  - Use SingleChatSession’s yearly partitioning to limit query ranges.
  - Track ReadBy to avoid reprocessing unread messages.
  - Persist tool call rounds to ensure continuity across ticks.

- Implementing context pruning:
  - Periodically compress older memory levels using ThinkOnMemoryCompress.
  - Limit context window by selecting recent messages or summarizing older segments.

- Optimizing context length for different models:
  - Adjust scenario context and system prompts to fit model-specific token limits.
  - Prefer concise tool schemas and minimal auxiliary metadata in AI requests.

[No sources needed since this section provides general guidance]
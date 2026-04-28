# Context Management

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [TimerExecution.cs](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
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
This document explains the context management system that maintains conversation history and manages AI interaction state for silicon beings. It focuses on the ContextManager class, which orchestrates:
- Context initialization from chat sessions and unread messages
- Message accumulation into a bounded context window
- Context embedding in AI requests and extraction from AI responses
- Handling of different message roles (system, user, assistant, tool)
- Tool call loops and streaming responses
- Persistence and timer-driven execution contexts
- Memory compression and token usage auditing

The goal is to help developers and operators understand how conversations are maintained, how long histories are pruned safely, and how to optimize performance and coherence for extended interactions.

## Project Structure
The context management system spans several core areas:
- AI request/response models and message roles
- Chat message representation and session abstractions
- ContextManager orchestration and persistence
- Timer execution context for scheduled tasks
- Token usage auditing for performance monitoring

```mermaid
graph TB
subgraph "AI Layer"
CM["ContextManager"]
AR["AIRequest"]
AIResp["AIResponse"]
Msg["Message (roles)"]
end
subgraph "Chat Layer"
ChatMsg["ChatMessage"]
Sess["SessionBase"]
end
subgraph "Runtime"
IAIC["IAIClient"]
TimerExec["TimerExecution"]
Audit["TokenUsageAuditManager"]
end
CM --> AR
CM --> ChatMsg
CM --> IAIC
CM --> TimerExec
CM --> Audit
AR --> Msg
ChatMsg --> Sess
```

**Diagram sources**
- [ContextManager.cs:29-118](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L118)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [TokenUsageAuditManager.cs:28-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L185)

**Section sources**
- [ContextManager.cs:29-118](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L118)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [TokenUsageAuditManager.cs:28-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L185)

## Core Components
- ContextManager: Central orchestrator for conversation context, tool call loops, streaming, and persistence.
- AIRequest/AIResponse: Request/response DTOs for AI clients.
- Message/ChatMessage: Message role taxonomy and rich metadata for chat messages.
- SessionBase: Abstraction for chat sessions with deterministic IDs and pending/unread semantics.
- IAIClient: Provider-agnostic interface for chat, streaming, and generation APIs.
- TimerExecution: JSON-persisted execution context for timer-driven tasks.
- TokenUsageAuditManager: Records and aggregates token usage for performance monitoring.

**Section sources**
- [ContextManager.cs:29-118](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L118)
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [TokenUsageAuditManager.cs:28-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L185)

## Architecture Overview
The ContextManager builds AI requests by combining:
- System prompts (soul content, common system prompt, runtime context, scenario context)
- Memory context injected from compressed summaries
- Recent chat messages within a bounded window
- Tool definitions when available

It then invokes IAIClient.Chat/ChatAsync/ChatStreamAsync, handles tool call loops, persists intermediate results, and records token usage.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant Sess as "SessionBase"
participant Mem as "Memory"
participant IAIC as "IAIClient"
participant ChatSys as "ChatSystem"
participant IM as "IMManager"
CM->>Sess : "LoadHistoryMessages(limit)"
CM->>CM : "FetchUnreadMessages()"
CM->>CM : "BuildRequest(scenarioContext)"
CM->>Mem : "BuildMemoryContext()"
CM->>IAIC : "Chat/ChatAsync/ChatStreamAsync(request)"
alt "Has tool calls"
CM->>CM : "ExecuteToolCalls()"
CM->>ChatSys : "PersistToolResults()"
CM-->>CM : "Continue loop until plain text"
else "Plain text response"
CM->>ChatSys : "AddAssistantMessage()"
CM->>IM : "DeliverOutput()"
end
CM->>CM : "CommitMessagesAsRead()"
CM->>CM : "RecordTokenUsage()"
```

**Diagram sources**
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)
- [ContextManager.cs:592-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L592-L621)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [ContextManager.cs:228-239](file://src/SiliconLife.Core/AI/ContextManager.cs#L228-L239)
- [ContextManager.cs:278-311](file://src/SiliconLife.Core/AI/ContextManager.cs#L278-L311)
- [ContextManager.cs:463-488](file://src/SiliconLife.Core/AI/ContextManager.cs#L463-L488)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:278-311](file://src/SiliconLife.Core/AI/ContextManager.cs#L278-L311)

## Detailed Component Analysis

### ContextManager
Responsibilities:
- Initialize context from chat sessions and unread messages
- Maintain bounded context window (default 10 messages)
- Build AI requests with system prompts, memory context, and scenario context
- Execute tool call loops and persist intermediate results
- Support streaming and non-streaming responses
- Record token usage and commit read messages
- Manage timer execution context via TimerExecution JSON files

Key behaviors:
- Context window management: LoadHistoryMessages applies a sliding window to bound token usage.
- Continuation detection: Detects mid-tool-call sessions from history.
- Unread message handling: FetchUnreadMessages deduplicates and filters by session.
- Tool call loop: ExecuteToolCalls serializes tool results and persists them; loop continues until plain text.
- Streaming fallback: GetResponseStreamAsync falls back to non-streaming when unsupported.
- Persistence: AddAssistantMessage persists assistant messages; CommitMessagesAsRead marks unread messages as read.

```mermaid
classDiagram
class ContextManager {
-IAIClient _aiClient
-SiliconBeingBase _being
-SessionBase _session
-ChatMessage[] _messages
-HashSet~Guid~ _contextMessageIds
-Guid[] _pendingMarkAsReadIds
-TimerExecution _timerExecution
+bool HasWork
+SessionBase Session
+ContextManager(being, session)
+ContextManager(being, timer)
-LoadHistoryMessages()
-DetectContinuationFromHistory()
+static bool NeedsContinuation(being, session)
-FetchUnreadMessages()
+void CommitMessagesAsRead()
-void AddMessageToContext(msg)
-void AddAssistantMessage(content, thinking, promptTokens, completionTokens, totalTokens)
-void RecordTokenUsage(response)
-AIRequest BuildRequest(scenarioContext)
-void RecordUnreadMessagesToMemory()
-string BuildMemoryContext()
-ChatMessage[] ExecuteToolCalls(toolCalls)
-string SerializeToolResult(result)
+AIResponse GetResponse(scenarioContext)
+Task~AIResponse~ GetResponseAsync(scenarioContext)
+Task~AIResponse~ GetResponseStreamAsync(scenarioContext, cancellationToken)
+AIResponse ThinkOnChat()
+Task~AIResponse~ ThinkOnChatStreamAsync(cancellationToken)
+AIResponse ThinkOnGroupChat()
+Task~AIResponse~ ThinkOnGroupChatStreamAsync(cancellationToken)
+AIResponse ThinkOnTask(task)
+AIResponse ThinkOnTimer(timer)
-void InitializeTimerExecution(timer)
+AIResponse ThinkOnTimerStep(timer)
-AIResponse ExecuteTimerStep_Start(timer, loc)
-AIResponse ExecuteTimerStep_Continue(timer, loc)
+AIResponse ThinkOnMemoryCompress(compressData)
-void DeliverOutput(content, thinking, promptTokens, completionTokens, totalTokens)
-void DeliverTimerOutput(content, thinking)
}
```

**Diagram sources**
- [ContextManager.cs:29-118](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L118)
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:564-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L753)
- [ContextManager.cs:1085-1177](file://src/SiliconLife.Core/AI/ContextManager.cs#L1085-L1177)
- [ContextManager.cs:1183-1219](file://src/SiliconLife.Core/AI/ContextManager.cs#L1183-L1219)
- [ContextManager.cs:1227-1406](file://src/SiliconLife.Core/AI/ContextManager.cs#L1227-L1406)
- [ContextManager.cs:1496-1541](file://src/SiliconLife.Core/AI/ContextManager.cs#L1496-L1541)

**Section sources**
- [ContextManager.cs:29-118](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L118)
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:317-384](file://src/SiliconLife.Core/AI/ContextManager.cs#L317-L384)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:564-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L753)
- [ContextManager.cs:1085-1177](file://src/SiliconLife.Core/AI/ContextManager.cs#L1085-L1177)
- [ContextManager.cs:1183-1219](file://src/SiliconLife.Core/AI/ContextManager.cs#L1183-L1219)
- [ContextManager.cs:1227-1406](file://src/SiliconLife.Core/AI/ContextManager.cs#L1227-L1406)
- [ContextManager.cs:1496-1541](file://src/SiliconLife.Core/AI/ContextManager.cs#L1496-L1541)

### AIRequest and AIResponse
- AIRequest encapsulates the model, a list of ChatMessage objects, and optional tool definitions.
- AIResponse carries content, thinking, tool calls, token counts, success flag, and streaming finalization indicator.

```mermaid
classDiagram
class AIRequest {
+string Model
+ChatMessage[] Messages
+ToolDefinition[] Tools
+AIRequest(model)
+void AddMessage(role, content)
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
+bool HasToolCalls
+static AIResponse Successful(content, model)
+static AIResponse Failed(errorMessage)
}
```

**Diagram sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

**Section sources**
- [AIRequest.cs:19-57](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L57)
- [AIResponse.cs:19-103](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L103)

### Message and ChatMessage
- Message defines roles (System, User, Assistant, Tool) and convenience constructors for common message types.
- ChatMessage extends Message with rich metadata: sender, channel, read-by list, tool call IDs, thinking, token counts, file metadata.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
+Message(role, content)
+static Message System(content)
+static Message ToolResultMessage(toolCallId, content)
+static Message AssistantWithToolCalls(content, toolCalls, thinking)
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
+FileMetadata FileMetadata
+ChatMessage()
+ChatMessage(senderId, channelId, content)
+ChatMessage(senderId, channelId, content, type)
}
Message <|-- ChatMessage
```

**Diagram sources**
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)

**Section sources**
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)

### SessionBase and Pending Messages
- SessionBase provides deterministic session IDs, member lists, and methods to add/get messages, pending messages, and mark read.
- ContextManager uses GetMessages(limit) to load a bounded window and GetPendingMessages(readerId) to fetch unread messages.

```mermaid
flowchart TD
Start(["Initialize ContextManager"]) --> LoadHist["LoadHistoryMessages(limit)"]
LoadHist --> AddCtx["AddMessageToContext(msg)"]
AddCtx --> TrackRead["Track read message IDs"]
TrackRead --> FetchUnread["FetchUnreadMessages()"]
FetchUnread --> Dedup["Deduplicate within batch"]
Dedup --> FilterSession["Filter by current session"]
FilterSession --> PendingIds["Pending IDs for commit"]
PendingIds --> End(["Ready for AI request"])
```

**Diagram sources**
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:186-221](file://src/SiliconLife.Core/AI/ContextManager.cs#L186-L221)
- [SessionBase.cs:82-106](file://src/SiliconLife.Core/Chat/SessionBase.cs#L82-L106)

**Section sources**
- [ContextManager.cs:128-146](file://src/SiliconLife.Core/AI/ContextManager.cs#L128-L146)
- [ContextManager.cs:186-221](file://src/SiliconLife.Core/AI/ContextManager.cs#L186-L221)
- [SessionBase.cs:82-106](file://src/SiliconLife.Core/Chat/SessionBase.cs#L82-L106)

### Tool Call Loop and Streaming
- When AIResponse.HasToolCalls is true, ContextManager executes tools, persists results, and continues the loop until a plain text response.
- Streaming mode is supported via ChatStreamAsync; ContextManager emits incremental chunks and aggregates final token counts.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant IAIC as "IAIClient"
participant Tool as "ToolManager"
CM->>IAIC : "Chat/ChatAsync(request)"
alt "Has tool calls"
IAIC-->>CM : "AIResponse with ToolCalls"
loop "Until plain text"
CM->>Tool : "ExecuteTool(toolCall)"
Tool-->>CM : "ToolResult"
CM->>CM : "SerializeToolResult()"
CM->>IAIC : "Chat/ChatAsync(request with tool results)"
end
else "Plain text"
IAIC-->>CM : "AIResponse with Content"
end
```

**Diagram sources**
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)
- [ContextManager.cs:592-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L592-L621)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:534-555](file://src/SiliconLife.Core/AI/ContextManager.cs#L534-L555)

**Section sources**
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)
- [ContextManager.cs:592-621](file://src/SiliconLife.Core/AI/ContextManager.cs#L592-L621)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:534-555](file://src/SiliconLife.Core/AI/ContextManager.cs#L534-L555)

### Timer Execution Context
- TimerExecution persists a timer’s execution history as JSON, enabling stepwise continuation across ticks.
- ContextManager initializes or loads TimerExecution and adds messages to maintain continuity.

```mermaid
classDiagram
class TimerExecution {
+Guid ExecutionId
+Guid TimerId
+string TimerName
+DateTime TriggeredAt
+DateTime CompletedAt
+TimerExecutionState State
+int CurrentStep
+ChatMessage[] Messages
+string FilePath
+static TimerExecution Load(filePath)
+void Save()
}
class ContextManager {
-TimerExecution _timerExecution
-void InitializeTimerExecution(timer)
}
ContextManager --> TimerExecution : "loads/saves"
```

**Diagram sources**
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [ContextManager.cs:1183-1219](file://src/SiliconLife.Core/AI/ContextManager.cs#L1183-L1219)

**Section sources**
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [ContextManager.cs:1183-1219](file://src/SiliconLife.Core/AI/ContextManager.cs#L1183-L1219)

### Token Usage Auditing
- ContextManager records token usage after each AI response via RecordTokenUsage.
- TokenUsageAuditManager persists and aggregates usage records for reporting.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant IAIC as "IAIClient"
participant Audit as "TokenUsageAuditManager"
CM->>IAIC : "Chat(request)"
IAIC-->>CM : "AIResponse with tokens"
CM->>Audit : "Record(TokenUsageRecord)"
Audit-->>CM : "Persisted"
```

**Diagram sources**
- [ContextManager.cs:278-311](file://src/SiliconLife.Core/AI/ContextManager.cs#L278-L311)
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)

**Section sources**
- [ContextManager.cs:278-311](file://src/SiliconLife.Core/AI/ContextManager.cs#L278-L311)
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)

## Dependency Analysis
- ContextManager depends on IAIClient for all AI interactions, SessionBase for chat persistence, TimerExecution for scheduled tasks, and TokenUsageAuditManager for metrics.
- Message and ChatMessage define the canonical message model used across the system.
- IAIClient abstracts provider differences (OpenAI-style chat vs. Ollama generate), enabling streaming and non-streaming modes.

```mermaid
graph TB
CM["ContextManager"] --> IAIC["IAIClient"]
CM --> Sess["SessionBase"]
CM --> TimerExec["TimerExecution"]
CM --> Audit["TokenUsageAuditManager"]
CM --> ChatMsg["ChatMessage"]
ChatMsg --> Msg["Message"]
```

**Diagram sources**
- [ContextManager.cs:39-42](file://src/SiliconLife.Core/AI/ContextManager.cs#L39-L42)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [TokenUsageAuditManager.cs:28-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L185)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)

**Section sources**
- [ContextManager.cs:39-42](file://src/SiliconLife.Core/AI/ContextManager.cs#L39-L42)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [TimerExecution.cs:1017-1094](file://src/SiliconLife.Core/SiliconBeing/TimerSystem.cs#L1017-L1094)
- [TokenUsageAuditManager.cs:28-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L185)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)

## Performance Considerations
- Context window: MaxContextMessages limits token growth over long sessions; older messages remain in storage and are surfaced via memory-context injection.
- Streaming: Prefer streaming when supported to reduce latency and enable real-time UI updates; fallback gracefully to non-streaming.
- Tool call loops: Each loop iteration adds messages; ensure tool results are concise and useful to minimize context bloat.
- Token usage: Record and monitor token usage to detect inefficiencies and tune prompts/system prompts.
- Persistence: JSON-based TimerExecution avoids database overhead for timer runs; ensure files are compact and saved only when necessary.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No unread messages detected: Verify FetchUnreadMessages filters by session and deduplicates by message ID.
- Tool call loop stuck: Ensure ExecuteToolCalls returns results and that responses are persisted; check HasToolCalls and loop termination conditions.
- Streaming failures: When ChatStreamAsync is not implemented, ContextManager falls back to non-streaming; confirm IAIClient.StreamingMode behavior.
- Token usage missing: Confirm TokenUsageAuditManager is available and that RecordTokenUsage is invoked after AI responses.

**Section sources**
- [ContextManager.cs:186-221](file://src/SiliconLife.Core/AI/ContextManager.cs#L186-L221)
- [ContextManager.cs:494-529](file://src/SiliconLife.Core/AI/ContextManager.cs#L494-L529)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [ContextManager.cs:278-311](file://src/SiliconLife.Core/AI/ContextManager.cs#L278-L311)

## Conclusion
The context management system provides a robust, extensible framework for maintaining coherent conversations, managing long histories, and integrating tool calls and streaming. Its bounded context window, memory-injected context, and timer-driven persistence ensure scalability and reliability across diverse scenarios. Operators should monitor token usage, tune prompts, and leverage streaming for responsive user experiences.

[No sources needed since this section summarizes without analyzing specific files]
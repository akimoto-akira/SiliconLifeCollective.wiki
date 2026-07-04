# Context and Conversation Management

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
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
This document explains how context and conversation management work in the system, focusing on ContextManager as the central orchestrator for silicon beings’ “brain” operations. It covers:
- Maintaining conversation context (system prompt, history, memory/knowledge/project info injection)
- Managing brain scenes (ThinkOnXxx scenarios): chat, group chat, tasks, timers, project thinking, and memory compression
- Coordinating interaction modes (chat, tasks, timers) with tool call loops and streaming
- Message handling, request/response processing, context persistence, and scene transitions
- Concrete examples of being interactions, conversation history management, and context limits
- Memory integration and performance considerations

## Project Structure
The context and conversation subsystem spans AI orchestration, chat sessions, message models, and tools:
- AI orchestration: ContextManager builds requests, calls IAIClient, handles tool calls, persists messages, and records to memory
- Chat sessions: SessionBase and implementations manage message storage, read tracking, and retrieval
- Message models: ChatMessage carries content, role, tool metadata, and multimodal fields; Message is a lightweight model used by some APIs
- Request/response: AIRequest and AIResponse define the contract between ContextManager and IAIClient
- Tools: ToolManager provides definitions and execution with permission filtering

```mermaid
graph TB
CM["ContextManager"] --> IM["IMManager"]
CM --> CS["ChatSystem"]
CM --> TM["ToolManager"]
CM --> MS["Memory System"]
CM --> KS["Knowledge Network"]
CM --> PM["Project Manager"]
CM --> TS["Timer System"]
CM --> AIC["IAIClient"]
CS --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

## Core Components
- ContextManager: The “brain” that loads history, fetches unread messages, builds AIRequest with layered context (system core, scenario, knowledge, memory, project info), calls IAIClient, executes tool calls, persists results, and delivers output via IM. Supports streaming and token-budget trimming when IAIClient exposes ContextWindowTokens.
- SiliconBeingBase: Holds per-being state (AIClient, ToolManager, Memory, TimerSystem, etc.) and activity states (Idle, SingleChat, GroupChat, Task, Timer, Broadcast, Project, MemoryCompression).
- ChatMessage and Message: ChatMessage is the persistent message type with roles, tool metadata, and multimodal fields; Message is a simpler model used by some interfaces.
- AIRequest/AIResponse: Define the request/response contract for IAIClient calls, including tool calls and token usage stats.
- SessionBase and implementations: Provide deterministic session IDs, message persistence, unread detection, and read marking.
- ToolManager: Discovers, filters, and executes tools with scenario and action-level permissions.

Key responsibilities:
- Build layered context with token budgeting or legacy mode
- Manage tool call loops and intermediate persistence
- Persist assistant/tool messages to ChatSystem or timer/task cycles
- Deliver outputs via IM and stream chunks for real-time UI
- Record events to memory and audit token usage

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIResponse.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

## Architecture Overview
The following diagram shows the end-to-end flow from user input to AI response, including tool call loops and persistence.

```mermaid
sequenceDiagram
participant User as "User"
participant Being as "SiliconBeingBase"
participant CM as "ContextManager"
participant CS as "ChatSystem"
participant TM as "ToolManager"
participant AIC as "IAIClient"
participant IM as "IMManager"
User->>CS : Send message to session
Being->>CM : ThinkOnChat() / ThinkOnChatStreamAsync()
CM->>CS : LoadHistoryMessages() + FetchUnreadMessages()
CM->>CM : BuildRequest(scenarioContext, task, scenario, projectId)
CM->>AIC : Chat(request) or ChatAsync(request)
AIC-->>CM : AIResponse (may include ToolCalls)
alt HasToolCalls
CM->>TM : ExecuteTool(name, args, being, projectId)
TM-->>CM : ToolResult
CM->>CS : AddMessage(Assistant + Tool results)
CM-->>IM : SendToolUpdateAsync(...)
CM-->>Being : Continue next tick (HasWork=true)
else Plain text
CM->>CS : AddMessage(Assistant)
CM-->>IM : SendMessageAsync(content, thinking)
CM-->>Being : CommitMessagesAsRead()
end
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)

## Detailed Component Analysis

### ContextManager: Brain Orchestrator
Responsibilities:
- Initialization per scenario: chat session, timer, task, or project think session
- History loading and unread detection with deduplication and continuation detection
- Building AIRequest with layered context and token budgeting
- Executing tool calls and persisting intermediate rounds
- Streaming support with cancellation and fallbacks
- Delivering outputs and recording to memory and token usage audit

Key methods and flows:
- Constructors: chat session, timer, task, project think session
- LoadHistoryMessages: sliding window of recent messages
- FetchUnreadMessages: get pending messages, track IDs, mark for read commit
- DetectContinuationFromHistory: resume mid-tool-call
- BuildRequest: assemble system core, scenario, knowledge, memory, project info; token budget vs legacy mode
- GetResponse/GetResponseAsync/GetResponseStreamAsync: orchestrate AI calls, handle tool calls, persist, record usage
- ThinkOnChat/ThinkOnChatStreamAsync/ThinkOnGroupChat/ThinkOnGroupChatStreamAsync: chat scenarios
- ThinkOnTask: multi-round task execution with cycle persistence
- ThinkOnTimer/ExecuteTimerStart/ExecuteTimerContinue: scheduled automation with round limits
- ThinkOnProject/ThinkOnProjectContinue: curator-driven project management
- DeliverOutput/DeliverTimerOutput/DeliverStreamChunk/DeliverToolUpdate: output routing
- RecordToMemory/RecordUnreadMessagesToMemory: memory integration
- CommitMessagesAsRead: finalize read status after success

```mermaid
flowchart TD
Start([Entry]) --> Init["Initialize based on scenario<br/>Load history + unread"]
Init --> BuildReq["BuildRequest:<br/>SystemCore + Scenario + Knowledge + Memory + ProjectInfo"]
BuildReq --> Budget{"ContextWindowTokens available?"}
Budget --> |Yes| TokenBudget["Token-budget trimming:<br/>reserve output, estimate tokens,<br/>trim messages and contexts"]
Budget --> |No| Legacy["Legacy mode:<br/>add all messages and tool defs"]
TokenBudget --> CallAI["Call IAIClient.Chat/ChatAsync/ChatStreamAsync"]
Legacy --> CallAI
CallAI --> Resp{"Success and HasToolCalls?"}
Resp --> |Yes| ExecTools["ExecuteToolCalls()<br/>Persist assistant + tool results"]
ExecTools --> NextTick["Set HasWork=true<br/>Yield time slice"]
Resp --> |No| Deliver["DeliverOutput / DeliverTimerOutput<br/>CommitMessagesAsRead if applicable"]
Deliver --> End([Exit])
NextTick --> End
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

### Chat Sessions and Message Persistence
- SessionBase defines deterministic ID computation, message add/get/pending/mark-as-read abstractions
- SingleChatSession and GroupChatSession implement time-indexed storage, read tracking, and member management
- ChatMessage includes role, tool metadata, multimodal fields, and token usage stats

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
}
class ChatMessage {
+Guid Id
+Guid SenderId
+Guid ChannelId
+string Content
+DateTime Timestamp
+MessageType Type
+Guid[] ReadBy
+Guid[] MentionedIds
+MessageRole Role
+string? ToolCallId
+string? ToolCallsJson
+string? Thinking
+string? ImageUrl
+string? ImageData
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
```

**Diagram sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

**Section sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

### Tool Integration and Permission Filtering
- ToolManager discovers tools, generates schemas, filters by scenario and action-level permissions, and executes with runtime checks
- ContextManager uses ToolManager to execute tool calls and serialize results back into ChatMessage for AI continuation

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant TM as "ToolManager"
participant AIC as "IAIClient"
participant CS as "ChatSystem"
CM->>AIC : Chat(request with ToolDefinitions)
AIC-->>CM : AIResponse with ToolCalls
CM->>TM : ExecuteTool(name, args, being, projectId)
TM-->>CM : ToolResult
CM->>CS : AddMessage(Assistant with ToolCallsJson)
CM->>CS : AddMessage(Tool result)
CM-->>CM : Persist intermediate round and continue
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

### Scene Transitions and Activity States
- SiliconBeingBase.CurrentActivity maps to ContextManager’s ThinkOnXxx methods
- ContextManager sets HasWork to true when tool calls are pending or new unread messages exist, driving the main loop to continue processing

```mermaid
stateDiagram-v2
[*] --> Idle
Idle --> SingleChat : "ThinkOnChat"
Idle --> GroupChat : "ThinkOnGroupChat"
Idle --> Task : "ThinkOnTask"
Idle --> Timer : "ThinkOnTimer"
Idle --> Project : "ThinkOnProject"
Idle --> MemoryCompression : "ThinkOnMemoryCompress"
SingleChat --> Idle : "response delivered"
GroupChat --> Idle : "response delivered"
Task --> Idle : "cycle sealed"
Timer --> Idle : "completed/failed"
Project --> Idle : "session completed"
MemoryCompression --> Idle : "summary recorded"
```

**Diagram sources**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

### Concrete Examples
- One-on-one chat:
  - User sends a message to a single chat session
  - ContextManager loads last N messages, detects unread, builds request with scenario context, calls IAIClient
  - If AI returns tool calls, ContextManager executes them, persists assistant and tool results, yields time slice
  - On plain text response, ContextManager delivers output via IM, marks messages as read, and records to memory
- Group chat:
  - Similar flow but with mention-aware scenario context; may use mark_read actions when not directly mentioned
- Task execution:
  - ContextManager initializes a task cycle, persists assistant/tool messages within the cycle, updates TaskCenter, and records memory
- Scheduled timer:
  - ContextManager manages start/continue rounds, enforces MaxRounds, persists cycle messages, and routes output to curator/user
- Project thinking:
  - Curator-driven multi-round session with attention reasons, role staffing guidance, and project state updates

These behaviors are implemented in ContextManager’s ThinkOn* methods and related helpers.

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Dependency Analysis
- ContextManager depends on:
  - IAIClient for chat/generate calls
  - ToolManager for tool discovery, schema generation, and execution
  - ChatSystem/SessionBase for message persistence and read tracking
  - ServiceLocator for cross-cutting services (IMManager, KnowledgeNetwork, ProjectManager, TimerSystem, Memory)
  - Localization and Config for language and prompts
- ToolManager depends on:
  - Reflection-based scanning and attribute inspection
  - ToolActionPermissionHelper for effective permissions merging
- SessionBase implementations depend on ITimeStorage for time-indexed persistence

```mermaid
graph LR
CM["ContextManager"] --> AIC["IAIClient"]
CM --> TM["ToolManager"]
CM --> CS["ChatSystem/SessionBase"]
CM --> LOC["Localization/Config"]
CM --> SL["ServiceLocator"]
TM --> PERM["ToolActionPermissionHelper"]
CS --> ST["ITimeStorage"]
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)

## Performance Considerations
- Context window management:
  - When IAIClient.ContextWindowTokens is available, ContextManager uses token-budget trimming: reserves output tokens, estimates tool definition tokens, and selects most recent messages within budget
  - Fallback to legacy mode when ContextWindowTokens is null, preserving older behavior
- Multimodal handling:
  - Strips image/audio data when model does not support vision/audio to avoid unnecessary payload
- Streaming:
  - GetResponseStreamAsync streams incremental content/thinking to IM layer, supports cancellation, and falls back to non-streaming when needed
- Tool call loops:
  - Intermediate rounds are persisted to prevent loss and allow continuation across ticks
- Memory integration:
  - Unread user messages are recorded to memory before building requests; responses and tool executions are also recorded to enrich long-term recall
- Token usage auditing:
  - Records prompt/completion/total tokens per response for monitoring and cost analysis

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Connection errors:
  - GetResponseAsync catches HttpRequestException for connection failures and attempts fallback client setup; IsConnectionError identifies socket/connection refused cases
- Streaming problems:
  - NotImplmentedException indicates missing streaming support; fallback to non-streaming occurs
  - Missing final chunk triggers fallback; ensure IAIClient implements ChatStreamAsync correctly
- Tool call loops:
  - If last message is Tool or Assistant without completion, NeedsContinuation flags indicate need for next tick processing
- Read status and retries:
  - CommitMessagesAsRead only called on successful responses; failed messages remain unread for retry
- Debug logs:
  - In DEBUG builds, SaveAIDebugLog writes request/response JSON to disk for analysis

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Conclusion
ContextManager serves as the central orchestrator for silicon beings’ conversational intelligence. It maintains robust context windows, integrates memory and knowledge, coordinates multiple interaction modes, and ensures reliable persistence and delivery of outputs. With token-budget trimming, streaming support, and comprehensive tool call loop handling, it balances responsiveness, accuracy, and efficiency while providing clear pathways for troubleshooting and optimization.
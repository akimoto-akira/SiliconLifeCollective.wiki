# Context Management

<cite>
**Referenced Files in This Document**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [AIRequest.cs](file://src/SiliconLife.Core/AI/AIRequest.cs)
- [AIResponse.cs](file://src/SiliconLife.Core/AI/AIRresponse.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Memory.cs](file://src/SiliconLife.Core/SiliconBeing/Memory.cs)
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
This document explains the AI context management system that powers conversational AI behavior for silicon beings. It focuses on how the ContextManager maintains conversation history, manages message sequences, enforces context window limits, and integrates memory and tool capabilities. It also documents the Message class structure, role assignments, content formatting, and context injection strategies. Practical guidance is included for manipulating context, preserving conversation state, truncating context, and optimizing performance in large-scale deployments.

## Project Structure
The context management system spans several core modules:
- AI orchestration and context: ContextManager, Message, AIRequest, AIResponse, IAIClient
- Conversation persistence and sessions: ChatMessage, SessionBase
- Memory and knowledge context: Memory
- Tool integration: ToolManager

```mermaid
graph TB
CM["ContextManager<br/>orchestrates context and AI calls"]
MSG["Message<br/>role and content model"]
AIM["AIRequest<br/>request builder"]
AIR["AIResponse<br/>response model"]
IC["IAIClient<br/>AI provider interface"]
CM --> AIM
CM --> IC
AIM --> MSG
CM --> MSG
CM --> MEM["Memory<br/>context injection"]
CM --> TM["ToolManager<br/>tool definitions and execution"]
CM --> SES["SessionBase<br/>history loading"]
SES --> CM
```

**Diagram sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)
- [IAIClient.cs:19-133](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L133)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)
- [IAIClient.cs:19-133](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L133)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)

## Core Components
- ContextManager: Central orchestrator that loads conversation history, builds AI requests, executes tool loops, and manages conversation state. It enforces a sliding context window and supports scenarios like chat, group chat, tasks, timers, and memory compression.
- Message: Lightweight message model with role, content, thinking, tool call identifiers, and tool calls.
- AIRequest/AIResponse: Standardized request/response contracts for AI providers.
- ChatMessage: Rich chat message with sender, channel, read-by tracking, mentions, role, tool metadata, and token usage.
- SessionBase: Abstraction for chat sessions with deterministic IDs, message retrieval, unread detection, and read marking.
- IAIClient: Provider abstraction for AI services supporting sync/async/chat/streaming.
- Memory: Hierarchical memory system with fading lifecycle, compression summaries, and context injection for chat.
- ToolManager: Tool discovery, permission filtering, and execution with runtime validation.

**Section sources**
- [ContextManager.cs:30-98](file://src/SiliconLife.Core/AI/ContextManager.cs#L30-L98)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [AIRequest.cs:19-58](file://src/SiliconLife.Core/AI/AIRequest.cs#L19-L58)
- [AIResponse.cs:19-104](file://src/SiliconLife.Core/AI/AIResponse.cs#L19-L104)
- [ChatMessage.cs:31-154](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L154)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [IAIClient.cs:19-133](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L133)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)

## Architecture Overview
The ContextManager composes system prompts, knowledge context, memory context, and recent conversation messages into an AIRequest. It optionally injects tools based on permissions and scenario flags. Responses may contain plain text or tool calls; in the latter case, it executes tools, persists intermediate results, and yields control for continuation on the next tick.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant AIM as "AIRequest"
participant IC as "IAIClient"
participant TM as "ToolManager"
participant CS as "ChatSystem"
CM->>AIM : "BuildRequest()"
CM->>IC : "Chat(AIRequest)"
IC-->>CM : "AIResponse"
alt "Has tool calls"
CM->>TM : "ExecuteToolCalls()"
TM-->>CM : "Tool results"
CM->>CS : "Persist assistant + tool results"
CM-->>CM : "Yield time slice (continue next tick)"
else "Plain text"
CM->>CS : "Persist assistant message"
CM-->>CM : "Commit unread messages as read"
end
```

**Diagram sources**
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)
- [IAIClient.cs:54-71](file://src/SiliconLife.Core/AI/IAIClient.cs#L54-L71)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

## Detailed Component Analysis

### ContextManager: History, Windowing, and Continuation
- Sliding context window: Loads recent messages up to a fixed cap to bound token usage during long sessions while preserving older messages for memory summarization.
- Unread tracking: Tracks read/unread per being and commits reads after successful AI processing.
- Continuation detection: Detects mid-tool-call sessions by inspecting the last message’s role.
- Scenario-aware building: Builds scenario context for chat, group chat, tasks, timers, and projects.
- Streaming and fallback: Supports streaming with cancellation, fallback to non-streaming, and connection-error fallback to a global-configured client.

```mermaid
flowchart TD
Start(["LoadHistoryMessages"]) --> Cap["Load up to MaxContextMessages"]
Cap --> TrackRead["Track read message IDs"]
TrackRead --> Detect["DetectContinuationFromHistory"]
Detect --> Unread["FetchUnreadMessages"]
Unread --> Build["BuildRequest()"]
Build --> AI["IAIClient.Chat/ChatAsync/ChatStreamAsync"]
AI --> Decision{"Has tool calls?"}
Decision --> |Yes| Persist["PersistAndDeliverToolCallRound()"]
Decision --> |No| Assist["AddAssistantMessage()"]
Persist --> Commit["CommitMessagesAsRead()"]
Assist --> Commit
Commit --> End(["Done"])
```

**Diagram sources**
- [ContextManager.cs:161-179](file://src/SiliconLife.Core/AI/ContextManager.cs#L161-L179)
- [ContextManager.cs:186-193](file://src/SiliconLife.Core/AI/ContextManager.cs#L186-L193)
- [ContextManager.cs:219-254](file://src/SiliconLife.Core/AI/ContextManager.cs#L219-L254)
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)

**Section sources**
- [ContextManager.cs:42-42](file://src/SiliconLife.Core/AI/ContextManager.cs#L42-L42)
- [ContextManager.cs:161-179](file://src/SiliconLife.Core/AI/ContextManager.cs#L161-L179)
- [ContextManager.cs:186-193](file://src/SiliconLife.Core/AI/ContextManager.cs#L186-L193)
- [ContextManager.cs:219-254](file://src/SiliconLife.Core/AI/ContextManager.cs#L219-L254)
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:665-689](file://src/SiliconLife.Core/AI/ContextManager.cs#L665-L689)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)

### Message and ChatMessage: Roles, Content, and Formatting
- Message: Role, content, thinking, tool call ID, and tool calls for plain messages.
- ChatMessage: Extends message with sender, channel, read-by, mentions, role, tool metadata, token usage, and file metadata. Role is essential for context injection and tool result persistence.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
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
+string ToolCallId
+string ToolCallsJson
+string Thinking
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+FileMetadata FileMetadata
}
Message <|-- ChatMessage : "extends"
```

**Diagram sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:31-154](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L154)

**Section sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:31-154](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L154)

### Context Injection Strategies: System, Knowledge, Memory, and Conversation
- System prompts: Includes soul content, common behavior guidelines, runtime identity, scenario context, and knowledge availability.
- Knowledge context: Injects a summary of available knowledge graph statistics and navigation hints.
- Memory context: Injects hierarchical compression summaries (year → month → day → hour → minute) for recent periods.
- Conversation: Appends recent ChatMessage list built with sliding window.

```mermaid
flowchart TD
Sys["System prompts"] --> Know["Knowledge context"]
Know --> Mem["Memory context"]
Mem --> Conv["Conversation messages"]
Conv --> Req["AIRequest.Messages"]
```

**Diagram sources**
- [ContextManager.cs:362-421](file://src/SiliconLife.Core/AI/ContextManager.cs#L362-L421)
- [ContextManager.cs:525-560](file://src/SiliconLife.Core/AI/ContextManager.cs#L525-L560)
- [ContextManager.cs:562-587](file://src/SiliconLife.Core/AI/ContextManager.cs#L562-L587)
- [Memory.cs:842-902](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L842-L902)

**Section sources**
- [ContextManager.cs:362-421](file://src/SiliconLife.Core/AI/ContextManager.cs#L362-L421)
- [ContextManager.cs:525-560](file://src/SiliconLife.Core/AI/ContextManager.cs#L525-L560)
- [ContextManager.cs:562-587](file://src/SiliconLife.Core/AI/ContextManager.cs#L562-L587)
- [Memory.cs:842-902](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L842-L902)

### Tool Integration and Loop Execution
- Tool definitions: Built from ToolManager with scenario and permission filtering.
- Tool execution: Executes tool calls, serializes results, and persists tool result messages.
- Loop handling: On tool calls, persists assistant + tool results, then yields; next tick continues with full context.

```mermaid
sequenceDiagram
participant CM as "ContextManager"
participant TM as "ToolManager"
participant CS as "ChatSystem"
CM->>CM : "PersistAndDeliverToolCallRound()"
CM->>TM : "ExecuteToolCalls()"
TM-->>CM : "List<ChatMessage> tool results"
CM->>CS : "Add assistant + tool results"
CM-->>CM : "Yield time slice"
```

**Diagram sources**
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [ContextManager.cs:595-630](file://src/SiliconLife.Core/AI/ContextManager.cs#L595-L630)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### Conversation State Preservation and Truncation Policies
- State preservation: Assistant messages and tool results are persisted to ChatSystem and included in subsequent context windows.
- Truncation policy: A fixed-size sliding window ensures token budgets are respected; older messages remain in storage and are surfaced via memory compression summaries.
- Unread handling: Unread messages are tracked separately and committed as read upon successful AI processing.

```mermaid
flowchart TD
A["Unread messages"] --> B["Record unread user messages to memory"]
B --> C["Commit as read on success"]
D["Sliding window"] --> E["Load recent N messages"]
E --> F["Build request with system + memory + conversation"]
```

**Diagram sources**
- [ContextManager.cs:452-517](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L517)
- [ContextManager.cs:261-272](file://src/SiliconLife.Core/AI/ContextManager.cs#L261-L272)
- [ContextManager.cs:161-179](file://src/SiliconLife.Core/AI/ContextManager.cs#L161-L179)

**Section sources**
- [ContextManager.cs:452-517](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L517)
- [ContextManager.cs:261-272](file://src/SiliconLife.Core/AI/ContextManager.cs#L261-L272)
- [ContextManager.cs:161-179](file://src/SiliconLife.Core/AI/ContextManager.cs#L161-L179)

### Examples of Context Manipulation
- Adding a system message: Append a Message(System, content) to AIRequest.Messages.
- Injecting scenario context: Build scenario context strings and pass to BuildRequest.
- Recording unread messages to memory: Automatic via RecordUnreadMessagesToMemory before building requests.
- Executing tool calls: Use PersistAndDeliverToolCallRound to persist assistant + tool results and continue on next tick.

**Section sources**
- [AIRequest.cs:49-56](file://src/SiliconLife.Core/AI/AIRequest.cs#L49-L56)
- [ContextManager.cs:353-446](file://src/SiliconLife.Core/AI/ContextManager.cs#L353-L446)
- [ContextManager.cs:452-517](file://src/SiliconLife.Core/AI/ContextManager.cs#L452-L517)
- [ContextManager.cs:1999-2046](file://src/SiliconLife.Core/AI/ContextManager.cs#L1999-L2046)

## Dependency Analysis
ContextManager depends on:
- IAIClient for AI calls (sync, async, streaming)
- ToolManager for tool definitions and execution
- Memory for knowledge and memory context injection
- SessionBase for loading recent messages and marking read
- ChatMessage for message representation and persistence

```mermaid
graph LR
CM["ContextManager"] --> IC["IAIClient"]
CM --> TM["ToolManager"]
CM --> MEM["Memory"]
CM --> SES["SessionBase"]
CM --> MSG["ChatMessage"]
```

**Diagram sources**
- [ContextManager.cs:44-88](file://src/SiliconLife.Core/AI/ContextManager.cs#L44-L88)
- [IAIClient.cs:19-133](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L133)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [ChatMessage.cs:31-154](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L154)

**Section sources**
- [ContextManager.cs:44-88](file://src/SiliconLife.Core/AI/ContextManager.cs#L44-L88)
- [IAIClient.cs:19-133](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L133)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [Memory.cs:203-922](file://src/SiliconLife.Core/SiliconBeing/Memory.cs#L203-L922)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [ChatMessage.cs:31-154](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L154)

## Performance Considerations
- Context window sizing: The sliding window caps message count to maintain bounded token usage. Adjust the window size to balance context richness and cost.
- Streaming vs non-streaming: Prefer streaming when supported to reduce latency and enable real-time UI updates; fallback gracefully when unsupported.
- Memory compression: Hierarchical summaries reduce memory volume and injection overhead; ensure compression runs periodically to keep memory compact.
- Tool call batching: Minimize tool round trips by combining compatible operations; persist intermediate results to resume cleanly.
- Read/unread tracking: Efficiently mark reads after successful processing to avoid redundant retries and reduce context growth.
- Token usage auditing: Record prompt/completion/total tokens to monitor and optimize costs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Connection failures: ContextManager attempts fallback to global configuration and marks the being to recover on the next tick.
- Streaming not implemented: Falls back to non-streaming mode; ensure client capability is checked before invoking streaming.
- Tool permission denials: Effective permissions are merged at runtime; verify ToolActionPermissionConfig and project-level restrictions.
- Memory recording failures: Errors are logged and do not block AI processing; verify memory storage availability.

**Section sources**
- [ContextManager.cs:723-730](file://src/SiliconLife.Core/AI/ContextManager.cs#L723-L730)
- [ContextManager.cs:809-831](file://src/SiliconLife.Core/AI/ContextManager.cs#L809-L831)
- [ContextManager.cs:2115-2137](file://src/SiliconLife.Core/AI/ContextManager.cs#L2115-L2137)
- [ToolManager.cs:548-571](file://src/SiliconLife.Core/Tools/ToolManager.cs#L548-L571)
- [ContextManager.cs:513-517](file://src/SiliconLife.Core/AI/ContextManager.cs#L513-L517)

## Conclusion
The ContextManager provides a robust, extensible framework for managing AI conversation context. It balances long-term memory with short-term conversation, enforces practical context window limits, integrates tools securely, and supports streaming and fallback behaviors. By leveraging hierarchical memory summaries, permission-aware tool injection, and careful state management, it scales effectively for diverse silicon being scenarios.
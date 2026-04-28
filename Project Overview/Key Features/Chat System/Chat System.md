# Chat System

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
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
This document describes the Chat System, focusing on session management, message data structures, broadcast channels, real-time communication, persistence, and streaming. It also explains how the system integrates with silicon beings and AI response processing, including tool-call loops and streaming delivery.

## Project Structure
The Chat System spans core libraries and the default web implementation:
- Core chat abstractions and implementations live under SiliconLife.Core/Chat.
- AI orchestration and silicon being integration live under SiliconLife.Core/AI and SiliconLife.Core/SiliconBeing.
- Web UI and SSE live under SiliconLife.Default/Web and SiliconLife.Default/IM.

```mermaid
graph TB
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
CMQ["ChatMessageQueue"]
SCM["StreamCancellationManager"]
end
subgraph "AI & Beings"
CTX["ContextManager"]
AIM["IAIClient"]
MSG["Message"]
SBM["SiliconBeingManager"]
end
subgraph "Web/UI"
CC["ChatController"]
SSE["SSEHandler"]
WUI["WebUIProvider"]
end
CS --> SCS
CS --> GCS
CS --> BC
SCS --> CM
GCS --> CM
BC --> CM
CTX --> CS
CTX --> AIM
CTX --> MSG
SBM --> CTX
CC --> CS
CC --> SSE
SSE --> WUI
WUI --> CTX
CMQ --> CS
SCM --> CTX
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [IAIClient.cs:38-69](file://src/SiliconLife.Core/AI/IAIClient.cs#L38-L69)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Core Components
- ChatSystem: Central coordinator for sessions, persistence, pending messages, and broadcast channels.
- SessionBase and derived sessions: SingleChatSession, GroupChatSession, BroadcastChannel define session semantics and persistence.
- ChatMessage: Rich message model with roles, tool-calls, thinking, tokens, and file metadata.
- ChatMessageQueue: Per-channel queue ensuring serialized AI processing with limits.
- StreamCancellationManager: Manages cancellation tokens for active AI streams.
- ContextManager: Orchestrates AI thinking, tool-call loops, memory, and streaming delivery.
- Web integration: ChatController, SSEHandler, WebUIProvider enable real-time UI updates.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)

## Architecture Overview
The system separates concerns:
- Persistence: Sessions write/read ChatMessage to ITimeStorage via time-indexed keys.
- Routing: ChatSystem routes messages to sessions and aggregates pending items.
- AI orchestration: ContextManager builds context, calls IAIClient, handles tool-calls, and persists assistant replies.
- Real-time: SSEHandler pushes events to clients; WebUIProvider buffers streaming chunks; ChatController exposes APIs and stops streams.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant CC as "ChatController"
participant CS as "ChatSystem"
participant SES as "SessionBase"
participant CTX as "ContextManager"
participant AIM as "IAIClient"
participant SSE as "SSEHandler"
participant WUI as "WebUIProvider"
UI->>CC : "POST /api/chat/send {channelId, content}"
CC->>WUI : "HandleChatMessage(userId, channelId, content)"
WUI->>CS : "AddMessage(ChatMessage)"
CS->>SES : "AddMessage(ChatMessage)"
Note over CS,SES : "Persist to ITimeStorage"
par "AI Thinking"
CTX->>CS : "GetPendingMessages(beingId)"
CTX->>AIM : "Chat/ChatAsync/ChatStreamAsync"
AIM-->>CTX : "AIResponse or stream chunks"
CTX->>CS : "AddMessage(assistant message)"
CS->>SES : "AddMessage(ChatMessage)"
and "Real-time Delivery"
CTX->>WUI : "DeliverStreamChunk(...)"
WUI->>SSE : "Push SSE events"
SSE-->>UI : "Server-sent events"
end
```

**Diagram sources**
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [ContextManager.cs:564-584](file://src/SiliconLife.Core/AI/ContextManager.cs#L564-L584)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)

## Detailed Component Analysis

### Session Management: SessionBase and Derived Sessions
- Deterministic session IDs: SessionBase computes a stable GUID from sorted member GUIDs.
- SingleChatSession: Two-member deterministic pairing; stores messages under a time-indexed key.
- GroupChatSession: Multi-member; stores messages under a group-scoped key.
- BroadcastChannel: Fixed channel GUID; maintains subscriptions and pending messages since subscription time.

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
-ComputeDeterministicId(members) Guid
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class GroupChatSession {
+Guid[] Members
+AddMember(memberId)
+RemoveMember(memberId)
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class BroadcastChannel {
+Guid Id
+string Name
+Guid[] Members
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

### ChatMessage Data Structure
- Fields include identifiers, content, timestamp, type, read receipts, role, tool-call linkage, thinking, and token usage.
- Supports file attachments via FileMetadata.

```mermaid
classDiagram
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
}
```

**Diagram sources**
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

**Section sources**
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

### Broadcast Channel System
- Fixed channel GUIDs decoupled from membership.
- Subscriptions tracked per being; pending messages are messages posted after subscription time and not yet read.

```mermaid
flowchart TD
Start(["Subscribe being"]) --> AddSub["Add subscription time"]
AddSub --> Pending["Load all messages"]
Pending --> Filter["Filter messages >= subscription time<br/>and unread by being"]
Filter --> Return(["Return pending list"])
```

**Diagram sources**
- [BroadcastChannel.cs:66-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L66-L147)

**Section sources**
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

### Real-time Communication Patterns
- SSEHandler maintains persistent connections and broadcasts events to users or channels.
- WebUIProvider buffers streaming chunks and forwards them to SSE.
- ChatController exposes endpoints for streaming, history, and stopping streams.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant CC as "ChatController"
participant SSE as "SSEHandler"
participant WUI as "WebUIProvider"
participant CTX as "ContextManager"
Client->>CC : "GET /api/chat/stream?channelId=..."
CC->>SSE : "HandleSSE(context, userId, channelId)"
SSE-->>Client : "Establish SSE connection"
CTX->>WUI : "DeliverStreamChunk(...)"
WUI->>SSE : "SendEvent(...)"
SSE-->>Client : "SSE events (text/thinking/tool-calls)"
Client->>CC : "POST /api/chat/stop {channelId}"
CC->>CTX : "CancelStream(channelId)"
CTX-->>Client : "StreamStopped event via SSE"
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)

**Section sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)

### Message Persistence Mechanisms
- Sessions write ChatMessage to ITimeStorage keyed by session ID and time granularity.
- Queries traverse yearly ranges to reconstruct ordered message lists.
- Read receipts are updated in-place to mark messages as read.

```mermaid
flowchart TD
AddMsg["AddMessage(message)"] --> Write["Write to ITimeStorage<br/>key: sessions/<type>/<id>"]
GetMsgs["GetMessages(limit)"] --> Scan["Scan yearly ranges"]
Scan --> Sort["Sort by timestamp"]
Sort --> Slice["Take latest limit"]
MarkRead["MarkMessageAsRead(messageId, readerId)"] --> Query["Query by year ranges"]
Query --> Update["Update ReadBy and Write back"]
```

**Diagram sources**
- [SingleChatSession.cs:54-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L94)
- [GroupChatSession.cs:75-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L112)
- [BroadcastChannel.cs:107-172](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L107-L172)

**Section sources**
- [SingleChatSession.cs:54-184](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L184)
- [GroupChatSession.cs:75-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L202)
- [BroadcastChannel.cs:107-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L107-L217)

### Streaming Response Capabilities
- ContextManager supports streaming via IAIClient.ChatStreamAsync.
- StreamChunk carries partial content, thinking, and final token stats.
- StreamCancellationManager allows external cancellation per channel.

```mermaid
sequenceDiagram
participant CTX as "ContextManager"
participant AIM as "IAIClient"
participant WUI as "WebUIProvider"
participant SSE as "SSEHandler"
CTX->>AIM : "ChatStreamAsync(request, token)"
loop "Receive chunks"
AIM-->>CTX : "AIResponse chunk"
CTX->>WUI : "DeliverStreamChunk(Continue)"
WUI->>SSE : "SendEvent('message', payload)"
SSE-->>Client : "Incremental update"
end
AIM-->>CTX : "Final chunk (IsStreamFinal)"
CTX->>WUI : "DeliverStreamChunk(End)"
CTX->>CS : "AddMessage(assistant)"
```

**Diagram sources**
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [IAIClient.cs:53-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L53-L61)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)

**Section sources**
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [IAIClient.cs:53-61](file://src/SiliconLife.Core/AI/IAIClient.cs#L53-L61)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

### Practical Examples

- Chat initialization and session lifecycle
  - Create or reuse a single chat session for a user-being pair.
  - Create a group chat session with multiple members.
  - Retrieve recent messages and pending messages for a being.
  - Mark messages as read across sessions.

  Example paths:
  - [ChatSystem.GetOrCreateSession:73-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L98)
  - [ChatSystem.CreateGroupSession:117-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L117-L126)
  - [ChatSystem.GetMessages:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)
  - [ChatSystem.GetPendingMessages:162-176](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L176)
  - [ChatSystem.MarkMessageAsRead:182-192](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L192)

- Message handling
  - Add a message to a channel; optionally attach file metadata.
  - Retrieve history and render per-client display names.

  Example paths:
  - [ChatSystem.AddMessage (overload):51-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L51-L56)
  - [ChatController.GetHistory:296-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L296-L343)

- Real-time streaming and cancellation
  - Start SSE for a channel.
  - Stop an in-progress stream via ChatController and StreamCancellationManager.

  Example paths:
  - [ChatController.HandleSSE:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
  - [ChatController.StopThinking:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-428)
  - [StreamCancellationManager.CancelStream:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [ChatSystem.cs:62-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L206)
- [ChatController.cs:188-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L343)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

### Relationship with Silicon Beings and AI Response Processing
- SiliconBeingManager orchestrates beings’ ticks and timeouts.
- ContextManager builds context from session history and pending messages, invokes IAIClient, executes tool-calls, and persists assistant messages.
- Messages carry roles and tool-call metadata to support tool-call loops and memory recording.

```mermaid
sequenceDiagram
participant SBM as "SiliconBeingManager"
participant BEING as "SiliconBeingBase"
participant CTX as "ContextManager"
participant CS as "ChatSystem"
participant AIM as "IAIClient"
SBM->>BEING : "Tick(deltaTime)"
BEING->>CTX : "ThinkOnChat()/ThinkOnChatStreamAsync()"
CTX->>CS : "GetPendingMessages(beingId)"
CTX->>AIM : "Chat/ChatAsync/ChatStreamAsync"
AIM-->>CTX : "AIResponse or stream chunks"
CTX->>CS : "AddMessage(assistant)"
CTX->>CS : "CommitMessagesAsRead()"
```

**Diagram sources**
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [ContextManager.cs:760-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L760-L800)
- [ContextManager.cs:228-239](file://src/SiliconLife.Core/AI/ContextManager.cs#L228-L239)
- [IAIClient.cs:38-69](file://src/SiliconLife.Core/AI/IAIClient.cs#L38-L69)

**Section sources**
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and maintains dictionaries of sessions and broadcast channels.
- Sessions depend on ITimeStorage and implement uniform message APIs.
- ContextManager depends on IAIClient, ChatSystem, and silicon being services.
- Web stack depends on SSEHandler and WebUIProvider for real-time delivery.

```mermaid
graph LR
CS["ChatSystem"] --> SCS["SingleChatSession"]
CS --> GCS["GroupChatSession"]
CS --> BC["BroadcastChannel"]
SCS --> TS["ITimeStorage"]
GCS --> TS
BC --> TS
CTX["ContextManager"] --> CS
CTX --> AIM["IAIClient"]
CC["ChatController"] --> CS
CC --> SSE["SSEHandler"]
SSE --> WUI["WebUIProvider"]
WUI --> CTX
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:25-41](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L25-L41)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ContextManager.cs:29-800](file://src/SiliconLife.Core/AI/ContextManager.cs#L29-L800)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Performance Considerations
- Time-indexed queries scan yearly ranges; limit retrieval with a reasonable limit and sliding window to bound CPU/memory.
- BroadcastChannel loads all messages from the channel’s inception; consider pruning or summarization for very long-lived channels.
- ChatMessageQueue enforces a maximum queue size per channel to prevent unbounded backlog.
- SSE heartbeat and per-client dispatch are lightweight; monitor client counts and connection health.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No pending messages for a being
  - Ensure sessions exist for the user-being pair and that messages are not already read.
  - Verify ReadBy lists and session membership.

  Paths:
  - [ChatSystem.GetSessionsForUser:212-225](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L212-L225)
  - [SessionBase.GetPendingMessages:86-92](file://src/SiliconLife.Core/Chat/SessionBase.cs#L86-L92)

- Stream not stopping
  - Confirm StreamCancellationManager.HasActiveStream and that CancelStream returns true.
  - Ensure SSE handler sends “StreamStopped” event to the client.

  Paths:
  - [ChatController.StopThinking:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-428)
  - [StreamCancellationManager.CancelStream:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)
  - [SSEHandler.SendToChannelAsync:141-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L141-L160)

- History appears empty
  - Check session existence and message persistence keys.
  - Validate limit and time-range queries.

  Paths:
  - [SingleChatSession.GetMessages:66-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L66-L94)
  - [GroupChatSession.GetMessages:87-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L87-L112)

**Section sources**
- [ChatSystem.cs:212-225](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L212-L225)
- [SessionBase.cs:86-92](file://src/SiliconLife.Core/Chat/SessionBase.cs#L86-L92)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)
- [SSEHandler.cs:141-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L141-L160)
- [SingleChatSession.cs:66-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L66-L94)
- [GroupChatSession.cs:87-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L87-L112)

## Conclusion
The Chat System provides robust session management, durable persistence, and real-time streaming. It integrates tightly with silicon beings and AI orchestration, supporting tool-call loops, memory recording, and scalable broadcast channels. The architecture balances simplicity and extensibility, enabling practical chat applications with strong reliability guarantees.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Surface Summary
- Chat endpoints
  - GET /api/chat/stream: Establish SSE for a channel.
  - GET /api/chat/conversations: List conversations for the user.
  - GET /api/chat/messages: Get recent messages for a being.
  - GET /api/chat/history: Get paginated history for a session.
  - POST /api/chat/send: Submit a message to a channel.
  - POST /api/chat/stop: Cancel an active stream for a channel.
  - POST /api/chat/upload: Upload a file (local path or multipart).

- ChatMessage fields
  - Id, SenderId, ChannelId, Content, Timestamp, Type, ReadBy, Role, ToolCallId, ToolCallsJson, Thinking, PromptTokens, CompletionTokens, TotalTokens, FileMetadata.

- Streaming and cancellation
  - StreamChunk carries incremental content and final token stats.
  - StreamCancellationManager provides per-channel cancellation tokens.

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:210-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L343)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ContextManager.cs:631-753](file://src/SiliconLife.Core/AI/ContextManager.cs#L631-L753)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
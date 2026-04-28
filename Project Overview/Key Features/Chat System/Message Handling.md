# Message Handling

<cite>
**Referenced Files in This Document**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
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
This document describes the message handling system used by the SiliconLifeCollective platform. It covers the ChatMessage data model, message queues for pending processing, session-based persistence, metadata handling, and real-time delivery via Server-Sent Events (SSE). It also documents message roles for AI contexts, streaming cancellation, and practical patterns for creating, serializing, deserializing, and retrieving messages.

## Project Structure
The message handling system spans core chat abstractions and web real-time delivery:

- Core chat models and sessions: ChatMessage, ChatMessageQueue, SessionBase, SingleChatSession, GroupChatSession, BroadcastChannel, FileMetadata
- AI message roles and context: Message (role/type) used in AI conversation context
- Streaming and cancellation: StreamCancellationManager
- Real-time delivery: SSEHandler and WebUIProvider integrate with the frontend ChatView

```mermaid
graph TB
subgraph "Core Chat"
CM["ChatMessage"]
Q["ChatMessageQueue"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
FM["FileMetadata"]
SYS["ChatSystem"]
end
subgraph "AI"
AIM["Message (roles)"]
end
subgraph "Streaming"
SCM["StreamCancellationManager"]
SSE["SSEHandler"]
WUI["WebUIProvider"]
CV["ChatView (frontend)"]
end
SYS --> SCS
SYS --> GCS
SYS --> BC
SCS --> CM
GCS --> CM
BC --> CM
CM --> FM
AIM -. "context roles" .-> CM
SCM --> Q
SSE --> WUI
WUI --> CV
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

**Section sources**
- [ChatMessage.cs:1-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L147)
- [ChatMessageQueue.cs:1-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L1-L182)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [SessionBase.cs:1-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L108)
- [SingleChatSession.cs:1-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L1-L186)
- [GroupChatSession.cs:1-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L204)
- [BroadcastChannel.cs:1-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L219)
- [FileMetadata.cs:1-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L1-L54)
- [Message.cs:1-118](file://src/SiliconLife.Core/AI/Message.cs#L1-L118)
- [StreamCancellationManager.cs:1-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L1-L119)
- [SSEHandler.cs:1-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L1-L326)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

## Core Components
- ChatMessage: Rich message model with sender, channel, content, timestamp, type, read tracking, AI context fields (role, tooling, tokens), and optional file metadata.
- ChatMessageQueue: Per-channel queue enforcing serialized AI processing, queue limits, and position tracking.
- Sessions: SingleChatSession, GroupChatSession, BroadcastChannel persist and retrieve messages via time-indexed storage, compute deterministic IDs, and manage pending/read states.
- ChatSystem: Central coordinator for sessions, pending messages, broadcasts, and metrics.
- FileMetadata: Metadata for file-type messages.
- Message (AI): Enumerates roles (system, user, assistant, tool) used to build AI conversation context.
- StreamCancellationManager: Manages cancellation tokens per channel for active AI streams.
- SSEHandler and WebUIProvider: Real-time delivery of history, messages, streaming chunks, and queue status to the browser.

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)

## Architecture Overview
The system separates concerns across data modeling, persistence, processing orchestration, and real-time delivery:

- Data Model: ChatMessage encapsulates sender, content, timestamps, type, roles, tooling, and tokens.
- Persistence: Sessions write/read messages to time-indexed storage keyed by session/channel identifiers.
- Processing: ChatMessageQueue serializes per-channel AI processing and tracks queue positions.
- Orchestration: ChatSystem coordinates sessions, pending messages, broadcasts, and metrics.
- Streaming: StreamCancellationManager ties cancellation to channels; SSEHandler/WebUIProvider deliver events to the frontend.

```mermaid
sequenceDiagram
participant FE as "Frontend (ChatView)"
participant SSE as "SSEHandler"
participant Prov as "WebUIProvider"
participant Sys as "ChatSystem"
participant Sess as "SessionBase"
participant Store as "ITimeStorage"
FE->>SSE : "Connect /api/chat/stream?channelId=..."
SSE-->>FE : "connected"
FE->>Prov : "Send message"
Prov->>Sys : "AddMessage(...)"
Sys->>Sess : "AddMessage(ChatMessage)"
Sess->>Store : "Write(timestamp, message)"
Sess-->>Sys : "ack"
Sys-->>Prov : "ack"
Prov-->>FE : "history/message/streaming events"
```

**Diagram sources**
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [SingleChatSession.cs:54-63](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L63)
- [GroupChatSession.cs:75-84](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L84)
- [BroadcastChannel.cs:107-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L107-L116)

## Detailed Component Analysis

### ChatMessage Data Model
- Identity and context: Id, SenderId, ChannelId, Timestamp, Role, Content.
- Types and presentation: MessageType supports text, image, file, and system notifications.
- Read tracking: ReadBy maintains participant IDs who have read the message.
- AI context: Thinking, ToolCallId, ToolCallsJson, and token counts for prompts/completions/totals.
- Attachments: FileMetadata for file-type messages.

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
class FileMetadata {
+string FilePath
+string FileName
+long FileSize
+string MimeType
+bool IsLocalPath
+DateTime UploadedAt
}
ChatMessage --> FileMetadata : "optional"
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

### ChatMessageQueue: Pending Message Tracking and Processing
- Per-channel queue: Uses a concurrent dictionary of queues and processing flags.
- Serialization: Prevents concurrent AI processing; only one message per channel is processed at a time.
- Limits: Enforces a maximum queue size and drops oldest items when exceeded.
- Position tracking: Reports queue position; zero indicates immediate processing.
- Lifecycle: Enqueue, TryDequeue, MarkComplete, IsProcessing, ClearQueue.

```mermaid
flowchart TD
Start(["Enqueue(channelId, message)"]) --> CheckQ["Lookup queue for channelId"]
CheckQ --> Limit{"Queue size >= max?"}
Limit --> |Yes| Drop["Dequeue oldest item"]
Limit --> |No| SkipDrop["Skip drop"]
Drop --> AddQ["Enqueue(QueuedMessage)"]
SkipDrop --> AddQ
AddQ --> PosCalc["Compute position<br/>0 if processing else queue.Count"]
PosCalc --> Done(["Return position"])
```

**Diagram sources**
- [ChatMessageQueue.cs:53-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L83)

**Section sources**
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)

### Sessions: Persistence, Retrieval, and Pending Messages
- Deterministic IDs: SessionBase computes a stable session ID from member GUIDs.
- SingleChatSession: Persists per-user conversations; loads recent messages and pending unread items.
- GroupChatSession: Persists group conversations; similar retrieval semantics.
- BroadcastChannel: Fixed channel ID; pending messages are those posted after subscription time and not yet read.

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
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
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId)
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)

### ChatSystem: Central Coordination
- Adds messages to sessions, retrieves recent messages, and exposes pending messages across sessions.
- Manages single/group sessions and broadcast channels.
- Provides metrics and counts for operational insights.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Sys as "ChatSystem"
participant Sess as "SessionBase"
Caller->>Sys : "GetOrCreateSession(p1,p2)"
Sys-->>Caller : "SessionBase"
Caller->>Sys : "AddMessage(senderId, channelId, content, thinking?)"
Sys->>Sess : "AddMessage(ChatMessage)"
Sess-->>Sys : "ack"
Caller->>Sys : "GetPendingMessages(beingId)"
Sys->>Sess : "GetPendingMessages(beingId)"
Sess-->>Sys : "List<ChatMessage>"
Sys-->>Caller : "List<ChatMessage>"
```

**Diagram sources**
- [ChatSystem.cs:34-176](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L176)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)

### AI Roles and Message Context
- MessageRole defines system, user, assistant, and tool roles used to construct AI conversation context.
- ChatMessage includes fields to carry AI-specific metadata (thinking, tool calls, tokens) for persistence and downstream processing.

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
+MessageRole Role
+string Thinking
+string ToolCallId
+string ToolCallsJson
+int PromptTokens
+int CompletionTokens
+int TotalTokens
}
Message <.. ChatMessage : "context fields"
```

**Diagram sources**
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessage.cs:72-103](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L72-L103)

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:72-103](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L72-L103)

### Streaming and Real-Time Delivery
- StreamCancellationManager: Registers and cancels cancellation tokens per channel; ensures stale tokens are replaced.
- SSEHandler: Maintains SSE connections, sends heartbeat, and pushes events to users/channels.
- WebUIProvider: Bridges backend events (history, messages, streaming, file, stopped) to SSE.
- Frontend ChatView: Establishes EventSource connections and listens for history, message, streaming, queue_status, and file events.

```mermaid
sequenceDiagram
participant FE as "Frontend (ChatView)"
participant SSE as "SSEHandler"
participant Prov as "WebUIProvider"
participant SCM as "StreamCancellationManager"
FE->>SSE : "new EventSource(/api/chat/stream?channelId=...)"
SSE-->>FE : "connected"
Prov->>SCM : "CreateToken(channelId)"
Prov-->>FE : "history"
Prov-->>FE : "message"
Prov-->>FE : "streaming"
Prov-->>FE : "queue_status"
Prov-->>FE : "file"
Prov-->>FE : "stopped"
FE->>Prov : "cancel stream"
Prov->>SCM : "CancelStream(channelId)"
SCM-->>Prov : "cancelled"
Prov-->>FE : "stopped"
```

**Diagram sources**
- [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

## Dependency Analysis
- Cohesion: ChatMessage, FileMetadata, and Message form a cohesive data model for messaging and AI context.
- Coupling: Sessions depend on ITimeStorage for persistence; ChatSystem orchestrates sessions and broadcasts; SSEHandler/WebUIProvider depend on ChatSystem for data and on StreamCancellationManager for cancellation.
- Concurrency: ChatMessageQueue uses locks and concurrent dictionaries to coordinate per-channel processing safely.

```mermaid
graph LR
CM["ChatMessage"] --> FM["FileMetadata"]
AIM["Message (roles)"] --> CM
Q["ChatMessageQueue"] --> CM
Q --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
SB --> BC["BroadcastChannel"]
SCS --> ST["ITimeStorage"]
GCS --> ST
BC --> ST
SYS["ChatSystem"] --> SCS
SYS --> GCS
SYS --> BC
SCM["StreamCancellationManager"] --> Q
SSE["SSEHandler"] --> WUI["WebUIProvider"]
WUI --> CV["ChatView"]
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [ChatView.cs:1132-2260](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L2260)

## Performance Considerations
- Queue limits: ChatMessageQueue caps per-channel queue length to prevent memory pressure.
- Time-indexed storage: Sessions load messages by year ranges to avoid scanning all history; retrieval sorts and slices to the requested limit.
- Deterministic IDs: SessionBase avoids recomputation overhead by hashing member GUIDs once.
- SSE batching: SSEHandler flushes per-event; minimize high-frequency events to reduce overhead.
- Token cancellation: StreamCancellationManager replaces stale tokens to avoid leaks and redundant work.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing in history:
  - Verify session existence and channel ID mapping via ChatSystem.GetSessionByChannelId.
  - Confirm ITimeStorage keys match session IDs and timestamps.
- Duplicate or missing read markers:
  - Ensure MarkMessageAsRead and MarkMessagesAsRead are invoked consistently across sessions.
- Excessive queue backlog:
  - Monitor queue positions via ChatMessageQueue.GetQueuePosition and adjust processing capacity.
- Streams not cancelling:
  - Use StreamCancellationManager.CreateToken and CancelStream for the correct channel; confirm HasActiveStream before cancellation.
- SSE disconnects:
  - Check heartbeat and client removal logic; ensure clients are not closed unexpectedly.

**Section sources**
- [ChatSystem.cs:106-138](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L138)
- [SingleChatSession.cs:130-156](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L130-L156)
- [GroupChatSession.cs:148-174](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L148-L174)
- [BroadcastChannel.cs:149-172](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L149-L172)
- [ChatMessageQueue.cs:158-166](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L158-L166)
- [StreamCancellationManager.cs:99-102](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L99-L102)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

## Conclusion
The message handling system combines a robust data model (ChatMessage), reliable persistence (time-indexed sessions), serialized processing (ChatMessageQueue), and real-time delivery (SSE) to support scalable chat experiences. AI context fields enable rich conversation tracking, while cancellation and queue management keep processing predictable and responsive.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Message Creation Patterns
- Basic text message: Construct ChatMessage with sender, channel, and content; set Type to Text.
- AI-assisted with tooling: Set Role to Assistant, populate ToolCallsJson and Thinking; optionally set token fields.
- File attachment: Set Type to File and attach FileMetadata with path, name, size, MIME type.
- Broadcast: Use ChatSystem.GetOrCreateBroadcastChannel and send MessageType.SystemNotification.

**Section sources**
- [ChatMessage.cs:126-145](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L126-L145)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)

### Serialization and Deserialization
- Persistence: Sessions write ChatMessage to ITimeStorage keyed by session/channel and timestamp; retrieval queries by year ranges and sorts by timestamp.
- Frontend events: SSEHandler serializes ChatMessage fields (including AI context) for history and streaming events.

**Section sources**
- [SingleChatSession.cs:76-93](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L76-L93)
- [GroupChatSession.cs:86-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L86-L112)
- [BroadcastChannel.cs:118-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L118-L147)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)

### Retrieval Patterns
- Recent messages: Call GetMessages(limit) on the appropriate session; defaults to recent items.
- Pending messages: Use ChatSystem.GetPendingMessages or session-specific GetPendingMessages(participantId).
- Metrics: Use GetMessageMetrics to aggregate counts by minute across sessions.

**Section sources**
- [ChatSystem.cs:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)
- [ChatSystem.cs:162-176](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L176)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)

### Real-Time Delivery and Streaming
- Connect SSE: Frontend establishes EventSource with channelId query parameter.
- Events: history, message, streaming, queue_status, file, stopped.
- Cancellation: CreateToken(channelId) on server; CancelStream(channelId) to stop AI thinking.

**Section sources**
- [ChatView.cs:1152-1163](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1152-L1163)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:319-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L353)
- [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)
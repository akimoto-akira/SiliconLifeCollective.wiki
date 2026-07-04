# Real-time Communication

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the real-time communication features implemented in the project, focusing on Server-Sent Events (SSE), connection management, message broadcasting, and persistence. It covers how clients connect to receive live updates, how messages are persisted and delivered, and how broadcast channels provide system-wide notifications. Concrete examples include real-time chat updates, live notifications, and streaming data delivery patterns. The document also addresses scaling considerations, memory management, and fallback strategies for browsers that do not support SSE.

## Project Structure
Real-time communication spans the web layer and core chat subsystem:
- Web layer exposes an SSE endpoint and routes requests to a handler that manages long-lived connections.
- Core chat subsystem provides session abstractions, message persistence via time-indexed storage, and broadcast channels with subscription semantics.

```mermaid
graph TB
Client["Browser Client"] --> API["HTTP Server<br/>ChatController"]
API --> Router["Router<br/>(ServiceLocator)"]
Router --> SSEH["SSEHandler<br/>connection manager"]
SSEH --> ChatSys["ChatSystem<br/>session registry"]
ChatSys --> Single["SingleChatSession"]
ChatSys --> Group["GroupChatSession"]
ChatSys --> Broadcast["BroadcastChannel"]
Single --> Storage["ITimeStorage"]
Group --> Storage
Broadcast --> Storage
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [SingleChatSession.cs:19-56](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L56)
- [GroupChatSession.cs:34-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L73)
- [BroadcastChannel.cs:22-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L58)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)

## Core Components
- SSEHandler: Manages SSE connections, heartbeat, and event dispatching to users, channels, or all clients.
- ChatController: Exposes HTTP endpoints including /api/chat/stream for SSE and APIs for sending/retrieving messages.
- ChatSystem: Central registry for sessions and broadcast channels; coordinates persistence and pending message retrieval.
- SessionBase and implementations: SingleChatSession, GroupChatSession, BroadcastChannel define message persistence and read tracking.
- ChatMessage: Message model with metadata such as mentions, tool calls, tokens, and file attachments.
- ChatMessageQueue: Per-channel queue to serialize AI processing and prevent concurrent handling per channel.

Key responsibilities:
- Connection lifecycle: establish, monitor, and clean up SSE connections.
- Event routing: send events to specific users, channels, or all connected clients.
- Persistence: store messages using ITimeStorage keyed by time slices.
- Broadcasting: fixed-ID channels with dynamic subscriptions and pending message semantics.

**Section sources**
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-56](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L56)
- [GroupChatSession.cs:34-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L73)
- [BroadcastChannel.cs:22-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L58)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ChatMessageQueue.cs:24-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L83)

## Architecture Overview
The SSE flow connects the browser to the server over a persistent HTTP stream. Messages are persisted through the chat system and can be pushed to subscribers via SSE. Broadcast channels enable system-wide announcements with subscription-based delivery.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Controller as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Chat as "ChatSystem"
participant Store as "ITimeStorage"
Browser->>Controller : GET /api/chat/stream?channelId=...
Controller->>Router : HandleSSE(Context, userId, channelId)
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Browser : text/event-stream + initial " : connected"
Note over SSE,Browser : Heartbeat every 15s
Browser->>Controller : POST /api/chat/send {channelId, content}
Controller->>Chat : AddMessage(ChatMessage)
Chat->>Store : Write(time-keyed)
Chat-->>Controller : success
Controller-->>Browser : JSON {success : true}
SSE->>SSE : SendToUserAsync/SendToChannelAsync/SendToAllAsync
SSE-->>Browser : event : ... \n data : {...}
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [SingleChatSession.cs:59-67](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L67)
- [GroupChatSession.cs:107-115](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L115)
- [BroadcastChannel.cs:105-113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L113)

## Detailed Component Analysis

### SSEHandler: Connection Management and Broadcasting
Responsibilities:
- Accept SSE connections and maintain them until client disconnects.
- Periodically send heartbeats to detect dead connections.
- Provide methods to send events to a user, a channel, or all clients.
- Offer history replay for a client with enriched sender names and member lists.

Implementation highlights:
- Thread-safe client list with lock-protected add/remove operations.
- Timer-driven heartbeat loop sends timestamped events and removes failed clients.
- Event serialization uses camelCase naming policy for consistent payloads.
- History payload includes message fields and optional session members for UI rendering.

```mermaid
classDiagram
class SSEHandler {
- SSEClient[] _clients
- object _lock
- Timer _heartbeatTimer
+ OnConnected(event)
+ OnDisconnected(event)
+ HandleSSERequest(context, userId, channelId)
+ SendToUserAsync(userId, eventType, data)
+ SendToChannelAsync(channelId, eventType, data)
+ SendToAllAsync(eventType, data)
+ SendHistoryAsync(client, messages, requestUserId, sessionMembers)
+ Dispose()
}
class SSEClient {
+ Guid UserId
+ Guid? ChannelId
+ HttpListenerResponse Response
+ bool IsClosed
+ SendEvent(eventType, data)
+ SendEventAsync(eventType, data)
+ Close()
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)

**Section sources**
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [SSEHandler.cs:111-119](file://src/SiliconLife.App/Web/SSEHandler.cs#L111-L119)
- [SSEHandler.cs:243-267](file://src/SiliconLife.App/Web/SSEHandler.cs#L243-L267)

### ChatController: SSE Endpoint and Messaging APIs
Responsibilities:
- Serve the chat UI and expose REST-like endpoints for conversations, messages, history, sending, stopping AI thinking, and file uploads.
- Route SSE requests to the router which delegates to SSEHandler.

Key flows:
- SSE endpoint: parses optional channelId and invokes router.HandleSSE.
- Send message: constructs ChatMessage, persists via ChatSystem, returns success.
- Stop thinking: integrates with StreamCancellationManager to cancel active streams.

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant CC as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
FE->>CC : GET /api/chat/stream?channelId=...
CC->>Router : HandleSSE(Context, userId, channelId)
Router->>SSE : HandleSSERequest(...)
SSE-->>FE : text/event-stream
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)
- [ChatController.cs:434-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L434-L474)

### ChatSystem: Session Registry and Broadcast Channels
Responsibilities:
- Manage single and group chat sessions, load existing group sessions from storage at startup.
- Provide accessors for sessions by ID or channel ID.
- Aggregate pending messages across sessions for a given being.
- Manage broadcast channels with fixed IDs, enabling system-wide announcements.

Highlights:
- Deterministic session IDs for single chats based on participants.
- Fixed session IDs for groups to ensure stability when membership changes.
- BroadcastChannel supports Subscribe/Unsubscribe and tracks subscription timestamps to compute pending messages.

```mermaid
flowchart TD
Start(["AddMessage(senderId, channelId, content)"]) --> Resolve["Resolve session by channelId"]
Resolve --> Exists{"Session exists?"}
Exists -- "No" --> Create["Create new session (single/group)"]
Exists -- "Yes" --> Persist["Persist message via ITimeStorage"]
Create --> Persist
Persist --> End(["Done"])
```

**Diagram sources**
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [ChatSystem.cs:76-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L76-L101)
- [SingleChatSession.cs:59-67](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L67)
- [GroupChatSession.cs:107-115](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L115)

**Section sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [ChatSystem.cs:393-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L431)
- [BroadcastChannel.cs:67-91](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L67-L91)

### BroadcastChannel: Subscription-Based Notifications
Responsibilities:
- Maintain subscribers and their subscription times.
- Persist messages with time-indexed storage.
- Compute pending messages only after subscription time and excluding self-sends and already-read messages.
- Support marking messages as read individually or in bulk.

```mermaid
classDiagram
class BroadcastChannel {
+ Guid Id
+ string Name
+ Guid[] Members
+ Subscribe(beingId)
+ Unsubscribe(beingId)
+ GetSubscriptionTime(beingId) DateTime?
+ AddMessage(message)
+ GetMessages(limit) ChatMessage[]
+ GetPendingMessages(participantId) ChatMessage[]
+ MarkMessageAsRead(messageId, readerId)
+ MarkMessagesAsRead(messageIds, readerId)
}
class SessionBase {
<<abstract>>
+ Guid Id
+ SessionType Type
+ string Name
+ Guid[] Members
+ AddMessage(message)
+ GetMessages(limit) ChatMessage[]
+ GetPendingMessages(participantId) ChatMessage[]
+ MarkMessageAsRead(messageId, readerId)
+ MarkMessagesAsRead(messageIds, readerId)
}
BroadcastChannel --|> SessionBase
```

**Diagram sources**
- [BroadcastChannel.cs:22-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L58)
- [BroadcastChannel.cs:67-91](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L67-L91)
- [BroadcastChannel.cs:105-113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L113)
- [BroadcastChannel.cs:136-150](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L150)
- [BroadcastChannel.cs:153-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L153-L191)
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)

**Section sources**
- [BroadcastChannel.cs:195-204](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L195-L204)

### ChatMessage: Payload Model
Responsibilities:
- Represent chat messages with rich metadata: type, mentions, roles, tool calls, token usage, images/audio, and file attachments.
- Provide constructors for common creation patterns.

Usage scenarios:
- Text messages with mentions parsed for group chats.
- System notifications for broadcasts.
- Tool-related assistant messages with serialized tool call details.

**Section sources**
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)

### ChatMessageQueue: Per-Channel Processing Serialization
Responsibilities:
- Enforce one-at-a-time processing per channel to serialize AI work.
- Track queue position and length, mark processing complete, and clear queues.

Operational notes:
- Max queue size per channel prevents unbounded growth.
- TryDequeue fails if a channel is currently processing.
- MarkComplete must be invoked after processing completes.

```mermaid
flowchart TD
Enq["Enqueue(channelId, message)"] --> CheckFull{"Queue full?"}
CheckFull -- "Yes" --> DropOldest["Drop oldest message"]
CheckFull -- "No" --> Push["Push QueuedMessage"]
Push --> Pos["Compute position (0 if processing)"]
Pos --> DoneEnq(["Return position"])
Deq["TryDequeue(channelId)"] --> ProcFlag{"IsProcessing?"}
ProcFlag -- "Yes" --> FailDeq(["Return false"])
ProcFlag -- "No" --> HasMsg{"Has queued message?"}
HasMsg -- "No" --> FailDeq
HasMsg -- "Yes" --> Pop["Dequeue and set IsProcessing=true"]
Pop --> DoneDeq(["Return true"])
Complete["MarkComplete(channelId)"] --> ClearFlag["Set IsProcessing=false"]
```

**Diagram sources**
- [ChatMessageQueue.cs:53-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L83)
- [ChatMessageQueue.cs:92-113](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L92-L113)
- [ChatMessageQueue.cs:120-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L120-L124)

**Section sources**
- [ChatMessageQueue.cs:24-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L83)
- [ChatMessageQueue.cs:159-180](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L159-L180)

## Dependency Analysis
High-level dependencies:
- ChatController depends on ServiceLocator to obtain BeingManager, ChatSystem, SkinManager, and Router.
- ChatController delegates SSE handling to Router, which forwards to SSEHandler.
- SSEHandler depends on ChatSystem for history enrichment and may integrate with other services for broadcasting.
- Sessions depend on ITimeStorage for persistence.
- BroadcastChannel extends SessionBase and adds subscription semantics.

```mermaid
graph LR
CC["ChatController"] --> SL["ServiceLocator"]
CC --> CS["ChatSystem"]
CC --> R["Router"]
R --> SH["SSEHandler"]
CS --> SB["SessionBase"]
CS --> SCS["SingleChatSession"]
CS --> GCS["GroupChatSession"]
CS --> BC["BroadcastChannel"]
SCS --> TS["ITimeStorage"]
GCS --> TS
BC --> TS
```

**Diagram sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [SingleChatSession.cs:19-56](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L56)
- [GroupChatSession.cs:34-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L73)
- [BroadcastChannel.cs:22-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L58)

**Section sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)

## Performance Considerations
- Connection scaling:
  - SSEHandler maintains an in-memory list of clients protected by locks. For high concurrency, consider sharding by userId/channelId and distributing handlers across processes.
  - Heartbeat interval is fixed; tune based on expected network conditions and client behavior.
- Memory management:
  - Avoid retaining large payloads in SSEClient or SSEHandler state. Serialize only necessary fields.
  - Use bounded queues (ChatMessageQueue enforces MaxQueueSize) to prevent backpressure buildup.
  - Clean up closed clients promptly; heartbeat loop already removes failed clients.
- Persistence efficiency:
  - Time-indexed storage reduces scanning cost for recent messages. For heavy read loads, consider caching recent entries per session.
  - Batch mark-as-read operations reduce repeated writes.
- Backpressure and throttling:
  - Implement rate limiting for event emission to avoid overwhelming clients.
  - Consider coalescing frequent small events into batches for low-priority updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- SSE connection drops:
  - Verify heartbeat events arrive every configured interval. If missing, check timer disposal and exception handling in the heartbeat loop.
  - Inspect logs for “SSE error” and “SSE disconnected” messages to identify failing clients.
- Missing messages:
  - Confirm messages are persisted via ITimeStorage and retrieved with correct limits and ordering.
  - For broadcast channels, ensure the subscriber’s subscription time is recorded before expecting pending messages.
- Queue saturation:
  - Monitor queue lengths and positions. If frequently hitting MaxQueueSize, investigate downstream processing bottlenecks.
- CORS and cross-origin:
  - Ensure Access-Control-Allow-Origin header is set appropriately for SSE endpoints.

**Section sources**
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [SSEHandler.cs:98-104](file://src/SiliconLife.App/Web/SSEHandler.cs#L98-L104)
- [SSEHandler.cs:111-119](file://src/SiliconLife.App/Web/SSEHandler.cs#L111-L119)
- [ChatMessageQueue.cs:64-68](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L64-L68)

## Conclusion
The real-time communication stack combines SSE for efficient server-to-client push with robust session and broadcast abstractions backed by time-indexed storage. SSEHandler manages connection lifecycles and event distribution, while ChatSystem orchestrates persistence and pending message semantics. BroadcastChannel enables scalable system-wide notifications with subscription-aware delivery. With careful attention to scaling, memory usage, and backpressure, the system supports real-time chat updates, live notifications, and streaming data delivery patterns effectively.

[No sources needed since this section summarizes without analyzing specific files]
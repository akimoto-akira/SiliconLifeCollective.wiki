# Real-time Communication

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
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
This document explains the real-time communication system built with Server-Sent Events (SSE), including connection management, event streaming patterns, and integration with the chat subsystem. It covers:
- SSEHandler implementation for server-to-client push
- BroadcastChannel system for client-to-client messaging via broadcast channels
- Event streaming patterns for live updates
- Connection lifecycle, message broadcasting, subscription handling, and error recovery
- Practical examples for live chat updates, notifications, and collaborative editing
- Integration with the chat system and permission-based message filtering

## Project Structure
The real-time features span two layers:
- Web layer: HTTP listener, routing, and SSE transport
- Core chat layer: sessions, broadcast channels, and message persistence

```mermaid
graph TB
subgraph "Web Layer"
WH["WebHost"]
RT["Router"]
SH["SSEHandler"]
WUIP["WebUIProvider"]
end
subgraph "Core Chat Layer"
CS["ChatSystem"]
SB["SessionBase"]
GCS["GroupChatSession"]
SCS["SingleChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
MP["MentionParser"]
end
WH --> RT
RT --> SH
WUIP --> SH
WUIP --> CS
CS --> SB
SB --> GCS
SB --> SCS
CS --> BC
GCS --> CM
SCS --> CM
BC --> CM
WUIP --> MP
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Core Components
- SSEHandler: Manages SSE connections, heartbeat, per-user/channel/all broadcasts, and history replay.
- Router: Exposes an SSE endpoint and delegates to SSEHandler.
- WebHost: Low-level HTTP listener that routes requests to the Router.
- WebUIProvider: Orchestrates SSE events for chat, streaming, permissions, file messages, and queue status; integrates with ChatSystem and MentionParser.
- ChatSystem: Central manager for single/group sessions and broadcast channels; persists messages via ITimeStorage.
- SessionBase and implementations: SingleChatSession, GroupChatSession, BroadcastChannel define session semantics and persistence.
- ChatMessage: Message model with metadata such as mentions, tool calls, tokens, and read receipts.
- MentionParser: Extracts @mentions from content and resolves them to participant IDs.

Key responsibilities:
- Transport: SSEHandler + Router + WebHost
- Messaging: ChatSystem + Sessions + BroadcastChannel
- UI orchestration: WebUIProvider
- Data model: ChatMessage

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Architecture Overview
End-to-end flow from client to server and back using SSE:

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant WH as "WebHost"
participant RT as "Router"
participant SH as "SSEHandler"
participant WUIP as "WebUIProvider"
participant CS as "ChatSystem"
participant ST as "ITimeStorage"
Client->>WH : GET /sse?userId=...&channelId=...
WH->>RT : HandleRequest(context)
RT->>SH : HandleSSERequest(context, userId, channelId)
SH-->>Client : text/event-stream<br/>event : connected
Note over SH,Client : Long-lived SSE connection established
WUIP->>CS : AddMessage(senderId, channelId, content)
CS->>ST : Persist message
WUIP->>SH : SendToChannelAsync(channelId, "message", payload)
SH-->>Client : event : message
WUIP->>SH : SendStreamChunkAsync(..., "streaming")
SH-->>Client : event : streaming (accumulated content)
WUIP->>SH : SendToAllAsync("permission", payload)
SH-->>Client : event : permission
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

## Detailed Component Analysis

### SSEHandler: Connection Management and Streaming
Responsibilities:
- Accept SSE connections and maintain a list of active clients
- Periodic heartbeat to detect dead connections
- Targeted delivery by user, channel, or all clients
- History replay on connect for a given channel
- Safe disposal and cleanup

Connection lifecycle:
- On connect: register client, emit "connected" event, start long loop
- Heartbeat: every 15 seconds send "heartbeat" event; remove failed clients
- On disconnect: remove client and raise OnDisconnected

Delivery APIs:
- SendToUserAsync(userId, eventType, data)
- SendToChannelAsync(channelId, eventType, data)
- SendToAllAsync(eventType, data)
- SendHistoryAsync(client, messages, requestUserId, sessionMembers)

Error handling:
- Write failures trigger client removal
- Exceptions during dispatch are caught and logged
- Dispose closes remaining connections and stops heartbeat timer

```mermaid
classDiagram
class SSEHandler {
- SSEClient[] _clients
- object _lock
- Timer _heartbeatTimer
+ event OnConnected(SSEClient)
+ event OnDisconnected(SSEClient)
+ HandleSSERequest(context, userId, channelId) Task
+ SendToUserAsync(userId, eventType, data) Task
+ SendToChannelAsync(channelId, eventType, data) Task
+ SendToAllAsync(eventType, data) Task
+ SendHistoryAsync(client, messages, requestUserId, members) Task
+ ClientCount int
+ GetClient(userId) SSEClient?
+ Dispose() void
}
class SSEClient {
+ Guid UserId
+ Guid? ChannelId
+ HttpListenerResponse Response
+ bool IsClosed
+ SendEvent(eventType, data) void
+ SendEventAsync(eventType, data) Task
+ Close() void
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### Router and WebHost: Request Routing and SSE Endpoint
- WebHost starts an HttpListener and forwards each request to Router.
- Router exposes HandleSSE which delegates to SSEHandler.HandleSSERequest when available.
- SSE endpoints are handled through the shared SSEHandler instance set by WebUIProvider.

```mermaid
sequenceDiagram
participant C as "Client"
participant WH as "WebHost"
participant RT as "Router"
participant SH as "SSEHandler"
C->>WH : GET /sse
WH->>RT : HandleRequest(context)
RT->>SH : HandleSSERequest(context, userId, channelId)
SH-->>C : text/event-stream
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### WebUIProvider: Orchestration of Real-time Features
Responsibilities:
- Initialize SSEHandler and wire connection/disconnection events
- Send chat messages, streaming chunks, tool updates, file messages, queue status
- Permission request flow: enqueue, notify frontend, handle responses
- Notify channel changes and re-send history
- Integrate mention parsing for group chats

Key flows:
- Chat message: build ChatMessage, parse mentions (group), persist via ChatSystem, then broadcast via SSE
- Streaming: accumulate content/thinking per stream, send incremental "streaming" events, finalize with token counts
- Permissions: create PendingPermissionRequest, push "permission_ask" via SSE, process response
- File messages: serialize metadata and push "file" event
- Queue status: push "queue_status" with position and total

```mermaid
flowchart TD
Start([Incoming Chat Message]) --> BuildMsg["Build ChatMessage"]
BuildMsg --> ParseMentions{"Is Group Chat?"}
ParseMentions --> |Yes| Parse["ParseMentionParser.ParseMentionedIds"]
ParseMentions --> |No| SkipParse["Skip parsing"]
Parse --> Persist["ChatSystem.AddMessage(...)"]
SkipParse --> Persist
Persist --> SSEChat["SSEHandler.SendToChannelAsync('message')"]
SSEChat --> End([Done])
```

**Diagram sources**
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### BroadcastChannel System: Subscription and Pending Messages
Design:
- Fixed channel ID, open to all beings
- Subscribers join dynamically; only messages posted after subscription time are pending
- Members reflect active subscribers
- Persistence via ITimeStorage keyed by channel

Operations:
- Subscribe/Unsubscribe being IDs
- GetPendingMessages(participantId): returns unread messages since subscription
- MarkMessageAsRead/MarkMessagesAsRead update read receipts in storage

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+ Id Guid
+ Type SessionType
+ Name string
+ Members Guid[]
+ AddMessage(ChatMessage) void
+ GetMessages(limit) ChatMessage[]
+ GetPendingMessages(participantId) ChatMessage[]
+ MarkMessageAsRead(messageId, readerId) void
+ MarkMessagesAsRead(messageIds, readerId) void
}
class BroadcastChannel {
- Dictionary~Guid,DateTime~ _subscriptions
+ Subscribe(beingId) void
+ Unsubscribe(beingId) void
+ GetSubscriptionTime(beingId) DateTime?
+ GetPendingMessages(participantId) ChatMessage[]
}
class GroupChatSession {
+ AddMember(memberId) void
+ RemoveMember(memberId) void
}
class SingleChatSession
SessionBase <|-- BroadcastChannel
SessionBase <|-- GroupChatSession
SessionBase <|-- SingleChatSession
```

**Diagram sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

**Section sources**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

### ChatSystem: Session and Broadcast Orchestration
Responsibilities:
- Create/reuse single and group sessions
- Manage broadcast channels
- Aggregate pending messages across sessions/channels
- Mark messages as read across all sessions/channels
- Load persisted group sessions at startup

Integration points:
- Uses ITimeStorage for persistence
- Provides GetOrCreateBroadcastChannel and Broadcast API for system-wide announcements

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

### ChatMessage Model and Mentions
- ChatMessage includes sender, channel, content, timestamp, type, read receipts, mentions, tool call metadata, thinking, media references, and token usage.
- MentionParser extracts @mentions and maps them to member IDs; supports @all/@everyone semantics.

**Section sources**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Dependency Analysis
High-level dependencies among components:

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> SH["SSEHandler"]
WUIP["WebUIProvider"] --> SH
WUIP --> CS["ChatSystem"]
CS --> SB["SessionBase"]
SB --> GCS["GroupChatSession"]
SB --> SCS["SingleChatSession"]
CS --> BC["BroadcastChannel"]
WUIP --> MP["MentionParser"]
GCS --> CM["ChatMessage"]
SCS --> CM
BC --> CM
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

Observations:
- Cohesion: Each component has a clear responsibility (transport, orchestration, persistence).
- Coupling: WebUIProvider depends on both SSEHandler and ChatSystem; Router depends on SSEHandler; Sessions depend on ChatMessage.
- External integrations: ITimeStorage is used by sessions and broadcast channels for persistence.

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Performance Considerations
- Heartbeat interval: 15 seconds balances liveness detection with overhead.
- Broadcasting:
  - Per-channel and per-user targeting avoids unnecessary writes.
  - All-clients broadcast copies the client list under lock to avoid concurrent modification.
- History replay:
  - SendHistoryAsync serializes a subset of fields and sends once on connect.
- Streaming:
  - WebUIProvider accumulates content and thinking per stream to reduce redundant payloads.
- Storage:
  - Time-indexed writes and latest queries minimize IO for recent messages.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- No SSE events received:
  - Verify SSE endpoint is reachable and Router has SetSharedSSEHandler configured.
  - Check heartbeat events; absence indicates broken connection.
- Duplicate or missing messages:
  - Ensure ChatSystem.AddMessage is called before SSE broadcast.
  - Confirm read receipts are updated via MarkMessageAsRead/MarkMessagesAsRead.
- Permission prompts not shown:
  - Confirm WebUIProvider enqueues requests and pushes "permission" events.
  - Validate client responds with correct userId and action.
- Streaming not finalizing:
  - Ensure IsFinal chunk is sent with token counts; buffer is cleared afterward.
- Large history payloads:
  - Adjust limit in history retrieval and consider pagination if needed.

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

## Conclusion
The system combines a lightweight SSE transport with a robust chat subsystem to deliver real-time experiences. SSEHandler manages connections and broadcasts, while WebUIProvider orchestrates domain-specific events (chat, streaming, permissions, files). ChatSystem and BroadcastChannel provide flexible session semantics and subscription-based delivery. Together they enable live chat updates, notification systems, and collaborative editing scenarios with reliable error handling and efficient streaming.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Scenarios

#### Live Chat Updates
- Client connects via SSE with userId and channelId.
- On connect, server replays recent history.
- New messages are persisted and pushed as "message" events.

Implementation pointers:
- SSE connection: [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- History replay: [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- Message broadcast: [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- Chat persistence: [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

#### Notification Systems (BroadcastChannel)
- Use ChatSystem.GetOrCreateBroadcastChannel to obtain a fixed channel.
- Clients subscribe implicitly by connecting to the channel; only post-subscription messages appear as pending.
- Push system notifications via ChatSystem.Broadcast.

Implementation pointers:
- Broadcast channel: [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- Broadcast API: [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

#### Collaborative Editing
- Stream incremental edits using "streaming" events with accumulated content.
- Finalize with token counts and mark stream complete.
- Optionally use "stopped" event for cancellations.

Implementation pointers:
- Streaming: [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- SSE transport: [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

#### Permission-Based Message Filtering
- When a sensitive operation occurs, enqueue a permission request and push "permission" events.
- Frontend displays prompt; upon response, WebUIProvider processes it and continues or aborts accordingly.

Implementation pointers:
- Permission flow: [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- SSE delivery: [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
# WebSocket API Endpoints

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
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
This document describes the real-time communication capabilities of Silicon Life Collective, focusing on the Server-Sent Events (SSE)–based streaming infrastructure used for chat, broadcast notifications, and live updates. While the platform does not expose a native WebSocket endpoint, it provides a robust SSE-based real-time API that delivers bidirectional-like behavior through server-initiated events and client-side subscriptions.

The documentation covers:
- Connection establishment and lifecycle
- Authentication and session scoping
- Event types and payload structures
- Real-time chat streaming, broadcast notifications, and live updates
- Reconnection strategies and error handling
- Practical client implementation patterns
- Security, rate limiting, and performance optimization
- Connection pooling, message queuing, and offline handling

## Project Structure
The real-time stack is implemented in the Default web layer and Core chat/IM systems:
- Web layer routes and SSE handling
- IM provider bridges messages to SSE
- Chat system manages sessions and broadcasts
- Queuing ensures serialized AI processing per channel

```mermaid
graph TB
subgraph "Web Layer"
RC["Router"]
CC["ChatController"]
SSE["SSEHandler"]
end
subgraph "IM Integration"
IMP["WebUIProvider"]
IMM["IMManager"]
end
subgraph "Chat Core"
CS["ChatSystem"]
BC["BroadcastChannel"]
CMQ["ChatMessageQueue"]
CM["ChatMessage"]
end
RC --> CC
CC --> RC
CC --> SSE
IMP --> SSE
IMM --> IMP
IMM --> CS
CS --> BC
CS --> CMQ
CMQ --> CS
CS --> CM
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)

## Core Components
- Router: Routes requests and delegates SSE handling to a shared SSE handler.
- ChatController: Exposes the SSE endpoint and chat APIs.
- SSEHandler: Manages SSE connections, heartbeat, and event dispatch to users/channels.
- WebUIProvider: Bridges IM events to SSE, emits chat, streaming, tool, file, and queue status events.
- IMManager: Orchestrates message ingestion, per-channel queuing, and notifies completion.
- ChatSystem: Manages sessions, single/group chats, and broadcast channels.
- BroadcastChannel: Fixed-ID broadcast channel supporting dynamic subscription and pending messages.
- ChatMessageQueue: Serializes AI processing per channel with queue limits and position reporting.
- ChatMessage: Rich message model with roles, tokens, tool calls, and file metadata.

**Section sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:45-384](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L384)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

## Architecture Overview
The real-time pipeline:
- Clients connect to the SSE endpoint with optional channel scoping.
- Server maintains a set of SSEClient connections and periodically sends heartbeat events.
- IMManager queues messages per channel and forwards them to ChatSystem.
- WebUIProvider translates ChatSystem events into SSE events for the target channel/user.
- BroadcastChannel supports system-wide notifications with subscription-based pending delivery.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant Manager as "IMManager"
participant System as "ChatSystem"
Client->>ChatCtrl : GET /api/chat/stream?channelId=<guid>
ChatCtrl->>Router : HandleSSE(context, userId, channelId?)
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : : connected<br/>heartbeat every 15s
Note over SSE,Client : SSE connection established
Manager->>Provider : Send*Async(...)
Provider->>SSE : SendToChannelAsync(...)
SSE-->>Client : event : message/streaming/tool/file/queue_status/permission
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:169-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L382)
- [IMManager.cs:121-166](file://src/SiliconLife.Core/IM/IMManager.cs#L121-L166)

## Detailed Component Analysis

### SSE Endpoint and Connection Lifecycle
- Endpoint: GET /api/chat/stream
- Query parameters:
  - channelId: Optional channel GUID to scope the connection.
- Connection behavior:
  - Server sets SSE headers and writes an initial ": connected" event.
  - Maintains a list of SSEClient instances.
  - Periodic heartbeat events are sent every 15 seconds.
  - On disconnect or exceptions, clients are removed from the pool.

```mermaid
flowchart TD
Start(["Client connects"]) --> Parse["Parse query params<br/>channelId?"]
Parse --> Scope{"channelId present?"}
Scope --> |Yes| Bind["Bind SSEClient to channel"]
Scope --> |No| NoScope["SSEClient without channel"]
Bind --> Connected["Send ': connected'"]
NoScope --> Connected
Connected --> Heartbeat["Periodic 'heartbeat' every 15s"]
Heartbeat --> Disconnect{"Client closed?"}
Disconnect --> |No| Heartbeat
Disconnect --> |Yes| Cleanup["Remove client from pool"]
Cleanup --> End(["Connection closed"])
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

### Authentication and Session Management
- Authentication:
  - The SSE endpoint receives a userId resolved by the web host layer and binds it to the SSEClient.
  - The endpoint accepts an optional channelId to scope events to a specific conversation or broadcast channel.
- Session scoping:
  - SSEClient.UserId and SSEClient.ChannelId define routing boundaries for event delivery.
  - Channel-based routing enables per-session real-time updates.

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:265-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L265-L326)

### Event Types and Payload Structures
The SSE event stream supports multiple event types:

- message
  - Purpose: Deliver chat messages to a channel.
  - Payload fields: type, senderId, senderName, channelId, content, thinking, promptTokens, completionTokens, totalTokens, timestamp.
  - Emitted by: WebUIProvider.SendMessageAsync.

- streaming
  - Purpose: Stream incremental AI text and thinking content.
  - Payload fields: type, senderId, channelId, content, thinking, streamId, isFinal, promptTokens, completionTokens, totalTokens, timestamp.
  - Emitted by: WebUIProvider.SendStreamChunkAsync.

- tool
  - Purpose: Notify tool invocation or tool result events.
  - Payload fields: type, senderId, senderName, channelId, content, role, toolCallsJson, toolCallId, thinking, promptTokens, completionTokens, totalTokens, timestamp.
  - Emitted by: WebUIProvider.SendToolUpdateAsync.

- file
  - Purpose: Share file metadata and content references.
  - Payload fields: type, messageId, senderId, channelId, content, fileMetadata (filePath, fileName, fileSize, mimeType, isLocalPath), timestamp.
  - Emitted by: WebUIProvider.HandleFileMessage.

- queue_status
  - Purpose: Inform clients about queue position and total count for a channel.
  - Payload fields: type, channelId, position, total, timestamp.
  - Emitted by: IMManager.NotifyQueueStatus.

- stopped
  - Purpose: Signal that a streaming operation was cancelled by the user.
  - Payload fields: type, channelId, reason, timestamp.
  - Emitted by: WebUIProvider.SendStreamStoppedAsync.

- permission
  - Purpose: Request user permission for actions.
  - Payload fields: type, permissionType, resource, allowCode, denyCode, content, timestamp.
  - Emitted by: WebUIProvider.AskPermissionAsync.

- heartbeat
  - Purpose: Keep-alive signal from server.
  - Payload fields: timestamp.

- history
  - Purpose: Initial message history for a channel upon connection.
  - Payload fields: messages (array of message objects with id, senderId, content, thinking, role, senderName, timestamp, toolCallsJson, toolCallId, promptTokens, completionTokens, totalTokens).

**Section sources**
- [WebUIProvider.cs:169-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L382)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

### Real-Time Chat Streaming and Broadcast Notifications
- Chat streaming:
  - IMManager enqueues messages per channel and serializes processing via ChatMessageQueue.
  - WebUIProvider accumulates streaming chunks into a buffer keyed by channelId and streamId, emitting incremental “streaming” events until the final chunk.
- Broadcast notifications:
  - BroadcastChannel stores messages in time-indexed storage and exposes pending messages for subscribers since their subscription time.
  - ChatSystem broadcasts to a fixed-ID channel and marks messages as unread for recipients.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Provider as "WebUIProvider"
participant Manager as "IMManager"
participant Queue as "ChatMessageQueue"
participant System as "ChatSystem"
participant Broadcast as "BroadcastChannel"
Client->>Provider : HandleChatMessage(senderId, channelId, content)
Provider->>Manager : MessageReceived
Manager->>Queue : Enqueue(channelId, message)
Manager->>Provider : SendQueueStatusAsync(channelId, position, total)
Manager->>System : AddMessage(senderId, channelId, content)
System->>Broadcast : Broadcast(senderId, channelId, content) [optional]
Provider-->>Client : event : message/streaming/queue_status
```

**Diagram sources**
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)

**Section sources**
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)

### Live Updates and Bidirectional Communication Patterns
- Client-to-server:
  - POST /api/chat/send: Submit a chat message for a channel.
  - POST /api/chat/stop: Cancel an active streaming operation for a channel.
  - POST /api/chat/upload: Upload a file (JSON or multipart) and trigger AI processing.
- Server-to-client:
  - SSE events for chat, streaming, tool updates, file sharing, queue status, permission prompts, and heartbeat.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ChatCtrl as "ChatController"
participant Provider as "WebUIProvider"
Client->>ChatCtrl : POST /api/chat/send {ChannelId, Content}
ChatCtrl->>Provider : HandleChatMessage(userId, channelId, content)
Provider-->>Client : event : message
Client->>ChatCtrl : POST /api/chat/stop {ChannelId}
ChatCtrl->>Provider : SendStreamStoppedAsync(channelId)
Provider-->>Client : event : stopped
Client->>ChatCtrl : POST /api/chat/upload [JSON or multipart]
ChatCtrl->>Provider : HandleFileMessage(ChatMessage)
Provider-->>Client : event : file
```

**Diagram sources**
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)
- [WebUIProvider.cs:319-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L333)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)

**Section sources**
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)
- [WebUIProvider.cs:319-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L319-L333)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)

### Connection Lifecycle Management and Reconnection Strategies
- Lifecycle:
  - On connect: server responds with ": connected" and begins periodic heartbeat events.
  - On disconnect: client closes or network interruption removes the SSEClient from the pool.
- Reconnection:
  - Clients should reconnect automatically after transient failures.
  - On reconnect, clients can request historical messages via the history event or rely on pending messages for broadcast channels.
- Heartbeat:
  - Server sends "heartbeat" events every 15 seconds; clients should treat missed heartbeats as potential disconnection signals.

**Section sources**
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

### Error Handling and Offline Message Handling
- Error handling:
  - SSEHandler catches exceptions during event sending and removes broken clients.
  - ChatController returns structured errors for invalid requests (e.g., missing channelId or content).
- Offline handling:
  - BroadcastChannel tracks subscription time and delivers pending messages posted after subscription.
  - Clients can request history via SSE history event or rely on broadcast pending messages.

**Section sources**
- [SSEHandler.cs:110-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L110-L118)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)

### Practical Client Implementation Examples
- Establishing an SSE connection:
  - Connect to GET /api/chat/stream?channelId=<GUID>.
  - Listen for events: message, streaming, tool, file, queue_status, permission, heartbeat, history.
- Sending a message:
  - POST /api/chat/send with JSON body containing ChannelId and Content.
- Stopping a stream:
  - POST /api/chat/stop with JSON body containing ChannelId.
- Uploading a file:
  - POST /api/chat/upload with either JSON body (local path) or multipart/form-data (actual file).
- Handling history:
  - On connect, listen for the history event to populate the UI with recent messages.

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)
- [ChatView.cs:1132-1154](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1132-L1154)

## Dependency Analysis
The real-time subsystem exhibits clear separation of concerns:
- Router depends on SSEHandler for SSE orchestration.
- ChatController depends on Router for SSE delegation.
- WebUIProvider depends on SSEHandler for event emission and on ChatSystem for history retrieval.
- IMManager depends on WebUIProvider for SSE emission and on ChatSystem for message routing.
- ChatSystem depends on BroadcastChannel for broadcast semantics and on ChatMessageQueue for serialization.

```mermaid
graph LR
Router --> SSEHandler
ChatController --> Router
WebUIProvider --> SSEHandler
IMManager --> WebUIProvider
IMManager --> ChatSystem
ChatSystem --> BroadcastChannel
ChatSystem --> ChatMessageQueue
ChatSystem --> ChatMessage
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

**Section sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

## Performance Considerations
- Connection pooling:
  - SSEHandler maintains a thread-safe list of SSEClient instances and uses a timer for heartbeat.
  - Consider scaling horizontally if SSE client counts grow large; each connection holds a small memory footprint.
- Message queuing:
  - ChatMessageQueue enforces a maximum queue size per channel and serializes processing to avoid concurrent AI workloads.
  - Clients receive queue_status events to inform them of position and total count.
- Rate limiting:
  - No explicit rate limiting is implemented in the SSE layer; consider adding client-side backoff and server-side throttling if needed.
- Persistence and indexing:
  - BroadcastChannel uses time-indexed storage; ensure storage performance aligns with broadcast volume.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Connection drops frequently:
  - Verify heartbeat events are received; missing heartbeats indicate disconnection.
  - Implement automatic reconnection with exponential backoff.
- Missing messages after reconnect:
  - For broadcast channels, pending messages are delivered from the subscription time.
  - Request history via the history event on connect.
- Queue stalls:
  - Check queue_status events; if position remains unchanged, investigate backend processing delays.
- File uploads fail:
  - Ensure the file path is allowed and within size limits; multipart uploads require proper boundary parsing.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)
- [ChatMessageQueue.cs:53-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L83)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

## Conclusion
Silicon Life Collective’s real-time communication relies on a robust SSE-based architecture that provides reliable, server-initiated updates for chat, streaming, tool events, file sharing, and broadcast notifications. While WebSocket is not exposed, the SSE model offers a simpler, standards-based alternative with clear event semantics, connection lifecycle management, and built-in reconnection support. The system’s queueing and broadcasting primitives enable scalable, ordered processing and targeted delivery to users and channels.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- GET /api/chat/stream
  - Query: channelId (optional)
  - Events: message, streaming, tool, file, queue_status, permission, heartbeat, history
- POST /api/chat/send
  - Body: { ChannelId, Content }
- POST /api/chat/stop
  - Body: { ChannelId }
- POST /api/chat/upload
  - Body: JSON { channelId, filePath, isLocalPath } or multipart/form-data with file

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
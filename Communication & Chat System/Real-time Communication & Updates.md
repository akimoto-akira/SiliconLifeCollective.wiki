# Real-time Communication & Updates

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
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
This document explains the real-time communication capabilities of the system with a focus on Server-Sent Events (SSE) and WebSocket-free streaming. It covers the SSEHandler architecture, event streaming patterns, client connection management, and real-time message delivery. It also documents the ChatController integration, API endpoints for real-time updates, and client-side event handling. Practical examples demonstrate building real-time chat interfaces, handling connection drops and reconnections, managing event streams, and optimizing performance. Finally, it addresses connection scaling, event filtering, and security considerations for real-time communication.

## Project Structure
The real-time subsystem spans several layers:
- Web layer: Router, SSEHandler, ChatController, and client-side ChatView
- IM layer: WebUIProvider orchestrates SSE and streams chat events
- Core chat: ChatSystem, ChatMessage, BroadcastChannel manage sessions and persistence

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
SC["SSEHandler"]
CC["ChatController"]
CV["ChatView (JS)"]
end
subgraph "IM Layer"
WUI["WebUIProvider"]
end
subgraph "Core Chat"
CS["ChatSystem"]
CM["ChatMessage"]
BC["BroadcastChannel"]
end
CC --> R
R --> SC
WUI --> SC
WUI --> CS
CS --> CM
CS --> BC
CV --> CC
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Core Components
- SSEHandler: Manages SSE connections, heartbeat, and broadcasting to users/channels/all.
- Router: Routes requests and delegates SSE handling to a shared SSEHandler instance.
- ChatController: Exposes chat APIs including SSE streaming endpoint and message history.
- WebUIProvider: Streams chat events to SSE clients, buffers streaming chunks, and handles permission prompts.
- ChatSystem: Central chat orchestration, session management, and broadcast channels.
- ChatMessage: Rich message model with roles, tool calls, and token usage.
- BroadcastChannel: Fixed-id channel for system-wide announcements.
- ChatView: Client-side JavaScript that connects via EventSource, listens to events, and renders UI.

**Section sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [Router.cs:123-150](file://src/SiliconLife.Default/Web/Router.cs#L123-L150)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatView.cs:878-1069](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L1069)

## Architecture Overview
The real-time pipeline:
- Client opens an EventSource to the SSE endpoint with an optional channel ID.
- Router delegates the SSE request to a shared SSEHandler instance.
- SSEHandler accepts the connection, registers the client, and sends an initial “connected” message.
- WebUIProvider receives chat events and streams them to SSE clients as “message”, “streaming”, “tool”, and “permission” events.
- Client-side JavaScript listens to these events and updates the UI accordingly.

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant ChatSys as "ChatSystem"
Client->>Router : "GET /api/chat/stream?channelId=..."
Router->>SSE : "HandleSSE(context, userId, channelId)"
SSE->>Client : "text/event-stream response<br/>initial ' : connected'"
SSE-->>Provider : "OnConnected(client)"
Note over Provider,ChatSys : "When chat events occur"
Provider->>ChatSys : "AddMessage / Broadcast"
Provider->>SSE : "SendToChannelAsync(channelId, eventType, payload)"
SSE-->>Client : "event : message/data : {...}"
Client->>Client : "addEventListener('message'|'streaming'|'tool'|'permission')"
Client-->>Client : "Render UI updates"
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:80-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L80-L187)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Detailed Component Analysis

### SSEHandler: Connection Management and Broadcasting
- Maintains a thread-safe list of SSEClient instances.
- Heartbeat timer periodically sends “heartbeat” events to keep connections alive and detect closed sockets.
- Supports targeted delivery:
  - SendToUserAsync(userId, eventType, data)
  - SendToChannelAsync(channelId, eventType, data)
  - SendToAllAsync(eventType, data)
- Provides history delivery via SendHistoryAsync(client, messages, requestUserId).
- Exposes ClientCount and GetClient for diagnostics and channel switching.

```mermaid
classDiagram
class SSEHandler {
-SSEClient[] _clients
-object _lock
-Timer _heartbeatTimer
+event OnConnected
+event OnDisconnected
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendToAllAsync(eventType, data)
+SendHistoryAsync(client, messages, requestUserId)
+ClientCount
+GetClient(userId)
+Dispose()
}
class SSEClient {
+Guid UserId
+Guid? ChannelId
+bool IsClosed
+SendEvent(eventType, data)
+SendEventAsync(eventType, data)
+Close()
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)

**Section sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)

### Router: SSE Routing and Shared Handler
- Registers the ChatController’s SSE endpoint at “/api/chat/stream”.
- Holds a shared SSEHandler instance and forwards SSE requests to it.
- Provides graceful fallback when SSEHandler is not initialized.

```mermaid
flowchart TD
A["HTTP Request: GET /api/chat/stream"] --> B["Router.MatchRoute()"]
B --> C{"Route Found?"}
C -- Yes --> D["Router.HandleSSE(context, userId, channelId)"]
D --> E{"_sharedSSEHandler != null?"}
E -- Yes --> F["SSEHandler.HandleSSERequest(...)"]
E -- No --> G["404 Not Found"]
C -- No --> H["404 Not Found"]
```

**Diagram sources**
- [Router.cs:36-41](file://src/SiliconLife.Default/Web/Router.cs#L36-L41)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)

**Section sources**
- [Router.cs:36-41](file://src/SiliconLife.Default/Web/Router.cs#L36-L41)
- [Router.cs:123-150](file://src/SiliconLife.Default/Web/Router.cs#L123-L150)

### ChatController: API Endpoints and SSE Bridge
- Index(): Renders the chat UI.
- HandleSSE(): Extracts optional channelId from query string and delegates to Router.HandleSSE.
- GetConversations(), GetMessages(), GetHistory(): REST endpoints for chat metadata and history.
- SendMessage(): Posts a message to the IM provider for processing.

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant CC as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Client->>CC : "GET /api/chat/stream?channelId=..."
CC->>CC : "Parse channelId"
CC->>Router : "HandleSSE(context, userId, channelId)"
Router->>SSE : "HandleSSERequest(...)"
SSE-->>Client : "Connected and ready"
```

**Diagram sources**
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)

### WebUIProvider: Streaming and Event Delivery
- Initializes SSEHandler and subscribes to OnConnected/OnDisconnected.
- Sends historical messages to newly connected clients via SendHistoryToClientAsync.
- Streams chat events:
  - SendMessageAsync: emits “message” events.
  - SendStreamChunkAsync: accumulates streaming content and emits “streaming” events.
  - SendToolUpdateAsync: emits “tool” events for tool-call messages.
  - AskPermissionAsync: emits “permission” events and waits for user response.
- Handles channel changes via NotifyChannelChanged to update client’s active channel and send history.

```mermaid
sequenceDiagram
participant Provider as "WebUIProvider"
participant SSE as "SSEHandler"
participant Client as "SSEClient"
participant ChatSys as "ChatSystem"
Provider->>ChatSys : "AddMessage / Broadcast"
alt Regular message
Provider->>SSE : "SendToChannelAsync(channelId, 'message', payload)"
else Streaming
Provider->>Provider : "Accumulate in StreamingBuffer"
Provider->>SSE : "SendToChannelAsync(channelId, 'streaming', payload)"
else Tool update
Provider->>SSE : "SendToChannelAsync(channelId, 'tool', payload)"
else Permission prompt
Provider->>SSE : "SendToAllAsync('permission', payload)"
end
SSE-->>Client : "Event delivered"
```

**Diagram sources**
- [WebUIProvider.cs:80-127](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L80-L127)
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:294-315](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L294-L315)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)

**Section sources**
- [WebUIProvider.cs:45-316](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L316)

### ChatSystem and ChatMessage: Data Model and Persistence
- ChatSystem orchestrates sessions (single/group/broadcast), message routing, and metrics.
- ChatMessage encapsulates content, roles, tool calls, thinking, and token usage.
- BroadcastChannel provides fixed-id channels for system-wide announcements with subscription-based pending messages.

```mermaid
classDiagram
class ChatSystem {
-Dictionary~Guid, SessionBase~ _sessions
-Dictionary~Guid, BroadcastChannel~ _broadcastChannels
+AddMessage(...)
+GetMessages(...)
+GetOrCreateSession(...)
+GetSessionByChannelId(channelId)
+CreateGroupSession(members, name)
+GetSession(sessionId)
+GetGroupSession(groupId)
+GetPendingMessages(beingId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetSessionsForUser(userId, beingIds)
+GetMessageMetrics(minutes)
+GetTotalMessageCount()
+GetOrCreateBroadcastChannel(channelId, name)
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId)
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
+string? ToolCallId
+string? ToolCallsJson
+string? Thinking
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
}
class BroadcastChannel {
+Guid Id
+string Name
+Guid[] Members
+Subscribe(beingId)
+Unsubscribe(beingId)
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
ChatSystem --> ChatMessage : "stores"
ChatSystem --> BroadcastChannel : "manages"
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

### Client-side Event Handling (ChatView)
- Establishes an EventSource connection to “/api/chat/stream?channelId=...”.
- Listens to “history”, “message”, “streaming”, “tool”, and “permission” events.
- Implements automatic reconnection on error with exponential backoff.
- Renders messages, tool updates, and permission dialogs.

```mermaid
flowchart TD
Start(["Open ChatView"]) --> Connect["connectSSE(): create EventSource"]
Connect --> Open["onopen: log connected"]
Connect --> Error["onerror: close and retry after delay"]
Open --> Listen["addEventListener('history'|'message'|'streaming'|'tool'|'permission')"]
Listen --> Render["Render UI updates"]
Error --> Reconnect["setTimeout(connectSSE, 3000)"]
Reconnect --> Connect
```

**Diagram sources**
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatView.cs:912-926](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L912-L926)
- [ChatView.cs:928-963](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L963)
- [ChatView.cs:1062-1069](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1062-L1069)

**Section sources**
- [ChatView.cs:878-1069](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L1069)

## Dependency Analysis
- Router depends on SSEHandler via a shared instance injected by WebUIProvider.
- ChatController depends on Router for SSE routing.
- WebUIProvider depends on SSEHandler and ChatSystem for event streaming and history.
- SSEHandler depends on SSEClient for connection lifecycle and event delivery.
- ChatView depends on ChatController for SSE endpoint and on browser EventSource for streaming.

```mermaid
graph LR
Router --> SSEHandler
ChatController --> Router
WebUIProvider --> SSEHandler
WebUIProvider --> ChatSystem
SSEHandler --> SSEClient
ChatView --> ChatController
```

**Diagram sources**
- [Router.cs:123-150](file://src/SiliconLife.Default/Web/Router.cs#L123-L150)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

**Section sources**
- [Router.cs:123-150](file://src/SiliconLife.Default/Web/Router.cs#L123-L150)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Performance Considerations
- SSE heartbeat: A periodic “heartbeat” event helps detect dead connections and clean up resources efficiently.
- Targeted delivery: Use SendToChannelAsync to minimize fan-out and reduce bandwidth.
- Streaming buffers: WebUIProvider aggregates streaming chunks per channel to reduce event volume while preserving finality semantics.
- History delivery: SendHistoryAsync loads recent messages from ChatSystem to avoid redundant client-side fetching.
- Concurrency: SSEHandler uses a lock around client lists and per-client writes to prevent race conditions.
- Backpressure: Client-side EventSource automatically throttles incoming events; consider debouncing UI updates if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- SSE connection closes unexpectedly:
  - Verify heartbeat is active and clients are not timing out.
  - Check SSEHandler logs for exceptions during SendEvent.
- No events received after connecting:
  - Confirm the client passes a valid channelId query parameter.
  - Ensure WebUIProvider.NotifyChannelChanged updates the client’s ChannelId and triggers SendHistoryToClientAsync.
- Permission prompts not appearing:
  - Verify AskPermissionAsync emits “permission” events and that the client listens for “permission”.
  - Ensure the response endpoint is reachable and returns success.
- High CPU usage:
  - Reduce event frequency by batching small messages.
  - Use targeted delivery (channel) instead of broadcasting to all.
- Memory growth:
  - Monitor SSEHandler.ClientCount and ensure clients disconnect properly.
  - Periodically dispose SSEHandler when shutting down.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Conclusion
The system implements robust real-time communication using Server-Sent Events without requiring WebSocket infrastructure. SSEHandler provides connection lifecycle management and targeted broadcasting, Router integrates SSE endpoints, ChatController exposes REST and SSE APIs, WebUIProvider streams chat events and manages streaming buffers, and ChatView delivers a resilient client experience with automatic reconnection. Together, these components support scalable, low-latency chat experiences with clear separation of concerns.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Endpoints for Real-time Updates
- GET /api/chat/stream?channelId={id}
  - Opens an SSE stream for the specified channel.
- GET /api/chat/conversations
  - Lists conversations for the current user.
- GET /api/chat/messages?beingId={id}
  - Retrieves recent messages for a single chat.
- GET /api/chat/history?sessionId={id}
  - Retrieves paginated history for a session.
- POST /api/chat/send
  - Sends a message to the IM provider.

**Section sources**
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [ChatController.cs:184-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L184-L345)

### Client-side Event Handling Patterns
- Event listeners:
  - history: initialize message cache and render initial messages.
  - message: append a new message to the chat.
  - streaming: accumulate content and finalize on isFinal=true.
  - tool: render tool-call messages with role and tool metadata.
  - permission: show a modal dialog and post a response.
- Reconnection:
  - Close the previous EventSource, then reconnect after a delay.

**Section sources**
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatView.cs:912-926](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L912-L926)
- [ChatView.cs:928-963](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L963)
- [ChatView.cs:965-1009](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L965-L1009)
- [ChatView.cs:1011-1069](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1011-L1069)

### Practical Examples

- Implementing a real-time chat interface:
  - Use EventSource to connect to /api/chat/stream?channelId=...
  - Listen for “message”, “streaming”, and “tool” events.
  - Maintain a message cache and render updates incrementally.
  - Example snippet path: [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

- Handling connection drops and reconnections:
  - Close the current EventSource on error and schedule a reconnect after a delay.
  - Example snippet path: [ChatView.cs:900-904](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L900-L904)

- Managing event streams:
  - Accumulate streaming content per channel and finalize on isFinal=true.
  - Example snippet path: [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)

- Optimizing real-time performance:
  - Use SendToChannelAsync to target only interested clients.
  - Batch small messages and rely on SSEHandler’s heartbeat for liveness.
  - Example snippet path: [SSEHandler.cs:141-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L141-L160)

- Connection scaling and event filtering:
  - Track SSEHandler.ClientCount to monitor load.
  - Filter events by channelId on the client to avoid rendering unrelated messages.
  - Example snippet path: [ChatView.cs:928-933](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L933)

- Security considerations:
  - CORS header is set to allow all origins; consider restricting it in production.
  - Validate channelId and userId on the server to prevent unauthorized access.
  - Example snippet path: [SSEHandler.cs:70-74](file://src/SiliconLife.Default/Web/SSEHandler.cs#L70-L74)
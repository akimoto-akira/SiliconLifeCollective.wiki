# Real-time Communication

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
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
This document explains the real-time communication infrastructure that powers instant messaging and live updates. It focuses on:
- Server-Sent Events (SSE) implementation via SSEHandler for push notifications and live message streaming
- Event-driven updates and bi-directional communication patterns
- StreamCancellationManager for handling long-running requests and graceful termination
- Authentication and authorization for real-time endpoints, including IP allow/deny controls
- Practical examples for establishing connections, handling disconnections, and implementing reconnection logic
- Performance considerations, heartbeat mechanisms, and debugging techniques

## Project Structure
The real-time stack spans three layers:
- Web layer: HTTP controller and SSE handler for client connections
- IM integration: provider that bridges internal chat system to SSE
- Core services: cancellation manager for AI streams and runtime utilities

```mermaid
graph TB
subgraph "Web Layer"
CC["ChatController<br/>/api/chat/*"]
SSE["SSEHandler<br/>SSE client pool"]
SEC["WebSecurity<br/>IP allow/deny"]
end
subgraph "IM Integration"
WUI["WebUIProvider<br/>IIMProvider impl"]
IM["IMManager<br/>message routing"]
end
subgraph "Core Services"
SCM["StreamCancellationManager<br/>CancellationTokenSource pool"]
end
CC --> SSE
CC --> SEC
WUI --> SSE
IM --> WUI
WUI --> SCM
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [StreamCancellationManager.cs:23-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L48)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [StreamCancellationManager.cs:23-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L48)

## Core Components
- SSEHandler: Maintains a client pool, sends heartbeats, and dispatches events to users/channels/all. It exposes SendToUserAsync, SendToChannelAsync, SendToAllAsync, and SendHistoryAsync.
- WebUIProvider: Implements IIMProvider and integrates SSE for real-time updates. It buffers streaming chunks, handles file messages, and notifies clients of permission prompts and queue status.
- StreamCancellationManager: Manages CancellationTokenSource instances keyed by channel ID to support cancellation of long-running AI streams.
- ChatController: Exposes /api/chat/stream for SSE, plus endpoints for sending messages, stopping AI thinking, and file uploads.
- ChatView: Frontend JavaScript establishes SSE connections, listens to events, and implements reconnection logic.
- WebSecurity: Optional IP allow/deny enforcement for web endpoints.

**Section sources**
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatView.cs:1135-1167](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1167)
- [WebSecurity.cs:34-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L111)

## Architecture Overview
The system routes chat messages and AI streaming updates through SSE to the browser. IMManager receives messages from providers and forwards them to the internal ChatSystem. WebUIProvider translates these into SSE events and manages streaming buffers and cancellation.

```mermaid
sequenceDiagram
participant FE as "Browser (EventSource)"
participant CC as "ChatController"
participant SSE as "SSEHandler"
participant WUI as "WebUIProvider"
participant IM as "IMManager"
participant CS as "ChatSystem"
FE->>CC : GET /api/chat/stream?channelId=...
CC->>SSE : HandleSSERequest(userId, channelId)
SSE-->>FE : Connected (SSE stream)
Note over SSE,FE : Heartbeat every 15s
IM->>WUI : MessageReceived / StreamChunkReceived
WUI->>SSE : SendToChannelAsync("message"/"streaming")
SSE-->>FE : event=message/streaming
FE->>CC : POST /api/chat/send
CC->>IM : SendMessageAsync(...)
IM->>CS : enqueue message
CS-->>IM : processed
IM->>WUI : trigger events
WUI->>SSE : SendToChannelAsync(...)
SSE-->>FE : event=message/streaming
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [IMManager.cs:48-66](file://src/SiliconLife.Core/IM/IMManager.cs#L48-L66)

## Detailed Component Analysis

### SSEHandler: Server-Sent Events Management
- Client lifecycle: Accepts HttpListenerContext, sets SSE headers, creates SSEClient, adds to pool, writes initial ": connected" line, and keeps the connection alive until closed or disposed.
- Dispatch: SendToUserAsync, SendToChannelAsync, SendToAllAsync broadcast events. SendHistoryAsync resolves sender names and sends historical messages.
- Heartbeat: Periodic timer sends "heartbeat" events to keep connections alive and detect closure.
- Concurrency: Uses a lock to guard the client list and serializes writes per client.

```mermaid
classDiagram
class SSEHandler {
-SSEClient[] _clients
-object _lock
-Timer _heartbeatTimer
+OnConnected
+OnDisconnected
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
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)

**Section sources**
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

### WebUIProvider: IM Provider with SSE Integration
- Implements IIMProvider and bridges internal chat events to SSE.
- Buffers streaming chunks per channel to assemble incremental content and emits a final "streaming" event when IsFinal is true.
- Sends "message", "streaming", "tool", "file", "queue_status", and "stopped" events.
- Notifies clients of permission prompts and maintains a pending permission request map.

```mermaid
sequenceDiagram
participant IM as "IMManager"
participant WUI as "WebUIProvider"
participant SSE as "SSEHandler"
participant FE as "Browser"
IM->>WUI : MessageReceived / StreamChunkReceived
WUI->>WUI : Buffer streaming chunks
WUI->>SSE : SendToChannelAsync("streaming"/"message"/...)
SSE-->>FE : event=streaming/message/...
FE->>CC : POST /api/chat/stop
CC->>SCM : CancelStream(channelId)
SCM-->>WUI : cancelled
WUI->>SSE : SendToChannelAsync("stopped")
SSE-->>FE : event=stopped
```

**Diagram sources**
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)
- [WebUIProvider.cs:317-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L317-L333)
- [WebUIProvider.cs:335-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L335-L361)

### StreamCancellationManager: Cancellation Control for Streams
- Associates a CancellationTokenSource with a channel ID.
- Replaces stale tokens and cancels/disposes them when requested.
- Supports checking active streams and cancelling all on shutdown.

```mermaid
flowchart TD
Start(["CancelStream(channelId)"]) --> TryRemove["TryRemove(channelId) -> CTS?"]
TryRemove --> |No| NotFound["Return false"]
TryRemove --> |Yes| Cancel["CTS.Cancel()"]
Cancel --> Dispose["CTS.Dispose()"]
Dispose --> Done(["Return true"])
NotFound --> End(["Exit"])
Done --> End
```

**Diagram sources**
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

### ChatController: Real-time Endpoints
- /api/chat/stream: Validates channelId query param and delegates to Router to handle SSE.
- /api/chat/send: Parses JSON body, validates channelId and content, and triggers WebUIProvider.HandleChatMessage.
- /api/chat/stop: Calls StreamCancellationManager.CancelStream and notifies SSE via WebUIProvider.SendStreamStoppedAsync.

```mermaid
sequenceDiagram
participant FE as "Browser"
participant CC as "ChatController"
participant SCM as "StreamCancellationManager"
participant WUI as "WebUIProvider"
participant SSE as "SSEHandler"
FE->>CC : POST /api/chat/stop {"channelId" : "..."}
CC->>SCM : CancelStream(channelId)
alt Cancelled
CC->>WUI : SendStreamStoppedAsync(channelId)
WUI->>SSE : SendToChannelAsync("stopped")
SSE-->>FE : event=stopped
else Not found
CC-->>FE : success=false
end
```

**Diagram sources**
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [WebUIProvider.cs:317-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L317-L333)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

### Frontend SSE Connection and Reconnection (ChatView)
- Establishes EventSource to /api/chat/stream?channelId=<currentSessionId>.
- Logs open/error events and closes/reopens on error after a delay.
- Adds listeners for "history", "message", "streaming", "tool", "permission", "queue_status", "file".

```mermaid
sequenceDiagram
participant FE as "ChatView JS"
participant ES as "EventSource"
FE->>FE : connectSSE()
FE->>ES : new EventSource("/api/chat/stream?channelId=...")
ES-->>FE : onopen -> console.log("SSE connected")
ES-->>FE : onerror -> close() -> setTimeout(connectSSE, 3000)
FE->>ES : addEventListener("message"/"streaming"/...)
```

**Diagram sources**
- [ChatView.cs:1135-1167](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1167)
- [ChatView.cs:2250-2254](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2254)

**Section sources**
- [ChatView.cs:1135-1167](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1167)
- [ChatView.cs:2250-2254](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2254)

### IMManager and IIMProvider: Event-driven Messaging
- IMManager subscribes to IIMProvider.MessageReceived and routes messages into ChatSystem, queuing per channel to avoid concurrent AI processing.
- IIMProvider defines the contract for sending messages and streaming chunks.

```mermaid
classDiagram
class IIMProvider {
<<interface>>
+MessageReceived
+StreamChunkReceived
+ExitRequested
+StartAsync()
+StopAsync()
+SendMessageAsync(...)
+SendStreamChunkAsync(...)
}
class IMManager {
-IIMProvider _imProvider
-ChatSystem _chatSystem
-SiliconBeingManager _beingManager
-bool _isRunning
-ChatMessageQueue _messageQueue
+SendMessageAsync(...)
+SendStreamChunkAsync(...)
}
IMManager --> IIMProvider : "subscribes to"
```

**Diagram sources**
- [IIMProvider.cs:16-31](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L31)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)

**Section sources**
- [IMManager.cs:48-66](file://src/SiliconLife.Core/IM/IMManager.cs#L48-L66)
- [IIMProvider.cs:16-31](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L31)

## Dependency Analysis
- ChatController depends on Router and SSEHandler via WebUIProvider to serve SSE.
- WebUIProvider depends on SSEHandler and StreamCancellationManager to manage real-time updates and cancellations.
- IMManager depends on IIMProvider to receive and emit events that feed SSE.
- ChatView depends on SSE endpoints for live updates.

```mermaid
graph LR
CC["ChatController"] --> SSE["SSEHandler"]
CC --> SEC["WebSecurity"]
WUI["WebUIProvider"] --> SSE
WUI --> SCM["StreamCancellationManager"]
IM["IMManager"] --> WUI
FE["ChatView (JS)"] --> CC
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [StreamCancellationManager.cs:23-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L48)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [IMManager.cs:21-46](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L46)
- [StreamCancellationManager.cs:23-48](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L48)

## Performance Considerations
- SSE client concurrency: SSEHandler maintains a list of clients guarded by a lock. Dispatch loops iterate clients and write asynchronously; ensure payload sizes remain reasonable to avoid blocking writes.
- Heartbeat overhead: A periodic timer iterates clients and sends heartbeat events. Keep intervals balanced to avoid CPU overhead while ensuring liveness detection.
- Streaming buffers: WebUIProvider buffers incremental content per channel; ensure buffers are cleared on completion to prevent memory growth.
- Cancellation tokens: StreamCancellationManager uses ConcurrentDictionary for O(1) lookups; cancel and dispose tokens promptly to free resources.
- Endpoint scaling: Use channel-based dispatch to minimize fan-out. Consider sharding by channel ID if horizontal scaling is required.
- Backpressure: Monitor client write queues and consider throttling or dropping stale connections if memory pressure increases.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- SSE connection drops:
  - Verify heartbeat events are received; absence indicates network issues or client closure.
  - Check SSEHandler logs for removal of closed clients.
- No messages received:
  - Confirm channelId query parameter is present and valid in /api/chat/stream.
  - Ensure WebUIProvider is registered with Router and SSEHandler is active.
- Stuck AI thinking:
  - Call /api/chat/stop with the correct channelId; verify StreamCancellationManager.CancelStream returns true and "stopped" event is emitted.
- Frontend reconnection:
  - ChatView closes and retries on error; confirm addEventListener registrations for "message", "streaming", "history", "tool", "permission", "queue_status", "file".
- Access control:
  - Enable WebSecurity and configure allow/deny lists if IP-based restrictions are required.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [WebUIProvider.cs:317-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L317-L333)
- [ChatView.cs:1157-1161](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1157-L1161)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)

## Conclusion
The real-time communication stack combines SSE for server-to-client push with IM integration and a cancellation manager for long-running AI streams. SSEHandler provides robust client lifecycle management and dispatch, WebUIProvider buffers and emits streaming updates, and StreamCancellationManager ensures graceful termination. Together with ChatController endpoints and ChatView reconnection logic, the system delivers responsive, event-driven messaging with clear operational hooks for monitoring and troubleshooting.
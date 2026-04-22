# Real-time Communication & SSE

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [permission-system.md](file://docs/en/permission-system.md)
- [security.md](file://docs/en/security.md)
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
This document explains the real-time communication and Server-Sent Events (SSE) implementation in the project. It focuses on the SSEHandler class, event streaming mechanisms, client-server communication patterns, and how real-time updates are pushed to connected clients. It also covers event subscription management, connection lifecycle handling, event types, message formatting, error recovery strategies, and connection pooling. Practical examples demonstrate building live dashboards, real-time chat updates, progress notifications, and system status monitoring. Browser compatibility, fallback mechanisms, connection timeout handling, performance optimization for high-frequency updates, security considerations for real-time endpoints, and scaling strategies for multiple concurrent connections are addressed.

## Project Structure
The real-time subsystem spans several layers:
- Web host and routing orchestrate HTTP requests and SSE handoff.
- The SSE handler manages persistent connections, heartbeats, and event broadcasting.
- The chat controller exposes SSE and related APIs.
- The chat system and broadcast channels manage message persistence and subscriptions.
- The frontend uses EventSource to subscribe to SSE streams and process events.

```mermaid
graph TB
subgraph "Web Layer"
WH["WebHost<br/>HTTP Listener"]
RT["Router<br/>Route Matching"]
CC["ChatController<br/>/api/chat/stream"]
end
subgraph "SSE Layer"
SH["SSEHandler<br/>Connection Manager"]
SC["SSEClient<br/>Per-Client Writer"]
end
subgraph "Domain Layer"
CS["ChatSystem<br/>Sessions & Channels"]
BC["BroadcastChannel<br/>Subscriptions"]
CM["ChatMessage<br/>Message Model"]
end
subgraph "Frontend"
FE["ChatView<br/>EventSource + Handlers"]
end
WH --> RT --> CC --> SH
SH --> SC
CS --> BC --> CM
FE --> CC
```

**Diagram sources**
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

**Section sources**
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Core Components
- SSEHandler: Manages SSE connections, heartbeats, and broadcasting to users, channels, or all clients. Implements connection lifecycle hooks and safe removal on errors.
- SSEClient: Encapsulates a single client’s response stream, serializing events and flushing output safely.
- ChatController: Exposes the SSE endpoint and related chat APIs (/api/chat/stream, /api/chat/history, etc.).
- Router: Routes requests and delegates SSE to the shared SSEHandler instance.
- WebHost: Starts/stops the HTTP listener and handles incoming requests asynchronously.
- ChatSystem and BroadcastChannel: Provide message persistence and subscription semantics for broadcast-style updates.
- Frontend EventSource: Subscribes to SSE streams, registers handlers for event types, and reconnects on errors.

Key responsibilities:
- SSEHandler: connection registration/removal, heartbeat, send-to-user/channel/all, history delivery, client enumeration.
- SSEClient: event serialization, flush, close, closed-state guard.
- ChatController: parse query parameters, delegate to Router for SSE, serve historical messages.
- Router: route matching, SSE delegation, 404/500 handling.
- WebHost: listener lifecycle, per-request task dispatch.
- Frontend: EventSource lifecycle, event handlers, reconnect policy.

**Section sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [SSEHandler.cs:256-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L256-L317)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)
- [ChatSystem.cs:28-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Architecture Overview
The SSE pipeline integrates HTTP routing, SSE handling, and domain-driven message management.

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant FE as "ChatView (EventSource)"
participant WH as "WebHost"
participant RT as "Router"
participant CC as "ChatController"
participant SH as "SSEHandler"
participant SC as "SSEClient"
participant CS as "ChatSystem"
Client->>FE : Open page and call connectSSE()
FE->>CC : GET /api/chat/stream?channelId=...
CC->>RT : Route match and forward
RT->>SH : HandleSSE(context, userId, channelId)
SH->>SC : Create SSEClient and register
SH-->>FE : 200 text/event-stream + " : connected"
loop Heartbeat
SH->>SC : SendEvent("heartbeat", {timestamp})
end
CS-->>SH : Domain events (e.g., broadcast/system notifications)
SH->>SC : SendEvent("history"|"message"|"streaming"|"tool"|"permission", payload)
SC-->>FE : Event stream delivered to client
note over FE,SC : Client reconnects on error with backoff
```

**Diagram sources**
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [ChatSystem.cs:28-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L343)

## Detailed Component Analysis

### SSEHandler: Connection and Broadcasting
- Responsibilities:
  - Manage a thread-safe list of SSEClient instances.
  - Periodic heartbeat to keep connections alive and detect dead sockets.
  - Dispatch events to users, channels, or all clients.
  - Provide history delivery to a specific client.
  - Expose connection count and lookup helpers.
  - Dispose and cleanup resources on shutdown.
- Threading and synchronization:
  - Uses a lock to protect the client list and enumerations.
  - Heartbeat timer runs independently to avoid blocking I/O.
- Event delivery:
  - Serializes payload to JSON with camelCase property naming.
  - Writes SSE-formatted lines and flushes the response stream.
  - Catches exceptions during write and marks client as closed.

```mermaid
classDiagram
class SSEHandler {
-ILogger _logger
-SSEClient[] _clients
-object _lock
-Timer _heartbeatTimer
-bool _disposed
+event OnConnected
+event OnDisconnected
+HandleSSERequest(context, userId, channelId) Task
-SendHeartbeat(state) void
+SendToUserAsync(userId, eventType, data) Task
+SendToChannelAsync(channelId, eventType, data) Task
+SendToAllAsync(eventType, data) Task
+SendHistoryAsync(client, messages, requestUserId) Task
+ClientCount int
+GetClient(userId) SSEClient?
+Dispose() void
-RemoveClient(client) void
}
class SSEClient {
+Guid UserId
+Guid? ChannelId
+HttpListenerResponse Response
-object _lock
-bool _isClosed
+SendEvent(eventType, data) void
+SendEventAsync(eventType, data) Task
+Close() void
+bool IsClosed
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [SSEHandler.cs:256-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L256-L317)

**Section sources**
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [SSEHandler.cs:183-205](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L205)
- [SSEHandler.cs:207-224](file://src/SiliconLife.Default/Web/SSEHandler.cs#L207-L224)
- [SSEHandler.cs:226-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L226-L251)
- [SSEHandler.cs:256-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L256-L317)

### SSEClient: Per-Connection Writer
- Ensures thread-safe writes to the underlying response stream.
- Prevents writes to closed connections.
- Serializes data to JSON and emits SSE-formatted event lines.

**Section sources**
- [SSEHandler.cs:274-298](file://src/SiliconLife.Default/Web/SSEHandler.cs#L274-L298)
- [SSEHandler.cs:300-315](file://src/SiliconLife.Default/Web/SSEHandler.cs#L300-L315)

### ChatController: SSE Endpoint and History
- Parses channelId from query string and delegates to Router for SSE handling.
- Exposes additional endpoints for conversations, messages, history, and sending messages.
- Uses ServiceLocator to access ChatSystem and IM provider.

```mermaid
sequenceDiagram
participant FE as "Frontend"
participant CC as "ChatController"
participant RT as "Router"
participant SH as "SSEHandler"
FE->>CC : GET /api/chat/stream?channelId=...
CC->>RT : HandleSSE(context, userId, channelId)
alt Handler exists
RT->>SH : HandleSSERequest(context, userId, channelId)
SH-->>FE : 200 text/event-stream
else Not configured
RT-->>FE : 404 Not Found
end
```

**Diagram sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [ChatController.cs:270-317](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L270-L317)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)

### Router and WebHost: Request Orchestration
- Router registers routes and delegates SSE to SSEHandler.
- WebHost starts/stops the HTTP listener and dispatches requests asynchronously.

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)

### ChatSystem and BroadcastChannel: Subscription and Persistence
- ChatSystem orchestrates sessions and broadcast channels.
- BroadcastChannel tracks subscriptions and pending messages for each subscriber.
- ChatMessage defines the message model, roles, and token usage metadata.

```mermaid
classDiagram
class ChatSystem {
-ITimeStorage _storage
-Dictionary~Guid, SessionBase~ _sessions
-Dictionary~Guid, BroadcastChannel~ _broadcastChannels
+GetOrCreateBroadcastChannel(channelId, name) BroadcastChannel
+Broadcast(senderId, channelId, content) void
+GetPendingBroadcasts(beingId) ChatMessage[]
}
class BroadcastChannel {
-ITimeStorage _storage
-string _storageKey
-Dictionary~Guid, DateTime~ _subscriptions
+AddMessage(message) void
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+GetSubscriptionTime(beingId) DateTime?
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
ChatSystem --> BroadcastChannel : "manages"
BroadcastChannel --> ChatMessage : "stores/pulls"
```

**Diagram sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

**Section sources**
- [ChatSystem.cs:28-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L343)
- [BroadcastChannel.cs:98-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L98-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

### Frontend EventSource: Client-Side SSE Consumption
- Creates an EventSource with the SSE endpoint URL.
- Registers listeners for event types: history, message, streaming, tool, permission.
- Implements automatic reconnection on error with exponential backoff.
- Parses JSON payloads and updates UI accordingly.

```mermaid
flowchart TD
Start(["connectSSE()"]) --> CheckES["Check existing EventSource"]
CheckES --> |Exists| CloseES["Close previous EventSource"]
CheckES --> ValidateSession["Validate currentSessionId"]
ValidateSession --> |Invalid| End(["Exit"])
ValidateSession --> BuildURL["Build URL with channelId"]
BuildURL --> NewES["new EventSource(url)"]
NewES --> OnOpen["onopen: log connected"]
NewES --> OnError["onerror: log error, close ES, setTimeout(connectSSE, 3000)"]
NewES --> AddListeners["addEventListener for 'history','message','streaming','tool','permission'"]
AddListeners --> End
```

**Diagram sources**
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatView.cs:912-926](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L912-L926)
- [ChatView.cs:928-963](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L963)
- [ChatView.cs:965-1009](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L965-L1009)
- [ChatView.cs:1011-1017](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1011-L1017)
- [ChatView.cs:1019-1041](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1019-L1041)
- [ChatView.cs:1043-1060](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1043-L1060)

**Section sources**
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatView.cs:912-926](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L912-L926)
- [ChatView.cs:928-963](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L963)
- [ChatView.cs:965-1009](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L965-L1009)
- [ChatView.cs:1011-1017](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1011-L1017)
- [ChatView.cs:1019-1041](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1019-L1041)
- [ChatView.cs:1043-1060](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1043-L1060)

## Dependency Analysis
- SSEHandler depends on:
  - SSEClient for per-connection writes.
  - Logger for diagnostics.
  - Timer for periodic heartbeat.
- ChatController depends on:
  - Router for SSE delegation.
  - ServiceLocator for ChatSystem and IM provider.
- Router depends on:
  - SSEHandler for SSE handling.
  - Controller factories for route mapping.
- WebHost depends on:
  - Router for request handling.
  - HttpListener for network I/O.
- Frontend depends on:
  - EventSource API for SSE consumption.

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CC["ChatController"]
RT --> SH["SSEHandler"]
SH --> SC["SSEClient"]
CC --> CS["ChatSystem"]
CS --> BC["BroadcastChannel"]
BC --> CM["ChatMessage"]
FE["Frontend (EventSource)"] --> CC
```

**Diagram sources**
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [ChatSystem.cs:28-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

**Section sources**
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [ChatSystem.cs:28-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L28-L343)
- [BroadcastChannel.cs:22-140](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L140)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

## Performance Considerations
- Connection pooling and concurrency:
  - SSEHandler maintains a single-thread-safe list of clients guarded by a lock. For very high concurrency, consider partitioning clients by user/channel to reduce contention.
  - Heartbeat interval is fixed; tune to balance liveness detection and CPU usage.
- Backpressure and batching:
  - Emitting frequent small events increases overhead. Batch messages when appropriate and emit larger payloads less frequently.
- Serialization cost:
  - JSON serialization occurs per event. Consider pre-serializing stable payloads or caching serialized forms for repeated events.
- Network buffering:
  - Ensure response stream is flushed after each event. For high-frequency updates, consider tuning OS-level buffers and keep-alive settings.
- Memory footprint:
  - History delivery clones message data into anonymous objects. For long histories, consider streaming partial payloads or limiting history size.
- Scalability:
  - SSEHandler is single-instance. To scale horizontally, front with a load balancer and sticky sessions, or introduce a pub/sub broker and fan-out to multiple SSEHandler instances.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Connection drops unexpectedly:
  - SSEHandler periodically sends heartbeat events. If the client does not receive heartbeats, it may disconnect. Verify network stability and firewall rules.
- Frequent reconnections:
  - Frontend retries with a fixed delay. Confirm SSE endpoint availability and absence of server-side exceptions.
- No events received:
  - Ensure the correct channelId is passed and SSEHandler has registered the client. Check SSEHandler logs for connection/disconnection events.
- Slow or blocked writes:
  - SSEClient swallows write exceptions and marks the client closed. Investigate backend throughput and client responsiveness.
- Permission prompts flooding:
  - The permission event type triggers user prompts. Review permission policies and caching strategies.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [ChatView.cs:900-904](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L900-L904)
- [SSEHandler.cs:274-298](file://src/SiliconLife.Default/Web/SSEHandler.cs#L274-L298)
- [security.md:168-215](file://docs/en/security.md#L168-L215)

## Conclusion
The SSE implementation provides a robust foundation for real-time updates. SSEHandler centralizes connection management, broadcasting, and lifecycle handling, while the frontend consumes events via EventSource with built-in reconnection. The chat system and broadcast channels integrate domain semantics for subscriptions and message persistence. With careful tuning of heartbeat intervals, serialization, and batching, the system can sustain high-frequency updates. For horizontal scaling, adopt sticky sessions or a pub/sub architecture. Security and permission systems complement real-time endpoints by gating access and prompting users when necessary.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Event Types and Payloads
- heartbeat: periodic liveness signal with timestamp.
- history: initial message history for a session.
- message: individual chat message with sender, content, and token metrics.
- streaming: incremental content updates for long-running responses.
- tool: tool invocation results and context.
- permission: permission request prompts for user decisions.

**Section sources**
- [SSEHandler.cs:59](file://src/SiliconLife.Default/Web/SSEHandler.cs#L59)
- [SSEHandler.cs:183-205](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L205)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)
- [ChatView.cs:928-963](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L928-L963)
- [ChatView.cs:965-1009](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L965-L1009)
- [ChatView.cs:1011-1017](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1011-L1017)

### Browser Compatibility and Fallbacks
- EventSource is widely supported in modern browsers. For older environments, consider polyfills or WebSocket fallbacks.
- SSE requires same-origin by default; cross-origin access is controlled via CORS headers set by SSEHandler.

**Section sources**
- [SSEHandler.cs:71-74](file://src/SiliconLife.Default/Web/SSEHandler.cs#L71-L74)
- [ChatView.cs:895](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L895)

### Security Considerations for Real-time Endpoints
- CORS: Access-Control-Allow-Origin is set broadly; restrict origins in production deployments.
- Authentication: Ensure userId and channelId are validated against the current session and permissions.
- Authorization: Gate access to channels and sensitive broadcasts using permission checks.
- Rate limiting: Limit the rate of events per client to prevent abuse.
- Auditing: Log SSE connection events and errors for monitoring and incident response.

**Section sources**
- [SSEHandler.cs:71-74](file://src/SiliconLife.Default/Web/SSEHandler.cs#L71-L74)
- [WebSecurity.cs:34-38](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L38)
- [permission-system.md:139-222](file://docs/en/permission-system.md#L139-L222)
- [security.md:168-215](file://docs/en/security.md#L168-L215)

### Practical Examples

- Live dashboards:
  - Emit periodic metrics as SSE events. Use heartbeat to maintain liveness and reconnection on errors.
- Real-time chat updates:
  - Subscribe to a channel-specific SSE stream. Handle message, streaming, and tool events to render dynamic UI updates.
- Progress notifications:
  - Stream incremental progress events and update progress bars or counters.
- System status monitoring:
  - Broadcast system alerts to all users via broadcast channels and deliver pending notifications on connect.

[No sources needed since this section provides general guidance]
# WebSocket APIs

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [api-reference.md](file://docs/en/api-reference.md)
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
This document describes the real-time communication capabilities of the system with a focus on Server-Sent Events (SSE) for live updates. The repository implements a streaming chat experience via SSE, with a dedicated endpoint that pushes events to connected clients. While WebSocket is not present in the analyzed codebase, the SSE implementation provides a robust foundation for real-time updates and can serve as the basis for future WebSocket integration.

## Project Structure
The real-time features are centered around:
- A routing layer that registers the SSE endpoint
- An SSE handler that manages client connections and event broadcasting
- A chat controller that exposes the SSE endpoint and related chat endpoints
- A chat view that demonstrates client-side SSE consumption and reconnection logic

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Registers routes"]
ChatController["ChatController<br/>Handles /api/chat/stream"]
SSEHandler["SSEHandler<br/>Manages SSE connections"]
SSEClient["SSEClient<br/>Per-client connection"]
ChatView["ChatView<br/>Client JS consumes SSE"]
end
subgraph "Core"
ChatSystem["ChatSystem<br/>Generates events"]
end
Router --> ChatController
ChatController --> SSEHandler
SSEHandler --> SSEClient
ChatSystem --> SSEHandler
ChatView --> ChatController
```

**Diagram sources**
- [Router.cs:32-44](file://src/SiliconLife.App/Web/Router.cs#L32-L44)
- [ChatController.cs:52-54](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L52-L54)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

**Section sources**
- [Router.cs:32-44](file://src/SiliconLife.App/Web/Router.cs#L32-L44)
- [ChatController.cs:52-54](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L52-L54)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

## Core Components
- SSEHandler: Maintains a collection of SSEClient connections, sends heartbeat events, and broadcasts events to users or channels. It supports sending history to new clients and exposes counts and lookup helpers.
- SSEClient: Wraps a single client connection, serializing JSON events and flushing output safely.
- Router: Registers the SSE endpoint and delegates SSE handling to the shared SSEHandler instance.
- ChatController: Exposes the SSE endpoint and other chat endpoints; the SSE handler is invoked with the current user ID and optional channel ID.
- ChatView: Demonstrates client-side SSE consumption, including event listeners for history, message, streaming, tool, and permission events, plus automatic reconnection logic.

Key responsibilities:
- Connection establishment: Clients connect to the SSE endpoint with optional channel ID query parameter.
- Event delivery: The server emits events such as heartbeat, history, message, streaming, tool, and permission.
- Client reconnection: The client-side script attempts to reconnect after errors with a delay.

**Section sources**
- [SSEHandler.cs:26-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L182)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

## Architecture Overview
The SSE architecture follows a publish-subscribe model:
- Router registers the SSE endpoint and delegates to SSEHandler.
- SSEHandler maintains a thread-safe list of SSEClient instances.
- ChatSystem generates events that are pushed to SSEHandler, which forwards them to matching clients.
- Clients receive events via the browser’s EventSource and update the UI accordingly.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant SSE as "SSEHandler"
participant Client as "SSEClient"
participant Core as "ChatSystem"
Browser->>Router : GET /api/chat/stream?channelId=...
Router->>ChatCtrl : Route to SSE handler
ChatCtrl->>SSE : HandleSSE(context, userId, channelId)
SSE->>Client : Create SSEClient and add to pool
SSE-->>Browser : 200 OK, text/event-stream
SSE->>Client : Send "connected" initial event
loop Heartbeat
SSE->>Client : Send "heartbeat" event
end
Core-->>SSE : Emit "history", "message", "streaming", "tool", "permission"
SSE-->>Browser : Push SSE events
Browser-->>SSE : Connection closed or error
SSE->>Client : Remove client and cleanup
```

**Diagram sources**
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Detailed Component Analysis

### SSEHandler and SSEClient
- SSEHandler manages a thread-safe list of clients, periodically sends heartbeat events, and supports targeted broadcasting to users or channels.
- SSEClient encapsulates per-connection state, serializes events to SSE format, and handles closing connections safely.

```mermaid
classDiagram
class SSEHandler {
+event OnConnected
+event OnDisconnected
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendToAllAsync(eventType, data)
+SendHistoryAsync(client, messages, requestUserId, sessionMembers)
+ClientCount
+GetClient(userId)
+Dispose()
}
class SSEClient {
+UserId
+ChannelId
+SendEvent(eventType, data)
+SendEventAsync(eventType, data)
+Close()
+IsClosed
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)

**Section sources**
- [SSEHandler.cs:26-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L182)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)

### Router and SSE Endpoint Registration
- Router registers the SSE endpoint and delegates to SSEHandler via a shared instance.
- It also handles general routing and initialization redirects.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialization state"]
CheckInit --> RouteMatch{"Route matches /api/chat/stream?"}
RouteMatch --> |Yes| Delegate["Delegate to SSEHandler.HandleSSERequest"]
RouteMatch --> |No| ContinueRouting["Continue normal routing"]
Delegate --> SetupHeaders["Set SSE headers and create SSEClient"]
SetupHeaders --> Connected["Send 'connected' event"]
Connected --> Loop["Periodic heartbeat and event loop"]
Loop --> Cleanup["Remove client on close/error"]
```

**Diagram sources**
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [Router.cs:32-44](file://src/SiliconLife.App/Web/Router.cs#L32-L44)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)

### ChatController SSE Handling
- The controller extracts the optional channel ID from the query string and invokes the router’s SSE handler with the current user ID and optional channel ID.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Client->>Ctrl : GET /api/chat/stream?channelId=...
Ctrl->>Ctrl : Parse channelId
Ctrl->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : HandleSSERequest(...)
SSE-->>Client : text/event-stream
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)

**Section sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)

### Client-Side SSE Consumption (JavaScript)
- The client establishes an EventSource connection to the SSE endpoint, listens for multiple event types, and implements automatic reconnection on errors.
- Event types observed in the client code include history, message, streaming, tool, and permission.

```mermaid
sequenceDiagram
participant JS as "Client JS"
participant ES as "EventSource"
participant Server as "SSEHandler"
JS->>ES : new EventSource("/api/chat/stream?channelId=...")
ES-->>JS : onopen -> fetch permission state
ES-->>JS : addEventListener("history")
ES-->>JS : addEventListener("message")
ES-->>JS : addEventListener("streaming")
ES-->>JS : addEventListener("tool")
ES-->>JS : addEventListener("permission")
ES-->>JS : onerror -> setTimeout(connectSSE, 3000)
Server-->>ES : heartbeat events periodically
```

**Diagram sources**
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)
- [ChatView.cs:1221-1240](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1221-L1240)

**Section sources**
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)
- [ChatView.cs:1221-1240](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1221-L1240)

## Dependency Analysis
- Router depends on SSEHandler for SSE handling.
- ChatController depends on Router for SSE delegation and on the service locator for user identity.
- SSEHandler depends on the logging infrastructure and uses thread-safe collections.
- Client-side JS depends on the browser’s EventSource API and the server’s SSE endpoint.

```mermaid
graph LR
Router["Router"] --> SSEHandler["SSEHandler"]
ChatController["ChatController"] --> Router
ChatController --> SSEHandler
SSEHandler --> SSEClient["SSEClient"]
ChatView["ChatView (JS)"] --> ChatController
```

**Diagram sources**
- [Router.cs:204-231](file://src/SiliconLife.App/Web/Router.cs#L204-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

**Section sources**
- [Router.cs:204-231](file://src/SiliconLife.App/Web/Router.cs#L204-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

## Performance Considerations
- Heartbeat interval: The server sends periodic heartbeat events to keep connections alive and detect dead clients. Tune the interval based on expected traffic and latency.
- Broadcasting overhead: Sending events to all clients scales with the number of connections. Consider channel-based targeting to reduce unnecessary fan-out.
- Client-side buffering: The client caches messages and renders them efficiently; ensure the UI remains responsive under high event rates.
- Concurrency: SSEHandler uses a lock to protect the client list and performs asynchronous sends per client. Keep event payloads small to minimize serialization and network overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Connection drops: The client automatically retries after an error. Verify SSE headers and CORS settings if the connection fails to establish.
- No events received: Confirm the channel ID query parameter matches the intended session and that SSEHandler has active clients.
- Heartbeat not received: Check the heartbeat timer and ensure SSEHandler is instantiated and not disposed prematurely.
- Client cleanup: If a client disconnects abruptly, SSEHandler removes it from the pool; monitor logs for disconnection events.

**Section sources**
- [ChatView.cs:1274-1278](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1274-L1278)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [SSEHandler.cs:111-119](file://src/SiliconLife.App/Web/SSEHandler.cs#L111-L119)

## Conclusion
The system provides a solid SSE-based real-time chat experience with heartbeat-driven connection health, targeted broadcasting, and a resilient client-side reconnection strategy. While WebSocket is not implemented in the analyzed codebase, the SSE infrastructure offers a strong foundation for future enhancements and can be extended to support bidirectional messaging if needed.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Endpoints and Event Types
- Endpoint: GET /api/chat/stream
  - Purpose: Establish an SSE stream for real-time chat updates.
  - Query parameters:
    - channelId (optional): Session/channel identifier for scoped updates.
  - Typical events emitted:
    - history: Initial message history for the session.
    - message: New chat message for the session.
    - streaming: Chunked AI response content.
    - tool: Tool invocation or result updates.
    - permission: Permission request or response updates.
    - heartbeat: Periodic keepalive event.

- Related endpoints (for completeness):
  - GET /chat: Returns the chat interface page.
  - GET /api/chat/conversations: Returns active chat sessions.
  - GET /api/chat/messages: Returns messages for a given session.
  - GET /api/chat/history: Returns global chat history records.
  - POST /api/chat/send: Sends a message to a session.
  - POST /api/chat/stop: Stops an ongoing AI response.
  - POST /api/chat/upload: Uploads a file to a session.

**Section sources**
- [api-reference.md:33-131](file://docs/en/api-reference.md#L33-L131)
- [ChatController.cs:52-79](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L52-L79)
- [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)

### Client Implementation Examples
- JavaScript (EventSource):
  - Connect to the SSE endpoint with optional channelId.
  - Listen for history, message, streaming, tool, and permission events.
  - Implement onerror to retry connection after a delay.
  - Example references:
    - [ChatView.cs:1251-1283](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1283)
    - [ChatView.cs:1221-1240](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1221-L1240)

- Python (requests with streaming):
  - Use a streaming HTTP client to read SSE events line-by-line.
  - Parse event and data lines to reconstruct JSON payloads.
  - Reconnect on timeout or connection errors.

- Java (OkHttp with SSE):
  - Subscribe to the SSE endpoint and parse incoming events.
  - Maintain a background thread to handle reconnections and event dispatch.

- Go (net/http with SSE):
  - Implement an HTTP client that reads Server-Sent Events.
  - Handle event parsing and maintain a persistent connection with exponential backoff.

[No sources needed since this section provides general guidance]
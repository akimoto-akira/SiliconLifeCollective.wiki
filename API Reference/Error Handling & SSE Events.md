# Error Handling & SSE Events

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [api-reference.md](file://docs/en/api-reference.md)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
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
This document provides comprehensive guidance for API error handling patterns and Server-Sent Events (SSE) implementation in the project. It documents the standardized error response format, common error codes, and the SSE event types used for chat streaming and status updates. It also covers connection lifecycle, reconnection strategies, event filtering, and client-side implementation patterns for robust streaming experiences.

## Project Structure
The error handling and SSE capabilities span several layers:
- Web routing and controllers orchestrate requests and delegate SSE handling to a shared handler.
- The SSE handler manages connections, heartbeats, and broadcasting events to users and channels.
- The API reference documents standardized error responses and SSE event semantics.
- Client-side views demonstrate SSE event consumption and reconnection logic.

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
CC["ChatController"]
V["ChatView (JS)"]
end
subgraph "SSE Infrastructure"
SH["SSEHandler"]
SC["SSEClient"]
end
subgraph "Documentation"
AR["api-reference.md"]
end
R --> CC
CC --> SH
SH --> SC
V --> |"EventSource"| SH
AR --> |"Error & SSE specs"| V
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)
- [api-reference.md:404-470](file://docs/en/api-reference.md#L404-L470)

**Section sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)
- [api-reference.md:404-470](file://docs/en/api-reference.md#L404-L470)

## Core Components
- SSEHandler: Centralized SSE manager that maintains client connections, sends heartbeats, and broadcasts events to users or channels.
- SSEClient: Encapsulates a single client connection, serializing and sending events.
- ChatController: Routes SSE requests to the shared SSE handler and handles other chat endpoints.
- Router: Route matching and error responses for non-SSE endpoints.
- API Reference: Documents standardized error response format and SSE event semantics.

Key responsibilities:
- Standardized error responses with code, message, and details.
- SSE event types for chat streaming and status updates.
- Heartbeat mechanism and connection lifecycle management.
- Client-side reconnection and event filtering patterns.

**Section sources**
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [api-reference.md:404-470](file://docs/en/api-reference.md#L404-L470)

## Architecture Overview
The SSE architecture integrates routing, controller delegation, and a shared SSE handler. The client connects via EventSource and receives structured events. Heartbeats keep connections alive, and the handler removes closed connections.

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant Router as "Router"
participant Controller as "ChatController"
participant Handler as "SSEHandler"
participant ClientConn as "SSEClient"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>Controller : Route matched
Controller->>Handler : HandleSSERequest(context, userId, channelId)
Handler->>ClientConn : Create SSEClient
Handler-->>Client : 200 text/event-stream<br/>connected heartbeat
loop While connection open
Handler->>ClientConn : SendEvent("heartbeat", {timestamp})
ClientConn-->>Client : event : heartbeat
end
note over Handler,ClientConn : On close/remove client
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

## Detailed Component Analysis

### SSEHandler and SSEClient
SSEHandler manages a collection of SSEClient instances, periodically sending heartbeats and broadcasting events. SSEClient serializes event data and writes to the response stream, marking itself closed on failures.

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
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)

**Section sources**
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)

### ChatController SSE Routing
ChatController delegates SSE requests to the Router, which forwards to SSEHandler. It also exposes other chat endpoints and handles errors by returning appropriate status codes.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant Router as "Router"
participant Handler as "SSEHandler"
Client->>Controller : GET /api/chat/stream
Controller->>Router : HandleSSE(context, userId, channelId)
alt SSE handler available
Router->>Handler : HandleSSERequest(...)
Handler-->>Client : 200 text/event-stream
else SSE handler missing
Router-->>Client : 404 Not Found
end
```

**Diagram sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)

**Section sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)

### Client-Side SSE Consumption and Reconnection
The ChatView demonstrates connecting via EventSource, listening to multiple event types, handling errors, and implementing automatic reconnection with a delay.

```mermaid
flowchart TD
Start(["Connect SSE"]) --> CreateES["new EventSource(url)"]
CreateES --> OnOpen["onopen: log connected"]
CreateES --> OnError["onerror: log error,<br/>close EventSource,<br/>schedule reconnect after delay"]
CreateES --> AddListeners["addEventListener('history'|'message'|'streaming'|'tool'|...)"]
OnError --> ReconnectDelay["setTimeout(connectSSE, 3000)"]
ReconnectDelay --> CreateES
AddListeners --> ProcessEvents["Parse event.data and update UI"]
ProcessEvents --> WaitNext["Wait for next event"]
WaitNext --> AddListeners
```

**Diagram sources**
- [ChatView.cs:878-909](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L909)

**Section sources**
- [ChatView.cs:878-909](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L909)

### Standardized Error Response Format
The API reference defines a consistent error envelope with code, message, and details fields. Common error codes include PERMISSION_DENIED (403), NOT_FOUND (404), VALIDATION_ERROR (400), INTERNAL_ERROR (500), and SERVICE_UNAVAILABLE (503).

```mermaid
flowchart TD
ReqStart(["HTTP Request"]) --> Route["Route match"]
Route --> |Matched| Controller["Controller action"]
Route --> |Not matched| NotFound["404 Not Found"]
Controller --> TryAction["Execute action"]
TryAction --> Ok["2xx success"]
TryAction --> |Exception| BuildErr["Build error envelope:<br/>{ error: { code, message, details } }"]
BuildErr --> RespErr["Return error response"]
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:47-63](file://src/SiliconLife.Default/Web/Controller.cs#L47-L63)
- [api-reference.md:404-427](file://docs/en/api-reference.md#L404-L427)

**Section sources**
- [api-reference.md:404-427](file://docs/en/api-reference.md#L404-L427)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:47-63](file://src/SiliconLife.Default/Web/Controller.cs#L47-L63)

### SSE Event Types for Chat Streaming and Status Updates
The API reference documents SSE event types for chat streaming and status updates. The client-side implementation listens for multiple event types and reacts accordingly.

- Chat events: chunk, tool_call, complete, error
- Being status events: generic status updates
- Additional events: heartbeat, history

Client-side handlers parse event.data and branch on event.type to render UI updates, tool execution notifications, or completion signals.

**Section sources**
- [api-reference.md:430-470](file://docs/en/api-reference.md#L430-L470)
- [ChatView.cs:861-909](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L861-L909)

### SSE Connection Management and Heartbeats
SSEHandler periodically sends heartbeat events to keep connections alive and remove closed clients. It supports targeted delivery to users, channels, or all clients.

```mermaid
sequenceDiagram
participant Timer as "Heartbeat Timer"
participant Handler as "SSEHandler"
participant Client as "SSEClient"
Timer->>Handler : Tick
Handler->>Handler : Copy clients under lock
loop For each client
Handler->>Client : SendEvent("heartbeat", {timestamp})
alt Client closed or exception
Handler->>Handler : RemoveClient(client)
end
end
```

**Diagram sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [SSEHandler.cs:110-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L110-L118)

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [SSEHandler.cs:110-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L110-L118)

### Event Filtering and Targeted Delivery
SSEHandler supports filtering by user ID and channel ID, enabling targeted event delivery. This allows broadcasting to specific users or channels while maintaining scalability.

**Section sources**
- [SSEHandler.cs:120-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L160)

### Client-Side Implementation Patterns
Robust client implementations should:
- Connect via EventSource and listen for multiple event types.
- Implement exponential backoff or fixed-delay reconnection on onerror.
- Parse event.data and branch on event.type to handle streaming chunks, tool execution, completion, and errors.
- Maintain connection state and gracefully degrade when connectivity is lost.

The ChatView demonstrates these patterns with explicit listeners and a reconnect strategy.

**Section sources**
- [ChatView.cs:878-909](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L909)

### Robustness Against AI Client Failures
The AI subsystem includes logic to detect connection errors and recover by falling back to a global configuration, returning a failed response that downstream systems can propagate.

**Section sources**
- [ContextManager.cs:1246-1269](file://src/SiliconLife.Core/AI/ContextManager.cs#L1246-L1269)

## Dependency Analysis
The following diagram shows key dependencies among components involved in SSE and error handling.

```mermaid
graph LR
Router["Router"] --> ChatController["ChatController"]
ChatController --> SSEHandler["SSEHandler"]
SSEHandler --> SSEClient["SSEClient"]
ChatView["ChatView (JS)"] --> |"EventSource"| SSEHandler
api_ref["api-reference.md"] --> ChatView
Router --> Controller["Controller"]
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)
- [api-reference.md:404-470](file://docs/en/api-reference.md#L404-L470)

**Section sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:25-351](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L351)
- [api-reference.md:404-470](file://docs/en/api-reference.md#L404-L470)

## Performance Considerations
- Heartbeat interval: The current implementation sends heartbeats every 15 seconds. Adjust based on expected connection stability and server load.
- Event serialization: SSEHandler serializes JSON per event; batch or throttle events if throughput is high.
- Connection cleanup: Ensure closed connections are removed promptly to prevent resource leaks.
- Client backpressure: On the client, debounce UI updates during high-frequency streaming to reduce rendering overhead.

## Troubleshooting Guide
Common issues and resolutions:
- SSE connection closes unexpectedly:
  - Verify heartbeat delivery and client-side error handling.
  - Confirm the server removes closed clients and fires disconnection events.
- 404 Not Found for SSE:
  - Ensure the Router has a registered SSE route and a shared SSE handler is configured.
- Client fails to reconnect:
  - Implement a retry loop with backoff and ensure the URL includes required query parameters (e.g., channelId).
- Error responses:
  - Validate the standardized error envelope structure and ensure the correct HTTP status code is returned.

**Section sources**
- [SSEHandler.cs:110-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L110-L118)
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [ChatView.cs:900-904](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L900-L904)

## Conclusion
The project implements a robust SSE infrastructure with centralized connection management, heartbeats, and targeted event delivery. The API reference standardizes error responses and documents SSE event semantics. Client-side consumption patterns demonstrate reliable reconnection and event filtering. Together, these components enable scalable, real-time communication with clear error handling and graceful degradation strategies.
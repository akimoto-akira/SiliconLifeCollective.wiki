# Real-time Communication

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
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
This document explains the real-time communication capabilities of the platform, focusing on Server-Sent Events (SSE) for live message delivery to web clients. It covers how SSE connections are established and maintained, how events are handled and routed, and how the system supports high-volume chat scenarios. It also documents security mechanisms, authentication requirements, and practical guidance for building robust real-time experiences.

## Project Structure
The real-time stack spans several layers:
- Web hosting and routing orchestrate SSE endpoints and HTTP routes.
- The SSE handler manages persistent connections and event broadcasting.
- The IM provider integrates SSE with the chat system and streams AI responses.
- The chat system persists and retrieves messages, and supports broadcast channels.
- Frontend JavaScript consumes SSE events and renders updates.

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
CC["ChatController"]
WS["WebSecurity"]
end
subgraph "Real-time"
SSE["SSEHandler"]
WUI["WebUIProvider"]
end
subgraph "Domain"
CS["ChatSystem"]
BC["BroadcastChannel"]
end
subgraph "Frontend"
JS["ChatView (JS)"]
end
R --> CC
CC --> SSE
WUI --> SSE
SSE --> CS
CS --> BC
JS --> CC
WS -.-> R
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:70-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L70-L78)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:46-59](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L46-L59)
- [ChatView.cs:1154-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1154-L1164)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [SSEHandler.cs:25-39](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L39)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [BroadcastChannel.cs:22-41](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L41)
- [ChatView.cs:1154-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1154-L1164)

## Core Components
- SSEHandler: Manages SSE connections, heartbeat, and event broadcasting to users, channels, or all clients.
- WebUIProvider: Integrates SSE with the chat system, streams AI responses, and handles permission prompts.
- Router: Routes HTTP requests to controllers and delegates SSE handling to SSEHandler.
- ChatController: Exposes the SSE endpoint and other chat APIs.
- ChatSystem and BroadcastChannel: Persist and retrieve messages, support broadcast channels, and pending message tracking.
- Frontend ChatView: Establishes EventSource connections and listens to SSE events.

**Section sources**
- [SSEHandler.cs:25-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L118)
- [WebUIProvider.cs:45-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L78)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ChatView.cs:1154-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1154-L1164)

## Architecture Overview
The SSE architecture follows a publish-subscribe pattern:
- Clients connect to the SSE endpoint with optional channel identifiers.
- The SSE handler tracks active connections and periodically sends heartbeats.
- The IM provider publishes chat, streaming, tool, file, and queue events to channels.
- The chat system persists messages and supports broadcast channels for system-wide announcements.
- The frontend listens to events and updates the UI accordingly.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant ChatSys as "ChatSystem"
Browser->>Router : GET /api/chat/stream?channelId=...
Router->>ChatCtrl : Route request
ChatCtrl->>SSE : HandleSSERequest(userId, channelId)
SSE-->>Browser : 200 text/event-stream<br/>" : connected"
SSE->>SSE : Send heartbeat "heartbeat"
Provider->>ChatSys : AddMessage(...)
Provider->>SSE : SendToChannelAsync(channelId, "message", payload)
SSE-->>Browser : event : message data : {...}
Browser->>ChatCtrl : POST /api/chat/send (optional)
ChatCtrl->>Provider : HandleChatMessage(...)
Provider->>SSE : SendToChannelAsync(channelId, "streaming", chunk)
SSE-->>Browser : event : streaming data : {...}
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)
- [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)

## Detailed Component Analysis

### SSEHandler: Connection Management and Broadcasting
- Maintains a thread-safe list of SSEClient instances.
- Sends periodic heartbeat events to keep connections alive and detect disconnections.
- Supports targeted broadcasts to a user, a channel, or all clients.
- Provides history delivery to newly connected clients.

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
- [SSEHandler.cs:25-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L118)
- [SSEHandler.cs:265-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L265-L325)

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)

### WebUIProvider: Event Publishing and Streaming
- Initializes SSEHandler and registers it with Router.
- Publishes chat messages, streaming chunks, tool updates, file uploads, and queue status.
- Manages permission prompts and notifies clients when streams are stopped.
- Sends historical messages to new clients upon connection.

```mermaid
sequenceDiagram
participant Provider as "WebUIProvider"
participant SSE as "SSEHandler"
participant ChatSys as "ChatSystem"
participant Client as "SSEClient"
Provider->>SSE : SendToChannelAsync(channelId, "message", payload)
SSE-->>Client : event : message data : {...}
Provider->>SSE : SendToChannelAsync(channelId, "streaming", chunk)
SSE-->>Client : event : streaming data : {...}
Provider->>SSE : SendToChannelAsync(channelId, "tool", update)
SSE-->>Client : event : tool data : {...}
Provider->>SSE : SendToChannelAsync(channelId, "file", fileMsg)
SSE-->>Client : event : file data : {...}
Provider->>SSE : SendToChannelAsync(channelId, "queue_status", status)
SSE-->>Client : event : queue_status data : {...}
Provider->>SSE : SendToChannelAsync(channelId, "stopped", reason)
SSE-->>Client : event : stopped data : {...}
Provider->>SSE : SendToAllAsync("permission", ask)
SSE-->>Client : event : permission data : {...}
```

**Diagram sources**
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:294-315](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L294-L315)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)
- [WebUIProvider.cs:369-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L369-L382)
- [WebUIProvider.cs:49-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L49-L78)

**Section sources**
- [WebUIProvider.cs:95-127](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L95-L127)
- [WebUIProvider.cs:169-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L247)
- [WebUIProvider.cs:284-292](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L284-L292)
- [WebUIProvider.cs:317-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L317-L333)
- [WebUIProvider.cs:335-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L335-L361)
- [WebUIProvider.cs:363-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L363-L382)

### Router and ChatController: Endpoint Routing and SSE Delegation
- Router registers the SSE endpoint and delegates to SSEHandler.
- ChatController extracts channel identifiers and invokes SSE handling.

```mermaid
flowchart TD
A["HTTP Request"] --> B["Router.MatchRoute()"]
B --> C{"Path == /api/chat/stream?"}
C --> |Yes| D["Router.HandleSSE(context, userId, channelId)"]
D --> E["SSEHandler.HandleSSERequest(...)"]
C --> |No| F["Other Controller"]
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

### Frontend EventSource Integration
- The frontend establishes an EventSource connection to the SSE endpoint.
- It listens to multiple event types (history, message, streaming, file, queue_status, stopped, permission).
- It reconnects automatically on errors and applies handlers per event type.

```mermaid
sequenceDiagram
participant FE as "ChatView (JS)"
participant ES as "EventSource"
FE->>ES : new EventSource("/api/chat/stream?channelId=...")
ES-->>FE : onopen
ES-->>FE : addEventListener("history", handler)
ES-->>FE : addEventListener("message", handler)
ES-->>FE : addEventListener("streaming", handler)
ES-->>FE : addEventListener("file", handler)
ES-->>FE : addEventListener("queue_status", handler)
ES-->>FE : addEventListener("stopped", handler)
ES-->>FE : addEventListener("permission", handler)
ES-->>FE : onerror -> close + retry
```

**Diagram sources**
- [ChatView.cs:1135-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1164)
- [ChatView.cs:2250-2256](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2256)

**Section sources**
- [ChatView.cs:1135-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1164)
- [ChatView.cs:2250-2256](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2256)

### Broadcast Channels and Pending Messages
- BroadcastChannel stores messages with time indexing and tracks subscriber activity.
- Pending messages are filtered to include only those posted after subscription and not yet read by the subscriber.
- ChatSystem aggregates pending broadcasts across all channels for a given being.

```mermaid
flowchart TD
A["Subscriber joins channel"] --> B["Subscribe(userId)"]
B --> C["Store subscription time"]
C --> D["AddMessage(message)"]
D --> E["LoadAllMessages()"]
E --> F{"Timestamp >= subscribedAt<br/>and not read by userId"}
F --> |Yes| G["Include in GetPendingMessages()"]
F --> |No| H["Exclude"]
```

**Diagram sources**
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ChatSystem.cs:330-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L330-L342)

**Section sources**
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ChatSystem.cs:330-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L330-L342)

## Dependency Analysis
- Router depends on SSEHandler via a shared instance.
- ChatController delegates SSE handling to Router.
- WebUIProvider creates and owns SSEHandler and registers it with Router.
- SSEHandler interacts with ChatSystem to send history and broadcast events.
- Frontend relies on SSEHandler to emit events consumed by EventSource.

```mermaid
graph LR
Router --> SSEHandler
ChatController --> Router
WebUIProvider --> SSEHandler
SSEHandler --> ChatSystem
ChatSystem --> BroadcastChannel
ChatView --> ChatController
```

**Diagram sources**
- [Router.cs:175-178](file://src/SiliconLife.Default/Web/Router.cs#L175-L178)
- [ChatController.cs:198-202](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L198-L202)
- [WebUIProvider.cs:70-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L70-L78)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ChatView.cs:1154-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1154-L1164)

**Section sources**
- [Program.cs:107-110](file://src/SiliconLife.Default/Program.cs#L107-L110)
- [Router.cs:175-178](file://src/SiliconLife.Default/Web/Router.cs#L175-L178)
- [WebUIProvider.cs:70-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L70-L78)

## Performance Considerations
- Connection scaling: SSEHandler maintains a list of clients and iterates over them for broadcasting. For high concurrency, consider partitioning clients by channel or user to reduce contention.
- Heartbeat overhead: Periodic heartbeat events keep connections alive but add network traffic. Tune heartbeat intervals based on expected client churn.
- Payload size: Streaming and file events can be large. Consider compressing payloads or batching events to reduce bandwidth.
- Persistence: ChatSystem and BroadcastChannel rely on time-indexed storage. Ensure storage backends are optimized for frequent writes and range queries.
- Backpressure: Monitor client-side consumption rates. If clients cannot keep up, consider reducing event frequency or implementing client-side buffering.
- Memory footprint: Streaming buffers accumulate content per channel. Implement cleanup policies to avoid unbounded growth.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- SSE connection drops frequently:
  - Verify heartbeat timer is active and clients receive heartbeat events.
  - Check for exceptions during response writes and ensure clients handle reconnection.
- No events received after connecting:
  - Confirm the SSE endpoint is reachable and Router routes the request correctly.
  - Ensure the IM provider is sending events to the intended channel.
- Permission prompts not appearing:
  - Verify permission events are broadcast to all clients and the frontend listens for the permission event type.
- History not delivered:
  - Ensure the client provides a valid channel identifier and the chat session exists.
  - Confirm the IM provider triggers history delivery on connection.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [SSEHandler.cs:100-107](file://src/SiliconLife.Default/Web/SSEHandler.cs#L100-L107)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)
- [WebUIProvider.cs:95-127](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L95-L127)

## Security and Authentication
- IP allowlist/blacklist: WebSecurity supports configurable allow/deny lists and mode selection.
- Access control: PermissionManager enforces a layered policy (frequency cache, callback, curator ask, global ACL) for operations initiated by silicon beings.
- Initialization guardrails: Router redirects unauthenticated or uninitialized requests appropriately.

```mermaid
flowchart TD
A["Incoming Request"] --> B{"Initialized?"}
B --> |No| C["Redirect to /init"]
B --> |Yes| D{"Route Match?"}
D --> |No| E["404"]
D --> |Yes| F["Authorize via WebSecurity/IP rules"]
F --> G["Proceed to Controller/Endpoint"]
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [Router.cs:216-233](file://src/SiliconLife.Default/Web/Router.cs#L216-L233)

## Practical Usage Examples

### Establishing an SSE Connection
- Construct the SSE URL with the current session/channel identifier.
- Create an EventSource instance and attach listeners for event types.
- Handle reconnection on errors and apply handlers per event.

**Section sources**
- [ChatView.cs:1135-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1135-L1164)
- [ChatView.cs:2250-2256](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2256)

### Handling Incoming Events
- Listen for "history", "message", "streaming", "file", "queue_status", "stopped", and "permission".
- Update UI state based on event payloads and event types.

**Section sources**
- [ChatView.cs:1162-1164](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1162-L1164)
- [ChatView.cs:2250-2256](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L2250-L2256)

### Managing Connection Lifecycle
- On open, optionally fetch initial state.
- On error, close the connection and retry after a delay.
- On disconnect, remove listeners and prepare for reconnection.

**Section sources**
- [ChatView.cs:1154-1161](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1154-L1161)

### Broadcasting and Streaming
- Use WebUIProvider to publish chat messages, streaming chunks, tool updates, file notifications, and queue status.
- SSEHandler delivers events to the appropriate channel or user.

**Section sources**
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:294-315](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L294-L315)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)
- [WebUIProvider.cs:369-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L369-L382)

### Security and Permissions
- Configure IP allowlists/denylists via WebSecurity.
- Enforce permission checks using PermissionManager for operations initiated by silicon beings.

**Section sources**
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Conclusion
The platform provides a robust SSE-based real-time communication layer integrated with a chat system and permission framework. SSEHandler and WebUIProvider coordinate persistent connections and event delivery, while Router and ChatController expose the SSE endpoint and related APIs. The architecture supports scalable broadcasting, streaming, and broadcast channels, with built-in heartbeat and history delivery. Security is enforced through IP controls and a layered permission system. For high-volume scenarios, consider optimizing client partitioning, payload sizes, and storage backends to maintain responsiveness and reliability.
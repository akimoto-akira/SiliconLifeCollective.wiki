# Real-time Communication

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebUIProvider.cs](file://src/SiliconLife.App/IM/WebUIProvider.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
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
This document explains the real-time communication subsystem built around Server-Sent Events (SSE), dynamic asset generation utilities, and the broader chat and streaming pipeline. It covers:
- SSEHandler for push notifications, heartbeat maintenance, and targeted broadcasting
- JsBuilder and CssBuilder for dynamic JavaScript and CSS generation
- ChatController and Router integration for SSE endpoints
- WebUIProvider’s streaming buffer and SSE dispatch
- ChatSystem and ChatMessageQueue orchestration for message queuing and persistence
- Frontend integration via ChatView’s SSE event listeners
- Patterns for live chat, dashboard updates, and notification systems
- Connection lifecycle, error handling, reconnection strategies, and performance optimization

## Project Structure
The real-time features span three layers:
- Web layer: SSE endpoint wiring, controllers, and views
- IM layer: SSE handler and streaming buffer bridging backend to SSE
- Core layer: chat orchestration, queues, and persistence

```mermaid
graph TB
subgraph "Web Layer"
RC["Router.cs"]
CC["ChatController.cs"]
CV["ChatView.cs"]
SSE["SSEHandler.cs"]
end
subgraph "IM Layer"
WUI["WebUIProvider.cs"]
end
subgraph "Core Layer"
CS["ChatSystem.cs"]
CMQ["ChatMessageQueue.cs"]
end
RC --> CC
CC --> SSE
WUI --> SSE
WUI --> CS
CS --> CMQ
CV --> CC
```

**Diagram sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)

**Section sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)

## Core Components
- SSEHandler: Maintains SSE connections, sends heartbeats, and broadcasts events to users/channels/all. Implements SSEClient wrapper for per-connection writes and lifecycle.
- JsBuilder: A composable AST-like builder for JavaScript code generation with safe escaping and fluent APIs.
- CssBuilder: Fluent CSS generator supporting selectors, variables, media queries, keyframes, and inline styles.
- ChatController: Exposes SSE endpoint (/api/chat/stream) and chat APIs for sessions, messages, history, send, stop, and file upload.
- Router: Routes SSE requests to SSEHandler with user/channel scoping.
- WebUIProvider: Bridges IM streams to SSE, aggregates streaming chunks into coherent events, and emits SSE events for clients.
- ChatSystem and ChatMessageQueue: Orchestrate message ingestion, persistence, and per-channel serialization of AI processing.

**Section sources**
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [ChatController.cs:26-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L26-L85)
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [WebUIProvider.cs:45-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L45-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)

## Architecture Overview
The real-time pipeline:
- Clients open an EventSource to /api/chat/stream?channelId=...
- Router delegates to SSEHandler.HandleSSERequest
- SSEHandler maintains a list of SSEClient instances and periodically sends heartbeat events
- Backend IM services (WebUIProvider) emit streaming chunks; WebUIProvider aggregates and forwards via SSEHandler.SendToChannelAsync
- Frontend listens for “streaming”, “message”, “tool”, “permission”, and other events to update UI

```mermaid
sequenceDiagram
participant FE as "Browser (EventSource)"
participant RC as "Router"
participant CC as "ChatController"
participant SSE as "SSEHandler"
participant WUI as "WebUIProvider"
participant CS as "ChatSystem"
participant CMQ as "ChatMessageQueue"
FE->>CC : GET /api/chat/stream?channelId=...
CC->>RC : HandleSSE(context, userId, channelId)
RC->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>FE : Connected (initial keep-alive)
Note over WUI,CS : Backend processing triggers streaming
WUI->>SSE : SendToChannelAsync(channelId, "streaming", payload)
SSE-->>FE : event : streaming data : ...
FE->>CC : POST /api/chat/send {content, channelId}
CC->>CS : AddMessage(...)
CS->>CMQ : Enqueue(...)
CMQ-->>CS : Dequeue when ready
CS-->>WUI : StreamChunk events
WUI->>SSE : SendToChannelAsync(channelId, "streaming", aggregated)
SSE-->>FE : event : streaming data : ...
```

**Diagram sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)

## Detailed Component Analysis

### SSEHandler Implementation
SSEHandler manages SSE connections and broadcasting:
- Heartbeat timer sends periodic “heartbeat” events to keep connections alive and detect closed sockets
- HandleSSERequest sets SSE headers, writes initial “connected” comment, and keeps the response stream open until client disconnects or disposal
- SendToUserAsync, SendToChannelAsync, SendToAllAsync dispatch events to targeted subsets
- SendHistoryAsync prepares historical messages and session members for initial UI sync
- SSEClient encapsulates per-connection write operations and close semantics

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
+SendHistoryAsync(client, messages, requestUserId, sessionMembers)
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
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)

**Section sources**
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)

### JsBuilder and CssBuilder Utilities
JsBuilder provides a strongly-typed, composable way to generate JavaScript:
- Base classes for expressions, statements, and constructs (JsSyntax, JsIdent, JsString, JsNumber, JsArrayLiteral, JsObj, JsCall, JsFuncDecl, JsArrowFunc, etc.)
- Fluent extensions and helpers for chaining operations
- Safe string escaping and consistent formatting

CssBuilder offers a fluent DSL for CSS:
- Variables, selectors, nested blocks, comments, media queries, @keyframes
- Inline styles aggregation and merging
- String builder-backed rendering

```mermaid
classDiagram
class JsSyntax {
<<abstract>>
+Build() string
+Prop(property)
+Call(method, args)
+Index(index)
+Op(op, right)
+Not()
}
class JsIdent
class JsString
class JsNumber
class JsArrayLiteral
class JsObj
class JsCall
class JsFuncDecl
class JsArrowFunc
JsSyntax <|-- JsIdent
JsSyntax <|-- JsString
JsSyntax <|-- JsNumber
JsSyntax <|-- JsArrayLiteral
JsSyntax <|-- JsObj
JsSyntax <|-- JsCall
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
```

**Diagram sources**
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

**Section sources**
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)

### ChatController and Router Integration
- Router.HandleSSE routes SSE requests to SSEHandler with user identity and optional channel
- ChatController exposes:
  - SSE endpoint: /api/chat/stream
  - Conversations/messages/history retrieval
  - Send message and stop thinking
  - File upload (multipart and local path)

```mermaid
sequenceDiagram
participant FE as "Browser"
participant RC as "Router"
participant CC as "ChatController"
participant SSE as "SSEHandler"
FE->>CC : GET /api/chat/stream?channelId=...
CC->>RC : HandleSSE(context, userId, channelId)
alt SSE enabled
RC->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>FE : Connected
else SSE disabled
RC-->>FE : 404 Not Found
end
```

**Diagram sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)

### WebUIProvider Streaming Buffer and SSE Dispatch
WebUIProvider bridges backend streaming to SSE:
- Aggregates StreamChunk into a per-channel buffer keyed by StreamId
- Emits “streaming” events with accumulated content/thinking
- Emits “message” events for discrete chat messages
- Emits “stopped”, “queue_status”, “file”, and “permission” events as needed
- Uses SSEHandler.SendToChannelAsync to deliver events to clients

```mermaid
flowchart TD
Start(["Receive StreamChunk"]) --> CheckBuf["Lookup/Init buffer by channelId"]
CheckBuf --> CompareStream{"Same StreamId?"}
CompareStream --> |No| Reset["Clear buffer and reset StreamId"]
CompareStream --> |Yes| Append["Append content/thinking"]
Reset --> Append
Append --> Final{"IsFinal?"}
Final --> |Yes| EmitFinal["Emit 'streaming' with isFinal=true"]
Final --> |No| EmitPartial["Emit 'streaming' partial"]
EmitFinal --> End(["Done"])
EmitPartial --> End
```

**Diagram sources**
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)

**Section sources**
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)

### ChatSystem and ChatMessageQueue Orchestration
- ChatSystem orchestrates sessions, persistence, and broadcast channels
- ChatMessageQueue serializes per-channel processing, preventing concurrent AI work and enforcing queue limits

```mermaid
classDiagram
class ChatSystem {
-Dictionary~Guid, SessionBase~ _sessions
-Dictionary~Guid, BroadcastChannel~ _broadcastChannels
+AddMessage(...)
+GetOrCreateSession(...)
+GetSessionByChannelId(channelId)
+CreateGroupSession(members, name, fixedSessionId)
+GetSessionsForUser(userId, beingIds)
+Broadcast(senderId, channelId, content)
}
class ChatMessageQueue {
-ConcurrentDictionary~Guid, Queue~QueuedMessage~~ _queues
-ConcurrentDictionary~Guid, bool~ _processingFlags
+Enqueue(channelId, message)
+TryDequeue(channelId, out message)
+MarkComplete(channelId)
+IsProcessing(channelId)
+GetQueueLength(channelId)
+GetQueuePosition(channelId)
+ClearQueue(channelId)
}
ChatSystem --> ChatMessageQueue : "uses for serialization"
```

**Diagram sources**
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)

**Section sources**
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)

### Frontend SSE Event Handling
The ChatView dynamically generates JavaScript to:
- Connect to SSE with current session ID
- Attach listeners for “streaming”, “tool”, “permission”, and others
- Update UI state on events (render messages, show/hide controls, handle history)

```mermaid
sequenceDiagram
participant FE as "Browser"
participant View as "ChatView.js"
participant SSE as "EventSource"
FE->>View : Initialize
View->>SSE : new EventSource("/api/chat/stream?channelId="+currentSessionId)
SSE-->>View : onopen -> log connected
View->>SSE : addEventListener("streaming", handler)
View->>SSE : addEventListener("message", handler)
View->>SSE : addEventListener("tool", handler)
View->>SSE : addEventListener("permission", handler)
SSE-->>View : event : streaming data : ...
View-->>FE : Update DOM (append message, render thinking)
```

**Diagram sources**
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)
- [ChatView.cs:1281-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1281-L1284)
- [ChatView.cs:1286-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1286-L1294)

**Section sources**
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)
- [ChatView.cs:1281-1284](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1281-L1284)
- [ChatView.cs:1286-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1286-L1294)

## Dependency Analysis
- Router depends on SSEHandler for SSE routing
- ChatController depends on Router for SSE delegation and on ChatSystem for chat operations
- WebUIProvider depends on SSEHandler for SSE emission and on ChatSystem for session/message orchestration
- ChatSystem depends on ChatMessageQueue for serialized processing
- ChatView depends on ChatController for initial HTML and on SSE for live updates

```mermaid
graph LR
RC["Router.cs"] --> SSE["SSEHandler.cs"]
CC["ChatController.cs"] --> RC
CC --> CS["ChatSystem.cs"]
CS --> CMQ["ChatMessageQueue.cs"]
WUI["WebUIProvider.cs"] --> SSE
WUI --> CS
CV["ChatView.cs"] --> CC
```

**Diagram sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)

**Section sources**
- [Router.cs:221-231](file://src/SiliconLife.App/Web/Router.cs#L221-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatSystem.cs:20-475](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L475)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)

## Performance Considerations
- SSE batching: Aggregate streaming chunks in WebUIProvider to reduce event volume
- Queue limits: ChatMessageQueue enforces a maximum queue size to prevent unbounded growth
- Heartbeat: Periodic “heartbeat” events help detect dead connections promptly
- Serialization: ChatMessageQueue ensures only one active processing per channel, avoiding contention
- Frontend throttling: Debounce UI updates on “streaming” events to avoid excessive DOM churn
- Asset generation: Use JsBuilder/CssBuilder to minimize string concatenation and improve maintainability

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- SSE connection closes unexpectedly
  - Verify heartbeat timer is running and clients receive “heartbeat”
  - Check SSEHandler.RemoveClient logic for closed connections
- No “streaming” events received
  - Confirm WebUIProvider is emitting “streaming” and SSEHandler.SendToChannelAsync is invoked
  - Ensure currentSessionId is set and matches SSE URL channelId
- UI not updating on “message” or “tool” events
  - Inspect ChatView event listeners for “message”, “tool”, and “permission”
  - Validate SSE event payload shape expected by handlers
- Queue backlog or delays
  - Monitor ChatMessageQueue.GetQueueLength and IsProcessing
  - Consider increasing concurrency or optimizing downstream processing
- File uploads fail
  - Review ChatController upload validation and path checks
  - Ensure multipart parsing and storage write succeed

**Section sources**
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [SSEHandler.cs:111-119](file://src/SiliconLife.App/Web/SSEHandler.cs#L111-L119)
- [WebUIProvider.cs:205-280](file://src/SiliconLife.App/IM/WebUIProvider.cs#L205-L280)
- [ChatView.cs:1245-1294](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1245-L1294)
- [ChatMessageQueue.cs:31-83](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L31-L83)
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)

## Conclusion
The real-time subsystem combines SSE for server-to-client push, robust backend orchestration for chat and streaming, and fluent builders for dynamic asset generation. By leveraging SSEHandler, WebUIProvider, ChatSystem, and ChatMessageQueue, the system supports live chat, dashboard updates, and notifications with reliable connection management, event-driven UI updates, and scalable processing.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example Use Cases
- Live chat
  - Open SSE to /api/chat/stream?channelId=... and listen for “streaming” and “message”
  - Send messages via POST /api/chat/send and stop via /api/chat/stop
- Dashboard updates
  - Emit periodic SSE events for metrics or status via SSEHandler.SendToAllAsync or SendToChannelAsync
- Notification systems
  - Use ChatSystem.Broadcast to enqueue system notifications; WebUIProvider emits “permission” and “file” events as needed

[No sources needed since this section provides general guidance]
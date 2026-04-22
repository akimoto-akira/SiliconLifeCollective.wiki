# Chat System API

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
This document provides comprehensive API documentation for the Chat System endpoints. It covers:
- POST /api/chat/send for sending messages with channelId and content, returning structured responses.
- GET /api/chat/stream for Server-Sent Events (SSE) streaming with event types for history, message, streaming, and heartbeat.
- GET /api/chat/history for retrieving chat message histories with role-based message structures.
It also documents session management, message persistence patterns, and integration with the silicon being system, including SSE event types, error handling during streaming, and best practices for real-time chat applications.

## Project Structure
The chat system spans web controllers, SSE handling, and core chat/session/message models. The web layer routes requests to controllers, which delegate to the core chat system and silicon being manager. SSE is handled centrally and streams events to clients.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Routes requests"]
ChatController["ChatController<br/>Handles /api/chat/*"]
SSEHandler["SSEHandler<br/>Manages SSE connections"]
end
subgraph "Core Chat"
ChatSystem["ChatSystem<br/>Session management"]
SessionBase["SessionBase<br/>Abstract session"]
SingleChatSession["SingleChatSession<br/>Single chat persistence"]
GroupChatSession["GroupChatSession<br/>Group chat persistence"]
ChatMessage["ChatMessage<br/>Message model"]
end
subgraph "AI & Silicon Being"
Message["Message<br/>AI message roles"]
SiliconBeingManager["SiliconBeingManager<br/>Silicon being lifecycle"]
end
Router --> ChatController
ChatController --> ChatSystem
ChatController --> SSEHandler
ChatSystem --> SingleChatSession
ChatSystem --> GroupChatSession
SingleChatSession --> ChatMessage
GroupChatSession --> ChatMessage
Message --> ChatSystem
SiliconBeingManager --> ChatSystem
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Core Components
- ChatController: Routes and handles chat endpoints, including SSE, conversations, messages, history, and send.
- Router: Registers routes and delegates SSE handling to SSEHandler via a shared instance.
- SSEHandler: Manages SSE connections, heartbeats, and event dispatch to users/channels.
- ChatSystem: Central chat orchestrator managing sessions, persistence, and pending messages.
- SessionBase and implementations: Single and group chat sessions with deterministic IDs and time-indexed persistence.
- ChatMessage: Rich message model with roles, tool calls, thinking, and token usage.
- Message (AI): Role-based AI message structure used by silicon beings.
- SiliconBeingManager: Manages silicon being lifecycles and integrates with chat system.

**Section sources**
- [ChatController.cs:24-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L353)
- [Router.cs:22-150](file://src/SiliconLife.Default/Web/Router.cs#L22-L150)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

## Architecture Overview
The chat API follows a layered architecture:
- Web layer: Router registers routes and ChatController handles requests.
- SSE layer: Router delegates SSE to SSEHandler, which maintains persistent connections and emits events.
- Core layer: ChatSystem coordinates sessions and message persistence; sessions persist to time-indexed storage.
- AI integration: Message roles and silicon being lifecycle integrate with chat sessions.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Controller as "ChatController"
participant SSE as "SSEHandler"
participant System as "ChatSystem"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSE(context, userId, channelId)
SSE-->>Client : SSE connected (text/event-stream)
Client->>Controller : POST /api/chat/send
Controller->>Controller : Parse request (ChannelId, Content)
Controller->>System : AddMessage(senderId, channelId, content)
System-->>Controller : Acknowledge
Controller-->>Client : {success : true}
SSE->>Client : event : history/data : {messages : [...]}
SSE->>Client : event : message/data : {...}
SSE->>Client : event : streaming/data : {...}
SSE->>Client : event : heartbeat/data : {timestamp}
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)
- [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)

## Detailed Component Analysis

### POST /api/chat/send
Purpose: Send a message to a channel (single or group chat) identified by channelId. The endpoint expects a JSON body with channelId and content. It validates inputs, resolves an IM provider, and triggers message handling.

Behavior:
- Validates JSON body and channelId GUID.
- Resolves IIMProvider and ensures it is WebUIProvider.
- Invokes provider to handle chat message for the given user and channel.
- Returns a success response; on errors, returns an error message.

Responses:
- 200 OK with { success: true } on success.
- 400 Bad Request with { success: false, error: "..." } on invalid request.
- 500 Internal Server Error with { success: false, error: "..." } on provider or exception errors.

Notes:
- The endpoint does not return reply content; replies are streamed via SSE.

**Section sources**
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)

### GET /api/chat/stream
Purpose: Establish a Server-Sent Events stream for real-time chat updates. Clients connect with optional channelId query parameter to receive targeted events.

Behavior:
- Router delegates to SSEHandler.HandleSSERequest.
- SSEHandler sets SSE headers, writes initial connected message, and maintains a persistent connection.
- Emits heartbeat events periodically.
- Dispatches events to users or channels.

Event Types:
- history: Initial message history payload with messages array.
- message: New message received for the channel.
- streaming: Streaming chunks during generation.
- heartbeat: Periodic keepalive with timestamp.

Error Handling:
- Catches HttpListenerException and generic exceptions; logs errors and disconnects client.
- Removes closed clients from internal list.

Client Integration:
- Frontend EventSource listens for history, message, streaming, and permission events.
- On error, reconnects automatically after a delay.

**Section sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [ChatView.cs:878-910](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L878-L910)

### GET /api/chat/history
Purpose: Retrieve chat message history for a given session. Returns role-based message structures suitable for rendering UI and AI context.

Behavior:
- Parses sessionId from query string and validates GUID.
- Retrieves session from ChatSystem; returns empty messages if not found.
- Builds result with message metadata including role, thinking, toolCallsJson, toolCallId, and token usage fields.
- Wraps messages in an object with messages array.

Responses:
- 200 OK with { messages: [...] }.
- On error, returns { messages: [], error: "..." }.

Message Fields:
- id, senderId, content, thinking, role, senderName, timestamp, toolCallsJson, toolCallId, promptTokens, completionTokens, totalTokens.

**Section sources**
- [ChatController.cs:270-317](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L270-L317)
- [SSEHandler.cs:183-205](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L205)

### Session Management and Persistence
Sessions:
- SingleChatSession: Deterministic session ID computed from participant GUIDs; persists messages via time-indexed storage.
- GroupChatSession: Persists messages similarly; supports dynamic member management.
- SessionBase: Defines common contract for adding messages, retrieving messages, pending messages, and marking read.

Persistence:
- Messages are stored with timestamps and retrieved in chronological order.
- Pending messages are determined by checking ReadBy lists for each participant.

**Section sources**
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:54-91](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L91)
- [GroupChatSession.cs:76-110](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L110)
- [ChatSystem.cs:106-138](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L138)

### Message Model and Roles
Message Model:
- ChatMessage includes senderId, channelId, content, timestamp, type, ReadBy, role, toolCallId, toolCallsJson, thinking, and token usage fields.
- Supports system notifications and rich metadata for AI-assisted chats.

AI Roles:
- MessageRole enum defines System, User, Assistant, and Tool roles used in AI conversation context.
- Message class encapsulates role, content, thinking, tool call ID, and tool calls for assistant messages.

Integration:
- ChatSystem stores and retrieves ChatMessage instances.
- SSEHandler serializes ChatMessage into history events.

**Section sources**
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [SSEHandler.cs:183-205](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L205)

### Integration with Silicon Being System
- SiliconBeingManager controls silicon being lifecycles and ticks them sequentially with timeout handling and circuit breaker logic.
- ChatSystem interacts with silicon beings through message routing and pending messages retrieval.
- Message roles and tool call metadata enable silicon beings to execute tools and respond with structured results.

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [ChatSystem.cs:162-176](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L176)

## Dependency Analysis
```mermaid
classDiagram
class Router {
+RegisterControllers()
+HandleSSE(context, userId, channelId)
+HandleRequest(context)
}
class ChatController {
+Handle()
-HandleSSE()
-GetConversations()
-GetMessages()
-GetHistory()
-SendMessage()
}
class SSEHandler {
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendHistoryAsync(client, messages, requestUserId)
}
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+GetSession(sessionId)
+GetPendingMessages(beingId)
}
class SessionBase {
<<abstract>>
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
}
class SingleChatSession
class GroupChatSession
class ChatMessage
class Message
Router --> ChatController : "routes"
ChatController --> SSEHandler : "delegates SSE"
ChatController --> ChatSystem : "uses"
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SingleChatSession --> ChatMessage : "persists"
GroupChatSession --> ChatMessage : "persists"
Message --> ChatSystem : "context"
```

**Diagram sources**
- [Router.cs:22-150](file://src/SiliconLife.Default/Web/Router.cs#L22-L150)
- [ChatController.cs:24-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L353)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)

**Section sources**
- [Router.cs:22-150](file://src/SiliconLife.Default/Web/Router.cs#L22-L150)
- [ChatController.cs:24-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L353)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)

## Performance Considerations
- SSE Heartbeat: Periodic heartbeat events help detect dead connections and maintain liveness.
- Time-indexed Storage: Sessions query storage by year to retrieve messages efficiently; sorting and pagination reduce memory overhead.
- Concurrency: Locks protect session and broadcast channel operations; consider batching reads/writes for high throughput.
- Circuit Breaker: SiliconBeingManager employs timeouts and circuit breaker logic to prevent cascading failures.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common Issues and Resolutions:
- SSE Connection Fails:
  - Verify Router is initialized and SSEHandler is registered.
  - Check for exceptions in SSEHandler.HandleSSERequest and heartbeat processing.
- Invalid Request Body:
  - Ensure POST /api/chat/send includes valid JSON with channelId and content.
- Missing Session:
  - Confirm sessionId is a valid GUID and session exists in ChatSystem.
- Provider Not Available:
  - Ensure IIMProvider is WebUIProvider before invoking HandleChatMessage.

Error Handling References:
- SSE error logging and client removal on exceptions.
- Controller-level try-catch blocks for SSE and send operations.

**Section sources**
- [SSEHandler.cs:97-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L97-L108)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)

## Conclusion
The Chat System API provides a robust foundation for real-time messaging with structured history retrieval and SSE streaming. Its session-centric design, time-indexed persistence, and integration with silicon beings enable scalable and extensible chat experiences. Following the documented patterns and best practices ensures reliable performance and maintainability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions

- POST /api/chat/send
  - Request body: { channelId: string, content: string }
  - Responses:
    - 200 OK: { success: true }
    - 400 Bad Request: { success: false, error: string }
    - 500 Internal Server Error: { success: false, error: string }

- GET /api/chat/stream
  - Query parameters: channelId (optional)
  - Events:
    - history: { messages: [ChatMessage...] }
    - message: { ... }
    - streaming: { ... }
    - heartbeat: { timestamp: string }

- GET /api/chat/history
  - Query parameters: sessionId (required)
  - Responses:
    - 200 OK: { messages: [ChatMessage...] }
    - On error: { messages: [], error: string }

### SSE Event Types
- history: Initial message history payload.
- message: New message received.
- streaming: Streaming chunks during generation.
- heartbeat: Keepalive with timestamp.

### Best Practices for Real-Time Chat Applications
- Use channelId query parameter to scope SSE to a specific session.
- Implement automatic reconnection on SSE error with exponential backoff.
- Paginate message history to avoid large payloads.
- Validate and sanitize message content server-side.
- Monitor SSE client count and heartbeat intervals for health checks.

[No sources needed since this section provides general guidance]
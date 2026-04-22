# Communication & Chat System

<cite>
**Referenced Files in This Document**
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [ChatMessage.cs (Web Model)](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs)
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
This document explains the communication and chat system enabling multi-agent collaboration in the SiliconLifeCollective. It covers the chat infrastructure including broadcast channels, single chat sessions, and group chat functionality. It documents the ChatMessage data structure, session management, and real-time communication patterns. It details the IChatService interface, SimpleChatService implementation, and the chat system architecture. Practical examples demonstrate setting up chat sessions, sending messages, managing chat history, and implementing custom chat behaviors. It also addresses message persistence, real-time updates via Server-Sent Events, and integration with the silicon being system for agent-to-agent communication.

## Project Structure
The chat system spans the core library and the default web application:
- Core chat abstractions and implementations live under src/SiliconLife.Core/Chat
- Real-time delivery and web integration live under src/SiliconLife.Default/Web
- Agent-to-agent integration lives under src/SiliconLife.Core/SiliconBeing and src/SiliconLife.Core/IM
- Persistence abstraction under src/SiliconLife.Core/Storage

```mermaid
graph TB
subgraph "Core Library"
A["ChatMessage.cs"]
B["SessionBase.cs"]
C["SingleChatSession.cs"]
D["GroupChatSession.cs"]
E["BroadcastChannel.cs"]
F["ChatSystem.cs"]
G["IChatService.cs"]
H["SimpleChatService.cs"]
I["ITimeStorage.cs"]
J["Message.cs (AI)"]
K["IMManager.cs"]
L["ContextManager.cs"]
M["SiliconBeingManager.cs"]
end
subgraph "Default Web"
N["ChatController.cs"]
O["SSEHandler.cs"]
P["WebUIProvider.cs"]
Q["ChatMessage.cs (Web Model)"]
R["ChatView.cs"]
end
A --> C
A --> D
A --> E
B --> C
B --> D
B --> E
F --> C
F --> D
F --> E
F --> I
K --> F
L --> K
M --> L
N --> F
N --> O
O --> P
P --> N
Q --> N
R --> N
```

**Diagram sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [Message.cs:45-51](file://src/SiliconLife.Core/AI/Message.cs#L45-L51)
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [ChatController.cs:25-352](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L352)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ChatMessage.cs (Web Model):34-59](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L34-L59)
- [ChatView.cs:876-925](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L876-L925)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ChatController.cs:25-352](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L352)

## Core Components
- ChatMessage: Rich message model with sender, channel, content, timestamp, type, read receipts, AI roles, tool call metadata, and token accounting.
- SessionBase: Abstract base for single, group, and broadcast sessions with deterministic session IDs and shared persistence semantics.
- SingleChatSession: Two-party chat persisted via time-indexed storage.
- GroupChatSession: Multi-party chat persisted via time-indexed storage.
- BroadcastChannel: System-wide open channel with dynamic subscribers and time-indexed persistence.
- ChatSystem: Central coordinator for sessions, message routing, pending messages, and broadcast channels.
- IChatService and SimpleChatService: Pluggable chat service interface and in-memory implementation for testing.
- ITimeStorage: Time-indexed storage abstraction used by sessions for persistence.
- IMManager and ContextManager: Bridge between agents and the chat system; agents send messages via IMManager, which routes to ChatSystem.
- Web stack: ChatController exposes REST endpoints; SSEHandler streams real-time updates; WebUIProvider integrates UI and SSE.

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)

## Architecture Overview
The system separates concerns across layers:
- Data model: ChatMessage and session types
- Persistence: ITimeStorage implementations (e.g., file-based)
- Session management: SessionBase subclasses and ChatSystem orchestration
- Agent integration: IMManager and ContextManager
- Real-time delivery: SSEHandler and WebUIProvider
- Web API: ChatController endpoints for UI

```mermaid
classDiagram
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
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession
class GroupChatSession
class BroadcastChannel
class ChatSystem {
+AddMessage(...)
+GetMessages(...)
+GetOrCreateSession(...)
+CreateGroupSession(...)
+GetSession(...)
+GetGroupSession(...)
+GetPendingMessages(beingId)
+MarkMessageAsRead(...)
+MarkMessagesAsRead(...)
+GetSessionsForUser(userId, beingIds)
+GetMessageMetrics(minutes)
+GetTotalMessageCount()
+GetOrCreateBroadcastChannel(...)
+Broadcast(...)
+GetPendingBroadcasts(beingId)
}
class IChatService {
<<interface>>
+GetPendingMessages(beingId)
+MarkMessageProcessed(receiverId, messageId)
+AddMessage(senderId, receiverId, message)
}
class SimpleChatService
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data)
+Write(key, incompleteDate, data)
+Query(key, range)
+Exists(key)
}
class IMManager {
+ReceiveMessage(msg)
+SendMessageAsync(...)
+SendStreamChunkAsync(...)
}
class ContextManager {
+DeliverStreamChunk(chunk)
}
class SSEHandler {
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendHistoryAsync(client, messages, requestUserId)
}
class WebUIProvider {
+HandleChatMessage(userId, channelId, content)
}
class ChatController {
+Index()
+HandleSSE()
+GetConversations()
+GetMessages()
+GetHistory()
+SendMessage()
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
ChatSystem --> SessionBase : "manages"
ChatSystem --> ITimeStorage : "persists"
IMManager --> ChatSystem : "routes messages"
ContextManager --> IMManager : "streams chunks"
WebUIProvider --> SSEHandler : "push events"
ChatController --> ChatSystem : "queries"
ChatController --> SSEHandler : "SSE bridge"
IChatService <|.. SimpleChatService
```

**Diagram sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ChatController.cs:25-352](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L352)

## Detailed Component Analysis

### ChatMessage Data Structure
- Purpose: Unified representation of all chat messages, including plain text, images, files, and system notifications.
- Fields:
  - Identity: Id, SenderId, ChannelId
  - Content: Content, Type, Timestamp
  - Read receipts: ReadBy
  - AI context: Role, Thinking, ToolCallId, ToolCallsJson, PromptTokens, CompletionTokens, TotalTokens
- Construction: Overloaded constructors support common scenarios; defaults are set in the primary constructor.

```mermaid
classDiagram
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
```

**Diagram sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)

### Session Management: SessionBase and Concrete Sessions
- SessionBase:
  - Deterministic session ID computed from member GUIDs via MD5 hashing.
  - Abstract methods for adding messages, fetching paginated messages, pending unread messages, and marking read.
- SingleChatSession:
  - Two-party chat with fixed members; persists via ITimeStorage.
  - Pending messages exclude self-sent messages and messages already read by the participant.
- GroupChatSession:
  - Multi-party chat with dynamic membership; persists via ITimeStorage.
  - Pending messages exclude self-sent messages and messages already read by the participant.
- BroadcastChannel:
  - Fixed, well-known channel ID; dynamic subscribers; only messages posted after subscription time are considered pending.
  - Uses time-indexed storage and maintains per-subscriber subscription timestamps.

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId)
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

### ChatSystem Orchestration
- Responsibilities:
  - Create or reuse sessions (single and group).
  - Route incoming messages to the correct session.
  - Aggregate pending messages across sessions for a given being.
  - Broadcast messages to subscribers via BroadcastChannel.
  - Metrics and counts for monitoring.
- Thread safety: Uses locks around session dictionaries and broadcast channels.

```mermaid
flowchart TD
Start(["Incoming message"]) --> GetSession["Resolve session by ChannelId"]
GetSession --> SessionFound{"Session exists?"}
SessionFound --> |Yes| AddMsg["AddMessage to session"]
SessionFound --> |No| CreateSession["Create session (Single/Group)"]
CreateSession --> AddMsg
AddMsg --> Persist["Persist via ITimeStorage"]
Persist --> Done(["Done"])
```

**Diagram sources**
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [SingleChatSession.cs:54-62](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L62)
- [GroupChatSession.cs:75-83](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L83)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)

### IChatService Interface and SimpleChatService Implementation
- IChatService defines:
  - GetPendingMessages for a silicon being
  - MarkMessageProcessed
  - AddMessage for sender-receiver routing
- SimpleChatService:
  - In-memory dictionary keyed by receiver ID
  - Thread-safe via a dedicated lock
  - Read-by tracking per message

```mermaid
classDiagram
class IChatService {
<<interface>>
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageProcessed(receiverId, messageId) void
+AddMessage(senderId, receiverId, message) void
}
class SimpleChatService {
-Dictionary~Guid,ChatMessage[]~ _inbox
-object _lock
}
IChatService <|.. SimpleChatService
```

**Diagram sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

**Section sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

### Real-Time Communication: Server-Sent Events (SSE)
- SSEHandler:
  - Maintains a list of connected clients
  - Heartbeat mechanism to keep connections alive
  - Methods to send events to user, channel, or all clients
  - Serializes ChatMessage metadata for UI consumption
- WebUIProvider:
  - Integrates SSEHandler into the web pipeline
  - Exposes permission request and streaming buffers
- ChatController:
  - Exposes /api/chat/stream endpoint for SSE
  - Bridges UI requests to SSEHandler
- Frontend:
  - ChatView establishes EventSource connections and listens for history, message, streaming, and tool events

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Controller as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
Browser->>Controller : GET /api/chat/stream?channelId=...
Controller->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Browser : connected
Note over SSE,Browser : SSE stream established
Provider->>SSE : SendToUserAsync(userId, "history", payload)
SSE-->>Browser : event : history
Provider->>SSE : SendToChannelAsync(channelId, "message", payload)
SSE-->>Browser : event : message
```

**Diagram sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ChatView.cs:876-925](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L876-L925)

**Section sources**
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ChatView.cs:876-925](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L876-L925)

### Agent-to-Agent Communication and Integration
- IMManager:
  - Receives messages from providers and forwards to ChatSystem
  - Sends messages and streaming chunks to providers
- ContextManager:
  - Agents produce AI responses and tool calls
  - Streams chunks to IMManager for real-time UI updates
- SiliconBeingManager:
  - Runs silicon beings and applies timeouts/circuit breakers
  - Bridges agent lifecycle to the rest of the system

```mermaid
sequenceDiagram
participant Being as "SiliconBeing"
participant CM as "ContextManager"
participant IM as "IMManager"
participant CS as "ChatSystem"
participant SS as "SessionBase"
participant Store as "ITimeStorage"
Being->>CM : Produce response/chunk
CM->>IM : SendStreamChunkAsync(...)
IM->>CS : AddMessage(...) or persist ChatMessage
CS->>SS : AddMessage(ChatMessage)
SS->>Store : Write(timestamp, ChatMessage)
IM-->>SSE : Push via WebUIProvider
```

**Diagram sources**
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [SingleChatSession.cs:54-62](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L62)
- [GroupChatSession.cs:75-83](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L83)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)

**Section sources**
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

### Practical Examples

- Setting up a single chat session:
  - Call GetOrCreateSession with two participant GUIDs; the system returns a SingleChatSession with a deterministic ID.
  - Use AddMessage to append a ChatMessage to the session.
  - Retrieve messages with GetMessages and pending messages with GetPendingMessages.

- Creating a group chat session:
  - Call CreateGroupSession with a list of member GUIDs; the system returns a GroupChatSession.
  - Manage membership via AddMember and RemoveMember.
  - Persist and query messages similarly to single chats.

- Broadcasting system-wide announcements:
  - Obtain or create a BroadcastChannel via GetOrCreateBroadcastChannel.
  - Broadcast messages using Broadcast; subscribers receive pending messages after their subscription time.
  - Collect pending broadcasts for a being via GetPendingBroadcasts.

- Sending messages from the UI:
  - ChatController.SendMessage posts to /api/chat/send with a ChannelId and content.
  - WebUIProvider.HandleChatMessage delegates to the IM provider, which routes to IMManager and ChatSystem.

- Managing chat history:
  - ChatController.GetHistory fetches recent messages for a session and maps ChatMessage to the web model.
  - Web UI subscribes to SSE events to render history and live updates.

- Implementing custom chat behaviors:
  - Extend SessionBase to customize persistence or pending logic.
  - Implement IChatService for alternative backends (e.g., database-backed).
  - Use IMManager hooks to intercept or transform messages before persistence.

**Section sources**
- [ChatSystem.cs:73-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L126)
- [SingleChatSession.cs:54-125](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L125)
- [GroupChatSession.cs:75-143](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L143)
- [BroadcastChannel.cs:108-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L145)
- [ChatController.cs:319-344](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L344)
- [ChatMessage.cs (Web Model):34-59](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L34-L59)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)

## Dependency Analysis
- Cohesion:
  - ChatSystem centralizes session creation and routing, maintaining high cohesion around chat orchestration.
  - SessionBase encapsulates shared persistence and pending logic.
- Coupling:
  - Sessions depend on ITimeStorage for persistence.
  - IMManager depends on ChatSystem for routing.
  - Web stack depends on ChatSystem and SSEHandler for real-time delivery.
- External integrations:
  - File system storage via ITimeStorage implementations.
  - Web UI via SSE and controller endpoints.

```mermaid
graph LR
IM["IMManager.cs"] --> CS["ChatSystem.cs"]
CS --> SS["SessionBase.cs"]
SS --> SC["SingleChatSession.cs"]
SS --> GC["GroupChatSession.cs"]
SS --> BC["BroadcastChannel.cs"]
CS --> TS["ITimeStorage.cs"]
WC["ChatController.cs"] --> CS
WC --> SSE["SSEHandler.cs"]
SSE --> WUP["WebUIProvider.cs"]
CM["ContextManager.cs"] --> IM
```

**Diagram sources**
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [ChatController.cs:25-352](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L352)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [IMManager.cs:58-85](file://src/SiliconLife.Core/IM/IMManager.cs#L58-L85)
- [ChatController.cs:25-352](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L352)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [WebUIProvider.cs:45-74](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L74)
- [ContextManager.cs:1099-1132](file://src/SiliconLife.Core/AI/ContextManager.cs#L1099-L1132)

## Performance Considerations
- Time-indexed storage:
  - Queries traverse year-by-year ranges; ensure appropriate indexing and consider limiting query windows for large histories.
- Pending message scanning:
  - Pending retrieval scans storage by year; optimize by narrowing ranges or caching recent pending sets.
- Concurrency:
  - ChatSystem and sessions use locks; minimize contention by batching reads/writes and avoiding long operations inside critical sections.
- SSE scalability:
  - Heartbeat and per-client writes; monitor client counts and consider rate-limiting or connection pooling for high concurrency.
- Agent execution:
  - SiliconBeingRunner applies timeouts and circuit breakers; tune TickTimeout and MaxTimeoutCount to balance responsiveness and stability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing in UI:
  - Verify SSE connection via /api/chat/stream and check browser console for EventSource errors.
  - Confirm WebUIProvider is registered and SSEHandler is attached to Router.
- Pending messages not cleared:
  - Ensure MarkMessageAsRead or MarkMessagesAsRead is invoked; sessions scan storage to update ReadBy.
- Broadcast messages missing:
  - Confirm BroadcastChannel exists via GetOrCreateBroadcastChannel and that subscribers are added before message publication.
- Agent streaming delays:
  - Check IMManager.SendStreamChunkAsync and SSEHandler.SendToChannelAsync paths; ensure ContextManager delivers chunks promptly.
- Time-based queries slow:
  - Limit query ranges (offset/limit) and avoid scanning extremely large date ranges.

**Section sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)
- [BroadcastChannel.cs:147-195](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L147-L195)
- [ContextManager.cs:1111-1118](file://src/SiliconLife.Core/AI/ContextManager.cs#L1111-L1118)

## Conclusion
The communication and chat system provides a robust foundation for multi-agent collaboration. It supports single and group chats, system-wide broadcasts, persistent storage via time-indexed interfaces, and real-time updates through SSE. The architecture cleanly separates concerns between data models, session management, persistence, agent integration, and web delivery. By leveraging the provided APIs and patterns, developers can implement custom behaviors, integrate additional backends, and scale real-time experiences.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Endpoints Overview
- GET /api/chat/stream: Establishes SSE connection for real-time updates
- GET /api/chat/conversations: Lists conversations for the current user
- GET /api/chat/messages?beingId=: Retrieves recent messages with a being
- GET /api/chat/history?sessionId=: Fetches historical messages for a session
- POST /api/chat/send: Sends a message to a channel

**Section sources**
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [ChatController.cs:184-244](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L184-L244)
- [ChatController.cs:246-268](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L246-L268)
- [ChatController.cs:270-317](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L270-L317)
- [ChatController.cs:319-344](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L344)

### Message Types and Roles
- MessageType: Text, Image, File, SystemNotification
- MessageRole: System, User, Assistant, Tool

**Section sources**
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
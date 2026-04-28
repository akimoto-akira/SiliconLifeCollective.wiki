# Chat System

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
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
This document describes the chat system enabling real-time communication with silicon beings. It covers session management for single and group chats, persistent message storage, broadcast channels, message handling (including attachments), real-time delivery via server-sent events (SSE), and the AI processing pipeline with streaming and cancellation. Practical examples show initialization, sending and receiving messages, managing sessions, and integrating with silicon beings for intelligent responses.

## Project Structure
The chat system spans core domain logic, storage abstractions, and web integration:
- Core chat domain: sessions, messages, queues, and cancellation
- Storage abstraction: time-indexed persistence
- Web integration: HTTP endpoints and SSE handling
- AI model: message roles and tooling support

```mermaid
graph TB
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
CMQ["ChatMessageQueue"]
SCM["StreamCancellationManager"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FSTS["FileSystemTimeStorage"]
end
subgraph "Web"
CC["ChatController"]
end
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
CS --> CM
CS --> CMQ
CS --> SCM
SCS --> ITS
GCS --> ITS
BC --> ITS
ITS --> FSTS
CC --> CS
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

## Core Components
- ChatSystem: central orchestrator for sessions, broadcast channels, message routing, persistence, pending messages, and metrics.
- SessionBase and derived sessions: single and group chat sessions with deterministic IDs and time-indexed persistence.
- BroadcastChannel: system-wide channel with dynamic subscriptions and time-gated pending messages.
- ChatMessage: message model supporting roles, tool calls/results, thinking, tokens, and file attachments.
- ChatMessageQueue: per-channel FIFO queue ensuring serialized AI processing with limits and position tracking.
- StreamCancellationManager: manages cancellation tokens for active AI streams by channel.
- ITimeStorage and FileSystemTimeStorage: time-indexed storage with hierarchical file layout and JSON serialization.
- ChatController: HTTP endpoints for SSE, conversations, messages, history, send, stop, and file upload.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

## Architecture Overview
The system separates concerns across domains:
- Domain: ChatSystem, sessions, messages, queues, and cancellation
- Persistence: ITimeStorage abstraction with FileSystemTimeStorage implementation
- Transport: ChatController exposes endpoints; SSE is routed via Router to clients
- AI: Message roles and tooling support enable tool calls and assistant responses

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+CreateGroupSession(members, name)
+GetSession(channelId)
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
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession
class GroupChatSession
class BroadcastChannel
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
+FileMetadata? FileMetadata
}
class ChatMessageQueue {
+Enqueue(channelId, message) int
+TryDequeue(channelId, out message) bool
+MarkComplete(channelId)
+IsProcessing(channelId) bool
+GetQueueLength(channelId) int
+GetQueuePosition(channelId) int
+ClearQueue(channelId)
}
class StreamCancellationManager {
+CreateToken(channelId) CancellationToken
+CancelStream(channelId) bool
+CompleteStream(channelId)
+HasActiveStream(channelId) bool
+CancelAll()
}
class ITimeStorage
class FileSystemTimeStorage
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
SingleChatSession --> ITimeStorage
GroupChatSession --> ITimeStorage
BroadcastChannel --> ITimeStorage
FileSystemTimeStorage ..|> ITimeStorage
ChatSystem --> ChatMessageQueue
ChatSystem --> StreamCancellationManager
ChatSystem --> ChatMessage
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)

## Detailed Component Analysis

### Session Management
- Deterministic session IDs: sessions compute a stable GUID from sorted member GUIDs.
- SingleChatSession: per-session time-indexed storage keyed by session ID; supports adding messages, fetching recent messages, pending unread messages, and marking read.
- GroupChatSession: similar to single chat but with a dynamic member list; supports adding/removing members.
- BroadcastChannel: fixed channel ID; subscribers receive only messages posted after subscription time; supports pending unread messages and marking read.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant System as "ChatSystem"
participant Session as "SessionBase"
participant Storage as "ITimeStorage"
Client->>Controller : "POST /api/chat/send {ChannelId, Content}"
Controller->>Controller : "Validate request"
Controller->>System : "AddMessage(userId, channelId, content)"
System->>Session : "GetSessionByChannelId(channelId)"
Session->>Storage : "Write(timestamp, message)"
Storage-->>Session : "OK"
Session-->>System : "OK"
System-->>Controller : "OK"
Controller-->>Client : "{success : true}"
Note over Client,System : "Real-time updates via SSE handled by Router"
```

**Diagram sources**
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [SingleChatSession.cs:54-63](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L63)
- [GroupChatSession.cs:75-84](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L84)
- [BroadcastChannel.cs:107-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L107-L116)

**Section sources**
- [SessionBase.cs:54-71](file://src/SiliconLife.Core/Chat/SessionBase.cs#L54-L71)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

### Message Handling and Attachments
- Message types: text, image, file, and system notification.
- Rich metadata: roles, tool calls/results, thinking, token usage, and file metadata.
- File uploads: supports JSON with local path or multipart upload; validates size and path safety; persists file metadata; notifies AI via a text message.

```mermaid
flowchart TD
Start(["Upload Request"]) --> Detect["Detect Content-Type"]
Detect --> |JSON with path| ValidatePath["Validate path and size"]
Detect --> |multipart/form-data| ParseMultipart["Parse multipart"]
ValidatePath --> Allowed{"Allowed?"}
Allowed --> |No| ReturnError["Return error"]
Allowed --> |Yes| CreateFileMsg["Create ChatMessage (Type=File)"]
ParseMultipart --> SaveTemp["Save to temp dir"]
SaveTemp --> CreateFileMsg
CreateFileMsg --> Persist["ChatSystem.AddMessage(message)"]
Persist --> SSE["Push via SSE (WebUIProvider)"]
SSE --> NotifyAI["Send text notification to AI"]
NotifyAI --> Done(["Done"])
ReturnError --> Done
```

**Diagram sources**
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)

**Section sources**
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

### Real-Time Communication and Streaming
- SSE endpoint: /api/chat/stream accepts a channelId query parameter and delegates to Router for streaming updates.
- Stop thinking: cancels an active AI stream for a channel using StreamCancellationManager and notifies the client via SSE.
- Message queue: ChatMessageQueue serializes processing per channel, enforcing a maximum queue size and providing position tracking.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant Router as "Router"
participant Provider as "WebUIProvider"
participant SCM as "StreamCancellationManager"
Client->>Controller : "GET /api/chat/stream?channelId=..."
Controller->>Router : "HandleSSE(context, userId, channelId)"
Router-->>Client : "SSE stream"
Client->>Controller : "POST /api/chat/stop {ChannelId}"
Controller->>SCM : "CancelStream(channelId)"
SCM-->>Controller : "true/false"
Controller->>Provider : "SendStreamStoppedAsync(channelId)"
Provider-->>Client : "Event : stream stopped"
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

### Persistence and History
- Time-indexed storage: messages are written under a key hierarchy aligned to timestamps; queries traverse directories and sort by timestamp.
- History retrieval: sessions load recent messages by scanning year-by-year until the desired count is reached.
- Metrics: ChatSystem aggregates message counts per minute across all sessions.

```mermaid
flowchart TD
A["GetMessages(userId, beingId)"] --> B["GetOrCreateSession(userId, beingId)"]
B --> C["Session.GetMessages(limit)"]
C --> D["Year loop: load entries for year"]
D --> E{"Enough messages?"}
E --> |No| D
E --> |Yes| F["Sort by timestamp asc<br/>Take latest limit"]
F --> G["Return list"]
```

**Diagram sources**
- [ChatSystem.cs:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)
- [SingleChatSession.cs:66-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L66-L94)
- [GroupChatSession.cs:87-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L87-L112)
- [BroadcastChannel.cs:119-127](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L119-L127)

**Section sources**
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)

### Broadcast Channels
- Fixed channel ID: unlike sessions, broadcast channels use a fixed GUID.
- Subscriptions: dynamic join/leave tracked with subscription timestamps; pending messages are filtered by subscription time.
- Broadcasting: messages posted to a channel are persisted and delivered to subscribers as pending until read.

```mermaid
flowchart TD
StartBC["Subscribe(beingId)"] --> AddSub["Add to _subscriptions and Members"]
AddSub --> Broadcast["Broadcast(senderId, channelId, content)"]
Broadcast --> Persist["Persist to ITimeStorage"]
Persist --> Pending["Pending = messages after subscription time and unread"]
Pending --> Deliver["Deliver to subscribers via SSE"]
```

**Diagram sources**
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)
- [BroadcastChannel.cs:107-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L107-L116)
- [BroadcastChannel.cs:133-146](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L146)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)

**Section sources**
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)

### AI Integration and Tooling
- Message roles: System, User, Assistant, Tool support message semantics for context and tool execution.
- Tool calls: Assistant messages can carry tool calls; Tool messages carry results linked by ToolCallId.
- Thinking: optional chain-of-thought reasoning stored in messages for transparency.

```mermaid
classDiagram
class Message {
+MessageRole Role
+string Content
+string? Thinking
+string? ToolCallId
+ToolCall[]? ToolCalls
+System(content)
+ToolResultMessage(toolCallId, content)
+AssistantWithToolCalls(content, toolCalls, thinking)
}
```

**Diagram sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)

**Section sources**
- [Message.cs:45-118](file://src/SiliconLife.Core/AI/Message.cs#L45-L118)
- [ChatMessage.cs:72-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L72-L108)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and maintains in-memory session and broadcast channel registries.
- Sessions depend on ITimeStorage for write/read/query operations.
- ChatController depends on ChatSystem and WebUIProvider for SSE and file handling.
- StreamCancellationManager is injected into ChatController for stop-thinking behavior.

```mermaid
graph LR
CC["ChatController"] --> CS["ChatSystem"]
CS --> SB["SessionBase impls"]
SB --> ITS["ITimeStorage"]
ITS --> FSTS["FileSystemTimeStorage"]
CS --> CMQ["ChatMessageQueue"]
CS --> SCM["StreamCancellationManager"]
CC --> SCM
```

**Diagram sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [FileSystemTimeStorage.cs:26-866](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L866)

**Section sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

## Performance Considerations
- Time-indexed storage: queries traverse directory trees; ensure appropriate indexing and avoid excessive fan-out by using coarse-grained time ranges when possible.
- Queue limits: ChatMessageQueue caps per-channel queue size to prevent unbounded growth.
- Serialization overhead: JSON serialization per second-level granularity; consider batching or compression if throughput is critical.
- Concurrency: locks protect session and broadcast dictionaries; minimize contention by avoiding long-running work inside locked regions.
- Metrics: ChatSystem provides message metrics to monitor activity; use for capacity planning.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Messages not appearing:
  - Verify session/channel exists and messages are persisted under the correct key.
  - Check time range queries and year loops in sessions.
- Pending messages not updating:
  - Ensure ReadBy is updated via MarkMessageAsRead or MarkMessagesAsRead.
  - For broadcast channels, confirm subscription time and pending filters.
- SSE not delivering updates:
  - Confirm Router.HandleSSE is invoked with the correct channelId.
  - Validate WebUIProvider registration and SSE event emission.
- Stop thinking not working:
  - Ensure StreamCancellationManager is available and CancelStream returns true.
  - Verify client receives the stream stopped event.

**Section sources**
- [SingleChatSession.cs:131-156](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L131-L156)
- [GroupChatSession.cs:149-174](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L149-L174)
- [BroadcastChannel.cs:150-172](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L172)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

## Conclusion
The chat system provides robust, time-indexed persistence, flexible session types, and real-time delivery via SSE. It integrates AI processing with tooling and cancellation controls, and offers scalable patterns through per-channel queues and broadcast channels. The architecture balances simplicity and extensibility, enabling seamless communication with silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Initialize and use ChatSystem:
  - Obtain ChatSystem from ServiceLocator.
  - Create or reuse sessions via GetOrCreateSession or CreateGroupSession.
  - Add messages with AddMessage and retrieve with GetMessages.
  - Manage read status with MarkMessageAsRead.

- Send a message:
  - Call ChatController.SendMessage with a valid channelId and content.
  - The controller forwards to WebUIProvider and persists via ChatSystem.

- Receive messages via SSE:
  - Access /api/chat/stream with a channelId query parameter.
  - Router handles the connection and streams updates to the client.

- Stop thinking:
  - Call /api/chat/stop with the target channelId.
  - StreamCancellationManager cancels the stream and notifies the client.

- Upload a file:
  - POST /api/chat/upload with JSON body containing channelId and filePath (or multipart/form-data).
  - The controller validates, persists file metadata, pushes via SSE, and triggers AI processing.

**Section sources**
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
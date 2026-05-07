# Chat System API

<cite>
**Referenced Files in This Document**
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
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
This document provides comprehensive API documentation for the Chat System in Silicon Life Collective. It covers the chat message model, session management, broadcast channels, message persistence, streaming cancellation, file uploads, and the Web API surface for real-time chat and history retrieval. It also includes diagrams, examples, and guidance on concurrency, ordering, and error recovery.

## Project Structure
The chat system spans core domain logic and Web API controllers:
- Core chat domain: interfaces, sessions, messages, queues, and cancellation management
- Persistence: time-indexed storage for message history
- Web API: endpoints for streaming, sending messages, uploading files, and retrieving chat history

```mermaid
graph TB
subgraph "Core Chat"
IChat["IChatService"]
Simple["SimpleChatService"]
Base["SessionBase"]
Single["SingleChatSession"]
Group["GroupChatSession"]
Broadcast["BroadcastChannel"]
Msg["ChatMessage"]
Meta["FileMetadata"]
Queue["ChatMessageQueue"]
Cancel["StreamCancellationManager"]
Sys["ChatSystem"]
end
subgraph "Web API"
Ctrl["ChatController"]
HistCtrl["ChatHistoryController"]
end
IChat --> Simple
Base --> Single
Base --> Group
Base --> Broadcast
Msg --> Single
Msg --> Group
Msg --> Broadcast
Meta --> Msg
Queue --> Sys
Cancel --> Ctrl
Sys --> Single
Sys --> Group
Sys --> Broadcast
Ctrl --> Sys
HistCtrl --> Sys
```

**Diagram sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:21-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L201)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ChatSystem.cs:20-439](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L439)
- [ChatController.cs:26-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L26-L85)
- [ChatHistoryController.cs:23-62](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L23-L62)

**Section sources**
- [ChatSystem.cs:20-439](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L439)
- [ChatController.cs:26-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L26-L85)
- [ChatHistoryController.cs:23-62](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L23-L62)

## Core Components
- IChatService: minimal contract for pending messages, marking processed, and adding messages.
- SimpleChatService: in-memory implementation for testing.
- SessionBase: abstract base for sessions with deterministic IDs and common operations.
- SingleChatSession: per-user single chat backed by time-indexed storage.
- GroupChatSession: persistent group chat with fixed session ID and metadata.
- BroadcastChannel: open channel with dynamic subscribers and pending messages filtered by subscription time.
- ChatMessage: message schema including roles, tool calls/results, tokens, and file metadata.
- FileMetadata: file descriptor for file-type messages.
- ChatMessageQueue: per-channel FIFO queue enforcing concurrency and limits.
- StreamCancellationManager: manages cancellation tokens for active AI streams.
- ChatSystem: central orchestrator for sessions, persistence, and broadcast.

**Section sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:21-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L201)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ChatSystem.cs:20-439](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L439)

## Architecture Overview
High-level flow:
- Clients send messages via Web API endpoints.
- ChatSystem routes messages to appropriate sessions.
- Sessions persist messages to time-indexed storage.
- Streaming responses are managed with cancellation tokens.
- History endpoints query sessions and optionally merge tool call/result messages.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Router as "Router"
participant Sys as "ChatSystem"
participant Sess as "SessionBase"
participant Store as "ITimeStorage"
Client->>Ctrl : "POST /api/chat/stream?channelId=..."
Ctrl->>Router : "HandleSSE(context, userId, channelId)"
Router-->>Client : "SSE stream"
Client->>Ctrl : "POST /api/chat/send"
Ctrl->>Sys : "AddMessage(senderId, channelId, content)"
Sys->>Sess : "GetSessionByChannelId(channelId)"
Sess->>Store : "Write(timestamp, message)"
Store-->>Sess : "OK"
Sess-->>Sys : "OK"
Sys-->>Ctrl : "OK"
Ctrl-->>Client : "{success : true}"
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatSystem.cs:37-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L37-L59)
- [SingleChatSession.cs:58-67](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L58-L67)
- [GroupChatSession.cs:94-102](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L94-L102)
- [BroadcastChannel.cs:104-113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L104-L113)

## Detailed Component Analysis

### IChatService and SimpleChatService
- IChatService defines pending retrieval, marking processed, and adding messages.
- SimpleChatService provides a thread-safe in-memory implementation keyed by receiver ID.

```mermaid
classDiagram
class IChatService {
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageProcessed(receiverId, messageId) void
+AddMessage(senderId, receiverId, message) void
}
class SimpleChatService {
-_inbox : Dictionary~Guid, ChatMessage[]~
-_lock : object
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageProcessed(receiverId, messageId) void
+AddMessage(senderId, receiverId, message) void
}
IChatService <|.. SimpleChatService
```

**Diagram sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

**Section sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

### SessionBase, SingleChatSession, GroupChatSession, BroadcastChannel
- SessionBase defines deterministic session IDs and common operations.
- SingleChatSession persists to time-indexed storage and supports pending/read tracking.
- GroupChatSession uses a fixed session ID and persists metadata.
- BroadcastChannel supports dynamic subscriptions and pending messages filtered by subscription time.

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Id : Guid
+Type : SessionType
+Name : string
+Members : Guid[]
+ComputeDeterministicId(members) Guid
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class SingleChatSession {
-_storage : ITimeStorage
-_storageKey : string
+Participant1 : Guid
+Participant2 : Guid
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class GroupChatSession {
-_storage : ITimeStorage
-_metaKey : string
+AddMember(memberId) void
+RemoveMember(memberId) void
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class BroadcastChannel {
-_subscriptions : Dictionary~Guid, DateTime~
+Subscribe(beingId) void
+Unsubscribe(beingId) void
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:21-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L201)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)

**Section sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:21-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L201)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)

### ChatMessage and FileMetadata
- ChatMessage includes identifiers, content, timestamps, type, read acknowledgments, roles, tool call metadata, and optional file metadata.
- FileMetadata describes file path, name, size, MIME type, locality, and upload timestamp.

```mermaid
classDiagram
class ChatMessage {
+Id : Guid
+SenderId : Guid
+ChannelId : Guid
+Content : string
+Timestamp : DateTime
+Type : MessageType
+ReadBy : Guid[]
+Role : MessageRole
+ToolCallId : string
+ToolCallsJson : string
+Thinking : string
+PromptTokens : int
+CompletionTokens : int
+TotalTokens : int
+FileMetadata : FileMetadata
}
class FileMetadata {
+FilePath : string
+FileName : string
+FileSize : long
+MimeType : string
+IsLocalPath : bool
+UploadedAt : DateTime
}
ChatMessage --> FileMetadata : "optional"
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

### ChatMessageQueue and StreamCancellationManager
- ChatMessageQueue serializes processing per channel with a bounded queue and processing flag.
- StreamCancellationManager creates and cancels cancellation tokens per channel for active AI streams.

```mermaid
classDiagram
class ChatMessageQueue {
+Enqueue(channelId, message) int
+TryDequeue(channelId) bool
+MarkComplete(channelId) void
+IsProcessing(channelId) bool
+GetQueueLength(channelId) int
+GetQueuePosition(channelId) int
+ClearQueue(channelId) void
}
class StreamCancellationManager {
+CreateToken(channelId) CancellationToken
+CancelStream(channelId) bool
+CompleteStream(channelId) void
+HasActiveStream(channelId) bool
+CancelAll() void
}
```

**Diagram sources**
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

**Section sources**
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

### ChatSystem Orchestration
- ChatSystem manages sessions, loads group sessions from storage, routes messages, and aggregates pending items and metrics.

```mermaid
flowchart TD
Start(["AddMessage/Get*"]) --> Route["Resolve Session by ChannelId"]
Route --> Exists{"Session Exists?"}
Exists -- Yes --> Persist["Session.AddMessage(...)"]
Exists -- No --> Create["Create/Reuse Session"]
Create --> Persist
Persist --> Done(["Return"])
```

**Diagram sources**
- [ChatSystem.cs:37-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L37-L141)

**Section sources**
- [ChatSystem.cs:20-439](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L439)

### Web API Surface

#### Real-time Streaming Endpoint
- Endpoint: GET /api/chat/stream
- Purpose: Establishes a Server-Sent Events (SSE) stream for a given channel.
- Behavior: Delegates to router to handle SSE lifecycle.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Router as "Router"
Client->>Ctrl : "GET /api/chat/stream?channelId=..."
Ctrl->>Router : "HandleSSE(context, userId, channelId)"
Router-->>Client : "SSE events"
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

#### Conversation and Message Retrieval
- GET /api/chat/conversations: Lists sessions for the current user with last message preview.
- GET /api/chat/messages?beingId=...: Retrieves recent messages for a single chat partner.
- GET /api/chat/history?sessionId=...: Retrieves full history for a session.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Sys as "ChatSystem"
Client->>Ctrl : "GET /api/chat/conversations"
Ctrl->>Sys : "GetSessionsForUser(userId, beingIds)"
Sys-->>Ctrl : "List<SessionBase>"
Ctrl-->>Client : "JSON conversations"
Client->>Ctrl : "GET /api/chat/messages?beingId=..."
Ctrl->>Sys : "GetMessages(userId, beingId)"
Sys-->>Ctrl : "List<ChatMessage>"
Ctrl-->>Client : "JSON messages"
```

**Diagram sources**
- [ChatController.cs:229-324](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L229-L324)
- [ChatController.cs:326-373](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L326-L373)
- [ChatSystem.cs:65-70](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L65-L70)

**Section sources**
- [ChatController.cs:229-373](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L229-L373)
- [ChatSystem.cs:65-70](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L65-L70)

#### Sending Messages
- POST /api/chat/send: Sends a message to a channel. The controller delegates to the router for processing and responds with success.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Sys as "ChatSystem"
Client->>Ctrl : "POST /api/chat/send { channelId, content }"
Ctrl->>Sys : "AddMessage(senderId, channelId, content)"
Sys-->>Ctrl : "OK"
Ctrl-->>Client : "{ success : true }"
```

**Diagram sources**
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatSystem.cs:37-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L37-L59)

**Section sources**
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatSystem.cs:37-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L37-L59)

#### Stopping AI Thinking (Cancellation)
- POST /api/chat/stop: Cancels an active AI stream for the specified channel.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Cancel as "StreamCancellationManager"
Client->>Ctrl : "POST /api/chat/stop { channelId }"
Ctrl->>Cancel : "CancelStream(channelId)"
Cancel-->>Ctrl : "bool cancelled"
Ctrl-->>Client : "{ success : bool }"
```

**Diagram sources**
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

#### File Upload
- POST /api/chat/upload: Supports JSON with local path or multipart/form-data with actual file upload.
- Validates size, sanitizes names, stores via storage factory, and adds a file-type message to the chat system.

```mermaid
flowchart TD
Req["Receive Upload Request"] --> Mode{"Content-Type"}
Mode --> |multipart/form-data| Multipart["Parse multipart"]
Mode --> |JSON| JsonPath["Use local path"]
Multipart --> ValidateSize["Validate size <= 100MB"]
JsonPath --> ResolvePath["Resolve full path"]
ResolvePath --> Security["Security check (allowed paths)"]
Security --> Exists{"File exists?"}
Exists --> |No| Error["Return error"]
Exists --> |Yes| CreateMsg["Create ChatMessage with FileMetadata"]
ValidateSize --> CreateMsg
CreateMsg --> Persist["ChatSystem.AddMessage(message)"]
Persist --> Done["Return success JSON"]
```

**Diagram sources**
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)
- [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

**Section sources**
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)
- [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

#### Chat History API
- GET /chat-history and related endpoints provide conversation lists and detailed histories, including merged tool call/result messages.

```mermaid
sequenceDiagram
participant Client as "Client"
participant HistCtrl as "ChatHistoryController"
participant Sys as "ChatSystem"
Client->>HistCtrl : "GET /api/chat-history/conversations?beingId=..."
HistCtrl->>Sys : "GetSessionsForUser(beingId, [userId])"
Sys-->>HistCtrl : "List<SessionBase>"
HistCtrl-->>Client : "JSON conversations"
Client->>HistCtrl : "GET /api/chat-history/messages?sessionId=..."
HistCtrl->>Sys : "GetSession(sessionId)"
Sys-->>HistCtrl : "SessionBase"
HistCtrl-->>Client : "JSON messages (merged tool calls/results)"
```

**Diagram sources**
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)
- [ChatSystem.cs:308-321](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L308-L321)

**Section sources**
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)
- [ChatSystem.cs:308-321](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L308-L321)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and maintains in-memory session registry.
- Sessions depend on ITimeStorage for reads/writes and maintain deterministic IDs.
- Controllers depend on ChatSystem and StreamCancellationManager for runtime operations.
- ChatMessageQueue and StreamCancellationManager are independent utilities used by higher layers.

```mermaid
graph LR
Ctrl["ChatController"] --> Sys["ChatSystem"]
HistCtrl["ChatHistoryController"] --> Sys
Sys --> Single["SingleChatSession"]
Sys --> Group["GroupChatSession"]
Sys --> Broadcast["BroadcastChannel"]
Single --> Store["ITimeStorage"]
Group --> Store
Broadcast --> Store
Ctrl --> Cancel["StreamCancellationManager"]
Sys --> Queue["ChatMessageQueue"]
```

**Diagram sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ChatHistoryController.cs:31-39](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L31-L39)
- [ChatSystem.cs:23-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L23-L35)
- [SingleChatSession.cs:22-28](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L22-L28)
- [GroupChatSession.cs:24-26](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L24-L26)
- [BroadcastChannel.cs:25-27](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L25-L27)
- [ChatMessageQueue.cs:26-29](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L26-L29)
- [StreamCancellationManager.cs:25-26](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L25-L26)

**Section sources**
- [ChatSystem.cs:20-439](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L439)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ChatHistoryController.cs:31-39](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L31-L39)

## Performance Considerations
- Concurrency: Sessions use per-instance locks around storage operations; ChatSystem uses a global lock for session registry mutations. ChatMessageQueue uses a processing flag to serialize per-channel work.
- Ordering: Messages are persisted with timestamps and retrieved sorted by timestamp. Pending queries filter by sender and read acknowledgments.
- Persistence: Time-indexed storage enables efficient latest-N queries and range scans. Group session metadata is persisted separately to stabilize IDs across membership changes.
- Limits: ChatMessageQueue enforces a maximum queue size and drops the oldest item when full.
- Metrics: ChatSystem exposes message metrics aggregation across sessions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Streaming not received: Verify the SSE endpoint is invoked with a valid channel ID and that the router is available.
- Stop thinking has no effect: Ensure a stream exists for the channel; HasActiveStream must return true before cancellation succeeds.
- Upload errors: Check file size limits, allowed paths, and multipart parsing. Confirm storage factory availability for multipart uploads.
- History missing: For broadcast channels, messages are loaded on-demand; ensure the channel exists and messages were persisted.

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)
- [StreamCancellationManager.cs:98-102](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L98-L102)

## Conclusion
The Chat System provides a robust foundation for single and group chats, broadcast channels, message persistence, streaming cancellation, and file uploads. Its modular design separates concerns between orchestration (ChatSystem), session semantics (SessionBase and subclasses), and Web API surfaces, enabling scalable and maintainable chat experiences.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions

- GET /api/chat/stream
  - Query: channelId (required)
  - Response: SSE stream
  - Notes: Delegates to router for SSE handling

- POST /api/chat/send
  - Body: { channelId: string, content: string }
  - Response: { success: boolean, error?: string }

- POST /api/chat/stop
  - Body: { channelId: string }
  - Response: { success: boolean }

- POST /api/chat/upload
  - Body: multipart/form-data or JSON with filePath and channelId
  - Response: { success: boolean, messageId?: string, fileName?: string, fileSize?: number, isLocalPath?: boolean, error?: string }

- GET /api/chat/conversations
  - Response: Array of { sessionId: string, beingId?: string, type: "single"|"group", displayName: string, lastMessage: string, lastTime: string }

- GET /api/chat/messages
  - Query: beingId (required)
  - Response: Array of { id: string, senderId: string, content: string, timestamp: string, isOwn: boolean }

- GET /api/chat/history
  - Query: sessionId (required)
  - Response: { messages: Array of message objects including roles, toolCallsJson, toolCallId, thinking }

- GET /api/chat-history/conversations
  - Query: beingId (required)
  - Response: { conversations: Array of { id, participants, lastMessage, lastMessageTime, messageCount } }

- GET /api/chat-history/messages
  - Query: sessionId (required)
  - Response: { messages: Array of merged tool call/result messages }

**Section sources**
- [ChatController.cs:52-80](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L52-L80)
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:229-324](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L229-L324)
- [ChatController.cs:326-373](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L326-L373)
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)

### Examples

- Establish a chat session and send a message
  - Steps:
    - Obtain or create a session via ChatSystem.GetOrCreateSession or CreateGroupSession
    - Send a message via ChatSystem.AddMessage
    - Retrieve messages via ChatSystem.GetMessages
  - References:
    - [ChatSystem.cs:76-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L76-L101)
    - [ChatSystem.cs:118-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L118-L141)
    - [ChatSystem.cs:37-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L37-L59)
    - [ChatSystem.cs:65-70](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L65-L70)

- Handle streaming responses
  - Steps:
    - Call GET /api/chat/stream with a valid channelId
    - Receive SSE events from the router
  - References:
    - [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

- Manage cancellation mid-think
  - Steps:
    - Call POST /api/chat/stop with the target channelId
    - Verify success and logs
  - References:
    - [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
    - [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

- Upload a file
  - Steps:
    - POST /api/chat/upload with multipart or JSON payload
    - Validate response and confirm message persisted
  - References:
    - [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
    - [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)
    - [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)

- Retrieve chat history
  - Steps:
    - GET /api/chat-history/conversations?beingId=...
    - GET /api/chat-history/messages?sessionId=...
  - References:
    - [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
    - [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)

**Section sources**
- [ChatSystem.cs:76-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L76-L141)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)
- [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)
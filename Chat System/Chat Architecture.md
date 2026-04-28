# Chat Architecture

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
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

## Introduction
This document describes the chat system architecture that manages all chat sessions across the Silicon Life Collective. It focuses on the central ChatSystem class as the main coordinator for session management, message routing, and persistence. It explains the session hierarchy with SessionBase as the abstract base, SingleChatSession for one-on-one conversations, and GroupChatSession for multi-participant chats. It documents the session lifecycle (creation, lookup, and cleanup), the broadcast channel system for system-wide announcements, and the relationship between sessions and channels. Architectural diagrams illustrate component interactions, data flow patterns, and the factory pattern used for session creation. Thread-safety considerations, memory management, and performance optimization strategies are addressed.

## Project Structure
The chat system resides in the SiliconLife.Core.Chat namespace and integrates with storage, logging, and web controllers. Key modules include:
- Central coordinator: ChatSystem
- Session hierarchy: SessionBase, SingleChatSession, GroupChatSession, BroadcastChannel
- Message model: ChatMessage with rich metadata
- Persistence: ITimeStorage and FileSystemTimeStorage
- Concurrency utilities: ChatMessageQueue, StreamCancellationManager
- Web integration: ChatController for HTTP endpoints and SSE streaming

```mermaid
graph TB
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
Q["ChatMessageQueue"]
SCM["StreamCancellationManager"]
end
subgraph "Persistence"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
subgraph "Web Layer"
CC["ChatController"]
end
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
CS --> CM
CS --> ITS
SCS --> ITS
GCS --> ITS
BC --> ITS
FTS --> ITS
CC --> CS
CC --> Q
CC --> SCM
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
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

## Core Components
- ChatSystem: Central coordinator managing sessions, routing messages, persistence, and broadcast channels. It maintains dictionaries for sessions and broadcast channels, guarded by a lock for thread safety. It exposes APIs to add messages, retrieve messages, create sessions, and collect metrics.
- SessionBase: Abstract base defining the session contract, including deterministic ID computation from member GUIDs, and abstract methods for adding messages, retrieving messages, pending messages, and marking read.
- SingleChatSession: One-on-one chat session persisted via ITimeStorage. Implements message storage, retrieval, pending detection, and read marking with per-session locking.
- GroupChatSession: Multi-participant chat session with dynamic member management and identical persistence and read semantics as SingleChatSession.
- BroadcastChannel: System-wide announcement channel with a fixed ID, dynamic subscribers, and pending messages computed from subscription time.
- ChatMessage: Rich message model supporting roles, tool metadata, thinking content, token counts, and file attachments.
- ChatMessageQueue: Per-channel queue ensuring serialized AI processing with concurrency controls and queue limits.
- StreamCancellationManager: Manages cancellation tokens for active AI streams per channel.
- ITimeStorage and FileSystemTimeStorage: Time-indexed storage abstraction and filesystem-backed implementation for efficient temporal queries.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)

## Architecture Overview
The system follows a layered architecture:
- Web layer: ChatController handles HTTP requests, SSE streaming, and delegates chat operations to ChatSystem and concurrency managers.
- Domain layer: ChatSystem orchestrates sessions, broadcasts, and metrics; sessions encapsulate persistence and read semantics.
- Persistence layer: ITimeStorage abstracts time-indexed storage; FileSystemTimeStorage implements hierarchical file-based storage by year/minute/second.

```mermaid
graph TB
CC["ChatController"] --> CS["ChatSystem"]
CS --> SCS["SingleChatSession"]
CS --> GCS["GroupChatSession"]
CS --> BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
ITS --> FTS["FileSystemTimeStorage"]
CC --> Q["ChatMessageQueue"]
CC --> SCM["StreamCancellationManager"]
```

**Diagram sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

## Detailed Component Analysis

### Central Coordinator: ChatSystem
Responsibilities:
- Manage sessions and broadcast channels in dictionaries keyed by deterministic or fixed IDs.
- Provide factory-style methods to create or reuse sessions.
- Route incoming messages to the appropriate session.
- Aggregate pending messages across sessions and compute metrics.
- Broadcast system-wide announcements to BroadcastChannel instances.

Thread-safety:
- Uses a private lock object to guard shared dictionaries and iteration over sessions.

Key APIs:
- AddMessage(senderId, channelId, content, thinking)
- AddMessage(ChatMessage)
- GetMessages(userId, beingId, limit)
- GetOrCreateSession(participant1, participant2)
- GetSessionByChannelId(channelId)
- CreateGroupSession(members, name)
- GetSession(sessionId)
- GetGroupSession(groupId)
- GetPendingMessages(beingId)
- MarkMessageAsRead(messageId, readerId)
- MarkMessagesAsRead(messageIds, readerId)
- GetSessionsForUser(userId, beingIds)
- GetMessageMetrics(minutes)
- GetTotalMessageCount()
- GetOrCreateBroadcastChannel(channelId, name)
- Broadcast(senderId, channelId, content)
- GetPendingBroadcasts(beingId)

```mermaid
classDiagram
class ChatSystem {
-object _lock
-Dictionary~Guid, SessionBase~ _sessions
-Dictionary~Guid, BroadcastChannel~ _broadcastChannels
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(p1, p2)
+GetSessionByChannelId(channelId) SessionBase?
+CreateGroupSession(members, name) SessionBase
+GetSession(sessionId) SessionBase?
+GetGroupSession(groupId) SessionBase?
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetSessionsForUser(userId, beingIds) SessionBase[]
+GetMessageMetrics(minutes) Dictionary~string,int~
+GetTotalMessageCount() int
+GetOrCreateBroadcastChannel(channelId, name) BroadcastChannel
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId) ChatMessage[]
}
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### Session Hierarchy: SessionBase and Concrete Sessions
SessionBase defines:
- Deterministic session ID computed from sorted member GUIDs.
- Abstract contract for message operations and read tracking.

SingleChatSession:
- Two-participant deterministic pairing.
- Persists messages to ITimeStorage with per-session keys.
- Retrieves messages across years and sorts chronologically.
- Pending messages and read marking scan storage by year.

GroupChatSession:
- Dynamic member list with add/remove operations.
- Same persistence and read semantics as SingleChatSession.

BroadcastChannel:
- Fixed channel ID independent of membership.
- Tracks subscriptions with timestamps; pending messages are those posted after subscription time.
- Members list reflects current subscribers.

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
-ComputeDeterministicId(members) Guid
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

### Message Model and Metadata
ChatMessage supports:
- Unique identifiers, sender, channel, content, timestamp, and type.
- Read tracking via a list of reader IDs.
- Roles for AI conversation context.
- Tool call linkage and serialized tool calls.
- Optional thinking content for chain-of-thought reasoning.
- Token accounting for AI messages.
- File metadata for file-type messages.

FileMetadata captures:
- Local or server-relative file path, original name, size, MIME type, locality flag, and upload timestamp.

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
+FileMetadata? FileMetadata
}
class FileMetadata {
+string FilePath
+string FileName
+long FileSize
+string? MimeType
+bool IsLocalPath
+DateTime UploadedAt
}
ChatMessage --> FileMetadata : "has optional"
```

**Diagram sources**
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)

**Section sources**
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)

### Persistence and Storage
ITimeStorage provides:
- Write with IncompleteDate timestamp resolution.
- Read and query by key and time range.
- Automatic JSON serialization/deserialization.

FileSystemTimeStorage implements:
- Hierarchical directory structure by year/minute/second.
- ReaderWriterLockSlim for concurrent reads/writes.
- Efficient scanning across years for message retrieval.

```mermaid
classDiagram
class ITimeStorage {
<<interface>>
+Write~T~(key, timestamp, data)
+Read~T~(key, timestamp) T?
+Query~T~(key, range) TimeEntry[]T~~
+Exists(key) bool
+Delete(key)
}
class FileSystemTimeStorage {
-string _baseDirectory
-ReaderWriterLockSlim _rwLock
+Write~T~(key, timestamp, data)
+Read~T~(key, timestamp) T?
+Query~T~(key, range) TimeEntry[]T~~
+Exists(key) bool
+Delete(key)
}
ITimeStorage <|.. FileSystemTimeStorage
```

**Diagram sources**
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)

**Section sources**
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)

### Broadcast Channels and Announcements
BroadcastChannel:
- Fixed channel ID independent of membership.
- Subscription tracking with per-being subscription timestamps.
- Pending messages filtered by subscription time and read status.
- Persists messages to time-indexed storage.

ChatSystem broadcast APIs:
- Create or reuse a broadcast channel.
- Broadcast messages to a channel, tagging them as system notifications.
- Collect pending broadcasts across all subscribed channels for a being.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
participant ITS as "ITimeStorage"
Client->>CS : Broadcast(senderId, channelId, content)
CS->>CS : lock
CS->>CS : lookup channel
CS->>BC : AddMessage(ChatMessage with SystemNotification)
BC->>ITS : Write(timestamp, message)
CS-->>Client : broadcast acknowledged
```

**Diagram sources**
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [BroadcastChannel.cs:108-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L116)
- [ITimeStorage.cs:27-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L34)

**Section sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

### Session Lifecycle: Creation, Lookup, and Cleanup
Creation:
- SingleChatSession: Deterministic ID from two participants; created via ChatSystem.GetOrCreateSession.
- GroupChatSession: Created via ChatSystem.CreateGroupSession with a member list.
- BroadcastChannel: Created via ChatSystem.GetOrCreateBroadcastChannel with a fixed ID.

Lookup:
- ChatSystem.GetSessionByChannelId(channelId) returns the session if it exists.
- ChatSystem.GetSession(sessionId) returns any session by its ID.
- ChatSystem.GetGroupSession(groupId) filters by session type.

Cleanup:
- No explicit removal APIs are exposed in the analyzed files; sessions remain in dictionaries keyed by their IDs. Broadcast channels are similarly retained.

```mermaid
flowchart TD
Start(["Incoming Message"]) --> Lookup["Lookup Session by ChannelId"]
Lookup --> Found{"Session Found?"}
Found --> |Yes| Route["Route to Session.AddMessage"]
Found --> |No| Create["Create New Session<br/>SingleChatSession or GroupChatSession"]
Create --> Store["Store in ChatSystem.sessions"]
Store --> Route
Route --> Persist["Persist via ITimeStorage"]
Persist --> End(["Done"])
```

**Diagram sources**
- [ChatSystem.cs:106-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L126)
- [SingleChatSession.cs:44-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L44-L52)
- [GroupChatSession.cs:41-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L41-L48)

**Section sources**
- [ChatSystem.cs:73-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L126)
- [SingleChatSession.cs:44-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L44-L52)
- [GroupChatSession.cs:41-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L41-L48)

### Concurrency Utilities: ChatMessageQueue and StreamCancellationManager
ChatMessageQueue:
- Maintains per-channel queues and processing flags.
- Enforces a maximum queue size and logs dropping of oldest messages.
- Serializes processing so only one message per channel is handled at a time.

StreamCancellationManager:
- Registers cancellation tokens per channel.
- Replaces stale tokens and cancels/disposes them on demand.
- Provides methods to check active streams and cancel all on shutdown.

```mermaid
sequenceDiagram
participant UI as "UI"
participant CC as "ChatController"
participant Q as "ChatMessageQueue"
participant SCM as "StreamCancellationManager"
UI->>CC : Send message
CC->>Q : Enqueue(channelId, message)
alt Not processing
CC->>Q : TryDequeue(channelId)
Q-->>CC : Dequeued message
CC->>SCM : CreateToken(channelId)
CC->>CC : Process AI stream
CC->>SCM : CompleteStream(channelId) or CancelStream(channelId)
else Already processing
Q-->>CC : Still queued
end
```

**Diagram sources**
- [ChatMessageQueue.cs:53-134](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L134)
- [StreamCancellationManager.cs:34-102](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L102)
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)

**Section sources**
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)
- [ChatController.cs:345-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L428)

### Web Integration: ChatController
ChatController:
- Exposes endpoints for index, SSE streaming, conversations, messages, history, sending messages, stopping AI thinking, and file uploads.
- Uses ChatSystem for session and message operations.
- Integrates with StreamCancellationManager to stop AI thinking.
- Supports both JSON and multipart/form-data file uploads with security checks.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant CC as "ChatController"
participant CS as "ChatSystem"
participant SCM as "StreamCancellationManager"
Browser->>CC : GET /api/chat/stream?channelId=...
CC->>CC : HandleSSE()
CC->>CC : Route to SSE handler
Browser->>CC : POST /api/chat/send
CC->>CC : Parse request
CC->>CS : AddMessage(...)
CS-->>CC : Acknowledge
CC-->>Browser : {success : true}
Browser->>CC : POST /api/chat/stop
CC->>SCM : CancelStream(channelId)
SCM-->>CC : Cancelled?
CC-->>Browser : {success : true/false}
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

**Section sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and uses a lock to coordinate access to session collections.
- Sessions depend on ITimeStorage for write/read/query operations and maintain per-instance locks for thread safety.
- ChatController depends on ChatSystem, ChatMessageQueue, and StreamCancellationManager for end-to-end chat operations.
- FileSystemTimeStorage implements ITimeStorage and uses ReaderWriterLockSlim for concurrency.

```mermaid
graph LR
CC["ChatController"] --> CS["ChatSystem"]
CS --> ITS["ITimeStorage"]
SCS["SingleChatSession"] --> ITS
GCS["GroupChatSession"] --> ITS
BC["BroadcastChannel"] --> ITS
FTS["FileSystemTimeStorage"] --> ITS
CC --> Q["ChatMessageQueue"]
CC --> SCM["StreamCancellationManager"]
```

**Diagram sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

**Section sources**
- [ChatController.cs:26-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L885)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-152](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L152)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-119](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L119)

## Performance Considerations
- Time-indexed storage: FileSystemTimeStorage organizes entries by year/minute/second, enabling efficient yearly scans for message retrieval and reducing IO overhead.
- Yearly iteration: Sessions iterate backward by year until the requested message count is met, minimizing unnecessary reads.
- Lock granularity: Sessions use per-instance locks to reduce contention; ChatSystem uses a single lock for dictionary operations.
- Queue throttling: ChatMessageQueue enforces a maximum queue size and drops the oldest message when full, preventing unbounded memory growth.
- Token lifecycle: StreamCancellationManager replaces stale tokens and disposes them promptly to avoid resource leaks.
- Metrics aggregation: ChatSystem aggregates metrics across sessions with minimal allocations by iterating and counting.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Broadcast channel not found: ChatSystem logs warnings when broadcasting to a non-existent channel.
- Pending messages not appearing: Verify the being is subscribed to the broadcast channel and that messages were posted after subscription time.
- Read marking not working: Ensure messages are scanned by year and that the reader ID is appended to ReadBy.
- File uploads failing: Check path security restrictions and file size limits; multipart parsing errors are logged.
- Stopping AI thinking: Confirm a stream exists for the channel; cancellation logs success or failure.

Operational tips:
- Monitor logs for warnings and errors emitted by ChatSystem, BroadcastChannel, and ChatController.
- Use GetMessageMetrics to validate activity patterns and detect anomalies.
- For persistent issues, review storage paths and permissions for FileSystemTimeStorage.

**Section sources**
- [ChatSystem.cs:312-323](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L312-L323)
- [BroadcastChannel.cs:137-146](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L137-L146)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

## Conclusion
The chat system architecture centers around ChatSystem as the primary coordinator, with a clear session hierarchy and robust persistence via ITimeStorage. Broadcast channels enable system-wide announcements with dynamic subscriptions. Concurrency is managed through per-session locks, a global ChatSystem lock, and dedicated utilities for queueing and cancellation. The design balances thread safety, scalability, and maintainability, with clear separation between web integration, domain logic, and storage.
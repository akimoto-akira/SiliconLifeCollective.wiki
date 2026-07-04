# Chat System Architecture

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the Chat System architecture with a focus on session types, message handling, and communication patterns. It covers:
- SingleChatSession for one-on-one conversations
- GroupChatSession for multi-participant chats
- BroadcastChannel for system-wide announcements
- ChatMessage model, message queueing, file metadata handling, and stream cancellation mechanisms
- Examples of creating new session types and integrating with the chat system

The system is designed to be persistent (via ITimeStorage), thread-safe, and extensible for different session semantics while providing unified APIs for adding messages, retrieving pending items, and marking read status.

## Project Structure
The Chat System resides under src/SiliconLife.Core/Chat and provides:
- Session abstractions and concrete implementations
- Central orchestration via ChatSystem
- Supporting utilities for queuing, mentions, and streaming cancellation
- A simple in-memory service implementation for testing

```mermaid
graph TB
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
FM["FileMetadata"]
MP["MentionParser"]
Q["ChatMessageQueue"]
SCM["StreamCancellationManager"]
ICS["IChatService"]
SCSvc["SimpleChatService"]
end
CS --> SB
SCS --> SB
GCS --> SB
BC --> SB
CS --> BC
CS --> SCS
CS --> GCS
SCS --> CM
GCS --> CM
BC --> CM
CM --> FM
CS --> Q
CS --> SCM
CS --> MP
ICS --> SCSvc
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)

## Core Components
- SessionBase defines the contract for all sessions: deterministic Id, Type, Name, Members, and operations AddMessage, GetMessages, GetPendingMessages, MarkMessageAsRead, MarkMessagesAsRead.
- SingleChatSession implements one-on-one sessions with deterministic Id derived from participants and time-indexed persistence.
- GroupChatSession implements group sessions with fixed Id, member management, and metadata persistence.
- BroadcastChannel implements system-wide channels with subscription semantics and per-subscriber pending windows.
- ChatMessage carries content, type, timestamps, read receipts, mentions, tool-related fields, AI thinking, media references, token usage, and optional FileMetadata.
- ChatMessageQueue enforces per-channel serialization of AI processing with bounded queues and completion signaling.
- StreamCancellationManager manages CancellationTokenSource instances for active streams, enabling cancellation and cleanup.
- MentionParser extracts @mentions and supports global mentions.
- IChatService and SimpleChatService provide an alternative in-memory messaging interface for testing.

**Section sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)

## Architecture Overview
At runtime, ChatSystem owns and coordinates sessions and broadcast channels. It persists messages using ITimeStorage and exposes high-level APIs for adding messages, retrieving pending items, and broadcasting. Sessions implement their own persistence and read-marking logic. The queue and cancellation manager support asynchronous AI processing and user-initiated cancellation.

```mermaid
sequenceDiagram
participant Client as "Client Code"
participant CS as "ChatSystem"
participant SB as "SessionBase"
participant Store as "ITimeStorage"
participant Q as "ChatMessageQueue"
participant SCM as "StreamCancellationManager"
Client->>CS : AddMessage(senderId, channelId, content)
CS->>CS : GetSessionByChannelId(channelId)
CS-->>SB : SessionBase instance
SB->>Store : Write(timeKey, ChatMessage)
Note over SB,Store : Persistent append by timestamp
Client->>Q : Enqueue(channelId, message)
Q-->>Client : position
Client->>Q : TryDequeue(channelId) -> QueuedMessage
Client->>SCM : CreateToken(channelId)
SCM-->>Client : CancellationToken
Client->>Client : Process AI stream (observe token)
Client->>Q : MarkComplete(channelId)
Client->>SCM : CompleteStream(channelId)
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)

## Detailed Component Analysis

### Session Types and Relationships
```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+override Guid Id
+override SessionType Type
+override string Name
+override Guid[] Members
}
class GroupChatSession {
+override Guid Id
+override SessionType Type
+override string Name
+override Guid[] Members
+AddMember(memberId)
+RemoveMember(memberId)
}
class BroadcastChannel {
+override Guid Id
+override SessionType Type
+override string Name
+override Guid[] Members
+Subscribe(beingId)
+Unsubscribe(beingId)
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
+Guid[] MentionedIds
+MessageRole Role
+string ToolCallId
+string ToolCallsJson
+string Thinking
+string ImageUrl
+string ImageData
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+FileMetadata FileMetadata
}
class FileMetadata {
+string FilePath
+string FileName
+long FileSize
+string MimeType
+bool IsLocalPath
+DateTime UploadedAt
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
ChatMessage --> FileMetadata : "optional"
```

**Diagram sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)

**Section sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)

### SingleChatSession: One-on-One Conversations
- Deterministic Id computed from both participants; ensures consistent routing regardless of argument order.
- Persists messages using ITimeStorage keyed by session Id and time granularity.
- Pending messages are those not sent by the participant and not marked read.
- Read marking updates persisted entries.

Operational flow:
```mermaid
flowchart TD
Start(["AddMessage"]) --> Persist["Write to storage with time key"]
Persist --> Done(["Done"])
```

**Diagram sources**
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

**Section sources**
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

### GroupChatSession: Multi-Participant Chats
- Fixed session Id allows stable membership changes without breaking history.
- Maintains members list and persists metadata separately for quick discovery and recovery.
- Supports adding/removing members and updating metadata atomically within locks.
- Message retrieval and pending computation mirror SingleChatSession semantics.

Operational flow:
```mermaid
flowchart TD
Start(["AddMember/RemoveMember"]) --> UpdateMembers["Update Members list"]
UpdateMembers --> SaveMeta["Save metadata to storage"]
SaveMeta --> Done(["Done"])
```

**Diagram sources**
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)

**Section sources**
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)

### BroadcastChannel: System-Wide Announcements
- Fixed channel Id independent of membership; subscribers join dynamically.
- Subscription time determines the window for “pending” messages for each subscriber.
- Provides Subscribe/Unsubscribe and subscription time queries.
- Pending messages exclude sender and already-read entries after subscription time.

Operational flow:
```mermaid
flowchart TD
Start(["Subscribe(beingId)"]) --> RecordSub["Record subscription time"]
RecordSub --> AddMember["Add to Members"]
AddMember --> Done(["Done"])
```

**Diagram sources**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

**Section sources**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

### ChatMessage Model and File Metadata Handling
- ChatMessage includes rich fields for roles, tool calls, AI thinking, vision/audio inputs, token usage, and optional FileMetadata.
- FileMetadata describes identity, size, MIME type, path locality, and upload time for attachments.
- Mentions are parsed into MentionedIds, supporting global mentions via a special sentinel value.

Integration points:
- MentionParser extracts @mentions based on session members and configured nicknames.
- FileMetadata is attached when MessageType is File.

**Section sources**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

### Message Queue System
- Per-channel FIFO queue with bounded capacity; oldest dropped when full.
- Ensures only one message per channel is processed at a time via processing flags.
- Exposes Enqueue, TryDequeue, MarkComplete, IsProcessing, GetQueueLength/Position, ClearQueue.

Typical usage pattern:
```mermaid
sequenceDiagram
participant App as "App"
participant Q as "ChatMessageQueue"
App->>Q : Enqueue(channelId, message)
loop Poll
App->>Q : TryDequeue(channelId)
alt Dequeued
App->>App : Process AI
App->>Q : MarkComplete(channelId)
else No message or busy
App->>App : Sleep / backoff
end
end
```

**Diagram sources**
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)

**Section sources**
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)

### Stream Cancellation Mechanisms
- StreamCancellationManager maintains per-channel CancellationTokenSource instances.
- CreateToken replaces stale tokens and returns a fresh token.
- CancelStream cancels and disposes the token; CompleteStream cleans up normal completion.
- HasActiveStream indicates if a stream is in progress; CancelAll performs shutdown cleanup.

Usage sequence:
```mermaid
sequenceDiagram
participant App as "App"
participant SCM as "StreamCancellationManager"
App->>SCM : CreateToken(channelId)
SCM-->>App : CancellationToken
App->>App : Start AI stream (observe token)
alt User cancels
App->>SCM : CancelStream(channelId)
else Normal finish
App->>SCM : CompleteStream(channelId)
end
```

**Diagram sources**
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)

**Section sources**
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)

### Orchestration and Communication Patterns
- ChatSystem centralizes session and broadcast channel lifecycle, loading existing group sessions from storage on startup.
- Provides methods to add messages, retrieve recent/pending messages, mark reads, gather metrics, and broadcast system notifications.
- Integrates with mention parsing and supports both single and group sessions uniformly through SessionBase.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CS as "ChatSystem"
participant SB as "SessionBase"
participant Store as "ITimeStorage"
Client->>CS : GetOrCreateSession(p1, p2)
CS-->>Client : SingleChatSession
Client->>SB : AddMessage(ChatMessage)
SB->>Store : Write(timeKey, ChatMessage)
Client->>CS : CreateGroupSession(members, name)
CS-->>Client : GroupChatSession
Client->>SB : AddMember(...)
Client->>SB : AddMessage(ChatMessage)
Client->>CS : GetOrCreateBroadcastChannel(id, name)
CS-->>Client : BroadcastChannel
Client->>CS : Broadcast(senderId, channelId, content)
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and orchestrates SessionBase implementations and BroadcastChannel.
- Sessions depend on ITimeStorage for write/query operations and maintain internal locks for thread safety.
- ChatMessageQueue and StreamCancellationManager are stateful helpers used by consumers around ChatSystem.
- MentionParser relies on external services (e.g., being registry) to resolve names to IDs.

```mermaid
graph LR
CS["ChatSystem"] --> SB["SessionBase"]
CS --> BC["BroadcastChannel"]
SB --> Store["ITimeStorage"]
BC --> Store
CS --> Q["ChatMessageQueue"]
CS --> SCM["StreamCancellationManager"]
CS --> MP["MentionParser"]
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Performance Considerations
- Persistence strategy uses time-indexed writes; reading recent messages leverages latest queries to avoid scanning entire histories.
- Bounded queues prevent unbounded memory growth during bursts; oldest messages are dropped when limits are reached.
- Locks protect critical sections in sessions and queue operations; keep processing short and offload heavy work to background tasks.
- For large groups or high-frequency broadcasts, consider pagination and batching read-marking operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing group sessions on startup: Ensure storage contains valid metadata under the expected keys and that session Ids parse correctly.
- Messages not appearing: Verify session existence and correct channelId mapping; check storage write paths and permissions.
- Stale or missing cancellation tokens: Use CreateToken before starting a stream; ensure CancelStream or CompleteStream is called on all exit paths.
- Queue saturation: Monitor queue length and position; increase MaxQueueSize cautiously and investigate slow consumers.
- Mentions not resolved: Confirm being registry availability and nickname configuration; validate session members include the target.

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)

## Conclusion
The Chat System provides a robust, extensible foundation for one-on-one, group, and broadcast communications with strong persistence, clear separation of concerns, and practical utilities for queuing and cancellation. Its design enables straightforward integration and extension for new session types and advanced workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a New Session Type
Steps to introduce a new session type:
- Implement a new class deriving from SessionBase, defining Id, Type, Name, Members, and implementing required methods.
- Decide on persistence strategy (time-indexed vs. non-time-keyed) and storage keys.
- Integrate with ChatSystem by exposing creation/retrieval methods and ensuring proper initialization and loading.
- If needed, update ChatSystem’s session enumeration and metrics collection.

Example reference points:
- Base contract and ID generation: [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- Concrete examples: [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs), [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs), [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- Orchestration entry points: [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

**Section sources**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

### Integrating With the Chat System
Common integration patterns:
- Obtain or create a session:
  - One-on-one: use GetOrCreateSession with two participant IDs.
  - Group: use CreateGroupSession with members and optional fixed session Id.
  - Broadcast: use GetOrCreateBroadcastChannel with a well-known channel Id.
- Send messages:
  - Use ChatSystem.AddMessage with sender, channel, and content.
  - For rich payloads, construct ChatMessage with metadata and call AddMessage(ChatMessage).
- Retrieve pending messages:
  - Use ChatSystem.GetPendingMessages for a being across all sessions.
  - Use session-specific GetPendingMessages for targeted checks.
- Mark messages as read:
  - Use MarkMessageAsRead or MarkMessagesAsRead on ChatSystem or individual sessions.
- Queue AI processing:
  - Enqueue messages with ChatMessageQueue, dequeue when idle, process with a CancellationToken from StreamCancellationManager, then mark complete.

Reference points:
- Session management and broadcasting: [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- Message model and mentions: [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs), [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- Queue and cancellation: [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs), [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- Alternative in-memory service: [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs), [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
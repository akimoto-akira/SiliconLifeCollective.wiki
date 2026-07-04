# Session Base Class

<cite>
**Referenced Files in This Document**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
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
This document explains the foundational chat session layer centered around the SessionBase abstract class and its concrete implementations. It covers:
- The SessionType enum and how it influences behavior
- Deterministic ID generation using MD5 hashing of sorted member GUIDs
- Core message management methods (AddMessage, GetMessages with pagination, unread tracking via GetPendingMessages)
- Read status management (MarkMessageAsRead, MarkMessagesAsRead)
- Guidance for extending SessionBase to implement custom session types and best practices

The goal is to provide a clear, code-backed understanding of how sessions are identified, persisted, queried, and updated across single chats, group chats, and broadcast channels.

## Project Structure
The session subsystem lives under the Chat namespace and integrates with time-indexed storage for persistence. Key files include:
- SessionBase: abstract base defining the contract and deterministic ID helper
- SingleChatSession: two-party private chat with deterministic channel ID
- GroupChatSession: multi-party chat with fixed session ID and metadata persistence
- BroadcastChannel: system-wide channel with subscription semantics
- ChatMessage: message model including read tracking and AI-related fields
- ITimeStorage: time-indexed storage interface used by all sessions
- ChatSystem: orchestrator that manages sessions and broadcasts

```mermaid
graph TB
subgraph "Chat Layer"
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
end
subgraph "Storage"
ITS["ITimeStorage"]
end
CS["ChatSystem"]
SB --> SCS
SB --> GCS
SB --> BC
SCS --> ITS
GCS --> ITS
BC --> ITS
CS --> SB
CS --> BC
SCS --> CM
GCS --> CM
BC --> CM
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

**Section sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

## Core Components
- SessionBase defines the common API surface for all chat sessions:
  - Properties: Id, Type, Name, Members
  - Deterministic ID computation helper: ComputeDeterministicId
  - Message operations: AddMessage, GetMessages(limit), GetPendingMessages(participantId)
  - Read status updates: MarkMessageAsRead(messageId, readerId), MarkMessagesAsRead(messageIds, readerId)
- SessionType enum controls session behavior:
  - SingleChat: two participants; Id derived deterministically from members
  - GroupChat: multiple participants; Id is fixed and stable across membership changes
  - Broadcast: open channel; Id is fixed; pending messages depend on subscription time

Key behaviors:
- Deterministic IDs ensure consistent identification across restarts when based on members
- Time-indexed storage persists messages and supports efficient retrieval and filtering
- ReadBy lists track per-message read status per participant

**Section sources**
- [SessionBase.cs:22-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L22-L98)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

## Architecture Overview
The session architecture separates concerns between:
- Session contracts and shared logic (SessionBase)
- Concrete session strategies (SingleChatSession, GroupChatSession, BroadcastChannel)
- Storage abstraction (ITimeStorage)
- Orchestration (ChatSystem)

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+ComputeDeterministicId(members) Guid
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+override Id
+override Type
+override AddMessage()
+override GetMessages()
+override GetPendingMessages()
+override MarkMessageAsRead()
+override MarkMessagesAsRead()
}
class GroupChatSession {
+override Id
+override Type
+AddMember(memberId) void
+RemoveMember(memberId) void
+override AddMessage()
+override GetMessages()
+override GetPendingMessages()
+override MarkMessageAsRead()
+override MarkMessagesAsRead()
}
class BroadcastChannel {
+override Id
+override Type
+Subscribe(beingId) void
+Unsubscribe(beingId) void
+GetSubscriptionTime(beingId) DateTime?
+override AddMessage()
+override GetMessages()
+override GetPendingMessages()
+override MarkMessageAsRead()
+override MarkMessagesAsRead()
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
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data)
+Query(key, range) TimeEntry[]
+QueryLatest(key, limit) TimeEntry[]
+Count(key, range) int
+Search(key, keyword, maxCount) TimeEntry[]
+...
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
SingleChatSession --> ITimeStorage : "uses"
GroupChatSession --> ITimeStorage : "uses"
BroadcastChannel --> ITimeStorage : "uses"
SingleChatSession --> ChatMessage : "persists"
GroupChatSession --> ChatMessage : "persists"
BroadcastChannel --> ChatMessage : "persists"
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

## Detailed Component Analysis

### SessionBase Abstract Class
Responsibilities:
- Defines the canonical session contract (Id, Type, Name, Members)
- Provides deterministic ID generation from member GUIDs
- Declares core message and read-status APIs

Deterministic ID generation:
- Sorts member GUIDs as strings, concatenates them, hashes with MD5, and constructs a Guid
- Ensures consistent session identification across restarts for member-based sessions

Core methods:
- AddMessage: persist a new message
- GetMessages(limit): retrieve recent messages ordered by timestamp ascending
- GetPendingMessages(participantId): return unread messages for a specific participant
- MarkMessageAsRead(messageId, readerId): mark one message as read
- MarkMessagesAsRead(messageIds, readerId): batch-mark messages as read

Best practices:
- Implement thread-safe access to storage and in-memory state
- Ensure Id is immutable once computed for member-derived sessions
- Keep Name and Members synchronized with persistence where applicable

**Section sources**
- [SessionBase.cs:22-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L22-L98)

#### Deterministic ID Generation Flow
```mermaid
flowchart TD
Start(["ComputeDeterministicId"]) --> Sort["Sort member GUIDs by string representation"]
Sort --> Concat["Concatenate sorted GUIDs into a single string"]
Concat --> Hash["Compute MD5 hash over UTF-8 bytes"]
Hash --> NewGuid["Construct Guid from hash bytes"]
NewGuid --> End(["Return deterministic Guid"])
```

**Diagram sources**
- [SessionBase.cs:56-62](file://src/SiliconLife.Core/Chat/SessionBase.cs#L56-L62)

### SingleChatSession
Behavior:
- Two-party chat between Participant1 and Participant2
- Id is computed deterministically from Members (two GUIDs)
- Persists messages via ITimeStorage keyed by session Id
- Supports pagination via GetMessages(limit)
- Tracks unread messages per participant using ReadBy list

Thread safety:
- Uses a lock object to serialize concurrent operations

Persistence details:
- Writes each message at its timestamp level
- Reads latest N entries directly from storage and sorts by timestamp ascending

Read status:
- MarkMessageAsRead finds the message by Id and adds readerId to ReadBy
- MarkMessagesAsRead efficiently marks multiple messages by scanning and updating

**Section sources**
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)

### GroupChatSession
Behavior:
- Multi-party chat with a fixed session Id to maintain stability when members change
- Maintains metadata (Name, Members, Type, UpdatedAt) persisted separately
- Provides AddMember and RemoveMember with metadata updates

Persistence details:
- Messages stored under a key derived from the fixed session Id
- Metadata stored under a separate non-time-indexed key

Read status:
- Same semantics as SingleChatSession using ReadBy

**Section sources**
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)

### BroadcastChannel
Behavior:
- Open channel with a fixed Id; subscribers receive only messages posted after their subscription time
- Members reflect active subscribers
- Subscribe/Unsubscribe manage subscriber lists and timestamps
- Pending messages exclude the sender and respect ReadBy

Read status:
- MarkMessageAsRead and MarkMessagesAsRead update ReadBy in storage

**Section sources**
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)

### ChatMessage Model
Highlights:
- Unique Id, SenderId, ChannelId, Content, Timestamp, Type
- ReadBy tracks which participants have read the message
- MentionedIds supports @mentions
- AI integration fields: Role, ToolCallId, ToolCallsJson, Thinking, ImageUrl, ImageData, token counts
- Optional FileMetadata for file-type messages

Usage in sessions:
- Sessions persist ChatMessage instances and use ReadBy for unread calculations

**Section sources**
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)

### Storage Abstraction (ITimeStorage)
Capabilities:
- Write/Read/Delete by key and IncompleteDate timestamp
- Query by key and optional time range
- QueryLatest for most recent entries ignoring ranges
- Count, Search, GetEarliestTimestamp, GetLatestTimestamp, and more

Sessions rely on:
- Write with timestamp for message persistence
- QueryLatest for efficient recent message retrieval
- Query for full scans needed by read status updates and pending calculations

**Section sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

### ChatSystem Orchestration
Responsibilities:
- Manages session lifecycle (create, reuse, load)
- Routes messages to appropriate sessions
- Aggregates pending messages and read updates across sessions
- Manages broadcast channels and subscriptions

Key flows:
- GetOrCreateSession ensures single chats exist for user-being pairs
- CreateGroupSession creates or reuses group sessions with fixed Id
- LoadGroupChatSessions restores group sessions from storage on startup
- GetPendingMessages aggregates unread messages across sessions
- MarkMessageAsRead/MarkMessagesAsRead propagate read updates to all sessions

**Section sources**
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

## Dependency Analysis
- SessionBase depends on no external components but exposes deterministic ID computation
- Concrete sessions depend on ITimeStorage for persistence
- ChatSystem depends on SessionBase and BroadcastChannel abstractions
- ChatMessage is a pure data model used across sessions

```mermaid
graph LR
SB["SessionBase"] --> |defines| SCS["SingleChatSession"]
SB --> |defines| GCS["GroupChatSession"]
SB --> |defines| BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
CS["ChatSystem"] --> SB
CS --> BC
SCS --> CM["ChatMessage"]
GCS --> CM
BC --> CM
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

**Section sources**
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

## Performance Considerations
- Use QueryLatest for recent message retrieval to avoid scanning entire histories
- Batch read updates via MarkMessagesAsRead to minimize storage writes
- For large groups, consider indexing strategies or caching frequently accessed metadata
- Avoid unnecessary sorting in memory by leveraging storage ordering where possible
- Be mindful of lock granularity to prevent contention in high-throughput scenarios

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing messages after restart:
  - Verify storage keys and timestamps; ensure Write uses correct IncompleteDate
  - Confirm LoadGroupChatSessions successfully reads metadata and reconstructs sessions
- Incorrect pending messages:
  - Check ReadBy population via MarkMessageAsRead/MarkMessagesAsRead
  - For BroadcastChannel, ensure subscribers are registered before expecting pending messages
- Duplicate sessions:
  - Validate deterministic Id computation for SingleChatSession; ensure consistent member order
  - For GroupChatSession, confirm fixed session Id usage and metadata consistency

Operational checks:
- Inspect logs for session creation, message addition, and read updates
- Validate storage existence and query results for session keys

**Section sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [SingleChatSession.cs:59-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L148)
- [GroupChatSession.cs:107-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L193)
- [BroadcastChannel.cs:105-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L191)

## Conclusion
SessionBase provides a robust foundation for chat sessions with deterministic identification, consistent message management, and read status tracking. Concrete implementations tailor behavior for single chats, group chats, and broadcast channels while sharing a unified API. By leveraging time-indexed storage and careful synchronization, the system ensures reliable persistence and predictable behavior across restarts and concurrent operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Extending SessionBase: Best Practices
- Choose an Id strategy:
  - Member-derived deterministic Id for closed sets (e.g., SingleChatSession)
  - Fixed Id for evolving memberships (e.g., GroupChatSession, BroadcastChannel)
- Thread safety:
  - Protect shared state and storage calls with locks
- Persistence:
  - Use ITimeStorage.Write with precise timestamps
  - Persist metadata separately if needed (as in GroupChatSession)
- Read status:
  - Maintain ReadBy lists and update via provided methods
- Pagination:
  - Use GetMessages(limit) and sort by timestamp ascending
- Unread calculation:
  - Exclude sender and filter by ReadBy in GetPendingMessages
- Logging:
  - Log important lifecycle events for observability

Example patterns (paths only):
- Deterministic Id computation: [SessionBase.cs:56-62](file://src/SiliconLife.Core/Chat/SessionBase.cs#L56-L62)
- Recent message retrieval: [SingleChatSession.cs:70-88](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L70-L88)
- Unread messages: [SingleChatSession.cs:91-107](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L91-L107)
- Mark single read: [SingleChatSession.cs:110-126](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L110-L126)
- Mark multiple read: [SingleChatSession.cs:129-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L129-L148)
- Group metadata persistence: [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)
- Broadcast subscription semantics: [BroadcastChannel.cs:67-102](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L67-L102)

**Section sources**
- [SessionBase.cs:56-62](file://src/SiliconLife.Core/Chat/SessionBase.cs#L56-L62)
- [SingleChatSession.cs:70-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L70-L148)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)
- [BroadcastChannel.cs:67-102](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L67-L102)
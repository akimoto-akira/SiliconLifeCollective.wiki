# Session Management

<cite>
**Referenced Files in This Document**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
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
This document explains the session management system used for inter-being communication and group collaboration. It covers:
- The abstract base class that defines common behavior for all sessions
- Single chat sessions for one-on-one conversations between a user and an AI being
- Group chat sessions for multi-participant discussions with stable IDs and member management
- Broadcast channels for system-wide announcements
- Session lifecycle, message routing, persistence, and read tracking
- Practical examples of creating sessions, managing participants, and handling messages

The design emphasizes deterministic session identification, time-indexed persistence, and clear separation of concerns between session orchestration (ChatSystem) and storage (ITimeStorage).

## Project Structure
The session management system is implemented under the Chat subsystem and integrates with the time-indexed storage layer. Key files include:
- Abstract base and concrete session types
- Central orchestrator for sessions and broadcasts
- Message model and role/type enums
- Storage interface and file-system implementation

```mermaid
graph TB
subgraph "Chat Layer"
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CS["ChatSystem"]
CM["ChatMessage"]
end
subgraph "Storage Layer"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
SB --> SCS
SB --> GCS
SB --> BC
CS --> SB
CS --> ITS
SCS --> ITS
GCS --> ITS
BC --> ITS
FTS --> ITS
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)

**Section sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)

## Core Components
- SessionBase: Defines the shared contract for all sessions, including ID, type, name, members, and core operations like adding messages, retrieving recent/pending messages, and marking as read. It also provides a deterministic ID computation utility based on sorted member GUIDs.
- SingleChatSession: Implements a two-party conversation with a deterministic ID derived from its two participants. Messages are persisted via ITimeStorage keyed by session ID.
- GroupChatSession: Implements a multi-member group chat with a fixed session ID to ensure stability when membership changes. Includes AddMember/RemoveMember and metadata persistence.
- BroadcastChannel: Implements a publish-subscribe channel where subscribers receive only messages posted after their subscription time. Members reflect active subscribers.
- ChatMessage: Represents a message with sender, channel, content, timestamp, type, read tracking, mentions, and optional AI-related fields such as role, tool calls, thinking, and media references.
- ChatSystem: Orchestrates session creation/retrieval, message routing, pending message aggregation, metrics, and broadcast channels. Loads existing group sessions from storage at startup.
- ITimeStorage and FileSystemTimeStorage: Provide time-indexed persistence using a hierarchical directory layout keyed by logical keys and timestamps.

**Section sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)

## Architecture Overview
The system separates concerns across three layers:
- Orchestration: ChatSystem manages session instances, routes messages, aggregates pending messages, and coordinates broadcasts.
- Sessions: SessionBase and its implementations encapsulate per-conversation semantics, member management, and read tracking.
- Persistence: ITimeStorage abstracts time-indexed storage; FileSystemTimeStorage implements it using a structured directory hierarchy.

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
#ComputeDeterministicId(members) Guid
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
class ChatSystem {
+GetOrCreateSession(p1,p2) SessionBase
+CreateGroupSession(members,name,fixedId) SessionBase
+GetSessionByChannelId(channelId) SessionBase
+GetSession(sessionId) SessionBase
+GetGroupSession(groupId) SessionBase
+GetSessionsForUser(userId,beingIds) SessionBase[]
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageAsRead(messageId,readerId)
+MarkMessagesAsRead(messageIds,readerId)
+GetOrCreateBroadcastChannel(channelId,name) BroadcastChannel
+Broadcast(senderId,channelId,content)
+GetPendingBroadcasts(beingId) ChatMessage[]
+MarkBroadcastAsRead(messageId,readerId)
}
class ITimeStorage {
<<interface>>
+Write(key,timestamp,data)
+QueryLatest(key,limit) TimeEntry[]
+Query(key,range) TimeEntry[]
+Count(...)
+DeleteRange(...)
+Search(...)
+GetEarliestTimestamp()
+GetLatestTimestamp()
}
class FileSystemTimeStorage
class ChatMessage
class TimeEntry
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
ChatSystem --> SessionBase : "manages"
ChatSystem --> ITimeStorage : "uses"
SingleChatSession --> ITimeStorage : "persists"
GroupChatSession --> ITimeStorage : "persists"
BroadcastChannel --> ITimeStorage : "persists"
FileSystemTimeStorage ..|> ITimeStorage
SessionBase --> ChatMessage : "operates on"
TimeEntry --> ChatMessage : "wraps"
```

**Diagram sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)

## Detailed Component Analysis

### SessionBase
- Responsibilities:
  - Exposes common properties: Id, Type, Name, Members
  - Provides deterministic ID generation from sorted member GUIDs
  - Declares core operations for message add, retrieval, pending query, and read marking
- Deterministic ID:
  - Sorts member GUIDs, concatenates strings, hashes with MD5, constructs a new Guid
- Concurrency:
  - Subclasses implement locking around storage access; base does not lock

Key methods and behaviors:
- ComputeDeterministicId: ensures consistent session IDs for single chats based on participant set
- AddMessage/GetMessages/GetPendingMessages/MarkMessageAsRead/MarkMessagesAsRead: abstract contracts implemented by subclasses

**Section sources**
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)

### SingleChatSession
- Purpose: One-on-one conversation between two participants
- ID strategy: Deterministic from both participants’ GUIDs
- Persistence: Uses ITimeStorage with key pattern sessions/single/{sessionId}
- Read tracking: Pending messages exclude those sent by the participant and already marked read
- Thread safety: Locking around storage reads/writes

Typical usage:
- Create via ChatSystem.GetOrCreateSession(participant1, participant2)
- Send messages through ChatSystem.AddMessage or directly via session.AddMessage
- Retrieve recent messages and pending unread messages for a participant

**Section sources**
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [ChatSystem.cs:76-101](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L76-L101)

### GroupChatSession
- Purpose: Multi-participant group chat with stable identity
- ID strategy: Fixed session ID provided at construction to preserve history across membership changes
- Metadata persistence: Saves session metadata (ID, name, members, type, updated timestamp) separately from messages
- Member management: AddMember/RemoveMember update in-memory state and persist metadata
- Persistence: Messages stored under sessions/group/{sessionId}; metadata under sessions/group/{sessionId}/meta

Operational notes:
- On startup, ChatSystem.LoadGroupChatSessions scans storage and reconstructs group sessions from metadata
- Pending messages logic mirrors single chat but applies to all members

**Section sources**
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)

### BroadcastChannel
- Purpose: System-wide announcements accessible to any subscriber
- Subscription model: Subscribers join dynamically; they only see messages posted after their subscription time
- Members list reflects current subscribers
- Persistence: Messages stored under sessions/broadcast/{channelId}

Operations:
- Subscribe/Unsubscribe manage subscriptions and members
- GetPendingMessages filters by subscription time and read status
- MarkMessageAsRead/MarkMessagesAsRead update read lists in storage

**Section sources**
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)

### ChatMessage
- Fields:
  - Identity and routing: Id, SenderId, ChannelId
  - Content and metadata: Content, Timestamp, Type
  - Read tracking: ReadBy
  - Mentions: MentionedIds (supports @all/@everyone)
  - AI context: Role, ToolCallId, ToolCallsJson, Thinking, ImageUrl, ImageData
  - Token accounting: PromptTokens, CompletionTokens, TotalTokens
  - Attachments: FileMetadata
- Constructors:
  - Default initializes Id and Timestamp
  - Convenience constructors accept sender, channel, content, and optional type

Usage patterns:
- Created by callers or tools and passed into ChatSystem.AddMessage
- Used by sessions to persist and retrieve messages

**Section sources**
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)

### ChatSystem
- Responsibilities:
  - Session registry and lookup by channel/session ID
  - Creation of single and group sessions
  - Message routing to appropriate session
  - Aggregation of pending messages across sessions
  - Metrics and counts
  - Broadcast channel management
- Startup behavior:
  - Loads existing group sessions from storage by scanning metadata entries
- Concurrency:
  - Protects internal dictionaries with locks

Key flows:
- GetOrCreateSession: finds existing single chat by either participant order or creates a new one
- CreateGroupSession: reuses if exists, otherwise creates and persists metadata
- AddMessage: resolves session by channelId and persists message
- GetPendingMessages: aggregates unread messages across all sessions for a given being
- Broadcast: posts system notifications to a specific channel

**Section sources**
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)

### Storage Abstraction and Implementation
- ITimeStorage:
  - Time-indexed write/read/query APIs
  - QueryLatest returns most recent entries for a key
  - Count/DeleteRange/Search support analytics and maintenance
- FileSystemTimeStorage:
  - Hierarchical directory structure keyed by logical path and timestamp components
  - JSON serialization with single-line records per file
  - Efficient latest retrieval and range queries
  - Search over Content and Keywords fields via reflection

Persistence details:
- SingleChatSession uses Write with IncompleteDate derived from message timestamp
- GroupChatSession writes messages similarly and persists metadata non-time-indexed
- BroadcastChannel follows the same pattern

**Section sources**
- [ITimeStorage.cs:22-145](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L145)
- [FileSystemTimeStorage.cs:26-929](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L929)

## Dependency Analysis
- Cohesion:
  - Each session type encapsulates its own persistence and read-tracking logic
  - ChatSystem centralizes orchestration without duplicating storage logic
- Coupling:
  - Sessions depend on ITimeStorage abstraction, enabling pluggable backends
  - ChatSystem depends on SessionBase and BroadcastChannel abstractions
- External integrations:
  - Tools can interact via ChatSystem (e.g., ChatTool)
  - IMManager integration occurs at the tool layer for real-time delivery

```mermaid
graph LR
CS["ChatSystem"] --> SB["SessionBase"]
CS --> ITS["ITimeStorage"]
SB --> CM["ChatMessage"]
SCS["SingleChatSession"] --> ITS
GCS["GroupChatSession"] --> ITS
BC["BroadcastChannel"] --> ITS
CT["ChatTool"] --> CS
```

**Diagram sources**
- [ChatSystem.cs:20-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L464)
- [SessionBase.cs:36-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:34-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L34-L214)
- [BroadcastChannel.cs:22-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L205)
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [ChatTool.cs:80-234](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L234)

**Section sources**
- [ChatTool.cs:80-234](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L234)

## Performance Considerations
- Deterministic IDs reduce lookups and avoid duplicates for single chats
- QueryLatest minimizes data transfer by fetching only the most recent N entries
- Group metadata persistence avoids full message scans for membership updates
- Read marking performs targeted updates by message ID sets
- Storage layer uses single-line JSON and efficient directory traversal; consider batching or compaction strategies for high-volume scenarios

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Missing group sessions after restart:
  - Ensure metadata files exist under sessions/group/{sessionId}/meta and are readable
  - Verify ChatSystem.LoadGroupChatSessions runs during initialization
- Duplicate single chats:
  - Confirm deterministic ID computation matches participant pairs regardless of order
- Pending messages not clearing:
  - Validate MarkMessageAsRead/MarkMessagesAsRead are called with correct messageId and readerId
  - Check storage consistency for ReadBy updates
- Broadcast messages not visible to subscribers:
  - Ensure subscribers are added before posting messages; pending filter excludes pre-subscription messages
- Storage errors:
  - Inspect directory permissions and JSON integrity; verify Write/QueryLatest paths and timestamp formatting

**Section sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [SingleChatSession.cs:109-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L109-L148)
- [GroupChatSession.cs:154-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L154-L193)
- [BroadcastChannel.cs:136-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L191)
- [FileSystemTimeStorage.cs:431-475](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L431-L475)

## Conclusion
The session management system provides a robust foundation for one-on-one and group conversations, along with broadcast capabilities. Deterministic IDs, time-indexed persistence, and clear separation between orchestration and storage enable reliable message routing, accurate read tracking, and scalable operations. The ChatSystem serves as the central coordinator, while individual session classes encapsulate domain-specific behaviors. With well-defined interfaces and practical tooling integration, the system supports both interactive messaging and automated workflows.
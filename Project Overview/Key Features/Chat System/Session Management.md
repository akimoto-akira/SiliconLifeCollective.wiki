# Session Management

<cite>
**Referenced Files in This Document**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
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
This document explains the session management system responsible for organizing and persisting chat conversations. It covers the abstract SessionBase and its concrete implementations for single and group chats, as well as broadcast channels. It documents session creation, lifecycle management, participant tracking, session lookup mechanisms, ID generation strategies, and the relationship between sessions and storage backends. Practical examples demonstrate creating sessions, managing participants, and performing cleanup.

## Project Structure
The session management lives in the Core Chat module and integrates with the storage subsystem. The Web layer interacts with the ChatSystem to expose chat functionality to clients.

```mermaid
graph TB
subgraph "Core Chat"
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CS["ChatSystem"]
CM["ChatMessage"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FSTS["FileSystemTimeStorage"]
end
subgraph "Web"
CC["ChatController"]
end
CS --> SB
SCS --> SB
GCS --> SB
BC --> SB
SB --> CM
SCS --> ITS
GCS --> ITS
BC --> ITS
ITS --> FSTS
CC --> CS
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-200](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L200)
- [ChatController.cs:26-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L200)

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)

## Core Components
- SessionBase: Defines the contract for chat sessions, including deterministic ID computation, message operations, and pending-read tracking.
- SingleChatSession: Manages 1:1 conversations with participant tracking and time-indexed persistence.
- GroupChatSession: Manages multi-participant chats with dynamic member addition/removal and persistence.
- BroadcastChannel: A special session-like entity for system-wide announcements with fixed channel IDs and subscription-based pending messages.
- ChatSystem: Central coordinator for creating, locating, and routing messages across sessions; aggregates metrics and pending notifications.
- ChatMessage: Message model with sender, channel, content, timestamps, read receipts, and rich metadata.
- ITimeStorage and FileSystemTimeStorage: Time-indexed storage abstraction and file-system-backed implementation for persistent message retrieval.

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-200](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L200)

## Architecture Overview
The system centers around ChatSystem, which maintains an in-memory registry of sessions keyed by their unique IDs. Messages are persisted via ITimeStorage and retrieved by time ranges. Single and group sessions derive deterministic IDs from participant GUIDs; broadcast channels use a fixed channel ID. The Web layer invokes ChatSystem to send/retrieve messages and render session lists.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant System as "ChatSystem"
participant Session as "SessionBase"
participant Store as "ITimeStorage"
Client->>Controller : "POST /api/chat/send"
Controller->>System : "AddMessage(senderId, channelId, content)"
System->>System : "GetSessionByChannelId(channelId)"
alt "Session exists"
System->>Session : "AddMessage(ChatMessage)"
Session->>Store : "Write(storageKey, timestamp, message)"
Store-->>Session : "OK"
Session-->>System : "OK"
else "Session does not exist"
System->>System : "Create session (Single/Group/Broadcast)"
System->>Session : "AddMessage(ChatMessage)"
Session->>Store : "Write(storageKey, timestamp, message)"
Store-->>Session : "OK"
Session-->>System : "OK"
end
System-->>Controller : "OK"
Controller-->>Client : "200 OK"
```

**Diagram sources**
- [ChatController.cs:68-79](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L68-L79)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [ChatSystem.cs:106-112](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L112)
- [SingleChatSession.cs:55-63](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L63)
- [GroupChatSession.cs:76-84](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L84)
- [BroadcastChannel.cs:108-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L116)

## Detailed Component Analysis

### SessionBase
SessionBase defines the shared contract for all chat sessions:
- Deterministic ID: A stable GUID computed from sorted member GUIDs using MD5 hashing.
- Message operations: AddMessage, GetMessages, GetPendingMessages, MarkMessageAsRead, MarkMessagesAsRead.
- Metadata: Type, Name, Members.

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
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

### SingleChatSession
SingleChatSession encapsulates 1:1 conversations:
- Participants: Two GUIDs (Participant1, Participant2).
- Deterministic session ID from the two participant GUIDs.
- Persistence: Uses ITimeStorage with a storage key derived from the session ID.
- Thread safety: Internal lock protects concurrent reads/writes.
- Pending messages: Excludes messages sent by the participant and those already read.

```mermaid
classDiagram
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
SessionBase <|-- SingleChatSession
```

**Diagram sources**
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

**Section sources**
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)

### GroupChatSession
GroupChatSession manages multi-participant chats:
- Dynamic membership: AddMember and RemoveMember modify the Members list.
- Deterministic session ID from the sorted list of member GUIDs.
- Persistence and concurrency: Same pattern as SingleChatSession using ITimeStorage and internal locking.
- Pending messages: Excludes messages sent by the participant and those already read.

```mermaid
classDiagram
class GroupChatSession {
+AddMember(memberId) void
+RemoveMember(memberId) void
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
SessionBase <|-- GroupChatSession
```

**Diagram sources**
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

**Section sources**
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)

### BroadcastChannel
BroadcastChannel is a special session-like entity:
- Fixed channel ID: Not derived from members; uses a provided GUID.
- Subscription model: Tracks subscribers and computes pending messages based on subscription time.
- Persistence: Uses ITimeStorage with a storage key derived from the fixed channel ID.
- Pending messages: Only messages posted after subscription time and not yet read by the subscriber.

```mermaid
classDiagram
class BroadcastChannel {
+Subscribe(beingId) void
+Unsubscribe(beingId) void
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message) void
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

**Section sources**
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)

### ChatSystem
ChatSystem orchestrates session lifecycle and message routing:
- Session registry: Maintains sessions in a dictionary keyed by session ID.
- Creation and lookup:
  - GetOrCreateSession for single chats by participant pair (order-insensitive).
  - CreateGroupSession for groups with explicit member lists.
  - GetSessionByChannelId resolves sessions by channel ID (used for single/group).
  - GetSession and GetGroupSession retrieve by session ID or type.
- Message routing: AddMessage accepts either constructed messages or builds them from sender/channel/content.
- Pending and read tracking: Aggregates pending messages across sessions and marks messages as read globally.
- Metrics: Provides message counts and time-based metrics across sessions.
- Broadcast: Manages BroadcastChannel instances and broadcasts messages to subscribers.

```mermaid
flowchart TD
Start(["AddMessage(sender, channelId, content)"]) --> Lookup["GetSessionByChannelId(channelId)"]
Lookup --> Exists{"Session exists?"}
Exists --> |Yes| Persist["session.AddMessage(ChatMessage)"]
Exists --> |No| Create["Create session (Single/Group/Broadcast)"]
Create --> Persist
Persist --> Done(["Return"])
```

**Diagram sources**
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [ChatSystem.cs:106-112](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L112)
- [ChatSystem.cs:69-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L69-L98)
- [ChatSystem.cs:117-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L117-L126)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)

### Session ID Generation Strategies
- Deterministic IDs: SessionBase.ComputeDeterministicId sorts member GUIDs, concatenates them, hashes with MD5, and returns a Guid. This ensures stable IDs across runs for the same member set.
- Single chat: The deterministic ID is derived from the two participant GUIDs.
- Group chat: The deterministic ID is derived from the sorted list of member GUIDs.
- Broadcast channel: The channel ID is fixed and provided during construction; the base class deterministic computation is overridden to use the fixed ID.

```mermaid
flowchart TD
A["Input: members (IEnumerable<Guid>)"] --> B["Sort GUIDs"]
B --> C["Concatenate GUID strings"]
C --> D["MD5 Hash (UTF-8 bytes)"]
D --> E["Convert to Guid"]
E --> F["Session.Id"]
```

**Diagram sources**
- [SessionBase.cs:65-71](file://src/SiliconLife.Core/Chat/SessionBase.cs#L65-L71)

**Section sources**
- [SessionBase.cs:65-71](file://src/SiliconLife.Core/Chat/SessionBase.cs#L65-L71)
- [BroadcastChannel.cs:49-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L49-L64)

### Channel ID Derivation for Single Chats
- SingleChatSession stores messages under a storage key derived from its deterministic session ID.
- ChatSystem.GetSessionByChannelId resolves sessions by channel ID; for single chats, the channel ID equals the session ID because the session’s ID is deterministic and unique for the participant pair.

Practical implication:
- When sending a message to a single chat, pass the session’s Id as the channel ID to ensure the message is routed to the correct session.

**Section sources**
- [SingleChatSession.cs:51](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L51)
- [ChatSystem.cs:106-112](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L112)

### Member Validation and Participant Tracking
- SingleChatSession: Members list is initialized with the two participants; no dynamic additions are supported.
- GroupChatSession: Supports AddMember and RemoveMember; Members list is mutable.
- BroadcastChannel: Members represent active subscribers; Subscribe/Unsubscribe update the list and subscription time.

Pending message computation:
- Sessions exclude messages sent by the participant and those already read (based on ReadBy list).

**Section sources**
- [SingleChatSession.cs:49](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L49)
- [GroupChatSession.cs:53-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L53-L73)
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)
- [ChatMessage.cs:67](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L67)

### Practical Examples

- Creating a single chat session:
  - Use ChatSystem.GetOrCreateSession(participant1, participant2). This returns an existing session if one already exists for the pair (order-insensitive) or creates a new SingleChatSession.
  - The session’s Id is deterministic and can be used as the channel ID for subsequent operations.

- Creating a group chat session:
  - Use ChatSystem.CreateGroupSession(members, name). This creates a GroupChatSession with a deterministic ID derived from the sorted member list.

- Adding a message:
  - Call ChatSystem.AddMessage(senderId, channelId, content) or ChatSystem.AddMessage(message) to persist and route a message to the appropriate session.

- Retrieving recent messages:
  - Call ChatSystem.GetMessages(userId, beingId, limit) to fetch recent messages for a single chat session.

- Managing participants in a group:
  - AddMember(memberId) and RemoveMember(memberId) on GroupChatSession.

- Marking messages as read:
  - ChatSystem.MarkMessageAsRead(messageId, readerId) or ChatSystem.MarkMessagesAsRead(messageIds, readerId) to mark messages as read across all sessions.

- Cleanup procedures:
  - There is no explicit session removal mechanism in the current code. Sessions remain in memory keyed by their IDs. To “cleanup,” you would need to remove the session from the registry and delete the corresponding storage keys. However, this is not implemented in the current codebase.

**Section sources**
- [ChatSystem.cs:69-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L69-L98)
- [ChatSystem.cs:117-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L117-L126)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [ChatSystem.cs:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)
- [GroupChatSession.cs:53-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L53-L73)
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)

### Relationship Between Sessions and Storage Backends
- All sessions persist messages via ITimeStorage.Write with a storage key derived from the session ID or channel ID.
- ITimeStorage organizes entries by time levels (year/month/day/hour/minute/second) and supports querying by IncompleteDate ranges.
- FileSystemTimeStorage implements ITimeStorage using the file system, storing each record as a single-line JSON file under a path derived from the key and timestamp.

```mermaid
sequenceDiagram
participant Session as "SessionBase"
participant Store as "ITimeStorage"
participant FS as "FileSystemTimeStorage"
Session->>Store : "Write(key, IncompleteDate, message)"
Store->>FS : "Resolve path and write JSON"
FS-->>Store : "OK"
Store-->>Session : "OK"
Session->>Store : "Query(key, IncompleteDate range)"
Store->>FS : "Enumerate files under path"
FS-->>Store : "List<TimeEntry<ChatMessage>>"
Store-->>Session : "Sorted messages"
```

**Diagram sources**
- [SingleChatSession.cs:60](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L60)
- [GroupChatSession.cs:81](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L81)
- [BroadcastChannel.cs:113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L113)
- [ITimeStorage.cs:27-50](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L50)
- [FileSystemTimeStorage.cs:137-150](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L137-L150)

**Section sources**
- [SingleChatSession.cs:55-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L94)
- [GroupChatSession.cs:76-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L112)
- [BroadcastChannel.cs:108-127](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L127)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-200](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L200)

## Dependency Analysis
- Cohesion: SessionBase centralizes shared behavior; SingleChatSession and GroupChatSession specialize persistence and membership semantics.
- Coupling: Sessions depend on ITimeStorage for persistence; ChatSystem depends on sessions and storage; Web layer depends on ChatSystem.
- External dependencies: ITimeStorage and FileSystemTimeStorage provide the persistence layer; ChatController depends on ChatSystem for UI rendering and API endpoints.

```mermaid
graph LR
CS["ChatSystem"] --> SB["SessionBase"]
SCS["SingleChatSession"] --> SB
GCS["GroupChatSession"] --> SB
BC["BroadcastChannel"] --> SB
SB --> ITS["ITimeStorage"]
ITS --> FSTS["FileSystemTimeStorage"]
CC["ChatController"] --> CS
```

**Diagram sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [FileSystemTimeStorage.cs:26-200](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L200)
- [ChatController.cs:26-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L200)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)

## Performance Considerations
- Time-indexed queries: ITimeStorage organizes entries by time levels, enabling efficient range queries and reducing disk traversal.
- Sorting and pagination: GetMessages retrieves messages across years and sorts them; limit controls memory footprint.
- Concurrency: Sessions use internal locks to serialize access to storage operations.
- Pending message scanning: GetPendingMessages scans recent years and stops early upon finding pending messages, minimizing unnecessary work.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing:
  - Verify the channel ID passed to ChatSystem.AddMessage matches the session’s Id for single/group chats.
  - Confirm ITimeStorage.Write succeeds and the storage key path exists.
- Pending messages not updating:
  - Ensure MarkMessageAsRead or MarkMessagesAsRead is invoked with the correct messageId and readerId.
  - Check that ReadBy list is populated and storage writes occur after marking.
- Broadcast messages not received:
  - Confirm the being is subscribed to the BroadcastChannel via Subscribe.
  - Pending messages are only those posted after subscription time.

**Section sources**
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)

## Conclusion
The session management system provides a robust foundation for chat conversations with deterministic IDs, time-indexed persistence, and flexible session types. SingleChatSession and GroupChatSession encapsulate distinct conversation patterns, while BroadcastChannel enables system-wide announcements. ChatSystem coordinates creation, lookup, and routing, integrating tightly with ITimeStorage for reliable persistence. The design balances determinism, scalability, and usability, with clear separation of concerns across components.
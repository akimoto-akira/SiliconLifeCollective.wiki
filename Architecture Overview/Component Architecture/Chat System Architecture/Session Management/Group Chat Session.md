# Group Chat Session

<cite>
**Referenced Files in This Document**
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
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
This document explains the GroupChatSession implementation for multi-participant conversations, including member management, message persistence and retrieval, read receipts, mentions, and group metadata. It also covers how the broader chat system orchestrates sessions, how broadcast channels differ from groups, and provides guidance on scalability and performance for high-traffic group chats.

## Project Structure
The group chat feature is implemented within the Core chat subsystem:
- GroupChatSession manages a persistent group conversation with fixed session identity and time-indexed storage.
- SessionBase defines the common contract for all session types (single, group, broadcast).
- SingleChatSession and BroadcastChannel are sibling session types that share the same base behavior.
- ChatSystem coordinates session creation, lookup, and cross-session operations like pending message aggregation and mark-as-read.
- ChatMessage models messages with sender, channel, content, type, read tracking, and mention information.
- MentionParser extracts @mentions and supports @all/@everyone semantics.
- ITimeStorage provides time-indexed persistence used by sessions to store and query messages efficiently.

```mermaid
graph TB
subgraph "Chat Core"
SB["SessionBase"]
GCS["GroupChatSession"]
SCS["SingleChatSession"]
BC["BroadcastChannel"]
CS["ChatSystem"]
CM["ChatMessage"]
MP["MentionParser"]
ITS["ITimeStorage"]
end
SB --> GCS
SB --> SCS
SB --> BC
CS --> SB
CS --> GCS
CS --> SCS
CS --> BC
GCS --> ITS
SCS --> ITS
BC --> ITS
GCS --> CM
SCS --> CM
BC --> CM
MP --> CM
```

**Diagram sources**
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [SingleChatSession.cs:1-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L1-L150)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

**Section sources**
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [SingleChatSession.cs:1-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L1-L150)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Core Components
- GroupChatSession: A group conversation backed by time-indexed storage with stable identity and metadata persistence. Provides AddMember/RemoveMember, message add/retrieve, per-participant pending messages, and read receipts.
- SessionBase: Abstract base defining Id, Type, Name, Members, and core message operations shared across session types.
- ChatSystem: Central coordinator for creating and retrieving sessions, aggregating pending messages across sessions, and broadcasting system notifications.
- ChatMessage: Message model with sender, channel, content, timestamp, type, read tracking, and mentions.
- MentionParser: Parses @mentions and supports global mentions (@all/@everyone).
- ITimeStorage: Time-indexed persistence interface used by sessions to write and query messages efficiently.

Key responsibilities:
- Member management: Add/remove participants; persist membership changes.
- Message persistence: Append messages with timestamps; retrieve recent or full history.
- Read tracking: Mark single or multiple messages as read per participant.
- Mentions: Extract mentioned IDs and support @all semantics.
- Metadata: Persist group name, members, type, and updated timestamp.

**Section sources**
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Architecture Overview
The architecture centers around a unified session abstraction with specialized implementations for different communication patterns. GroupChatSession uses a fixed session ID to ensure stability when membership changes, while SingleChatSession derives its ID deterministically from participants. BroadcastChannel provides an open channel with dynamic subscriptions.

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
class GroupChatSession {
+Guid Id
+string Name
+Guid[] Members
+AddMember(memberId)
+RemoveMember(memberId)
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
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
class BroadcastChannel {
+Guid Id
+string Name
+Guid[] Members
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
+CreateGroupSession(members, name, fixedSessionId) SessionBase
+GetOrCreateSession(p1, p2) SessionBase
+GetSessionByChannelId(channelId) SessionBase
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetOrCreateBroadcastChannel(channelId, name) BroadcastChannel
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId) ChatMessage[]
+MarkBroadcastAsRead(messageId, readerId)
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
}
class ITimeStorage {
+Write(key, timestamp, data)
+QueryLatest(key, limit) TimeEntry[]
+Query(key, range) TimeEntry[]
+Count(key, range) int
+Search(key, keyword, maxCount) TimeEntry[]
}
SessionBase <|-- GroupChatSession
SessionBase <|-- SingleChatSession
SessionBase <|-- BroadcastChannel
ChatSystem --> SessionBase : "manages"
GroupChatSession --> ITimeStorage : "persists"
SingleChatSession --> ITimeStorage : "persists"
BroadcastChannel --> ITimeStorage : "persists"
GroupChatSession --> ChatMessage : "stores"
SingleChatSession --> ChatMessage : "stores"
BroadcastChannel --> ChatMessage : "stores"
```

**Diagram sources**
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [SingleChatSession.cs:1-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L1-L150)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Detailed Component Analysis

### GroupChatSession
Responsibilities:
- Fixed session identity ensures stability across membership changes.
- Thread-safe member management with persistence of metadata.
- Time-indexed message persistence and retrieval.
- Per-participant pending message computation based on read status.
- Read receipt updates for single or batched messages.
- Metadata persistence including name, members, type, and update timestamp.

Concurrency and conflict handling:
- All mutating operations are protected by a lock to prevent concurrent modifications to members and messages.
- Metadata writes occur after each membership change to keep persisted state consistent.

Data flow highlights:
- AddMessage writes to time-indexed storage keyed by session prefix and timestamp.
- GetMessages queries latest entries and sorts by timestamp ascending.
- GetPendingMessages filters out own messages and those already marked read by the participant.
- Mark*AsRead scans storage entries and updates ReadBy lists atomically under lock.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Group as "GroupChatSession"
participant Storage as "ITimeStorage"
Client->>Group : AddMessage(ChatMessage)
Group->>Group : lock(_lock)
Group->>Storage : Write("sessions/group/{id}", IncompleteDate(ts), message)
Storage-->>Group : ok
Group->>Group : unlock()
Client->>Group : GetPendingMessages(participantId)
Group->>Group : lock(_lock)
Group->>Storage : Query("sessions/group/{id}", null)
Storage-->>Group : List<TimeEntry<ChatMessage>>
Group->>Group : Filter unread and not self
Group->>Group : Sort by timestamp
Group->>Group : unlock()
Group-->>Client : List<ChatMessage>
```

**Diagram sources**
- [GroupChatSession.cs:107-152](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L152)
- [ITimeStorage.cs:22-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L66)

**Section sources**
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

### Member Management Operations
- AddMember: Adds a unique member and persists metadata.
- RemoveMember: Removes a member if present and persists metadata.
- Membership is thread-safe and persisted immediately upon change.

```mermaid
flowchart TD
Start(["AddMember/RemoveMember"]) --> Lock["Acquire lock"]
Lock --> CheckDup{"Duplicate or exists?"}
CheckDup --> |Yes| Unlock["Release lock"] --> End(["Return"])
CheckDup --> |No| UpdateMembers["Update Members list"]
UpdateMembers --> SaveMeta["SaveMetadata()"]
SaveMeta --> Unlock
Unlock --> End
```

**Diagram sources**
- [GroupChatSession.cs:78-104](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L78-L104)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)

**Section sources**
- [GroupChatSession.cs:75-104](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L104)
- [GroupChatSession.cs:195-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L195-L213)

### Message Broadcasting and Selective Delivery
- GroupChatSession stores messages centrally and computes pending messages per participant using ReadBy and SenderId checks.
- BroadcastChannel provides a separate pattern where subscribers receive only messages posted after their subscription time.
- ChatSystem aggregates pending messages across all sessions for a given being and marks messages as read across sessions.

```mermaid
sequenceDiagram
participant User as "User"
participant CS as "ChatSystem"
participant GS as "GroupChatSession"
participant BS as "BroadcastChannel"
participant ST as "ITimeStorage"
User->>CS : AddMessage(senderId, channelId, content)
CS->>GS : AddMessage(ChatMessage)
GS->>ST : Write(sessionKey, ts, message)
User->>CS : GetPendingMessages(beingId)
CS->>GS : GetPendingMessages(beingId)
GS->>ST : Query(sessionKey, null)
ST-->>GS : Entries
GS-->>CS : Pending messages
CS-->>User : Aggregated pending
User->>CS : MarkMessageAsRead(messageId, readerId)
CS->>GS : MarkMessageAsRead(...)
GS->>ST : Update ReadBy
```

**Diagram sources**
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [ChatSystem.cs:269-313](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L269-L313)
- [GroupChatSession.cs:107-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L193)
- [BroadcastChannel.cs:105-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L191)
- [ITimeStorage.cs:22-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L66)

**Section sources**
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [GroupChatSession.cs:107-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L193)
- [BroadcastChannel.cs:105-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L191)

### Mentions and Notifications
- MentionParser parses @mentions from message content and maps them to member IDs. Supports @all/@everyone semantics via Guid.Empty.
- ChatMessage includes MentionedIds to record parsed mentions.
- Notification logic can use MentionedIds to determine who should be notified; @all implies notifying all participants.

```mermaid
flowchart TD
ParseStart(["ParseMentionedIds(content, members)"]) --> Validate["Validate inputs"]
Validate --> BuildDict["Build name->ID map from session members"]
BuildDict --> Match["@(\S+) matches"]
Match --> IsAll{"Is @all/@everyone?"}
IsAll --> |Yes| AddAll["Add Guid.Empty to mentionedIds"]
IsAll --> |No| Lookup["Lookup member by name"]
Lookup --> Found{"Found member?"}
Found --> |Yes| AddId["Add member ID if not duplicate"]
Found --> |No| Next["Next match"]
AddId --> Next
AddAll --> Next
Next --> Done(["Return mentionedIds"])
```

**Diagram sources**
- [MentionParser.cs:15-72](file://src/SiliconLife.Core/Chat/MentionParser.cs#L15-L72)
- [ChatMessage.cs:64-74](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L64-L74)

**Section sources**
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)

### Group Metadata Management
- GroupChatSessionMetadata persists Id, Name, Members, Type, and UpdatedAt.
- SaveMetadata writes metadata to a non-time-indexed key path under the session directory.
- ChatSystem.LoadGroupChatSessions reconstructs sessions at startup by scanning storage keys and reading metadata.

```mermaid
sequenceDiagram
participant CS as "ChatSystem"
participant ST as "ITimeStorage"
participant GS as "GroupChatSession"
CS->>ST : ListKeys("sessions/group")
ST-->>CS : Keys
loop For each key
CS->>CS : Extract sessionId
CS->>ST : Read(metaKey)
ST-->>CS : GroupChatSessionMetadata
CS->>GS : new(sessionId, members, storage, name)
GS->>GS : SaveMetadata()
end
```

**Diagram sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)

**Section sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [GroupChatSession.cs:20-27](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L20-L27)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)

### Role-Based Permissions and Administration
- The current GroupChatSession does not implement role-based permissions or admin-only operations.
- Permission infrastructure exists in the codebase (e.g., PermissionManager, PermissionType) but is not integrated into GroupChatSession.
- To add roles and administration features, extend GroupChatSession with role fields and permission checks before mutating operations (e.g., AddMember/RemoveMember).

[No sources needed since this section discusses integration gaps without analyzing specific files]

### Creating Groups and Managing Participants Programmatically
- Create a group via ChatSystem.CreateGroupSession with members and optional fixed session ID.
- Manage participants through GroupChatSession.AddMember and GroupChatSession.RemoveMember.
- Retrieve group sessions for a member via ChatSystem.GetGroupChatSessionsForMember.

```mermaid
sequenceDiagram
participant Admin as "Admin Caller"
participant CS as "ChatSystem"
participant GS as "GroupChatSession"
Admin->>CS : CreateGroupSession(members, name, fixedSessionId?)
CS->>GS : new(sessionId, members, storage, name)
GS->>GS : SaveMetadata()
CS-->>Admin : SessionBase (GroupChatSession)
Admin->>GS : AddMember(newMemberId)
GS->>GS : SaveMetadata()
Admin->>GS : RemoveMember(oldMemberId)
GS->>GS : SaveMetadata()
```

**Diagram sources**
- [ChatSystem.cs:123-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L123-L141)
- [GroupChatSession.cs:78-104](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L78-L104)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)

**Section sources**
- [ChatSystem.cs:123-141](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L123-L141)
- [GroupChatSession.cs:75-104](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L75-L104)

### Handling Complex Group Interactions
- Use ChatMessage.MentionedIds to target notifications to specific members or all members.
- Combine GetPendingMessages with MarkMessagesAsRead to implement read-sync UI flows.
- For system-wide announcements, use ChatSystem.Broadcast and BroadcastChannel.GetPendingBroadcasts.

[No sources needed since this section provides general usage guidance]

## Dependency Analysis
- GroupChatSession depends on ITimeStorage for persistence and ChatMessage for payload structure.
- ChatSystem depends on SessionBase implementations and ITimeStorage indirectly via sessions.
- MentionParser depends on service locators and configuration to resolve user nicknames and member names.

```mermaid
graph LR
GCS["GroupChatSession"] --> ITS["ITimeStorage"]
GCS --> CM["ChatMessage"]
CS["ChatSystem"] --> SB["SessionBase"]
CS --> GCS
CS --> SCS["SingleChatSession"]
CS --> BC["BroadcastChannel"]
MP["MentionParser"] --> CM
```

**Diagram sources**
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

**Section sources**
- [GroupChatSession.cs:1-215](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L1-L215)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [MentionParser.cs:1-89](file://src/SiliconLife.Core/Chat/MentionParser.cs#L1-L89)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Performance Considerations
- Concurrency: GroupChatSession uses locks to serialize mutations, preventing race conditions during member updates and message writes.
- Persistence: Messages are written with time-indexed keys; QueryLatest retrieves recent entries efficiently without scanning entire histories.
- Pending computation: GetPendingMessages scans stored entries and filters by sender and read status; consider caching unread counts or incremental updates for large groups.
- Batch reads/writes: MarkMessagesAsRead operates in batches to reduce repeated scans.
- Scalability tips:
  - Limit default GetMessages limits and paginate results.
  - Use QueryLatest with appropriate limits to avoid loading full histories.
  - Consider background tasks to compute and cache unread counts per participant.
  - For very large groups, partition messages by date ranges and leverage ITimeStorage level queries to optimize scans.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing metadata: If group sessions fail to load, verify that metadata keys exist under sessions/group/{sessionId}/meta and that storage listing returns expected keys.
- Duplicate members: AddMember guards against duplicates; check logs for warnings about invalid session IDs or malformed metadata.
- Read receipts not updating: Ensure MarkMessageAsRead/MarkMessagesAsRead are called with correct messageId and readerId; verify storage writes succeed.
- Pending messages not appearing: Confirm that GetPendingMessages filters exclude the sender and include only unread messages; validate ReadBy lists.

**Section sources**
- [ChatSystem.cs:147-212](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L147-L212)
- [GroupChatSession.cs:155-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L155-L193)

## Conclusion
GroupChatSession provides a robust foundation for multi-participant conversations with stable identity, thread-safe member management, time-indexed persistence, and per-participant pending message computation. While role-based permissions and advanced administration are not currently implemented, the existing permission infrastructure can be integrated to extend access control. For high-traffic scenarios, adopt pagination, batching, and caching strategies to maintain performance.
# Broadcast Channels

<cite>
**Referenced Files in This Document**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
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
This document explains the broadcast channel system used for system-wide announcements and notifications across the silicon collective. It covers how broadcast channels are created, how subscribers join and receive messages, how pending messages are tracked, and how read status is managed. Practical examples demonstrate creating channels, sending system notifications, and managing subscriber lists. Finally, it describes how broadcast channels relate to individual user experiences in the web UI.

## Project Structure
The broadcast channel implementation is centered in the chat subsystem and integrates with time-indexed storage and session abstractions. The key files include:
- BroadcastChannel: Implements a fixed-ID channel for system-wide announcements
- ChatSystem: Orchestrates sessions, broadcasts, and cross-session operations
- SessionBase and derived sessions: Define the common contract for message handling and pending/read tracking
- ITimeStorage and IncompleteDate: Provide time-indexed persistence and range queries
- ChatController: Demonstrates client-side usage and streaming updates

```mermaid
graph TB
subgraph "Chat Layer"
BC["BroadcastChannel"]
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
end
subgraph "Persistence Layer"
ITS["ITimeStorage"]
ID["IncompleteDate"]
end
subgraph "Web Layer"
CC["ChatController"]
end
CS --> BC
CS --> SCS
CS --> GCS
BC --> SB
SCS --> SB
GCS --> SB
BC --> ITS
SCS --> ITS
GCS --> ITS
ITS --> ID
CC --> CS
```

**Diagram sources**
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L52)
- [GroupChatSession.cs:19-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L48)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IncompleteDate.cs:27-175](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L175)
- [ChatController.cs:26-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L42)

**Section sources**
- [BroadcastChannel.cs:14-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L14-L64)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IncompleteDate.cs:27-175](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L175)
- [ChatController.cs:26-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L42)

## Core Components
- BroadcastChannel: Fixed-ID channel for system-wide announcements; tracks subscribers and pending messages; persists messages via ITimeStorage; maintains read-by sets per message.
- ChatSystem: Central coordinator for sessions and broadcasts; creates/retrieves broadcast channels; routes messages; aggregates pending messages; marks read status across sessions.
- SessionBase and derived sessions: Define the contract for adding messages, retrieving recent messages, computing pending messages, and marking read status.
- ITimeStorage and IncompleteDate: Provide time-indexed persistence with range queries and hierarchical time levels (year → month → day → hour → minute → second).

**Section sources**
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [ChatSystem.cs:20-34](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L34)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IncompleteDate.cs:27-175](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L175)

## Architecture Overview
Broadcast channels operate as a special session type with a fixed, well-known ID. They differ from single and group chats because:
- Membership is dynamic and based on subscriptions rather than a fixed member list.
- Messages are persisted with timestamps and retrieved by time ranges.
- Pending messages are computed per subscriber based on subscription time and read-by sets.
- Read status is tracked per message and per subscriber.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant System as "ChatSystem"
participant Channel as "BroadcastChannel"
participant Storage as "ITimeStorage"
Client->>Controller : "Send broadcast"
Controller->>System : "Broadcast(senderId, channelId, content)"
System->>Channel : "GetOrCreateBroadcastChannel(channelId)"
Channel->>Storage : "Write(timestamp, message)"
Storage-->>Channel : "OK"
Channel-->>System : "OK"
System-->>Controller : "OK"
Client->>Controller : "Get pending broadcasts"
Controller->>System : "GetPendingBroadcasts(beingId)"
loop "for each broadcast channel"
System->>Channel : "GetPendingMessages(beingId)"
Channel->>Storage : "Query(yearly ranges)"
Storage-->>Channel : "Messages"
Channel-->>System : "Pending messages"
end
System-->>Controller : "Aggregated pending"
Controller-->>Client : "Pending messages"
```

**Diagram sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ITimeStorage.cs:44-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L44-L57)

## Detailed Component Analysis

### BroadcastChannel
BroadcastChannel implements a fixed-ID session for system-wide announcements:
- Fixed channel identity: Uses a shadowed ID to enforce a constant channel GUID.
- Subscription management: Tracks subscriber join times; active subscribers are reflected in the Members list.
- Message persistence: Writes messages to time-indexed storage keyed by channel ID.
- Pending messages: Filters messages posted after subscription time, excluding the subscriber’s own messages and unread messages not in the read-by set.
- Read status: Updates read-by sets for messages across yearly time ranges.

```mermaid
classDiagram
class SessionBase {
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
class BroadcastChannel {
-Guid _fixedId
-Dictionary~Guid,DateTime~ _subscriptions
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message)
+GetMessages(limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class ChatMessage {
+Guid Id
+Guid SenderId
+Guid ChannelId
+string Content
+DateTime Timestamp
+MessageType Type
+Guid[] ReadBy
}
SessionBase <|-- BroadcastChannel
BroadcastChannel --> ChatMessage : "manages"
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)

**Section sources**
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [BroadcastChannel.cs:66-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L66-L94)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [BroadcastChannel.cs:150-197](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L197)
- [BroadcastChannel.cs:201-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L201-L217)

### ChatSystem
ChatSystem orchestrates sessions and broadcasts:
- Session management: Creates single and group sessions; retrieves sessions by channel or session ID.
- Broadcast operations: Creates or retrieves broadcast channels; sends system notifications; aggregates pending broadcasts across channels.
- Cross-session read tracking: Marks messages as read across all sessions.

```mermaid
flowchart TD
Start(["Broadcast(senderId, channelId, content)"]) --> Lookup["Lookup broadcast channel"]
Lookup --> Found{"Channel exists?"}
Found --> |No| Warn["Log warning and return"]
Found --> |Yes| BuildMsg["Create ChatMessage with SystemNotification type"]
BuildMsg --> Persist["channel.AddMessage(message)"]
Persist --> Done(["Done"])
subgraph "Pending Broadcasts"
PB_Start(["GetPendingBroadcasts(beingId)"]) --> Iterate["Iterate broadcast channels"]
Iterate --> GetPending["channel.GetPendingMessages(beingId)"]
GetPending --> Accumulate["Accumulate pending messages"]
Accumulate --> PB_End(["Return aggregated list"])
end
```

**Diagram sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)

**Section sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [ChatSystem.cs:162-176](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L176)
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)

### SessionBase and Derived Sessions
SessionBase defines the contract for all chat sessions:
- Deterministic session IDs for single/group chats; broadcast channels override with a fixed ID.
- Methods for adding messages, retrieving recent messages, computing pending messages, and marking read status.

```mermaid
classDiagram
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
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L52)
- [GroupChatSession.cs:19-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L48)
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-52](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L52)
- [GroupChatSession.cs:19-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L48)
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)

### Time-Indexed Persistence and Range Queries
BroadcastChannel, SingleChatSession, and GroupChatSession persist messages using ITimeStorage with IncompleteDate ranges:
- Write messages with timestamps; query by yearly ranges and sort chronologically.
- Pending messages are filtered by subscription time and read-by sets.
- Read status updates scan yearly ranges to locate and update message read-by sets.

```mermaid
flowchart TD
A["AddMessage(message)"] --> B["Write to ITimeStorage with IncompleteDate"]
B --> C["LoadAllMessages()"]
C --> D["Query yearly ranges"]
D --> E["Sort by timestamp"]
E --> F["Return recent messages"]
G["GetPendingMessages(beingId)"] --> H["LoadAllMessages()"]
H --> I["Filter by subscription time and read-by"]
I --> J["Return pending messages"]
```

**Diagram sources**
- [BroadcastChannel.cs:108-127](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L127)
- [BroadcastChannel.cs:201-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L201-L217)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)
- [ITimeStorage.cs:44-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L44-L57)
- [IncompleteDate.cs:99-119](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L99-L119)

**Section sources**
- [BroadcastChannel.cs:108-127](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L127)
- [BroadcastChannel.cs:201-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L201-L217)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)
- [ITimeStorage.cs:44-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L44-L57)
- [IncompleteDate.cs:99-119](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L99-L119)

### Practical Examples

#### Creating a Broadcast Channel
- Use ChatSystem to create or retrieve a broadcast channel with a fixed GUID and optional human-readable name.
- The channel is stored in a dictionary keyed by channel ID and reused on subsequent requests.

**Section sources**
- [ChatSystem.cs:286-298](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L298)

#### Sending a System Notification
- Call ChatSystem.Broadcast with sender ID, channel ID, and content.
- The system constructs a ChatMessage with SystemNotification type and delegates to the channel for persistence.

**Section sources**
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)

#### Managing Subscriber Lists
- Subscribe/unsubscribe silicon beings to a broadcast channel.
- Subscription time is recorded; only messages posted on or after this time are considered pending for that subscriber.

**Section sources**
- [BroadcastChannel.cs:66-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L66-L94)
- [BroadcastChannel.cs:96-105](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L96-L105)

#### Retrieving Pending Messages
- Aggregate pending messages across all broadcast channels for a given subscriber.
- Pending messages exclude the subscriber’s own messages and messages already marked as read.

**Section sources**
- [ChatSystem.cs:330-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L330-L342)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)

#### Marking Messages as Read
- Mark a single or multiple messages as read across all sessions.
- Each session scans yearly ranges to locate and update the read-by set.

**Section sources**
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)
- [BroadcastChannel.cs:150-197](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L197)

### Relationship Between Broadcast Channels and Individual User Experiences
- Users receive pending broadcast messages alongside their regular conversations.
- The web UI demonstrates retrieving conversations and messages, integrating broadcast channels into the broader chat ecosystem.
- Streaming updates can be handled via server-sent events to deliver real-time broadcast notifications.

**Section sources**
- [ChatController.cs:210-270](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L270)
- [ChatController.cs:272-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L343)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

## Dependency Analysis
BroadcastChannel depends on:
- SessionBase for the session contract and deterministic ID computation pattern (though it overrides the ID).
- ITimeStorage for time-indexed persistence and range queries.
- ChatMessage for message metadata and read-by tracking.

```mermaid
graph LR
BC["BroadcastChannel"] --> SB["SessionBase"]
BC --> CM["ChatMessage"]
BC --> ITS["ITimeStorage"]
ITS --> ID["IncompleteDate"]
```

**Diagram sources**
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IncompleteDate.cs:27-175](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L175)

**Section sources**
- [BroadcastChannel.cs:22-64](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L64)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ITimeStorage.cs:22-136](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L136)
- [IncompleteDate.cs:27-175](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L175)

## Performance Considerations
- Time-range scanning: Pending and read operations scan yearly ranges; ensure efficient storage layout and indexing.
- Message sorting: Loading and sorting messages by timestamp can be costly for large histories; consider pagination and caching.
- Concurrency: BroadcastChannel uses locks around critical sections; keep message processing atomic and minimize contention.
- Read-by updates: Scanning yearly ranges to update read-by sets is linear in the number of messages; consider targeted updates or indexing if scalability becomes an issue.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Channel not found: Broadcasting to a channel that has not been created will log a warning and fail silently.
- No pending messages: If a subscriber has no pending messages, the system returns an empty list; verify subscription time and message timestamps.
- Read status not updating: Ensure the reader ID is not the sender’s ID and that the message exists in the queried time range.
- Storage errors: Verify ITimeStorage availability and correct key prefixes for broadcast channels.

**Section sources**
- [ChatSystem.cs:311-315](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L311-L315)
- [BroadcastChannel.cs:133-139](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L139)
- [BroadcastChannel.cs:150-171](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L171)

## Conclusion
The broadcast channel system provides a scalable, time-indexed mechanism for delivering system-wide announcements to all silicon beings. By maintaining subscription times, pending message filters, and read-by tracking, it ensures that subscribers receive only relevant notifications after joining. The integration with ChatSystem enables centralized broadcast orchestration, while the web controller demonstrates practical usage patterns for clients.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions
- BroadcastChannel
  - Subscribe(beingId): Adds a subscriber with join time.
  - Unsubscribe(beingId): Removes a subscriber.
  - GetSubscriptionTime(beingId): Returns subscription time or null.
  - AddMessage(message): Persists a message to time-indexed storage.
  - GetMessages(limit): Retrieves recent messages.
  - GetPendingMessages(participantId): Returns pending messages for a subscriber.
  - MarkMessageAsRead(messageId, readerId): Marks a message as read.
  - MarkMessagesAsRead(messageIds, readerId): Marks multiple messages as read.

- ChatSystem
  - GetOrCreateBroadcastChannel(channelId, name): Creates or retrieves a broadcast channel.
  - Broadcast(senderId, channelId, content): Sends a system notification.
  - GetPendingBroadcasts(beingId): Aggregates pending broadcasts across channels.
  - GetPendingMessages(beingId): Aggregates pending messages across sessions.
  - MarkMessageAsRead(messageId, readerId): Marks read across sessions.
  - MarkMessagesAsRead(messageIds, readerId): Marks multiple messages as read across sessions.

**Section sources**
- [BroadcastChannel.cs:66-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L66-L94)
- [BroadcastChannel.cs:108-197](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L197)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [ChatSystem.cs:162-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L206)
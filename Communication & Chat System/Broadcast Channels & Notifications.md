# Broadcast Channels & Notifications

<cite>
**Referenced Files in This Document**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [architecture.md](file://docs/en/architecture.md)
- [README.md](file://README.md)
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
This document explains the broadcast channel system that powers system-wide announcements and notifications across the Silicon Life Collective. It covers the BroadcastChannel architecture, subscriber management, message distribution patterns, and notification delivery mechanisms. You will learn how to set up system broadcasts, manage channel subscriptions, implement notification hierarchies, and handle broadcast message delivery guarantees. Security, filtering, and performance considerations for large-scale notifications are also addressed.

## Project Structure
The broadcast channel system is part of the chat subsystem and integrates with time-indexed storage for persistence and retrieval. The key elements are:
- BroadcastChannel: a session type for system-wide announcements with fixed channel IDs and dynamic subscribers
- ChatSystem: central coordinator for sessions, broadcasting, and pending message aggregation
- ChatMessage: message model with types and read tracking
- SessionBase and concrete sessions: shared abstractions and implementations for single, group, and broadcast chats
- ITimeStorage: time-indexed storage used by sessions to persist and query messages

```mermaid
graph TB
subgraph "Chat Subsystem"
CS["ChatSystem"]
BC["BroadcastChannel"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
SB["SessionBase"]
CM["ChatMessage"]
end
subgraph "Storage"
ITS["ITimeStorage"]
IS["IStorage"]
end
CS --> BC
CS --> SCS
CS --> GCS
SB --> SCS
SB --> GCS
SB --> BC
BC --> CM
SCS --> CM
GCS --> CM
BC --> ITS
SCS --> ITS
GCS --> ITS
ITS --> IS
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

**Section sources**
- [architecture.md:146-177](file://docs/en/architecture.md#L146-L177)
- [README.md:1-30](file://README.md#L1-L30)

## Core Components
- BroadcastChannel: Fixed-ID session for system-wide announcements; supports dynamic subscription, pending message filtering, and read tracking via time-indexed storage.
- ChatSystem: Manages sessions, creates/retrieves broadcast channels, routes broadcasts, and aggregates pending messages across channels.
- ChatMessage: Rich message model with type, sender, channel, timestamp, read tracking, and AI-related fields.
- SessionBase and concrete sessions: Unified ID computation, message persistence, pending retrieval, and read marking across single, group, and broadcast chats.
- ITimeStorage: Time-indexed persistence enabling efficient querying by year-level ranges and message ordering.

**Section sources**
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)

## Architecture Overview
Broadcast channels operate as a special session type with a fixed, well-known channel ID. Subscribers join dynamically and only receive messages posted after their subscription time. Pending messages are filtered to exclude messages sent by the subscriber and those already read. Delivery is managed by marking messages as read per subscriber, and the system aggregates pending notifications across all broadcast channels for a given silicon being.

```mermaid
sequenceDiagram
participant Sender as "Sender"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
participant ITS as "ITimeStorage"
Sender->>CS : "Broadcast(senderId, channelId, content)"
CS->>BC : "GetOrCreateBroadcastChannel(channelId)"
CS->>BC : "AddMessage(ChatMessage{Type=SystemNotification})"
BC->>ITS : "Write(storageKey, timestamp, message)"
BC-->>CS : "Ack"
CS-->>Sender : "Broadcast queued"
```

**Diagram sources**
- [ChatSystem.cs:300-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L300-L324)
- [BroadcastChannel.cs:108-115](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L115)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)

## Detailed Component Analysis

### BroadcastChannel
BroadcastChannel extends the session abstraction and provides:
- Fixed channel ID: Uses a backing field to override the deterministic ID with a fixed GUID.
- Subscriber management: Tracks subscription time per silicon being and maintains active members.
- Message persistence: Writes messages to time-indexed storage with timestamped keys.
- Pending message retrieval: Filters messages posted after subscription time, excluding self-sent and already-read messages.
- Read tracking: Marks individual messages as read by a specific reader across years.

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
class BroadcastChannel {
-Guid _fixedId
-Dictionary~Guid,DateTime~ _subscriptions
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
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
+MessageRole Role
}
SessionBase <|-- BroadcastChannel
BroadcastChannel --> ChatMessage : "stores"
```

**Diagram sources**
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

**Section sources**
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

### ChatSystem
ChatSystem orchestrates sessions and broadcasts:
- Session management: Creates and retrieves single and group sessions, and manages broadcast channels.
- Broadcasting: Constructs system notification messages and dispatches them to the target broadcast channel.
- Pending aggregation: Collects pending broadcast messages across all channels for a given silicon being.
- Read tracking: Propagates read acknowledgments across all sessions.

```mermaid
sequenceDiagram
participant Admin as "Admin/Sender"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
participant ITS as "ITimeStorage"
Admin->>CS : "GetOrCreateBroadcastChannel(channelId, name)"
CS-->>Admin : "BroadcastChannel"
Admin->>CS : "Broadcast(senderId, channelId, content)"
CS->>BC : "AddMessage(ChatMessage{Type=SystemNotification})"
BC->>ITS : "Write(...)"
Admin->>CS : "GetPendingBroadcasts(beingId)"
CS->>BC : "GetPendingMessages(beingId)"
BC-->>CS : "List<ChatMessage>"
CS-->>Admin : "Aggregated pending"
```

**Diagram sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### Pending Message Retrieval Flow
Pending messages are computed per subscriber by filtering messages posted after subscription time, excluding self-sent messages and those already read.

```mermaid
flowchart TD
Start(["GetPendingMessages(participantId)"]) --> CheckSub["Check subscription exists"]
CheckSub --> |No| ReturnEmpty["Return []"]
CheckSub --> |Yes| LoadAll["LoadAllMessages()"]
LoadAll --> FilterTime["Filter by Timestamp >= subscribedAt"]
FilterTime --> FilterSelf["Exclude messages where SenderId == participantId"]
FilterSelf --> FilterRead["Exclude messages where participantId is in ReadBy"]
FilterRead --> Sort["Sort by Timestamp asc"]
Sort --> Return["Return filtered list"]
ReturnEmpty --> End(["Done"])
Return --> End
```

**Diagram sources**
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)
- [BroadcastChannel.cs:199-215](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L199-L215)

**Section sources**
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)

### Notification Delivery Guarantees
- Persistence: Messages are written to time-indexed storage with timestamps, ensuring durability across restarts.
- Read tracking: Each message stores a list of readers; marking as read updates the in-storage record.
- Yearly scanning: Read marking iterates backwards by year to locate the correct message entry efficiently.
- Pending aggregation: ChatSystem aggregates pending messages across all broadcast channels for a subscriber.

**Section sources**
- [BroadcastChannel.cs:148-195](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L148-L195)
- [ChatSystem.cs:330-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L330-L342)

### Practical Examples

- Setting up a system broadcast channel
  - Obtain or create a broadcast channel via the central system, specifying a fixed channel ID and human-readable name.
  - Broadcast a system notification by sending a message with the appropriate type to the channel.

- Managing channel subscriptions
  - Subscribe a silicon being to receive future broadcasts after the subscription time.
  - Unsubscribe to stop receiving notifications.

- Implementing notification hierarchies
  - Use distinct broadcast channels for different categories (e.g., system updates, maintenance, announcements).
  - Aggregate pending notifications across channels for a being to present a unified inbox.

- Handling broadcast message delivery guarantees
  - Rely on time-indexed storage for durable persistence.
  - Use read tracking to mark messages as read and avoid duplicate notifications.

**Section sources**
- [ChatSystem.cs:286-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L324)
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)

## Dependency Analysis
BroadcastChannel depends on:
- SessionBase for session semantics and ID computation
- ITimeStorage for time-indexed persistence and querying
- ChatMessage for message representation and read tracking

ChatSystem coordinates:
- BroadcastChannel creation and broadcasting
- Pending message aggregation across channels
- Read acknowledgment propagation

```mermaid
graph LR
CS["ChatSystem"] --> BC["BroadcastChannel"]
BC --> SB["SessionBase"]
BC --> CM["ChatMessage"]
BC --> ITS["ITimeStorage"]
ITS --> IS["IStorage"]
```

**Diagram sources**
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

## Performance Considerations
- Time-indexed queries by year reduce scan overhead; yearly iteration is bounded and efficient.
- Pending retrieval sorts only the filtered subset, minimizing cost for typical small pending counts.
- Read marking scans backwards by year; batching multiple IDs reduces repeated scans.
- Storage backends: Choose a time-indexed storage backend optimized for time-range queries and JSON serialization to maintain low latency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Broadcast fails because channel not found
  - Ensure the broadcast channel exists via the central system before broadcasting.
  - Verify the fixed channel ID matches the intended channel.

- Pending messages not appearing
  - Confirm the silicon being is subscribed and that messages were posted after subscription time.
  - Check that messages are not self-sent and not already marked as read.

- Read tracking not working
  - Verify read acknowledgments are processed; the system propagates read marks across sessions.
  - Ensure time-indexed storage is reachable and writable.

**Section sources**
- [ChatSystem.cs:311-315](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L311-L315)
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)
- [BroadcastChannel.cs:148-195](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L148-L195)

## Conclusion
The broadcast channel system provides a robust foundation for system-wide announcements and notifications. Its fixed channel ID, dynamic subscription model, time-indexed persistence, and read tracking deliver predictable delivery guarantees. By organizing notifications across multiple channels and leveraging the central system for broadcasting and pending aggregation, the platform scales to support large-scale silicon collectives with reliable, secure, and observable notifications.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Message Model Reference
- Fields include identifiers, content, timestamps, type, read tracking, and AI-related metadata for conversation context.

**Section sources**
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)

### Session Types Overview
- SingleChatSession: 1-on-1 conversations
- GroupChatSession: Multi-participant groups
- BroadcastChannel: Fixed-ID, open channel with dynamic subscribers

**Section sources**
- [architecture.md:140-144](file://docs/en/architecture.md#L140-L144)
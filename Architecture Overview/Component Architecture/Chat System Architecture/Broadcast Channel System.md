# Broadcast Channel System

<cite>
**Referenced Files in This Document**
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [ProjectManager.cs (Default)](file://src/SiliconLife.Default/Project/ProjectManager.cs)
- [ProjectManager.cs (Fast)](file://src/SiliconLife.Fast/Project/ProjectManager.cs)
- [WorkflowEngine.cs](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs)
- [ProjectWorkTool.cs](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs)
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
This document explains the broadcast channel system used for system-wide announcements and notifications across the silicon collective. It focuses on the BroadcastChannel class, which provides fixed, well-known channels suitable for global notifications, and shows how it integrates with the main chat system. Topics include channel creation, message broadcasting, subscription management, pending message handling, and practical integration examples from project workflows and tools.

## Project Structure
The broadcast channel system is part of the Chat subsystem within SiliconLife.Core. The key components are:
- Session base types and session type enumeration
- BroadcastChannel implementation for fixed-channel broadcasts
- ChatSystem orchestrating sessions and broadcast operations
- Time-indexed storage interface for persistence
- Integration points in project managers and workflow engine

```mermaid
graph TB
subgraph "Chat Core"
SB["SessionBase"]
ST["SessionType Enum"]
BC["BroadcastChannel"]
CS["ChatSystem"]
CM["ChatMessage"]
end
subgraph "Storage"
ITS["ITimeStorage"]
end
subgraph "Integrations"
PMD["ProjectManager (Default)"]
PMF["ProjectManager (Fast)"]
WF["WorkflowEngine"]
PWT["ProjectWorkTool"]
end
SB --> BC
ST --> SB
CS --> BC
CS --> ITS
BC --> ITS
CM --> BC
PMD --> CS
PMF --> CS
WF --> CS
PWT --> CS
```

**Diagram sources**
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [ProjectManager.cs (Default):100-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L100-L150)
- [ProjectManager.cs (Fast):95-145](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L95-L145)
- [WorkflowEngine.cs:480-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L480-L495)
- [ProjectWorkTool.cs:250-260](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs#L250-L260)

**Section sources**
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:1-465](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L465)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Core Components
- BroadcastChannel: A session type with a fixed, well-known ID that supports dynamic subscriptions and time-based pending message filtering. Messages are persisted via ITimeStorage keyed by a logical prefix per channel.
- ChatSystem: Central manager that creates/retrieves broadcast channels, broadcasts messages, aggregates pending broadcasts, and marks messages as read across all channels.
- SessionBase and SessionType: Abstract base defining common session behavior and enumerating session kinds including Broadcast.
- ChatMessage: Message model including sender, channel, content, timestamp, type, read tracking, and optional metadata.
- ITimeStorage: Time-indexed storage providing write/query/latest operations used by BroadcastChannel to persist and retrieve messages.

Key responsibilities:
- Channel creation: Fixed IDs ensure stable, well-known channels.
- Subscription management: Subscribe/unsubscribe beings; only messages after subscription time are considered pending.
- Broadcasting: Create a system notification message and persist it to the channel.
- Pending retrieval: Return unread messages posted after subscription time.
- Read marking: Update read status in storage.

**Section sources**
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:385-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L385-L464)
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Architecture Overview
The broadcast channel architecture centers around ChatSystem managing BroadcastChannel instances backed by ITimeStorage. Subscribers receive only messages published after their subscription time.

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
class BroadcastChannel {
-Dictionary~Guid,DateTime~ _subscriptions
-ITimeStorage _storage
-string _storageKey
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
-Dictionary~Guid,SessionBase~ _sessions
-Dictionary~Guid,BroadcastChannel~ _broadcastChannels
+GetOrCreateBroadcastChannel(channelId, name) BroadcastChannel
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId) ChatMessage[]
+MarkBroadcastAsRead(messageId, readerId)
}
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data)
+QueryLatest(key, limit) TimeEntry[]
+Query(key, range) TimeEntry[]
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
ChatSystem --> BroadcastChannel : "manages"
BroadcastChannel --> ITimeStorage : "persists"
BroadcastChannel --> ChatMessage : "handles"
```

**Diagram sources**
- [SessionBase.cs:1-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L1-L99)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ChatSystem.cs:385-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L385-L464)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)
- [ChatMessage.cs:1-167](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L167)

## Detailed Component Analysis

### BroadcastChannel
- Fixed channel identity: Uses a provided channelId rather than deriving from members, ensuring stability across runtime.
- Subscription model: Tracks subscribers and their subscription timestamps; only messages at or after subscription time are pending.
- Persistence: Writes messages to ITimeStorage under a channel-specific key using the message timestamp.
- Pending logic: Filters messages by subscription time, excludes self-sent messages, and excludes already-read messages.
- Read tracking: Updates ReadBy lists in storage when marking messages as read.

```mermaid
flowchart TD
Start(["AddMessage(message)"]) --> Persist["Write to ITimeStorage<br/>key='sessions/broadcast/{channelId}'<br/>timestamp=message.Timestamp"]
Persist --> Log["Log debug event"]
Log --> End(["Return"])
```

**Diagram sources**
- [BroadcastChannel.cs:105-113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L113)
- [ITimeStorage.cs:22-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L66)

**Section sources**
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

### ChatSystem Broadcast API
- GetOrCreateBroadcastChannel: Returns an existing channel or creates a new one with the given fixed channelId and name.
- Broadcast: Creates a system notification message and persists it via the channel’s AddMessage.
- GetPendingBroadcasts: Aggregates pending messages across all channels for a being.
- MarkBroadcastAsRead: Marks a message as read across all channels.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
participant TS as "ITimeStorage"
Client->>CS : "GetOrCreateBroadcastChannel(channelId, name)"
CS-->>Client : "BroadcastChannel instance"
Client->>CS : "Broadcast(senderId, channelId, content)"
CS->>BC : "AddMessage(ChatMessage{Type=SystemNotification})"
BC->>TS : "Write(key, timestamp, message)"
TS-->>BC : "OK"
BC-->>CS : "Done"
CS-->>Client : "Done"
Client->>CS : "GetPendingBroadcasts(beingId)"
CS->>BC : "GetPendingMessages(beingId)"
BC->>TS : "Query(key, null)"
TS-->>BC : "Entries"
BC-->>CS : "Filtered pending messages"
CS-->>Client : "Aggregated list"
```

**Diagram sources**
- [ChatSystem.cs:393-449](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L449)
- [BroadcastChannel.cs:136-150](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L150)
- [ITimeStorage.cs:49-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L49-L66)

**Section sources**
- [ChatSystem.cs:385-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L385-L464)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)

### Pending Message Filtering Logic
Pending messages for a subscriber are those:
- Published at or after the subscriber’s subscription time
- Not sent by the subscriber themselves
- Not yet marked as read by the subscriber

```mermaid
flowchart TD
S(["GetPendingMessages(participantId)"]) --> CheckSub{"Is participant subscribed?"}
CheckSub -- "No" --> Empty["Return empty list"]
CheckSub -- "Yes" --> LoadAll["Load all messages from storage"]
LoadAll --> Filter["Filter:<br/>- timestamp >= subscriptionTime<br/>- sender != participantId<br/>- participantId not in ReadBy"]
Filter --> Sort["Sort by timestamp ascending"]
Sort --> Rtn["Return filtered list"]
```

**Diagram sources**
- [BroadcastChannel.cs:136-150](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L150)

**Section sources**
- [BroadcastChannel.cs:136-150](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L150)

### Integration Examples

#### Creating a project-scoped broadcast channel
Project managers create a broadcast channel with a fixed channelId and a localized display name, then store the channel ID in the project for later use.

```mermaid
sequenceDiagram
participant PM as "ProjectManager"
participant CS as "ChatSystem"
PM->>CS : "GetOrCreateBroadcastChannel(broadcastId, displayName)"
CS-->>PM : "BroadcastChannel.Id"
PM->>PM : "Persist project.BroadcastChannelId"
```

**Diagram sources**
- [ProjectManager.cs (Default):105-111](file://src/SiliconLife.Default/Project/ProjectManager.cs#L105-L111)
- [ProjectManager.cs (Fast):100-105](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L100-L105)
- [ChatSystem.cs:393-405](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L405)

**Section sources**
- [ProjectManager.cs (Default):100-150](file://src/SiliconLife.Default/Project/ProjectManager.cs#L100-L150)
- [ProjectManager.cs (Fast):95-145](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L95-L145)
- [ChatSystem.cs:393-405](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L405)

#### Broadcasting workflow notifications
The workflow engine sends role insufficiency notifications to the project’s broadcast channel using a dedicated system sender ID.

```mermaid
sequenceDiagram
participant WF as "WorkflowEngine"
participant CS as "ChatSystem"
WF->>CS : "Broadcast(systemSender, project.BroadcastChannelId, message)"
CS-->>WF : "Done"
```

**Diagram sources**
- [WorkflowEngine.cs:484-490](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L484-L490)
- [ChatSystem.cs:414-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L414-L431)

**Section sources**
- [WorkflowEngine.cs:480-495](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L480-L495)
- [ChatSystem.cs:414-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L414-L431)

#### Broadcasting via tooling
A project work tool can send broadcast messages to the project’s channel using the caller’s ID as the sender.

```mermaid
sequenceDiagram
participant Tool as "ProjectWorkTool"
participant CS as "ChatSystem"
Tool->>CS : "Broadcast(callerId, project.BroadcastChannelId, content)"
CS-->>Tool : "Success"
```

**Diagram sources**
- [ProjectWorkTool.cs:250-259](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs#L250-L259)
- [ChatSystem.cs:414-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L414-L431)

**Section sources**
- [ProjectWorkTool.cs:250-260](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs#L250-L260)
- [ChatSystem.cs:414-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L414-L431)

## Dependency Analysis
- BroadcastChannel depends on ITimeStorage for persistence and uses a channel-specific storage key.
- ChatSystem manages both regular sessions and broadcast channels, delegating message operations to the appropriate session/channel.
- Integrations (ProjectManager, WorkflowEngine, ProjectWorkTool) call into ChatSystem to create channels and broadcast messages.

```mermaid
graph LR
PMD["ProjectManager (Default)"] --> CS["ChatSystem"]
PMF["ProjectManager (Fast)"] --> CS
WF["WorkflowEngine"] --> CS
PWT["ProjectWorkTool"] --> CS
CS --> BC["BroadcastChannel"]
BC --> ITS["ITimeStorage"]
```

**Diagram sources**
- [ProjectManager.cs (Default):105-111](file://src/SiliconLife.Default/Project/ProjectManager.cs#L105-L111)
- [ProjectManager.cs (Fast):100-105](file://src/SiliconLife.Fast/Project/ProjectManager.cs#L100-L105)
- [WorkflowEngine.cs:484-490](file://src/SiliconLife.Core/Workflow/WorkflowEngine.cs#L484-L490)
- [ProjectWorkTool.cs:250-259](file://src/SiliconLife.Common/Tools/ProjectWorkTool.cs#L250-L259)
- [ChatSystem.cs:393-449](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L449)
- [BroadcastChannel.cs:105-113](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L113)
- [ITimeStorage.cs:22-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L66)

**Section sources**
- [ChatSystem.cs:385-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L385-L464)
- [BroadcastChannel.cs:1-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L1-L206)
- [ITimeStorage.cs:1-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L168)

## Performance Considerations
- Storage queries: Pending message retrieval loads all messages for a channel and filters in memory. For high-volume channels, consider limiting scans or adding indexes.
- Read marking: Single and batch mark-as-read scan entries and rewrite them; batching reduces repeated writes.
- Concurrency: All critical sections are protected by locks; ensure callers avoid long-running operations while holding locks.
- Queueing: While ChatMessageQueue exists for AI processing, broadcast channels do not rely on it for delivery; they persist immediately.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing channel: If Broadcast is called for a non-existent channel, ChatSystem logs a warning and returns without sending. Ensure GetOrCreateBroadcastChannel is called first.
- No pending messages: Verify the being is subscribed and that the message timestamp is at or after the subscription time. Also confirm the message was not already marked as read.
- Read state not updating: Marking as read rewrites entries; ensure the correct messageId and readerId are used and that storage writes succeed.

**Section sources**
- [ChatSystem.cs:414-431](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L414-L431)
- [BroadcastChannel.cs:153-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L153-L191)

## Conclusion
The broadcast channel system provides a robust mechanism for system-wide announcements with fixed channel identities, dynamic subscriptions, and precise pending message filtering. Integrated through ChatSystem, it enables projects, workflows, and tools to publish notifications consistently and reliably, with persistence and read tracking handled by ITimeStorage.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Quick Reference
- Channel creation: ChatSystem.GetOrCreateBroadcastChannel(channelId, name)
- Broadcasting: ChatSystem.Broadcast(senderId, channelId, content)
- Pending broadcasts: ChatSystem.GetPendingBroadcasts(beingId)
- Read marking: ChatSystem.MarkBroadcastAsRead(messageId, readerId)
- Subscription: BroadcastChannel.Subscribe(beingId), Unsubscribe(beingId), GetSubscriptionTime(beingId)

**Section sources**
- [ChatSystem.cs:393-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L393-L464)
- [BroadcastChannel.cs:67-102](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L67-L102)
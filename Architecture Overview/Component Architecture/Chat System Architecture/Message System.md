# Message System

<cite>
**Referenced Files in This Document**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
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
This document explains the message system architecture with a focus on:
- The ChatMessage model, including message types, metadata, file attachments, and tool-related fields
- The ChatMessageQueue for handling pending messages and processing workflows
- The FileMetadata structure for file uploads and attachments within messages
- Message lifecycle, status tracking (read/unread), and integration patterns with the time-indexed storage system

The system supports single chats, group chats, and broadcast channels, all persisted via a time-indexed storage interface. It integrates with an IM layer to queue incoming messages and coordinate AI processing per channel.

## Project Structure
The message system is implemented under the core chat namespace and related components:
- Data models: ChatMessage, FileMetadata, MessageRole, Message
- Session abstractions and implementations: SessionBase, SingleChatSession, GroupChatSession, BroadcastChannel
- Orchestration: ChatSystem
- Queueing and IM integration: ChatMessageQueue, IMManager
- Storage abstraction: ITimeStorage

```mermaid
graph TB
subgraph "Models"
CM["ChatMessage"]
FM["FileMetadata"]
MR["MessageRole"]
MSG["Message"]
end
subgraph "Sessions"
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
end
subgraph "Orchestration"
CS["ChatSystem"]
Q["ChatMessageQueue"]
IM["IMManager"]
end
ST["ITimeStorage"]
CM --> FM
CM --> MR
MSG --> MR
SB --> SCS
SB --> GCS
SB --> BC
CS --> SB
CS --> ST
IM --> Q
IM --> CS
SCS --> ST
GCS --> ST
BC --> ST
```

**Diagram sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-118](file://src/SiliconLife.Core/AI/Message.cs#L16-L118)
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)
- [ITimeStorage.cs:16-167](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L167)

**Section sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-118](file://src/SiliconLife.Core/AI/Message.cs#L16-L118)
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)
- [ITimeStorage.cs:16-167](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L167)

## Core Components
- ChatMessage: Represents a message with identity, sender/channel identifiers, content, timestamp, type, read receipts, mentions, and AI/tool-related fields. Supports text, image, file, and system notification types.
- FileMetadata: Describes file attachments when a message is of type File, including path, name, size, MIME type, locality flag, and upload timestamp.
- ChatMessageQueue: Per-channel FIFO queue that serializes AI processing so only one message per channel is processed at a time. Provides enqueue/dequeue, completion signaling, and queue metrics.
- Sessions: Abstract base SessionBase defines common operations; concrete implementations include SingleChatSession, GroupChatSession, and BroadcastChannel. All persist messages using ITimeStorage.
- ChatSystem: Central orchestrator managing sessions, persistence, pending message aggregation, read marking, and broadcast channels.
- IMManager: Bridges external IM events into the internal ChatSystem, enqueues messages, and coordinates processing lifecycle.

**Section sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)

## Architecture Overview
The message system follows a layered design:
- Models define message semantics and attachments
- Sessions encapsulate persistence and read-state logic
- ChatSystem manages session lifecycles and cross-cutting concerns
- ChatMessageQueue ensures serialized processing per channel
- IMManager integrates inbound/outbound messaging and updates UI via SSE-like notifications

```mermaid
sequenceDiagram
participant Client as "Client"
participant IM as "IMManager"
participant Q as "ChatMessageQueue"
participant CS as "ChatSystem"
participant S as "SessionBase impl"
participant ST as "ITimeStorage"
Client->>IM : "Incoming IM message"
IM->>Q : "Enqueue(channelId, message)"
IM->>IM : "NotifyQueueStatus(position,total)"
IM->>Q : "TryDequeue(channelId)"
alt "Dequeued"
Q-->>IM : "QueuedMessage"
IM->>CS : "AddMessage(senderId, channelId, content)"
CS->>S : "AddMessage(message)"
S->>ST : "Write(key, timestamp, message)"
Note over CS,S : "AI processing may be triggered by higher layers"
CS-->>IM : "Processing complete signal"
IM->>Q : "MarkComplete(channelId)"
IM->>Q : "TryDequeue(channelId)"
IM->>IM : "NotifyQueueStatus(new position,total)"
else "Not dequeued"
Q-->>IM : "false"
end
```

**Diagram sources**
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [SingleChatSession.cs:59-87](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L87)
- [ITimeStorage.cs:22-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L66)

## Detailed Component Analysis

### ChatMessage Model
ChatMessage captures the full context of a message across chat modes and AI interactions:
- Identity and routing: Id, SenderId, ChannelId
- Content and timing: Content, Timestamp
- Type classification: Text, Image, File, SystemNotification
- Read state: ReadBy list of participant IDs
- Mentions: MentionedIds populated from @mentions
- AI role and tool linkage: Role (User/System/Assistant/Tool), ToolCallId, ToolCallsJson
- Vision/audio inputs: ImageUrl, ImageData
- Token accounting: PromptTokens, CompletionTokens, TotalTokens
- Attachments: FileMetadata for file-type messages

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
+Guid[] MentionedIds
+MessageRole Role
+string? ToolCallId
+string? ToolCallsJson
+string? Thinking
+string? ImageUrl
+string? ImageData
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
class MessageType {
<<enum>>
+Text
+Image
+File
+SystemNotification
}
class MessageRole {
<<enum>>
+System
+User
+Assistant
+Tool
}
ChatMessage --> FileMetadata : "optional attachment"
ChatMessage --> MessageType : "uses"
ChatMessage --> MessageRole : "uses"
```

**Diagram sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-40](file://src/SiliconLife.Core/AI/Message.cs#L16-L40)

**Section sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-40](file://src/SiliconLife.Core/AI/Message.cs#L16-L40)

### ChatMessageQueue
Per-channel queue ensuring serialized AI processing:
- Enqueue: Adds messages to a per-channel FIFO queue with max size enforcement
- TryDequeue: Dequeues next message if channel is not currently processing
- MarkComplete: Signals completion after AI finishes processing
- Metrics: GetQueueLength, GetQueuePosition, IsProcessing
- ClearQueue: Removes queued state for a channel

```mermaid
flowchart TD
Start(["Enqueue(channelId, message)"]) --> CheckFull{"Queue full?"}
CheckFull --> |Yes| DropOldest["Drop oldest message"]
CheckFull --> |No| AddToQueue["Add QueuedMessage"]
AddToQueue --> ComputePos["Compute position based on processing flag"]
DropOldest --> ComputePos
ComputePos --> ReturnPos["Return position"]
subgraph "Dequeue Flow"
DStart(["TryDequeue(channelId)"]) --> IsProc{"IsProcessing(channelId)?"}
IsProc --> |Yes| DFalse["Return false"]
IsProc --> |No| HasMsg{"Has queued message?"}
HasMsg --> |No| DFalse
HasMsg --> |Yes| SetFlag["Set processing=true"]
SetFlag --> DTrue["Return true with QueuedMessage"]
end
Complete(["MarkComplete(channelId)"]) --> ClearFlag["Set processing=false"]
```

**Diagram sources**
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [ChatMessageQueue.cs:120-134](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L120-L134)
- [ChatMessageQueue.cs:141-166](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L141-L166)

**Section sources**
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)

### Sessions and Persistence
All sessions implement a consistent API for adding messages, retrieving recent messages, querying pending messages, and marking reads. They persist data via ITimeStorage keyed by logical session paths.

- SingleChatSession: Deterministic ID derived from participants; persists under sessions/single/{Id}
- GroupChatSession: Fixed session ID; persists under sessions/group/{Id}; also persists metadata under sessions/group/{Id}/meta
- BroadcastChannel: Fixed channel ID; persists under sessions/broadcast/{Id}; tracks subscriber timestamps to compute pending messages

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(ChatMessage)
+GetMessages(int) ChatMessage[]
+GetPendingMessages(Guid) ChatMessage[]
+MarkMessageAsRead(Guid, Guid)
+MarkMessagesAsRead(IEnumerable~Guid~, Guid)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
}
class GroupChatSession {
+AddMember(Guid)
+RemoveMember(Guid)
}
class BroadcastChannel {
+Subscribe(Guid)
+Unsubscribe(Guid)
+GetSubscriptionTime(Guid) DateTime?
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)

**Section sources**
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)

### ChatSystem Orchestration
ChatSystem provides:
- Session management: get/create single/group sessions
- Message addition: simple or pre-constructed ChatMessage
- Pending message aggregation across sessions
- Read marking across sessions
- Broadcast channel creation and messaging
- Metrics and totals

It loads existing group sessions from storage on startup and uses ITimeStorage for persistence.

**Section sources**
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)

### IM Integration and Processing Workflow
IMManager bridges external IM events into ChatSystem:
- OnMessageReceived: Validates ChannelId, enqueues message, notifies queue status, attempts to process next
- ProcessNextMessage: Tries to dequeue and add to ChatSystem
- NotifyMessageProcessed: Marks processing complete, processes next, updates queue status

```mermaid
sequenceDiagram
participant Provider as "IIMProvider"
participant Manager as "IMManager"
participant Queue as "ChatMessageQueue"
participant System as "ChatSystem"
Provider-->>Manager : "MessageReceived(e.Message)"
Manager->>Queue : "Enqueue(channelId, message)"
Manager->>Manager : "NotifyQueueStatus(position,total)"
Manager->>Queue : "TryDequeue(channelId)"
alt "Dequeued"
Queue-->>Manager : "QueuedMessage"
Manager->>System : "AddMessage(senderId, channelId, content)"
Note over System : "Higher layers trigger AI processing"
System-->>Manager : "NotifyMessageProcessed(channelId)"
Manager->>Queue : "MarkComplete(channelId)"
Manager->>Queue : "TryDequeue(channelId)"
Manager->>Manager : "NotifyQueueStatus(new position,total)"
else "Not dequeued"
Queue-->>Manager : "false"
end
```

**Diagram sources**
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)

**Section sources**
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)

### File Metadata and Attachments
When ChatMessage.Type is File, FileMetadata describes the attached file:
- FilePath: Local absolute or server-relative path
- FileName: Original filename with extension
- FileSize: Size in bytes
- MimeType: MIME type
- IsLocalPath: Indicates local filesystem access
- UploadedAt: Upload timestamp

This enables downstream systems to locate and serve files associated with messages.

**Section sources**
- [ChatMessage.cs:126-128](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L126-L128)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)

### Message Lifecycle and Status Tracking
Lifecycle stages:
- Creation: ChatMessage created with Id, SenderId, ChannelId, Content, Timestamp, Type
- Enqueue: IMManager enqueues message per channel
- Dequeue and Persist: If available, message is added to ChatSystem and persisted by the appropriate session implementation via ITimeStorage
- AI Processing: Higher layers may process the message (e.g., generate assistant responses)
- Completion: IMManager marks processing complete and proceeds to next queued message
- Read State: Participants mark messages as read; ReadBy lists are updated in storage

Status tracking:
- Pending messages: GetPendingMessages filters out self-sent and already-read messages
- Broadcasts: Only messages posted after subscription time are considered pending for subscribers
- Metrics: ChatSystem aggregates counts and recent activity

**Section sources**
- [ChatMessage.cs:31-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L166)
- [SingleChatSession.cs:91-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L91-L148)
- [GroupChatSession.cs:136-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L136-L193)
- [BroadcastChannel.cs:136-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L136-L191)
- [ChatSystem.cs:269-313](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L269-L313)
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)

### Integration Patterns with Storage
- Time-indexed writes: Sessions write ChatMessage entries with IncompleteDate timestamps
- Latest retrieval: GetMessages uses QueryLatest to fetch most recent N entries
- Range queries: GetPendingMessages uses Query to scan entries and filter unread
- Update-in-place: MarkMessageAsRead/MarkMessagesAsRead update ReadBy and rewrite entries
- Group metadata: GroupChatSession persists metadata separately for stable session identity

**Section sources**
- [ITimeStorage.cs:22-93](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L93)
- [SingleChatSession.cs:59-87](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L87)
- [GroupChatSession.cs:107-133](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L107-L133)
- [BroadcastChannel.cs:105-130](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L105-L130)
- [GroupChatSession.cs:200-213](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L200-L213)

## Dependency Analysis
Key dependencies and relationships:
- ChatMessage depends on FileMetadata and enums (MessageType, MessageRole)
- Sessions depend on ITimeStorage for persistence
- ChatSystem depends on SessionBase implementations and ITimeStorage
- IMManager depends on ChatMessageQueue and ChatSystem
- ChatMessageQueue is independent but used by IMManager

```mermaid
graph LR
CM["ChatMessage"] --> FM["FileMetadata"]
CM --> MR["MessageRole"]
CM --> MT["MessageType"]
SB["SessionBase"] --> ST["ITimeStorage"]
SCS["SingleChatSession"] --> SB
GCS["GroupChatSession"] --> SB
BC["BroadcastChannel"] --> SB
CS["ChatSystem"] --> SB
CS --> ST
IM["IMManager"] --> Q["ChatMessageQueue"]
IM --> CS
```

**Diagram sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-40](file://src/SiliconLife.Core/AI/Message.cs#L16-L40)
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [ITimeStorage.cs:16-167](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L167)

**Section sources**
- [ChatMessage.cs:16-166](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L16-L166)
- [FileMetadata.cs:16-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L16-L53)
- [Message.cs:16-40](file://src/SiliconLife.Core/AI/Message.cs#L16-L40)
- [SessionBase.cs:19-98](file://src/SiliconLife.Core/Chat/SessionBase.cs#L19-L98)
- [SingleChatSession.cs:19-149](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L149)
- [GroupChatSession.cs:19-214](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L214)
- [BroadcastChannel.cs:19-205](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L19-L205)
- [ChatSystem.cs:16-464](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L16-L464)
- [IMManager.cs:16-187](file://src/SiliconLife.Core/IM/IMManager.cs#L16-L187)
- [ChatMessageQueue.cs:18-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L18-L181)
- [ITimeStorage.cs:16-167](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L16-L167)

## Performance Considerations
- Serialized processing per channel prevents concurrent AI workloads from overlapping, reducing contention and simplifying state updates
- Queue size limit protects against unbounded memory growth; oldest messages are dropped when full
- Time-indexed storage allows efficient retrieval of recent messages and range-based queries
- Read marking updates are localized to specific entries, minimizing unnecessary scans

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and checks:
- Empty ChannelId: Messages with empty ChannelId are rejected by IMManager to avoid undefined routing
- Queue saturation: When a channel’s queue reaches MaxQueueSize, the oldest message is dropped; monitor queue length and adjust limits if necessary
- Stuck processing: Ensure NotifyMessageProcessed is called after AI completes; otherwise subsequent messages will not be dequeued
- Read state inconsistencies: Verify MarkMessageAsRead/MarkMessagesAsRead are invoked consistently; check storage entries for ReadBy updates

**Section sources**
- [IMManager.cs:53-72](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L72)
- [ChatMessageQueue.cs:63-82](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L63-L82)
- [IMManager.cs:108-120](file://src/SiliconLife.Core/IM/IMManager.cs#L108-L120)
- [SingleChatSession.cs:110-148](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L110-L148)
- [GroupChatSession.cs:155-193](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L155-L193)
- [BroadcastChannel.cs:153-191](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L153-L191)

## Conclusion
The message system provides a robust, extensible foundation for chat and AI-driven conversations:
- Rich message model supporting text, images, files, and tool-related metadata
- Reliable per-channel processing via ChatMessageQueue
- Flexible session abstractions for single, group, and broadcast scenarios
- Persistent, time-indexed storage enabling efficient retrieval and read-state tracking
- Clean integration points with IM providers and higher-level AI orchestration

[No sources needed since this section summarizes without analyzing specific files]
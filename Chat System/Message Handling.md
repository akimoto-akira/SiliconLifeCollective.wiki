# Message Handling

<cite>
**Referenced Files in This Document**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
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
This document describes the message handling system responsible for processing and managing chat communications. It covers the ChatMessage model, message types and roles, the ChatMessageQueue for ordering and delivery guarantees, file attachments via FileMetadata, storage integration for persistence, and streaming mechanisms for real-time delivery. Practical examples illustrate message creation, modification, and deletion operations, along with validation, filtering, and security considerations.

## Project Structure
The message handling system spans several core modules:
- Chat domain models and sessions
- Storage abstraction for time-indexed persistence
- Streaming infrastructure for real-time delivery
- Optional in-memory test service
- AI message model for tooling and assistant roles

```mermaid
graph TB
subgraph "Chat Domain"
CM["ChatMessage"]
FMeta["FileMetadata"]
Q["ChatMessageQueue"]
CSys["ChatSystem"]
SBase["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
IChat["IChatService"]
SC["SimpleChatService"]
end
subgraph "Storage"
ITS["ITimeStorage"]
end
subgraph "Streaming"
SCM["StreamCancellationManager"]
SSE["SSEHandler"]
WUI["WebUIProvider"]
end
subgraph "AI"
AIM["Message (AI)"]
end
CM --> FMeta
CSys --> SBase
SBase --> SCS
SBase --> GCS
SBase --> BC
SCS --> ITS
GCS --> ITS
BC --> ITS
CSys --> Q
CSys --> SCM
WUI --> SSE
AIM --> CSys
IChat --> CSys
SC --> IChat
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L135)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

**Section sources**
- [ChatMessage.cs:19-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L146)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L135)
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

## Core Components
- ChatMessage: central data model with sender, channel, content, timestamps, type, read markers, AI role and tooling fields, and optional file metadata.
- FileMetadata: file descriptor for attachments (path, name, size, MIME type, locality, upload timestamp).
- ChatMessageQueue: per-channel FIFO queue enforcing single-concurrency processing, queue limits, and position tracking.
- Sessions: SingleChatSession, GroupChatSession, and BroadcastChannel implement time-indexed persistence and pending-read semantics.
- ChatSystem: orchestrates sessions, broadcasts, pending messages, and metrics.
- IChatService/SimpleChatService: interface and in-memory implementation for inbox management.
- ITimeStorage: time-indexed storage abstraction for persistence.
- StreamCancellationManager: manages cancellation tokens for active AI streams.
- Streaming: SSE handler and WebUI provider for real-time delivery and file events.

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [SingleChatSession.cs:54-184](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L184)
- [GroupChatSession.cs:76-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L202)
- [BroadcastChannel.cs:108-197](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L197)
- [ChatSystem.cs:34-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L342)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)
- [ITimeStorage.cs:22-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L135)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

## Architecture Overview
The system separates concerns across models, sessions, storage, and streaming:
- Models define message semantics and metadata.
- Sessions encapsulate persistence and pending-read logic using time-indexed storage.
- ChatSystem coordinates sessions, broadcasts, and metrics.
- Streaming subsystem delivers messages and events to clients via SSE.

```mermaid
sequenceDiagram
participant Client as "Client"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant Storage as "ITimeStorage"
Client->>SSE : "Connect /api/chat/stream?channelId=..."
SSE-->>Client : "Open connection (SSE)"
Provider->>Storage : "Query pending messages"
Storage-->>Provider : "List<TimeEntry<ChatMessage>>"
Provider-->>Client : "SSE events (message/file/streaming/queue_status)"
Client-->>Provider : "User actions (send/read/mark_read)"
Provider->>Storage : "Write/Update ChatMessage"
Provider-->>Client : "SSE events (message/file/streaming)"
```

**Diagram sources**
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)
- [ITimeStorage.cs:46-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L46-L57)

## Detailed Component Analysis

### ChatMessage Model
- Identity: Id, SenderId, ChannelId.
- Content: Content, Type (Text, Image, File, SystemNotification), Role (User, Assistant, Tool, System).
- Metadata: Timestamp, ReadBy, Thinking, ToolCallId, ToolCallsJson.
- Tokens: PromptTokens, CompletionTokens, TotalTokens.
- Attachments: FileMetadata for File-type messages.
- Construction: Parameterized constructors initialize defaults and IDs.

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
+string ToolCallId
+string ToolCallsJson
+string Thinking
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
ChatMessage --> FileMetadata : "optional"
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)

### Message Types and Roles
- MessageType: Text, Image, File, SystemNotification.
- MessageRole: System, User, Assistant, Tool.
- AI integration: Assistant messages may include ToolCalls and Thinking; Tool messages carry ToolCallId.

```mermaid
classDiagram
class MessageRole {
<<enum>>
+System
+User
+Assistant
+Tool
}
class MessageType {
<<enum>>
+Text
+Image
+File
+SystemNotification
}
class Message {
+MessageRole Role
+string Content
+string Thinking
+string ToolCallId
+ToolCall[] ToolCalls
}
Message --> MessageRole : "uses"
```

**Diagram sources**
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [Message.cs:45-117](file://src/SiliconLife.Core/AI/Message.cs#L45-L117)

**Section sources**
- [Message.cs:19-117](file://src/SiliconLife.Core/AI/Message.cs#L19-L117)
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)

### ChatMessageQueue: Ordering, Delivery Guarantees, and Retry
- Per-channel queue with a maximum size enforced by dropping the oldest when full.
- Single-concurrency: TryDequeue succeeds only when not processing; MarkComplete releases the lock.
- Position tracking: Enqueue returns queue position; GetQueuePosition returns 0 when processing.
- Thread-safety: ConcurrentDictionary for queues and flags, lock-protected operations.

```mermaid
flowchart TD
Start(["Enqueue"]) --> CheckFull["Check queue size vs MaxQueueSize"]
CheckFull --> |>=| Drop["Drop oldest message"]
CheckFull --> |<| Keep["Keep queue size"]
Drop --> Push["Enqueue new QueuedMessage"]
Keep --> Push
Push --> CalcPos["Compute position based on processing flag"]
CalcPos --> Done(["Return position"])
subgraph "Dequeue"
DStart(["TryDequeue(channel)"])
DStart --> IsProc{"IsProcessing(channel)?"}
IsProc --> |Yes| DFail["Return false"]
IsProc --> |No| Lock["Lock + Get queue"]
Lock --> Empty{"Queue empty?"}
Empty --> |Yes| DFail
Empty --> |No| Pop["Dequeue message + set processing=true"]
Pop --> DDone(["Return true + message"])
end
```

**Diagram sources**
- [ChatMessageQueue.cs:53-134](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L134)

**Section sources**
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)

### Sessions and Persistence
- SessionBase: Deterministic session ID computed from member GUIDs; abstract methods for add/get/pending/read.
- SingleChatSession: Persists to ITimeStorage under a single-session key; supports pending reads and bulk mark-as-read.
- GroupChatSession: Similar persistence for group contexts; supports dynamic member management.
- BroadcastChannel: Fixed channel ID; pending messages filtered by subscription time; supports subscribe/unsubscribe.

```mermaid
classDiagram
class SessionBase {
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
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:54-184](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L54-L184)
- [GroupChatSession.cs:76-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L202)
- [BroadcastChannel.cs:108-197](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L197)

### ChatSystem Orchestration
- Central coordinator for sessions, broadcasts, pending messages, and metrics.
- Methods to add messages (directly or via ChatMessage), retrieve recent messages, create sessions, and broadcast system notifications.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CS as "ChatSystem"
participant S as "SessionBase"
participant ST as "ITimeStorage"
Caller->>CS : "AddMessage(senderId, channelId, content, thinking?)"
CS->>CS : "GetSessionByChannelId(channelId)"
CS->>S : "AddMessage(ChatMessage)"
S->>ST : "Write(key, timestamp, message)"
ST-->>S : "OK"
S-->>CS : "OK"
CS-->>Caller : "OK"
```

**Diagram sources**
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [SingleChatSession.cs:55-63](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L63)
- [GroupChatSession.cs:76-84](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L84)
- [BroadcastChannel.cs:108-116](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L116)

**Section sources**
- [ChatSystem.cs:34-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L342)

### File Attachment Support
- FileMetadata stores file path, name, size, MIME type, locality, and upload timestamp.
- ChatMessage.FileMetadata is used when Type is File.
- Streaming: WebUIProvider emits "file" SSE events containing metadata for client-side rendering.

```mermaid
sequenceDiagram
participant Producer as "Producer"
participant CS as "ChatSystem"
participant S as "SessionBase"
participant ST as "ITimeStorage"
participant Provider as "WebUIProvider"
participant SSE as "SSEHandler"
participant Client as "Client"
Producer->>CS : "AddMessage(ChatMessage with FileMetadata)"
CS->>S : "AddMessage(ChatMessage)"
S->>ST : "Write(key, timestamp, message)"
Provider->>SSE : "Send 'file' event with FileMetadata"
SSE-->>Client : "Event 'file'"
```

**Diagram sources**
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

**Section sources**
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

### Streaming and Real-Time Delivery
- SSEHandler establishes SSE connections and maintains heartbeat.
- WebUIProvider sends "file", "message", "streaming", and "queue_status" events.
- StreamCancellationManager creates and cancels tokens per channel to stop AI thinking.

```mermaid
sequenceDiagram
participant Client as "Client"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant SCM as "StreamCancellationManager"
Client->>SSE : "Connect /api/chat/stream?channelId=..."
SSE-->>Client : "Open SSE"
Provider->>SCM : "CreateToken(channelId)"
Provider-->>Client : "SSE events (message/file/streaming/queue_status)"
Client->>Provider : "Cancel stream"
Provider->>SCM : "CancelStream(channelId)"
SCM-->>Client : "Event 'stopped'"
```

**Diagram sources**
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)
- [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)

**Section sources**
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

### Practical Examples

- Create a regular text message:
  - Construct ChatMessage with sender, channel, and content; optionally set Type and Role.
  - Add via ChatSystem.AddMessage or SessionBase.AddMessage.
  - Reference: [ChatMessage.cs:126-145](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L126-L145), [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)

- Create a thinking assistant message:
  - Build ChatMessage with Role=Assistant and Thinking populated.
  - Reference: [Message.cs:109-116](file://src/SiliconLife.Core/AI/Message.cs#L109-L116)

- Upload and attach a file:
  - Populate FileMetadata (FilePath, FileName, FileSize, MimeType, IsLocalPath, UploadedAt).
  - Set ChatMessage.Type=File and assign FileMetadata.
  - Persist and stream via SSE "file" event.
  - References: [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53), [ChatMessage.cs:105-108](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L105-L108), [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

- Mark as read:
  - Call SessionBase.MarkMessageAsRead or MarkMessagesAsRead to update ReadBy and persist.
  - References: [SingleChatSession.cs:131-156](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L131-L156), [GroupChatSession.cs:149-174](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L149-L174), [BroadcastChannel.cs:150-172](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L172)

- Broadcast a system notification:
  - Use ChatSystem.Broadcast to create a MessageType.SystemNotification and add to BroadcastChannel.
  - Reference: [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)

- Cancel an AI stream:
  - Create token via StreamCancellationManager.CreateToken(channelId).
  - Cancel via CancelStream(channelId) to emit "stopped" event.
  - Reference: [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)

**Section sources**
- [ChatMessage.cs:126-145](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L126-L145)
- [Message.cs:109-116](file://src/SiliconLife.Core/AI/Message.cs#L109-L116)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [SingleChatSession.cs:131-156](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L131-L156)
- [GroupChatSession.cs:149-174](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L149-L174)
- [BroadcastChannel.cs:150-172](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L150-L172)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)

### Validation, Filtering, and Security
- Message validation:
  - Enforce queue size limits in ChatMessageQueue to prevent memory pressure.
  - Ensure ReadBy uniqueness per participant to avoid duplicate marks.
- Content filtering and safety:
  - No explicit content filter is present in the referenced chat modules; security posture relies on broader system policies (e.g., network/file restrictions).
- Streaming safety:
  - Use StreamCancellationManager to cancel in-flight streams and emit "stopped" events.
- Permissions and transport:
  - SSEHandler sets CORS and cache headers; transport-level controls apply.
  - Permission evaluation exists elsewhere in the system (not part of chat message handling).

**Section sources**
- [ChatMessageQueue.cs:63-68](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L63-L68)
- [StreamCancellationManager.cs:34-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L78)

## Dependency Analysis
- Cohesion: ChatMessage and FileMetadata are cohesive around message semantics and attachments.
- Coupling: Sessions depend on ITimeStorage; ChatSystem depends on sessions and queues; streaming depends on SSEHandler and WebUIProvider.
- External integrations: ITimeStorage abstracts persistence; SSEHandler integrates with HTTP listeners.

```mermaid
graph LR
CM["ChatMessage"] --> ITS["ITimeStorage"]
FMeta["FileMetadata"] --> CM
Q["ChatMessageQueue"] --> CM
CSys["ChatSystem"] --> SBase["SessionBase"]
SBase --> SCS["SingleChatSession"]
SBase --> GCS["GroupChatSession"]
SBase --> BC["BroadcastChannel"]
SCS --> ITS
GCS --> ITS
BC --> ITS
CSys --> Q
CSys --> SCM["StreamCancellationManager"]
WUI["WebUIProvider"] --> SSE["SSEHandler"]
```

**Diagram sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [FileMetadata.cs:21-53](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L53)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ITimeStorage.cs:22-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L135)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
- [ChatMessageQueue.cs:24-181](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L181)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-185](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L185)
- [GroupChatSession.cs:19-203](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L203)
- [BroadcastChannel.cs:22-218](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L218)
- [ITimeStorage.cs:22-135](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L135)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

## Performance Considerations
- Queue sizing: ChatMessageQueue enforces a maximum queue size to cap memory usage; oldest items are dropped when full.
- Time-indexed storage: Sessions query by year and sort to retrieve recent messages efficiently; consider pagination and limit sizes.
- Concurrency: Session operations are thread-safe internally; avoid blocking operations inside critical sections.
- Streaming: SSE connections should be monitored for heartbeats and closed clients to prevent leaks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing:
  - Verify session existence and channel ID mapping via ChatSystem.GetSessionByChannelId.
  - Confirm storage key prefixes and timestamps used by sessions.
- Read receipts not updating:
  - Ensure MarkMessageAsRead is invoked with correct messageId and readerId.
  - Check that ReadBy list is persisted via ITimeStorage.Write.
- Queue backlog:
  - Monitor queue positions via ChatMessageQueue.GetQueuePosition.
  - Investigate processing completion via MarkComplete and ensure AI processing does not stall.
- Stream cancellation:
  - Use StreamCancellationManager.CancelStream(channelId) to stop in-progress AI thinking and emit "stopped" event.

**Section sources**
- [ChatSystem.cs:106-112](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L106-L112)
- [SingleChatSession.cs:131-156](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L131-L156)
- [ChatMessageQueue.cs:159-166](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L159-L166)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

## Conclusion
The message handling system provides a robust foundation for chat communications with strong separation of concerns: models define semantics, sessions manage persistence and pending reads, queues enforce ordering and delivery guarantees, and streaming enables real-time delivery. File attachments, AI-assisted roles, and cancellation tokens round out a comprehensive solution suitable for both single and group conversations, as well as system-wide broadcasts.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API and Usage Notes
- Adding a message:
  - Use ChatSystem.AddMessage(senderId, channelId, content[, thinking]).
  - Or pass a prebuilt ChatMessage to ChatSystem.AddMessage(message).
  - References: [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)

- Retrieving messages:
  - Use ChatSystem.GetMessages(userId, beingId, limit) to fetch recent messages.
  - References: [ChatSystem.cs:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)

- Broadcasting:
  - Use ChatSystem.Broadcast(senderId, channelId, content) to send system notifications.
  - References: [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)

- Streaming:
  - Connect to /api/chat/stream?channelId=... via SSE.
  - Listen for "message", "file", "streaming", "queue_status", and "stopped" events.
  - References: [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77), [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)

**Section sources**
- [ChatSystem.cs:38-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L67)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [SSEHandler.cs:68-77](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L77)
- [WebUIProvider.cs:339-353](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L353)
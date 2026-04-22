# Message Handling & Data Model

<cite>
**Referenced Files in This Document**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ChatMessage.cs](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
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
This document provides comprehensive documentation for the ChatMessage data model and the end-to-end message handling system. It covers the ChatMessage structure (sender identification, content formatting, metadata, timestamps, and message types), validation and sanitization considerations, persistence and retrieval patterns, processing workflows, transformations, and integrations with storage systems. It also includes practical guidance for creating custom message types, implementing message filters, handling attachments, optimizing storage, ensuring security and content moderation, and maintaining audit trails.

## Project Structure
The messaging subsystem spans several layers:
- Core data model and sessions: ChatMessage, session abstractions, and concrete session types
- Persistence: ITimeStorage and IStorage interfaces
- Service orchestration: ChatSystem and IChatService
- Web presentation: ChatMessage view model and ChatController
- AI integration: Message role enumeration and tool-call metadata
- Transport integration: IMManager for external message ingestion

```mermaid
graph TB
subgraph "Core Messaging"
CM["ChatMessage"]
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
ITS["ITimeStorage"]
IS["IStorage"]
end
subgraph "Web Layer"
WCM["Web ChatMessage ViewModel"]
CC["ChatController"]
end
subgraph "AI Integration"
AMR["MessageRole (AI)"]
end
subgraph "Transport"
IMM["IMManager"]
end
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
SCS --> ITS
GCS --> ITS
BC --> ITS
ITS --> IS
CC --> CS
CC --> WCM
CM --> CS
CM --> AMR
IMM --> CS
```

**Diagram sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)
- [ChatController.cs:25-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L200)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [IMManager.cs:36-59](file://src/SiliconLife.Core/IM/IMManager.cs#L36-L59)

**Section sources**
- [ChatMessage.cs:1-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L1-L142)
- [ChatSystem.cs:1-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L1-L344)
- [ITimeStorage.cs:1-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L1-L128)
- [ChatMessage.cs:1-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L1-L60)
- [ChatController.cs:1-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L1-L200)
- [Message.cs:1-51](file://src/SiliconLife.Core/AI/Message.cs#L1-L51)
- [IMManager.cs:1-59](file://src/SiliconLife.Core/IM/IMManager.cs#L1-L59)

## Core Components
- ChatMessage: The primary data model representing a single message with identifiers, content, type, timestamps, read receipts, and AI-specific metadata (role, tool-call IDs, tool-calls JSON, thinking, token counts).
- SessionBase and concrete sessions: Encapsulate message storage, retrieval, and read-state management per conversation or group.
- ChatSystem: Central coordinator for sessions, broadcasting, and metrics.
- ITimeStorage: Time-indexed persistence abstraction enabling efficient temporal queries and pagination.
- Web ChatMessage ViewModel: Presentation model for rendering messages in the UI, including thinking and tool-call summaries.
- IMManager: Bridges external transport events into the internal ChatMessage model.

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)
- [IMManager.cs:36-59](file://src/SiliconLife.Core/IM/IMManager.cs#L36-L59)

## Architecture Overview
The system routes messages through a central ChatSystem, which delegates to session-specific stores backed by ITimeStorage. Messages are persisted with timestamps and can be retrieved with pagination and filtering. The web layer transforms internal ChatMessage instances into a UI-friendly model for rendering.

```mermaid
sequenceDiagram
participant Ext as "External Transport"
participant IM as "IMManager"
participant CS as "ChatSystem"
participant SS as "SingleChatSession"
participant TS as "ITimeStorage"
Ext-->>IM : "Raw message event"
IM->>CS : "Route ChatMessage"
CS->>SS : "AddMessage(ChatMessage)"
SS->>TS : "Write(key, timestamp, message)"
TS-->>SS : "OK"
SS-->>CS : "Stored"
CS-->>IM : "Ack"
```

**Diagram sources**
- [IMManager.cs:51-59](file://src/SiliconLife.Core/IM/IMManager.cs#L51-L59)
- [ChatSystem.cs:51-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L51-L56)
- [SingleChatSession.cs:55-62](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L62)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)

## Detailed Component Analysis

### ChatMessage Data Model
- Identifiers: Id, SenderId, ChannelId
- Content: Content (string), Type (MessageType)
- Metadata: Timestamp, ReadBy (list of readers), Role (MessageRole)
- AI/tooling: ToolCallId, ToolCallsJson, Thinking, PromptTokens, CompletionTokens, TotalTokens

Validation and sanitization considerations:
- Validate presence of required identifiers (SenderId, ChannelId) before persistence.
- Sanitize Content to prevent XSS and enforce acceptable character sets.
- Enforce Type constraints and reject unknown values.
- For AI-assisted messages, ensure token fields are populated consistently.

Persistence and retrieval:
- Stored per-session using ITimeStorage with timestamp indexing.
- Retrieval supports pagination and sorting by timestamp.

Security and audit:
- Track ReadBy for read receipts and implement audit logging around read/mark-as-read operations.
- Store minimal PII; avoid embedding sensitive data in Content.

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
}
class MessageType {
<<enumeration>>
+Text
+Image
+File
+SystemNotification
}
class MessageRole {
<<enumeration>>
+System
+User
+Assistant
+Tool
}
ChatMessage --> MessageType : "has"
ChatMessage --> MessageRole : "has"
```

**Diagram sources**
- [ChatMessage.cs:19-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L141)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [Message.cs:45-51](file://src/SiliconLife.Core/AI/Message.cs#L45-L51)

### Message Types and Attachments
- Text: Plain text content.
- Image/File: Indicates media attachments; content may reference resource identifiers.
- SystemNotification: Internal notifications not shown to end users.

Custom message types:
- Extend MessageType to support new categories (e.g., Video, Audio).
- Ensure UI and storage layers handle new types consistently.

Handling attachments:
- For non-text types, store references in Content and/or augment metadata.
- Enforce size limits and content-type checks at ingestion.

**Section sources**
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)

### Message Validation and Sanitization
- Validate request payloads before constructing ChatMessage.
- Sanitize HTML/JS in Content to mitigate XSS.
- Normalize timestamps and ensure monotonic ordering for pagination.
- Reject empty or malformed ChannelId/SenderId.

Moderation hooks:
- Integrate with content moderation services to flag or block inappropriate content.
- Maintain audit logs for flagged items.

**Section sources**
- [ChatController.cs:319-330](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L330)
- [ChatView.cs:1352-1358](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1352-L1358)

### Message Persistence and Retrieval
- SingleChatSession and GroupChatSession persist messages via ITimeStorage.Write with timestamp keys.
- Retrieval uses ITimeStorage.Query over yearly ranges, sorts by timestamp, and applies pagination.
- BroadcastChannel maintains subscriptions and computes pending messages based on subscription time.

```mermaid
flowchart TD
Start(["AddMessage"]) --> Persist["Write to ITimeStorage<br/>key=sessionId, ts=timestamp"]
Persist --> Sort["Sort by timestamp"]
Sort --> Paginate["Apply offset/limit"]
Paginate --> Return(["Return messages"])
```

**Diagram sources**
- [SingleChatSession.cs:65-91](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L65-L91)
- [GroupChatSession.cs:86-109](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L86-L109)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)

**Section sources**
- [SingleChatSession.cs:55-91](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L91)
- [GroupChatSession.cs:76-109](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L109)
- [BroadcastChannel.cs:108-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L145)
- [ITimeStorage.cs:27-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L77)

### Message Processing Workflows
- Ingestion: IMManager translates transport events into ChatMessage and routes to ChatSystem.
- Routing: ChatSystem selects appropriate session by ChannelId or participant pair.
- Storage: Session writes to ITimeStorage with timestamp.
- Presentation: ChatController retrieves messages and maps to Web ChatMessage ViewModel.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant CC as "ChatController"
participant CS as "ChatSystem"
participant SS as "SessionBase"
participant ITS as "ITimeStorage"
UI->>CC : "GET /api/chat/messages"
CC->>CS : "GetMessages(userId, beingId, limit)"
CS->>SS : "GetMessages(offset, limit)"
SS->>ITS : "Query(key, range)"
ITS-->>SS : "TimeEntry list"
SS-->>CS : "Sorted messages"
CS-->>CC : "Messages"
CC-->>UI : "JSON messages"
```

**Diagram sources**
- [ChatController.cs:58-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L58-L75)
- [ChatSystem.cs:62-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L62-L67)
- [SessionBase.cs:85-85](file://src/SiliconLife.Core/Chat/SessionBase.cs#L85-L85)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)

**Section sources**
- [IMManager.cs:51-59](file://src/SiliconLife.Core/IM/IMManager.cs#L51-L59)
- [ChatSystem.cs:38-67](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L67)
- [ChatController.cs:184-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L184-L200)

### Message Transformation and UI Rendering
- Internal ChatMessage carries rich metadata (thinking, tool-calls, tokens).
- Web ChatMessage ViewModel exposes a simplified structure for rendering, including IsUser, SenderName, Text, Thinking, ToolCalls, Time, and token fields.

Transformation steps:
- Map Role to UI semantics.
- Serialize ToolCallsJson into UI-friendly ToolCallInfo entries.
- Format timestamps for display.

**Section sources**
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)
- [ChatController.cs:294-312](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L294-L312)

### Message Filters and Read Receipts
- Pending messages are computed by checking ReadBy membership and sender identity.
- MarkMessageAsRead updates ReadBy atomically and re-persists the message.

Filtering strategies:
- Exclude own messages from pending lists.
- Support per-user read-state visibility.

**Section sources**
- [SessionBase.cs:89-93](file://src/SiliconLife.Core/Chat/SessionBase.cs#L89-L93)
- [SingleChatSession.cs:94-125](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L94-L125)
- [GroupChatSession.cs:112-143](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L112-L143)
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)

### Broadcasting and Metrics
- BroadcastChannel enables system-wide announcements with dynamic subscribers.
- ChatSystem aggregates message metrics across sessions for time windows.

**Section sources**
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatSystem.cs:280-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L280-L342)

## Dependency Analysis
- ChatMessage depends on MessageRole for AI context.
- Sessions depend on ITimeStorage for persistence.
- ChatSystem orchestrates sessions and provides cross-session operations.
- Web layer depends on ChatSystem and transforms messages for rendering.
- IMManager bridges external transports to internal ChatMessage.

```mermaid
graph LR
CM["ChatMessage"] --> AMR["MessageRole"]
CS["ChatSystem"] --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
SB --> BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
CC["ChatController"] --> CS
CC --> WCM["Web ChatMessage"]
IMM["IMManager"] --> CS
```

**Diagram sources**
- [ChatMessage.cs:73-73](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L73-L73)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatController.cs:25-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L200)
- [IMManager.cs:36-59](file://src/SiliconLife.Core/IM/IMManager.cs#L36-L59)

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [ChatController.cs:25-200](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L200)
- [IMManager.cs:36-59](file://src/SiliconLife.Core/IM/IMManager.cs#L36-L59)

## Performance Considerations
- Time-indexed queries: Use ITimeStorage.Query with yearly ranges to minimize scan costs.
- Pagination: Apply offset/limit early to reduce memory footprint.
- Sorting: Maintain sorted order during retrieval to avoid repeated sort operations.
- Read receipts: Keep ReadBy small; consider compaction if a participant has many unread messages.
- Broadcast: Subscription-based pending computation avoids scanning entire history.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty ChannelId: Rejected by IMManager to prevent routing ambiguity.
- Missing or invalid timestamps: Ensure proper initialization and validation before persistence.
- Read receipt inconsistencies: Verify atomic updates to ReadBy and re-persist.
- UI rendering anomalies: Confirm ToolCallsJson deserialization and sanitize user-provided content.

**Section sources**
- [IMManager.cs:55-59](file://src/SiliconLife.Core/IM/IMManager.cs#L55-L59)
- [ChatView.cs:1352-1358](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1352-L1358)

## Conclusion
The messaging system centers on a robust ChatMessage model enriched with AI and tool-call metadata, supported by time-indexed persistence and flexible session types. The ChatSystem coordinates routing, persistence, and retrieval, while the web layer provides a clean UI model. By enforcing validation, sanitization, and audit trails, and by leveraging time-based storage and read receipts, the system achieves scalability, security, and maintainability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating Custom Message Types
- Define a new value in MessageType.
- Update UI rendering to handle the new type.
- Add validation and sanitization rules for the new content format.

**Section sources**
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)

### Implementing Message Filters
- Filter by sender identity to exclude self-sent messages from pending lists.
- Filter by ReadBy membership to compute unread counts.
- Use timestamp ranges for time-based filtering.

**Section sources**
- [SessionBase.cs:89-93](file://src/SiliconLife.Core/Chat/SessionBase.cs#L89-L93)
- [SingleChatSession.cs:94-125](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L94-L125)
- [GroupChatSession.cs:112-143](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L112-L143)
- [BroadcastChannel.cs:131-145](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L145)

### Handling Message Attachments
- Use Image/File types for media; store references in Content.
- Enforce size/type policies at ingestion.
- Sanitize attachment metadata and content.

**Section sources**
- [ChatMessage.cs:19-29](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L19-L29)
- [ChatController.cs:319-330](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L330)

### Optimizing Message Storage
- Prefer yearly partitioning for ITimeStorage queries.
- Batch writes and reads to reduce IO overhead.
- Compress or archive old messages to control growth.

**Section sources**
- [SingleChatSession.cs:69-85](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L69-L85)
- [GroupChatSession.cs:89-107](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L89-L107)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)

### Message Security and Moderation
- Sanitize user input to prevent XSS.
- Integrate content moderation APIs for automated filtering.
- Maintain audit logs for read receipts and moderation actions.

**Section sources**
- [ChatView.cs:1352-1358](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1352-L1358)
- [ChatController.cs:319-330](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L330)

### Message Audit Trails
- Track message creation, read receipts, and broadcast delivery.
- Use ITimeStorage for long-term retention and trend analysis.

**Section sources**
- [SingleChatSession.cs:128-153](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L128-L153)
- [GroupChatSession.cs:146-171](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L146-L171)
- [BroadcastChannel.cs:148-170](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L148-L170)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)
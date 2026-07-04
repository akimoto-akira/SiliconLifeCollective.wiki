# Chat and Communication Controllers

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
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
This document explains the chat and communication controllers that power real-time messaging, conversation management, message streaming, file uploads, and mention parsing. It focuses on:
- ChatController for real-time messaging and SSE streaming
- ChatHistoryController for browsing and viewing conversations
- Message persistence via time-indexed storage
- File upload handling (JSON path reference and multipart/form-data)
- Mention parsing for group chats
- Examples of session management, message filtering, and real-time updates
- Performance considerations for high-frequency messaging and proper cleanup

## Project Structure
The chat feature spans Web controllers and core chat subsystems:
- Web layer: HTTP endpoints, SSE streaming, view rendering, request/response shaping
- Core layer: Session abstractions, message model, broadcast channels, mention parser, and central chat system

```mermaid
graph TB
subgraph "Web Layer"
CC["ChatController"]
CHC["ChatHistoryController"]
end
subgraph "Core Layer"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
MP["MentionParser"]
CM["ChatMessage"]
end
CC --> CS
CHC --> CS
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
CC --> MP
CC --> CM
CHC --> CM
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

## Core Components
- ChatController: Routes HTTP requests for chat UI, API endpoints, SSE streaming, sending messages, stopping AI thinking, and uploading files.
- ChatHistoryController: Provides list/detail views and APIs for single/group/broadcast history with tool call/result pairing.
- ChatSystem: Central manager for sessions, broadcasts, pending messages, metrics, and read-marking across all sessions.
- SessionBase and implementations: SingleChatSession, GroupChatSession, BroadcastChannel — each persists messages via ITimeStorage and supports unread tracking.
- MentionParser: Parses @mentions in content to identify targeted participants.
- ChatMessage: Rich message model including roles, tool calls/results, thinking, tokens, and file metadata.

Key responsibilities:
- Real-time updates via Server-Sent Events (SSE) through a router integration
- Persistent storage using time-indexed writes and latest queries
- Group mentions and broadcast semantics
- Tool call/result pairing for history display

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

## Architecture Overview
High-level flow from client to persistence and back:

```mermaid
sequenceDiagram
participant Client as "Client"
participant CC as "ChatController"
participant Router as "Router (SSE)"
participant CS as "ChatSystem"
participant Session as "SessionBase impl"
participant Storage as "ITimeStorage"
Client->>CC : POST /api/chat/send {channelId, content}
CC->>CS : AddMessage(ChatMessage)
CS->>Session : AddMessage(message)
Session->>Storage : Write(time-indexed key, message)
Note over CC,Client : Frontend opens SSE to /api/chat/stream?channelId=...
CC->>Router : HandleSSE(Context, userId, channelId)
Router-->>Client : event stream (messages, status)
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

## Detailed Component Analysis

### ChatController
Responsibilities:
- Route paths for chat UI and APIs (/chat, /api/chat/*)
- SSE streaming via Router integration
- Send text messages, stop AI thinking, upload files
- Build conversation lists and message payloads for the frontend

Key endpoints and behaviors:
- GET /chat: Renders chat UI with sessions, active being, and tool/activity maps
- GET /api/chat/stream?channelId={id}: Establishes SSE stream for real-time updates
- GET /api/chat/conversations: Returns recent conversations for the user
- GET /api/chat/messages?beingId={id}: Returns recent messages for a being
- GET /api/chat/history?sessionId={id}: Returns detailed messages with tool calls/results
- POST /api/chat/send: Adds a text message; parses mentions in group chats
- POST /api/chat/stop: Cancels an active AI stream via StreamCancellationManager
- POST /api/chat/upload: Supports JSON body referencing local file or multipart/form-data upload

Streaming pattern:
- The controller delegates SSE to Router.HandleSSE, passing Context, userId, and optional channelId.

File upload modes:
- JSON mode: Provide filePath and channelId; validates path safety, size, MIME type, then creates a file-typed message
- Multipart mode: Upload binary data; stores via storage factory and creates a file-typed message

Mentions:
- For group chats, @mentions are parsed into MentionedIds before adding the message

Stop thinking:
- Uses StreamCancellationManager to cancel ongoing AI processing for a channel

Error handling:
- Validates inputs, returns structured JSON responses, logs errors

Example usage patterns:
- Start a new conversation by posting to /api/chat/send with channelId and content
- Open SSE at /api/chat/stream?channelId=... to receive live updates
- Stop AI generation by posting to /api/chat/stop with channelId

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)

#### ChatController Flowchart: File Upload (Multipart)
```mermaid
flowchart TD
Start(["UploadFileFromMultipart"]) --> ParseQS["Parse channelId from query string"]
ParseQS --> QSValid{"channelId valid?"}
QSValid -- "No" --> ErrQS["Return error: invalid channelId"]
QSValid -- "Yes" --> ReadBody["Read multipart body"]
ReadBody --> Boundary["Extract boundary"]
Boundary --> BValid{"Boundary present?"}
BValid -- "No" --> ErrB["Return error: invalid multipart"]
BValid -- "Yes" --> ParseParts["Parse parts"]
ParseParts --> HasFile{"Has 'file' part?"}
HasFile -- "No" --> ErrF["Return error: no file uploaded"]
HasFile -- "Yes" --> SizeCheck{"Size <= 100MB?"}
SizeCheck -- "No" --> ErrSize["Return error: file too large"]
SizeCheck -- "Yes" --> Store["Store file via storage factory"]
Store --> CreateMsg["Create file ChatMessage with metadata"]
CreateMsg --> AddMsg["_chatSystem.AddMessage(fileMessage)"]
AddMsg --> Done(["Return success response"])
ErrQS --> End(["Exit"])
ErrB --> End
ErrF --> End
ErrSize --> End
Done --> End
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### ChatHistoryController
Responsibilities:
- Render list/detail pages for single, group, and broadcast histories
- Provide APIs to fetch conversations and messages
- Pair tool calls with their results for rich history display

Key endpoints and behaviors:
- GET /chat-history?beingId={id}: List page for a specific being
- GET /chat-history-detail?sessionId={id}&beingId={id}: Detail page for a session
- GET /group-chat-history-detail?sessionId={id}: Detail page for a group session
- GET /broadcast-history-detail?sessionId={id}: Detail page for a broadcast channel
- GET /api/chat-history/conversations?beingId={id}: Conversations list for a being
- GET /api/chat-history/messages?sessionId={id}: Messages with tool call/result pairing

Tool call/result pairing:
- Assistant messages may contain multiple tool calls; each tool result is a separate Tool message matched by ToolCallId
- Controller builds a map from tool call IDs to result indices and merges them into a unified list

Member names and tool display names:
- Resolves member names and tool display names for UI presentation

**Section sources**
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)

### ChatSystem and Sessions
Responsibilities:
- Manage single and group sessions, create/reuse deterministically identified sessions
- Load persisted group sessions on startup
- Provide pending message collection and read marking across sessions
- Support broadcast channels with subscription semantics

Session types:
- SingleChatSession: Deterministic ID based on participants; time-indexed persistence
- GroupChatSession: Fixed session ID; metadata persistence; add/remove members
- BroadcastChannel: Fixed channel ID; subscribers receive only post-subscription messages

Persistence:
- All sessions write messages to ITimeStorage with time keys and retrieve via QueryLatest or full scans for pending/read operations

Metrics and totals:
- GetMessageMetrics aggregates counts per minute across sessions
- GetTotalMessageCount sums message counts

Broadcast:
- GetOrCreateBroadcastChannel, Broadcast, GetPendingBroadcasts, MarkBroadcastAsRead

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

#### Class Diagram: Sessions and Chat System
```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+GetSessionByChannelId(channelId)
+CreateGroupSession(members, name, fixedSessionId)
+GetSessionsForUser(userId, beingIds)
+GetMessageMetrics(minutes)
+GetTotalMessageCount()
+GetOrCreateBroadcastChannel(channelId, name)
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId)
+MarkBroadcastAsRead(messageId, readerId)
}
class SessionBase {
<<abstract>>
+Id : Guid
+Type : SessionType
+Name : string
+Members : Guid[]
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Participant1 : Guid
+Participant2 : Guid
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId)
}
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

### Mention Parsing
Behavior:
- Extracts @mentions from content using a compiled regex
- Maps mention names to actual IDs among session members
- Supports global keywords (@all/@everyone) represented by Guid.Empty
- Logs parsed mentions for debugging

Usage:
- Called when sending a message in a group chat to populate MentionedIds

**Section sources**
- [MentionParser.cs](file://src/SiliconLife.Core/Chat/MentionParser.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### Message Model and Streaming Semantics
- ChatMessage includes fields for role, tool calls/results, thinking, tokens, image/audio references, and file metadata
- Streaming via SSE is handled by the controller delegating to Router.HandleSSE; clients subscribe per channel

**Section sources**
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

## Dependency Analysis
- ChatController depends on:
  - ServiceLocator for BeingManager, ChatSystem, SkinManager, StreamCancellationManager
  - Router for SSE handling
  - DiskExecutor for local file info retrieval
  - StorageFactory for storing uploaded files
  - MentionParser for group mentions
- ChatHistoryController depends on:
  - BeingManager, ChatSystem, SkinManager, Localization
- ChatSystem depends on:
  - ITimeStorage for persistence
  - SessionBase implementations for message lifecycle
- SessionBase implementations depend on:
  - ITimeStorage for writing/querying messages and metadata

```mermaid
graph LR
CC["ChatController"] --> SL["ServiceLocator"]
CC --> R["Router"]
CC --> CS["ChatSystem"]
CC --> MP["MentionParser"]
CC --> DE["DiskExecutor"]
CC --> SF["StorageFactory"]
CHC["ChatHistoryController"] --> SL
CHC --> CS
CS --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
SB --> BC["BroadcastChannel"]
SCS --> TS["ITimeStorage"]
GCS --> TS
BC --> TS
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)

## Performance Considerations
- High-frequency messaging:
  - Prefer querying latest N messages via QueryLatest to reduce IO overhead
  - Avoid scanning entire message history unless necessary (e.g., pending reads)
  - Use SSE for incremental updates instead of polling
- Persistence:
  - Time-indexed writes ensure efficient retrieval; keep limits reasonable
  - Batch mark-as-read operations where possible
- File uploads:
  - Enforce size limits (e.g., 100MB) and sanitize filenames
  - Validate MIME types and restrict allowed extensions
- Memory and concurrency:
  - Sessions use locks around critical sections; avoid long-running operations under locks
  - Reuse existing sessions rather than creating duplicates
- Cleanup:
  - Ensure SSE connections are closed on client disconnect
  - Cancel active AI streams via StreamCancellationManager when appropriate
  - Unsubscribe from broadcast channels when no longer needed

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid request parameters:
  - Missing or malformed channelId/beingId/sessionId leads to empty or error responses; validate GUIDs early
- Path traversal security:
  - Local file path uploads must be validated against forbidden directories; reject disallowed paths
- File too large:
  - Enforce size limits consistently for both JSON and multipart uploads
- SSE not receiving updates:
  - Confirm correct channelId parameter and that Router.HandleSSE is invoked
  - Check server logs for SSE initialization errors
- Stop thinking not working:
  - Verify StreamCancellationManager availability and that the channel has an active stream
- History tool call/result mismatch:
  - Ensure ToolCallId is consistent between assistant tool calls and tool results; fallback mapping uses message ID if JSON parsing fails

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)

## Conclusion
The chat and communication subsystem combines robust HTTP controllers with a flexible core chat system. ChatController handles real-time messaging, SSE streaming, file uploads, and mention parsing, while ChatHistoryController provides comprehensive history views with tool call/result pairing. ChatSystem orchestrates sessions and broadcasts, leveraging time-indexed storage for reliable persistence. Following the performance and troubleshooting recommendations will help maintain responsiveness and reliability under load.
# Chat Controllers

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs)
- [ChatViewModel.cs](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs)
- [ChatHistoryViewModel.cs](file://src/SiliconLife.Default/Web/Models/ChatHistoryViewModel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [FileMetadata.cs](file://src/SiliconLife.Core/Chat/FileMetadata.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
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
This document explains the chat-related controllers and supporting infrastructure that power real-time messaging in the application. It covers:
- ChatController for active chat sessions, message posting, conversation management, and file uploads
- ChatHistoryController for retrieving message archives, conversation history, and rendering historical views
- Chat view models and views for UI composition
- WebSocket/SSE integration for real-time updates
- Message persistence patterns and storage
- Examples of session management, message formatting, user presence indicators, and file attachment handling
- Security considerations, moderation controls, and privacy settings
- Performance optimization strategies for large histories and real-time synchronization

## Project Structure
The chat system spans three layers:
- Web controllers and views: request routing, rendering, and SSE integration
- Core chat system: sessions, messages, and persistence
- Infrastructure: SSE handler, router, and providers

```mermaid
graph TB
subgraph "Web Layer"
CC["ChatController"]
CHC["ChatHistoryController"]
CV["ChatView"]
CM["ChatMessage (Web Model)"]
SVM["ChatViewModel"]
SHVM["ChatHistoryViewModel"]
CTRL["Controller (base)"]
ROUTER["Router"]
SSE["SSEHandler"]
WUI["WebUIProvider"]
end
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
CM2["ChatMessage (Core)"]
FM["FileMetadata"]
end
CC --> CS
CHC --> CS
CC --> WUI
CHC --> WUI
WUI --> SSE
ROUTER --> CC
ROUTER --> CHC
ROUTER --> SSE
CS --> SCS
CS --> GCS
SCS --> CM2
GCS --> CM2
CM2 --> FM
CV --> SVM
CV --> CM
CHC --> SHVM
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatHistoryController.cs:37-54](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L37-L54)
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)
- [ChatViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L39)
- [ChatHistoryViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/ChatHistoryViewModel.cs#L16-L33)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:45-384](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L384)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatHistoryController.cs:37-54](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L37-L54)
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

## Core Components
- ChatController: Serves the chat page, handles SSE, lists conversations, fetches messages, posts messages, stops AI thinking, and uploads files.
- ChatHistoryController: Renders chat history lists and details, and returns historical messages with tool-call/result pairing.
- ChatSystem: Central coordinator for sessions, message routing, persistence, and broadcast channels.
- Sessions: SingleChatSession and GroupChatSession implement time-indexed persistence and pending-read tracking.
- SSEHandler and WebUIProvider: Real-time event delivery to clients and streaming buffer management.
- Router: Routes requests to controllers and exposes SSE handling.

**Section sources**
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [ChatHistoryController.cs:21-54](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L21-L54)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:45-384](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L384)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

## Architecture Overview
The chat architecture integrates HTTP APIs with real-time SSE for live updates. Controllers orchestrate UI rendering and API responses, while the core chat system persists messages and coordinates sessions. SSE pushes updates to connected clients.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant Provider as "WebUIProvider"
participant SSE as "SSEHandler"
participant ChatSys as "ChatSystem"
Client->>Router : GET /chat
Router->>ChatCtrl : Dispatch
ChatCtrl->>ChatCtrl : Index()
ChatCtrl-->>Client : HTML (ChatView)
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSE(...)
SSE-->>Client : text/event-stream
Client->>ChatCtrl : POST /api/chat/send
ChatCtrl->>Provider : HandleChatMessage(...)
Provider->>ChatSys : AddMessage(...)
Provider->>SSE : SendToChannelAsync("message", ...)
SSE-->>Client : event=message
Client->>ChatCtrl : POST /api/chat/stop
ChatCtrl->>Provider : SendStreamStoppedAsync(...)
Provider->>SSE : SendToChannelAsync("stopped", ...)
SSE-->>Client : event=stopped
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [WebUIProvider.cs:321-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L321-L333)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)

## Detailed Component Analysis

### ChatController
Responsibilities:
- Serve the chat SPA (index)
- Provide SSE endpoint for real-time updates
- List conversations and fetch recent messages
- Retrieve full history for a session
- Post messages and stop AI thinking
- Upload files (local path or multipart) with security checks

Key behaviors:
- Index builds a session list, prioritizing curator sessions, and renders ChatView with ChatViewModel
- SSE delegates to Router and SSEHandler to maintain persistent connections
- Conversation listing aggregates single/group chats with display names
- Message retrieval returns compact JSON for UI consumption
- History retrieval returns structured messages with tool-call/result pairing
- StopThinking uses StreamCancellationManager and notifies via SSE
- File upload supports two modes: JSON with local path and multipart/form-data; validates size and path safety

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path"}
Path --> |"/chat"| Index["Index()"]
Path --> |"/api/chat/stream"| SSE["HandleSSE()"]
Path --> |"/api/chat/conversations"| Conv["GetConversations()"]
Path --> |"/api/chat/messages"| Msgs["GetMessages()"]
Path --> |"/api/chat/history"| Hist["GetHistory()"]
Path --> |"/api/chat/send"| Send["SendMessage()"]
Path --> |"/api/chat/stop"| Stop["StopThinking()"]
Path --> |"/api/chat/upload"| Upload["UploadFile()"]
Path --> |Other| NotFound["404"]
Index --> RenderIndex["Render ChatView with ChatViewModel"]
SSE --> RouterSSE["Router.HandleSSE(...)"]
RouterSSE --> SSEH["SSEHandler.HandleSSERequest(...)"]
Conv --> JSONConv["RenderJson(conversations)"]
Msgs --> JSONMsgs["RenderJson(messages)"]
Hist --> JSONHist["RenderJson({messages})"]
Send --> JSONSend["RenderJson({success})"]
Stop --> JSONStop["RenderJson({success})"]
Upload --> JSONUp["RenderJson({success,...})"]
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:87-186](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L87-L186)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:210-270](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L270)
- [ChatController.cs:272-294](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L294)
- [ChatController.cs:296-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L296-L343)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:87-186](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L87-L186)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:210-270](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L270)
- [ChatController.cs:272-294](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L294)
- [ChatController.cs:296-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L296-L343)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

### ChatHistoryController
Responsibilities:
- Render chat history list and detail pages
- Provide API endpoints for conversations and messages
- Pair tool calls with their results when building message history

Highlights:
- Index requires a valid beingId and renders ChatHistoryListView with ChatHistoryListViewModel
- Detail requires sessionId and beingId; prepares tool display names for localization
- GetConversations enumerates sessions for a being and computes last messages and counts
- GetMessages retrieves all messages for a session and pairs Tool messages with Tool results by ToolCallId

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant HistCtrl as "ChatHistoryController"
participant ChatSys as "ChatSystem"
participant Beings as "SiliconBeingManager"
Client->>Router : GET /chat-history?beingId=...
Router->>HistCtrl : Dispatch
HistCtrl->>Beings : GetBeing(beingId)
HistCtrl-->>Client : HTML (ChatHistoryListView)
Client->>Router : GET /chat-history-detail?sessionId=...&beingId=...
Router->>HistCtrl : Dispatch
HistCtrl->>ChatSys : GetSession(sessionId)
HistCtrl-->>Client : HTML (ChatHistoryDetailView)
Client->>Router : GET /api/chat-history/conversations?beingId=...
Router->>HistCtrl : Dispatch
HistCtrl->>ChatSys : GetSessionsForUser(beingId, [userId])
HistCtrl-->>Client : JSON conversations
Client->>Router : GET /api/chat-history/messages?sessionId=...
Router->>HistCtrl : Dispatch
HistCtrl->>ChatSys : GetSession(sessionId)
HistCtrl->>HistCtrl : Pair toolCalls with toolResults
HistCtrl-->>Client : JSON messages
```

**Diagram sources**
- [ChatHistoryController.cs:37-54](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L37-L54)
- [ChatHistoryController.cs:56-85](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L56-L85)
- [ChatHistoryController.cs:133-183](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L133-L183)
- [ChatHistoryController.cs:87-131](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L87-L131)
- [ChatHistoryController.cs:185-317](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L185-L317)

**Section sources**
- [ChatHistoryController.cs:37-54](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L37-L54)
- [ChatHistoryController.cs:56-85](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L56-L85)
- [ChatHistoryController.cs:87-131](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L87-L131)
- [ChatHistoryController.cs:133-183](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L133-L183)
- [ChatHistoryController.cs:185-317](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L185-L317)

### Chat View Models and Views
- ChatViewModel: Holds sessions, messages, user ID, current being/session identifiers, and a tool display name map for localization.
- ChatHistoryListViewModel and ChatHistoryDetailViewModel: Provide context for history views.
- ChatMessage (Web Model): Represents a UI message with IsUser flag, sender name, text, thinking, tool calls, timestamps, and token counts.
- ChatView: Renders the chat layout, message bubbles, collapsible thinking/tool sections, and UI controls for sending, stopping, and uploading files.

```mermaid
classDiagram
class ChatViewModel {
+ChatSessionItem[] Sessions
+ChatMessage[] Messages
+Guid UserId
+Guid~CurrentBeingId
+string CurrentBeingName
+Dictionary~string,string~ ToolDisplayNames
}
class ChatHistoryListViewModel {
+Guid BeingId
+string BeingName
}
class ChatHistoryDetailViewModel {
+Guid SessionId
+Guid BeingId
+Dictionary~string,string~ ToolDisplayNames
}
class ChatMessage {
+bool IsUser
+string? SenderName
+string? Text
+string? Thinking
+IEnumerable~ToolCallInfo~? ToolCalls
+string? Time
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
}
class ToolCallInfo {
+string Name
+string? Target
+bool Success
}
ChatViewModel --> ChatSessionItem
ChatViewModel --> ChatMessage
ChatMessage --> ToolCallInfo
```

**Diagram sources**
- [ChatViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L39)
- [ChatHistoryViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/ChatHistoryViewModel.cs#L16-L33)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)

**Section sources**
- [ChatViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L39)
- [ChatHistoryViewModel.cs:16-33](file://src/SiliconLife.Default/Web/Models/ChatHistoryViewModel.cs#L16-L33)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)

### WebSocket/SSE Integration
- Router exposes SSE via HandleSSE and delegates to SSEHandler.
- SSEHandler maintains a list of connected clients, sends heartbeat events, and pushes events to users/channels.
- WebUIProvider bridges ChatController and SSEHandler, emitting message, streaming, tool, file, queue_status, and permission events.
- ChatController’s SSE endpoint passes through to Router, which forwards to SSEHandler.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Provider as "WebUIProvider"
participant Ctrl as "ChatController"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSERequest(userId, channelId)
SSE-->>Client : Establish SSE connection
Provider->>SSE : SendToChannelAsync("message", payload)
SSE-->>Client : event=message
Provider->>SSE : SendToChannelAsync("streaming", payload)
SSE-->>Client : event=streaming
Provider->>SSE : SendToChannelAsync("file", payload)
SSE-->>Client : event=file
Provider->>SSE : SendToChannelAsync("queue_status", payload)
SSE-->>Client : event=queue_status
Ctrl->>Provider : SendStreamStoppedAsync(channelId)
Provider->>SSE : SendToChannelAsync("stopped", payload)
SSE-->>Client : event=stopped
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)
- [WebUIProvider.cs:369-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L369-L382)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

**Section sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebUIProvider.cs:45-384](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L384)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

### Message Persistence Patterns
- ChatSystem orchestrates sessions and persistence via ITimeStorage.
- SingleChatSession and GroupChatSession write messages to time-indexed storage keyed by session ID.
- Sessions support GetMessages with limits, GetPendingMessages, and mark-as-read semantics.
- Deterministic session IDs are computed from member GUIDs.

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(ChatMessage)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+GetSessionByChannelId(channelId)
+CreateGroupSession(members, name)
+GetSession(sessionId)
+GetGroupSession(groupId)
+GetPendingMessages(beingId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetSessionsForUser(userId, beingIds)
+GetMessageMetrics(minutes)
+GetTotalMessageCount()
+GetOrCreateBroadcastChannel(channelId, name)
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId)
}
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(ChatMessage)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(ChatMessage)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
+AddMessage(ChatMessage)
+GetMessages(limit)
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
+string? ToolCallId
+string? ToolCallsJson
+string? Thinking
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
ChatSystem --> SessionBase
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SingleChatSession --> ChatMessage
GroupChatSession --> ChatMessage
ChatMessage --> FileMetadata
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:55-94](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L94)
- [GroupChatSession.cs:76-112](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L112)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)

### Examples and Features

- Chat session management
  - Creating single/group sessions deterministically by member GUIDs
  - Listing sessions for a user and prioritizing specific sessions
  - Switching channels and loading history per channel

- Message formatting
  - User vs silicon being alignment
  - Collapsible thinking and tool-call sections
  - Token usage display for AI-generated messages
  - Tool-call result pairing and aggregation

- User presence and queue indicators
  - Queue status events delivered via SSE
  - Presence-like indicators via unread counters and pending messages

- File attachment handling
  - Local path mode with security checks (path traversal prevention)
  - Multipart upload with size limits and temporary storage
  - File metadata propagation and SSE file events

- Real-time updates
  - Streaming chunks accumulation and finalization
  - Stop thinking signaling via SSE “stopped” event

**Section sources**
- [ChatController.cs:87-186](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L87-L186)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatView.cs:158-231](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L158-L231)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:317-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L317-L333)
- [WebUIProvider.cs:339-361](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L339-L361)
- [WebUIProvider.cs:369-382](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L369-L382)

### Security Considerations
- File upload security
  - Path traversal prevention for local path mode
  - Size limits and MIME type resolution
  - Temporary storage for multipart uploads
- Access control
  - SSE client filtering by userId and channelId
  - Route-based access and initialization gating
- Moderation and privacy
  - Pending messages and read receipts per participant
  - Broadcast channels for system notifications
  - Permission prompts via SSE with timeout handling

**Section sources**
- [ChatController.cs:560-578](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L560-L578)
- [ChatController.cs:618-718](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L618-L718)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)
- [ChatSystem.cs:182-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L182-L206)

## Dependency Analysis
- Controllers depend on ServiceLocator for ChatSystem, SiliconBeingManager, SkinManager, and Router/SSEHandler
- WebUIProvider depends on Router and SSEHandler to emit events
- ChatSystem depends on ITimeStorage for persistence and maintains in-memory sessions
- Views depend on models for rendering and localization

```mermaid
graph LR
ChatController --> ChatSystem
ChatController --> WebUIProvider
ChatHistoryController --> ChatSystem
WebUIProvider --> SSEHandler
Router --> SSEHandler
ChatSystem --> SingleChatSession
ChatSystem --> GroupChatSession
SingleChatSession --> ChatMessage
GroupChatSession --> ChatMessage
ChatMessage --> FileMetadata
ChatView --> ChatViewModel
ChatView --> ChatMessage
```

**Diagram sources**
- [ChatController.cs:28-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L28-L42)
- [ChatHistoryController.cs:23-35](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L23-L35)
- [WebUIProvider.cs:70-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L70-L78)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessage.cs:31-147](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L147)
- [FileMetadata.cs:21-54](file://src/SiliconLife.Core/Chat/FileMetadata.cs#L21-L54)
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)
- [ChatViewModel.cs:16-39](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L39)
- [ChatMessage.cs:31-60](file://src/SiliconLife.Default/Web/Models/ChatMessage.cs#L31-L60)

**Section sources**
- [ChatController.cs:28-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L28-L42)
- [ChatHistoryController.cs:23-35](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L23-L35)
- [WebUIProvider.cs:70-78](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L70-L78)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

## Performance Considerations
- Pagination and limits
  - Use GetMessages(limit) and GetMessages(50/500) to cap payload sizes
  - Prefer recent messages for initial loads and lazy-load older ones
- Time-indexed storage
  - Sessions query recent years first; tune limits to reduce scan depth
- Streaming buffers
  - Accumulate streaming content per channel to minimize SSE overhead
- Concurrency
  - Locks around session writes and reads; keep message processing lightweight
- SSE scalability
  - Heartbeat and client cleanup; avoid excessive concurrent clients
- File uploads
  - Enforce size limits and sanitize paths; avoid blocking I/O on main thread

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- SSE connection problems
  - Verify Router.HandleSSE and SSEHandler.HandleSSERequest are invoked
  - Check heartbeat and client removal logs
- Message delivery gaps
  - Confirm SendToChannelAsync is called with correct channelId
  - Validate session existence via GetSessionByChannelId
- Stop thinking not working
  - Ensure StreamCancellationManager is available and CancelStream returns true
  - Confirm SendStreamStoppedAsync is invoked and “stopped” event is received
- File upload failures
  - Validate path traversal checks and size limits
  - Inspect multipart parsing and temporary file creation
- History mismatch
  - Confirm tool-call/result pairing logic and ToolCallId matching

**Section sources**
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:321-333](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L321-L333)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatHistoryController.cs:205-317](file://src/SiliconLife.Default/Web/Controllers/ChatHistoryController.cs#L205-L317)

## Conclusion
The chat system combines HTTP APIs with real-time SSE to deliver responsive, persistent messaging. Controllers manage UI rendering and API endpoints, while the core chat system ensures reliable message persistence and session coordination. SSE enables live updates, streaming, and file notifications. Robust security measures protect uploads and access, and performance strategies keep large histories manageable.
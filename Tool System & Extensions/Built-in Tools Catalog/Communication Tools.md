# Communication Tools

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [WebUIProvider.cs](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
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
10. [Appendices](#appendices)

## Introduction
This document describes the Communication Tools subsystem that enables silicon beings to communicate with each other and with users. It focuses on the ChatTool that powers inter-being messaging, the chat session management model, message formatting and roles, broadcast capabilities, and group communication features. It also documents parameter schemas for chat actions, message threading, participant management, and real-time communication patterns. Practical examples illustrate automation and integration with the broader chat system architecture.

## Project Structure
The communication stack spans several layers:
- Core chat abstractions and persistence
- Real-time IM integration and providers
- Tooling for silicon beings to invoke chat actions
- Web controller and SSE for user-facing chat

```mermaid
graph TB
subgraph "Core"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
TS["ITimeStorage"]
end
subgraph "Real-Time"
IM["IMManager"]
WUI["WebUIProvider (SSE)"]
end
subgraph "Automation"
TM["ToolManager"]
CT["ChatTool (ITool)"]
IT["ITool"]
end
subgraph "Web"
CC["ChatController"]
end
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
SCS --> TS
GCS --> TS
BC --> TS
CS --> IM
IM --> WUI
TM --> CT
CT --> CS
CT --> IM
CC --> CS
CC --> IM
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [IMManager.cs:21-131](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L131)
- [WebUIProvider.cs:45-317](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L317)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [IMManager.cs:21-131](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L131)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

## Core Components
- ChatSystem: central coordinator for sessions, broadcasts, and message routing/persistence.
- SessionBase and concrete sessions: manage single chats, group chats, and broadcast channels with deterministic IDs and time-indexed persistence.
- ChatMessage: structured message with roles, tool metadata, and read receipts.
- IMManager and WebUIProvider: bridge internal chat to real-time SSE delivery and permission prompts.
- ChatTool: silicon-being tool to send messages to other beings/users via ChatSystem.
- ToolManager: discovers and executes tools (including ChatTool) for silicon beings.
- ITimeStorage: time-indexed persistence used by sessions and broadcast channels.
- ChatController: web endpoints for SSE, history, and sending messages.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [IMManager.cs:21-131](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L131)
- [WebUIProvider.cs:45-317](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L317)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

## Architecture Overview
The system separates concerns across layers:
- Data and session management live in the core Chat layer.
- Real-time delivery is handled by IMManager and WebUIProvider using SSE.
- Automation is exposed via ITool and ToolManager, with ChatTool enabling inter-being messaging.
- The web layer exposes SSE endpoints and chat history APIs.

```mermaid
sequenceDiagram
participant User as "User"
participant Web as "ChatController"
participant Provider as "WebUIProvider"
participant IM as "IMManager"
participant Sys as "ChatSystem"
participant Store as "ITimeStorage"
User->>Web : "POST /api/chat/send {ChannelId, Content}"
Web->>Provider : "HandleChatMessage(userId, channelId, content)"
Provider-->>Sys : "MessageReceived event"
Sys->>Sys : "AddMessage(sender, channelId, content)"
Sys->>Store : "Write(timestamped message)"
Sys-->>IM : "Outbound message routing"
IM->>Provider : "SendMessageAsync(...)"
Provider-->>User : "SSE message event"
```

**Diagram sources**
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)
- [IMManager.cs:67-75](file://src/SiliconLife.Core/IM/IMManager.cs#L67-L75)
- [ChatSystem.cs:34-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L34-L56)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)

## Detailed Component Analysis

### ChatSystem: Central Coordinator
Responsibilities:
- Manage single and group sessions, and broadcast channels.
- Persist and retrieve messages via ITimeStorage.
- Aggregate pending messages and mark read across sessions.
- Provide metrics and total counts.

Key behaviors:
- Deterministic session IDs via SessionBase.ComputeDeterministicId.
- Broadcast channels with fixed IDs and dynamic subscriptions.
- Pending message collection across sessions for a given being.

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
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
class SessionBase
class SingleChatSession
class GroupChatSession
class BroadcastChannel
class ChatMessage
class ITimeStorage
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
SingleChatSession --> ITimeStorage : "persists"
GroupChatSession --> ITimeStorage : "persists"
BroadcastChannel --> ITimeStorage : "persists"
ChatSystem --> ChatMessage : "routes"
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### Sessions: Single, Group, and Broadcast
- SingleChatSession: two-participant deterministic session with time-indexed storage.
- GroupChatSession: multi-member session with add/remove member operations.
- BroadcastChannel: fixed-ID channel with dynamic subscriptions and per-subscriber pending windows.

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(offset, limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
-ComputeDeterministicId(members) Guid
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId) DateTime?
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

**Section sources**
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)

### ChatMessage: Data Model and Roles
- Fields include identifiers, content, timestamps, type, read receipts, role, tool metadata, and token usage.
- Role supports system, user, assistant, and tool contexts for AI conversation continuity.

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
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
}
class MessageRole {
<<enum>>
System
User
Assistant
Tool
}
ChatMessage --> MessageRole : "uses"
```

**Diagram sources**
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

### Real-Time Communication: IMManager and WebUIProvider
- IMManager bridges incoming/outgoing messages and supports streaming chunks and tool updates.
- WebUIProvider implements SSE-based real-time delivery, maintains streaming buffers, and handles permission prompts.

```mermaid
sequenceDiagram
participant BE as "Silicon Being"
participant Tool as "ChatTool"
participant Sys as "ChatSystem"
participant IM as "IMManager"
participant Prov as "WebUIProvider"
participant FE as "Browser (SSE)"
BE->>Tool : "Execute(parameters)"
Tool->>Sys : "GetOrCreateSession(caller, target)"
Tool->>Sys : "AddMessage(ChatMessage)"
Tool->>IM : "SendMessageAsync(...)"
IM->>Prov : "SendMessageAsync(...)"
Prov-->>FE : "SSE message event"
```

**Diagram sources**
- [ChatTool.cs:61-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L61-L114)
- [ChatSystem.cs:73-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L98)
- [IMManager.cs:67-75](file://src/SiliconLife.Core/IM/IMManager.cs#L67-L75)
- [WebUIProvider.cs:169-187](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L169-L187)

**Section sources**
- [IMManager.cs:21-131](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L131)
- [WebUIProvider.cs:45-317](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L317)

### ChatTool: Parameter Schema and Execution
- Name: "chat"
- Description: "Send a message to another silicon being or to the user."
- Parameter schema:
  - target_id: string (GUID)
  - message: string
- Execution:
  - Validates parameters and GUID.
  - Retrieves/creates session via ChatSystem.
  - Persists message as ChatMessage with role Assistant.
  - Pushes via IMManager for real-time delivery.

```mermaid
flowchart TD
Start(["Execute(callerId, params)"]) --> CheckSys["Resolve ChatSystem"]
CheckSys --> |Null| FailSys["Return failure: ChatSystem not configured"]
CheckSys --> |OK| Parse["Parse target_id and message"]
Parse --> Valid{"Both present and valid?"}
Valid --> |No| FailParams["Return failure: missing/invalid parameters"]
Valid --> |Yes| Session["GetOrCreateSession(caller, target)"]
Session --> BuildMsg["Create ChatMessage(role=Assistant)"]
BuildMsg --> Persist["ChatSystem.AddMessage(message)"]
Persist --> Push["IMManager.SendMessageAsync(...)"]
Push --> Done(["Return success"])
```

**Diagram sources**
- [ChatTool.cs:61-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L61-L114)
- [ChatSystem.cs:73-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L98)
- [IMManager.cs:67-75](file://src/SiliconLife.Core/IM/IMManager.cs#L67-L75)

**Section sources**
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)

### Web Integration: ChatController and SSE
- SSE endpoint: /api/chat/stream accepts optional channelId query param.
- Conversation listing: /api/chat/conversations returns session summaries.
- Message retrieval: /api/chat/history lists messages for a session.
- Sending messages: /api/chat/send posts to WebUIProvider.

```mermaid
sequenceDiagram
participant FE as "Browser"
participant CC as "ChatController"
participant IM as "IMManager"
participant Prov as "WebUIProvider"
FE->>CC : "GET /api/chat/stream?channelId=..."
CC->>IM : "Router.HandleSSE(...)"
IM-->>FE : "SSE events"
FE->>CC : "POST /api/chat/send {ChannelId, Content}"
CC->>Prov : "HandleChatMessage(...)"
Prov-->>IM : "MessageReceived"
```

**Diagram sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)
- [WebUIProvider.cs:129-141](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L129-L141)

**Section sources**
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

## Dependency Analysis
- ChatSystem depends on ITimeStorage for persistence and manages all session types.
- Sessions depend on ITimeStorage and encapsulate read receipts and pending logic.
- IMManager depends on IIMProvider (WebUIProvider) for real-time delivery.
- ChatTool depends on ServiceLocator to access ChatSystem and IMManager.
- ToolManager discovers and executes tools (including ChatTool) for silicon beings.

```mermaid
graph LR
CS["ChatSystem"] --> TS["ITimeStorage"]
CS --> IM["IMManager"]
IM --> WUI["WebUIProvider"]
TM["ToolManager"] --> CT["ChatTool"]
CT --> CS
CT --> IM
CC["ChatController"] --> CS
CC --> IM
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [IMManager.cs:21-131](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L131)
- [WebUIProvider.cs:45-317](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L45-L317)
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

**Section sources**
- [ToolManager.cs:23-243](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L243)
- [ChatTool.cs:23-116](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L116)

## Performance Considerations
- Time-indexed storage: ITimeStorage queries are scoped by year and sorted ascending, minimizing scan costs.
- Pending message computation: Sessions iterate yearly ranges and short-circuit when pending messages are found.
- Streaming buffers: WebUIProvider aggregates incremental chunks per channel to reduce SSE overhead.
- Deterministic session IDs: Avoid collisions and enable fast lookups for single chats.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- ChatSystem not configured: ChatTool returns a failure when ChatSystem is unavailable.
- Missing or invalid parameters: ChatTool validates target_id and message presence and GUID format.
- Broadcast channel not found: ChatSystem logs a warning when broadcasting to unknown channels.
- Empty ChannelId rejected: IMManager rejects messages with empty channel IDs.
- SSE connectivity: ChatController delegates SSE handling to Router; ensure Router is available.

**Section sources**
- [ChatTool.cs:61-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L61-L114)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [IMManager.cs:51-63](file://src/SiliconLife.Core/IM/IMManager.cs#L51-L63)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)

## Conclusion
The Communication Tools subsystem provides a robust foundation for inter-being messaging, group collaboration, and system-wide broadcasts. It integrates tightly with real-time delivery via SSE, supports automation through tools, and maintains historical context via time-indexed persistence. The documented schemas and flows enable developers to build automated responses, integrate with the broader architecture, and extend functionality safely.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Parameter Schemas for Chat Actions
- ChatTool
  - Name: "chat"
  - Parameters:
    - target_id: string (GUID)
    - message: string
  - Required: target_id, message

**Section sources**
- [ChatTool.cs:39-59](file://src/SiliconLife.Default/Tools/ChatTool.cs#L39-L59)
- [ITool.cs:40-43](file://src/SiliconLife.Core/Tools/ITool.cs#L40-L43)

### Message Threading and Read Receipts
- Message threading is implicit via ChannelId and timestamp ordering.
- Read receipts tracked per message via ReadBy list; pending messages exclude those already read by the participant.

**Section sources**
- [ChatMessage.cs:64-67](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L64-L67)
- [SingleChatSession.cs:94-125](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L94-L125)
- [GroupChatSession.cs:112-143](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L112-L143)
- [BroadcastChannel.cs:131-144](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L144)

### Participant Management
- Single chat: Participants are fixed to two GUIDs; session ID is deterministic.
- Group chat: Members can be added/removed dynamically.
- Broadcast: Subscriptions tracked per being; pending messages filtered by subscription time.

**Section sources**
- [SessionBase.cs:65-71](file://src/SiliconLife.Core/Chat/SessionBase.cs#L65-L71)
- [SingleChatSession.cs:32-49](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L32-L49)
- [GroupChatSession.cs:53-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L53-L73)
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)

### Real-Time Communication Patterns
- SSE streaming for continuous updates and tool execution notifications.
- Streaming buffers aggregate incremental content until finalization.
- Permission prompts delivered via SSE with timeout handling.

**Section sources**
- [WebUIProvider.cs:189-247](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L189-L247)
- [WebUIProvider.cs:249-282](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L249-L282)
- [IMManager.cs:84-109](file://src/SiliconLife.Core/IM/IMManager.cs#L84-L109)

### Examples: Chat Automation and Integration
- Automated responses: A silicon being’s ToolManager can expose ChatTool to send contextual replies after processing tasks.
- Broadcast announcements: Use ChatSystem.GetOrCreateBroadcastChannel and ChatSystem.Broadcast to notify all subscribers.
- Group coordination: Create group sessions with multiple members and manage membership dynamically.

**Section sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ChatSystem.cs:286-342](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L286-L342)
- [GroupChatSession.cs:41-48](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L41-L48)
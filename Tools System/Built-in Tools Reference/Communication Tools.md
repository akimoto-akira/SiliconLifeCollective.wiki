# Communication Tools

<cite>
**Referenced Files in This Document**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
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
This document describes the communication tools that enable inter-beings messaging and scheduling within the silicon beings ecosystem. It focuses on:
- ChatTool for sending messages, acknowledging pending messages, and managing single and group chat sessions
- CalendarTool for time-based operations across multiple calendar systems
- Real-time delivery via IMManager and IM providers
- Message persistence and session management through ChatSystem, sessions, and time-indexed storage
- Integration points with the broader communication infrastructure

## Project Structure
The communication stack spans three layers:
- Tools layer: ChatTool and CalendarTool expose standardized tool interfaces for callers to invoke
- Core chat and IM layer: ChatSystem orchestrates sessions, persistence, and broadcast; IMManager bridges external IM providers to internal chat and streams
- Persistence layer: ITimeStorage stores messages and metadata with time indexing

```mermaid
graph TB
subgraph "Tools Layer"
CT["ChatTool"]
CalT["CalendarTool"]
end
subgraph "Core Chat and IM"
CS["ChatSystem"]
SC["SingleChatSession"]
GC["GroupChatSession"]
BC["BroadcastChannel"]
IM["IMManager"]
Q["ChatMessageQueue"]
end
subgraph "Persistence"
TS["ITimeStorage"]
end
subgraph "External IM Provider"
IIP["IIMProvider"]
end
CT --> CS
CalT --> CS
CS --> SC
CS --> GC
CS --> BC
CS --> TS
IM --> IIP
IM --> CS
IM --> Q
CS --> IM
```

**Diagram sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [SingleChatSession.cs:19-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L150)
- [GroupChatSession.cs:21-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L202)
- [BroadcastChannel.cs:22-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L206)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)
- [IIMProvider.cs:16-217](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L217)

**Section sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

## Core Components
- ChatTool: Validates parameters, routes to ChatSystem, persists messages, and pushes real-time updates via IMManager
- CalendarTool: Exposes actions to query current time, format dates, compute differences, add days, list calendars, and convert between calendar systems
- ChatSystem: Central coordinator for single and group sessions, persistence, pending messages, and broadcast channels
- Sessions: SingleChatSession and GroupChatSession implement time-indexed persistence and pending/read tracking
- IMManager: Bridges incoming/outgoing messages to/from IIMProvider, manages per-channel queues, and notifies queue status
- ITimeStorage: Time-indexed storage abstraction for message retrieval and persistence
- BroadcastChannel: System-wide channel with dynamic subscriptions and post-subscription pending messages
- ChatMessageQueue: Serializes AI processing per channel to avoid concurrency conflicts

**Section sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [SingleChatSession.cs:19-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L150)
- [GroupChatSession.cs:21-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L202)
- [BroadcastChannel.cs:22-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L206)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

## Architecture Overview
The communication architecture integrates tools, chat orchestration, sessions, persistence, and real-time delivery:

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant Tool as "ChatTool"
participant Sys as "ChatSystem"
participant Sess as "SessionBase"
participant Store as "ITimeStorage"
participant IM as "IMManager"
participant Prov as "IIMProvider"
Caller->>Tool : Execute(action, chat_type, target_id, message)
Tool->>Sys : GetOrCreateSession / GetSession
Tool->>Sys : AddMessage(ChatMessage)
Sys->>Sess : AddMessage(message)
Sess->>Store : Write(timestamped entry)
Tool->>IM : SendMessageAsync(senderId, channelId, content, senderName)
IM->>Prov : SendMessageAsync(...)
Prov-->>IM : Delivery acknowledged
IM-->>Caller : Real-time SSE/updates
```

**Diagram sources**
- [ChatTool.cs:77-180](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L180)
- [ChatSystem.cs:41-59](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L41-L59)
- [SingleChatSession.cs:59-67](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L67)
- [GroupChatSession.cs:94-102](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L94-L102)
- [IMManager.cs:128-132](file://src/SiliconLife.Core/IM/IMManager.cs#L128-L132)
- [IIMProvider.cs:22-24](file://src/SiliconLife.Core/IM/IIMProvider.cs#L22-L24)

## Detailed Component Analysis

### ChatTool
- Purpose: Inter-beings messaging tool with actions for sending and acknowledging messages
- Actions:
  - send: Validates presence of message; resolves session by chat_type; persists via ChatSystem; pushes real-time update via IMManager
  - mark_read: Resolves session; finds pending messages from target; marks as read; logs acknowledgment
- Parameters:
  - action: "send" | "mark_read"
  - chat_type: "single" | "group"
  - target_id: GUID of recipient or group session
  - message: required for send; optional for mark_read
- Validation and error handling:
  - Missing or invalid parameters return ToolResult.Failed
  - Unknown actions return ToolResult.Failed
  - Group session existence checked before sending or marking

```mermaid
flowchart TD
Start(["Execute(callerId, params)"]) --> Validate["Validate required params<br/>action, chat_type, target_id"]
Validate --> Action{"action == 'send'?"}
Action --> |Yes| ResolveSession["Resolve session:<br/>single: GetOrCreateSession<br/>group: GetSession(target_id)"]
Action --> |No| MarkRead["Resolve session and prepare for mark_read"]
ResolveSession --> Persist["Create ChatMessage and AddMessage to ChatSystem"]
Persist --> Push["IMManager.SendMessageAsync(...)"]
Push --> Success(["Return success"])
MarkRead --> Pending["GetPendingMessages(callerId) filtered by targetId"]
Pending --> Any{"Any to mark?"}
Any --> |Yes| Mark["MarkMessagesAsRead(messageIds, callerId)"]
Any --> |No| Noop(["Return success: no pending"])
Mark --> Success
```

**Diagram sources**
- [ChatTool.cs:77-225](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L225)

**Section sources**
- [ChatTool.cs:25-227](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L227)

### ChatSystem
- Responsibilities:
  - Manage sessions (single and group), broadcast channels
  - Persist messages via ITimeStorage
  - Track pending messages and read receipts
  - Load persisted group sessions on startup
  - Provide metrics and totals
- Key operations:
  - AddMessage (by sender/channel/content)
  - GetOrCreateSession (single)
  - CreateGroupSession (with optional fixed ID)
  - GetSession / GetGroupSession
  - GetPendingMessages (across sessions)
  - MarkMessageAsRead / MarkMessagesAsRead
  - Broadcast and pending broadcasts

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+CreateGroupSession(members, name, fixedSessionId)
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
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class SingleChatSession
class GroupChatSession
class BroadcastChannel
class ITimeStorage
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
ChatSystem --> ITimeStorage : "persistence"
```

**Diagram sources**
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [SessionBase.cs:36-99](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L99)
- [SingleChatSession.cs:19-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L150)
- [GroupChatSession.cs:21-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L202)
- [BroadcastChannel.cs:22-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L206)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

**Section sources**
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)

### Sessions and Persistence
- SingleChatSession:
  - Deterministic session ID computed from participant GUIDs
  - Time-indexed writes and queries via ITimeStorage
  - Pending messages and read receipts tracked per participant
- GroupChatSession:
  - Fixed session ID for stability across membership changes
  - Persists metadata (name, members, type) separately
  - Same pending/read semantics as single sessions
- BroadcastChannel:
  - Fixed channel ID with dynamic subscribers
  - Pending messages are those posted after subscription time

```mermaid
flowchart TD
A["Write Message"] --> B["Compute timestamp (IncompleteDate)"]
B --> C["Single/Group: sessions/{type}/{id}"]
C --> D["ITimeStorage.Write(key, timestamp, message)"]
D --> E["Read Latest: QueryLatest(limit)"]
E --> F["Sort by timestamp asc"]
F --> G["Return ordered messages"]
```

**Diagram sources**
- [SingleChatSession.cs:59-87](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L59-L87)
- [GroupChatSession.cs:94-120](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L94-L120)
- [ITimeStorage.cs:27-66](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L66)

**Section sources**
- [SingleChatSession.cs:19-150](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L150)
- [GroupChatSession.cs:21-202](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L21-L202)
- [BroadcastChannel.cs:22-206](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L206)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

### IMManager and Real-Time Delivery
- Subscribes to IIMProvider.MessageReceived
- Enqueues messages per channel to serialize processing
- Notifies queue status via SendQueueStatusAsync
- On AI completion, notifies IMManager.NotifyMessageProcessed to process next queued message
- Sends messages and streaming chunks via IIMProvider

```mermaid
sequenceDiagram
participant Prov as "IIMProvider"
participant IM as "IMManager"
participant Q as "ChatMessageQueue"
participant CS as "ChatSystem"
Prov->>IM : MessageReceived(IMMessageEventArgs)
IM->>Q : Enqueue(channelId, message)
IM->>Prov : SendQueueStatusAsync(channelId, position, total)
IM->>CS : AddMessage(senderId, channelId, content)
Note over IM,Q : AI finishes processing
IM->>Q : MarkComplete(channelId)
IM->>Q : TryDequeue(channelId)
IM->>CS : AddMessage(...) if dequeued
```

**Diagram sources**
- [IMManager.cs:53-120](file://src/SiliconLife.Core/IM/IMManager.cs#L53-L120)
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)
- [IIMProvider.cs:18-76](file://src/SiliconLife.Core/IM/IIMProvider.cs#L18-L76)

**Section sources**
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [IIMProvider.cs:16-217](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L217)

### CalendarTool
- Actions:
  - now: current date/time in selected calendar
  - format: localize and ISO-format a date
  - add_days: add/subtract days
  - diff: difference between two dates
  - list_calendars: enumerate supported calendars and components
  - get_components: list calendar components
  - get_now_components: current date/time components
  - convert: convert between two calendar systems
- Parameter schema:
  - action: required enum
  - calendar/calendar2/date/date2/days: optional depending on action
- Registry:
  - CalendarBase.BuildCalendarRegistry constructs a dictionary of supported calendars

```mermaid
flowchart TD
Start(["Execute(callerId, params)"]) --> CheckAction["Check 'action'"]
CheckAction --> List{"list_calendars?"}
List --> |Yes| ListCal["Build registry and list calendars"]
List --> |No| Reg["Build registry"]
Reg --> Convert{"convert?"}
Convert --> |Yes| DoConvert["Resolve calendar1, calendar2, date<br/>Convert and return localized results"]
Convert --> |No| SelectCal["Resolve 'calendar' or default"]
SelectCal --> Switch{"action"}
Switch --> Now["now: FromDateTime + Localize + Format"]
Switch --> Format["format: Parse date + Localize + Format"]
Switch --> AddDays["add_days: Parse date + Add days + Localize"]
Switch --> Diff["diff: Parse date1,date2 + Diff days"]
Switch --> GetComp["get_components: List components"]
Switch --> GetNowComp["get_now_components: Components + Localize"]
Now --> Done(["Return result"])
Format --> Done
AddDays --> Done
Diff --> Done
GetComp --> Done
GetNowComp --> Done
DoConvert --> Done
```

**Diagram sources**
- [CalendarTool.cs:94-312](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L312)

**Section sources**
- [CalendarTool.cs:26-357](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L357)

## Dependency Analysis
- ChatTool depends on:
  - ServiceLocator.ChatSystem for session/message operations
  - ServiceLocator.IMManager for real-time delivery
  - ServiceLocator.BeingManager for sender identity resolution
- ChatSystem depends on:
  - ITimeStorage for persistence
  - SessionBase implementations for single/group/broadcast
- IMManager depends on:
  - IIMProvider for transport
  - ChatSystem for routing
  - ChatMessageQueue for serialization
- Sessions depend on:
  - ITimeStorage for time-indexed writes/queries
  - IncompleteDate for hierarchical storage keys

```mermaid
graph LR
CT["ChatTool"] --> CS["ChatSystem"]
CT --> IM["IMManager"]
CT --> BM["SiliconBeingManager"]
CS --> TS["ITimeStorage"]
CS --> Sess["SessionBase impls"]
IM --> IIP["IIMProvider"]
IM --> Q["ChatMessageQueue"]
Sess --> TS
```

**Diagram sources**
- [ChatTool.cs:77-176](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L176)
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

**Section sources**
- [ChatTool.cs:77-176](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L176)
- [ChatSystem.cs:20-440](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L440)
- [IMManager.cs:21-188](file://src/SiliconLife.Core/IM/IMManager.cs#L21-L188)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [ITimeStorage.cs:22-168](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L168)

## Performance Considerations
- Serialization and concurrency:
  - ChatMessageQueue serializes processing per channel to prevent race conditions and excessive AI load
  - Locks around session operations protect in-memory state and storage writes
- Persistence:
  - ITimeStorage writes are timestamp-indexed; QueryLatest retrieves recent messages efficiently
  - GroupChatSession persists metadata separately to minimize repeated reads
- Metrics:
  - ChatSystem.GetMessageMetrics aggregates counts per minute for recent activity windows
- Recommendations:
  - Limit message batch sizes when retrieving recent messages
  - Monitor queue lengths and adjust MaxQueueSize if needed
  - Use QueryLatest with appropriate limits to avoid scanning large histories

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- ChatTool errors:
  - Missing or invalid parameters: ensure action, chat_type, target_id are present and valid
  - Unknown action: verify action is "send" or "mark_read"
  - Group session not found: confirm group session exists before sending or marking
- IM delivery:
  - Empty ChannelId rejected: ensure channel identifiers are properly set
  - Queue status notifications: IMManager.SendQueueStatusAsync may fail if provider is unavailable
- CalendarTool errors:
  - Unknown calendar: use list_calendars to discover supported IDs
  - Missing date parameters: add_days requires days; diff requires both date and date2; convert requires calendar, calendar2, and date
  - Parsing failures: provide ISO or common formats if native calendar parse fails

**Section sources**
- [ChatTool.cs:85-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L85-L131)
- [IMManager.cs:57-102](file://src/SiliconLife.Core/IM/IMManager.cs#L57-L102)
- [CalendarTool.cs:103-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L103-L133)

## Conclusion
The communication tools provide a robust foundation for inter-beings messaging and scheduling:
- ChatTool offers a simple, validated interface for sending and acknowledging messages across single and group contexts
- ChatSystem and sessions ensure reliable persistence and read receipt tracking
- IMManager and IIMProvider enable real-time delivery and queue management
- CalendarTool supports diverse calendar systems and time-based operations

Together, these components form a cohesive communication infrastructure suitable for the silicon beings ecosystem.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference: ChatTool
- Name: chat
- Description: Send a message to another silicon being or to the user, or mark all pending messages from a target as read
- Actions:
  - send: Send a message
  - mark_read: Acknowledge messages without replying
- Parameters:
  - action: "send" | "mark_read"
  - chat_type: "single" | "group"
  - target_id: GUID of recipient or group session
  - message: required for send; optional for mark_read
- Returns:
  - Success: human-readable success message
  - Failure: ToolResult.Failed with error details

**Section sources**
- [ChatTool.cs:25-75](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L75)
- [ChatTool.cs:77-225](file://src/SiliconLife.Common/Tools/ChatTool.cs#L77-L225)

### API Reference: CalendarTool
- Name: calendar
- Description: Get current date/time information and perform date calculations using various calendar systems
- Actions:
  - now: Current date/time in selected calendar
  - format: Localize and ISO-format a date
  - add_days: Add/subtract days
  - diff: Difference between two dates
  - list_calendars: Enumerate supported calendars and components
  - get_components: List calendar components
  - get_now_components: Current date/time components
  - convert: Convert between two calendar systems
- Parameters:
  - action: required
  - calendar: optional calendar ID (defaults to gregorian)
  - calendar2: target calendar ID (for convert)
  - date/date2: ISO or common formats
  - days: integer number of days
- Returns:
  - Success: formatted result string
  - Failure: ToolResult.Failed with error details

**Section sources**
- [CalendarTool.cs:26-92](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L92)
- [CalendarTool.cs:94-312](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L94-L312)

### Message Schema
- ChatMessage fields:
  - Id, SenderId, ChannelId, Content, Timestamp, Type, ReadBy, Role, ToolCallId, ToolCallsJson, Thinking, PromptTokens, CompletionTokens, TotalTokens, FileMetadata

**Section sources**
- [ChatMessage.cs:31-146](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L146)
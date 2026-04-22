# Session Management & Types

<cite>
**Referenced Files in This Document**
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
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
This document explains the chat session management system, focusing on the design and behavior of SingleChatSession and GroupChatSession, the abstract SessionBase foundation, and the central ChatSystem orchestrator. It covers session lifecycle management, participant validation, session persistence, message routing, session state management, and automatic session creation. Practical examples demonstrate programmatic session creation, membership changes, cleanup, and custom behaviors. Security considerations, participant permissions, and session metadata management are addressed alongside conceptual guidance for extensibility.

## Project Structure
The chat subsystem resides under src/SiliconLife.Core/Chat and integrates with storage abstractions in src/SiliconLife.Core/Storage. The Web UI controller demonstrates runtime usage patterns.

```mermaid
graph TB
subgraph "Core Chat"
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CS["ChatSystem"]
CM["ChatMessage"]
ICS["IChatService"]
SCS --> SB
GCS --> SB
BC --> SB
CS --> SCS
CS --> GCS
CS --> BC
SCS --> CM
GCS --> CM
BC --> CM
ICS --> CM
end
subgraph "Storage Abstractions"
IS["IStorage"]
ITS["ITimeStorage"]
FS["FileSystemTimeStorage (Default)"]
IS --> ITS
ITS --> FS
end
CS --> ITS
SCS --> ITS
GCS --> ITS
BC --> ITS
```

**Diagram sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [IStorage.cs:19-49](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L49)

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

## Core Components
- SessionBase: Abstract base defining the contract for all sessions, including deterministic ID computation, message lifecycle, and pending/unread tracking.
- SingleChatSession: A deterministic, two-participant session with persistent storage via ITimeStorage.
- GroupChatSession: A dynamic membership session with add/remove member operations and persistent storage.
- BroadcastChannel: A fixed-ID channel open to all silicon beings with subscription-based pending message calculation.
- ChatSystem: Central orchestrator for session creation, routing, persistence, and metrics.
- ChatMessage: Rich message model with roles, tool metadata, and read receipts.
- IChatService and SimpleChatService: Service interface and a simple in-memory implementation for testing.

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

## Architecture Overview
The system separates concerns across session types, persistence, and orchestration:

- Deterministic session identity: SessionBase computes a stable GUID from member GUIDs for single chats.
- Time-indexed persistence: All sessions persist messages via ITimeStorage, enabling efficient time-range queries and pagination.
- Central routing: ChatSystem creates and routes messages to sessions, tracks pending messages, and exposes metrics.
- Broadcast extension: BroadcastChannel provides a fixed-ID channel for system-wide announcements.

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
-ComputeDeterministicId(members) Guid
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class GroupChatSession {
+AddMember(memberId)
+RemoveMember(memberId)
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class BroadcastChannel {
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message)
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
}
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2) SessionBase
+GetSessionByChannelId(channelId) SessionBase?
+CreateGroupSession(members, name) SessionBase
+GetSession(sessionId) SessionBase?
+GetGroupSession(groupId) SessionBase?
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(messageIds, readerId)
+GetSessionsForUser(userId, beingIds) SessionBase[]
+GetMessageMetrics(minutes) Dictionary~string,int~
+GetTotalMessageCount() int
+GetOrCreateBroadcastChannel(channelId, name) BroadcastChannel
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId) ChatMessage[]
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
}
SessionBase <|-- SingleChatSession
SessionBase <|-- GroupChatSession
SessionBase <|-- BroadcastChannel
ChatSystem --> SessionBase : "manages"
SingleChatSession --> ChatMessage : "stores"
GroupChatSession --> ChatMessage : "stores"
BroadcastChannel --> ChatMessage : "stores"
```

**Diagram sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)

## Detailed Component Analysis

### SessionBase: Abstract Foundation
- Purpose: Defines a unified contract for all chat sessions, including deterministic ID generation, message lifecycle, and pending/unread tracking.
- Deterministic ID: Computes a stable GUID from member GUIDs by sorting and hashing the concatenated string representation.
- Message operations: AddMessage, GetMessages, GetPendingMessages, MarkMessageAsRead, MarkMessagesAsRead.
- Extensibility: Derived classes implement type-specific behavior while sharing common persistence and read receipt logic.

```mermaid
flowchart TD
Start(["ComputeDeterministicId"]) --> Sort["Sort member GUIDs"]
Sort --> Join["Join GUID strings"]
Join --> Hash["MD5 hash bytes"]
Hash --> NewGuid["Construct Guid from hash"]
NewGuid --> End(["Return Guid"])
```

**Diagram sources**
- [SessionBase.cs:65-71](file://src/SiliconLife.Core/Chat/SessionBase.cs#L65-L71)

**Section sources**
- [SessionBase.cs:36-108](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L108)

### SingleChatSession: Two-Participant Persistence
- Identity: Deterministic ID computed from two participant GUIDs; members list is fixed.
- Persistence: Uses ITimeStorage keyed by a path derived from the session ID; writes messages with timestamps.
- Message retrieval: Iterates yearly ranges to collect messages, sorts chronologically, and applies pagination.
- Pending messages: Filters messages not sent by the participant and not yet read by them.
- Read receipts: Updates ReadBy lists atomically and persists changes.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant CS as "ChatSystem"
participant SCS as "SingleChatSession"
participant TS as "ITimeStorage"
Client->>CS : AddMessage(senderId, channelId, content)
CS->>CS : GetSessionByChannelId(channelId)
CS->>SCS : AddMessage(message)
SCS->>TS : Write(storageKey, timestamp, message)
TS-->>SCS : OK
SCS-->>CS : Done
CS-->>Client : Done
```

**Diagram sources**
- [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)
- [SingleChatSession.cs:55-62](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L62)
- [ITimeStorage.cs:131-144](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L131-L144)

**Section sources**
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [ChatSystem.cs:38-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L98)

### GroupChatSession: Dynamic Membership
- Identity: Deterministic ID computed from the member list; members list is mutable.
- Membership management: AddMember and RemoveMember operations guarded by a lock.
- Persistence and retrieval: Same time-indexed storage and query pattern as SingleChatSession.
- Pending messages: Excludes messages sent by the participant and those already read.

```mermaid
sequenceDiagram
participant Admin as "Admin"
participant CS as "ChatSystem"
participant GCS as "GroupChatSession"
Admin->>CS : CreateGroupSession(members, name)
CS->>GCS : new GroupChatSession(members, storage, name)
CS->>CS : Register session in _sessions
Admin->>GCS : AddMember(newMemberId)
Admin->>GCS : RemoveMember(oldMemberId)
GCS->>GCS : Update Members list
```

**Diagram sources**
- [ChatSystem.cs:117-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L117-L126)
- [GroupChatSession.cs:53-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L53-L73)

**Section sources**
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [ChatSystem.cs:117-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L117-L126)

### BroadcastChannel: Fixed-ID Announcements
- Identity: Fixed channel GUID; members represent active subscribers.
- Subscription model: Subscribe/Unsubscribe update Members and track subscription time per being.
- Pending messages: Only messages posted on or after subscription time are considered pending for that subscriber.
- Persistence: Time-indexed storage keyed by the fixed channel ID.

```mermaid
flowchart TD
Sub["Subscribe(beingId)"] --> Track["Track subscription time"]
Track --> UpdateMembers["Update Members list"]
UpdateMembers --> Pending["Pending calc ignores pre-subscription messages"]
Unsub["Unsubscribe(beingId)"] --> Remove["Remove from subscriptions and Members"]
```

**Diagram sources**
- [BroadcastChannel.cs:70-94](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L70-L94)
- [BroadcastChannel.cs:131-144](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L144)

**Section sources**
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)

### ChatSystem: Central Orchestration
- Automatic session creation: GetOrCreateSession detects existing sessions for either order of participants and lazily creates new ones.
- Routing: AddMessage accepts either a constructed message or builds one from sender/channel/content; it delegates to the appropriate session.
- Metrics: GetMessageMetrics aggregates message counts per minute across all sessions.
- Broadcast: GetOrCreateBroadcastChannel and Broadcast manage system-wide announcements.
- Pending aggregation: GetPendingMessages collects unread messages across all sessions for a given being.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CS as "ChatSystem"
participant Sess as "SessionBase"
participant TS as "ITimeStorage"
Client->>CS : GetOrCreateSession(p1, p2)
CS->>CS : Search existing sessions
alt Found
CS-->>Client : Existing session
else Not found
CS->>Sess : new SingleChatSession(p1, p2, TS)
CS->>CS : Store in _sessions
CS-->>Client : New session
end
```

**Diagram sources**
- [ChatSystem.cs:73-98](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L98)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)

### Message Model and Roles
- ChatMessage: Rich model with sender, channel, content, timestamp, type, read receipts, AI metadata (roles, tool calls, thinking, token counts).
- MessageRole: Enumerates System, User, Assistant, Tool roles used for AI conversation context.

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
+string? ToolCallId
+string? ToolCallsJson
+string? Thinking
+int? PromptTokens
+int? CompletionTokens
+int? TotalTokens
}
class MessageRole {
<<enumeration>>
+System
+User
+Assistant
+Tool
}
ChatMessage --> MessageRole : "uses"
```

**Diagram sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

**Section sources**
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)
- [Message.cs:19-40](file://src/SiliconLife.Core/AI/Message.cs#L19-L40)

### Service Layer and Testing
- IChatService: Interface for pending message retrieval and marking messages as processed.
- SimpleChatService: In-memory implementation for testing and lightweight scenarios.

**Section sources**
- [IChatService.cs:19-42](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L42)
- [SimpleChatService.cs:19-80](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L80)

## Dependency Analysis
- SessionBase depends on deterministic ID computation and shared message operations.
- SingleChatSession and GroupChatSession depend on ITimeStorage for persistence.
- ChatSystem orchestrates sessions, maintains in-memory registry, and coordinates broadcast channels.
- ChatMessage carries cross-cutting metadata used by sessions and UI.

```mermaid
graph LR
CS["ChatSystem"] --> SCS["SingleChatSession"]
CS --> GCS["GroupChatSession"]
CS --> BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
SCS --> CM["ChatMessage"]
GCS --> CM
BC --> CM
CS --> CM
```

**Diagram sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [SingleChatSession.cs:19-182](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L182)
- [GroupChatSession.cs:19-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L200)
- [BroadcastChannel.cs:22-216](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L216)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [ChatMessage.cs:31-141](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L141)

**Section sources**
- [ChatSystem.cs:20-343](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L343)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)

## Performance Considerations
- Time-indexed queries: ITimeStorage organizes entries by year/month/day/hour/minute/second, enabling efficient range scans and pagination.
- Pagination: GetMessages applies skip/take after collecting messages from yearly ranges, minimizing memory overhead.
- Locking: Sessions use fine-grained locks around storage operations to prevent contention while maintaining consistency.
- Metrics: GetMessageMetrics iterates messages across sessions; consider caching or incremental counters for high-volume deployments.
- Broadcast pending: Pending calculation filters by subscription time to avoid scanning irrelevant history.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing: Verify the session’s storage key and ensure AddMessage is invoked via ChatSystem with the correct channel ID.
- Pending messages not updating: Confirm MarkMessageAsRead/MessagesAsRead is called with the correct message IDs and reader IDs; sessions scan storage to update ReadBy.
- Membership changes failing: Ensure AddMember/RemoveMember is called on the correct session instance and that the session is registered in ChatSystem.
- Broadcast not received: Confirm Subscribe was called for the being and that Broadcast was sent to the correct fixed channel ID.
- Performance issues: Consider reducing query limits, batching reads/writes, and leveraging ITimeStorage’s time-range queries effectively.

**Section sources**
- [ChatSystem.cs:162-206](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L162-L206)
- [SingleChatSession.cs:94-181](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L94-L181)
- [GroupChatSession.cs:112-200](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L112-L200)
- [BroadcastChannel.cs:131-195](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L131-L195)

## Conclusion
The session management system provides a robust, extensible foundation for single and group chats, plus broadcast announcements. SessionBase encapsulates shared behavior, while SingleChatSession and GroupChatSession tailor identity and membership semantics. ChatSystem orchestrates creation, routing, persistence, and metrics. With time-indexed storage and explicit read receipts, the design balances correctness, performance, and scalability. The included examples and troubleshooting guidance enable practical deployment and customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Creating a single chat session programmatically:
  - Use ChatSystem.GetOrCreateSession(participant1, participant2) to create or reuse a deterministic session.
  - Add messages via ChatSystem.AddMessage(senderId, channelId, content) or ChatSystem.AddMessage(message).

- Managing group membership:
  - Create a group session via ChatSystem.CreateGroupSession(members, name).
  - Add or remove members using GroupChatSession.AddMember and GroupChatSession.RemoveMember.

- Handling session cleanup:
  - Sessions are maintained in-memory by ChatSystem; there is no explicit cleanup method in the provided code. For long-running systems, consider application-level eviction policies or lifecycle hooks.

- Implementing custom session behaviors:
  - Extend SessionBase to define new session types with distinct identity rules or persistence strategies.
  - Integrate with ITimeStorage to leverage time-range queries and pagination.

- Security and permissions:
  - Participant validation: Ensure callers pass valid GUIDs and that sessions’ Members lists reflect authorized participants.
  - Read receipts: Use ReadBy lists to enforce visibility and prevent unauthorized access to messages.
  - Broadcast subscriptions: Only subscribers receive pending messages posted after their subscription time.

- Session metadata management:
  - Name: Use SessionBase.Name to set human-readable identifiers for group sessions and broadcast channels.
  - Members: Maintain accurate membership lists for group sessions; SingleChatSession members are fixed.

**Section sources**
- [ChatSystem.cs:73-126](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L73-L126)
- [GroupChatSession.cs:53-73](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L53-L73)
- [SessionBase.cs:44-48](file://src/SiliconLife.Core/Chat/SessionBase.cs#L44-L48)

### Web UI Integration Example
- The ChatController demonstrates runtime usage:
  - Index builds session lists for a user across all silicon beings.
  - GetConversations and GetHistory retrieve session metadata and messages.
  - SendMessage routes messages to the provider and persists via ChatSystem.

**Section sources**
- [ChatController.cs:77-160](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L77-L160)
- [ChatController.cs:184-244](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L184-L244)
- [ChatController.cs:246-317](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L246-L317)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)
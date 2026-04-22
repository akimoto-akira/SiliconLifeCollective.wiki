# Chat Infrastructure & Architecture

<cite>
**Referenced Files in This Document**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatMessage.cs](file://src/SiliconLife.Core/Chat/ChatMessage.cs)
- [IChatService.cs](file://src/SiliconLife.Core/Chat/IChatService.cs)
- [SimpleChatService.cs](file://src/SiliconLife.Core/Chat/SimpleChatService.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the chat infrastructure and core architecture of the SiliconLife project. It focuses on the ChatSystem central hub that orchestrates chat sessions, the SessionBase abstract class hierarchy that defines session contracts, and the IChatService interface design. It also documents the architectural patterns used (factory pattern for session creation, observer-like message delivery via storage, and strategy pattern for session types), the dependency injection setup via ServiceLocator, thread-safety mechanisms, and the relationship between the chat system and storage layers. Practical guidance is included for extending the chat infrastructure, implementing custom session types, and integrating with external messaging systems.

## Project Structure
The chat system resides in the SiliconLife.Core.Chat namespace and integrates with storage abstractions in SiliconLife.Core.Storage. The default implementation uses a file-based time-indexed storage. The web layer consumes the chat system through a controller that exposes REST endpoints and Server-Sent Events for real-time updates.

```mermaid
graph TB
subgraph "Core Chat"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
BC["BroadcastChannel"]
CM["ChatMessage"]
ICS["IChatService"]
SCHS["SimpleChatService"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FSTS["FileSystemTimeStorage"]
end
subgraph "Integration"
SL["ServiceLocator"]
PRG["Program"]
CC["ChatController"]
end
CS --> SB
SB --> SCS
SB --> GCS
SB --> BC
SCS --> ITS
GCS --> ITS
BC --> ITS
ITS --> FSTS
PRG --> CS
SL --> CS
CC --> CS
ICS --> SCHS
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SimpleChatService.cs:19-81](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L81)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

## Core Components
- ChatSystem: Central hub managing all sessions (single, group, broadcast), message routing, persistence via ITimeStorage, and pending message tracking. It maintains thread-safety via locks and deterministic session IDs for single chats.
- SessionBase: Abstract base defining the contract for all session types, including message operations, pending retrieval, read marking, and deterministic ID computation.
- SingleChatSession: Implements single-user-to-single-being chat with time-indexed persistence.
- GroupChatSession: Implements multi-member chat with similar persistence semantics.
- BroadcastChannel: Open channel with fixed ID, dynamic subscribers, and time-based pending messages.
- ChatMessage: Rich message model supporting roles, tool metadata, and token usage.
- IChatService: Interface for external chat services (e.g., testing in-memory service).
- SimpleChatService: In-memory implementation of IChatService for testing and lightweight scenarios.
- ServiceLocator: Central registry for services and per-being permission managers; exposes ChatSystem for consumers.
- ITimeStorage and FileSystemTimeStorage: Time-indexed storage abstraction and file-system-backed implementation with hierarchical time-based file layout.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ChatMessage.cs:31-142](file://src/SiliconLife.Core/Chat/ChatMessage.cs#L31-L142)
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SimpleChatService.cs:19-81](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L81)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

## Architecture Overview
The chat system follows a layered architecture:
- Presentation Layer: Web controller exposes endpoints for conversations, messages, history, and streaming via Server-Sent Events.
- Application Layer: ChatSystem coordinates sessions and delegates persistence to ITimeStorage.
- Persistence Layer: ITimeStorage abstracts time-indexed storage; FileSystemTimeStorage implements a hierarchical file layout keyed by date/time.
- Service Locator: Provides centralized access to ChatSystem and other services.

```mermaid
graph TB
UI["Web UI"] --> CC["ChatController"]
CC --> CS["ChatSystem"]
CS --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
SB --> BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
ITS --> FSTS["FileSystemTimeStorage"]
PRG["Program"] --> CS
SL["ServiceLocator"] --> CS
```

**Diagram sources**
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)

## Detailed Component Analysis

### ChatSystem Central Hub
- Responsibilities:
  - Manage single, group, and broadcast sessions.
  - Create or reuse sessions based on participants or channel IDs.
  - Persist messages via ITimeStorage and compute pending messages.
  - Provide metrics and read marking across sessions.
- Thread Safety: Uses a dedicated lock object to guard internal dictionaries and operations.
- Factory Pattern: Creates SingleChatSession and GroupChatSession instances on demand.
- Observer-like Delivery: Pending messages are computed by scanning storage per session; broadcast messages are routed to subscribers.

```mermaid
sequenceDiagram
participant Client as "Client"
participant CS as "ChatSystem"
participant ST as "ITimeStorage"
participant SES as "SessionBase"
Client->>CS : AddMessage(senderId, channelId, content)
CS->>CS : GetSessionByChannelId(channelId)
CS->>SES : AddMessage(ChatMessage)
SES->>ST : Write(key, timestamp, message)
ST-->>SES : success
SES-->>CS : done
CS-->>Client : ack
```

**Diagram sources**
- [ChatSystem.cs:38-56](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L38-L56)
- [SingleChatSession.cs:55-62](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L55-L62)
- [GroupChatSession.cs:76-83](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L76-L83)
- [BroadcastChannel.cs:108-115](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L115)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### SessionBase Abstract Class Hierarchy
- Contract:
  - Deterministic session ID computed from member GUIDs.
  - Methods for adding messages, retrieving paginated messages, pending messages, and marking read.
- Strategy Pattern: Different session types (single, group, broadcast) implement distinct behaviors while sharing the same interface.

```mermaid
classDiagram
class SessionBase {
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+ComputeDeterministicId(members) Guid
+AddMessage(message) void
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class SingleChatSession {
+Guid Participant1
+Guid Participant2
+AddMessage(message) void
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class GroupChatSession {
+AddMember(memberId) void
+RemoveMember(memberId) void
+AddMessage(message) void
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
}
class BroadcastChannel {
+Subscribe(beingId) void
+Unsubscribe(beingId) void
+GetSubscriptionTime(beingId) DateTime?
+AddMessage(message) void
+GetMessages(offset, limit) ChatMessage[]
+GetPendingMessages(participantId) ChatMessage[]
+MarkMessageAsRead(messageId, readerId) void
+MarkMessagesAsRead(messageIds, readerId) void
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
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)

### IChatService Interface Design
- Purpose: Define a clean contract for external chat services (e.g., testing or alternate backends).
- Methods:
  - GetPendingMessages(beingId): Retrieve unread messages for a silicon being.
  - MarkMessageProcessed(receiverId, messageId): Mark a message as processed/read.
  - AddMessage(senderId, receiverId, message): Deliver a message to a receiver.
- Strategy Pattern: Different implementations (e.g., SimpleChatService) can be swapped without changing consumers.

```mermaid
classDiagram
class IChatService {
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageProcessed(receiverId, messageId) void
+AddMessage(senderId, receiverId, message) void
}
class SimpleChatService {
+GetPendingMessages(beingId) ChatMessage[]
+MarkMessageProcessed(receiverId, messageId) void
+AddMessage(senderId, receiverId, message) void
}
IChatService <|.. SimpleChatService
```

**Diagram sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SimpleChatService.cs:19-81](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L81)

**Section sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SimpleChatService.cs:19-81](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L81)

### Storage Integration and Time-Indexed Persistence
- ITimeStorage: Extends IStorage with time-based write/query/delete operations and keyword search.
- FileSystemTimeStorage: Stores each timestamped entry as a single-line JSON file in a hierarchical directory structure (key/yyyy/MM/dd/HH/mm/ss.json). Supports upsert by Id when applicable.
- SessionBase implementations persist messages via Write with timestamps and retrieve via Query across years.

```mermaid
flowchart TD
Start(["Write Operation"]) --> Resolve["Resolve timestamp to path"]
Resolve --> Ensure["Ensure directory exists"]
Ensure --> Serialize["Serialize JSON line"]
Serialize --> Upsert{"Existing entry with same Id?"}
Upsert --> |Yes| Replace["Replace matching line in-place"]
Upsert --> |No| Append["Append new line"]
Replace --> Done(["Done"])
Append --> Done
```

**Diagram sources**
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)
- [FileSystemTimeStorage.cs:388-429](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L388-L429)

**Section sources**
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

### Dependency Injection Setup and Thread Safety
- ServiceLocator: Central registry providing thread-safe access to services and per-being permission managers. Exposes ChatSystem for consumers like the web controller.
- ChatController: Obtains ChatSystem and other services from ServiceLocator to render UI, stream events, and handle requests.
- Thread Safety:
  - ChatSystem uses a lock around session dictionaries and operations.
  - SessionBase implementations use per-instance locks for storage operations.
  - FileSystemTimeStorage uses ReaderWriterLockSlim for concurrent reads/writes.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant CC as "ChatController"
participant SL as "ServiceLocator"
participant CS as "ChatSystem"
UI->>CC : Request
CC->>SL : Get(ChatSystem)
SL-->>CC : ChatSystem
CC->>CS : GetSessionsForUser(userId, beingIds)
CS-->>CC : List<SessionBase>
CC-->>UI : Render HTML/JSON
```

**Diagram sources**
- [ChatController.cs:33-40](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L33-L40)
- [ServiceLocator.cs:33-34](file://src/SiliconLife.Core/ServiceLocator.cs#L33-L34)
- [ChatSystem.cs:212-225](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L212-L225)

**Section sources**
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SingleChatSession.cs:24-24](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L24-L24)
- [GroupChatSession.cs:24-24](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L24-L24)
- [BroadcastChannel.cs:27-27](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L27-L27)
- [FileSystemTimeStorage.cs:29-29](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L29-L29)

### Relationship Between Chat System and Storage Layers
- ChatSystem delegates persistence to ITimeStorage implementations.
- SessionBase subclasses encapsulate storage keys and query logic.
- FileSystemTimeStorage organizes data by time and supports efficient range queries and keyword search.

**Section sources**
- [ChatSystem.cs:23-31](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L23-L31)
- [SingleChatSession.cs:51-51](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L51-L51)
- [GroupChatSession.cs:47-47](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L47-L47)
- [BroadcastChannel.cs:58-58](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L58-L58)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

### Examples of Extending the Chat Infrastructure
- Implement a custom session type:
  - Derive from SessionBase and override AddMessage, GetMessages, GetPendingMessages, and MarkMessageAsRead/MarkMessagesAsRead.
  - Use ITimeStorage for persistence and maintain a deterministic or fixed ID as appropriate.
  - Register the session type in ChatSystem factory methods or a session factory.
- Implement IChatService:
  - Provide an alternate backend (e.g., database-backed, cloud messaging) by implementing IChatService methods.
  - Swap implementations via dependency injection or ServiceLocator registration.
- Integrate with external messaging systems:
  - Wrap external providers behind IChatService to keep ChatSystem agnostic.
  - Use ChatSystem to orchestrate sessions and delegate message delivery to IChatService.

**Section sources**
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [SimpleChatService.cs:19-81](file://src/SiliconLife.Core/Chat/SimpleChatService.cs#L19-L81)

## Dependency Analysis
- Coupling:
  - ChatSystem depends on ITimeStorage and SessionBase implementations.
  - Sessions depend on ITimeStorage for persistence.
  - Web controller depends on ServiceLocator and ChatSystem.
- Cohesion:
  - SessionBase encapsulates session behavior; SingleChatSession and GroupChatSession specialize persistence and membership.
  - IChatService isolates external chat backends from core logic.
- External Dependencies:
  - FileSystemTimeStorage relies on file system I/O and JSON serialization.
  - ServiceLocator centralizes service discovery.

```mermaid
graph LR
CS["ChatSystem"] --> SB["SessionBase"]
SB --> SCS["SingleChatSession"]
SB --> GCS["GroupChatSession"]
SB --> BC["BroadcastChannel"]
SCS --> ITS["ITimeStorage"]
GCS --> ITS
BC --> ITS
CC["ChatController"] --> CS
SL["ServiceLocator"] --> CS
PRG["Program"] --> CS
```

**Diagram sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [SingleChatSession.cs:19-183](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L183)
- [GroupChatSession.cs:19-201](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L201)
- [BroadcastChannel.cs:22-217](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L217)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ServiceLocator.cs:20-147](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L147)
- [Program.cs:57-109](file://src/SiliconLife.Default/Program.cs#L57-L109)

## Performance Considerations
- Time-based storage layout enables efficient range queries and pruning by year.
- Read/write locking in FileSystemTimeStorage allows concurrent reads while protecting writes.
- ChatSystem and session operations use targeted locks to minimize contention.
- Consider indexing or caching strategies for frequently accessed sessions or pending messages in high-throughput scenarios.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Messages not appearing:
  - Verify ITimeStorage Write operations succeed and paths are correct.
  - Confirm session keys and time ranges used by Query operations.
- Pending messages not updating:
  - Ensure MarkMessageAsRead updates ReadBy lists and persists changes.
  - Check broadcast subscriptions and subscription times.
- Concurrency issues:
  - Confirm per-session locks are held during storage operations.
  - Review ServiceLocator thread-safety for service retrieval.

**Section sources**
- [SingleChatSession.cs:128-153](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L128-L153)
- [GroupChatSession.cs:146-171](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L146-L171)
- [BroadcastChannel.cs:148-170](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L148-L170)
- [FileSystemTimeStorage.cs:131-165](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L165)

## Conclusion
The chat infrastructure centers on a robust, extensible design:
- ChatSystem orchestrates sessions and persistence via ITimeStorage.
- SessionBase defines a clear contract enabling multiple session strategies.
- IChatService abstracts external messaging backends.
- ServiceLocator provides centralized access to services.
- Thread-safety is enforced through locks and concurrent primitives.
This architecture supports extension, testing, and integration with diverse storage and messaging systems.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Creating a New Session Type
- Derive from SessionBase and implement message operations.
- Choose deterministic or fixed ID strategy depending on semantics.
- Integrate with ITimeStorage for persistence and pending message computation.

**Section sources**
- [SessionBase.cs:36-109](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L109)
- [ITimeStorage.cs:22-128](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L128)

### Example: Implementing IChatService
- Implement GetPendingMessages, MarkMessageProcessed, and AddMessage.
- Register the implementation via ServiceLocator or DI container.

**Section sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [ServiceLocator.cs:68-75](file://src/SiliconLife.Core/ServiceLocator.cs#L68-L75)

### Example: Integrating with External Messaging Systems
- Wrap external provider behind IChatService.
- Keep ChatSystem unchanged; swap implementations as needed.

**Section sources**
- [IChatService.cs:19-43](file://src/SiliconLife.Core/Chat/IChatService.cs#L19-L43)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
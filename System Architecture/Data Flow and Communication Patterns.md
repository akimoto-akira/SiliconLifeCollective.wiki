# Data Flow and Communication Patterns

<cite>
**Referenced Files in This Document**
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [TickObject.cs](file://src/SiliconLife.Core/Runtime/TickObject.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [BroadcastChannel.cs](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [GroupChatSession.cs](file://src/SiliconLife.Core/Chat/GroupChatSession.cs)
- [ChatMessageQueue.cs](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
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

## Introduction
This document explains the data flow patterns and communication mechanisms enabling asynchronous processing in the Silicon Life Collective system. It focuses on:
- The MainLoop’s tick-based execution model and how it coordinates concurrent operations across subsystems
- The BroadcastChannel pattern for publish/subscribe messaging between components
- The ChatMessageQueue system for ordering, persistence, and real-time delivery
- The observer pattern implementation for event-driven communication
- Practical examples of message flow, event handling, and asynchronous coordination
- Performance considerations, backpressure handling, and fault tolerance in distributed communication

## Project Structure
The system organizes runtime orchestration, chat messaging, and real-time event delivery across several namespaces:
- Runtime: MainLoop, TickObject, PerformanceMonitor, SiliconBeingManager
- Chat: BroadcastChannel, ChatSystem, SessionBase, SingleChatSession, GroupChatSession, ChatMessageQueue, StreamCancellationManager
- Web: SSEHandler, ChatView (client-side SSE event handling)

```mermaid
graph TB
subgraph "Runtime"
ML["MainLoop"]
TO["TickObject"]
PM["PerformanceMonitor"]
SBM["SiliconBeingManager"]
end
subgraph "Chat"
CS["ChatSystem"]
BC["BroadcastChannel"]
SB["SessionBase"]
SCS["SingleChatSession"]
GCS["GroupChatSession"]
CMQ["ChatMessageQueue"]
SCM["StreamCancellationManager"]
end
subgraph "Web"
SSE["SSEHandler"]
CV["ChatView (SSE client)"]
end
ML --> SBM
ML --> PM
SBM --> TO
CS --> BC
CS --> SCS
CS --> GCS
CS --> CMQ
CMQ --> CS
CS --> SSE
SSE --> CV
SCM --> CS
```

**Diagram sources**
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:32-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L32-L325)
- [ChatView.cs:1117-1179](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1117-L1179)

**Section sources**
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

## Core Components
- MainLoop: A single-threaded background loop that drives periodic execution, with watchdog supervision, timeout enforcement, and circuit breaker protection. It executes pre/post callbacks and registered TickObject instances in priority order.
- TickObject: An abstraction for time-based tasks with configurable intervals and priorities. It accumulates deltaTime and triggers OnTick when the interval elapses.
- PerformanceMonitor: A thread-safe recorder of execution times for named operations, maintaining rolling statistics.
- SiliconBeingManager: A specialized TickObject that orchestrates silicon beings’ ticks with per-being timeouts and circuit breakers.
- ChatSystem: Central coordinator for chat sessions, routing messages, persistence, pending message tracking, and broadcast channels.
- BroadcastChannel: A fixed-ID, open-to-all session for system-wide announcements with dynamic subscription and pending message computation.
- SessionBase and derived sessions: Unified message persistence and pending-read tracking via time-indexed storage.
- ChatMessageQueue: Per-channel FIFO queue enforcing single-concurrent AI processing with backpressure and position reporting.
- StreamCancellationManager: Manages cancellation tokens for active AI streams per channel to support external stop requests.
- SSEHandler and ChatView: Real-time event delivery to clients using Server-Sent Events with heartbeat and event routing.

**Section sources**
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [SSEHandler.cs:32-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L32-L325)
- [ChatView.cs:1117-1179](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1117-L1179)

## Architecture Overview
The system uses a tick-driven scheduler to coordinate subsystems, with explicit backpressure and fault-tolerance controls. Chat messages are persisted and delivered via time-indexed storage and SSE, while AI streams can be externally cancelled.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant CB as "BroadcastChannel"
participant CS as "ChatSystem"
participant SSE as "SSEHandler"
participant UI as "ChatView"
ML->>SBM : "Tick(deltaTime)"
SBM->>SBM : "Execute per-being with timeout"
CS->>CB : "AddMessage / GetPendingMessages"
CB->>CB : "Persist to time-indexed storage"
CS->>SSE : "SendToUserAsync / SendToChannelAsync"
SSE-->>UI : "SSE events (history/message/streaming/tool/permission)"
UI-->>SSE : "Connect and listen to events"
```

**Diagram sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [BroadcastChannel.cs:108-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L108-L147)
- [ChatSystem.cs:307-324](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L307-L324)
- [SSEHandler.cs:120-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L160)
- [ChatView.cs:1117-1179](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1117-L1179)

## Detailed Component Analysis

### MainLoop: Tick-Based Coordination
- Background threads: Main loop and watchdog thread. The watchdog restarts the main thread if it becomes unresponsive.
- Execution model: Iterates with elapsed delta time, invokes pre/post callbacks, ticks SiliconBeingManager directly, then iterates registered TickObject instances in priority order.
- Timeout and fault tolerance: Each callback and TickObject is executed on a temporary thread with a configurable timeout. Consecutive timeouts trigger a per-object circuit breaker cooldown.
- Heartbeat: Long-running operations can update heartbeat to avoid watchdog false positives.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure deltaTime"]
Measure --> PreCB["Execute pre-tick callbacks with timeout"]
PreCB --> SBM["SiliconBeingManager.Tick(deltaTime)"]
SBM --> Iterate["Iterate registered TickObject list"]
Iterate --> CBCheck{"Circuit breaker active?"}
CBCheck --> |Yes| Skip["Skip tick for object"]
CBCheck --> |No| Exec["ExecuteWithTimeout(obj.Tick, timeout)"]
Exec --> Timeout{"Timed out?"}
Timeout --> |Yes| Inc["Increment consecutive timeout count"]
Inc --> Trip{"Count >= max?"}
Trip --> |Yes| Cooldown["Set cooldown reset time"]
Trip --> |No| Next["Next TickObject"]
Timeout --> |No| Clear["Reset timeout count"]
Clear --> Next
Skip --> Next
Next --> PostCB["Execute post-tick callbacks with timeout"]
PostCB --> LoopBack["Sleep until next tick"]
LoopBack --> Measure
```

**Diagram sources**
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [MainLoop.cs:314-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L314-L374)

**Section sources**
- [MainLoop.cs:126-170](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L126-L170)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [MainLoop.cs:314-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L314-L374)

### TickObject: Time-Based Tasks
- Accumulates deltaTime and triggers OnTick when interval elapses.
- Priority determines execution order among registered objects.
- Auto-registration to MainLoop is optional.

```mermaid
classDiagram
class TickObject {
+int Priority
+TimeSpan Interval
+Tick(deltaTime)
+OnTick(deltaTime)*
}
class SiliconBeingManager {
+OnTick(deltaTime)
}
TickObject <|-- SiliconBeingManager
```

**Diagram sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

**Section sources**
- [TickObject.cs:19-77](file://src/SiliconLife.Core/Runtime/TickObject.cs#L19-L77)
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

### PerformanceMonitor: Execution Metrics
- Records execution times for named operations with a rolling window.
- Provides average/min/max and last-executed timestamps.

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### SiliconBeingManager: Per-Being Coordination
- Maintains a list of beings and per-being runners with individual timeouts and circuit breakers.
- Sorts beings so the curator runs first, then others.
- Updates MainLoop heartbeat and records performance.

**Section sources**
- [SiliconBeingManager.cs:170-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L303)

### ChatSystem: Central Routing and Persistence
- Manages single, group, and broadcast sessions.
- Routes messages to appropriate session, persists via time-indexed storage, and supports pending message queries and read receipts.
- Broadcast helper routes system notifications to subscribers.

**Section sources**
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

### BroadcastChannel: Open-to-All Pub/Sub
- Fixed channel ID for system-wide announcements.
- Dynamic subscription with per-being subscription time.
- Pending messages filtered by subscription time and read markers.
- Persistence via time-indexed storage with yearly scanning.

```mermaid
classDiagram
class SessionBase {
<<abstract>>
+Guid Id
+SessionType Type
+string Name
+Guid[] Members
+AddMessage(message)*
+GetMessages(limit)*
+GetPendingMessages(participantId)*
+MarkMessageAsRead(messageId, readerId)*
+MarkMessagesAsRead(ids, readerId)*
}
class BroadcastChannel {
-Dictionary~Guid,DateTime~ _subscriptions
+Subscribe(beingId)
+Unsubscribe(beingId)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
}
SessionBase <|-- BroadcastChannel
```

**Diagram sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)

**Section sources**
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)

### SessionBase and Derived Sessions: Persistence and Pending Tracking
- Deterministic session IDs via MD5 over sorted member GUIDs.
- Messages persisted to time-indexed storage keyed by session type and ID.
- Pending messages computed by scanning storage and checking read-by lists.

**Section sources**
- [SessionBase.cs:36-107](file://src/SiliconLife.Core/Chat/SessionBase.cs#L36-L107)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)

### ChatMessageQueue: Ordering, Backpressure, and Real-Time Delivery
- Per-channel queue with a maximum size to enforce backpressure.
- Single-concurrent processing per channel; next message auto-dequeued after completion.
- Position reporting enables UI feedback and prioritization.

```mermaid
flowchart TD
Enq["Enqueue(channelId, message)"] --> CheckFull{"Queue full?"}
CheckFull --> |Yes| Drop["Drop oldest message"]
CheckFull --> |No| Push["Push to queue"]
Push --> Head{"Already processing?"}
Head --> |Yes| Pos["Return queue position > 0"]
Head --> |No| Deq["TryDequeue(channelId) -> mark processing"]
Deq --> Done["Return message to AI"]
Done --> Complete["MarkComplete(channelId)"]
Complete --> Next["Auto-dequeue next message"]
```

**Diagram sources**
- [ChatMessageQueue.cs:53-124](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L53-L124)

**Section sources**
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)

### StreamCancellationManager: External Cancellation
- Associates a CancellationTokenSource with a channel ID.
- Supports cancellation, completion cleanup, and global shutdown cancellation.

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

### SSEHandler and ChatView: Real-Time Event Delivery
- SSEHandler maintains connected clients, sends heartbeats, and dispatches events to users or channels.
- ChatView connects via JavaScript EventSource, listens to multiple event types, and handles connection lifecycle.

```mermaid
sequenceDiagram
participant UI as "ChatView"
participant SSE as "SSEHandler"
participant CS as "ChatSystem"
participant BC as "BroadcastChannel"
UI->>SSE : "Open SSE connection"
SSE-->>UI : "connected + heartbeat"
CS->>BC : "AddMessage(content)"
BC->>SSE : "SendToChannelAsync(channelId, 'message', payload)"
SSE-->>UI : "message event"
UI->>SSE : "disconnect/close"
SSE-->>UI : "disconnected"
```

**Diagram sources**
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:141-160](file://src/SiliconLife.Default/Web/SSEHandler.cs#L141-L160)
- [ChatView.cs:1117-1179](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1117-L1179)

**Section sources**
- [SSEHandler.cs:32-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L32-L325)
- [ChatView.cs:1117-1179](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L1117-L1179)

## Dependency Analysis
- MainLoop depends on:
  - SiliconBeingManager (direct tick)
  - Registered TickObject instances (sorted by priority)
  - PerformanceMonitor for metrics
  - Config for timeouts and limits
- SiliconBeingManager depends on:
  - Individual being runners with per-being timeouts
  - MainLoop heartbeat and performance monitor
- ChatSystem depends on:
  - SessionBase implementations for persistence
  - Time-indexed storage for message retrieval
  - SSEHandler for real-time delivery
- BroadcastChannel depends on:
  - Time-indexed storage and subscription time tracking
- ChatMessageQueue depends on:
  - ChatSystem for channel-scoped coordination
- StreamCancellationManager depends on:
  - Service locator to resolve cancellation tokens per channel

```mermaid
graph LR
ML["MainLoop"] --> SBM["SiliconBeingManager"]
ML --> PM["PerformanceMonitor"]
SBM --> BEING["SiliconBeingBase"]
CS["ChatSystem"] --> BC["BroadcastChannel"]
CS --> SCS["SingleChatSession"]
CS --> GCS["GroupChatSession"]
CS --> CMQ["ChatMessageQueue"]
CS --> SSE["SSEHandler"]
BC --> STORE["ITimeStorage"]
SCS --> STORE
GCS --> STORE
CMQ --> CS
SCM["StreamCancellationManager"] --> CS
```

**Diagram sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:260-303](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L260-L303)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)
- [BroadcastChannel.cs:22-219](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L22-L219)
- [SingleChatSession.cs:19-186](file://src/SiliconLife.Core/Chat/SingleChatSession.cs#L19-L186)
- [GroupChatSession.cs:19-204](file://src/SiliconLife.Core/Chat/GroupChatSession.cs#L19-L204)
- [ChatMessageQueue.cs:24-182](file://src/SiliconLife.Core/Chat/ChatMessageQueue.cs#L24-L182)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

**Section sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [ChatSystem.cs:20-344](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L344)

## Performance Considerations
- Tick scheduling and timeouts:
  - Configure tick timeout and max timeout count to balance responsiveness and stability.
  - Use circuit breakers to protect slow or misbehaving components.
- Backpressure:
  - ChatMessageQueue enforces a maximum queue size per channel to prevent unbounded growth.
  - Consider exposing queue depth metrics to inform UI and upstream producers.
- Persistence and scanning:
  - Broadcast and session queries scan yearly ranges; ensure storage indexing and query performance are monitored.
- Real-time delivery:
  - SSEHandler batches and flushes per-client; monitor client counts and network conditions.
- Metrics:
  - Use PerformanceMonitor to track MainLoop, being ticks, and critical operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- MainLoop hangs or unresponsive:
  - Watchdog restarts the main thread if no heartbeat is observed; investigate long-running operations and ensure periodic heartbeat updates.
- TickObject or being timeouts:
  - Excessive timeouts trigger circuit breakers; inspect logs and reduce workload or increase timeout thresholds.
- SSE delivery issues:
  - Verify client connection lifecycle and reconnection logic; ensure heartbeats are maintained.
- Broadcast pending messages missing:
  - Confirm subscription time and read-by markers; verify storage keys and yearly scanning logic.
- AI stream not cancelling:
  - Ensure StreamCancellationManager is used to create tokens per channel and that cancellation is invoked on the correct channel.

**Section sources**
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)
- [MainLoop.cs:314-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L314-L374)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [BroadcastChannel.cs:133-147](file://src/SiliconLife.Core/Chat/BroadcastChannel.cs#L133-L147)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

## Conclusion
The Silicon Life Collective employs a robust tick-driven architecture with built-in fault tolerance and backpressure controls. The BroadcastChannel pattern enables scalable pub/sub messaging, while ChatMessageQueue ensures ordered, bounded processing of AI workloads. SSE-based real-time delivery complements these mechanisms, providing responsive UI updates. Together, these patterns form a cohesive asynchronous communication fabric suitable for distributed and event-driven scenarios.
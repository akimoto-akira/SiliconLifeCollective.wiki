# Stream Cancellation Management

<cite>
**Referenced Files in This Document**
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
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
This document explains the stream cancellation management system centered around StreamCancellationManager. It covers how long-running AI streaming operations are created, monitored, and cancelled; how request cancellation tokens are managed per channel; and how resources are cleaned up safely. It also documents integration points with the chat pipeline, web controllers, and server-sent events (SSE), along with graceful shutdown procedures and best practices for implementing cancellable operations.

## Project Structure
The stream cancellation feature spans core runtime, AI orchestration, and web layers:
- Core: StreamCancellationManager manages per-channel CancellationTokenSource instances.
- AI Orchestration: ContextManager integrates the manager to obtain and complete tokens during streaming.
- Web API: ChatController exposes a stop endpoint that triggers cancellation via the manager.
- Runtime: CoreHostBuilder and CoreHost register the manager into the service locator.
- Streaming UI: SSEHandler provides real-time event delivery alongside cancellation flows.

```mermaid
graph TB
subgraph "Web Layer"
CC["ChatController<br/>StopThinking"]
SSE["SSEHandler<br/>Realtime Events"]
end
subgraph "Runtime"
CHB["CoreHostBuilder<br/>SetStreamCancellationManager"]
CH["CoreHost<br/>Register ServiceLocator"]
end
subgraph "Core"
SCM["StreamCancellationManager<br/>CreateToken / CancelStream / CompleteStream"]
CM["ContextManager<br/>ThinkOnChatStreamAsync"]
end
CC --> SCM
CM --> SCM
CHB --> CH
CH --> SCM
SSE -.-> CC
```

**Diagram sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)

## Core Components
- StreamCancellationManager: Thread-safe registry mapping channel IDs to CancellationTokenSource instances. Provides creation, cancellation, completion, presence checks, and global cancel-all.
- ContextManager: Orchestrates AI thinking with streaming. Resolves an effective cancellation token from the manager when available and ensures cleanup on success or cancellation.
- ChatController: Exposes a StopThinking endpoint that requests cancellation for a given channel.
- CoreHostBuilder/CoreHost: Register the manager into the service locator so it can be resolved by other components.
- SSEHandler: Delivers real-time updates; while not directly managing cancellation, it participates in the overall streaming lifecycle.

Key responsibilities:
- Create and replace stale tokens per channel.
- Cancel active streams and dispose associated resources.
- Mark streams as completed after normal finish.
- Provide a global shutdown hook to cancel all streams.

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)

## Architecture Overview
The cancellation flow is driven by external user actions (e.g., StopThinking) and internal lifecycle events (normal completion). The manager centralizes token state and guarantees disposal.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant Manager as "StreamCancellationManager"
participant Being as "ContextManager"
participant SSE as "SSEHandler"
Client->>Controller : POST StopThinking { channelId }
Controller->>Manager : CancelStream(channelId)
Manager-->>Controller : bool cancelled
Controller-->>Client : { success }
Note over Being,Manager : During ThinkOnChatStreamAsync
Being->>Manager : CreateToken(channelId)
Being-->>Being : GetResponseStreamAsync(token)
alt Normal completion
Being->>Manager : CompleteStream(channelId)
else User cancelled
Being->>Manager : CompleteStream(channelId)
Being-->>Client : Failed response
end
SSE-->>Client : Realtime events (heartbeat/history/stream chunks)
```

**Diagram sources**
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### StreamCancellationManager
Responsibilities:
- Maintain a concurrent dictionary of channel-to-token mappings.
- Replace stale tokens when new ones are created for the same channel.
- Cancel and dispose tokens upon explicit cancellation or normal completion.
- Support global cancellation during shutdown.

Design highlights:
- Thread safety via ConcurrentDictionary.
- Defensive try/catch around Cancel/Dispose to avoid exceptions if already disposed.
- Logging for observability across lifecycle transitions.

```mermaid
classDiagram
class StreamCancellationManager {
-ConcurrentDictionary~Guid, CancellationTokenSource~ _activeTokens
+CreateToken(channelId) CancellationToken
+CancelStream(channelId) bool
+CompleteStream(channelId) void
+HasActiveStream(channelId) bool
+CancelAll() void
}
```

**Diagram sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

**Section sources**
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

### Integration with AI Streaming (ContextManager)
Responsibilities:
- Resolve an effective cancellation token per session/channel.
- If no external token is provided and a channel exists, obtain a managed token from StreamCancellationManager.
- Ensure CompleteStream is called in finally block to release resources.
- Handle OperationCanceledException gracefully and mark messages as read.

```mermaid
flowchart TD
Start(["Enter ThinkOnChatStreamAsync"]) --> CheckChannel["Resolve channelId"]
CheckChannel --> HasChannel{"channelId != empty?"}
HasChannel -- No --> UseProvided["Use provided cancellationToken"]
HasChannel -- Yes --> TryGetMgr["Resolve StreamCancellationManager"]
TryGetMgr --> MgrAvailable{"Manager available?"}
MgrAvailable -- Yes --> CreateToken["CreateToken(channelId)"]
MgrAvailable -- No --> UseProvided
CreateToken --> StreamCall["GetResponseStreamAsync(effectiveToken)"]
UseProvided --> StreamCall
StreamCall --> Success{"Success?"}
Success -- Yes --> FinallyBlock["finally: CompleteStream(channelId)"]
Success -- No --> CatchCancel{"OperationCanceledException?"}
CatchCancel -- Yes --> HandleCancel["Log, CompleteStream, mark read, return failed"]
CatchCancel -- No --> FinallyBlock
FinallyBlock --> End(["Exit"])
```

**Diagram sources**
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)

**Section sources**
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [StreamCancellationManager.cs:34-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L34-L92)

### Web API Integration (ChatController.StopThinking)
Responsibilities:
- Validate request and extract channelId.
- Resolve StreamCancellationManager from ServiceLocator.
- Call CancelStream and return result to client.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "ChatController"
participant Svc as "ServiceLocator"
participant Mgr as "StreamCancellationManager"
Client->>Ctrl : POST StopThinking { ChannelId }
Ctrl->>Svc : GetService<StreamCancellationManager>()
Svc-->>Ctrl : instance
Ctrl->>Mgr : CancelStream(channelId)
Mgr-->>Ctrl : bool cancelled
Ctrl-->>Client : { success : cancelled }
```

**Diagram sources**
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

**Section sources**
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [StreamCancellationManager.cs:56-78](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L78)

### Registration and Lifecycle (CoreHostBuilder/CoreHost)
Responsibilities:
- Allow setting StreamCancellationManager during host construction.
- Register the manager into ServiceLocator for resolution by consumers.

```mermaid
sequenceDiagram
participant App as "Application"
participant Builder as "CoreHostBuilder"
participant Host as "CoreHost"
participant Locator as "ServiceLocator"
App->>Builder : SetStreamCancellationManager(manager)
App->>Builder : Build()
Builder-->>App : CoreHost
App->>Host : StartAsync()
Host->>Locator : Register(StreamCancellationManager)
Locator-->>Host : OK
```

**Diagram sources**
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)

**Section sources**
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)

### Streaming UI (SSEHandler)
Responsibilities:
- Manage persistent HTTP connections for real-time events.
- Send heartbeat and history events.
- While not directly cancelling streams, SSE is part of the broader streaming experience where cancellation may terminate ongoing event delivery.

```mermaid
flowchart TD
Connect["HandleSSERequest(userId, channelId)"] --> AddClient["Add to clients list"]
AddClient --> Loop["Loop until closed/disposed"]
Loop --> Heartbeat["Send heartbeat periodically"]
Loop --> Close["Remove client and close"]
```

**Diagram sources**
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:242-267](file://src/SiliconLife.App/Web/SSEHandler.cs#L242-L267)

**Section sources**
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)
- [SSEHandler.cs:242-267](file://src/SiliconLife.App/Web/SSEHandler.cs#L242-L267)

## Dependency Analysis
- StreamCancellationManager depends on logging infrastructure and uses ConcurrentDictionary for thread-safe storage.
- ContextManager depends on ServiceLocator to resolve StreamCancellationManager and IMManager for message queue notifications.
- ChatController depends on ServiceLocator to resolve StreamCancellationManager.
- CoreHostBuilder/CoreHost provide registration plumbing for StreamCancellationManager.

```mermaid
graph LR
CM["ContextManager"] --> SCM["StreamCancellationManager"]
CC["ChatController"] --> SCM
CHB["CoreHostBuilder"] --> CH["CoreHost"]
CH --> SL["ServiceLocator"]
SL --> SCM
```

**Diagram sources**
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

**Section sources**
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [CoreHostBuilder.cs:152-158](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L152-L158)
- [CoreHost.cs:108-112](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L112)
- [StreamCancellationManager.cs:23-118](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L23-L118)

## Performance Considerations
- Token replacement: Creating a new token replaces any existing one for the same channel, preventing leaks from prior requests.
- Minimal contention: Using ConcurrentDictionary avoids locks around hot paths.
- Safe disposal: Exceptions around Cancel/Dispose are caught to prevent failures during shutdown or race conditions.
- Logging: Lightweight debug/info logs help diagnose issues without significant overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common scenarios and remedies:
- StopThinking returns false: Indicates no active token was found for the channel. Verify that the channel ID matches the active session and that the stream was started with a managed token.
- Stream does not stop: Ensure ContextManager obtained a managed token (no external token provided) and that the AI call respects the token. Confirm that CompleteStream is invoked in the finally block.
- Resource leaks: Confirm that CompleteStream is always called, even on cancellation, and that CancelAll is used during shutdown if necessary.
- Missing manager: If ChatController cannot resolve StreamCancellationManager, verify CoreHostBuilder.SetStreamCancellationManager and CoreHost registration steps.

Operational tips:
- Always pass a default CancellationToken.None to allow the manager to supply a token when possible.
- For custom timeouts, combine a separate timeout token with the managed token using CancellationTokenSource.CreateLinkedTokenSource before passing to streaming calls.

**Section sources**
- [ChatController.cs:440-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L440-L474)
- [ContextManager.cs:1480-1575](file://src/SiliconLife.Core/AI/ContextManager.cs#L1480-L1575)
- [StreamCancellationManager.cs:56-92](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs#L56-L92)

## Conclusion
StreamCancellationManager centralizes cancellation state for long-running AI streams, enabling reliable user-initiated stops and safe resource cleanup. Integrated through ContextManager and exposed via ChatController, it supports robust streaming workflows with clear lifecycle boundaries and graceful shutdown support. Following the patterns outlined here ensures predictable behavior, minimal resource leaks, and responsive user experiences.

[No sources needed since this section summarizes without analyzing specific files]
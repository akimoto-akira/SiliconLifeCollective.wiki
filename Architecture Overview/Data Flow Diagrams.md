# Data Flow Diagrams

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/AI/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the end-to-end data flow for Silicon Life Collective, from user input through the web interface, IM manager, chat system, AI client processing, tool execution, and result persistence. It includes sequence diagrams for common scenarios such as chat interactions, tool calls, and plugin execution. It also covers message routing, event propagation, state synchronization between components, real-time updates via Server-Sent Events (SSE), and asynchronous processing patterns.

## Project Structure
The application is organized into layers:
- Web layer: HTTP router, controllers, SSE handler
- IM layer: provider abstraction and manager
- Chat layer: session management and message persistence
- AI layer: context building, model interaction, streaming
- Tools layer: discovery, permissioning, execution, results

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
CC["ChatController"]
SSE["SSEHandler"]
end
subgraph "IM Layer"
IMM["IMManager"]
IIMP["IIMProvider"]
end
subgraph "Chat Layer"
CS["ChatSystem"]
SB["SessionBase"]
SCS["SingleChatSession"]
end
subgraph "AI Layer"
CM["ContextManager"]
IAIC["IAIClient"]
MSG["Message / ToolCall"]
end
subgraph "Tools Layer"
TM["ToolManager"]
TR["ToolResult"]
end
R --> CC
CC --> SSE
CC --> CS
IMM --> CS
IMM --> IIMP
CS --> SB
SB --> SCS
CM --> IAIC
CM --> TM
TM --> TR
CM --> MSG
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/AI/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/AI/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

## Core Components
- Router: Maps HTTP routes to controllers and forwards SSE connections.
- ChatController: Handles chat UI pages and API endpoints; sends messages, fetches history, manages uploads, and triggers SSE.
- SSEHandler: Manages persistent SSE connections, heartbeat, and broadcasts events to clients by user or channel.
- IMManager: Bridges external IM providers to internal ChatSystem; queues messages per channel and notifies frontend about queue status.
- ChatSystem: Central registry of sessions (single/group/broadcast), message persistence, pending message tracking, and broadcast channels.
- SessionBase and SingleChatSession: Abstract session behavior and time-based storage for single chats.
- ContextManager: Builds AI requests with layered context, token-budget trimming, memory/knowledge injection, and orchestrates tool call loops.
- IAIClient: Abstraction over AI providers supporting chat, generation, and streaming.
- Message and ToolCall: Core conversation primitives including assistant tool calls and tool results.
- ToolManager: Discovers tools, filters by scenario and permissions, executes actions, and records outcomes.
- ToolResult: Standardized outcome of tool executions.

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/AI/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

## Architecture Overview
High-level data pathways:
- User submits a message via the web UI → ChatController persists it to ChatSystem → ChatSystem adds to session storage → ContextManager picks up unread messages, builds request, calls IAIClient → Streaming chunks are sent back via IMManager → SSEHandler pushes events to the browser.
- For tool calls: Assistant response includes tool_calls → ContextManager invokes ToolManager → ToolManager executes action → Result posted back to AI → Final text response streamed to client.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Controller as "ChatController"
participant ChatSys as "ChatSystem"
participant Session as "SingleChatSession"
participant Brain as "ContextManager"
participant AI as "IAIClient"
participant Tools as "ToolManager"
participant IM as "IMManager"
participant Provider as "IIMProvider"
participant SSE as "SSEHandler"
Client->>Router : POST /api/chat/send
Router->>Controller : Handle()
Controller->>ChatSys : AddMessage(userMsg)
ChatSys->>Session : Persist message
Note over ChatSys,Session : Message stored with timestamp
par Real-time push
SSE-->>Client : event : history / queue_status
end
par Background processing
Brain->>ChatSys : GetPendingMessages()
Brain->>Brain : BuildRequest(context + tools)
Brain->>AI : ChatStreamAsync(request)
AI-->>Brain : StreamChunk(content/thinking)
Brain->>IM : SendStreamChunkAsync(...)
IM->>Provider : SendStreamChunkAsync(...)
Provider-->>SSE : Stream chunk event
SSE-->>Client : event : stream_chunk
end
alt Assistant requests tool calls
AI-->>Brain : AssistantWithToolCalls(tool_calls)
Brain->>Tools : ExecuteTool(name, args)
Tools-->>Brain : ToolResult
Brain->>IM : SendToolUpdateAsync(role=Assistant/Tool)
IM->>Provider : SendToolUpdateAsync(...)
Provider-->>SSE : event : tool_update
SSE-->>Client : event : tool_update
Brain->>AI : Continue with tool results
end
AI-->>Brain : Final response (usage tokens)
Brain->>IM : SendMessageAsync(final_text)
IM->>Provider : SendMessageAsync(...)
Provider-->>SSE : event : message
SSE-->>Client : event : message
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [Message.cs](file://src/SiliconLife.Core/AI/Message.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/AI/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

## Detailed Component Analysis

### Web Entry Points and Routing
- Router registers all HTTP routes and forwards SSE connections to a shared SSEHandler.
- ChatController implements endpoints for chat UI, conversations, messages, history, send, stop, and upload.
- SSEHandler maintains active connections, heartbeats, and broadcasts events to users/channels/all.

```mermaid
classDiagram
class Router {
+RegisterControllers()
+HandleSSE(context, userId, channelId)
+HandleRequest(context)
}
class ChatController {
+Handle()
-SendMessage()
-GetHistory()
-HandleSSE()
}
class SSEHandler {
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendToAllAsync(eventType, data)
+SendHistoryAsync(client, messages, requestUserId, members)
}
Router --> ChatController : "routes"
ChatController --> SSEHandler : "uses"
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### IM Manager and Queue Processing
- IMManager subscribes to provider events, enqueues incoming messages per channel, and processes them one-by-one to avoid concurrent AI work.
- It notifies the frontend about queue position and completion via provider methods.

```mermaid
sequenceDiagram
participant Provider as "IIMProvider"
participant IM as "IMManager"
participant ChatSys as "ChatSystem"
participant SSE as "SSEHandler"
Provider-->>IM : MessageReceived(ChatMessage)
IM->>IM : Enqueue(channelId, message)
IM->>IM : NotifyQueueStatus(channelId, position)
IM->>ChatSys : AddMessage(senderId, channelId, content)
Note over IM,ChatSys : Channel becomes busy until processed
ChatSys-->>IM : NotifyMessageProcessed(channelId)
IM->>IM : ProcessNextMessage(channelId)
IM->>IM : NotifyQueueStatus(channelId, new_position)
```

**Diagram sources**
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)

**Section sources**
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)

### Chat System and Sessions
- ChatSystem manages sessions (single/group/broadcast), loads group sessions from storage on startup, tracks pending messages, and supports broadcasting.
- SingleChatSession persists messages using time-based keys and supports read receipts.

```mermaid
classDiagram
class ChatSystem {
+AddMessage(senderId, channelId, content, thinking)
+AddMessage(message)
+GetMessages(userId, beingId, limit)
+GetOrCreateSession(participant1, participant2)
+GetSessionByChannelId(channelId)
+CreateGroupSession(members, name, fixedSessionId)
+GetPendingMessages(beingId)
+MarkMessageAsRead(messageId, readerId)
+Broadcast(senderId, channelId, content)
+GetPendingBroadcasts(beingId)
}
class SessionBase {
<<abstract>>
+Id
+Type
+Name
+Members
+AddMessage(message)
+GetMessages(limit)
+GetPendingMessages(participantId)
+MarkMessageAsRead(messageId, readerId)
+MarkMessagesAsRead(ids, readerId)
}
class SingleChatSession {
+Participant1
+Participant2
}
ChatSystem --> SessionBase : "manages"
SessionBase <|-- SingleChatSession
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SessionBase.cs](file://src/SiliconLife.Core/Chat/SessionBase.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)

### AI Context Building and Streaming
- ContextManager constructs layered AI requests, applies token-budget trimming when available, injects memory/knowledge/project info, and handles continuation detection.
- It uses IAIClient for chat/generation and streaming responses, then persists assistant messages and marks user messages as read upon success.

```mermaid
flowchart TD
Start(["Start"]) --> LoadHistory["Load history messages"]
LoadHistory --> FetchUnread["Fetch unread messages"]
FetchUnread --> DetectCont{"Continuation needed?"}
DetectCont --> |Yes| BuildReq["BuildRequest(scenario, task, flags)"]
DetectCont --> |No| BuildReq
BuildReq --> TokenBudget{"ContextWindowTokens known?"}
TokenBudget --> |Yes| Trim["Token-budget trimming<br/>SystemCore > Scenario > Tools > Messages > Memory > Knowledge > ProjectInfo"]
TokenBudget --> |No| Legacy["Legacy mode: include all messages"]
Trim --> CallAI["IAIClient.ChatStreamAsync(request)"]
Legacy --> CallAI
CallAI --> Stream{"Streaming chunks?"}
Stream --> |Yes| PushChunks["Push chunks via IMManager"]
Stream --> |No| FinalResp["Final response"]
PushChunks --> FinalResp
FinalResp --> Persist["Persist assistant message"]
Persist --> MarkRead["Mark user messages as read"]
MarkRead --> End(["End"])
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

### Tool Calls and Execution
- When IAIClient returns assistant messages with tool_calls, ContextManager invokes ToolManager.ExecuteTool with parameters and effective permissions.
- ToolManager validates action permissions, converts JSON elements to native types, executes the tool, records execution to memory, and returns ToolResult.
- Results are posted back to the AI as Tool role messages and streamed to the client via IMManager.

```mermaid
sequenceDiagram
participant Brain as "ContextManager"
participant Tools as "ToolManager"
participant Tool as "ITool"
participant IM as "IMManager"
participant SSE as "SSEHandler"
Brain->>Tools : ExecuteTool(name, params, being, projectId)
Tools->>Tools : ConvertParameters(JsonElement -> native)
Tools->>Tools : IsActionAllowed(tool, action, permissions)
Tools->>Tool : Execute(callerId, convertedParams)
Tool-->>Tools : ToolResult
Tools-->>Brain : ToolResult
Brain->>IM : SendToolUpdateAsync(role=Tool, toolCallId, content)
IM->>SSE : tool_update event
SSE-->>Client : event : tool_update
Brain->>Brain : Append Tool result to context
Brain->>Brain : Continue AI loop
```

**Diagram sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### Real-Time Updates via SSE
- SSEHandler establishes long-lived connections, sends periodic heartbeats, and dispatches events to specific users, channels, or all clients.
- ChatController delegates SSE handling to Router which forwards to SSEHandler.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant IM as "IMManager"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSE(context, userId, channelId)
SSE-->>Client : event : connected
SSE->>SSE : Heartbeat every 15s
IM->>SSE : SendToChannelAsync(channelId, "stream_chunk", chunk)
SSE-->>Client : event : stream_chunk
IM->>SSE : SendToChannelAsync(channelId, "tool_update", update)
SSE-->>Client : event : tool_update
IM->>SSE : SendToChannelAsync(channelId, "message", final)
SSE-->>Client : event : message
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)

### State Synchronization and Read Receipts
- ChatSystem and Session implementations track read receipts per message and participant.
- ContextManager collects unread messages, marks them as read after successful AI processing, ensuring no duplicate processing.

```mermaid
flowchart TD
A["User reads messages"] --> B["MarkMessagesAsRead(ids, readerId)"]
B --> C["Session writes updated ReadBy to storage"]
C --> D["ContextManager.CommitMessagesAsRead()"]
D --> E["Future fetches exclude these messages"]
```

**Diagram sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

**Section sources**
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SingleChatSession.cs](file://src/SiliconLife.Core/Chat/SingleChatSession.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)

## Dependency Analysis
Key dependency relationships:
- Router depends on Controllers and SSEHandler.
- ChatController depends on ChatSystem and SSEHandler.
- IMManager depends on IIMProvider and ChatSystem.
- ContextManager depends on IAIClient, ToolManager, and ChatSystem.
- ToolManager depends on ITool implementations and permission helpers.

```mermaid
graph TB
Router --> ChatController
ChatController --> ChatSystem
ChatController --> SSEHandler
IMManager --> IIMProvider
IMManager --> ChatSystem
ContextManager --> IAIClient
ContextManager --> ToolManager
ContextManager --> ChatSystem
ToolManager --> ToolResult
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [ContextManager.cs](file://src/SiliconLife.Core/AI/ContextManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

## Performance Considerations
- Token-budget trimming reduces context size when IAIClient.ContextWindowTokens is known, preserving most recent messages and prioritizing system/scenario/tool definitions.
- Per-channel message queuing prevents concurrent AI processing and improves throughput predictability.
- SSE heartbeats keep connections alive and detect dead clients promptly.
- Storage access patterns use latest queries and time-based keys to minimize scanning overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and checks:
- Empty ChannelId rejection: IMManager rejects messages without a valid channel ID; verify upstream provider sets ChannelId.
- Queue stalls: If NotifyMessageProcessed is not called, next queued messages will not be processed; ensure AI completion paths invoke notification.
- SSE disconnections: SSEHandler removes clients on write errors; check network stability and server logs.
- Permission denials: ToolManager denies actions based on effective permissions; review ToolActionPermissionConfig and project-level overrides.
- Vision/audio support: IAIClient capabilities influence how multimodal content is handled; confirm SupportsVision/SupportsAudio flags.

**Section sources**
- [IMManager.cs](file://src/SiliconLife.Core/IM/IMManager.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)

## Conclusion
Silicon Life Collective’s data flow integrates web, IM, chat, AI, and tools into a cohesive pipeline. The design emphasizes safe concurrency via per-channel queues, robust persistence with read receipts, flexible context assembly with token budgeting, and real-time feedback through SSE. Tool execution is permissioned and observable, enabling extensible workflows while maintaining security and performance.
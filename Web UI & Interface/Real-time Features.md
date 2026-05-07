# Real-time Features

<cite>
**Referenced Files in This Document**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [DomUpdate.cs](file://src/SiliconLife.App/Web/Component/DomUpdate.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [WebUIProvider.cs (Default)](file://src/SiliconLife.Default/IM/WebUIProvider.cs)
- [WebUIProvider.cs (Fast)](file://src/SiliconLife.Fast/IM/WebUIProvider.cs)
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
This document explains the real-time features and dynamic updates in the project, focusing on:
- Server-Sent Events (SSE) for push notifications and live data streams
- DOM update mechanisms and client-side reactive programming
- Efficient UI updates via a DomUpdate model
- Dynamic script generation using a JsBuilder fluent API
- Examples for real-time dashboards, live chat, and dynamic content
- WebSocket integration patterns, connection management, and fallback strategies
- Performance optimization, memory management, and graceful degradation

## Project Structure
The real-time stack spans server-side SSE handling, client-side EventSource integration, and a DOM update model. Views generate JavaScript dynamically using a typed builder to manage reactive UI updates.

```mermaid
graph TB
subgraph "Server"
SC["ChatController.cs"]
DH["DashboardController.cs"]
SSE["SSEHandler.cs"]
CS["ChatSystem.cs"]
WUIP_D["WebUIProvider.cs (Default)"]
WUIP_F["WebUIProvider.cs (Fast)"]
end
subgraph "Client"
CV["ChatView.cs"]
DV["DashboardView.cs"]
JB["JsBuilder.cs"]
DU["DomUpdate.cs"]
end
SC --> SSE
DH --> SSE
SSE --> CV
SSE --> DV
CV --> JB
DV --> JB
CS --> SSE
WUIP_D --> SSE
WUIP_F --> SSE
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [JsBuilder.cs:473-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L473-L527)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [WebUIProvider.cs (Default):72-110](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L72-L110)
- [WebUIProvider.cs (Fast):38-72](file://src/SiliconLife.Fast/IM/WebUIProvider.cs#L38-L72)

**Section sources**
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)

## Core Components
- SSEHandler: Manages SSE connections, heartbeat, and broadcasting to users/channels. Provides APIs to send events and maintain client lists.
- SSEClient: Encapsulates a single SSE connection, serializing and flushing events to the client.
- DomUpdate: A JSON-serializable model representing DOM update instructions (append/replace/remove/prepend) targeted by a CSS selector.
- JsBuilder: A strongly-typed, fluent JavaScript generator that builds statements, expressions, functions, conditionals, loops, and more without string concatenation.
- ChatView and DashboardView: Generate client-side scripts that connect to SSE, handle events, and update the DOM reactively.
- ChatController and DashboardController: Expose endpoints for SSE and periodic metrics/statistics.
- ChatSystem: Core messaging backbone used by SSE to broadcast history and live updates.
- WebUIProvider (Default/Fast): Integrates SSE and permission queues, initializes router and SSE handler.

**Section sources**
- [SSEHandler.cs:26-261](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L261)
- [SSEHandler.cs:266-326](file://src/SiliconLife.App/Web/SSEHandler.cs#L266-L326)
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)
- [JsBuilder.cs:27-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L527)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [WebUIProvider.cs (Default):72-110](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L72-L110)
- [WebUIProvider.cs (Fast):38-72](file://src/SiliconLife.Fast/IM/WebUIProvider.cs#L38-L72)

## Architecture Overview
The real-time pipeline:
- Clients connect to SSE endpoints via EventSource.
- Server routes requests to SSEHandler, which maintains a list of SSEClient connections.
- ChatSystem and controllers feed SSEHandler with events (history, messages, streaming chunks, tool results, permissions).
- Clients receive events and apply DOM updates via generated scripts.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Controller as "ChatController.cs"
participant Router as "Router"
participant SSE as "SSEHandler.cs"
participant ChatSys as "ChatSystem.cs"
Browser->>Controller : GET /api/chat/stream?channelId=...
Controller->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : HandleSSERequest(...)
SSE-->>Browser : Connected (initial SSE handshake)
ChatSys-->>SSE : history/message/stream/tool/permission events
SSE-->>Browser : event : history/data
Browser-->>Browser : JsBuilder-generated handlers update DOM
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)

## Detailed Component Analysis

### SSE Implementation and Heartbeat
- SSEHandler sets up a keep-alive timer to emit heartbeat events and clean closed connections.
- HandleSSERequest configures SSE headers, registers the client, writes an initial connected message, and keeps the stream alive until closure.
- SendToUserAsync, SendToChannelAsync, and SendToAllAsync broadcast events to targeted audiences.
- SSEClient serializes JSON and flushes to the output stream; closes cleanly on errors.

```mermaid
flowchart TD
Start(["HandleSSERequest"]) --> Headers["Set SSE headers<br/>Cache-Control: no-cache<br/>Access-Control-Allow-Origin: *"]
Headers --> Register["Register SSEClient"]
Register --> Connected["Write ': connected'"]
Connected --> Loop{"Client alive?"}
Loop --> |Yes| Heartbeat["Send 'heartbeat' event"]
Heartbeat --> Loop
Loop --> |No| Cleanup["RemoveClient and notify OnDisconnected"]
Cleanup --> End(["Close connection"])
```

**Diagram sources**
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

**Section sources**
- [SSEHandler.cs:37-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L37-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:266-326](file://src/SiliconLife.App/Web/SSEHandler.cs#L266-L326)

### DOM Update Model (DomUpdate)
DomUpdate encapsulates a lightweight update instruction:
- Target: CSS selector identifying the DOM node to update
- Action: append | replace | remove | prepend
- Html: HTML payload for the operation

```mermaid
classDiagram
class DomUpdate {
+string Target
+string Action
+string Html
+ToJson() string
+Append(target, html) DomUpdate
+Replace(target, html) DomUpdate
+Remove(target) DomUpdate
+Prepend(target, html) DomUpdate
}
```

**Diagram sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

**Section sources**
- [DomUpdate.cs:21-100](file://src/SiliconLife.App/Web/Component/DomUpdate.cs#L21-L100)

### JsBuilder: Fluent JavaScript Generation
JsBuilder provides a strongly-typed, composable way to generate JavaScript:
- Base AST nodes: JsIdent, JsString, JsNumber, JsBool, JsNull, JsArrayLiteral, JsObj, JsCall, JsFuncCall, JsIndex, JsPropAccess, JsBinOp, JsUnaryOp, JsParen, JsTernary, JsIf, JsSwitch, JsBlock, JsConst, JsLet, JsAssign, JsReturn, JsExprStmt, JsFuncDecl, JsArrowFunc, JsRegex, JsBreak, JsFor, JsWhile
- Helpers: Js and JsSyntaxExtensions expose fluent builders and statement helpers
- Benefits: avoids string concatenation, supports debugging/tracing via callback forms, and enforces correctness

```mermaid
classDiagram
class JsSyntax {
+Build() string
+Prop(property) JsPropAccess
+Call(method, args) JsCall
+Index(index) JsIndex
+Op(op, right) JsBinOp
+Not() JsUnaryOp
}
class JsIdent
class JsString
class JsNumber
class JsBool
class JsNull
class JsArrayLiteral
class JsObj
class JsCall
class JsFuncCall
class JsIndex
class JsPropAccess
class JsBinOp
class JsUnaryOp
class JsParen
class JsTernary
class JsIf
class JsSwitch
class JsBlock
class JsConst
class JsLet
class JsAssign
class JsReturn
class JsExprStmt
class JsFuncDecl
class JsArrowFunc
class JsRegex
class JsBreak
class JsFor
class JsWhile
class Js
JsSyntax <|-- JsIdent
JsSyntax <|-- JsString
JsSyntax <|-- JsNumber
JsSyntax <|-- JsBool
JsSyntax <|-- JsNull
JsSyntax <|-- JsArrayLiteral
JsSyntax <|-- JsObj
JsSyntax <|-- JsCall
JsSyntax <|-- JsFuncCall
JsSyntax <|-- JsIndex
JsSyntax <|-- JsPropAccess
JsSyntax <|-- JsBinOp
JsSyntax <|-- JsUnaryOp
JsSyntax <|-- JsParen
JsSyntax <|-- JsTernary
JsSyntax <|-- JsIf
JsSyntax <|-- JsSwitch
JsSyntax <|-- JsBlock
JsSyntax <|-- JsConst
JsSyntax <|-- JsLet
JsSyntax <|-- JsAssign
JsSyntax <|-- JsReturn
JsSyntax <|-- JsExprStmt
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
JsSyntax <|-- JsRegex
JsSyntax <|-- JsBreak
JsSyntax <|-- JsFor
JsSyntax <|-- JsWhile
Js --> JsSyntax
```

**Diagram sources**
- [JsBuilder.cs:27-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L527)

**Section sources**
- [JsBuilder.cs:15-22](file://src/SiliconLife.App/Web/JsBuilder.cs#L15-L22)
- [JsBuilder.cs:27-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L527)

### Client-Side Reactive Updates (ChatView)
ChatView generates JavaScript to:
- Connect to SSE using EventSource
- Listen to multiple event types: history, message, streaming, tool, permission
- Apply DOM updates via generated handlers and manage loading indicators
- Maintain message cache and streaming buffers

```mermaid
sequenceDiagram
participant UI as "ChatView.js"
participant ES as "EventSource"
participant SSE as "SSEHandler.cs"
participant DOM as "DOM"
UI->>ES : new EventSource("/api/chat/stream?channelId=...")
ES-->>UI : open
SSE-->>ES : event : history/data
UI->>UI : handleHistory(data)
UI->>DOM : render messages and hide loading
SSE-->>ES : event : message/data
UI->>UI : handleMessage(data)
UI->>DOM : appendMessage(...)
SSE-->>ES : event : tool/data
UI->>UI : handleTool(data)
UI->>DOM : insertAdjacentHTML(...) or updateToolResult(...)
ES-->>UI : error/close
UI->>UI : setTimeout(connectSSE, 3000)
```

**Diagram sources**
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [ChatView.cs:1173-1188](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1173-L1188)
- [ChatView.cs:1214-1249](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1214-L1249)
- [ChatView.cs:1251-1313](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1313)
- [ChatView.cs:1315-1349](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1315-L1349)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [ChatView.cs:1173-1188](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1173-L1188)
- [ChatView.cs:1214-1249](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1214-L1249)
- [ChatView.cs:1251-1313](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1251-L1313)
- [ChatView.cs:1315-1349](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1315-L1349)

### Real-time Dashboard (DashboardView)
DashboardView generates periodic updates for statistics and charts:
- updateStats fetches /api/dashboard/stats every 5 seconds
- updateChart fetches /api/dashboard/metrics every 10 seconds
- Draws SVG bars for message frequency

```mermaid
flowchart TD
Start(["onload"]) --> Stats["setInterval(updateStats, 5000)"]
Start --> Chart["setInterval(updateChart, 10000)"]
Stats --> FetchStats["fetch('/api/dashboard/stats') -> json"]
FetchStats --> UpdateStats["Update #being-count, #active-beings, #uptime, #memory"]
Chart --> FetchMetrics["fetch('/api/dashboard/metrics') -> json"]
FetchMetrics --> ClearSVG["Clear SVG container"]
ClearSVG --> DrawBars["Draw bars for each metric"]
```

**Diagram sources**
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [DashboardController.cs:59-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L59-L92)

**Section sources**
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [DashboardController.cs:59-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L59-L92)

### SSE Event Broadcasting and History
- ChatController exposes /api/chat/stream and delegates to Router/SSEHandler.
- SSEHandler can send history to a newly connected client and dispatch events to users/channels.
- ChatSystem provides session/message management used by SSE to serialize and send structured data.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ChatCtrl as "ChatController.cs"
participant Router as "Router"
participant SSE as "SSEHandler.cs"
participant ChatSys as "ChatSystem.cs"
Client->>ChatCtrl : GET /api/chat/stream?channelId=...
ChatCtrl->>Router : HandleSSE(ctx, userId, channelId)
Router->>SSE : HandleSSERequest(ctx, userId, channelId)
SSE-->>Client : " : connected"
SSE->>ChatSys : Get messages for history
ChatSys-->>SSE : List<ChatMessage>
SSE-->>Client : event : history { messages : [...] }
ChatSys-->>SSE : Live events (message/tool/permission)
SSE-->>Client : event : message/data
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:184-215](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L215)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs:184-215](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L215)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)

### WebSocket Integration Patterns and Fallback Strategies
- Current implementation uses SSE via EventSource. There is no WebSocket server code in the referenced files.
- Recommended fallback strategy:
  - Detect EventSource support; if unavailable, poll REST endpoints for updates.
  - For environments blocking SSE, implement a polling loop against /api/chat/history or similar endpoints.
  - Graceful degradation: render static content and retry logic with exponential backoff.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- Server-side:
  - ChatController depends on Router and SSEHandler to establish SSE connections.
  - SSEHandler depends on ChatSystem for history and on WebUIProvider for initialization and permission queue.
  - WebUIProvider initializes SSEHandler and registers event handlers for client lifecycle.
- Client-side:
  - ChatView and DashboardView depend on JsBuilder to generate reactive scripts.
  - DOM updates are applied by generated handlers listening to SSE events.

```mermaid
graph LR
ChatController["ChatController.cs"] --> SSEHandler["SSEHandler.cs"]
DashboardController["DashboardController.cs"] --> SSEHandler
SSEHandler --> ChatSystem["ChatSystem.cs"]
WebUIProvider_Default["WebUIProvider.cs (Default)"] --> SSEHandler
WebUIProvider_Fast["WebUIProvider.cs (Fast)"] --> SSEHandler
ChatView["ChatView.cs"] --> JsBuilder["JsBuilder.cs"]
DashboardView["DashboardView.cs"] --> JsBuilder
ChatView --> SSEHandler
DashboardView --> SSEHandler
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [WebUIProvider.cs (Default):72-110](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L72-L110)
- [WebUIProvider.cs (Fast):38-72](file://src/SiliconLife.Fast/IM/WebUIProvider.cs#L38-L72)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [JsBuilder.cs:473-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L473-L527)

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatSystem.cs:20-35](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L20-L35)
- [WebUIProvider.cs (Default):72-110](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L72-L110)
- [WebUIProvider.cs (Fast):38-72](file://src/SiliconLife.Fast/IM/WebUIProvider.cs#L38-L72)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- [JsBuilder.cs:473-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L473-L527)

## Performance Considerations
- SSE efficiency:
  - Use targeted channels to minimize broadcast overhead.
  - Batch small updates when possible; leverage DomUpdate actions to reduce DOM thrash.
- Client-side:
  - Debounce frequent DOM updates; coalesce multiple small changes into a single render pass.
  - Avoid unnecessary reflows by batching DOM reads/writes.
- Memory management:
  - Limit message cache sizes; trim older entries when exceeding thresholds.
  - Dispose timers and close EventSource connections on navigation or route changes.
- Backpressure:
  - Throttle high-frequency events (e.g., token counters) to reduce UI churn.
- Graceful degradation:
  - Fallback to polling with exponential backoff when SSE is blocked.
  - Render skeleton UI while fetching initial history.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- SSE connection drops:
  - Verify heartbeat events are received; inspect server logs for exceptions during SendEvent.
  - Confirm Access-Control-Allow-Origin and Cache-Control headers are set.
- Client not receiving events:
  - Ensure EventSource URL includes a valid channelId.
  - Check browser console for CORS or network errors.
- DOM not updating:
  - Confirm the generated handlers attach listeners for the expected event types.
  - Verify selectors match actual DOM nodes and DomUpdate.Target values.
- Permission prompts:
  - WebUIProvider triggers permission queue on client connect; ensure queue handlers are wired in the client.

**Section sources**
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [ChatView.cs:1139-1171](file://src/SiliconLife.App/Web/Views/ChatView.cs#L1139-L1171)
- [WebUIProvider.cs (Default):72-110](file://src/SiliconLife.Default/IM/WebUIProvider.cs#L72-L110)

## Conclusion
The project implements a robust real-time architecture centered on SSE for low-latency updates. Server-side SSEHandler coordinates with ChatSystem and controllers to deliver history and live events. Client-side views use JsBuilder to generate reactive scripts that listen to SSE and apply DOM updates via DomUpdate. Periodic dashboard endpoints complement live updates for static metrics. While WebSocket is not present in the referenced code, the SSE-based design provides a solid foundation for real-time collaboration and monitoring.

## Appendices
- Example use cases:
  - Real-time dashboards: Use periodic fetch intervals and SVG rendering for charts.
  - Live chat: Connect via EventSource, handle multiple event types, and maintain message/tool UI states.
  - Dynamic content: Generate scripts with JsBuilder to react to SSE events and update DOM efficiently.

[No sources needed since this section provides general guidance]
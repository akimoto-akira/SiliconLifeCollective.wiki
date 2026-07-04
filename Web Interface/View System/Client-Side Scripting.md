# Client-Side Scripting

<cite>
**Referenced Files in This Document**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [HelpView.cs](file://src/SiliconLife.App/Web/Views/HelpView.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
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
This document explains the client-side JavaScript integration and real-time communication patterns used by the application. It focuses on:
- The JsBuilder class for generating safe, structured JavaScript code from C#.
- Inline script injection and dynamic script loading patterns used by views.
- Server-Sent Events (SSE) for real-time updates from server to client.
- Practical guidance for implementing interactive features, handling user events, managing asynchronous operations, and optimizing performance.
- Security considerations for client-side execution and XSS prevention strategies.

The goal is to help developers understand how server-generated JavaScript is composed, injected, and executed, and how the client communicates with the server using SSE and REST APIs.

## Project Structure
The relevant parts of the web stack are organized as follows:
- Views generate HTML and inject JavaScript via JsBuilder and CssBuilder.
- Controllers handle HTTP requests and route SSE connections.
- SSEHandler manages persistent server-to-client event streams.
- WebSecurity provides IP filtering and attributes for code browsing.

```mermaid
graph TB
subgraph "Server"
CC["ChatController"]
SH["SSEHandler"]
JSB["JsBuilder"]
CSSB["CssBuilder"]
WS["WebSecurity"]
end
subgraph "Client"
Browser["Browser"]
SSE["EventSource (SSE)"]
Scripts["Injected Scripts"]
end
CC --> SH
CC --> |Render HTML + JS| Browser
JSB --> |Generate JS| CC
CSSB --> |Generate CSS| CC
SH --> |text/event-stream| SSE
SSE --> |Events| Browser
Scripts --> |API calls| CC
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

## Core Components
- JsBuilder: A strongly-typed DSL for building JavaScript AST-like structures that render to valid JS strings. It enforces design rules such as callback-based parameters and avoids direct string concatenation.
- SSEHandler: Manages SSE connections, heartbeat, broadcasting to users/channels/all, and sending history payloads.
- ChatController: Routes endpoints including SSE streaming (/api/chat/stream), REST APIs for chat operations, and renders pages with generated scripts/styles.
- Views (ChatView, HelpView): Use JsBuilder to compose inline scripts and dynamically load third-party libraries when needed.
- CssBuilder: Generates CSS programmatically, supports variables, keyframes, media queries, and inline styles.
- WebSecurity: Provides IP allow/deny lists and configuration loading; also exposes a code browser utility for introspection.

Key responsibilities:
- Code generation safety and correctness (JsBuilder).
- Real-time push delivery (SSEHandler).
- Request routing and page rendering (ChatController).
- UI composition and script injection (Views).
- Styling generation (CssBuilder).
- Access control and introspection (WebSecurity).

**Section sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [HelpView.cs](file://src/SiliconLife.App/Web/Views/HelpView.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

## Architecture Overview
The system uses a hybrid approach:
- Server-rendered HTML with embedded or dynamically loaded JavaScript.
- SSE for real-time updates from server to client.
- REST APIs for request/response interactions.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Controller as "ChatController"
participant SSE as "SSEHandler"
participant View as "ChatView"
participant JS as "JsBuilder"
Client->>Controller : GET /chat
Controller->>View : Render(vm)
View->>JS : Build inline scripts
JS-->>View : Generated JS
View-->>Controller : HTML + <script>
Controller-->>Client : 200 OK (HTML)
Client->>Controller : GET /api/chat/stream?channelId=...
Controller->>SSE : HandleSSERequest(userId, channelId)
SSE-->>Client : text/event-stream (heartbeat, events)
Client->>Controller : POST /api/chat/send
Controller-->>Client : JSON { success }
SSE-->>Client : event : message (real-time update)
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

## Detailed Component Analysis

### JsBuilder: Type-Safe JavaScript Generation
JsBuilder defines an abstract base JsSyntax and concrete nodes for identifiers, literals, expressions, statements, and control flow. It includes helper methods to build property access, method calls, indexing, binary/unary operators, ternary expressions, blocks, functions, loops, and more. Static factory methods under Js provide concise builders.

Design highlights:
- Callback-based parameterization ensures lazy evaluation and better debugging/tracing.
- String escaping for JsString prevents malformed output.
- Identifier validation guards against invalid keys in object literals.
- Arrow function body handling wraps object literals to avoid parsing ambiguities.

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
class JsProp
class JsCall
class JsFuncCall
class JsBinOp
class JsUnaryOp
class JsParen
class JsTernary
class JsIndex
class JsPropAccess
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
class JsFor
class JsWhile
class JsNew
class JsBreak
JsIdent --|> JsSyntax
JsString --|> JsSyntax
JsNumber --|> JsSyntax
JsBool --|> JsSyntax
JsNull --|> JsSyntax
JsArrayLiteral --|> JsSyntax
JsObj --|> JsSyntax
JsProp --|> JsSyntax
JsCall --|> JsSyntax
JsFuncCall --|> JsSyntax
JsBinOp --|> JsSyntax
JsUnaryOp --|> JsSyntax
JsParen --|> JsSyntax
JsTernary --|> JsSyntax
JsIndex --|> JsSyntax
JsPropAccess --|> JsSyntax
JsIf --|> JsSyntax
JsSwitch --|> JsSyntax
JsBlock --|> JsSyntax
JsConst --|> JsSyntax
JsLet --|> JsSyntax
JsAssign --|> JsSyntax
JsReturn --|> JsSyntax
JsExprStmt --|> JsSyntax
JsFuncDecl --|> JsSyntax
JsArrowFunc --|> JsSyntax
JsRegex --|> JsSyntax
JsFor --|> JsSyntax
JsWhile --|> JsSyntax
JsNew --|> JsSyntax
JsBreak --|> JsSyntax
```

**Diagram sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

Usage patterns:
- Building functions and statements via Js.Func, Js.Block, Js.Const, Js.Let, Js.Assign, Js.Return.
- Composing expressions with Js.Id, Js.Str, Js.Num, Js.Bool, Js.Null, Js.Op, Js.Not, Js.Ternary.
- Control flow with Js.If, Js.Switch, Js.For, Js.While.
- Method invocation via Js.Call and Js.Invoke.

Best practices:
- Prefer Js.Arrow with Js.Block for multi-statement bodies.
- Use Js.Obj.Prop for object construction with validated keys.
- Avoid raw string concatenation; use Js.String for proper escaping.

**Section sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)

### Inline Script Injection and Dynamic Loading
Views embed generated scripts into pages and conditionally load external libraries at runtime.

Patterns observed:
- ChatView composes inline functions like showLoading/hideLoading and message handlers using JsBuilder, then attaches them to global scope for HTML event bindings.
- HelpView demonstrates dynamic loading of third-party libraries (e.g., marked.js) by creating a script element, setting src, attaching onload, and appending to head only if the library is not already present.

Implementation notes:
- Conditional checks guard against double-loading.
- onload callbacks ensure dependent logic runs after library availability.
- Event handlers are attached to DOM elements via onclick/onchange attributes defined in view markup.

**Section sources**
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [HelpView.cs](file://src/SiliconLife.App/Web/Views/HelpView.cs)

### SSE Handler: Real-Time Updates
SSEHandler maintains a list of connected clients, sends periodic heartbeats, and routes events to specific users, channels, or all clients. It serializes payloads using camelCase naming and writes formatted SSE messages to the response stream.

Key behaviors:
- Heartbeat timer broadcasts timestamp events at intervals.
- SendToUserAsync/SendToChannelAsync/SendToAllAsync fan out events safely with error isolation.
- SendHistoryAsync prepares enriched history data and session member info before sending.
- Connection lifecycle managed via OnConnected/OnDisconnected events and Dispose cleanup.

```mermaid
flowchart TD
Start([HandleSSERequest]) --> SetHeaders["Set headers<br/>text/event-stream, no-cache, keep-alive"]
SetHeaders --> AddClient["Create SSEClient and add to list"]
AddClient --> WriteInit["Write init line ': connected'"]
WriteInit --> Loop{"IsClosed or disposed?"}
Loop --> |No| Delay["Task.Delay(100ms)"]
Delay --> Loop
Loop --> |Yes| RemoveClient["Remove client and trigger OnDisconnected"]
RemoveClient --> End([Exit])
```

**Diagram sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

Integration points:
- ChatController.HandleSSE delegates to Router.HandleSSE, which ultimately invokes SSEHandler to manage the connection.
- Clients connect to /api/chat/stream with optional channelId query parameter.

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### WebSocket Integration Patterns
There is no explicit WebSocket implementation in the analyzed files. The project uses SSE for server-to-client streaming. If bidirectional communication is required, consider adding a WebSocket handler alongside SSE for scenarios needing client-initiated streams or full-duplex messaging.

Recommendations:
- Keep SSE for simple server pushes (e.g., chat updates).
- Introduce WebSocket for advanced use cases requiring client-initiated streams or low-latency bidirectional channels.
- Ensure consistent authentication and channel scoping across both protocols.

[No sources needed since this section provides general guidance]

### Client-Server Communication Protocols
REST endpoints exposed by ChatController:
- GET /chat: Renders the chat page with generated scripts and styles.
- GET /api/chat/stream: Establishes SSE connection for real-time updates.
- GET /api/chat/conversations: Returns conversation list metadata.
- GET /api/chat/messages: Retrieves recent messages for a being/session.
- GET /api/chat/history: Loads historical messages for a session.
- POST /api/chat/send: Submits a new message to a channel.
- POST /api/chat/stop: Cancels ongoing AI processing for a channel.
- POST /api/chat/upload: Accepts file uploads via multipart/form-data or local path references.

Data contracts:
- Messages include identifiers, sender info, content, timestamps, roles, tool call metadata, and mention lists.
- Upload responses include success flags, file names, sizes, and source type indicators.

Error handling:
- Controllers return JSON with error fields on exceptions or invalid inputs.
- SSE errors are logged and disconnected clients are removed gracefully.

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### Interactive Features and User Events
Common patterns:
- Button clicks trigger functions like sendMessage(), stopThinking(), toggleMentionFilter(), uploadFile().
- File selection uses onchange handlers to open dialogs or initiate uploads.
- Status badges update based on being activity states.

Implementation tips:
- Centralize event handlers in generated functions to reduce inline onclick clutter.
- Debounce frequent actions (e.g., typing) to minimize API calls.
- Use queue indicators to reflect pending operations.

**Section sources**
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)

### Managing Asynchronous Operations
Guidelines:
- For SSE-driven updates, maintain a single EventSource instance per session/channel and handle reconnection logic on the client.
- For REST calls, implement retry with exponential backoff and cancellation tokens where possible.
- Show loading indicators during long-running operations and hide them upon completion or failure.

**Section sources**
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

### Optimizing JavaScript Performance
Recommendations:
- Minimize DOM mutations by batching updates and using efficient selectors.
- Leverage CSS classes for state changes rather than inline style manipulation.
- Use lazy loading for heavy libraries (as demonstrated in HelpView).
- Avoid unnecessary reflows by separating read/write operations.

[No sources needed since this section provides general guidance]

### Security Considerations and XSS Prevention
Practices implemented:
- JsString escapes special characters to prevent malformed or unsafe output.
- Object property keys are validated to ensure identifier safety.
- SSE payloads are serialized with controlled naming policies.
- WebSecurity supports IP allow/deny lists and can be configured via settings.

Additional recommendations:
- Always sanitize user-provided content before rendering in the DOM.
- Use Content Security Policy (CSP) headers to restrict script sources.
- Validate and limit file upload sizes and types on the server side.
- Avoid eval or dynamic code execution from untrusted input.

**Section sources**
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

## Dependency Analysis
High-level dependencies among components:
- ChatController depends on ChatSystem, BeingManager, SkinManager, and Router for business logic and routing.
- ChatView depends on JsBuilder and CssBuilder to generate scripts and styles.
- SSEHandler depends on logging and serialization utilities.
- WebSecurity provides configuration-driven access control.

```mermaid
graph TB
CC["ChatController"] --> CS["ChatSystem"]
CC --> BM["BeingManager"]
CC --> SM["SkinManager"]
CC --> RT["Router"]
CC --> CV["ChatView"]
CV --> JSB["JsBuilder"]
CV --> CSSB["CssBuilder"]
CC --> SH["SSEHandler"]
SH --> LOG["Logging"]
WS["WebSecurity"] --> CFG["Config"]
```

**Diagram sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

## Performance Considerations
- Prefer server-side rendering with minimal client-side computation for initial loads.
- Use SSE for incremental updates instead of polling.
- Cache static assets and leverage CDN for third-party libraries.
- Implement pagination or virtual scrolling for large message histories.
- Monitor memory usage and clean up event listeners on navigation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- SSE disconnections: Check heartbeat logs and ensure clients handle reconnects. Verify network stability and CORS headers.
- Missing libraries: Confirm dynamic loading conditions and onload callbacks execute correctly.
- Upload failures: Validate multipart parsing, boundary extraction, and file size limits. Review sanitization and storage paths.
- Permission dialogs: Ensure permission request payloads are well-formed and UI reflects allowed/denied states.

Operational tips:
- Enable detailed logging around SSE send/receive paths.
- Inspect generated JavaScript for syntax errors using browser dev tools.
- Test edge cases for empty sessions, missing members, and malformed inputs.

**Section sources**
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)

## Conclusion
The application employs a robust pattern for client-side scripting and real-time communication:
- JsBuilder ensures safe, maintainable JavaScript generation.
- Views integrate generated scripts and dynamically load dependencies.
- SSEHandler delivers reliable server-to-client updates with heartbeat and error resilience.
- ChatController orchestrates routing, rendering, and API endpoints.
Adhering to security best practices and performance guidelines will further strengthen the user experience and system reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- GET /chat: Renders chat interface with embedded scripts/styles.
- GET /api/chat/stream: Establishes SSE for real-time updates.
- GET /api/chat/conversations: Lists conversations with last message and time.
- GET /api/chat/messages: Retrieves recent messages for a being.
- GET /api/chat/history: Loads historical messages for a session.
- POST /api/chat/send: Sends a message to a channel.
- POST /api/chat/stop: Stops AI thinking for a channel.
- POST /api/chat/upload: Handles file uploads via multipart or local path reference.

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### Data Models Overview
- ChatMessage: Includes id, senderId, content, role, timestamp, toolCallsJson, toolCallId, mentionedIds, and token metrics.
- SessionMemberInfo: Contains id and name for session participants.
- Upload responses: Include success flag, fileName, fileSize, and isLocalPath indicator.

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
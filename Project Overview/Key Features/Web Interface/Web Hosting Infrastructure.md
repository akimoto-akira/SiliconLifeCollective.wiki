# Web Hosting Infrastructure

<cite>
**Referenced Files in This Document**
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [ChatViewModel.cs](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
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
This document describes the Web Hosting Infrastructure responsible for serving the Silicon Life Collective web interface. It covers the WebHost implementation, HTTP listener management, server lifecycle, request routing, response generation, connection management, and the Server-Sent Events (SSE) subsystem for real-time communication. It also documents security mechanisms, authentication handling, and integration with controllers and real-time features.

## Project Structure
The web hosting stack is organized around a small set of cohesive components:
- WebHost: HTTP listener and server lifecycle management
- Router: Route matching and controller dispatch
- Controller: Base controller with rendering helpers
- SSEHandler: Real-time SSE connection management and broadcasting
- WebSecurity: IP allow/deny lists and configuration-driven security
- Program: Application bootstrap and service registration

```mermaid
graph TB
Program["Program<br/>Bootstrap & Services"] --> WebHost["WebHost<br/>HTTP Listener"]
WebHost --> Router["Router<br/>Route Matching"]
Router --> Controller["Controller Base<br/>Render Helpers"]
Controller --> ChatController["ChatController<br/>SSE & Chat APIs"]
Controller --> DashboardController["DashboardController<br/>Stats & Metrics"]
Controller --> InitController["InitController<br/>First-Time Setup"]
Router --> SSEHandler["SSEHandler<br/>Real-time Events"]
WebHost --> WebSecurity["WebSecurity<br/>IP Allow/Deny"]
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:39-182](file://src/SiliconLife.Default/Web/WebHost.cs#L39-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

**Section sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:39-182](file://src/SiliconLife.Default/Web/WebHost.cs#L39-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Core Components
- WebHost: Creates and manages an HttpListener, starts/stops the server, and delegates requests to Router. Supports intranet binding and graceful shutdown.
- Router: Registers routes for controllers, matches incoming requests, and dispatches to appropriate controller instances with extracted parameters. Also handles SSE routing via a shared SSEHandler instance.
- Controller: Base class providing rendering helpers (HTML, JSON, text), cookies, headers, redirects, and request body parsing.
- SSEHandler: Manages SSE connections, heartbeat, broadcasting to users/channels/all, and client lifecycle.
- WebSecurity: Implements IP allow/deny lists and loads configuration for security enforcement.

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Architecture Overview
The system follows a simple request-response architecture with a central Router delegating to controllers. SSE is integrated through Router and SSEHandler to enable real-time updates without polling.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant SSE as "SSEHandler"
Client->>Host : HTTP Request
Host->>Router : HandleRequest(context)
alt SSE Endpoint
Router->>SSE : HandleSSE(context, userId, channelId)
SSE->>Client : text/event-stream
else Regular Route
Router->>Ctrl : new Controller().Handle()
Ctrl-->>Client : HTML/JSON/Redirect
end
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### WebHost: HTTP Listener and Lifecycle
WebHost encapsulates the HTTP server:
- Starts an HttpListener bound to localhost or all interfaces depending on configuration
- Accepts connections asynchronously and spawns per-request tasks
- Delegates to Router.HandleRequest and handles exceptions by sending 500 responses
- Supports graceful shutdown with cancellation and resource cleanup

```mermaid
flowchart TD
Start(["StartAsync"]) --> Bind["Bind HttpListener prefix"]
Bind --> Listen["listener.Start()"]
Listen --> Loop["ListenAsync loop"]
Loop --> Accept["GetContextAsync()"]
Accept --> Dispatch["HandleRequestAsync(context)"]
Dispatch --> RouterHandle["router.HandleRequest(context)"]
RouterHandle --> Done(["Done"])
Loop --> |Cancelled| Stop(["StopAsync"])
Stop --> Close["listener.Stop()/Close()"]
Close --> Dispose(["Dispose"])
```

**Diagram sources**
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [WebHost.cs:99-123](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L123)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)

### Router: Request Routing and Controller Dispatch
Router:
- Registers routes for controllers with HTTP method and path patterns
- Matches requests by method and path, extracting parameters from path segments
- Instantiates controllers via factories and invokes Handle()
- Handles SSE routing via a shared SSEHandler instance
- Enforces first-run initialization redirect and static file detection

```mermaid
classDiagram
class Router {
-Dictionary~string, Func~Controller~~ controllers
-SSEHandler sharedSSEHandler
-bool isInitialized
+RegisterControllers()
+RegisterController(factory, path, method)
+HandleRequest(context)
+HandleSSE(context, userId, channelId)
+SetSharedSSEHandler(handler)
+SetInitialized(flag)
}
class Controller {
<<abstract>>
#SetContext(context, parameters)
+Handle()
#RenderHtml(html, statusCode)
#RenderJson(obj, statusCode)
#RenderText(text, contentType, statusCode)
#Redirect(location, statusCode)
#GetQueryValue(key, default)
#GetRequestBody()
#GetJsonBody~T~()
#SetCookie(name, value, expires)
#GetCookie(name)
#SetHeader(name, value)
#SetStatusCode(code)
#IsAjaxRequest()
#GetClientIp()
}
Router --> Controller : "instantiates"
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)

### Controller Base: Rendering and Utilities
Controller provides:
- Response helpers for HTML, JSON, text, redirects
- Request parsing for query strings and JSON bodies
- Cookie and header manipulation
- Client IP detection and AJAX detection

```mermaid
classDiagram
class Controller {
<<abstract>>
-HttpListenerContext Context
-Dictionary~string, string~ Parameters
+SetContext(context, parameters)
+Handle()
#RenderHtml(html, statusCode)
#RenderJson(obj, statusCode)
#RenderText(text, contentType, statusCode)
#Redirect(location, statusCode)
#GetQueryValue(key, default)
#GetRequestBody()
#GetJsonBody~T~()
#SetCookie(name, value, expires)
#GetCookie(name)
#SetHeader(name, value)
#SetStatusCode(code)
#IsAjaxRequest()
#GetClientIp()
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### SSEHandler: Real-Time Communication
SSEHandler:
- Manages SSEClient connections with thread-safe client list and heartbeat timer
- Supports broadcasting to user, channel, or all clients
- Sends history to a specific client
- Emits connect/disconnect events

```mermaid
classDiagram
class SSEHandler {
-SSEClient[] clients
-object lock
-Timer heartbeatTimer
+OnConnected(event)
+OnDisconnected(event)
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendToAllAsync(eventType, data)
+SendHistoryAsync(client, messages, requestUserId)
+ClientCount : int
+GetClient(userId) : SSEClient
+Dispose()
}
class SSEClient {
+Guid UserId
+Guid? ChannelId
+SendEvent(eventType, data)
+SendEventAsync(eventType, data)
+Close()
+IsClosed : bool
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)

**Section sources**
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)

### WebSecurity: Access Control
WebSecurity:
- Maintains allow/deny IP sets
- Supports blacklist vs whitelist mode
- Loads configuration for enabling and populating allow/deny lists

```mermaid
classDiagram
class WebSecurity {
-HashSet~string~ allowedIPs
-HashSet~string~ deniedIPs
-object lock
-bool useBlacklist
+IsEnabled : bool
+SetBlacklistMode(blacklist)
+AddAllowedIP(ip)
+AddDeniedIP(ip)
+RemoveAllowedIP(ip)
+RemoveDeniedIP(ip)
+ClearAllowedIPs()
+ClearDeniedIPs()
+IsAllowed(ip) bool
+GetAllowedIPs() IReadOnlyList~string~
+GetDeniedIPs() IReadOnlyList~string~
+LoadFromConfig(config)
}
```

**Diagram sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

### Controllers Integration
Controllers integrate with the hosting infrastructure:
- ChatController: Renders chat UI, exposes SSE endpoint, and provides chat APIs
- DashboardController: Renders dashboard and exposes stats/metrics endpoints
- InitController: Handles first-time initialization and redirects

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant SSE as "SSEHandler"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>ChatCtrl : Handle()
ChatCtrl->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : HandleSSERequest(...)
SSE-->>Client : text/event-stream
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [DashboardController.cs:18-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L93)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)

### Frontend Integration and Views
The frontend is rendered server-side using H, CssBuilder, and JsBuilder:
- H: HTML builder DSL
- CssBuilder: CSS builder with variables and keyframes
- JsBuilder: JavaScript AST builder for dynamic scripts

```mermaid
classDiagram
class H {
+Create(tagName, children)
+Div(children)
+Attr(name, value)
+Class(className)
+Build() string
}
class CssBuilder {
+Selector(selector)
+Property(name, value)
+EndSelector()
+Keyframes(name, configure)
+Build() string
}
class JsBuilder {
+JsObj()
+JsFuncDecl()
+JsArrowFunc()
+Build() string
}
ChatView --> H : "renders"
ChatView --> CssBuilder : "styles"
ChatView --> JsBuilder : "scripts"
```

**Diagram sources**
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ChatView.cs:20-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L30)

**Section sources**
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ChatView.cs:20-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L30)
- [ChatViewModel.cs:16-40](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L40)

## Dependency Analysis
The following diagram shows key dependencies among components:

```mermaid
graph TB
Program["Program"] --> WebHost
Program --> Router
Program --> SSEHandler
Program --> WebSecurity
WebHost --> Router
Router --> Controller
Controller --> ChatController
Controller --> DashboardController
Controller --> InitController
Router --> SSEHandler
ChatController --> SSEHandler
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:39-182](file://src/SiliconLife.Default/Web/WebHost.cs#L39-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)

**Section sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:39-182](file://src/SiliconLife.Default/Web/WebHost.cs#L39-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)

## Performance Considerations
- Concurrency: WebHost accepts requests asynchronously and runs HandleRequestAsync in separate tasks, allowing concurrent request processing without blocking the listener loop.
- SSE Scalability: SSEHandler maintains a thread-safe client list and uses a heartbeat timer. Broadcasting loops iterate over copies of the client list to minimize lock contention.
- Resource Management: Proper disposal of HttpListener and SSE resources during shutdown prevents socket leaks and ensures clean termination.
- Static File Handling: Router avoids unnecessary work for static assets by detecting extensions early, reducing overhead for asset-heavy pages.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Port Binding Failures: If the server fails to start, ensure administrative privileges or reserve the port using the platform’s netsh reservation mechanism. The host logs a guidance message on failure.
- Graceful Shutdown: StopAsync cancels the listener loop and waits for the listener task to complete, preventing abrupt termination.
- SSE Disconnections: SSEHandler removes closed clients and emits disconnect events. Heartbeat helps detect stale connections.
- Initialization Redirects: Router enforces first-run initialization by redirecting unauthenticated or uninitialized requests to the initialization endpoint.

**Section sources**
- [WebHost.cs:51-60](file://src/SiliconLife.Default/Web/WebHost.cs#L51-L60)
- [WebHost.cs:70-97](file://src/SiliconLife.Default/Web/WebHost.cs#L70-L97)
- [SSEHandler.cs:110-118](file://src/SiliconLife.Default/Web/SSEHandler.cs#L110-L118)
- [Router.cs:213-241](file://src/SiliconLife.Default/Web/Router.cs#L213-L241)

## Conclusion
The Web Hosting Infrastructure provides a straightforward, extensible foundation for serving the Silicon Life Collective web interface. WebHost manages the HTTP listener and lifecycle, Router orchestrates request routing and controller dispatch, and SSEHandler enables real-time communication. Security and initialization flows are integrated cleanly, and the frontend rendering pipeline leverages a composable HTML/CSS/JS builder system. Together, these components support scalable, maintainable web functionality suitable for interactive chat and dashboard experiences.
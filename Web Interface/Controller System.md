# Controller System

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the Controller System architecture used by the web server. It covers the abstract Controller base class with HTTP context management, request/response handling, and utility methods; the Router implementation for URL pattern matching and controller dispatching; the WebHost configuration for server startup, port binding, and middleware-like pipeline; HTTP method handling, parameter extraction, cookie management, and status code responses; examples of controller inheritance patterns, route registration, and error handling strategies; and the ControllerActionResult pattern for unified response handling and AJAX request detection.

## Project Structure
The Controller System resides in the SiliconLife.App.Web namespace and consists of:
- Base Controller abstraction and response helpers
- Router for route registration and dispatch
- WebHost for server lifecycle and request handling
- SSEHandler for Server-Sent Events
- Concrete controllers implementing business logic
- Startup orchestration in Program.cs

```mermaid
graph TB
subgraph "Web Layer"
Controller["Controller (abstract)"]
Router["Router"]
WebHost["WebHost"]
SSE["SSEHandler"]
end
subgraph "Controllers"
Dashboard["DashboardController"]
Chat["ChatController"]
Init["InitController"]
About["AboutController"]
System["SystemController"]
end
Program["Program (Startup)"]
Program --> WebHost
Program --> Router
WebHost --> Router
Router --> Controller
Controller --> Dashboard
Controller --> Chat
Controller --> Init
Controller --> About
Controller --> System
Chat --> SSE
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)
- [InitController.cs:24-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L1445)
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [SystemController.cs:24-102](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L102)
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)

## Core Components
- Controller (abstract): Provides HTTP context, request/response accessors, and rendering helpers for HTML, JSON, text, redirects, cookies, headers, status codes, AJAX detection, and client IP extraction.
- Router: Central dispatcher that registers routes (with HTTP method and path patterns), matches incoming requests, and instantiates controllers via factories.
- WebHost: HttpListener-based server that binds to a port, accepts requests, and delegates to Router.
- SSEHandler: Manages Server-Sent Events for real-time updates to clients.
- Concrete Controllers: Implement specific endpoints (e.g., dashboard stats, chat SSE, init form, about page, system shutdown).

Key capabilities:
- Unified response handling via render helpers and ControllerActionResult pattern
- Parameter extraction from URL segments and query strings
- Cookie management and header manipulation
- AJAX detection via X-Requested-With header
- Initialization gating and redirect-to-init flow
- SSE streaming for chat and other real-time features

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

## Architecture Overview
The system follows a layered architecture:
- Startup initializes services, registers controllers, and starts WebHost
- WebHost accepts HTTP requests and forwards them to Router
- Router resolves the matching controller factory and constructs the controller
- Controller handles the request and renders responses
- SSEHandler manages long-lived connections for real-time updates

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant SSE as "SSEHandler"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
alt "Route found"
Router->>Ctrl : "controller.SetContext(context, params)"
Ctrl->>Ctrl : "Handle()"
alt "SSE endpoint"
Ctrl->>SSE : "HandleSSE(context, userId, channelId)"
SSE-->>Ctrl : "Streaming events"
else "Other endpoint"
Ctrl-->>Client : "RenderHtml/Json/Text/Redirect"
end
else "No route"
Router-->>Client : "404 Not Found"
end
```

**Diagram sources**
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)
- [Controller.cs:33](file://src/SiliconLife.App/Web/Controller.cs#L33)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### Controller Base Class
The Controller class encapsulates HTTP context and provides:
- Accessors: Context, Request, Response, Parameters
- Rendering helpers: RenderHtml, RenderJson, RenderText, Redirect
- Request utilities: GetQueryValue, GetRequestBody, GetJsonBody<T>
- Cookie and header helpers: SetCookie, GetCookie, SetHeader
- Status control: SetStatusCode
- Client utilities: IsAjaxRequest, GetClientIp

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle() void
+RenderHtml(html, statusCode) void
+RenderJson(data, statusCode) void
+RenderText(text, contentType, statusCode) void
+Redirect(location, statusCode) void
+GetQueryValue(key, default) string
+GetRequestBody() string
+GetJsonBody~T~() T
+SetCookie(name, value, expiresMinutes) void
+GetCookie(name) string
+SetHeader(name, value) void
+SetStatusCode(statusCode) void
+IsAjaxRequest() bool
+GetClientIp() string
}
class ControllerActionResult {
+bool IsRedirect
+string RedirectUrl
+string Content
+string ContentType
+int StatusCode
+object JsonData
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

### Router Implementation
Router maintains a dictionary keyed by “METHOD:basePath” and supports:
- Route registration via RegisterController with optional HTTP method
- Pattern matching with named parameters in braces
- Static file detection to bypass initialization gating
- Initialization-aware routing (redirect to /init when not initialized)
- SSE delegation to a shared SSEHandler instance

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not help| RedirectInit["302 to /init"]
CheckInit --> |Already initialized & /init| RedirectHome["302 to /chat"]
CheckInit --> |Root path| RedirectHome
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Instantiate["Instantiate controller"]
Instantiate --> SetCtx["SetContext(context, params)"]
SetCtx --> Dispatch["controller.Handle()"]
Found --> |No| NotFound["404 Not Found"]
Dispatch --> End(["Done"])
NotFound --> End
```

**Diagram sources**
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)

**Section sources**
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)

### WebHost Configuration
WebHost wraps HttpListener:
- Port binding via prefixes
- Asynchronous accept loop with cancellation support
- Delegates each request to Router
- Graceful shutdown with timeout and resource disposal

```mermaid
sequenceDiagram
participant Program as "Program"
participant Host as "WebHost"
participant Listener as "HttpListener"
participant Router as "Router"
Program->>Host : "StartAsync()"
Host->>Listener : "Start()"
loop "Accept loop"
Host->>Listener : "GetContextAsync()"
Listener-->>Host : "HttpListenerContext"
Host->>Router : "HandleRequest(context)"
end
Program->>Host : "StopAsync()"
Host->>Listener : "Stop()"
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Program.cs:263-285](file://src/SiliconLife.Default/Program.cs#L263-L285)

**Section sources**
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)

### SSEHandler for Real-Time Updates
SSEHandler manages persistent connections:
- Maintains a list of SSEClient instances
- Sends periodic heartbeat events
- Routes events to users or channels
- Supports sending historical messages to a specific client

```mermaid
classDiagram
class SSEHandler {
-SSEClient[] _clients
+HandleSSERequest(context, userId, channelId) Task
+SendToUserAsync(userId, eventType, data) Task
+SendToChannelAsync(channelId, eventType, data) Task
+SendToAllAsync(eventType, data) Task
+SendHistoryAsync(client, messages, requestUserId, sessionMembers) Task
+ClientCount int
+GetClient(userId) SSEClient
}
class SSEClient {
+Guid UserId
+Guid? ChannelId
+SendEvent(eventType, data) void
+SendEventAsync(eventType, data) Task
+Close() void
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

**Section sources**
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

### Example Controllers and Patterns

#### DashboardController
- Renders dashboard index HTML
- Exposes API endpoints for stats and metrics
- Uses SkinManager and View/ViewModel composition

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "DashboardController"
participant Skin as "SkinManager"
participant View as "DashboardView"
participant VM as "DashboardViewModel"
Client->>Router : "GET /dashboard"
Router->>Ctrl : "Handle()"
Ctrl->>Skin : "GetSkin()"
Ctrl->>View : "Render(VM)"
View-->>Ctrl : "HTML"
Ctrl-->>Client : "RenderHtml(html)"
```

**Diagram sources**
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)

**Section sources**
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)

#### ChatController
- Index page with session lists and tool/activities metadata
- SSE endpoint for live chat streams
- API endpoints for conversations, messages, history, send, stop, upload
- File upload handling for both JSON and multipart/form-data

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "ChatController"
participant SSE as "SSEHandler"
Client->>Router : "GET /api/chat/stream?channelId=..."
Router->>Ctrl : "Handle()"
Ctrl->>SSE : "HandleSSE(context, userId, channelId)"
SSE-->>Client : "SSE stream"
```

**Diagram sources**
- [ChatController.cs:44-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)

#### InitController
- Handles first-run initialization form and POST submission
- Dynamically discovers AI client factories and generates configuration metadata
- Persists configuration and notifies Router to mark initialized

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "InitController"
participant Config as "AppConfigData"
Client->>Router : "GET /init"
Router->>Ctrl : "Handle()"
Ctrl-->>Client : "Render init form"
Client->>Router : "POST /init"
Router->>Ctrl : "Handle()"
Ctrl->>Config : "SaveConfig()"
Ctrl->>Router : "NotifyInitialized(curatorName)"
Ctrl-->>Client : "Redirect('/')"
```

**Diagram sources**
- [InitController.cs:39-551](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L551)
- [Program.cs:244-259](file://src/SiliconLife.Default/Program.cs#L244-L259)

**Section sources**
- [InitController.cs:24-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L1445)
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)

#### AboutController
- Renders an informational page listing loaded plugins

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)

#### SystemController
- Localhost-only shutdown endpoint with graceful shutdown sequence

**Section sources**
- [SystemController.cs:24-102](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L102)

## Dependency Analysis
- Router depends on Controller subclasses via factories registered with RegisterController
- WebHost depends on Router for request handling
- Controllers depend on ServiceLocator for runtime services (e.g., managers, skins)
- ChatController depends on SSEHandler for SSE endpoints
- Program orchestrates initialization, service registration, and server startup

```mermaid
graph LR
Program["Program"] --> WebHost["WebHost"]
Program --> Router["Router"]
WebHost --> Router
Router --> Controller["Controller (abstract)"]
Controller --> Dashboard["DashboardController"]
Controller --> Chat["ChatController"]
Controller --> Init["InitController"]
Controller --> About["AboutController"]
Controller --> System["SystemController"]
Chat --> SSE["SSEHandler"]
```

**Diagram sources**
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

**Section sources**
- [Program.cs:233-285](file://src/SiliconLife.Default/Program.cs#L233-L285)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

## Performance Considerations
- SSEHandler maintains a thread-safe client list and periodically sends heartbeats; consider tuning heartbeat interval and connection cleanup for high concurrency.
- Router’s route matching iterates registered routes; keep route counts reasonable and avoid overly complex patterns.
- Controller rendering writes directly to OutputStream; ensure payloads are appropriately sized to minimize GC pressure.
- WebHost uses asynchronous accept loops; ensure proper cancellation and resource disposal on shutdown.

## Troubleshooting Guide
Common issues and strategies:
- Port binding failures: WebHost logs guidance to run as administrator or reserve the port; verify privileges and port availability.
- Initialization gating: Non-initialized systems redirect to /init; ensure Router.SetInitialized is called and Router.SetOnFirstInit is wired.
- SSE connectivity: Verify Access-Control-Allow-Origin and keep-alive headers; check SSEHandler heartbeat and client removal logic.
- Controller errors: Router and WebHost wrap exceptions and return 500 responses; inspect logs for detailed error messages.
- CORS and AJAX: Use SetHeader to configure CORS headers; IsAjaxRequest checks X-Requested-With for AJAX detection.

**Section sources**
- [WebHost.cs:53-57](file://src/SiliconLife.App/Web/WebHost.cs#L53-L57)
- [Router.cs:245-254](file://src/SiliconLife.App/Web/Router.cs#L245-L254)
- [SSEHandler.cs:72-76](file://src/SiliconLife.App/Web/SSEHandler.cs#L72-L76)
- [Router.cs:285-288](file://src/SiliconLife.App/Web/Router.cs#L285-L288)
- [Controller.cs:137-140](file://src/SiliconLife.App/Web/Controller.cs#L137-L140)

## Conclusion
The Controller System provides a clean separation of concerns: a robust Controller base class with rich HTTP utilities, a flexible Router for route registration and dispatch, and a straightforward WebHost for server lifecycle. Controllers implement domain-specific logic, leverage SSE for real-time updates, and integrate with the broader application services through ServiceLocator. The architecture supports extensibility, maintainability, and safe initialization flows, enabling a scalable web interface for the application.
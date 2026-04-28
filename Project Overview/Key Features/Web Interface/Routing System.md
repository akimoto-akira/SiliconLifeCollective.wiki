# Routing System

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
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
This document explains the Routing System that powers the web application’s HTTP handling. It covers the Router class, route registration, pattern matching, parameter extraction, HTTP method handling, and the MVC-like controller architecture. It also documents static file detection, fallback mechanisms for 404 and 500 responses, and integration with the hosting infrastructure. Practical examples demonstrate registering custom routes, handling different HTTP methods, and extracting route parameters.

## Project Structure
The routing system centers around three primary pieces:
- Router: central route registry and dispatcher
- Controller: base class for request handlers
- WebHost: HTTP listener and request pipeline integration

```mermaid
graph TB
subgraph "Hosting Layer"
WH["WebHost<br/>HTTP Listener"]
end
subgraph "Routing Layer"
RT["Router<br/>Route Registry & Dispatcher"]
SSE["SSEHandler<br/>Server-Sent Events"]
end
subgraph "Controllers"
DC["DashboardController"]
CC["ChatController"]
IC["InitController"]
HC["HelpController"]
end
WH --> RT
RT --> DC
RT --> CC
RT --> IC
RT --> HC
CC --> SSE
```

**Diagram sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)

## Core Components
- Router
  - Maintains a dictionary keyed by “METHOD:basePath” to controller factories
  - Registers built-in routes for controllers during startup
  - Matches incoming requests against registered patterns and extracts parameters
  - Handles initialization redirects and static file detection
  - Provides SSE bridging and fallback 404/500 responses
- Controller
  - Base class exposing request/response access, parameter injection, rendering helpers, and utilities
  - Controllers override Handle() to implement action logic
- WebHost
  - Starts/stops an HttpListener, accepts requests, and delegates to Router
  - Wraps Router handling with robust error handling and logging
- SSEHandler
  - Manages Server-Sent Events streams for real-time updates
  - Bridges ChatController SSE requests to Router

**Section sources**
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)

## Architecture Overview
The runtime flow:
1. WebHost accepts an incoming HttpListenerContext
2. WebHost delegates to Router.HandleRequest
3. Router resolves controller factory by method and base path
4. Router instantiates controller, injects parameters, and invokes Handle()
5. Controller renders response or triggers SSE
6. Errors are caught and mapped to 404/500 responses

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
alt "Route Found"
Router-->>Ctrl : "controllerFactory()"
Router->>Ctrl : "SetContext(context, params)"
Ctrl->>Ctrl : "Handle()"
Ctrl-->>Client : "Response"
else "No Route"
Router-->>Client : "404"
end
Router-->>Host : "Done"
Host-->>Client : "Complete"
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)

## Detailed Component Analysis

### Router: Route Registration, Matching, and Dispatch
- Route Registration
  - RegisterController registers a controller factory under a base path and HTTP method
  - Default method is GET when not specified
  - Built-in routes are registered in RegisterControllers for all controllers
- Pattern Matching
  - MatchRoute iterates registered keys, filters by method prefix, splits base path into segments
  - Wildcards are supported via brace-delimited placeholders (e.g., {id})
  - Parameters are extracted and URI-decoded into a dictionary
- HTTP Method Handling
  - Routes are stored with method-prefixed keys (e.g., "GET:/api/...") enabling per-method routing
- Static File Detection
  - IsStaticFileRequest checks known extensions to bypass initialization redirects for static assets
- Initialization and Redirects
  - If not initialized, non-static, non-help paths redirect to /init (except POST)
  - After initialization, /init redirects to /chat; root “/” also redirects to /chat
- SSE Bridging
  - HandleSSE delegates to a shared SSEHandler if present; otherwise returns 404
- Fallback Responses
  - No match returns 404
  - Exceptions return 500 with error message

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialization state"]
CheckInit --> IsHelp{"Is help page?"}
IsHelp --> |Yes| MatchRoute["MatchRoute(path, method)"]
IsHelp --> |No| IsStatic{"Is static file?"}
IsStatic --> |Yes| MatchRoute
IsStatic --> |No| RedirectInit["302 to /init (GET)"]
RedirectInit --> End
MatchRoute --> Found{"Controller found?"}
Found --> |Yes| Instantiate["Instantiate controller<br/>Inject parameters"]
Instantiate --> Handle["controller.Handle()"]
Handle --> End
Found --> |No| Send404["Send 404"]
Send404 --> End
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-281](file://src/SiliconLife.Default/Web/Router.cs#L262-L281)
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:180-189](file://src/SiliconLife.Default/Web/Router.cs#L180-L189)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)

### MVC-like Controller Architecture
- Controller base class
  - Exposes Context, Request, Response, Parameters
  - Provides rendering helpers (HTML, JSON, text), redirects, cookies, headers, and request body parsing
- Controllers
  - Override Handle() to branch on path and implement actions
  - Example controllers:
    - DashboardController: serves dashboard UI and API stats/metrics
    - ChatController: handles chat UI, SSE streaming, conversations/messages, uploads, and cancellation
    - InitController: first-run initialization form and persistence
    - HelpController: help index, topic pages, and search

```mermaid
classDiagram
class Controller {
+SetContext(context, parameters)
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody()
+GetJsonBody~T~()
+SetCookie(name, value, expiresMinutes)
+GetCookie(name)
+SetHeader(name, value)
+SetStatusCode(statusCode)
+IsAjaxRequest()
+GetClientIp()
}
class DashboardController {
+Handle()
-Index()
-GetStats()
-GetMetrics()
}
class ChatController {
+Handle()
-Index()
-HandleSSE()
-GetConversations()
-GetMessages()
-GetHistory()
-SendMessage()
-StopThinking()
-UploadFile()
}
class InitController {
+Handle()
-ShowForm()
-HandlePost()
-HandleBrowse()
}
class HelpController {
+Handle()
-Index()
-ShowTopic(topicId)
-Search()
}
Controller <|-- DashboardController
Controller <|-- ChatController
Controller <|-- InitController
Controller <|-- HelpController
```

**Diagram sources**
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)

**Section sources**
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [ChatController.cs:44-84](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L84)
- [InitController.cs:38-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L53)
- [HelpController.cs:26-44](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L26-L44)

### Web Hosting Integration
- WebHost
  - Starts HttpListener on localhost or all interfaces depending on configuration
  - Accepts contexts asynchronously and dispatches to Router.HandleRequest
  - Wraps handling in try/catch to send 500 responses and log errors
- Program bootstrapping
  - Creates Router, initializes state from config, registers controllers, and starts WebHost
  - Injects Router into SSEHandler and IM providers

```mermaid
sequenceDiagram
participant Program as "Program.Main"
participant Router as "Router"
participant Host as "WebHost"
participant Listener as "HttpListener"
Program->>Router : "new Router()"
Program->>Router : "SetInitialized(isInitialized)"
Program->>Router : "RegisterControllers()"
Program->>Host : "new WebHost(port, router, allowIntranet)"
Program->>Host : "StartAsync()"
Host->>Listener : "Start()"
loop "Accept loop"
Host->>Listener : "GetContextAsync()"
Listener-->>Host : "HttpListenerContext"
Host->>Router : "HandleRequest(context)"
end
```

**Diagram sources**
- [Program.cs:107-244](file://src/SiliconLife.Default/Program.cs#L107-L244)
- [WebHost.cs:41-123](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L123)
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Program.cs:190-244](file://src/SiliconLife.Default/Program.cs#L190-L244)

### SSE Integration
- ChatController delegates SSE to Router via HandleSSE
- Router forwards to shared SSEHandler if configured; otherwise returns 404
- SSEHandler manages client connections, heartbeats, and broadcasting events

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Chat as "ChatController"
participant SSE as "SSEHandler"
Client->>Chat : "GET /api/chat/stream?channelId=..."
Chat->>Router : "HandleSSE(context, userId, channelId)"
alt "SSE enabled"
Router->>SSE : "HandleSSERequest(...)"
SSE-->>Client : "SSE stream"
else "SSE disabled"
Router-->>Client : "404 Not Found"
end
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:175-202](file://src/SiliconLife.Default/Web/Router.cs#L175-L202)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)

## Dependency Analysis
- Router depends on:
  - Controller factories registered via RegisterController
  - ServiceLocator for retrieving Router and other services
  - SSEHandler for SSE bridging
- WebHost depends on:
  - Router for request handling
  - HttpListener for transport
- Controllers depend on:
  - ServiceLocator for services (e.g., managers, skins)
  - Controller base for rendering and request utilities

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CTRL["Controller"]
RT --> SSE["SSEHandler"]
CC["ChatController"] --> RT
IC["InitController"] --> RT
HC["HelpController"] --> RT
DC["DashboardController"] --> RT
```

**Diagram sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [SSEHandler.cs:25-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L325)
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)

**Section sources**
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)

## Performance Considerations
- Route matching complexity
  - Linear scan over registered routes; acceptable for typical route counts
  - Pattern segmentation and per-segment comparison is O(n) per route
- Parameter extraction
  - Simple dictionary population; negligible overhead
- Static file bypass
  - Early exit for static files avoids unnecessary controller instantiation
- Concurrency
  - WebHost handles each request in a separate task, minimizing contention
- SSE scalability
  - Heartbeat timer and per-client event sending; consider connection limits and cleanup

## Troubleshooting Guide
- 404 Not Found
  - Occurs when no route matches the method/path or when exceptions occur during handling
  - Verify route registration and method correctness
- 500 Internal Server Error
  - Thrown when Router.HandleRequest or WebHost.HandleRequest catches an exception
  - Check logs for underlying exception details
- Initialization Redirect Loop
  - Non-static, non-help requests before initialization redirect to /init (except POST)
  - Ensure POST to /init persists configuration and sets initialized state
- SSE Not Working
  - Router.HandleSSE returns 404 if no shared SSEHandler is set
  - Confirm SSEHandler is registered and injected into Router

**Section sources**
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [Router.cs:256-259](file://src/SiliconLife.Default/Web/Router.cs#L256-L259)
- [WebHost.cs:131-146](file://src/SiliconLife.Default/Web/WebHost.cs#L131-L146)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

## Conclusion
The Routing System provides a compact, extensible MVC-like architecture:
- Router centralizes route registration and matching with method-aware keys and wildcard parameters
- Controllers encapsulate actions and rendering, leveraging a shared base class for consistency
- WebHost integrates seamlessly with HttpListener and delegates to Router
- SSE integration enables real-time updates for interactive features
- Robust fallbacks ensure predictable 404/500 responses and initialization flows
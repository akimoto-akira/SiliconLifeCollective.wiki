# Controller System

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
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

## Introduction
This document explains the MVC-like controller system with 24 built-in controllers. It covers the Controller base class, action routing, model binding, view rendering, and response handling. It also documents controller registration, dependency injection via a service locator, authentication/authorization patterns, error handling, and how to create custom controllers that implement RESTful endpoints. Finally, it clarifies the relationships between controllers, views, and data models.

## Project Structure
The web subsystem is organized into:
- Web host and router for request lifecycle and route resolution
- Controllers implementing business logic and coordinating with services
- Views and view models for HTML rendering
- Security utilities and code browser helpers

```mermaid
graph TB
subgraph "Web Host"
WH["WebHost"]
RT["Router"]
end
subgraph "Controllers"
DC["DashboardController"]
CC["ChatController"]
BC["BeingController"]
CFGC["ConfigController"]
end
subgraph "Views & Models"
DV["DashboardView"]
DVM["DashboardViewModel"]
end
subgraph "Services"
SL["ServiceLocator"]
SM["SkinManager"]
BM["SiliconBeingManager"]
CS["ChatSystem"]
end
WH --> RT
RT --> DC
RT --> CC
RT --> BC
RT --> CFGC
DC --> SM
DC --> BM
DC --> CS
CC --> SM
CC --> BM
CC --> CS
BC --> SM
BC --> BM
CFGC --> SM
DC --> DV
DC --> DVM
DC --> SL
CC --> SL
BC --> SL
CFGC --> SL
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

## Core Components
- Controller base class provides HTTP context access, JSON/text/HTML rendering helpers, cookie/header utilities, query/body parsing, and common status codes.
- Router maps HTTP method + path (including route parameters) to controller factories, instantiates controllers, injects context, and invokes Handle().
- WebHost listens on a port, accepts connections, and delegates each request to the Router.
- Built-in controllers demonstrate typical patterns: serving pages, returning JSON APIs, SSE streaming, file uploads, configuration management, and resource CRUD.

Key responsibilities:
- Request lifecycle: accept -> route -> instantiate -> set context -> handle -> respond
- Model binding: parse JSON bodies and query strings into strongly typed or anonymous objects
- View rendering: build view models and render HTML via view classes
- Response handling: set content type, status code, headers, cookies, and stream output

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)

## Architecture Overview
The request flow from client to controller and back:

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller.Handle()"
participant View as "View.Render(Model)"
participant Resp as "HttpListenerResponse"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(method, path)
Router-->>Router : Resolve controller factory + params
Router->>Ctrl : Instantiate controller + SetContext()
Ctrl->>Ctrl : Action logic (services, DB, etc.)
alt Render HTML
Ctrl->>View : Build ViewModel + Render()
View-->>Ctrl : HTML string
Ctrl->>Resp : RenderHtml(html)
else Return JSON
Ctrl->>Resp : RenderJson(data)
else Redirect
Ctrl->>Resp : Redirect(location)
end
Resp-->>Client : Response
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

## Detailed Component Analysis

### Controller Base Class
Responsibilities:
- Exposes HttpListenerContext, Request, Response, and route Parameters
- Provides helper methods:
  - RenderHtml, RenderJson, RenderText
  - Redirect, SetHeader, SetStatusCode
  - GetQueryValue, GetRequestBody, GetJsonBody<T>
  - SetCookie, GetCookie
  - IsAjaxRequest, GetClientIp

Usage pattern:
- Override Handle() to dispatch by path or delegate to private action methods
- Use helpers to write responses consistently

Complexity notes:
- JSON serialization uses camelCase naming policy; deserialization mirrors this
- Body reading reads entire stream into memory; suitable for moderate payloads

Error handling:
- Helpers do not throw; they write directly to Response
- Controllers should catch exceptions and return appropriate status codes

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

### Router and Route Matching
Features:
- Centralized registration of routes with HTTP method and path
- Supports parameterized paths using {param} placeholders
- Handles initialization gating and redirects for first-run setup
- Delegates SSE requests to a shared handler when available

Routing algorithm:
- Matches exact paths or segments containing named parameters
- Extracts parameters into a dictionary passed to the controller

Initialization behavior:
- Before initialization, non-static GET requests redirect to /init
- After initialization, root "/" redirects to "/chat"

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### WebHost
Responsibilities:
- Starts/stops an HttpListener on a configured port
- Accepts connections asynchronously and forwards to Router
- Wraps errors and returns 500 if necessary

Builder pattern:
- WebHostBuilder configures port and optional Router instance

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)

### Built-in Controllers Overview
There are 24 built-in controllers covering dashboard, chat, beings, timers, tasks, permissions, logs, usage, audit, config, memory, work notes, knowledge, projects, executor, code browsing/hovering, permission requests, help/about, init, system, and tool permissions. They follow consistent patterns:
- Derive from Controller
- Obtain dependencies via ServiceLocator
- Implement Handle() to dispatch by path
- Render views for HTML pages or return JSON for APIs
- Support both GET and POST where applicable

Representative examples:
- DashboardController: serves dashboard page and metrics/stats APIs
- ChatController: renders chat UI, handles SSE streaming, sends messages, stops AI thinking, uploads files (JSON body or multipart/form-data)
- BeingController: manages being details, soul editor, AI config editor, and tool permissions
- ConfigController: dynamic configuration editing with reflection-based property updates and AI client metadata discovery

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)

### Dependency Injection and Service Locator
- Controllers resolve services through ServiceLocator.Instance
- Commonly used services include SiliconBeingManager, ChatSystem, SkinManager
- Some controllers also fetch specialized services like StreamCancellationManager or Router itself

Best practices:
- Keep constructor calls minimal; rely on ServiceLocator for runtime availability
- Guard against null references after retrieval

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)

### Authentication and Authorization Patterns
- The system includes security utilities and a code browser component that can enumerate types marked with attributes
- IP blacklisting and other security configurations are supported via configuration structures
- Controllers should validate user identity and permissions explicitly when needed, especially for administrative endpoints

Note: Specific per-endpoint authorization checks are implemented within controllers as required.

**Section sources**
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)

### Error Handling
- Router catches unhandled exceptions and responds with 500
- WebHost wraps request handling and ensures a 500 response if the pipeline fails
- Controllers should wrap risky operations in try/catch and return structured JSON errors

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)

### Creating Custom Controllers
Steps:
1. Create a new class deriving from Controller
2. Optionally mark with relevant attributes if required by your environment
3. In constructor, obtain dependencies via ServiceLocator
4. Override Handle() to dispatch actions based on Request.Url.AbsolutePath
5. Use helpers to render HTML via views or return JSON
6. Register the controller in Router.RegisterControllers() with one or more routes and HTTP methods

Example patterns:
- Page controller: render a view with a view model
- API controller: read JSON body, perform operations, return JSON
- SSE endpoint: forward to shared SSE handler
- File upload: support multipart/form-data and JSON body modes

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### Working with View Models and Views
- Controllers construct view models and pass them to view classes
- Views render HTML using builder helpers and embed scripts/styles
- Example: DashboardController builds DashboardViewModel and renders via DashboardView

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)

### RESTful Endpoints Examples
Common patterns across controllers:
- GET /api/resource/list: list resources
- GET /api/resource/detail?id=...: get detail
- POST /api/resource/create: create resource
- PUT /api/resource/update: update resource
- DELETE /api/resource/delete: delete resource

Examples:
- BeingController exposes list/detail/activity and save endpoints
- ConfigController supports saving configuration items and retrieving AI client options
- ChatController provides send/stop/upload endpoints

**Section sources**
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

### Data Flow and Processing Logic
```mermaid
flowchart TD
Start(["Request Received"]) --> Parse["Parse Path and Method"]
Parse --> InitCheck{"Initialized?"}
InitCheck --> |No| RedirectInit["Redirect to /init"]
InitCheck --> |Yes| Match["Match Route Pattern"]
Match --> Found{"Route Found?"}
Found --> |No| NotFound["Return 404"]
Found --> |Yes| Instantiate["Instantiate Controller<br/>Set Context + Params"]
Instantiate --> Handle["Call Handle()"]
Handle --> Action{"Action Type"}
Action --> |Render HTML| BuildVM["Build ViewModel"]
BuildVM --> RenderView["Render View"]
RenderView --> WriteHTML["Write HTML Response"]
Action --> |Return JSON| Serialize["Serialize JSON"]
Serialize --> WriteJSON["Write JSON Response"]
Action --> |Redirect| SetLoc["Set Location Header"]
SetLoc --> CloseResp["Close Response"]
WriteHTML --> End(["Done"])
WriteJSON --> End
CloseResp --> End
NotFound --> End
RedirectInit --> End
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

## Dependency Analysis
High-level dependencies among core components:

```mermaid
classDiagram
class WebHost {
+StartAsync()
+StopAsync()
-ListenAsync(token)
-HandleRequestAsync(context)
}
class Router {
+RegisterControllers()
+HandleRequest(context)
+HandleSSE(context, userId, channelId)
-MatchRoute(path, method)
-TryMatchPattern(pattern, path, parameters)
}
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, defaultValue)
+GetJsonBody~T~()
+SetCookie(name, value, expiresMinutes)
+GetCookie(name)
+SetHeader(name, value)
+SetStatusCode(statusCode)
+IsAjaxRequest()
+GetClientIp()
}
class DashboardController
class ChatController
class BeingController
class ConfigController
WebHost --> Router : "delegates"
Router --> Controller : "instantiates"
DashboardController --|> Controller
ChatController --|> Controller
BeingController --|> Controller
ConfigController --|> Controller
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

## Performance Considerations
- Avoid large synchronous body reads; consider streaming for very large uploads
- Cache frequently accessed static data (e.g., skin names, localization strings) where appropriate
- Use pagination for list endpoints to reduce payload size
- Prefer async I/O where possible; ensure SSE handlers release resources promptly
- Monitor memory usage for long-running processes and tune limits accordingly

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Port already in use: Ensure no other process binds to the same port; run with elevated privileges if required
- First-run redirect loop: Verify initialization state and that /init endpoints are reachable
- 404 Not Found: Confirm route registration and HTTP method match; check parameterized path segments
- 500 Internal Server Error: Inspect logs for exception messages; add try/catch blocks around risky operations
- SSE connection failures: Ensure shared SSE handler is registered and channel IDs are valid

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

## Conclusion
The MVC-like controller system provides a clear separation of concerns with a lightweight router, a flexible Controller base class, and straightforward view rendering. Controllers integrate with domain services via a service locator, enabling scalable feature development. By following the established patterns—route registration, action dispatching, model binding, and standardized response helpers—you can extend the system with custom controllers and RESTful endpoints efficiently.
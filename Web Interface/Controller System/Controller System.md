# Controller System

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs)
- [CodeHoverController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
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
This document describes the controller system implementing the Model-View-Controller (MVC) architecture for the web interface. It covers the base Controller class, routing and request handling lifecycle, context management, the controller factory pattern, parameter injection, and response generation. It also documents all controller implementations, practical examples of actions and integration with backend services, and outlines lifecycle, error handling, and security considerations for web access.

## Project Structure
The web subsystem consists of:
- Base Controller and response helpers
- Router for route registration and matching
- WebHost for HTTP transport
- SSEHandler for server-sent events
- Security utilities for IP allow/block lists
- Controllers implementing specific features
- Models and Views for rendering

```mermaid
graph TB
subgraph "Web Layer"
Controller["Controller (base)"]
Router["Router"]
WebHost["WebHost"]
SSE["SSEHandler"]
Security["WebSecurity"]
end
subgraph "Controllers"
C_Dash["DashboardController"]
C_Chat["ChatController"]
C_Being["BeingController"]
C_Timer["TimerController"]
C_Task["TaskController"]
C_Permission["PermissionController"]
C_Log["LogController"]
C_Audit["AuditController"]
C_Config["ConfigController"]
C_Memory["MemoryController"]
C_WorkNote["WorkNoteController"]
C_Knowledge["KnowledgeController"]
C_Project["ProjectController"]
C_Executor["ExecutorController"]
C_CodeBrowser["CodeBrowserController"]
C_CodeHover["CodeHoverController"]
C_Help["HelpController"]
C_Init["InitController"]
C_PermissionReq["PermissionRequestController"]
end
Controller --> Router
Router --> WebHost
Router --> SSE
WebHost --> Controller
Controller --> C_Dash
Controller --> C_Chat
Controller --> C_Being
Controller --> C_Timer
Controller --> C_Task
Controller --> C_Permission
Controller --> C_Log
Controller --> C_Audit
Controller --> C_Config
Controller --> C_Memory
Controller --> C_WorkNote
Controller --> C_Knowledge
Controller --> C_Project
Controller --> C_Executor
Controller --> C_CodeBrowser
Controller --> C_CodeHover
Controller --> C_Help
Controller --> C_Init
Controller --> C_PermissionReq
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Core Components
- Base Controller: Provides request/response accessors, parameter injection, rendering helpers (HTML, JSON, text, redirect), cookies, headers, status codes, AJAX detection, and client IP extraction.
- Router: Registers controller factories per route/method, matches requests to routes, injects path parameters, and delegates to controllers.
- WebHost: Starts/stops an HttpListener, accepts requests asynchronously, and delegates to Router.
- SSEHandler: Manages persistent SSE connections, broadcasting to users/channels, heartbeat, and history replay.
- Security: IP allow/block list enforcement and configuration-driven policy.

Key capabilities:
- Factory pattern: Controllers are created via factory delegates registered in Router.
- Parameter injection: Path parameters extracted during route matching are injected into controllers.
- Response generation: Helpers for HTML, JSON, text, redirects, cookies, headers, and status codes.
- Lifecycle: Request enters WebHost → Router.HandleRequest → Router.MatchRoute → Controller.SetContext → Controller.Handle → Controller.*action* → response.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:180-330](file://src/SiliconLife.Default/Web/Router.cs#L180-L330)
- [WebHost.cs:41-147](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L147)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Architecture Overview
The request lifecycle:
1. WebHost accepts an HttpListenerContext.
2. Router.HandleRequest parses method/path, checks initialization gating, and routes to a controller factory.
3. Router.MatchRoute builds a factory delegate and extracts path parameters.
4. Controller.SetContext injects HttpListenerContext and parameters.
5. Controller.Handle dispatches to an action based on path.
6. Controller actions read query/body, call backend services, and render responses.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant Backend as "Services"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router-->>Host : (controllerFactory, params)
Host->>Ctrl : SetContext(context, params)
Ctrl->>Ctrl : Handle()
Ctrl->>Backend : Use ServiceLocator/Service APIs
Backend-->>Ctrl : Data/Results
Ctrl-->>Client : RenderHtml/RenderJson/Redirect
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-281](file://src/SiliconLife.Default/Web/Router.cs#L262-L281)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)

## Detailed Component Analysis

### Base Controller and Rendering
- Accessors: Context, Request, Response, Parameters.
- Rendering: RenderHtml, RenderJson, RenderText, Redirect.
- Request utilities: GetQueryValue, GetRequestBody, GetJsonBody<T>, IsAjaxRequest, GetClientIp.
- Cookies/Headers: SetCookie, GetCookie, SetHeader, SetStatusCode.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle()*
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody() string
+GetJsonBody~T~() T?
+SetCookie(name, value, expiresMinutes)
+GetCookie(name) string?
+SetHeader(name, value)
+SetStatusCode(code)
+IsAjaxRequest() bool
+GetClientIp() string
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### Router and Route Matching
- Registers controller factories for routes and HTTP methods.
- Supports path parameters via braces in route templates.
- Matches longest-first and captures parameters into a dictionary.
- Handles initialization gating and static file detection.

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialized and path"]
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Factory found?"}
Found --> |Yes| Create["controllerFactory()"]
Create --> Inject["controller.SetContext(context, params)"]
Inject --> Dispatch["controller.Handle()"]
Found --> |No| NotFound["Send 404"]
Dispatch --> End(["Response sent"])
NotFound --> End
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

**Section sources**
- [Router.cs:31-189](file://src/SiliconLife.Default/Web/Router.cs#L31-L189)
- [Router.cs:204-308](file://src/SiliconLife.Default/Web/Router.cs#L204-L308)

### WebHost and Transport
- Starts/stops HttpListener with configurable port and intranet binding.
- Accepts contexts asynchronously and delegates to Router.
- Centralized error handling for unhandled exceptions.

**Section sources**
- [WebHost.cs:41-147](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L147)

### SSEHandler and Real-Time Updates
- Maintains a list of SSEClient connections.
- Sends periodic heartbeats and supports targeted broadcasts to users/channels.
- Provides history replay for chat streams.

**Section sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

### Security Utilities
- IP allow/block list with thread-safe operations.
- Configuration-driven enablement and population from dictionary.
- Blacklist vs whitelist mode toggle.

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

### DashboardController
- Actions: Index (HTML), GetStats (JSON), GetMetrics (JSON).
- Integrates with SiliconBeingManager, ChatSystem, SkinManager.
- Returns stats and metrics for dashboard UI.

**Section sources**
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)

### ChatController
- Actions: Index (HTML), SSE stream, conversations/messages/history, send, stop, upload.
- Uses StreamCancellationManager for stop, IIMProvider for eventing, and SSEHandler for streaming.
- Upload supports JSON body (local path) and multipart/form-data with security checks.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Chat as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
participant IM as "IIMProvider"
Client->>Chat : GET /api/chat/stream?channelId=...
Chat->>Router : HandleSSE()
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : Server-Sent Events
Client->>Chat : POST /api/chat/send
Chat->>IM : HandleChatMessage(userId, channelId, content)
IM-->>SSE : Push message via SSE
Client->>Chat : POST /api/chat/stop
Chat->>Chat : CancelStream(channelId)
Chat-->>Client : {success : true/false}
```

**Diagram sources**
- [ChatController.cs:44-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:44-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L885)

### BeingController
- Actions: List, detail, soul save, AI config save, model list.
- Integrates with SiliconBeingManager and configuration services.

**Section sources**
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)

### TimerController
- Actions: Index (HTML), list timers, execution history, execution detail, execution messages.
- Uses TimerSystem and calendar registry for descriptions.
- Renders tool call/message pairs with tool results grouped by ToolCallId.

**Section sources**
- [TimerController.cs:18-493](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L493)

### TaskController
- Actions: Index (HTML), list tasks for a being or all beings.
- Aggregates tasks from TaskSystem instances.

**Section sources**
- [TaskController.cs:16-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L16-L107)

### PermissionController
- Actions: Index (HTML), list ACL rules, save permission callback code.
- Validates beingId, loads/saves callback code, compiles and applies via DynamicBeingLoader.

**Section sources**
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)

### LogController
- Actions: List logs, beings, levels.
- Integrates with logging infrastructure.

**Section sources**
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)

### AuditController
- Actions: List, summary, trend, export.
- Integrates with TokenUsageAuditManager.

**Section sources**
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)

### ConfigController
- Actions: Config page, save, AI options.
- Integrates with Config system.

**Section sources**
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)

### MemoryController
- Actions: List, detail, stats, search, beings, timeline HTML, trace.
- Integrates with memory and timeline systems.

**Section sources**
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)

### WorkNoteController
- Actions: List, read, directory, search, create, update, delete.
- Integrates with WorkNoteSystem.

**Section sources**
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)

### KnowledgeController
- Actions: Knowledge graph.
- Integrates with KnowledgeGraph.

**Section sources**
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)

### ProjectController
- Actions: Index, list, create, archive/restore/destroy, detail, update, assign/remove, work notes and tasks CRUD.
- Integrates with IProjectManager and ProjectSpace.

**Section sources**
- [ProjectController.cs:16-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L1370)

### ExecutorController
- Actions: Executor page.
- Integrates with executors.

**Section sources**
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)

### CodeBrowserController
- Actions: Code browser page.
- Integrates with code browsing.

**Section sources**
- [CodeBrowserController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs)

### CodeHoverController
- Actions: Hover, register, update, unregister.
- Integrates with hover and code management.

**Section sources**
- [CodeHoverController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeHoverController.cs)

### HelpController
- Actions: Index, topic, search.
- Localizes help content and skin selection via query parameters.

**Section sources**
- [HelpController.cs:15-182](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L15-L182)

### InitController
- Actions: Form (GET), handle POST, browse data directory.
- Dynamically discovers AI client factories and renders configuration UI with JavaScript.

**Section sources**
- [InitController.cs:23-1241](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L1241)

### PermissionRequestController
- Actions: Index (HTML), check pending, respond.
- Renders a permission request UI and handles user responses via TaskCompletionSource.

**Section sources**
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)

### ViewModelBase
- Base class for view models with title, active menu, skin, localization, and asset collections.

**Section sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Dependency Analysis
- Controllers depend on ServiceLocator for backend services (SiliconBeingManager, ChatSystem, IProjectManager, etc.).
- Router depends on a registry of controller factories keyed by method:path.
- SSEHandler depends on Router for SSE routing and on IIMProvider for eventing.
- WebHost depends on Router for request handling.

```mermaid
graph LR
Router --> Controller
Controller --> Services["ServiceLocator services"]
Router --> SSE
SSE --> IM["IIMProvider"]
WebHost --> Router
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

## Performance Considerations
- SSE heartbeats and client management: Ensure efficient client list operations and avoid blocking I/O in hot paths.
- JSON serialization: Use camelCase and minimize allocations; consider pooling buffers for large responses.
- Route matching: Keep route patterns concise and ordered to reduce match overhead.
- Initialization gating: Redirect unauthenticated or uninitialized users efficiently to avoid unnecessary controller instantiation.

## Troubleshooting Guide
- 404 Not Found: Occurs when no route matches; verify route registration and path casing.
- 500 Internal Server Error: Thrown when exceptions occur during request handling; inspect logs for stack traces.
- Initialization gating: Requests to non-init paths before initialization are redirected to /init; POST bypass is allowed.
- SSE connectivity: If SSE fails, verify shared handler is set and clients are properly tracked.

**Section sources**
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [WebHost.cs:131-146](file://src/SiliconLife.Default/Web/WebHost.cs#L131-L146)
- [Router.cs:216-233](file://src/SiliconLife.Default/Web/Router.cs#L216-L233)

## Conclusion
The controller system provides a clean MVC foundation for the web UI, with a robust routing and factory pattern, parameter injection, and comprehensive response helpers. Controllers integrate tightly with backend services via ServiceLocator, enabling modular feature development. SSE support enables real-time communication, while security utilities and initialization gating protect the system. The documented controllers illustrate typical patterns for HTML rendering, JSON APIs, file uploads, and dynamic configuration.
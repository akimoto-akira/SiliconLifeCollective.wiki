# Web Interface

<cite>
**Referenced Files in This Document**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)
- [ChatViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs)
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
This document explains the web interface system implemented in the application, focusing on:
- The embedded HTTP server and request lifecycle
- MVC-like controller architecture with routing and view rendering
- Server-Sent Events (SSE) for real-time communication
- Skin-based theming system and component composition
- Authentication integration points and security middleware
- Performance optimization techniques and responsive design considerations

The system is built around a lightweight HttpListener-based server, a route-to-controller dispatcher, strongly-typed controllers that render views via an HTML DSL and CSS/JS builders, and a skin abstraction to theme pages consistently.

## Project Structure
The web subsystem resides under src/SiliconLife.App/Web and includes:
- Hosting and routing: WebHost, Router
- Controller base and helpers: Controller
- Real-time events: SSEHandler
- Security utilities: WebSecurity
- Theming and UI builders: ISkin, H, CssBuilder, JsBuilder
- Controllers and models: Controllers/*, Models/*

```mermaid
graph TB
subgraph "Hosting"
WH["WebHost"]
RT["Router"]
end
subgraph "Controllers"
DC["DashboardController"]
CC["ChatController"]
IC["InitController"]
end
subgraph "Views & Models"
VM1["DashboardViewModel"]
VM2["ChatViewModel"]
end
subgraph "Realtime"
SSE["SSEHandler"]
end
subgraph "Theming & Builders"
SKIN["ISkin + SkinManager"]
HDSL["H (HTML DSL)"]
CSSB["CssBuilder"]
JSB["JsBuilder"]
end
subgraph "Security"
SEC["WebSecurity"]
end
WH --> RT
RT --> DC
RT --> CC
RT --> IC
DC --> VM1
CC --> VM2
CC --> SSE
DC --> SKIN
CC --> SKIN
IC --> SKIN
DC --> HDSL
CC --> HDSL
IC --> HDSL
DC --> CSSB
CC --> CSSB
IC --> CSSB
DC --> JSB
CC --> JSB
IC --> JSB
RT -. optional .-> SEC
```

**Diagram sources**
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Router.cs:23-364](file://src/SiliconLife.App/Web/Router.cs#L23-L364)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L800)
- [InitController.cs:24-800](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L800)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

**Section sources**
- [WebHost.cs:19-179](file://src/SiliconLife.App/Web/WebHost.cs#L19-L179)
- [Router.cs:23-364](file://src/SiliconLife.App/Web/Router.cs#L23-L364)

## Core Components
- WebHost: Starts/stops an HttpListener, accepts connections, and delegates each request to the Router. It provides a builder pattern for configuration and safe shutdown.
- Router: Central URL mapper that matches HTTP method and path (including parameterized segments like {id}) to controller factories. It also handles first-run initialization redirects and exposes SSE handling.
- Controller: Abstract base providing response helpers (RenderHtml, RenderJson, Redirect), request accessors (GetQueryValue, GetRequestBody, GetJsonBody), cookie/header utilities, and IP extraction.
- SSEHandler: Manages long-lived text/event-stream connections, heartbeat, per-user/channel broadcasting, and history replay.
- WebSecurity: Optional IP allow/deny list manager used as middleware before routing.
- Theming and UI: ISkin defines theme variables and layout; SkinManager discovers and resolves skins. H builds HTML trees safely; CssBuilder generates CSS including variables and media queries; JsBuilder composes JavaScript ASTs into strings.

Key responsibilities and interactions are illustrated below.

**Section sources**
- [WebHost.cs:39-151](file://src/SiliconLife.App/Web/WebHost.cs#L39-L151)
- [Router.cs:238-364](file://src/SiliconLife.App/Web/Router.cs#L238-L364)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

## Architecture Overview
End-to-end request flow from client to controller and back to response:

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "View/Model"
participant SSE as "SSEHandler"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(method, path)"
alt Route found
Router->>Ctrl : "Instantiate + SetContext"
Ctrl->>Ctrl : "Handle()"
alt Page render
Ctrl->>View : "Build ViewModel"
View-->>Ctrl : "HTML string"
Ctrl-->>Client : "RenderHtml(html)"
else API endpoint
Ctrl-->>Client : "RenderJson(data)"
else SSE stream
Ctrl->>SSE : "HandleSSE(userId, channelId)"
SSE-->>Client : "text/event-stream"
end
else No route
Router-->>Client : "404 Not Found"
end
```

**Diagram sources**
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### HTTP Server and Routing
- WebHost listens on a configurable port, logs requests, and dispatches to Router. It ensures graceful stop and error responses.
- Router supports:
  - Method-prefixed routes (e.g., GET:/api/chat/send, POST:/api/chat/send)
  - Parameterized paths using {param} placeholders
  - First-run initialization gating with redirects to /init or /chat
  - Static file extension detection for bypassing dynamic logic
  - SSE delegation via HandleSSE

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialized state<br/>and help/static exceptions"]
CheckInit --> |Redirect| RedirectResp["Send 302 redirect"]
CheckInit --> Match["MatchRoute(method, path)"]
Match --> |Found| Instantiate["Create controller instance<br/>SetContext(context, params)"]
Instantiate --> Handle["controller.Handle()"]
Handle --> Response{"Response type?"}
Response --> |HTML| RenderHtml["RenderHtml(html)"]
Response --> |JSON| RenderJson["RenderJson(data)"]
Response --> |SSE| SSECall["router.HandleSSE(...)"]
Match --> |Not found| NotFound["Send 404"]
```

**Diagram sources**
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [Router.cs:296-342](file://src/SiliconLife.App/Web/Router.cs#L296-L342)
- [Router.cs:344-362](file://src/SiliconLife.App/Web/Router.cs#L344-L362)

**Section sources**
- [WebHost.cs:39-151](file://src/SiliconLife.App/Web/WebHost.cs#L39-L151)
- [Router.cs:23-175](file://src/SiliconLife.App/Web/Router.cs#L23-L175)
- [Router.cs:238-364](file://src/SiliconLife.App/Web/Router.cs#L238-L364)

### MVC-like Controller Architecture
- Controllers extend Controller and implement Handle(), which dispatches to action methods based on path.
- Views are rendered by composing View classes with ViewModels; controllers populate ViewModels and call view.Render(vm).
- JSON APIs return anonymous objects serialized to camelCase JSON.

Examples:
- DashboardController renders dashboard page and serves stats/metrics endpoints.
- ChatController renders chat page, manages SSE, lists conversations/messages, sends messages, stops AI thinking, and uploads files.
- InitController drives first-run setup, language selection, skin preview, and dynamic AI client configuration.

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html)
+RenderJson(data)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody()
+GetJsonBody<T>()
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
-ShowFormInternal(error)
-HandlePost()
-HandleBrowse()
-HandleGetAIConfigMetadata()
}
Controller <|-- DashboardController
Controller <|-- ChatController
Controller <|-- InitController
```

**Diagram sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L800)
- [InitController.cs:24-800](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L800)

**Section sources**
- [DashboardController.cs:33-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L93)
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [InitController.cs:39-65](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L65)

### View Rendering System
- H DSL: Type-safe HTML tree building with attributes, children, and escaping. Provides helper constructors for common tags and utility methods.
- CssBuilder: Generates CSS with variables, selectors, media queries, keyframes, and inline styles.
- JsBuilder: Composes JavaScript AST nodes (expressions, control flow, functions) into valid JS code.

Usage patterns:
- Controllers build ViewModels and pass them to View.Render(vm).
- Views use H, CssBuilder, and JsBuilder to compose final HTML output.
- Skins provide theme variables and custom styles/scripts injected into the page.

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### SSE Real-Time Communication Handler
- SSEHandler maintains active connections, sends periodic heartbeats, and supports broadcasting to user, channel, or all clients.
- ChatController connects to SSE at /api/chat/stream with optional channelId query parameter.
- History replay is supported to send previous messages upon connection.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant ChatCtrl as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Browser->>ChatCtrl : "GET /api/chat/stream?channelId=..."
ChatCtrl->>Router : "HandleSSE(Context, userId, channelId)"
Router->>SSE : "HandleSSERequest(context, userId, channelId)"
SSE-->>Browser : "text/event-stream"
SSE-->>Browser : "event : heartbeat"
SSE-->>Browser : "event : history (messages)"
SSE-->>Browser : "event : ... (real-time updates)"
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [Router.cs:225-236](file://src/SiliconLife.App/Web/Router.cs#L225-L236)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)

**Section sources**
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)

### Skin System for Theming
- ISkin defines theme variables (CSS variables), layout rendering, error page layout, custom styles, and scripts.
- SkinManager registers and discovers skins, resolves current skin from configuration, and provides previews.
- Controllers obtain the active skin to inject theme variables and layout wrappers into rendered pages.

```mermaid
classDiagram
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(content H) string
+RenderErrorPage(message H) string
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class SkinManager {
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable<string>
+GetSkinName(code) string
}
class SkinPreviewInfo {
+string Icon
+string Description
+string BackgroundColor
+string SecondaryBgColor
+string CardColor
+string AccentColor
+string TextColor
+string BorderColor
}
ISkin <|.. SkinManager : "uses"
```

**Diagram sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [ISkin.cs:23-48](file://src/SiliconLife.App/Web/ISkin.cs#L23-L48)

**Section sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [DashboardController.cs:50-57](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L50-L57)
- [ChatController.cs:87-90](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L87-L90)
- [InitController.cs:208-272](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L208-L272)

### Authentication Integration and Security Middleware
- WebSecurity provides IP allowlist/blacklist management and can be integrated as middleware before routing.
- Controllers can read cookies and headers for session/auth context; the system uses cookies and config-driven identity (UserId) in controllers.
- Initialization gating ensures unauthenticated users cannot access main UI until setup completes.

Integration points:
- Before routing, check IsAllowed(ip) and enforce redirects or 403 if needed.
- Use SetCookie/GetCookie for tokens or session identifiers.
- Respect first-run initialization state via Router.SetInitialized and NotifyInitialized.

**Section sources**
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [Controller.cs:111-150](file://src/SiliconLife.App/Web/Controller.cs#L111-L150)
- [Router.cs:196-207](file://src/SiliconLife.App/Web/Router.cs#L196-L207)

### Concrete Examples: Controllers, Endpoints, ViewModels, and Composition
- DashboardController:
  - Pages: /dashboard, /dashboard/index
  - APIs: /api/dashboard/stats, /api/dashboard/metrics
  - Uses SkinManager and ChatSystem to build data for DashboardViewModel and renders via DashboardView.
- ChatController:
  - Pages: /chat, /chat/index
  - SSE: /api/chat/stream
  - APIs: /api/chat/conversations, /api/chat/messages, /api/chat/history, /api/chat/send (POST), /api/chat/stop (POST), /api/chat/upload (POST)
  - Populates ChatViewModel with sessions, members, tool display names, and activity status names.
- InitController:
  - Handles first-run setup: /init (GET/POST), /init/browse, /init/ai-config-metadata
  - Builds dynamic forms using components, selects skins, and persists configuration.

**Section sources**
- [DashboardController.cs:33-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L93)
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [InitController.cs:39-65](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L65)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L26)
- [ChatViewModel.cs:16-56](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs#L16-L56)

## Dependency Analysis
High-level dependencies between core web components:

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CTRL["Controller (base)"]
CTRL --> VIEWS["Views/Models"]
CTRL --> SSE["SSEHandler"]
CTRL --> SKIN["ISkin/SkinManager"]
CTRL --> BLD["H/CssBuilder/JsBuilder"]
RT -. optional .-> SEC["WebSecurity"]
```

**Diagram sources**
- [WebHost.cs:39-151](file://src/SiliconLife.App/Web/WebHost.cs#L39-L151)
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:26-268](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L268)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-192](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L192)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

**Section sources**
- [Router.cs:23-175](file://src/SiliconLife.App/Web/Router.cs#L23-L175)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)

## Performance Considerations
- Connection handling: WebHost processes requests asynchronously and offloads handling to tasks; ensure adequate thread pool sizing for high concurrency.
- SSE efficiency: Heartbeat interval is set to 15 seconds; tune based on network conditions and client expectations.
- JSON serialization: Using compact camelCase serialization reduces payload size; consider enabling compression at the server level if needed.
- Static assets: Router recognizes static extensions; serve these directly without controller overhead.
- View rendering: Prefer building minimal DOM trees with H DSL; avoid excessive nested structures.
- Memory usage: Reuse large objects where possible; avoid holding large payloads in memory during streaming.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Port binding failures: Ensure the process has permission to bind to the chosen port or run with elevated privileges.
- First-run redirection loops: Verify Router initialization state and that /init POST succeeds and calls NotifyInitialized.
- SSE not receiving events: Confirm router’s shared SSE handler is set and that userId/channelId are correctly passed.
- 404 errors: Check route registration and method/path matching; ensure parameterized segments match expected values.
- Security blocks: If WebSecurity is enabled, verify IP allowlist/blacklist settings.

**Section sources**
- [WebHost.cs:49-65](file://src/SiliconLife.App/Web/WebHost.cs#L49-L65)
- [Router.cs:248-275](file://src/SiliconLife.App/Web/Router.cs#L248-L275)
- [Router.cs:225-236](file://src/SiliconLife.App/Web/Router.cs#L225-L236)
- [WebSecurity.cs:98-113](file://src/SiliconLife.App/Web/WebSecurity.cs#L98-L113)

## Conclusion
The web interface system provides a cohesive, extensible platform for serving both HTML pages and JSON APIs, with strong support for real-time updates via SSE and flexible theming through skins. The MVC-like structure keeps controllers focused on orchestration while views and models encapsulate presentation concerns. Security middleware and robust routing enable controlled access and clear separation of concerns. With careful tuning of SSE and resource handling, the system scales well for interactive dashboards and chat interfaces.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Endpoints Summary (Selected)
- Dashboard
  - GET /dashboard, /dashboard/index
  - GET /api/dashboard/stats, /api/dashboard/metrics
- Chat
  - GET /chat, /chat/index
  - GET /api/chat/stream?channelId={guid}
  - GET /api/chat/conversations
  - GET /api/chat/messages?beingId={guid}
  - GET /api/chat/history?sessionId={guid}
  - POST /api/chat/send (JSON body)
  - POST /api/chat/stop (JSON body)
  - POST /api/chat/upload (multipart/form-data or JSON)
- Initialization
  - GET /init, POST /init
  - GET /init/browse
  - GET /init/ai-config-metadata?clientType={type}&values={json}

**Section sources**
- [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- [DashboardController.cs:33-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L93)
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [InitController.cs:39-65](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L65)

### Responsive Design Patterns and Cross-Browser Compatibility
- Use viewport meta tag and fluid layouts in views.
- Leverage CSS variables from skins for consistent theming across browsers.
- Avoid vendor-specific features; prefer standard CSS/JS constructs.
- Test SSE behavior across browsers; handle reconnection and fallback gracefully.

[No sources needed since this section provides general guidance]
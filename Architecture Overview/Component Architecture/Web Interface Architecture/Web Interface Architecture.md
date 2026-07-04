# Web Interface Architecture

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [ChatView.cs](file://src/SiliconLife.App/Web/Views/ChatView.cs)
- [ChatSkin.cs](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs)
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
This document explains the built-in Web Interface architecture, including:
- The embedded HTTP server and request lifecycle
- MVC-like controller system with routing and parameter extraction
- Skin theming framework for layout and styling customization
- Real-time communication via Server-Sent Events (SSE)
- HTML/CSS/JS builders and view rendering pipeline
- Localization support within views and controllers
- Examples for creating custom skins, controllers, and components

The goal is to provide a comprehensive yet accessible guide for extending and maintaining the web interface.

## Project Structure
The web layer resides under src/SiliconLife.App/Web and follows an MVC-like pattern:
- Controllers handle requests and orchestrate data and views
- Views render HTML using typed models and localization
- Skins define theme variables, layouts, and scripts
- Builders generate HTML, CSS, and JS safely and declaratively
- Router maps HTTP methods and paths to controllers
- WebHost runs the embedded HttpListener and delegates to the router
- SSEHandler manages real-time event streams

```mermaid
graph TB
Client["Browser"] --> WebHost["WebHost<br/>HttpListener"]
WebHost --> Router["Router<br/>Route Matching"]
Router --> Controller["Controller<br/>Handle()"]
Controller --> View["View<br/>Render(model)"]
View --> H["H Builder<br/>HTML AST"]
View --> Css["CssBuilder<br/>CSS Generation"]
View --> Js["JsBuilder<br/>JS Generation"]
Controller --> SSE["SSEHandler<br/>Real-time Events"]
Controller --> Skin["ISkin / SkinManager<br/>Theme & Layout"]
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ChatView.cs:23-31](file://src/SiliconLife.App/Web/Views/ChatView.cs#L23-L31)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

## Core Components
- Embedded HTTP server (WebHost): Starts an HttpListener on a configured port, accepts connections, and delegates handling to the Router. It provides graceful stop and error wrapping.
- Router: Registers routes as method:path pairs, matches incoming requests, extracts route parameters, enforces initialization state, and dispatches to controllers.
- Controller base class: Provides context access, response helpers (HTML/JSON/text), redirects, cookies, headers, status codes, and JSON body parsing.
- Views: Render pages by composing models, skins, and localized strings into HTML using builders.
- Builders:
  - H: Type-safe HTML builder with attribute helpers, child composition, and escaping.
  - CssBuilder: Programmatic CSS generation with variables, selectors, media queries, keyframes, and inline styles.
  - JsBuilder: Strongly-typed JavaScript code generation with expressions, control flow, functions, and safe stringification.
- Skin framework: ISkin defines theme variables, layout rendering, error page rendering, custom styles, and scripts; SkinManager discovers and resolves active skin from configuration.
- SSEHandler: Manages persistent SSE connections, heartbeat, broadcasting to users/channels/all, and history replay.

Key responsibilities and interactions are illustrated below.

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

## Architecture Overview
End-to-end request flow from browser to response or SSE stream:

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant WebHost as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "View"
participant Skin as "ISkin"
participant SSE as "SSEHandler"
Browser->>WebHost : HTTP Request
WebHost->>Router : HandleRequest(context)
Router->>Router : MatchRoute(method,path)
alt Route found
Router->>Ctrl : SetContext + Handle()
Ctrl->>Skin : GetSkin()/GetThemeVariables()
Ctrl->>View : Render(model)
View-->>Ctrl : HTML string
Ctrl-->>Browser : RenderHtml/Json/Text
else SSE endpoint
Router->>SSE : HandleSSE(userId,channelId)
SSE-->>Browser : text/event-stream
end
```

**Diagram sources**
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### HTTP Server and Routing
- WebHost starts an HttpListener, listens for requests, and forwards each to Router.HandleRequest.
- Router maintains a dictionary of method:path -> controller factory, supports path parameters like {id}, and enforces first-run initialization gating.
- Static file extensions are recognized and bypassed during initialization checks.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit{"Initialized?"}
CheckInit --> |No & Not Help/Init| RedirectInit["Redirect to /init"]
CheckInit --> |Yes & Root "/"| RedirectChat["Redirect to /chat"]
CheckInit --> |Matched Route| Dispatch["Instantiate Controller<br/>SetContext + Handle()"]
CheckInit --> |No Match| NotFound["Send 404"]
Dispatch --> End(["Response Sent"])
RedirectInit --> End
RedirectChat --> End
NotFound --> End
```

**Diagram sources**
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)

### Controller System
- Base Controller exposes helpers for rendering HTML/JSON/text, redirects, cookies, headers, status codes, and JSON body parsing.
- Concrete controllers implement Handle() and branch on path segments to serve UI pages or API endpoints.
- Example controllers:
  - DashboardController serves dashboard UI and stats/metrics APIs.
  - ChatController serves chat UI, SSE streaming, conversations/messages/history APIs, send/stop/upload endpoints.

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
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
Controller <|-- DashboardController
Controller <|-- ChatController
```

**Diagram sources**
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L800)

**Section sources**
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L800)

### View Rendering Pipeline
- Views receive a model and produce HTML by composing H nodes, injecting CSS via CssBuilder, and embedding JS via JsBuilder.
- Views call a common RenderPage helper that wraps content with skin-provided layout and theme variables.
- Localization is injected into models and used throughout views for labels and titles.

```mermaid
sequenceDiagram
participant Ctrl as "Controller"
participant Model as "ViewModel"
participant View as "View.Render(model)"
participant Skin as "ISkin"
participant H as "H Builder"
participant Css as "CssBuilder"
participant Js as "JsBuilder"
Ctrl->>Model : Build ViewModel
Ctrl->>View : Render(Model)
View->>Skin : GetSkin()/GetThemeVariables()
View->>H : Compose DOM tree
View->>Css : Generate styles
View->>Js : Generate scripts
View-->>Ctrl : HTML string
Ctrl-->>Ctrl : RenderHtml(html)
```

**Diagram sources**
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ChatView.cs:23-31](file://src/SiliconLife.App/Web/Views/ChatView.cs#L23-L31)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

**Section sources**
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ChatView.cs:23-31](file://src/SiliconLife.App/Web/Views/ChatView.cs#L23-L31)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### Skin Theming Framework
- ISkin defines:
  - Code and Name identifiers
  - PreviewInfo for selector UI
  - GetThemeVariables() returning CSS variables
  - RenderLayout(content) for full page structure
  - RenderErrorPage(message) for error pages
  - GetCustomStyles() and GetScripts() for additional assets
- SkinManager registers and discovers skins, resolves the active skin from configuration, and provides lookup utilities.
- Example skin ChatSkin demonstrates dark theme variables, container layout, and minimal script injection.

```mermaid
classDiagram
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(H content) H
+RenderErrorPage(H message) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class SkinManager {
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(code) ISkin?
+GetSkin() ISkin?
+GetAvailableSkins() IEnumerable<string>
+GetSkinName(code) string?
}
class ChatSkin {
+Code : string
+Name : string
+PreviewInfo : SkinPreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(H) H
+RenderErrorPage(H) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
ISkin <|.. ChatSkin
SkinManager --> ISkin : "resolves"
```

**Diagram sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)

**Section sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)

### Real-Time Communication via SSE
- ChatController handles /api/chat/stream by delegating to Router.HandleSSE, which invokes SSEHandler.
- SSEHandler maintains client list, sends periodic heartbeats, and supports sending events to user, channel, or all clients.
- History replay is supported to bootstrap new connections with prior messages.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant ChatCtrl as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Browser->>ChatCtrl : GET /api/chat/stream?channelId=...
ChatCtrl->>Router : HandleSSE(Context, userId, channelId)
Router->>SSE : HandleSSERequest(...)
SSE-->>Browser : "text/event-stream"
SSE->>SSE : Heartbeat every 15s
SSE-->>Browser : event : heartbeat
Note over SSE,Browser : Other controllers can push events via SendToUserAsync/SendToChannelAsync/SendToAllAsync
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [Router.cs:225-236](file://src/SiliconLife.App/Web/Router.cs#L225-L236)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)

**Section sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [Router.cs:225-236](file://src/SiliconLife.App/Web/Router.cs#L225-L236)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)

### HTML/CSS/JS Builders
- H Builder:
  - Creates typed elements, attributes, and children
  - Escapes text and attributes for safety
  - Supports void elements and nested structures
- CssBuilder:
  - Generates CSS with variables, selectors, media queries, keyframes
  - Supports inline style merging and comments
- JsBuilder:
  - Strongly-typed expression and statement building
  - Safe stringification and operator chaining
  - Control flow constructs (if/else, switch, loops) and function declarations

```mermaid
classDiagram
class H {
+Create(tag, children)
+Attr(name, value)
+Class(className)
+Id(id)
+OnClick(handler)
+Add(child)
+Build() string
}
class CssBuilder {
+WithVariable(name, value)
+Selector(selector)
+Property(name, value)
+Media(condition)
+Keyframes(name, configure)
+BuildInline() string
+Build() string
}
class JsSyntax {
<<abstract>>
+Build() string
}
class JsBlock
class JsIf
class JsSwitch
class JsFuncDecl
class JsArrowFunc
class JsObj
class JsCall
JsSyntax <|-- JsBlock
JsSyntax <|-- JsIf
JsSyntax <|-- JsSwitch
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
JsSyntax <|-- JsObj
JsSyntax <|-- JsCall
```

**Diagram sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)

### Localization Support
- Views and controllers use a localization manager to obtain language-specific strings for titles, labels, and dynamic content.
- Models carry localization instances to pass through the rendering pipeline.

**Section sources**
- [ChatController.cs:94-107](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L94-L107)
- [DashboardView.cs:23](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L23)
- [ChatView.cs:29-31](file://src/SiliconLife.App/Web/Views/ChatView.cs#L29-L31)

### Declarative UI Components
- A component system exists with a base class and factory providing reusable UI primitives such as Button, Input, Div, Form, Span, Label, Textarea, Select, Table, Card, Message, etc.
- Components encapsulate rendering logic and integrate with H/CssBuilder/JsBuilder for consistent output.

**Section sources**
- [ComponentBase.cs:1-46](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L1-L46)
- [Component.cs:1-105](file://src/SiliconLife.App/Web/Component/Component.cs#L1-L105)

## Dependency Analysis
High-level dependencies between core web components:

```mermaid
graph LR
WebHost["WebHost"] --> Router["Router"]
Router --> Controllers["Controllers"]
Controllers --> Views["Views"]
Views --> H["H Builder"]
Views --> Css["CssBuilder"]
Views --> Js["JsBuilder"]
Controllers --> SSE["SSEHandler"]
Controllers --> SkinMgr["SkinManager"]
SkinMgr --> ISkin["ISkin implementations"]
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L800)
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ChatView.cs:23-31](file://src/SiliconLife.App/Web/Views/ChatView.cs#L23-L31)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:19-149](file://src/SiliconLife.App/Web/CssBuilder.cs#L19-L149)
- [JsBuilder.cs:26-527](file://src/SiliconLife.App/Web/JsBuilder.cs#L26-L527)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

## Performance Considerations
- Use async I/O where possible; the server already offloads request handling to tasks.
- Avoid heavy work inside controllers; delegate to background services and push updates via SSE.
- Minimize payload sizes for SSE events; batch updates when feasible.
- Cache static assets at the browser level; avoid no-cache for non-critical resources if appropriate.
- Reuse builders and templates to reduce allocations in hot paths.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Port binding errors: Ensure the process has permission to bind to the selected port or reserve it via system tools.
- Initialization redirect loop: Verify that first-run initialization completes and sets initialized state; help pages remain accessible before initialization.
- SSE connection drops: Heartbeats are sent every 15 seconds; check network proxies and firewalls that may drop long-lived connections.
- 404 responses: Confirm route registration and HTTP method match; ensure path parameters are correctly provided.
- 500 responses: Inspect logs around request handling; wrap critical sections with try/catch and return meaningful error payloads.

**Section sources**
- [WebHost.cs:49-57](file://src/SiliconLife.App/Web/WebHost.cs#L49-L57)
- [Router.cs:248-275](file://src/SiliconLife.App/Web/Router.cs#L248-L275)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [Router.cs:344-362](file://src/SiliconLife.App/Web/Router.cs#L344-L362)

## Conclusion
The web interface combines a lightweight embedded server, a clear MVC-like controller system, a flexible skin theming framework, and robust real-time capabilities via SSE. The typed builders for HTML, CSS, and JS enable safe and maintainable view generation, while localization integrates seamlessly into the rendering pipeline. Extensibility points include custom skins, controllers, and components, allowing teams to tailor the UI and behavior without modifying core infrastructure.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a Custom Skin
- Implement ISkin with unique Code and Name, define theme variables, layout, error page, custom styles, and scripts.
- Register the skin type via SkinManager.RegisterSkin or discover automatically using DiscoverSkins.
- Reference the skin in configuration to activate it.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-175](file://src/SiliconLife.App/Web/ISkin.cs#L103-L175)
- [ChatSkin.cs:18-146](file://src/SiliconLife.App/Web/Skins/ChatSkin.cs#L18-L146)

### Creating a Custom Controller
- Derive from Controller and override Handle().
- Branch on Request.Url.AbsolutePath to serve different actions.
- Use RenderHtml/RenderJson/RenderText helpers and compose views/models.

**Section sources**
- [Controller.cs:20-161](file://src/SiliconLife.App/Web/Controller.cs#L20-L161)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)

### Creating a Custom Component
- Extend ComponentBase to add shared properties and behaviors.
- Provide a factory method in the Component static class for convenient creation.
- Use H/CssBuilder/JsBuilder to render the component’s markup and assets.

**Section sources**
- [ComponentBase.cs:1-46](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L1-L46)
- [Component.cs:1-105](file://src/SiliconLife.App/Web/Component/Component.cs#L1-L105)

### Using SSE for Real-Time Updates
- Connect to /api/chat/stream with optional channelId query parameter.
- Subscribe to events in the browser and handle heartbeat messages.
- Push events from controllers using SSEHandler.SendToUserAsync/SendToChannelAsync/SendToAllAsync.

**Section sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
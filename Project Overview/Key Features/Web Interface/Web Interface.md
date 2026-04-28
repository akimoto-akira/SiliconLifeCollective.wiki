# Web Interface

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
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
This document describes the Web Interface System, which provides a browser-based UI for interacting with the SiliconLife ecosystem. It follows an MVC-like architecture with a Router, Controllers, and Views, backed by a flexible skin system for themes. The system integrates with core services to expose RESTful APIs and supports real-time communication via Server-Sent Events (SSE).

## Project Structure
The web interface is organized around a small HTTP server, routing, controllers, views, models, skins, and builders for HTML, CSS, and JavaScript.

```mermaid
graph TB
subgraph "Web Host"
WH["WebHost"]
RT["Router"]
end
subgraph "Routing"
R1["RegisterControllers()"]
RM["Route Matching"]
end
subgraph "Controllers"
CBase["Controller (abstract)"]
DC["DashboardController"]
CC["ChatController"]
end
subgraph "Views & Models"
VB["ViewBase (abstract)"]
VM["ViewModelBase (abstract)"]
DV["DashboardView"]
end
subgraph "Skin System"
IS["ISkin (interface)"]
ASM["AdminSkin"]
CS["ChatSkin"]
SM["SkinManager"]
end
subgraph "Render Builders"
H["H (HTML builder)"]
CSS["CssBuilder"]
JS["JsBuilder"]
SSE["SSEHandler"]
end
WH --> RT
RT --> R1
RT --> RM
RM --> DC
RM --> CC
DC --> VB
CC --> VB
VB --> H
VB --> CSS
VB --> JS
VB --> IS
IS --> ASM
IS --> CS
SM --> IS
WH --> SSE
```

**Diagram sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)

## Core Components
- WebHost: An embedded HTTP server built on HttpListener that accepts requests and delegates to Router.
- Router: Registers routes and dispatches requests to appropriate Controller instances, including SSE handling.
- Controller: Base class providing request/response helpers, rendering methods, and JSON helpers.
- Views and Models: ViewBase renders pages using H (HTML builder), CssBuilder, and JsBuilder; ViewModelBase provides shared UI metadata.
- Skin System: ISkin defines theme contracts; SkinManager registers and selects skins; AdminSkin and ChatSkin provide concrete themes.
- SSEHandler: Manages Server-Sent Events for real-time updates.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Architecture Overview
The system uses a minimal HTTP server to serve both HTML pages and JSON APIs. Routing maps URLs to controller factories, which render either HTML via views or JSON for AJAX/API endpoints. Real-time updates are delivered via SSE.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "ViewBase"
participant Skin as "ISkin"
participant SSE as "SSEHandler"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router-->>Ctrl : controllerFactory()
Ctrl->>Ctrl : SetContext(context, params)
alt HTML page
Ctrl->>View : Render(model)
View->>Skin : RenderHtml(content)
Skin-->>View : H tree
View-->>Ctrl : HTML string
Ctrl-->>Client : 200 HTML
else JSON API
Ctrl-->>Client : 200 JSON
end
Client->>Router : SSE connect (optional)
Router->>SSE : HandleSSE(context, userId, channelId)
SSE-->>Client : Server-sent events
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Controller.cs:35-81](file://src/SiliconLife.Default/Web/Controller.cs#L35-L81)
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### Router
- Registers routes for controllers and HTTP methods, including REST endpoints and SSE.
- Matches incoming requests against registered patterns, extracting path parameters.
- Enforces initialization gating: redirects unauthenticated users to the init path and blocks non-init paths until initialized.

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not help| RedirectInit["302 to /init"]
CheckInit --> |Already initialized & is '/'| RedirectChat["302 to /chat"]
CheckInit --> |Otherwise| Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Dispatch["Instantiate controller<br/>SetContext()<br/>Handle()"]
Found --> |No| NotFound["404 Not Found"]
Dispatch --> Done(["Done"])
NotFound --> Done
RedirectInit --> Done
RedirectChat --> Done
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

### Controller
- Provides helpers for rendering HTML, JSON, text, redirects, cookies, headers, and request parsing.
- Exposes IsAjaxRequest and GetClientIp for convenience.
- Subclasses implement Handle() to branch on path segments and call view rendering or JSON endpoints.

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
+GetRequestBody()*
+GetJsonBody~T~()*
+SetCookie(name, value, expiresMinutes)*
+GetCookie(name)*
+SetHeader(name, value)*
+SetStatusCode(statusCode)*
+IsAjaxRequest()* : bool
+GetClientIp()* : string
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### DashboardController
- Serves the dashboard page and exposes stats and metrics endpoints.
- Uses SkinManager to apply the configured skin and ViewBase to render the page.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant DC as "DashboardController"
participant View as "DashboardView"
participant Skin as "ISkin"
Client->>Router : GET /dashboard
Router->>DC : Handle()
DC->>View : Render(vm)
View->>Skin : RenderHtml(content)
Skin-->>View : H tree
View-->>DC : HTML
DC-->>Client : 200 HTML
Client->>Router : GET /api/dashboard/stats
Router->>DC : Handle()
DC-->>Client : 200 JSON {stats}
Client->>Router : GET /api/dashboard/metrics
Router->>DC : Handle()
DC-->>Client : 200 JSON {metrics}
```

**Diagram sources**
- [DashboardController.cs:32-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L92)
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)

**Section sources**
- [DashboardController.cs:32-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L92)
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)

### ChatController
- Renders the chat page and provides SSE endpoint for real-time updates.
- Implements REST endpoints for conversations, messages, history, sending messages, stopping streams, and file uploads.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant CC as "ChatController"
participant SSE as "SSEHandler"
Client->>Router : GET /chat
Router->>CC : Handle()
CC-->>Client : 200 HTML
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : SSE stream
Client->>Router : GET /api/chat/conversations
Router->>CC : Handle()
CC-->>Client : 200 JSON [sessions]
Client->>Router : POST /api/chat/send
Router->>CC : Handle()
CC-->>Client : 200 JSON {success}
Client->>Router : POST /api/chat/stop
Router->>CC : Handle()
CC-->>Client : 200 JSON {success}
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

### Skin System
- ISkin defines rendering hooks for HTML shells, errors, common UI widgets, and theme CSS variables.
- SkinManager registers skins by type and resolves the configured skin from configuration.
- AdminSkin and ChatSkin provide distinct color palettes and component styles.

```mermaid
classDiagram
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+RenderHtml(content) H
+RenderError(message) H
+GetStyles() CssBuilder
+GetScripts() JsSyntax
+... widget methods ...
+GetThemeCss() CssBuilder
}
class SkinManager {
-Dictionary~string,Type~ _skins
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class AdminSkin
class ChatSkin
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
SkinManager --> ISkin : "creates"
```

**Diagram sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

**Section sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

### View Rendering and Model-View Binding
- ViewBase renders a page shell using H, CssBuilder, and JsBuilder, integrating a skin’s theme and common styles.
- ViewModelBase provides shared UI metadata (title, active menu, skin, localization, data bags).
- DashboardView demonstrates rendering statistics cards and an SVG chart, wiring in inline scripts for periodic updates.

```mermaid
classDiagram
class ViewBase {
+Render(object model) string
#EscapeHtml(text) string
#RenderPage(...) H
#RenderHeader(...)
#RenderSidebar(...)
+GetShellCss() CssBuilder
+GetCommonCss() CssBuilder
}
class ViewModelBase {
+string Title
+string ActiveMenu
+ISkin Skin
+DefaultLocalizationBase Localization
+Dictionary~string,object~ Data
+string[] Styles
+string[] Scripts
+Dictionary~string,string~ Meta
}
class DashboardView {
+Render(object) string
-RenderBody(vm) H
-GetStyles() CssBuilder
-GetScripts() JsSyntax
}
ViewBase <|-- DashboardView
ViewModelBase <|-- DashboardViewModel
```

**Diagram sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)

**Section sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)

### HTML/CSS/JS Builders
- H builds HTML trees with fluent methods for tags, attributes, and nesting.
- CssBuilder composes CSS with variables, selectors, media queries, and keyframes.
- JsBuilder generates JavaScript safely with typed syntax nodes and callbacks.

```mermaid
classDiagram
class H {
+Create(tag, children) H
+Attr(name, value) H
+Class(className) H
+Text(text) H
+Build() string
}
class CssBuilder {
+WithVariable(name, value) CssBuilder
+Selector(sel) CssBuilder
+Property(name, value) CssBuilder
+Media(cond) CssBuilder
+Keyframes(name, cfg) CssBuilder
+Build() string
}
class JsSyntax {
<<abstract>>
+Build() string
}
class JsBlock
class JsFuncDecl
class JsArrowFunc
JsSyntax <|-- JsBlock
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
```

**Diagram sources**
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)

**Section sources**
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)

### Real-Time Communication (SSE)
- SSEHandler manages client connections, heartbeat, and broadcasting to users/channels.
- ChatController delegates SSE handling to Router, which forwards to SSEHandler.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Provider as "IIMProvider/WebUIProvider"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>Client : Connected (SSE)
SSE->>Provider : OnConnected(client)
loop Heartbeat
SSE->>Client : event : heartbeat data : {...}
end
Provider-->>SSE : SendToUser/Channel/All(...)
SSE-->>Client : event : ... data : {...}
Client-->>SSE : Connection closed
SSE->>Provider : OnDisconnected(client)
```

**Diagram sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

**Section sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

## Dependency Analysis
- WebHost depends on Router and HttpListener.
- Router depends on Controller factories and SSEHandler.
- Controllers depend on ServiceLocator for core services and SkinManager for theming.
- Views depend on ViewBase, H, CssBuilder, JsBuilder, and ISkin.
- SkinManager depends on configuration and reflection to discover skins.

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CTRL["Controllers"]
CTRL --> VL["ViewBase"]
VL --> H["H"]
VL --> CSS["CssBuilder"]
VL --> JS["JsBuilder"]
VL --> SK["ISkin"]
CTRL --> SM["SkinManager"]
SM --> SK
RT --> SSE["SSEHandler"]
```

**Diagram sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Performance Considerations
- SSE heartbeats occur periodically; tune intervals to balance responsiveness and load.
- Views should minimize DOM manipulation; prefer efficient SVG rendering and periodic fetches.
- Controllers should avoid heavy synchronous work; offload to core services and use async patterns where possible.
- Skin CSS variables reduce duplication and enable fast theme switching.

## Troubleshooting Guide
- Initialization gating: Non-initialized requests to non-help paths redirect to /init. Ensure the first-run initialization completes.
- 404 routing: Verify route registration and HTTP method matching.
- SSE connectivity: Confirm Router.HandleSSE is invoked and SSEHandler is set; check client network and CORS headers.
- Rendering issues: Validate H tree construction and CSS/JS builder usage; ensure proper escaping for HTML and attributes.

**Section sources**
- [Router.cs:216-241](file://src/SiliconLife.Default/Web/Router.cs#L216-L241)
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Conclusion
The Web Interface System provides a compact, extensible MVC-like framework for serving both HTML and JSON APIs, with a robust skin system and real-time capabilities. Its modular design enables straightforward controller creation, view rendering, and theme customization, while maintaining clean separation of concerns.

## Appendices

### Practical Examples

- Creating a controller
  - Derive from Controller and implement Handle() to branch on path segments.
  - Use RenderHtml(), RenderJson(), or Redirect() to produce responses.
  - Reference: [Controller.cs:32-81](file://src/SiliconLife.Default/Web/Controller.cs#L32-L81), [DashboardController.cs:32-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L47)

- Rendering a view
  - Extend ViewBase and implement Render(model) to build H trees.
  - Use RenderPage(...) to assemble the shell with skin styles and scripts.
  - Reference: [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80), [DashboardView.cs:18-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L57)

- Customizing a skin
  - Implement ISkin or extend an existing skin; define theme CSS variables and widget renderers.
  - Register skins via SkinManager and select via configuration.
  - Reference: [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82), [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566), [ChatSkin.cs:341-358](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L341-L358)

- Model-view binding
  - Use ViewModelBase to carry UI metadata and data; pass to views for rendering.
  - Reference: [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31), [DashboardView.cs:20-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L20-L24)

- Real-time updates
  - Connect to /api/chat/stream and listen for events; use SSEHandler to broadcast to users/channels.
  - Reference: [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208), [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

- RESTful endpoints
  - Example routes include /api/dashboard/stats, /api/dashboard/metrics, /api/chat/stream, /api/chat/send, /api/chat/stop, and many others.
  - Reference: [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
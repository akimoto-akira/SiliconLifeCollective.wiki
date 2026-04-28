# Web Interface

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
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
This document describes the web interface for Silicon Life Collective, focusing on the MVC-like architecture, controller system, view management, and skin customization. It explains router-based navigation, controller implementations for different functional areas, and view component organization. It also covers the skin system for visual customization, responsive design patterns, and user experience optimization. Practical examples illustrate interface customization, controller extension, and view modification. Integration with backend services, real-time communication via Server-Sent Events (SSE), and security considerations for web access are documented. Browser compatibility, performance optimization, and accessibility compliance are addressed.

## Project Structure
The web interface is organized around a lightweight MVC-like framework:
- Router: Central request routing and controller dispatch
- Controller: Base controller with rendering helpers and request utilities
- Views: HTML rendering via a virtual DOM builder (H) and CSS/JS builders
- Skins: Pluggable visual themes with shared components and styles
- Models: View models extending a base class with localization and metadata
- SSE: Real-time event streaming
- WebHost: HTTP listener hosting the application

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
C["Controller (base)"]
V["ViewBase"]
H["H (HTML builder)"]
CSS["CssBuilder"]
JS["JsBuilder"]
SK["ISkin + Skins"]
VM["ViewModelBase + Models"]
end
subgraph "Runtime"
WH["WebHost"]
SSE["SSEHandler"]
end
WH --> R
R --> C
C --> V
V --> H
V --> CSS
V --> JS
V --> SK
V --> VM
R --> SSE
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Core Components
- Router: Registers routes and dispatches requests to controller factories. Supports dynamic path parameters and HTTP method matching. Integrates with SSE handler for real-time channels.
- Controller: Base class providing rendering helpers (HTML, JSON, text), cookies, headers, status codes, AJAX detection, and request body parsing.
- ViewBase: Renders a complete HTML page shell with header, sidebar, and content area. Composes CSS and JavaScript from skin, shell, common, and inline sources.
- H: Virtual DOM builder for constructing HTML nodes with attributes, classes, and nested children. Supports raw HTML and script/style injection.
- CssBuilder: Fluent builder for generating CSS with variables, selectors, media queries, and keyframes.
- JsBuilder: Fluent builder for generating JavaScript syntax safely, avoiding string concatenation pitfalls.
- ISkin: Contract for skins to provide preview info, theme CSS, component renderers, and page wrappers.
- WebHost: HTTP listener wrapper that starts/stops the server and delegates requests to the router.
- SSEHandler: Manages SSE connections, heartbeat, and broadcasting events to users/channels.

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Architecture Overview
The system follows a request-response lifecycle:
- WebHost accepts HTTP requests and delegates to Router
- Router matches the path/method to a registered controller factory, extracts path parameters, and instantiates the controller
- Controller handles the request, optionally renders views via Skin and ViewBase, and returns HTML/JSON/text
- SSEHandler supports long-lived event streams for real-time updates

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
Router-->>Ctrl : controller.SetContext(context, params)
Ctrl->>Ctrl : Handle()
alt HTML view
Ctrl->>View : Render(model)
View->>Skin : GetThemeCss(), GetStyles()
View-->>Client : Complete HTML page
else JSON API
Ctrl-->>Client : JSON response
end
Router->>SSE : HandleSSE(...) (optional)
SSE-->>Client : Server-sent events
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Controller.cs:33-109](file://src/SiliconLife.Default/Web/Controller.cs#L33-L109)
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)
- [SSEHandler.cs:191-202](file://src/SiliconLife.Default/Web/SSEHandler.cs#L191-L202)

## Detailed Component Analysis

### Router and Navigation
- Route registration: The Router registers controllers for both HTML pages and API endpoints, including chat, beings, timers, tasks, permissions, logs, audit, config, memory, work notes, knowledge, projects, executor, code browsing, and help.
- Dynamic parameters: Routes support path parameters (e.g., timer-executions/{timerId}), extracted during matching.
- Initialization gating: Requests before first initialization are redirected to the init path, except help endpoints.
- SSE integration: The Router can forward SSE requests to a shared SSEHandler.

```mermaid
flowchart TD
Start(["Incoming request"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not help & not init| RedirectInit["302 to /init"]
CheckInit --> |Already initialized & root| RedirectChat["302 to /chat"]
CheckInit --> |Match route| Dispatch["Instantiate controller and Handle()"]
CheckInit --> |No match| NotFound["404 response"]
Dispatch --> SSECheck{"SSE request?"}
SSECheck --> |Yes| SSE["Delegate to SSEHandler"]
SSECheck --> |No| Done(["Response sent"])
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

### Controller System
- Base Controller: Provides rendering helpers (HTML, JSON, text), cookies, headers, status codes, AJAX detection, and request body parsing. Also exposes query/body extraction utilities.
- Example: DashboardController demonstrates:
  - Route handling for index and API endpoints
  - Skin selection and view rendering
  - JSON statistics and metrics aggregation

```mermaid
classDiagram
class Controller {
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
Controller <|-- DashboardController
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [DashboardController.cs:18-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L93)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)

### View Management and Rendering Pipeline
- ViewBase: Renders a complete page shell with header, sidebar, and content area. Composes CSS and JS from skin/theme/common sources and optional inline scripts/styles.
- H: Virtual DOM builder constructs HTML nodes with attributes, classes, and nested children. Supports raw HTML and script/style injection.
- DashboardView: Demonstrates:
  - Using ViewBase.Render to wrap content with skin and localization
  - Inline CSS via CssBuilder
  - Inline JS via JsBuilder to fetch stats and draw charts

```mermaid
sequenceDiagram
participant Ctrl as "Controller"
participant View as "ViewBase"
participant Skin as "ISkin"
participant H as "H"
participant Resp as "Response"
Ctrl->>View : Render(model)
View->>Skin : GetThemeCss(), GetStyles()
View->>H : Compose header/sidebar/content
View-->>Resp : HTML bytes
```

**Diagram sources**
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)

**Section sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)

### Skin System and Visual Customization
- ISkin contract: Defines preview info, HTML/page wrappers, error rendering, component renderers (buttons, inputs, cards, etc.), and CSS/JS retrieval.
- SkinManager: Discovers and registers skins, resolves current skin from configuration, and enumerates available skins.
- AdminSkin: Concrete skin implementing theme CSS variables, component renderers, and page-level styles. Demonstrates:
  - Theme variable definitions
  - Component renderers returning H nodes
  - Shell and common CSS composition

```mermaid
classDiagram
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+H RenderHtml(content)
+H RenderError(message)
+CssBuilder GetStyles()
+JsSyntax GetScripts()
+... component renderers ...
+CssBuilder GetThemeCss()
}
class SkinManager {
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code)
+GetSkin()
+GetAvailableSkins()
+GetSkinName(code)
}
class AdminSkin
ISkin <|.. AdminSkin
SkinManager --> ISkin : "manages instances"
```

**Diagram sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

**Section sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [SkinManager.cs:84-140](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

### Responsive Design Patterns
- ViewBase defines media queries for responsive sidebar behavior:
  - Tablet breakpoint adjusts sidebar width
  - Mobile breakpoint collapses sidebar to icons-only
  - Extra-small breakpoint hides sidebar entirely
- Common CSS establishes grid layouts (stats), cards, forms, tables, pagination, and badges with unified base styles.

**Section sources**
- [ViewBase.cs:215-242](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L215-L242)
- [ViewBase.cs:418-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L418-L457)

### Real-Time Communication (SSE)
- SSEHandler manages client connections, heartbeat, and broadcasting to users/channels/all.
- Router delegates SSE requests to the shared SSEHandler.
- Typical usage: Chat history streaming and periodic heartbeats.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Store as "Server"
Client->>Router : GET /sse?userId=...&channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : Connected (keep-alive)
loop Heartbeat
SSE-->>Client : event : heartbeat data : {...}
end
Store->>SSE : SendToUser(userId, "event", payload)
SSE-->>Client : event : event data : payload
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)

**Section sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

### Security Considerations
- WebSecurity provides IP allow/deny lists and mode selection (whitelist vs blacklist). It can be loaded from configuration.
- WebCode attributes mark web-accessible code elements for introspection and documentation.
- Controller base provides client IP detection via forwarded headers.

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [WebSecurity.cs:165-303](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L303)
- [Controller.cs:142-150](file://src/SiliconLife.Default/Web/Controller.cs#L142-L150)

### Practical Examples

#### Extending a Controller
- Add a new controller inheriting from Controller
- Implement Handle() to branch on path and call private actions
- Use RenderHtml/RenderJson helpers and request utilities (cookies, headers, body)
- Example pattern: DashboardController.Handle() branches on path and calls Index(), GetStats(), GetMetrics()

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [Controller.cs:33-109](file://src/SiliconLife.Default/Web/Controller.cs#L33-L109)

#### Modifying a View
- Extend ViewBase.Render to compose page content
- Use H to build semantic HTML and embed inline CSS/JS via CssBuilder/JsBuilder
- Example: DashboardView composes stats and chart containers and attaches inline JS to fetch data and draw SVG bars

**Section sources**
- [DashboardView.cs:18-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L115)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)

#### Creating a New Skin
- Implement ISkin with Code, Name, PreviewInfo, and component renderers
- Provide GetThemeCss() with CSS variables and component styles
- Optionally override RenderHtml/RenderError for page-level customization
- Register skin via SkinManager.RegisterSkin or discovery

**Section sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

## Dependency Analysis
- Router depends on controller factories and SSEHandler
- Controllers depend on ServiceLocator for domain services and SkinManager for views
- Views depend on H, CssBuilder, JsBuilder, ISkin, and ViewModelBase
- WebHost depends on Router
- SSEHandler is injected into Router for SSE requests

```mermaid
graph LR
WH["WebHost"] --> R["Router"]
R --> C1["Controller"]
R --> C2["Controller"]
R --> SSE["SSEHandler"]
C1 --> V["ViewBase"]
C2 --> V
V --> H["H"]
V --> CSS["CssBuilder"]
V --> JS["JsBuilder"]
V --> SK["ISkin"]
V --> VM["ViewModelBase"]
```

**Diagram sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Performance Considerations
- Minimize inline JavaScript and CSS; prefer skin-provided styles and scripts for caching
- Use CssBuilder and JsBuilder to avoid string concatenation overhead and reduce runtime allocations
- Leverage SSE for efficient real-time updates instead of polling
- Keep view rendering logic minimal; delegate heavy computation to controllers/services
- Use responsive breakpoints judiciously to avoid excessive reflows on small screens

## Troubleshooting Guide
- 404 Not Found: Occurs when no route matches the request path/method. Verify route registration and trailing slashes.
- 500 Internal Server Error: Thrown when request handling fails. Check server logs for exceptions.
- Initialization gating: Non-init requests redirect to /init until first-run completes. Ensure InitController is registered and working.
- SSE connectivity: Confirm Access-Control-Allow-Origin and keep-alive headers. Heartbeats indicate healthy connections.
- Security: If IP filtering is enabled, ensure the client IP is allowed or configured appropriately.

**Section sources**
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [Router.cs:216-233](file://src/SiliconLife.Default/Web/Router.cs#L216-L233)
- [SSEHandler.cs:71-75](file://src/SiliconLife.Default/Web/SSEHandler.cs#L71-L75)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)

## Conclusion
The web interface employs a compact MVC-like architecture with a robust Router, reusable Controller base, fluent HTML/CSS/JS builders, and a flexible skin system. It integrates real-time updates via SSE and provides a responsive shell with configurable skins. The design emphasizes maintainability, testability, and extensibility, enabling straightforward customization and controller/view extensions.

## Appendices

### API Surface Summary
- Router: RegisterController, HandleRequest, HandleSSE, SetSharedSSEHandler
- Controller: RenderHtml, RenderJson, RenderText, Redirect, SetHeader, SetCookie, GetJsonBody, IsAjaxRequest
- ViewBase: Render, RenderPage, Shell CSS and common CSS composition
- H: Element creation, attributes, classes, nesting, raw HTML/script/style
- CssBuilder: Variables, selectors, media queries, keyframes
- JsBuilder: Safe JavaScript AST-like construction
- ISkin: Theme CSS, component renderers, page wrappers
- WebHost: StartAsync, StopAsync, Dispose
- SSEHandler: HandleSSERequest, SendToUser/Channel/All, ClientCount

**Section sources**
- [Router.cs:180-202](file://src/SiliconLife.Default/Web/Router.cs#L180-L202)
- [Controller.cs:35-140](file://src/SiliconLife.Default/Web/Controller.cs#L35-L140)
- [ViewBase.cs:25-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L25-L80)
- [H.cs:28-282](file://src/SiliconLife.Default/Web/H.cs#L28-L282)
- [CssBuilder.cs:25-127](file://src/SiliconLife.Default/Web/CssBuilder.cs#L25-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [SSEHandler.cs:68-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L181)
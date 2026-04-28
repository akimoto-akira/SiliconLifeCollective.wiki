# Web Interface Architecture

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [ChatView.cs](file://src/SiliconLife.Default/Web/Views/ChatView.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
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
This document describes the web interface architecture of the Silicon Life Collective application. It focuses on the MVC-like pattern implemented by the Router, Controller base class, and View system. It also covers the WebHost infrastructure for hosting the HTTP server, routing and resolving URLs to controller actions, rendering HTML and JSON responses, and integrating with backend services. Security considerations, session management, and skin customization are addressed to support a robust and extensible web UI.

## Project Structure
The web interface layer resides under src/SiliconLife.Default/Web and is organized by concerns:
- Routing and dispatch: Router
- HTTP server hosting: WebHost
- Base controller and helpers: Controller
- Views and UI composition: ViewBase, H, CssBuilder, JsBuilder, ISkin, skins
- Security utilities: WebSecurity
- Controllers and Views for features: Controllers, Views, Models

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
WH["WebHost"]
CBase["Controller (base)"]
VBase["ViewBase"]
H["H (HTML builder)"]
CS["CssBuilder"]
JS["JsBuilder"]
SK["ISkin + AdminSkin"]
SEC["WebSecurity"]
end
subgraph "Features"
DC["DashboardController"]
CC["ChatController"]
DV["DashboardView"]
CV["ChatView"]
VM["ViewModelBase"]
end
WH --> R
R --> DC
R --> CC
DC --> DV
CC --> CV
DV --> VBase
CV --> VBase
VBase --> H
VBase --> CS
VBase --> JS
DV --> VM
CV --> VM
SK --> VBase
SEC --> WH
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)
- [ChatView.cs:20-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L800)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)
- [ChatView.cs:20-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L800)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Core Components
- Router: Central request dispatcher that registers routes, resolves URL patterns, extracts parameters, and invokes the appropriate controller action. It also handles initialization redirects and SSE bridging.
- Controller: Base class providing HTTP request/response helpers, rendering methods (HTML, JSON, text), cookies, headers, and redirect utilities.
- WebHost: HTTP server host built on HttpListener, managing prefixes, lifecycle, and delegating requests to Router.
- ViewBase: Foundation for UI components with HTML scaffolding, CSS/JS composition, localization, and skin integration.
- H/CssBuilder/JsBuilder: Declarative builders for HTML, CSS, and JavaScript generation.
- ISkin/AdminSkin: Theming abstraction and implementation for UI customization.
- WebSecurity: IP allow/deny lists, configuration-driven security toggles, and code browser metadata.

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

## Architecture Overview
The web layer follows a request-response flow:
- WebHost accepts HTTP requests and delegates to Router.
- Router matches the URL against registered routes, extracts path parameters, and instantiates the matching controller.
- Controller handles the request, coordinates with core services via ServiceLocator, builds a view model, and renders HTML or JSON.
- ViewBase composes the final HTML using H, CssBuilder, and JsBuilder, applying the active skin.
- Optional SSE bridging is handled by Router for streaming responses.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "ViewBase"
participant Skin as "ISkin"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router->>Ctrl : new Controller + SetContext()
Ctrl->>Ctrl : Handle()
alt HTML view
Ctrl->>View : Render(viewModel)
View->>Skin : Apply theme/styles/scripts
View-->>Ctrl : HTML string
Ctrl-->>Host : RenderHtml(...)
else JSON API
Ctrl-->>Host : RenderJson(...)
end
Host-->>Client : HTTP response
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:33-110](file://src/SiliconLife.Default/Web/Controller.cs#L33-L110)
- [ViewBase.cs:25-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L25-L80)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)

## Detailed Component Analysis

### Router: Central Request Dispatcher
Responsibilities:
- Registers routes for controllers with HTTP method and base path.
- Matches incoming requests to registered patterns, extracting path parameters.
- Initializes state and redirects during first-run initialization.
- Bridges SSE requests to shared handler.
- Returns 404/500 on unmatched routes or errors.

Key behaviors:
- Route registration uses keys of the form "{METHOD}:{BASE_PATH}".
- Pattern matching supports literal segments and parameterized segments like "/project/{id}/tasks".
- Initialization gating ensures non-init routes redirect to "/init" until initialized.
- SSE bridging delegates to a shared handler instance.

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialization state"]
CheckInit --> |Not initialized & not help/init| RedirectInit["302 to /init"]
CheckInit --> |Already initialized & path is '/'| RedirectChat["302 to /chat"]
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Instantiate["Instantiate controller<br/>SetContext()"]
Instantiate --> Dispatch["controller.Handle()"]
Found --> |No| NotFound["404 response"]
Dispatch --> Done(["Done"])
RedirectInit --> Done
RedirectChat --> Done
NotFound --> Done
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-281](file://src/SiliconLife.Default/Web/Router.cs#L262-L281)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:175-202](file://src/SiliconLife.Default/Web/Router.cs#L175-L202)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

### Controller Base Class
Responsibilities:
- Exposes Context, Request, Response, and Parameters to derived controllers.
- Provides rendering helpers: RenderHtml, RenderJson, RenderText, Redirect.
- Input helpers: GetQueryValue, GetRequestBody, GetJsonBody<T>.
- Cookies and headers: SetCookie, GetCookie, SetHeader, SetStatusCode.
- AJAX detection and client IP extraction.

Usage patterns:
- Derived controllers override Handle() and branch by current path.
- Controllers fetch services from ServiceLocator and build view models.
- Controllers render either HTML pages or JSON APIs.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### WebHost: HTTP Server Hosting
Responsibilities:
- Starts/stops HttpListener with configurable port and intranet allow mode.
- Accepts contexts asynchronously and schedules per-request handling.
- Delegates to Router and logs/handles exceptions.

Lifecycle:
- Prefixes configured for localhost or all interfaces depending on allowIntranet flag.
- Uses a cancellation token to gracefully shut down.
- Wraps Router.HandleRequest and ensures 500 responses on unhandled errors.

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

### View System: ViewBase and Composition
ViewBase:
- Provides RenderPage to assemble HTML with head/body, CSS/JS injection, and skin integration.
- Implements escaping for HTML attributes/text.
- Supplies reusable CSS via GetShellCss and GetCommonCss.

H/CssBuilder/JsBuilder:
- H: Fluent HTML builder with tag creation, attributes, classes, and nesting.
- CssBuilder: Declarative CSS with selectors, media queries, keyframes, and variables.
- JsBuilder: Declarative JavaScript AST with expressions, statements, control flow, and helpers.

Skin Integration:
- ISkin defines rendering primitives and theme variables.
- AdminSkin demonstrates a concrete theme with CSS variables and component renderers.

```mermaid
classDiagram
class ViewBase {
+Render(object model) string
+EscapeHtml(text) string
+RenderPage(...) H
+GetShellCss() CssBuilder
+GetCommonCss() CssBuilder
}
class H {
+Create(tag, children) H
+Attr(name, value) H
+Class(className) H
+Add(child) H
+Build() string
}
class CssBuilder {
+Selector(sel) CssBuilder
+Property(name, value) CssBuilder
+Media(cond) CssBuilder
+Keyframes(name, cfg) CssBuilder
+Build() string
}
class JsBuilder {
+Build() string
+FuncDecl/ArrowFunc/Block/Assign/Call/...
}
class ISkin {
<<interface>>
+Code string
+Name string
+GetStyles() CssBuilder
+GetThemeCss() CssBuilder
+Render*() H
}
ViewBase --> H : "builds"
ViewBase --> CssBuilder : "styles"
ViewBase --> JsBuilder : "scripts"
ViewBase --> ISkin : "applies"
```

**Diagram sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)

**Section sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

### Example: DashboardController Implementation
Highlights:
- Routes include "/dashboard" (HTML) and "/api/dashboard/stats" and "/api/dashboard/metrics" (JSON).
- Index() constructs a DashboardViewModel, selects a skin, renders DashboardView, and returns HTML.
- API endpoints compute stats and metrics and return JSON.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant DC as "DashboardController"
participant View as "DashboardView"
participant VM as "DashboardViewModel"
Client->>Router : GET /dashboard
Router->>DC : new DashboardController + Handle()
DC->>VM : construct view model
DC->>View : Render(viewModel)
View-->>DC : HTML
DC-->>Client : 200 HTML
Client->>Router : GET /api/dashboard/stats
Router->>DC : new DashboardController + Handle()
DC-->>Client : 200 JSON {stats}
```

**Diagram sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)

**Section sources**
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)

### Example: ChatController Implementation and SSE
Highlights:
- Routes include "/chat" (HTML), "/api/chat/stream" (SSE), and various API endpoints.
- Index() builds a ChatViewModel with sessions, beings, and tool display names, then renders ChatView.
- HandleSSE() delegates to Router to bridge SSE events to clients.
- File upload supports both JSON-local-path and multipart/form-data with security checks.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant CC as "ChatController"
participant View as "ChatView"
participant VM as "ChatViewModel"
Client->>Router : GET /chat
Router->>CC : new ChatController + Handle()
CC->>VM : construct view model
CC->>View : Render(viewModel)
View-->>CC : HTML
CC-->>Client : 200 HTML
Client->>Router : GET /api/chat/stream?channelId=...
Router->>CC : new ChatController + Handle()
CC->>Router : HandleSSE(context, userId, channelId)
Router-->>Client : SSE stream
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [ChatView.cs:22-30](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L22-L30)

**Section sources**
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)
- [ChatView.cs:20-800](file://src/SiliconLife.Default/Web/Views/ChatView.cs#L20-L800)

### Route Configuration Examples
Router.RegisterControllers wires up numerous routes:
- Dashboard: "/dashboard", "/api/dashboard/stats", "/api/dashboard/metrics"
- Chat: "/chat", "/api/chat/stream", "/api/chat/conversations", "/api/chat/messages", "/api/chat/history", "/api/chat/send", "/api/chat/stop", "/api/chat/upload"
- Beings: "/beings", "/beings/soul", "/beings/ai-config", "/api/beings/list", "/api/beings/detail", "/api/beings/soul/save", "/api/beings/ai-config/save", "/api/beings/ai-config/models"
- Timers, Tasks, Permissions, Logs, Audit, Config, Memory, WorkNotes, Knowledge, Projects, Executor, Code Browser/Hover, Permission Requests, About, Help, Init

These registrations demonstrate:
- Multiple HTTP methods per endpoint (e.g., POST for saves).
- Parameterized segments (e.g., "/project/{id}/tasks").
- API and UI routes coexisting.

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

### View Composition Patterns
- ViewBase.RenderPage composes head/body, injects inline styles/scripts, and applies skin CSS.
- H creates nested HTML nodes with fluent APIs for attributes and children.
- CssBuilder organizes styles with selectors, media queries, and CSS variables.
- JsBuilder generates JavaScript code with typed syntax nodes and helpers.

**Section sources**
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [H.cs:28-175](file://src/SiliconLife.Default/Web/H.cs#L28-L175)
- [CssBuilder.cs:33-126](file://src/SiliconLife.Default/Web/CssBuilder.cs#L33-L126)
- [JsBuilder.cs:473-528](file://src/SiliconLife.Default/Web/JsBuilder.cs#L473-L528)

### Security Considerations and Session Management
- IP allow/deny lists: WebSecurity exposes AddAllowedIP/AddDeniedIP and IsAllowed checks. Modes include blacklist vs whitelist.
- Configuration-driven toggles: LoadFromConfig reads web_security_enabled, ip_whitelist, ip_blacklist.
- File upload security: ChatController validates file size, MIME type, and path traversal protection.
- Cookies: Controller.SetCookie sets HttpOnly cookies with expiration.
- Client IP: Controller.GetClientIp respects X-Forwarded-For and falls back to RemoteEndPoint.

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [ChatController.cs:441-578](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L578)
- [Controller.cs:111-150](file://src/SiliconLife.Default/Web/Controller.cs#L111-L150)

### Integration with Backend Services
- Controllers resolve services via ServiceLocator (e.g., SiliconBeingManager, ChatSystem, SkinManager, IIMProvider).
- Controllers integrate with core systems to fetch data, persist state, and emit events (e.g., SSE notifications).
- Views consume localized strings and render interactive UIs with dynamic updates.

**Section sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [ChatController.cs:35-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L35-L42)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Dependency Analysis
High-level dependencies:
- WebHost depends on Router.
- Router depends on controllers (factories) and SSE handler.
- Controllers depend on ServiceLocator and core services.
- Views depend on ViewBase, H, CssBuilder, JsBuilder, and ISkin.
- ISkin implementations (e.g., AdminSkin) provide theme CSS and component renderers.

```mermaid
graph LR
WH["WebHost"] --> R["Router"]
R --> CTRL["Controllers"]
CTRL --> SL["ServiceLocator"]
CTRL --> V["Views"]
V --> VB["ViewBase"]
VB --> H["H"]
VB --> CS["CssBuilder"]
VB --> JS["JsBuilder"]
VB --> SK["ISkin"]
SK --> AS["AdminSkin"]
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
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)

## Performance Considerations
- Rendering: Prefer JSON APIs for data-heavy endpoints to minimize HTML overhead.
- Streaming: Use SSE for real-time updates; ensure proper cancellation and resource cleanup.
- Static assets: Router recognizes static extensions and avoids unnecessary controller invocation.
- Compression: Consider enabling compression at the host level if needed.
- Minification: Inline CSS/JS in production builds to reduce round-trips.

## Troubleshooting Guide
Common issues and remedies:
- Port binding failures: WebHost throws on HttpListenerException; run with elevated privileges or reserve the port.
- Initialization redirect loop: Router redirects unauthenticated non-init routes to "/init"; ensure initialization completes.
- 404/500 errors: Router logs unmatched routes and exceptions; verify route registration and controller Handle() logic.
- File uploads blocked: ChatController enforces size and path checks; adjust limits or fix paths accordingly.
- CORS: Not implemented in this layer; configure upstream proxy or reverse proxy for cross-origin needs.

**Section sources**
- [WebHost.cs:51-60](file://src/SiliconLife.Default/Web/WebHost.cs#L51-L60)
- [Router.cs:216-233](file://src/SiliconLife.Default/Web/Router.cs#L216-L233)
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [ChatController.cs:441-578](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L578)

## Conclusion
The web interface layer implements a clean MVC-like pattern with a Router as the central dispatcher, a Controller base class providing HTTP utilities, and a View system powered by declarative builders and skin abstractions. WebHost hosts the HTTP server and integrates tightly with Router. Security utilities and controller-side validations protect the system. Together, these components enable scalable UI development, flexible theming, and robust integration with backend services.
# Web Interface & User Experience

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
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
This document explains the web interface and user experience system of the project. It covers the MVC controller architecture, the Router routing system, and the WebHost HTTP server implementation. It also documents the skin system for UI customization, view models and rendering patterns, and real-time communication via Server-Sent Events (SSE). Practical examples show how to customize skins, create new views, implement controller actions, and extend the user interface. Finally, it addresses responsive design, accessibility, cross-browser compatibility, and performance optimization.

## Project Structure
The web subsystem resides under src/SiliconLife.Default/Web and is organized by concerns:
- Controllers: request handlers implementing the MVC pattern
- Models: view models carrying UI data and metadata
- Views: HTML rendering pipeline with a fluent builder
- Skins: UI themes and reusable component renderers
- Infrastructure: Router, WebHost, SSEHandler, WebSecurity, and helpers

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
WH["WebHost"]
SEC["WebSecurity"]
SSE["SSEHandler"]
SKM["SkinManager"]
ISK["ISkin"]
VM["ViewModelBase"]
VB["ViewBase"]
CTRL["Controller"]
end
subgraph "Controllers"
DASH["DashboardController"]
end
subgraph "Skins"
ADM["AdminSkin"]
CHAT["ChatSkin"]
end
WH --> R
R --> CTRL
CTRL --> DASH
DASH --> VM
DASH --> VB
VB --> ISK
SKM --> ISK
ADM --> ISK
CHAT --> ISK
R --> SSE
WH --> SEC
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [WebHost.cs:39-181](file://src/SiliconLife.Default/Web/WebHost.cs#L39-L181)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [SSEHandler.cs:25-251](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L251)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [ViewBase.cs:19-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L78)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

**Section sources**
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [WebSecurity.cs:34-303](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L303)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [ViewBase.cs:19-451](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L451)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

## Core Components
- MVC Controller: Base controller with request/response helpers, JSON/HTML/text rendering, cookies, headers, and AJAX detection.
- Router: Route registration and matching with parameter extraction, static file filtering, and initialization gating.
- WebHost: HTTP listener wrapper with lifecycle management and per-request dispatch to Router.
- WebSecurity: IP allow/deny lists, mode switching, and configuration loading.
- SSEHandler: Real-time event streaming with heartbeat, user/channel targeting, and client lifecycle.
- Skin System: Theme abstraction with component renderers, CSS variable theming, and discovery.
- View Rendering: Fluent HTML builder (H), view base with shared shell, and CSS/JS composition.
- View Models: Typed data containers with localization and skin binding.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [ViewBase.cs:19-451](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L451)
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)

## Architecture Overview
The runtime flow begins with WebHost accepting requests, delegating to Router for routing, instantiating the appropriate Controller, and invoking Handle. Views render HTML using a fluent builder and skins, while SSEHandler manages long-lived event streams.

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
Router->>Ctrl : Instantiate controller
Ctrl->>Ctrl : SetContext(context, params)
Ctrl->>Ctrl : Handle()
alt HTML view
Ctrl->>View : Render(model)
View->>Skin : GetStyles()/GetThemeCss()
View-->>Client : HTML response
else JSON API
Ctrl-->>Client : JSON response
end
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [ViewBase.cs:35-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L35-L78)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)

## Detailed Component Analysis

### MVC Controller Architecture
- Responsibilities: encapsulate HttpListenerContext, expose helpers for rendering, cookies, headers, JSON parsing, and request metadata.
- Rendering: RenderHtml, RenderJson, RenderText, Redirect, with standardized caching and content-type headers.
- Utilities: GetQueryValue, GetRequestBody, GetJsonBody, SetCookie, GetCookie, SetHeader, SetStatusCode, IsAjaxRequest, GetClientIp.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle() void
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody() string
+GetJsonBody~T~() T
+SetCookie(name, value, expiresMinutes)
+GetCookie(name) string
+SetHeader(name, value)
+SetStatusCode(code)
+IsAjaxRequest() bool
+GetClientIp() string
}
```

**Diagram sources**
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

### Router Routing System
- Route Registration: RegisterController supports base path and HTTP method, building a lookup keyed by "METHOD:/path".
- Route Matching: TryMatchPattern handles literal matches and parameterized segments like "/api/memory/{id}".
- Initialization Gating: Redirects unauthenticated or uninitialized requests to the init flow for static assets; otherwise responds 404.
- SSE Integration: Routes can delegate to a shared SSEHandler for event streams.

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not init & not POST| RedirectInit["302 to /init"]
CheckInit --> |Already initialized & path is /| RedirectChat["302 to /chat"]
CheckInit --> |Match route| Instantiate["Instantiate controller"]
Instantiate --> SetCtx["SetContext(context, params)"]
SetCtx --> Handle["controller.Handle()"]
CheckInit --> |No match| NotFound["404 Not Found"]
Handle --> End(["Response sent"])
NotFound --> End
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Router.cs:207-253](file://src/SiliconLife.Default/Web/Router.cs#L207-L253)

**Section sources**
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)

### WebHost HTTP Server Implementation
- Lifecycle: StartAsync binds HttpListener to localhost or all interfaces depending on configuration; StopAsync cancels and disposes resources.
- Request Loop: Accepts contexts asynchronously and dispatches to Router.HandleRequest.
- Error Handling: Catches exceptions and writes 500 responses.

```mermaid
sequenceDiagram
participant App as "App"
participant WH as "WebHost"
participant L as "HttpListener"
participant R as "Router"
App->>WH : StartAsync()
WH->>L : Start()
loop Accept contexts
WH->>L : GetContextAsync()
L-->>WH : HttpListenerContext
WH->>R : HandleRequest(context)
end
App->>WH : StopAsync()
WH->>L : Stop()
```

**Diagram sources**
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

### Skin System for UI Customization
- ISkin defines rendering hooks for HTML shells, errors, styles, scripts, and UI components (buttons, inputs, cards, etc.).
- SkinManager discovers and registers skins, resolves current skin from configuration, and exposes available skins.
- Example skins: AdminSkin and ChatSkin demonstrate theme CSS variables and component renderers.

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
+RenderButton(...)
+RenderInput(...)
+RenderCard(...)
+...
+GetThemeCss() CssBuilder
}
class SkinManager {
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string?
}
class AdminSkin
class ChatSkin
AdminSkin ..|> ISkin
ChatSkin ..|> ISkin
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

**Section sources**
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

### View Models and Rendering Patterns
- ViewModelBase: Provides Title, ActiveMenu, Skin, Localization, Data bag, Styles, Scripts, and Meta.
- ViewBase: Renders a consistent shell (header, sidebar, content area) using H and skin-provided CSS/JS; includes responsive CSS and common component styles.
- H: Fluent HTML builder supporting attributes, classes, nesting, and safe escaping.

```mermaid
classDiagram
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
class ViewBase {
-StringBuilder Sb
+Render(model) string
#EscapeHtml(text) string
#RenderPage(skin,title,menu,loc,body,inlineScripts,inlineStyles) string
#RenderHeader(loc) H
#RenderSidebar(menu,loc) H
#GetShellCss() CssBuilder
#GetCommonCss() CssBuilder
}
class H {
+Create(tag, children) H
+Div(children) H
+Span(children) H
+... tag helpers
+Attr(name,value) H
+Class(name) H
+Build() string
}
ViewBase --> H : "builds HTML"
ViewModelBase <.. ViewBase : "consumed by"
```

**Diagram sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [ViewBase.cs:19-451](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L451)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)

**Section sources**
- [ViewModelBase.cs:18-28](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L18-L28)
- [ViewBase.cs:19-451](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L451)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)

### Real-Time Communication via Server-Sent Events
- SSEHandler maintains a list of connected clients, sends periodic heartbeats, and supports targeted events to users/channels/all.
- Router delegates SSE requests to SSEHandler when configured.
- Clients receive a stream with Access-Control-Allow-Origin and keep-alive semantics.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant C as "SSEClient"
Client->>Router : GET /sse?userId=...&channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>C : Create SSEClient
SSE-->>Client : 200 text/event-stream
loop Heartbeat
SSE->>C : SendEvent("heartbeat", {timestamp})
end
SSE->>Client : SendEvent(eventType, data)*
Client-->>SSE : Connection closed
SSE->>C : RemoveClient
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

**Section sources**
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [Router.cs:123-150](file://src/SiliconLife.Default/Web/Router.cs#L123-L150)

### WebSecurity Implementation and Authentication Mechanisms
- IP Allow/Deny Lists: Whitelist vs blacklist modes, thread-safe updates, and checks against configured IPs.
- Configuration Loading: Reads booleans and arrays from a dictionary to enable/disable and populate lists.
- Attributes: WebCode, WebHidden, WebRoute support code browsing and route annotations.

```mermaid
flowchart TD
A["Incoming request IP"] --> B{"Denied?"}
B --> |Yes| Deny["Reject"]
B --> |No| Mode{"Blacklist mode?"}
Mode --> |Yes| AllowAll["Allow (unless denied)"]
Mode --> |No| CheckAllow{"Allowed list present?"}
CheckAllow --> |No| AllowAll
CheckAllow --> |Yes| InAllow{"In allow list?"}
InAllow --> |Yes| AllowAll
InAllow --> |No| Deny
```

**Diagram sources**
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)
- [WebSecurity.cs:129-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L129-L162)

**Section sources**
- [WebSecurity.cs:34-303](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L303)

### Practical Examples

#### Customize a Skin
- Implement ISkin or extend an existing skin:
  - Define Code and Name
  - Provide PreviewInfo with theme colors
  - Override GetStyles and GetThemeCss to define CSS variables and component styles
  - Implement Render* methods for UI primitives
- Register the skin via SkinManager.RegisterSkin or discover via SkinManager.DiscoverSkins(assembly).
- The system resolves the current skin from configuration and applies it across views.

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)

#### Create a New View
- Derive from ViewBase and implement Render(object model).
- Use H helpers to build the DOM tree and call RenderPage with skin, title, active menu, localization, and body content.
- Optionally provide inline styles and scripts via GetStyles and GetScripts.

**Section sources**
- [ViewBase.cs:19-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L19-L78)
- [H.cs:28-281](file://src/SiliconLife.Default/Web/H.cs#L28-L281)

#### Implement a Controller Action
- Derive from Controller and override Handle to branch on Request.Url.AbsolutePath.
- For HTML pages, construct a ViewModel, render a View, and call RenderHtml.
- For APIs, compute data and call RenderJson.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)

#### Extend the User Interface
- Add new routes in Router.RegisterControllers and map them to new controllers.
- Create new views and/or extend existing ones to render new UI components.
- Use SkinManager to switch themes and ensure CSS variables align with your design tokens.

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

## Dependency Analysis
- Controllers depend on ServiceLocator for domain services and SkinManager for UI theme resolution.
- Views depend on ViewBase and ISkin for consistent rendering and theming.
- Router depends on SSEHandler for real-time features and on configuration for initialization gating.
- WebHost depends on Router and optionally WebSecurity for access control.

```mermaid
graph LR
WH["WebHost"] --> R["Router"]
R --> CTRL["Controller"]
CTRL --> VM["ViewModelBase"]
CTRL --> VB["ViewBase"]
VB --> ISK["ISkin"]
R --> SSE["SSEHandler"]
WH --> SEC["WebSecurity"]
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:24-30](file://src/SiliconLife.Default/Web/Controller.cs#L24-L30)
- [ViewBase.cs:35-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L35-L78)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

**Section sources**
- [DashboardController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L20-L30)
- [ViewModelBase.cs:22-23](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L22-L23)
- [ViewBase.cs:35-78](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L35-L78)

## Performance Considerations
- SSE Heartbeat: Periodic heartbeats keep connections alive; tune intervals to balance responsiveness and overhead.
- Router Matching: Route keys are "METHOD:/path"; keep route counts reasonable and avoid excessive regex.
- Rendering: H.Build serializes DOM; minimize nested structures and avoid frequent reflows.
- Assets: Static file detection avoids controller overhead for known extensions.
- Cookies and Headers: Prefer minimal cookie size and cache-control headers to reduce bandwidth.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- 404 Not Found: Occurs when Router cannot match a route; verify registration and path casing.
- 500 Internal Server Error: Thrown when exceptions occur during request handling; inspect logs for details.
- Initialization Gating: Uninitialized systems redirect to /init for static paths; ensure POST to /init to complete setup.
- Port Binding: HttpListener requires elevated privileges or address reservation; see startup error messages.

**Section sources**
- [Router.cs:255-273](file://src/SiliconLife.Default/Web/Router.cs#L255-L273)
- [WebHost.cs:55-60](file://src/SiliconLife.Default/Web/WebHost.cs#L55-L60)
- [Router.cs:161-178](file://src/SiliconLife.Default/Web/Router.cs#L161-L178)

## Conclusion
The web interface employs a clean MVC-style design with a dedicated Router, a lightweight WebHost, and a flexible skin system. Views leverage a fluent HTML builder and shared shell for consistent UX, while SSE enables real-time updates. Security is configurable via IP allow/deny lists. The modular structure supports easy extension for new controllers, views, and skins.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Responsive Design Considerations
- ViewBase includes media queries for sidebar behavior across breakpoints (desktop, tablet, mobile).
- Common CSS establishes grid layouts, form controls, and typography scales optimized for readability.

**Section sources**
- [ViewBase.cs:209-235](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L209-L235)
- [ViewBase.cs:238-450](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L238-L450)

### Accessibility Compliance
- Semantic HTML elements (header, nav, main, aside) improve screen reader support.
- Focusable elements (inputs, buttons) use accessible attributes; ensure keyboard navigation remains functional.
- Color contrast: Skin CSS variables should maintain sufficient contrast ratios for text and interactive elements.

[No sources needed since this section provides general guidance]

### Cross-Browser Compatibility
- Use standard HTML and CSS; avoid experimental features unsupported in older browsers.
- Validate event-stream behavior in target browsers; ensure CORS headers are accepted.

[No sources needed since this section provides general guidance]

### Practical Example References
- DashboardController demonstrates branching by path and returning JSON for metrics.
- DashboardView shows dynamic stats and chart rendering with inline JavaScript.

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)
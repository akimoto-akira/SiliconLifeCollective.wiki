# Web Interface Architecture

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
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
This document describes the web interface architecture for the Silicon Life Collective platform. It focuses on the MVC-like controller layer, the pluggable skin system, the HTML/CSS/JavaScript builder pattern, the Router-based routing, Server-Sent Events (SSE) for real-time updates, and the WebHost-managed HTTP server lifecycle. The architecture emphasizes separation of concerns, with presentation logic encapsulated in skins and builders, and business logic isolated in controllers and service locators.

## Project Structure
The web layer resides under src/SiliconLife.Default/Web and is organized into:
- Controllers: MVC-like handlers for routes
- Models: view models for controllers
- Skins: pluggable presentation themes implementing ISkin
- Views: view rendering logic (referenced by controllers)
- Builder classes: H (HTML), CssBuilder (CSS), JsBuilder (JavaScript)
- Routing and hosting: Router, WebHost, SSEHandler
- Security and utilities: WebSecurity (referenced by controllers)

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
WH["WebHost"]
SE["SSEHandler"]
Ctl["Controllers"]
Skin["ISkin + Skins"]
H["H (HTML Builder)"]
CSS["CssBuilder"]
JS["JsBuilder"]
end
WH --> R
R --> Ctl
Ctl --> Skin
Skin --> H
Skin --> CSS
Skin --> JS
WH --> SE
```

**Diagram sources**
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [WebHost.cs:32-68](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L68)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Core Components
- Controller base class: Provides HTTP context, request/response helpers, rendering utilities, and redirect/cookie helpers.
- Router: Registers routes and dispatches requests to controller factories, supports parameter extraction and static file detection.
- WebHost: Starts/stops an HttpListener, delegates requests to Router, and manages lifecycle.
- ISkin interface: Defines skin contract for HTML/CSS/JS rendering and UI component helpers.
- Skins: Four built-in skins (Admin, Chat, Creative, Dev) implementing ISkin and SkinManager registration.
- Builder pattern: H for HTML, CssBuilder for CSS, JsBuilder for JavaScript with fluent APIs.
- SSEHandler: Manages SSE connections, heartbeat, and broadcasting events to users/channels.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:22-275](file://src/SiliconLife.Default/Web/Router.cs#L22-L275)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)

## Architecture Overview
The system follows a layered design:
- Presentation layer: Controllers, Skins, and Builders
- Routing and transport: Router and WebHost
- Real-time updates: SSEHandler
- Business logic: Accessible via ServiceLocator within controllers

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant Skin as "ISkin"
participant SSE as "SSEHandler"
Client->>Host : HTTP Request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router->>Ctrl : Instantiate controller + SetContext
Ctrl->>Skin : RenderHtml/RenderError + GetStyles/GetScripts
Skin-->>Ctrl : H/CssBuilder/JsSyntax
Ctrl-->>Client : RenderHtml/RenderJson/Redirect
Note over Client,SSE : Real-time events
Client->>Router : SSE connect (/sse)
Router->>SSE : HandleSSE(userId, channelId)
SSE-->>Client : Server-Sent Events
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:33-81](file://src/SiliconLife.Default/Web/Controller.cs#L33-L81)
- [ISkin.cs:52-82](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L82)
- [SSEHandler.cs:139-150](file://src/SiliconLife.Default/Web/SSEHandler.cs#L139-L150)

## Detailed Component Analysis

### MVC-like Controller Architecture
- Base Controller: Exposes HTTP context, request/response helpers, JSON/HTML/text rendering, redirects, cookies, headers, AJAX detection, and client IP resolution.
- Controllers: Route-specific handlers that delegate to views and skins, and return rendered HTML or JSON. They resolve dependencies via ServiceLocator and SkinManager.
- Example: DashboardController handles dashboard pages and API metrics/statistics.

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, defaultValue)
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
- [Controller.cs:27-162](file://src/SiliconLife.Default/Web/Controller.cs#L27-L162)
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)

### Pluggable Skin System
- ISkin defines the skin contract: code/name, preview info, HTML wrapper, error rendering, styles, scripts, and UI component helpers (buttons, inputs, badges, cards, avatars, bubbles, switches, progress, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, inspiration cards), plus theme CSS variables.
- SkinManager: Registers skins by type, discovers skins via reflection, retrieves skins by code or default, lists available skins, and resolves skin names.
- Built-in skins: AdminSkin, ChatSkin, CreativeSkin, DevSkin implement ISkin and provide theme CSS variables and component rendering.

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
+H RenderButton(text, variant, size)
+H RenderInput(placeholder, size, value)
+H RenderTextarea(placeholder, rows)
+H RenderSelect(options, selected)
+H RenderCheckbox(label, isChecked)
+H RenderBadge(text, variant)
+H RenderTag(text)
+H RenderCard(title, content)
+H RenderAvatar(text, size)
+H RenderBubble(text, isMine)
+H RenderSwitch(isChecked)
+H RenderProgress(value, variant)
+H RenderTabs(tabs, activeIndex)
+H RenderListItem(title, subtitle, avatar, active)
+H RenderDivider()
+H RenderCode(code)
+H RenderStatCard(label, value, variant)
+H RenderBreadcrumb(items)
+H RenderTable(headers, rows)
+H RenderPagination(totalPages, currentPage)
+H RenderDropdown(triggerText, items)
+H RenderStatusIndicator(status)
+H RenderQuote(text)
+H RenderInspirationCard(icon, text)
+CssBuilder GetThemeCss()
}
class SkinManager {
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code)
+GetSkin()
+GetAvailableSkins()
+GetSkinName(code)
}
class AdminSkin
class ChatSkin
class CreativeSkin
class DevSkin
ISkin <|.. AdminSkin
ISkin <|.. ChatSkin
ISkin <|.. CreativeSkin
ISkin <|.. DevSkin
SkinManager --> ISkin : "manages"
```

**Diagram sources**
- [ISkin.cs:43-140](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L140)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-568](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L568)
- [ChatSkin.cs:16-360](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L360)
- [CreativeSkin.cs:16-562](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L562)
- [DevSkin.cs:16-482](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L482)

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:32-104](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L32-L104)
- [ChatSkin.cs:32-113](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L32-L113)
- [CreativeSkin.cs:32-104](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L32-L104)
- [DevSkin.cs:32-104](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L32-L104)

### HTML/CSS/JS Builder Pattern
- H: Fluent HTML builder supporting tag creation, attributes, text, children, and indentation-aware building. Includes helpers for void elements and raw HTML injection.
- CssBuilder: Fluent CSS builder with selectors, properties, media queries, keyframes, and CSS variables. Emits indented CSS strings.
- JsBuilder: Fluent JavaScript syntax builder with typed nodes (identifiers, strings, numbers, arrays, objects, calls, indexing, properties, operators, conditionals, blocks, functions, regex, etc.) and extension methods for chaining.

```mermaid
classDiagram
class H {
+string TagName
+Create(tagName, children)
+Create(tagName, text)
+Attr(name, value) H
+Id(id) H
+Class(className) H
+Text(text) H
+Add(child) H
+Build() string
}
class CssBuilder {
+Create() CssBuilder
+WithVariable(name, value) CssBuilder
+Selector(selector) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Media(condition) CssBuilder
+EndMedia() CssBuilder
+FontFace(fontFamily, source) CssBuilder
+Keyframes(name, configure) CssBuilder
+Build() string
}
class JsSyntax {
<<abstract>>
+Build() string
}
class JsBlock
class JsFuncDecl
class JsArrowFunc
class JsIf
class JsSwitch
JsSyntax <|-- JsBlock
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
JsSyntax <|-- JsIf
JsSyntax <|-- JsSwitch
```

**Diagram sources**
- [H.cs:8-281](file://src/SiliconLife.Default/Web/H.cs#L8-L281)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

**Section sources**
- [H.cs:28-281](file://src/SiliconLife.Default/Web/H.cs#L28-L281)
- [CssBuilder.cs:25-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L25-L170)
- [JsBuilder.cs:27-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L480)

### Router-based Routing System
- Registers routes for controllers with HTTP methods and base paths, including API endpoints.
- Matches incoming requests by method and path, extracts parameters from path segments, and instantiates the matching controller.
- Handles initialization gating: redirects unauthenticated static requests to /init and redirects /init to /chat after initialization.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialized flag"]
CheckInit --> |Not initialized & not POST & not /init*| RedirectInit["302 Location: /init"]
CheckInit --> |Already initialized & path is /| RedirectChat["302 Location: /chat"]
CheckInit --> |Otherwise| MatchRoute["MatchRoute(method, path)"]
MatchRoute --> Found{"Controller found?"}
Found --> |Yes| Instantiate["Instantiate controller<br/>SetContext + Handle()"]
Found --> |No| NotFound["404 Not Found"]
Instantiate --> End(["Response Sent"])
RedirectInit --> End
RedirectChat --> End
NotFound --> End
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Router.cs:207-253](file://src/SiliconLife.Default/Web/Router.cs#L207-L253)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Router.cs:111-121](file://src/SiliconLife.Default/Web/Router.cs#L111-L121)
- [Router.cs:161-186](file://src/SiliconLife.Default/Web/Router.cs#L161-L186)
- [Router.cs:188-199](file://src/SiliconLife.Default/Web/Router.cs#L188-L199)

### Server-Sent Events (SSE) Implementation
- SSEHandler manages client connections, periodic heartbeat, and broadcasting to users/channels/all.
- Router delegates SSE requests to SSEHandler and sets a shared handler instance.
- Clients receive events via text/event-stream with automatic cleanup on disconnect.

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Store as "Event Store"
Client->>Router : GET /sse?userId=...&channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>Client : 200 text/event-stream + " : connected"
loop Heartbeat
SSE->>Client : event : heartbeat data : {...}
end
SSE->>Store : Broadcast events
Store-->>SSE : Events
SSE->>Client : event : type data : {...}
Client-->>SSE : Connection closed
SSE->>SSE : RemoveClient(userId)
```

**Diagram sources**
- [Router.cs:139-150](file://src/SiliconLife.Default/Web/Router.cs#L139-L150)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)

**Section sources**
- [SSEHandler.cs:25-317](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L317)
- [Router.cs:123-126](file://src/SiliconLife.Default/Web/Router.cs#L123-L126)

### WebHost Lifecycle Management
- WebHost wraps HttpListener, starts/stops listeners, accepts contexts asynchronously, and delegates to Router.
- Provides builder pattern for configuration and ensures proper disposal.

```mermaid
stateDiagram-v2
[*] --> Stopped
Stopped --> Starting : StartAsync()
Starting --> Running : Listener started
Running --> Stopping : StopAsync()
Stopping --> Stopped : Listener closed
Running --> Stopped : Exception/Cancelled
```

**Diagram sources**
- [WebHost.cs:41-97](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L97)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)

**Section sources**
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

### Skin Discovery Mechanism via Reflection
- SkinManager.DiscoverSkins scans an assembly for types implementing ISkin, skipping abstract classes, and registers them by code.
- InitController demonstrates dynamic discovery of AI client factories via reflection to populate configuration UI.

```mermaid
flowchart TD
Start(["DiscoverSkins(assembly)"]) --> Scan["Scan types in assembly"]
Scan --> Filter{"Implements ISkin<br/>and is class<br/>and not abstract?"}
Filter --> |Yes| Register["RegisterSkin(type)"]
Filter --> |No| Next["Next type"]
Register --> Done(["Done"])
Next --> Scan
```

**Diagram sources**
- [ISkin.cs:106-115](file://src/SiliconLife.Default/Web/ISkin.cs#L106-L115)

**Section sources**
- [ISkin.cs:106-115](file://src/SiliconLife.Default/Web/ISkin.cs#L106-L115)
- [InitController.cs:219-262](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L219-L262)
- [InitController.cs:264-277](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L264-L277)

### Fluent DSL Approach to UI Construction
- Skins compose H elements with fluent methods for buttons, inputs, cards, tables, and more.
- CssBuilder composes theme CSS with variables and selectors.
- JsBuilder composes interactive scripts with typed syntax nodes and callbacks.

**Section sources**
- [AdminSkin.cs:106-325](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L106-L325)
- [ChatSkin.cs:115-340](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L115-L340)
- [CreativeSkin.cs:106-560](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L106-L560)
- [DevSkin.cs:106-480](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L106-L480)
- [CssBuilder.cs:27-126](file://src/SiliconLife.Default/Web/CssBuilder.cs#L27-L126)
- [JsBuilder.cs:427-480](file://src/SiliconLife.Default/Web/JsBuilder.cs#L427-L480)

### Separation Between Presentation Logic and Business Logic
- Presentation logic: Controllers orchestrate rendering via skins and builders; skins encapsulate HTML/CSS/JS composition and UI components.
- Business logic: Controllers access managers/services via ServiceLocator and return structured data (JSON) or rendered views.

**Section sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)
- [Controller.cs:33-81](file://src/SiliconLife.Default/Web/Controller.cs#L33-L81)

## Dependency Analysis
- Controllers depend on ServiceLocator for business services and SkinManager for presentation.
- Router depends on Controller factories registered at startup.
- WebHost depends on Router and HttpListener.
- SSEHandler is injected into Router and used by controllers indirectly via Router.
- Skins depend on H/CssBuilder/JsBuilder for composition.

```mermaid
graph LR
WH["WebHost"] --> R["Router"]
R --> C1["DashboardController"]
R --> C2["InitController"]
C1 --> SL["ServiceLocator"]
C2 --> SL
C1 --> SM["SkinManager"]
C2 --> SM
SM --> SK["ISkin + Skins"]
SK --> H["H"]
SK --> CSS["CssBuilder"]
SK --> JS["JsBuilder"]
R --> SSE["SSEHandler"]
```

**Diagram sources**
- [WebHost.cs:32-37](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L37)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [InitController.cs:26-32](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L26-L32)
- [ISkin.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

**Section sources**
- [Router.cs:24-27](file://src/SiliconLife.Default/Web/Router.cs#L24-L27)
- [SSEHandler.cs:25-31](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L31)

## Performance Considerations
- SSE heartbeats occur periodically; tune intervals based on traffic.
- Controllers should minimize blocking operations; offload heavy work to background tasks.
- Skin rendering is CPU-bound; keep HTML/CSS/JS generation efficient and avoid excessive nesting.
- Router path matching is linear over registered routes; keep route counts reasonable.

## Troubleshooting Guide
- Initialization gating: Requests before initialization are redirected to /init; ensure Router.NotifyInitialized is called after successful setup.
- 404 handling: Router falls back to 404 responses when no route matches; verify route registration.
- SSE connectivity: Verify CORS/cache headers and that Router shares an SSEHandler instance.
- Port binding: WebHost requires elevated privileges or port reservations; check logs for listener exceptions.

**Section sources**
- [Router.cs:161-186](file://src/SiliconLife.Default/Web/Router.cs#L161-L186)
- [Router.cs:196-205](file://src/SiliconLife.Default/Web/Router.cs#L196-L205)
- [SSEHandler.cs:70-75](file://src/SiliconLife.Default/Web/SSEHandler.cs#L70-L75)
- [SSEHandler.cs:139-150](file://src/SiliconLife.Default/Web/SSEHandler.cs#L139-L150)
- [WebHost.cs:55-60](file://src/SiliconLife.Default/Web/WebHost.cs#L55-L60)

## Conclusion
The web interface employs a clean separation of concerns: controllers handle routing and orchestration, skins encapsulate presentation logic, and builders provide a fluent DSL for HTML/CSS/JS. Router and WebHost manage transport and lifecycle, while SSE enables real-time updates. The skin system is extensible via reflection, and the builder pattern simplifies composition of complex UIs.
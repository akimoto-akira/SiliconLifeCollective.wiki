# Web UI & Interface

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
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
This document describes the Web UI and Interface system, focusing on the MVC architecture (controllers, views, routing), the skin system for theming, the component library, dashboard functionality, and real-time updates via Server-Sent Events (SSE). It also covers responsive design patterns, accessibility, cross-browser compatibility, and performance optimization strategies for large datasets and real-time visualization.

## Project Structure
The Web subsystem resides under src/SiliconLife.App/Web and includes:
- Routing and request handling
- MVC controllers and views
- A lightweight HTML/CSS/JS builder
- A component library for declarative UI construction
- A skin/theme system for customization
- Real-time event infrastructure via SSE

```mermaid
graph TB
subgraph "Web Layer"
R["Router"]
C["Controllers"]
V["Views"]
M["Models"]
Comp["Components"]
Skin["Skin System"]
SSE["SSEHandler"]
end
R --> C
C --> V
V --> Skin
V --> Comp
C --> SSE
```

**Diagram sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [DashboardController.cs:18-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L48)
- [DashboardView.cs:16-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L24)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)

**Section sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)

## Core Components
- Router: Registers routes and dispatches requests to controllers, supports dynamic path parameters and HTTP method matching. Integrates with SSE handler for real-time channels.
- Controller: Base class providing request/response helpers, JSON/HTML/text rendering, cookies, headers, and AJAX detection.
- H: Declarative HTML builder with escaping, element creation helpers, and nested composition. Supports embedding CSS and JS.
- ComponentBase and FormComponent: Base component abstraction with fluent setters for ID/class/style/attributes, plus a form component that composes children and renders to HTML.
- ISkin: Defines theme variables, layout rendering, error pages, custom styles, and scripts. SkinManager discovers and instantiates skins.
- SSEHandler: Manages SSE connections, heartbeats, and broadcasting events to users/channels.

**Section sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [H.cs:8-267](file://src/SiliconLife.App/Web/H.cs#L8-L267)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [ISkin.cs:54-174](file://src/SiliconLife.App/Web/ISkin.cs#L54-L174)
- [SSEHandler.cs:26-261](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L261)

## Architecture Overview
The system follows a compact MVC pattern:
- Router matches incoming HTTP requests to controller factories by method and path pattern.
- Controllers handle business logic, fetch data, and render either HTML via views or JSON for APIs.
- Views compose UI using H and optional components, and embed CSS/JS for interactivity.
- Skin system injects theme variables and layout wrappers around view content.
- SSEHandler enables server-to-client real-time updates for chat and metrics.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "View"
participant Skin as "Skin"
participant SSE as "SSEHandler"
Client->>Router : HTTP GET /dashboard
Router->>Ctrl : Instantiate DashboardController
Ctrl->>View : Render(DashboardViewModel)
View->>Skin : Wrap content with layout
Skin-->>Client : Complete HTML
Note over SSE,Ctrl : SSE channel binding occurs during request lifecycle
```

**Diagram sources**
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [DashboardController.cs:33-57](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L57)
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ISkin.cs:75-78](file://src/SiliconLife.App/Web/ISkin.cs#L75-L78)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### MVC Controllers
Controllers encapsulate request handling and response generation. They derive from a shared base that exposes:
- Rendering helpers for HTML, JSON, plain text, redirects
- Request body parsing (JSON), query string access, cookies
- Headers, status codes, AJAX detection, client IP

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
```

**Diagram sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)

### Routing and Dispatch
Routing supports:
- HTTP method + path registration
- Dynamic path segments captured as parameters
- Static file detection to bypass initialization gating
- Initialization redirect behavior (/init, /, and root path)
- SSE delegation to a shared handler

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not static| RedirectInit["302 to /init"]
CheckInit --> |Initialized & root| RedirectChat["302 to /chat"]
CheckInit --> |Proceed| MatchRoute["Match route by method+path"]
MatchRoute --> |Found| Instantiate["Instantiate controller"]
Instantiate --> Handle["controller.Handle()"]
MatchRoute --> |Not found| NotFound["404 response"]
Handle --> End(["Done"])
NotFound --> End
RedirectInit --> End
RedirectChat --> End
```

**Diagram sources**
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

**Section sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

### Views and Layout Composition
Views render page content and delegate layout wrapping to the active skin. The DashboardView demonstrates:
- Building a stats grid and a chart container
- Injecting CSS and JS for periodic updates and SVG bar chart rendering
- Using H helpers for semantic markup and embedding script/style

```mermaid
sequenceDiagram
participant Ctrl as "DashboardController"
participant View as "DashboardView"
participant Skin as "SkinManager"
participant Resp as "HttpListenerResponse"
Ctrl->>Skin : GetSkin()
Ctrl->>View : Render(viewModel)
View->>Skin : RenderLayout(content)
Skin-->>Resp : Complete HTML
```

**Diagram sources**
- [DashboardController.cs:50-57](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L50-L57)
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)
- [ISkin.cs:75-78](file://src/SiliconLife.App/Web/ISkin.cs#L75-L78)

**Section sources**
- [DashboardView.cs:16-114](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L114)
- [DashboardController.cs:33-57](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L57)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)

### Component Library
The component library provides a fluent API to build HTML elements and composite structures:
- ComponentBase: Base with ID, class, style, and arbitrary attributes; renders attributes safely.
- FormComponent: Composable form with action/method/onsubmit behavior and child components.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+string Style
+Dictionary~string,string~ Attributes
+SetId()
+SetClass()
+SetStyle()
+SetAttr()
+Render()*
}
class FormComponent {
-ComponentBase[] _children
-string _action
-string _method
-string _onsubmit
+Action()
+Method()
+Add()
+OnSubmit()
+Render()
}
ComponentBase <|-- FormComponent
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

### Skin System
The skin system defines:
- Theme variables via CSS variables
- Full-page layout rendering with header/sidebar/content areas
- Error page rendering
- Custom styles and scripts per skin
- Discovery and selection of skins by code/name

```mermaid
classDiagram
class ISkin {
<<interface>>
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+CssBuilder GetThemeVariables()
+H RenderLayout(H content)
+H RenderErrorPage(H message)
+CssBuilder GetCustomStyles()
+JsSyntax GetScripts()
}
class SkinManager {
-Dictionary~string,Type~ _skins
-Dictionary~string,string~ _skinNames
+RegisterSkin(Type)
+DiscoverSkins(Assembly)
+GetSkin(string) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(string) string
}
ISkin <|.. ChatSkin
ISkin <|.. LightSkin
ISkin <|.. AdminSkin
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

**Section sources**
- [ISkin.cs:54-174](file://src/SiliconLife.App/Web/ISkin.cs#L54-L174)

### Real-Time Updates with Server-Sent Events
SSEHandler manages long-lived connections:
- Establishes SSE streams with appropriate headers
- Sends periodic heartbeat events
- Routes events to users or channels
- Tracks client connections and disconnection cleanup

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Clients as "Client Pool"
Client->>Router : GET /sse?userId=...&channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>Clients : Add SSEClient
SSE-->>Client : " : connected" initial event
loop Heartbeat
SSE-->>Client : "event : heartbeat" data
end
SSE->>Clients : Remove closed/disconnected
```

**Diagram sources**
- [Router.cs:197-208](file://src/SiliconLife.App/Web/Router.cs#L197-L208)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

**Section sources**
- [SSEHandler.cs:26-261](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L261)
- [Router.cs:197-208](file://src/SiliconLife.App/Web/Router.cs#L197-L208)

### Dashboard Functionality and Real-Time Metrics
The dashboard controller:
- Renders the dashboard page via the view
- Exposes two APIs: stats and metrics
- Metrics feed a real-time SVG bar chart

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Ctrl as "DashboardController"
participant API as "API /api/dashboard/*"
participant View as "DashboardView"
participant Chart as "Chart JS"
Browser->>Ctrl : GET /dashboard
Ctrl->>View : Render(...)
View-->>Browser : HTML with embedded JS
Browser->>API : fetch("/api/dashboard/stats")
API-->>Browser : JSON stats
Browser->>API : fetch("/api/dashboard/metrics")
API-->>Browser : JSON metrics
Browser->>Chart : Draw chart from metrics
```

**Diagram sources**
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)

**Section sources**
- [DashboardController.cs:50-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L50-L92)
- [DashboardView.cs:18-114](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L114)

## Dependency Analysis
- Router depends on controller factories and delegates to SSE handler when needed.
- Controllers depend on service locator to access managers and skin manager.
- Views depend on models and skin manager to render layout.
- Components depend on H for HTML building and on CSS/JS builders for styling/scripting.
- SSEHandler maintains a pool of clients and broadcasts events.

```mermaid
graph LR
Router --> Controller
Controller --> View
View --> Skin
View --> ComponentBase
ComponentBase --> H
Controller --> SSEHandler
```

**Diagram sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [DashboardView.cs:16-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L24)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-267](file://src/SiliconLife.App/Web/H.cs#L8-L267)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)

**Section sources**
- [Router.cs:23-148](file://src/SiliconLife.App/Web/Router.cs#L23-L148)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [DashboardView.cs:16-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L24)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [H.cs:8-267](file://src/SiliconLife.App/Web/H.cs#L8-L267)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)

## Performance Considerations
- Efficient DOM updates: The dashboard uses SVG for chart rendering and updates only changed nodes, minimizing reflows.
- Periodic polling: Stats and metrics are fetched at intervals suitable for real-time feel without excessive load.
- SSE heartbeats: Keep-alive mechanism ensures timely cleanup of stale connections.
- Component composition: Fluent component setters reduce repeated attribute assignments and enable reuse.
- CSS variables via skins: Centralized theming reduces duplication and improves maintainability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- 404 Not Found: Verify route registration and path correctness.
- 500 Internal Server Error: Inspect controller exceptions and logging.
- Initialization gating: Requests before initialization are redirected to /init; ensure initialization completes.
- SSE connectivity: Confirm headers and keep-alive behavior; check heartbeat logs and client closure handling.
- Rendering anomalies: Validate HTML escaping and attribute composition via H and ComponentBase.

**Section sources**
- [Router.cs:316-334](file://src/SiliconLife.App/Web/Router.cs#L316-L334)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [H.cs:19-28](file://src/SiliconLife.App/Web/H.cs#L19-L28)

## Conclusion
The Web UI and Interface system implements a pragmatic MVC architecture with a strong emphasis on composability (H and components), theming (skins), and real-time capabilities (SSE). The dashboard demonstrates responsive design patterns, efficient rendering, and scalable metrics visualization. The modular structure supports extension with new controllers, views, and skins, and the underlying builders facilitate accessibility and cross-browser compatibility.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating Custom Views
- Derive from the view base and implement Render(model).
- Use H helpers to construct semantic HTML.
- Embed CSS via CssBuilder and JS via JsSyntax for interactivity.
- Delegate layout rendering to the active skin.

**Section sources**
- [DashboardView.cs:16-114](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L114)
- [ISkin.cs:75-98](file://src/SiliconLife.App/Web/ISkin.cs#L75-L98)

### Implementing Controller Logic
- Extend the base Controller and implement Handle().
- Use RenderHtml/RenderJson helpers for responses.
- Access request data via GetQueryValue, GetJsonBody, GetRequestBody.
- Redirect or set cookies/headers as needed.

**Section sources**
- [Controller.cs:35-151](file://src/SiliconLife.App/Web/Controller.cs#L35-L151)

### Extending the UI with New Components
- Inherit from ComponentBase to define reusable UI elements.
- Use fluent setters (SetId/SetClass/SetStyle/SetAttr) for configuration.
- Compose components and render to HTML strings for embedding in views.

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)

### Responsive Design Patterns and Accessibility
- Use CSS variables from skins for consistent theming across breakpoints.
- Prefer semantic HTML via H helpers to aid screen readers.
- Ensure sufficient color contrast and focus indicators in custom styles.
- Avoid inline styles where possible; favor class-based styling for maintainability.

[No sources needed since this section provides general guidance]

### Cross-Browser Compatibility
- Use standardized HTML elements and attributes via H.
- Avoid experimental APIs; rely on widely supported SSE and fetch.
- Test with modern browsers and ensure graceful degradation for older environments.

[No sources needed since this section provides general guidance]
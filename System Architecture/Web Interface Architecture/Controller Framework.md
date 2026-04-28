# Controller Framework

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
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
This document explains the Controller base class and the Model-View-Controller (MVC) implementation pattern used throughout the web interface. It covers the Controller base class that centralizes HTTP context management, request/response handling, and view model integration. It also documents how individual controllers inherit from this base class to implement specific business logic, the controller lifecycle from instantiation through request processing to response generation, parameter binding, integration with core services, error handling, validation, and coordination with the underlying service layer.

## Project Structure
The web framework is organized around a lightweight HTTP listener, a routing layer, and a set of controllers that encapsulate request handling logic. Views and view models provide presentation and data integration, while helpers like H and CssBuilder support HTML/CSS generation.

```mermaid
graph TB
subgraph "HTTP Layer"
Host["WebHost<br/>Start/Stop Listener"]
Router["Router<br/>Route Matching"]
end
subgraph "Controller Layer"
BaseCtrl["Controller<br/>Base Class"]
C_Dash["DashboardController"]
C_Chat["ChatController"]
C_Proj["ProjectController"]
C_Init["InitController"]
C_Help["HelpController"]
end
subgraph "Presentation Layer"
V_Base["ViewBase"]
V_Dash["DashboardView"]
VM_Base["ViewModelBase"]
VM_Dash["DashboardViewModel"]
H["H (HTML Builder)"]
CSS["CssBuilder"]
end
Host --> Router
Router --> BaseCtrl
BaseCtrl --> C_Dash
BaseCtrl --> C_Chat
BaseCtrl --> C_Proj
BaseCtrl --> C_Init
BaseCtrl --> C_Help
C_Dash --> V_Base
C_Chat --> V_Base
C_Proj --> V_Base
C_Init --> V_Base
C_Help --> V_Base
V_Base --> VM_Base
V_Dash --> VM_Dash
V_Base --> H
V_Base --> CSS
```

**Diagram sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)
- [ProjectController.cs:16-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L1370)
- [InitController.cs:23-1241](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L1241)
- [HelpController.cs:15-182](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L15-L182)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L26)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Core Components
- Controller base class: Provides HTTP context, request/response accessors, rendering helpers (HTML, JSON, text, redirect), parameter extraction, cookies, headers, status codes, AJAX detection, client IP retrieval, and JSON body deserialization.
- Router: Registers routes and controller factories, matches incoming requests to controllers, extracts path parameters, and invokes controllers with prepared contexts.
- WebHost: Manages the HTTP listener lifecycle, accepts connections, delegates to Router, and handles global error responses.
- Controllers: Inherit from Controller, resolve services via ServiceLocator, implement action methods, and orchestrate service layer calls and view rendering.
- Views and ViewModels: Encapsulate presentation logic and data, with ViewBase providing shared rendering infrastructure and H/CssBuilder for HTML/CSS generation.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)

## Architecture Overview
The MVC pattern is implemented as follows:
- Router resolves the appropriate controller based on HTTP method and path, including parameterized segments.
- Controller.SetContext injects HttpListenerContext and extracted parameters into the controller instance.
- Controller.Handle dispatches to specific actions based on path segments.
- Controllers coordinate with core services via ServiceLocator, build view models, and render views or JSON responses.
- ViewBase renders HTML using H and CssBuilder, integrating skin/theme and localization.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant Svc as "ServiceLayer"
participant View as "ViewBase"
Client->>Host : HTTP Request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
Router->>Ctrl : Instantiate controller
Router->>Ctrl : SetContext(context, params)
Ctrl->>Ctrl : Handle()
Ctrl->>Svc : Business logic calls
alt HTML response
Ctrl->>View : Render(model)
View-->>Ctrl : HTML string
Ctrl-->>Client : 200 HTML
else JSON response
Ctrl-->>Client : 200 JSON
end
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [ViewBase.cs:25-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L25-L80)

## Detailed Component Analysis

### Controller Base Class
The Controller base class centralizes HTTP context management and response rendering:
- Context management: Exposes Request and Response, and parameters dictionary injected by Router.
- Rendering helpers: RenderHtml, RenderJson, RenderText, Redirect, with configurable status codes and headers.
- Request utilities: GetQueryValue, GetRequestBody, GetJsonBody<T>, GetCookie/SetCookie, SetHeader, SetStatusCode, IsAjaxRequest, GetClientIp.
- Lifecycle hook: abstract Handle() implemented by derived controllers.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle() void*
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody() string
+GetJsonBody~T~() T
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

### Router and Controller Lifecycle
Router registers controller factories per route and HTTP method, then:
- Determines initialization state and redirects unauthenticated static requests to initialization.
- Matches route patterns, extracting path parameters.
- Instantiates the controller, sets context and parameters, and invokes Handle().
- Returns 404/500 on mismatch or exceptions.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check Initialization State"]
CheckInit --> |Not Initialized & Not Help| StaticCheck{"Static File?"}
StaticCheck --> |Yes| RedirectInit["302 to /init"]
StaticCheck --> |No| RouteMatch["Match Route Pattern"]
CheckInit --> |Initialized| RouteMatch
RouteMatch --> Found{"Controller Found?"}
Found --> |Yes| Instantiate["Instantiate Controller"]
Instantiate --> SetCtx["SetContext(context, params)"]
SetCtx --> Handle["Handle()"]
Handle --> Render["Render* or Redirect"]
Render --> End(["Response Sent"])
Found --> |No| NotFound["404 Not Found"]
NotFound --> End
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Router.cs:310-329](file://src/SiliconLife.Default/Web/Router.cs#L310-L329)

**Section sources**
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)

### DashboardController: MVC Example
DashboardController demonstrates:
- Route multiplexing in Handle() based on absolute path.
- Service integration via ServiceLocator for SiliconBeingManager, ChatSystem, SkinManager.
- HTML rendering with DashboardView and DashboardViewModel.
- JSON APIs for stats and metrics.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Dash as "DashboardController"
participant VM as "DashboardViewModel"
participant View as "DashboardView"
participant Svc as "SiliconBeingManager/ChatSystem"
Client->>Router : GET /dashboard
Router->>Dash : Handle()
Dash->>Svc : GetAllBeings(), Process metrics
Dash->>VM : Populate stats
Dash->>View : Render(VM)
View-->>Dash : HTML
Dash-->>Client : 200 HTML
Client->>Router : GET /api/dashboard/stats
Router->>Dash : Handle()
Dash->>Svc : Stats computation
Dash-->>Client : 200 JSON
```

**Diagram sources**
- [DashboardController.cs:32-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L92)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L26)
- [DashboardView.cs:18-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L57)

**Section sources**
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L26)
- [DashboardView.cs:16-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L115)

### ChatController: Parameter Binding and Streaming
ChatController showcases:
- Parameter extraction from query string and JSON body.
- SSE streaming via Router.HandleSSE and IIMProvider.
- File upload handling supporting both JSON-local-path and multipart/form-data.
- Validation and error handling with structured JSON responses.

```mermaid
flowchart TD
A["/api/chat/upload"] --> B{"Content-Type"}
B --> |multipart/form-data| C["UploadFileFromMultipart()"]
B --> |JSON| D["GetJsonBody<UploadFileRequest>()"]
C --> E["Parse multipart, save file, create message"]
D --> E
E --> F["Add to ChatSystem, push via SSE, trigger AI"]
F --> G["RenderJson(success)"]
```

**Diagram sources**
- [ChatController.cs:441-718](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L718)

**Section sources**
- [ChatController.cs:25-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L885)

### ProjectController: CRUD and Parameter Extraction
ProjectController demonstrates:
- Route segmentation for resource operations (list, create, archive, restore, destroy, detail, update, assign/remove, work notes, tasks).
- Parameter extraction from path segments and query string.
- JSON validation and error responses.
- Integration with IProjectManager and ProjectSpace domain.

**Section sources**
- [ProjectController.cs:16-1370](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L1370)

### InitController: Dynamic Configuration and Skin Selection
InitController handles first-time initialization:
- Renders dynamic forms with language, AI client type, data directory, and skin selection.
- Uses reflection to discover AI client factories and help topics.
- Saves configuration and notifies Router to mark initialization complete.

**Section sources**
- [InitController.cs:23-1241](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L1241)

### HelpController: Localization and Topic Rendering
HelpController supports:
- Query-based localization and skin overrides.
- Listing topics, rendering specific topics, and search API.
- Integration with HelpLocalization and HelpTopics.

**Section sources**
- [HelpController.cs:15-182](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L15-L182)

### ViewBase, ViewModelBase, and Presentation Helpers
- ViewBase: Shared rendering infrastructure, HTML/CSS composition, and page scaffolding using H and CssBuilder.
- ViewModelBase: Common properties for title, active menu, skin, localization, and metadata.
- H and CssBuilder: Fluent builders for HTML and CSS generation, enabling concise view templates.

```mermaid
classDiagram
class ViewBase {
+Render(object model) string*
#EscapeHtml(text) string
#RenderPage(...) string
#GetShellCss() CssBuilder
#GetCommonCss() CssBuilder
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
class H {
+Create(tag, children) H
+Attr(name, value) H
+Class(className) H
+Build() string
}
class CssBuilder {
+Selector(sel) CssBuilder
+Property(name, value) CssBuilder
+EndSelector() CssBuilder
+Build() string
}
ViewBase --> ViewModelBase : "renders"
ViewBase --> H : "uses"
ViewBase --> CssBuilder : "uses"
```

**Diagram sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)

**Section sources**
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)

## Dependency Analysis
- Controller depends on HttpListenerContext for request/response and on ServiceLocator for core services.
- Router depends on controller factories and maintains route-to-controller mappings.
- Views depend on ViewBase, H, CssBuilder, and ViewModelBase.
- Controllers depend on core services (e.g., SiliconBeingManager, ChatSystem, IProjectManager) resolved via ServiceLocator.

```mermaid
graph LR
Router["Router"] --> Controller["Controller"]
Controller --> Service["ServiceLocator"]
Controller --> ViewBase["ViewBase"]
ViewBase --> H["H"]
ViewBase --> CssBuilder["CssBuilder"]
Controller --> ViewModelBase["ViewModelBase"]
```

**Diagram sources**
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-457](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L457)
- [H.cs:8-282](file://src/SiliconLife.Default/Web/H.cs#L8-L282)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)

**Section sources**
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Performance Considerations
- Minimize allocations in hot paths: reuse buffers and avoid repeated JSON serialization where possible.
- Prefer streaming responses for large datasets (already demonstrated via SSE in ChatController).
- Keep view rendering logic simple; defer heavy computations to service layer.
- Use caching headers judiciously; controllers set Cache-Control for HTML responses.

## Troubleshooting Guide
- 404 Not Found: Occurs when Router cannot match a route. Verify route registration and path correctness.
- 500 Internal Server Error: Global error handling in WebHost and Router returns generic messages; inspect logs for stack traces.
- Initialization redirection: Non-initialized state redirects static requests to /init; ensure InitController saves configuration and calls Router.NotifyInitialized.
- JSON parsing failures: GetJsonBody<T> returns null on parse errors; controllers should validate inputs and return structured error responses.

**Section sources**
- [Router.cs:310-329](file://src/SiliconLife.Default/Web/Router.cs#L310-L329)
- [WebHost.cs:131-146](file://src/SiliconLife.Default/Web/WebHost.cs#L131-L146)
- [Controller.cs:94-109](file://src/SiliconLife.Default/Web/Controller.cs#L94-L109)

## Conclusion
The Controller framework provides a clean separation of concerns: Router handles routing and context injection, Controller encapsulates request processing and response generation, and Views/ViewModels manage presentation. This pattern scales across diverse features—from dashboards and chats to projects and help documentation—while maintaining consistent error handling, parameter binding, and service integration.
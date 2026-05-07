# MVC Architecture

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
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
This document explains the Model-View-Controller (MVC) architecture implemented in the Web subsystem. It covers the Controller base class and derived controllers, the routing mechanism with URL pattern matching and parameter extraction, the View system built around a ViewBase class and HTML/CSS/JS builders, and the view-model binding pattern. It also documents the request lifecycle, response generation, dependency injection via a service locator, error handling, and performance optimization techniques.

## Project Structure
The Web MVC stack resides under src/SiliconLife.App/Web and is composed of:
- Controllers: request handlers that orchestrate domain services and produce responses
- Views: renderable components that build HTML using a fluent builder
- Models: view models extending a shared base for common UI metadata
- Routing: URL-to-controller mapping with parameter extraction
- Hosting: HTTP listener wrapper for request acceptance and dispatch
- Skins: theme abstraction for CSS/JS/page layout composition

```mermaid
graph TB
subgraph "Web Host"
WH["WebHost<br/>HTTP Listener"]
end
subgraph "Routing"
RT["Router<br/>URL → Controller Factory"]
end
subgraph "Controllers"
CBase["Controller<br/>base"]
DC["DashboardController"]
end
subgraph "Views"
VB["ViewBase<br/>HTML builder"]
DV["DashboardView"]
SK["ISkin / AdminSkin"]
end
subgraph "Models"
VMB["ViewModelBase"]
DVM["DashboardViewModel"]
end
subgraph "Builders"
H["H (HTML)"]
CSS["CssBuilder"]
JS["JsBuilder"]
end
WH --> RT
RT --> DC
DC --> DV
DV --> VB
DV --> SK
DV --> H
DV --> CSS
DV --> JS
DC --> VMB
VMB --> DVM
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [DashboardView.cs:16-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L24)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [AdminSkin.cs:18-56](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L56)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L25)

**Section sources**
- [Router.cs:32-148](file://src/SiliconLife.App/Web/Router.cs#L32-L148)
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)

## Core Components
- Controller base: encapsulates HttpListenerContext, exposes helpers for rendering HTML, JSON, text, redirects, cookies, headers, status codes, AJAX detection, client IP, and request body parsing.
- Router: registers controllers per HTTP verb and path pattern, matches incoming requests, extracts path parameters, and invokes controllers.
- ViewBase: provides a RenderPage method composing a shell layout with theme variables, custom styles, and optional inline scripts/styles; exposes CSS/JS builders for consistent styling and scripting.
- ViewModelBase: standardizes view metadata such as title, active menu, skin, localization, and lists of styles/scripts/meta.
- Builders: H for declarative HTML construction, CssBuilder for CSS DSL, JsBuilder for strongly-typed JavaScript generation.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [Router.cs:23-195](file://src/SiliconLife.App/Web/Router.cs#L23-L195)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

## Architecture Overview
The request lifecycle:
1. WebHost accepts an HttpListenerContext and delegates to Router.HandleRequest.
2. Router resolves the controller factory by matching HTTP method and path pattern, extracting parameters.
3. Router instantiates the controller, injects context and parameters, and calls Handle.
4. Controller builds a view model, selects a view, renders HTML/JSON/text, and writes the response.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "ViewBase/DashboardView"
participant Resp as "HttpListenerResponse"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
Router-->>Ctrl : "controllerFactory()"
Ctrl->>Ctrl : "SetContext(context, parameters)"
Ctrl->>Ctrl : "Handle()"
alt "HTML view"
Ctrl->>View : "Render(viewModel)"
View-->>Ctrl : "HTML string"
Ctrl->>Resp : "RenderHtml(html)"
else "JSON API"
Ctrl->>Resp : "RenderJson(data)"
end
Resp-->>Client : "HTTP Response"
```

**Diagram sources**
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-287](file://src/SiliconLife.App/Web/Router.cs#L268-L287)
- [Controller.cs:27-33](file://src/SiliconLife.App/Web/Controller.cs#L27-L33)
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)
- [DashboardView.cs:18-24](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L24)

## Detailed Component Analysis

### Controller Pattern and Lifecycle
- Base Controller provides:
  - Access to HttpListenerContext, Request, Response, and extracted parameters
  - Rendering helpers: RenderHtml, RenderJson, RenderText, Redirect
  - Request utilities: GetQueryValue, GetRequestBody, GetJsonBody<T>, IsAjaxRequest, GetClientIp
  - Cookie/header/status helpers: SetCookie, GetCookie, SetHeader, SetStatusCode
- Derived controllers implement Handle and dispatch to action methods based on path segments.
- Example: DashboardController constructs a view model, selects a skin, renders the view, and returns HTML for browser routes; for API routes it returns JSON statistics and metrics.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle()*
+RenderHtml(html, statusCode)
+RenderJson(obj, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetRequestBody()
+GetJsonBody~T~()
+SetCookie(name, value, expires)
+GetCookie(name)
+SetHeader(name, value)
+SetStatusCode(code)
+IsAjaxRequest() bool
+GetClientIp() string
}
class DashboardController {
-SiliconBeingManager _beingManager
-ChatSystem _chatSystem
-SkinManager _skinManager
+Handle()
-Index()
-GetStats()
-GetMetrics()
}
Controller <|-- DashboardController
```

**Diagram sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:18-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L93)

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)

### Routing Mechanism: URL Patterns and Parameter Extraction
- Router.RegisterControllers binds controller factories to HTTP method + path patterns, including GET/POST variants and path parameters delimited by braces.
- Router.HandleRequest:
  - Enforces initialization gating for non-help routes
  - Matches route by iterating registered keys and pattern-matching path parts
  - Extracts named parameters from path segments
  - Instantiates controller, sets context and parameters, and calls Handle
- Pattern matching:
  - Ignores case for literal segments
  - Captures brace-delimited tokens into parameters dictionary
  - Supports static file detection to bypass initialization checks

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check Initialization Gate"]
CheckInit --> |Not initialized & not help| RedirectInit["302 to /init"]
CheckInit --> |Initialized & /| RedirectChat["302 to /chat"]
CheckInit --> |OK| MatchRoute["MatchRoute(method, path)"]
MatchRoute --> Found{"Controller found?"}
Found --> |No| NotFound["404 Not Found"]
Found --> |Yes| Instantiate["Instantiate Controller"]
Instantiate --> SetCtx["SetContext(context, params)"]
SetCtx --> Handle["controller.Handle()"]
Handle --> End(["Response Sent"])
RedirectInit --> End
RedirectChat --> End
NotFound --> End
```

**Diagram sources**
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

**Section sources**
- [Router.cs:32-148](file://src/SiliconLife.App/Web/Router.cs#L32-L148)
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

### View System: ViewBase, Template Rendering, and Data Binding
- ViewBase:
  - RenderPage composes a shell with theme variables, base/custom shell/common CSS, optional inline styles/scripts, and localized header/sidebar
  - Exposes GetShellCss and GetCommonCss for consistent layout and component styles
- DashboardView:
  - Implements Render(model) to build page content and calls RenderPage with skin, title, active menu, localization, and body content
  - Provides GetStyles and GetScripts to inject inline CSS/JS for dynamic stats and chart rendering
- Data binding:
  - ViewModelBase holds Title, ActiveMenu, Skin, Localization, plus collections for styles/scripts/meta
  - DashboardViewModel extends ViewModelBase with typed properties for dashboard data

```mermaid
classDiagram
class ViewBase {
+Render(object model)* string
-RenderPage(skin, title, activeMenu, loc, body, inlineScripts?, inlineStyles?, helpTopicId?) string
-GetShellCss() CssBuilder
-GetCommonCss() CssBuilder
}
class DashboardView {
+Render(object model) string
-RenderBody(vm) H
-GetStyles() CssBuilder
-GetScripts() JsSyntax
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
class DashboardViewModel {
+int TotalBeings
+int ActiveBeings
+TimeSpan Uptime
+int TotalTasks
+int RunningTasks
+double CpuUsage
+double MemoryUsage
}
ViewBase <|-- DashboardView
ViewModelBase <|-- DashboardViewModel
DashboardView --> ViewModelBase : "binds"
```

**Diagram sources**
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [DashboardView.cs:16-115](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L115)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L25)

**Section sources**
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [DashboardView.cs:18-115](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L18-L115)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L30)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L25)

### Builder Utilities: H, CssBuilder, JsBuilder
- H: Fluent HTML builder with tag creation, attributes, classes, text, and script/style embedding; escapes text safely; supports nested elements and pre-rendered HTML.
- CssBuilder: DSL for CSS with selectors, properties, media queries, keyframes, and variable definitions.
- JsBuilder: Strongly-typed JavaScript AST with expressions, statements, functions, conditionals, loops, and arrow functions; generates compact, readable JS.

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

### Skins and Themes
- ISkin defines theme variables, layout rendering, error page rendering, custom styles, and scripts.
- SkinManager discovers and registers skins, resolves the active skin from configuration.
- AdminSkin demonstrates a concrete theme with CSS variables, component styles, and minimal JS.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-175](file://src/SiliconLife.App/Web/ISkin.cs#L103-L175)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

### Controller Dependency Injection and Service Locator
- Controllers resolve dependencies via ServiceLocator.Instance, accessing managers/services such as SiliconBeingManager, ChatSystem, and SkinManager.
- This pattern centralizes service resolution and enables decoupled controller construction.

**Section sources**
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

### Examples: Creating Custom Controllers, Actions, and View Models
- Custom controller:
  - Derive from Controller
  - Override Handle to branch on path segments
  - Use RenderHtml for pages, RenderJson for APIs
  - Access Request/Response via protected members
- Action methods:
  - Private methods like Index, GetStats, GetMetrics demonstrate branching by path
- View model:
  - Extend ViewModelBase and populate fields for binding in views
  - Pass to view.Render(model) and render via RenderPage

**Section sources**
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L25)

## Dependency Analysis
- Coupling:
  - Controllers depend on ServiceLocator and domain services
  - Views depend on ViewBase, H, CssBuilder, JsBuilder, and ISkin
  - Router depends on controller factories and HttpListener
- Cohesion:
  - Controllers encapsulate request handling logic
  - Views encapsulate presentation logic
  - Router encapsulates routing and parameter extraction
- External dependencies:
  - HttpListener for hosting
  - System.Text.Json for JSON serialization
  - Logging infrastructure for diagnostics

```mermaid
graph LR
Router --> Controller
Controller --> ServiceLocator
Controller --> ViewBase
ViewBase --> H
ViewBase --> CssBuilder
ViewBase --> JsBuilder
ViewBase --> ISkin
WebHost --> Router
```

**Diagram sources**
- [Router.cs:253-255](file://src/SiliconLife.App/Web/Router.cs#L253-L255)
- [Controller.cs:22-25](file://src/SiliconLife.App/Web/Controller.cs#L22-L25)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:18-127](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)

**Section sources**
- [Router.cs:253-255](file://src/SiliconLife.App/Web/Router.cs#L253-L255)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)

## Performance Considerations
- Minimize allocations:
  - Reuse StringBuilder instances in ViewBase and builders where possible
  - Avoid repeated JSON serialization; cache or reuse serialized buffers
- Efficient routing:
  - Keep route patterns concise and ordered to reduce match iterations
  - Prefer static file detection early to bypass unnecessary work
- Rendering:
  - Inline minimal CSS/JS in views; defer heavy computations to background tasks
  - Use streaming where appropriate for large responses
- Hosting:
  - Ensure proper cancellation and resource disposal in WebHost
  - Consider connection pooling and keep-alive settings at the host level

## Troubleshooting Guide
- 404 Not Found:
  - Occurs when no route matches; verify Router.RegisterControllers entries and HTTP method
- 500 Internal Server Error:
  - Thrown when exceptions occur during request handling; inspect logs and ensure proper error handling in WebHost
- Initialization gating:
  - Requests to non-help paths before initialization redirect to /init; ensure initialization completes
- Parameter extraction:
  - Named parameters must match braces in registered patterns; verify path segment order and casing
- Rendering:
  - For HTML, ensure RenderHtml is called with correct content length and charset
  - For JSON, confirm camelCase serialization and proper content-type

**Section sources**
- [Router.cs:316-334](file://src/SiliconLife.App/Web/Router.cs#L316-L334)
- [WebHost.cs:128-143](file://src/SiliconLife.App/Web/WebHost.cs#L128-L143)
- [Router.cs:222-247](file://src/SiliconLife.App/Web/Router.cs#L222-L247)
- [Controller.cs:35-63](file://src/SiliconLife.App/Web/Controller.cs#L35-L63)

## Conclusion
The Web MVC implementation provides a clean separation of concerns: controllers handle request orchestration, routers manage URL-to-action mapping with parameter extraction, and views focus on presentation using fluent builders. The system leverages a service locator for dependency resolution, supports theming via skins, and offers robust rendering helpers for HTML, JSON, and text responses. Following the patterns documented here enables scalable development of both UI pages and API endpoints.
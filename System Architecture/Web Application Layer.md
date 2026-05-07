# Web Application Layer

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [JsBuilder.cs](file://src/SiliconLife.App/Web/JsBuilder.cs)
- [CssBuilder.cs](file://src/SiliconLife.App/Web/CssBuilder.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [AComponent.cs](file://src/SiliconLife.App/Web/Component/AComponent.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
- [ViewBase.cs](file://src/SiliconLife.App/Web/Views/ViewBase.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [DashboardView.cs](file://src/SiliconLife.App/Web/Views/DashboardView.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)
- [AdminSkin.cs](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs)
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
This document describes the Web Application Layer architecture, focusing on the Router-based navigation system, Controller pattern, dynamic client-side asset generation via JsBuilder and CssBuilder, component-based UI architecture, view models and data binding, real-time communication via Server-Sent Events (SSE), and the skin system for theme management. It also provides practical examples for building custom views, controllers, and interactive components.

## Project Structure
The Web Application Layer resides under src/SiliconLife.App/Web and is organized by concerns:
- Routing and request handling: Router
- Controllers and actions: Controller base and domain-specific controllers
- UI composition: H (HTML builder), ViewBase, and ViewModelBase
- Theming and skins: ISkin and SkinManager
- Real-time events: SSEHandler
- Client-side asset builders: JsBuilder and CssBuilder
- Component system: ComponentBase and reusable components
- Domain views and controllers: Views and Controllers folders

```mermaid
graph TB
subgraph "Routing"
R["Router.cs"]
end
subgraph "Controllers"
CBase["Controller.cs"]
DC["DashboardController.cs"]
CC["ChatController.cs"]
end
subgraph "Views"
VB["ViewBase.cs"]
DV["DashboardView.cs"]
VM["ViewModelBase.cs"]
DVM["DashboardViewModel.cs"]
end
subgraph "UI Builders"
H["H.cs"]
JB["JsBuilder.cs"]
CB["CssBuilder.cs"]
end
subgraph "Components"
CompBase["ComponentBase.cs"]
AComp["AComponent.cs"]
Beh["Behavior.cs"]
end
subgraph "Theming"
IS["ISkin.cs"]
AS["AdminSkin.cs"]
end
subgraph "Realtime"
SSE["SSEHandler.cs"]
end
R --> CBase
CBase --> VB
VB --> H
VB --> CB
VB --> DVM
DV --> VB
DV --> DVM
DV --> H
DV --> CB
DV --> JB
DC --> R
CC --> R
IS --> AS
SSE --> R
CompBase --> H
AComp --> CompBase
Beh --> JB
```

**Diagram sources**
- [Router.cs:1-336](file://src/SiliconLife.App/Web/Router.cs#L1-L336)
- [Controller.cs:1-162](file://src/SiliconLife.App/Web/Controller.cs#L1-L162)
- [ViewBase.cs:1-541](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L1-L541)
- [DashboardView.cs:1-115](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L1-L115)
- [ViewModelBase.cs:1-31](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L1-L31)
- [DashboardViewModel.cs:1-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L1-L26)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [JsBuilder.cs:1-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L1-L528)
- [CssBuilder.cs:1-170](file://src/SiliconLife.App/Web/CssBuilder.cs#L1-L170)
- [ComponentBase.cs:1-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L1-L138)
- [AComponent.cs:1-114](file://src/SiliconLife.App/Web/Component/AComponent.cs#L1-L114)
- [Behavior.cs:1-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L1-L127)
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [AdminSkin.cs:1-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L1-L359)
- [SSEHandler.cs:1-327](file://src/SiliconLife.App/Web/SSEHandler.cs#L1-L327)

**Section sources**
- [Router.cs:1-336](file://src/SiliconLife.App/Web/Router.cs#L1-L336)
- [Controller.cs:1-162](file://src/SiliconLife.App/Web/Controller.cs#L1-L162)
- [ViewBase.cs:1-541](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L1-L541)
- [H.cs:1-283](file://src/SiliconLife.App/Web/H.cs#L1-L283)
- [ISkin.cs:1-175](file://src/SiliconLife.App/Web/ISkin.cs#L1-L175)
- [SSEHandler.cs:1-327](file://src/SiliconLife.App/Web/SSEHandler.cs#L1-L327)

## Core Components
- Router: Central request router that registers routes, matches URLs to controller factories, and dispatches requests. It supports static file detection, initialization gating, and SSE delegation.
- Controller: Abstract base for all controllers, providing request/response helpers, rendering utilities, JSON serialization, cookies, headers, and AJAX detection.
- ViewBase: Base class for page rendering, composing layout, CSS, and scripts via H, CssBuilder, and ISkin.
- ViewModelBase: Base class for view models carrying metadata, localization, and skin references.
- H: Declarative HTML builder supporting attributes, nesting, and embedding JsSyntax and CssBuilder.
- JsBuilder: Fluent DSL for generating JavaScript code safely and consistently.
- CssBuilder: Fluent DSL for generating CSS with selectors, media queries, keyframes, and variables.
- ComponentBase and components: Reusable UI elements with fluent APIs for attributes, classes, and styles.
- Behavior: Declarative client-side behavior composition using JsSyntax.
- ISkin and SkinManager: Theme abstraction and discovery for visual customization.
- SSEHandler: Real-time event streaming to clients with heartbeat and targeted delivery.

**Section sources**
- [Router.cs:23-336](file://src/SiliconLife.App/Web/Router.cs#L23-L336)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [ViewBase.cs:21-541](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L541)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L31)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)
- [CssBuilder.cs:18-170](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L170)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [SSEHandler.cs:26-327](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L327)

## Architecture Overview
The Web Application Layer follows a layered architecture:
- Router receives HTTP requests and resolves a controller factory and parameters.
- Controllers handle domain logic, fetch data, and render either HTML or JSON.
- Views compose page layouts using H, CssBuilder, and JsBuilder, driven by ViewModelBase-derived models.
- Themes are applied via ISkin implementations managed by SkinManager.
- Real-time updates are delivered via SSEHandler to connected clients.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Ctrl as "Controller"
participant View as "ViewBase"
participant Skin as "ISkin"
participant SSE as "SSEHandler"
Client->>Router : HTTP GET /chat
Router->>Ctrl : Instantiate controller
Ctrl->>View : Render(model)
View->>Skin : GetThemeVariables(), GetCustomStyles()
View-->>Client : HTML with embedded CSS/JS
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSE(...)
SSE-->>Client : Server-Sent Events (SSE)
```

**Diagram sources**
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [ISkin.cs:70-97](file://src/SiliconLife.App/Web/ISkin.cs#L70-L97)

## Detailed Component Analysis

### Router-based Navigation and State Management
- Route registration: The Router registers controllers for both UI and API endpoints, including dynamic segments and HTTP method constraints.
- Route matching: A pattern-matching engine compares request paths to registered patterns, extracting parameters.
- Initialization gating: Routes enforce that initialization occurs before general UI access, redirecting to initialization when needed.
- SSE delegation: The Router delegates SSE requests to a shared SSEHandler instance.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialized?<br/>Help allowed pre-init"]
CheckInit --> |Not initialized & not help| RedirectInit["302 to /init"]
CheckInit --> |Initialized & root| RedirectChat["302 to /chat"]
CheckInit --> |Proceed| Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Dispatch["Instantiate controller<br/>SetContext + Handle()"]
Found --> |No| NotFound["404 Not Found"]
Dispatch --> Done(["Response Sent"])
NotFound --> Done
RedirectInit --> Done
RedirectChat --> Done
```

**Diagram sources**
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

**Section sources**
- [Router.cs:32-148](file://src/SiliconLife.App/Web/Router.cs#L32-L148)
- [Router.cs:197-208](file://src/SiliconLife.App/Web/Router.cs#L197-L208)
- [Router.cs:210-266](file://src/SiliconLife.App/Web/Router.cs#L210-L266)
- [Router.cs:268-314](file://src/SiliconLife.App/Web/Router.cs#L268-L314)

### Controller Pattern Implementation
- Base Controller: Provides rendering helpers (HTML, JSON, text), request parsing (query/body), cookies, headers, status codes, and AJAX detection.
- Domain Controllers: Specialized controllers implement domain-specific routes and actions. Examples:
  - DashboardController: Renders dashboard view and exposes stats/metrics endpoints.
  - ChatController: Renders chat view, handles SSE, and provides conversations/messages/history endpoints.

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
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [DashboardController.cs:33-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L94)
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)

### JsBuilder and CssBuilder Systems
- JsBuilder: A fluent DSL for constructing JavaScript code safely. It defines syntax nodes (identifiers, strings, numbers, arrays, objects, calls, expressions, control flow) and composes them into blocks and functions.
- CssBuilder: A fluent DSL for generating CSS with selectors, properties, media queries, keyframes, and CSS variables. It supports indentation and structured generation.

```mermaid
classDiagram
class JsSyntax {
+Build() string
+Prop(property) JsPropAccess
+Call(method, args) JsCall
+Index(index) JsIndex
+Op(op, right) JsBinOp
+Not() JsUnaryOp
}
class JsIdent
class JsString
class JsNumber
class JsArrayLiteral
class JsObj
class JsCall
class JsFuncDecl
class JsArrowFunc
class JsIf
class JsSwitch
class JsBlock
class JsConst
class JsLet
class JsAssign
class JsReturn
class JsExprStmt
class JsRegex
class JsFor
class JsWhile
JsSyntax <|-- JsIdent
JsSyntax <|-- JsString
JsSyntax <|-- JsNumber
JsSyntax <|-- JsArrayLiteral
JsSyntax <|-- JsObj
JsSyntax <|-- JsCall
JsSyntax <|-- JsFuncDecl
JsSyntax <|-- JsArrowFunc
JsSyntax <|-- JsIf
JsSyntax <|-- JsSwitch
JsSyntax <|-- JsBlock
JsSyntax <|-- JsConst
JsSyntax <|-- JsLet
JsSyntax <|-- JsAssign
JsSyntax <|-- JsReturn
JsSyntax <|-- JsExprStmt
JsSyntax <|-- JsRegex
JsSyntax <|-- JsFor
JsSyntax <|-- JsWhile
```

**Diagram sources**
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

**Section sources**
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)
- [CssBuilder.cs:18-170](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L170)

### Component-based UI Architecture
- ComponentBase: Provides fluent setters for ID, class, style, and custom attributes, and a Render contract for HTML output.
- AComponent: Example anchor component demonstrating how to build reusable UI elements with H.
- Behavior: Composable client-side behavior using JsSyntax to define validation, actions, and callbacks.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+string Style
+Dictionary~string,string~ Attributes
+SetId(id) T
+SetClass(className) T
+SetStyle(style) T
+SetAttr(name, value) T
+Render() string
}
class AComponent {
-string _text
-string _href
+Text(text) AComponent
+Href(href) AComponent
+Render() string
}
class Behavior {
-JsSyntax[] _steps
-JsSyntax _validation
-JsSyntax _action
-JsSyntax _onSuccess
-JsSyntax _onError
+Call(js) Behavior
+Validate(validation) Behavior
+Then(action) Behavior
+OnSuccess(success) Behavior
+OnError(error) Behavior
+Step(js) Behavior
+Build() string
}
ComponentBase <|-- AComponent
```

**Diagram sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [AComponent.cs:19-114](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L114)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)

**Section sources**
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [AComponent.cs:19-114](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L114)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)

### View Model Pattern and Data Binding
- ViewModelBase: Provides standardized fields for page metadata, localization, skin, and lists of styles/scripts/meta.
- DashboardViewModel: Extends ViewModelBase with dashboard-specific metrics.
- ViewBase: Renders a complete page by combining theme variables, custom styles, shell/common CSS, and optional inline styles/scripts.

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
class DashboardViewModel {
+int TotalBeings
+int ActiveBeings
+TimeSpan Uptime
+int TotalTasks
+int RunningTasks
+double CpuUsage
+double MemoryUsage
}
class ViewBase {
+Render(object model) string
-RenderPage(skin, title, activeMenu, localization, body, inlineScripts, inlineStyles, helpTopicId) string
}
ViewModelBase <|-- DashboardViewModel
ViewBase ..> ViewModelBase : "renders with"
```

**Diagram sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L26)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)

**Section sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs#L20-L31)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L26)
- [ViewBase.cs:21-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L21-L70)

### Skin System and Theme Management
- ISkin: Defines theme variables, layout rendering, error page rendering, custom styles, and scripts.
- SkinManager: Discovers and instantiates skins by code, integrates with configuration.
- AdminSkin: Example implementation demonstrating CSS variables, theme CSS, and minimal scripts.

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
class AdminSkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+CssBuilder GetThemeVariables()
+H RenderLayout(H content)
+H RenderErrorPage(H message)
+CssBuilder GetCustomStyles()
+JsSyntax GetScripts()
}
ISkin <|.. AdminSkin
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

**Section sources**
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [AdminSkin.cs:18-359](file://src/SiliconLife.App/Web/Skins/AdminSkin.cs#L18-L359)

### Real-time Communication Protocols
- SSEHandler: Manages SSE connections, heartbeats, and broadcasting to users/channels. Exposes SendToUserAsync, SendToChannelAsync, and SendToAllAsync.
- Router delegation: Routes SSE requests to SSEHandler via Router.HandleSSE.
- ChatController integration: ChatController delegates SSE handling to Router and provides SSE endpoint.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Ctrl as "ChatController"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : Connected (SSE)
SSE-->>Client : heartbeat events periodically
note over SSE,Client : Real-time updates pushed to client
```

**Diagram sources**
- [Router.cs:197-208](file://src/SiliconLife.App/Web/Router.cs#L197-L208)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

**Section sources**
- [SSEHandler.cs:26-327](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L327)
- [Router.cs:197-208](file://src/SiliconLife.App/Web/Router.cs#L197-L208)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

### Building Custom Views, Controllers, and Interactive Components
- Custom View:
  - Extend ViewBase and implement Render(object model) to produce H content.
  - Use RenderPage to integrate theme variables, custom styles, and inline scripts.
  - Reference ViewModelBase-derived models for strongly-typed data binding.
- Custom Controller:
  - Derive from Controller and implement Handle() to branch on path/method.
  - Use RenderHtml, RenderJson, and helpers for responses.
  - Access services via ServiceLocator.Instance and domain managers.
- Interactive Component:
  - Extend ComponentBase and use H to render DOM elements.
  - Compose Behavior with JsSyntax to define client-side interactions.

Examples (paths only):
- [DashboardView.cs:16-115](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L115)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L26)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)

**Section sources**
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [DashboardView.cs:16-115](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L16-L115)
- [DashboardViewModel.cs:16-26](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs#L16-L26)
- [DashboardController.cs:33-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L94)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)

## Dependency Analysis
- Router depends on Controller factories and SSEHandler.
- Controllers depend on ServiceLocator for domain services and SkinManager for themes.
- Views depend on H, CssBuilder, JsBuilder, and ISkin.
- Components depend on H for rendering and Behavior for client-side logic.
- SSEHandler depends on HttpListenerResponse and uses timers for heartbeats.

```mermaid
graph LR
Router["Router.cs"] --> Controller["Controller.cs"]
Router --> SSE["SSEHandler.cs"]
Controller --> ViewBase["ViewBase.cs"]
ViewBase --> H["H.cs"]
ViewBase --> CssBuilder["CssBuilder.cs"]
ViewBase --> ISkin["ISkin.cs"]
DashboardController["DashboardController.cs"] --> Router
ChatController["ChatController.cs"] --> Router
ComponentBase["ComponentBase.cs"] --> H
AComponent["AComponent.cs"] --> ComponentBase
Behavior["Behavior.cs"] --> JsBuilder["JsBuilder.cs"]
```

**Diagram sources**
- [Router.cs:23-336](file://src/SiliconLife.App/Web/Router.cs#L23-L336)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [CssBuilder.cs:18-170](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L170)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [AComponent.cs:19-114](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L114)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)

**Section sources**
- [Router.cs:23-336](file://src/SiliconLife.App/Web/Router.cs#L23-L336)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)
- [ComponentBase.cs:19-138](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L138)
- [Behavior.cs:19-127](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L127)
- [JsBuilder.cs:27-528](file://src/SiliconLife.App/Web/JsBuilder.cs#L27-L528)
- [CssBuilder.cs:18-170](file://src/SiliconLife.App/Web/CssBuilder.cs#L18-L170)
- [ISkin.cs:54-175](file://src/SiliconLife.App/Web/ISkin.cs#L54-L175)

## Performance Considerations
- Router pattern matching: Keep route patterns concise and ordered to minimize comparisons.
- SSE heartbeats: Tune heartbeat intervals to balance liveness checks and network overhead.
- View rendering: Prefer CssBuilder and JsBuilder composition to avoid string concatenation and reduce allocations.
- Controller rendering: Use RenderJson for API endpoints to minimize HTML overhead.
- Asset generation: Cache generated CSS/JS where appropriate to reduce repeated computation.

## Troubleshooting Guide
- 404 Not Found: Occurs when no route matches the request; verify Router registration and path correctness.
- 500 Internal Server Error: Indicates unhandled exceptions in request handling; check logs and stack traces.
- Initialization gating: Requests to non-help paths without initialization redirect to /init; ensure initialization completes.
- SSE disconnections: Heartbeat failures or client closure remove clients; verify connectivity and timeouts.
- Controller JSON parsing: Ensure request bodies match expected shapes; use GetJsonBody<T>() for safe deserialization.

**Section sources**
- [Router.cs:316-334](file://src/SiliconLife.App/Web/Router.cs#L316-L334)
- [Controller.cs:94-109](file://src/SiliconLife.App/Web/Controller.cs#L94-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Conclusion
The Web Application Layer provides a robust, extensible architecture centered on Router-based navigation, a clear Controller pattern, and a component-driven UI system. Dynamic asset generation via JsBuilder and CssBuilder enables flexible client-side behavior and styling. The skin system offers powerful theming capabilities, while SSEHandler delivers real-time updates. Together, these components support scalable development of interactive, theme-aware web applications.

## Appendices
- Example paths for building custom components:
  - [AComponent.cs:85-112](file://src/SiliconLife.App/Web/Component/AComponent.cs#L85-L112)
  - [Behavior.cs:84-125](file://src/SiliconLife.App/Web/Component/Behavior.cs#L84-L125)
- Example paths for building custom views:
  - [ViewBase.cs:27-70](file://src/SiliconLife.App/Web/Views/ViewBase.cs#L27-L70)
  - [DashboardView.cs:71-113](file://src/SiliconLife.App/Web/Views/DashboardView.cs#L71-L113)
- Example paths for building custom controllers:
  - [DashboardController.cs:33-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L94)
  - [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
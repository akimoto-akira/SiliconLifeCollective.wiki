# Web Interface

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [ComponentBase.cs](file://src/SiliconLife.App/Web/Component/ComponentBase.cs)
- [Behavior.cs](file://src/SiliconLife.App/Web/Component/Behavior.cs)
- [AComponent.cs](file://src/SiliconLife.App/Web/Component/AComponent.cs)
- [ButtonComponent.cs](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs)
- [InputComponent.cs](file://src/SiliconLife.App/Web/Component/InputComponent.cs)
- [FormComponent.cs](file://src/SiliconLife.App/Web/Component/FormComponent.cs)
- [TableComponent.cs](file://src/SiliconLife.App/Web/Component/TableComponent.cs)
- [ISkin.cs](file://src/SiliconLife.App/Web/ISkin.cs)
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
This document describes the Web Interface system responsible for management and monitoring of the platform. It covers the controller architecture, routing system, web host configuration, UI components, skin theming, real-time communication via Server-Sent Events (SSE), and the RESTful API surface exposed by controllers. It also outlines component interaction patterns, security controls, and operational guidance for responsiveness, accessibility, and cross-browser compatibility.

## Project Structure
The Web Interface resides under src/SiliconLife.App/Web and is composed of:
- Infrastructure: Controller base, Router, WebHost, WebSecurity, SSEHandler
- UI framework: ComponentBase and a library of UI components (anchor, button, input, form, table, and others)
- Theming: ISkin interface and SkinManager for theme selection and rendering

```mermaid
graph TB
subgraph "Web Host"
WH["WebHost"]
RT["Router"]
SEC["WebSecurity"]
SSE["SSEHandler"]
end
subgraph "Controllers"
CTRL["Controller (base)"]
DASH["DashboardController"]
CHAT["ChatController"]
BEING["BeingController"]
LOG["LogController"]
PERM["PermissionController"]
TIMER["TimerController"]
TASK["TaskController"]
USAGE["UsageController"]
AUDIT["AuditController"]
CONFIG["ConfigController"]
MEM["MemoryController"]
KNOW["KnowledgeController"]
PROJ["ProjectController"]
EXEC["ExecutorController"]
CODE["CodeBrowserController"]
HELP["HelpController"]
INIT["InitController"]
SYS["SystemController"]
TOOLPERM["ToolPermissionController"]
end
subgraph "UI Layer"
CMP["ComponentBase"]
BTN["ButtonComponent"]
INP["InputComponent"]
FRM["FormComponent"]
TAB["TableComponent"]
SKIN["ISkin / SkinManager"]
end
WH --> RT
RT --> CTRL
RT --> SSE
RT --> SEC
CTRL --> DASH
CTRL --> CHAT
CTRL --> BEING
CTRL --> LOG
CTRL --> PERM
CTRL --> TIMER
CTRL --> TASK
CTRL --> USAGE
CTRL --> AUDIT
CTRL --> CONFIG
CTRL --> MEM
CTRL --> KNOW
CTRL --> PROJ
CTRL --> EXEC
CTRL --> CODE
CTRL --> HELP
CTRL --> INIT
CTRL --> SYS
CTRL --> TOOLPERM
CMP --> BTN
CMP --> INP
CMP --> FRM
CMP --> TAB
SKIN --> RT
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)
- [WebSecurity.cs:36-164](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L164)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)
- [WebSecurity.cs:36-164](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L164)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)

## Core Components
- Controller base: Provides HTTP response helpers (HTML, JSON, text), cookies, headers, status codes, AJAX detection, and request body parsing.
- Router: Registers routes for controllers, matches requests to controller factories, handles static file detection, and manages initialization redirects.
- WebHost: Starts/stops an HttpListener, accepts requests asynchronously, and delegates to Router.
- WebSecurity: Defines security attributes and IP allow/deny lists; supports loading from configuration.
- SSEHandler: Manages SSE connections, heartbeats, broadcasting to users/channels/all, and sending chat history to clients.
- ComponentBase and UI components: Declarative UI builder with chainable setters and a Behavior system for client-side JS orchestration.
- ISkin and SkinManager: Define theme contracts and manage theme discovery and activation.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [Router.cs:23-170](file://src/SiliconLife.App/Web/Router.cs#L23-L170)
- [WebHost.cs:19-144](file://src/SiliconLife.App/Web/WebHost.cs#L19-L144)
- [WebSecurity.cs:36-164](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L164)
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)

## Architecture Overview
The system uses a minimal HTTP server with a request router delegating to controller instances. Controllers render HTML or JSON responses. SSE provides real-time updates. UI components are rendered server-side and styled via themes.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant SSE as "SSEHandler"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
alt Route found
Router->>Ctrl : Instantiate and SetContext
Ctrl->>Ctrl : Handle()
alt SSE endpoint
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : text/event-stream
else Regular controller
Ctrl-->>Client : HTML/JSON response
end
else No route
Router-->>Client : 404
end
```

**Diagram sources**
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [Controller.cs:35-81](file://src/SiliconLife.App/Web/Controller.cs#L35-L81)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### Controller Architecture
- Responsibilities: Encapsulate HTTP context, provide response helpers, parse query/body, manage cookies/headers/status, detect AJAX, extract client IP.
- Usage pattern: Controllers inherit from Controller, set context via Router, and call RenderHtml/RenderJson/Redirect as appropriate.

```mermaid
classDiagram
class Controller {
+SetContext(context, parameters)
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

### Routing System
- Registration: Router.RegisterController registers controllers for specific paths and HTTP methods, including dynamic segments like {id}.
- Matching: TryMatchPattern compares route patterns to incoming paths, extracting parameters.
- Initialization gating: Routes redirect unauthenticated users to /init unless accessing help or static assets.

```mermaid
flowchart TD
Start(["Incoming request"]) --> CheckInit["Check initialized and path"]
CheckInit --> |Not initialized & not help/static| RedirectInit["302 to /init"]
CheckInit --> |Initialized & root| RedirectChat["302 to /chat"]
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Invoke["Instantiate controller<br/>SetContext + Handle()"]
Found --> |No| NotFound["404 Not Found"]
Invoke --> End(["Response sent"])
RedirectInit --> End
RedirectChat --> End
NotFound --> End
```

**Diagram sources**
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)

**Section sources**
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)

### Web Host Configuration
- Starts HttpListener on localhost with configured port.
- Accepts requests asynchronously and delegates to Router.
- Handles exceptions and ensures graceful shutdown.

```mermaid
sequenceDiagram
participant App as "App"
participant WH as "WebHost"
participant L as "HttpListener"
participant R as "Router"
App->>WH : StartAsync()
WH->>L : Start()
loop Accept loop
WH->>L : GetContextAsync()
L-->>WH : HttpListenerContext
WH->>R : HandleRequest(context)
end
App->>WH : StopAsync()
WH->>L : Stop()
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)

### Real-Time Communication via SSE
- SSEHandler maintains a list of connected clients, sends periodic heartbeats, and supports targeted broadcasts to users, channels, or all.
- Router exposes an SSE endpoint that delegates to SSEHandler.HandleSSERequest.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant SSE as "SSEHandler"
participant C as "SSEClient"
Client->>Router : GET /sse?userId=...&channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>C : Create SSEClient
SSE-->>Client : : connected\\n\\n
loop Heartbeat
SSE->>C : SendEvent("heartbeat", {timestamp})
end
Client-->>SSE : Close/Disconnect
SSE->>C : RemoveClient
```

**Diagram sources**
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

**Section sources**
- [SSEHandler.cs:26-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L109)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)

### UI Components Overview
The UI framework is a lightweight, declarative builder with a shared ComponentBase and specialized components for common widgets. Each component exposes fluent setters for ID, class, style, and attributes, and renders to an HTML AST.

```mermaid
classDiagram
class ComponentBase {
+string Id
+string Class
+CssBuilder Style
+Dictionary~string,string~ Attributes
+SetId()
+SetClass()
+SetStyle()
+SetAttr()
+Render() H
}
class AComponent
class ButtonComponent
class InputComponent
class FormComponent
class TableComponent
ComponentBase <|-- AComponent
ComponentBase <|-- ButtonComponent
ComponentBase <|-- InputComponent
ComponentBase <|-- FormComponent
ComponentBase <|-- TableComponent
```

**Diagram sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)

**Section sources**
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [AComponent.cs:19-113](file://src/SiliconLife.App/Web/Component/AComponent.cs#L19-L113)
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)

### Skin System
- ISkin defines theme contract: code/name, preview info, theme variables, layout rendering, error page rendering, custom styles, and scripts.
- SkinManager discovers and instantiates skins, resolves active skin from configuration, and enumerates available skins.

```mermaid
classDiagram
class ISkin {
+string Code
+string Name
+SkinPreviewInfo PreviewInfo
+GetThemeVariables() CssBuilder
+RenderLayout(content) H
+RenderErrorPage(message) H
+GetCustomStyles() CssBuilder
+GetScripts() JsSyntax
}
class SkinManager {
+RegisterSkin(type)
+DiscoverSkins(assembly)
+GetSkin(code) ISkin
+GetSkin() ISkin
+GetAvailableSkins() IEnumerable~string~
+GetSkinName(code) string
}
SkinManager --> ISkin : "instantiates"
```

**Diagram sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

### RESTful API Surface (Selected Endpoints)
The Router registers numerous endpoints. Below are representative samples grouped by domain. All endpoints are RESTful where applicable.

- Dashboard
  - GET /dashboard
  - GET /api/dashboard/stats
  - GET /api/dashboard/metrics

- Chat
  - GET /chat
  - POST /api/chat/send
  - POST /api/chat/stop
  - POST /api/chat/upload
  - GET /api/chat/stream
  - GET /api/chat/conversations
  - GET /api/chat/messages
  - GET /api/chat/history

- Beings
  - GET /beings
  - GET /beings/soul
  - GET /beings/ai-config
  - GET /beings/tool-permissions
  - GET /api/beings/list
  - GET /api/beings/detail
  - GET /api/beings/activity
  - POST /api/beings/soul/save
  - POST /api/beings/ai-config/save
  - GET /api/beings/ai-config/models

- Chat History
  - GET /chat-history
  - GET /chat-history-detail
  - GET /group-chat-history-detail
  - GET /broadcast-history-detail
  - GET /api/chat-history/conversations
  - GET /api/chat-history/messages

- Timers
  - GET /timers
  - GET /api/timers/list
  - GET /timer-cycles/{timerId}
  - GET /api/timer-cycles/list
  - GET /timer-cycle/{cycleIndex}
  - GET /api/timer-cycle/messages

- Tasks
  - GET /tasks
  - GET /api/tasks/list
  - GET /task-cycles/{taskId}
  - GET /api/task-cycles/list
  - GET /task-cycle/{cycleIndex}
  - GET /api/task-cycle/messages

- Permissions
  - GET /permissions
  - GET /api/permissions/list
  - POST /api/permissions/save

- Logs
  - GET /logs
  - GET /api/logs/list
  - GET /api/logs/beings
  - GET /api/logs/levels

- Usage
  - GET /usage
  - GET /api/usage/list
  - GET /api/usage/summary
  - GET /api/usage/trend
  - GET /api/usage/export

- Audit
  - GET /audit
  - GET /audit/index
  - GET /api/audit/list
  - GET /api/audit/summary
  - GET /api/audit/beings

- Config
  - GET /config
  - POST /config/save
  - GET /config/aioptions

- Memory
  - GET /memory
  - GET /api/memory/list
  - GET /api/memory/detail/{id}
  - GET /api/memory/stats
  - GET /api/memory/search
  - GET /api/memory/beings
  - GET /api/memory/timeline-html
  - GET /api/memory/trace/{id}

- Knowledge
  - GET /knowledge
  - GET /api/knowledge/graph

- Projects
  - GET /project
  - GET /project/{id}/work-notes
  - GET /project/{id}/tasks
  - GET /project/{id}/tool-permissions
  - GET /project/{id}/workflow
  - GET /api/projects/list
  - GET /api/projects/list-workflow-templates
  - POST /api/projects/create
  - POST /api/projects/{id}/archive
  - POST /api/projects/{id}/restore
  - POST /api/projects/{id}/destroy
  - GET /api/projects/detail
  - GET /api/projects/workflow-detail
  - POST /api/projects/assign-role
  - POST /api/projects/remove-role
  - POST /api/projects/update
  - POST /api/projects/assign
  - POST /api/projects/remove
  - GET /api/projects/{id}/work-notes/list
  - GET /api/projects/{id}/work-notes/read
  - POST /api/projects/{id}/work-notes/create
  - POST /api/projects/{id}/work-notes/update
  - POST /api/projects/{id}/work-notes/delete
  - GET /api/projects/{id}/tasks/list
  - POST /api/projects/{id}/tasks/create
  - POST /api/projects/{id}/tasks/update
  - POST /api/projects/{id}/tasks/delete
  - POST /api/projects/{id}/tasks/assign
  - POST /api/projects/{id}/tasks/remove-assignee
  - POST /api/projects/{id}/tasks/complete
  - POST /api/projects/{id}/tasks/fail
  - POST /api/projects/{id}/tasks/cancel

- Executor
  - GET /executor

- Code Browser
  - GET /code
  - GET /api/code/hover
  - POST /api/code/hover
  - POST /api/code/register
  - POST /api/code/update
  - POST /api/code/unregister

- Help
  - GET /help
  - GET /help/index
  - GET /help/{topic}
  - GET /api/help/search

- Init
  - GET /init
  - POST /init
  - GET /init/browse
  - GET /init/ai-config-metadata

- System
  - POST /api/system/shutdown

- Tool Permissions
  - GET /api/beings/tool-permissions
  - PUT /api/beings/tool-permissions
  - GET /api/beings/tool-permissions/templates
  - POST /api/beings/tool-permissions/apply-template
  - GET /api/projects/{id}/tool-permissions
  - PUT /api/projects/{id}/tool-permissions

Notes:
- All endpoints are registered with Router.RegisterController.
- Many endpoints accept POST for mutations and GET for queries.
- Some endpoints support dynamic path segments (e.g., {id}, {timerId}, {taskId}).

**Section sources**
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)

### Component Interaction Patterns
- Behavior: Declarative JS orchestration with optional validation, then-action, success/error callbacks, and custom steps. Built into a single JS statement string.
- Example patterns:
  - Validation then action with success callback
  - Raw JS click handlers
  - Form submission with prevent-default behavior

```mermaid
flowchart TD
Start(["Behavior.Build()"]) --> HasValidation{"Has validation?"}
HasValidation --> |Yes| IfBlock["If(validation) { action; onSuccess } else onError"]
HasValidation --> |No| Direct["action; onSuccess"]
IfBlock --> Steps["Append custom steps"]
Direct --> Steps
Steps --> Join["Join statements with '; '"]
Join --> End(["JS string"])
```

**Diagram sources**
- [Behavior.cs:84-125](file://src/SiliconLife.App/Web/Component/Behavior.cs#L84-L125)

**Section sources**
- [Behavior.cs:19-126](file://src/SiliconLife.App/Web/Component/Behavior.cs#L19-L126)

### Authentication and Session Management
- Cookies: Controller.SetCookie and Controller.GetCookie provide HTTP-only cookies with expiration.
- Client IP: Controller.GetClientIp reads X-Forwarded-For or RemoteEndPoint.
- Security controls: WebSecurity supports allow/deny lists and IP filtering; can be loaded from configuration.

Operational guidance:
- Use SetCookie with HttpOnly to store session identifiers.
- Validate client IP via GetClientIp for request tracing.
- Enable WebSecurity and configure allow/deny lists for network-level protection.

**Section sources**
- [Controller.cs:111-125](file://src/SiliconLife.App/Web/Controller.cs#L111-L125)
- [Controller.cs:142-150](file://src/SiliconLife.App/Web/Controller.cs#L142-L150)
- [WebSecurity.cs:36-164](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L164)

### Responsive Design, Accessibility, and Cross-Browser Compatibility
- Responsive design: Use CssBuilder and component classes to apply responsive utilities. Prefer semantic HTML and Bootstrap-like classes where applicable.
- Accessibility: Ensure components expose aria-* attributes via Attributes and provide labels for inputs. Buttons and links should be keyboard focusable.
- Cross-browser compatibility: Serve modern CSS/JS; test with latest browsers. Use polyfills if legacy browser support is required.

[No sources needed since this section provides general guidance]

## Dependency Analysis
- Router depends on Controller subclasses and SSEHandler.
- WebHost depends on Router.
- Controllers depend on Controller base for response helpers.
- UI components depend on ComponentBase and H for rendering.
- SkinManager depends on ISkin implementations and configuration.

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CTRL["Controller"]
RT --> SSE["SSEHandler"]
CTRL --> RESP["Response Helpers"]
CMP["ComponentBase"] --> UI["UI Components"]
SKM["SkinManager"] --> IS["ISkin"]
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:23-170](file://src/SiliconLife.App/Web/Router.cs#L23-L170)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:23-170](file://src/SiliconLife.App/Web/Router.cs#L23-L170)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [ComponentBase.cs:19-137](file://src/SiliconLife.App/Web/Component/ComponentBase.cs#L19-L137)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)

## Performance Considerations
- SSE heartbeats: Periodic heartbeat reduces stale connections; tune interval based on traffic.
- Router matching: Keep route patterns concise; avoid excessive wildcards.
- Controller response sizes: Prefer streaming JSON for large datasets; set appropriate cache-control headers.
- UI rendering: Minimize DOM nodes; leverage component composition to reduce overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- 404 Not Found: Verify route registration and path casing; ensure static file extensions are whitelisted.
- 500 Internal Server Error: Check logs emitted by WebHost and Router; inspect controller exception handling.
- SSE disconnections: Confirm heartbeat timer runs; ensure clients handle reconnection logic.
- Initialization redirect loops: Ensure initialization completes; confirm Router.SetInitialized(true) after setup.

**Section sources**
- [Router.cs:339-357](file://src/SiliconLife.App/Web/Router.cs#L339-L357)
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Conclusion
The Web Interface system provides a compact, extensible foundation for management and monitoring. Its controller-driven architecture, robust routing, SSE real-time updates, and modular UI components enable rapid development of interactive dashboards. The skin system offers flexible theming, while WebSecurity and controller helpers support secure deployment. Following the guidance herein will help maintain performance, accessibility, and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### UI Components Reference
- Accordion: Not present in the referenced files.
- Button: ButtonComponent with fluent setters and click behaviors.
- Calendar: Not present in the referenced files.
- Chart: Not present in the referenced files.
- Form: FormComponent with children and submit behavior.
- Input: InputComponent with type, name, placeholder, value, and events.
- Modal: Not present in the referenced files.
- Table: TableComponent with headers, rows, bordered, and striped modes.
- Tabs: Not present in the referenced files.
- Tree: Not present in the referenced files.

**Section sources**
- [ButtonComponent.cs:19-135](file://src/SiliconLife.App/Web/Component/ButtonComponent.cs#L19-L135)
- [FormComponent.cs:19-132](file://src/SiliconLife.App/Web/Component/FormComponent.cs#L19-L132)
- [InputComponent.cs:19-180](file://src/SiliconLife.App/Web/Component/InputComponent.cs#L19-L180)
- [TableComponent.cs:19-129](file://src/SiliconLife.App/Web/Component/TableComponent.cs#L19-L129)

### Theme Options
- Admin, Chat, Creative, Dev, HighContrast, Light, Minimal: Defined by ISkin implementations and managed by SkinManager. Themes are resolved from configuration and applied via GetThemeVariables and RenderLayout.

**Section sources**
- [ISkin.cs:54-98](file://src/SiliconLife.App/Web/ISkin.cs#L54-L98)
- [ISkin.cs:103-174](file://src/SiliconLife.App/Web/ISkin.cs#L103-L174)
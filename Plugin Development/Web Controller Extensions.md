# Web Controller Extensions

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [Component.cs](file://src/SiliconLife.App/Web/Component/Component.cs)
- [H.cs](file://src/SiliconLife.App/Web/H.cs)
- [AboutView.cs](file://src/SiliconLife.App/Web/Views/AboutView.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [TypeRegistryUsage Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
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
This document explains how to extend the web interface using plugin controllers. It covers adding REST API endpoints, integrating with the Router system, handling HTTP requests, authentication and authorization integration, the view rendering pipeline, real-time features with Server-Sent Events (SSE), CORS configuration, error handling, and API versioning strategies. The goal is to enable plugin authors to build new UI components and backend APIs that seamlessly integrate with the host’s web stack.

## Project Structure
The web subsystem centers around a lightweight HTTP listener, a router that maps URLs to controller factories, and a base Controller class that handles request/response. Controllers render views or JSON responses, and the system supports real-time updates via SSE. Plugins are integrated through a controlled type registry and object factory, enabling safe discovery and instantiation of plugin-provided types.

```mermaid
graph TB
subgraph "Web Host"
WH["WebHost<br/>HTTP Listener"]
RT["Router<br/>URL → Controller Factory"]
end
subgraph "Controllers"
CTRL["Controller<br/>Base class"]
DASH["DashboardController"]
CHAT["ChatController"]
PERM["PermissionController"]
end
subgraph "Realtime"
SSE["SSEHandler<br/>Server-Sent Events"]
end
subgraph "Rendering"
VIEW["Views<br/>HTML templates"]
H["H<br/>HTML builder"]
COMP["Component<br/>UI components"]
end
subgraph "Plugins"
REG["ITypeRegistry<br/>Type registry"]
OBJ["IObjectFactory<br/>Object factory"]
end
WH --> RT
RT --> CTRL
CTRL --> VIEW
VIEW --> H
CTRL --> COMP
RT --> SSE
REG --> OBJ
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L85)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)
- [SSEHandler.cs:26-120](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L120)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

## Core Components
- Controller base class: Provides request/response helpers, rendering utilities, cookies, headers, and JSON parsing. Subclasses override Handle() to implement routes.
- Router: Registers controller factories per path and HTTP method, matches incoming requests, and invokes controllers. Supports placeholders in paths and SSE bridging.
- WebHost: Wraps HttpListener, accepts connections, and delegates to Router.
- SSEHandler: Manages SSE connections, heartbeat, and broadcasting to users/channels.
- Rendering pipeline: Controllers render HTML via Views and H (HTML builder) or JSON. UI components are composed via the Component factory.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [Router.cs:23-359](file://src/SiliconLife.App/Web/Router.cs#L23-L359)
- [WebHost.cs:19-152](file://src/SiliconLife.App/Web/WebHost.cs#L19-L152)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)

## Architecture Overview
The request lifecycle:
1. WebHost accepts an HttpListenerContext.
2. Router matches the URL and method to a registered controller factory.
3. Router instantiates the controller, injects context and path parameters, and calls Handle().
4. Controller performs business logic, renders HTML or JSON, and closes the response.
5. SSEHandler manages long-lived connections for real-time updates.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant SSE as "SSEHandler"
Client->>Host : HTTP request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
alt Route found
Router->>Ctrl : new Controller()
Ctrl->>Ctrl : SetContext(context, params)
Ctrl->>Ctrl : Handle()
alt SSE endpoint
Ctrl->>SSE : HandleSSERequest(...)
SSE-->>Client : text/event-stream
else Regular endpoint
Ctrl-->>Client : HTML/JSON response
end
else No route
Router-->>Client : 404
end
```

**Diagram sources**
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### Controller Base Class and Request/Response Handling
- Purpose: Centralized HTTP utilities for controllers.
- Key capabilities:
  - Rendering: RenderHtml, RenderJson, RenderText, Redirect.
  - Request parsing: GetQueryValue, GetRequestBody, GetJsonBody<T>.
  - Cookies and headers: SetCookie, GetCookie, SetHeader, SetStatusCode.
  - Client info: IsAjaxRequest, GetClientIp.
- Design: Subclasses override Handle() and use protected members to access request/response and parameters injected by Router.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle()*
#RenderHtml(html, statusCode)
#RenderJson(data, statusCode)
#RenderText(text, contentType, statusCode)
#Redirect(location, statusCode)
#GetQueryValue(key, default)
#GetRequestBody() string
#GetJsonBody~T~() T
#SetCookie(name, value, expires)
#GetCookie(name) string
#SetHeader(name, value)
#SetStatusCode(code)
#IsAjaxRequest() bool
#GetClientIp() string
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

### Router: Endpoint Registration and Matching
- Registers controller factories for specific paths and methods.
- Supports path placeholders (e.g., /task-cycles/{taskId}).
- Bridges SSE requests to a shared SSEHandler.
- Handles initialization redirects and static file detection.

```mermaid
flowchart TD
Start(["Incoming request"]) --> CheckInit["Check initialized and help/static"]
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Instantiate["Instantiate controller"]
Instantiate --> SetCtx["SetContext(context, params)"]
SetCtx --> Handle["Handle()"]
Found --> |No| NotFound["Send 404"]
Handle --> Done(["Response sent"])
NotFound --> Done
```

**Diagram sources**
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)

**Section sources**
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Router.cs:233-289](file://src/SiliconLife.App/Web/Router.cs#L233-L289)
- [Router.cs:291-337](file://src/SiliconLife.App/Web/Router.cs#L291-L337)

### Real-Time Features with Server-Sent Events (SSE)
- SSEHandler maintains a list of connected clients, periodically sends heartbeats, and supports targeted broadcasts to users, channels, or all clients.
- Controllers can delegate SSE handling to Router, which forwards to SSEHandler.
- Clients receive Server-Sent Events with automatic heartbeat and graceful disconnect handling.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant SSE as "SSEHandler"
participant Ctrl as "ChatController"
Client->>Ctrl : GET /api/chat/stream?channelId=...
Ctrl->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : text/event-stream + heartbeat
SSE-->>Client : events (history, messages, etc.)
Client-->>SSE : Connection closed
SSE-->>SSE : RemoveClient()
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

**Section sources**
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [Router.cs:220-231](file://src/SiliconLife.App/Web/Router.cs#L220-L231)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)

### Authentication and Authorization Integration
- IP-based web security: WebSecurity exposes allow/deny lists and mode selection (whitelist vs blacklist). It loads configuration and checks whether a client IP is allowed.
- Integration points:
  - WebHost/WebRouter can enforce security policies by checking IPs against WebSecurity before invoking controllers.
  - Controllers can use GetClientIp() to derive identity for authorization decisions.
  - PermissionController demonstrates backend authorization flows for managing permission callbacks and ACL rules.

```mermaid
flowchart TD
Req(["HTTP Request"]) --> GetIP["GetClientIp()"]
GetIP --> CheckSec["WebSecurity.IsAllowed(ip)"]
CheckSec --> Allowed{"Allowed?"}
Allowed --> |Yes| Continue["Proceed to Router"]
Allowed --> |No| Deny["403/redirect or block"]
```

**Diagram sources**
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [Controller.cs:142-150](file://src/SiliconLife.App/Web/Controller.cs#L142-L150)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)

**Section sources**
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [Controller.cs:142-150](file://src/SiliconLife.App/Web/Controller.cs#L142-L150)
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)

### View Rendering Pipeline
- Controllers render HTML by composing Views and H (HTML builder) or return JSON for APIs.
- H provides a fluent API to construct HTML with escaping and attributes.
- Component factory offers reusable UI components (buttons, forms, modals, editors, etc.).

```mermaid
classDiagram
class H {
+Create(tag, children)
+Attr(name, value) H
+Class(className) H
+Build() string
}
class Component {
+Button() ButtonComponent
+Input() InputComponent
+Form() FormComponent
+...()
}
class AboutView {
+Render(model) string
}
AboutView --> H : "builds HTML"
Component --> H : "used by views/components"
```

**Diagram sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [AboutView.cs:19-268](file://src/SiliconLife.App/Web/Views/AboutView.cs#L19-L268)

**Section sources**
- [H.cs:8-283](file://src/SiliconLife.App/Web/H.cs#L8-L283)
- [Component.cs:19-237](file://src/SiliconLife.App/Web/Component/Component.cs#L19-L237)
- [AboutView.cs:19-268](file://src/SiliconLife.App/Web/Views/AboutView.cs#L19-L268)

### Creating Custom Controllers
Steps to add a new controller:
1. Derive from Controller and override Handle().
2. Register the controller with Router.RegisterController(factory, path[, method]).
3. Use Controller helpers to parse queries/body, set headers/cookies, and render responses.
4. For UI pages, compose HTML via Views and H; for APIs, return JSON.

Examples in code:
- DashboardController: Renders dashboard page and exposes stats/metrics endpoints.
- ChatController: Handles SSE, conversations, messages, history, send, stop, and file upload.
- PermissionController: Manages permission rules and callback code.

**Section sources**
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ChatController.cs:25-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L85)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)

### File Upload Handling
- Supports two modes:
  - JSON body with a local file path (isLocalPath=true).
  - Multipart/form-data with actual file upload.
- Security checks include path traversal prevention and size limits.
- For multipart uploads, parses boundaries, validates size, stores via storage factory, and records metadata in a chat message.

```mermaid
flowchart TD
Start(["POST /api/chat/upload"]) --> Mode{"Content-Type"}
Mode --> |multipart/form-data| Multipart["Parse multipart body"]
Mode --> |application/json| JsonBody["Read JSON body"]
Multipart --> ValidateSize["Validate size ≤ 100MB"]
JsonBody --> ValidatePath["Resolve and validate path"]
ValidateSize --> Store["Store via storage factory"]
ValidatePath --> Metadata["Create FileMetadata"]
Store --> Metadata
Metadata --> AddMsg["Add message to ChatSystem"]
AddMsg --> Done(["Return JSON result"])
```

**Diagram sources**
- [ChatController.cs:487-757](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L757)

**Section sources**
- [ChatController.cs:487-757](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L757)

### API Versioning Strategies
- URL-based versioning: Use distinct base paths per API version (e.g., /api/v1/...).
- Query parameter versioning: Accept api-version query param and branch logic accordingly.
- Header-based versioning: Use Accept-Version or Api-Version header to select implementation.
- Backward compatibility: Keep legacy endpoints for a transition period while introducing new ones.

[No sources needed since this section provides general guidance]

### CORS Configuration
- For SSE and cross-origin AJAX, set Access-Control-Allow-Origin on responses.
- Consider Access-Control-Allow-Headers, Access-Control-Allow-Methods, and credentials handling.
- Restrict origins in production environments and prefer explicit allowlists.

**Section sources**
- [SSEHandler.cs:75-75](file://src/SiliconLife.App/Web/SSEHandler.cs#L75-L75)

### Error Handling
- Router catches exceptions and returns 500 with a plain-text message.
- Controllers can return structured JSON errors for API endpoints.
- Use SetStatusCode and RenderText/RenderJson to communicate errors consistently.

**Section sources**
- [Router.cs:285-288](file://src/SiliconLife.App/Web/Router.cs#L285-L288)
- [ChatController.cs:302-306](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L302-L306)
- [PermissionController.cs:168-181](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L168-L181)

### Plugin Integration for Controllers
- Type registry and object factory: Plugins register types via ITypeRegistry and are discovered by the host. Controllers can be provided by plugins and instantiated through IObjectFactory.
- Controlled discovery: The host registers ITypeRegistry and IObjectFactory early, ensuring plugins can register during OnLoad and be resolved later.
- Example: TypeRegistryUsage plugin registers tools via ITypeRegistry.

```mermaid
sequenceDiagram
participant Host as "CoreHost/Program"
participant Reg as "ITypeRegistry"
participant Obj as "IObjectFactory"
participant Plugin as "Plugin"
participant Router as "Router"
Host->>Reg : Register(TypeRegistry)
Host->>Obj : Register(ObjectFactory)
Host->>Plugin : LoadAll()
Plugin->>Reg : RegisterType(...)
Host->>Router : NotifyAllStarted()
Router->>Obj : Resolve controller instances
```

**Diagram sources**
- [CoreHost.cs:117-156](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L117-L156)
- [Program.cs:62-69](file://src/SiliconLife.Default/Program.cs#L62-L69)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [TypeRegistryUsage Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

**Section sources**
- [CoreHost.cs:117-156](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L117-L156)
- [Program.cs:62-69](file://src/SiliconLife.Default/Program.cs#L62-L69)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [TypeRegistryUsage Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

## Dependency Analysis
- WebHost depends on Router.
- Router depends on Controller subclasses and SSEHandler.
- Controllers depend on ServiceLocator for services and render views.
- SSEHandler depends on HttpListenerResponse and manages client connections.
- Plugins integrate via ITypeRegistry/IObjectFactory, decoupling controller discovery from hard-coded registrations.

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> CTRL["Controller"]
RT --> SSE["SSEHandler"]
CTRL --> VIEWS["Views/H"]
CTRL --> COMP["Component"]
PLUG["Plugins"] --> REG["ITypeRegistry"]
PLUG --> OBJ["IObjectFactory"]
REG --> OBJ
```

**Diagram sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-120](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L120)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)

**Section sources**
- [WebHost.cs:39-144](file://src/SiliconLife.App/Web/WebHost.cs#L39-L144)
- [Router.cs:32-170](file://src/SiliconLife.App/Web/Router.cs#L32-L170)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-120](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L120)

## Performance Considerations
- SSE heartbeats and periodic flushes: Tune heartbeat interval and ensure efficient JSON serialization.
- Controller rendering: Prefer streaming JSON for large payloads; avoid heavy synchronous work in request handlers.
- Router matching: Keep route patterns concise; avoid excessive wildcard segments.
- File uploads: Validate size early and stream data to minimize memory pressure.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- 404 Not Found: Verify Router.RegisterController entries and path/method combinations.
- 500 Internal Server Error: Check Router error handling and controller exception handling; inspect logs.
- CORS issues: Ensure Access-Control-Allow-Origin is set appropriately for cross-origin requests.
- SSE not connecting: Confirm Router.HandleSSE is invoked and SSEHandler is set; verify client connection and network.
- Authentication failures: Validate WebSecurity configuration and IP allow/deny lists.

**Section sources**
- [Router.cs:339-357](file://src/SiliconLife.App/Web/Router.cs#L339-L357)
- [Router.cs:285-288](file://src/SiliconLife.App/Web/Router.cs#L285-L288)
- [SSEHandler.cs:75-75](file://src/SiliconLife.App/Web/SSEHandler.cs#L75-L75)

## Conclusion
The web controller extension model provides a clean, extensible foundation for building UI pages and REST APIs. By leveraging the Controller base class, Router registration, and SSE support, developers can implement new features quickly. The controlled plugin integration ensures safe discovery and instantiation of plugin-provided types. Following the guidance here will help maintain consistent authentication, error handling, and performance across custom controllers.

## Appendices
- Example controller patterns:
  - UI page: DashboardController.Index renders a view.
  - API endpoint: DashboardController.GetStats returns JSON.
  - SSE endpoint: ChatController.HandleSSE delegates to Router and SSEHandler.
- Best practices:
  - Use URL-based versioning for APIs.
  - Centralize CORS configuration in response headers.
  - Implement robust error handling and logging.
  - Keep controllers thin; delegate business logic to services resolved via ServiceLocator.

[No sources needed since this section summarizes without analyzing specific files]
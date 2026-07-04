# MVC Controllers

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the MVC controller architecture implemented in the application’s web layer. It covers the Controller base class, action routing, parameter binding, response formatting, view model patterns, data validation, error handling, dependency injection via a service locator, middleware-like request lifecycle, and request context management. Concrete examples are drawn from real controllers to illustrate API endpoints, authentication integration points, and communication with the service layer.

## Project Structure
The web subsystem is organized around a small HTTP server, a router that maps routes to controller instances, and a set of feature-based controllers under the Controllers folder. The base Controller provides common helpers for reading requests and writing responses.

```mermaid
graph TB
subgraph "HTTP Server"
WH["WebHost"]
RT["Router"]
end
subgraph "Controllers"
DC["DashboardController"]
CC["ChatController"]
BC["BeingController"]
CFG["ConfigController"]
PC["PermissionController"]
PRJ["ProjectController"]
end
subgraph "Core Services"
SL["ServiceLocator"]
CS["ChatSystem"]
BM["SiliconBeingManager"]
PM["IProjectManager"]
SM["SkinManager"]
end
WH --> RT
RT --> DC
RT --> CC
RT --> BC
RT --> CFG
RT --> PC
RT --> PRJ
DC --> SL
CC --> SL
BC --> SL
CFG --> SL
PC --> SL
PRJ --> SL
SL --> CS
SL --> BM
SL --> PM
SL --> SM
```

**Diagram sources**
- [WebHost.cs:1-179](file://src/SiliconLife.App/Web/WebHost.cs#L1-L179)
- [Router.cs:1-364](file://src/SiliconLife.App/Web/Router.cs#L1-L364)
- [DashboardController.cs:1-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L1-L94)
- [ChatController.cs:1-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L1-L800)
- [BeingController.cs:1-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L1-L458)
- [ConfigController.cs:1-770](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L1-L770)
- [PermissionController.cs:1-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L1-L282)
- [ProjectController.cs:1-800](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L1-L800)

**Section sources**
- [WebHost.cs:1-179](file://src/SiliconLife.App/Web/WebHost.cs#L1-L179)
- [Router.cs:1-364](file://src/SiliconLife.App/Web/Router.cs#L1-L364)

## Core Components
- Controller base class: Provides access to HttpListenerContext, Request, Response, query parameters, body parsing (JSON), cookies, headers, status codes, and rendering helpers for HTML, JSON, and text. Also includes an ActionResult type for structured results.
- Router: Registers route-to-controller mappings, matches incoming paths and HTTP methods, extracts route parameters, instantiates controllers, injects context, and invokes Handle().
- WebHost: Starts/stops the HttpListener, accepts connections, and delegates each request to the Router. Includes basic global error handling.
- Security attributes: WebCodeAttribute and related attributes exist for metadata; they are not used by the current routing mechanism but can be leveraged for documentation or future features.

Key responsibilities:
- Routing and dispatching
- Context propagation to controllers
- Common I/O helpers and serialization
- Basic error responses (404/500)

**Section sources**
- [Controller.cs:1-162](file://src/SiliconLife.App/Web/Controller.cs#L1-L162)
- [Router.cs:1-364](file://src/SiliconLife.App/Web/Router.cs#L1-L364)
- [WebHost.cs:1-179](file://src/SiliconLife.App/Web/WebHost.cs#L1-L179)
- [WebSecurity.cs:1-39](file://src/SiliconLife.App/Web/WebSecurity.cs#L1-L39)

## Architecture Overview
The request flow follows a simple pipeline:
- WebHost listens on a port and forwards each connection to Router.HandleRequest.
- Router matches the HTTP method and path against registered routes, extracts route parameters, creates a controller instance, sets its context, and calls Handle().
- Controllers read inputs, call services via ServiceLocator, build view models, and render responses using base helpers.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant Svc as "Service Layer"
Client->>Host : HTTP Request
Host->>Router : HandleRequest(context)
Router->>Router : MatchRoute(method, path)
Router->>Ctrl : new Controller()
Router->>Ctrl : SetContext(context, parameters)
Router->>Ctrl : Handle()
Ctrl->>Svc : Read/Write business data
Svc-->>Ctrl : Result
Ctrl-->>Router : Rendered response
Router-->>Host : Response written
Host-->>Client : HTTP Response
```

**Diagram sources**
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)

## Detailed Component Analysis

### Controller Base Class
Responsibilities:
- Exposes Context, Request, Response, and Parameters.
- Provides helpers:
  - Rendering: RenderHtml, RenderJson, RenderText
  - Redirect and status control
  - Input: GetQueryValue, GetRequestBody, GetJsonBody<T>
  - Cookies and headers
  - Utilities: IsAjaxRequest, GetClientIp
- Defines ControllerActionResult for structured responses (not currently used by all controllers).

Usage patterns:
- Controllers override Handle() and use helpers to read input and write output.
- JSON bodies are deserialized with camelCase policy; responses are serialized with camelCase.

Best practices:
- Validate inputs early and return consistent JSON errors.
- Use RenderJson for APIs and RenderHtml for pages.
- Centralize error messages and status codes.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)

### Router and Action Method Routing
Routing features:
- Route registration uses RegisterController(factory, basePath[, httpMethod]).
- Supports exact match and parameterized segments like /project/{id}/tasks.
- Matches HTTP method + path combinations.
- Extracts route parameters into a dictionary passed to controllers.

Request lifecycle:
- Pre-flight checks for initialization state and static files.
- Delegates to matched controller’s Handle().
- Global 404/500 handling.

SSE support:
- Dedicated HandleSSE method to forward SSE requests to a shared handler.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialization state<br/>and static file rules"]
CheckInit --> Match{"Match route by method+path"}
Match --> |Found| CreateCtrl["Create controller instance"]
CreateCtrl --> SetCtx["SetContext(context, parameters)"]
SetCtx --> Invoke["Invoke controller.Handle()"]
Invoke --> End(["Response sent"])
Match --> |Not Found| NotFound["Send 404"]
CheckInit --> |Redirect| Redirect["Send 302 redirect"]
Redirect --> End
```

**Diagram sources**
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [Router.cs:296-342](file://src/SiliconLife.App/Web/Router.cs#L296-L342)

**Section sources**
- [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- [Router.cs:238-315](file://src/SiliconLife.App/Web/Router.cs#L238-L315)
- [Router.cs:296-342](file://src/SiliconLife.App/Web/Router.cs#L296-L342)

### Parameter Binding and Query Handling
- Route parameters: Extracted by the router and stored in Controller.Parameters.
- Query string: Accessed via GetQueryValue(key, default).
- Body parsing:
  - Raw text via GetRequestBody.
  - JSON via GetJsonBody<T>, which supports camelCase properties.

Examples:
- ChatController reads channelId from query string and parses JSON bodies for send/stop/upload operations.
- ConfigController reads key/value pairs and performs typed conversions.

Validation strategies:
- Controllers validate required fields and types before calling services.
- Return standardized JSON error objects with success=false and descriptive messages.

**Section sources**
- [ChatController.cs:235-330](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L235-L330)
- [ConfigController.cs:67-271](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L67-L271)
- [Controller.cs:83-109](file://src/SiliconLife.App/Web/Controller.cs#L83-L109)

### Response Formatting and View Models
- JSON responses: RenderJson serializes anonymous or concrete objects with camelCase naming.
- HTML responses: RenderHtml writes UTF-8 HTML with no-cache headers.
- Views and ViewModels:
  - Controllers construct strongly-typed ViewModels (e.g., DashboardViewModel, ChatViewModel, BeingAIConfigViewModel).
  - Views render HTML based on ViewModels.

Example flows:
- DashboardController builds DashboardViewModel and renders DashboardView.
- ChatController composes ChatViewModel with sessions, tool display names, and activity status names.

**Section sources**
- [DashboardController.cs:33-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L93)
- [ChatController.cs:87-211](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L87-L211)
- [Controller.cs:35-74](file://src/SiliconLife.App/Web/Controller.cs#L35-L74)

### Data Validation and Error Handling
Patterns observed:
- Early validation of IDs, required fields, and content length.
- Consistent JSON error shape: { success: false, error: "..." }.
- Try/catch blocks around complex operations to avoid unhandled exceptions.
- Logging via ILogger for diagnostics.

Examples:
- PermissionController validates beingId and code payload, returns localized error messages.
- ProjectController validates projectId extraction and request payloads, returning uniform error structures.

**Section sources**
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)
- [ProjectController.cs:206-267](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L206-L267)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)

### Authentication Integration
Current implementation:
- No explicit per-request authentication middleware is present in the provided files.
- Controllers derive user identity from configuration (e.g., ChatController uses Config.Instance.Data.UserGuid).
- Some endpoints rely on implicit trust within the local environment.

Recommendations:
- Introduce a lightweight auth check in Router or a dedicated middleware step before controller invocation.
- Standardize user identity across controllers via a principal object injected into the controller context.

**Section sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)

### Service Layer Communication and Dependency Injection
Dependency resolution:
- Controllers obtain dependencies through ServiceLocator.Instance.GetService<T>() or direct properties (e.g., BeingManager, ChatSystem).
- Examples:
  - DashboardController accesses BeingManager, ChatSystem, SkinManager.
  - BeingController uses BeingManager and SkinManager.
  - ProjectController uses IProjectManager and WorkflowEngine.

Communication patterns:
- Controllers call service methods to read/write domain data.
- Results are mapped to ViewModels or DTOs for rendering.

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+GetJsonBody~T~()
+GetQueryValue(key, default)
}
class DashboardController {
+Handle()
-Index()
-GetStats()
-GetMetrics()
}
class ChatController {
+Handle()
-SendMessage()
-StopThinking()
-UploadFile()
}
class BeingController {
+Handle()
-SaveAIConfig()
-GetAIModels()
}
class ProjectController {
+Handle()
-CreateProject()
-UpdateProject()
-AssignBeing()
}
Controller <|-- DashboardController
Controller <|-- ChatController
Controller <|-- BeingController
Controller <|-- ProjectController
```

**Diagram sources**
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [DashboardController.cs:18-93](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L93)
- [ChatController.cs:25-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L85)
- [BeingController.cs:24-66](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L66)
- [ProjectController.cs:17-110](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L17-L110)

**Section sources**
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [ProjectController.cs:23-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L23-L27)

### Middleware Execution and Request Context Management
- Middleware-like behavior:
  - Initialization gating: Requests are redirected to /init until first-time setup completes.
  - Static file bypass: Certain extensions are served without hitting controllers.
  - Global error handling: 500 responses are produced if exceptions escape controllers.
- Request context:
  - HttpListenerContext is injected into controllers via SetContext.
  - Controllers have access to Request, Response, and parsed route parameters.

```mermaid
sequenceDiagram
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
Host->>Router : HandleRequest(context)
Router->>Router : Check init state & static files
alt Not initialized and not help/init/static
Router-->>Host : 302 -> /init
else Initialized and root path
Router-->>Host : 302 -> /chat
else Route matched
Router->>Ctrl : SetContext(context, params)
Router->>Ctrl : Handle()
Ctrl-->>Router : Response written
else No route
Router-->>Host : 404
end
```

**Diagram sources**
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)

**Section sources**
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)

### Concrete Controller Examples

#### ChatController
- Actions:
  - Index: Renders chat UI with session list and metadata.
  - Stream: Forwards SSE to shared handler.
  - Conversations/Messages/History: Provide JSON lists and history details.
  - Send: Validates JSON body, constructs message, adds to ChatSystem.
  - Stop: Cancels active stream via StreamCancellationManager.
  - Upload: Supports JSON reference or multipart upload with size limits and MIME mapping.
- Patterns:
  - Strongly-typed request classes defined locally.
  - Consistent JSON error responses.
  - Uses ServiceLocator for services and Router for SSE.

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)
- [ChatController.cs:434-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L434-L474)
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)

#### BeingController
- Actions:
  - List/Detail/Activity: Return JSON summaries of beings.
  - SoulEditor/AIConfigEditor: Render editor views with ViewModels.
  - Save AI config: Deserialize JSON, update being, persist state.
  - Get AI models: Discover factories dynamically and fetch options.
- Patterns:
  - Reflection-based discovery of IAIClientFactory implementations.
  - Localized display names and dynamic option retrieval.

**Section sources**
- [BeingController.cs:37-66](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L37-L66)
- [BeingController.cs:349-392](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L349-L392)
- [BeingController.cs:394-443](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L394-L443)

#### ConfigController
- Actions:
  - Index: Builds configuration groups and available AI clients.
  - Save: Type-safe property updates with conversion and persistence.
  - Browse: Directory listing helper for admin tasks.
- Patterns:
  - Extensive type handling for configuration values.
  - Dynamic filtering of AI config keys based on selected client.

**Section sources**
- [ConfigController.cs:33-50](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L50)
- [ConfigController.cs:67-271](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L67-L271)
- [ConfigController.cs:698-768](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L698-L768)

#### PermissionController
- Actions:
  - Index: Loads permission callback code template and renders page.
  - List/Save: Retrieves and persists compiled permission callbacks with security scanning.
- Patterns:
  - Compilation-first validation before saving.
  - Localization-aware error messages.

**Section sources**
- [PermissionController.cs:28-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L43)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)

#### ProjectController
- Actions:
  - CRUD for projects, work notes, tasks, and think sessions.
  - Assign/remove roles and beings.
- Patterns:
  - Path-based ID extraction utilities.
  - Uniform JSON responses with success/data/error structure.

**Section sources**
- [ProjectController.cs:29-110](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L29-L110)
- [ProjectController.cs:206-267](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L206-L267)
- [ProjectController.cs:523-551](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L523-L551)

## Dependency Analysis
- Coupling:
  - Controllers depend on ServiceLocator for runtime services.
  - Router depends on concrete controller types and registers routes centrally.
  - WebHost depends on Router and HttpListener.
- Cohesion:
  - Each controller encapsulates a single feature area.
  - Base Controller centralizes I/O concerns.
- External integrations:
  - ChatSystem, SiliconBeingManager, IProjectManager, SkinManager, WorkflowEngine accessed via ServiceLocator.
  - Optional SSE handler via Router.SetSharedSSEHandler.

```mermaid
graph LR
WH["WebHost"] --> RT["Router"]
RT --> DC["DashboardController"]
RT --> CC["ChatController"]
RT --> BC["BeingController"]
RT --> CFG["ConfigController"]
RT --> PC["PermissionController"]
RT --> PRJ["ProjectController"]
DC --> SL["ServiceLocator"]
CC --> SL
BC --> SL
CFG --> SL
PC --> SL
PRJ --> SL
SL --> CS["ChatSystem"]
SL --> BM["SiliconBeingManager"]
SL --> PM["IProjectManager"]
SL --> SM["SkinManager"]
```

**Diagram sources**
- [WebHost.cs:1-179](file://src/SiliconLife.App/Web/WebHost.cs#L1-L179)
- [Router.cs:1-364](file://src/SiliconLife.App/Web/Router.cs#L1-L364)
- [DashboardController.cs:1-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L1-L94)
- [ChatController.cs:1-800](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L1-L800)
- [BeingController.cs:1-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L1-L458)
- [ConfigController.cs:1-770](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L1-L770)
- [PermissionController.cs:1-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L1-L282)
- [ProjectController.cs:1-800](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L1-L800)

**Section sources**
- [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [ConfigController.cs:27-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L27-L31)
- [PermissionController.cs:23-26](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L23-L26)
- [ProjectController.cs:23-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L23-L27)

## Performance Considerations
- Avoid heavy work in constructors; prefer lazy initialization inside actions when possible.
- Minimize allocations in hot paths (e.g., reuse dictionaries where appropriate).
- Prefer streaming large responses when feasible; current helpers write bytes directly, which is efficient.
- Cache expensive computations (e.g., AI client factory discovery) if exposed frequently.
- Be mindful of synchronous I/O in controllers; consider async helpers for long-running operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- 404 Not Found: Ensure routes are registered in Router.RegisterControllers and HTTP method matches.
- 500 Internal Server Error: Check global error handling in WebHost and Router; inspect logs for exception messages.
- Invalid request payloads: Verify JSON structure and required fields; ensure camelCase property names align with deserialization settings.
- SSE not connecting: Confirm Router.SetSharedSSEHandler is configured and channel identifiers are valid.
- Unauthorized access: Implement authentication middleware in Router or a pre-handler step if needed.

**Section sources**
- [Router.cs:344-362](file://src/SiliconLife.App/Web/Router.cs#L344-L362)
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)

## Conclusion
The MVC controller architecture is straightforward and effective for the application’s needs. The base Controller centralizes I/O, the Router handles routing and lifecycle, and controllers focus on business logic and presentation. To enhance robustness, introduce centralized authentication, richer validation, and more comprehensive logging. Adopt consistent DTOs and error shapes across controllers to improve client-side handling and observability.
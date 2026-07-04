# Controller Base Class

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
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
10. [Appendices](#appendices)

## Introduction
This document explains the Controller base class architecture used by the web layer. It covers how requests are routed to controllers, how parameters and bodies are bound, how responses are formatted, and how dependency injection is integrated via a service locator. It also documents request context management, common helper methods available to all controllers, and consistent patterns for authentication, view models, and error handling across endpoints. Concrete examples show how to extend the base controller and implement robust behavior.

## Project Structure
The web subsystem centers around three core components:
- WebHost: accepts HTTP connections and delegates to Router
- Router: matches routes to controller factories and invokes Handle()
- Controller (base): provides request/response accessors, helpers, and response rendering utilities

```mermaid
graph TB
Client["Client"] --> Host["WebHost"]
Host --> Router["Router"]
Router --> Ctx["HttpListenerContext<br/>+ Parameters"]
Router --> CtrlFactory["Func<Controller>"]
CtrlFactory --> Ctrl["Controller (abstract)"]
Ctrl --> Render["RenderHtml / RenderJson / Redirect"]
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

## Core Components
- Controller (abstract):
  - Exposes Context, Request, Response, and Parameters
  - Provides SetContext for routing to inject runtime context
  - Implements Handle as the single entry point per controller
  - Offers helpers for rendering HTML/JSON/text, redirects, cookies, headers, status codes, AJAX detection, client IP extraction, and JSON body parsing
- Router:
  - Registers route-to-controller mappings with optional HTTP method constraints
  - Matches incoming paths against registered patterns, including path parameters like {id}
  - Invokes controller.SetContext(context, parameters) then controller.Handle()
  - Handles initialization gating and static file bypass logic
- WebHost:
  - Starts HttpListener on a configured port
  - Accepts requests asynchronously and forwards them to Router
  - Wraps errors with safe 500 responses when needed

Key responsibilities:
- Routing and parameter binding occur in Router; Controllers focus on business logic and response formatting.
- Dependency injection is achieved through ServiceLocator within controllers.

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)

## Architecture Overview
End-to-end flow from HTTP request to controller execution:

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Factory as "Func<Controller>"
participant Ctrl as "Controller"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
Router-->>Factory : "Resolve factory"
Router->>Factory : "Create controller instance"
Router->>Ctrl : "SetContext(context, parameters)"
Router->>Ctrl : "Handle()"
Ctrl-->>Router : "RenderHtml/RenderJson/Redirect"
Router-->>Client : "Response"
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)

## Detailed Component Analysis

### Controller Base Class
Responsibilities:
- Request/Response accessors: Context, Request, Response
- Parameter binding: Parameters dictionary populated by Router for path segments
- Action dispatch: Single abstract Handle() method implemented by each controller
- Response helpers:
  - RenderHtml(html, statusCode)
  - RenderJson(data, statusCode)
  - RenderText(text, contentType, statusCode)
  - Redirect(location, statusCode)
- Input helpers:
  - GetQueryValue(key, default)
  - GetRequestBody()
  - GetJsonBody<T>()
- Cookie and header helpers:
  - SetCookie(name, value, expiresMinutes)
  - GetCookie(name)
  - SetHeader(name, value)
  - SetStatusCode(statusCode)
- Utilities:
  - IsAjaxRequest()
  - GetClientIp()

Usage pattern:
- Implement Handle() and branch on Request.Url.AbsolutePath or use internal sub-methods
- Use helpers to read inputs and write outputs consistently

Example references:
- DashboardController.Handle() branching by path
- ChatController.Handle() branching by path and SSE delegation
- BeingController.Handle() branching by path
- InitController.Handle() handling GET/POST and special endpoints

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)

### Router and Parameter Binding
Routing features:
- Route registration supports HTTP method prefixes (e.g., "GET:/path", "POST:/path")
- Path matching supports exact matches and placeholders like {param}
- Parameters are captured into a Dictionary<string,string> and injected into the controller via SetContext
- Initialization gating:
  - Before first-time init, non-static requests redirect to /init unless they are help pages or POST
  - After init, / and /init redirect to /chat

Parameter binding algorithm:
- Split pattern and path by "/"
- Compare segment-by-segment
- For placeholder segments, capture values into parameters dictionary

```mermaid
flowchart TD
Start(["MatchRoute"]) --> CheckMethod["Filter by HTTP method prefix"]
CheckMethod --> Iterate["Iterate registered routes"]
Iterate --> TryMatch{"TryMatchPattern(pattern, path)"}
TryMatch --> |Exact match| ReturnMatch["Return factory + empty params"]
TryMatch --> |Segments differ| NextRoute["Next route"]
TryMatch --> |Placeholder| CaptureParam["Capture param value"]
CaptureParam --> Continue["Continue next segment"]
Continue --> TryMatch
NextRoute --> TryMatch
TryMatch --> |No match| NotFound["Return null factory"]
```

**Diagram sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### WebHost Integration
- Listens on http://localhost:{port}/
- Accepts requests asynchronously and delegates to Router.HandleRequest
- Wraps exceptions during request handling and returns a safe 500 response if necessary

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)

### Dependency Injection Integration
Controllers obtain dependencies via ServiceLocator.Instance:
- Common services include BeingManager, ChatSystem, SkinManager, Router, etc.
- Access patterns:
  - Direct properties: e.g., BeingManager, ChatSystem
  - Generic retrieval: e.g., GetService<SkinManager>(), Get<Router>()

Examples:
- DashboardController constructor resolves BeingManager, ChatSystem, SkinManager
- ChatController constructor resolves BeingManager, ChatSystem, SkinManager, and user identity from Config
- BeingController constructor resolves BeingManager, SkinManager
- InitController constructor resolves AppConfigData, Localization, SkinManager, Router

Best practices:
- Resolve services in controller constructors
- Cache resolved instances as readonly fields
- Avoid resolving inside Handle() for performance and clarity

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

### Request Context Management
- Context is set once by Router before calling Handle()
- Controllers can access:
  - Query string via GetQueryValue
  - Body via GetRequestBody or GetJsonBody<T>
  - Cookies via SetCookie/GetCookie
  - Headers via SetHeader and Request.Headers
  - Client IP via GetClientIp
  - AJAX detection via IsAjaxRequest

SSE integration:
- ChatController delegates SSE to Router.HandleSSE using shared SSE handler

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### Response Formatting Strategies
Consistent helpers ensure uniform responses:
- RenderHtml: sets content type to text/html, UTF-8, no-cache, writes bytes
- RenderJson: serializes objects to camelCase JSON without indentation
- RenderText: generic text output with configurable content type
- Redirect: sets Location header and closes response
- SetStatusCode/SetHeader: low-level control when needed

Error responses:
- Controllers typically return JSON with success/error flags
- Global 500 handling in WebHost and Router ensures safe fallback responses

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)

### Authentication and Authorization Patterns
Current implementation does not enforce per-request authentication in the base controller or router. Typical approaches demonstrated in controllers:
- Identity resolution via configuration (e.g., user GUID from Config)
- Optional cookie-based session checks could be added using SetCookie/GetCookie helpers
- Centralized authorization can be introduced by wrapping Handle() in middleware-like logic in Router or by adding an AuthenticatedController base that validates tokens/cookies before delegating to Handle()

Recommendation:
- Add an optional authentication check at the beginning of Handle() or via a base class that enforces token/cookie validation
- Use SetStatusCode and RenderJson to return 401/403 responses consistently

[No sources needed since this section provides general guidance]

### View Models and Views
- Controllers build view models and pass them to views
- Views render HTML using helper builders and scripts/styles
- Example: DashboardController builds DashboardViewModel and renders via DashboardView

Patterns:
- Build model data in controller
- Pass skin and localization context to view models
- Render HTML via view.Render(model) and call RenderHtml

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)

### Error Handling Patterns
Common patterns observed:
- Validate inputs early and return JSON with success=false and error messages
- Wrap risky operations in try/catch and return structured error responses
- Log errors using LogManager where applicable
- Rely on global 500 handling for uncaught exceptions

Example references:
- ChatController.SendMessage and StopThinking handle invalid inputs and exceptions
- BeingController SaveSoul and SaveAIConfig validate IDs and parse JSON safely
- InitController handles form submission errors and persistence failures

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)

### Concrete Examples

#### Extending the Base Controller
Steps:
- Create a new class inheriting from Controller
- Implement Handle() and branch by Request.Url.AbsolutePath
- Use ServiceLocator to resolve dependencies
- Use helpers to read inputs and write responses

References:
- See DashboardController.Handle(), ChatController.Handle(), BeingController.Handle()

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)

#### Handling Authentication
Approach:
- In Handle(), check for required credentials (e.g., token in header or cookie)
- If missing or invalid, set status code to 401 and RenderJson with error
- Optionally centralize in a base AuthenticatedController

References:
- Use GetCookie/SetCookie and SetHeader helpers
- Use SetStatusCode and RenderJson

[No sources needed since this section provides general guidance]

#### Managing View Models
Approach:
- Construct a strongly-typed view model
- Populate it with data from services
- Pass to a view and render HTML

Reference:
- DashboardController.Index() builds DashboardViewModel and renders via DashboardView

**Section sources**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)

#### Consistent Error Handling
Approach:
- Validate inputs and return JSON with success=false and error details
- Catch exceptions and log errors, returning structured JSON
- Ensure consistent status codes and content types

References:
- ChatController.SendMessage, StopThinking
- BeingController SaveSoul, SaveAIConfig
- InitController HandlePost

**Section sources**
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)

## Dependency Analysis
Relationships between key components:

```mermaid
classDiagram
class WebHost {
+StartAsync()
+StopAsync()
-ListenAsync(token)
-HandleRequestAsync(context)
}
class Router {
+RegisterController(factory, basePath)
+HandleRequest(context)
-MatchRoute(path, method)
-TryMatchPattern(pattern, path, parameters)
}
class Controller {
<<abstract>>
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetJsonBody~T~()
+SetCookie(name, value, expiresMinutes)
+GetCookie(name)
+SetHeader(name, value)
+SetStatusCode(statusCode)
+IsAjaxRequest()
+GetClientIp()
}
class DashboardController
class ChatController
class BeingController
class InitController
class ServiceLocator {
+Instance
+Get<T>()
+GetService<T>()
}
WebHost --> Router : "delegates"
Router --> Controller : "invokes Handle()"
DashboardController --|> Controller
ChatController --|> Controller
BeingController --|> Controller
InitController --|> Controller
DashboardController --> ServiceLocator : "resolves"
ChatController --> ServiceLocator : "resolves"
BeingController --> ServiceLocator : "resolves"
InitController --> ServiceLocator : "resolves"
```

**Diagram sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Performance Considerations
- Keep Handle() lightweight; avoid heavy I/O in hot paths
- Reuse resolved services via constructor fields
- Prefer streaming large responses when possible
- Minimize allocations in tight loops (e.g., metrics aggregation)
- Use appropriate status codes and cache headers judiciously

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Port already in use: WebHost logs helpful guidance; run with elevated privileges or reserve the port
- 404 Not Found: Verify route registration and HTTP method prefix; ensure path matches exactly or uses correct placeholders
- 500 Internal Server Error: Check global error handling in WebHost and Router; inspect logs for exception messages
- JSON deserialization failures: Validate request body structure and property names; use case-insensitive options when needed
- SSE not connecting: Ensure Router has shared SSE handler configured and channel ID is valid

**Section sources**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)

## Conclusion
The Controller base class provides a focused, extensible foundation for building web endpoints. Combined with Router’s flexible routing and WebHost’s simple server lifecycle, it enables clear separation of concerns: routing and parameter binding in Router, business logic in Controllers, and response formatting via consistent helpers. Dependency injection via ServiceLocator keeps controllers decoupled from infrastructure. By following the documented patterns for input validation, error handling, and view model usage, teams can implement secure, maintainable, and consistent web endpoints.

## Appendices

### API Endpoints Overview (Selected)
- GET /dashboard, GET /api/dashboard/stats, GET /api/dashboard/metrics
- GET /chat, GET /api/chat/stream, GET /api/chat/conversations, GET /api/chat/messages, GET /api/chat/history
- POST /api/chat/send, POST /api/chat/stop, POST /api/chat/upload
- GET /beings, GET /api/beings/list, GET /api/beings/detail, GET /api/beings/activity
- GET/POST /init, GET /init/browse, GET /init/ai-config-metadata

Note: These endpoints are registered in Router.RegisterControllers and handled by their respective controllers.

**Section sources**
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
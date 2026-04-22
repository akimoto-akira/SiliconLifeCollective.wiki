# Routing System & URL Handling

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the routing system and URL handling mechanism used by the web server. It covers how HTTP requests are mapped to controller actions, how URL patterns are matched, how parameters are extracted, and how query strings are processed. It also documents route registration patterns, precedence rules, wildcard handling, and practical guidance for defining custom routes, RESTful endpoints, resource-based routing, conflict resolution, and maintaining backward compatibility.

## Project Structure
The routing system centers around a lightweight router that registers controllers with HTTP method and path patterns, then dispatches incoming requests to the appropriate controller action. The web host accepts connections and delegates to the router. Controllers inherit a base class that exposes helpers for rendering responses, reading query strings and JSON bodies, and redirecting.

```mermaid
graph TB
subgraph "Web Server"
Host["WebHost<br/>Accepts HTTP requests"]
Router["Router<br/>Registers routes<br/>Matches patterns"]
Controllers["Controllers<br/>Action handlers"]
end
Client["HTTP Client"] --> Host
Host --> Router
Router --> Controllers
Controllers --> Host
Host --> Client
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

**Section sources**
- [WebHost.cs:19-68](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L68)
- [Router.cs:22-31](file://src/SiliconLife.Default/Web/Router.cs#L22-L31)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

## Core Components
- Router: Maintains a dictionary of registered routes keyed by "METHOD:pattern". Provides pattern matching for path segments and captures named parameters in braces. Dispatches requests to controller factories and sets up the controller context with parameters.
- Controller: Base class exposing helpers for rendering HTML/JSON/text, redirecting, reading query strings and JSON bodies, cookies, headers, status codes, and client IP detection.
- WebHost: Starts/stops an HttpListener, accepts contexts, and forwards them to the Router. Handles exceptions and returns standardized error responses.

Key behaviors:
- Route registration supports HTTP methods and path segments with named parameters in braces.
- Pattern matching compares segment counts and literal segments, extracting named parameters from the URL.
- Query string processing is manual in some controllers; the base Controller provides GetQueryValue and GetJsonBody helpers.

**Section sources**
- [Router.cs:22-31](file://src/SiliconLife.Default/Web/Router.cs#L22-L31)
- [Router.cs:128-137](file://src/SiliconLife.Default/Web/Router.cs#L128-L137)
- [Router.cs:207-226](file://src/SiliconLife.Default/Web/Router.cs#L207-L226)
- [Router.cs:228-253](file://src/SiliconLife.Default/Web/Router.cs#L228-L253)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [Controller.cs:83-109](file://src/SiliconLife.Default/Web/Controller.cs#L83-L109)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)

## Architecture Overview
The request lifecycle:
1. WebHost accepts an HttpListenerContext.
2. Router.HandleRequest extracts method and absolute path, checks initialization state, and matches a route.
3. On match, Router instantiates the controller and invokes its Handle method after injecting context and parameters.
4. Controllers process the request (query/body parsing, business logic) and render responses via Controller helpers.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
Client->>Host : "HTTP Request"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
alt "Route matched"
Router->>Ctrl : "new Controller()"
Router->>Ctrl : "SetContext(context, params)"
Ctrl->>Ctrl : "Handle()"
Ctrl-->>Host : "Render response"
else "No match"
Router-->>Host : "404"
end
Host-->>Client : "HTTP Response"
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Router.cs:207-226](file://src/SiliconLife.Default/Web/Router.cs#L207-L226)
- [Controller.cs:33-81](file://src/SiliconLife.Default/Web/Controller.cs#L33-L81)

## Detailed Component Analysis

### Router: Route Registration and Matching
- Registration: Routes are registered with a controller factory, a base path, and an HTTP method. Keys are formed as "METHOD:pattern".
- Initialization guard: Requests are redirected to the initialization endpoint unless the system is initialized or the path is the init endpoint itself.
- Pattern matching:
  - Segments are compared by count and literal equality (case-insensitive).
  - Named parameters are enclosed in braces and captured by name.
  - Query strings are not part of the pattern; they are handled inside controllers.
- Parameter extraction: Captured segments populate a dictionary passed to the controller.

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialization state"]
CheckInit --> Match["MatchRoute(method, path)"]
Match --> Iterate["Iterate registered routes"]
Iterate --> MethodCheck{"Starts with METHOD?"}
MethodCheck --> |No| Iterate
MethodCheck --> |Yes| TryPattern["TryMatchPattern(pattern, path)"]
TryPattern --> Parts["Split pattern and path into segments"]
Parts --> Count{"Same number of segments?"}
Count --> |No| Iterate
Count --> |Yes| Compare["Compare literals and extract {named} params"]
Compare --> Matched{"All segments match?"}
Matched --> |Yes| ReturnCtrl["Return controller factory + params"]
Matched --> |No| Iterate
ReturnCtrl --> Dispatch["Instantiate controller and call Handle"]
Dispatch --> End(["Done"])
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Router.cs:207-226](file://src/SiliconLife.Default/Web/Router.cs#L207-L226)
- [Router.cs:228-253](file://src/SiliconLife.Default/Web/Router.cs#L228-L253)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [Router.cs:128-137](file://src/SiliconLife.Default/Web/Router.cs#L128-L137)
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [Router.cs:207-226](file://src/SiliconLife.Default/Web/Router.cs#L207-L226)
- [Router.cs:228-253](file://src/SiliconLife.Default/Web/Router.cs#L228-L253)

### Controller Base: Helpers and Rendering
- Rendering: RenderHtml, RenderJson, RenderText, Redirect, SetHeader, SetStatusCode, SetCookie, GetCookie, IsAjaxRequest, GetClientIp.
- Request data: GetQueryValue reads query strings; GetRequestBody reads raw body; GetJsonBody deserializes JSON with camelCase naming policy.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle()*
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
+IsAjaxRequest() bool
+GetClientIp() string
}
```

**Diagram sources**
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)

**Section sources**
- [Controller.cs:20-161](file://src/SiliconLife.Default/Web/Controller.cs#L20-L161)

### WebHost: Listener and Dispatcher
- Starts/stops an HttpListener on localhost or all interfaces.
- Accepts contexts asynchronously and forwards them to Router.HandleRequest.
- Centralized error handling for unhandled exceptions.

**Section sources**
- [WebHost.cs:19-97](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L97)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)

### Example Controllers: How Routes Are Consumed
- DashboardController: Uses Router.RegisterControllers to register multiple endpoints including HTML and API routes. Inside Handle, it branches based on the absolute path to call specific methods.
- ChatController: Registers streaming, conversations, messages, history, and send endpoints. It demonstrates SSE handling via Router.HandleSSE and JSON body parsing.
- MemoryController: Demonstrates parameter extraction from the path (e.g., "/api/memory/detail/{id}") and query string parsing.
- InitController: Handles GET/POST initialization forms and redirects after saving configuration.
- PermissionController: Shows query string validation and JSON body handling for saving permission callbacks.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant MC as "MemoryController"
Client->>Router : "GET /api/memory/detail/123?beingId=uuid"
Router->>MC : "new MemoryController()"
Router->>MC : "SetContext(context, {id : 123})"
MC->>MC : "GetRouteParameter('id')"
MC->>MC : "GetQueryParam('beingId')"
MC-->>Client : "JSON response"
```

**Diagram sources**
- [MemoryController.cs:128-167](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L128-L167)
- [MemoryController.cs:355-367](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L355-L367)
- [Router.cs:207-226](file://src/SiliconLife.Default/Web/Router.cs#L207-L226)

**Section sources**
- [DashboardController.cs:32-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L47)
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [MemoryController.cs:128-167](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L128-L167)
- [MemoryController.cs:343-367](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L343-L367)
- [InitController.cs:34-49](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L34-L49)
- [PermissionController.cs:26-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L26-L41)

## Dependency Analysis
- Router depends on:
  - Controller factories registered via RegisterController.
  - HttpListenerContext for request/response access.
- Controllers depend on:
  - ServiceLocator for runtime services.
  - Base Controller helpers for rendering and request data.
- WebHost depends on Router and manages lifecycle and error propagation.

```mermaid
graph LR
Program["Program.cs<br/>Startup"] --> Router["Router.cs"]
Router --> Controllers["Controllers/*.cs"]
WebHost["WebHost.cs"] --> Router
Controllers --> ControllerBase["Controller.cs"]
```

**Diagram sources**
- [Program.cs:189-190](file://src/SiliconLife.Default/Program.cs#L189-L190)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

**Section sources**
- [Program.cs:189-190](file://src/SiliconLife.Default/Program.cs#L189-L190)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)

## Performance Considerations
- Route iteration: Matching iterates over registered routes; keep route counts reasonable to avoid linear scans.
- Pattern complexity: Named parameters add minimal overhead; prefer flat patterns for hot paths.
- Body parsing: Prefer streaming or buffered reads carefully to avoid large allocations.
- Concurrency: WebHost handles each request in a separate task; ensure controllers avoid blocking operations.

## Troubleshooting Guide
Common issues and resolutions:
- 404 Not Found: Occurs when no route matches the method/path. Verify method and path casing and ensure the route is registered.
- 500 Internal Server Error: Thrown when exceptions occur during request handling; check logs and controller logic.
- Initialization redirect: Requests are redirected to the initialization endpoint until the system is initialized; ensure InitController is registered and configured.
- Parameter extraction: Named parameters must match the pattern exactly; confirm braces and segment alignment.
- Query string parsing: Some controllers parse query strings manually; use Controller.GetQueryValue for consistency.

**Section sources**
- [Router.cs:255-273](file://src/SiliconLife.Default/Web/Router.cs#L255-L273)
- [Router.cs:159-204](file://src/SiliconLife.Default/Web/Router.cs#L159-L204)
- [Router.cs:161-186](file://src/SiliconLife.Default/Web/Router.cs#L161-L186)
- [Controller.cs:83-109](file://src/SiliconLife.Default/Web/Controller.cs#L83-L109)

## Conclusion
The routing system is a compact, explicit dispatcher that maps HTTP requests to controller actions using method-prefixed patterns and simple segment matching. It supports named parameters, manual query string parsing, and integrates with a base Controller class that simplifies rendering and request handling. By registering routes with precise patterns and leveraging the provided helpers, developers can implement RESTful endpoints, resource-based routing, and maintain backward compatibility through careful route precedence and parameter extraction.
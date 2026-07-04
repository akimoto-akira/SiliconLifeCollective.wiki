# Web Server and Routing

<cite>
**Referenced Files in This Document**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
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
10. [Appendices](#appendices)

## Introduction
This document explains the built-in HTTP server and routing system used by the application. It covers the lifecycle management of the WebHost class, integration with HttpListener, the request handling pipeline, error handling strategies, and the Router’s URL pattern matching and controller dispatching. It also documents configuration options (including port binding), security considerations, performance tuning, and provides examples for custom route handlers and request/response processing.

## Project Structure
The web stack is implemented under the SiliconLife.App project:
- Web host and listener orchestration: WebHost
- Routing and controller dispatch: Router
- Base controller utilities: Controller
- Real-time streaming via Server-Sent Events: SSEHandler
- Security helpers and attributes: WebSecurity
- Example controller: DashboardController
- Configuration model including web port: AppConfigData
- Application bootstrap wiring the web server: Program.cs

```mermaid
graph TB
subgraph "HTTP Stack"
WL["HttpListener"]
WH["WebHost"]
RT["Router"]
CT["Controller (base)"]
DC["DashboardController"]
SSE["SSEHandler"]
end
subgraph "Configuration"
CFG["AppConfigData.WebPort"]
end
subgraph "Bootstrap"
PROG["Program.cs"]
end
PROG --> CFG
PROG --> WH
WH --> WL
WH --> RT
RT --> CT
CT --> DC
RT --> SSE
```

**Diagram sources**
- [WebHost.cs:39-65](file://src/SiliconLife.App/Web/WebHost.cs#L39-L65)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [DashboardController.cs:33-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L48)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [AppConfigData.cs:59-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L59-L63)
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)

**Section sources**
- [WebHost.cs:19-35](file://src/SiliconLife.App/Web/WebHost.cs#L19-L35)
- [Router.cs:23-31](file://src/SiliconLife.App/Web/Router.cs#L23-L31)
- [Controller.cs:20-33](file://src/SiliconLife.App/Web/Controller.cs#L20-L33)
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [AppConfigData.cs:59-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L59-L63)
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)

## Core Components
- WebHost: Manages HttpListener lifecycle, accepts connections, and delegates to Router for each request. Provides StartAsync/StopAsync and a builder pattern for configuration.
- Router: Registers controllers and routes, matches incoming requests against patterns (including path parameters), dispatches to controller instances, and handles initialization redirects and 404/500 responses.
- Controller: Abstract base providing access to Request/Response, JSON/text rendering helpers, cookies, headers, query/body parsing, and convenience methods.
- SSEHandler: Manages long-lived Server-Sent Events connections, heartbeat, broadcasting to users/channels/all, and history replay.
- WebSecurity: IP allow/deny lists and mode selection; also includes reflection-based code browser utilities and attributes for web metadata.
- AppConfigData: Defines WebPort and other runtime settings consumed during startup.
- Program.cs: Wires up services, initializes Router, registers controllers, creates WebHost with configured port, and starts it.

**Section sources**
- [WebHost.cs:39-151](file://src/SiliconLife.App/Web/WebHost.cs#L39-L151)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:69-267](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L267)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [AppConfigData.cs:59-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L59-L63)
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)

## Architecture Overview
The HTTP request flow:
- HttpListener listens on a configured prefix (localhost:<port>/).
- WebHost accepts connections and runs a loop to get contexts asynchronously.
- Each context is handled by Router.HandleRequest, which performs initialization checks, static file heuristics, route matching, and controller dispatch.
- Controllers use Controller helpers to render HTML/JSON or perform redirects.
- SSE endpoints are routed through Router.HandleSSE to SSEHandler for real-time push.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Listener as "HttpListener"
participant Host as "WebHost"
participant Router as "Router"
participant Ctrl as "Controller"
participant SSE as "SSEHandler"
Client->>Listener : "HTTP request"
Listener-->>Host : "GetContextAsync()"
Host->>Router : "HandleRequest(context)"
Router->>Router : "MatchRoute(path, method)"
alt "Route matched"
Router->>Ctrl : "Invoke Handle()"
Ctrl-->>Router : "Render response"
else "No route"
Router-->>Client : "404 Not Found"
end
Note over Host,Router : "Exceptions -> 500 Internal Server Error"
Client->>Listener : "SSE connection"
Listener-->>Host : "GetContextAsync()"
Host->>Router : "HandleSSE(context, userId, channelId)"
Router->>SSE : "HandleSSERequest(...)"
SSE-->>Client : "text/event-stream"
```

**Diagram sources**
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [Router.cs:238-362](file://src/SiliconLife.App/Web/Router.cs#L238-L362)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### WebHost Lifecycle and HttpListener Integration
- Construction and Builder:
  - Accepts port and Router instance.
  - Provides CreateBuilder() and WebHostBuilder with UsePort and UseRouter for fluent setup.
- StartAsync:
  - Creates HttpListener, adds prefix http://localhost:<port>/, starts listening, logs status, and launches ListenAsync loop.
  - Handles HttpListenerException with guidance to run as administrator or reserve ports.
- ListenAsync:
  - Continuously awaits GetContextAsync with cancellation token.
  - For each context, logs and schedules HandleRequestAsync on a background task.
- HandleRequestAsync:
  - Delegates to Router.HandleRequest.
  - Catches exceptions and writes a 500 text response if needed.
- StopAsync:
  - Cancels token, waits for listener task with timeout, stops/closes listener, updates state.
- Dispose:
  - Ensures stop and cleanup.

```mermaid
flowchart TD
Start([StartAsync]) --> CheckRunning{"Already running?"}
CheckRunning --> |Yes| End([Return])
CheckRunning --> |No| CreateListener["Create HttpListener<br/>Add prefix localhost:<port>/"]
CreateListener --> StartListener["Start()"]
StartListener --> StartLoop["Launch ListenAsync(token)"]
StartLoop --> Running([IsRunning = true])
subgraph "Listen Loop"
A["GetContextAsync()"] --> B["Schedule HandleRequestAsync(context)"]
B --> A
end
Stop([StopAsync]) --> CancelToken["Cancel token"]
CancelToken --> WaitTask["Wait for listener task (timeout)"]
WaitTask --> CloseListener["Stop()/Close()"]
CloseListener --> Stopped([IsRunning = false])
```

**Diagram sources**
- [WebHost.cs:39-94](file://src/SiliconLife.App/Web/WebHost.cs#L39-L94)
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)

**Section sources**
- [WebHost.cs:31-35](file://src/SiliconLife.App/Web/WebHost.cs#L31-L35)
- [WebHost.cs:39-65](file://src/SiliconLife.App/Web/WebHost.cs#L39-L65)
- [WebHost.cs:67-94](file://src/SiliconLife.App/Web/WebHost.cs#L67-L94)
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [WebHost.cs:146-151](file://src/SiliconLife.App/Web/WebHost.cs#L146-L151)
- [WebHost.cs:154-178](file://src/SiliconLife.App/Web/WebHost.cs#L154-L178)

### Router: URL Pattern Matching and Controller Dispatch
- Registration:
  - RegisterControllers maps multiple paths and HTTP methods to controller factories.
  - Supports GET by default and explicit POST/PUT/etc.
- Initialization gating:
  - If not initialized, non-help and non-init GET requests redirect to /init unless they look like static files.
  - After initialization, / and /init redirect to /chat.
- Route matching:
  - MatchRoute filters by HTTP method and tries TryMatchPattern.
  - TryMatchPattern supports exact match and parameterized segments using {param}.
- Dispatch:
  - Instantiates controller via factory, sets context and parameters, then calls Handle().
- Error handling:
  - Send404 and Send500 write plain text responses.
- SSE support:
  - HandleSSE forwards to SSEHandler when available.

```mermaid
classDiagram
class Router {
+RegisterControllers() void
+SetOnFirstInit(callback) void
+SetInitialized(initialized) void
+NotifyInitialized(curatorName) void
+SetSharedSSEHandler(handler) void
+HandleRequest(context) Task
+HandleSSE(context, userId, channelId) Task
-MatchRoute(path, method) (factory, params)
-TryMatchPattern(pattern, path, params) bool
-Send404(response) Task
-Send500(response, message) Task
}
class Controller {
<<abstract>>
+Handle() void
#RenderHtml(html, statusCode) void
#RenderJson(data, statusCode) void
#RenderText(text, contentType, statusCode) void
#Redirect(location, statusCode) void
#GetQueryValue(key, default) string
#GetRequestBody() string
#GetJsonBody<T>() T?
#SetCookie(name, value, expiresMinutes) void
#GetCookie(name) string?
#SetHeader(name, value) void
#SetStatusCode(statusCode) void
#IsAjaxRequest() bool
#GetClientIp() string
}
class DashboardController {
+Handle() void
}
Router --> Controller : "instantiates & invokes"
Controller <|-- DashboardController
```

**Diagram sources**
- [Router.cs:23-362](file://src/SiliconLife.App/Web/Router.cs#L23-L362)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:33-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L48)

**Section sources**
- [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [Router.cs:296-342](file://src/SiliconLife.App/Web/Router.cs#L296-L342)
- [Router.cs:344-362](file://src/SiliconLife.App/Web/Router.cs#L344-L362)
- [Router.cs:225-236](file://src/SiliconLife.App/Web/Router.cs#L225-L236)

### Controller Utilities and Response Helpers
- Context injection: SetContext binds HttpListenerContext and route parameters.
- Rendering: RenderHtml, RenderJson, RenderText set content type and write body.
- Redirect: Sets Location header and closes response.
- Input helpers: GetQueryValue, GetRequestBody, GetJsonBody<T>.
- Cookies and headers: SetCookie, GetCookie, SetHeader, SetStatusCode.
- Utilities: IsAjaxRequest, GetClientIp.

Example usage reference:
- See how DashboardController uses RenderJson and service resolution.

**Section sources**
- [Controller.cs:27-151](file://src/SiliconLife.App/Web/Controller.cs#L27-L151)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)

### SSEHandler: Real-Time Streaming
- Connection lifecycle:
  - HandleSSERequest sets event-stream content type and keep-alive headers, registers client, sends initial connected marker, and loops until closed.
- Heartbeat:
  - Timer periodically sends heartbeat events and prunes dead clients.
- Broadcasting:
  - SendToUserAsync, SendToChannelAsync, SendToAllAsync target specific clients or all.
- History replay:
  - SendHistoryAsync serializes messages and session members into an SSE event.
- Cleanup:
  - RemoveClient triggers OnDisconnected; Dispose closes remaining clients.

```mermaid
sequenceDiagram
participant R as "Router"
participant H as "SSEHandler"
participant C as "SSEClient"
participant Resp as "HttpListenerResponse"
R->>H : "HandleSSERequest(context, userId, channelId)"
H->>Resp : "Set content-type 'text/event-stream'"
H->>C : "Create client and register"
H-->>Resp : "Write ' : connected\\n\\n'"
loop "Keep alive"
H->>Resp : "Flush"
H->>H : "Heartbeat timer"
H-->>Resp : "event : heartbeat"
end
Note over H,C : "On disconnect, remove client and fire OnDisconnected"
```

**Diagram sources**
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)

**Section sources**
- [SSEHandler.cs:26-40](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L40)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [SSEHandler.cs:121-182](file://src/SiliconLife.App/Web/SSEHandler.cs#L121-L182)
- [SSEHandler.cs:184-222](file://src/SiliconLife.App/Web/SSEHandler.cs#L184-L222)
- [SSEHandler.cs:273-333](file://src/SiliconLife.App/Web/SSEHandler.cs#L273-L333)

### Security and Access Control
- WebSecurity:
  - Maintains allowed and denied IP sets with thread-safe operations.
  - Supports blacklist mode (deny list takes precedence; allow list applied when not in blacklist mode).
  - LoadFromConfig reads web_security_enabled, ip_whitelist, ip_blacklist from configuration dictionary.
- Attributes:
  - WebCodeAttribute, WebHiddenAttribute, WebRouteAttribute provide metadata for reflection-based browsing and potential future attribute-driven routing.

Operational notes:
- The current router does not enforce WebSecurity at the HTTP layer; integrate checks in middleware-like steps within Router.HandleRequest or per-controller logic as needed.

**Section sources**
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [WebSecurity.cs:18-34](file://src/SiliconLife.App/Web/WebSecurity.cs#L18-L34)

### Configuration Options and Port Binding
- WebPort:
  - Defined in AppConfigData under the Web group; default is 8080.
- Bootstrap:
  - Program.cs constructs Router, registers controllers, creates WebHost with config.WebPort, and starts it.
  - Optionally opens the browser to http://localhost:<port>/.

**Section sources**
- [AppConfigData.cs:59-63](file://src/SiliconLife.App/Data/AppConfigData.cs#L59-L63)
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)

## Dependency Analysis
Key relationships:
- WebHost depends on HttpListener and Router.
- Router depends on registered controllers and optionally SSEHandler.
- Controllers depend on ServiceLocator for services (e.g., BeingManager, ChatSystem, SkinManager).
- Program wires configuration, services, Router, and WebHost together.

```mermaid
graph LR
Program["Program.cs"] --> AppConfig["AppConfigData.WebPort"]
Program --> Router["Router"]
Program --> WebHost["WebHost"]
WebHost --> HttpListener["HttpListener"]
WebHost --> Router
Router --> Controllers["Controllers (e.g., DashboardController)"]
Router --> SSE["SSEHandler"]
Controllers --> ServiceLocator["ServiceLocator"]
```

**Diagram sources**
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)
- [WebHost.cs:39-65](file://src/SiliconLife.App/Web/WebHost.cs#L39-L65)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)

**Section sources**
- [Program.cs:250-285](file://src/SiliconLife.Default/Program.cs#L250-L285)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)

## Performance Considerations
- Concurrency model:
  - WebHost accepts connections and offloads request handling to tasks, enabling concurrent processing.
- SSE scalability:
  - SSEHandler maintains a list of active clients and uses a periodic heartbeat timer; ensure broadcast methods are efficient for large client counts.
- Static file detection:
  - Router uses extension-based heuristic to bypass routing for static assets; consider serving static files directly for better throughput.
- Logging:
  - Excessive logging can impact performance; tune log levels appropriately.
- JSON serialization:
  - Controller.RenderJson uses System.Text.Json with camelCase policy; reuse JsonSerializerOptions where possible to reduce allocations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Port already in use:
  - HttpListener.Start may throw; ensure the port is free or run with elevated privileges. The host logs guidance on resolving conflicts.
- 404 Not Found:
  - Occurs when no route matches the requested path/method. Verify registration and HTTP method.
- 500 Internal Server Error:
  - Thrown when exceptions occur in Router or controller handling; check logs and controller logic.
- SSE connection drops:
  - Heartbeat helps detect dead connections; verify network stability and client behavior.
- First-run initialization:
  - Before initialization, most GET requests redirect to /init; ensure the init flow completes and sets initialization state.

**Section sources**
- [WebHost.cs:49-57](file://src/SiliconLife.App/Web/WebHost.cs#L49-L57)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [Router.cs:344-362](file://src/SiliconLife.App/Web/Router.cs#L344-L362)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Conclusion
The built-in HTTP server combines a simple yet effective architecture: HttpListener-backed WebHost, a flexible Router with parameterized routes, and a Controller base that streamlines common I/O operations. SSEHandler enables real-time features, while WebSecurity provides foundational IP filtering capabilities. With clear configuration points and robust error handling, the system is suitable for local administration and interactive UIs. Extensibility is straightforward via additional controllers and optional middleware-like enhancements in Router.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Examples: Custom Route Handler and Request/Response Processing
- Add a new route:
  - In Router.RegisterControllers, add a mapping for your endpoint and HTTP method to a controller factory.
- Implement a controller:
  - Derive from Controller and implement Handle. Use RenderJson/RenderHtml/RenderText and helper methods for input/output.
- Access services:
  - Resolve dependencies via ServiceLocator.Instance as shown in DashboardController.

Reference paths:
- Route registration example: [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- Controller base helpers: [Controller.cs:35-151](file://src/SiliconLife.App/Web/Controller.cs#L35-L151)
- Example controller usage: [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)

**Section sources**
- [Router.cs:32-175](file://src/SiliconLife.App/Web/Router.cs#L32-L175)
- [Controller.cs:35-151](file://src/SiliconLife.App/Web/Controller.cs#L35-L151)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
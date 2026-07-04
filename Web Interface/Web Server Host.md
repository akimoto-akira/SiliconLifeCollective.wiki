# Web Server Host

<cite>
**Referenced Files in This Document**
- [WebHost.cs](file://src/SiliconLife.App/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [Program.cs (Default)](file://src/SiliconLife.Default/Program.cs)
- [Program.cs (Fast)](file://src/SiliconLife.Fast/Program.cs)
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
This document explains the web server host system built on top of .NET’s HttpListener. It covers the HTTP listener implementation, request lifecycle management, async task handling, fluent configuration via WebHostBuilder, port binding, and error handling strategies. It also provides concrete examples for server startup, graceful shutdown, resource cleanup, security considerations for local-only binding, exception handling patterns, and performance optimization techniques for high-concurrency scenarios.

## Project Structure
The web server is implemented as a small, focused set of components:
- WebHost: manages HttpListener lifecycle, accepts connections, and dispatches requests to the router.
- Router: maps HTTP methods and paths to controller factories, handles static file detection, redirects, and SSE routing.
- Controller: base class providing helpers for rendering responses, JSON serialization, cookies, headers, and body parsing.
- SSEHandler: manages Server-Sent Events connections, heartbeat, and broadcasting.
- WebSecurity: optional IP allow/deny list and code browser utilities.
- Program entry points: demonstrate how to configure and start the web server with WebHostBuilder or direct construction, and how to perform graceful shutdown.

```mermaid
graph TB
subgraph "HTTP Listener"
WH["WebHost<br/>StartAsync / StopAsync"]
L["HttpListener<br/>Prefix: http://localhost:{port}/"]
end
subgraph "Routing"
R["Router<br/>RegisterControllers / HandleRequest"]
CBase["Controller<br/>RenderHtml/Json/Text, Redirect"]
end
subgraph "Realtime"
SSE["SSEHandler<br/>HandleSSERequest / Broadcast"]
end
subgraph "Security"
SEC["WebSecurity<br/>IP Allow/Deny"]
end
subgraph "Entry Points"
PDef["Program (Default)<br/>StartWebServerAsync"]
PFast["Program (Fast)<br/>StartWebServerAsync"]
end
PDef --> WH
PFast --> WH
WH --> L
WH --> R
R --> CBase
R --> SSE
R -. optional .-> SEC
```

**Diagram sources**
- [WebHost.cs:39-120](file://src/SiliconLife.App/Web/WebHost.cs#L39-L120)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)

**Section sources**
- [WebHost.cs:19-178](file://src/SiliconLife.App/Web/WebHost.cs#L19-L178)
- [Router.cs:23-364](file://src/SiliconLife.App/Web/Router.cs#L23-L364)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [WebSecurity.cs:36-306](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L306)
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)

## Core Components
- WebHost
  - Binds to http://localhost:{port}/ using HttpListener.
  - Starts an asynchronous accept loop that awaits GetContextAsync and dispatches each request to a background task.
  - Provides StartAsync, StopAsync, and Dispose for lifecycle control.
  - Uses CancellationTokenSource to coordinate cancellation during shutdown.
- Router
  - Registers controllers by method+path pairs and matches incoming requests.
  - Supports path parameters via {param} placeholders.
  - Handles first-run initialization redirects and help page access before initialization.
  - Delegates SSE requests to SSEHandler when configured.
- Controller
  - Base class with helpers for rendering HTML/JSON/text, setting headers/cookies, reading bodies, and redirecting.
- SSEHandler
  - Manages long-lived SSE connections, heartbeat timer, and broadcast APIs (per user/channel/all).
  - Implements client tracking and safe removal on errors.
- WebSecurity
  - Optional IP allow/deny lists and configuration loading from a dictionary.
  - Code browser utilities for introspection of types marked with attributes.

**Section sources**
- [WebHost.cs:19-178](file://src/SiliconLife.App/Web/WebHost.cs#L19-L178)
- [Router.cs:23-364](file://src/SiliconLife.App/Web/Router.cs#L23-L364)
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)
- [WebSecurity.cs:36-306](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L306)

## Architecture Overview
The server uses a simple layered architecture:
- Transport layer: HttpListener bound to localhost only.
- Dispatch layer: WebHost listens and enqueues request handling tasks.
- Routing layer: Router resolves controller factories and invokes them.
- Response layer: Controllers render responses using helper methods.
- Real-time layer: SSEHandler supports persistent event streams.
- Security layer: WebSecurity can filter clients by IP if enabled.

```mermaid
sequenceDiagram
participant Client as "Client"
participant WH as "WebHost"
participant HL as "HttpListener"
participant RT as "Router"
participant CT as "Controller"
participant SSE as "SSEHandler"
Client->>HL : HTTP Request
HL-->>WH : GetContextAsync()
WH->>RT : HandleRequest(context)
alt Route matches controller
RT->>CT : Instantiate + SetContext + Handle()
CT-->>Client : Render response
else Route matches SSE
RT->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : text/event-stream
else No route
RT-->>Client : 404 Not Found
end
```

**Diagram sources**
- [WebHost.cs:96-144](file://src/SiliconLife.App/Web/WebHost.cs#L96-L144)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)

## Detailed Component Analysis

### WebHost: HTTP Listener and Lifecycle
- Binding and startup
  - Adds prefix http://localhost:{port}/ to HttpListener and starts it.
  - Logs informative messages on start and stop.
- Accept loop
  - Listens asynchronously; on each accepted context, spawns a background task to handle the request.
  - Gracefully exits on OperationCanceledException or HttpListenerException.
- Error handling
  - Wraps request handling in try/catch; returns 500 Internal Server Error if exceptions occur.
- Shutdown
  - Cancels token, waits briefly for listener task, then stops and closes HttpListener.
  - Implements IDisposable to ensure resources are released.

```mermaid
flowchart TD
Start([StartAsync]) --> CheckRunning{"Already running?"}
CheckRunning --> |Yes| End([Return])
CheckRunning --> |No| AddPrefix["Add prefix http://localhost:{port}/"]
AddPrefix --> StartListener["HttpListener.Start()"]
StartListener --> InitCts["Create CancellationTokenSource"]
InitCts --> MarkRunning["Set _isRunning = true"]
MarkRunning --> SpawnLoop["Task.Run(ListenAsync)"]
SpawnLoop --> Ready([Ready])
ListenLoop["ListenAsync"] --> GetCtx["GetContextAsync().WaitAsync(token)"]
GetCtx --> Enqueue["Task.Run(HandleRequestAsync)"]
Enqueue --> ListenLoop
ListenLoop --> |Cancellation| Exit(["Exit loop"])
```

**Diagram sources**
- [WebHost.cs:39-120](file://src/SiliconLife.App/Web/WebHost.cs#L39-L120)

**Section sources**
- [WebHost.cs:39-151](file://src/SiliconLife.App/Web/WebHost.cs#L39-L151)

### Router: Request Matching and First-Run Flow
- Registration
  - RegisterControllers binds multiple endpoints to controller factories with optional HTTP methods.
- Matching
  - Matches exact paths and parameterized routes like /timer-cycles/{timerId}.
- Initialization gating
  - If not initialized, non-help and non-init GET requests are redirected to /init.
  - After initialization, root "/" redirects to "/chat".
- SSE routing
  - Delegates SSE requests to SSEHandler when configured.
- Error responses
  - Returns 404 for unmatched routes and 500 for unhandled exceptions.

```mermaid
flowchart TD
Enter([HandleRequest]) --> Read["Read method and path"]
Read --> InitCheck{"Initialized?"}
InitCheck --> |No & Help| AllowHelp["Allow help pages"]
InitCheck --> |No & Init| AllowInit["Allow init pages"]
InitCheck --> |No & Other| RedirectInit["302 -> /init"]
InitCheck --> |Yes & Root| RedirectChat["302 -> /chat"]
AllowHelp --> Match["MatchRoute(method,path)"]
AllowInit --> Match
RedirectInit --> End
RedirectChat --> End
Match --> Found{"Controller found?"}
Found --> |Yes| Invoke["Instantiate + SetContext + Handle()"]
Found --> |No| NotFound["Send 404"]
Invoke --> End([Done])
NotFound --> End
```

**Diagram sources**
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)

**Section sources**
- [Router.cs:23-364](file://src/SiliconLife.App/Web/Router.cs#L23-L364)

### Controller: Response Helpers
- Rendering
  - RenderHtml, RenderJson, RenderText set status codes, content types, and write bodies.
- Cookies and headers
  - SetCookie sets HttpOnly cookie; SetHeader allows custom headers.
- Body parsing
  - GetRequestBody reads raw body; GetJsonBody<T> deserializes JSON with camelCase policy.
- Utilities
  - Redirect, GetQueryValue, IsAjaxRequest, GetClientIp.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)

### SSEHandler: Real-Time Streaming
- Connection lifecycle
  - Sets content type to text/event-stream and keeps connection alive.
  - Tracks clients and removes them on errors or closure.
- Heartbeat
  - Periodic timer sends heartbeat events to keep connections alive.
- Broadcasting
  - SendToUserAsync, SendToChannelAsync, SendToAllAsync push events to targeted clients.
- History replay
  - SendHistoryAsync serializes chat history and session members for initial payload.

```mermaid
classDiagram
class SSEHandler {
+event OnConnected
+event OnDisconnected
+HandleSSERequest(context, userId, channelId) Task
+SendToUserAsync(userId, eventType, data) Task
+SendToChannelAsync(channelId, eventType, data) Task
+SendToAllAsync(eventType, data) Task
+SendHistoryAsync(client, messages, requestUserId, sessionMembers) Task
+Dispose() void
}
class SSEClient {
+Guid UserId
+Guid? ChannelId
+bool IsClosed
+SendEvent(eventType, data) void
+SendEventAsync(eventType, data) Task
+Close() void
}
SSEHandler --> SSEClient : "manages"
```

**Diagram sources**
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

**Section sources**
- [SSEHandler.cs:26-334](file://src/SiliconLife.App/Web/SSEHandler.cs#L26-L334)

### WebSecurity: IP Filtering and Code Browser
- IP filtering
  - Maintain allowed and denied IP sets; support whitelist/blacklist mode.
  - Load settings from a configuration dictionary.
- Code browser
  - Discover types marked with attributes and expose metadata for inspection.

**Section sources**
- [WebSecurity.cs:36-306](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L306)

### Fluent Configuration Pattern: WebHostBuilder
- UsePort(int) sets the listening port.
- UseRouter(Router) injects a preconfigured router.
- Build() constructs WebHost with defaults if router is null.
- Static CreateBuilder() factory returns a new builder instance.

```mermaid
classDiagram
class WebHostBuilder {
-int _port
-Router? _router
+UsePort(port) WebHostBuilder
+UseRouter(router) WebHostBuilder
+Build() WebHost
}
class WebHost {
+static CreateBuilder() WebHostBuilder
+StartAsync() Task
+StopAsync() Task
+Dispose() void
}
WebHostBuilder --> WebHost : "Build()"
```

**Diagram sources**
- [WebHost.cs:154-178](file://src/SiliconLife.App/Web/WebHost.cs#L154-L178)

**Section sources**
- [WebHost.cs:154-178](file://src/SiliconLife.App/Web/WebHost.cs#L154-L178)

### Startup and Shutdown Examples
- Default application
  - Creates Router, registers controllers, sets first-run callback, constructs WebHost with configured port, starts it, and opens browser.
  - On shutdown, stops and disposes WebHost, then stops core host and unloads plugins.
- Fast application
  - Similar flow with additional tray UI integration and platform-specific behavior.

```mermaid
sequenceDiagram
participant App as "Program.Main"
participant R as "Router"
participant WB as "WebHost"
participant HL as "HttpListener"
App->>R : RegisterControllers()
App->>WB : new WebHost(port, router)
App->>WB : StartAsync()
WB->>HL : Start()
App-->>App : Open browser to http : //localhost : {port}/
Note over App,WB : On exit
App->>WB : StopAsync()
WB->>HL : Stop()/Close()
App->>App : Unload plugins and dispose resources
```

**Diagram sources**
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)
- [WebHost.cs:39-94](file://src/SiliconLife.App/Web/WebHost.cs#L39-L94)

**Section sources**
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)
- [WebHost.cs:39-94](file://src/SiliconLife.App/Web/WebHost.cs#L39-L94)

## Dependency Analysis
- WebHost depends on HttpListener and Router.
- Router depends on Controller factories and optionally SSEHandler.
- Controllers depend on Controller base helpers.
- Entry programs depend on WebHost and Router for lifecycle and routing.

```mermaid
graph LR
ProgramDef["Program (Default)"] --> WebHost
ProgramFast["Program (Fast)"] --> WebHost
WebHost --> Router
Router --> Controller
Router --> SSEHandler
Router -. optional .-> WebSecurity
```

**Diagram sources**
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)
- [WebHost.cs:39-120](file://src/SiliconLife.App/Web/WebHost.cs#L39-L120)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

**Section sources**
- [Program.cs (Default):250-302](file://src/SiliconLife.Default/Program.cs#L250-L302)
- [Program.cs (Fast):350-408](file://src/SiliconLife.Fast/Program.cs#L350-L408)
- [WebHost.cs:39-120](file://src/SiliconLife.App/Web/WebHost.cs#L39-L120)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [SSEHandler.cs:69-109](file://src/SiliconLife.App/Web/SSEHandler.cs#L69-L109)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

## Performance Considerations
- Concurrency model
  - Each accepted request is dispatched to a background task via Task.Run. For high concurrency, consider limiting concurrent handlers using a semaphore or a bounded task scheduler to prevent thread pool saturation.
- I/O efficiency
  - Prefer streaming writes where possible and avoid unnecessary buffering. The current approach writes bytes directly to OutputStream, which is efficient.
- SSE scalability
  - SSEHandler maintains a list of active clients and broadcasts by iterating. For large numbers of clients, consider sharding by channel or using a pub/sub abstraction to reduce iteration overhead.
- CPU-bound work
  - Offload heavy processing to dedicated threads or channels to keep request handlers responsive.
- Resource limits
  - Tune OS-level HttpListener queue sizes and TCP backlog as needed for your environment.
- Logging overhead
  - Ensure logging levels are appropriate for production to minimize I/O contention.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Port binding failures
  - HttpListener may fail due to insufficient privileges or port conflicts. The server logs detailed error messages and suggests running as administrator or reserving the port via netsh.
- Unexpected shutdowns
  - OperationCanceledException or HttpListenerException in the accept loop indicates shutdown or listener issues; verify StopAsync calls and process signals.
- 500 Internal Server Error
  - Exceptions thrown during request handling are caught and returned as 500 responses. Inspect logs for stack traces and message details.
- SSE connection drops
  - Heartbeat timer ensures liveness; check network firewalls and proxies that might drop long-lived connections.
- First-run redirection loops
  - Ensure initialization completes and Router.SetInitialized(true) is called after first-run setup.

**Section sources**
- [WebHost.cs:49-94](file://src/SiliconLife.App/Web/WebHost.cs#L49-L94)
- [Router.cs:238-294](file://src/SiliconLife.App/Web/Router.cs#L238-L294)
- [SSEHandler.cs:42-67](file://src/SiliconLife.App/Web/SSEHandler.cs#L42-L67)

## Conclusion
The web server host provides a lightweight, easy-to-understand HTTP stack based on HttpListener. It offers clear separation between transport, routing, and response rendering, with optional real-time capabilities through SSE. The fluent WebHostBuilder pattern simplifies configuration, while robust error handling and graceful shutdown ensure reliability. For production deployments, apply the performance and security recommendations outlined above.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Considerations for Local-Only Binding
- Localhost binding
  - The server binds to http://localhost:{port}/, restricting access to the local machine. This reduces exposure to external networks.
- IP filtering
  - WebSecurity can enforce allow/deny lists if you extend the server to inspect client IPs and gate access accordingly.
- CORS and headers
  - SSEHandler sets Access-Control-Allow-Origin to "*" for development convenience. Restrict origins in production.
- Authentication and authorization
  - Implement middleware or controller-level checks to validate tokens or sessions before processing sensitive operations.

**Section sources**
- [WebHost.cs:44-47](file://src/SiliconLife.App/Web/WebHost.cs#L44-L47)
- [SSEHandler.cs:71-76](file://src/SiliconLife.App/Web/SSEHandler.cs#L71-L76)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

### Exception Handling Patterns
- Centralized try/catch around request handling returns consistent error responses.
- Log exceptions with contextual information to aid debugging.
- Ensure response objects are closed even in error paths to release resources.

**Section sources**
- [WebHost.cs:122-144](file://src/SiliconLife.App/Web/WebHost.cs#L122-L144)
- [Router.cs:290-294](file://src/SiliconLife.App/Web/Router.cs#L290-L294)

### Concrete Usage Examples (by reference)
- Server startup
  - See program entry points for constructing WebHost and starting it.
- Graceful shutdown
  - See shutdown routines that call StopAsync and Dispose on WebHost before stopping other subsystems.
- Resource cleanup
  - Dispose ensures listener is stopped and closed; SSEHandler disposes timers and closes remaining connections.

**Section sources**
- [Program.cs (Default):223-248](file://src/SiliconLife.Default/Program.cs#L223-L248)
- [Program.cs (Fast):305-348](file://src/SiliconLife.Fast/Program.cs#L305-L348)
- [WebHost.cs:146-151](file://src/SiliconLife.App/Web/WebHost.cs#L146-L151)
- [SSEHandler.cs:243-267](file://src/SiliconLife.App/Web/SSEHandler.cs#L243-L267)
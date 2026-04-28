# Web Hosting Infrastructure

<cite>
**Referenced Files in This Document**
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Security Framework](#security-framework)
9. [Real-Time Communication](#real-time-communication)
10. [Configuration and Integration](#configuration-and-integration)
11. [Monitoring and Observability](#monitoring-and-observability)
12. [Troubleshooting Guide](#troubleshooting-guide)
13. [Conclusion](#conclusion)

## Introduction
This document describes the web hosting infrastructure that powers the HTTP server lifecycle and real-time communication capabilities of the application. It focuses on the WebHost component responsible for initializing the web server, managing connections, and coordinating with the Router for request processing. It also documents the Server-Sent Events (SSE) handler implementation that enables real-time streaming responses and notifications, along with the security framework covering CORS, IP allowlists/blacklists, and request validation. Practical examples demonstrate server configuration, connection management, and integration with the broader application architecture. Performance considerations, scalability aspects, and monitoring capabilities are addressed to support production deployments.

## Project Structure
The web hosting layer resides in the SiliconLife.Default project under the Web folder. The primary components are:
- WebHost: HTTP listener and lifecycle manager
- Router: Route registration and request dispatching
- SSEHandler: Real-time SSE connection and event broadcasting
- WebSecurity: IP allowlist/blacklist and attribute-based metadata
- Controller base class: Shared helpers for rendering and request handling
- Program: Application bootstrap and service wiring
- Controllers: Feature-specific handlers (e.g., ChatController, InitController)
- DefaultConfigData: Server configuration including port and access controls

```mermaid
graph TB
Program["Program.cs<br/>Application bootstrap"] --> WebHost["WebHost.cs<br/>HTTP listener"]
Program --> Router["Router.cs<br/>Route registry"]
Program --> Config["DefaultConfigData.cs<br/>Server config"]
WebHost --> Router
Router --> Controllers["Controllers/*.cs<br/>Feature handlers"]
Router --> SSEHandler["SSEHandler.cs<br/>SSE hub"]
Controllers --> SSEHandler
WebSecurity["WebSecurity.cs<br/>IP allowlist/blacklist"] --> Router
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:32-68](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L68)
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [DefaultConfigData.cs:88-98](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L88-L98)

**Section sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:32-68](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L68)
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [DefaultConfigData.cs:88-98](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L88-L98)

## Core Components
- WebHost: Creates and manages an HttpListener, binds to configured port, handles incoming requests asynchronously, and coordinates with Router for processing. Includes a builder for fluent configuration.
- Router: Registers routes for controllers, matches URLs to controller factories, and delegates to controllers. Also integrates SSE handling via a shared SSEHandler instance.
- SSEHandler: Manages SSE connections, heartbeat maintenance, and targeted broadcasting to users, channels, or all clients. Provides history replay capability for chat.
- WebSecurity: Implements IP allowlist/blacklist enforcement and provides attribute-based metadata for web code browsing.
- Controller: Base class offering helpers for HTML/JSON/text rendering, redirects, cookies, headers, AJAX detection, and client IP extraction.

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [Router.cs:22-329](file://src/SiliconLife.Default/Web/Router.cs#L22-L329)
- [SSEHandler.cs:25-260](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L260)
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

## Architecture Overview
The runtime flow begins in Program, which initializes services, registers controllers, and starts WebHost. WebHost listens for HTTP requests and forwards them to Router. Router resolves the appropriate controller and invokes its Handle method. For SSE endpoints, Router delegates to SSEHandler. Controllers use the base Controller helpers to render responses or redirect. WebSecurity supports IP-based access control during routing.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Program as "Program.cs"
participant Host as "WebHost.cs"
participant Router as "Router.cs"
participant Ctrl as "Controller.cs"
participant SSE as "SSEHandler.cs"
Client->>Program : Start application
Program->>Program : Initialize services and controllers
Program->>Host : StartAsync(port, allowIntranet)
Host->>Host : HttpListener.Start()
Host->>Router : HandleRequest(context)
Router->>Ctrl : Instantiate controller and Handle()
alt SSE endpoint
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : text/event-stream
else Regular endpoint
Ctrl-->>Client : HTML/JSON/redirect
end
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:41-68](file://src/SiliconLife.Default/Web/WebHost.cs#L41-L68)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:33](file://src/SiliconLife.Default/Web/Controller.cs#L33)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### WebHost: HTTP Listener Lifecycle
Responsibilities:
- Configure HttpListener with host binding based on allowIntranet flag
- Start/stop listener with graceful cancellation
- Accept contexts and dispatch to Router
- Centralized logging and error handling

Key behaviors:
- Prefix construction: localhost-only or wildcard binding depending on allowIntranet
- Asynchronous listening loop with cancellation support
- Per-request handling delegated to Router with robust error catching

Operational flow:
- StartAsync validates state, creates HttpListener, adds prefix, starts listener, and spins up the listener task
- StopAsync cancels tasks, waits with timeout, stops and closes listener
- ListenAsync continuously accepts contexts and fires off per-request tasks
- HandleRequestAsync forwards to Router and writes generic 500 on exceptions

**Section sources**
- [WebHost.cs:32-68](file://src/SiliconLife.Default/Web/WebHost.cs#L32-L68)
- [WebHost.cs:99-147](file://src/SiliconLife.Default/Web/WebHost.cs#L99-L147)

### Router: Route Registration and Dispatch
Responsibilities:
- Register controllers for numerous API endpoints and UI routes
- Match incoming requests to registered patterns with parameter extraction
- Delegate to controllers and handle 404/500 responses
- Integrate SSE handling via shared SSEHandler

Routing mechanics:
- Pattern matching supports literal segments and parameter placeholders
- Case-insensitive path comparison with parameter capture
- Static file detection to allow help assets before initialization

Initialization flow:
- RegisterControllers wires all endpoints (dashboard, chat, beings, logs, etc.)
- HandleRequest enforces pre-init restrictions for non-static resources
- HandleSSE delegates to SSEHandler when available

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

### SSEHandler: Real-Time Streaming
Responsibilities:
- Manage SSE connections with heartbeat mechanism
- Broadcast events to users, channels, or all clients
- Provide history replay for chat sessions
- Thread-safe client collection with lock-based synchronization

Core features:
- Heartbeat timer sends periodic "heartbeat" events
- HandleSSERequest establishes SSE stream, sets headers, and maintains connection until closed
- Targeted send APIs: SendToUserAsync, SendToChannelAsync, SendToAllAsync
- History replay via SendHistoryAsync enriches messages with sender names from being manager

Client lifecycle:
- SSEClient encapsulates response and closed state
- Clients are removed on close or heartbeat failures
- Dispose pattern closes all connections and clears collections

**Section sources**
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)
- [SSEHandler.cs:265-325](file://src/SiliconLife.Default/Web/SSEHandler.cs#L265-L325)

### WebSecurity: Access Control and Metadata
Responsibilities:
- IP allowlist/blacklist enforcement with thread-safe operations
- Attribute-based metadata for web code browsing (WebCode, WebRoute, WebHidden)
- Configuration-driven enablement and population of allow/deny lists

IP control logic:
- IsAllowed evaluates deny list first, then applies blacklist/whitelist mode
- Clear and remove operations maintain consistency under lock

Web code browser:
- Reflectively discovers types annotated with WebCode
- Exposes properties and methods excluding hidden ones
- Supports assembly scanning and type retrieval

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)
- [WebSecurity.cs:165-303](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L303)

### Controller Base: Rendering and Helpers
Responsibilities:
- Unified rendering for HTML, JSON, and text responses
- Redirect helpers and cookie management
- Request body parsing and JSON deserialization
- AJAX detection and client IP resolution

Common utilities:
- RenderHtml/RenderJson/RenderText set status, content-type, cache-control, and write payload
- GetQueryValue, GetRequestBody, GetJsonBody for request data access
- SetCookie/GetCookie for session-like persistence
- SetHeader/SetStatusCode for fine-grained response control
- IsAjaxRequest and GetClientIp for client-side and network insights

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

## Dependency Analysis
The system exhibits clear separation of concerns:
- Program orchestrates service registration and startup
- WebHost depends on Router for request processing
- Router depends on controllers and optionally SSEHandler
- Controllers depend on shared services via ServiceLocator
- SSEHandler depends on ServiceLocator for chat history enrichment
- WebSecurity is consulted by Router for access decisions

```mermaid
graph LR
Program["Program.cs"] --> WebHost["WebHost.cs"]
Program --> Router["Router.cs"]
Program --> Config["DefaultConfigData.cs"]
WebHost --> Router
Router --> Controllers["Controllers/*.cs"]
Router --> SSEHandler["SSEHandler.cs"]
Controllers --> ServiceLocator["ServiceLocator (via Program)"]
SSEHandler --> ServiceLocator
WebSecurity["WebSecurity.cs"] --> Router
```

**Diagram sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:23](file://src/SiliconLife.Default/Web/WebHost.cs#L23)
- [Router.cs:26](file://src/SiliconLife.Default/Web/Router.cs#L26)
- [SSEHandler.cs:185-186](file://src/SiliconLife.Default/Web/SSEHandler.cs#L185-L186)
- [WebSecurity.cs:34](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34)

**Section sources**
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [WebHost.cs:23](file://src/SiliconLife.Default/Web/WebHost.cs#L23)
- [Router.cs:26](file://src/SiliconLife.Default/Web/Router.cs#L26)
- [SSEHandler.cs:185-186](file://src/SiliconLife.Default/Web/SSEHandler.cs#L185-L186)
- [WebSecurity.cs:34](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34)

## Performance Considerations
- Concurrency model: WebHost spawns a new task per request after accepting the context, enabling concurrent processing without blocking the listener loop.
- SSE scalability: Heartbeat timer and per-client event sending occur under locks; avoid heavy synchronous work inside SSE event handlers to prevent contention.
- Router pattern matching: Linear scan over registered routes; keep route count reasonable and leverage parameterized routes to minimize ambiguity.
- Static file handling: Router distinguishes static extensions to allow early asset delivery, reducing unnecessary controller overhead.
- Logging overhead: Extensive logging is present; tune log levels in production to reduce I/O impact.

[No sources needed since this section provides general guidance]

## Security Framework
- CORS: SSEHandler sets Access-Control-Allow-Origin to "*" for SSE responses, enabling cross-origin streaming. Consider scoping this to trusted origins in production.
- IP allowlist/blacklist: WebSecurity exposes configurable allow/deny lists. Router does not enforce IP checks directly; integrate IP filtering at the OS level or reverse proxy for stricter controls.
- Request validation: Controllers provide helpers for extracting and validating request data (e.g., GetJsonBody). Additional validation should be applied in controllers for critical endpoints.
- Authentication: No explicit authentication middleware is present in the web layer. Consider integrating authentication at the reverse proxy or adding middleware to enforce session-based or token-based authentication.

**Section sources**
- [SSEHandler.cs:74](file://src/SiliconLife.Default/Web/SSEHandler.cs#L74)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)
- [Controller.cs:94-109](file://src/SiliconLife.Default/Web/Controller.cs#L94-L109)

## Real-Time Communication
SSE implementation details:
- Connection establishment: HandleSSERequest sets SSE headers, writes initial "connected" comment, and keeps the stream alive
- Broadcasting: SendToUserAsync, SendToChannelAsync, and SendToAllAsync iterate over clients and send events
- History replay: SendHistoryAsync enriches chat messages with sender names from the being manager and sends a "history" event
- Heartbeat: Periodic "heartbeat" events ensure liveness and automatic cleanup of dead connections

```mermaid
sequenceDiagram
participant Client as "Browser Client"
participant Router as "Router.cs"
participant SSE as "SSEHandler.cs"
participant Services as "ServiceLocator"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>SSE : HandleSSERequest(context, userId, channelId)
SSE->>SSE : Set SSE headers and write " : connected"
SSE->>Services : Resolve being manager for history
Services-->>SSE : Being manager instance
SSE->>Client : "history" event with enriched messages
loop Heartbeat
SSE->>Client : "heartbeat" event
end
Client-->>SSE : Close connection
SSE->>SSE : Remove client and cleanup
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)

**Section sources**
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [SSEHandler.cs:120-181](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L181)
- [SSEHandler.cs:183-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L183-L214)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

## Configuration and Integration
Server configuration:
- Port and intranet access are controlled via DefaultConfigData (WebPort, AllowIntranet)
- Program reads configuration, initializes services, and starts WebHost with these settings

Integration points:
- Program registers Router, SSEHandler, and other services in ServiceLocator
- Router.SetOnFirstInit triggers initialization flow and creates the curator being
- Router.RegisterControllers wires all endpoints during startup

Example configuration keys:
- WebPort: HTTP server port (default 8080)
- AllowIntranet: Enable wildcard binding for intranet access
- DataDirectory: Base path for application data
- Language: Localization selection

**Section sources**
- [DefaultConfigData.cs:88-98](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L88-L98)
- [Program.cs:190-245](file://src/SiliconLife.Default/Program.cs#L190-L245)
- [Router.cs:144-148](file://src/SiliconLife.Default/Web/Router.cs#L144-L148)
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

## Monitoring and Observability
Logging:
- WebHost logs start/stop and request acceptance
- Router logs route matches and errors
- SSEHandler logs connect/disconnect and heartbeat activity
- Program logs initialization and shutdown sequences

Recommendations:
- Adjust log levels in production to reduce noise
- Add structured telemetry for request latency, SSE client counts, and error rates
- Instrument Router route matching and controller execution times

**Section sources**
- [WebHost.cs:46-67](file://src/SiliconLife.Default/Web/WebHost.cs#L46-L67)
- [Router.cs:24-26](file://src/SiliconLife.Default/Web/Router.cs#L24-L26)
- [SSEHandler.cs:83-117](file://src/SiliconLife.Default/Web/SSEHandler.cs#L83-L117)
- [Program.cs:44](file://src/SiliconLife.Default/Program.cs#L44)

## Troubleshooting Guide
Common issues and resolutions:
- Port binding failures: Ensure administrative privileges or reserve the port using OS tools; WebHost catches HttpListenerException and suggests remedies
- Graceful shutdown delays: StopAsync waits with timeout; verify tasks complete or cancel appropriately
- SSE connection drops: Heartbeat removes dead clients; inspect client-side network and firewall policies
- 404 responses: Verify Router.RegisterControllers includes the intended route; check pattern matching and parameter capture
- Initialization redirect loops: Router enforces pre-init redirection for non-static resources; ensure POST to /init completes successfully

**Section sources**
- [WebHost.cs:51-60](file://src/SiliconLife.Default/Web/WebHost.cs#L51-L60)
- [WebHost.cs:70-97](file://src/SiliconLife.Default/Web/WebHost.cs#L70-L97)
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [Router.cs:216-225](file://src/SiliconLife.Default/Web/Router.cs#L216-L225)
- [InitController.cs:438-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L438-L441)

## Conclusion
The web hosting infrastructure provides a lightweight, extensible foundation for HTTP request processing and real-time communication. WebHost offers straightforward lifecycle management, Router delivers flexible routing and SSE integration, and SSEHandler enables scalable server-to-client streaming. Security is primarily enforced at the OS/proxy layer with IP allowlists available. With proper configuration, monitoring, and optional authentication middleware, this architecture supports both development and production scenarios.
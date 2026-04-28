# Routing System

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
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
This document provides comprehensive documentation for the Router component that serves as the central request dispatcher for the Silicon Life Collective web application. The Router manages route registration, pattern matching, parameter extraction, and integrates with Server-Sent Events (SSE) for real-time communication. It also handles initialization state management, redirecting unauthenticated users to the setup wizard during first-run configuration.

## Project Structure
The routing system is implemented within the web layer of the Silicon Life Default project. Key components include:
- Router: Central dispatcher that registers routes and matches incoming requests
- Controller: Base class for all web controllers with common HTTP utilities
- SSEHandler: Manages Server-Sent Events connections and broadcasting
- WebHost: HTTP listener that delegates requests to the Router
- WebSecurity: Security attributes and IP filtering utilities
- Controllers: Feature-specific controllers (Dashboard, Init, Chat, Project, Memory, etc.)

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Central Dispatcher"]
ControllerBase["Controller<br/>Base Controller"]
SSEHandler["SSEHandler<br/>Real-time Events"]
WebHost["WebHost<br/>HTTP Listener"]
WebSecurity["WebSecurity<br/>Security Utilities"]
end
subgraph "Controllers"
DashboardCtrl["DashboardController"]
InitCtrl["InitController"]
ChatCtrl["ChatController"]
ProjectCtrl["ProjectController"]
MemoryCtrl["MemoryController"]
end
WebHost --> Router
Router --> ControllerBase
ControllerBase --> DashboardCtrl
ControllerBase --> InitCtrl
ControllerBase --> ChatCtrl
ControllerBase --> ProjectCtrl
ControllerBase --> MemoryCtrl
Router --> SSEHandler
WebSecurity --> Router
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)
- [WebHost.cs:19-182](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L182)

**Section sources**
- [Router.cs:1-330](file://src/SiliconLife.Default/Web/Router.cs#L1-L330)
- [Controller.cs:1-162](file://src/SiliconLife.Default/Web/Controller.cs#L1-L162)
- [SSEHandler.cs:1-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L1-L326)
- [WebHost.cs:1-182](file://src/SiliconLife.Default/Web/WebHost.cs#L1-L182)

## Core Components
The routing system consists of several core components working together to handle HTTP requests efficiently:

### Router Component
The Router maintains a dictionary mapping HTTP method and URL patterns to controller factories. It supports:
- Route registration with HTTP method specification
- Parameterized routes using curly braces for wildcard parameters
- Case-insensitive path matching for static resources
- Initialization state management with redirect logic
- SSE integration for real-time communication

### Controller Base Class
The Controller base class provides common HTTP utilities:
- Response rendering helpers (HTML, JSON, text)
- Request parsing utilities (query strings, JSON bodies)
- Cookie management and header manipulation
- AJAX detection and client IP extraction
- Parameter access for route-matched controllers

### SSE Handler
The SSEHandler manages persistent connections for real-time updates:
- Client connection lifecycle management
- Heartbeat mechanisms and automatic cleanup
- Event broadcasting to specific users or channels
- Thread-safe client collection management

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Architecture Overview
The routing architecture follows a layered approach with clear separation of concerns:

```mermaid
sequenceDiagram
participant Client as "Client Browser"
participant WebHost as "WebHost"
participant Router as "Router"
participant Controller as "Controller Factory"
participant SSE as "SSEHandler"
Client->>WebHost : HTTP Request
WebHost->>Router : HandleRequest(context)
alt First Run & Uninitialized
Router->>Router : Check initialization state
Router->>Client : 302 Redirect to /init
else Initialized & Normal Request
Router->>Router : MatchRoute(path, method)
alt Route Found
Router->>Controller : Create controller instance
Controller->>Controller : SetContext(parameters)
Controller->>Controller : Handle()
Controller->>Client : Render response
else No Route Match
Router->>Client : 404 Not Found
end
end
alt SSE Request
Router->>SSE : HandleSSE(context, userId, channelId)
SSE->>Client : Server-Sent Events
end
```

**Diagram sources**
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### Route Registration Mechanism
The Router implements a flexible route registration system that maps URL patterns to controller factories with HTTP method specificity:

```mermaid
classDiagram
class Router {
-Dictionary~string, Func~Controller~~ controllers
-SSEHandler sharedSSEHandler
-bool isInitialized
-Action~string~ onFirstInit
+RegisterControllers() void
+RegisterController(factory, basePath) void
+RegisterController(factory, basePath, method) void
+HandleRequest(context) Task
+HandleSSE(context, userId, channelId) Task
+SetInitialized(initialized) void
+NotifyInitialized(curatorName) void
+SetSharedSSEHandler(handler) void
}
class Controller {
#HttpListenerContext Context
#Dictionary~string, string~ Parameters
+Handle() void
+RenderHtml(html, statusCode) void
+RenderJson(data, statusCode) void
+RenderText(text, contentType, statusCode) void
+Redirect(location, statusCode) void
+GetQueryValue(key, defaultValue) string
+GetRequestBody() string
+GetJsonBody~T~() T
+SetCookie(name, value, expires) void
+GetCookie(name) string
+SetHeader(name, value) void
+SetStatusCode(statusCode) void
+IsAjaxRequest() bool
+GetClientIp() string
}
Router --> Controller : "creates instances"
```

**Diagram sources**
- [Router.cs:22-189](file://src/SiliconLife.Default/Web/Router.cs#L22-L189)
- [Controller.cs:20-151](file://src/SiliconLife.Default/Web/Controller.cs#L20-L151)

The route registration process supports:
- **HTTP Method Specificity**: Routes can be registered for specific HTTP methods (GET, POST, etc.)
- **Parameterized Patterns**: Wildcard parameters using curly brace syntax (e.g., `{id}`, `{timerId}`)
- **Static File Detection**: Automatic recognition of static file extensions for caching
- **Initialization Management**: Redirect logic for first-run setup

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:180-189](file://src/SiliconLife.Default/Web/Router.cs#L180-L189)

### Route Matching Algorithm
The route matching algorithm implements a sophisticated pattern-matching system:

```mermaid
flowchart TD
Start([Request Received]) --> Parse["Parse URL & Method"]
Parse --> CheckInit{"Is Initialized?"}
CheckInit --> |No & Not Help| CheckStatic{"Is Static File?"}
CheckInit --> |Yes| MatchRoute["MatchRoute Pattern"]
CheckStatic --> |Yes| Continue["Continue Processing"]
CheckStatic --> |No| RedirectInit["302 Redirect to /init"]
MatchRoute --> PatternLoop["Iterate Registered Routes"]
PatternLoop --> CheckMethod{"Method Matches?"}
CheckMethod --> |No| NextRoute["Next Route"]
CheckMethod --> |Yes| ComparePattern["Compare Pattern vs Path"]
ComparePattern --> CheckWildcard{"Contains Wildcards?"}
CheckWildcard --> |Yes| ExtractParams["Extract Parameter Values"]
CheckWildcard --> |No| ExactMatch["Exact String Match"]
ExtractParams --> MatchFound["Route Matched"]
ExactMatch --> MatchFound
NextRoute --> PatternLoop
MatchFound --> CreateController["Create Controller Instance"]
RedirectInit --> End([Complete])
Continue --> CreateController
CreateController --> End
```

**Diagram sources**
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

The matching algorithm features:
- **Case-Insensitive Path Comparison**: Non-parameter segments use case-insensitive comparison
- **Wildcard Parameter Extraction**: Curly-brace parameters are extracted and URI-decoded
- **Hierarchical Pattern Matching**: Route patterns are split by '/' and compared segment by segment
- **Parameter Dictionary Generation**: Extracted parameters are stored for controller use

**Section sources**
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

### Initialization State Management
The Router implements sophisticated initialization state management for first-run configuration:

```mermaid
stateDiagram-v2
[*] --> Uninitialized
Uninitialized --> HelpPages : Access Help
Uninitialized --> RedirectToInit : Any Other Request
RedirectToInit --> HelpPages : Access Help
HelpPages --> RedirectedToInit : Non-POST Request
RedirectedToInit --> Initialized : POST /init
Initialized --> NormalOperation : Access Any Route
NormalOperation --> RedirectToChat : Access /init
NormalOperation --> RedirectToChat : Access Root /
NormalOperation --> NormalOperation : Valid Route
```

**Diagram sources**
- [Router.cs:213-241](file://src/SiliconLife.Default/Web/Router.cs#L213-L241)

The initialization flow includes:
- **Help Page Accessibility**: Help routes remain accessible during initialization
- **Static File Bypass**: Static file requests bypass initialization checks
- **POST Request Allowance**: POST requests to initialization routes are permitted
- **Automatic Redirects**: Unauthenticated users are redirected appropriately

**Section sources**
- [Router.cs:213-241](file://src/SiliconLife.Default/Web/Router.cs#L213-L241)

### SSE Integration
The Router integrates seamlessly with Server-Sent Events for real-time communication:

```mermaid
sequenceDiagram
participant Client as "Client Browser"
participant Router as "Router"
participant SSEHandler as "SSEHandler"
participant Provider as "IM Provider"
Client->>Router : GET /api/chat/stream?channelId={id}
Router->>SSEHandler : HandleSSE(context, userId, channelId)
SSEHandler->>Client : Establish SSE Connection
SSEHandler->>Client : Send Heartbeat Events
Provider->>SSEHandler : New Message Available
SSEHandler->>Client : Send Message Event
Client->>Router : POST /api/chat/stop
Router->>Provider : Stop Thinking Request
Provider->>SSEHandler : Stream Stopped Event
SSEHandler->>Client : Send Stop Event
```

**Diagram sources**
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

The SSE integration provides:
- **Shared Handler Pattern**: Single SSEHandler instance manages all connections
- **User and Channel Targeting**: Events can be sent to specific users or channels
- **Automatic Cleanup**: Heartbeat monitoring and connection cleanup
- **Thread Safety**: Lock-based client collection management

**Section sources**
- [Router.cs:175-202](file://src/SiliconLife.Default/Web/Router.cs#L175-L202)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

### Controller Implementation Patterns
Controllers implement a consistent pattern for handling different request types:

```mermaid
classDiagram
class DashboardController {
+Handle() void
-Index() void
-GetStats() void
-GetMetrics() void
}
class InitController {
+Handle() void
-ShowForm() void
-HandlePost() void
-HandleBrowse() void
}
class ChatController {
+Handle() void
-Index() void
-HandleSSE() void
-SendMessage() void
-StopThinking() void
-UploadFile() void
}
class ProjectController {
+Handle() void
-Index() void
-GetList() void
-CreateProject() void
-ListProjectTasks() void
}
class MemoryController {
+Handle() void
-Index() void
-GetList() void
-GetDetail() void
-Search() void
}
Controller <|-- DashboardController
Controller <|-- InitController
Controller <|-- ChatController
Controller <|-- ProjectController
Controller <|-- MemoryController
```

**Diagram sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [InitController.cs:23-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L441)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [MemoryController.cs:17-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L53)

**Section sources**
- [DashboardController.cs:1-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L1-L93)
- [InitController.cs:1-1241](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L1-L1241)
- [ChatController.cs:1-885](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L1-L885)
- [ProjectController.cs:1-200](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L1-L200)
- [MemoryController.cs:1-200](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L1-L200)

## Dependency Analysis
The routing system exhibits clean dependency relationships with minimal coupling:

```mermaid
graph TB
Router["Router"] --> Controller["Controller Base"]
Router --> SSEHandler["SSEHandler"]
Router --> WebHost["WebHost"]
Router --> WebSecurity["WebSecurity"]
Controller --> ServiceLocator["ServiceLocator"]
Controller --> Config["Config"]
Controller --> LocalizationManager["LocalizationManager"]
SSEHandler --> ServiceLocator
SSEHandler --> ChatSystem["ChatSystem"]
WebHost --> Router
WebHost --> HttpListener["HttpListener"]
InitController --> Router
ChatController --> Router
ProjectController --> Router
MemoryController --> Router
```

**Diagram sources**
- [Router.cs:24-28](file://src/SiliconLife.Default/Web/Router.cs#L24-L28)
- [Controller.cs:25-31](file://src/SiliconLife.Default/Web/Controller.cs#L25-L31)
- [SSEHandler.cs:27-31](file://src/SiliconLife.Default/Web/SSEHandler.cs#L27-L31)
- [WebHost.cs:22-28](file://src/SiliconLife.Default/Web/WebHost.cs#L22-L28)

Key dependency characteristics:
- **Loose Coupling**: Controllers depend only on the Controller base class
- **Service Locator Pattern**: Controllers access services through ServiceLocator
- **Minimal External Dependencies**: Router depends primarily on System.Net and logging infrastructure
- **Thread Safety**: SSEHandler implements proper synchronization for concurrent access

**Section sources**
- [Router.cs:24-28](file://src/SiliconLife.Default/Web/Router.cs#L24-L28)
- [Controller.cs:25-31](file://src/SiliconLife.Default/Web/Controller.cs#L25-L31)
- [SSEHandler.cs:27-31](file://src/SiliconLife.Default/Web/SSEHandler.cs#L27-L31)

## Performance Considerations
The routing system is designed for optimal performance through several mechanisms:

### Route Matching Efficiency
- **Dictionary Lookup**: Route registration uses a dictionary for O(1) lookup performance
- **Early Termination**: Pattern matching stops as soon as a mismatch is found
- **Method Filtering**: Initial method prefix filtering reduces candidate routes

### Memory Management
- **Parameter Reuse**: Parameter dictionaries are created per request and disposed promptly
- **String Interning**: Route patterns are stored as constants to minimize memory allocation
- **Client Collection**: SSE client lists use efficient collection types with proper disposal

### Concurrency Handling
- **Lock-Free Operations**: Most operations are lock-free for high-throughput scenarios
- **Thread-Safe Collections**: SSE client management uses proper synchronization
- **Asynchronous Processing**: All request handling is asynchronous to prevent blocking

## Troubleshooting Guide

### Common Route Issues
**Problem**: Routes not matching parameterized URLs
- **Cause**: Parameter names in route patterns don't match actual URL segments
- **Solution**: Verify parameter names in route registration match URL structure
- **Example**: `/api/projects/{id}/tasks` requires an `id` parameter in the URL

**Problem**: Case-sensitive route failures
- **Cause**: Route patterns use mixed case but URL uses different case
- **Solution**: Route matching is case-insensitive for non-parameter segments
- **Note**: Parameter values preserve original casing

**Problem**: 404 errors for existing routes
- **Cause**: Incorrect HTTP method or missing route registration
- **Solution**: Check route registration includes correct HTTP method
- **Verification**: Use Router.RegisterControllers() to ensure all routes are registered

### Initialization Problems
**Problem**: Users stuck in initialization loop
- **Cause**: POST requests to /init not properly handled
- **Solution**: Ensure POST requests to /init are processed by InitController
- **Debugging**: Check Router._isInitialized flag state

**Problem**: Help pages inaccessible during initialization
- **Cause**: Help route logic not properly implemented
- **Solution**: Verify help route patterns in Router.HandleRequest()

### SSE Connection Issues
**Problem**: Clients not receiving events
- **Cause**: SSEHandler not properly configured or disposed
- **Solution**: Ensure Router.SetSharedSSEHandler() is called during startup
- **Monitoring**: Check SSEHandler.ClientCount property for active connections

**Problem**: Heartbeat failures
- **Cause**: Network timeouts or client disconnections
- **Solution**: Verify heartbeat timer configuration and client-side event handling
- **Debugging**: Monitor SSEHandler.OnDisconnected events

**Section sources**
- [Router.cs:213-260](file://src/SiliconLife.Default/Web/Router.cs#L213-L260)
- [SSEHandler.cs:41-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L108)

## Conclusion
The Router component provides a robust, extensible foundation for the Silicon Life Collective web application's routing system. Its design emphasizes flexibility, performance, and maintainability through:

- **Clean Architecture**: Separation of concerns between routing, controllers, and SSE handling
- **Flexible Pattern Matching**: Support for parameterized routes with wildcard extraction
- **Initialization Management**: Sophisticated state handling for first-run configuration
- **Real-time Communication**: Seamless integration with Server-Sent Events
- **Security Considerations**: Built-in IP filtering and security attributes

The system demonstrates excellent engineering practices with proper error handling, thread safety, and performance optimization. The modular design allows for easy extension and maintenance as the application evolves.
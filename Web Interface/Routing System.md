# Routing System

<cite>
**Referenced Files in This Document**
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [WebHost.cs](file://src/SiliconLife.Default/Web/WebHost.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [HelpController.cs](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs)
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
This document provides comprehensive documentation for the routing system that powers URL pattern matching and controller dispatch in Silicon Life Collective. It explains the Router class architecture, route registration mechanism, pattern matching algorithm, HTTP method-based routing, parameter extraction from URL segments, and the controller factory pattern. It also documents the integration with HttpListener, static file handling, and initialization state management, along with route precedence, wildcard patterns, and error handling for unmatched routes.

## Project Structure
The routing system is implemented within the SiliconLife.Default.Web namespace and consists of:
- Router: Central routing engine that registers routes and dispatches requests to controllers
- Controller: Base class for all web controllers with common rendering and request helpers
- WebHost: HTTP listener wrapper that integrates Router with System.Net.HttpListener
- SSEHandler: Server-Sent Events handler for real-time streaming
- Program: Application entry point that initializes Router and WebHost

```mermaid
graph TB
Program["Program.cs<br/>Application entry point"] --> WebHost["WebHost.cs<br/>HTTP Listener wrapper"]
WebHost --> Router["Router.cs<br/>Route registry and dispatcher"]
Router --> Controller["Controller.cs<br/>Base controller"]
Router --> Controllers["Controllers/*<br/>Concrete controllers"]
Router --> SSEHandler["SSEHandler.cs<br/>Server-Sent Events"]
```

**Diagram sources**
- [Program.cs:182-237](file://src/SiliconLife.Default/Program.cs#L182-L237)
- [WebHost.cs:19-68](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L68)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

**Section sources**
- [Program.cs:182-237](file://src/SiliconLife.Default/Program.cs#L182-L237)
- [WebHost.cs:19-68](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L68)
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Core Components
This section covers the primary building blocks of the routing system.

### Router
The Router class maintains a dictionary of registered routes keyed by HTTP method and base path, with controller factory delegates as values. It provides:
- Route registration via RegisterController with optional HTTP method
- Pattern matching against URL paths with parameter extraction
- Request dispatch to controllers with parameter binding
- Initialization state management and redirect logic
- SSE handler integration for real-time streaming

Key capabilities:
- HTTP method-based routing (GET, POST, etc.)
- Parameter extraction from URL segments using curly brace patterns
- Static file detection for bypassing initialization checks
- Initialization-aware routing with redirect to /init or /chat
- Error handling with 404 and 500 responses

**Section sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)

### Controller
The Controller base class provides:
- Access to HttpListenerContext, Request, Response, and extracted parameters
- Rendering helpers for HTML, JSON, text, and redirects
- Request body parsing for JSON and form data
- Cookie and header manipulation utilities
- Client IP detection and AJAX request identification

Each controller inherits from Controller and implements Handle() to process requests based on the current URL path.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### WebHost
The WebHost class wraps System.Net.HttpListener to:
- Start/stop the HTTP server with configurable port and intranet access
- Accept incoming requests and delegate to Router.HandleRequest
- Handle exceptions and send standardized error responses
- Manage lifecycle with cancellation tokens and graceful shutdown

**Section sources**
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)

### SSEHandler
The SSEHandler manages Server-Sent Events connections:
- Maintains a collection of SSEClient instances
- Sends periodic heartbeat events
- Routes messages to specific users or channels
- Provides history replay for new connections

**Section sources**
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

## Architecture Overview
The routing architecture follows a layered pattern:
- Program initializes services, Router, and WebHost
- WebHost accepts HTTP requests and forwards them to Router
- Router matches routes by HTTP method and path pattern
- Router resolves controller factory and creates controller instance
- Controller processes request and renders response
- SSEHandler manages real-time streaming for compatible endpoints

```mermaid
sequenceDiagram
participant Client as "Client Browser"
participant WebHost as "WebHost"
participant Router as "Router"
participant Controller as "Controller"
participant SSE as "SSEHandler"
Client->>WebHost : HTTP Request
WebHost->>Router : HandleRequest(context)
Router->>Router : MatchRoute(path, method)
alt Route found
Router->>Controller : controllerFactory()
Controller->>Controller : SetContext(context, parameters)
Controller->>Controller : Handle()
alt SSE endpoint
Controller->>SSE : HandleSSE(context, userId, channelId)
SSE-->>Controller : Streaming events
end
Controller-->>Client : Response
else No route match
Router->>Router : Send404(response)
Router-->>Client : 404 Not Found
end
```

**Diagram sources**
- [Program.cs:182-237](file://src/SiliconLife.Default/Program.cs#L182-L237)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### Router Class Architecture
The Router class implements a compact but powerful routing engine:

#### Route Registration Mechanism
Routes are registered using RegisterController with:
- Controller factory delegate (Func<Controller>)
- Base path pattern (supports parameter placeholders like {id})
- HTTP method (defaults to GET)

Registration occurs during application startup via RegisterControllers(), which defines all major endpoints.

#### Pattern Matching Algorithm
The pattern matching process:
1. Filters routes by HTTP method prefix
2. Splits pattern and path into segments
3. Compares segment lengths and individual segments
4. Extracts parameters from curly brace patterns
5. Returns controller factory and parameter dictionary

```mermaid
flowchart TD
Start(["HandleRequest"]) --> CheckInit["Check initialization state"]
CheckInit --> MethodPath["Extract method and path"]
MethodPath --> MatchRoute["MatchRoute(path, method)"]
MatchRoute --> IterateRoutes["Iterate registered routes"]
IterateRoutes --> CheckMethod{"Route starts with method?"}
CheckMethod --> |No| NextRoute["Next route"]
CheckMethod --> |Yes| ExtractPattern["Extract pattern after method prefix"]
ExtractPattern --> CompareSegments["Compare segment counts"]
CompareSegments --> SameLength{"Same length?"}
SameLength --> |No| NextRoute
SameLength --> |Yes| CheckSegments["Check each segment"]
CheckSegments --> ParamSeg{"Segment is parameter?"}
ParamSeg --> |Yes| ExtractParam["Extract parameter value"]
ParamSeg --> |No| ExactMatch{"Exact match?"}
ExactMatch --> |No| NextRoute
ExactMatch --> |Yes| MatchFound["Match found"]
NextRoute --> IterateRoutes
MatchFound --> CreateController["controllerFactory()"]
CreateController --> SetContext["SetContext(context, parameters)"]
SetContext --> Dispatch["controller.Handle()"]
Dispatch --> End(["Response sent"])
```

**Diagram sources**
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

#### HTTP Method-Based Routing
The router supports multiple HTTP methods per route by registering separate entries. For example, chat endpoints include both GET and POST registrations for the same base path.

#### Parameter Extraction
Parameters are extracted from URL segments using curly brace patterns:
- Pattern: `/api/projects/{id}/work-notes/{pageNumber}`
- Path: `/api/projects/123/work-notes/456`
- Parameters: `{id: "123", pageNumber: "456"}`

#### Controller Factory Pattern
Controllers are created via factory delegates registered during initialization, enabling dependency injection and lazy instantiation.

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:180-189](file://src/SiliconLife.Default/Web/Router.cs#L180-L189)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)

### Route Registration Process
The RegisterControllers() method establishes all major endpoints:

#### Dashboard Endpoints
- `/dashboard` - Main dashboard page
- `/api/dashboard/stats` - Statistics API
- `/api/dashboard/metrics` - Metrics API

#### Chat Endpoints
- `/chat` - Chat interface
- `/api/chat/stream` - Server-Sent Events stream
- `/api/chat/conversations` - Conversation list
- `/api/chat/messages` - Messages API
- `/api/chat/history` - Chat history
- `/api/chat/send` - Send message (POST)
- `/api/chat/stop` - Stop AI thinking (POST)
- `/api/chat/upload` - File upload (POST)

#### Beings Endpoints
- `/beings` - Beings management
- `/beings/soul` - Soul editor
- `/beings/ai-config` - AI configuration
- `/api/beings/list` - List beings
- `/api/beings/detail` - Being detail
- `/api/beings/soul/save` - Save soul (POST)
- `/api/beings/ai-config/save` - Save AI config (POST)
- `/api/beings/ai-config/models` - Available models

#### Timers Endpoints
- `/timers` - Timer management
- `/api/timers/list` - List timers
- `/timer-executions/{timerId}` - Timer executions
- `/api/timer-executions/list` - Execution list
- `/timer-execution/{executionId}` - Specific execution
- `/api/timer-execution/messages` - Execution messages

#### Tasks Endpoints
- `/tasks` - Task management
- `/api/tasks/list` - List tasks

#### Permissions Endpoints
- `/permissions` - Permission management
- `/api/permissions/list` - List permissions
- `/api/permissions/save` - Save permissions (POST)

#### Logs Endpoints
- `/logs` - Logs interface
- `/api/logs/list` - List logs
- `/api/logs/beings` - Logs by being
- `/api/logs/levels` - Log levels

#### Audit Endpoints
- `/audit` - Audit interface
- `/api/audit/list` - Audit log list
- `/api/audit/summary` - Audit summary
- `/api/audit/trend` - Audit trend
- `/api/audit/export` - Export audit data

#### Config Endpoints
- `/config` - Configuration page
- `/config/save` - Save config (POST)
- `/config/aioptions` - AI options (GET)

#### Memory Endpoints
- `/memory` - Memory interface
- `/api/memory/list` - List memories
- `/api/memory/detail/{id}` - Memory detail
- `/api/memory/stats` - Memory statistics
- `/api/memory/search` - Search memories
- `/api/memory/beings` - Memories by being
- `/api/memory/timeline-html` - Timeline HTML
- `/api/memory/trace/{id}` - Memory trace

#### Work Notes Endpoints
- `/work-notes` - Work notes interface
- `/api/work-notes/list` - List work notes
- `/api/work-notes/read` - Read work note
- `/api/work-notes/directory` - Directory listing
- `/api/work-notes/search` - Search work notes
- `/api/work-notes/create` - Create note (POST)
- `/api/work-notes/update` - Update note (POST)
- `/api/work-notes/delete` - Delete note (POST)

#### Knowledge Endpoints
- `/knowledge` - Knowledge graph
- `/api/knowledge/graph` - Knowledge graph data

#### Projects Endpoints
- `/project` - Projects interface
- `/project/{id}/work-notes` - Project work notes
- `/project/{id}/tasks` - Project tasks
- `/api/projects/list` - List projects
- `/api/projects/create` - Create project (POST)
- `/api/projects/{id}/archive` - Archive project (POST)
- `/api/projects/{id}/restore` - Restore project (POST)
- `/api/projects/{id}/destroy` - Destroy project (POST)
- `/api/projects/detail` - Project detail
- `/api/projects/update` - Update project (POST)
- `/api/projects/assign` - Assign being (POST)
- `/api/projects/remove` - Remove being (POST)
- `/api/projects/{id}/work-notes/list` - List project work notes
- `/api/projects/{id}/work-notes/read` - Read project work note
- `/api/projects/{id}/work-notes/create` - Create project work note (POST)
- `/api/projects/{id}/work-notes/update` - Update project work note (POST)
- `/api/projects/{id}/work-notes/delete` - Delete project work note (POST)
- `/api/projects/{id}/tasks/list` - List project tasks
- `/api/projects/{id}/tasks/create` - Create project task (POST)
- `/api/projects/{id}/tasks/update` - Update project task (POST)
- `/api/projects/{id}/tasks/delete` - Delete project task (POST)
- `/api/projects/{id}/tasks/assign` - Assign project task (POST)
- `/api/projects/{id}/tasks/remove-assignee` - Remove assignee (POST)
- `/api/projects/{id}/tasks/complete` - Complete task (POST)
- `/api/projects/{id}/tasks/fail` - Fail task (POST)
- `/api/projects/{id}/tasks/cancel` - Cancel task (POST)

#### Executors Endpoints
- `/executor` - Executor interface

#### Code Browser Endpoints
- `/code` - Code browser
- `/api/code/hover` - Hover information (GET/POST)
- `/api/code/register` - Register code (POST)
- `/api/code/update` - Update code (POST)
- `/api/code/unregister` - Unregister code (POST)

#### Permission Request Endpoints
- `/permission/request` - Request permission
- `/permission/check` - Check permission
- `/permission/respond` - Respond to permission

#### About and Help Endpoints
- `/about` - About page
- `/help` - Help index
- `/help/index` - Help index
- `/help/{topic}` - Help topic
- `/api/help/search` - Search help topics

#### Initialization Endpoints
- `/init` - First-time initialization (GET/POST)
- `/init/browse` - Browse directories (GET)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)

### Controller Implementation Patterns
Controllers inherit from the Controller base class and implement Handle() to process requests. They utilize common patterns:

#### Parameter Binding
Controllers receive bound parameters via SetContext, allowing direct access to extracted path parameters.

#### Request Processing
Controllers handle different URL paths within Handle() using conditional logic, often delegating to private methods for specific actions.

#### Response Generation
Controllers use rendering helpers to produce HTML, JSON, or text responses with appropriate status codes.

#### Example: DashboardController
Demonstrates parameter-less routing with path-based conditional logic.

#### Example: ChatController
Implements complex SSE handling and multipart file upload processing.

#### Example: InitController
Handles form submission, dynamic configuration discovery, and skin selection.

**Section sources**
- [DashboardController.cs:32-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L92)
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [InitController.cs:38-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L38-L53)

### Integration with HttpListener and Initialization
The routing system integrates tightly with HttpListener and initialization state:

#### Initialization State Management
- Router tracks initialization state via SetInitialized
- Non-initialized requests are redirected to /init except for help endpoints
- After initialization, /init redirects to /chat
- Root path "/" redirects to "/chat" when initialized

#### Static File Handling
- Router detects static file extensions and allows them to pass through
- Static files bypass initialization checks

#### Error Handling
- Router responds with 404 for unmatched routes
- Router responds with 500 for unhandled exceptions
- WebHost catches and logs errors during request handling

**Section sources**
- [Router.cs:163-173](file://src/SiliconLife.Default/Web/Router.cs#L163-L173)
- [Router.cs:213-241](file://src/SiliconLife.Default/Web/Router.cs#L213-L241)
- [Router.cs:150-161](file://src/SiliconLife.Default/Web/Router.cs#L150-L161)
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [WebHost.cs:125-147](file://src/SiliconLife.Default/Web/WebHost.cs#L125-L147)

## Dependency Analysis
The routing system exhibits clear separation of concerns with minimal coupling:

```mermaid
classDiagram
class Router {
-Dictionary~string, Func~Controller~~ controllers
-bool isInitialized
-Action~string~ onFirstInit
+RegisterController(factory, basePath, method)
+HandleRequest(context)
-MatchRoute(path, method)
-TryMatchPattern(pattern, path, parameters)
}
class Controller {
#HttpListenerContext Context
#Dictionary~string, string~ Parameters
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, default)
+GetJsonBody~T~()
}
class WebHost {
-HttpListener listener
-Router router
+StartAsync()
+StopAsync()
-ListenAsync(token)
-HandleRequestAsync(context)
}
class SSEHandler {
-SSEClient[] clients
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
}
Router --> Controller : "creates"
WebHost --> Router : "delegates"
Router --> SSEHandler : "uses"
Controller <|-- DashboardController
Controller <|-- ChatController
Controller <|-- InitController
Controller <|-- PermissionController
Controller <|-- ProjectController
Controller <|-- HelpController
```

**Diagram sources**
- [Router.cs:22-330](file://src/SiliconLife.Default/Web/Router.cs#L22-L330)
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [WebHost.cs:19-155](file://src/SiliconLife.Default/Web/WebHost.cs#L19-L155)
- [SSEHandler.cs:25-326](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L326)

### Route Precedence and Wildcard Patterns
- Route precedence follows the order of registration
- No explicit wildcard support; parameter extraction uses curly brace patterns
- Pattern matching requires exact segment count and case-insensitive literal comparison

### Practical Examples

#### Route Definition
```csharp
// Basic GET route
RegisterController(() => new DashboardController(), "/dashboard");

// POST route
RegisterController(() => new ChatController(), "/api/chat/send", "POST");

// Parameterized route
RegisterController(() => new ProjectController(), "/project/{id}/work-notes");
```

#### Parameter Binding
```csharp
// In controller Handle()
private void SomeAction()
{
    string id = Parameters["id"];
    string pageNumber = Parameters["pageNumber"];
    // Use parameters...
}
```

#### Custom Route Creation
```csharp
// Register custom route
router.RegisterController(() => new CustomController(), "/custom/{param}", "GET");
```

**Section sources**
- [Router.cs:180-189](file://src/SiliconLife.Default/Web/Router.cs#L180-L189)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)

## Performance Considerations
- Route matching iterates through registered routes; keep route count reasonable
- Pattern matching performs string comparisons; avoid excessive parameterized routes
- SSE connections are maintained in memory; monitor client count
- Consider caching frequently accessed static resources at the web server level

## Troubleshooting Guide
Common issues and resolutions:

### Route Not Found (404)
- Verify route registration includes correct HTTP method
- Check URL path casing and trailing slashes
- Ensure parameter placeholders match actual URL segments

### Initialization Redirect Loop
- Confirm initialization state via SetInitialized
- Verify /init endpoint registration
- Check that non-help static files are properly detected

### SSE Connection Issues
- Ensure SSEHandler is properly configured
- Verify client receives initial connection message
- Check heartbeat timer and client cleanup

### Error Handling
- Router sends 500 for unhandled exceptions
- WebHost logs and returns standardized error responses
- Check application logs for detailed error information

**Section sources**
- [Router.cs:256-260](file://src/SiliconLife.Default/Web/Router.cs#L256-L260)
- [Router.cs:320-328](file://src/SiliconLife.Default/Web/Router.cs#L320-L328)
- [WebHost.cs:131-146](file://src/SiliconLife.Default/Web/WebHost.cs#L131-L146)

## Conclusion
The Silicon Life Collective routing system provides a clean, extensible foundation for URL pattern matching and controller dispatch. Its HTTP method-aware routing, parameter extraction, and initialization-aware behavior enable a responsive web interface. The modular design with Router, Controller, WebHost, and SSEHandler components ensures maintainability and scalability. The comprehensive route coverage demonstrates the system's capability to support complex web applications with real-time features.
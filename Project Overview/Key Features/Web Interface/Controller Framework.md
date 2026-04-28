# Controller Framework

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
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
This document describes the Controller Framework used by the web interface of the SiliconLifeCollective application. It explains the base Controller class architecture, context management, request handling patterns, controller lifecycle, response generation mechanisms, and integration with core services. It also documents implementation patterns across different controller types (ChatController, BeingController, ProjectController, and others), and provides practical examples for creating custom controllers, handling various HTTP methods, processing request parameters, and generating appropriate responses. Model-view binding patterns are also covered.

## Project Structure
The Controller Framework resides in the web layer of the application and integrates with core services via a service locator. Controllers are registered with the Router and invoked based on URL patterns and HTTP methods. Views and ViewModels encapsulate presentation logic and data binding.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Route matching and controller invocation"]
ControllerBase["Controller<br/>Base controller with context and rendering helpers"]
Controllers["Controllers<br/>Concrete controllers (Chat, Being, Project, etc.)"]
Views["Views<br/>HTML rendering via ViewBase"]
ViewModels["ViewModels<br/>Data binding via ViewModelBase"]
WebSecurity["WebSecurity<br/>Attributes for web exposure control"]
end
subgraph "Core Services"
ServiceLocator["ServiceLocator<br/>Singleton service registry"]
CoreServices["Core Services<br/>ChatSystem, SiliconBeingManager, etc."]
end
Router --> Controllers
Controllers --> ControllerBase
Controllers --> Views
Controllers --> ViewModels
Controllers --> ServiceLocator
ServiceLocator --> CoreServices
WebSecurity --> Controllers
```

**Diagram sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)

## Core Components
- Base Controller: Provides request/response context, parameter extraction, rendering helpers (HTML, JSON, text, redirect), cookies, headers, status codes, AJAX detection, and client IP resolution.
- Router: Registers controllers with routes, matches incoming requests to controller factories, injects parameters, and invokes controllers.
- Service Locator: Central registry for core services used by controllers.
- Views and ViewModels: Encapsulate presentation logic and data binding for HTML rendering.
- Web Security Attributes: Control which controllers and members are exposed via the web interface.

Key capabilities:
- Context management: Access to HttpListenerContext, request, response, and parsed parameters.
- Response generation: RenderHtml, RenderJson, RenderText, Redirect, SetHeader, SetStatusCode.
- Request parsing: Query string values, request body, JSON deserialization, cookies, headers.
- Routing: Pattern-based matching with named parameters and HTTP method constraints.
- Integration: Controllers resolve dependencies via ServiceLocator and interact with core services.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [Router.cs:204-281](file://src/SiliconLife.Default/Web/Router.cs#L204-L281)
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [WebSecurity.cs:16-32](file://src/SiliconLife.Default/Web/WebSecurity.cs#L16-L32)

## Architecture Overview
The Controller Framework follows a layered architecture:
- Router receives HTTP requests and resolves the appropriate controller factory.
- The Router constructs a controller instance, sets the context and parameters, and calls Handle().
- Controllers use ServiceLocator to obtain core services, process requests, and render responses.
- Views and ViewModels provide structured HTML and data binding.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Router as "Router"
participant Controller as "Controller"
participant Services as "ServiceLocator/Core Services"
participant View as "View/ViewModel"
Client->>Router : HTTP Request (path, method, headers, body)
Router->>Router : MatchRoute(path, method)
Router->>Controller : Instantiate controller
Router->>Controller : SetContext(context, parameters)
Controller->>Controller : Handle()
Controller->>Services : Resolve dependencies
Controller->>View : Render(view model)
Controller-->>Client : Response (HTML/JSON/text/redirect)
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [ServiceLocator.cs:93-104](file://src/SiliconLife.Core/ServiceLocator.cs#L93-L104)

## Detailed Component Analysis

### Base Controller Class
The base Controller class encapsulates HTTP context and provides helper methods for request handling and response generation.

- Context and parameters:
  - SetContext initializes Context and Parameters for the controller instance.
  - Exposes Request and Response for direct access.
- Rendering helpers:
  - RenderHtml, RenderJson, RenderText, Redirect, SetHeader, SetStatusCode.
  - JSON serialization uses camelCase naming policy and UTF-8 encoding.
- Request parsing:
  - GetQueryValue for query string parameters.
  - GetRequestBody and GetJsonBody<T> for request body.
  - GetCookie/SetCookie for cookie management.
  - IsAjaxRequest and GetClientIp for client identification.
- Response control:
  - SetHeader and SetStatusCode allow fine-grained control.
  - Redirect sets Location header and status code.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-Dictionary~string,string~ Parameters
+Handle() void
+RenderHtml(html, statusCode) void
+RenderJson(data, statusCode) void
+RenderText(text, contentType, statusCode) void
+Redirect(location, statusCode) void
+SetHeader(name, value) void
+SetStatusCode(statusCode) void
+GetQueryValue(key, defaultValue) string
+GetRequestBody() string
+GetJsonBody~T~() T
+GetCookie(name) string
+SetCookie(name, value, expiresMinutes) void
+IsAjaxRequest() bool
+GetClientIp() string
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### Router and Route Matching
The Router registers controllers with routes and performs pattern matching to dispatch requests to the appropriate controller.

- Registration:
  - RegisterController associates HTTP method and path patterns with controller factories.
  - Supports path parameters (e.g., "/api/projects/{id}/work-notes").
- Matching:
  - MatchRoute tries to match the incoming path against registered patterns.
  - Extracts parameters from path segments and stores them for controller use.
- Invocation:
  - Creates controller instance, sets context and parameters, then calls Handle().
- Initialization and redirects:
  - Handles first-run initialization and redirects for unauthenticated or uninitialized states.

```mermaid
flowchart TD
Start(["Incoming Request"]) --> CheckInit["Check initialization and path"]
CheckInit --> Match["MatchRoute(path, method)"]
Match --> Found{"Controller found?"}
Found --> |Yes| Create["Instantiate controller"]
Create --> SetCtx["SetContext(context, parameters)"]
SetCtx --> Handle["controller.Handle()"]
Found --> |No| NotFound["Send 404"]
Handle --> End(["Response Sent"])
NotFound --> End
```

**Diagram sources**
- [Router.cs:204-281](file://src/SiliconLife.Default/Web/Router.cs#L204-L281)

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [Router.cs:262-308](file://src/SiliconLife.Default/Web/Router.cs#L262-L308)
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)

### Service Locator Integration
Controllers resolve dependencies through ServiceLocator, which provides a thread-safe registry of core services.

- Typical usage:
  - Controllers construct ServiceLocator.Instance and retrieve services (e.g., ChatSystem, SiliconBeingManager, SkinManager).
- Benefits:
  - Decouples controllers from concrete service implementations.
  - Enables centralized service registration and lifecycle management.

**Section sources**
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)
- [ChatController.cs:35-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:29-34](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L29-L34)
- [ProjectController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L22-L26)

### Model-View Binding Patterns
Controllers compose ViewModels and render views to produce HTML responses.

- ViewModelBase provides common properties (Title, ActiveMenu, Skin, Localization, Data, Styles, Scripts, Meta).
- ViewBase offers a RenderPage method that builds HTML using H builder and CssBuilder/JsBuilder.
- Controllers create ViewModels, populate them with data from core services, and render views.

```mermaid
classDiagram
class ViewModelBase {
+string Title
+string ActiveMenu
+ISkin Skin
+DefaultLocalizationBase Localization
+Dictionary~string,object~ Data
+string[] Styles
+string[] Scripts
+Dictionary~string,string~ Meta
}
class ViewBase {
+Render(model) string
+RenderPage(skin, title, activeMenu, localization, body, inlineScripts, inlineStyles, helpTopicId) string
}
class Controller {
+Handle() void
+RenderHtml(html, statusCode) void
+RenderJson(data, statusCode) void
+Redirect(location, statusCode) void
}
Controller --> ViewModelBase : "builds"
Controller --> ViewBase : "renders"
```

**Diagram sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [Controller.cs:35-81](file://src/SiliconLife.Default/Web/Controller.cs#L35-L81)

**Section sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [Controller.cs:35-81](file://src/SiliconLife.Default/Web/Controller.cs#L35-L81)

### Controller Implementation Patterns

#### ChatController
Handles chat-related endpoints including index, streaming, conversations, messages, history, sending messages, stopping AI thinking, and file uploads.

- Path handling:
  - Routes to Index, HandleSSE, GetConversations, GetMessages, GetHistory, SendMessage, StopThinking, UploadFile.
- SSE integration:
  - Uses Router.HandleSSE to stream updates to clients.
- File upload:
  - Supports JSON-based local file references and multipart/form-data uploads with security checks (path traversal prevention, size limits).
- Error handling:
  - Returns JSON error responses on exceptions.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant ChatCtrl as "ChatController"
participant SSE as "SSEHandler"
participant Services as "ServiceLocator"
Client->>Router : GET /api/chat/stream?channelId=...
Router->>ChatCtrl : Handle()
ChatCtrl->>SSE : HandleSSE()
ChatCtrl->>Services : GetService(Router)
Services-->>ChatCtrl : Router instance
ChatCtrl->>SSE : HandleSSERequest(context, userId, channelId)
SSE-->>Client : Server-sent events
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [Router.cs:191-202](file://src/SiliconLife.Default/Web/Router.cs#L191-L202)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatController.cs:556-718](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L556-L718)

#### BeingController
Manages beings-related endpoints including listing, detail retrieval, soul editing, AI configuration editing, saving AI config, and retrieving AI models.

- Path handling:
  - Routes to Index, GetList, GetDetail, SoulEditor, AIConfigEditor, SaveSoul, SaveAIConfig, GetAIModels.
- AI configuration:
  - Discovers available AI client factories and builds a view model with current/global configuration.
- Error handling:
  - Returns JSON error responses for invalid IDs or missing resources.

**Section sources**
- [BeingController.cs:36-61](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L36-L61)
- [BeingController.cs:218-287](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L218-L287)
- [BeingController.cs:289-336](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L289-L336)

#### ProjectController
Provides project management endpoints including listing, creation, archiving, restoration, destruction, detail retrieval, updates, assigning/removing beings, and work notes operations.

- Path handling:
  - Routes to Index, ProjectWorkNotesPage, GetList, CreateProject, ArchiveProject, RestoreProject, DestroyProject, GetProjectDetail, UpdateProject, AssignBeing, RemoveBeing, and numerous work notes and tasks endpoints.
- Parameter extraction:
  - Extracts project IDs from path segments for RESTful endpoints.
- Work notes and tasks:
  - Comprehensive CRUD operations for project work notes and tasks with assignees and status transitions.

**Section sources**
- [ProjectController.cs:28-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L28-L89)
- [ProjectController.cs:463-491](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L463-L491)
- [ProjectController.cs:493-542](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L493-L542)
- [ProjectController.cs:546-800](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L800)

#### DashboardController
Serves the dashboard page and provides statistics and metrics.

- Path handling:
  - Routes to Index, GetStats, GetMetrics.
- Metrics:
  - Aggregates message metrics from ChatSystem for charting.

**Section sources**
- [DashboardController.cs:32-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L47)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

#### ConfigController
Handles configuration management including listing configuration groups, saving values, and retrieving AI client options.

- Path handling:
  - Routes to Index, Save, GetAIConfigOptions.
- Dynamic configuration:
  - Reflectively reads configuration properties, handles type conversions, and filters AIConfig entries based on the selected AI client.
- AI client discovery:
  - Discovers IAIClientFactory implementations and builds option lists for configuration keys.

**Section sources**
- [ConfigController.cs:33-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L33-L48)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigController.cs:554-581](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L554-L581)
- [ConfigController.cs:583-627](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L583-L627)

### Creating Custom Controllers
To create a custom controller:
1. Derive from Controller and override Handle().
2. Use ServiceLocator.Instance to obtain core services.
3. Implement action methods to handle specific paths and HTTP methods.
4. Use rendering helpers (RenderHtml, RenderJson, Redirect) to send responses.
5. Optionally integrate with views and view models for HTML rendering.

Example patterns:
- Path-based routing: Check Request.Url?.AbsolutePath and branch to action methods.
- JSON request handling: Use GetJsonBody<T>() to deserialize request bodies.
- Query parameter handling: Use GetQueryValue for query string values.
- SSE streaming: Use Router.HandleSSE for server-sent events.

**Section sources**
- [Controller.cs:35-162](file://src/SiliconLife.Default/Web/Controller.cs#L35-L162)
- [ServiceLocator.cs:93-104](file://src/SiliconLife.Core/ServiceLocator.cs#L93-L104)
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

### Handling Different HTTP Methods
- GET: Used for page rendering and data retrieval (e.g., /chat, /api/beings/list).
- POST: Used for data mutation (e.g., /api/chat/send, /api/chat/upload, /api/projects/create).
- Router registration supports method constraints when registering controllers.

**Section sources**
- [Router.cs:31-142](file://src/SiliconLife.Default/Web/Router.cs#L31-L142)
- [ChatController.cs:41-43](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L41-L43)
- [ProjectController.cs:102-123](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L102-L123)

### Processing Request Parameters
- Query strings: Use GetQueryValue to extract parameters.
- JSON bodies: Use GetJsonBody<T>() for typed deserialization.
- Cookies: Use GetCookie/SetCookie for session and preference management.
- Headers: Use Request.Headers for custom headers (e.g., X-Requested-With for AJAX detection).

**Section sources**
- [Controller.cs:83-125](file://src/SiliconLife.Default/Web/Controller.cs#L83-L125)
- [ChatController.cs:349-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L349-L371)
- [ProjectController.cs:160-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L160-L207)

### Generating Responses
- HTML: Use RenderHtml for page rendering via views.
- JSON: Use RenderJson for API responses; supports typed objects and arrays.
- Text: Use RenderText for plain text responses.
- Redirect: Use Redirect for navigation and SSE setup.

**Section sources**
- [Controller.cs:35-81](file://src/SiliconLife.Default/Web/Controller.cs#L35-L81)
- [ChatController.cs:184-186](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L184-L186)
- [ProjectController.cs:142-147](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L142-L147)

## Dependency Analysis
The Controller Framework exhibits low coupling and high cohesion:
- Controllers depend on ServiceLocator for core services, enabling loose coupling.
- Router manages controller registration and invocation, centralizing routing logic.
- Views and ViewModels encapsulate presentation concerns, keeping controllers focused on orchestration.

```mermaid
graph TB
Router["Router"]
Controller["Controller"]
ChatController["ChatController"]
BeingController["BeingController"]
ProjectController["ProjectController"]
DashboardController["DashboardController"]
ConfigController["ConfigController"]
ServiceLocator["ServiceLocator"]
Router --> Controller
Controller --> ServiceLocator
ChatController --> Controller
BeingController --> Controller
ProjectController --> Controller
DashboardController --> Controller
ConfigController --> Controller
```

**Diagram sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)

**Section sources**
- [Router.cs:204-260](file://src/SiliconLife.Default/Web/Router.cs#L204-L260)
- [Controller.cs:20-33](file://src/SiliconLife.Default/Web/Controller.cs#L20-L33)
- [ServiceLocator.cs:20-104](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L104)

## Performance Considerations
- JSON serialization: Uses camelCase naming policy and UTF-8 encoding; consider caching serializers for frequently used types.
- SSE streaming: Ensure efficient event emission and connection management to minimize latency.
- File uploads: Validate sizes and sanitize filenames; consider streaming uploads for large files.
- View rendering: Minimize heavy computations in views; precompute data in controllers when possible.

## Troubleshooting Guide
Common issues and resolutions:
- 404 Not Found: Verify route registration and path correctness in Router.
- 500 Internal Server Error: Check controller exception handling and logging; ensure core services are registered via ServiceLocator.
- Invalid request body: Validate JSON payload and use GetJsonBody<T>() with proper error handling.
- Missing parameters: Use GetQueryValue with defaults and validate presence before processing.
- CORS and headers: Use SetHeader to configure response headers appropriately.

**Section sources**
- [Router.cs:310-328](file://src/SiliconLife.Default/Web/Router.cs#L310-L328)
- [Controller.cs:94-109](file://src/SiliconLife.Default/Web/Controller.cs#L94-L109)
- [ChatController.cs:349-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L349-L371)

## Conclusion
The Controller Framework provides a robust foundation for building web controllers in the SiliconLifeCollective application. It offers a clean separation of concerns through base controller helpers, centralized routing, service locator integration, and model-view binding patterns. By following the documented patterns and leveraging the provided utilities, developers can efficiently implement new controllers, handle diverse HTTP methods, process request parameters, and generate appropriate responses while integrating seamlessly with core services.
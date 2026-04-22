# MVC Architecture & Controllers

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [AboutController.cs](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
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
This document explains the Model-View-Controller (MVC) architecture and controller system used by the web layer of the project. It covers the base Controller class, HTTP request handling patterns, action method conventions, and the responsibilities of each controller. It also documents request/response processing, parameter binding, authentication checks, error handling strategies, and practical guidance for building custom controllers, implementing CRUD-like operations, handling file uploads/downloads, and integrating with the silicon being system. Finally, it outlines controller lifecycle management, dependency injection patterns, and performance optimization techniques for web API endpoints.

## Project Structure
The web MVC stack resides under src/SiliconLife.Default/Web. Controllers inherit from a shared base Controller that encapsulates HTTP response rendering, request parsing, cookies, headers, and basic utilities. Each controller exposes both HTML views (for browser navigation) and JSON APIs (for AJAX and SPA consumption). Controllers coordinate with domain services via the ServiceLocator pattern and render data through View models and Views.

```mermaid
graph TB
subgraph "Web Layer"
BaseCtl["Controller (base)"]
C_About["AboutController"]
C_Being["BeingController"]
C_Chat["ChatController"]
C_Config["ConfigController"]
C_Audit["AuditController"]
C_Dash["DashboardController"]
C_Log["LogController"]
C_Mem["MemoryController"]
C_Perm["PermissionController"]
C_PermReq["PermissionRequestController"]
C_Proj["ProjectController"]
C_Task["TaskController"]
C_Timer["TimerController"]
C_Know["KnowledgeController"]
end
BaseCtl --> C_About
BaseCtl --> C_Being
BaseCtl --> C_Chat
BaseCtl --> C_Config
BaseCtl --> C_Audit
BaseCtl --> C_Dash
BaseCtl --> C_Log
BaseCtl --> C_Mem
BaseCtl --> C_Perm
BaseCtl --> C_PermReq
BaseCtl --> C_Proj
BaseCtl --> C_Task
BaseCtl --> C_Timer
BaseCtl --> C_Know
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [AboutController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L19-L50)
- [BeingController.cs:20-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L398)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)
- [DashboardController.cs:18-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L93)
- [LogController.cs:19-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L216)
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)
- [PermissionController.cs:17-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L17-L273)
- [PermissionRequestController.cs:20-411](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L20-L411)
- [ProjectController.cs:17-55](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L55)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TimerController.cs:18-160](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L160)
- [KnowledgeController.cs:17-60](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L60)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Core Components
- Base Controller
  - Provides strongly-typed access to HttpListenerContext, Request, and Response.
  - Exposes action methods for rendering HTML, JSON, plain text, redirects, and setting cookies/headers/status.
  - Offers helpers for reading query string values, request body, JSON body, detecting AJAX requests, extracting client IP, and managing cookies.
  - Defines an abstract Handle() method that subclasses override to implement routing and dispatch.

- ControllerActionResult
  - A lightweight result model used internally to represent rendering outcomes (redirect vs inline content, content type, status code, JSON payload).

- Action Method Conventions
  - Controllers implement a Handle() method that inspects Request.Url.AbsolutePath and dispatches to private action methods (e.g., Index, GetList, GetDetail).
  - Public endpoints are exposed under both HTML routes (/controller, /controller/action) and API routes (/api/controller/...).
  - Many actions return JSON for AJAX/SSE and HTML for browser navigation.

- Parameter Binding
  - Query string parameters are accessed via GetQueryValue(key, default).
  - JSON request bodies are deserialized via GetJsonBody<T>().
  - Some controllers parse route segments manually (e.g., MemoryController extracts IDs from path segments).

- Authentication and Authorization
  - Controllers rely on services retrieved from ServiceLocator. Some controllers enforce presence/validation of identifiers (e.g., PermissionController validates beingId).
  - No explicit middleware or filters are present; authorization is handled per-controller via service calls and validations.

- Error Handling
  - Controllers return structured JSON with error fields when validation fails or exceptions occur.
  - Some actions catch exceptions and return error payloads; others propagate to the caller.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Architecture Overview
The web layer follows a thin-controller pattern:
- Controllers orchestrate request routing and delegate domain logic to services resolved via ServiceLocator.
- Rendering is delegated to Views and ViewModels, while API endpoints return JSON.
- SSE endpoints stream updates via Router integration.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Ctl as "Controller.Handle()"
participant Svc as "ServiceLocator"
participant Domain as "Domain Services"
participant View as "View/ViewModel"
Client->>Ctl : "HTTP Request (HTML/API)"
Ctl->>Ctl : "Parse path and query"
Ctl->>Svc : "Resolve dependencies"
Ctl->>Domain : "Invoke business logic"
alt "HTML view"
Domain-->>Ctl : "Data for ViewModel"
Ctl->>View : "Render(ViewModel)"
View-->>Ctl : "HTML"
Ctl-->>Client : "200 OK HTML"
else "JSON API"
Domain-->>Ctl : "Structured data"
Ctl-->>Client : "200 OK JSON"
end
```

**Diagram sources**
- [Controller.cs:27-33](file://src/SiliconLife.Default/Web/Controller.cs#L27-L33)
- [ChatController.cs:42-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L42-L75)
- [PermissionController.cs:26-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L26-L41)

## Detailed Component Analysis

### Base Controller and Rendering Utilities
- Rendering
  - RenderHtml, RenderJson, RenderText, Redirect, SetHeader, SetStatusCode, SetCookie, GetCookie.
- Request parsing
  - GetQueryValue, GetRequestBody, GetJsonBody<T>.
- Client metadata
  - IsAjaxRequest, GetClientIp.

```mermaid
classDiagram
class Controller {
-HttpListenerContext Context
-HttpListenerRequest Request
-HttpListenerResponse Response
-Dictionary~string,string~ Parameters
+Handle()*
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+SetHeader(name, value)
+SetStatusCode(code)
+SetCookie(name, value, expiresMinutes)
+GetCookie(name) string?
+GetQueryValue(key, default) string
+GetRequestBody() string
+GetJsonBody~T~() T?
+IsAjaxRequest() bool
+GetClientIp() string
}
class ControllerActionResult {
+bool IsRedirect
+string RedirectUrl
+string? Content
+string ContentType
+int StatusCode
+object? JsonData
}
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

### AboutController
- Responsibilities
  - Renders the About page using the current skin and a simple ViewModel.
- Routing
  - Handles /about and /about/index for HTML; returns 404 otherwise.
- Rendering
  - Uses SkinManager and AboutView to produce HTML.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant AC as "AboutController"
participant SM as "SkinManager"
participant View as "AboutView"
Client->>AC : "GET /about"
AC->>SM : "GetSkin()"
AC->>View : "Render(ViewModel)"
View-->>AC : "HTML"
AC-->>Client : "200 OK HTML"
```

**Diagram sources**
- [AboutController.cs:28-48](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L28-L48)

**Section sources**
- [AboutController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L19-L50)

### BeingController
- Responsibilities
  - Manages silicon beings: listing, viewing details, editing souls, configuring AI clients, and discovering AI models.
- Routing
  - HTML: /beings, /beings/index, /beings/soul?beingId=..., /beings/ai-config?beingId=...
  - API: /api/beings/list, /api/beings/detail?id=..., /api/beings/soul/save?beingId=..., /api/beings/ai-config/save, /api/beings/ai-config/models?clientType=...&apiKey=...&region=...
- Parameter binding
  - Query strings for IDs and filters; JSON body for save operations.
- Error handling
  - Returns JSON with error fields for invalid IDs, missing data, and exceptions.
- Integration
  - Uses SiliconBeingManager, SkinManager, and reflection to discover AI client factories.

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path"}
Path --> |"/api/beings/list"| L["GetList() -> RenderJson(list)"]
Path --> |"/api/beings/detail"| D["GetDetail() -> RenderJson(detail)"]
Path --> |"/beings/soul"| SE["SoulEditor() -> RenderHtml(view)"]
Path --> |"/api/beings/soul/save"| SS["SaveSoul() -> JSON success/error"]
Path --> |"/beings/ai-config"| AIE["AIConfigEditor() -> RenderHtml(view)"]
Path --> |"/api/beings/ai-config/save"| SAC["SaveAIConfig() -> JSON success/error"]
Path --> |"/api/beings/ai-config/models"| AM["GetAIModels() -> JSON models"]
Path --> |"/beings/index"| I["Index() -> RenderHtml(index)"]
Path --> |Other| E404["404 Not Found"]
```

**Diagram sources**
- [BeingController.cs:32-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L32-L57)

**Section sources**
- [BeingController.cs:20-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L398)

### ChatController
- Responsibilities
  - Chat UI, streaming chat events via Server-Sent Events (SSE), and retrieving conversations/messages/history.
- Routing
  - HTML: /chat, /chat/index
  - API: /api/chat/stream, /api/chat/conversations, /api/chat/messages?beingId=..., /api/chat/history?sessionId=..., /api/chat/send
- SSE
  - Delegates to Router via ServiceLocator to handle SSE streams.
- Parameter binding
  - Query strings for IDs; JSON body for send operations.
- Error handling
  - Returns JSON with error fields; returns 500 when Router is unavailable.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant CC as "ChatController"
participant Router as "Router"
participant IM as "IIMProvider/WebUIProvider"
Client->>CC : "GET /api/chat/stream?channelId=..."
CC->>Router : "HandleSSE(Context, userId, channelId)"
Router-->>CC : "SSE stream established"
CC-->>Client : "200 OK (streaming)"
Client->>CC : "POST /api/chat/send {ChannelId, Content}"
CC->>IM : "HandleChatMessage(userId, channelId, content)"
IM-->>CC : "OK"
CC-->>Client : "200 OK {success : true}"
```

**Diagram sources**
- [ChatController.cs:162-182](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L162-L182)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)

**Section sources**
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)

### ConfigController
- Responsibilities
  - Renders configuration UI and saves settings to DefaultConfigData.
  - Discovers AI clients and renders dynamic configuration groups.
- Routing
  - HTML: /config, /config/index
  - API: /config/save, /config/aioptions
- Parameter binding
  - Reads SaveRequest from JSON body; parses query strings for AI options.
- Validation and conversion
  - Reflectively sets properties on DefaultConfigData with extensive type conversions and validation.
- Error handling
  - Returns JSON with localized error messages for invalid requests, conversion failures, and save errors.

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path"}
Path --> |"/config"| CI["Index() -> RenderHtml(config)"]
Path --> |"/config/save"| S["Save() -> Reflective set + SaveConfig()"]
Path --> |"/config/aioptions"| AO["GetAIConfigOptions() -> JSON options"]
Path --> |Other| E404["404 Not Found"]
```

**Diagram sources**
- [ConfigController.cs:30-45](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L30-L45)

**Section sources**
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)

### AuditController
- Responsibilities
  - Provides audit summaries, trends, and CSV exports for token usage.
- Routing
  - HTML: /audit, /audit/index
  - API: /api/audit/summary, /api/audit/trend, /api/audit/export
- Data grouping
  - Supports daily, weekly, monthly, and yearly aggregations; special handling for weekly mode.
- Integration
  - Uses TokenUsageAudit, TokenUsageQuery, and SiliconBeingManager to enrich results with being names.

```mermaid
sequenceDiagram
participant Client as "Client"
participant AC as "AuditController"
participant Audit as "ITokenUsageAudit"
participant BM as "SiliconBeingManager"
Client->>AC : "GET /api/audit/summary?timeRange=..."
AC->>Audit : "QuerySummary(TokenUsageQuery)"
Audit-->>AC : "TokenUsageSummary"
AC->>BM : "Resolve being names"
AC-->>Client : "200 OK JSON summary"
```

**Diagram sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)

**Section sources**
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

### DashboardController
- Responsibilities
  - Renders dashboard UI and exposes stats and metrics.
- Routing
  - HTML: /dashboard, /dashboard/index
  - API: /api/dashboard/stats, /api/dashboard/metrics
- Metrics
  - Stats include being counts, uptime, and memory usage.
  - Metrics plot message counts over the last 20 minutes.

```mermaid
sequenceDiagram
participant Client as "Client"
participant DC as "DashboardController"
participant CS as "ChatSystem"
participant BM as "SiliconBeingManager"
Client->>DC : "GET /api/dashboard/stats"
DC->>BM : "GetAllBeings()"
DC->>CS : "GetCurrentProcess()"
CS-->>DC : "Uptime/Memory"
DC-->>Client : "200 OK JSON stats"
Client->>DC : "GET /api/dashboard/metrics"
DC->>CS : "GetMessageMetrics(20)"
CS-->>DC : "Timestamps + counts"
DC-->>Client : "200 OK JSON metrics"
```

**Diagram sources**
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

**Section sources**
- [DashboardController.cs:18-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L93)

### LogController
- Responsibilities
  - Lists log entries from the configured log directory with filtering and pagination.
- Routing
  - HTML: /logs, /logs/index
  - API: /api/logs/list
- Filtering and pagination
  - Filters by level, date range; paginates with page and pageSize.
- Parsing
  - Parses nested directory structure to extract timestamps and filters malformed entries.

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path"}
Path --> |"/logs"| LI["Index() -> RenderHtml(logs)"]
Path --> |"/api/logs/list"| LL["GetList() -> JSON logs + pagination"]
Path --> |Other| E404["404 Not Found"]
```

**Diagram sources**
- [LogController.cs:36-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L36-L49)

**Section sources**
- [LogController.cs:19-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L216)

### MemoryController
- Responsibilities
  - Lists, details, searches, traces, and gets statistics for silicon being memories.
- Routing
  - HTML: /memory, /memory/index
  - API: /api/memory/list, /api/memory/detail/{id}, /api/memory/stats, /api/memory/search, /api/memory/beings, /api/memory/trace/{id}
- Parameter extraction
  - Uses GetQueryParam for query strings and GetRouteParameter for path segments.
- Error handling
  - Returns JSON with error fields for missing parameters, unavailable memory systems, and exceptions.

```mermaid
flowchart TD
Start(["Handle()"]) --> Path{"Path"}
Path --> |"/api/memory/list"| L["GetList() -> Paged JSON"]
Path --> |"/api/memory/detail/{id}"| D["GetDetail() -> JSON entry"]
Path --> |"/api/memory/stats"| S["GetStats() -> JSON stats"]
Path --> |"/api/memory/search"| SR["Search() -> JSON results"]
Path --> |"/api/memory/beings"| B["GetBeings() -> JSON list"]
Path --> |"/api/memory/trace/{id}"| T["TraceOriginal() -> JSON summary + originals"]
Path --> |Other| E404["404 Not Found"]
```

**Diagram sources**
- [MemoryController.cs:28-51](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L28-L51)

**Section sources**
- [MemoryController.cs:17-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L369)

### PermissionController
- Responsibilities
  - Renders permission callback editor for a silicon being and saves custom permission callbacks.
- Routing
  - HTML: /permissions, /permissions/index?beingId=...
  - API: /api/permissions/list, /api/permissions/save
- Validation
  - Validates beingId existence and returns appropriate HTTP status codes.
- Workflow
  - Loads current callback code; supports removing custom callback; compiles and saves via DynamicBeingLoader; applies at runtime.

```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "PermissionController"
participant Loader as "DynamicBeingLoader"
participant BM as "SiliconBeingManager"
Client->>PC : "GET /permissions?beingId=..."
PC->>BM : "GetBeing(beingId)"
BM-->>PC : "Being or null"
alt "Being exists"
PC-->>Client : "200 OK HTML editor"
else "Invalid/missing"
PC-->>Client : "400/404 HTML"
end
Client->>PC : "POST /api/permissions/save {code}"
PC->>Loader : "CompilePermissionCallback(code)"
Loader-->>PC : "CompilationResult"
alt "Success"
PC->>Loader : "SavePermissionCallback(beingId, code)"
Loader-->>PC : "Saved"
PC-->>Client : "200 OK {success : true}"
else "Failure"
PC-->>Client : "200 OK {success : false, error}"
end
```

**Diagram sources**
- [PermissionController.cs:43-96](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L43-L96)
- [PermissionController.cs:137-271](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L271)

**Section sources**
- [PermissionController.cs:17-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L17-L273)

### PermissionRequestController
- Responsibilities
  - Presents interactive permission prompts to users and captures their decisions.
- Routing
  - HTML: /permission/request, /permission/request/index
  - API: /permission/check, /permission/respond
- Interaction
  - Renders a styled page with allow/deny buttons and optional caching duration.
  - Polls for pending requests and responds with user decision.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant PR as "PermissionRequestController"
participant TCS as "TaskCompletionSource<AskPermissionResult>"
Browser->>PR : "GET /permission/request?userId=...&type=...&resource=..."
PR-->>Browser : "200 OK HTML prompt"
Browser->>PR : "GET /permission/check?userId=..."
PR->>TCS : "Lookup pending"
PR-->>Browser : "200 OK {pending : true/false}"
Browser->>PR : "GET /permission/respond?userId=...&allowed=...&addToCache=...&cacheDuration=..."
PR->>TCS : "SetResult(...)"
PR-->>Browser : "200 OK {success : true}"
```

**Diagram sources**
- [PermissionRequestController.cs:52-117](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L52-L117)
- [PermissionRequestController.cs:119-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L119-L165)

**Section sources**
- [PermissionRequestController.cs:20-411](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L20-L411)

### Other Controllers
- ProjectController
  - Minimal implementation: renders project UI and returns empty list for /api/projects/list.
- TaskController
  - Renders task UI and lists tasks for a specific being or all beings.
- TimerController
  - Renders timer UI and lists timers with calendar descriptions.
- KnowledgeController
  - Renders knowledge UI and returns a trivial graph for demonstration.

**Section sources**
- [ProjectController.cs:17-55](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L55)
- [TaskController.cs:17-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L107)
- [TimerController.cs:18-160](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L18-L160)
- [KnowledgeController.cs:17-60](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L60)

## Dependency Analysis
- ServiceLocator pattern
  - Controllers resolve dependencies (SiliconBeingManager, ChatSystem, SkinManager, Router, IIMProvider, etc.) via ServiceLocator.Instance.
- Loose coupling
  - Controllers depend on abstractions (e.g., IAIClientFactory, IIMProvider) enabling extensibility and discovery.
- Reflection usage
  - Controllers use reflection to discover AI client factories and build dynamic configuration UIs.
- Cohesion and separation of concerns
  - Controllers focus on routing and rendering; domain logic is delegated to managers and services.

```mermaid
graph LR
Ctl["Controllers"] --> SL["ServiceLocator"]
SL --> SBM["SiliconBeingManager"]
SL --> CS["ChatSystem"]
SL --> SM["SkinManager"]
SL --> R["Router"]
SL --> IM["IIMProvider"]
SL --> AUD["ITokenUsageAudit"]
SL --> LOC["LocalizationManager"]
SL --> CFG["Config.Instance"]
```

**Diagram sources**
- [BeingController.cs:25-30](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L25-L30)
- [ChatController.cs:33-40](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L33-L40)
- [ConfigController.cs:24-28](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L24-L28)
- [AuditController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L24-L30)

**Section sources**
- [BeingController.cs:20-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L20-L398)
- [ChatController.cs:25-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L25-L353)
- [ConfigController.cs:19-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L19-L626)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

## Performance Considerations
- Minimize allocations
  - Prefer pooled buffers and avoid unnecessary string copies when reading request bodies.
- Efficient JSON serialization
  - Reuse JsonSerializerOptions and avoid repeated creation.
- Pagination and filtering
  - Use server-side pagination (as seen in LogController and MemoryController) to limit payload sizes.
- SSE streaming
  - Ensure non-blocking writes and avoid synchronous waits in SSE handlers.
- Reflection costs
  - Cache discovered types and metadata where feasible to reduce reflection overhead.
- Caching headers
  - Set Cache-Control appropriately for static assets and HTML pages to reduce bandwidth.

## Troubleshooting Guide
- 404 Not Found
  - Occurs when a controller does not recognize the requested path. Verify route prefixes (/beings, /api/chat, /config, etc.).
- 400 Bad Request
  - Seen in controllers validating identifiers (e.g., PermissionController). Ensure required query parameters (e.g., beingId) are present and parsable.
- 404 Not Found (domain resources)
  - Controllers return 404 when requested entities (e.g., beings, sessions) are missing. Confirm entity existence before invoking actions.
- JSON parsing errors
  - Controllers using GetJsonBody<T>() return null on parse failure. Validate request payloads and content types.
- Exceptions in actions
  - Controllers catch exceptions and return JSON error payloads. Inspect returned messages for details.

**Section sources**
- [PermissionController.cs:45-73](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L73)
- [ChatController.cs:319-345](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L319-L345)
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [MemoryController.cs:128-167](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L128-L167)

## Conclusion
The web MVC layer provides a clean separation between routing, rendering, and domain logic. Controllers implement a consistent Handle() pattern, leverage ServiceLocator for dependency resolution, and offer both HTML and JSON endpoints. Robust parameter binding, error handling, and SSE support enable flexible integrations with the silicon being system and external clients. Following the documented patterns enables building custom controllers, implementing CRUD-like operations, handling uploads/downloads, and optimizing performance for production workloads.
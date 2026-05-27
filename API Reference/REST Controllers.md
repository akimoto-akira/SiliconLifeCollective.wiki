# REST Controllers

<cite>
**Referenced Files in This Document**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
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
This document describes the REST API exposed by the web controllers in the application. It covers HTTP methods, URL patterns, request/response schemas, authentication requirements, and error handling for each endpoint. The focus areas include silicon being management, chat functionality, project operations, permission handling, and system administration.

## Project Structure
The web controllers are implemented as lightweight handlers that inherit from a shared base controller. They route requests based on absolute path and HTTP method, and return JSON or HTML responses. Security-related routing and attributes are defined in a dedicated security module.

```mermaid
graph TB
subgraph "Web Layer"
BaseCtl["Controller (base)"]
Sec["WebSecurity"]
end
subgraph "Controllers"
About["AboutController"]
Being["BeingController"]
Chat["ChatController"]
Proj["ProjectController"]
Sys["SystemController"]
Perm["PermissionController"]
Cfg["ConfigController"]
Dash["DashboardController"]
Task["TaskController"]
Mem["MemoryController"]
end
BaseCtl --> About
BaseCtl --> Being
BaseCtl --> Chat
BaseCtl --> Proj
BaseCtl --> Sys
BaseCtl --> Perm
BaseCtl --> Cfg
BaseCtl --> Dash
BaseCtl --> Task
BaseCtl --> Mem
Sec -. "security attributes" .- BaseCtl
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [BeingController.cs:24-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L458)
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)
- [ProjectController.cs:17-1772](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L17-L1772)
- [SystemController.cs:24-102](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L102)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [ConfigController.cs:21-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L672)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [TaskController.cs:17-398](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L17-L398)
- [MemoryController.cs:19-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L815)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

## Core Components
- Base Controller: Provides request parsing, JSON rendering, cookies, headers, and redirection helpers.
- Security Module: Defines attributes for route metadata and IP allow/deny lists.

Key capabilities:
- JSON request body parsing with typed deserialization.
- Query string extraction and parameter helpers.
- Rendering HTML, JSON, plain text, and redirects.
- Cookie and header manipulation.
- Client IP detection with X-Forwarded-For support.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

## Architecture Overview
The controllers are invoked by the web host/router and route to specific actions based on the request path. Responses are produced as JSON objects or HTML pages. Some endpoints expose streaming-like behavior via Server-Sent Events.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Router as "Router"
participant Ctl as "Controller.Handle()"
participant Svc as "Domain Services"
Client->>Router : "HTTP Request (path, method)"
Router->>Ctl : "Dispatch to controller"
Ctl->>Svc : "Perform operation"
Svc-->>Ctl : "Result"
Ctl-->>Client : "JSON or HTML response"
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### AboutController
- Purpose: Renders the “About” page and lists loaded plugins.
- Authentication: None indicated.
- Endpoints:
  - GET /about, GET /about/index → renders HTML page.
- Response: HTML for index; JSON for plugin list (when accessed programmatically).
- Notes: Plugin list is built from the PluginLoader service.

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)

### BeingController
- Purpose: Manages silicon beings, soul editing, AI configuration, and tool permissions.
- Authentication: None indicated.
- Endpoints:
  - GET /beings, GET /beings/index → renders HTML.
  - GET /api/beings/list → returns list of beings.
  - GET /api/beings/detail?id={id} → returns detailed being info.
  - GET /api/beings/activity?id={id} → returns activity summary.
  - GET /beings/soul → renders soul editor (requires query param beingId).
  - GET /beings/ai-config → renders AI config editor (requires beingId).
  - GET /beings/tool-permissions → renders tool permission editor (requires beingId).
  - POST /api/beings/ai-config/save → saves AI config (request body).
  - GET /api/beings/ai-config/models?clientType&apiKey&region → lists model options.
  - POST /api/beings/soul/save?beingId → saves soul content (request body).
- Request bodies:
  - Save AI config: JSON with fields beingId, useIndependent, aiClientType, aiConfig.
  - Save soul: JSON with field markdown.
- Responses:
  - Lists and details return JSON arrays/objects.
  - Save endpoints return JSON with success/error fields.
- Validation:
  - GUID parsing for IDs; returns error JSON for invalid inputs.
- Security:
  - No explicit auth middleware; ensure appropriate network controls.

**Section sources**
- [BeingController.cs:24-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L458)

### ChatController
- Purpose: Real-time chat, message history, uploads, and SSE streaming.
- Authentication: None indicated.
- Endpoints:
  - GET /chat, GET /chat/index → renders HTML.
  - GET /api/chat/stream?channelId → Server-Sent Events stream.
  - GET /api/chat/conversations → returns conversation list.
  - GET /api/chat/messages?beingId → returns recent messages.
  - GET /api/chat/history?sessionId → returns session messages.
  - POST /api/chat/send → sends a user message (request body).
  - POST /api/chat/stop → cancels ongoing stream (request body).
  - POST /api/chat/upload → uploads file (JSON or multipart).
- Request bodies:
  - Send: JSON with channelId and content.
  - Stop: JSON with channelId.
  - Upload (JSON): JSON with channelId, filePath, isLocalPath.
  - Upload (multipart): multipart/form-data with file part and optional channelId.
- Responses:
  - Conversations/messages/history return JSON arrays/objects.
  - Send returns { success, messageId }.
  - Stop returns { success }.
  - Upload returns { success, messageId?, fileName?, fileSize?, isLocalPath? }.
- Streaming:
  - SSE endpoint streams assistant responses; supports optional channel filtering.
- Security:
  - Upload validates file size and path safety for local-path mode.
  - Multipart mode stores files via storage factory and marks as non-local path.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Chat as "ChatController"
participant Router as "Router"
participant SSE as "SSE Handler"
Client->>Chat : "GET /api/chat/stream?channelId=..."
Chat->>Router : "HandleSSE(...)"
Router->>SSE : "Start streaming"
SSE-->>Client : "SSE events"
Client->>Chat : "POST /api/chat/send"
Chat-->>Client : "{ success, messageId }"
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)

**Section sources**
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)

### ProjectController
- Purpose: Project lifecycle, roles, tool permissions, work notes, and tasks.
- Authentication: None indicated.
- Endpoints:
  - GET /project, GET /project/index → renders HTML.
  - GET /project/{id}/work-notes → renders project work notes page.
  - GET /project/{id}/tool-permissions → renders tool permissions page.
  - GET /project/{id}/workflow → renders workflow detail page.
  - GET /project/{id}/tasks → renders tasks page.
  - GET /api/projects/list?includeArchived → list projects.
  - GET /api/projects/list-workflow-templates → list workflow templates.
  - POST /api/projects/create → create project (request body).
  - POST /api/projects/{id}/archive → archive project.
  - POST /api/projects/{id}/restore → restore project.
  - POST /api/projects/{id}/destroy → destroy project.
  - GET /api/projects/detail?id={id} → get project detail.
  - GET /api/projects/workflow-detail → get workflow detail.
  - POST /api/projects/assign-role → assign role (request body).
  - POST /api/projects/remove-role → remove role (request body).
  - POST /api/projects/update → update project (request body).
  - POST /api/projects/assign → assign being (request body).
  - POST /api/projects/remove → remove being (request body).
  - GET /api/projects/{id}/work-notes/list → list work notes.
  - GET /api/projects/{id}/work-notes/read?pageNumber → read note.
  - POST /api/projects/{id}/work-notes/create → create note (request body).
  - POST /api/projects/{id}/work-notes/update → update note (request body).
  - POST /api/projects/{id}/work-notes/delete → delete note.
  - GET /api/projects/{id}/tasks/list → list tasks.
  - POST /api/projects/{id}/tasks/create → create task (request body).
  - POST /api/projects/{id}/tasks/update → update task (request body).
  - POST /api/projects/{id}/tasks/delete → delete task.
  - POST /api/projects/{id}/tasks/assign → assign task (request body).
  - POST /api/projects/{id}/tasks/remove-assignee → remove assignee.
  - POST /api/projects/{id}/tasks/complete → mark complete.
  - POST /api/projects/{id}/tasks/fail → mark fail.
  - POST /api/projects/{id}/tasks/cancel → cancel task.
- Request bodies:
  - Create/update project: JSON with name, description, workflowTemplate, createdBy (optional).
  - Assign/Remove being: JSON with projectId, beingId.
  - Work notes: create/update with summary, content, keywords, authorId (optional).
  - Tasks: create/update with title, description, priority, status, dueDate, assigneeId (as applicable).
- Responses:
  - Lists return { success, data, total? }.
  - Detail returns { success, data }.
  - CRUD operations return { success, error?, data? }.

**Section sources**
- [ProjectController.cs:17-1772](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L17-L1772)

### SystemController
- Purpose: System-level control (shutdown).
- Authentication: Localhost-only restriction enforced.
- Endpoints:
  - POST /api/system/shutdown → triggers graceful shutdown.
- Behavior:
  - Only accepts loopback connections; otherwise returns 403.
  - Returns JSON acknowledging shutdown initiation.
  - Shutdown proceeds asynchronously after response is sent.

**Section sources**
- [SystemController.cs:24-102](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L102)

### PermissionController
- Purpose: Manage permission callback code for a silicon being.
- Authentication: None indicated.
- Endpoints:
  - GET /permissions, GET /permissions/index?beingId → renders HTML editor.
  - GET /api/permissions/list?beingId → returns ACL rules.
  - POST /api/permissions/save?beingId → saves permission callback code (request body).
- Request bodies:
  - Save: request body contains code string.
- Responses:
  - List returns array of ACL rules.
  - Save returns { success, message|error, details? }.
- Validation:
  - Requires valid beingId; returns error JSON for invalid inputs.
  - Compiles code before saving; returns compilation errors if present.

**Section sources**
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)

### ConfigController
- Purpose: Application configuration management and AI client options discovery.
- Authentication: None indicated.
- Endpoints:
  - GET /config, GET /config/index → renders HTML configuration page.
  - POST /config/save → save configuration (request body).
  - GET /config/aioptions?key&clientType → get AI config options.
- Request bodies:
  - Save: JSON with key and value.
- Responses:
  - Save returns { success, message? }.
  - AI options returns { success, hasOptions, options? }.
- Validation:
  - Validates property existence and type conversion; returns error messages for invalid inputs.
  - Filters AIConfig dictionary to supported keys per selected client.

**Section sources**
- [ConfigController.cs:21-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L672)

### DashboardController
- Purpose: System statistics and metrics.
- Authentication: None indicated.
- Endpoints:
  - GET /dashboard, GET /dashboard/index → renders HTML.
  - GET /api/dashboard/stats → returns stats.
  - GET /api/dashboard/metrics → returns metrics.
- Responses:
  - Stats returns { beingCount, activeBeings, uptime, memoryMB }.
  - Metrics returns { timestamps, messageCounts }.

**Section sources**
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)

### TaskController
- Purpose: Task lifecycle and execution history inspection.
- Authentication: None indicated.
- Endpoints:
  - GET /tasks, GET /tasks/index?beingId → renders HTML.
  - GET /api/tasks/list?beingId → list tasks.
  - GET /task-cycles/{taskId} → renders execution history page.
  - GET /api/task-cycles/list?taskId → list execution cycles.
  - GET /task-cycle/{cycleIndex}?taskId → renders execution detail page.
  - GET /api/task-cycle/messages?taskId&cycleIndex → returns messages.
- Responses:
  - Lists return arrays of task objects.
  - Execution cycles return arrays of cycle objects.
  - Messages return { messages } with structured tool call/results.

**Section sources**
- [TaskController.cs:17-398](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L17-L398)

### MemoryController
- Purpose: Memory entries browsing, search, timeline, and tracing summaries.
- Authentication: None indicated.
- Endpoints:
  - GET /memory, GET /memory/index?beingId → renders HTML.
  - GET /api/memory/list?beingId&page&pageSize&type&keyword&startDate&endDate&showSummaries → list entries.
  - GET /api/memory/detail/{id}?beingId → get entry detail.
  - GET /api/memory/stats?beingId → get statistics.
  - GET /api/memory/search?beingId&keyword&maxResults → search entries.
  - GET /api/memory/beings → list beings.
  - GET /api/memory/trace/{id}?beingId → trace original entries for a summary.
  - GET /api/memory/timeline-html?beingId&type&keyword&startDate&endDate&showSummaries → timeline HTML.
- Responses:
  - List returns { success, data, pagination }.
  - Detail returns { success, data }.
  - Stats returns { success, data }.
  - Search returns { success, data, count }.
  - Timeline returns { success, html }.
  - Trace returns { success, data: { summary, originalEntries } }.

**Section sources**
- [MemoryController.cs:19-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L815)

## Dependency Analysis
- Controllers depend on:
  - ServiceLocator for domain services (e.g., BeingManager, ChatSystem, ProjectManager).
  - Config and localization for runtime behavior and display.
  - Storage and executor services for file operations (upload, disk queries).
- Coupling:
  - Controllers are loosely coupled to services via ServiceLocator.
  - Base Controller centralizes HTTP response handling and request parsing.
- External integrations:
  - SSE streaming via Router.
  - File upload via DiskExecutor and storage factory.

```mermaid
graph LR
Ctl["Controller (base)"] --> SL["ServiceLocator"]
SL --> BM["SiliconBeingManager"]
SL --> CS["ChatSystem"]
SL --> PM["IProjectManager"]
SL --> SM["SkinManager"]
SL --> CFG["Config"]
SL --> LOC["LocalizationManager"]
SL --> ST["StorageFactory"]
SL --> EX["DiskExecutor"]
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ProjectController.cs:23-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L23-L27)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.App/Web/Controller.cs#L20-L162)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ProjectController.cs:23-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L23-L27)

## Performance Considerations
- JSON serialization uses camelCase and disables indentation for compact payloads.
- Pagination is supported for memory and project endpoints to reduce payload sizes.
- SSE streaming avoids buffering large payloads; streamed responses are event-driven.
- File upload validation limits file size and performs path checks to prevent excessive IO.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid or missing IDs:
  - Many endpoints require GUID parameters; invalid or missing IDs return error JSON.
  - Example: /api/beings/detail?id={id}, /api/chat/history?sessionId, /api/memory/detail/{id}.
- Invalid request body:
  - Endpoints that accept JSON bodies validate presence and structure; return error JSON on failure.
  - Examples: /api/chat/send, /api/chat/stop, /api/chat/upload (JSON mode), /api/projects/create, /api/projects/{id}/work-notes/create.
- Upload restrictions:
  - Local-path mode validates file existence and size; rejects forbidden paths.
  - Multipart mode validates file size and stores via storage factory.
- SSE and streaming:
  - Ensure the SSE endpoint is called with a valid channelId if filtering is desired.
- System shutdown:
  - Only loopback requests are accepted; remote requests receive 403.

Validation and error patterns:
- Controllers return JSON objects with error fields when validation fails.
- Some endpoints return structured success/error containers with optional details.

**Section sources**
- [BeingController.cs:94-106](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L94-L106)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)
- [ProjectController.cs:198-259](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L198-L259)
- [SystemController.cs:44-55](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L44-L55)

## Conclusion
The web controllers provide a cohesive REST API surface covering silicon being management, chat, projects, permissions, configuration, dashboards, tasks, and memory. Requests are validated centrally, and responses are standardized as JSON with consistent error handling. Security is enforced at the network level for system shutdown and via IP allow/deny lists in the security module. For production deployments, consider adding authentication and rate limiting around sensitive endpoints.
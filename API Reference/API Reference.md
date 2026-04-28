# API Reference

<cite>
**Referenced Files in This Document**
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [InitController.cs](file://src/SiliconLife.Default/Web/Controllers/InitController.cs)
- [SSEHandler.cs](file://src/SiliconLife.Default/Web/SSEHandler.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [ChatViewModel.cs](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
- [api-reference.md](file://docs/en/api-reference.md)
- [security.md](file://docs/en/security.md)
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
This document provides a comprehensive API reference for Silicon Life Collective’s REST and Server-Sent Events (SSE) endpoints. It covers endpoint definitions, HTTP methods, URL patterns, request/response schemas, authentication, security model, rate limiting, error handling, and practical usage guidance. It also explains the relationship between endpoints and system functionality, parameter validation, response formatting, and integration patterns.

## Project Structure
The Web API is implemented via a set of controllers inheriting from a base controller, with SSE handled by a dedicated handler. Security is enforced through attributes and IP allow/deny lists. The controllers route requests to domain services and return JSON responses.

```mermaid
graph TB
subgraph "Web Layer"
CTRL_BASE["Controller (base)"]
CHAT["ChatController"]
PROJ["ProjectController"]
PERM["PermissionController"]
TASK["TaskController"]
CONF["ConfigController"]
DASH["DashboardController"]
INIT["InitController"]
SSE["SSEHandler"]
end
CTRL_BASE --> CHAT
CTRL_BASE --> PROJ
CTRL_BASE --> PERM
CTRL_BASE --> TASK
CTRL_BASE --> CONF
CTRL_BASE --> DASH
CTRL_BASE --> INIT
CHAT --> SSE
DASH --> SSE
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)
- [DashboardController.cs:18-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L47)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)
- [DashboardController.cs:18-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L47)
- [InitController.cs:23-53](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L23-L53)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)

## Core Components
- Base Controller: Provides rendering helpers, JSON serialization, query/body parsing, cookies, headers, and redirection utilities.
- Controllers: Route HTTP requests to domain logic and return structured JSON responses.
- SSE Handler: Manages persistent SSE connections, heartbeats, and broadcasting events to users/channels.

Key capabilities:
- JSON rendering with camelCase property naming policy.
- Query string and JSON body extraction.
- Redirect and HTML/text rendering helpers.
- SSE client lifecycle management and event broadcasting.

**Section sources**
- [Controller.cs:47-109](file://src/SiliconLife.Default/Web/Controller.cs#L47-L109)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)

## Architecture Overview
The API follows a layered design:
- Presentation: Controllers expose REST endpoints and SSE streams.
- Domain Services: Access managers, chat systems, project/task systems, and configuration.
- Persistence/Audit: Token usage, logs, and storage abstractions.
- Security: IP allow/deny lists, permission callbacks, and executor boundaries.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ChatCtrl as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
participant IM as "IIMProvider"
Client->>ChatCtrl : GET /api/chat/stream?channelId=...
ChatCtrl->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : register client
SSE-->>Client : 200, text/event-stream
Note over SSE,Client : Heartbeat and events streamed
Client->>ChatCtrl : POST /api/chat/send
ChatCtrl->>IM : HandleChatMessage(userId, channelId, content)
IM-->>SSE : broadcast events to user/channel
SSE-->>Client : events (chunks, complete, errors)
```

**Diagram sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

## Detailed Component Analysis

### REST Endpoints

#### Chat Endpoints
- GET /api/chat/conversations
  - Purpose: List conversations for the current user.
  - Query: None.
  - Response: Array of conversation items with sessionId, type, displayName, lastMessage, lastTime.
  - Validation: None required.
  - Example path: [GetConversations:210-270](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L270)

- GET /api/chat/messages?beingId={id}
  - Purpose: Retrieve recent messages for a specific being/session.
  - Query: beingId (GUID).
  - Response: Array of message objects with id, senderId, content, timestamp, isOwn.
  - Validation: beingId must be a valid GUID; otherwise returns empty array.
  - Example path: [GetMessages:272-294](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L294)

- GET /api/chat/history?sessionId={id}
  - Purpose: Fetch paginated chat history for a session.
  - Query: sessionId (GUID).
  - Response: Object with messages array containing id, senderId, content, thinking, role, senderName, timestamp, toolCallsJson, toolCallId.
  - Validation: sessionId must be a valid GUID; otherwise returns empty messages.
  - Example path: [GetHistory:296-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L296-L343)

- POST /api/chat/send
  - Purpose: Send a chat message.
  - Body: { channelId: string, content: string }.
  - Validation: channelId must be a valid GUID; content must be non-empty.
  - Response: { success: boolean, error?: string }.
  - Example path: [SendMessage:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)

- POST /api/chat/stop
  - Purpose: Cancel an ongoing streaming response for a channel.
  - Body: { channelId: string }.
  - Validation: channelId must be a valid GUID.
  - Response: { success: boolean }.
  - Example path: [StopThinking:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)

- POST /api/chat/upload
  - Purpose: Upload a file (local path reference or multipart).
  - Modes:
    - JSON body with filePath and channelId; security-checked path traversal prevention; max size 100MB.
    - multipart/form-data with file; saved to temp uploads directory; max size 100MB.
  - Response: { success: boolean, error?: string, messageId?: string, fileName?: string, fileSize?: number, isLocalPath?: boolean }.
  - Example path: [UploadFile:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

- GET /api/chat/stream
  - Purpose: Real-time streaming via SSE for chat.
  - Query: channelId (GUID).
  - Response: Server-sent events (heartbeat, history, chunks, complete, error).
  - Example path: [HandleSSE:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)

**Section sources**
- [ChatController.cs:210-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L555)

#### Project Workspace Endpoints
- GET /api/projects/list
  - Purpose: List projects with optional archive inclusion.
  - Query: includeArchived (string, parseable to bool).
  - Response: { success: boolean, data: [...], total: number }.
  - Example path: [GetList:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)

- POST /api/projects/create
  - Purpose: Create a new project.
  - Body: { name: string, description?: string, createdBy?: string (GUID) }.
  - Validation: name required; createdBy defaults to configured curator GUID if omitted.
  - Response: { success: boolean, data: project }.
  - Example path: [CreateProject:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)

- POST /api/projects/{id}/archive
  - Purpose: Archive a project.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [ArchiveProject:209-233](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L209-L233)

- POST /api/projects/{id}/restore
  - Purpose: Restore an archived project.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [RestoreProject:235-259](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L235-L259)

- POST /api/projects/{id}/destroy
  - Purpose: Permanently delete a project.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [DestroyProject:261-285](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L261-L285)

- GET /api/projects/detail?id={id}
  - Purpose: Get project details.
  - Query: id (GUID).
  - Response: { success: boolean, data: projectDetails }.
  - Example path: [GetProjectDetail:287-334](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L287-L334)

- POST /api/projects/update
  - Purpose: Update project name/description.
  - Body: { projectId: string (GUID), name?: string, description?: string }.
  - Response: { success: boolean, data: updatedProject }.
  - Example path: [UpdateProject:336-385](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L336-L385)

- POST /api/projects/assign
  - Purpose: Assign a silicon being to a project.
  - Body: { projectId: string (GUID), beingId: string (GUID) }.
  - Response: { success: boolean, error?: string }.
  - Example path: [AssignBeing:387-423](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L387-L423)

- POST /api/projects/remove
  - Purpose: Remove a silicon being from a project.
  - Body: { projectId: string (GUID), beingId: string (GUID) }.
  - Response: { success: boolean, error?: string }.
  - Example path: [RemoveBeing:425-461](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L425-L461)

- GET /api/projects/{id}/work-notes/list
  - Purpose: List work notes for a project.
  - Path: id (GUID).
  - Response: { success: boolean, data: [...], total: number }.
  - Example path: [ListProjectWorkNotes:546-590](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L590)

- GET /api/projects/{id}/work-notes/read?pageNumber={num}
  - Purpose: Read a specific work note page.
  - Path: id (GUID), query: pageNumber (int).
  - Response: { success: boolean, data: note }.
  - Example path: [ReadProjectWorkNote:592-652](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L592-L652)

- POST /api/projects/{id}/work-notes/create
  - Purpose: Create a new work note page.
  - Path: id (GUID).
  - Body: { summary: string, content: string, keywords?: string, authorId?: string (GUID) }.
  - Response: { success: boolean, data: note }.
  - Example path: [CreateProjectWorkNote:654-728](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L654-L728)

- POST /api/projects/{id}/work-notes/update
  - Purpose: Update an existing work note page.
  - Path: id (GUID).
  - Body: { pageNumber: number, content?: string, summary?: string, keywords?: string, authorId?: string (GUID) }.
  - Response: { success: boolean, data: note }.
  - Example path: [UpdateProjectWorkNote:730-797](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L730-L797)

- POST /api/projects/{id}/work-notes/delete
  - Purpose: Delete a work note page.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [DeleteProjectWorkNote:799-820](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L799-L820)

- GET /api/projects/{id}/tasks/list
  - Purpose: List tasks for a project.
  - Path: id (GUID).
  - Response: { tasks: [...] }.
  - Example path: [ListProjectTasks:66-67](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L66-L67)

- POST /api/projects/{id}/tasks/create
  - Purpose: Create a task for a project.
  - Path: id (GUID).
  - Response: { success: boolean, data: task }.
  - Example path: [CreateProjectTask:68-69](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L68-L69)

- POST /api/projects/{id}/tasks/update
  - Purpose: Update a task for a project.
  - Path: id (GUID).
  - Response: { success: boolean, data: task }.
  - Example path: [UpdateProjectTask:70-71](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L70-L71)

- POST /api/projects/{id}/tasks/delete
  - Purpose: Delete a task for a project.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [DeleteProjectTask:72-73](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L72-L73)

- POST /api/projects/{id}/tasks/assign
  - Purpose: Assign a silicon being to a task.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [AssignProjectTask:74-75](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L74-L75)

- POST /api/projects/{id}/tasks/remove-assignee
  - Purpose: Remove assignment from a task.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [RemoveProjectTaskAssignee:76-77](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L76-L77)

- POST /api/projects/{id}/tasks/complete
  - Purpose: Mark a task as complete.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [CompleteProjectTask:78-79](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L78-L79)

- POST /api/projects/{id}/tasks/fail
  - Purpose: Mark a task as failed.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [FailProjectTask:80-81](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L80-L81)

- POST /api/projects/{id}/tasks/cancel
  - Purpose: Cancel a task.
  - Path: id (GUID).
  - Response: { success: boolean, error?: string }.
  - Example path: [CancelProjectTask:82-83](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L82-L83)

**Section sources**
- [ProjectController.cs:114-820](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L820)

#### Permission System Endpoints
- GET /permissions/index?beingId={id}
  - Purpose: Render permission management UI for a silicon being.
  - Query: beingId (GUID).
  - Response: HTML page.
  - Example path: [Index:45-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L98)

- GET /api/permissions/list?beingId={id}
  - Purpose: List permission rules for a silicon being.
  - Query: beingId (GUID).
  - Response: Array of rules with permissionType, resourcePrefix, result, description.
  - Example path: [GetList:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)

- POST /api/permissions/save?beingId={id}
  - Purpose: Save or remove a permission callback for a silicon being.
  - Query: beingId (GUID).
  - Body: { code: string }.
  - Behavior: Validates code via compilation and security scanner; saves to disk; replaces runtime callback.
  - Response: { success: boolean, message?: string, error?: string, details?: string }.
  - Example path: [Save:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

**Section sources**
- [PermissionController.cs:45-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L273)

#### Task System Endpoints
- GET /tasks/index
  - Purpose: Render tasks UI.
  - Response: HTML page.
  - Example path: [Index:44-51](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L44-L51)

- GET /api/tasks/list?beingId={id}
  - Purpose: List tasks for a specific silicon being or all beings.
  - Query: beingId (optional GUID).
  - Response: Array of tasks with id, name, description, status, priority, timestamps, assignedTo, errorMessage.
  - Example path: [GetList:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

**Section sources**
- [TaskController.cs:44-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L44-L107)

#### Configuration Endpoints
- GET /config/index
  - Purpose: Render configuration UI.
  - Response: HTML page with grouped config fields and AI client options.
  - Example path: [Index:50-63](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L50-L63)

- POST /config/save
  - Purpose: Save configuration values.
  - Body: { key: string, value: string }.
  - Behavior: Validates and converts value to target property type; supports nested dictionaries; filters AIConfig keys by current client; persists to disk.
  - Response: { success: boolean, message?: string }.
  - Example path: [Save:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

- GET /config/aioptions?clientType={type}&key={key}
  - Purpose: Get AI client configuration options for a given key.
  - Query: clientType (string), key (string).
  - Response: { success: boolean, hasOptions: boolean, options?: Record<string,string> }.
  - Example path: [GetAIConfigOptions:583-627](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L583-L627)

**Section sources**
- [ConfigController.cs:50-627](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L50-L627)

#### Dashboard Endpoints
- GET /dashboard/index
  - Purpose: Render dashboard UI.
  - Response: HTML page.
  - Example path: [Index:49-56](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L49-L56)

- GET /api/dashboard/stats
  - Purpose: Get system statistics.
  - Response: { beingCount: number, activeBeings: number, uptime: string, memoryMB: number }.
  - Example path: [GetStats:58-71](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L71)

- GET /api/dashboard/metrics
  - Purpose: Get message metrics over the last 20 minutes.
  - Response: { timestamps: string[], messageCounts: number[] }.
  - Example path: [GetMetrics:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)

**Section sources**
- [DashboardController.cs:49-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L49-L91)

#### Initialization Endpoints
- GET /init
  - Purpose: Render initialization form.
  - Response: HTML form with language selector, nickname, curator name, AI client selection, data directory, skin selection.
  - Example path: [ShowForm:66-137](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L66-L137)

- POST /init
  - Purpose: Submit initialization form.
  - Body: Form fields including nickname, dataDirectory, curatorName, aiClientType, ai_* keys, webSkin, language.
  - Behavior: Validates required fields; persists configuration; notifies router; redirects to "/".
  - Response: Redirect to "/".
  - Example path: [HandlePost:387-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L387-L441)

- GET /init/browse?dir={path}
  - Purpose: Browse directories for data directory selection.
  - Query: dir (string).
  - Response: { directories: [...], currentPath: string }.
  - Example path: [HandleBrowse:321-385](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L321-L385)

**Section sources**
- [InitController.cs:66-441](file://src/SiliconLife.Default/Web/Controllers/InitController.cs#L66-L441)

### WebSocket and SSE Endpoints
- GET /api/chat/stream?channelId={id}
  - Purpose: Establish an SSE connection for real-time chat streaming.
  - Headers: text/event-stream, Cache-Control: no-cache, Access-Control-Allow-Origin: *
  - Events: heartbeat, history, chunk, tool_call, complete, error.
  - Example path: [HandleSSE:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208), [SSEHandler:68-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L108)

- SSE Broadcasting
  - Methods: SendToUserAsync, SendToChannelAsync, SendToAllAsync, SendHistoryAsync.
  - Example path: [SSEHandler:120-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L120-L214)

**Section sources**
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [SSEHandler.cs:68-214](file://src/SiliconLife.Default/Web/SSEHandler.cs#L68-L214)

### Authentication and Authorization
- Authentication: Most endpoints rely on session cookies managed by the Web UI. Some administrative endpoints (e.g., permission callback save) validate presence of beingId query parameter.
- Authorization: The permission system enforces a layered policy (curator bypass, deny/allow caches, callback, user prompts) for all I/O operations initiated by silicon beings.

**Section sources**
- [PermissionController.cs:45-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L98)
- [security.md:1-307](file://docs/en/security.md#L1-L307)

### Security Model
- Defense-in-depth: All I/O must pass through executors; executors enforce permission checks.
- Permission types: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- Decision outcomes: Allowed, Denied, AskUser.
- Caching: HighAllow and HighDeny caches reduce repeated prompts.
- Dynamic compilation: Compile-time allowed references, runtime static analysis, encrypted persistence, atomic replacement.
- Audit logging: All permission decisions are logged; token usage tracked for anomaly detection.

**Section sources**
- [security.md:1-307](file://docs/en/security.md#L1-L307)

### Rate Limiting and Throttling
- No explicit API-level rate limiting is implemented in the controllers. Executors enforce timeouts per operation type and isolate threads to prevent cascading failures.

**Section sources**
- [security.md:123-137](file://docs/en/security.md#L123-L137)

### Error Handling
- Standardized error responses: JSON with camelCase fields. Typical fields include error.code, error.message, error.details.
- Common error codes: PERMISSION_DENIED (403), NOT_FOUND (404), VALIDATION_ERROR (400), INTERNAL_ERROR (500), SERVICE_UNAVAILABLE (503).
- Controller rendering: RenderJson serializes data with camelCase and sets appropriate Content-Type and Cache-Control headers.

**Section sources**
- [Controller.cs:47-63](file://src/SiliconLife.Default/Web/Controller.cs#L47-L63)
- [api-reference.md:408-431](file://docs/en/api-reference.md#L408-L431)

### Parameter Validation and Response Formatting
- Validation patterns:
  - GUID parsing for identifiers (e.g., channelId, beingId, projectId).
  - Presence checks for required fields (e.g., content, name).
  - Size limits for uploads (e.g., 100MB).
  - Path traversal prevention for file uploads.
- Response formatting:
  - JSON with camelCase property names.
  - Consistent top-level structure for success/error responses.
  - Arrays for collections, objects for single resources.

**Section sources**
- [ChatController.cs:272-294](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L294)
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

### API Versioning and Backward Compatibility
- The English API reference documents a version banner indicating alpha status. No explicit versioned URL scheme is present in the controllers examined.
- Backward compatibility is not explicitly documented; consumers should treat endpoints as alpha and expect changes.

**Section sources**
- [api-reference.md:1-10](file://docs/en/api-reference.md#L1-L10)

### Practical Usage Examples and Integration Patterns
- SSE streaming: Use EventSource to consume /api/chat/stream; handle chunk, tool_call, complete, error events.
- Chat send: POST /api/chat/send with JSON body containing channelId and content.
- Project work notes: Use CRUD endpoints under /api/projects/{id}/work-notes with pageNumber as path segment.
- Configuration: POST /config/save with { key, value }; use /config/aioptions to discover AI client options.

**Section sources**
- [api-reference.md:434-473](file://docs/en/api-reference.md#L434-L473)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ProjectController.cs:546-728](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L728)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

### Client Implementation Guidelines
- Use camelCase for JSON property names when sending requests.
- Implement SSE event handlers for chat streaming.
- Respect upload size limits and path restrictions.
- Cache frequently accessed configuration values locally to minimize requests.

**Section sources**
- [Controller.cs:47-63](file://src/SiliconLife.Default/Web/Controller.cs#L47-L63)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)

## Dependency Analysis
```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+GetQueryValue(key, default)
+GetJsonBody<T>()
}
class ChatController {
+Handle()
+HandleSSE()
+GetConversations()
+GetMessages()
+GetHistory()
+SendMessage()
+StopThinking()
+UploadFile()
}
class SSEHandler {
+HandleSSERequest(context, userId, channelId)
+SendToUserAsync(userId, eventType, data)
+SendToChannelAsync(channelId, eventType, data)
+SendToAllAsync(eventType, data)
+SendHistoryAsync(client, messages, requestUserId)
}
Controller <|-- ChatController
ChatController --> SSEHandler : "uses"
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [SSEHandler.cs:25-108](file://src/SiliconLife.Default/Web/SSEHandler.cs#L25-L108)

## Performance Considerations
- SSE heartbeats occur periodically; clients should handle disconnections gracefully.
- Executors enforce timeouts and isolate threads to avoid cross-beings contention.
- Large uploads are rejected early to conserve bandwidth and disk space.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- SSE connection drops: Verify network stability; server sends periodic heartbeat events.
- Permission denied errors: Review user frequency caches and permission callback for the being.
- Upload failures: Check file size limits, path traversal prevention, and existence of local paths.
- Configuration save errors: Validate property types and AI client key availability.

**Section sources**
- [SSEHandler.cs:41-66](file://src/SiliconLife.Default/Web/SSEHandler.cs#L41-L66)
- [security.md:161-186](file://docs/en/security.md#L161-L186)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)

## Conclusion
Silicon Life Collective exposes a comprehensive REST API with SSE streaming for real-time chat, alongside robust permission enforcement and executor-based security boundaries. Clients should adhere to camelCase JSON conventions, implement SSE event handling, and respect validation and upload constraints. Administrators can manage permission callbacks and configuration through dedicated endpoints.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authentication and Cookies
- Session cookies are used for authentication. Ensure cookies are included with requests when interacting with protected endpoints.

**Section sources**
- [api-reference.md:11-15](file://docs/en/api-reference.md#L11-L15)

### IP Allow/Deny Lists
- WebSecurity supports enabling/disabling allow/deny lists and toggling blacklist mode. Configure via loaded configuration.

**Section sources**
- [WebSecurity.cs:34-163](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L163)

### Model References
- ViewModel base and chat view model define UI data structures used by controllers.

**Section sources**
- [ViewModelBase.cs:20-31](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L31)
- [ChatViewModel.cs:16-40](file://src/SiliconLife.Default/Web/Models/ChatViewModel.cs#L16-L40)
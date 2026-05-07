# API Reference

<cite>
**Referenced Files in This Document**
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ChatMessage.cs](file://src/SiliconLife.App/Web/Models/ChatMessage.cs)
- [ChatViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs)
- [ChatHistoryViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatHistoryViewModel.cs)
- [LogViewModel.cs](file://src/SiliconLife.App/Web/Models/LogViewModel.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs)
- [TaskViewModel.cs](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs)
- [ProjectViewModel.cs](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs)
- [WorkNoteViewModel.cs](file://src/SiliconLife.App/Web/Models/WorkNoteViewModel.cs)
- [AboutViewModel.cs](file://src/SiliconLife.App/Web/Models/AboutViewModel.cs)
- [BeingViewModel.cs](file://src/SiliconLife.App/Web/Models/BeingViewModel.cs)
- [BeingAIConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/BeingAIConfigViewModel.cs)
- [SoulEditorViewModel.cs](file://src/SiliconLife.App/Web/Models/SoulEditorViewModel.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)
- [IAIClientFactory.cs](file://src/SiliconLife.Common/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Common/AI/IAIClient.cs)
- [IKnowledgeNetwork.cs](file://src/SiliconLife.Core/Knowledge/IKnowledgeNetwork.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [ProjectSpace.cs](file://src/SiliconLife.Core/Project/ProjectSpace.cs)
- [TaskSystem.cs](file://src/SiliconLife.Core/SiliconBeing/TaskSystem.cs)
- [WorkNoteSystem.cs](file://src/SiliconLife.Core/SiliconBeing/WorkNoteSystem.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Router.cs](file://src/SiliconLife.App/Web/Router.cs)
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
This document provides a comprehensive API reference for Silicon Life Collective’s web server, covering REST endpoints and WebSocket streaming capabilities. It documents HTTP controllers for chat, knowledge, logging, permissions, configuration, dashboard, memory, tasks, projects, work notes, initialization, and system administration. It also outlines WebSocket streaming for real-time chat, streaming responses, and live updates. Authentication and authorization are described per endpoint, along with request/response schemas, parameters, and error handling.

## Project Structure
The web server exposes controllers under the Web\Controllers namespace, each handling specific routes and rendering either HTML views or JSON responses. Controllers depend on core services such as ChatSystem, SiliconBeingManager, IProjectManager, and others retrieved via ServiceLocator.

```mermaid
graph TB
subgraph "Web Layer"
Controllers["Controllers<br/>REST + SSE"]
Models["Models<br/>ViewModels + DTOs"]
Views["Views<br/>HTML Rendering"]
SSE["SSEHandler<br/>Server-Sent Events"]
end
subgraph "Core Services"
ChatSys["ChatSystem"]
BeingMgr["SiliconBeingManager"]
ProjMgr["IProjectManager"]
ACL["GlobalACL / PermissionManager"]
LogMgr["LogManager"]
Storage["IStorage / ITimeStorage / IWorkNoteStorage"]
ConfigSvc["Config / AppConfigData"]
RouterSvc["Router"]
ServiceLoc["ServiceLocator"]
end
Controllers --> ChatSys
Controllers --> BeingMgr
Controllers --> ProjMgr
Controllers --> ACL
Controllers --> LogMgr
Controllers --> Storage
Controllers --> ConfigSvc
Controllers --> RouterSvc
Controllers --> ServiceLoc
SSE --> RouterSvc
Models --> Controllers
Views --> Controllers
```

**Diagram sources**
- [ChatController.cs:26-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L26-L42)
- [DashboardController.cs:19-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L19-L31)
- [MemoryController.cs:20-29](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L20-L29)
- [ProjectController.cs:18-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L18-L27)
- [PermissionController.cs:19-26](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L26)
- [LogController.cs:20-29](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L20-L29)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Core Components
- Controllers: Route handlers implementing [WebCode] attribute, dispatching to specific actions based on URL path and HTTP method.
- Models: Strongly-typed view models and DTOs for request/response payloads.
- Services: Core services accessed via ServiceLocator (ChatSystem, SiliconBeingManager, IProjectManager, etc.).
- SSE: Server-Sent Events support for real-time streaming.

Key runtime dependencies:
- ServiceLocator.Instance.GetService<T>() for resolving services.
- Request/Response abstractions for HTTP handling.
- Router for SSE routing.

**Section sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)

## Architecture Overview
The API follows a layered architecture:
- Presentation: Controllers expose REST endpoints and serve HTML pages.
- Domain Services: Core systems manage chat sessions, beings, projects, memory, tasks, and work notes.
- Infrastructure: Storage, logging, configuration, and permission systems.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Client->>Controller : GET /api/chat/stream?channelId={uuid}
Controller->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : Register stream for channelId
SSE-->>Client : text/event-stream
Note over Client,SSE : Real-time updates delivered via SSE
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

## Detailed Component Analysis

### REST Endpoints

#### AboutController
- Purpose: Serve the “About” page and plugin listing.
- Routes:
  - GET /about → Index (HTML)
  - GET /about/index → Index (HTML)
- Responses: HTML for index; 404 for unknown paths.

**Section sources**
- [AboutController.cs:30-55](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L55)

#### BeingController
- Purpose: Manage silicon beings, AI configuration, and soul editing.
- Routes:
  - GET /beings → Index (HTML)
  - GET /api/beings/list → List beings
  - GET /api/beings/detail → Get being detail
  - GET /api/beings/activity → Get being activity
  - GET /beings/soul → Soul editor (HTML)
  - GET /beings/ai-config → AI config editor (HTML)
  - POST /api/beings/ai-config/save → Save AI config
  - GET /api/beings/ai-config/models → List AI models
  - POST /api/beings/soul/save → Save soul content
- Authentication: None explicitly enforced in controller; access depends on application configuration.
- Request/Response:
  - List/Detail/Activity: JSON array/object with fields like id, name, activity, isCustomCompiled, soulContent, timers/tasks counts, AI client type/config.
  - AI model discovery: Query params clientType, apiKey, region; returns models array.
  - Save AI config: Body includes beingId, useIndependent, AIClientType, AIConfig.
  - Save soul: Body includes markdown content.
- Errors: Returns { error: "..." } or { success: false, error: "..." } on failure.

**Section sources**
- [BeingController.cs:75-121](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L75-L121)
- [BeingController.cs:316-363](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L316-L363)
- [BeingController.cs:365-414](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L365-L414)
- [BeingController.cs:179-218](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L179-L218)

#### ChatController
- Purpose: Real-time chat, message history, file uploads, and stop-thinking.
- Routes:
  - GET /chat → Index (HTML)
  - GET /api/chat/stream → SSE stream
  - GET /api/chat/conversations → List conversations
  - GET /api/chat/messages → List messages for a being
  - GET /api/chat/history → Load session history
  - POST /api/chat/send → Send message
  - POST /api/chat/stop → Stop thinking/stream
  - POST /api/chat/upload → Upload file (JSON or multipart)
- Authentication: Requires valid user context; userId resolved from config.
- SSE:
  - Query param channelId optional; streams updates to connected clients.
- Upload:
  - JSON mode: requires filePath, channelId, isLocalPath.
  - Multipart mode: supports file upload with automatic storage.
  - Security: path traversal checks, file size limits, MIME detection.
- Responses:
  - Conversations: array of { sessionId, beingId, type, displayName, lastMessage, lastTime }.
  - Messages: array of { id, senderId, content, timestamp, isOwn }.
  - History: { messages: [...] } with roles, toolCallsJson, toolCallId.
  - Upload: { success, messageId, fileName, fileSize, isLocalPath }.
  - Stop thinking: { success } indicating cancellation outcome.
- Errors: { error: "..."} or { success: false, error: "..." }.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ChatCtrl as "ChatController"
participant Router as "Router"
participant SSE as "SSEHandler"
Client->>ChatCtrl : GET /api/chat/stream?channelId={uuid}
ChatCtrl->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : Start stream
SSE-->>Client : SSE events
Note over Client,SSE : Stream continues until client disconnects or stop requested
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [SSEHandler.cs](file://src/SiliconLife.App/Web/SSEHandler.cs)

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:229-300](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L229-L300)
- [ChatController.cs:302-324](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L302-L324)
- [ChatController.cs:326-373](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L326-L373)
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:617-693](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L617-L693)

#### KnowledgeController
- Purpose: Knowledge graph visualization.
- Routes:
  - GET /knowledge → Index (HTML)
  - GET /api/knowledge/graph → Graph nodes and edges
- Responses: { nodes: [...], edges: [...] } where each node is { id, label } and each edge is { from, to, label }.

**Section sources**
- [KnowledgeController.cs:27-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L27-L77)

#### LogController
- Purpose: Application logs browsing.
- Routes:
  - GET /logs → Index (HTML)
  - GET /api/logs/list → Paginated logs
  - GET /api/logs/beings → Being list (disabled in shared module)
  - GET /api/logs/levels → Localized log levels
- Query params for list: level, beingId, startDate, endDate, page, pageSize.
- Response: { logs, page, pageSize, total, totalPages }.

**Section sources**
- [LogController.cs:31-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L136)
- [LogController.cs:138-166](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L138-L166)

#### PermissionController
- Purpose: Manage permission ACL rules and save permission callback code for a silicon being.
- Routes:
  - GET /permissions → Index (HTML)
  - GET /api/permissions/list → List ACL rules
  - POST /api/permissions/save → Save permission callback code
- Validation: Requires beingId query param; validates being existence.
- Save flow:
  - Compiles code (validation), saves to storage with security scan, applies to running being.
- Responses: { success, message } or { success, error, details }.

**Section sources**
- [PermissionController.cs:28-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L140)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)

#### SystemController
- Purpose: System-level administrative control.
- Routes:
  - POST /api/system/shutdown → Graceful shutdown (localhost only)
- Response: { status, message } on success; { error } with 403 if not from localhost.

**Section sources**
- [SystemController.cs:28-79](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L28-L79)

#### InitController
- Purpose: First-run initialization and AI client configuration metadata.
- Routes:
  - GET /init → Initialization form (HTML)
  - POST /init → Save initial config (nickname, curatorName, AI client type, skin, language)
  - GET /init/ai-config-metadata → AI config metadata discovery
- Features:
  - Auto-discovers AI client factories and builds localized config fields.
  - Generates dynamic UI for AI configuration with dependent dropdowns.
- Response: JSON metadata for fields and options.

**Section sources**
- [InitController.cs:39-61](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L61)
- [InitController.cs:440-486](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L440-L486)
- [InitController.cs:355-438](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L355-L438)

#### ConfigController
- Purpose: Centralized configuration management and AI config options.
- Routes:
  - GET /config → Index (HTML)
  - POST /config/save → Save a single config key/value
  - GET /config/aioptions → Get AI config options for a key
- Save semantics:
  - Supports primitive types, enums, dictionaries.
  - Filters AIConfig to supported keys for current client type.
- Response: { success } or { success, message }.

**Section sources**
- [ConfigController.cs:33-63](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L63)
- [ConfigController.cs:65-250](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigController.cs:583-627](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L583-L627)

#### DashboardController
- Purpose: System statistics and metrics.
- Routes:
  - GET /dashboard → Index (HTML)
  - GET /api/dashboard/stats → Stats
  - GET /api/dashboard/metrics → Metrics
- Responses:
  - Stats: { beingCount, activeBeings, uptime, memoryMB }
  - Metrics: { timestamps, messageCounts }

**Section sources**
- [DashboardController.cs:33-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L48)
- [DashboardController.cs:59-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L59-L92)

#### MemoryController
- Purpose: Memory entries browsing, timeline, search, and tracing summaries.
- Routes:
  - GET /memory → Index (HTML)
  - GET /api/memory/list → List entries with filters
  - GET /api/memory/detail/{id} → Detail
  - GET /api/memory/stats → Statistics
  - GET /api/memory/search → Search
  - GET /api/memory/beings → Beings list
  - GET /api/memory/trace/{id} → Trace original entries for a summary
  - GET /api/memory/timeline-html → Timeline HTML
- Filters: type, keyword, startDate, endDate, showSummariesOnly, page, pageSize.
- Responses: paginated lists, statistics, timelines, traces.

**Section sources**
- [MemoryController.cs:31-56](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L31-L56)
- [MemoryController.cs:73-168](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L73-L168)
- [MemoryController.cs:513-552](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L513-L552)
- [MemoryController.cs:554-612](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L554-L612)
- [MemoryController.cs:614-649](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L614-L649)
- [MemoryController.cs:651-672](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L651-L672)
- [MemoryController.cs:674-725](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L674-L725)
- [MemoryController.cs:170-245](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L170-L245)

#### TaskController
- Purpose: Task listing for beings or all.
- Routes:
  - GET /tasks → Index (HTML)
  - GET /api/tasks/list → Tasks (filter by beingId optional)
- Response: Array of tasks with fields like id, name, description, status, priority, timestamps, assignedTo.

**Section sources**
- [TaskController.cs:30-43](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L30-L43)
- [TaskController.cs:54-80](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L54-L80)

#### ProjectController
- Purpose: Project lifecycle, assignments, work notes, tasks.
- Routes:
  - GET /project → Index (HTML)
  - GET /project/{id}/work-notes → Work notes page
  - GET /api/projects/list → List projects
  - POST /api/projects/create → Create project
  - POST /api/projects/{id}/archive → Archive project
  - POST /api/projects/{id}/restore → Restore project
  - POST /api/projects/{id}/destroy → Destroy project
  - GET /api/projects/detail → Project detail
  - POST /api/projects/{id}/update → Update project
  - POST /api/projects/{id}/assign → Assign being
  - POST /api/projects/{id}/remove → Remove being
  - GET /api/projects/{id}/work-notes/list → List work notes
  - GET /api/projects/{id}/work-notes/read → Read work note
  - POST /api/projects/{id}/work-notes/create → Create work note
  - POST /api/projects/{id}/work-notes/update → Update work note
  - POST /api/projects/{id}/work-notes/delete → Delete work note
  - GET /api/projects/{id}/tasks/list → List tasks
  - POST /api/projects/{id}/tasks/create → Create task
  - POST /api/projects/{id}/tasks/update → Update task
  - POST /api/projects/{id}/tasks/delete → Delete task
  - POST /api/projects/{id}/tasks/assign → Assign task
  - POST /api/projects/{id}/tasks/remove-assignee → Remove assignee
  - POST /api/projects/{id}/tasks/complete → Complete task
  - POST /api/projects/{id}/tasks/fail → Fail task
  - POST /api/projects/{id}/tasks/cancel → Cancel task
- Responses: Standard { success, data, error } patterns; IDs are GUID strings.

**Section sources**
- [ProjectController.cs:29-90](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L29-L90)
- [ProjectController.cs:115-152](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L115-L152)
- [ProjectController.cs:154-215](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L154-L215)
- [ProjectController.cs:217-293](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L217-L293)
- [ProjectController.cs:295-342](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L295-L342)
- [ProjectController.cs:344-393](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L344-L393)
- [ProjectController.cs:395-469](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L395-L469)
- [ProjectController.cs:554-598](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L554-L598)
- [ProjectController.cs:600-660](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L600-L660)
- [ProjectController.cs:662-736](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L662-L736)
- [ProjectController.cs:738-800](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L738-L800)

#### WorkNoteController
- Purpose: Work notes management for a silicon being.
- Routes:
  - GET /work-notes → Index (HTML)
  - GET /api/work-notes/list → List notes
  - GET /api/work-notes/read → Read note by page number
  - GET /api/work-notes/directory → Directory listing
  - GET /api/work-notes/search → Search notes
- Responses: Lists, directories, and note details with metadata.

**Section sources**
- [WorkNoteController.cs:31-50](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L31-L50)
- [WorkNoteController.cs:84-120](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L84-L120)
- [WorkNoteController.cs:122-175](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L122-L175)
- [WorkNoteController.cs:177-202](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L177-L202)
- [WorkNoteController.cs:204-251](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L204-L251)

#### ChatHistoryController
- Purpose: Browse chat histories for beings and sessions.
- Routes:
  - GET /chat-history → List conversations (HTML)
  - GET /chat-history-detail → Detail view (HTML)
  - GET /api/chat-history/conversations → List conversations for a being
  - GET /api/chat-history/messages → List messages for a session
  - GET /group-chat-history-detail → Group chat detail (HTML)
  - GET /broadcast-history-detail → Broadcast detail (HTML)
- Responses: Conversations list, message arrays with tool call/result pairing.

**Section sources**
- [ChatHistoryController.cs:41-62](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L41-L62)
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-346](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L346)
- [ChatHistoryController.cs:350-417](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L350-L417)
- [ChatHistoryController.cs:421-471](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L421-L471)

### WebSocket Streaming (SSE)
- Endpoint: GET /api/chat/stream
- Behavior: Establishes a persistent connection to stream chat updates for a given channelId.
- Usage: Clients should pass channelId as a query parameter; if omitted, server may route to default or fail depending on context.
- Cancellation: POST /api/chat/stop with channelId to cancel active streams.

```mermaid
flowchart TD
Start(["Client connects SSE"]) --> ReadParams["Read channelId from query"]
ReadParams --> Validate{"channelId valid?"}
Validate --> |No| Close["Close connection with error"]
Validate --> |Yes| Register["Register stream with Router"]
Register --> Stream["Send events to client"]
Stream --> StopReq{"Stop requested?"}
StopReq --> |Yes| Cancel["Cancel stream via StreamCancellationManager"]
Cancel --> Close
StopReq --> |No| Stream
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [StreamCancellationManager.cs](file://src/SiliconLife.Core/Chat/StreamCancellationManager.cs)

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)

### AI Client Interfaces and Discovery
- IAIClientFactory: Discovers AI client factories via reflection; provides config keys metadata and options.
- IAIClient: AI client interface used by controllers to interact with configured providers.
- Discovery:
  - Auto-discovers factories across assemblies.
  - Builds localized display names and options for configuration UI.
- Usage:
  - Get AI models endpoint queries factory for model options.
  - Save AI config applies per-being overrides or global defaults.

**Section sources**
- [IAIClientFactory.cs](file://src/SiliconLife.Common/AI/IAIClientFactory.cs)
- [IAIClient.cs](file://src/SiliconLife.Common/AI/IAIClient.cs)
- [BeingController.cs:365-414](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L365-L414)
- [InitController.cs:268-315](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L268-L315)

### Logging Endpoints
- LogController provides paginated logs with filtering by level, beingId/system, and date range.
- Levels endpoint returns localized level names for UI.

**Section sources**
- [LogController.cs:59-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L136)
- [LogController.cs:145-166](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L145-L166)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)

### Administrative Controls
- SystemController: POST /api/system/shutdown is restricted to localhost.
- PermissionController: Saves permission callback code with compile and security scan steps.

**Section sources**
- [SystemController.cs:33-79](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L33-L79)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)

## Dependency Analysis
Controllers depend on core services resolved via ServiceLocator. Key dependencies include:
- ChatSystem: For chat sessions, messages, and metrics.
- SiliconBeingManager: For beings, souls, tasks, timers, and work notes.
- IProjectManager: For project lifecycle and work notes.
- GlobalACL/PermissionManager: For permission policies and callbacks.
- IStorage/ITimeStorage/IWorkNoteStorage: For persistence.
- Config/AppConfigData: For runtime configuration and AI client settings.

```mermaid
graph LR
ChatCtrl["ChatController"] --> ChatSys["ChatSystem"]
ChatCtrl --> BeingMgr["SiliconBeingManager"]
ChatCtrl --> Router["Router"]
BeingCtrl["BeingController"] --> BeingMgr
BeingCtrl --> ACL["GlobalACL / PermissionManager"]
LogCtrl["LogController"] --> LogMgr["LogManager"]
ProjCtrl["ProjectController"] --> ProjMgr["IProjectManager"]
ProjCtrl --> BeingMgr
MemCtrl["MemoryController"] --> BeingMgr
MemCtrl --> Storage["IStorage / ITimeStorage / IWorkNoteStorage"]
SysCtrl["SystemController"] --> Router
ConfCtrl["ConfigController"] --> ConfigSvc["Config / AppConfigData"]
ConfCtrl --> ACL
```

**Diagram sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [LogController.cs:25-29](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L25-L29)
- [ProjectController.cs:23-27](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs#L23-L27)
- [MemoryController.cs:25-29](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L25-L29)
- [SystemController.cs:26-27](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L26-L27)
- [ConfigController.cs:24-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L24-L31)

**Section sources**
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [IProjectManager.cs](file://src/SiliconLife.Core/Project/IProjectManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IWorkNoteStorage.cs](file://src/SiliconLife.Core/Storage/IWorkNoteStorage.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
- [AppConfigData.cs](file://src/SiliconLife.App/Data/AppConfigData.cs)

## Performance Considerations
- SSE streaming: Keep channelIds scoped; avoid broadcasting to unneeded channels to reduce overhead.
- Pagination: Use page/pageSize parameters for logs, memory, and project work notes to limit payload sizes.
- File uploads: Respect size limits and validate MIME types; store in appropriate storage backend.
- Memory queries: Apply filters early (keyword, type, date range) to minimize dataset size.
- AI config discovery: Cache factory metadata where feasible to reduce reflection overhead.

## Troubleshooting Guide
Common issues and resolutions:
- Invalid or missing IDs:
  - Ensure GUID parameters (id, beingId, channelId) are valid; endpoints return { error: "..." } or { success: false, error: "..." } on failure.
- Upload failures:
  - Verify file size (< 100MB), path traversal prevention, and proper multipart/form-data or JSON body format.
- SSE not receiving updates:
  - Confirm channelId query parameter and that Router is properly handling the stream registration.
- Permission callback save errors:
  - Compilation failures indicate invalid code; review compile errors and security scan results.
- Shutdown restrictions:
  - POST /api/system/shutdown only accepts localhost requests; verify network configuration.

**Section sources**
- [ChatController.cs:375-396](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L375-L396)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [ChatController.cs:407-447](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L407-L447)
- [PermissionController.cs:233-258](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L233-L258)
- [SystemController.cs:48-55](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L48-L55)

## Conclusion
This API reference documents REST endpoints and SSE streaming for Silicon Life Collective’s web server. Controllers expose comprehensive functionality for chat, knowledge, logging, permissions, configuration, dashboard, memory, tasks, projects, and work notes. SSE enables real-time chat updates, while robust request validation and error responses ensure predictable behavior. Administrators can manage system shutdown and permissions, and developers can integrate via documented endpoints and schemas.

## Appendices

### Authentication and Authorization
- Authentication: Not enforced at the controller level in the analyzed files; access control depends on application configuration and middleware.
- Authorization:
  - PermissionController requires valid beingId and being existence.
  - SystemController restricts shutdown to localhost.
  - Many endpoints assume a valid user context (userId) for chat operations.

**Section sources**
- [PermissionController.cs:47-75](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L47-L75)
- [SystemController.cs:48-55](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L48-L55)
- [ChatController.cs:41-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L41-L42)

### Rate Limiting and Versioning
- Rate limiting: Not implemented in the analyzed controllers.
- Versioning: No explicit version prefix observed in URLs; consider adding version segments (e.g., /v1/) in future iterations for backward compatibility.

### Backward Compatibility
- Prefer additive changes to request/response schemas.
- Maintain stable GUID-based identifiers across endpoints.
- Keep query parameter names consistent; introduce deprecation notices before removal.
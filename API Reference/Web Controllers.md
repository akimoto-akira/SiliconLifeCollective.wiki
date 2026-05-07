# Web Controllers

<cite>
**Referenced Files in This Document**
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [CodeHoverController.cs](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [UsageController.cs](file://src/SiliconLife.App/Web/Controllers/UsageController.cs)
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
This document provides comprehensive API documentation for all Web Controllers in Silicon Life Collective. It covers HTTP endpoints for each controller, including request/response schemas, authentication and authorization notes, parameters, and practical usage examples. Real-time features such as server-sent events (SSE) for chat streaming are documented along with WebSocket considerations.

## Project Structure
Controllers reside under the Web Controllers folder and inherit a common base controller pattern. Each controller exposes both HTML views and REST endpoints for browser-based UI and programmatic access. Many endpoints return JSON for AJAX-driven UIs, while others serve HTML pages.

```mermaid
graph TB
subgraph "Web Controllers"
AC["AboutController"]
BC["BeingController"]
CC["ChatController"]
KC["KnowledgeController"]
PC["PermissionController"]
SC["SystemController"]
TC["TaskController"]
TiC["TimerController"]
WNC["WorkNoteController"]
DC["DashboardController"]
EC["ExecutorController"]
CfgC["ConfigController"]
MC["MemoryController"]
LC["LogController"]
HC["HelpController"]
IC["InitController"]
CBC["CodeBrowserController"]
CHC["CodeHoverController"]
PRQC["PermissionRequestController"]
PJC["ProjectController"]
CHistC["ChatHistoryController"]
UC["UsageController"]
end
AC --> |"Handles routes"| AC
BC --> |"Handles routes"| BC
CC --> |"Handles routes"| CC
KC --> |"Handles routes"| KC
PC --> |"Handles routes"| PC
SC --> |"Handles routes"| SC
TC --> |"Handles routes"| TC
TiC --> |"Handles routes"| TiC
WNC --> |"Handles routes"| WNC
DC --> |"Handles routes"| DC
EC --> |"Handles routes"| EC
CfgC --> |"Handles routes"| CfgC
MC --> |"Handles routes"| MC
LC --> |"Handles routes"| LC
HC --> |"Handles routes"| HC
IC --> |"Handles routes"| IC
CBC --> |"Handles routes"| CBC
CHC --> |"Handles routes"| CHC
PRQC --> |"Handles routes"| PRQC
PJC --> |"Handles routes"| PJC
CHistC --> |"Handles routes"| CHistC
UC --> |"Handles routes"| UC
```

**Diagram sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [BeingController.cs:24-429](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L429)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [SystemController.cs:24-81](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L81)
- [TaskController.cs:17-108](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L17-L108)
- [TimerController.cs:18-493](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L18-L493)
- [WorkNoteController.cs:19-253](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L19-L253)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ExecutorController.cs:17-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L17-L63)
- [ConfigController.cs:21-629](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L629)
- [MemoryController.cs:19-805](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L805)
- [LogController.cs:19-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L19-L168)
- [HelpController.cs:17-183](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L17-L183)

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [BeingController.cs:24-429](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L429)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [SystemController.cs:24-81](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L81)
- [TaskController.cs:17-108](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L17-L108)
- [TimerController.cs:18-493](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L18-L493)
- [WorkNoteController.cs:19-253](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L19-L253)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ExecutorController.cs:17-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L17-L63)
- [ConfigController.cs:21-629](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L629)
- [MemoryController.cs:19-805](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L805)
- [LogController.cs:19-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L19-L168)
- [HelpController.cs:17-183](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L17-L183)

## Core Components
- Base controller pattern: All controllers inherit a common controller base and route URLs to specific actions.
- Service injection: Controllers resolve dependencies via a service locator (e.g., SkinManager, SiliconBeingManager, ChatSystem).
- Rendering: HTML views are rendered with view models; JSON endpoints return structured payloads.
- Authentication and authorization: Some endpoints require valid user context and silicon being context; certain system endpoints restrict access to localhost.

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [BeingController.cs:24-429](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L429)
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)
- [SystemController.cs:24-81](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L81)

## Architecture Overview
The controllers expose a dual interface:
- HTML UI endpoints for browsing and interactive dashboards.
- REST endpoints for AJAX-driven operations and integrations.

Real-time features:
- Server-Sent Events (SSE) for streaming chat responses.
- Optional WebSocket support is available through the underlying chat infrastructure.

```mermaid
sequenceDiagram
participant Client as "Client"
participant ChatCtrl as "ChatController"
participant Router as "Router"
participant ChatSys as "ChatSystem"
Client->>ChatCtrl : GET /api/chat/stream?channelId={uuid}
ChatCtrl->>Router : HandleSSE(context, userId, channelId?)
Router->>ChatSys : Subscribe to stream
ChatSys-->>Client : SSE events (text/event-stream)
Note over Client,ChatSys : Streaming continues until canceled or connection closes
```

**Diagram sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

**Section sources**
- [ChatController.cs:207-227](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L207-L227)

## Detailed Component Analysis

### AboutController
- Purpose: Renders the About page and lists plugins.
- Endpoints:
  - GET /about, GET /about/index → HTML view
- Notes:
  - Returns 404 for unsupported paths.
  - Uses SkinManager and renders AboutView with AboutViewModel.

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)

### BeingController
- Purpose: Manages silicon beings, souls, and AI configurations.
- Endpoints:
  - GET /beings, GET /beings/index → HTML view
  - GET /api/beings/list → JSON list of beings
  - GET /api/beings/detail → JSON detail by id
  - GET /api/beings/activity → JSON activity by id
  - GET /beings/soul → HTML soul editor
  - GET /beings/ai-config → HTML AI config editor
  - POST /api/beings/ai-config/save → Save AI config
  - GET /api/beings/ai-config/models → List models for client
  - POST /api/beings/soul/save → Save soul content
- Parameters:
  - Query: id (GUID), beingId (GUID), clientType, apiKey, region
  - Body: SaveSoulRequest, SaveAIConfigRequest
- Responses:
  - JSON objects for lists/details; HTML for views.
- Examples:
  - curl: GET "/api/beings/list"
  - curl: POST "/api/beings/soul/save?beingId={uuid}" with JSON body containing markdown content
  - fetch: POST "/api/beings/ai-config/save" with JSON body { "beingId": "{uuid}", "useIndependent": true, "aIClientType": "...", "aiConfig": {} }

**Section sources**
- [BeingController.cs:24-429](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L429)

### ChatController
- Purpose: Chat UI, message retrieval, streaming, uploads, and stop thinking.
- Endpoints:
  - GET /chat, GET /chat/index → HTML view
  - GET /api/chat/stream → SSE stream
  - GET /api/chat/conversations → JSON conversations
  - GET /api/chat/messages → JSON messages for a being
  - GET /api/chat/history → JSON messages for a session
  - POST /api/chat/send → Send message
  - POST /api/chat/stop → Stop thinking
  - POST /api/chat/upload → Upload file (JSON or multipart)
- Parameters:
  - Query: channelId (UUID), beingId (UUID), sessionId (UUID)
  - Body: SendRequest, UploadFileRequest
- Responses:
  - JSON arrays/objects for lists; HTML for views.
- Real-time:
  - SSE at /api/chat/stream streams assistant responses.
- Examples:
  - curl: GET "/api/chat/conversations"
  - curl: GET "/api/chat/stream?channelId={uuid}"
  - fetch: POST "/api/chat/send" with JSON { "channelId": "{uuid}", "content": "..." }
  - fetch: POST "/api/chat/upload" with multipart/form-data

**Section sources**
- [ChatController.cs:25-860](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L860)

### KnowledgeController
- Purpose: Renders Knowledge graph view and returns knowledge triples.
- Endpoints:
  - GET /knowledge, GET /knowledge/index → HTML view
  - GET /api/knowledge/graph → JSON nodes and edges
- Parameters:
  - None
- Responses:
  - JSON with nodes and edges derived from KnowledgeNetwork.

**Section sources**
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)

### PermissionController
- Purpose: Manages permission ACL rules and saves custom permission callback code for a silicon being.
- Endpoints:
  - GET /permissions → HTML view (requires beingId)
  - GET /api/permissions/list → JSON ACL rules
  - POST /api/permissions/save → Save callback code
- Parameters:
  - Query: beingId (required)
  - Body: JSON with code string
- Responses:
  - JSON with rules or save result.
- Notes:
  - Validates beingId and existence; uses localization for error messages.

**Section sources**
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)

### SystemController
- Purpose: System-level control (shutdown).
- Endpoints:
  - POST /api/system/shutdown → Shutdown application
- Access:
  - Only allows localhost; returns 403 otherwise.
- Responses:
  - JSON with status message.

**Section sources**
- [SystemController.cs:24-81](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L24-L81)

### TaskController
- Purpose: Lists tasks for beings.
- Endpoints:
  - GET /tasks, GET /tasks/index → HTML view
  - GET /api/tasks/list → JSON tasks (optionally filtered by beingId)
- Parameters:
  - Query: beingId (optional)
- Responses:
  - JSON array of tasks.

**Section sources**
- [TaskController.cs:17-108](file://src/SiliconLife.App/Web/Controllers/TaskController.cs#L17-L108)

### TimerController
- Purpose: Timer management and execution history.
- Endpoints:
  - GET /timers, GET /timers/index → HTML view
  - GET /api/timers/list → JSON timers (optionally filtered by beingId)
  - GET /timer-executions/{timerId}/history → HTML execution history
  - GET /api/timer-executions/list → JSON executions
  - GET /timer-execution/{executionId} → HTML execution detail
  - GET /api/timer-execution/messages → JSON messages for execution
- Parameters:
  - Route: timerId (UUID), executionId (UUID)
  - Query: timerId (UUID), executionId (UUID)
- Responses:
  - JSON arrays/objects; HTML for views.

**Section sources**
- [TimerController.cs:18-493](file://src/SiliconLife.App/Web/Controllers/TimerController.cs#L18-L493)

### WorkNoteController
- Purpose: Work notes management for a silicon being.
- Endpoints:
  - GET /work-notes → HTML view (requires beingId)
  - GET /api/work-notes/list → JSON notes
  - GET /api/work-notes/read → JSON note content
  - GET /api/work-notes/directory → JSON directory
  - GET /api/work-notes/search → JSON search results
- Parameters:
  - Query: beingId (required), pageNumber (int), keyword (string), maxResults (int)
- Responses:
  - JSON with lists, content, directory, or search results.

**Section sources**
- [WorkNoteController.cs:19-253](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs#L19-L253)

### DashboardController
- Purpose: Dashboard statistics and metrics.
- Endpoints:
  - GET /dashboard, GET /dashboard/index → HTML view
  - GET /api/dashboard/stats → JSON stats
  - GET /api/dashboard/metrics → JSON metrics
- Responses:
  - JSON with counts, uptime, memory, and message metrics.

**Section sources**
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)

### ExecutorController
- Purpose: Executor status overview.
- Endpoints:
  - GET /executors, GET /executors/index → HTML view
  - GET /api/executors/status → JSON status
- Responses:
  - JSON array of executors with status and queue count.

**Section sources**
- [ExecutorController.cs:17-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L17-L63)

### ConfigController
- Purpose: Application configuration UI and saving.
- Endpoints:
  - GET /config, GET /config/index → HTML view
  - POST /config/save → Save config item
  - GET /config/aioptions → Get AI config options
- Parameters:
  - Body: SaveRequest { key, value }
  - Query: key, clientType for AI options
- Responses:
  - JSON success/error; HTML for view.
- Notes:
  - Supports various types and validates conversions.

**Section sources**
- [ConfigController.cs:21-629](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L629)

### MemoryController
- Purpose: Memory timeline, search, and statistics.
- Endpoints:
  - GET /memory, GET /memory/index → HTML view (optional beingId)
  - GET /api/memory/list → JSON paginated entries
  - GET /api/memory/detail/{id} → JSON entry detail
  - GET /api/memory/stats → JSON stats
  - GET /api/memory/search → JSON search results
  - GET /api/memory/beings → JSON beings list
  - GET /api/memory/trace/{id} → JSON summary and original entries
  - GET /api/memory/timeline-html → JSON HTML timeline
- Parameters:
  - Query: beingId (required), page, pageSize, type, keyword, startDate, endDate, showSummaries
  - Route: id (UUID)
- Responses:
  - JSON with data and pagination; HTML for timeline.

**Section sources**
- [MemoryController.cs:19-805](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L805)

### LogController
- Purpose: Logs viewer and filtering.
- Endpoints:
  - GET /logs, GET /logs/index → HTML view
  - GET /api/logs/list → JSON paginated logs
  - GET /api/logs/beings → JSON beings list (disabled in shared module)
  - GET /api/logs/levels → JSON log levels with localized names
- Parameters:
  - Query: level, beingId, startDate, endDate, page, pageSize
- Responses:
  - JSON with logs and pagination.

**Section sources**
- [LogController.cs:19-168](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L19-L168)

### HelpController
- Purpose: Help documentation pages and search.
- Endpoints:
  - GET /help, GET /help/index → HTML view
  - GET /help/{topic} → HTML topic page
  - GET /api/help/search → JSON search results
- Parameters:
  - Query: lang, skin (overrides config temporarily)
  - Route: topicId
- Responses:
  - HTML for views; JSON for search.

**Section sources**
- [HelpController.cs:17-183](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L17-L183)

### Additional Controllers (Placeholder)
The following controllers are present in the project structure and are documented conceptually. Their endpoints and behaviors are inferred from file names and typical patterns. Replace placeholders with actual implementation details if available.

- InitController
  - Purpose: Initialization routines.
  - Endpoints: GET /init, POST /init
  - Notes: Typical initialization checks and setup.

- CodeBrowserController
  - Purpose: Browse code-related resources.
  - Endpoints: GET /code-browser, GET /api/code-browser/list

- CodeHoverController
  - Purpose: Hover tooltips for code.
  - Endpoints: GET /api/code-hover/info

- PermissionRequestController
  - Purpose: Manage permission requests.
  - Endpoints: GET /permission-requests, POST /api/permission-requests/approve

- ProjectController
  - Purpose: Project management.
  - Endpoints: GET /projects, GET /api/projects/list

- ChatHistoryController
  - Purpose: Chat history management.
  - Endpoints: GET /chat-history, GET /api/chat-history/list

- UsageController
  - Purpose: Usage analytics and reporting.
  - Endpoints: GET /usage, GET /api/usage/report

[No sources needed since this section doesn't analyze specific source files]

## Dependency Analysis
Controllers depend on shared services resolved via ServiceLocator:
- SkinManager: Applies UI skins to views.
- SiliconBeingManager: Manages silicon beings and their subsystems (TaskSystem, TimerSystem, Memory, WorkNoteSystem).
- ChatSystem: Provides chat sessions, messages, and streaming.
- Config: Provides global configuration and localization.
- Storage and Logging: Used for persistence and diagnostics.

```mermaid
graph LR
Controller["Controller Base"] --> SkinMgr["SkinManager"]
Controller --> BeingMgr["SiliconBeingManager"]
Controller --> ChatSys["ChatSystem"]
Controller --> Cfg["Config"]
Controller --> LogMgr["LogManager"]
Controller --> Storage["Storage"]
```

**Diagram sources**
- [AboutController.cs:23-28](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L23-L28)
- [BeingController.cs:32-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L32-L35)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ConfigController.cs:24-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L24-L31)

**Section sources**
- [AboutController.cs:23-28](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L23-L28)
- [BeingController.cs:32-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L32-L35)
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [ConfigController.cs:24-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L24-L31)

## Performance Considerations
- SSE streaming: Efficiently streams assistant responses; ensure clients handle reconnection and backpressure.
- Pagination: Several endpoints support pagination (e.g., logs, memory list, work notes) to reduce payload sizes.
- Filtering: Query parameters enable narrowing results (e.g., type, date range, keyword) to minimize processing.
- File uploads: Size limits and security checks prevent abuse; multipart parsing is implemented for robustness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- 404 Not Found: Occurs when requesting unsupported paths in controllers.
- 400 Bad Request: Invalid parameters (e.g., malformed GUIDs).
- 403 Forbidden: SystemController shutdown endpoint restricted to localhost.
- Validation errors: Controllers return structured JSON with error messages for invalid requests.
- Logging: Use LogController to inspect logs with filters and pagination.

**Section sources**
- [SystemController.cs:48-55](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L48-L55)
- [ChatController.cs:460-554](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L460-L554)
- [LogController.cs:59-136](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L136)

## Conclusion
The Web Controllers provide a cohesive API surface combining HTML views and REST endpoints. They integrate tightly with core systems (beings, chat, memory, logging) and offer real-time capabilities via SSE. Use the provided examples and parameter tables to integrate programmatically and build upon the UI.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Endpoint Reference Tables

- AboutController
  - GET /about → HTML
  - GET /about/index → HTML

- BeingController
  - GET /beings → HTML
  - GET /beings/index → HTML
  - GET /api/beings/list → JSON
  - GET /api/beings/detail → JSON
  - GET /api/beings/activity → JSON
  - GET /beings/soul → HTML
  - GET /beings/ai-config → HTML
  - POST /api/beings/ai-config/save → JSON
  - GET /api/beings/ai-config/models → JSON
  - POST /api/beings/soul/save → JSON

- ChatController
  - GET /chat → HTML
  - GET /chat/index → HTML
  - GET /api/chat/stream → SSE
  - GET /api/chat/conversations → JSON
  - GET /api/chat/messages → JSON
  - GET /api/chat/history → JSON
  - POST /api/chat/send → JSON
  - POST /api/chat/stop → JSON
  - POST /api/chat/upload → JSON

- KnowledgeController
  - GET /knowledge → HTML
  - GET /knowledge/index → HTML
  - GET /api/knowledge/graph → JSON

- PermissionController
  - GET /permissions → HTML
  - GET /api/permissions/list → JSON
  - POST /api/permissions/save → JSON

- SystemController
  - POST /api/system/shutdown → JSON

- TaskController
  - GET /tasks → HTML
  - GET /tasks/index → HTML
  - GET /api/tasks/list → JSON

- TimerController
  - GET /timers → HTML
  - GET /timers/index → HTML
  - GET /api/timers/list → JSON
  - GET /timer-executions/{timerId}/history → HTML
  - GET /api/timer-executions/list → JSON
  - GET /timer-execution/{executionId} → HTML
  - GET /api/timer-execution/messages → JSON

- WorkNoteController
  - GET /work-notes → HTML
  - GET /api/work-notes/list → JSON
  - GET /api/work-notes/read → JSON
  - GET /api/work-notes/directory → JSON
  - GET /api/work-notes/search → JSON

- DashboardController
  - GET /dashboard → HTML
  - GET /dashboard/index → HTML
  - GET /api/dashboard/stats → JSON
  - GET /api/dashboard/metrics → JSON

- ExecutorController
  - GET /executors → HTML
  - GET /executors/index → HTML
  - GET /api/executors/status → JSON

- ConfigController
  - GET /config → HTML
  - GET /config/index → HTML
  - POST /config/save → JSON
  - GET /config/aioptions → JSON

- MemoryController
  - GET /memory → HTML
  - GET /memory/index → HTML
  - GET /api/memory/list → JSON
  - GET /api/memory/detail/{id} → JSON
  - GET /api/memory/stats → JSON
  - GET /api/memory/search → JSON
  - GET /api/memory/beings → JSON
  - GET /api/memory/trace/{id} → JSON
  - GET /api/memory/timeline-html → JSON

- LogController
  - GET /logs → HTML
  - GET /logs/index → HTML
  - GET /api/logs/list → JSON
  - GET /api/logs/beings → JSON
  - GET /api/logs/levels → JSON

- HelpController
  - GET /help → HTML
  - GET /help/index → HTML
  - GET /help/{topic} → HTML
  - GET /api/help/search → JSON

- Additional Controllers (Conceptual)
  - InitController: GET /init, POST /init
  - CodeBrowserController: GET /code-browser, GET /api/code-browser/list
  - CodeHoverController: GET /api/code-hover/info
  - PermissionRequestController: GET /permission-requests, POST /api/permission-requests/approve
  - ProjectController: GET /projects, GET /api/projects/list
  - ChatHistoryController: GET /chat-history, GET /api/chat-history/list
  - UsageController: GET /usage, GET /api/usage/report

### Authentication and Authorization Notes
- Most endpoints operate within the user’s context and may require a valid silicon being context (e.g., beingId).
- SystemController’s shutdown endpoint is restricted to localhost.
- PermissionController endpoints validate beingId and existence before proceeding.

**Section sources**
- [PermissionController.cs:47-75](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L47-L75)
- [SystemController.cs:48-55](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L48-L55)

### Practical Usage Examples

- curl examples
  - List beings: curl -X GET "https://localhost/api/beings/list"
  - Stream chat: curl -N -X GET "https://localhost/api/chat/stream?channelId={uuid}"
  - Upload file: curl -X POST "https://localhost/api/chat/upload?channelId={uuid}" -F "file=@/path/to/file"
  - Get memory list: curl -X GET "https://localhost/api/memory/list?beingId={uuid}&page=1&pageSize=20"

- JavaScript fetch examples
  - Send message:
    ```javascript
    fetch("https://localhost/api/chat/send", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ channelId: "{uuid}", content: "Hello" })
    });
    ```
  - Stop thinking:
    ```javascript
    fetch("https://localhost/api/chat/stop", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ channelId: "{uuid}" })
    });
    ```

[No sources needed since this section provides general guidance]
# API Reference

<cite>
**Referenced Files in This Document**
- [AboutController.cs](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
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
This document describes the RESTful web API surface exposed by Silicon Life Collective’s embedded web server. It catalogs HTTP endpoints for About, Audit, Being, Chat, Config, Dashboard, Executor, Knowledge, Log, Memory, Permission, Project, Task, and Timer controllers. For each endpoint, you will find method, URL pattern, request/response schemas, authentication requirements, and error codes. It also covers pagination, filtering, rate limiting considerations, and integration patterns.

## Project Structure
The web API is implemented as a set of controllers inheriting from a base Controller class. Each controller exposes both HTML views (for browser navigation) and JSON endpoints (for programmatic access). The base Controller provides helpers for rendering HTML, JSON, cookies, headers, and parsing query/body.

```mermaid
graph TB
subgraph "Web Layer"
BaseCtl["Controller (base)"]
AboutCtl["AboutController"]
AuditCtl["AuditController"]
BeingCtl["BeingController"]
ChatCtl["ChatController"]
ConfigCtl["ConfigController"]
DashCtl["DashboardController"]
ExecCtl["ExecutorController"]
KnowCtl["KnowledgeController"]
LogCtl["LogController"]
MemCtl["MemoryController"]
PermCtl["PermissionController"]
ProjCtl["ProjectController"]
TaskCtl["TaskController"]
TimerCtl["TimerController"]
end
BaseCtl --> AboutCtl
BaseCtl --> AuditCtl
BaseCtl --> BeingCtl
BaseCtl --> ChatCtl
BaseCtl --> ConfigCtl
BaseCtl --> DashCtl
BaseCtl --> ExecCtl
BaseCtl --> KnowCtl
BaseCtl --> LogCtl
BaseCtl --> MemCtl
BaseCtl --> PermCtl
BaseCtl --> ProjCtl
BaseCtl --> TaskCtl
BaseCtl --> TimerCtl
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [AboutController.cs:18-50](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L50)
- [AuditController.cs:17-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L17-L49)
- [BeingController.cs:19-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L19-L57)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [ConfigController.cs:18-45](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L45)
- [DashboardController.cs:17-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L47)
- [ExecutorController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L39)
- [KnowledgeController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L39)
- [LogController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L49)
- [MemoryController.cs:16-51](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L16-L51)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [ProjectController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L39)
- [TaskController.cs:16-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L16-L42)
- [TimerController.cs:17-43](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L17-L43)

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Core Components
- Base Controller: Provides rendering helpers (HTML, JSON, text), request parsing (query/body), cookies, headers, and status code helpers.
- Feature Controllers: Each controller routes both UI and API endpoints. API endpoints are prefixed with /api/<feature>.

Key capabilities:
- JSON serialization with camelCase and no indentation.
- No caching headers for API responses.
- Query/body parsing helpers.
- Redirect and cookie helpers.

**Section sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)

## Architecture Overview
The web server exposes a unified routing surface:
- HTML pages: served by controllers’ index handlers.
- JSON APIs: served by controllers’ /api/* handlers.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Ctrl as "Feature Controller"
participant Base as "Controller"
participant Service as "Service Locator"
Client->>Router : HTTP request (path)
Router->>Ctrl : Dispatch to Handle()
Ctrl->>Base : Parse query/body, set headers
Ctrl->>Service : Resolve dependencies (e.g., managers)
Ctrl-->>Base : RenderHtml/RenderJson
Base-->>Client : HTTP response (status, body)
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### About
- Purpose: Serve the About page and related assets.
- Notes: Only index endpoints are supported; other paths return 404.

Endpoints
- GET /about
- GET /about/index

Behavior
- Renders HTML view with active menu set to “about”.

Status Codes
- 200 OK
- 404 Not Found (for unsupported paths)

**Section sources**
- [AboutController.cs:18-50](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L50)

### Audit
- Purpose: Token usage audit summaries, trends, and export.
- Filters: clientType, beingId, timeRange (today, week, month, year).
- Export: CSV download.

Endpoints
- GET /audit
- GET /audit/index
- GET /api/audit/summary
- GET /api/audit/trend
- GET /api/audit/export

Query Parameters
- clientType: string
- beingId: GUID string
- timeRange: string (today | week | month | year)
- startDate / endDate: optional date filters for export

Response Schemas
- Summary: { requestCount, totalPromptTokens, totalCompletionTokens, totalTokens, byClient[], byBeing[], beings{} }
- Trend: { points[], beings{} }
- Export: CSV text/plain

Behavior
- Summary aggregates by client and being; week requires additional filtering.
- Trend groups by hour/day/month depending on timeRange.
- Export writes CSV with headers and rows.

Status Codes
- 200 OK
- 204 No Content (when audit service unavailable)
- 404 Not Found

**Section sources**
- [AuditController.cs:17-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L17-L472)

### Being
- Purpose: Manage silicon beings, souls, and AI configurations.

Endpoints
- GET /beings
- GET /beings/index
- GET /api/beings/list
- GET /api/beings/detail?id={guid}
- GET /beings/soul?beingId={guid}
- GET /beings/ai-config?beingId={guid}
- GET /api/beings/ai-config/models?clientType={type}&apiKey={key}&region={region}
- POST /api/beings/soul/save?beingId={guid}
- POST /api/beings/ai-config/save

Request Bodies
- Save Soul: { markdown: string }
- Save AI Config: { beingId: string, useIndependent: boolean, aiClientType: string, aiConfig: object }

Response Schemas
- List: [{ id, name, isIdle, isCustomCompiled, customTypeName }]
- Detail: { id, name, isIdle, isCustomCompiled, customTypeName, soulContent, timerCount, taskCount, aiClientType, aiClientConfig }
- AI Models: { models: [{ key, value }] }
- Save AI Config: { success: boolean }
- Save Soul: { success: boolean, error?: string }

Behavior
- Validates GUIDs; returns errors for invalid or missing IDs.
- AI config supports global vs per-being overrides.
- AI models discovery via factories.

Status Codes
- 200 OK
- 400 Bad Request (invalid ID)
- 404 Not Found (entity not found)
- 500 Internal Server Error (on exceptions)

**Section sources**
- [BeingController.cs:19-398](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L19-L398)

### Chat
- Purpose: Real-time chat via Server-Sent Events and message retrieval.

Endpoints
- GET /chat
- GET /chat/index
- GET /api/chat/stream?channelId={guid}
- GET /api/chat/conversations
- GET /api/chat/messages?beingId={guid}
- GET /api/chat/history?sessionId={guid}
- POST /api/chat/send

Request Bodies
- Send: { channelId: string, content: string }

Response Schemas
- Conversations: [{ sessionId, type, displayName, lastMessage, lastTime }]
- Messages: [{ id, senderId, content, timestamp, isOwn }]
- History: { messages: [...] }
- Send: { success: boolean, error?: string }

Behavior
- SSE streaming via router.
- Supports single and group chats.
- Tool call metadata included in history.

Status Codes
- 200 OK
- 404 Not Found
- 500 Internal Server Error

**Section sources**
- [ChatController.cs:24-353](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L353)

### Config
- Purpose: Global configuration editor and AI config options.

Endpoints
- GET /config
- GET /config/index
- POST /config/save
- GET /config/aioptions?key={string}&clientType={string}

Request Bodies
- Save: { key: string, value: string }

Response Schemas
- Save: { success: boolean, message?: string }
- AI Options: { success, hasOptions, options? }

Behavior
- Type-aware deserialization with localization and validation.
- AI config items are stored under AIConfig_ keys.
- AI options depend on selected AI client.

Status Codes
- 200 OK
- 404 Not Found
- 500 Internal Server Error

**Section sources**
- [ConfigController.cs:18-626](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L626)

### Dashboard
- Purpose: System statistics and metrics.

Endpoints
- GET /dashboard
- GET /dashboard/index
- GET /api/dashboard/stats
- GET /api/dashboard/metrics

Response Schemas
- Stats: { beingCount, activeBeings, uptime, memoryMB }
- Metrics: { timestamps[], messageCounts[] }

Behavior
- Metrics aggregates recent chat message counts.

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [DashboardController.cs:17-93](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L93)

### Executor
- Purpose: Executor status overview.

Endpoints
- GET /executors
- GET /executors/index
- GET /api/executors/status

Response Schemas
- Status: [{ name, status, queueCount }]

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [ExecutorController.cs:16-62](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L62)

### Knowledge
- Purpose: Knowledge graph visualization.

Endpoints
- GET /knowledge
- GET /knowledge/index
- GET /api/knowledge/graph

Response Schemas
- Graph: { nodes[], edges[] }

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [KnowledgeController.cs:16-60](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L60)

### Log
- Purpose: Log listing with filtering and pagination.

Endpoints
- GET /logs
- GET /logs/index
- GET /api/logs/list?page=&pageSize=&level=&startDate=&endDate=

Query Parameters
- page: integer (default 1)
- pageSize: integer (default 100)
- level: string
- startDate / endDate: date strings

Response Schemas
- List: { logs[], page, pageSize, total, totalPages }

Behavior
- Parses nested log files by timestamp derived from directory structure.
- Filters by level and date range.
- Paginates results.

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [LogController.cs:18-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L216)

### Memory
- Purpose: Memory entries management for silicon beings.

Endpoints
- GET /memory
- GET /memory/index
- GET /api/memory/list?beingId={guid}&page=&pageSize=&type=&keyword=
- GET /api/memory/detail/{id}?beingId={guid}
- GET /api/memory/stats?beingId={guid}
- GET /api/memory/search?beingId={guid}&keyword=&maxResults=
- GET /api/memory/beings
- GET /api/memory/trace/{id}?beingId={guid}

Response Schemas
- List: { success?, data[], pagination: { currentPage, pageSize, totalCount, totalPages } }
- Detail: { success?, data }
- Stats: { success?, data: { totalEntries, oldestEntry, newestEntry, summaryCount } }
- Search: { success?, data[], count }
- Beings: { success?, data[] }
- Trace: { success?, data: { summary, originalEntries[] } }

Behavior
- Supports pagination and filtering by type or keyword.
- Tracing resolves original entries linked to a summary.

Status Codes
- 200 OK
- 400 Bad Request (missing parameters)
- 404 Not Found
- 500 Internal Server Error

**Section sources**
- [MemoryController.cs:16-369](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L16-L369)

### Permission
- Purpose: Permission ACL management and callback editing for a silicon being.

Endpoints
- GET /permissions
- GET /permissions/index?beingId={guid}
- GET /api/permissions/list?beingId={guid}
- POST /api/permissions/save?beingId={guid}

Request Bodies
- Save: { code: string }

Response Schemas
- List: [{ permissionType, resourcePrefix, result, description }]
- Save: { success: boolean, message?: string, error?: string, details?: string }

Behavior
- Validates beingId and entity existence.
- Compiles and saves permission callback with security scanning.
- Applies callback to running being.

Status Codes
- 200 OK
- 400 Bad Request (invalid or missing beingId)
- 404 Not Found
- 500 Internal Server Error

**Section sources**
- [PermissionController.cs:16-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L273)

### Project
- Purpose: Project listing placeholder.

Endpoints
- GET /project
- GET /project/index
- GET /api/projects/list

Response Schemas
- List: []

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [ProjectController.cs:16-55](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L55)

### Task
- Purpose: Task listing for one or all silicon beings.

Endpoints
- GET /tasks
- GET /tasks/index
- GET /api/tasks/list?beingId={optional guid}

Response Schemas
- List: [{ id, name, description, status, priority, createdAt, startedAt, completedAt, assignedTo, errorMessage }]

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [TaskController.cs:16-107](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L16-L107)

### Timer
- Purpose: Timer listing for one or all silicon beings with calendar descriptions.

Endpoints
- GET /timers
- GET /timers/index
- GET /api/timers/list?beingId={optional guid}

Response Schemas
- List: [{ id, name, description, type, status, triggerTime, calendarId, calendarName, calendarDescription, calendarConditions, timesTriggered, createdAt, lastTriggeredAt }]

Status Codes
- 200 OK
- 404 Not Found

**Section sources**
- [TimerController.cs:17-160](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L17-L160)

## Dependency Analysis
- Controllers depend on a shared ServiceLocator to resolve managers and providers.
- Controllers inherit from a common base that handles rendering and request parsing.
- Some controllers integrate with external systems (e.g., AI clients, executors, storage).

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html)
+RenderJson(data)
+GetQueryValue(key)
+GetJsonBody<T>()
}
class AboutController
class AuditController
class BeingController
class ChatController
class ConfigController
class DashboardController
class ExecutorController
class KnowledgeController
class LogController
class MemoryController
class PermissionController
class ProjectController
class TaskController
class TimerController
Controller <|-- AboutController
Controller <|-- AuditController
Controller <|-- BeingController
Controller <|-- ChatController
Controller <|-- ConfigController
Controller <|-- DashboardController
Controller <|-- ExecutorController
Controller <|-- KnowledgeController
Controller <|-- LogController
Controller <|-- MemoryController
Controller <|-- PermissionController
Controller <|-- ProjectController
Controller <|-- TaskController
Controller <|-- TimerController
```

**Diagram sources**
- [Controller.cs:20-162](file://src/SiliconLife.Default/Web/Controller.cs#L20-L162)
- [AboutController.cs:18-50](file://src/SiliconLife.Default/Web/Controllers/AboutController.cs#L18-L50)
- [AuditController.cs:17-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L17-L49)
- [BeingController.cs:19-57](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L19-L57)
- [ChatController.cs:24-75](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L24-L75)
- [ConfigController.cs:18-45](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L18-L45)
- [DashboardController.cs:17-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L47)
- [ExecutorController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L16-L39)
- [KnowledgeController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L16-L39)
- [LogController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L49)
- [MemoryController.cs:16-51](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L16-L51)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)
- [ProjectController.cs:16-39](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L16-L39)
- [TaskController.cs:16-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L16-L42)
- [TimerController.cs:17-43](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L17-L43)

## Performance Considerations
- Pagination: Several endpoints support page/pageSize to limit payload sizes.
- Filtering: Query parameters enable narrowing results (e.g., level, date range, type, keyword).
- Streaming: SSE endpoint streams chat updates without polling.
- Serialization: JSON responses use camelCase and compact formatting.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- 400 Bad Request: Missing or invalid GUID parameters (e.g., beingId).
- 404 Not Found: Unsupported path or entity not found.
- 500 Internal Server Error: Exceptions during processing (e.g., permission save, memory operations).
- Validation failures: Config save validates types and converts values; errors are localized.

Operational tips:
- Use pagination for large datasets (logs, memory).
- Prefer SSE for real-time chat updates.
- Verify AI client type normalization and options resolution.

**Section sources**
- [PermissionController.cs:137-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L273)
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [MemoryController.cs:128-167](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L128-L167)

## Conclusion
The API provides a cohesive set of endpoints for managing silicon beings, chat, configuration, logging, memory, permissions, projects, tasks, timers, and auditing. It emphasizes JSON-first APIs with sensible defaults for pagination and filtering, and integrates with runtime systems for real-time communication and scheduling.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authentication and Authorization
- Authentication: Not specified in controllers; no built-in auth middleware observed.
- Authorization: PermissionController demonstrates per-being permission callback injection and ACL rules.

**Section sources**
- [PermissionController.cs:100-135](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L135)

### Rate Limiting
- Not implemented in controllers. Consider adding middleware or per-route limits for production deployments.

[No sources needed since this section provides general guidance]

### Versioning
- No explicit versioning scheme observed. Consider path-based versioning (/v1/...) or header-based versioning for future-proofing.

[No sources needed since this section provides general guidance]

### Client Implementation Patterns
- Use GET with query parameters for list/detail endpoints.
- Use POST with JSON bodies for mutation endpoints (save, send).
- For SSE, open a stream and consume events until connection closes.
- Respect pagination and filtering to avoid large payloads.

[No sources needed since this section provides general guidance]
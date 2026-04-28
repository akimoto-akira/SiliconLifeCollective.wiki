# REST API Endpoints

<cite>
**Referenced Files in This Document**
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ChatController.cs](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs)
- [BeingController.cs](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs)
- [TimerController.cs](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs)
- [TaskController.cs](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [ConfigController.cs](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs)
- [MemoryController.cs](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs)
- [ProjectController.cs](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs)
- [ExecutorController.cs](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs)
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
10. [Appendices](#appendices)

## Introduction
This document provides comprehensive REST API documentation for Silicon Life Collective’s HTTP endpoints. It covers all GET, POST, PUT, and DELETE operations exposed by the Web API controllers, including endpoint specifications, request/response schemas, parameter descriptions, authentication requirements, error codes, and status responses. Practical usage examples are included for dashboard metrics, chat operations, silicon being management, timer controls, task management, permission handling, logging, auditing, configuration, memory operations, work notes, knowledge graph queries, project management, executor controls, code browsing, and help system. The document also addresses parameter validation, input sanitization, response formatting standards, rate limiting, pagination, filtering, and sorting capabilities where applicable.

## Project Structure
The REST API surface is implemented through a set of controller classes under the Web\Controllers namespace. Each controller exposes multiple routes for different resources and operations. Controllers rely on service locators and managers to access domain services such as chat systems, silicon beings, timers, tasks, logging, configuration, memory, work notes, knowledge networks, projects, executors, and help documentation.

```mermaid
graph TB
subgraph "Web Controllers"
D["DashboardController"]
C["ChatController"]
B["BeingController"]
T["TimerController"]
K["KnowledgeController"]
Lg["LogController"]
Pj["ProjectController"]
Pm["PermissionController"]
M["MemoryController"]
Wn["WorkNoteController"]
Pr["TaskController"]
Ex["ExecutorController"]
Cd["CodeBrowserController"]
H["HelpController"]
Cf["ConfigController"]
end
D --> |"renders stats/metrics"| D
C --> |"stream, send, history, upload"| C
B --> |"list, detail, AI config, soul"| B
T --> |"list, executions, messages"| T
K --> |"graph"| K
Lg --> |"list, levels, beings"| Lg
Pj --> |"projects CRUD, tasks CRUD, work notes CRUD"| Pj
Pm --> |"list, save"| Pm
M --> |"list, detail, stats, search, timeline, beings"| M
Wn --> |"list, read, directory, search"| Wn
Pr --> |"list"| Pr
Ex --> |"status"| Ex
Cd --> |"types, detail"| Cd
H --> |"index, topic, search"| H
Cf --> |"index, save, aioptions"| Cf
```

**Diagram sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [BeingController.cs:24-61](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L24-L61)
- [TimerController.cs:19-53](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L19-L53)
- [KnowledgeController.cs:17-39](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L39)
- [LogController.cs:18-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L48)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [MemoryController.cs:17-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L53)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ExecutorController.cs:17-39](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L17-L39)
- [CodeBrowserController.cs:17-44](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L17-L44)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)

**Section sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [ChatController.cs:26-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L26-L85)
- [BeingController.cs:24-61](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L24-L61)
- [TimerController.cs:19-53](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L19-L53)
- [KnowledgeController.cs:17-39](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L17-L39)
- [LogController.cs:18-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L48)
- [ProjectController.cs:17-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L17-L89)
- [PermissionController.cs:19-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L43)
- [MemoryController.cs:17-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L17-L53)
- [WorkNoteController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L19-L49)
- [TaskController.cs:17-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L17-L42)
- [ExecutorController.cs:17-39](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L17-L39)
- [CodeBrowserController.cs:17-44](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L17-L44)
- [HelpController.cs:16-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L16-L45)
- [ConfigController.cs:22-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L22-L48)

## Core Components
- Service Locator Pattern: Controllers resolve dependencies via a centralized service locator, accessing managers such as SiliconBeingManager, ChatSystem, IProjectManager, and others.
- Route Dispatching: Each controller’s Handle method dispatches requests based on the absolute path and optional query parameters or route segments.
- Response Formatting: Controllers consistently render JSON for API endpoints and HTML for UI pages, using helper methods to serialize objects and manage status codes.
- Validation and Error Handling: Controllers validate inputs (IDs, GUIDs, numeric values) and return structured error responses with appropriate HTTP status codes.

**Section sources**
- [DashboardController.cs:32-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L47)
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ProjectController.cs:28-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L28-L89)

## Architecture Overview
The API follows a layered architecture:
- Presentation Layer: Controllers expose HTTP endpoints.
- Domain Services: Managers encapsulate business logic (chat, timers, tasks, memory, projects, etc.).
- Data Access: Managers interact with storage and runtime components (e.g., filesystem storage, memory stores).
- External Integrations: AI client factories, executors, and logging providers.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "Controller"
participant Svc as "Service Manager"
participant Store as "Storage/Domain"
Client->>Ctrl : "HTTP Request"
Ctrl->>Svc : "Resolve service via ServiceLocator"
Ctrl->>Svc : "Invoke operation (validate params)"
Svc->>Store : "Access data/domain"
Store-->>Svc : "Return results"
Svc-->>Ctrl : "Processed data"
Ctrl-->>Client : "JSON response or HTML"
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Detailed Component Analysis

### Dashboard Metrics
- Endpoint: GET /api/dashboard/stats
  - Purpose: Returns system statistics including being counts, active beings, uptime, and memory usage.
  - Response: JSON object containing fields for beingCount, activeBeings, uptime, and memoryMB.
  - Example: curl https://host/api/dashboard/stats
- Endpoint: GET /api/dashboard/metrics
  - Purpose: Returns message volume metrics aggregated per minute over the last 20 minutes.
  - Response: JSON object with timestamps and messageCounts arrays.
  - Example: curl https://host/api/dashboard/metrics

Validation and sanitization:
- No query parameters; safe to call without risk.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code; consider adding middleware if needed.

**Section sources**
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

### Chat Operations
- Endpoint: GET /chat
  - Purpose: Renders the chat UI with sessions and tool display names.
  - Response: HTML page.
- Endpoint: GET /api/chat/stream
  - Purpose: Server-Sent Events (SSE) endpoint for streaming AI responses.
  - Query parameters: channelId (GUID).
  - Response: SSE stream; errors return 500 if router provider unavailable.
  - Example: curl -N "https://host/api/chat/stream?channelId=..."
- Endpoint: GET /api/chat/conversations
  - Purpose: Lists conversations for the current user.
  - Response: JSON array of conversation objects with sessionId, type, displayName, lastMessage, lastTime.
  - Example: curl https://host/api/chat/conversations
- Endpoint: GET /api/chat/messages?beingId={guid}
  - Purpose: Retrieves recent messages for a specific being.
  - Response: JSON array of message objects with id, senderId, content, timestamp, isOwn.
  - Example: curl "https://host/api/chat/messages?beingId=..."
- Endpoint: GET /api/chat/history?sessionId={guid}
  - Purpose: Loads historical messages for a session.
  - Response: JSON object with messages array containing id, senderId, content, thinking, role, senderName, timestamp, toolCallsJson, toolCallId.
  - Example: curl "https://host/api/chat/history?sessionId=..."
- Endpoint: POST /api/chat/send
  - Purpose: Sends a chat message to a channel.
  - Body: JSON with channelId (GUID) and content (string).
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/chat/send -H "Content-Type: application/json" -d '{"channelId":"...","content":"Hello"}'
- Endpoint: POST /api/chat/stop
  - Purpose: Cancels an active AI thinking stream for a channel.
  - Body: JSON with channelId (GUID).
  - Response: JSON object with success flag indicating whether cancellation occurred.
  - Example: curl -X POST https://host/api/chat/stop -H "Content-Type: application/json" -d '{"channelId":"..."}'
- Endpoint: POST /api/chat/upload
  - Purpose: Uploads a file to a channel. Supports JSON with local path or multipart/form-data.
  - Modes:
    - JSON mode: JSON body with filePath (string), channelId (GUID), isLocalPath (boolean).
    - Multipart mode: multipart/form-data with file field and optional channelId query param.
  - Security checks: Path traversal prevention for local path mode; file size limit enforced.
  - Response: JSON object with success flag, messageId (when applicable), fileName, fileSize, isLocalPath.
  - Example (JSON): curl -X POST https://host/api/chat/upload -H "Content-Type: application/json" -d '{"filePath":"...","channelId":"...","isLocalPath":true}'
  - Example (multipart): curl -F "file=@/path/to/file" -F "channelId=..." https://host/api/chat/upload

Validation and sanitization:
- Query parameters validated via GUID parsing; JSON bodies validated for required fields.
- Local file path uploads are sanitized against forbidden directories and checked for existence and size limits.
- Multipart uploads are parsed manually; filenames are sanitized and stored temporarily.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:188-208](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L188-L208)
- [ChatController.cs:210-270](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L210-L270)
- [ChatController.cs:272-294](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L272-L294)
- [ChatController.cs:296-343](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L296-L343)
- [ChatController.cs:345-371](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L345-L371)
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [ChatController.cs:441-555](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L441-L555)
- [ChatController.cs:618-718](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L618-L718)

### Silicon Being Management
- Endpoint: GET /beings
  - Purpose: Renders the beings UI.
  - Response: HTML page.
- Endpoint: GET /api/beings/list
  - Purpose: Lists all silicon beings.
  - Response: JSON array of beings with id, name, isIdle, isCustomCompiled, customTypeName.
  - Example: curl https://host/api/beings/list
- Endpoint: GET /api/beings/detail?id={guid}
  - Purpose: Retrieves detailed information for a specific being.
  - Response: JSON object with id, name, isIdle, isCustomCompiled, customTypeName, soulContent, timerCount, taskCount, aiClientType, aiClientConfig.
  - Example: curl "https://host/api/beings/detail?id=..."
- Endpoint: GET /beings/soul?beingId={guid}
  - Purpose: Renders the soul editor for a being.
  - Response: HTML page.
- Endpoint: POST /api/beings/soul/save?beingId={guid}
  - Purpose: Saves soul content for a being.
  - Body: Form-encoded or JSON with markdown content.
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST "https://host/api/beings/soul/save?beingId=..." -H "Content-Type: application/json" -d '{"markdown":"..."}'
- Endpoint: GET /beings/ai-config
  - Purpose: Renders the AI configuration editor for a being.
  - Response: HTML page.
- Endpoint: GET /api/beings/ai-config/models?clientType={string}&apiKey={string}&region={string}
  - Purpose: Lists available AI models for a given client type and credentials.
  - Response: JSON object with models array of key/value pairs.
  - Example: curl "https://host/api/beings/ai-config/models?clientType=...&apiKey=...&region=..."
- Endpoint: POST /api/beings/ai-config/save
  - Purpose: Saves AI configuration for a being (use independent or global).
  - Body: JSON with beingId (string/GUID), useIndependent (boolean), AIClientType (string), AIConfig (object).
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/beings/ai-config/save -H "Content-Type: application/json" -d '{"beingId":"...","useIndependent":true,"AIClientType":"...","AIConfig":{}}'

Validation and sanitization:
- GUID parsing for IDs; JSON deserialization with case-insensitive property names.
- AI model discovery uses reflection to locate client factories.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [BeingController.cs:36-61](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L36-L61)
- [BeingController.cs:72-85](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L72-L85)
- [BeingController.cs:87-118](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L87-L118)
- [BeingController.cs:120-150](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L120-L150)
- [BeingController.cs:152-191](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L152-L191)
- [BeingController.cs:193-216](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L193-L216)
- [BeingController.cs:338-387](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L338-L387)
- [BeingController.cs:289-336](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L289-L336)

### Timer Controls
- Endpoint: GET /timers
  - Purpose: Renders the timers UI.
  - Response: HTML page.
- Endpoint: GET /api/timers/list?beingId={optional-guid}
  - Purpose: Lists timers for a specific being or all beings.
  - Response: JSON array of timers with id, name, description, type, status, triggerTime, triggerTimeFormatted, calendarId, calendarName, calendarDescription, calendarConditions, timesTriggered, createdAt, lastTriggeredAt.
  - Example: curl "https://host/api/timers/list?beingId=..."
- Endpoint: GET /timer-executions/{timerId}
  - Purpose: Renders the timer execution history page for a timer.
  - Response: HTML page.
- Endpoint: GET /api/timer-executions/list?timerId={guid}
  - Purpose: Lists execution history for a timer.
  - Response: JSON array of executions with executionId, triggeredAt, completedAt, state, stepCount, messageCount.
  - Example: curl "https://host/api/timer-executions/list?timerId=..."
- Endpoint: GET /timer-execution/{executionId}?timerId={guid}
  - Purpose: Renders the timer execution detail page.
  - Response: HTML page.
- Endpoint: GET /api/timer-execution/messages?executionId={guid}&timerId={guid}
  - Purpose: Retrieves messages for a timer execution, pairing tool calls with tool results.
  - Response: JSON object with messages array containing id, senderId, content, thinking, role, senderName, timestamp, toolCallsJson, toolCallId, toolResults.
  - Example: curl "https://host/api/timer-execution/messages?executionId=...&timerId=..."

Validation and sanitization:
- GUID parsing for IDs; route parameters extracted manually for execution detail.
- Execution messages are merged to correlate tool calls with their results.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [TimerController.cs:32-53](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L32-L53)
- [TimerController.cs:64-92](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L64-L92)
- [TimerController.cs:170-200](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L170-L200)
- [TimerController.cs:202-235](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L202-L235)
- [TimerController.cs:237-292](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L237-L292)
- [TimerController.cs:294-441](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L294-L441)

### Task Management
- Endpoint: GET /tasks
  - Purpose: Renders the tasks UI.
  - Response: HTML page.
- Endpoint: GET /api/tasks/list?beingId={optional-guid}
  - Purpose: Lists tasks for a specific being or all beings.
  - Response: JSON array of tasks with id, name, description, status, priority, createdAt, createdAtFormatted, startedAt, completedAt, assignedTo, errorMessage.
  - Example: curl "https://host/api/tasks/list?beingId=..."

Validation and sanitization:
- GUID parsing for IDs.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [TaskController.cs:29-42](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L29-L42)
- [TaskController.cs:53-79](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L53-L79)

### Permission Handling
- Endpoint: GET /permissions
  - Purpose: Renders the permission management UI for a silicon being.
  - Query parameters: beingId (required, GUID).
  - Response: HTML page.
- Endpoint: GET /api/permissions/list?beingId={guid}
  - Purpose: Lists permission ACL rules for a being.
  - Response: JSON array of rules with permissionType, resourcePrefix, result, description.
  - Example: curl "https://host/api/permissions/list?beingId=..."
- Endpoint: POST /api/permissions/save?beingId={guid}
  - Purpose: Saves or removes a custom permission callback for a being.
  - Body: JSON with code (string). If code is empty, removes the custom callback.
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST "https://host/api/permissions/save?beingId=..." -H "Content-Type: application/json" -d '{"code":"..."}'

Validation and sanitization:
- GUID parsing for beingId; code body validated; dynamic compilation and security scanning performed before saving.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [PermissionController.cs:28-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L28-L43)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

### Logging and Auditing
- Endpoint: GET /logs
  - Purpose: Renders the logs UI.
  - Response: HTML page.
- Endpoint: GET /api/logs/list?page={int}&pageSize={int}&level={string}&beingId={string|guid|system}&startDate={date}&endDate={date}
  - Purpose: Lists log entries with pagination and filtering.
  - Response: JSON object with logs array, page, pageSize, total, totalPages.
  - Example: curl "https://host/api/logs/list?page=1&pageSize=100&level=Info&beingId=system&startDate=2026-01-01&endDate=2026-12-31"
- Endpoint: GET /api/logs/beings
  - Purpose: Lists silicon beings for filtering logs by beingId.
  - Response: JSON array of beings with id, displayName.
  - Example: curl https://host/api/logs/beings
- Endpoint: GET /api/logs/levels
  - Purpose: Lists available log levels with localized display names.
  - Response: JSON array of level objects with value and displayName.
  - Example: curl https://host/api/logs/levels

Validation and sanitization:
- Query parameters parsed and validated; date parsing handled; system-only filtering supported via special string value.

Pagination/filtering/sorting:
- Pagination supported via page and pageSize; filtering by level, beingId, and date range.

Rate limiting:
- Not implemented in code.

**Section sources**
- [LogController.cs:31-48](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L31-L48)
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
- [LogController.cs:138-148](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L138-L148)
- [LogController.cs:150-171](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L150-L171)

### Configuration
- Endpoint: GET /config
  - Purpose: Renders the configuration UI.
  - Response: HTML page.
- Endpoint: POST /config/save
  - Purpose: Saves a single configuration item by key.
  - Body: JSON with key (string) and value (string). Supports conversion to various types (int, long, double, bool, guid, timespan, datetime, enum, dictionary).
  - Response: JSON object with success flag and optional message.
  - Example: curl -X POST https://host/config/save -H "Content-Type: application/json" -d '{"key":"SomeProp","value":"123"}'
- Endpoint: GET /config/aioptions?key={string}&clientType={string}
  - Purpose: Retrieves AI configuration options for a given key and client type.
  - Response: JSON object indicating success, hasOptions, and options (when available).
  - Example: curl "https://host/config/aioptions?key=model&clientType=..."

Validation and sanitization:
- Property name validation via reflection; type conversion with strict parsing; dictionary values parsed from JSON strings; AI config filtering to supported keys.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [ConfigController.cs:33-48](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L33-L48)
- [ConfigController.cs:65-250](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigController.cs:583-627](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L583-L627)

### Memory Operations
- Endpoint: GET /memory
  - Purpose: Renders the memory UI with optional beingId.
  - Response: HTML page.
- Endpoint: GET /api/memory/list?beingId={guid}&page={int}&pageSize={int}&type={string}&keyword={string}&startDate={date}&endDate={date}&showSummaries={string}
  - Purpose: Lists memory entries for a being with pagination and filtering.
  - Response: JSON object with success flag, data array, and pagination object.
  - Example: curl "https://host/api/memory/list?beingId=...&page=1&pageSize=20&type=chat&keyword=hello&showSummaries=all"
- Endpoint: GET /api/memory/detail/{id}?beingId={guid}
  - Purpose: Retrieves a specific memory entry.
  - Response: JSON object with success flag and data object.
  - Example: curl "https://host/api/memory/detail/...?beingId=..."
- Endpoint: GET /api/memory/stats?beingId={guid}
  - Purpose: Retrieves memory statistics for a being.
  - Response: JSON object with success flag and data object containing totals, oldest/newest entries, summary/original counts, type distribution, and keyword frequency.
  - Example: curl "https://host/api/memory/stats?beingId=..."
- Endpoint: GET /api/memory/search?beingId={guid}&keyword={string}&maxResults={int}
  - Purpose: Searches memory entries for a being.
  - Response: JSON object with success flag, data array, and count.
  - Example: curl "https://host/api/memory/search?beingId=...&keyword=hello&maxResults=50"
- Endpoint: GET /api/memory/beings
  - Purpose: Lists silicon beings for filtering memory.
  - Response: JSON object with success flag and data array.
  - Example: curl https://host/api/memory/beings
- Endpoint: GET /api/memory/trace/{id}?beingId={guid}
  - Purpose: Traces the original entries that contributed to a summary entry.
  - Response: JSON object with success flag and data object containing summary and originalEntries.
  - Example: curl "https://host/api/memory/trace/...?beingId=..."
- Endpoint: GET /api/memory/timeline-html?beingId={guid}&type={string}&keyword={string}&startDate={date}&endDate={date}&showSummaries={string}
  - Purpose: Generates a timeline HTML for memory entries.
  - Response: JSON object with success flag and html string.
  - Example: curl "https://host/api/memory/timeline-html?beingId=...&showSummaries=summary"

Validation and sanitization:
- GUID parsing for IDs; route parameters extracted manually; keyword and date filters applied; summary/original filtering supported.

Pagination/filtering/sorting:
- Pagination via page and pageSize; filtering by type, keyword, date range, and summary/original selection.

Rate limiting:
- Not implemented in code.

**Section sources**
- [MemoryController.cs:28-53](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L28-L53)
- [MemoryController.cs:70-165](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L70-L165)
- [MemoryController.cs:362-401](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L362-L401)
- [MemoryController.cs:403-461](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L403-L461)
- [MemoryController.cs:463-498](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L463-L498)
- [MemoryController.cs:500-521](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L500-L521)
- [MemoryController.cs:523-574](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L523-L574)
- [MemoryController.cs:167-242](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L167-L242)

### Work Notes
- Endpoint: GET /work-notes
  - Purpose: Renders the work notes UI for a being.
  - Query parameters: beingId (required, GUID).
  - Response: HTML page.
- Endpoint: GET /api/work-notes/list?beingId={guid}
  - Purpose: Lists work notes for a being.
  - Response: JSON object with success flag, data array, and total count.
  - Example: curl "https://host/api/work-notes/list?beingId=..."
- Endpoint: GET /api/work-notes/read?beingId={guid}&pageNumber={int}
  - Purpose: Reads a specific work note page.
  - Response: JSON object with success flag and data object.
  - Example: curl "https://host/api/work-notes/read?beingId=...&pageNumber=1"
- Endpoint: GET /api/work-notes/directory?beingId={guid}
  - Purpose: Generates a directory for work notes.
  - Response: JSON object with success flag and data object.
  - Example: curl "https://host/api/work-notes/directory?beingId=..."
- Endpoint: GET /api/work-notes/search?beingId={guid}&keyword={string}&maxResults={int}
  - Purpose: Searches work notes for a being.
  - Response: JSON object with success flag, data array, and total count.
  - Example: curl "https://host/api/work-notes/search?beingId=...&keyword=hello&maxResults=0"

Validation and sanitization:
- GUID parsing for IDs; page number parsing; search keyword validation.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [WorkNoteController.cs:30-49](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L30-L49)
- [WorkNoteController.cs:83-119](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L83-L119)
- [WorkNoteController.cs:121-174](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L121-L174)
- [WorkNoteController.cs:176-201](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L176-L201)
- [WorkNoteController.cs:203-250](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L203-L250)

### Knowledge Graph Queries
- Endpoint: GET /knowledge
  - Purpose: Renders the knowledge UI.
  - Response: HTML page.
- Endpoint: GET /api/knowledge/graph
  - Purpose: Retrieves the knowledge graph nodes and edges.
  - Response: JSON object with nodes and edges arrays.
  - Example: curl https://host/api/knowledge/graph

Validation and sanitization:
- Knowledge network resolved via service locator; returns empty arrays if unavailable.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [KnowledgeController.cs:26-39](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L26-L39)
- [KnowledgeController.cs:50-76](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L50-L76)

### Project Management
- Endpoint: GET /project
  - Purpose: Renders the projects UI.
  - Response: HTML page.
- Endpoint: GET /api/projects/list?includeArchived={bool}
  - Purpose: Lists projects.
  - Response: JSON object with success flag, data array, and total count.
  - Example: curl "https://host/api/projects/list?includeArchived=false"
- Endpoint: POST /api/projects/create
  - Purpose: Creates a new project.
  - Body: JSON with name (string), description (string), createdBy (optional GUID).
  - Response: JSON object with success flag and data object.
  - Example: curl -X POST https://host/api/projects/create -H "Content-Type: application/json" -d '{"name":"Project","description":"Desc","createdBy":"..."}'
- Endpoint: POST /api/projects/{id}/archive
  - Purpose: Archives a project.
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/projects/.../archive
- Endpoint: POST /api/projects/{id}/restore
  - Purpose: Restores an archived project.
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/projects/.../restore
- Endpoint: POST /api/projects/{id}/destroy
  - Purpose: Destroys a project.
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/projects/.../destroy
- Endpoint: GET /api/projects/detail?id={guid}
  - Purpose: Retrieves project details.
  - Response: JSON object with success flag and data object.
  - Example: curl "https://host/api/projects/detail?id=..."
- Endpoint: POST /api/projects/update
  - Purpose: Updates a project.
  - Body: JSON with projectId (GUID), name (optional), description (optional).
  - Response: JSON object with success flag and data object.
  - Example: curl -X POST https://host/api/projects/update -H "Content-Type: application/json" -d '{"projectId":"...","name":"Updated"}'
- Endpoint: POST /api/projects/assign
  - Purpose: Assigns a silicon being to a project.
  - Body: JSON with projectId (GUID), beingId (GUID).
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/projects/assign -H "Content-Type: application/json" -d '{"projectId":"...","beingId":"..."}'
- Endpoint: POST /api/projects/remove
  - Purpose: Removes a silicon being from a project.
  - Body: JSON with projectId (GUID), beingId (GUID).
  - Response: JSON object with success flag and optional error message.
  - Example: curl -X POST https://host/api/projects/remove -H "Content-Type: application/json" -d '{"projectId":"...","beingId":"..."}'
- Project Work Notes:
  - GET /api/projects/{id}/work-notes/list
  - GET /api/projects/{id}/work-notes/read?pageNumber={int}
  - POST /api/projects/{id}/work-notes/create (summary, content, keywords, authorId)
  - POST /api/projects/{id}/work-notes/update (pageNumber, content, summary, keywords, authorId)
  - POST /api/projects/{id}/work-notes/delete?pageNumber={int}
- Project Tasks:
  - GET /api/projects/{id}/tasks/list
  - POST /api/projects/{id}/tasks/create
  - POST /api/projects/{id}/tasks/update
  - POST /api/projects/{id}/tasks/delete
  - POST /api/projects/{id}/tasks/assign
  - POST /api/projects/{id}/tasks/remove-assignee
  - POST /api/projects/{id}/tasks/complete
  - POST /api/projects/{id}/tasks/fail
  - POST /api/projects/{id}/tasks/cancel

Validation and sanitization:
- GUID parsing for IDs; route segments extracted for project IDs; JSON body validation for required fields.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [ProjectController.cs:28-89](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L28-L89)
- [ProjectController.cs:114-148](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L114-L148)
- [ProjectController.cs:150-207](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L150-L207)
- [ProjectController.cs:209-233](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L209-L233)
- [ProjectController.cs:235-259](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L235-L259)
- [ProjectController.cs:261-285](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L261-L285)
- [ProjectController.cs:287-334](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L287-L334)
- [ProjectController.cs:336-385](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L336-L385)
- [ProjectController.cs:387-461](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L387-L461)
- [ProjectController.cs:463-491](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L463-L491)
- [ProjectController.cs:546-590](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L546-L590)
- [ProjectController.cs:592-652](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L592-L652)
- [ProjectController.cs:654-728](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L654-L728)
- [ProjectController.cs:730-797](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L730-L797)
- [ProjectController.cs:799-800](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L799-L800)

### Executor Controls
- Endpoint: GET /executors
  - Purpose: Renders the executors UI.
  - Response: HTML page.
- Endpoint: GET /api/executors/status
  - Purpose: Returns the status of executors (DiskExecutor, NetworkExecutor, CommandLineExecutor).
  - Response: JSON array of executor status objects with name, status, and queueCount.
  - Example: curl https://host/api/executors/status

Validation and sanitization:
- Not applicable.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [ExecutorController.cs:26-39](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L26-L39)
- [ExecutorController.cs:50-60](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L50-L60)

### Code Browser
- Endpoint: GET /code
  - Purpose: Renders the code browser UI.
  - Response: HTML page.
- Endpoint: GET /api/code/types
  - Purpose: Lists all browsable types.
  - Response: JSON array of type names.
  - Example: curl https://host/api/code/types
- Endpoint: GET /api/code/detail?name={string}
  - Purpose: Retrieves detailed information for a type.
  - Response: JSON object with type details or error message.
  - Example: curl "https://host/api/code/detail?name=..."

Validation and sanitization:
- Type name required; returns error if not found.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [CodeBrowserController.cs:29-44](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L29-L44)
- [CodeBrowserController.cs:55-59](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L55-L59)
- [CodeBrowserController.cs:61-78](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L61-L78)

### Help System
- Endpoint: GET /help
  - Purpose: Renders the help index page with topics.
  - Response: HTML page.
- Endpoint: GET /help/{topicId}
  - Purpose: Renders a specific help topic page.
  - Response: HTML page.
- Endpoint: GET /api/help/search?q={string}
  - Purpose: Searches help topics.
  - Response: JSON object with query, count, and results array containing id, icon, propertyName.
  - Example: curl "https://host/api/help/search?q=configuration"

Validation and sanitization:
- Query parameters support overriding language and skin; topic lookup via property names.

Pagination/filtering/sorting:
- Not applicable.

Rate limiting:
- Not implemented in code.

**Section sources**
- [HelpController.cs:26-45](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L26-L45)
- [HelpController.cs:78-92](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L78-L92)
- [HelpController.cs:97-131](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L97-L131)
- [HelpController.cs:136-153](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L136-L153)

## Dependency Analysis
Controllers depend on a central service locator to resolve managers and services. The following diagram shows key dependencies among controllers and their primary collaborators.

```mermaid
graph TB
Ctlr["Controller Base"]
SL["ServiceLocator"]
BM["SiliconBeingManager"]
CS["ChatSystem"]
PMgr["IProjectManager"]
KM["KnowledgeNetwork"]
LM["LogManager"]
MM["Memory"]
WNS["WorkNoteSystem"]
TS["TimerSystem"]
TM["TaskSystem"]
D["DashboardController"] --> SL
C["ChatController"] --> SL
C --> CS
B["BeingController"] --> SL
B --> BM
T["TimerController"] --> SL
T --> BM
T --> TS
K["KnowledgeController"] --> SL
K --> KM
Lg["LogController"] --> SL
Lg --> LM
Pj["ProjectController"] --> SL
Pj --> PMgr
Pm["PermissionController"] --> SL
M["MemoryController"] --> SL
M --> MM
Wn["WorkNoteController"] --> SL
Wn --> WNS
Pr["TaskController"] --> SL
Pr --> TM
Ex["ExecutorController"] --> SL
Cd["CodeBrowserController"] --> SL
H["HelpController"] --> SL
Cf["ConfigController"] --> SL
```

**Diagram sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [ChatController.cs:35-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:29-34](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L29-L34)
- [TimerController.cs:25-30](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L25-L30)
- [KnowledgeController.cs:52-58](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L52-L58)
- [LogController.cs:25-29](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L25-L29)
- [ProjectController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L22-L26)
- [PermissionController.cs:23-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L23-L26)
- [MemoryController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L22-L26)
- [WorkNoteController.cs:24-28](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L24-L28)
- [TaskController.cs:22-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L22-L27)
- [ExecutorController.cs:21-24](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L21-L24)
- [CodeBrowserController.cs:22-27](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L22-L27)
- [HelpController.cs:20-24](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L20-L24)
- [ConfigController.cs:27-31](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L27-L31)

**Section sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [ChatController.cs:35-42](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:29-34](file://src/SiliconLife.Default/Web/Controllers/BeingController.cs#L29-L34)
- [TimerController.cs:25-30](file://src/SiliconLife.Default/Web/Controllers/TimerController.cs#L25-L30)
- [KnowledgeController.cs:52-58](file://src/SiliconLife.Default/Web/Controllers/KnowledgeController.cs#L52-L58)
- [LogController.cs:25-29](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L25-L29)
- [ProjectController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L22-L26)
- [PermissionController.cs:23-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L23-L26)
- [MemoryController.cs:22-26](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L22-L26)
- [WorkNoteController.cs:24-28](file://src/SiliconLife.Default/Web/Controllers/WorkNoteController.cs#L24-L28)
- [TaskController.cs:22-27](file://src/SiliconLife.Default/Web/Controllers/TaskController.cs#L22-L27)
- [ExecutorController.cs:21-24](file://src/SiliconLife.Default/Web/Controllers/ExecutorController.cs#L21-L24)
- [CodeBrowserController.cs:22-27](file://src/SiliconLife.Default/Web/Controllers/CodeBrowserController.cs#L22-L27)
- [HelpController.cs:20-24](file://src/SiliconLife.Default/Web/Controllers/HelpController.cs#L20-L24)
- [ConfigController.cs:27-31](file://src/SiliconLife.Default/Web/Controllers/ConfigController.cs#L27-L31)

## Performance Considerations
- Pagination: Several endpoints support pagination (logs, memory, project work notes, project tasks). Use page and pageSize parameters to limit payload sizes.
- Filtering: Prefer filtering by date ranges, types, and keywords to reduce result sets.
- Streaming: SSE (/api/chat/stream) is efficient for real-time updates; ensure clients handle connection drops gracefully.
- File uploads: Large file size limits are enforced; consider chunked uploads for very large files.
- JSON serialization: Controllers use built-in serializers; avoid excessively large nested objects in responses.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common error scenarios and resolutions:
- Invalid or missing IDs/GUIDs:
  - Symptom: 400 Bad Request or empty/invalid responses.
  - Resolution: Ensure beingId, channelId, timerId, executionId, projectId, and pageNumber are valid GUIDs or integers.
- Resource not found:
  - Symptom: 404 Not Found for specific resources.
  - Resolution: Verify entity existence (e.g., beings, timers, projects, memory entries).
- Invalid request body:
  - Symptom: Error messages indicating invalid request data.
  - Resolution: Validate JSON structure and required fields for endpoints that accept POST bodies.
- Permission callback save failures:
  - Symptom: Compilation or security scan failures when saving permission callbacks.
  - Resolution: Review compilation errors and ensure code passes security checks.
- File upload restrictions:
  - Symptom: Errors for path traversal or file size exceeded.
  - Resolution: Use allowed paths and respect the 100MB limit; prefer multipart uploads for large files.
- SSE provider unavailable:
  - Symptom: 500 Internal Server Error for streaming.
  - Resolution: Ensure the router provider is available and configured.

**Section sources**
- [ChatController.cs:382-428](file://src/SiliconLife.Default/Web/Controllers/ChatController.cs#L382-L428)
- [PermissionController.cs:226-251](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L226-L251)
- [LogController.cs:106-112](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L106-L112)
- [MemoryController.cs:523-574](file://src/SiliconLife.Default/Web/Controllers/MemoryController.cs#L523-L574)
- [ProjectController.cs:463-491](file://src/SiliconLife.Default/Web/Controllers/ProjectController.cs#L463-L491)

## Conclusion
This REST API documentation outlines the complete set of HTTP endpoints exposed by Silicon Life Collective controllers. It emphasizes robust validation, clear response schemas, and practical usage examples across diverse domains including dashboard metrics, chat operations, silicon being management, timers, tasks, permissions, logging, configuration, memory, work notes, knowledge graphs, projects, executors, code browsing, and help. While rate limiting is not implemented in code, pagination and filtering are available where applicable to improve performance and usability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authentication and Authorization
- Authentication: Not explicitly implemented in controllers; most endpoints are accessible without authentication.
- Authorization: Some operations may require silicon being context (e.g., permission management, memory access). Ensure beingId is provided where required.

[No sources needed since this section provides general guidance]

### Rate Limiting
- Not implemented in the codebase. Consider implementing middleware or attribute-based throttling for production deployments.

[No sources needed since this section provides general guidance]

### Pagination, Filtering, and Sorting
- Pagination: Supported by logs, memory, project work notes, and project tasks endpoints via page and pageSize parameters.
- Filtering: Supported by logs (level, beingId, date range), memory (type, keyword, date range, summary/original), work notes (keyword), and project work notes (keyword).
- Sorting: Not explicitly implemented; results are returned in internal ordering.

[No sources needed since this section provides general guidance]
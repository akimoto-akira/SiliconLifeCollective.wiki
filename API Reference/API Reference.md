# API Reference

<cite>
**Referenced Files in This Document**
- [api-reference.md](file://docs/en/api-reference.md)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [CodeHoverController.cs](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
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
This document provides a comprehensive API reference for the web application’s REST endpoints, streaming events, and internal interfaces. It covers HTTP endpoints, request/response schemas, authentication, error handling, and real-time features. It also documents internal service interfaces, plugin APIs, and extension points exposed via controllers and models.

## Project Structure
The API surface is organized around controllers that map URL paths to actions. Each controller handles routing for both HTML views and REST endpoints. The documentation consolidates endpoint definitions, request/response examples, and behavior from both the English API reference and the controller implementations.

```mermaid
graph TB
subgraph "Web Controllers"
CC["ChatController"]
CHC["ChatHistoryController"]
BC["BeingController"]
DC["DashboardController"]
LC["LogController"]
KC["KnowledgeController"]
CfgC["ConfigController"]
IC["InitController"]
HC["HelpController"]
CBC["CodeBrowserController"]
CHCt["CodeHoverController"]
EC["ExecutorController"]
AC["AboutController"]
AuC["AuditController"]
end
CC --> |"Routes"| CC
CHC --> |"Routes"| CHC
BC --> |"Routes"| BC
DC --> |"Routes"| DC
LC --> |"Routes"| LC
KC --> |"Routes"| KC
CfgC --> |"Routes"| CfgC
IC --> |"Routes"| IC
HC --> |"Routes"| HC
CBC --> |"Routes"| CBC
CHCt --> |"Routes"| CHCt
EC --> |"Routes"| EC
AC --> |"Routes"| AC
AuC --> |"Routes"| AuC
```

**Diagram sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [ChatHistoryController.cs:41-62](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L41-L62)
- [BeingController.cs:37-66](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L37-L66)
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [LogController.cs:31-47](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L47)
- [KnowledgeController.cs:27-39](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L27-L39)
- [ConfigController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L47)
- [InitController.cs:39-61](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L61)
- [HelpController.cs:38-56](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L56)
- [CodeBrowserController.cs:30-44](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L30-L44)
- [CodeHoverController.cs:41-57](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L41-L57)
- [ExecutorController.cs:27-39](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L27-L39)
- [AboutController.cs:30-41](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L41)
- [AuditController.cs:35-51](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L51)

**Section sources**
- [api-reference.md:1-10](file://docs/en/api-reference.md#L1-L10)

## Core Components
- Base URL: http://localhost:8080
- Authentication: Session cookies via the Web UI; pre-init requests are redirected to the initialization page.
- Rate limiting: Not documented in the provided sources.
- Error responses: Standardized JSON with an error object containing code, message, and details.

**Section sources**
- [api-reference.md:9-15](file://docs/en/api-reference.md#L9-L15)
- [api-reference.md:1262-1285](file://docs/en/api-reference.md#L1262-L1285)

## Architecture Overview
The application exposes REST endpoints and Server-Sent Events (SSE) for real-time updates. Controllers route requests to appropriate handlers, which interact with core services (e.g., ChatSystem, SiliconBeingManager, LogManager) and return JSON responses. Some endpoints also render HTML views for admin interfaces.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "Router"
participant Controller as "ChatController"
participant ChatSys as "ChatSystem"
participant SSE as "SSE Handler"
Client->>Controller : GET /api/chat/stream?channelId={id}
Controller->>Router : HandleSSE(context, userId, channelId)
Router->>SSE : Start SSE stream
SSE-->>Client : data : {type : "chunk", content : "..."}
SSE-->>Client : data : {type : "complete", sessionId : "..."}
```

**Diagram sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)

**Section sources**
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [api-reference.md:1288-1315](file://docs/en/api-reference.md#L1288-L1315)

## Detailed Component Analysis

### Chat System
- Endpoint: GET /chat → renders chat UI
- Endpoint: GET /api/chat/stream → SSE stream for live chat
  - Events: chunk, tool_call, complete, error
- Endpoint: GET /api/chat/conversations → list active sessions
- Endpoint: GET /api/chat/messages?beingId={id} → messages for a single chat
- Endpoint: GET /api/chat/history → global chat history
- Endpoint: POST /api/chat/send → send a message
  - Request body: { channelId, content }
  - Response: { success, messageId }
- Endpoint: POST /api/chat/stop → stop AI thinking
  - Request body: { channelId }
- Endpoint: POST /api/chat/upload → upload file (multipart/form-data or JSON with local path)
  - Query: channelId
  - Response: { success, messageId, fileName, fileSize, isLocalPath }

Validation and behavior:
- Channel ID must be a valid GUID for send/stop/upload.
- Upload supports local path reference or multipart upload; size limit enforced.
- SSE uses Server-Sent Events with structured data.

**Section sources**
- [ChatController.cs:44-85](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L85)
- [ChatController.cs:213-233](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L213-L233)
- [ChatController.cs:235-306](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L235-L306)
- [ChatController.cs:308-330](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L308-L330)
- [ChatController.cs:332-380](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L332-L380)
- [ChatController.cs:382-423](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L382-L423)
- [ChatController.cs:434-474](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L434-L474)
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)
- [ChatController.cs:681-757](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L681-L757)
- [api-reference.md:41-55](file://docs/en/api-reference.md#L41-L55)

### Chat History
- Endpoint: GET /chat-history → history list view
- Endpoint: GET /chat-history-detail → detail view for a session
- Endpoint: GET /group-chat-history-detail → group chat detail
- Endpoint: GET /broadcast-history-detail → broadcast detail
- Endpoint: GET /api/chat-history/conversations?beingId={id} → list historical conversations
- Endpoint: GET /api/chat-history/messages?sessionId={id} → messages for a historical session

Behavior:
- Detail pages build tool display names and member lists.
- Historical messages are paired with tool call results when available.

**Section sources**
- [ChatHistoryController.cs:41-62](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L41-L62)
- [ChatHistoryController.cs:95-139](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L95-L139)
- [ChatHistoryController.cs:214-351](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L214-L351)

### Silicon Being Management
- Endpoint: GET /beings → beings management UI
- Endpoint: GET /api/beings or /api/beings/list → list beings
- Endpoint: GET /api/beings/detail?id={id} → detailed being info
- Endpoint: GET /api/beings/activity → activity status
- Endpoint: GET /beings/soul → soul editor UI
- Endpoint: POST /api/beings/soul/save → save soul content
  - Request body: { beingId, markdown }
- Endpoint: GET /beings/ai-config → AI config editor UI
- Endpoint: POST /api/beings/ai-config/save → save AI config
  - Request body: { beingId, useIndependent, aiClientType, aiConfig }
- Endpoint: GET /api/beings/ai-config/models?clientType&apiKey&region → available models for a client

Notes:
- Validation checks include GUID parsing and existence of the being.
- AI config supports independent per-being overrides.

**Section sources**
- [BeingController.cs:37-66](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L37-L66)
- [BeingController.cs:77-90](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L77-L90)
- [BeingController.cs:92-147](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L92-L147)
- [BeingController.cs:149-179](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L149-L179)
- [BeingController.cs:181-220](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L181-L220)
- [BeingController.cs:222-316](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L222-L316)
- [BeingController.cs:349-392](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L349-L392)
- [BeingController.cs:394-443](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L394-L443)

### Dashboard
- Endpoint: GET /dashboard → dashboard UI
- Endpoint: GET /api/dashboard/stats → system stats
- Endpoint: GET /api/dashboard/metrics → performance metrics

**Section sources**
- [DashboardController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L47)
- [DashboardController.cs:59-72](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L59-L72)
- [DashboardController.cs:74-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L74-L92)

### Logging System
- Endpoint: GET /logs → log viewer UI
- Endpoint: GET /api/logs/list → paginated log list with filters
  - Query params: level, beingId, startDate, endDate, page, pageSize
- Endpoint: GET /api/logs/beings → beings list (disabled in controller)
- Endpoint: GET /api/logs/levels → localized log level list

**Section sources**
- [LogController.cs:31-47](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L47)
- [LogController.cs:59-138](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L138)
- [LogController.cs:140-169](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L140-L169)

### Usage Statistics
- Endpoint: GET /usage → usage UI
- Endpoint: GET /api/usage/summary → token usage summary
- Endpoint: GET /api/usage/trend?startDate&endDate → usage trend
- Endpoint: GET /api/usage/export → export usage data

**Section sources**
- [api-reference.md:493-520](file://docs/en/api-reference.md#L493-L520)

### Audit Trail
- Endpoint: GET /audit → audit UI
- Endpoint: GET /api/audit/list → paginated audit entries with filters
- Endpoint: GET /api/audit/summary → audit summary counts
- Endpoint: GET /api/audit/beings → beings involved in audits

**Section sources**
- [AuditController.cs:35-51](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L51)
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [AuditController.cs:149-191](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L149-L191)
- [AuditController.cs:193-215](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L193-L215)

### Configuration Management
- Endpoint: GET /config → config UI
- Endpoint: POST /config/save → save configuration
  - Request body: { key, value }
- Endpoint: GET /config/aioptions → get AI config options for a key

Behavior:
- Supports saving arbitrary AppConfigData properties with type conversion.
- AI config items are saved with special keys prefixed with “AIConfig_”.
- Filters AIConfig dictionary to supported keys for the current AI client.

**Section sources**
- [ConfigController.cs:33-47](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L47)
- [ConfigController.cs:65-250](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L65-L250)
- [ConfigController.cs:252-276](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L252-L276)
- [ConfigController.cs:626-670](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L626-L670)

### Memory System
- Endpoint: GET /memory → memory UI
- Endpoint: GET /api/memory/list → list memory entries
- Endpoint: GET /api/memory/detail/{id} → memory entry content
- Endpoint: GET /api/memory/stats → memory statistics
- Endpoint: GET /api/memory/search?keyword → search memory entries
- Endpoint: GET /api/memory/beings → memory grouped by being
- Endpoint: GET /api/memory/trace/{id} → memory source trace
- Endpoint: GET /api/memory/timeline-html → memory timeline HTML

**Section sources**
- [api-reference.md:590-645](file://docs/en/api-reference.md#L590-L645)

### Work Notes
- Endpoint: GET /work-notes → work notes UI
- Endpoint: GET /api/work-notes/list → list work notes
- Endpoint: GET /api/work-notes/read?noteId → read note content
- Endpoint: GET /api/work-notes/directory → directory structure
- Endpoint: GET /api/work-notes/search?keyword → search notes
- Endpoint: POST /api/work-notes/create → create note
- Endpoint: POST /api/work-notes/update → update note
- Endpoint: POST /api/work-notes/delete → delete note

**Section sources**
- [api-reference.md:648-720](file://docs/en/api-reference.md#L648-L720)

### Knowledge Network
- Endpoint: GET /knowledge → knowledge UI
- Endpoint: GET /api/knowledge/graph → knowledge triple graph (nodes, edges)

**Section sources**
- [KnowledgeController.cs:27-39](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L27-L39)
- [KnowledgeController.cs:51-77](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L51-L77)

### Project Management
- Endpoint: GET /project → project UI
- Endpoint: GET /project/{id}/work-notes → project work notes UI
- Endpoint: GET /project/{id}/tasks → project tasks UI
- Endpoint: GET /project/{id}/tool-permissions → project tool permissions UI
- Endpoint: GET /project/{id}/workflow → project workflow UI
- Endpoint: GET /api/projects/workflow-detail?projectId → workflow detail
- Endpoint: POST /api/projects/assign-role → assign role
- Endpoint: POST /api/projects/remove-role → remove role
- Endpoint: GET /api/projects/list → project list
- Endpoint: GET /api/projects/list-workflow-templates → workflow templates
- Endpoint: POST /api/projects/create → create project
- Endpoint: POST /api/projects/{id}/archive → archive project
- Endpoint: POST /api/projects/{id}/restore → restore project
- Endpoint: POST /api/projects/{id}/destroy → destroy project
- Endpoint: GET /api/projects/detail?projectId → project detail
- Endpoint: POST /api/projects/update → update project
- Endpoint: POST /api/projects/assign → assign member
- Endpoint: POST /api/projects/remove → remove member
- Endpoint: GET /api/projects/{id}/work-notes/list → project work notes list
- Endpoint: GET /api/projects/{id}/work-notes/read → read project work note
- Endpoint: POST /api/projects/{id}/work-notes/create → create project work note
- Endpoint: POST /api/projects/{id}/work-notes/update → update project work note
- Endpoint: POST /api/projects/{id}/work-notes/delete → delete project work note
- Endpoint: GET /api/projects/{id}/tasks/list → project tasks list
- Endpoint: POST /api/projects/{id}/tasks/create → create project task
- Endpoint: POST /api/projects/{id}/tasks/update → update project task
- Endpoint: POST /api/projects/{id}/tasks/delete → delete project task
- Endpoint: POST /api/projects/{id}/tasks/assign → assign task assignee
- Endpoint: POST /api/projects/{id}/tasks/remove-assignee → remove task assignee
- Endpoint: POST /api/projects/{id}/tasks/complete → mark task complete
- Endpoint: POST /api/projects/{id}/tasks/fail → mark task failed
- Endpoint: POST /api/projects/{id}/tasks/cancel → cancel task

**Section sources**
- [api-reference.md:739-1017](file://docs/en/api-reference.md#L739-L1017)

### Tool Permission Management
- Endpoint: GET /api/beings/tool-permissions?beingId → tool permissions for a being
- Endpoint: PUT /api/beings/tool-permissions → update being tool permissions
- Endpoint: GET /api/beings/tool-permissions/templates → permission templates
- Endpoint: POST /api/beings/tool-permissions/apply-template → apply template
- Endpoint: GET /api/projects/{id}/tool-permissions → project tool permissions
- Endpoint: PUT /api/projects/{id}/tool-permissions → update project tool permissions

**Section sources**
- [api-reference.md:1020-1088](file://docs/en/api-reference.md#L1020-L1088)

### Executor Management
- Endpoint: GET /executor → executor UI
- Endpoint: GET /api/executors/status → executor statuses

**Section sources**
- [ExecutorController.cs:27-39](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L27-L39)
- [ExecutorController.cs:51-61](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L51-L61)

### Code Browser
- Endpoint: GET /code → code browser UI
- Endpoint: GET /api/code/types → supported code types
- Endpoint: GET /api/code/detail → code detail by file path and line number

**Section sources**
- [CodeBrowserController.cs:30-44](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L30-L44)
- [CodeBrowserController.cs:56-79](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L56-L79)

### Code Hover Tips
- Endpoint: GET /api/code/hover → hover tip (supports POST body)
- Endpoint: POST /api/code/register → register editor
- Endpoint: POST /api/code/update → update code
- Endpoint: POST /api/code/unregister → unregister editor

**Section sources**
- [CodeHoverController.cs:41-57](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L41-L57)
- [CodeHoverController.cs:60-148](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L60-L148)
- [CodeHoverController.cs:150-230](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L150-L230)

### Help Documentation System
- Endpoint: GET /help or /help/index → help UI
- Endpoint: GET /help/{topic} → help topic UI
- Endpoint: GET /api/help/search?q → search help topics

**Section sources**
- [HelpController.cs:38-56](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L56)
- [HelpController.cs:89-142](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L89-L142)
- [HelpController.cs:147-164](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L147-L164)

### Initialization
- Endpoint: GET /init → initialization wizard UI
- Endpoint: POST /init → submit initialization
- Endpoint: GET /init/browse → browse data directory
- Endpoint: GET /init/ai-config-metadata → AI config metadata for client type

**Section sources**
- [InitController.cs:39-61](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L61)
- [InitController.cs:377-489](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L377-L489)

### About
- Endpoint: GET /about → about UI with plugin list

**Section sources**
- [AboutController.cs:30-41](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L41)
- [AboutController.cs:60-85](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L60-L85)

### System Control
- Endpoint: POST /api/system/shutdown → graceful shutdown (localhost only)

**Section sources**
- [api-reference.md:1214-1235](file://docs/en/api-reference.md#L1214-L1235)

## Dependency Analysis
Controllers depend on ServiceLocator to resolve core services (e.g., ChatSystem, SiliconBeingManager, LogManager, Router). Some endpoints rely on external systems (e.g., AI clients via IAIClientFactory).

```mermaid
graph LR
CC["ChatController"] --> CS["ChatSystem"]
CC --> R["Router"]
BC["BeingController"] --> SBM["SiliconBeingManager"]
DC["DashboardController"] --> SBM
LC["LogController"] --> LM["LogManager"]
CfgC["ConfigController"] --> CFG["Config/AppConfigData"]
IC["InitController"] --> CFG
IC --> R
AuC["AuditController"] --> AL["AuditLogger"]
AuC --> SBM
```

**Diagram sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [LogController.cs:25-28](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L25-L28)
- [ConfigController.cs:27-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L27-L31)
- [InitController.cs:31-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L31-L37)
- [AuditController.cs:27-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L27-L33)

**Section sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [BeingController.cs:30-35](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L30-L35)
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [LogController.cs:25-28](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L25-L28)
- [ConfigController.cs:27-31](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L27-L31)
- [InitController.cs:31-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L31-L37)
- [AuditController.cs:27-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L27-L33)

## Performance Considerations
- SSE streaming for chat enables real-time updates; ensure clients handle reconnects and backpressure.
- Pagination is used for logs and audit trails; use page/pageSize parameters to manage payload sizes.
- AI model discovery and config options are fetched dynamically; caching may improve responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common errors and handling:
- Invalid or missing IDs: Many endpoints validate GUIDs and return errors when invalid.
- File upload restrictions: Local path uploads are validated against allowed directories; size limits apply.
- Permission-denied responses: Standardized error object with code, message, and details.
- SSE failures: Ensure the Router is available and the channel ID is valid.

**Section sources**
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)
- [ChatController.cs:681-757](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L681-L757)
- [api-reference.md:1262-1285](file://docs/en/api-reference.md#L1262-L1285)

## Conclusion
This API reference consolidates REST endpoints, streaming capabilities, and internal interfaces for the application. It emphasizes authentication via session cookies, standardized error responses, and real-time updates through SSE. For internal interfaces, see the AI client and tool system definitions included in the documentation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Authentication and Authorization
- Authentication: Session cookies via the Web UI.
- Pre-initialization: Requests are redirected to the initialization page.
- System shutdown: Allowed only from localhost.

**Section sources**
- [api-reference.md:11-15](file://docs/en/api-reference.md#L11-L15)
- [api-reference.md:1218-1235](file://docs/en/api-reference.md#L1218-L1235)

### Error Response Schema
```json
{
  "error": {
    "code": "PERMISSION_DENIED",
    "message": "You don't have permission to access this resource",
    "details": "Required: FileAccess, Denied by GlobalACL"
  }
}
```

**Section sources**
- [api-reference.md:1262-1274](file://docs/en/api-reference.md#L1262-L1274)

### SSE Event Types
- chunk: streaming content chunks
- tool_call: tool execution started
- complete: chat completion finished
- error: error occurred

**Section sources**
- [api-reference.md:1288-1315](file://docs/en/api-reference.md#L1288-L1315)

### AI Client Interface
- IAIClient: ChatAsync, StreamChatAsync
- AIRequest: Messages, Tools, Temperature, MaxTokens, Model
- AIResponse: Content, ToolCalls, Usage, Model

**Section sources**
- [api-reference.md:1319-1357](file://docs/en/api-reference.md#L1319-L1357)

### Tool System Interface
- ITool: Name, Description, Definition, ExecuteAsync
- ToolCall: Id, Name, Parameters
- ToolResult: Success, Output, Error

**Section sources**
- [api-reference.md:1361-1396](file://docs/en/api-reference.md#L1361-L1396)
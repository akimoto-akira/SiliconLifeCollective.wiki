# API Endpoints

<cite>
**Referenced Files in This Document**
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
- [BeingController.cs](file://src/SiliconLife.App/Web/Controllers/BeingController.cs)
- [ChatController.cs](file://src/SiliconLife.App/Web/Controllers/ChatController.cs)
- [ChatHistoryController.cs](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs)
- [CodeBrowserController.cs](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs)
- [CodeHoverController.cs](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs)
- [ConfigController.cs](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs)
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)
- [InitController.cs](file://src/SiliconLife.App/Web/Controllers/InitController.cs)
- [KnowledgeController.cs](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [MemoryController.cs](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)
- [UsageController.cs](file://src/SiliconLife.App/Web/Controllers/UsageController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)
- [AboutViewModel.cs](file://src/SiliconLife.App/Web/Models/AboutViewModel.cs)
- [AuditViewModel.cs](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs)
- [BeingViewModel.cs](file://src/SiliconLife.App/Web/Models/BeingViewModel.cs)
- [ChatHistoryViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatHistoryViewModel.cs)
- [ChatMessage.cs](file://src/SiliconLife.App/Web/Models/ChatMessage.cs)
- [ChatViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs)
- [CodeBrowserViewModel.cs](file://src/SiliconLife.App/Web/Models/CodeBrowserViewModel.cs)
- [CodeEditorCacheModel.cs](file://src/SiliconLife.App/Web/Models/CodeEditorCacheModel.cs)
- [ConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)
- [ExecutorViewModel.cs](file://src/SiliconLife.App/Web/Models/ExecutorViewModel.cs)
- [HelpViewModel.cs](file://src/SiliconLife.App/Web/Models/HelpViewModel.cs)
- [KnowledgeViewModel.cs](file://src/SiliconLife.App/Web/Models/KnowledgeViewModel.cs)
- [LogViewModel.cs](file://src/SiliconLife.App/Web/Models/LogViewModel.cs)
- [MemoryViewModel.cs](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs)
- [PermissionRequestViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionRequestViewModel.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs)
- [ProjectTaskViewModel.cs](file://src/SiliconLife.App/Web/Models/ProjectTaskViewModel.cs)
- [ProjectToolPermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/ProjectToolPermissionViewModel.cs)
- [ProjectViewModel.cs](file://src/SiliconLife.App/Web/Models/ProjectViewModel.cs)
- [SoulEditorViewModel.cs](file://src/SiliconLife.App/Web/Models/SoulEditorViewModel.cs)
- [TaskViewModel.cs](file://src/SiliconLife.App/Web/Models/TaskViewModel.cs)
- [TimerExecutionViewModel.cs](file://src/SiliconLife.App/Web/Models/TimerExecutionViewModel.cs)
- [TimerViewModel.cs](file://src/SiliconLife.App/Web/Models/TimerViewModel.cs)
- [ToolPermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/ToolPermissionViewModel.cs)
- [UsageViewModel.cs](file://src/SiliconLife.App/Web/Models/UsageViewModel.cs)
- [ViewModelBase.cs](file://src/SiliconLife.App/Web/Models/ViewModelBase.cs)
- [WorkNoteViewModel.cs](file://src/SiliconLife.App/Web/Models/WorkNoteViewModel.cs)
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
This document describes the complete RESTful API surface exposed by the 24 Web controllers. It covers HTTP methods, URL patterns, request/response schemas, authentication requirements, error codes, parameter validation, and integration patterns. It also documents the ViewModel classes and data transfer objects used across the API.

## Project Structure
The Web API is implemented as a set of controllers under src/SiliconLife.App/Web/Controllers, each exposing one or more endpoints. Controllers render HTML views for browser navigation and JSON APIs for programmatic access. ViewModels and DTOs reside under src/SiliconLife.App/Web/Models.

```mermaid
graph TB
subgraph "Controllers"
AC["AboutController"]
AuC["AuditController"]
BC["BeingController"]
CC["ChatController"]
CHC["ChatHistoryController"]
CBC["CodeBrowserController"]
CHvC["CodeHoverController"]
CfgC["ConfigController"]
DBC["DashboardController"]
ExcC["ExecutorController"]
HC["HelpController"]
IC["InitController"]
KC["KnowledgeController"]
LC["LogController"]
MC["MemoryController"]
PC["PermissionController"]
PRc["PermissionRequestController"]
ProC["ProjectController"]
SysC["SystemController"]
TC["TaskController"]
TiC["TimerController"]
TPc["ToolPermissionController"]
UC["UsageController"]
WNC["WorkNoteController"]
end
subgraph "Models"
AVm["AboutViewModel"]
AuVm["AuditViewModel"]
BVm["BeingViewModel"]
CHVm["ChatHistoryViewModel"]
CM["ChatMessage"]
CVm["ChatViewModel"]
CBVm["CodeBrowserViewModel"]
CECM["CodeEditorCacheModel"]
CfgVm["ConfigViewModel"]
DBVm["DashboardViewModel"]
ExVm["ExecutorViewModel"]
HVm["HelpViewModel"]
KVm["KnowledgeViewModel"]
LVm["LogViewModel"]
MVm["MemoryViewModel"]
PVm["PermissionViewModel"]
PRVm["PermissionRequestViewModel"]
PTVm["ProjectTaskViewModel"]
PTPVm["ProjectToolPermissionViewModel"]
PVm2["ProjectViewModel"]
SEVm["SoulEditorViewModel"]
TVm["TaskViewModel"]
TiEVm["TimerExecutionViewModel"]
TiVm["TimerViewModel"]
TPVm["ToolPermissionViewModel"]
UVm["UsageViewModel"]
WNVm["WorkNoteViewModel"]
end
AC --> AVm
AuC --> AuVm
BC --> BVm
CC --> CVm
CHC --> CHVm
CBC --> CBVm
CHvC --> CECM
CfgC --> CfgVm
DBC --> DBVm
ExcC --> ExVm
HC --> HVm
IC --> CfgVm
KC --> KVm
LC --> LVm
MC --> MVm
PC --> PVm
PRc --> PRVm
ProC --> PVm2
SysC --> PVm2
TC --> TVm
TiC --> TiVm
TPc --> TPVm
UC --> UVm
WNC --> WNVm
```

**Diagram sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [AuditController.cs:20-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L262)
- [BeingController.cs:24-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L458)
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)
- [ChatHistoryController.cs:22-478](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L22-L478)
- [CodeBrowserController.cs:17-81](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L17-L81)
- [CodeHoverController.cs:25-319](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L25-L319)
- [ConfigController.cs:21-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L672)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ExecutorController.cs:17-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L17-L63)
- [HelpController.cs:27-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L27-L193)
- [InitController.cs:24-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L1445)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [LogController.cs:19-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L19-L171)
- [MemoryController.cs:19-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L815)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)
- [UsageController.cs](file://src/SiliconLife.App/Web/Controllers/UsageController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)

**Section sources**
- [AboutController.cs:20-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L87)
- [AuditController.cs:20-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L262)
- [BeingController.cs:24-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L24-L458)
- [ChatController.cs:25-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L25-L924)
- [ChatHistoryController.cs:22-478](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L22-L478)
- [CodeBrowserController.cs:17-81](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L17-L81)
- [CodeHoverController.cs:25-319](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L25-L319)
- [ConfigController.cs:21-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L21-L672)
- [DashboardController.cs:18-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L94)
- [ExecutorController.cs:17-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L17-L63)
- [HelpController.cs:27-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L27-L193)
- [InitController.cs:24-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L24-L1445)
- [KnowledgeController.cs:17-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L17-L79)
- [LogController.cs:19-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L19-L171)
- [MemoryController.cs:19-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L19-L815)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)

## Core Components
- Controllers: Each controller exposes a Handle method that dispatches to specific actions based on the absolute path. Actions return either HTML (for views) or JSON (for APIs).
- Models: ViewModels and DTOs define the shape of request/response payloads. Examples include AboutViewModel, AuditViewModel, BeingViewModel, ChatViewModel, etc.
- Utilities: Controllers rely on ServiceLocator to obtain services such as SkinManager, ChatSystem, SiliconBeingManager, and others.

Common response patterns:
- JSON responses are rendered via RenderJson with a consistent envelope structure.
- HTML responses are rendered via RenderHtml after constructing a ViewModel and rendering a view.

Authentication and security:
- Authentication is implicit via the host runtime and not explicitly exposed in controller signatures. Controllers access services through ServiceLocator and enforce parameter validation.

**Section sources**
- [AboutController.cs:30-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L87)
- [AuditController.cs:35-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L262)
- [BeingController.cs:37-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L37-L458)
- [ChatController.cs:44-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L924)
- [ChatHistoryController.cs:41-478](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L41-L478)
- [CodeBrowserController.cs:30-81](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L30-L81)
- [CodeHoverController.cs:41-319](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L41-L319)
- [ConfigController.cs:33-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L672)
- [DashboardController.cs:33-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L94)
- [ExecutorController.cs:27-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L27-L63)
- [HelpController.cs:38-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L193)
- [InitController.cs:39-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L1445)
- [KnowledgeController.cs:27-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L27-L79)
- [LogController.cs:31-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L171)
- [MemoryController.cs:31-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L31-L815)
- [PermissionController.cs:28-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L282)

## Architecture Overview
The API follows a simple MVC-like pattern:
- Controllers receive HTTP requests and route to action methods.
- Action methods gather data from services via ServiceLocator.
- Responses are serialized to JSON or rendered HTML templates.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Ctrl as "Controller.Handle()"
participant Svc as "ServiceLocator.Services"
participant Resp as "Response"
Client->>Ctrl : "HTTP Request"
Ctrl->>Ctrl : "Dispatch by path"
Ctrl->>Svc : "Resolve dependencies"
Ctrl->>Resp : "RenderJson(...) or RenderHtml(...)"
Resp-->>Client : "HTTP Response"
```

**Diagram sources**
- [ChatController.cs:44-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L924)
- [InitController.cs:39-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L1445)

## Detailed Component Analysis

### AboutController
- Purpose: Renders the About page and lists plugins.
- Endpoints:
  - GET /about, /about/index → HTML view
  - No API endpoints
- Authentication: None
- Notes: Uses SkinManager and renders AboutViewModel.

**Section sources**
- [AboutController.cs:30-87](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L87)
- [AboutViewModel.cs](file://src/SiliconLife.App/Web/Models/AboutViewModel.cs)

### AuditController
- Purpose: Provides audit logging queries and summaries.
- Endpoints:
  - GET /audit, /audit/index → HTML view
  - GET /api/audit/list → JSON list with pagination and filters
  - GET /api/audit/summary → JSON summary counts
  - GET /api/audit/beings → JSON list of beings with audit records
- Query parameters (list):
  - page (int ≥ 1)
  - permissionType (enum string)
  - result (enum string)
  - beingId (GUID)
  - startDate (ISO date/time)
  - endDate (ISO date/time)
- Response schemas:
  - List: { entries: [...], total: int, page: int, totalPages: int }
  - Summary: { total: int, allowed: int, denied: int, askUser: int }
  - Beings: [{ id: string, displayName: string }]
- Validation:
  - Filters are optional; invalid GUIDs return empty results.
  - Date parsing handles partial dates.
- Authentication: None

**Section sources**
- [AuditController.cs:35-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L262)
- [AuditViewModel.cs](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs)

### BeingController
- Purpose: Manages silicon beings, AI configs, souls, and tool permissions.
- Endpoints:
  - GET /beings, /beings/index → HTML view
  - GET /api/beings/list → JSON array of beings
  - GET /api/beings/detail?id={id} → JSON detail
  - GET /api/beings/activity?id={id} → JSON activity
  - GET /beings/soul?beingId={id} → HTML editor
  - GET /beings/ai-config?beingId={id} → HTML editor
  - GET /beings/tool-permissions?beingId={id} → HTML editor
  - POST /api/beings/soul/save → JSON { success: bool, error?: string }
  - POST /api/beings/ai-config/save → JSON { success: bool, error?: string }
  - GET /api/beings/ai-config/models?clientType={type}&apiKey={key}&region={region} → JSON { models: [...] }
- Request bodies:
  - Save soul: { markdown: string }
  - Save AI config: { beingId: string, useIndependent: bool, aiClientType: string, aiConfig: object }
- Validation:
  - ID parameters must be valid GUIDs; otherwise returns { error: "Invalid ID" } or { error: "Not found" }.

**Section sources**
- [BeingController.cs:37-458](file://src/SiliconLife.App/Web/Controllers/BeingController.cs#L37-L458)
- [BeingViewModel.cs](file://src/SiliconLife.App/Web/Models/BeingViewModel.cs)
- [SoulEditorViewModel.cs](file://src/SiliconLife.App/Web/Models/SoulEditorViewModel.cs)

### ChatController
- Purpose: Real-time chat, history, and streaming.
- Endpoints:
  - GET /chat, /chat/index → HTML view
  - GET /api/chat/stream?channelId={id} → Server-Sent Events
  - GET /api/chat/conversations → JSON list of conversations
  - GET /api/chat/messages?beingId={id} → JSON messages
  - GET /api/chat/history → JSON messages with tool results
  - POST /api/chat/send → JSON { success: bool, messageId?: string }
  - POST /api/chat/stop → JSON { success: bool }
  - POST /api/chat/upload → JSON (multipart/form-data or JSON with local path)
- Streaming:
  - SSE endpoint delegates to Router.HandleSSE.
- Upload validation:
  - Multipart: validates file size ≤ 100MB.
  - JSON path: checks existence and size via DiskExecutor, path traversal protection.
- Request bodies:
  - Send: { channelId: string, content: string }
  - Stop: { channelId: string }
  - Upload (JSON): { channelId: string, filePath: string, isLocalPath: bool }
  - Upload (multipart): form-data file + channelId
- Authentication: None

**Section sources**
- [ChatController.cs:44-924](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L44-L924)
- [ChatViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatViewModel.cs)
- [ChatMessage.cs](file://src/SiliconLife.App/Web/Models/ChatMessage.cs)

### ChatHistoryController
- Purpose: Lists and details chat histories.
- Endpoints:
  - GET /chat-history?beingId={id} → HTML list
  - GET /chat-history-detail?sessionId={id}&beingId={id} → HTML detail
  - GET /api/chat-history/conversations?beingId={id} → JSON conversations
  - GET /api/chat-history/messages?sessionId={id} → JSON messages with tool call/result pairing
  - GET /group-chat-history-detail?sessionId={id} → HTML group detail
  - GET /broadcast-history-detail?sessionId={id} → HTML broadcast detail
- Validation:
  - Invalid GUIDs return appropriate errors; sessions not found return 404.

**Section sources**
- [ChatHistoryController.cs:41-478](file://src/SiliconLife.App/Web/Controllers/ChatHistoryController.cs#L41-L478)
- [ChatHistoryViewModel.cs](file://src/SiliconLife.App/Web/Models/ChatHistoryViewModel.cs)

### CodeBrowserController
- Purpose: Browse types and details.
- Endpoints:
  - GET /code, /code/index → HTML view
  - GET /api/code/types → JSON array of types
  - GET /api/code/detail?name={fullName} → JSON type detail or { error: string }

**Section sources**
- [CodeBrowserController.cs:30-81](file://src/SiliconLife.App/Web/Controllers/CodeBrowserController.cs#L30-L81)
- [CodeBrowserViewModel.cs](file://src/SiliconLife.App/Web/Models/CodeBrowserViewModel.cs)

### CodeHoverController
- Purpose: Hover tips and editor registration for code intelligence.
- Endpoints:
  - POST /api/code/register → JSON { editorGuid: string }
  - POST /api/code/update → JSON { success: bool }
  - POST /api/code/unregister → JSON { success: bool }
  - GET /api/code/hover → HTML hover tip
- Request bodies:
  - Register: { language: string }
  - Update: { editorGuid: string, code?: string }
  - Unregister: { editorGuid: string }
  - Hover (POST): { editorGuid?: string, word: string, language?: string, line?: number, column?: number }
- Validation:
  - Missing required parameters return { error: string }.
- Notes:
  - Hover supports both POST body and query parameters for backward compatibility.

**Section sources**
- [CodeHoverController.cs:41-319](file://src/SiliconLife.App/Web/Controllers/CodeHoverController.cs#L41-L319)
- [CodeEditorCacheModel.cs](file://src/SiliconLife.App/Web/Models/CodeEditorCacheModel.cs)

### ConfigController
- Purpose: Configuration editor and saving.
- Endpoints:
  - GET /config, /config/index → HTML view
  - POST /config/save → JSON { success: bool, message?: string }
  - GET /config/aioptions → JSON options for AI config keys
- Save semantics:
  - Accepts { key: string, value: string|null }.
  - Supports conversion for multiple types (string, int, long, double, bool, guid, timespan, datetime, directory, enum, dictionary).
  - Special handling for AIConfig_* keys updates per-client config dictionaries.
- Authentication: None

**Section sources**
- [ConfigController.cs:33-672](file://src/SiliconLife.App/Web/Controllers/ConfigController.cs#L33-L672)
- [ConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs)

### DashboardController
- Purpose: System statistics and metrics.
- Endpoints:
  - GET /dashboard, /dashboard/index → HTML view
  - GET /api/dashboard/stats → JSON { beingCount: int, activeBeings: int, uptime: string, memoryMB: number }
  - GET /api/dashboard/metrics → JSON { timestamps: string[], messageCounts: int[] }

**Section sources**
- [DashboardController.cs:33-94](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L94)
- [DashboardViewModel.cs](file://src/SiliconLife.App/Web/Models/DashboardViewModel.cs)

### ExecutorController
- Purpose: Executor status.
- Endpoints:
  - GET /executors, /executors/index → HTML view
  - GET /api/executors/status → JSON status array

**Section sources**
- [ExecutorController.cs:27-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L27-L63)
- [ExecutorViewModel.cs](file://src/SiliconLife.App/Web/Models/ExecutorViewModel.cs)

### HelpController
- Purpose: Help documentation browsing and search.
- Endpoints:
  - GET /help, /help/index → HTML index
  - GET /help/{topic} → HTML topic
  - GET /api/help/search?q={query} → JSON { query: string, count: int, results: [...] }
- Query parameters:
  - lang: overrides language for rendering.
- Authentication: None

**Section sources**
- [HelpController.cs:38-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L193)
- [HelpViewModel.cs](file://src/SiliconLife.App/Web/Models/HelpViewModel.cs)

### InitController
- Purpose: First-run initialization and AI config metadata.
- Endpoints:
  - GET /init → HTML form (or redirect if initialized)
  - POST /init → Saves configuration and redirects
  - GET /init/ai-config-metadata → JSON metadata for AI config fields
- Form fields (POST):
  - nickname, curatorName, aiClientType, webSkin, language, plus ai_* fields.
- Metadata:
  - Returns field definitions and options for a given client type.

**Section sources**
- [InitController.cs:39-1445](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L39-L1445)
- [ConfigViewModel.cs](file://src/SiliconLife.App/Web/Models/ConfigViewModel.cs)

### KnowledgeController
- Purpose: Knowledge graph visualization.
- Endpoints:
  - GET /knowledge, /knowledge/index → HTML view
  - GET /api/knowledge/graph → JSON { nodes: [...], edges: [...] }

**Section sources**
- [KnowledgeController.cs:27-79](file://src/SiliconLife.App/Web/Controllers/KnowledgeController.cs#L27-L79)
- [KnowledgeViewModel.cs](file://src/SiliconLife.App/Web/Models/KnowledgeViewModel.cs)

### LogController
- Purpose: Logs viewer.
- Endpoints:
  - GET /logs, /logs/index → HTML view
  - GET /api/logs/list → JSON { logs: [...], page: int, pageSize: int, total: int, totalPages: int }
  - GET /api/logs/beings → JSON list (disabled in shared module)
  - GET /api/logs/levels → JSON list of log levels with localized names
- Query parameters:
  - level (enum), beingId (GUID or "system"), startDate, endDate, page, pageSize

**Section sources**
- [LogController.cs:31-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L171)
- [LogViewModel.cs](file://src/SiliconLife.App/Web/Models/LogViewModel.cs)

### MemoryController
- Purpose: Memory entries, timeline, and search.
- Endpoints:
  - GET /memory, /memory/index?beingId={id} → HTML view
  - GET /api/memory/list → JSON paginated entries
  - GET /api/memory/detail/{id}?beingId={id} → JSON entry
  - GET /api/memory/stats?beingId={id} → JSON stats
  - GET /api/memory/search?beingId={id}&keyword={term}&maxResults={n} → JSON results
  - GET /api/memory/beings → JSON list of beings
  - GET /api/memory/trace/{id}?beingId={id} → JSON { summary, originalEntries }
  - GET /api/memory/timeline-html → JSON { html: string }
- Validation:
  - Missing or invalid parameters return { error: string }.
- Pagination:
  - page, pageSize with computed total and totalPages.

**Section sources**
- [MemoryController.cs:31-815](file://src/SiliconLife.App/Web/Controllers/MemoryController.cs#L31-L815)
- [MemoryViewModel.cs](file://src/SiliconLife.App/Web/Models/MemoryViewModel.cs)

### PermissionController
- Purpose: Manage permission ACL rules and custom permission callback code for a being.
- Endpoints:
  - GET /permissions?beingId={id} → HTML editor
  - GET /api/permissions/list?beingId={id} → JSON ACL rules
  - POST /api/permissions/save?beingId={id} → JSON { success: bool, message?: string, error?: string }
- Validation:
  - beingId required and must reference an existing being.
- Save flow:
  - Compiles code to validate, then saves with security scan, then applies to running being.

**Section sources**
- [PermissionController.cs:28-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L28-L282)
- [PermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs)

### Additional Controllers (Overview)
The remaining controllers follow similar patterns:
- PermissionRequestController: Manages permission requests.
- ProjectController: Project-related operations.
- SystemController: System-level controls.
- TaskController: Task management.
- TimerController: Timer operations.
- ToolPermissionController: Tool-specific permissions.
- UsageController: Usage metrics.
- WorkNoteController: Work note operations.

These controllers expose HTML views and/or JSON APIs with consistent parameter validation and response envelopes.

**Section sources**
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
- [ProjectController.cs](file://src/SiliconLife.App/Web/Controllers/ProjectController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [TaskController.cs](file://src/SiliconLife.App/Web/Controllers/TaskController.cs)
- [TimerController.cs](file://src/SiliconLife.App/Web/Controllers/TimerController.cs)
- [ToolPermissionController.cs](file://src/SiliconLife.App/Web/Controllers/ToolPermissionController.cs)
- [UsageController.cs](file://src/SiliconLife.App/Web/Controllers/UsageController.cs)
- [WorkNoteController.cs](file://src/SiliconLife.App/Web/Controllers/WorkNoteController.cs)

## Dependency Analysis
Controllers depend on ServiceLocator for runtime services. Common dependencies include:
- SkinManager: for UI skins
- ChatSystem: for chat operations
- SiliconBeingManager: for beings and memory
- Router: for SSE streaming
- StorageFactory: for uploads
- IAIClientFactory: for AI client configuration

```mermaid
graph LR
Ctrl["Controller"] --> SL["ServiceLocator"]
SL --> SM["SkinManager"]
SL --> CS["ChatSystem"]
SL --> SBM["SiliconBeingManager"]
SL --> RT["Router"]
SL --> STF["StorageFactory"]
SL --> IF["IAIClientFactory"]
```

**Diagram sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [InitController.cs:31-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L31-L37)

**Section sources**
- [ChatController.cs:35-42](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L35-L42)
- [InitController.cs:31-37](file://src/SiliconLife.App/Web/Controllers/InitController.cs#L31-L37)

## Performance Considerations
- Chat streaming: SSE streaming is delegated to Router; ensure channel IDs are valid to avoid unnecessary work.
- Pagination: Many list endpoints support page/pageSize; choose reasonable limits to avoid large payloads.
- File uploads: 100MB limit enforced; consider chunked uploads for larger files.
- Memory queries: Timeline and search operations can be expensive; filter early by date ranges and keywords.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common error scenarios:
- 404 Not Found: Invalid path or missing resources.
- 400 Bad Request: Missing or invalid parameters (e.g., GUIDs).
- 500 Internal Server Error: Exceptions during processing; check logs.

Typical error responses:
- JSON: { error: string } or { success: false, error: string }
- HTML: Error page with descriptive message

Validation tips:
- Always validate GUID parameters before use.
- For upload endpoints, verify file size and path safety.
- For list endpoints, ensure page ≥ 1 and pageSize within acceptable bounds.

**Section sources**
- [ChatController.cs:487-589](file://src/SiliconLife.App/Web/Controllers/ChatController.cs#L487-L589)
- [LogController.cs:59-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L171)
- [PermissionController.cs:105-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L282)

## Conclusion
The API provides a comprehensive set of endpoints for administration, monitoring, collaboration, and knowledge management. Controllers consistently return JSON for programmatic access and HTML for interactive dashboards. Parameter validation and error handling are implemented across endpoints to ensure robust operation.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference Summary
- Base path: /{controller}[/{action}]
- Content types:
  - JSON: application/json
  - HTML: text/html
  - SSE: text/event-stream
  - Multipart: multipart/form-data

### Example Requests/Responses
- GET /api/chat/conversations
  - Response: [{ sessionId: string, beingId: string|null, type: "single"|"group", displayName: string, lastMessage: string, lastTime: string }]

- POST /api/chat/send
  - Body: { channelId: string, content: string }
  - Response: { success: true, messageId: string }

- POST /api/chat/upload (multipart)
  - Body: form-data file + optional channelId
  - Response: { success: true, fileName: string, fileSize: number }

- GET /api/memory/list?beingId={id}&page=1&pageSize=20
  - Response: { success: true, data: [...], pagination: { currentPage: number, pageSize: number, totalCount: number, totalPages: number } }

[No sources needed since this section aggregates examples without quoting specific code]
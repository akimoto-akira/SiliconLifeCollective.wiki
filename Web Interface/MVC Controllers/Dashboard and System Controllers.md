# Dashboard and System Controllers

<cite>
**Referenced Files in This Document**
- [DashboardController.cs](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs)
- [SystemController.cs](file://src/SiliconLife.App/Web/Controllers/SystemController.cs)
- [AboutController.cs](file://src/SiliconLife.App/Web/Controllers/AboutController.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document provides comprehensive documentation for the dashboard and system management controllers:
- DashboardController: Provides a system overview, including aggregate statistics and recent message metrics.
- SystemController: Exposes runtime management endpoints (e.g., graceful shutdown) with strict security controls.
- AboutController: Displays application information and plugin details.

It covers API endpoints, data aggregation patterns, real-time status reporting, examples of monitoring and administrative operations, and addresses security considerations and error handling for critical functions.

## Project Structure
The controllers are part of the web layer and rely on core runtime services via a service locator pattern. The base Controller class centralizes HTTP response helpers and request utilities.

```mermaid
graph TB
subgraph "Web Layer"
C["Controller (base)"]
DC["DashboardController"]
SC["SystemController"]
AC["AboutController"]
end
subgraph "Core Runtime"
ML["MainLoop"]
PM["PerformanceMonitor"]
end
DC --> C
SC --> C
AC --> C
DC --> ML
SC --> ML
ML --> PM
```

**Diagram sources**
- [DashboardController.cs:18-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L48)
- [SystemController.cs:20-42](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L20-L42)
- [AboutController.cs:20-41](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L41)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [DashboardController.cs:18-48](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L48)
- [SystemController.cs:20-42](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L20-L42)
- [AboutController.cs:20-41](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L20-L41)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

## Core Components
- Base Controller: Provides rendering helpers (HTML/JSON/text), redirection, cookie/header manipulation, query/body parsing, and client IP extraction.
- DashboardController: Serves the dashboard UI and exposes JSON endpoints for stats and metrics. Aggregates being counts, active beings, process uptime/memory, and recent message counts per minute.
- SystemController: Implements secure admin endpoints such as graceful shutdown, enforcing localhost-only access and logging all actions.
- AboutController: Renders an about page and lists loaded plugins with localized metadata.

Key responsibilities:
- Data aggregation: DashboardController collects system-level metrics from process info and chat/message systems.
- Real-time status: Metrics endpoint returns time-series-like arrays for timestamps and counts suitable for live charts.
- Administrative operations: SystemController handles lifecycle control with safety checks and asynchronous cleanup.

**Section sources**
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [SystemController.cs:28-101](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L28-L101)
- [AboutController.cs:30-86](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L86)

## Architecture Overview
The controllers follow a simple routing-by-path approach within each controller’s Handle method. They use the base Controller to render responses and interact with core services through ServiceLocator or static accessors.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Router as "HTTP Router"
participant DC as "DashboardController"
participant SC as "SystemController"
participant ML as "MainLoop"
participant PM as "PerformanceMonitor"
Client->>Router : GET /dashboard
Router->>DC : Handle()
DC-->>Client : HTML view
Client->>Router : GET /api/dashboard/stats
Router->>DC : GetStats()
DC-->>Client : JSON {beingCount, activeBeings, uptime, memoryMB}
Client->>Router : GET /api/dashboard/metrics
Router->>DC : GetMetrics()
DC-->>Client : JSON {timestamps[], messageCounts[]}
Client->>Router : POST /api/system/shutdown
Router->>SC : HandleShutdown()
SC->>ML : Stop()
SC-->>Client : JSON {status : "shutting_down"}
```

**Diagram sources**
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [SystemController.cs:28-101](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L28-L101)
- [MainLoop.cs:156-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L156-L178)

## Detailed Component Analysis

### DashboardController
Responsibilities:
- Serve the dashboard UI at /dashboard and /dashboard/index.
- Provide system stats at /api/dashboard/stats.
- Provide recent message metrics at /api/dashboard/metrics.

API Endpoints:
- GET /dashboard
  - Returns HTML dashboard view.
- GET /dashboard/index
  - Alias for the dashboard index.
- GET /api/dashboard/stats
  - Returns JSON with:
    - beingCount: total number of beings
    - activeBeings: count of non-idle beings
    - uptime: process uptime string
    - memoryMB: working set memory in MB
- GET /api/dashboard/metrics
  - Returns JSON with:
    - timestamps: last 20 minutes’ HH:mm labels
    - messageCounts: corresponding message counts per minute

Data Aggregation Patterns:
- Stats:
  - Being counts from SiliconBeingManager.
  - Process uptime and memory from OS process info.
- Metrics:
  - Retrieves raw per-minute message counts and constructs fixed-length arrays for consistent charting.

Real-Time Status Reporting:
- Clients can poll /api/dashboard/metrics to update charts every few seconds.
- For true streaming, consider integrating Server-Sent Events (SSE) alongside these endpoints.

Security Considerations:
- No explicit authorization is enforced in this controller; ensure network exposure is controlled by deployment configuration if needed.

Error Handling:
- Unhandled paths return 404.
- Rendering helpers handle content type and status codes consistently.

Example Usage:
- Monitoring: Poll /api/dashboard/stats every 10s to display current load and memory usage.
- Charting: Poll /api/dashboard/metrics every 5–10s to refresh a line chart of messages per minute.

**Section sources**
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)
- [Controller.cs:47-74](file://src/SiliconLife.App/Web/Controller.cs#L47-L74)

#### Class Diagram
```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html, statusCode)
+RenderJson(data, statusCode)
+RenderText(text, contentType, statusCode)
+Redirect(location, statusCode)
+GetQueryValue(key, defaultValue)
+GetRequestBody()
+GetJsonBody<T>()
+SetCookie(name, value, expiresMinutes)
+GetCookie(name)
+SetHeader(name, value)
+SetStatusCode(statusCode)
+IsAjaxRequest()
+GetClientIp()
}
class DashboardController {
+Handle()
-Index()
-GetStats()
-GetMetrics()
}
DashboardController --|> Controller
```

**Diagram sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L18-L92)
- [Controller.cs:20-151](file://src/SiliconLife.App/Web/Controller.cs#L20-L151)

### SystemController
Responsibilities:
- Implement safe administrative endpoints.
- Enforce localhost-only access for sensitive operations.
- Log all administrative actions and errors.

API Endpoints:
- POST /api/system/shutdown
  - Gracefully shuts down the application after responding to the caller.
  - Response includes a status indicating shutdown initiation.

Processing Logic:
- Validates that the request originates from loopback address.
- Logs warnings for blocked requests.
- Responds immediately, then asynchronously stops MainLoop and saves configuration.

Security Considerations:
- Strict loopback check prevents remote execution of shutdown.
- All attempts are logged with source address.

Error Handling:
- Exceptions during shutdown steps are caught and logged; a 500 JSON error may be returned if response writing fails.

Example Use Cases:
- Orchestration scripts trigger graceful shutdown before deployments.
- Health probes can call a separate health endpoint (not implemented here) while keeping shutdown restricted.

```mermaid
flowchart TD
Start(["POST /api/system/shutdown"]) --> CheckIP["Check Remote Address"]
CheckIP --> IsLoopback{"Is Loopback?"}
IsLoopback --> |No| Deny["Log Warning<br/>Return 403 Forbidden"]
IsLoopback --> |Yes| Respond["Respond 'shutting_down'"]
Respond --> AsyncTask["Async Task"]
AsyncTask --> Delay["Delay 200ms"]
Delay --> StopMainLoop["Stop MainLoop"]
StopMainLoop --> SaveConfig["Save Configuration"]
SaveConfig --> End(["Done"])
Deny --> End
```

**Diagram sources**
- [SystemController.cs:44-101](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L44-L101)
- [MainLoop.cs:156-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L156-L178)

**Section sources**
- [SystemController.cs:28-101](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L28-L101)

### AboutController
Responsibilities:
- Render the about page at /about and /about/index.
- Populate plugin list with localized metadata.

API Endpoints:
- GET /about
  - Returns HTML about view with plugin details.
- GET /about/index
  - Alias for the about index.

Data Aggregation Patterns:
- Retrieves PluginLoader from ServiceLocator.
- Iterates loaded plugins and builds a dictionary of plugin info using localized getters.

Security Considerations:
- Read-only informational endpoint; no special auth required.

Error Handling:
- If PluginLoader is unavailable, returns an empty plugin list gracefully.

Example Use Cases:
- Administrators review installed plugins and versions.
- Frontend displays plugin cards with name, version, description, and author.

**Section sources**
- [AboutController.cs:30-86](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L30-L86)

## Dependency Analysis
- DashboardController depends on:
  - ServiceLocator for SiliconBeingManager, ChatSystem, and SkinManager.
  - OS process info for uptime and memory.
  - ChatSystem for message metrics.
- SystemController depends on:
  - LogManager for audit-style logging.
  - MainLoop for graceful shutdown.
  - Config for saving state during shutdown.
- AboutController depends on:
  - ServiceLocator for SkinManager and PluginLoader.
  - Config for language selection when localizing plugin info.

```mermaid
graph LR
DC["DashboardController"] --> SL["ServiceLocator"]
DC --> SM["SkinManager"]
DC --> BM["SiliconBeingManager"]
DC --> CS["ChatSystem"]
SC["SystemController"] --> LM["LogManager"]
SC --> ML["MainLoop"]
SC --> CFG["Config"]
AC["AboutController"] --> SL
AC --> SM
AC --> PL["PluginLoader"]
AC --> CFG
```

**Diagram sources**
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [SystemController.cs:26-27](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L26-L27)
- [AboutController.cs:25-28](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L25-L28)

**Section sources**
- [DashboardController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L25-L31)
- [SystemController.cs:26-27](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L26-L27)
- [AboutController.cs:25-28](file://src/SiliconLife.App/Web/Controllers/AboutController.cs#L25-L28)

## Performance Considerations
- Avoid heavy work inside request handlers; prefer lightweight aggregation and delegate long-running tasks to background services.
- Cache frequently accessed read-only data (e.g., plugin list) if the plugin set is stable.
- Use pagination or limits for large datasets (e.g., message metrics).
- Leverage PerformanceMonitor for tracking hot paths and identifying bottlenecks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- 404 Not Found:
  - Ensure correct path casing and trailing slashes match controller routing logic.
- 403 Forbidden on shutdown:
  - Verify the request originates from loopback; reverse proxies must not expose this endpoint externally.
- Empty metrics or zero counts:
  - Confirm ChatSystem is initialized and receiving messages; verify polling intervals.
- Shutdown does not complete:
  - Check logs for exceptions during MainLoop stop or config save; ensure no blocking operations remain.

Operational tips:
- Monitor logs around shutdown to confirm graceful behavior.
- Use /api/dashboard/stats to validate system health before and after maintenance windows.

**Section sources**
- [SystemController.cs:44-101](file://src/SiliconLife.App/Web/Controllers/SystemController.cs#L44-L101)
- [DashboardController.cs:33-92](file://src/SiliconLife.App/Web/Controllers/DashboardController.cs#L33-L92)

## Conclusion
These controllers provide essential operational visibility and control:
- DashboardController offers quick insights into system activity and performance.
- SystemController enables safe administrative operations with strong safeguards.
- AboutController surfaces application and plugin information for transparency.

Adopt recommended security practices, implement robust monitoring, and integrate with your orchestration tools for reliable operations.

[No sources needed since this section summarizes without analyzing specific files]
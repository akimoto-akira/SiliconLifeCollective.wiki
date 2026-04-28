# Dashboard Controller

<cite>
**Referenced Files in This Document**
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [Controller.cs](file://src/SiliconLife.Default/Web/Controller.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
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
This document provides comprehensive documentation for the DashboardController, which delivers the main administrative interface for system monitoring and management. It explains the dashboard view model structure, data aggregation patterns, and real-time status updates. It also covers controller actions for retrieving system metrics, displaying configuration summaries, and presenting operational statistics. The document details integrations with performance monitoring, system health checks, and user activity tracking, along with examples of dashboard widget implementation, data visualization patterns, responsive design considerations, security permissions, and relationships with other system controllers.

## Project Structure
The dashboard feature spans three layers:
- Controller layer: routes HTTP requests and orchestrates data retrieval and rendering.
- Model layer: defines the dashboard view model for client-side consumption.
- View layer: renders HTML and JavaScript for real-time widgets and charts.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Routes HTTP requests"]
Controller["DashboardController<br/>Handles /dashboard and /api/dashboard/*"]
View["DashboardView<br/>Renders HTML and JS"]
Model["DashboardViewModel<br/>Typed view model"]
end
subgraph "Services"
ServiceLocator["ServiceLocator<br/>Provides runtime services"]
SkinManager["SkinManager<br/>Manages UI skins"]
ChatSystem["ChatSystem<br/>Message metrics"]
BeingManager["SiliconBeingManager<br/>Being counts and status"]
end
Router --> Controller
Controller --> View
Controller --> Model
Controller --> ServiceLocator
ServiceLocator --> SkinManager
ServiceLocator --> ChatSystem
ServiceLocator --> BeingManager
```

**Diagram sources**
- [Router.cs:31-35](file://src/SiliconLife.Default/Web/Router.cs#L31-L35)
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)

**Section sources**
- [Router.cs:31-35](file://src/SiliconLife.Default/Web/Router.cs#L31-L35)
- [DashboardController.cs:18-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L47)
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)

## Core Components
- DashboardController: Routes requests to index page or API endpoints, aggregates system stats and metrics, and renders JSON responses.
- DashboardViewModel: Strongly typed model for dashboard widgets (counts, uptime, memory, CPU usage).
- DashboardView: Renders the dashboard page, injects styles, and initializes JavaScript for periodic updates and chart drawing.

Key responsibilities:
- Route handling for /dashboard and /api/dashboard/*.
- Aggregation of beings, memory, and uptime for stats.
- Aggregation of message metrics for the last 20 minutes.
- Rendering HTML and JavaScript for real-time updates.

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [DashboardViewModel.cs:18-24](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L18-L24)
- [DashboardView.cs:26-113](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L26-L113)

## Architecture Overview
The dashboard follows a layered MVC-like architecture:
- Router registers routes for the dashboard and dispatches requests to the controller.
- Controller retrieves services via ServiceLocator and constructs the view model.
- View renders HTML and embeds JavaScript to periodically fetch stats and draw charts.

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Router as "Router"
participant Controller as "DashboardController"
participant Services as "ServiceLocator"
participant View as "DashboardView"
Client->>Router : GET /dashboard
Router->>Controller : Dispatch to Index()
Controller->>Services : Resolve SkinManager, ChatSystem, BeingManager
Controller->>View : Render(DashboardViewModel)
View-->>Client : HTML with embedded JS
Client->>Controller : GET /api/dashboard/stats
Controller->>Services : Resolve BeingManager, Process
Controller-->>Client : JSON { beingCount, activeBeings, uptime, memoryMB }
Client->>Controller : GET /api/dashboard/metrics
Controller->>Services : Resolve ChatSystem
Controller-->>Client : JSON { timestamps, messageCounts }
```

**Diagram sources**
- [Router.cs:31-35](file://src/SiliconLife.Default/Web/Router.cs#L31-L35)
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)

## Detailed Component Analysis

### DashboardController
Responsibilities:
- Route handling for dashboard index and API endpoints.
- Stats aggregation: total beings, active beings, uptime, memory usage.
- Metrics aggregation: per-minute message counts for the last 20 minutes.
- Rendering: HTML for index and JSON for APIs.

Processing logic highlights:
- Index action selects a skin, creates a view model, renders HTML, and sets active menu.
- Stats action computes uptime from process start time and memory usage in MB.
- Metrics action builds timestamps and aggregates counts from ChatSystem metrics.

```mermaid
flowchart TD
Start(["Handle()"]) --> PathCheck{"Path matches?"}
PathCheck --> |"/dashboard" or "/dashboard/index"| Index["Index()"]
PathCheck --> |"/api/dashboard/stats"| Stats["GetStats()"]
PathCheck --> |"/api/dashboard/metrics"| Metrics["GetMetrics()"]
PathCheck --> |Other| NotFound["404"]
Index --> RenderIndex["Render DashboardView with DashboardViewModel"]
Stats --> ComputeStats["Compute beings, uptime, memory"]
Metrics --> BuildMetrics["Build 20-min timestamps and counts"]
ComputeStats --> JsonStats["Render JSON stats"]
BuildMetrics --> JsonMetrics["Render JSON metrics"]
RenderIndex --> End(["Done"])
JsonStats --> End
JsonMetrics --> End
NotFound --> End
```

**Diagram sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)

### DashboardViewModel
Structure:
- TotalBeings: integer count of all beings.
- ActiveBeings: integer count of non-idle beings.
- Uptime: system uptime as TimeSpan.
- TotalTasks and RunningTasks: task-related statistics placeholders.
- CpuUsage and MemoryUsage: numeric fields for system resource metrics.

Usage:
- Populated by the controller and rendered by the view.
- Provides a strongly-typed contract for client-side JavaScript updates.

**Section sources**
- [DashboardViewModel.cs:18-24](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L18-L24)

### DashboardView
Rendering pipeline:
- Renders a page with a skin, localization, and embedded scripts/styles.
- Body layout includes stat cards and a chart container.
- JavaScript:
  - Periodic updates for stats every 5 seconds.
  - Periodic updates for metrics chart every 10 seconds.
  - Chart drawing routine that creates SVG bars scaled to max value.

Responsive design:
- Styles define width and height for the chart container and SVG.
- CSS selectors ensure adaptability across screen sizes.

```mermaid
classDiagram
class DashboardView {
+Render(model) string
-RenderBody(vm) H
-GetStyles() CssBuilder
-GetScripts() JsSyntax
}
class DashboardViewModel {
+int TotalBeings
+int ActiveBeings
+TimeSpan Uptime
+int TotalTasks
+int RunningTasks
+double CpuUsage
+double MemoryUsage
}
DashboardView --> DashboardViewModel : "renders"
```

**Diagram sources**
- [DashboardView.cs:18-113](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L113)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)

**Section sources**
- [DashboardView.cs:18-113](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L113)

### Controller Base and Routing
- Controller base provides rendering helpers for HTML, JSON, and cookies.
- Router registers the dashboard controller for multiple paths and dispatches requests to the controller.

Integration points:
- Router.RegisterControllers registers the dashboard controller for both index and API endpoints.
- Program initializes services and registers the router, enabling controller resolution.

**Section sources**
- [Controller.cs:35-63](file://src/SiliconLife.Default/Web/Controller.cs#L35-L63)
- [Router.cs:31-35](file://src/SiliconLife.Default/Web/Router.cs#L31-L35)
- [Program.cs:221-221](file://src/SiliconLife.Default/Program.cs#L221-L221)

### Skin and Theming
- AdminSkin provides theme variables and reusable UI components used by the dashboard.
- DashboardView composes the page with skin-provided styles and scripts.

**Section sources**
- [AdminSkin.cs:32-44](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L32-L44)
- [DashboardView.cs:59-69](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L59-L69)

### Security and Permissions
- WebSecurity provides IP allowlist/blacklist controls and configuration-driven enforcement.
- WebCode attributes mark web-accessible code for discovery and introspection.
- While the dashboard itself does not explicitly enforce permissions, the broader system uses ACL and permission callbacks for access control.

Recommendations:
- Apply IP allowlisting for dashboard endpoints in production.
- Consider adding role-based access control for administrative dashboards.

**Section sources**
- [WebSecurity.cs:34-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L162)
- [WebSecurity.cs:165-274](file://src/SiliconLife.Default/Web/WebSecurity.cs#L165-L274)

## Dependency Analysis
The dashboard controller depends on:
- ServiceLocator for runtime service resolution.
- SkinManager for UI skin selection.
- ChatSystem for message metrics.
- SiliconBeingManager for being counts and status.

```mermaid
graph LR
DC["DashboardController"] --> SL["ServiceLocator"]
DC --> SM["SkinManager"]
DC --> CS["ChatSystem"]
DC --> BM["SiliconBeingManager"]
DC --> DV["DashboardView"]
DC --> DVM["DashboardViewModel"]
```

**Diagram sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)
- [DashboardController.cs:49-56](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L49-L56)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

**Section sources**
- [DashboardController.cs:24-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L24-L30)

## Performance Considerations
- Stats polling interval: 5 seconds for stats, 10 seconds for metrics. Adjust based on server capacity and client responsiveness needs.
- Metrics window: 20-minute sliding window. Consider caching or downsampling for very high-frequency deployments.
- Memory usage: Computed from current process working set. Monitor for spikes and correlate with system load.
- Rendering: SVG chart creation is client-side. For large datasets, consider server-side aggregation or canvas-based rendering.

## Troubleshooting Guide
Common issues and resolutions:
- 404 Not Found: Verify router registration for /dashboard and /api/dashboard/*.
- Empty stats: Ensure ServiceLocator resolves SkinManager, ChatSystem, and SiliconBeingManager.
- Chart not updating: Confirm JavaScript intervals and fetch endpoints are reachable.
- Permission errors: Review IP allowlist/blacklist configuration and system ACL settings.

**Section sources**
- [Router.cs:31-35](file://src/SiliconLife.Default/Web/Router.cs#L31-L35)
- [DashboardController.cs:44-46](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L44-L46)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)

## Conclusion
The DashboardController provides a focused, extensible foundation for system monitoring and management. Its modular design separates routing, data aggregation, and presentation, enabling straightforward enhancements such as additional metrics, expanded widget types, and richer visualizations. Integrating robust security controls and performance tuning ensures reliable operation in production environments.
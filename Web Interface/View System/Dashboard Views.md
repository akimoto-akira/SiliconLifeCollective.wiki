# Dashboard Views

<cite>
**Referenced Files in This Document**
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [ISkin.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [SkinManager.cs](file://src/SiliconLife.Default/Web/ISkin.cs)
- [AdminSkin.cs](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs)
- [ChatSkin.cs](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs)
- [CreativeSkin.cs](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs)
- [DevSkin.cs](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs)
- [ViewBase.cs](file://src/SiliconLife.Default/Web/Views/ViewBase.cs)
- [H.cs](file://src/SiliconLife.Default/Web/H.cs)
- [CssBuilder.cs](file://src/SiliconLife.Default/Web/CssBuilder.cs)
- [JsBuilder.cs](file://src/SiliconLife.Default/Web/JsBuilder.cs)
- [ViewModelBase.cs](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs)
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
This document explains the dashboard view implementations that power the main application interface and overview functionality. It focuses on the DashboardView class, dashboard layout management, and the widget system integration via the skin framework. It also documents the dashboard model structure, data binding patterns, and real-time updates. The skin system, theme support, and responsive design are covered, along with practical examples of customization, widget placement, and user preference management. Integration points with system components, data visualization components, and interactive elements are addressed, alongside performance optimization, lazy loading strategies, and accessibility considerations.

## Project Structure
The dashboard is composed of:
- A controller endpoint that serves the dashboard page and exposes two APIs for statistics and metrics.
- A view that renders the dashboard UI and embeds lightweight JavaScript for periodic updates.
- A skin manager and multiple skins that provide theme and component rendering capabilities.
- A shared HTML/CSS/JS builder infrastructure for constructing pages and widgets.

```mermaid
graph TB
subgraph "Web Layer"
DC["DashboardController"]
DV["DashboardView"]
VM["DashboardViewModel"]
VB["ViewBase"]
SKM["SkinManager"]
ISK["ISkin"]
ADM["AdminSkin"]
CHSK["ChatSkin"]
CRSK["CreativeSkin"]
DEVS["DevSkin"]
H["H (HTML Builder)"]
CSS["CssBuilder"]
JSB["JsBuilder"]
end
DC --> DV
DV --> VM
DV --> VB
DV --> H
DV --> CSS
DV --> JSB
DC --> SKM
SKM --> ISK
ISK --> ADM
ISK --> CHSK
ISK --> CRSK
ISK --> DEVS
```

**Diagram sources**
- [DashboardController.cs:17-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L92)
- [DashboardView.cs:16-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L114)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:16-567](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L16-L567)
- [ChatSkin.cs:16-359](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L16-L359)
- [CreativeSkin.cs:16-561](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L16-L561)
- [DevSkin.cs:16-481](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L16-L481)
- [H.cs:8-253](file://src/SiliconLife.Default/Web/H.cs#L8-L253)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-527](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L527)

**Section sources**
- [DashboardController.cs:17-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L17-L92)
- [DashboardView.cs:16-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L114)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ISkin.cs:43-139](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L139)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)

## Core Components
- DashboardController: Handles routing for the dashboard and exposes two APIs:
  - GET /api/dashboard/stats: Returns system stats (beings count, active beings, uptime, memory).
  - GET /api/dashboard/metrics: Returns chat message frequency metrics aggregated per minute.
- DashboardView: Renders the dashboard page with a stats grid and a chart container, and injects lightweight JavaScript to periodically fetch stats and metrics.
- DashboardViewModel: Holds dashboard data (counts, durations, usage) and integrates with the skin and localization.
- Skin System: Provides theme-aware rendering and reusable UI components for cards, buttons, inputs, and charts.
- ViewBase: Supplies the shell layout (header, sidebar, content area) and common CSS/JS scaffolding.
- HTML/CSS/JS Builders: H, CssBuilder, and JsBuilder enable declarative construction of markup, styles, and scripts.

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [H.cs:8-253](file://src/SiliconLife.Default/Web/H.cs#L8-L253)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-527](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L527)

## Architecture Overview
The dashboard follows a layered MVC-like pattern:
- Controller orchestrates skin selection and view rendering.
- View composes UI using H and skin-provided components.
- ViewModel carries data and skin/localization references.
- SkinManager resolves the active skin from configuration.
- Real-time updates are handled client-side via periodic fetches.

```mermaid
sequenceDiagram
participant U as "User"
participant C as "DashboardController"
participant V as "DashboardView"
participant M as "DashboardViewModel"
participant SM as "SkinManager"
participant S as "ISkin"
participant API as "Stats/Metrics APIs"
U->>C : "GET /dashboard"
C->>SM : "GetSkin()"
SM-->>C : "ISkin instance"
C->>V : "Render(vm)"
V->>S : "RenderHtml(content)"
S-->>V : "Styled HTML"
V-->>U : "HTML response"
U->>API : "GET /api/dashboard/stats"
API-->>U : "JSON stats"
U->>API : "GET /api/dashboard/metrics"
API-->>U : "JSON metrics"
```

**Diagram sources**
- [DashboardController.cs:32-56](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L56)
- [DashboardView.cs:18-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L24)
- [ISkin.cs:52-55](file://src/SiliconLife.Default/Web/ISkin.cs#L52-L55)
- [SkinManager.cs:117-133](file://src/SiliconLife.Default/Web/ISkin.cs#L117-L133)

## Detailed Component Analysis

### DashboardView
Responsibilities:
- Render the dashboard body with a page header, stats grid, and chart container.
- Inject inline CSS for chart sizing and inline JavaScript for periodic updates.
- Delegate page shell and skin rendering to ViewBase and ISkin.

Key behaviors:
- Stats grid: four stat cards for total beings, active beings, uptime, and memory.
- Chart container: SVG element with a fixed viewBox for scalable rendering.
- Inline scripts:
  - Periodic fetch of stats every 5 seconds.
  - Periodic fetch of metrics every 10 seconds.
  - DOM updates for stat values and SVG bar chart drawing.

```mermaid
flowchart TD
Start(["Render(model)"]) --> Cast["Cast to DashboardViewModel"]
Cast --> |Valid| Body["RenderBody(vm)"]
Cast --> |Invalid| Empty["Return empty"]
Body --> Shell["RenderPage(vm.Skin, ... )"]
Shell --> Styles["GetStyles() CSS"]
Shell --> Scripts["GetScripts() JS"]
Scripts --> IntervalStats["setInterval(updateStats, 5000)"]
Scripts --> IntervalMetrics["setInterval(updateChart, 10000)"]
IntervalStats --> FetchStats["fetch('/api/dashboard/stats')"]
IntervalMetrics --> FetchMetrics["fetch('/api/dashboard/metrics')"]
FetchStats --> UpdateDOM["Update stat DOM nodes"]
FetchMetrics --> DrawSVG["Clear SVG and draw bars"]
```

**Diagram sources**
- [DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)

**Section sources**
- [DashboardView.cs:18-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L18-L114)

### DashboardController
Responsibilities:
- Route requests to the dashboard index or API endpoints.
- Construct the view model with the active skin and active menu.
- Provide JSON responses for stats and metrics.

Endpoints:
- GET /dashboard, /dashboard/index → render dashboard page.
- GET /api/dashboard/stats → return stats payload.
- GET /api/dashboard/metrics → return metrics payload.

Data sources:
- Stats: beings count, active beings, process uptime, memory usage.
- Metrics: last 20 minutes of message counts grouped by minute.

**Section sources**
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)

### DashboardViewModel
Structure:
- Exposes numeric and duration fields suitable for rendering in the view.
- Inherits common view metadata (title, active menu, skin, localization, data bags, styles/scripts, meta).

Integration:
- Used by DashboardView to populate localized headers and stat placeholders.
- Skin and localization are resolved via ViewModelBase.

**Section sources**
- [DashboardViewModel.cs:16-25](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs#L16-L25)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)

### Skin System and Theme Support
The skin system enables theme-aware rendering and reusable UI components:
- ISkin defines rendering hooks for HTML shells, error pages, styles, scripts, and UI primitives (buttons, inputs, cards, etc.).
- SkinManager registers and resolves skins by code, supporting runtime theme switching.
- Four built-in skins demonstrate distinct themes:
  - AdminSkin: classic light theme.
  - ChatSkin: modern dark blue theme.
  - CreativeSkin: warm artistic theme.
  - DevSkin: geek dark theme.

Theme variables:
- Each skin defines CSS variables for backgrounds, borders, text, and accents.
- Theme CSS is merged into the page via ViewBase and skin-provided GetThemeCss().

Responsive design:
- ViewBase includes media queries to adapt sidebar width and hide labels on small screens.
- Charts and grids adjust to viewport constraints.

**Section sources**
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [AdminSkin.cs:327-566](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L327-L566)
- [ChatSkin.cs:341-358](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L341-L358)
- [CreativeSkin.cs:337-560](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L337-L560)
- [DevSkin.cs:330-481](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L330-L481)
- [ViewBase.cs:215-241](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L215-L241)

### Widget System Integration
The dashboard leverages the skin’s widget primitives for consistent UI:
- Stat cards: rendered via skin-provided RenderStatCard.
- Cards: rendered via skin-provided RenderCard.
- Inputs and buttons: used in filters/search bars (via common CSS in ViewBase).
- SVG chart: drawn client-side using vanilla JavaScript and appended to the SVG container.

Customization examples:
- Replace skin to change theme globally.
- Extend ISkin to add new widget types (e.g., RenderInsightCard).
- Override ViewBase CSS selectors to tweak layout without changing skins.

**Section sources**
- [ViewBase.cs:418-456](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L418-L456)
- [ISkin.cs:73-81](file://src/SiliconLife.Default/Web/ISkin.cs#L73-L81)
- [AdminSkin.cs:225-231](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L225-L231)
- [ChatSkin.cs:239-244](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L239-L244)
- [CreativeSkin.cs:235-241](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L235-L241)
- [DevSkin.cs:228-234](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L228-L234)

### Data Binding Patterns and Real-Time Updates
Data binding:
- DashboardViewModel holds typed properties bound to the view.
- ViewBase composes the page shell and passes localization and skin to the skin renderer.

Real-time updates:
- Client-side JavaScript periodically polls:
  - Stats endpoint for system metrics.
  - Metrics endpoint for message frequency.
- DOM updates replace text content for stat counters.
- SVG chart is cleared and redrawn with new bars.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant JS as "DashboardView Scripts"
participant API as "DashboardController APIs"
Browser->>JS : "onload"
JS->>API : "GET /api/dashboard/stats"
API-->>JS : "JSON stats"
JS->>Browser : "Update stat DOM nodes"
loop Every 5s
JS->>API : "GET /api/dashboard/stats"
API-->>JS : "JSON stats"
JS->>Browser : "Update stat DOM nodes"
end
loop Every 10s
JS->>API : "GET /api/dashboard/metrics"
API-->>JS : "JSON metrics"
JS->>Browser : "Clear SVG and draw bars"
end
```

**Diagram sources**
- [DashboardView.cs:71-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L114)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

**Section sources**
- [DashboardView.cs:71-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L114)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

### Integration with System Components
- SiliconBeingManager: supplies beings data for stats.
- ChatSystem: supplies message metrics for the chart.
- SkinManager: resolves the active skin from configuration.
- LocalizationManager: provides localized strings for headers and labels.

**Section sources**
- [DashboardController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L20-L30)
- [ViewModelBase.cs:24-26](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L24-L26)

### Practical Examples
- Customizing the dashboard:
  - Change theme by selecting a skin code in configuration; SkinManager resolves it automatically.
  - Add new stat cards by extending DashboardViewModel and updating DashboardView body.
  - Introduce new metrics by adding a new API endpoint and updating the chart drawing logic.
- Widget placement:
  - Use ViewBase’s common CSS grid and card selectors to position content.
  - Leverage skin-provided RenderCard and RenderStatCard for consistent visuals.
- User preference management:
  - Persist skin choice via configuration; SkinManager retrieves it on demand.
  - Store preferences in the Data dictionary of ViewModelBase for server-rendered UI hints.

**Section sources**
- [SkinManager.cs:126-133](file://src/SiliconLife.Default/Web/ISkin.cs#L126-L133)
- [ViewModelBase.cs:24-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L24-L30)
- [ViewBase.cs:418-456](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L418-L456)

## Dependency Analysis
The dashboard depends on:
- Controller -> SkinManager -> ISkin implementations.
- View -> ViewBase -> H/CssBuilder/JsBuilder.
- View -> DashboardViewModel -> ViewModelBase -> LocalizationManager.
- Controller -> SiliconBeingManager and ChatSystem for data.

```mermaid
graph LR
DC["DashboardController"] --> SKM["SkinManager"]
SKM --> ISK["ISkin"]
ISK --> ADM["AdminSkin"]
ISK --> CHSK["ChatSkin"]
ISK --> CRSK["CreativeSkin"]
ISK --> DEVS["DevSkin"]
DV["DashboardView"] --> VB["ViewBase"]
DV --> VM["DashboardViewModel"]
VM --> VMB["ViewModelBase"]
VB --> H["H"]
VB --> CSS["CssBuilder"]
DV --> JSB["JsBuilder"]
DC --> SBM["SiliconBeingManager"]
DC --> CS["ChatSystem"]
```

**Diagram sources**
- [DashboardController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L20-L30)
- [SkinManager.cs:84-139](file://src/SiliconLife.Default/Web/ISkin.cs#L84-L139)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)
- [DashboardView.cs:16-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L24)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ViewModelBase.cs:20-30](file://src/SiliconLife.Default/Web/Models/ViewModelBase.cs#L20-L30)
- [H.cs:8-253](file://src/SiliconLife.Default/Web/H.cs#L8-L253)
- [CssBuilder.cs:18-170](file://src/SiliconLife.Default/Web/CssBuilder.cs#L18-L170)
- [JsBuilder.cs:27-527](file://src/SiliconLife.Default/Web/JsBuilder.cs#L27-L527)

**Section sources**
- [DashboardController.cs:20-30](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L20-L30)
- [DashboardView.cs:16-24](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L24)
- [ViewBase.cs:21-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L21-L80)
- [ISkin.cs:43-82](file://src/SiliconLife.Default/Web/ISkin.cs#L43-L82)

## Performance Considerations
- Minimize DOM updates: batch stat updates and clear/rebuild the chart only when data changes.
- Debounce or throttle API polling intervals to balance freshness and load.
- Lazy load heavy widgets: defer chart initialization until the container is visible.
- Optimize CSS: rely on shared variables and minimal overrides; avoid excessive reflows.
- Reduce payload sizes: return compact JSON for stats and metrics; cache recent values client-side.
- Virtualize lists: if dashboard grows to show many items, consider virtual scrolling.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Dashboard does not render:
  - Verify controller route matches and that SkinManager returns a valid skin.
  - Confirm ViewBase.RenderPage receives non-null skin and localization.
- Stats or metrics not updating:
  - Check browser network panel for 200 responses from /api/dashboard/stats and /api/dashboard/metrics.
  - Inspect console for JavaScript errors in setInterval callbacks or fetch handlers.
- Theme mismatch:
  - Ensure the configured skin code exists in SkinManager and resolves to a registered ISkin.
  - Confirm GetThemeCss() variables are applied before page paint.
- Responsive layout issues:
  - Review media queries in ViewBase and ensure viewport meta tag is present.

**Section sources**
- [DashboardController.cs:32-56](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L56)
- [ViewBase.cs:37-80](file://src/SiliconLife.Default/Web/Views/ViewBase.cs#L37-L80)
- [SkinManager.cs:117-133](file://src/SiliconLife.Default/Web/ISkin.cs#L117-L133)
- [DashboardView.cs:71-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L114)

## Conclusion
The dashboard view system combines a concise controller, a skin-aware view, and a lightweight builder stack to deliver a responsive, themeable overview interface. Real-time updates are achieved through simple client-side polling, while the skin system ensures consistent theming and widget rendering. Extensibility is straightforward: extend the view model, add new APIs, introduce new widgets via the skin interface, and manage user preferences through configuration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions
- GET /api/dashboard/stats
  - Response: { beingCount, activeBeings, uptime, memoryMB }
  - Typical interval: 5 seconds
- GET /api/dashboard/metrics
  - Response: { timestamps[], messageCounts[] }
  - Typical interval: 10 seconds

**Section sources**
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

### Widget Primitives Provided by Skins
- Buttons, inputs, selects, checkboxes, badges, tags, cards, avatars, bubbles, switches, progress indicators, tabs, list items, dividers, code blocks, stat cards, breadcrumbs, tables, pagination, dropdowns, status indicators, quotes, inspiration cards.

**Section sources**
- [ISkin.cs:57-81](file://src/SiliconLife.Default/Web/ISkin.cs#L57-L81)
- [AdminSkin.cs:106-325](file://src/SiliconLife.Default/Web/Skins/AdminSkin.cs#L106-L325)
- [ChatSkin.cs:115-339](file://src/SiliconLife.Default/Web/Skins/ChatSkin.cs#L115-L339)
- [CreativeSkin.cs:106-335](file://src/SiliconLife.Default/Web/Skins/CreativeSkin.cs#L106-L335)
- [DevSkin.cs:106-328](file://src/SiliconLife.Default/Web/Skins/DevSkin.cs#L106-L328)
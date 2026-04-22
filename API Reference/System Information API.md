# System Information API

<cite>
**Referenced Files in This Document**
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [DashboardViewModel.cs](file://src/SiliconLife.Default/Web/Models/DashboardViewModel.cs)
- [Router.cs](file://src/SiliconLife.Default/Web/Router.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [api-reference.md](file://docs/en/api-reference.md)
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
This document provides comprehensive API documentation for the System Information endpoints, focusing on:
- GET /api/dashboard: Retrieves system overview data including being counts, performance metrics, and AI usage statistics with real-time updates
- GET /api/status: Health checks and system status information including version details, runtime environment, uptime, and health indicators

The documentation covers endpoint specifications, response schemas, integration examples for monitoring dashboards and custom implementations, performance metrics collection, resource utilization tracking, alert thresholds, and integration with external monitoring systems.

## Project Structure
The System Information APIs are implemented within the web layer and leverage core runtime components for performance monitoring and audit data.

```mermaid
graph TB
subgraph "Web Layer"
Router["Router<br/>Route Registration"]
DashboardController["DashboardController<br/>/api/dashboard endpoints"]
DashboardView["DashboardView<br/>Real-time UI Updates"]
DashboardViewModel["DashboardViewModel<br/>Dashboard Data Model"]
end
subgraph "Core Runtime"
PerformanceMonitor["PerformanceMonitor<br/>Performance Metrics"]
MainLoop["MainLoop<br/>System Loop"]
end
subgraph "Audit & Storage"
TokenUsageAuditManager["TokenUsageAuditManager<br/>Token Usage Records"]
TokenUsageRecord["TokenUsageRecord<br/>Audit Data Model"]
end
subgraph "External Systems"
SystemTool["SystemTool<br/>System Info & Resource Usage"]
ExternalMonitoring["External Monitoring Systems"]
end
Router --> DashboardController
DashboardController --> DashboardView
DashboardController --> DashboardViewModel
DashboardController --> PerformanceMonitor
DashboardController --> TokenUsageAuditManager
DashboardController --> SystemTool
PerformanceMonitor --> MainLoop
TokenUsageAuditManager --> TokenUsageRecord
DashboardView --> ExternalMonitoring
```

**Diagram sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [DashboardController.cs:18-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L47)
- [DashboardView.cs:16-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L57)
- [PerformanceMonitor.cs:86-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L139)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [SystemTool.cs:23-92](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L92)

**Section sources**
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [DashboardController.cs:18-47](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L47)
- [DashboardView.cs:16-57](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L16-L57)

## Core Components
This section documents the primary components involved in the System Information API implementation.

- **DashboardController**: Handles routing for dashboard endpoints and returns JSON responses for stats and metrics
- **Router**: Registers routes for /api/dashboard endpoints and manages request dispatch
- **DashboardView**: Provides client-side JavaScript for real-time updates of stats and charts
- **PerformanceMonitor**: Collects and computes performance metrics for the system
- **TokenUsageAuditManager**: Manages token usage audit records for AI usage statistics
- **SystemTool**: Provides system information and resource usage queries

**Section sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [Router.cs:31-90](file://src/SiliconLife.Default/Web/Router.cs#L31-L90)
- [DashboardView.cs:71-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L115)
- [PerformanceMonitor.cs:86-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L139)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [SystemTool.cs:23-92](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L92)

## Architecture Overview
The System Information API follows a layered architecture:
- Web layer handles HTTP routing and response generation
- Core runtime provides performance monitoring and system metrics
- Audit subsystem maintains token usage statistics
- Client-side JavaScript enables real-time dashboard updates

```mermaid
sequenceDiagram
participant Client as "Client Application"
participant Router as "Router"
participant Controller as "DashboardController"
participant Stats as "GetStats()"
participant Metrics as "GetMetrics()"
participant Perf as "PerformanceMonitor"
participant Audit as "TokenUsageAuditManager"
Client->>Router : GET /api/dashboard/stats
Router->>Controller : Route request
Controller->>Stats : Execute stats calculation
Stats->>Perf : Query performance metrics
Perf-->>Stats : Performance data
Stats-->>Controller : JSON stats response
Controller-->>Client : 200 OK
Client->>Router : GET /api/dashboard/metrics
Router->>Controller : Route request
Controller->>Metrics : Execute metrics calculation
Metrics->>Audit : Query token usage trends
Audit-->>Metrics : Token usage data
Metrics-->>Controller : JSON metrics response
Controller-->>Client : 200 OK
```

**Diagram sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [DashboardController.cs:32-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L32-L91)
- [PerformanceMonitor.cs:86-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L139)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

## Detailed Component Analysis

### GET /api/dashboard/stats
Returns system statistics including being counts, uptime, and memory usage.

**Endpoint**: `GET /api/dashboard/stats`

**Response Schema**:
- beingCount: integer - Total number of silicon beings
- activeBeings: integer - Number of non-idle beings
- uptime: string - Process uptime in hh:mm:ss format
- memoryMB: number - Current working set in MB

**Implementation Details**:
- Uses Process.GetCurrentProcess() for memory and uptime
- Counts beings via SiliconBeingManager
- Returns JSON directly from controller

**Section sources**
- [DashboardController.cs:58-71](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L71)

### GET /api/dashboard/metrics
Provides message frequency metrics for the last 20 minutes.

**Endpoint**: `GET /api/dashboard/metrics`

**Response Schema**:
- timestamps: array[string] - 20 timestamps in HH:mm format
- messageCounts: array[int] - Message count per minute

**Implementation Details**:
- Queries ChatSystem.GetMessageMetrics(20)
- Generates 20-minute sliding window
- Returns empty counts for missing intervals

**Section sources**
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)

### GET /api/dashboard (Dashboard Integration)
The dashboard endpoint integrates with the frontend for real-time updates.

**Client-Side Implementation**:
- Updates stats every 5 seconds
- Updates chart every 10 seconds
- Renders SVG bar chart for message metrics

**Integration Example**:
```javascript
// Stats update function
function updateStats() {
    fetch('/api/dashboard/stats')
        .then(r => r.json())
        .then(data => {
            document.getElementById('being-count').textContent = data.beingCount;
            document.getElementById('active-beings').textContent = data.activeBeings;
            document.getElementById('uptime').textContent = data.uptime;
            document.getElementById('memory').textContent = data.memoryMB + ' MB';
        });
}

// Chart update function  
function updateChart() {
    fetch('/api/dashboard/metrics')
        .then(r => r.json())
        .then(data => {
            // Clear and redraw chart
            const svg = document.getElementById('message-chart');
            svg.innerHTML = '';
            // Draw bars based on data.messageCounts
        });
}

// Setup periodic updates
setInterval(updateStats, 5000);
setInterval(updateChart, 10000);
```

**Section sources**
- [DashboardView.cs:71-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L71-L115)

### GET /api/status (Health Check)
Returns system health and runtime information.

**Endpoint**: `GET /api/status`

**Response Schema**:
- version: string - Application version
- runtime: string - Runtime environment
- uptime: number - Uptime in seconds
- health: string - Health status indicator

**Implementation Notes**:
- Health check endpoint exists in documentation
- Actual implementation may require additional controller registration
- Can be extended to include CPU/memory usage and service availability

**Section sources**
- [api-reference.md:388-400](file://docs/en/api-reference.md#L388-L400)

## Dependency Analysis
The System Information API components have the following dependencies:

```mermaid
classDiagram
class DashboardController {
+Handle()
-Index()
-GetStats()
-GetMetrics()
-_beingManager
-_chatSystem
-_skinManager
}
class Router {
+RegisterControllers()
+HandleRequest()
-MatchRoute()
-_controllers
}
class PerformanceMonitor {
+GetRecord(name)
+GetAllRecords()
+Clear()
-_executionTimes
}
class TokenUsageAuditManager {
+Record(record)
+QueryRecords(query)
+QuerySummary(query)
+GetTotalTokensForBeing()
+GetTotalTokensForAIClientType()
}
class TokenUsageRecord {
+Guid Id
+DateTime Timestamp
+Guid BeingId
+string AIClientType
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+Guid SessionId
+bool Success
}
Router --> DashboardController : "routes to"
DashboardController --> PerformanceMonitor : "queries"
DashboardController --> TokenUsageAuditManager : "queries"
TokenUsageAuditManager --> TokenUsageRecord : "manages"
```

**Diagram sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [Router.cs:128-137](file://src/SiliconLife.Default/Web/Router.cs#L128-L137)
- [PerformanceMonitor.cs:86-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L139)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)

**Section sources**
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [Router.cs:128-137](file://src/SiliconLife.Default/Web/Router.cs#L128-L137)
- [PerformanceMonitor.cs:86-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L139)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Performance Considerations
The System Information API is designed for lightweight, frequent polling:

- Stats endpoint (`/api/dashboard/stats`) performs minimal computation using process metrics and in-memory counters
- Metrics endpoint (`/api/dashboard/metrics`) aggregates recent chat activity data
- Client-side updates use 5-second intervals for stats and 10-second intervals for charts
- PerformanceMonitor provides rolling statistics for system performance metrics

**Optimization Recommendations**:
- Cache frequently accessed data in memory for short intervals
- Implement rate limiting for high-frequency clients
- Consider Server-Sent Events (SSE) for push-based updates
- Add pagination for large audit queries

**Section sources**
- [DashboardView.cs:107-115](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L107-L115)
- [PerformanceMonitor.cs:61-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L61-L80)

## Troubleshooting Guide
Common issues and resolutions for the System Information API:

**Dashboard Not Loading**:
- Verify router registration for `/api/dashboard` endpoints
- Check browser console for JavaScript errors
- Ensure proper CORS configuration for cross-origin requests

**Empty Metrics Data**:
- Confirm ChatSystem has recorded messages in the last 20 minutes
- Verify TokenUsageAuditManager is properly initialized
- Check storage backend accessibility

**High Latency Issues**:
- Monitor system resource usage via SystemTool
- Review PerformanceMonitor logs for bottlenecks
- Consider reducing update frequency in client-side scripts

**Health Check Failures**:
- Verify /api/status endpoint registration
- Check runtime environment variables
- Review application logs for startup errors

**Section sources**
- [Router.cs:152-205](file://src/SiliconLife.Default/Web/Router.cs#L152-L205)
- [SystemTool.cs:236-247](file://src/SiliconLife.Default/Tools/SystemTool.cs#L236-L247)

## Conclusion
The System Information API provides essential monitoring capabilities through lightweight endpoints that deliver real-time system insights. The implementation leverages a clean separation of concerns with dedicated components for routing, data aggregation, and client-side updates. The modular design allows for easy extension to include additional health indicators, performance metrics, and integration with external monitoring systems.

Key strengths of the current implementation include:
- Minimal overhead for frequent polling
- Real-time client-side updates
- Comprehensive audit trail for AI usage
- Scalable performance monitoring
- Extensible architecture for future enhancements

Future enhancements could include Server-Sent Events for push notifications, expanded health indicators, and deeper integration with monitoring platforms.
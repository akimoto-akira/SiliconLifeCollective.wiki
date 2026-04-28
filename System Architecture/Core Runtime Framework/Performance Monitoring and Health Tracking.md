# Performance Monitoring and Health Tracking

<cite>
**Referenced Files in This Document**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ChatSystem.cs](file://src/SiliconLife.Core/Chat/ChatSystem.cs)
- [DashboardController.cs](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs)
- [DashboardView.cs](file://src/SiliconLife.Default/Web/Views/DashboardView.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
This document describes the Performance Monitoring and Health Tracking system that ensures optimal system performance and reliability. It focuses on the PerformanceMonitor class, which captures execution-time metrics for named operations, and how these metrics integrate with the runtime loop, logging, and dashboard visualization. It also covers monitoring capabilities such as CPU usage tracking, memory consumption analysis, execution time measurements, and throughput monitoring, along with alerting mechanisms, threshold configurations, automated response strategies, and practical tuning workflows.

## Project Structure
The performance monitoring system spans several layers:
- Runtime core: MainLoop and PerformanceMonitor orchestrate periodic ticks and track execution times.
- Application domain: ChatSystem exposes message throughput metrics for dashboard visualization.
- Web layer: DashboardController and DashboardView expose stats and metrics to the UI.
- Logging: LogManager and providers capture performance and diagnostic logs.
- System tools: SystemTool provides CPU and memory sampling utilities.

```mermaid
graph TB
subgraph "Runtime Core"
ML["MainLoop"]
PM["PerformanceMonitor"]
end
subgraph "Application Domain"
CS["ChatSystem"]
end
subgraph "Web Layer"
DC["DashboardController"]
DV["DashboardView"]
end
subgraph "Logging"
LM["LogManager"]
FSLP["FileSystemLoggerProvider"]
end
subgraph "System Tools"
ST["SystemTool"]
end
ML --> PM
CS --> DC
DC --> DV
PM --> LM
LM --> FSLP
ST --> DC
```

**Diagram sources**
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

**Section sources**
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:18-92](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L18-L92)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

## Core Components
- PerformanceMonitor: Thread-safe recorder for execution-time samples per operation, computing rolling statistics over a bounded window.
- MainLoop: Periodic scheduler that executes registered TickObject instances and tracks tick execution times via PerformanceMonitor.
- ChatSystem: Provides message throughput metrics for the dashboard.
- DashboardController/DashboardView: Expose system stats and metrics to the UI.
- LogManager and FileSystemLoggerProvider: Persist and retrieve logs for diagnostics.
- SystemTool: Samples CPU and memory usage for system health checks.

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

## Architecture Overview
The system integrates performance monitoring into the runtime loop and exposes metrics through the dashboard. The MainLoop periodically invokes registered tick objects and records tick durations. The dashboard aggregates system stats and message metrics for visualization.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant PM as "PerformanceMonitor"
participant TO as "TickObject"
participant CS as "ChatSystem"
participant DC as "DashboardController"
participant DV as "DashboardView"
ML->>PM : Record("MainLoop.tick", duration)
loop For each TickObject
ML->>TO : Tick(deltaTime)
TO-->>ML : OnTick completed
end
DC->>CS : GetMessageMetrics(minutes)
CS-->>DC : {timestamps, messageCounts}
DC-->>DV : Render stats and metrics
```

**Diagram sources**
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)

## Detailed Component Analysis

### PerformanceMonitor
- Purpose: Captures execution-time samples for named operations and maintains rolling statistics.
- Thread-safety: Uses a lock around all mutation and read paths.
- Rolling window: Maintains a bounded number of samples per operation and drops oldest on overflow.
- Statistics: Computes average, min, max, count, and last-executed timestamp per operation.
- Logging: Emits trace/debug logs for recording and overflow events.

```mermaid
classDiagram
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
class PerformanceMonitor {
-ILogger _logger
-Dictionary~string, TimeSpan[]~ _executionTimes
-object _lock
-const int MaxSamples
+Record(name, executionTime) void
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string, PerformanceRecord~
+Clear() void
}
PerformanceMonitor --> PerformanceRecord : "produces"
```

**Diagram sources**
- [PerformanceMonitor.cs:20-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L20-L139)

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### MainLoop and Tick Execution Monitoring
- Role: Drives the runtime loop, invoking registered TickObject instances and tracking execution times.
- Heartbeat: Updates a heartbeat timestamp to detect hangs; watchdog thread restarts the loop if needed.
- Timeout protection: Executes callbacks and tick objects on temporary threads with timeouts; logs warnings on timeouts.
- Circuit breaker: Skips tick objects during cooldown windows after repeated timeouts.
- Performance recording: Records tick execution durations via PerformanceMonitor.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure deltaTime"]
Measure --> UpdateHB["Update heartbeat"]
UpdateHB --> ExecuteTick["ExecuteTick(deltaTime)"]
ExecuteTick --> PreCB["Run pre-tick callbacks"]
PreCB --> TickBeing["SiliconBeingManager.Tick"]
TickBeing --> ForEachTO["For each TickObject"]
ForEachTO --> CBCheck{"Circuit breaker cooldown?"}
CBCheck --> |Yes| Skip["Skip tick object"]
CBCheck --> |No| ExecTO["ExecuteWithTimeout(TickObject.Tick)"]
ExecTO --> Timeout{"Timed out?"}
Timeout --> |Yes| IncCount["Increment consecutive timeout count"]
IncCount --> Trip{"Exceeded max timeout count?"}
Trip --> |Yes| Cooldown["Cooldown until reset time"]
Trip --> |No| Continue["Continue"]
Timeout --> |No| ResetCount["Reset consecutive timeout count"]
Cooldown --> PostCB["Run post-tick callbacks"]
Continue --> PostCB
ResetCount --> PostCB
PostCB --> LoopBack["Next tick"]
Skip --> LoopBack
```

**Diagram sources**
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [MainLoop.cs:195-248](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L248)

**Section sources**
- [MainLoop.cs:18-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L46)
- [MainLoop.cs:172-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L308)
- [SiliconBeingManager.cs:138-149](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L138-L149)

### ChatSystem Metrics for Throughput
- Functionality: Aggregates message counts per minute for the last N minutes.
- Output: Dictionary mapping HH:mm keys to counts for dashboard charts.

```mermaid
sequenceDiagram
participant DC as "DashboardController"
participant CS as "ChatSystem"
DC->>CS : GetMessageMetrics(minutes)
CS->>CS : Iterate sessions and messages
CS-->>DC : {timestamps, messageCounts}
```

**Diagram sources**
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)

**Section sources**
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)

### Dashboard Exposure and Visualization
- Stats endpoint: Returns system stats including uptime and memory usage.
- Metrics endpoint: Returns 20-minute message throughput series aligned with chart rendering.

```mermaid
sequenceDiagram
participant UI as "DashboardView"
participant DC as "DashboardController"
UI->>DC : GET /api/dashboard/stats
DC-->>UI : JSON {beingCount, activeBeings, uptime, memoryMB}
UI->>DC : GET /api/dashboard/metrics
DC-->>UI : JSON {timestamps, messageCounts}
```

**Diagram sources**
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)

**Section sources**
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)

### Logging Integration
- LogManager: Distributes log entries to registered providers and supports reading logs with filtering and pagination.
- FileSystemLoggerProvider: Reads and sorts log entries by timestamp, applies limits, and constructs entries.
- Usage: PerformanceMonitor emits trace/debug logs for recording and overflow events; logs are retrievable via the web UI.

```mermaid
sequenceDiagram
participant PM as "PerformanceMonitor"
participant LM as "LogManager"
participant FSLP as "FileSystemLoggerProvider"
participant LC as "LogController"
PM->>LM : Log trace/debug
LC->>LM : ReadLogs(startTime, endTime, filters)
LM->>FSLP : DistributeLog(entry)
FSLP-->>LC : Sorted and limited entries
```

**Diagram sources**
- [PerformanceMonitor.cs:78-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L78-L78)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [LogController.cs:72-117](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L72-L117)

**Section sources**
- [PerformanceMonitor.cs:48-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L80)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [LogController.cs:72-117](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L72-L117)

### System Resource Sampling (CPU and Memory)
- SystemTool: Provides cross-platform CPU and memory sampling by measuring processor time and available memory over a short interval.
- Integration: Can be used alongside dashboard monitoring to correlate resource usage with performance metrics.

**Section sources**
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

## Dependency Analysis
- MainLoop depends on PerformanceMonitor to record tick durations.
- DashboardController depends on ChatSystem for metrics and on the UI for rendering.
- Logging subsystem depends on LogManager and provider implementations for persistence and retrieval.
- SystemTool provides auxiliary metrics for system health checks.

```mermaid
graph LR
PM["PerformanceMonitor"] --> ML["MainLoop"]
CS["ChatSystem"] --> DC["DashboardController"]
DC --> DV["DashboardView"]
PM --> LM["LogManager"]
LM --> FSLP["FileSystemLoggerProvider"]
ST["SystemTool"] --> DC
```

**Diagram sources**
- [MainLoop.cs:35-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L46)
- [PerformanceMonitor.cs:48-51](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L51)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

**Section sources**
- [MainLoop.cs:35-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L46)
- [PerformanceMonitor.cs:48-51](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L51)
- [ChatSystem.cs:233-260](file://src/SiliconLife.Core/Chat/ChatSystem.cs#L233-L260)
- [DashboardController.cs:73-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L73-L91)
- [DashboardView.cs:78-114](file://src/SiliconLife.Default/Web/Views/DashboardView.cs#L78-L114)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)

## Performance Considerations
- Rolling window size: The bounded sample window balances memory usage and responsiveness. Adjusting the maximum samples impacts historical resolution and memory footprint.
- Timeout thresholds: Tune tick timeout and maximum timeout count to balance responsiveness and stability against slow operations.
- Watchdog behavior: Watchdog restarts the main loop if heartbeat is not updated, preventing indefinite hangs.
- Logging overhead: Excessive logging can impact performance; adjust log levels and providers as needed.
- Throughput aggregation: Dashboard metrics are aggregated per minute; ensure intervals align with visualization needs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Performance spikes: Inspect PerformanceMonitor logs for overflow warnings and review tick durations via the runtime loop.
- Hang detection: Watchdog logs indicate missed heartbeats; investigate long-running operations and timeouts.
- Logging issues: Verify log provider availability and file permissions; use the log controller to retrieve filtered entries.
- Resource saturation: Use SystemTool to confirm CPU and memory usage; correlate with dashboard stats.
- Dashboard anomalies: Confirm service initialization and network connectivity; refresh the page to trigger auto-refresh.

**Section sources**
- [PerformanceMonitor.cs:75-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L75-L78)
- [MainLoop.cs:195-223](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L195-L223)
- [LogManager.cs:290-336](file://src/SiliconLife.Core/Logging/LogManager.cs#L290-L336)
- [FileSystemLoggerProvider.cs:114-147](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L114-L147)
- [SystemTool.cs:270-326](file://src/SiliconLife.Common/Tools/SystemTool.cs#L270-L326)
- [DashboardController.cs:58-91](file://src/SiliconLife.Default/Web/Controllers/DashboardController.cs#L58-L91)

## Conclusion
The Performance Monitoring and Health Tracking system integrates tightly with the runtime loop to capture execution-time metrics, with robust timeout and circuit-breaker protections. Throughput metrics are surfaced via the dashboard, while logging provides diagnostics. Together, these components enable proactive maintenance, reliable operation, and informed tuning across diverse operational scenarios.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Configuration and Tuning Workflows
- Configure sampling and thresholds:
  - Adjust tick timeout and maximum timeout count to suit workload characteristics.
  - Set watchdog timeout to balance responsiveness and resilience.
- Monitor and interpret metrics:
  - Use dashboard stats for uptime and memory trends.
  - Use metrics charts for message throughput patterns.
- Optimize for scenarios:
  - High-throughput: Reduce tick timeout and increase sampling intervals for metrics.
  - Stability-first: Increase maximum timeout count and tighten watchdog thresholds.
- Debugging techniques:
  - Enable trace/debug logs temporarily to capture detailed performance recordings.
  - Correlate CPU/memory samples with dashboard metrics to identify bottlenecks.

[No sources needed since this section provides general guidance]
# Performance Monitoring

<cite>
**Referenced Files in This Document**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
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
This document explains the PerformanceMonitor system used by the core runtime to collect and report execution-time metrics for named operations. It covers how performance samples are recorded, how rolling statistics are computed, how monitoring integrates with the main loop and silicon beings, and how logging is leveraged for observability. It also provides guidance on adding custom counters, interpreting results, and minimizing overhead.

## Project Structure
The performance monitoring feature is implemented as a small, focused component integrated into the core runtime:
- PerformanceRecord: A lightweight snapshot of aggregated statistics for a named operation.
- PerformanceMonitor: Thread-safe collector that maintains a rolling window of recent samples per operation name and exposes aggregated records.
- MainLoop: Exposes a static PerformanceMonitor instance and orchestrates tick processing; it updates heartbeat and coordinates lifecycle.
- SiliconBeingManager: Records execution time for each being’s run cycle using the shared monitor.
- Logging subsystem (LogManager, ILogger, LogLevel): Provides structured logging with level filtering; PerformanceMonitor uses it for trace/debug events.

```mermaid
graph TB
PM["PerformanceMonitor<br/>records samples"] --> MR["MainLoop<br/>exposes monitor"]
SBM["SiliconBeingManager<br/>records being runs"] --> PM
PM --> LOG["LogManager / ILogger<br/>Trace/Debug logs"]
```

**Diagram sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [MainLoop.cs:35-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L47)
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)

**Section sources**
- [PerformanceMonitor.cs:16-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L16-L139)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [SiliconBeingManager.cs:370-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L370-L386)
- [LogManager.cs:21-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L408)

## Core Components
- PerformanceRecord
  - Represents a snapshot of statistics for a single operation name, including average/min/max times, count, and last-executed timestamp.
- PerformanceMonitor
  - Maintains a dictionary mapping operation names to lists of recent TimeSpan samples.
  - Uses a fixed-size rolling window (MaxSamples = 100) to bound memory usage.
  - Thread-safe via a lock around all mutations and reads.
  - Provides Record(name, elapsed), GetRecord(name), GetAllRecords(), and Clear().
  - Emits Trace-level logs for each sample and Debug-level logs when the rolling window overflows.
- MainLoop
  - Holds a static PerformanceMonitor instance and exposes it through a property for consumers.
  - Updates heartbeat and manages tick scheduling; not directly recording ticks here but providing access to the monitor.
- SiliconBeingManager
  - Wraps each being’s Execute call with a stopwatch and records the elapsed time under a unique key per being.
- Logging
  - LogManager centralizes providers and distributes log entries based on global minimum level and per-logger thresholds.
  - ILogger defines methods for Trace/Debug/Information/Warning/Error/Critical and IsEnabled checks.
  - LogLevel enumerates severity levels from Trace to Critical.

**Section sources**
- [PerformanceMonitor.cs:20-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L20-L139)
- [MainLoop.cs:35-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L47)
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)
- [LogManager.cs:21-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L408)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)

## Architecture Overview
The runtime uses a simple, low-overhead design:
- Producers (e.g., SiliconBeingManager) measure durations and call PerformanceMonitor.Record with an operation name and elapsed time.
- PerformanceMonitor stores up to MaxSamples per operation and computes aggregates on demand.
- Consumers (e.g., UI or diagnostics) read snapshots via GetRecord or GetAllRecords.
- Logging integration emits detailed traces for each sample and warnings on overflow, controlled by log levels.

```mermaid
sequenceDiagram
participant SBM as "SiliconBeingManager"
participant SW as "Stopwatch"
participant ML as "MainLoop.PerformanceMonitor"
participant PM as "PerformanceMonitor"
participant LOG as "LogManager/ILogger"
SBM->>SW : Start()
SBM->>SBM : runner.Execute(deltaTime)
SBM->>SW : Stop()
SBM->>ML : Record("SiliconBeing-{id}", elapsed)
ML->>PM : Record(name, elapsed)
PM->>LOG : Trace("Performance recorded...")
Note over PM : Rolling window capped at MaxSamples
```

**Diagram sources**
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)
- [MainLoop.cs:44-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L44-L47)
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)

## Detailed Component Analysis

### PerformanceMonitor Class
Responsibilities:
- Maintain per-operation lists of recent samples.
- Enforce a rolling window size to prevent unbounded growth.
- Compute aggregate statistics on demand.
- Emit diagnostic logs for traceability.

Key behaviors:
- Record(name, elapsed): Adds a sample; if exceeding MaxSamples, discards oldest and logs a debug message.
- GetRecord(name): Computes AverageExecutionTime, MinExecutionTime, MaxExecutionTime, ExecutionCount, and LastExecutedAt.
- GetAllRecords(): Returns a snapshot of all current records.
- Clear(): Resets all stored samples.

Concurrency:
- All public methods synchronize on a single lock object to ensure thread safety.

Complexity:
- Record: O(1) amortized append; O(1) removal when overflowing due to fixed-size list and head removal.
- GetRecord: O(k) where k ≤ MaxSamples for computing min/max/average.
- GetAllRecords: O(n·k) where n is number of tracked operations and k ≤ MaxSamples.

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
-Dictionary~string,TimeSpan[]~ _executionTimes
-object _lock
-const int MaxSamples = 100
+Record(name, executionTime) void
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string,PerformanceRecord~
+Clear() void
}
PerformanceMonitor --> PerformanceRecord : "creates"
```

**Diagram sources**
- [PerformanceMonitor.cs:20-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L20-L139)

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)

### Integration with MainLoop and SiliconBeingManager
- MainLoop exposes a static PerformanceMonitor instance so other components can record metrics without tight coupling.
- SiliconBeingManager measures each being’s execution time and records it under a unique key per being ID.

```mermaid
sequenceDiagram
participant ML as "MainLoop"
participant SBM as "SiliconBeingManager"
participant PM as "PerformanceMonitor"
ML->>ML : Start()
ML->>SBM : Tick(deltaTime)
SBM->>SBM : UpdateHeartbeat()
SBM->>SBM : runner.Execute(deltaTime)
SBM->>PM : Record($"SiliconBeing-{beingId}", elapsed)
```

**Diagram sources**
- [MainLoop.cs:35-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L47)
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)

**Section sources**
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [SiliconBeingManager.cs:370-386](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L370-L386)

### Logging Integration
- PerformanceMonitor uses LogManager.Instance.GetLogger<PerformanceMonitor>() to obtain a logger.
- It logs Trace-level messages for each recorded sample and Debug-level messages on overflow.
- Global minimum level and per-logger MinimumLevel determine whether these messages are emitted.

```mermaid
flowchart TD
Start(["Record called"]) --> AddSample["Add sample to list"]
AddSample --> Overflow{"Count > MaxSamples?"}
Overflow --> |Yes| Discard["Remove oldest sample"]
Discard --> LogOverflow["Log Debug overflow"]
Overflow --> |No| SkipDiscard["Skip discard"]
SkipDiscard --> LogTrace["Log Trace sample"]
LogOverflow --> End(["Done"])
LogTrace --> End
```

**Diagram sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)

**Section sources**
- [PerformanceMonitor.cs:48-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L80)
- [LogManager.cs:21-408](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L408)
- [ILogger.cs:19-178](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L178)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)

## Dependency Analysis
- PerformanceMonitor depends on:
  - Logging infrastructure (LogManager, ILogger, LogLevel).
- MainLoop depends on:
  - PerformanceMonitor (composition).
- SiliconBeingManager depends on:
  - MainLoop.PerformanceMonitor (accessor).
  - Stopwatch for timing.
- No circular dependencies are present among these components.

```mermaid
graph LR
PM["PerformanceMonitor"] --> LOG["LogManager/ILogger/LogLevel"]
ML["MainLoop"] --> PM
SBM["SiliconBeingManager"] --> ML
```

**Diagram sources**
- [PerformanceMonitor.cs:46-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L80)
- [MainLoop.cs:35-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L47)
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)

**Section sources**
- [PerformanceMonitor.cs:46-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L80)
- [MainLoop.cs:35-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L47)
- [SiliconBeingManager.cs:374-385](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L374-L385)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)

## Performance Considerations
- Rolling window size: MaxSamples is fixed at 100 to cap memory usage. Adjusting this value trades off accuracy versus memory footprint.
- Lock contention: All operations acquire a single lock; high-frequency sampling may contend. Prefer batching or coalescing samples where possible.
- Aggregation cost: GetRecord performs min/max/average over up to 100 items; calling frequently can add overhead. Cache results or throttle queries.
- Logging overhead: Trace-level logs are emitted per sample. In production, consider raising the global minimum level to reduce I/O pressure.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Missing samples: Ensure producers call Record with meaningful names and non-zero elapsed times. Verify that the operation path is executed during the monitored period.
- High CPU usage: Reduce sampling frequency or raise the global minimum log level to suppress Trace logs. Avoid frequent calls to GetAllRecords in hot paths.
- Stale data: Use Clear() between test runs or long-lived sessions to reset accumulated samples.
- Overflows: If you see overflow debug logs, increase MaxSamples or reduce the number of distinct operation names to keep windows representative.

**Section sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)
- [LogManager.cs:167-195](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L195)

## Conclusion
PerformanceMonitor provides a minimal, thread-safe mechanism for collecting execution-time metrics with bounded memory and straightforward APIs. Integrated with the core runtime and logging subsystem, it enables practical insights into resource usage and operational health while keeping overhead manageable. By following best practices—limiting sample volume, throttling aggregation, and tuning log levels—you can gain actionable performance data without impacting runtime behavior.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### How to Track Resource Usage and Execution Times
- Wrap critical sections with a timer and call PerformanceMonitor.Record with a descriptive name and elapsed duration.
- For periodic tasks, record per-tick durations to observe trends.
- Use GetAllRecords to export a snapshot for dashboards or reports.

**Section sources**
- [PerformanceMonitor.cs:60-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L127)

### Interpreting Monitoring Data
- AverageExecutionTime indicates typical latency; spikes suggest variability or external delays.
- MaxExecutionTime highlights worst-case scenarios; investigate outliers.
- MinExecutionTime reflects best-case conditions; large gaps between min and max indicate instability.
- ExecutionCount helps identify hotspots and validate coverage.
- LastExecutedAt shows freshness; absence implies no recent activity.

**Section sources**
- [PerformanceMonitor.cs:86-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L127)

### Adding Custom Performance Counters
- Choose stable, hierarchical names (e.g., "Module-Subtask").
- Record only essential metrics to avoid noise.
- Periodically clear or rotate names to prevent unbounded growth.

**Section sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

### Using Insights for Optimization
- Identify slow operations via high AverageExecutionTime and MaxExecutionTime.
- Investigate variance by comparing Min vs Max.
- Correlate with logs to understand context around spikes.

**Section sources**
- [PerformanceMonitor.cs:86-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L127)

### Logging Integration and Reporting Mechanisms
- Enable Trace/Debug levels to capture per-sample details and overflow events.
- Aggregate records externally (e.g., UI, telemetry) and persist summaries rather than raw samples.
- Use ReadLogs from LogManager to correlate performance anomalies with contextual logs.

**Section sources**
- [PerformanceMonitor.cs:75-79](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L75-L79)
- [LogManager.cs:265-307](file://src/SiliconLife.Core/Logging/LogManager.cs#L265-L307)

### Impact on Runtime Behavior and Best Practices
- Keep sampling lightweight; avoid heavy computations inside hot paths.
- Throttle reporting and aggregation calls.
- Tune log levels to balance visibility and overhead.
- Reset state periodically to maintain representative windows.

[No sources needed since this section provides general guidance]
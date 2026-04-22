# Performance Monitoring & Metrics

<cite>
**Referenced Files in This Document**
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [TestTickObject.cs](file://src/SiliconLife.Default/Runtime/TestTickObject.cs)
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
This document explains the performance monitoring and metrics collection capabilities of the system, focusing on the PerformanceMonitor implementation, timing measurements, resource utilization tracking, and performance benchmarking. It covers how execution times are captured, aggregated, and exposed for analysis, along with practical instrumentation patterns, benchmarking workflows, and integration points for external monitoring systems.

## Project Structure
Performance monitoring is centered around a lightweight, thread-safe component that captures execution durations and computes rolling statistics. The runtime integrates this monitor into the main loop and silicon being execution pipeline to continuously track operational latency.

```mermaid
graph TB
PM["PerformanceMonitor<br/>Records execution times"] --> ML["MainLoop<br/>Central scheduler"]
ML --> SBM["SiliconBeingManager<br/>Executes beings"]
SBM --> PM
CH["CoreHost<br/>Application lifecycle"] --> ML
LOG["LogManager<br/>Logging infrastructure"] --> PM
```

**Diagram sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

**Section sources**
- [PerformanceMonitor.cs:46-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L139)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

## Core Components
- PerformanceMonitor: Thread-safe recorder and aggregator for execution times with a fixed-size rolling window.
- PerformanceRecord: Snapshot of statistics for a named operation, including average, min, max, count, and last execution timestamp.
- MainLoop: Central scheduler that exposes a shared PerformanceMonitor instance and orchestrates periodic ticks.
- SiliconBeingManager: Executes silicon beings and records their tick durations via the shared PerformanceMonitor.
- CoreHost: Application lifecycle host that starts MainLoop and wires up services.
- LogManager: Provides logging infrastructure used by PerformanceMonitor for diagnostics.

Key characteristics:
- Rolling window: Maintains up to a fixed number of recent samples per operation.
- Thread safety: Uses a lock to protect concurrent updates and reads.
- Statistics: Computes average, min, max, and count per operation.
- Exposure: Provides per-operation and global snapshots.

**Section sources**
- [PerformanceMonitor.cs:20-139](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L20-L139)
- [MainLoop.cs:35-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L46)
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [CoreHost.cs:57-120](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L120)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

## Architecture Overview
The runtime integrates performance monitoring at two primary points:
- MainLoop: Exposes a shared PerformanceMonitor instance.
- SiliconBeingManager: Times each being’s Tick execution and records it under a stable operation name.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Loop as "MainLoop"
participant SBM as "SiliconBeingManager"
participant PM as "PerformanceMonitor"
Host->>Loop : Start()
Loop->>SBM : Tick(deltaTime)
SBM->>SBM : Execute being on temp thread
SBM->>PM : Record("SiliconBeing-{Id}", elapsed)
PM-->>SBM : Stats available via GetRecord()
```

**Diagram sources**
- [CoreHost.cs:108-110](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L110)
- [MainLoop.cs:268](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L268)
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

## Detailed Component Analysis

### PerformanceMonitor
- Purpose: Capture and aggregate execution times for named operations with a rolling window.
- Thread-safety: Uses a lock to guard dictionary and lists.
- Rolling window: Discards the oldest sample when exceeding the maximum sample size.
- Aggregation: Computes average, min, max, and count per operation.
- Exposure: Provides per-operation record and a dictionary of all records.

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

### MainLoop Integration
- Shared PerformanceMonitor: MainLoop holds a static instance and exposes it for global use.
- Heartbeat: Periodically updates heartbeat timestamps to prevent watchdog timeouts during long operations.
- Tick orchestration: Executes pre/post callbacks and silicon beings, providing deltaTime to each.

```mermaid
flowchart TD
Start(["MainLoop.Run"]) --> Measure["Measure tick duration"]
Measure --> Execute["ExecuteTick(deltaTime)"]
Execute --> PreCB["Run pre-tick callbacks"]
PreCB --> Being["SiliconBeingManager.Tick"]
Being --> PostCB["Run post-tick callbacks"]
PostCB --> Next["Next iteration"]
```

**Diagram sources**
- [MainLoop.cs:172-189](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L189)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)

**Section sources**
- [MainLoop.cs:35-46](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35-L46)
- [MainLoop.cs:172-189](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L172-L189)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)

### SiliconBeingManager Instrumentation
- Timing: Uses a Stopwatch to measure each being’s Tick execution.
- Recording: Records the elapsed time under a stable operation name derived from the being’s identity.
- Heartbeat: Updates the MainLoop heartbeat to avoid watchdog interference.

```mermaid
sequenceDiagram
participant SBM as "SiliconBeingManager"
participant SW as "Stopwatch"
participant PM as "PerformanceMonitor"
SBM->>SW : Start()
SBM->>SBM : Execute being Tick
SBM->>SW : Stop()
SBM->>PM : Record("SiliconBeing-{Id}", elapsed)
```

**Diagram sources**
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)

**Section sources**
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)

### Practical Instrumentation Examples
- Instrument a custom TickObject:
  - Wrap the Tick body with a Stopwatch, compute elapsed time, and call PerformanceMonitor.Record with a descriptive operation name.
  - Reference: [TestTickObject.cs:37-41](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L37-L41)
- Instrument a service or handler:
  - Start a Stopwatch before the operation, stop it after completion, and record the elapsed time.
- Aggregate and expose metrics:
  - Use PerformanceMonitor.GetAllRecords() to iterate over all tracked operations and export to external systems.

**Section sources**
- [TestTickObject.cs:37-41](file://src/SiliconLife.Default/Runtime/TestTickObject.cs#L37-L41)
- [PerformanceMonitor.cs:110-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L110-L127)

### Metrics Collection Intervals and Statistical Aggregation
- Collection intervals:
  - MainLoop tick interval determines how often periodic tasks are measured.
  - Being tick interval controls how often silicon beings are executed and measured.
- Statistical aggregation:
  - Rolling window: Fixed-size list per operation; oldest sample dropped when exceeding capacity.
  - Aggregates: Average, min, max, and count computed from recent samples.
- Exposure:
  - Per-operation: GetRecord(name) returns a PerformanceRecord snapshot.
  - Global: GetAllRecords() returns a dictionary of all current records.

**Section sources**
- [PerformanceMonitor.cs:51](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L51)
- [PerformanceMonitor.cs:86-105](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L86-L105)
- [PerformanceMonitor.cs:110-127](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L110-L127)

### Performance Trend Analysis
- Trending capability:
  - The rolling window preserves recent execution history for trend analysis.
  - Use LastExecutedAt to correlate metrics with external time-series systems.
- Interpretation:
  - Rising average or max indicates degradation or load increase.
  - Increased count suggests higher throughput or more frequent invocations.
  - Stable min suggests consistent baseline performance.

**Section sources**
- [PerformanceMonitor.cs:95-103](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L95-L103)

### Benchmarking and Bottleneck Identification
- Benchmarking:
  - Use Stopwatch around candidate code sections to capture precise execution times.
  - Record multiple samples under the same operation name to build a distribution.
- Bottleneck identification:
  - Compare averages and maxima across operations.
  - Investigate spikes in max or sustained increases in average.
  - Correlate with workload changes or external events.

**Section sources**
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

### Integration with External Monitoring Systems
- Export metrics:
  - Iterate over GetAllRecords() and forward to your telemetry backend (e.g., Prometheus, OpenTelemetry, or custom collectors).
- Structured data:
  - Use Name, AverageExecutionTime, MaxExecutionTime, MinExecutionTime, ExecutionCount, and LastExecutedAt for ingestion.
- Logging:
  - PerformanceMonitor logs debug traces and warnings for overflow and recording events; configure logging levels accordingly.

**Section sources**
- [PerformanceMonitor.cs:75-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L75-L78)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

## Dependency Analysis
```mermaid
graph TB
PM["PerformanceMonitor.cs"]
ML["MainLoop.cs"]
SBM["SiliconBeingManager.cs"]
CH["CoreHost.cs"]
LOG["LogManager.cs"]
ML --> PM
SBM --> PM
CH --> ML
PM --> LOG
```

**Diagram sources**
- [PerformanceMonitor.cs:48](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48)
- [MainLoop.cs:35](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35)
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [CoreHost.cs:108-110](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L110)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

**Section sources**
- [PerformanceMonitor.cs:48](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48)
- [MainLoop.cs:35](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L35)
- [SiliconBeingManager.cs:294-298](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L294-L298)
- [CoreHost.cs:108-110](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L108-L110)
- [LogManager.cs:30-83](file://src/SiliconLife.Core/Logging/LogManager.cs#L30-L83)

## Performance Considerations
- Overhead: Stopwatch creation and dictionary operations are lightweight; rolling window size is bounded.
- Concurrency: Lock protects all mutations; keep critical sections minimal to reduce contention.
- Sample size: Adjust MaxSamples to balance memory usage and historical fidelity.
- Logging verbosity: Debug and Trace logs can be enabled for diagnostics; tune log levels in production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No metrics appear:
  - Verify that code paths call PerformanceMonitor.Record with the intended operation name.
  - Confirm that MainLoop is running and exposing PerformanceMonitor.
- Unexpectedly low counts:
  - Check if operations are being skipped due to circuit breakers or timeouts.
  - Review SiliconBeingManager’s timeout handling and circuit breaker logic.
- Overflow warnings:
  - Samples exceed the rolling window; consider increasing MaxSamples or reducing measurement frequency.
- High variance:
  - Investigate external factors (I/O, GC, contention) and focus on minimizing variability in hot paths.

**Section sources**
- [PerformanceMonitor.cs:75-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L75-L78)
- [SiliconBeingManager.cs:138-149](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L138-L149)

## Conclusion
The PerformanceMonitor provides a concise, efficient mechanism for capturing and aggregating execution times across the system. By integrating it into the main loop and silicon being execution pipeline, the system enables continuous performance visibility with minimal overhead. Combined with structured logging and external telemetry, it supports robust performance benchmarking, trend analysis, and bottleneck identification.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Best Practices
- Use descriptive operation names to group related workloads.
- Record metrics at natural boundaries (per-task, per-beings, per-service).
- Keep measurement windows aligned with operational cadence (ticks, scheduled jobs).
- Export metrics periodically to external systems for persistent trend analysis.
- Monitor log levels to avoid excessive tracing in production.

[No sources needed since this section provides general guidance]
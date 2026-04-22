# Logging & Monitoring

<cite>
**Referenced Files in This Document**
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [ConfigDataBase.cs](file://src/SiliconLife.Core/Config/ConfigDataBase.cs)
- [DefaultConfigData.cs](file://src/SiliconLife.Default/Config/DefaultConfigData.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [LogView.cs](file://src/SiliconLife.Default/Web/Views/LogView.cs)
- [LogViewModel.cs](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs)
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
This document explains the logging and monitoring systems in the project. It covers the LogManager architecture, the ILogger interface, ILoggerProvider implementations, LogEntry structures, LogLevel categorization, and the logging pipeline configuration. It also documents the ConsoleLoggerProvider and FileSystemLoggerProvider implementations, the underlying time-indexed storage used for file logging, and how the web UI integrates with the logging subsystem. Practical guidance is included for implementing custom loggers, configuring logging levels, integrating with monitoring systems, analyzing log data, performance monitoring, audit logging, compliance considerations, and troubleshooting techniques.

## Project Structure
The logging system spans two primary areas:
- Core logging abstractions and runtime: SiliconLife.Core/Logging
- Default providers and web integration: SiliconLife.Default/Logging, SiliconLife.Default/Storage, SiliconLife.Default/Web

```mermaid
graph TB
subgraph "Core Logging"
LM["LogManager"]
IL["ILogger"]
IP["ILoggerProvider"]
LE["LogEntry"]
LL["LogLevel"]
CFG["ConfigDataBase"]
end
subgraph "Default Providers"
CL["ConsoleLoggerProvider"]
FL["FileSystemLoggerProvider"]
FTS["FileSystemTimeStorage"]
end
subgraph "Web Integration"
LCtrl["LogController"]
LView["LogView"]
LVM["LogViewModel"]
end
subgraph "Monitoring"
AUD["AuditLogger"]
PM["PerformanceMonitor"]
end
LM --> IL
LM --> IP
LM --> LE
LM --> LL
LM --> CFG
CL --> IP
FL --> IP
FL --> FTS
LCtrl --> FTS
LView --> LCtrl
LVM --> LCtrl
AUD --> LM
PM --> LM
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ILogger.cs:19-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L161)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
- [LogEntry.cs:19-75](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L75)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [ConsoleLoggerProvider.cs:22-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L171)
- [FileSystemLoggerProvider.cs:19-84](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L84)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [LogController.cs:19-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L216)
- [LogView.cs:16-346](file://src/SiliconLife.Default/Web/Views/LogView.cs#L16-L346)
- [LogViewModel.cs:16-35](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L35)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [LogManager.cs:14-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L14-L344)
- [ConsoleLoggerProvider.cs:18-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L18-L171)
- [FileSystemLoggerProvider.cs:19-84](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L84)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)
- [LogController.cs:19-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L216)
- [LogView.cs:16-346](file://src/SiliconLife.Default/Web/Views/LogView.cs#L16-L346)
- [LogViewModel.cs:16-35](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L35)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

## Core Components
- LogManager: Central hub managing providers, caching loggers per category, distributing log entries, and enforcing global minimum level. It exposes methods to add/remove providers, get loggers, flush, and clear.
- ILogger: Logger interface with categories, minimum level, and convenience methods for each LogLevel, plus formatting support and IsEnabled checks.
- ILoggerProvider: Provider interface defining Name, MinimumLevel, WriteLog, IsEnabled, Flush, and Dispose.
- LogEntry: Immutable structure containing timestamp, level, category, message, and optional exception.
- LogLevel: Ordered enumeration from Trace to Critical, plus None for disabling.

These components form a flexible, extensible logging pipeline that supports multiple destinations concurrently.

**Section sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)
- [ILogger.cs:19-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L161)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
- [LogEntry.cs:19-75](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L75)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)

## Architecture Overview
The logging pipeline operates as follows:
- Applications obtain a logger from LogManager by category/type.
- Logger.Log constructs a LogEntry and delegates to LogManager.
- LogManager enforces global minimum level and per-provider minimum levels, then dispatches to each provider inside a protected loop.
- Providers write to their destinations (console, file system).
- The web LogController reads from the file system storage to present logs.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant LM as "LogManager"
participant L as "Logger (LoggerImpl)"
participant P as "Providers"
participant FS as "FileSystemTimeStorage"
App->>LM : GetLogger(category)
LM-->>App : ILogger
App->>L : Log(level, message[, exception])
L->>LM : DistributeLog(entry)
LM->>P : WriteLog(entry) for each provider
P-->>LM : success/failure (isolated)
Note over P : ConsoleLoggerProvider writes to console<br/>FileSystemLoggerProvider writes to FS
FS-->>LM : persisted records
```

**Diagram sources**
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [FileSystemLoggerProvider.cs:46-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L46-L61)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

## Detailed Component Analysis

### LogManager and LoggerImpl
- Singleton access via Instance; thread-safe provider and logger caches guarded by a lock.
- GlobalMinimumLevel is configurable via Config.Instance.Data.MinimumLogLevel; entries below this level are dropped early.
- LoggerImpl encapsulates per-category minimum level and defers actual distribution to LogManager.DistributeLog.
- LoggerImpl supports Trace, Debug, Info, Warn, Error, Critical, and formatted variants.

```mermaid
classDiagram
class LogManager {
+Instance
+GlobalMinimumLevel
+ProviderCount
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category)
+GetLogger<T>()
+GetLogger(type)
+Flush()
+Clear()
-DistributeLog(entry)
}
class LoggerImpl {
-string _category
-LogManager _manager
-LogLevel _minimumLevel
+Category
+MinimumLevel
+Log(level, message)
+Log(level, message, exception)
+Log(level, format, args)
+Trace/Debug/Info/Warn/Error/Critical(...)
+IsEnabled(level) bool
}
LogManager --> LoggerImpl : "creates"
```

**Diagram sources**
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [LogManager.cs:109-152](file://src/SiliconLife.Core/Logging/LogManager.cs#L109-L152)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [LogManager.cs:248-342](file://src/SiliconLife.Core/Logging/LogManager.cs#L248-L342)

### ILogger and ILoggerProvider
- ILogger defines the contract for logging across categories with level-awareness and formatting.
- ILoggerProvider defines the contract for writing logs to a destination, including IsEnabled and Flush semantics.

```mermaid
classDiagram
class ILogger {
+string Category
+LogLevel MinimumLevel
+Log(level, message)
+Log(level, message, exception)
+Log(level, format, args)
+Trace/Debug/Info/Warn/Error/Critical(...)
+IsEnabled(level) bool
}
class ILoggerProvider {
+string Name
+LogLevel MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
```

**Diagram sources**
- [ILogger.cs:19-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L161)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)

**Section sources**
- [ILogger.cs:19-161](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L161)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)

### LogEntry and LogLevel
- LogEntry captures a single event with timestamp, level, category, message, and optional exception.
- LogLevel enumerates severity levels from Trace to Critical and None.

```mermaid
classDiagram
class LogEntry {
+DateTime Timestamp
+LogLevel Level
+string Category
+string Message
+Exception Exception
+ToString() string
}
class LogLevel {
<<enumeration>>
Trace
Debug
Information
Warning
Error
Critical
None
}
```

**Diagram sources**
- [LogEntry.cs:19-75](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L75)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)

**Section sources**
- [LogEntry.cs:19-75](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L75)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)

### ConsoleLoggerProvider
- Implements ILoggerProvider to write colored console output based on LogLevel.
- Supports toggling colors and honors provider-level MinimumLevel.
- WriteLog formats entries and prints exceptions distinctly.

```mermaid
flowchart TD
Start(["WriteLog(entry)"]) --> CheckNull{"entry is null?"}
CheckNull --> |Yes| End(["return"])
CheckNull --> |No| Lock["Acquire lock"]
Lock --> ColorCheck{"UseColors?"}
ColorCheck --> |Yes| SetColor["Set foreground color by level"]
ColorCheck --> |No| Format["Format entry"]
SetColor --> Format
Format --> Print["Console.WriteLine(formatted)"]
Print --> HasEx{"Has exception?"}
HasEx --> |Yes| RedColor["Set red color"] --> PrintEx["Print exception"] --> Unlock["Release color"]
HasEx --> |No| Unlock
Unlock --> End
```

**Diagram sources**
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)

**Section sources**
- [ConsoleLoggerProvider.cs:22-171](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L171)

### FileSystemLoggerProvider and FileSystemTimeStorage
- FileSystemLoggerProvider implements ILoggerProvider to persist logs to the file system using time-indexed keys.
- Uses FileSystemTimeStorage to write single-line JSON records under Log/default/<year>/<month>/<day>/<hour>/<minute>/<second>.json.
- Applies provider-level MinimumLevel and excludes None.
- The web LogController reads these files to render logs.

```mermaid
sequenceDiagram
participant LP as "FileSystemLoggerProvider"
participant ST as "FileSystemTimeStorage"
participant FS as "File System"
LP->>LP : WriteLog(entry)
LP->>ST : Write(defaultKey, entry.Timestamp, dto)
ST->>FS : Create directories and write single-line JSON
FS-->>ST : OK
ST-->>LP : OK
```

**Diagram sources**
- [FileSystemLoggerProvider.cs:46-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L46-L61)
- [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

**Section sources**
- [FileSystemLoggerProvider.cs:19-84](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L84)
- [FileSystemTimeStorage.cs:26-665](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L665)

### Web Log Viewer Integration
- LogController serves a browser UI and an API endpoint to list logs.
- It traverses the Log/default key directory tree, parses timestamps from directory structure, deserializes JSON lines, applies filters (level, date range), and paginates results.
- LogView renders logs with level-based styles and allows expanding exception details.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant Ctrl as "LogController"
participant FS as "File System"
participant View as "LogView"
Browser->>Ctrl : GET /api/logs/list?page=...&level=...&startDate=...&endDate=...
Ctrl->>FS : Enumerate Log/default/**/*.json
FS-->>Ctrl : Files with timestamps
Ctrl->>Ctrl : Deserialize DTO, filter, sort, paginate
Ctrl-->>Browser : JSON { logs, page, pageSize, total, totalPages }
Browser->>View : GET /logs
View-->>Browser : HTML with JS to fetch and render logs
```

**Diagram sources**
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [LogView.cs:16-346](file://src/SiliconLife.Default/Web/Views/LogView.cs#L16-L346)
- [LogViewModel.cs:16-35](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L35)

**Section sources**
- [LogController.cs:19-216](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L216)
- [LogView.cs:16-346](file://src/SiliconLife.Default/Web/Views/LogView.cs#L16-L346)
- [LogViewModel.cs:16-35](file://src/SiliconLife.Default/Web/Models/LogViewModel.cs#L16-L35)

### Audit Logging
- AuditLogger persists permission decisions to time-indexed storage and logs a summary to the console.
- Provides Query(range) to retrieve audit entries for reporting and compliance reviews.

```mermaid
flowchart TD
AStart(["Log(callerId, permissionType, resource, result, reason)"]) --> MakeEntry["Create AuditEntry"]
MakeEntry --> Persist{"Has ITimeStorage?"}
Persist --> |Yes| Write["Write(AuditKey, timestamp, AuditEntryData)"]
Write --> DebugLog["Debug log 'Audit logged...'"]
Persist --> |No| ConsoleOut["Console.WriteLine summary"]
DebugLog --> End(["return"])
ConsoleOut --> End
```

**Diagram sources**
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)

**Section sources**
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)

### Performance Monitoring
- PerformanceMonitor records execution times for named operations and maintains rolling statistics.
- Uses LogManager to emit debug/trace logs for sampling and overflow behavior.

```mermaid
classDiagram
class PerformanceMonitor {
-Dictionary~string, TimeSpan[]~ _executionTimes
+Record(name, executionTime)
+GetRecord(name) PerformanceRecord?
+GetAllRecords() Dictionary~string, PerformanceRecord~
+Clear()
}
class PerformanceRecord {
+string Name
+TimeSpan AverageExecutionTime
+TimeSpan MaxExecutionTime
+TimeSpan MinExecutionTime
+int ExecutionCount
+DateTime LastExecutedAt
}
PerformanceMonitor --> PerformanceRecord : "produces"
```

**Diagram sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

## Dependency Analysis
- LogManager depends on ConfigDataBase for GlobalMinimumLevel and holds a collection of ILoggerProvider instances.
- ConsoleLoggerProvider and FileSystemLoggerProvider depend on LogEntry formatting and LogLevel enumeration.
- FileSystemLoggerProvider depends on FileSystemTimeStorage for durable, time-indexed persistence.
- LogController depends on FileSystemTimeStorage to enumerate and read log files.
- AuditLogger depends on ITimeStorage for persistence and LogManager for diagnostic logging.
- PerformanceMonitor depends on LogManager for structured logging of performance samples.

```mermaid
graph LR
LM["LogManager"] --> CFG["ConfigDataBase"]
LM --> IP["ILoggerProvider"]
IP --> LE["LogEntry"]
IP --> LL["LogLevel"]
FL["FileSystemLoggerProvider"] --> FTS["FileSystemTimeStorage"]
LCtrl["LogController"] --> FTS
AUD["AuditLogger"] --> FTS
PM["PerformanceMonitor"] --> LM
```

**Diagram sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
- [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)
- [LogController.cs:69-75](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L69-L75)
- [AuditLogger.cs:65-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L65-L83)
- [PerformanceMonitor.cs:48-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L78)

**Section sources**
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
- [FileSystemTimeStorage.cs:26-43](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L43)
- [LogController.cs:69-75](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L69-L75)
- [AuditLogger.cs:65-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L65-L83)
- [PerformanceMonitor.cs:48-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L78)

## Performance Considerations
- Provider isolation: LogManager catches exceptions per provider to avoid cascading failures.
- Early filtering: LogManager compares entry level against GlobalMinimumLevel before iterating providers.
- Provider-level filtering: Each provider checks IsEnabled(level) independently.
- Console output: ConsoleLoggerProvider performs minimal work and avoids buffering.
- File I/O: FileSystemLoggerProvider writes single-line JSON to small files under a deep directory hierarchy; this reduces contention and enables efficient enumeration.
- Rolling window: PerformanceMonitor keeps a fixed number of samples to bound memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Logs not appearing:
  - Verify GlobalMinimumLevel in configuration and per-logger/provider MinimumLevels.
  - Confirm providers are added and not disposed prematurely.
- Console output missing:
  - Check UseColors and provider-level MinimumLevel.
- File logs not visible:
  - Ensure FileSystemLoggerProvider is added and DataDirectory is writable.
  - Confirm the Log/default key directory exists and contains files under time segments.
- Web log viewer empty:
  - Validate date range filters and pagination parameters.
  - Check for malformed JSON lines; the controller skips unreadable entries.
- Audit logs missing:
  - Ensure ITimeStorage is configured and accessible.
  - Review debug/warn logs emitted by AuditLogger for persistence errors.
- Performance spikes:
  - Reduce log verbosity (raise minimum levels).
  - Limit high-frequency Trace/Debug logs.
  - Monitor rolling sample counts in PerformanceMonitor.

**Section sources**
- [LogManager.cs:167-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L167-L186)
- [ConsoleLoggerProvider.cs:113-124](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L113-L124)
- [FileSystemLoggerProvider.cs:63-66](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L63-L66)
- [LogController.cs:90-128](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L90-L128)
- [AuditLogger.cs:113-117](file://src/SiliconLife.Core/Security/AuditLogger.cs#L113-L117)
- [PerformanceMonitor.cs:75-78](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L75-L78)

## Conclusion
The logging and monitoring subsystem provides a robust, extensible foundation:
- A central LogManager orchestrates providers and enforces global and per-provider thresholds.
- Two built-in providers cover interactive development (Console) and persistent archival (File).
- The web UI offers real-time log inspection with filtering and pagination.
- AuditLogger and PerformanceMonitor integrate logging with compliance and observability needs.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Implement a custom ILoggerProvider:
  - Implement ILoggerProvider and register it via LogManager.Instance.AddProvider(provider).
  - Ensure WriteLog handles exceptions and honors IsEnabled(level).
  - Example reference paths:
    - [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
    - [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)

- Configure logging levels:
  - Adjust ConfigDataBase.MinimumLogLevel globally.
  - Override per-logger MinimumLevel on ILogger instances.
  - Example reference paths:
    - [ConfigDataBase.cs:66-70](file://src/SiliconLife.Core/Config/ConfigDataBase.cs#L66-L70)
    - [DefaultConfigData.cs:64-67](file://src/SiliconLife.Default/Config/DefaultConfigData.cs#L64-L67)
    - [ILogger.cs:26-30](file://src/SiliconLife.Core/Logging/ILogger.cs#L26-L30)

- Integrate with monitoring systems:
  - Emit structured events via LogManager.Instance.GetLogger(...).Log(...) and route to external sinks in your provider.
  - Use PerformanceMonitor to capture metrics and export to your telemetry backend.
  - Example reference paths:
    - [PerformanceMonitor.cs:48-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L48-L140)

- Analyze log data:
  - Use LogController’s /api/logs/list with level/date filters and pagination.
  - For bulk analysis, iterate the Log/default key directories and deserialize JSON lines.
  - Example reference paths:
    - [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
    - [FileSystemTimeStorage.cs:131-144](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L144)

- Compliance and audit:
  - Use AuditLogger to persist permission decisions to ITimeStorage.
  - Query audit entries by time range for compliance reports.
  - Example reference paths:
    - [AuditLogger.cs:93-161](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L161)

- Log rotation and retention:
  - The file system provider writes to second-level granularity under time-indexed directories.
  - Retention is not enforced by the provider; implement external cleanup or pruning scripts at the OS level.
  - Example reference paths:
    - [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
    - [FileSystemTimeStorage.cs:476-508](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L476-L508)
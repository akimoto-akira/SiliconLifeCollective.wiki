# Logging and Monitoring

<cite>
**Referenced Files in This Document**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [PerformanceMonitor.cs](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core\Security/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [LogTool.cs](file://src/SiliconLife.Default/Tools/LogTool.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [Config.cs](file://src/SiliconLife.Core/Config/Config.cs)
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
This document describes the logging and monitoring system that tracks application activity and performance metrics. It covers the logger abstraction layer, provider architecture, and log management capabilities. It also documents the audit logging system, token usage tracking, and performance monitoring mechanisms. Practical examples illustrate configuration, audit trail analysis, and performance monitoring setup. Finally, it addresses the relationship between logging components and security systems, compliance requirements, troubleshooting workflows, and best practices for production monitoring.

## Project Structure
The logging and monitoring subsystem spans the core library and the default implementation:
- Core logging abstractions and runtime monitoring live in the core project.
- Default providers (console and file system) live in the default project.
- Audit and token usage tracking live in the core project.
- Web and tool integrations expose log querying and export capabilities.

```mermaid
graph TB
subgraph "Core"
LM["LogManager"]
ILG["ILogger"]
ILP["ILoggerProvider"]
LR["ILogReader"]
LE["LogEntry"]
LL["LogLevel"]
PM["PerformanceMonitor"]
AL["AuditLogger"]
TUM["TokenUsageAuditManager"]
TUR["TokenUsageRecord"]
TUS["TokenUsageSummary"]
ITS["ITimeStorage"]
end
subgraph "Default"
CLP["ConsoleLoggerProvider"]
FLSP["FileSystemLoggerProvider"]
LCTL["LogController"]
LOGT["LogTool"]
end
LM --> ILG
LM --> ILP
LM --> LR
LM --> LE
LM --> LL
CLP --> LE
FLSP --> LE
FLSP --> ITS
PM --> LE
AL --> ITS
TUM --> ITS
TUM --> TUR
TUM --> TUS
LCTL --> LM
LOGT --> LM
LOGT --> AL
```

**Diagram sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
- [ILogReader.cs:18-38](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L38)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [LogTool.cs:26-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L26-L698)

**Section sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [LogTool.cs:26-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L26-L698)

## Core Components
- Logger abstraction: ILogger defines the logging surface for categories and levels, with convenience methods for each level and formatting helpers.
- Provider abstraction: ILoggerProvider defines how log entries are written, flushed, and disposed, with per-provider minimum levels.
- Log reader: ILogReader enables querying persisted logs with filters for time range, being, system-only, level, and count limits.
- Log manager: LogManager centralizes provider registration, logger creation, distribution, flushing, clearing, and cross-provider log reading.
- Log entry model: LogEntry encapsulates the essential attributes of a log event: being, timestamp, level, category, message, and optional exception.
- Log levels: LogLevel enumerates severity levels from Trace to Critical, plus None.
- Console provider: ConsoleLoggerProvider writes colored console output and honors provider minimum level.
- File system provider: FileSystemLoggerProvider persists logs to time-indexed storage and supports reading via ILogReader.
- Performance monitor: PerformanceMonitor records execution times for named operations and computes rolling statistics.
- Audit logger: AuditLogger persists permission decisions to time-indexed storage and prints human-readable audit lines.
- Token usage audit: TokenUsageAuditManager persists and queries token usage records for AI clients and beings.
- Web controller and tool: LogController exposes a paginated log list API; LogTool provides self-service log querying and export for silicon beings.

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
- [ILogReader.cs:18-38](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L38)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [LogTool.cs:26-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L26-L698)

## Architecture Overview
The logging system is provider-centric. Applications log through ILogger instances managed by LogManager. LogManager distributes each entry to all registered providers after applying global and per-provider minimum levels. Providers write to destinations (console, file system) and optionally support reading. Time-indexed storage underpins persistent audit and token usage logs.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant Logger as "ILogger"
participant Manager as "LogManager"
participant Provider as "ILoggerProvider"
participant Dest as "Destination"
App->>Logger : "Log(level, message)"
Logger->>Manager : "Distribute LogEntry"
Manager->>Manager : "Check GlobalMinimumLevel"
loop "for each provider"
Manager->>Provider : "IsEnabled(level)?"
alt "enabled"
Manager->>Provider : "WriteLog(LogEntry)"
Provider->>Dest : "Write"
else "disabled"
Manager-->>Manager : "Skip"
end
end
```

**Diagram sources**
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ILogger.cs:32-56](file://src/SiliconLife.Core/Logging/ILogger.cs#L32-L56)
- [ILoggerProvider.cs:33-44](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L33-L44)

**Section sources**
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ILogger.cs:32-56](file://src/SiliconLife.Core/Logging/ILogger.cs#L32-L56)
- [ILoggerProvider.cs:33-44](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L33-L44)

## Detailed Component Analysis

### Logger Abstraction and Logger Implementation
ILogger defines the logging API for categories, minimum levels, and convenience methods for each level. LogManager’s internal LoggerImpl implements ILogger, constructs LogEntry with UTC timestamps, and delegates distribution to LogManager. It enforces both local logger minimum level and the global minimum level from configuration.

```mermaid
classDiagram
class ILogger {
+string Category
+LogLevel MinimumLevel
+Log(beingId, level, message)
+Log(beingId, level, message, exception)
+Log(beingId, level, format, args)
+Trace(...)
+Debug(...)
+Info(...)
+Warn(...)
+Error(...)
+Critical(...)
+IsEnabled(level) bool
}
class LogManager {
+GetLogger(category) ILogger
+AddProvider(provider) LogManager
+RemoveProvider(provider) bool
+Flush() void
+Clear() void
+ReadLogs(...) LogEntry[]
-DistributeLog(entry) void
}
class LoggerImpl {
-string _category
-LogLevel _minimumLevel
+Log(...)
+Trace(...)
+Debug(...)
+Info(...)
+Warn(...)
+Error(...)
+Critical(...)
+IsEnabled(level) bool
}
ILogger <|.. LoggerImpl
LogManager --> LoggerImpl : "creates"
LogManager --> ILoggerProvider : "distributes to"
```

**Diagram sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [LogManager.cs:303-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L303-L399)

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [LogManager.cs:303-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L303-L399)

### Provider Architecture: Console and File System
- ConsoleLoggerProvider: Writes formatted, colored console output based on level, honoring provider minimum level. No buffering; disposal is a no-op.
- FileSystemLoggerProvider: Persists structured LogEntry DTOs to time-indexed storage keyed by second granularity. Implements ILogReader to support querying persisted logs.

```mermaid
classDiagram
class ILoggerProvider {
<<interface>>
+string Name
+LogLevel MinimumLevel
+WriteLog(entry) void
+IsEnabled(level) bool
+Flush() void
+Dispose() void
}
class ILogReader {
<<interface>>
+ReadLogs(startTime,endTime,beingId,systemOnly,levelFilter,maxCount) LogEntry[]
}
class ConsoleLoggerProvider {
-bool _useColors
+Name
+MinimumLevel
+WriteLog(entry) void
+IsEnabled(level) bool
+Flush() void
+Dispose() void
}
class FileSystemLoggerProvider {
-ITimeStorage _storage
+Name
+MinimumLevel
+WriteLog(entry) void
+IsEnabled(level) bool
+Flush() void
+Dispose() void
+ReadLogs(...) LogEntry[]
}
ILoggerProvider <|.. ConsoleLoggerProvider
ILoggerProvider <|.. FileSystemLoggerProvider
ILogReader <|.. FileSystemLoggerProvider
```

**Diagram sources**
- [ILoggerProvider.cs:20-56](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L56)
- [ILogReader.cs:18-38](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L38)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)

**Section sources**
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [ILogReader.cs:18-38](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L38)

### Log Management Capabilities
LogManager centralizes provider lifecycle and logger caching. It applies a global minimum level from configuration and distributes entries to providers that pass both global and provider-level checks. It supports flushing and clearing providers and aggregating logs from providers that implement ILogReader.

```mermaid
flowchart TD
Start(["LogManager.ReadLogs"]) --> Copy["Copy provider list"]
Copy --> Iterate{"For each provider"}
Iterate --> Reader{"Is ILogReader?"}
Reader --> |Yes| TryRead["Try ReadLogs(filters)"]
Reader --> |No| NextProv["Next provider"]
TryRead --> Merge["Merge results"]
Merge --> NextProv
NextProv --> Done{"Done?"}
Done --> |No| Iterate
Done --> |Yes| Sort["Sort by timestamp desc"]
Sort --> Limit{"maxCount > 0?"}
Limit --> |Yes| Take["Take up to maxCount"]
Limit --> |No| Return["Return results"]
Take --> Return
```

**Diagram sources**
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [ILogReader.cs:18-38](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L38)

**Section sources**
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)

### Audit Logging System
AuditLogger persists permission decisions to time-indexed storage and prints a concise audit line to console. It supports querying entries within a time range and handles persistence failures gracefully.

```mermaid
sequenceDiagram
participant Policy as "Permission Decision"
participant Audit as "AuditLogger"
participant Store as "ITimeStorage"
participant Console as "Console"
Policy->>Audit : "Log(callerId, type, resource, result, reason)"
Audit->>Store : "Write('audit', timestamp, data)"
alt "write succeeds"
Audit-->>Console : "Print AUDIT line"
else "write fails"
Audit-->>Audit : "Log warning"
end
Audit-->>Policy : "Return"
```

**Diagram sources**
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core\Security/AuditLogger.cs#L93-L122)
- [ITimeStorage.cs:22-58](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L58)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)

### Token Usage Tracking
TokenUsageAuditManager persists token usage records for AI requests and supports querying and summarization. It logs warnings when persistence is unavailable and wraps exceptions during read/write.

```mermaid
classDiagram
class TokenUsageRecord {
+Guid Id
+IncompleteDate Timestamp
+Guid BeingId
+string AIClientType
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+Guid SessionId
+bool Success
}
class TokenUsageSummary {
+int RequestCount
+int SuccessCount
+int FailureCount
+long TotalPromptTokens
+long TotalCompletionTokens
+long TotalTokens
+Dictionary~string, TokenUsageSummary~ ByAIClientType
+Dictionary~Guid, TokenUsageSummary~ ByBeingId
}
class TokenUsageAuditManager {
+Record(record) void
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(clientType, range) long
}
TokenUsageAuditManager --> TokenUsageRecord : "persists"
TokenUsageAuditManager --> TokenUsageSummary : "computes"
```

**Diagram sources**
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

### Performance Monitoring Mechanisms
PerformanceMonitor records execution times for named operations and maintains a rolling window of samples. It computes average, min, max, and last-executed-at for each operation and logs traces for recording and overflow.

```mermaid
flowchart TD
Enter(["Record(name, executionTime)"]) --> Lock["Lock"]
Lock --> Samples["Get samples for name"]
Samples --> Append["Append new sample"]
Append --> Over{"Count > MaxSamples?"}
Over --> |Yes| Drop["Remove oldest sample"]
Over --> |No| LogTrace["Log trace"]
Drop --> LogTrace
LogTrace --> Unlock["Unlock"]
Unlock --> Done(["Return"])
```

**Diagram sources**
- [PerformanceMonitor.cs:60-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L80)

**Section sources**
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)

### Console and File System Log Providers
- ConsoleLoggerProvider: Uses colored output mapped to log levels and prints exception details separately when present.
- FileSystemLoggerProvider: Serializes LogEntry DTOs and writes them to time-indexed storage keyed by second-level granularity. Implements ILogReader to query persisted logs with filters.

Practical notes:
- Console output is immediate and unbuffered.
- File system provider stores logs under a “Log” subdirectory of the configured data directory and uses compact JSON serialization.

**Section sources**
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [FileSystemLoggerProvider.cs:46-76](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L46-L76)
- [FileSystemLoggerProvider.cs:78-136](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L78-L136)

### Log Level Management
Log levels are defined in LogLevel and enforced at two tiers:
- Global minimum level from configuration influences whether a log entry is distributed to providers.
- Per-provider minimum level further filters entries at the provider stage.
- Logger minimum level controls whether a logger instance emits a given level.

This layered enforcement ensures fine-grained control over verbosity and destination routing.

**Section sources**
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)
- [LogManager.cs:388-396](file://src/SiliconLife.Core/Logging/LogManager.cs#L388-L396)
- [ILoggerProvider.cs:28-31](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L28-L31)
- [ILogger.cs:27-30](file://src/SiliconLife.Core/Logging/ILogger.cs#L27-L30)

### Log Rotation Strategies
The file system provider writes to time-indexed storage keyed by second-level granularity. While there is no explicit rotation policy in the provider itself, time-indexed storage naturally partitions logs by time, enabling external retention and pruning policies. For production, pair the provider with an external scheduler to manage disk usage.

[No sources needed since this section provides general guidance]

### Practical Examples

- Configure providers and global minimum level:
  - Add providers to LogManager and set provider minimum levels.
  - Adjust global minimum level via configuration to reduce noise in production.
  - Example references:
    - [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
    - [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)

- Audit trail analysis:
  - Use AuditLogger to query permission decisions within a time range.
  - Example references:
    - [AuditLogger.cs:129-162](file://src/SiliconLife.Core\Security/AuditLogger.cs#L129-L162)

- Token usage monitoring:
  - Persist token usage records and compute summaries grouped by AI client type or being.
  - Example references:
    - [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)

- Performance monitoring setup:
  - Record execution times for hot paths and periodically fetch aggregated stats.
  - Example references:
    - [PerformanceMonitor.cs:60-104](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L104)

- Log configuration and retrieval:
  - Web API for paginated logs and filters:
    - [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
  - Self-service tool for beings:
    - [LogTool.cs:122-140](file://src/SiliconLife.Default/Tools/LogTool.cs#L122-L140)
    - [LogTool.cs:262-277](file://src/SiliconLife.Default/Tools/LogTool.cs#L262-L277)

**Section sources**
- [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
- [Config.cs:21-115](file://src/SiliconLife.Core/Config/Config.cs#L21-L115)
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core\Security/AuditLogger.cs#L129-L162)
- [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)
- [PerformanceMonitor.cs:60-104](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L60-L104)
- [LogController.cs:59-136](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L59-L136)
- [LogTool.cs:122-140](file://src/SiliconLife.Default/Tools/LogTool.cs#L122-L140)
- [LogTool.cs:262-277](file://src/SiliconLife.Default/Tools/LogTool.cs#L262-L277)

### Relationship to Security Systems and Compliance
- AuditLogger captures permission decisions with caller, resource, type, result, and reason, enabling compliance-ready trails.
- TokenUsageAuditManager persists token usage for cost control and auditing AI usage by being and client type.
- Both components rely on ITimeStorage for durable, time-indexed persistence and safe fallbacks when persistence is unavailable.

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)

### Troubleshooting Workflows
- Verify provider registration and minimum levels:
  - Confirm providers are added and enabled for target levels.
  - Check global minimum level and logger minimum level.
  - References:
    - [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
    - [LogManager.cs:388-396](file://src/SiliconLife.Core/Logging/LogManager.cs#L388-L396)
- Inspect file system logs:
  - Ensure the “Log” directory exists under the data directory and that the provider is enabled.
  - Use the web API or tool to query and filter logs.
  - References:
    - [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
    - [LogController.cs:106-112](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L106-L112)
    - [LogTool.cs:263-266](file://src/SiliconLife.Default/Tools/LogTool.cs#L263-L266)
- Audit and token usage issues:
  - Check persistence availability and handle warnings when persistence fails.
  - References:
    - [AuditLogger.cs:98-118](file://src/SiliconLife.Core\Security/AuditLogger.cs#L98-L118)
    - [TokenUsageAuditManager.cs:45-72](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L72)

**Section sources**
- [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
- [LogManager.cs:388-396](file://src/SiliconLife.Core/Logging/LogManager.cs#L388-L396)
- [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
- [LogController.cs:106-112](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L106-L112)
- [LogTool.cs:263-266](file://src/SiliconLife.Default/Tools/LogTool.cs#L263-L266)
- [AuditLogger.cs:98-118](file://src/SiliconLife.Core\Security/AuditLogger.cs#L98-L118)
- [TokenUsageAuditManager.cs:45-72](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L72)

## Dependency Analysis
The following diagram highlights key dependencies among logging and monitoring components.

```mermaid
graph TB
LM["LogManager"] --> ILG["ILogger"]
LM --> ILP["ILoggerProvider"]
LM --> LR["ILogReader"]
LM --> LL["LogLevel"]
LM --> LE["LogEntry"]
CLP["ConsoleLoggerProvider"] --> LE
FLSP["FileSystemLoggerProvider"] --> LE
FLSP --> ITS["ITimeStorage"]
PM["PerformanceMonitor"] --> LE
AL["AuditLogger"] --> ITS
TUM["TokenUsageAuditManager"] --> ITS
TUM --> TUR["TokenUsageRecord"]
TUM --> TUS["TokenUsageSummary"]
LCTL["LogController"] --> LM
LOGT["LogTool"] --> LM
LOGT --> AL
```

**Diagram sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [LogTool.cs:26-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L26-L698)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)

**Section sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:19-148](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L148)
- [PerformanceMonitor.cs:46-140](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L46-L140)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core\Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [LogController.cs:18-173](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L18-L173)
- [LogTool.cs:26-698](file://src/SiliconLife.Default/Tools/LogTool.cs#L26-L698)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)

## Performance Considerations
- Provider isolation: LogManager catches provider exceptions during distribution and flushing to prevent one failing provider from impacting others.
- Rolling window: PerformanceMonitor maintains a fixed-size window of samples to bound memory usage and computation overhead.
- Time-indexed storage: FileSystemLoggerProvider writes at second-level granularity, minimizing per-entry metadata overhead.

**Section sources**
- [LogManager.cs:172-185](file://src/SiliconLife.Core/Logging/LogManager.cs#L172-L185)
- [LogManager.cs:199-210](file://src/SiliconLife.Core/Logging/LogManager.cs#L199-L210)
- [PerformanceMonitor.cs:51-80](file://src/SiliconLife.Core/Runtime/PerformanceMonitor.cs#L51-L80)

## Troubleshooting Guide
- Logs not appearing in console:
  - Verify provider is added and minimum level allows the target level.
  - References:
    - [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
    - [LogManager.cs:388-396](file://src/SiliconLife.Core/Logging/LogManager.cs#L388-L396)
- File system logs missing:
  - Confirm the “Log” directory exists under the data directory and provider is enabled.
  - Use the web API or tool to query logs.
  - References:
    - [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
    - [LogController.cs:106-112](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L106-L112)
- Audit or token usage not persisted:
  - Persistence failures are logged as warnings; ensure ITimeStorage is available and writable.
  - References:
    - [AuditLogger.cs:98-118](file://src/SiliconLife.Core\Security/AuditLogger.cs#L98-L118)
    - [TokenUsageAuditManager.cs:45-72](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L72)

**Section sources**
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [LogManager.cs:388-396](file://src/SiliconLife.Core/Logging/LogManager.cs#L388-L396)
- [FileSystemLoggerProvider.cs:36-44](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L44)
- [LogController.cs:106-112](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L106-L112)
- [AuditLogger.cs:98-118](file://src/SiliconLife.Core\Security/AuditLogger.cs#L98-L118)
- [TokenUsageAuditManager.cs:45-72](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L72)

## Conclusion
The logging and monitoring system provides a robust, extensible foundation for application activity and performance tracking. Its provider-centric design cleanly separates concerns, supports multiple destinations, and integrates with time-indexed storage for durable audit and token usage tracking. With layered log level controls, resilient provider handling, and built-in querying capabilities, it meets production needs for observability, security, and compliance.

## Appendices

### Best Practices for Production Monitoring
- Set a conservative global minimum level in production to reduce I/O and storage costs.
- Use multiple providers (console for dev, file system for prod) and tune per-provider levels.
- Implement external log rotation and retention policies for file system logs.
- Monitor performance metrics periodically and alert on regressions.
- Use AuditLogger and TokenUsageAuditManager to enforce compliance and cost control.

[No sources needed since this section provides general guidance]
# Logging & Audit API

<cite>
**Referenced Files in This Document**
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILoggerProvider.cs](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [SpeedyLoggerProvider.cs](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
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
This document provides comprehensive API documentation for the Logging and Audit Systems in Silicon Life Collective. It covers the logging framework (ILogger, ILoggerProvider, LogEntry, LogLevel, LogManager, and log reading), the audit trail for token usage (ITokenUsageAudit, TokenUsageAuditManager, TokenUsageQuery, TokenUsageRecord, TokenUsageSummary), and practical guidance for building custom loggers, querying audit logs, generating usage reports, and integrating with monitoring systems.

## Project Structure
The logging and audit subsystems are organized across three primary areas:
- Core logging abstractions and runtime: SiliconLife.Core/Logging
- Default providers: SiliconLife.Default/Logging
- Fast providers: SiliconLife.Fast/Logging
- Audit domain: SiliconLife.Core/Audit
- Audit tooling: SiliconLife.Common/Tools

```mermaid
graph TB
subgraph "Core Logging"
IL["ILogger.cs"]
ILP["ILoggerProvider.cs"]
LR["ILogReader.cs"]
LE["LogEntry.cs"]
LL["LogLevel.cs"]
LM["LogManager.cs"]
end
subgraph "Default Providers"
CL["ConsoleLoggerProvider.cs"]
FL["FileSystemLoggerProvider.cs"]
end
subgraph "Fast Providers"
SL["SpeedyLoggerProvider.cs"]
end
subgraph "Audit"
ITUA["ITokenUsageAudit.cs"]
TUAM["TokenUsageAuditManager.cs"]
TUR["TokenUsageRecord.cs"]
TUQ["TokenUsageQuery.cs"]
TUS["TokenUsageSummary.cs"]
end
subgraph "Tooling"
TAT["TokenAuditTool.cs"]
end
LM --> IL
LM --> ILP
LM --> LR
LM --> LE
LM --> LL
CL --> ILP
FL --> ILP
FL --> LR
SL --> ILP
SL --> LR
TUAM --> ITUA
TUAM --> TUR
TUAM --> TUQ
TUAM --> TUS
TAT --> ITUA
```

**Diagram sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)
- [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)

**Section sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)
- [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)

## Core Components
This section documents the foundational logging and audit APIs.

- ILogger: Logger interface per category with convenience methods for each LogLevel, formatting, and exception-aware overloads. It integrates with LogManager for distribution and respects both local and global minimum levels.
- ILoggerProvider: Provider contract for writing logs to destinations (console, file, database). Includes minimum level, enablement checks, write, flush, and dispose.
- ILogReader: Optional provider capability to read logs with filters for time range, being, system-only, level, and max count.
- LogEntry: Immutable record containing BeingId, Timestamp, Level, Category, Message, and optional Exception.
- LogLevel: Enum with Trace, Debug, Information, Warning, Error, Critical, and None.
- LogManager: Singleton managing providers, creating loggers, distributing entries, flushing, clearing, and reading logs from providers that implement ILogReader.

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

## Architecture Overview
The logging architecture centers on LogManager, which acts as a façade for logger creation and log distribution. Providers implement ILoggerProvider and optionally ILogReader. Consumers obtain loggers via LogManager and call convenience methods. For reading logs, LogManager aggregates results from providers implementing ILogReader.

```mermaid
classDiagram
class ILogger {
+string Category
+LogLevel MinimumLevel
+Log(beingId, level, message)
+Log(beingId, level, format, args)
+Trace(...)
+Debug(...)
+Info(...)
+Warn(...)
+Error(...)
+Critical(...)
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
class ILogReader {
+ReadLogs(startTime, endTime, beingId, systemOnly, levelFilter, maxCount) LogEntry[]
}
class LogEntry {
+Guid? BeingId
+DateTime Timestamp
+LogLevel Level
+string Category
+string Message
+Exception? Exception
}
class LogLevel {
}
class LogManager {
+AddProvider(provider)
+RemoveProvider(provider)
+GetLogger(category)
+GetLogger<T>()
+GetLogger(type)
+Flush()
+Clear()
+ReadLogs(...)
}
class ConsoleLoggerProvider
class FileSystemLoggerProvider
class SpeedyLoggerProvider
LogManager --> ILogger : "creates"
ILogger <|.. ILoggerProvider : "used by"
ILoggerProvider <|.. ConsoleLoggerProvider
ILoggerProvider <|.. FileSystemLoggerProvider
ILoggerProvider <|.. SpeedyLoggerProvider
ILogReader <|.. FileSystemLoggerProvider
ILogReader <|.. SpeedyLoggerProvider
LogManager --> LogEntry : "distributes"
```

**Diagram sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)
- [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122)

## Detailed Component Analysis

### Logging Abstractions and Runtime
- ILogger: Provides strongly-typed logging methods per level, formatting helpers, and exception-aware overloads. It delegates to LogManager for distribution and honors both local and global minimum levels.
- ILoggerProvider: Contract for writing logs. Implementations encapsulate destination-specific logic (e.g., console, filesystem, time storage).
- ILogReader: Optional capability to read logs with filters and pagination.
- LogEntry: Immutable data carrier for a single log event.
- LogLevel: Severity enumeration used for filtering and routing.
- LogManager: Singleton orchestrating providers, logger creation, distribution, flushing, and reading.

```mermaid
sequenceDiagram
participant Consumer as "Consumer"
participant Logger as "ILogger"
participant Manager as "LogManager"
participant Provider as "ILoggerProvider"
Consumer->>Logger : "Info(beingId, message)"
Logger->>Logger : "IsEnabled(level)?"
Logger->>Manager : "DistributeLog(LogEntry)"
Manager->>Manager : "GlobalMinimumLevel check"
loop "for each provider"
Manager->>Provider : "IsEnabled(level)?"
alt "enabled"
Manager->>Provider : "WriteLog(entry)"
else "not enabled"
Manager-->>Manager : "skip"
end
end
Manager-->>Logger : "return"
Logger-->>Consumer : "return"
```

**Diagram sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

### Default Providers
- ConsoleLoggerProvider: Writes colored console output with level-based colors and optional exception rendering. No buffering; flush is a no-op.
- FileSystemLoggerProvider: Implements both ILoggerProvider and ILogReader. Persists logs to time-stamped entries in a configured data directory and supports reading with filters.

```mermaid
classDiagram
class ConsoleLoggerProvider {
+string Name
+LogLevel MinimumLevel
+bool UseColors
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
}
class FileSystemLoggerProvider {
+string Name
+LogLevel MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
+ReadLogs(start, end, beingId, systemOnly, levelFilter, maxCount) LogEntry[]
}
ILoggerProvider <|.. ConsoleLoggerProvider
ILoggerProvider <|.. FileSystemLoggerProvider
ILogReader <|.. FileSystemLoggerProvider
```

**Diagram sources**
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)

**Section sources**
- [ConsoleLoggerProvider.cs:22-172](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L172)
- [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151)

### Fast Provider (Speedy)
- SpeedyLoggerProvider: Implements ILoggerProvider and ILogReader backed by a time storage engine. Stores entries in a shared time-storage file keyed by log and supports reading with filters and ordering.

```mermaid
classDiagram
class SpeedyLoggerProvider {
+string Name
+LogLevel MinimumLevel
+WriteLog(entry)
+IsEnabled(level) bool
+Flush()
+Dispose()
+ReadLogs(start, end, beingId, systemOnly, levelFilter, maxCount) LogEntry[]
}
ILoggerProvider <|.. SpeedyLoggerProvider
ILogReader <|.. SpeedyLoggerProvider
```

**Diagram sources**
- [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122)

**Section sources**
- [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122)

### Audit Trail: Token Usage
- ITokenUsageAudit: Core interface for recording and querying token usage events with aggregation and breakdowns.
- TokenUsageAuditManager: In-memory/time-backed implementation that persists records and computes summaries.
- TokenUsageRecord: Immutable record of a single AI request’s token usage.
- TokenUsageQuery: Query parameters including time range, optional filters, and grouping flags.
- TokenUsageSummary: Aggregated statistics including counts, totals, and optional breakdowns.

```mermaid
classDiagram
class ITokenUsageAudit {
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
class TokenUsageAuditManager {
-ITimeStorage _timeStorage
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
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
class TokenUsageQuery {
+IncompleteDate Range
+Guid? BeingId
+string? AIClientType
+bool GroupByAIClientType
+bool GroupByBeingId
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
ITokenUsageAudit <|.. TokenUsageAuditManager
TokenUsageAuditManager --> TokenUsageRecord
TokenUsageAuditManager --> TokenUsageQuery
TokenUsageAuditManager --> TokenUsageSummary
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

**Section sources**
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

### Audit Query and Reporting Flow
The TokenAuditTool demonstrates how to execute summary and trend actions against the audit service using a standardized parameter set.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "TokenAuditTool"
participant Audit as "ITokenUsageAudit"
participant Manager as "TokenUsageAuditManager"
Caller->>Tool : "Execute(callerId, { action : 'summary'|'trend', ... })"
Tool->>Tool : "Parse parameters"
Tool->>Audit : "Resolve service via ServiceLocator"
alt "action == 'summary'"
Tool->>Audit : "QuerySummary(TokenUsageQuery)"
Audit-->>Tool : "TokenUsageSummary"
else "action == 'trend'"
Tool->>Audit : "QueryRecords(TokenUsageQuery)"
Audit-->>Tool : "List<TokenUsageRecord>"
Tool->>Tool : "Group by time window"
end
Tool-->>Caller : "ToolResult(result)"
```

**Diagram sources**
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

**Section sources**
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

### Log Reading API and Filtering
LogManager aggregates reads from providers implementing ILogReader. Filters supported include:
- Time range: start and end timestamps
- Being ID: specific silicon being or system-only
- Level filter: single level
- Max count: cap on returned entries
- Ordering: descending by timestamp

```mermaid
flowchart TD
Start(["ReadLogs(filters)"]) --> CopyProviders["Copy providers under lock"]
CopyProviders --> Iterate{"Provider implements ILogReader?"}
Iterate --> |No| Next["Next provider"]
Iterate --> |Yes| TryRead["Try ReadLogs(...)"]
TryRead --> Append["Append results"]
Append --> Next
Next --> DoneIterate{"Done iterating?"}
DoneIterate --> |No| Iterate
DoneIterate --> |Yes| Sort["Sort by Timestamp desc"]
Sort --> Cap{"maxCount > 0 and > cap?"}
Cap --> |Yes| Take["Take top N"]
Cap --> |No| Return["Return list"]
Take --> Return
```

**Diagram sources**
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)

**Section sources**
- [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)

## Dependency Analysis
- ILogger depends on LogManager for distribution and on LogLevel for filtering.
- ILoggerProvider implementations depend on storage abstractions (e.g., time storage) and configuration for minimum levels.
- ILogReader enables LogManager to aggregate reads from multiple providers.
- TokenUsageAuditManager depends on ITimeStorage and exposes ITokenUsageAudit.
- TokenAuditTool depends on ITokenUsageAudit via ServiceLocator to produce summary and trend reports.

```mermaid
graph TB
Logger["ILogger"] --> Manager["LogManager"]
Manager --> Provider["ILoggerProvider"]
Provider --> Reader["ILogReader"]
AuditMgr["TokenUsageAuditManager"] --> ITU["ITokenUsageAudit"]
Tool["TokenAuditTool"] --> ITU
AuditMgr --> Storage["ITimeStorage"]
```

**Diagram sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)

**Section sources**
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)

## Performance Considerations
- Provider-level filtering: Each provider checks IsEnabled(level) before writing, reducing I/O overhead.
- Global minimum level: LogManager enforces a global floor via GlobalMinimumLevel, minimizing unnecessary work.
- Buffered output: Console provider writes synchronously; file/time providers do not buffer, avoiding flush overhead.
- Read aggregation: LogManager iterates providers implementing ILogReader, sorts results once, and applies maxCount, ensuring efficient retrieval.
- Audit persistence: TokenUsageAuditManager writes records to time storage; queries materialize summaries with dictionary grouping for fast access.
- Recommendations:
  - Prefer higher minimum levels in production to reduce volume.
  - Use ILogReader-capable providers for efficient historical queries.
  - Limit maxCount on log reads to control memory footprint.
  - For high-frequency logging, consider batching or sampling strategies at the consumer level.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Provider failures: LogManager and TokenUsageAuditManager wrap provider operations in try/catch blocks to prevent cascading failures; check logs for warnings emitted on failures.
- Disposal safety: LogManager clears and disposes providers safely; avoid reusing disposed providers.
- Console output: Ensure UseColors is appropriate for the terminal; exceptions are printed after the main message.
- File system provider: Verify data directory configuration and permissions; logs are stored under a dedicated folder.
- Time storage provider: Confirm availability of ITimeStorage; absence leads to warnings and non-persistence.

**Section sources**
- [LogManager.cs:172-185](file://src/SiliconLife.Core/Logging/LogManager.cs#L172-L185)
- [TokenUsageAuditManager.cs:45-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L73)
- [ConsoleLoggerProvider.cs:68-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L68-L106)
- [FileSystemLoggerProvider.cs:49-66](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L49-L66)

## Conclusion
The Logging and Audit subsystems provide a robust, extensible foundation for observability. ILogger and LogManager centralize logging concerns, while providers offer flexible destinations. ILogReader enables efficient historical queries. The token usage audit system offers precise tracking, aggregation, and reporting via ITokenUsageAudit and TokenAuditTool. Together, these APIs support high-volume, structured logging and actionable audit insights.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Reference: Logging
- ILogger: Methods for logging at each level, formatting, and exception handling.
- ILoggerProvider: Provider lifecycle and filtering.
- ILogReader: Read API with filters and ordering.
- LogEntry: Event payload schema.
- LogLevel: Severity levels.
- LogManager: Provider management, logger creation, distribution, flushing, and reading.

**Section sources**
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55)
- [ILogReader.cs:18-28](file://src/SiliconLife.Core/Logging/ILogReader.cs#L18-L28)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)
- [LogLevel.cs:19-62](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L62)
- [LogManager.cs:21-399](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L399)

### API Reference: Audit
- ITokenUsageAudit: Recording, querying raw records, computing summaries, and convenience totals.
- TokenUsageAuditManager: Implementation leveraging time storage.
- TokenUsageRecord: Atomic event schema.
- TokenUsageQuery: Query parameters and grouping flags.
- TokenUsageSummary: Aggregated metrics and breakdowns.

**Section sources**
- [ITokenUsageAudit.cs:21-64](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L64)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)

### Examples Index
- Implementing a custom logger provider:
  - Implement ILoggerProvider and optionally ILogReader.
  - Register via LogManager.AddProvider.
  - Reference: [ILoggerProvider.cs:20-55](file://src/SiliconLife.Core/Logging/ILoggerProvider.cs#L20-L55), [LogManager.cs:71-84](file://src/SiliconLife.Core/Logging/LogManager.cs#L71-L84)
- Querying audit logs and generating usage reports:
  - Use TokenAuditTool actions "summary" and "trend".
  - Reference: [TokenAuditTool.cs:79-201](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L201)
- Integrating with monitoring systems:
  - Persist logs via FileSystemLoggerProvider or SpeedyLoggerProvider.
  - Read via LogManager.ReadLogs with filters and stream to external systems.
  - Reference: [FileSystemLoggerProvider.cs:20-151](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L20-L151), [SpeedyLoggerProvider.cs:22-122](file://src/SiliconLife.Fast/Logging/SpeedyLoggerProvider.cs#L22-L122), [LogManager.cs:256-298](file://src/SiliconLife.Core/Logging/LogManager.cs#L256-L298)
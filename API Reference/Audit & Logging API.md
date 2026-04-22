# Audit & Logging API

<cite>
**Referenced Files in This Document**
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [LogController.cs](file://src/SiliconLife.Default/Web/Controllers/LogController.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [ConsoleLoggerProvider.cs](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs)
- [FileSystemLoggerProvider.cs](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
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
This document provides comprehensive API documentation for Audit and Logging endpoints. It covers:
- Audit endpoints for token usage statistics with time-range filters and breakdowns
- Logging endpoint for retrieving logs with level filtering, pagination, and timestamp ranges
- Log levels, rotation, and retention behavior
- Performance considerations for large-scale queries
- Integration points with external monitoring systems
- Practical examples for compliance reporting, cost tracking, and usage analytics

## Project Structure
The Audit and Logging subsystems are implemented as follows:
- Controllers expose HTTP endpoints for audit and log retrieval
- Audit data is persisted via a time-indexed storage abstraction
- Logging is centralized through a log manager with pluggable providers
- Models define response structures for UI and API consumers

```mermaid
graph TB
subgraph "Web Layer"
AC["AuditController"]
LC["LogController"]
end
subgraph "Audit Core"
TA["TokenUsageAuditManager"]
Q["TokenUsageQuery"]
R["TokenUsageRecord"]
S["TokenUsageSummary"]
end
subgraph "Logging Core"
LM["LogManager"]
LE["LogEntry"]
LL["LogLevel"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
subgraph "Providers"
CLP["ConsoleLoggerProvider"]
FLF["FileSystemLoggerProvider"]
end
AC --> TA
TA --> ITS
ITS --> FTS
LC --> LM
LM --> FLF
LM --> CLP
TA --> R
TA --> S
LM --> LE
LE --> LL
```

**Diagram sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [LogController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L49)
- [TokenUsageAuditManager.cs:28-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L124)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageRecord.cs:20-71](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L71)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)
- [LogManager.cs:21-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L186)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [ConsoleLoggerProvider.cs:22-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L106)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)

**Section sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [LogController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L49)
- [TokenUsageAuditManager.cs:28-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L124)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [LogManager.cs:21-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L186)

## Core Components
- AuditController: Exposes endpoints for audit summaries, trends, and exports; orchestrates token usage queries and builds responses
- TokenUsageAuditManager: Persists and queries token usage records via time-indexed storage; computes summaries and totals
- TokenUsageQuery/Record/Summary: Data contracts for querying, recording, and aggregating token usage
- LogController: Lists logs with level filtering, pagination, and timestamp range selection
- LogManager: Centralized logging manager distributing entries to providers
- Providers: Console and file system providers for log output and persistence
- Storage: ITimeStorage and FileSystemTimeStorage implement time-indexed persistence

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageRecord.cs:20-71](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L71)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [LogManager.cs:21-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L186)
- [ConsoleLoggerProvider.cs:22-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L106)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)

## Architecture Overview
The Audit and Logging APIs follow a layered architecture:
- HTTP controllers handle request parsing and response formatting
- Core managers encapsulate domain logic and persistence
- Time-indexed storage enables efficient temporal queries
- Logging is provider-driven with configurable sinks

```mermaid
sequenceDiagram
participant Client as "Client"
participant AC as "AuditController"
participant TA as "TokenUsageAuditManager"
participant ITS as "ITimeStorage"
participant FTS as "FileSystemTimeStorage"
Client->>AC : GET /api/audit/trend?timeRange=week&clientType=&beingId=
AC->>TA : QueryRecords(TokenUsageQuery)
TA->>ITS : Query(key="token-usage", range)
ITS->>FTS : Enumerate files by time path
FTS-->>ITS : List<TimeEntry<TokenUsageRecordData>>
ITS-->>TA : List<TokenUsageRecord>
TA-->>AC : List<TokenUsageRecord>
AC->>AC : GroupByHourForWeek(...)
AC-->>Client : JSON {points, beings}
```

**Diagram sources**
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [ITimeStorage.cs:66-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L66-L77)
- [FileSystemTimeStorage.cs:277-302](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L302)

**Section sources**
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [ITimeStorage.cs:66-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L66-L77)
- [FileSystemTimeStorage.cs:277-302](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L302)

## Detailed Component Analysis

### Audit API Endpoints

#### GET /api/audit/trend
Purpose: Retrieve token usage trend aggregated by hour, day, week, or month depending on timeRange.

Parameters:
- timeRange: "today" | "week" | "month" | "year"
- clientType: optional string filter for AI client type
- beingId: optional GUID filter for silicon being

Processing logic:
- Build a TokenUsageQuery with the selected time range and optional filters
- Query raw records from time-indexed storage
- Group records by the appropriate time granularity
- For week, compute hourly buckets across the seven-day window and filter to the current week

Response shape:
- points: array of {date, promptTokens, completionTokens, totalTokens}
- beings: map of GUID to name for entity identification

```mermaid
flowchart TD
Start(["GET /api/audit/trend"]) --> Parse["Parse query params<br/>timeRange, clientType, beingId"]
Parse --> BuildQ["Build TokenUsageQuery(range, filters)"]
BuildQ --> Query["QueryRecords() via TokenUsageAuditManager"]
Query --> Group{"timeRange"}
Group --> |today| Hourly["GroupByHour()"]
Group --> |week| Weekly["GroupByHourForWeek()"]
Group --> |month| Daily["GroupByDay()"]
Group --> |year| Monthly["GroupByMonth()"]
Hourly --> Respond["Return {points, beings}"]
Weekly --> Respond
Daily --> Respond
Monthly --> Respond
```

**Diagram sources**
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:237-388](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L237-L388)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

**Section sources**
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:237-388](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L237-L388)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

#### GET /api/audit/export
Purpose: Download a CSV export of raw token usage records for the selected time range and filters.

Parameters:
- Same as trend endpoint

Processing logic:
- Build TokenUsageQuery
- Query records
- Serialize to CSV with headers: Timestamp,BeingId,AIClientType,PromptTokens,CompletionTokens,TotalTokens,Success

Response:
- Content-Type: text/csv
- Content-Disposition: attachment; filename=audit_export.csv

**Section sources**
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

#### GET /api/audit/summary
Purpose: Retrieve aggregated statistics including total counts and model/entity breakdowns.

Parameters:
- timeRange: "today" | "week" | "month" | "year"
- clientType: optional filter
- beingId: optional filter

Processing logic:
- Build TokenUsageQuery with grouping enabled
- Compute summary metrics and breakdowns
- For week, re-query records and filter to the current week before recomputing summary

Response shape:
- requestCount, totalPromptTokens, totalCompletionTokens, totalTokens
- byClient: array of {Key, Name, RequestCount, TotalPromptTokens, TotalCompletionTokens, TotalTokens}
- byBeing: array of {Key, Name, RequestCount, TotalPromptTokens, TotalCompletionTokens, TotalTokens}
- beings: map of GUID to name

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:120-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L124)
- [TokenUsageAuditManager.cs:148-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L148-L185)

### Logging API Endpoint

#### GET /api/logs/list
Purpose: Retrieve paginated logs with optional level and timestamp filters.

Parameters:
- level: "trace" | "debug" | "info" | "warning" | "error" | "critical" (case-insensitive)
- startDate: ISO-like date string
- endDate: ISO-like date string
- page: integer (default 1)
- pageSize: integer (default 100)

Processing logic:
- Resolve log directory under the configured data directory
- Enumerate *.json files recursively
- Parse file name segments to derive timestamps
- Deserialize JSON to LogEntry DTO
- Apply level filter and timestamp bounds
- Sort by timestamp descending
- Paginate results

Response shape:
- logs: array of {Timestamp, Level, Category, Message, Details}
- page, pageSize, total, totalPages

```mermaid
sequenceDiagram
participant Client as "Client"
participant LC as "LogController"
participant FS as "FileSystemTimeStorage"
participant FSProv as "FileSystemLoggerProvider"
Client->>LC : GET /api/logs/list?page=1&pageSize=100&level=error&startDate=&endDate=
LC->>LC : Parse query params
LC->>FS : Read log files under Log/default
FS-->>LC : List of JSON entries
LC->>LC : Filter by level and timestamps
LC->>LC : Sort desc, paginate
LC-->>Client : JSON {logs, page, pageSize, total, totalPages}
```

**Diagram sources**
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [FileSystemLoggerProvider.cs:36-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L61)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)

**Section sources**
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [FileSystemLoggerProvider.cs:36-61](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L36-L61)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)

### Data Models and Relationships

```mermaid
classDiagram
class TokenUsageQuery {
+Range : IncompleteDate
+BeingId : Guid?
+AIClientType : string?
+GroupByAIClientType : bool
+GroupByBeingId : bool
}
class TokenUsageRecord {
+Id : Guid
+Timestamp : DateTime
+BeingId : Guid
+AIClientType : string
+PromptTokens : int
+CompletionTokens : int
+TotalTokens : int
+SessionId : Guid
+Success : bool
}
class TokenUsageSummary {
+RequestCount : int
+SuccessCount : int
+FailureCount : int
+TotalPromptTokens : long
+TotalCompletionTokens : long
+TotalTokens : long
+ByAIClientType : Dictionary<string, TokenUsageSummary>
+ByBeingId : Dictionary<Guid, TokenUsageSummary>
}
class LogEntry {
+Timestamp : DateTime
+Level : LogLevel
+Category : string
+Message : string
+Exception : Exception?
}
class LogLevel {
}
class ITimeStorage {
+Write(key, timestamp, data)
+Query<T>(key, range)
}
class FileSystemTimeStorage {
}
TokenUsageQuery --> TokenUsageRecord : "filters"
TokenUsageAuditManager --> TokenUsageRecord : "reads/writes"
TokenUsageAuditManager --> TokenUsageSummary : "aggregates"
LogManager --> LogEntry : "distributes"
FileSystemLoggerProvider --> ITimeStorage : "writes"
ITimeStorage <|.. FileSystemTimeStorage
```

**Diagram sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageRecord.cs:20-71](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L71)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)

**Section sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageRecord.cs:20-71](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L71)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)

## Dependency Analysis

```mermaid
graph LR
AC["AuditController"] --> TA["TokenUsageAuditManager"]
TA --> ITS["ITimeStorage"]
ITS --> FTS["FileSystemTimeStorage"]
LC["LogController"] --> LM["LogManager"]
LM --> FLF["FileSystemLoggerProvider"]
LM --> CLP["ConsoleLoggerProvider"]
```

**Diagram sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-37](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L37)
- [LogController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L49)
- [LogManager.cs:21-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L186)
- [FileSystemLoggerProvider.cs:19-83](file://src/SiliconLife.Default/Logging/FileSystemLoggerProvider.cs#L19-L83)
- [ConsoleLoggerProvider.cs:22-106](file://src/SiliconLife.Default/Logging/ConsoleLoggerProvider.cs#L22-L106)

**Section sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [LogController.cs:19-49](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L19-L49)
- [LogManager.cs:21-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L186)

## Performance Considerations
- Time-indexed storage: Queries leverage hierarchical directory structures by year/month/day/hour/minute/second, enabling efficient enumeration and range scans
- Aggregation strategy: Controllers compute summaries and groupings in-memory after fetching records; for large ranges, consider narrowing filters (clientType, beingId) and timeRange
- Pagination: Log listing supports pagination to avoid large payloads; tune pageSize for client needs
- File system scanning: LogController enumerates JSON files recursively; ensure log directory is not excessively deep or wide for optimal performance
- Provider isolation: LogManager distributes logs to providers independently; failures in one provider do not affect others

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty or partial audit data:
  - Verify ITimeStorage availability and that records are being written
  - Confirm timeRange and filters are appropriate for the available data
- Missing log entries:
  - Ensure log directory exists and is writable
  - Check that log files are valid JSON and timestamp-prefixed
- Incorrect log levels:
  - Confirm provider minimum levels and global minimum level
  - Validate level string normalization logic in controller

Operational checks:
- Audit data lifecycle: Records are persisted via TokenUsageAuditManager to ITimeStorage; confirm storage key and path
- Log persistence: FileSystemLoggerProvider writes entries to time-indexed files; verify directory permissions and disk space
- Provider health: LogManager swallows provider exceptions to keep other providers functional

**Section sources**
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)
- [LogController.cs:68-128](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L68-L128)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

## Conclusion
The Audit and Logging subsystems provide robust, time-indexed observability:
- Audit endpoints enable cost tracking, usage analytics, and compliance reporting
- Logging supports operational visibility with configurable providers and pagination
- Performance is optimized through time-indexed storage and selective filtering

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### API Definitions

- GET /api/audit/trend
  - Query parameters: timeRange, clientType, beingId
  - Response: {points: [...], beings: {...}}
- GET /api/audit/export
  - Query parameters: timeRange, clientType, beingId
  - Response: CSV stream
- GET /api/audit/summary
  - Query parameters: timeRange, clientType, beingId
  - Response: {requestCount, totalPromptTokens, totalCompletionTokens, totalTokens, byClient, byBeing, beings}
- GET /api/logs/list
  - Query parameters: level, startDate, endDate, page, pageSize
  - Response: {logs, page, pageSize, total, totalPages}

### Log Levels
- Trace, Debug, Information, Warning, Error, Critical, None

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [LogController.cs:60-144](file://src/SiliconLife.Default/Web/Controllers/LogController.cs#L60-L144)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)

### Examples

- Compliance reporting
  - Use /api/audit/export to produce CSV reports for regulatory audits
  - Combine clientType and beingId filters to isolate specific entities or models
- Cost tracking
  - Aggregate totals via /api/audit/summary or compute per-day trends via /api/audit/trend with timeRange=month
- Usage analytics
  - Analyze weekly usage patterns with timeRange=week and filter by clientType or beingId
- Troubleshooting workflows
  - Filter logs by level (e.g., error/critical) and time range to locate incidents
  - Paginate results with page and pageSize for manageable datasets

[No sources needed since this section provides general guidance]
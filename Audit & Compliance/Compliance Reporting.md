# Compliance Reporting

<cite>
**Referenced Files in This Document**
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [security.md](file://docs/en/security.md)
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
9. [GDPR and Data Protection](#gdpr-and-data-protection)
10. [Conclusion](#conclusion)

## Introduction
This document explains the compliance reporting capabilities centered on the TokenUsageAuditManager orchestration layer. It details how token usage records are captured, stored, queried, and summarized to support automated audit trails and regulatory reporting. It also covers integration with the web dashboard and CLI tools, persistent storage via ITimeStorage, and how the system supports compliance use cases such as anomaly detection, trend analysis, and export for external review. Guidance is included for configuring automated reporting schedules and integrating with external compliance frameworks.

## Project Structure
The compliance reporting stack spans several layers:
- Orchestration: TokenUsageAuditManager implements ITokenUsageAudit and coordinates persistence and querying.
- Data models: TokenUsageRecord, TokenUsageQuery, TokenUsageSummary define the audit data contract and query semantics.
- Persistence: ITimeStorage and FileSystemTimeStorage provide time-indexed storage with JSON serialization.
- Presentation and automation: AuditController exposes REST endpoints for dashboards and exports; TokenAuditTool enables CLI-based summaries and trends.
- Supporting audit: AuditLogger persists permission decisions for broader compliance visibility.

```mermaid
graph TB
subgraph "Orchestration"
A["TokenUsageAuditManager<br/>ITokenUsageAudit"]
end
subgraph "Models"
R["TokenUsageRecord"]
Q["TokenUsageQuery"]
S["TokenUsageSummary"]
end
subgraph "Persistence"
TS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
subgraph "Presentation & Automation"
AC["AuditController"]
TAT["TokenAuditTool"]
end
subgraph "Supporting Audit"
AL["AuditLogger"]
end
AC --> A
TAT --> A
A --> TS
TS --> FTS
A --> R
A --> Q
A --> S
AL --> TS
```

**Diagram sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [AuditLogger.cs:63-141](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L141)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [AuditLogger.cs:63-141](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L141)

## Core Components
- TokenUsageAuditManager: Implements ITokenUsageAudit, records token usage events to ITimeStorage, and provides query and summary APIs. It supports filtering by time range, silicon being, and AI client type, and can compute totals and grouped summaries.
- TokenUsageRecord: Immutable audit entry capturing a single AI request’s token counts, success/failure, and identifiers.
- TokenUsageQuery: Query descriptor specifying time range, optional filters, and grouping flags for summaries.
- TokenUsageSummary: Aggregated statistics including counts, totals, and optional breakdowns by AI client type and silicon being.
- ITimeStorage and FileSystemTimeStorage: Time-indexed storage abstraction and file-system-backed implementation with JSON serialization and hierarchical directory layout by timestamp.
- AuditController: REST endpoints for audit summary, trend, and CSV export; integrates with TokenUsageAuditManager and renders human-readable dashboards.
- TokenAuditTool: CLI tool for auditors to retrieve summaries and trends programmatically; supports time ranges and filters.
- AuditLogger: Persists permission decisions to ITimeStorage for broader compliance oversight.

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [AuditLogger.cs:63-141](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L141)

## Architecture Overview
The TokenUsageAuditManager orchestrates the compliance reporting pipeline:
- Recording: On AI request completion, a TokenUsageRecord is created and passed to TokenUsageAuditManager, which persists it via ITimeStorage.
- Querying: Clients (web UI, CLI tool, scheduled jobs) construct TokenUsageQuery and call TokenUsageAuditManager to retrieve records or summaries.
- Summarization: TokenUsageAuditManager builds TokenUsageSummary with optional groupings by AI client type and silicon being.
- Export: AuditController supports CSV export for external review; TokenAuditTool provides programmatic access.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "AuditController"
participant Manager as "TokenUsageAuditManager"
participant Storage as "ITimeStorage/FileSystemTimeStorage"
Client->>Controller : GET /api/audit/summary?timeRange=week&clientType=...
Controller->>Manager : QuerySummary(TokenUsageQuery)
Manager->>Storage : Query<TokenUsageRecordData>(key="token-usage", range)
Storage-->>Manager : List<TimeEntry<TokenUsageRecordData>>
Manager->>Manager : Build TokenUsageSummary
Manager-->>Controller : TokenUsageSummary
Controller-->>Client : JSON summary
Client->>Controller : GET /api/audit/export?timeRange=month&beingId=...
Controller->>Manager : QueryRecords(TokenUsageQuery)
Manager->>Storage : Query<TokenUsageRecordData>(...)
Storage-->>Manager : List<TimeEntry<TokenUsageRecordData>>
Manager-->>Controller : List<TokenUsageRecord>
Controller-->>Client : CSV file
```

**Diagram sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)
- [FileSystemTimeStorage.cs:277-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L337)

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)
- [FileSystemTimeStorage.cs:277-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L337)

## Detailed Component Analysis

### TokenUsageAuditManager Orchestration Layer
TokenUsageAuditManager is the central coordinator for token usage compliance reporting:
- Persistence: Converts TokenUsageRecord to TokenUsageRecordData and writes to ITimeStorage keyed by "token-usage".
- Querying: Reads time-indexed entries and reconstructs TokenUsageRecord instances, applying filters from TokenUsageQuery.
- Summarization: Computes totals and optional groupings by AI client type and silicon being ID.
- Convenience APIs: Provides GetTotalTokensForBeing and GetTotalTokensForAIClientType for quick rollups.

```mermaid
classDiagram
class ITokenUsageAudit {
+Record(record)
+QueryRecords(query) List<TokenUsageRecord>
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
class TokenUsageAuditManager {
-_timeStorage : ITimeStorage
+Record(record)
+QueryRecords(query) List<TokenUsageRecord>
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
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
class TokenUsageQuery {
+Range : IncompleteDate
+BeingId : Guid?
+AIClientType : string?
+GroupByAIClientType : bool
+GroupByBeingId : bool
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
ITokenUsageAudit <|.. TokenUsageAuditManager
TokenUsageAuditManager --> TokenUsageRecord : "reads/writes"
TokenUsageAuditManager --> TokenUsageQuery : "consumes"
TokenUsageAuditManager --> TokenUsageSummary : "produces"
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)

### Data Models and Query Semantics
- TokenUsageRecord: Immutable snapshot of a single AI request with identifiers and token counts.
- TokenUsageQuery: Specifies time range, optional filters, and grouping flags for summaries.
- TokenUsageSummary: Aggregated metrics with optional hierarchical breakdowns.

```mermaid
flowchart TD
Start(["Query Records"]) --> BuildQuery["Build TokenUsageQuery(range, filters)"]
BuildQuery --> Manager["TokenUsageAuditManager.QueryRecords(query)"]
Manager --> Storage["ITimeStorage.Query<TokenUsageRecordData>(key, range)"]
Storage --> Map["Map TimeEntry to TokenUsageRecord"]
Map --> Filter{"Apply filters?"}
Filter --> |Yes| Apply["Filter by BeingId/AIClientType"]
Filter --> |No| Collect["Collect all records"]
Apply --> Collect
Collect --> Return(["Return List<TokenUsageRecord>"])
```

**Diagram sources**
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [ITimeStorage.cs:67-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L67-L77)
- [FileSystemTimeStorage.cs:277-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L337)

**Section sources**
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

### Persistence and Storage
- ITimeStorage defines time-indexed operations with automatic JSON serialization/deserialization.
- FileSystemTimeStorage organizes entries by year/month/day/hour/minute/second, enabling efficient time-range scans and hierarchical queries.

```mermaid
flowchart TD
WriteStart(["Write Record"]) --> Resolve["Resolve timestamp to DateTime"]
Resolve --> Path["Compute file path by year/month/day/hour/minute/second"]
Path --> Ensure["Ensure directory exists"]
Ensure --> Serialize["Serialize record to JSON"]
Serialize --> Append["Append or upsert line in file"]
Append --> Done(["Done"])
ReadStart(["Read Records"]) --> Scan["Scan files under key directory"]
Scan --> Parse["Parse timestamp from path"]
Parse --> Deserialize["Deserialize JSON lines"]
Deserialize --> FilterRange{"Within range?"}
FilterRange --> |Yes| Accumulate["Accumulate TimeEntry<T>"]
FilterRange --> |No| Skip["Skip file"]
Accumulate --> Sort["Sort by timestamp"]
Sort --> Return(["Return List<TimeEntry<T>>"])
```

**Diagram sources**
- [ITimeStorage.cs:27-104](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L104)
- [FileSystemTimeStorage.cs:131-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L131-L337)

**Section sources**
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

### Web Dashboard and Export
- AuditController provides:
  - Summary endpoint returning grouped totals by AI client and silicon being.
  - Trend endpoint aggregating data by hour/day/month/year.
  - Export endpoint generating CSV for external review.
- It constructs TokenUsageQuery from URL parameters and delegates to TokenUsageAuditManager.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant AC as "AuditController"
participant TM as "TokenUsageAuditManager"
Browser->>AC : GET /api/audit/export?timeRange=month&clientType=...
AC->>AC : Build TokenUsageQuery(range, filters)
AC->>TM : QueryRecords(query)
TM-->>AC : List<TokenUsageRecord>
AC->>AC : Build CSV
AC-->>Browser : 200 OK with CSV attachment
```

**Diagram sources**
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

**Section sources**
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)

### CLI Auditing Tool
- TokenAuditTool offers:
  - Summary action: prints totals and breakdowns by AI client and silicon being.
  - Trend action: prints time-series aggregates by hour/day/month.
  - Filters: time_range, client_type, being_id.
- It uses TokenUsageAuditManager similarly to the web controller but returns formatted text results.

**Section sources**
- [TokenAuditTool.cs:77-244](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L244)

### Supporting Audit Trail for Permissions
- AuditLogger persists permission decisions to ITimeStorage under key "audit", enabling correlation with token usage events for comprehensive compliance reporting.
- PermissionManager invokes AuditLogger during decision-making, ensuring all access attempts are traceable.

**Section sources**
- [AuditLogger.cs:63-141](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L141)
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)

## Dependency Analysis
TokenUsageAuditManager depends on:
- ITimeStorage for persistence and querying.
- TokenUsageRecord, TokenUsageQuery, TokenUsageSummary for data modeling.
- LogManager for logging warnings and debug messages.

```mermaid
graph LR
TM["TokenUsageAuditManager"] --> IFace["ITokenUsageAudit"]
TM --> IStore["ITimeStorage"]
TM --> Rec["TokenUsageRecord"]
TM --> Qry["TokenUsageQuery"]
TM --> Sum["TokenUsageSummary"]
TM --> LMgr["LogManager"]
IStore --> FStore["FileSystemTimeStorage"]
```

**Diagram sources**
- [TokenUsageAuditManager.cs:28-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L73)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)

**Section sources**
- [TokenUsageAuditManager.cs:28-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L73)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [LogManager.cs:21-344](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L344)

## Performance Considerations
- Time-indexed storage: FileSystemTimeStorage organizes files by timestamp, enabling efficient range scans and minimizing directory traversal overhead.
- JSON serialization: Single-line JSON per record reduces parsing overhead; upsert logic minimizes redundant writes.
- Query granularity: Using IncompleteDate allows flexible range matching; avoid overly broad ranges to limit scan volume.
- Aggregation cost: Summaries are computed in-memory from query results; pre-filter aggressively to reduce payload sizes.
- Concurrency: Reader-writer locks protect file I/O; keep queries short and avoid long-running write bursts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Records not persisted:
  - Verify ITimeStorage is configured and accessible.
  - Check logs for warnings indicating persistence failures.
- Empty query results:
  - Confirm time range and filters align with data.
  - Ensure the storage key ("token-usage") matches expectations.
- Export returns empty:
  - Validate filters and time range; confirm records exist for the period.
- Permission audit missing:
  - Ensure AuditLogger is backed by ITimeStorage and that the "audit" key is accessible.

**Section sources**
- [TokenUsageAuditManager.cs:44-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L44-L73)
- [AuditLogger.cs:94-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L94-L121)
- [LogManager.cs:158-186](file://src/SiliconLife.Core/Logging/LogManager.cs#L158-L186)

## GDPR and Data Protection
- Data minimization: TokenUsageRecord captures only necessary fields (IDs, token counts, timestamps, success). Avoid storing sensitive personal data alongside audit records.
- Retention and deletion: Use ITimeStorage range operations to delete outdated entries. Implement lifecycle policies aligned with local regulations.
- Access controls: TokenAuditTool is restricted to curators; restrict web endpoints accordingly.
- Right to erasure: Provide mechanisms to locate and delete records by BeingId or SessionId via ITimeStorage range and delete APIs.
- Data transfers: When exporting audit data across borders, ensure appropriate safeguards (e.g., standard contractual clauses) and limit exported datasets to what is necessary for review.

[No sources needed since this section provides general guidance]

## Conclusion
The TokenUsageAuditManager provides a robust, time-indexed audit trail for AI token usage, enabling automated compliance reporting, trend analysis, and export for external review. Combined with the web dashboard and CLI tooling, it supports both operational monitoring and regulatory compliance. Integrating AuditLogger further enriches the audit trail by correlating access decisions with token usage events. For production deployments, pair these capabilities with clear data retention policies, access restrictions, and data protection measures to meet compliance requirements globally.
# Audit & Compliance

<cite>
**Referenced Files in This Document**
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [AuditView.cs](file://src/SiliconLife.Default/Web/Views/AuditView.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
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
This document explains the audit and compliance subsystem for tracking AI token usage and system activity. It focuses on the TokenUsageAuditManager, TokenUsageRecord structures, and TokenUsageQuery mechanisms, along with the ITokenUsageAudit interface, audit logging patterns, and compliance reporting capabilities. It also covers usage analytics, billing tracking, regulatory compliance features, and audit trail maintenance. Practical examples demonstrate implementing custom audits, generating compliance reports, monitoring usage patterns, and integrating with external audit systems. Data privacy considerations, retention policies, and automated compliance reporting for enterprise deployments are addressed.

## Project Structure
The audit and compliance system spans core abstractions, a concrete implementation, web APIs, a CLI tool, and storage infrastructure:
- Core abstractions and implementation: ITokenUsageAudit, TokenUsageAuditManager, TokenUsageRecord, TokenUsageQuery, TokenUsageSummary
- Security audit logging: AuditLogger for permission decisions
- Web integration: AuditController exposing REST endpoints and AuditView rendering dashboards
- CLI tooling: TokenAuditTool for programmatic audit queries
- Service registration and storage: ServiceLocator and Program wiring services and ITimeStorage

```mermaid
graph TB
subgraph "Core Audit"
I["ITokenUsageAudit"]
M["TokenUsageAuditManager"]
R["TokenUsageRecord"]
Q["TokenUsageQuery"]
S["TokenUsageSummary"]
end
subgraph "Security Audit"
AL["AuditLogger"]
end
subgraph "Web Layer"
C["AuditController"]
V["AuditView"]
VM["AuditViewModel"]
end
subgraph "CLI Tool"
TAT["TokenAuditTool"]
end
subgraph "Services"
SL["ServiceLocator"]
PRG["Program"]
end
subgraph "Storage"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
end
I --> M
M --> ITS
M --> R
M --> Q
M --> S
AL --> ITS
C --> I
C --> VM
V --> C
TAT --> I
SL --> I
PRG --> SL
PRG --> ITS
ITS --> FTS
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [AuditView.cs:16-484](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L484)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [ServiceLocator.cs:20-92](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L92)
- [Program.cs:58-109](file://src/SiliconLife.Default/Program.cs#L58-L109)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [AuditView.cs:16-484](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L484)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [ServiceLocator.cs:20-92](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L92)
- [Program.cs:58-109](file://src/SiliconLife.Default/Program.cs#L58-L109)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)
- [FileSystemTimeStorage.cs:26-156](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L156)

## Core Components
- ITokenUsageAudit: Defines the contract for recording and querying token usage events, including raw record retrieval, aggregated summaries, and convenience totals by silicon being or AI client type.
- TokenUsageAuditManager: Concrete implementation backed by ITimeStorage. Persists records and supports time-range queries and multi-dimensional aggregations.
- TokenUsageRecord: Immutable record capturing a single AI request’s token usage, including identifiers, timestamps, counts, session association, and success status.
- TokenUsageQuery: Query parameters specifying time range, optional filters, and grouping flags for breakdowns.
- TokenUsageSummary: Aggregated statistics including counts, totals, and optional breakdowns by AI client type and silicon being.
- AuditLogger: Security audit logger for permission decisions, persisted via ITimeStorage with time-indexed querying support.
- AuditController: Web API endpoints for audit summaries, trends, and exports, plus a dashboard UI.
- TokenAuditTool: CLI tool for programmatic audit queries (summary and trend) with configurable time ranges and filters.
- ServiceLocator and Program: Centralized service registration and lifecycle management, wiring ITimeStorage and TokenUsageAuditManager.

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [ServiceLocator.cs:20-92](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L92)
- [Program.cs:58-109](file://src/SiliconLife.Default/Program.cs#L58-L109)

## Architecture Overview
The audit system is built around a time-indexed storage abstraction enabling efficient temporal queries and persistence. Token usage and permission decisions are persisted separately but consistently using ITimeStorage. Web and CLI consumers query the audit services through standardized interfaces and models.

```mermaid
sequenceDiagram
participant Client as "Client"
participant Controller as "AuditController"
participant Audit as "ITokenUsageAudit"
participant Manager as "TokenUsageAuditManager"
participant Store as "ITimeStorage"
Client->>Controller : GET /api/audit/summary?timeRange=month&clientType=...
Controller->>Audit : QuerySummary(TokenUsageQuery)
Audit->>Manager : QuerySummary(query)
Manager->>Store : Query<TokenUsageRecordData>(key, range)
Store-->>Manager : List<TimeEntry<TokenUsageRecordData>>
Manager->>Manager : BuildSummary(records, groupFlags)
Manager-->>Controller : TokenUsageSummary
Controller-->>Client : JSON summary
```

**Diagram sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:120-146](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L146)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenUsageAuditManager.cs:120-146](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L146)
- [ITimeStorage.cs:22-34](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L34)

## Detailed Component Analysis

### ITokenUsageAudit Interface
Defines the core audit operations:
- Record: Persist a TokenUsageRecord
- QueryRecords: Retrieve raw records within a time range and filters
- QuerySummary: Aggregate statistics with optional breakdowns
- GetTotalTokensForBeing and GetTotalTokensForAIClientType: Convenience totals

```mermaid
classDiagram
class ITokenUsageAudit {
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)

### TokenUsageAuditManager
Concrete implementation managing persistence and aggregation:
- Persists TokenUsageRecordData via ITimeStorage keyed by "token-usage"
- Supports filtering by BeingId and AIClientType
- Builds hierarchical summaries with optional groupings

```mermaid
classDiagram
class TokenUsageAuditManager {
-ILogger _logger
-ITimeStorage _timeStorage
-const string StorageKey
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
-BuildSummary(records, groupByAIClientType, groupByBeingId) TokenUsageSummary
}
class TokenUsageRecordData {
+Guid Id
+Guid BeingId
+string AIClientType
+int PromptTokens
+int CompletionTokens
+int TotalTokens
+Guid SessionId
+bool Success
}
TokenUsageAuditManager --> TokenUsageRecordData : "persists"
```

**Diagram sources**
- [TokenUsageAuditManager.cs:16-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L16-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)

**Section sources**
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

### TokenUsageRecord
Immutable record of a single AI request’s token usage:
- Captures identifiers, timestamps, token counts, session association, and success

```mermaid
classDiagram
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
```

**Diagram sources**
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)

**Section sources**
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)

### TokenUsageQuery and TokenUsageSummary
- TokenUsageQuery: Specifies time range, optional filters, and grouping flags
- TokenUsageSummary: Aggregated metrics with optional breakdowns

```mermaid
classDiagram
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
TokenUsageAuditManager --> TokenUsageQuery : "consumes"
TokenUsageAuditManager --> TokenUsageSummary : "produces"
```

**Diagram sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [TokenUsageAuditManager.cs:148-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L148-L185)

**Section sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [TokenUsageAuditManager.cs:148-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L148-L185)

### AuditLogger (Security Audit)
Logs permission decisions with persistence via ITimeStorage:
- Stores AuditEntryData under key "audit"
- Supports querying by time range

```mermaid
classDiagram
class AuditLogger {
-ILogger _logger
-ITimeStorage _timeStorage
-const string AuditKey
+Log(callerId, permissionType, resource, result, reason)
+Query(range) AuditEntry[]
}
class AuditEntryData {
+Guid CallerId
+PermissionType PermissionType
+string Resource
+PermissionResult Result
+string Reason
}
AuditLogger --> AuditEntryData : "persists"
```

**Diagram sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

**Section sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

### Web Integration: AuditController and AuditView
- AuditController exposes:
  - GET /api/audit/summary: Aggregated stats with breakdowns
  - GET /api/audit/trend: Time-series data grouped by time window
  - GET /api/audit/export: CSV export of raw records
- AuditView renders a dashboard with filters, time range buttons, and a trend chart

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant View as "AuditView"
participant Controller as "AuditController"
participant Audit as "ITokenUsageAudit"
Browser->>View : Load /audit
View-->>Browser : HTML + JS
Browser->>Controller : GET /api/audit/summary?timeRange=month&clientType=&beingId=
Controller->>Audit : QuerySummary(query)
Audit-->>Controller : TokenUsageSummary
Controller-->>Browser : JSON {requestCount,totalPromptTokens,...,byClient,byBeing}
Browser->>Controller : GET /api/audit/trend?timeRange=month
Controller->>Audit : QueryRecords(query)
Audit-->>Controller : List<TokenUsageRecord>
Controller-->>Browser : JSON {points, beings}
```

**Diagram sources**
- [AuditController.cs:60-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L235)
- [AuditView.cs:16-484](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L484)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)

**Section sources**
- [AuditController.cs:60-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L235)
- [AuditView.cs:16-484](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L484)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)

### CLI Tool: TokenAuditTool
Provides programmatic access to audit data:
- Actions: summary, trend
- Filters: time_range, being_id, client_type
- Outputs human-readable summaries and time-series data

```mermaid
flowchart TD
Start(["Tool Execute"]) --> CheckAction["Check 'action' parameter"]
CheckAction --> |summary| BuildSummaryQuery["Build TokenUsageQuery<br/>with group flags"]
CheckAction --> |trend| BuildTrendQuery["Build TokenUsageQuery<br/>without group flags"]
BuildSummaryQuery --> QuerySummary["audit.QuerySummary(query)"]
BuildTrendQuery --> QueryRecords["audit.QueryRecords(query)"]
QuerySummary --> FormatSummary["Format summary text"]
QueryRecords --> GroupTrend["Group by time window"]
GroupTrend --> FormatTrend["Format trend text"]
FormatSummary --> End(["Return ToolResult"])
FormatTrend --> End
```

**Diagram sources**
- [TokenAuditTool.cs:77-244](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L244)

**Section sources**
- [TokenAuditTool.cs:77-244](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L77-L244)

### Service Registration and Storage
- Program initializes ITimeStorage for audit and token-usage directories and registers TokenUsageAuditManager
- ServiceLocator exposes TokenUsageAudit and TokenUsageAuditManager for consumers

```mermaid
sequenceDiagram
participant Program as "Program"
participant SL as "ServiceLocator"
participant Store as "ITimeStorage"
participant Manager as "TokenUsageAuditManager"
Program->>Store : new FileSystemTimeStorage(...)
Program->>Manager : new TokenUsageAuditManager(store)
Program->>SL : Register(manager)
SL-->>Program : TokenUsageAudit = manager
```

**Diagram sources**
- [Program.cs:58-109](file://src/SiliconLife.Default/Program.cs#L58-L109)
- [ServiceLocator.cs:55-58](file://src/SiliconLife.Core/ServiceLocator.cs#L55-L58)

**Section sources**
- [Program.cs:58-109](file://src/SiliconLife.Default/Program.cs#L58-L109)
- [ServiceLocator.cs:55-58](file://src/SiliconLife.Core/ServiceLocator.cs#L55-L58)

## Dependency Analysis
- TokenUsageAuditManager depends on ITimeStorage for persistence and uses a dedicated storage key for token usage data
- AuditController depends on ITokenUsageAudit and SiliconBeingManager for name resolution
- TokenAuditTool depends on ITokenUsageAudit and ServiceLocator for runtime access
- AuditLogger persists permission decisions to a separate time-indexed store
- ServiceLocator centralizes service discovery and registration

```mermaid
graph LR
Controller["AuditController"] --> Audit["ITokenUsageAudit"]
Tool["TokenAuditTool"] --> Audit
Manager["TokenUsageAuditManager"] --> Store["ITimeStorage"]
Logger["AuditLogger"] --> Store
Locator["ServiceLocator"] --> Audit
Program["Program"] --> Locator
Program --> Store
```

**Diagram sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [TokenAuditTool.cs:96-114](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L114)
- [TokenUsageAuditManager.cs:30-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L30-L41)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [ServiceLocator.cs:55-58](file://src/SiliconLife.Core/ServiceLocator.cs#L55-L58)
- [Program.cs:165-169](file://src/SiliconLife.Default/Program.cs#L165-L169)

**Section sources**
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [TokenAuditTool.cs:96-114](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L114)
- [TokenUsageAuditManager.cs:30-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L30-L41)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [ServiceLocator.cs:55-58](file://src/SiliconLife.Core/ServiceLocator.cs#L55-L58)
- [Program.cs:165-169](file://src/SiliconLife.Default/Program.cs#L165-L169)

## Performance Considerations
- Time-indexed storage enables efficient range scans and reduces I/O overhead for temporal queries
- Aggregation is computed in-memory after fetching records; for large datasets, consider:
  - Narrowing time ranges and filters early
  - Using grouping flags judiciously to avoid excessive breakdown computation
  - Offloading heavy computations to background tasks or batch jobs
- Persistence failures are logged and do not crash the system; ensure storage health and disk space monitoring

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No audit data returned
  - Verify ITimeStorage availability and correct base directories for audit and token-usage
  - Confirm TokenUsageAuditManager is registered and reachable via ServiceLocator
- Export yields empty data
  - Check time range parameters and filters; ensure records exist within the selected period
- Web dashboard shows no trend data
  - Validate time range selection and confirm that records exist for the chosen period
- Permission audit logs missing
  - Ensure AuditLogger is constructed with ITimeStorage and that the audit store is initialized

**Section sources**
- [Program.cs:64-71](file://src/SiliconLife.Default/Program.cs#L64-L71)
- [ServiceLocator.cs:55-58](file://src/SiliconLife.Core/ServiceLocator.cs#L55-L58)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [AuditLogger.cs:94-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L94-L121)

## Conclusion
The audit and compliance system provides robust, time-indexed tracking of AI token usage and permission decisions. Through ITokenUsageAudit, TokenUsageAuditManager, and supporting models, it enables usage analytics, billing tracking, and compliance reporting. The web and CLI integrations offer flexible querying and visualization, while service registration ensures seamless deployment. Enterprise-grade features such as retention policies, privacy controls, and automated reporting can be integrated by extending storage and query layers.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Implementing custom audits
  - Extend TokenUsageAuditManager to add domain-specific fields in TokenUsageRecordData and adjust aggregation logic
  - Register a custom ITokenUsageAudit implementation via ServiceLocator for specialized backends

- Generating compliance reports
  - Use AuditController GET /api/audit/summary to obtain totals and breakdowns
  - Export CSV via GET /api/audit/export for external systems

- Monitoring usage patterns
  - Use GET /api/audit/trend with time_range parameters (today, week, month, year)
  - Visualize trends in the AuditView dashboard

- Integrating with external audit systems
  - Persist audit logs to external ITimeStorage implementations
  - Use TokenAuditTool for scheduled CLI-based reporting

- Data privacy and retention
  - Configure ITimeStorage directories per tenant or environment
  - Implement retention policies by pruning old time slices in storage providers

- Automated compliance reporting
  - Schedule TokenAuditTool executions to produce periodic summaries and trends
  - Stream audit data to SIEM or log aggregation platforms via storage adapters

[No sources needed since this section provides general guidance]
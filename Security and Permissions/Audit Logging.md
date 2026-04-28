# Audit Logging

<cite>
**Referenced Files in This Document**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [AuditView.cs](file://src/SiliconLife.Default/Web/Views/AuditView.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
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
This document describes the audit logging system that tracks security events and AI token usage across Silicon Life Collective. It covers:
- AuditLogger for permission decisions and its integration with the permission system
- Token usage tracking via TokenUsageAuditManager and supporting data models
- Audit trail generation, querying, and visualization through web APIs and tools
- Event types, logging formats, and retention via time-indexed storage
- Compliance reporting, security monitoring, and troubleshooting guidance

## Project Structure
The audit system spans core security and audit modules, a web controller for dashboards and exports, and a CLI-like tool for administrators.

```mermaid
graph TB
subgraph "Security"
PM["PermissionManager"]
AL["AuditLogger"]
PT["PermissionType"]
PR["PermissionResult"]
DPC["DefaultPermissionCallback"]
end
subgraph "Audit Core"
ITUA["ITokenUsageAudit"]
TUAM["TokenUsageAuditManager"]
TUR["TokenUsageRecord"]
TUQ["TokenUsageQuery"]
TUS["TokenUsageSummary"]
end
subgraph "Web"
AC["AuditController"]
AV["AuditView"]
AVM["AuditViewModel"]
end
subgraph "Tools"
TAT["TokenAuditTool"]
end
PM --> AL
PM --> DPC
AC --> TUAM
AC --> AVM
AV --> AC
TAT --> TUAM
TUAM --> ITUA
TUAM --> TUR
TUAM --> TUQ
TUAM --> TUS
```

**Diagram sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [DefaultPermissionCallback.cs:25-676](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L676)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [AuditView.cs:18-486](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L486)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L26-L397)

**Section sources**
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L26-L397)

## Core Components
- AuditLogger: Persists permission decision logs to time-indexed storage and prints console entries for immediate visibility.
- PermissionManager: Central permission gatekeeper that invokes AuditLogger for every decision.
- TokenUsageAuditManager: Records and aggregates AI token usage events with time-range queries and breakdowns.
- Web AuditController: Exposes JSON endpoints for summaries, trends, and CSV exports; renders the audit UI.
- TokenAuditTool: CLI-like tool for administrators to query token usage summaries and trends.

**Section sources**
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [PermissionManager.cs:127-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L235)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditController.cs:60-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L427)
- [TokenAuditTool.cs:96-246](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L96-L246)

## Architecture Overview
The audit system integrates tightly with the permission system and AI token accounting. Permission decisions are audited automatically, while AI token usage is tracked separately but queried through the same time-indexed storage abstraction.

```mermaid
sequenceDiagram
participant Being as "Silicon Being"
participant PM as "PermissionManager"
participant AL as "AuditLogger"
participant TS as "ITimeStorage"
Being->>PM : "CheckPermission(callerId, type, resource)"
PM->>PM : "Evaluate via cache/callback/global ACL"
alt Decision made
PM->>AL : "Log(callerId, type, resource, result, reason)"
AL->>TS : "Write audit entry"
AL-->>PM : "Console output"
else AskUser
PM->>PM : "Delegate to ask handler or ACL"
PM->>AL : "Log final result"
AL->>TS : "Write audit entry"
AL-->>PM : "Console output"
end
```

**Diagram sources**
- [PermissionManager.cs:127-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L235)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [PermissionManager.cs:127-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L235)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### AuditLogger
- Purpose: Persist permission decision logs to time-indexed storage keyed by audit entries and print human-readable console entries.
- Persistence: Writes to a dedicated storage key; if unavailable, logs warnings and continues.
- Query: Supports time-range queries against the same storage key.
- Logging format: Console output includes decision, permission type, resource, and reason; persisted data includes caller identity, permission type, resource, result, and reason.

```mermaid
classDiagram
class AuditLogger {
-ILogger _logger
-ITimeStorage _timeStorage
-string AuditKey
+AuditLogger()
+AuditLogger(ITimeStorage)
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
class AuditEntry {
+Timestamp IncompleteDate
+CallerId Guid
+PermissionType PermissionType
+Resource string
+Result PermissionResult
+Reason string
}
class AuditEntryData {
+CallerId Guid
+PermissionType PermissionType
+Resource string
+Result PermissionResult
+Reason string
}
AuditLogger --> AuditEntry : "creates"
AuditLogger --> AuditEntryData : "persists"
```

**Diagram sources**
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

**Section sources**
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)

### TokenUsageAuditManager
- Purpose: Record and aggregate AI token usage events with time-range filtering and multi-dimensional breakdowns.
- Persistence: Uses time-indexed storage keyed by token usage entries; logs warnings on failures.
- Querying: Supports raw record queries and summary aggregation with optional grouping by AI client type and silicon being.
- Summary: Computes counts, totals, and breakdowns; exposes convenience getters for totals by being or client type.

```mermaid
classDiagram
class ITokenUsageAudit {
<<interface>>
+Record(record) void
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
class TokenUsageAuditManager {
-ILogger _logger
-ITimeStorage _timeStorage
-string StorageKey
+TokenUsageAuditManager()
+TokenUsageAuditManager(ITimeStorage)
+Record(record) void
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
class TokenUsageRecord {
+Id Guid
+Timestamp IncompleteDate
+BeingId Guid
+AIClientType string
+PromptTokens int
+CompletionTokens int
+TotalTokens int
+SessionId Guid
+Success bool
}
class TokenUsageQuery {
+Range IncompleteDate
+BeingId Guid?
+AIClientType string?
+GroupByAIClientType bool
+GroupByBeingId bool
}
class TokenUsageSummary {
+RequestCount int
+SuccessCount int
+FailureCount int
+TotalPromptTokens long
+TotalCompletionTokens long
+TotalTokens long
+ByAIClientType Dictionary~string, TokenUsageSummary~
+ByBeingId Dictionary~Guid, TokenUsageSummary~
}
TokenUsageAuditManager ..|> ITokenUsageAudit
TokenUsageAuditManager --> TokenUsageRecord : "reads/writes"
TokenUsageAuditManager --> TokenUsageQuery : "consumes"
TokenUsageAuditManager --> TokenUsageSummary : "produces"
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

### Web Audit Dashboard and API
- Routes: Index page, summary endpoint, trend endpoint, and export endpoint.
- Summary: Aggregates request counts, success/failure, and token totals; supports grouping by AI client type and silicon being.
- Trends: Groups data by hour (today/week), day (month), or month (year) depending on selected range.
- Export: Produces CSV of raw token usage records for external analysis.
- UI: Renders statistics, filters, time range buttons, and an interactive SVG chart.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant AC as "AuditController"
participant TUAM as "TokenUsageAuditManager"
participant TS as "ITimeStorage"
Browser->>AC : "GET /api/audit/summary?timeRange=..."
AC->>TUAM : "QuerySummary(TokenUsageQuery)"
TUAM->>TS : "Query records for range"
TS-->>TUAM : "List<TimeEntry<TokenUsageRecordData>>"
TUAM-->>AC : "TokenUsageSummary"
AC-->>Browser : "JSON {requestCount,totalPromptTokens,...}"
Browser->>AC : "GET /api/audit/trend?timeRange=..."
AC->>TUAM : "QueryRecords(TokenUsageQuery)"
TUAM->>TS : "Query records for range"
TS-->>TUAM : "List<TokenUsageRecord>"
TUAM-->>AC : "List<TokenUsageRecord>"
AC-->>Browser : "JSON {points, beings}"
Browser->>AC : "GET /api/audit/export?timeRange=..."
AC->>TUAM : "QueryRecords(TokenUsageQuery)"
TUAM->>TS : "Query records for range"
TS-->>TUAM : "List<TokenUsageRecord>"
TUAM-->>AC : "List<TokenUsageRecord>"
AC-->>Browser : "CSV download"
```

**Diagram sources**
- [AuditController.cs:60-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L427)
- [TokenUsageAuditManager.cs:75-146](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L146)

**Section sources**
- [AuditController.cs:60-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L427)
- [AuditView.cs:18-486](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L18-L486)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)

### TokenAuditTool (Administrator CLI)
- Access: Restricted to Silicon Curator.
- Actions:
  - summary: Returns aggregated statistics grouped by AI client type and silicon being.
  - trend: Returns time-series data grouped by hour (today/week), day (month), or month (year).
- Filters: time_range, being_id (GUID), client_type.

```mermaid
flowchart TD
Start(["Tool Execute"]) --> Parse["Parse parameters<br/>action, time_range, being_id, client_type"]
Parse --> Action{"Action?"}
Action --> |summary| BuildQueryS["Build TokenUsageQuery<br/>with filters + group by"]
Action --> |trend| BuildQueryT["Build TokenUsageQuery<br/>without group by"]
BuildQueryS --> CallS["QuerySummary()"]
BuildQueryT --> CallT["QueryRecords()"]
CallS --> FormatS["Format summary report"]
CallT --> Group["Group by time range"]
Group --> FormatT["Format trend report"]
FormatS --> Done(["Return ToolResult"])
FormatT --> Done
```

**Diagram sources**
- [TokenAuditTool.cs:79-246](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L79-L246)

**Section sources**
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L26-L397)

### Permission System Integration
- PermissionManager evaluates permissions via cache, callback, and global ACL, then audits the final decision.
- DefaultPermissionCallback defines allow/deny/ask rules for network, command-line, and file access.
- AuditLogger receives the caller identity, permission type, resource, result, and reason for persistence and console output.

```mermaid
classDiagram
class PermissionManager {
-SiliconBeingBase _owner
-UserFrequencyCache _frequencyCache
-GlobalACL _globalAcl
-IPermissionCallback _callback
-IPermissionAskHandler _askHandler
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
#AuditLog(callerId, type, resource, result, reason) void
}
class DefaultPermissionCallback {
+Evaluate(callerId, type, resource) PermissionResult
}
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
}
PermissionManager --> DefaultPermissionCallback : "uses"
PermissionManager --> AuditLogger : "audits"
```

**Diagram sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [DefaultPermissionCallback.cs:25-676](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L676)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)

**Section sources**
- [PermissionManager.cs:127-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L235)
- [DefaultPermissionCallback.cs:44-676](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L676)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on AuditLogger for audit writes and on DefaultPermissionCallback for evaluation rules.
  - TokenUsageAuditManager depends on ITimeStorage for persistence and on TokenUsageRecord/TokenUsageQuery/TokenUsageSummary for data modeling.
  - Web AuditController depends on TokenUsageAuditManager and SiliconBeingManager for rendering and labeling.
  - TokenAuditTool depends on TokenUsageAuditManager for programmatic queries.
- Cohesion:
  - AuditLogger and PermissionManager form a cohesive security audit pair.
  - TokenUsageAuditManager encapsulates persistence, querying, and aggregation logic.
- External dependencies:
  - ITimeStorage provides time-indexed storage abstraction for both audit trails and token usage logs.

```mermaid
graph LR
PM["PermissionManager"] --> AL["AuditLogger"]
PM --> DPC["DefaultPermissionCallback"]
TUAM["TokenUsageAuditManager"] --> ITUA["ITokenUsageAudit"]
TUAM --> TUR["TokenUsageRecord"]
TUAM --> TUQ["TokenUsageQuery"]
TUAM --> TUS["TokenUsageSummary"]
AC["AuditController"] --> TUAM
TAT["TokenAuditTool"] --> TUAM
```

**Diagram sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [DefaultPermissionCallback.cs:25-676](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L676)
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L26-L397)

**Section sources**
- [PermissionManager.cs:127-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L235)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L26-L397)

## Performance Considerations
- Time-indexed storage: Both audit trails and token usage leverage time-indexed storage, enabling efficient range scans and reducing overhead for time-bound queries.
- Aggregation cost: Summary aggregation builds dictionaries and performs multiple passes; avoid excessive grouping for very large ranges.
- UI grouping: The web controller computes weekly trends by re-querying monthly data and filtering in memory; consider server-side grouping for heavy workloads.
- Logging verbosity: Console output is lightweight; persistent writes are guarded with try/catch and logged warnings to prevent audit failures from impacting core operations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Audit entries not persisted:
  - Symptom: Warnings logged during audit or token usage recording.
  - Cause: ITimeStorage not configured or unavailable.
  - Resolution: Ensure ITimeStorage is provided to AuditLogger and TokenUsageAuditManager constructors.
- Empty or partial audit data:
  - Symptom: Query returns empty lists.
  - Causes: Incorrect time range, missing filters, or storage corruption.
  - Resolution: Verify time range construction and filters; confirm storage connectivity.
- Permission decisions not audited:
  - Symptom: Missing audit entries after permission checks.
  - Causes: AuditLogger not injected or disabled.
  - Resolution: Confirm ServiceLocator provides AuditLogger and that PermissionManager’s AuditLog is invoked.
- Export yields no data:
  - Symptom: Empty CSV or 204 response.
  - Resolution: Check time range and filters; ensure TokenUsageAuditManager is available.

**Section sources**
- [AuditLogger.cs:98-118](file://src/SiliconLife.Core/Security/AuditLogger.cs#L98-L118)
- [TokenUsageAuditManager.cs:45-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L73)
- [AuditController.cs:392-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L392-L427)

## Conclusion
The audit logging system provides robust, time-indexed tracking of both permission decisions and AI token usage. It integrates seamlessly with the permission system and offers flexible querying, aggregation, and visualization through web APIs and a CLI tool. Proper configuration of time-indexed storage and adherence to recommended query patterns ensure reliable, secure, and compliant audit operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Audit Event Types and Formats
- Permission audit entries:
  - Fields: Timestamp, CallerId, PermissionType, Resource, Result, Reason.
  - Format: Console output includes decision, type, resource, and reason; persisted data mirrors these fields.
- Token usage records:
  - Fields: Timestamp, BeingId, AIClientType, PromptTokens, CompletionTokens, TotalTokens, SessionId, Success.
  - Aggregation: Summary includes counts, totals, and optional breakdowns by AI client type and silicon being.

**Section sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

### Query Mechanisms and Filters
- Token usage queries support:
  - Time range filtering via IncompleteDate.
  - Optional filters: BeingId, AIClientType.
  - Grouping flags: GroupByAIClientType, GroupByBeingId.
- Web endpoints:
  - Summary: Aggregated stats with optional breakdowns.
  - Trend: Time-series grouped by today/week/month/year.
  - Export: CSV of raw records.

**Section sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [AuditController.cs:60-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L427)

### Practical Examples
- Configure audit persistence:
  - Provide ITimeStorage to AuditLogger and TokenUsageAuditManager constructors.
- Compliance reporting:
  - Use TokenAuditTool summary to generate period-based reports grouped by AI client and silicon being.
- Security monitoring:
  - Monitor permission audit entries for repeated AskUser decisions or Denied patterns indicating policy conflicts.
- Performance metrics:
  - Track token usage trends to identify spikes and optimize AI client configurations.

[No sources needed since this section provides general guidance]

### Security Considerations
- Integrity: Time-indexed storage ensures chronological ordering; consider backup and immutable archival for long-term retention.
- Access control: TokenAuditTool is restricted to Silicon Curator; ensure proper role enforcement.
- Logging hygiene: Avoid logging sensitive data in reasons; keep reasons informative yet non-sensitive.

[No sources needed since this section provides general guidance]
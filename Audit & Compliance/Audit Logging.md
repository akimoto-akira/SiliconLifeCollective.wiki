# Audit Logging

<cite>
**Referenced Files in This Document**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [AuditView.cs](file://src/SiliconLife.Default/Web/Views/AuditView.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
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
This document describes the audit logging infrastructure responsible for maintaining compliance trails of security events, permission requests, and system activities. It explains the AuditLogger implementation, log entry structures, severity levels, and categorization of audit events. It also covers integration with the broader logging framework and storage backends, configuration of audit policies, retention and reporting, real-time monitoring, alerting, SIEM integration, privacy and secure handling, and operational best practices.

## Project Structure
The audit logging system spans several modules:
- Security: permission checks and audit logging triggers
- Storage: time-indexed persistence for audit and token usage
- Logging: generic logging framework with severity levels
- Web: audit UI and APIs for querying, trending, and exporting
- Application bootstrap: wiring of storage and audit components

```mermaid
graph TB
subgraph "Security"
PM["PermissionManager"]
AL["AuditLogger"]
end
subgraph "Storage"
ITS["ITimeStorage"]
end
subgraph "Logging"
LG["ILogger"]
LE["LogEntry"]
LL["LogLevel"]
end
subgraph "Web"
AC["AuditController"]
AV["AuditView"]
AM["AuditViewModel"]
end
subgraph "App Bootstrap"
PRG["Program"]
end
PM --> AL
AL --> ITS
AL --> LG
AC --> AM
AC --> AV
PRG --> AL
PRG --> ITS
```

**Diagram sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [PermissionManager.cs:127-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L188)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [AuditView.cs:16-86](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L86)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)
- [Program.cs:64-72](file://src/SiliconLife.Default/Program.cs#L64-L72)

**Section sources**
- [Program.cs:57-72](file://src/SiliconLife.Default/Program.cs#L57-L72)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [AuditController.cs:18-49](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L49)
- [AuditView.cs:16-86](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L86)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)

## Core Components
- AuditLogger: central component that records permission decisions with timestamps and persists them to time-indexed storage. It emits console output and logs via the shared logging framework.
- PermissionManager: orchestrates permission checks and invokes AuditLogger for each decision, enabling policy-driven audit trails.
- ITimeStorage: time-indexed storage abstraction enabling writes, reads, queries, counts, deletes, and keyword search across time ranges.
- TokenUsageAuditManager: similar time-indexed auditing for token usage events (separate from permission audits).
- Web AuditController and views: expose audit summaries, trends, and exports for dashboards and compliance reporting.
- Program bootstrap: wires AuditLogger and TokenUsageAuditManager with dedicated time storages.

Key responsibilities:
- Audit trail capture: timestamped, structured records of permission decisions
- Persistence: durable, time-sorted storage for querying and reporting
- Compliance: categorized events, reasons, and resource paths for auditors
- Observability: console and internal logs for real-time monitoring
- Reporting: web APIs for summaries, trends, and CSV exports

**Section sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)
- [PermissionManager.cs:127-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L188)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [Program.cs:64-72](file://src/SiliconLife.Default/Program.cs#L64-L72)

## Architecture Overview
The audit pipeline captures permission decisions, persists them, and exposes them through a web dashboard and APIs.

```mermaid
sequenceDiagram
participant Caller as "Caller (SiliconBeing)"
participant PM as "PermissionManager"
participant AL as "AuditLogger"
participant ITS as "ITimeStorage"
participant LG as "ILogger"
Caller->>PM : "CheckPermission(callerId, permissionType, resource)"
PM->>PM : "Evaluate cache/callback/global ACL"
PM->>AL : "AuditLog(callerId, permissionType, resource, result, reason)"
AL->>ITS : "Write(key='audit', timestamp, data)"
AL->>LG : "Debug(\"Audit logged...\")"
AL-->>PM : "Console output"
PM-->>Caller : "Allowed/Denied"
```

**Diagram sources**
- [PermissionManager.cs:127-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L188)
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)
- [ITimeStorage.cs:27-32](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L27-L32)
- [ILogger.cs:34-53](file://src/SiliconLife.Core/Logging/ILogger.cs#L34-L53)

## Detailed Component Analysis

### AuditLogger
Responsibilities:
- Accepts permission decisions and constructs an audit entry with timestamp, caller ID, permission type, resource, result, and reason.
- Persists entries to ITimeStorage keyed by "audit".
- Emits console output and internal debug logs.
- Provides query capability over time ranges.

Data structures:
- AuditEntry: immutable audit record for presentation and querying.
- AuditEntryData: serializable DTO for persistence.

Error handling:
- Attempts to persist; on failure, logs a warning and continues.

Operational notes:
- When constructed without ITimeStorage, acts as in-memory logger for testing.
- Query method returns empty list if storage is unavailable.

**Section sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [AuditLogger.cs:50-57](file://src/SiliconLife.Core/Security/AuditLogger.cs#L50-L57)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)
- [AuditLogger.cs:128-161](file://src/SiliconLife.Core/Security/AuditLogger.cs#L128-L161)

### PermissionManager and Audit Integration
- PermissionManager evaluates decisions across cache, callback, and global ACL.
- On each decision, it invokes AuditLog, which delegates to AuditLogger via ServiceLocator.
- This ensures all permission decisions are audited consistently.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Cache["Check UserFrequencyCache"]
Cache --> CacheHit{"Cached?"}
CacheHit --> |Yes| AuditCache["AuditLog: cache hit"]
CacheHit --> |No| Callback["Evaluate IPermissionCallback"]
Callback --> AskUser{"Result == AskUser?"}
AskUser --> |No| AuditCallback["AuditLog: callback result"]
AskUser --> |Yes| Curator{"IsCurator?"}
Curator --> |Yes| AskUserDecision["Ask IM handler"]
AskUserDecision --> RecordCache["Record in UserFrequencyCache"]
RecordCache --> AuditUser["AuditLog: user decision"]
Curator --> |No| GlobalACL["Query GlobalACL"]
GlobalACL --> ACLHit{"ACL matched?"}
ACLHit --> |Yes| AuditACL["AuditLog: ACL decision"]
ACLHit --> |No| AuditDeny["AuditLog: default deny"]
AuditCache --> Return(["Return Allowed/Denied"])
AuditCallback --> Return
AuditUser --> Return
AuditACL --> Return
AuditDeny --> Return
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)

**Section sources**
- [PermissionManager.cs:127-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L188)

### ITimeStorage and Persistence
- Provides typed Write/Read/Exists/Delete plus Query and Count over time ranges.
- Supports wildcard semantics via IncompleteDate for flexible time queries.
- TokenUsageAuditManager demonstrates a similar pattern for token usage events.

```mermaid
classDiagram
class ITimeStorage {
+Write~T~(key, timestamp, data) void
+Read~T~(key, timestamp) T?
+Exists(key, timestamp) bool
+Delete(key, timestamp) void
+Query~T~(key, range) TimeEntry[]T~~
+Count(key, range) int
+Search~T~(key, keyword, maxCount) TimeEntry[]T~~
}
class TokenUsageAuditManager {
-_timeStorage ITimeStorage
+Record(record) void
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
}
class AuditLogger {
-_timeStorage ITimeStorage
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
AuditLogger --> ITimeStorage : "writes 'audit' key"
TokenUsageAuditManager --> ITimeStorage : "writes 'token-usage' key"
```

**Diagram sources**
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

**Section sources**
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

### Web Audit Dashboard and APIs
- AuditController exposes:
  - GET /api/audit/summary: aggregated stats and breakdowns
  - GET /api/audit/trend: time-series data grouped by day/month/hour/year/week
  - GET /api/audit/export: CSV export of raw records
- AuditView renders a dashboard with filters, time range buttons, charts, and export action.
- AuditViewModel carries UI model data.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant AC as "AuditController"
participant TUA as "TokenUsageAuditManager"
participant ITS as "ITimeStorage"
Browser->>AC : "GET /api/audit/summary?timeRange=month&clientType=&beingId="
AC->>TUA : "QuerySummary(TokenUsageQuery)"
TUA->>ITS : "Query('token-usage', range)"
ITS-->>TUA : "List<TimeEntry<TokenUsageRecordData>>"
TUA-->>AC : "TokenUsageSummary"
AC-->>Browser : "JSON summary"
Browser->>AC : "GET /api/audit/trend?timeRange=week&..."
AC->>TUA : "QueryRecords(TokenUsageQuery)"
TUA->>ITS : "Query('token-usage', range)"
ITS-->>TUA : "List<TimeEntry<TokenUsageRecordData>>"
TUA-->>AC : "List<TokenUsageRecord>"
AC-->>Browser : "JSON trend points"
Browser->>AC : "GET /api/audit/export?timeRange=month&..."
AC->>TUA : "QueryRecords(TokenUsageQuery)"
TUA->>ITS : "Query('token-usage', range)"
ITS-->>TUA : "List<TimeEntry<TokenUsageRecordData>>"
TUA-->>AC : "List<TokenUsageRecord>"
AC-->>Browser : "CSV attachment"
```

**Diagram sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [AuditView.cs:16-86](file://src/SiliconLife.Default/Web/Views/AuditView.cs#L16-L86)
- [AuditViewModel.cs:14-26](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L26)

### Token Usage Audit Manager
- Records token usage events with metadata (prompt/completion/total tokens, session, success).
- Supports querying and summarizing with grouping by client type and being ID.
- Uses a separate storage key "token-usage".

**Section sources**
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)

## Dependency Analysis
- AuditLogger depends on:
  - ITimeStorage for persistence
  - ILogger for internal logging
  - Console for human-readable output
- PermissionManager depends on:
  - AuditLogger via ServiceLocator for audit logging
  - UserFrequencyCache, IPermissionCallback, IPermissionAskHandler, GlobalACL for decision-making
- Web AuditController depends on:
  - TokenUsageAuditManager for data
  - ServiceLocator for DI resolution
  - AuditView and AuditViewModel for rendering

```mermaid
graph LR
PM["PermissionManager"] --> AL["AuditLogger"]
AL --> ITS["ITimeStorage"]
AL --> LG["ILogger"]
AC["AuditController"] --> TUA["TokenUsageAuditManager"]
TUA --> ITS
PRG["Program"] --> AL
PRG --> TUA
```

**Diagram sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [AuditController.cs:18-30](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L30)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [Program.cs:64-72](file://src/SiliconLife.Default/Program.cs#L64-L72)

**Section sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [ITimeStorage.cs:22-127](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L127)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)
- [AuditController.cs:18-30](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L30)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [Program.cs:64-72](file://src/SiliconLife.Default/Program.cs#L64-L72)

## Performance Considerations
- Time-indexed storage enables efficient range scans and aggregation.
- Query methods return lists; consider pagination or streaming for large datasets.
- Token usage summaries compute aggregates over retrieved records; pre-aggregation or indexing may be considered for very large volumes.
- Console output is synchronous; in high-throughput scenarios, consider buffering or asynchronous sinks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Audit entries not persisted:
  - Verify ITimeStorage is configured and accessible.
  - Check for exceptions caught and logged as warnings during Write operations.
- Empty audit queries:
  - Confirm the correct key ("audit") and time range semantics using IncompleteDate.
- Web dashboard shows no data:
  - Ensure TokenUsageAuditManager is wired and storage is initialized.
  - Validate time range parameters and filters.
- Internal logging:
  - Use ILogger.MinimumLevel to adjust verbosity.
  - Review LogEntry formatting and categories for diagnostics.

**Section sources**
- [AuditLogger.cs:97-117](file://src/SiliconLife.Core/Security/AuditLogger.cs#L97-L117)
- [AuditLogger.cs:135-160](file://src/SiliconLife.Core/Security/AuditLogger.cs#L135-L160)
- [ILogger.cs:26-30](file://src/SiliconLife.Core/Logging/ILogger.cs#L26-L30)
- [LogEntry.cs:49-61](file://src/SiliconLife.Core/Logging/LogEntry.cs#L49-L61)

## Conclusion
The audit logging infrastructure provides a robust, time-indexed audit trail for permission decisions and token usage events. It integrates tightly with the permission system, storage layer, and web dashboard to support compliance, monitoring, and reporting. With configurable storage backends and structured logging, it supports enterprise-grade security observability and auditability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Log Entry Structures and Severity Levels
- LogEntry: timestamped, categorized messages with optional exception payloads.
- LogLevel: ordered severity levels from Trace to Critical, enabling filtering and routing.

**Section sources**
- [LogEntry.cs:19-74](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L74)
- [LogLevel.cs:19-61](file://src/SiliconLife.Core/Logging/LogLevel.cs#L19-L61)
- [ILogger.cs:19-160](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L160)

### Audit Event Categorization
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- PermissionResult: Allowed, Denied, AskUser.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Integration with Storage Backends
- Program initializes dedicated time storages for audit and token-usage under the data directory.
- AuditLogger and TokenUsageAuditManager are constructed with these storages.

**Section sources**
- [Program.cs:64-72](file://src/SiliconLife.Default/Program.cs#L64-L72)

### Real-time Monitoring and Alerting
- Console output provides immediate visibility for operators.
- Internal logs via ILogger enable centralized logging pipelines.
- Web APIs support live dashboards and automated report generation.

**Section sources**
- [AuditLogger.cs:119-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L119-L121)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)

### SIEM Integration
- Export audit data via CSV for ingestion into SIEM platforms.
- Use standardized fields: timestamp, caller ID, permission type, resource, result, reason.

**Section sources**
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)

### Privacy and Secure Handling
- Anonymization: caller ID is a GUID; consider hashing or masking in sensitive environments.
- Access control: restrict web endpoints and storage directories.
- Transport/security: protect audit data at rest and in transit; rotate credentials and keys.

[No sources needed since this section provides general guidance]
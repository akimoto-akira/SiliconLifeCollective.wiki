# Audit & Monitoring

<cite>
**Referenced Files in This Document**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
- [AuditViewModel.cs](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs)
- [AuditView.cs](file://src/SiliconLife.App/Web/Views/AuditView.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [LogTool.cs](file://src/SiliconLife.Common/Tools/LogTool.cs)
- [HelpLocalizationEnUS.cs](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs)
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
This document describes the audit and monitoring system, focusing on:
- AuditLogger for permission decision logging and querying
- Token usage audit for AI client interactions
- Web UI and APIs for audit trail viewing, filtering, and summaries
- Query mechanisms, usage analytics, and reporting aids
- Retention, compliance, and operational guidance
- Examples of analysis, incident investigation, and usage monitoring
- Configuration, log rotation, external integration, performance, dashboards, and alerting

## Project Structure
The audit and monitoring capabilities span three layers:
- Core audit primitives and managers
- Web controller and view for UI and JSON APIs
- Tool integrations for programmatic analytics

```mermaid
graph TB
subgraph "Core"
AL["AuditLogger.cs"]
TUAM["TokenUsageAuditManager.cs"]
TUR["TokenUsageRecord.cs"]
TUQ["TokenUsageQuery.cs"]
TUS["TokenUsageSummary.cs"]
end
subgraph "Web"
AC["AuditController.cs"]
AV["AuditView.cs"]
AVM["AuditViewModel.cs"]
end
subgraph "Tools"
TAT["TokenAuditTool.cs"]
LT["LogTool.cs"]
end
subgraph "Docs"
HELP["HelpLocalizationEnUS.cs"]
end
AC --> AL
AC --> AV
AC --> AVM
TAT --> TUAM
LT --> AL
HELP -. "Retention & guidance" .- AL
HELP -. "Retention & guidance" .- TUAM
```

**Diagram sources**
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [TokenUsageAuditManager.cs:1-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L1-L187)
- [TokenUsageRecord.cs:1-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L1-L73)
- [TokenUsageQuery.cs:1-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L1-L37)
- [TokenUsageSummary.cs:1-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L1-L46)
- [AuditController.cs:1-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L1-L262)
- [AuditView.cs:1-380](file://src/SiliconLife.App/Web/Views/AuditView.cs#L1-L380)
- [AuditViewModel.cs:1-19](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs#L1-L19)
- [TokenAuditTool.cs:86-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L86-L122)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)
- [HelpLocalizationEnUS.cs:3215-3249](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L3215-L3249)

**Section sources**
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [TokenUsageAuditManager.cs:1-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L1-L187)
- [AuditController.cs:1-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L1-L262)
- [AuditView.cs:1-380](file://src/SiliconLife.App/Web/Views/AuditView.cs#L1-L380)
- [AuditViewModel.cs:1-19](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs#L1-L19)
- [TokenAuditTool.cs:86-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L86-L122)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)
- [HelpLocalizationEnUS.cs:3215-3249](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L3215-L3249)

## Core Components
- AuditLogger: Records permission decisions with timestamp, caller identity, resource, type, outcome, and reason. Persists to time-indexed storage when available and logs via the system logger. Provides time-range queries and returns strongly-typed entries.
- TokenUsageAuditManager: Records per-request token usage (prompt, completion, total) with caller identity, AI client type, session ID, and success flag. Supports querying by time range and filters, and computes aggregated summaries with optional grouping by AI client type and caller.
- Web AuditController and UI: Exposes JSON endpoints for listing, summarizing, and enumerating beings involved in audit events, and renders a UI for filtering and pagination.
- Tools: TokenAuditTool and LogTool integrate audit data into command-line workflows for analytics and ad-hoc investigations.

**Section sources**
- [AuditLogger.cs:59-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L59-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [AuditController.cs:20-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L262)
- [AuditView.cs:20-116](file://src/SiliconLife.App/Web/Views/AuditView.cs#L20-L116)
- [TokenAuditTool.cs:86-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L86-L122)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

## Architecture Overview
The system separates concerns across persistence, querying, presentation, and analytics:
- Persistence: ITimeStorage-backed keys for audit and token usage
- Querying: Time-based range queries and optional filters
- Presentation: Web UI and JSON APIs for listing, summaries, and being enumeration
- Analytics: Tools for summary and trend computations

```mermaid
sequenceDiagram
participant Client as "Browser"
participant Controller as "AuditController"
participant Logger as "AuditLogger"
participant Storage as "ITimeStorage"
Client->>Controller : GET /api/audit/list?page=&filters...
Controller->>Logger : Query(range)
Logger->>Storage : Query("audit", range)
Storage-->>Logger : List<TimeEntry<AuditEntryData>>
Logger-->>Controller : List<AuditEntry>
Controller-->>Client : JSON(entries, total, page, totalPages)
```

**Diagram sources**
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [AuditLogger.cs:124-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L124-L162)

## Detailed Component Analysis

### AuditLogger
- Purpose: Persist and query permission decision audit trails.
- Data model: AuditEntry with timestamp, caller ID, permission type, resource, result, reason; internal serializable data wrapper.
- Persistence: Writes to ITimeStorage under a dedicated key; logs to system logger regardless of persistence availability.
- Query: Accepts an optional time range; returns typed entries after reconstructing from persisted data.

```mermaid
classDiagram
class AuditEntry {
+Timestamp
+CallerId
+PermissionType
+Resource
+Result
+Reason
}
class AuditEntryData {
+CallerId
+PermissionType
+Resource
+Result
+Reason
}
class AuditLogger {
-_timeStorage
+Log(callerId, permissionType, resource, result, reason)
+Query(range) AuditEntry[]
}
AuditLogger --> AuditEntry : "creates"
AuditLogger --> AuditEntryData : "serializes"
```

**Diagram sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [AuditLogger.cs:50-57](file://src/SiliconLife.Core/Security/AuditLogger.cs#L50-L57)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [AuditLogger.cs:59-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L59-L164)

### TokenUsageAuditManager
- Purpose: Track per-request token consumption and compute usage analytics.
- Data model: TokenUsageRecord immutable record; TokenUsageQuery for filters and grouping; TokenUsageSummary for aggregates.
- Persistence: Writes to ITimeStorage under a dedicated key; logs successes and failures.
- Query: Applies time range and optional filters; supports grouping by AI client type and caller ID; computes counts and totals.

```mermaid
classDiagram
class TokenUsageRecord {
+Id
+Timestamp
+BeingId
+AIClientType
+PromptTokens
+CompletionTokens
+TotalTokens
+SessionId
+Success
}
class TokenUsageQuery {
+Range
+BeingId?
+AIClientType?
+GroupByAIClientType
+GroupByBeingId
}
class TokenUsageSummary {
+RequestCount
+SuccessCount
+FailureCount
+TotalPromptTokens
+TotalCompletionTokens
+TotalTokens
+ByAIClientType
+ByBeingId
}
class TokenUsageAuditManager {
-_timeStorage
+Record(record)
+QueryRecords(query) TokenUsageRecord[]
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(aiClientType, range) long
}
TokenUsageAuditManager --> TokenUsageRecord : "reads/writes"
TokenUsageAuditManager --> TokenUsageQuery : "consumes"
TokenUsageAuditManager --> TokenUsageSummary : "produces"
```

**Diagram sources**
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageSummary.cs:20-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L46)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:16-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L16-L73)
- [TokenUsageQuery.cs:16-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L16-L37)
- [TokenUsageSummary.cs:16-46](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L16-L46)

### Web AuditController and UI
- Endpoints:
  - GET /api/audit/list: paginated list with filters (permission type, result, being, start/end dates)
  - GET /api/audit/summary: counts by result category
  - GET /api/audit/beings: distinct callers for filter population
- UI: AuditView renders stats, filters, table, and pagination; JavaScript fetches data from APIs and updates the DOM.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant UI as "AuditView.js"
participant API as "AuditController"
participant Logger as "AuditLogger"
Browser->>UI : onload()
UI->>API : GET /api/audit/beings
API-->>UI : JSON(beings[])
UI->>API : GET /api/audit/list?page=&filters
API->>Logger : Query(range)
Logger-->>API : List<AuditEntry>
API-->>UI : JSON(entries, total, page, totalPages)
UI->>UI : render table + pagination
```

**Diagram sources**
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [AuditController.cs:149-191](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L149-L191)
- [AuditController.cs:193-215](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L193-L215)
- [AuditView.cs:258-357](file://src/SiliconLife.App/Web/Views/AuditView.cs#L258-L357)

**Section sources**
- [AuditController.cs:20-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L262)
- [AuditView.cs:20-116](file://src/SiliconLife.App/Web/Views/AuditView.cs#L20-L116)
- [AuditViewModel.cs:16-19](file://src/SiliconLife.App/Web/Models/AuditViewModel.cs#L16-L19)

### Tools: TokenAuditTool and LogTool
- TokenAuditTool: Executes “summary” and “trend” actions against token usage audit, building time ranges and applying filters, returning structured results.
- LogTool: Performs ad-hoc audits by querying permission decisions for a specific caller within a UTC time window.

```mermaid
flowchart TD
Start(["Tool Execution"]) --> Parse["Parse parameters<br/>time_range, client_type, being_id"]
Parse --> BuildRange["Build IncompleteDate range"]
BuildRange --> BuildQuery["Build TokenUsageQuery<br/>with filters + group flags"]
BuildQuery --> Query["TokenUsageAuditManager.QuerySummary()"]
Query --> Output["Format and return results"]
Output --> End(["Done"])
```

**Diagram sources**
- [TokenAuditTool.cs:98-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L98-L122)
- [TokenUsageQuery.cs:20-37](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L37)
- [TokenUsageAuditManager.cs:120-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L124)

**Section sources**
- [TokenAuditTool.cs:86-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L86-L122)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

## Dependency Analysis
- AuditLogger depends on:
  - ITimeStorage for persistence
  - System logging for audit messages
  - IncompleteDate for time indexing
- TokenUsageAuditManager depends on:
  - ITimeStorage for persistence
  - TokenUsageRecord, TokenUsageQuery, TokenUsageSummary for data modeling and aggregation
- AuditController depends on:
  - AuditLogger for querying
  - SiliconBeingManager for caller name resolution
  - ServiceLocator for DI
- Tools depend on:
  - ServiceLocator for accessing audit services

```mermaid
graph LR
AC["AuditController.cs"] --> AL["AuditLogger.cs"]
AC --> BM["SiliconBeingManager"]
AL --> TS["ITimeStorage"]
TUAM["TokenUsageAuditManager.cs"] --> TS
TUAM --> TUR["TokenUsageRecord.cs"]
TUAM --> TUQ["TokenUsageQuery.cs"]
TUAM --> TUS["TokenUsageSummary.cs"]
TAT["TokenAuditTool.cs"] --> TUAM
LT["LogTool.cs"] --> AL
```

**Diagram sources**
- [AuditController.cs:20-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L33)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [TokenAuditTool.cs:100-104](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L100-L104)
- [LogTool.cs:173-177](file://src/SiliconLife.Common/Tools/LogTool.cs#L173-L177)

**Section sources**
- [AuditController.cs:20-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L20-L33)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [TokenUsageAuditManager.cs:28-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L41)
- [TokenAuditTool.cs:100-104](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L100-L104)
- [LogTool.cs:173-177](file://src/SiliconLife.Common/Tools/LogTool.cs#L173-L177)

## Performance Considerations
- Time-indexed storage: Both audit trails and token usage leverage time-indexed storage, enabling efficient range scans.
- Filtering strategy:
  - AuditController applies filters client-side after fetching entries; consider narrowing the time range server-side to reduce payload size.
  - TokenUsageAuditManager performs server-side filtering by time range and optional fields; grouping increases computation cost.
- Pagination: The UI uses pagination to limit response sizes; keep page size reasonable to balance UX and throughput.
- Logging overhead: AuditLogger writes to persistent storage and emits log entries; ensure log level and volume are tuned for production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- No audit entries returned:
  - Verify ITimeStorage is configured; without it, persistence is disabled and queries return empty lists.
  - Confirm the time range covers the desired period.
- Missing token usage records:
  - Only AI responses with token information are recorded; failures or missing metrics will not appear.
  - Ensure the token usage audit manager is initialized and logging is enabled.
- UI shows generic caller IDs:
  - The UI resolves caller names via the being manager; if unavailable, IDs fall back to raw GUIDs.
- Deleting or rotating audit data:
  - The system stores audit records in time-indexed directories; manual cleanup is supported. Back up before deletion.
  - For rotation, archive or prune old directories outside the UI.

**Section sources**
- [AuditLogger.cs:124-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L124-L162)
- [TokenUsageAuditManager.cs:45-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L73)
- [AuditController.cs:217-243](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L217-L243)
- [HelpLocalizationEnUS.cs:3215-3249](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L3215-L3249)

## Conclusion
The audit and monitoring system provides:
- Comprehensive permission decision logging with time-based querying
- Detailed token usage tracking with flexible filters and summaries
- A web UI and JSON APIs for inspection and automation
- Practical tools for analytics and incident investigations
Operational guidance emphasizes retention, manual cleanup, and performance-aware querying.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Audit Record Structure
- Permission decision audit entry fields:
  - Timestamp, CallerId, PermissionType, Resource, Result, Reason
- Token usage record fields:
  - Id, Timestamp, BeingId, AIClientType, PromptTokens, CompletionTokens, TotalTokens, SessionId, Success

**Section sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)

### Query Mechanisms and Usage Analytics
- Audit listing and filtering:
  - Filters: permission type, result, being, start/end dates
  - Pagination: page and page size
- Token usage analytics:
  - Summaries: total requests, success/failure counts, total prompt/completion/total tokens
  - Grouping: by AI client type and/or caller ID
- Tools:
  - TokenAuditTool: “summary” and “trend” actions
  - LogTool: ad-hoc permission audit for a caller within a UTC window

**Section sources**
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [AuditController.cs:149-191](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L149-L191)
- [TokenUsageAuditManager.cs:75-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L124)
- [TokenAuditTool.cs:98-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L98-L122)
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

### Compliance Reporting and Retention
- Retention policy:
  - Records are stored in time-indexed directories; default is indefinite retention.
  - Manual cleanup is supported; recommended to export backups before deletion.
- Reporting aids:
  - Use the UI to export filtered views and summaries.
  - Tools can produce structured summaries for dashboards and spreadsheets.

**Section sources**
- [HelpLocalizationEnUS.cs:3215-3249](file://src/SiliconLife.App/Help/HelpLocalizationEnUS.cs#L3215-L3249)

### Audit Configuration, Rotation, and External Integration
- Configuration:
  - Provide ITimeStorage to AuditLogger and TokenUsageAuditManager constructors to enable persistence.
- Rotation:
  - Archive or remove old time-indexed directories as part of site maintenance.
- External integration:
  - Use JSON APIs for dashboards and alerting systems.
  - Tools can be invoked programmatically to generate reports and trends.

**Section sources**
- [AuditLogger.cs:72-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L72-L83)
- [TokenUsageAuditManager.cs:34-41](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L34-L41)
- [AuditController.cs:41-46](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L41-L46)

### Examples

#### Example: Analyze token usage trends
- Use TokenAuditTool with parameters for time_range, client_type, and being_id to compute grouped summaries and trends.

**Section sources**
- [TokenAuditTool.cs:98-122](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L98-L122)

#### Example: Investigate a suspicious permission decision
- Use LogTool to query recent decisions for a specific caller within a UTC time window, then correlate with token usage if applicable.

**Section sources**
- [LogTool.cs:166-201](file://src/SiliconLife.Common/Tools/LogTool.cs#L166-L201)

#### Example: Monitor usage patterns via UI
- Open the audit page, apply filters for a caller or AI client type, and review summaries and paginated lists to detect anomalies.

**Section sources**
- [AuditView.cs:20-116](file://src/SiliconLife.App/Web/Views/AuditView.cs#L20-L116)
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)

### Real-time Monitoring and Alerting
- Real-time dashboards:
  - Poll /api/audit/list and /api/audit/summary endpoints from your dashboard stack.
- Alerting:
  - Trigger alerts on thresholds for denial rates, token spikes, or unusual caller activity.
  - Combine permission audit summaries with token usage trends for comprehensive coverage.

[No sources needed since this section provides general guidance]
# Utility and Support Controllers

<cite>
**Referenced Files in This Document**
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
- [LogController.cs](file://src/SiliconLife.App/Web/Controllers/LogController.cs)
- [UsageController.cs](file://src/SiliconLife.App/Web/Controllers/UsageController.cs)
- [HelpController.cs](file://src/SiliconLife.App/Web/Controllers/HelpController.cs)
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [ILogReader.cs](file://src/SiliconLife.Core/Logging/ILogReader.cs)
- [LogLevel.cs](file://src/SiliconLife.Core/Logging/LogLevel.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
- [HelpTopics.cs](file://src/SiliconLife.App/Help/HelpTopics.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.App/Help/HelpLocalizationFactory.cs)
- [HelpLocalizationBase.cs](file://src/SiliconLife.App/Help/HelpLocalizationBase.cs)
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
This document provides comprehensive documentation for the utility and support controllers that power security auditing, log management, usage analytics, and help documentation access within the web application. It explains how audit trails are generated and queried, how logs can be filtered and exported, how usage statistics are computed and visualized, and how help topics are managed and localized. It also includes examples for security monitoring, performance analysis, troubleshooting workflows, and guidance on data retention policies and privacy considerations for audit and usage data.

## Project Structure
The four controllers under focus are implemented as part of the web layer and integrate with core services for logging, auditing, and help content:

- AuditController: Provides endpoints to list, summarize, and filter permission audit entries; resolves caller identities (beings).
- LogController: Provides endpoints to list logs with filters (level, being, time range), and enumerates available log levels.
- UsageController: Provides endpoints for token usage summary, trend visualization, and CSV export; supports grouping by client type and being.
- HelpController: Serves help index and topic pages, supports search, and resolves language/skin overrides via query parameters.

```mermaid
graph TB
subgraph "Web Layer"
AC["AuditController"]
LC["LogController"]
UC["UsageController"]
HC["HelpController"]
end
subgraph "Core Services"
AL["AuditLogger"]
LM["LogManager"]
TUA["ITokenUsageAudit / TokenUsageAuditManager"]
HT["HelpTopics"]
HLF["HelpLocalizationFactory"]
end
AC --> AL
LC --> LM
UC --> TUA
HC --> HT
HC --> HLF
```

**Diagram sources**
- [AuditController.cs:1-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L1-L262)
- [LogController.cs:1-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L1-L171)
- [UsageController.cs:1-473](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L1-L473)
- [HelpController.cs:1-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L1-L193)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [HelpTopics.cs](file://src/SiliconLife.App/Help/HelpTopics.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.App/Help/HelpLocalizationFactory.cs)

**Section sources**
- [AuditController.cs:1-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L1-L262)
- [LogController.cs:1-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L1-L171)
- [UsageController.cs:1-473](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L1-L473)
- [HelpController.cs:1-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L1-L193)

## Core Components
- AuditController
  - Routes: /audit (index), /api/audit/list (paginated list), /api/audit/summary (counts), /api/audit/beings (caller identity map).
  - Integrates with AuditLogger to query entries by date range and filters (permission type, result, caller ID).
  - Resolves caller names using BeingManager when available.
- LogController
  - Routes: /logs (index), /api/logs/list (filtered list), /api/logs/beings (disabled in shared module), /api/logs/levels (localized level names).
  - Uses LogManager to read logs with filters (level, being/system-only, time window) and pagination.
- UsageController
  - Routes: /usage (index), /api/usage/summary (aggregated stats), /api/usage/trend (time series), /api/usage/export (CSV).
  - Uses ITokenUsageAudit to query records and summaries; groups by client type and being; supports week/month/year/today ranges.
- HelpController
  - Routes: /help (index), /help/<topicId>, /api/help/search.
  - Loads localized help content via HelpLocalizationFactory and HelpTopics; supports lang and skin overrides via query parameters.

**Section sources**
- [AuditController.cs:35-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L262)
- [LogController.cs:31-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L171)
- [UsageController.cs:33-473](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L33-L473)
- [HelpController.cs:38-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L193)

## Architecture Overview
The controllers follow a consistent pattern: route resolution in Handle(), rendering HTML views for UI pages, and returning JSON responses for API endpoints. They depend on core services for data retrieval and formatting.

```mermaid
classDiagram
class Controller {
+Handle()
+RenderHtml(html)
+RenderJson(obj)
+GetQueryValue(key, default)
}
class AuditController {
-_skinManager
-_auditLogger
-_beingManager
+Handle()
-Index()
-GetList()
-GetSummary()
-GetBeings()
}
class LogController {
-_skinManager
+Handle()
-Index()
-GetList()
-GetLevels()
}
class UsageController {
-_skinManager
-_audit
-_beingManager
+Handle()
-Index()
-GetSummary()
-GetTrend()
-Export()
}
class HelpController {
-_localization
+Handle()
-Index()
-ShowTopic(topicId)
-Search()
}
class AuditLogger
class LogManager
class ITokenUsageAudit
class HelpTopics
class HelpLocalizationFactory
AuditController --|> Controller
LogController --|> Controller
UsageController --|> Controller
HelpController --|> Controller
AuditController --> AuditLogger : "queries"
LogController --> LogManager : "reads logs"
UsageController --> ITokenUsageAudit : "queries usage"
HelpController --> HelpTopics : "loads topics"
HelpController --> HelpLocalizationFactory : "creates localization"
```

**Diagram sources**
- [Controller.cs](file://src/SiliconLife.App/Web/Controller.cs)
- [AuditController.cs:1-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L1-L262)
- [LogController.cs:1-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L1-L171)
- [UsageController.cs:1-473](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L1-L473)
- [HelpController.cs:1-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L1-L193)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [HelpTopics.cs](file://src/SiliconLife.App/Help/HelpTopics.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.App/Help/HelpLocalizationFactory.cs)

## Detailed Component Analysis

### AuditController
Responsibilities:
- Serve the audit UI page and provide APIs for listing, summarizing, and enumerating callers.
- Filter audit entries by date range, permission type, result, and caller ID.
- Build a name map for callers using BeingManager when available.

Key flows:
- List endpoint parses pagination and filters, queries AuditLogger, applies additional filters, sorts by timestamp, paginates, and returns structured JSON.
- Summary endpoint counts allowed/denied/ask-user outcomes with optional filters.
- Beings endpoint returns unique caller IDs and their display names.

```mermaid
sequenceDiagram
participant Client as "Client"
participant AC as "AuditController"
participant AL as "AuditLogger"
participant BM as "BeingManager"
Client->>AC : GET "/api/audit/list?page=1&permissionType=...&result=...&beingId=...&startDate=...&endDate=..."
AC->>AL : Query(range)
AL-->>AC : List<AuditEntry>
AC->>AC : Apply filters (type, result, beingId, dates)
AC->>BM : GetBeing(id) (optional)
BM-->>AC : Being.Name or fallback
AC-->>Client : JSON {entries,total,page,totalPages}
```

**Diagram sources**
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

Operational notes:
- Date filtering uses IncompleteDate to construct ranges and converts timestamps to DateTime for comparisons.
- If no AuditLogger is available, endpoints return empty results gracefully.

**Section sources**
- [AuditController.cs:35-262](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L35-L262)

### LogController
Responsibilities:
- Serve the logs UI page and provide an API to list logs with filters and pagination.
- Provide localized log level names.

Key flows:
- List endpoint accepts level, being/system-only, time range, page, pageSize; calls LogManager.ReadLogs; maps entries to LogItem DTOs; computes total and totalPages; handles “hasMore” semantics.
- Levels endpoint reads configuration language and returns localized level names.

```mermaid
sequenceDiagram
participant Client as "Client"
participant LC as "LogController"
participant LM as "LogManager"
Client->>LC : GET "/api/logs/list?level=...&beingId=...&startDate=...&endDate=...&page=...&pageSize=..."
LC->>LM : ReadLogs(startTime,endTime,beingId,systemOnly,levelFilter,maxCount)
LM-->>LC : IEnumerable<LogEntry>
LC->>LC : Map to LogItem, compute totals
LC-->>Client : JSON {logs,page,pageSize,total,totalPages}
```

**Diagram sources**
- [LogController.cs:59-138](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L59-L138)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)

Operational notes:
- System-only mode allows filtering logs not associated with a specific being.
- The beings endpoint is disabled in the shared module context.

**Section sources**
- [LogController.cs:31-171](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L31-L171)

### UsageController
Responsibilities:
- Serve the usage UI page and provide APIs for summary, trend, and CSV export of token usage.
- Group usage by AIClientType and BeingId; support multiple time ranges including week special handling.

Key flows:
- Summary endpoint builds TokenUsageQuery, optionally re-queries records for week filtering, aggregates counts and token totals, and resolves being names.
- Trend endpoint retrieves raw records and groups them by hour/day/month depending on timeRange; constructs points for charts.
- Export endpoint writes CSV with headers and rows for each record.

```mermaid
flowchart TD
Start([Request /api/usage/summary]) --> ParseParams["Parse clientType, beingId, timeRange"]
ParseParams --> BuildRange["Build IncompleteDate range"]
BuildRange --> QuerySummary["QuerySummary(query)"]
QuerySummary --> WeekCheck{"timeRange == 'week'?"}
WeekCheck --> |Yes| RequeryRecords["QueryRecords(raw)"]
RequeryRecords --> FilterWeek["Filter records within current week"]
FilterWeek --> AggregateWeek["Aggregate by client & being"]
WeekCheck --> |No| UseSummary["Use summary directly"]
AggregateWeek --> ResolveNames["Resolve being names"]
UseSummary --> ResolveNames
ResolveNames --> ReturnJSON["Return JSON summary"]
```

**Diagram sources**
- [UsageController.cs:61-187](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L61-L187)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)

Export flow:
```mermaid
sequenceDiagram
participant Client as "Client"
participant UC as "UsageController"
participant TUA as "ITokenUsageAudit"
Client->>UC : GET "/api/usage/export?clientType=...&beingId=...&timeRange=..."
UC->>TUA : QueryRecords(query)
TUA-->>UC : List<TokenUsageRecord>
UC->>UC : Build CSV string
UC-->>Client : text/csv attachment
```

**Diagram sources**
- [UsageController.cs:391-428](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L391-L428)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)

**Section sources**
- [UsageController.cs:33-473](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L33-L473)

### HelpController
Responsibilities:
- Serve help index and individual topic pages.
- Provide search API over help topics.
- Resolve language and skin from query parameters.

Key flows:
- Index lists all topics and renders the help view.
- ShowTopic loads localized content by property name via reflection and navigational links (previous/next).
- Search returns matching topics based on query string.

```mermaid
sequenceDiagram
participant Client as "Client"
participant HC as "HelpController"
participant HT as "HelpTopics"
participant HLF as "HelpLocalizationFactory"
Client->>HC : GET "/help/<topicId>"
HC->>HLF : Create(language)
HLF-->>HC : HelpLocalizationBase
HC->>HT : GetById(topicId)
HT-->>HC : Topic
HC->>HC : GetDocumentByProperty(localization, propertyName)
HC-->>Client : Rendered HTML page
```

**Diagram sources**
- [HelpController.cs:108-142](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L108-L142)
- [HelpTopics.cs](file://src/SiliconLife.App/Help/HelpTopics.cs)
- [HelpLocalizationFactory.cs](file://src/SiliconLife.App/Help/HelpLocalizationFactory.cs)
- [HelpLocalizationBase.cs](file://src/SiliconLife.App/Help/HelpLocalizationBase.cs)

**Section sources**
- [HelpController.cs:38-193](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L38-L193)

## Dependency Analysis
- AuditController depends on:
  - ServiceLocator for SkinManager, AuditLogger, BeingManager.
  - AuditLogger for querying entries.
  - BeingManager for resolving caller names.
- LogController depends on:
  - ServiceLocator for SkinManager.
  - LogManager for reading logs.
  - LocalizationManager for localized level names.
- UsageController depends on:
  - ServiceLocator for SkinManager, TokenUsageAudit, BeingManager.
  - TokenUsageAudit for querying records and summaries.
  - BeingManager for resolving being names.
- HelpController depends on:
  - Config for language setting.
  - LocalizationManager and HelpLocalizationFactory for localization.
  - HelpTopics for topic metadata and search.

```mermaid
graph LR
AC["AuditController"] --> SL["ServiceLocator"]
AC --> AL["AuditLogger"]
AC --> BM["BeingManager"]
LC["LogController"] --> SL
LC --> LM["LogManager"]
LC --> LCLM["LocalizationManager"]
UC["UsageController"] --> SL
UC --> TUA["ITokenUsageAudit"]
UC --> BM
HC["HelpController"] --> CFG["Config"]
HC --> HLF["HelpLocalizationFactory"]
HC --> HT["HelpTopics"]
```

**Diagram sources**
- [AuditController.cs:27-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L27-L33)
- [LogController.cs:25-29](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L25-L29)
- [UsageController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L25-L31)
- [HelpController.cs:32-36](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L32-L36)

**Section sources**
- [AuditController.cs:27-33](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L27-L33)
- [LogController.cs:25-29](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L25-L29)
- [UsageController.cs:25-31](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L25-L31)
- [HelpController.cs:32-36](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L32-L36)

## Performance Considerations
- Pagination and maxCount:
  - LogController uses maxCount = page * pageSize + 1 to detect “hasMore,” reducing memory overhead for large datasets.
- Filtering before aggregation:
  - UsageController performs in-memory filtering for weekly trends after retrieving broader monthly data; consider backend-side filtering if datasets grow significantly.
- Name resolution caching:
  - Both AuditController and UsageController build being name maps per request; caching could reduce repeated lookups for high-traffic scenarios.
- Time range construction:
  - IncompleteDate-based ranges avoid unnecessary precision; ensure consistent timezone handling across components.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Empty audit or usage data:
  - Verify that AuditLogger or TokenUsageAudit is registered and accessible via ServiceLocator.
  - Check date range parameters and ensure they parse correctly into IncompleteDate.
- Missing being names:
  - If BeingManager is unavailable, controller falls back to GUID strings; confirm BeingManager availability and correct IDs.
- Log levels not localized:
  - Ensure LocalizationManager has the requested language loaded and that AppConfigData.Language is set appropriately.
- Help topic 404:
  - Confirm topicId exists in HelpTopics.AllTopics and that the corresponding property exists in the active localization.

**Section sources**
- [AuditController.cs:63-147](file://src/SiliconLife.App/Web/Controllers/AuditController.cs#L63-L147)
- [UsageController.cs:61-187](file://src/SiliconLife.App/Web/Controllers/UsageController.cs#L61-L187)
- [LogController.cs:147-169](file://src/SiliconLife.App/Web/Controllers/LogController.cs#L147-L169)
- [HelpController.cs:108-142](file://src/SiliconLife.App/Web/Controllers/HelpController.cs#L108-L142)

## Conclusion
These utility and support controllers provide essential operational capabilities:
- Security auditing through detailed permission entry listings and summaries.
- Robust log management with filtering and pagination.
- Comprehensive usage analytics with flexible time ranges and export options.
- Localized help documentation with search and navigation.

Adopting best practices around data retention and privacy will further strengthen compliance and user trust.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Examples and Workflows

- Security monitoring workflow:
  - Navigate to /audit, apply filters (e.g., PermissionResult.Denied, recent date range), review entries, and drill down by caller identity.
  - Use /api/audit/summary to monitor spikes in denied requests.

- Performance analysis workflow:
  - Use /api/usage/trend with timeRange=week to identify peak hours.
  - Export CSV via /api/usage/export for deeper offline analysis.

- Troubleshooting workflow:
  - Open /logs, filter by Error/Critical levels and system-only mode to isolate infrastructure issues.
  - Correlate with audit entries to understand permission denials causing failures.

[No sources needed since this section provides conceptual guidance]

### Data Retention Policies and Privacy Considerations

- Audit data:
  - Retain only necessary fields (timestamp, callerId, permissionType, resource, result, reason).
  - Implement periodic purging of old entries beyond regulatory requirements.
  - Avoid storing sensitive payloads in audit reasons; redact PII where possible.

- Usage data:
  - Limit retention windows (e.g., keep daily aggregations longer than raw records).
  - Anonymize or pseudonymize being identifiers when sharing reports externally.
  - Provide mechanisms to delete or anonymize records upon user request.

- Logs:
  - Exclude sensitive information (tokens, secrets, personal data) from log messages.
  - Enforce log rotation and size limits; archive securely and restrict access.

[No sources needed since this section provides general guidance]
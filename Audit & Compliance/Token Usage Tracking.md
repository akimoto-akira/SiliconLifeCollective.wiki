# Token Usage Tracking

<cite>
**Referenced Files in This Document**
- [ITokenUsageAudit.cs](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageSummary.cs](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [IAIClient.cs](file://src/SiliconLife.Core/AI/IAIClient.cs)
- [DashScopeClient.cs](file://src/SiliconLife.Default/AI/DashScopeClient.cs)
- [OllamaClient.cs](file://src/SiliconLife.Default/AI/OllamaClient.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs)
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
This document explains the token usage tracking system used to record, query, and summarize AI request token consumption across silicon beings and AI client integrations. It covers the core interface and data models, query and aggregation semantics, and practical guidance for building custom backends, integrating billing systems, and optimizing performance.

## Project Structure
The token usage tracking system spans the core audit abstractions, a default in-memory time-series backend, and integration points in the web UI and tooling layer.

```mermaid
graph TB
subgraph "Core Audit"
I["ITokenUsageAudit.cs"]
R["TokenUsageRecord.cs"]
Q["TokenUsageQuery.cs"]
S["TokenUsageSummary.cs"]
M["TokenUsageAuditManager.cs"]
end
subgraph "Storage"
TS["ITimeStorage.cs"]
FS["FileSystemTimeStorage.cs"]
end
subgraph "Integration"
SL["ServiceLocator.cs"]
AC["AuditController.cs"]
TA["TokenAuditTool.cs"]
IA["IAIClient.cs"]
DS["DashScopeClient.cs"]
OL["OllamaClient.cs"]
end
I --> M
M --> TS
TS --> FS
SL --> I
AC --> I
TA --> I
IA --> DS
IA --> OL
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)

**Section sources**
- [ITokenUsageAudit.cs:14-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L14-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)

## Core Components
- ITokenUsageAudit: Defines the contract for recording and querying token usage, including convenience totals by silicon being and AI client type.
- TokenUsageRecord: Immutable record of a single AI request’s token usage with identifiers, timestamps, counts, session info, and success flag.
- TokenUsageQuery: Query parameters supporting time-range filtering and optional grouping flags for multi-dimensional breakdowns.
- TokenUsageSummary: Aggregated statistics including counts, totals, and optional dictionaries for breakdowns by AI client type and silicon being.

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

## Architecture Overview
The system persists token usage events to a time-indexed storage layer and exposes a unified query surface for raw records and summaries. The default implementation stores records in a hierarchical file system keyed by timestamp. Integration points include a web API controller and a tool for administrative reporting.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Manager as "TokenUsageAuditManager"
participant Storage as "ITimeStorage<br/>FileSystemTimeStorage"
participant Controller as "AuditController"
participant Tool as "TokenAuditTool"
Caller->>Manager : Record(TokenUsageRecord)
Manager->>Storage : Write("token-usage", timestamp, data)
Storage-->>Manager : OK
Caller->>Manager : QueryRecords(TokenUsageQuery)
Manager->>Storage : Query("token-usage", IncompleteDate)
Storage-->>Manager : List<TimeEntry<TokenUsageRecordData>>
Manager-->>Caller : List<TokenUsageRecord>
Caller->>Manager : QuerySummary(TokenUsageQuery)
Manager->>Manager : BuildSummary(records, group flags)
Manager-->>Caller : TokenUsageSummary
Controller->>Manager : QuerySummary(...)
Controller-->>Caller : JSON summary
Tool->>Manager : QuerySummary(...)
Tool-->>Caller : Text report
```

**Diagram sources**
- [TokenUsageAuditManager.cs:43-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L185)
- [ITimeStorage.cs:66-77](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L66-L77)
- [FileSystemTimeStorage.cs:277-337](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L277-L337)
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [TokenAuditTool.cs:94-157](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L94-L157)

## Detailed Component Analysis

### ITokenUsageAudit Interface
- Responsibilities:
  - Persist a token usage record.
  - Retrieve raw records within a time range and optional filters.
  - Produce aggregated summaries with optional multi-dimensional breakdowns.
  - Provide convenience totals by silicon being and by AI client type.
- Design notes:
  - Methods are synchronous to keep the core interface lightweight and testable.
  - Filters are optional; unspecified filters act as wildcards.

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)

### TokenUsageRecord
- Fields:
  - Id, Timestamp, BeingId, AIClientType, PromptTokens, CompletionTokens, TotalTokens, SessionId, Success.
- Semantics:
  - Immutable record capturing a single AI request’s token usage.
  - AIClientType aligns with the IAIClient implementation class name convention.

**Section sources**
- [TokenUsageRecord.cs:20-72](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L72)

### TokenUsageQuery
- Parameters:
  - Range: Required time range using IncompleteDate for flexible matching.
  - BeingId: Optional silicon being filter.
  - AIClientType: Optional AI client type filter.
  - GroupByAIClientType, GroupByBeingId: Flags to enable breakdowns in summaries.

**Section sources**
- [TokenUsageQuery.cs:20-36](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs#L20-L36)

### TokenUsageSummary
- Aggregates:
  - RequestCount, SuccessCount, FailureCount.
  - Totals for prompt, completion, and total tokens.
  - Optional dictionaries for breakdowns by AI client type and by silicon being.

**Section sources**
- [TokenUsageSummary.cs:20-45](file://src/SiliconLife.Core/Audit/TokenUsageSummary.cs#L20-L45)

### TokenUsageAuditManager
- Persistence:
  - Stores records under a fixed storage key with timestamp indexing.
  - Converts TokenUsageRecord to a serializable data transfer object.
- Querying:
  - Queries time-indexed storage by IncompleteDate range.
  - Applies optional filters for silicon being and AI client type.
- Aggregation:
  - Builds TokenUsageSummary with optional groupings.
  - Recursively computes breakdowns when requested.

```mermaid
flowchart TD
Start(["BuildSummary(records, groupFlags)"]) --> Empty{"records empty?"}
Empty --> |Yes| ReturnEmpty["Return new TokenUsageSummary()"]
Empty --> |No| Compute["Compute counts and totals"]
Compute --> GroupType{"GroupByAIClientType?"}
GroupType --> |Yes| GroupTypeYes["Group by AIClientType<br/>Recurse for each subset"]
GroupType --> |No| GroupTypeNo["Leave empty dict"]
GroupBeing{"GroupByBeingId?"}
GroupBeing --> |Yes| GroupBeingYes["Group by BeingId<br/>Recurse for each subset"]
GroupBeing --> |No| GroupBeingNo["Leave empty dict"]
GroupTypeYes --> Merge["Assemble summary with dicts"]
GroupTypeNo --> Merge
GroupBeingYes --> Merge
GroupBeingNo --> Merge
Merge --> End(["Return TokenUsageSummary"])
```

**Diagram sources**
- [TokenUsageAuditManager.cs:148-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L148-L185)

**Section sources**
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

### Storage Layer
- ITimeStorage:
  - Provides write/read/query by IncompleteDate range.
  - Supports existence checks, deletion, counting, and search.
- FileSystemTimeStorage:
  - Stores each record as a single-line JSON file under a directory hierarchy by year/month/day/hour/minute/second.
  - Implements efficient query by walking matched directories and parsing timestamps from paths.

**Section sources**
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

### Integration Points
- ServiceLocator:
  - Exposes TokenUsageAudit and TokenUsageAuditManager for centralized access.
- AuditController:
  - Web API endpoints for summary, trend, and export with time-range handling and grouping.
- TokenAuditTool:
  - Administrative tool for summary and trend reports with configurable filters.

**Section sources**
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [AuditController.cs:18-471](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L471)
- [TokenAuditTool.cs:24-395](file://src/SiliconLife.Default/Tools/TokenAuditTool.cs#L24-L395)

### AI Client Integration
- IAIClient:
  - Defines the contract for AI clients, including streaming and non-streaming chat and generation APIs.
- DashScopeClient and OllamaClient:
  - Implement token usage extraction from response metadata and propagate usage to the audit system during request completion.

Note: The AI client implementations demonstrate how token usage is captured from provider responses and can be forwarded to the audit system upon successful completion.

**Section sources**
- [IAIClient.cs:19-122](file://src/SiliconLife.Core/AI/IAIClient.cs#L19-L122)
- [DashScopeClient.cs:97-675](file://src/SiliconLife.Default/AI/DashScopeClient.cs#L97-L675)
- [OllamaClient.cs:124-643](file://src/SiliconLife.Default/AI/OllamaClient.cs#L124-L643)

## Dependency Analysis
- Coupling:
  - TokenUsageAuditManager depends on ITimeStorage for persistence.
  - AuditController and TokenAuditTool depend on ITokenUsageAudit for reporting.
- Cohesion:
  - Core audit types are cohesive and focused on token usage concerns.
- External dependencies:
  - JSON serialization for storage.
  - HTTP clients in AI providers for token usage retrieval.

```mermaid
classDiagram
class ITokenUsageAudit {
+Record(record)
+QueryRecords(query) List<TokenUsageRecord>
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(type, range) long
}
class TokenUsageAuditManager {
-_timeStorage : ITimeStorage
+Record(record)
+QueryRecords(query) List<TokenUsageRecord>
+QuerySummary(query) TokenUsageSummary
+GetTotalTokensForBeing(beingId, range) long
+GetTotalTokensForAIClientType(type, range) long
}
class ITimeStorage {
+Write(key, timestamp, data)
+Query<T>(key, range) List<TimeEntry<T>>
}
class FileSystemTimeStorage {
+Write<T>(key, timestamp, data)
+Query<T>(key, range) List<TimeEntry<T>>
}
ITokenUsageAudit <|.. TokenUsageAuditManager
TokenUsageAuditManager --> ITimeStorage : "uses"
ITimeStorage <|.. FileSystemTimeStorage
```

**Diagram sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

**Section sources**
- [ITokenUsageAudit.cs:21-63](file://src/SiliconLife.Core/Audit/ITokenUsageAudit.cs#L21-L63)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [ITimeStorage.cs:22-105](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L105)
- [FileSystemTimeStorage.cs:26-664](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs#L26-L664)

## Performance Considerations
- Storage granularity:
  - FileSystemTimeStorage organizes files by second-level precision, enabling targeted enumeration within a range.
- Query strategy:
  - Prefer narrowing the time range to reduce scan volume.
  - Use grouping flags judiciously; recursive breakdowns increase computation.
- Filtering:
  - Apply filters for silicon being and AI client type to minimize post-processing.
- Streaming vs. non-streaming:
  - Streaming responses may yield usage statistics at completion; ensure the audit record is written after finalization.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing ITimeStorage:
  - Recording logs a warning and does not persist; ensure the storage is registered via ServiceLocator.
- Query failures:
  - Exceptions during querying are caught and logged; the system returns empty results to prevent cascading failures.
- Time range handling:
  - Week range requires special handling to filter within the month’s worth of data; verify the UI and tooling logic aligns with backend expectations.
- Export and CSV:
  - Export endpoint streams CSV; ensure proper content-type and disposition headers are set.

**Section sources**
- [TokenUsageAuditManager.cs:45-72](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L45-L72)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)

## Conclusion
The token usage tracking system provides a clean separation between audit abstraction and storage, enabling flexible backends and robust querying. With optional multi-dimensional summaries and integration points for web and tooling, it supports both operational monitoring and administrative reporting. Extending the system involves implementing ITokenUsageAudit or ITimeStorage and wiring them through ServiceLocator.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Implementing a custom audit backend:
  - Implement ITokenUsageAudit and delegate persistence to your chosen storage (e.g., database, cloud time-series).
  - Register the implementation via ServiceLocator.Register to replace the default TokenUsageAuditManager.
  - Ensure Record persists the TokenUsageRecord and that QueryRecords and QuerySummary honor filters and grouping flags.

- Configuring token tracking workflows:
  - Integrate token usage capture in AI client implementations (e.g., DashScopeClient, OllamaClient) by extracting usage from provider responses and invoking the audit service after request completion.
  - Use TokenUsageRecord fields to capture silicon being ID, client type, prompt/completion/total tokens, session ID, and success status.

- Optimizing query performance:
  - Narrow the time range using IncompleteDate to reduce scanned files.
  - Avoid unnecessary grouping flags when raw records suffice.
  - For large datasets, prefer exporting via the API and processing externally.

- Integrating with billing and cost allocation:
  - Treat TotalTokens as the primary metric for cost attribution.
  - Use GroupByAIClientType and GroupByBeingId to allocate costs per provider and per silicon being.
  - Combine with external pricing models to compute per-request and aggregate costs.

[No sources needed since this section provides general guidance]
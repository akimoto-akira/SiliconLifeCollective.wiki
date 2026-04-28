# Audit Logging

<cite>
**Referenced Files in This Document**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [IncompleteDate.cs](file://src/SiliconLife.Core/Time/IncompleteDate.cs)
- [AuditController.cs](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs)
- [AuditViewModel.cs](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs)
- [ILogger.cs](file://src/SiliconLife.Core/Logging/ILogger.cs)
- [LogEntry.cs](file://src/SiliconLife.Core/Logging/LogEntry.cs)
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
This document explains the Audit Logging and User Frequency Cache systems that underpin permission enforcement and compliance reporting. It covers:
- AuditLogger implementation, audit trail generation, and retrieval
- Compliance reporting capabilities for permission decisions
- UserFrequencyCache design for high-frequency permission decisions, expiration, and memory management
- Practical guidance for configuring audit policies, analyzing permission patterns, and generating compliance reports
- Cache optimization strategies, hit rate monitoring, and performance considerations for high-volume permission checking

## Project Structure
The audit and permission systems span several namespaces:
- Security: permission model, cache, and audit logger
- Audit: token usage auditing (complementary to permission audit)
- Storage: time-indexed persistence
- Time: time-range modeling
- Web: audit UI and APIs

```mermaid
graph TB
subgraph "Security"
PM["PermissionManager"]
UFC["UserFrequencyCache"]
ACL["GlobalACL"]
PT["PermissionType"]
PR["PermissionResult"]
AL["AuditLogger"]
end
subgraph "Audit"
TUAM["TokenUsageAuditManager"]
TUR["TokenUsageRecord"]
end
subgraph "Storage"
ITS["ITimeStorage"]
IS["IStorage"]
end
subgraph "Time"
ID["IncompleteDate"]
end
subgraph "Web"
AC["AuditController"]
VM["AuditViewModel"]
end
PM --> UFC
PM --> ACL
PM --> AL
AL --> ITS
TUAM --> ITS
ITS --> IS
AC --> TUAM
AC --> VM
PM --> PT
PM --> PR
AL --> ID
TUAM --> TUR
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)
- [AuditViewModel.cs:14-27](file://src/SiliconLife.Default/Web/Models/AuditViewModel.cs#L14-L27)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

## Core Components
- AuditLogger: captures permission decisions with timestamps, caller identity, resource, and reason; persists to time-indexed storage; supports querying by time range
- UserFrequencyCache: high-frequency in-memory cache for permission decisions with prefix-based matching and configurable expiration
- PermissionManager: orchestrates permission checks across cache, domain callback, curator user prompt, and global ACL
- GlobalACL: shared, prefix-matching ACL rules persisted to storage
- TokenUsageAuditManager: token usage auditing for AI clients with querying and summary aggregation
- ITimeStorage and IncompleteDate: time-indexed persistence and flexible time-range queries

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [ITimeStorage.cs:22-159](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L159)
- [IncompleteDate.cs:27-264](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L264)

## Architecture Overview
The permission decision pipeline prioritizes speed and correctness:
1. UserFrequencyCache: fast prefix-match lookup for recent, frequent decisions
2. Domain callback: evaluate custom rules when present
3. Curator path: prompt user via ask handler; optionally cache user decision
4. Global ACL: shared rules for non-curators
5. Default deny if no rule matches

AuditLogger records each decision with a reason for traceability and compliance.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AL as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt cache hit
UFC-->>PM : result
PM->>AL : Log(callerId, type, resource, result, "Frequency cache")
PM-->>Caller : allowed/denied
else cache miss
PM->>CB : Evaluate(callerId, type, resource)
alt callback != AskUser
CB-->>PM : Allowed/Denied
PM->>AL : Log(callerId, type, resource, result, "Callback")
PM-->>Caller : allowed/denied
else AskUser or no callback
PM->>AH : AskUser(callerId, type, resource)
alt curator
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, addToCache, duration)
PM->>AL : Log(callerId, type, resource, result, "User decision (curator)")
PM-->>Caller : allowed/denied
else non-curator
PM->>ACL : Query(type, resource)
alt match
ACL-->>PM : Allowed/Denied
PM->>AL : Log(callerId, type, resource, result, "Global ACL")
PM-->>Caller : allowed/denied
else no match
PM->>AL : Log(callerId, type, resource, Denied, "No matching rule, default deny")
PM-->>Caller : denied
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### AuditLogger
- Purpose: capture permission decisions with timestamp, caller, resource, result, and reason; persist to time-indexed storage; support querying by time range
- Persistence: optional ITimeStorage; writes AuditEntryData keyed by a logical key and timestamp; logs failures
- Query: retrieves entries by IncompleteDate range; converts to AuditEntry for callers
- Console output: prints human-readable audit lines for immediate visibility

```mermaid
classDiagram
class AuditLogger {
-ILogger _logger
-ITimeStorage _timeStorage
-string AuditKey
+AuditLogger()
+AuditLogger(ITimeStorage)
+Log(Guid, PermissionType, string, PermissionResult, string) void
+Query(IncompleteDate) AuditEntry[]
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
AuditLogger --> AuditEntry : "produces"
AuditLogger --> AuditEntryData : "persists"
AuditLogger --> ITimeStorage : "uses"
```

**Diagram sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [ITimeStorage.cs:22-50](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L22-L50)
- [IncompleteDate.cs:27-98](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L27-L98)

### UserFrequencyCache
- Purpose: high-frequency, in-memory cache for permission decisions with prefix-based matching and expiration
- Design: two lists (conceptually “HighAllow” and “HighDeny”) backed by a single list; prefix match on resource; expiration per entry
- Operations:
  - Record: update existing entry for same (type, prefix) or add new; cleans expired entries after insert
  - Query: iterate entries; skip expired; match type and resource prefix; return first match
  - Remove/GetAll/Clear: maintenance operations
- Concurrency: internal lock for thread safety
- Expiration: configurable default; custom per-entry expiration supported

```mermaid
classDiagram
class UserFrequencyCache {
-ILogger _logger
-CachedPermission[] _cache
-TimeSpan _expiration
-object _lock
+int Count
+UserFrequencyCache(TimeSpan?)
+Record(PermissionType, string, PermissionResult, bool, TimeSpan?) void
+Query(PermissionType, string) PermissionResult?
+Remove(PermissionType, string) bool
+Clear() void
+GetAll() CachedPermission[]
-CleanExpired() void
}
class CachedPermission {
+PermissionType PermissionType
+ResourcePrefix string
+Result PermissionResult
+CreatedAt DateTime
+ExpiresAt DateTime
+bool IsExpired
}
UserFrequencyCache --> CachedPermission : "stores"
```

**Diagram sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)

### PermissionManager
- Purpose: central coordinator for permission decisions across cache, callback, curator user prompt, and global ACL
- Decision flow:
  - Query cache first; if hit, audit and return
  - Evaluate callback; if not AskUser, audit and return
  - Curator: prompt user; record decision in cache; audit and return
  - Non-curator: query GlobalACL; if match, audit and return
  - Default deny with audit
- Audit hook: protected virtual AuditLog delegates to AuditLogger via ServiceLocator

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Q1["Query UserFrequencyCache"]
Q1 --> |Hit| A1["AuditLog 'Frequency cache'"] --> R1["Return allowed/denied"]
Q1 --> |Miss| Q2["Evaluate IPecmissionCallback"]
Q2 --> |Allowed/Denied| A2["AuditLog 'Callback'"] --> R2["Return allowed/denied"]
Q2 --> |AskUser| C1{"Is Curator?"}
C1 --> |Yes| P1["AskUser via IPermissionAskHandler"] --> R3["Record in cache (optional)"] --> A3["AuditLog 'User decision (curator)'"] --> R4["Return allowed/denied"]
C1 --> |No| Q3["Query GlobalACL"]
Q3 --> |Match| A4["AuditLog 'Global ACL'"] --> R5["Return allowed/denied"]
Q3 --> |No match| A5["AuditLog 'No matching rule, default deny'"] --> R6["Return denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [AuditLogger.cs:231-235](file://src/SiliconLife.Core/Security/AuditLogger.cs#L231-L235)

### GlobalACL
- Purpose: shared, prefix-matching ACL rules across all silicon beings
- Persistence: optional IStorage; loads/saves rules to a logical key
- Query: first-match-wins semantics; returns null if no match
- Management: add/remove rules; enumerate all rules

```mermaid
classDiagram
class GlobalACL {
-ILogger _logger
-AclRule[] _rules
-IStorage _storage
-object _lock
-string RulesKey
+int RuleCount
+GlobalACL()
+GlobalACL(IStorage)
+Query(PermissionType, string) PermissionResult?
+AddRule(AclRule) void
+RemoveRule(PermissionType, string) int
+GetAllRules() AclRule[]
-SaveToStorage() void
-LoadFromStorage() void
}
class AclRule {
+PermissionType PermissionType
+ResourcePrefix string
+Result PermissionResult
+Description string?
}
GlobalACL --> AclRule : "manages"
GlobalACL --> IStorage : "persists"
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

### Token Usage Audit (Complementary to Permission Audit)
- TokenUsageAuditManager: records and queries token usage for AI clients; supports grouping and summaries
- TokenUsageRecord: immutable record of a single AI request’s token usage
- Web API: audit summary, trend, and export endpoints

```mermaid
sequenceDiagram
participant Client as "Client"
participant AC as "AuditController"
participant TUAM as "TokenUsageAuditManager"
participant ITS as "ITimeStorage"
Client->>AC : GET /api/audit/summary?timeRange=...
AC->>TUAM : QuerySummary(TokenUsageQuery)
TUAM->>ITS : Query<TokenUsageRecordData>(key, range)
ITS-->>TUAM : List<TimeEntry<TokenUsageRecordData>>
TUAM-->>AC : TokenUsageSummary
AC-->>Client : JSON summary
Client->>AC : GET /api/audit/trend?timeRange=...
AC->>TUAM : QueryRecords(TokenUsageQuery)
TUAM->>ITS : Query<TokenUsageRecordData>(key, range)
ITS-->>TUAM : List<TimeEntry<TokenUsageRecordData>>
TUAM-->>AC : List<TokenUsageRecord>
AC-->>Client : JSON trend points
Client->>AC : GET /api/audit/export?timeRange=...
AC->>TUAM : QueryRecords(TokenUsageQuery)
TUAM-->>AC : List<TokenUsageRecord>
AC-->>Client : CSV export
```

**Diagram sources**
- [AuditController.cs:60-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L427)
- [TokenUsageAuditManager.cs:75-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L187)
- [ITimeStorage.cs:46-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L46-L57)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenUsageRecord.cs:20-73](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs#L20-L73)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

## Dependency Analysis
- AuditLogger depends on:
  - In-memory console output and ILogger for diagnostics
  - ITimeStorage for persistence; optional; absence disables persistence
- UserFrequencyCache is memory-only; no persistence
- PermissionManager depends on:
  - UserFrequencyCache for speed
  - IPermissionCallback for domain rules
  - IPermissionAskHandler for curator user prompts
  - GlobalACL for shared rules
  - AuditLogger for compliance logging
- TokenUsageAuditManager depends on ITimeStorage for persistence and IncompleteDate for time-range queries
- Web AuditController depends on TokenUsageAuditManager and SiliconBeingManager for rendering

```mermaid
graph LR
AL["AuditLogger"] --> ITS["ITimeStorage"]
AL --> ID["IncompleteDate"]
UFC["UserFrequencyCache"] --> PR["PermissionResult"]
PM["PermissionManager"] --> UFC
PM --> ACL["GlobalACL"]
PM --> AL
PM --> PT["PermissionType"]
PM --> PR
TUAM["TokenUsageAuditManager"] --> ITS
TUAM --> ID
AC["AuditController"] --> TUAM
AC --> VM["AuditViewModel"]
```

**Diagram sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [AuditController.cs:18-472](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L18-L472)

## Performance Considerations
- UserFrequencyCache
  - Time complexity: O(n) per Query/Record due to linear scan; acceptable for typical small-to-medium caches
  - Optimization strategies:
    - Keep resource prefixes granular but minimal to reduce scan cost
    - Tune expiration to balance freshness and memory footprint
    - Monitor Count and adjust cache expiration based on observed usage patterns
  - Hit rate monitoring: inspect logs for “Frequency cache hit/miss” to estimate effectiveness
- PermissionManager
  - Cache-first design minimizes callback and ACL overhead
  - Consider batching frequent checks if workload permits
- AuditLogger
  - Optional persistence avoids I/O on hot paths; console output remains
  - Query performance scales with ITimeStorage backend; use narrow IncompleteDate ranges
- TokenUsageAuditManager
  - Efficient time-range queries; grouping reduces post-processing cost
  - Export endpoint streams CSV to avoid large in-memory payloads

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- AuditLogger
  - Persistence failures: errors are logged via ILogger; verify ITimeStorage availability and permissions
  - Query failures: exceptions caught and logged; returns empty list; confirm key and time range
- UserFrequencyCache
  - Unexpected misses: verify resource prefix casing and type match; expired entries are cleaned automatically
  - Memory growth: monitor Count; adjust expiration; use Remove to prune stale entries
- PermissionManager
  - Frequent AskUser: indicates missing callback or ACL rules; configure GlobalACL or IPermissionCallback
  - Audit gaps: ensure AuditLogger is wired via ServiceLocator and not disabled
- TokenUsageAuditManager
  - Empty summaries: verify ITimeStorage presence and correct time range selection
  - Export returns no data: confirm query filters and time range

**Section sources**
- [AuditLogger.cs:114-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L114-L122)
- [UserFrequencyCache.cs:187-194](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L187-L194)
- [ILogger.cs:19-179](file://src/SiliconLife.Core/Logging/ILogger.cs#L19-L179)
- [LogEntry.cs:19-84](file://src/SiliconLife.Core/Logging/LogEntry.cs#L19-L84)

## Conclusion
The Audit Logging and User Frequency Cache systems provide a robust, high-performance foundation for permission enforcement and compliance. UserFrequencyCache accelerates permission checks for frequent patterns, while AuditLogger ensures auditable traces of all decisions. TokenUsageAuditManager complements permission auditing with AI token usage insights. Together, they enable scalable, observable, and defensible permission control suitable for high-volume environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Audit Log Structure and Event Recording
- AuditEntry fields: timestamp, caller ID, permission type, resource, result, reason
- AuditEntryData: serializable payload for persistence
- Recording: AuditLogger.Log creates AuditEntry, serializes to AuditEntryData, writes to ITimeStorage if available, and prints to console
- Retrieval: AuditLogger.Query maps persisted entries back to AuditEntry for consumers

**Section sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L129-L162)

### Compliance Reporting Capabilities
- Permission audit: query by time range; group by reason, type, or resource prefix
- Token usage audit: summary by client type and being; trend charts; CSV export
- Web endpoints:
  - Summary: request counts and token totals grouped by client and being
  - Trend: hourly/day/month/year breakdowns
  - Export: CSV download of raw records

**Section sources**
- [AuditController.cs:60-186](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L60-L186)
- [AuditController.cs:188-235](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L188-L235)
- [AuditController.cs:390-427](file://src/SiliconLife.Default/Web/Controllers/AuditController.cs#L390-L427)
- [TokenUsageAuditManager.cs:120-146](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L120-L146)

### Configuring Audit Policies and Analyzing Patterns
- Configure GlobalACL rules for shared access control; use prefix matching to target resources
- Enable persistence for AuditLogger and TokenUsageAuditManager by wiring ITimeStorage
- Use IncompleteDate ranges to focus queries on relevant periods
- Monitor cache effectiveness via logs and adjust expiration to balance hit rate and memory usage

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [ITimeStorage.cs:46-57](file://src/SiliconLife.Core/Storage/ITimeStorage.cs#L46-L57)
- [IncompleteDate.cs:99-119](file://src/SiliconLife.Core/Time/IncompleteDate.cs#L99-L119)
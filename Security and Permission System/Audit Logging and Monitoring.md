# Audit Logging and Monitoring

<cite>
**Referenced Files in This Document**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the audit logging and monitoring capabilities for permission decisions, including how every decision is recorded with caller identity, permission type, resource, result, and reason. It documents the audit log format, storage backends, query interfaces, and provides examples for analysis, dashboards, and compliance reporting. It also covers the high-frequency user decision cache and its performance impact, as well as retention policies and data privacy considerations.

## Project Structure
The audit system spans several layers:
- Decision orchestration and auditing: PermissionManager and AuditLogger
- High-frequency caching: UserFrequencyCache
- Time-indexed persistence: ITimeStorage with FileSystemTimeStorage and SpeedyTimeStorage implementations
- Web query interface: AuditController exposing REST endpoints
- Token usage audit (adjacent): TokenUsageAuditManager and TokenAuditTool

```mermaid
graph TB
subgraph "Decision Layer"
PM["PermissionManager"]
AFC["UserFrequencyCache"]
AL["AuditLogger"]
end
subgraph "Persistence Layer"
ITS["ITimeStorage"]
FTS["FileSystemTimeStorage"]
STS["SpeedyTimeStorage"]
end
subgraph "Web Interface"
AC["AuditController"]
end
PM --> AFC
PM --> AL
AL --> ITS
ITS --> FTS
ITS --> STS
AC --> AL
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

## Core Components
- AuditEntry: Immutable record capturing timestamp, callerId, permissionType, resource, result, and reason.
- AuditLogger: Persists permission decisions to time-indexed storage and exposes a query API.
- PermissionManager: Orchestrates permission checks across frequency cache, callbacks, curator ask handler, and global ACL; emits audit entries via AuditLogger.
- UserFrequencyCache: In-memory cache for high-frequency user decisions with prefix matching and configurable expiration.
- ITimeStorage: Abstraction for time-indexed storage supporting write/read/query by key and time range.
- FileSystemTimeStorage and SpeedyTimeStorage: Concrete backends for on-disk JSON files and compressed pack-based storage.
- AuditController: Web controller providing list, summary, and beings endpoints for audit data.

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

## Architecture Overview
End-to-end flow for a permission decision:
- Caller invokes PermissionManager.CheckPermission
- Frequency cache is checked first; if hit, decision is returned and audited
- If not cached, domain callback is evaluated; non-AskUser results are audited
- For AskUser or no callback:
  - Curator path triggers user confirmation via ask handler; result is cached optionally and audited
  - Non-curator path consults GlobalACL; default deny if no rule matches
- Every branch logs an audit entry through AuditLogger into ITimeStorage

```mermaid
sequenceDiagram
participant Client as "Caller"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AL as "AuditLogger"
participant TS as "ITimeStorage"
Client->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache Hit
Cache-->>PM : Result
PM->>AL : Log(result, reason="Frequency cache")
PM-->>Client : Allowed/Denied
else Cache Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
CB-->>PM : Result
PM->>AL : Log(result, reason="Callback")
PM-->>Client : Allowed/Denied
else Callback returns AskUser or no callback
alt IsCurator
PM->>AH : AskUser(...)
AH-->>PM : {Allowed, AddToCache, CacheDuration}
PM->>Cache : Record(type, resource, result, opt-in, duration)
PM->>AL : Log(result, reason="User decision (curator)")
PM-->>Client : Allowed/Denied
else Not Curator
PM->>ACL : Query(type, resource)
alt ACL has rule
ACL-->>PM : Result
PM->>AL : Log(result, reason="Global ACL")
PM-->>Client : Allowed/Denied
else No rule
PM->>AL : Log(Denied, reason="No matching rule, default deny")
PM-->>Client : Denied
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)

## Detailed Component Analysis

### Audit Entry Model and Logger
- AuditEntry fields: Timestamp, CallerId, PermissionType, Resource, Result, Reason.
- AuditLogger.Log writes to ITimeStorage under a fixed key and also emits structured log lines.
- AuditLogger.Query supports time-range filtering and returns a list of AuditEntry.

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
class AuditLogger {
-_timeStorage : ITimeStorage?
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
class ITimeStorage {
<<interface>>
+Write(key, timestamp, data) void
+Query(key, range) TimeEntry[]
}
AuditLogger --> ITimeStorage : "persists"
```

**Diagram sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

### Permission Manager Orchestration
- Priority chain: frequency cache → callback → (curator ask handler or global ACL).
- Emits audit entries for each decision path with a human-readable reason.
- Provides EvaluatePermission for pre-evaluation without prompting.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> CacheQ["Query frequency cache"]
CacheQ --> |Hit| CacheHit["Return cached result<br/>Audit: 'Frequency cache'"]
CacheQ --> |Miss| CallbackEval["Evaluate callback"]
CallbackEval --> |Allowed/Denied| CBRes["Audit: 'Callback'"]
CallbackEval --> |AskUser or null| Branch{"Is Curator?"}
Branch --> |Yes| Ask["AskUser via handler"]
Ask --> CacheRec["Record in cache (opt-in)"]
Ask --> AuditUser["Audit: 'User decision (curator)'"]
Branch --> |No| ACLQ["Query GlobalACL"]
ACLQ --> |Rule found| ACLRes["Audit: 'Global ACL'"]
ACLQ --> |No rule| DefaultDeny["Audit: 'No matching rule, default deny'"]
CacheHit --> End(["Return"])
CBRes --> End
AuditUser --> End
ACLRes --> End
DefaultDeny --> End
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### High-Frequency User Decision Cache
- Purpose: Reduce repeated prompts for frequent decisions.
- Behavior: Prefix match on resource; configurable expiration; thread-safe operations.
- Opt-in recording: Only when user explicitly chooses to cache.

```mermaid
classDiagram
class CachedPermission {
+PermissionType
+ResourcePrefix
+Result
+CreatedAt
+ExpiresAt
+IsExpired() bool
}
class UserFrequencyCache {
-_cache : CachedPermission[]
-_expiration : TimeSpan
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
+Remove(type, resourcePrefix) bool
+Clear() void
+GetAll() CachedPermission[]
}
UserFrequencyCache --> CachedPermission : "manages"
```

**Diagram sources**
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

**Section sources**
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

### Storage Backends and Data Format
- ITimeStorage defines time-indexed APIs: Write/Read/Query/Delete/Search/Count/Range deletion.
- FileSystemTimeStorage:
  - Path layout: {key}/{yyyy}/{MM}/{dd}/{HH}/{mm}/{ss}.json
  - Each file contains one or more single-line JSON records.
  - Supports search over Content/Keywords properties and level-based queries.
- SpeedyTimeStorage:
  - Same logical path layout but backed by a compressed pack file.
  - Uses arrays per timestamp path and upsert logic based on Id property.

```mermaid
graph LR
AL["AuditLogger"] --> ITS["ITimeStorage"]
ITS --> FTS["FileSystemTimeStorage<br/>{key}/{yyyy}/{MM}/.../{ss}.json"]
ITS --> STS["SpeedyTimeStorage<br/>Pack-backed .spk"]
```

**Diagram sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)

**Section sources**
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)

### Web Query Interfaces
- AuditController exposes:
  - /audit (UI page)
  - /api/audit/list (paginated list with filters: permissionType, result, beingId, date range)
  - /api/audit/summary (counts by result within optional date range)
  - /api/audit/beings (distinct callers with display names)
- The controller uses AuditLogger.Query and applies additional client-side filters where needed.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant AC as "AuditController"
participant AL as "AuditLogger"
participant TS as "ITimeStorage"
Browser->>AC : GET /api/audit/list?page=1&permissionType=FileAccess&result=Allowed&startDate=...&endDate=...
AC->>AL : Query(range)
AL->>TS : Query("audit", range)
TS-->>AL : List~TimeEntry~
AL-->>AC : List~AuditEntry~
AC->>AC : Apply filters & pagination
AC-->>Browser : JSON {entries,total,page,totalPages}
```

**Diagram sources**
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)

**Section sources**
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

### Token Usage Audit (Adjacent Capability)
- TokenUsageAuditManager persists token usage records using ITimeStorage under a separate key.
- TokenAuditTool provides summary and trend actions for administrators.
- Useful for correlating AI activity with permission decisions.

**Section sources**
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenUsageQuery.cs](file://src/SiliconLife.Core/Audit/TokenUsageQuery.cs)
- [TokenUsageRecord.cs](file://src/SiliconLife.Core/Audit/TokenUsageRecord.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache (in-memory optimization)
  - IPermissionCallback (domain rules)
  - IPermissionAskHandler (curator prompt)
  - GlobalACL (non-curator fallback)
  - AuditLogger (via ServiceLocator)
- AuditLogger depends on ITimeStorage abstraction.
- Two concrete backends implement ITimeStorage:
  - FileSystemTimeStorage (on-disk JSON)
  - SpeedyTimeStorage (pack-backed)
- AuditController depends on AuditLogger and BeingManager for display names.

```mermaid
graph TB
PM["PermissionManager"] --> AFC["UserFrequencyCache"]
PM --> AL["AuditLogger"]
AL --> ITS["ITimeStorage"]
ITS --> FTS["FileSystemTimeStorage"]
ITS --> STS["SpeedyTimeStorage"]
AC["AuditController"] --> AL
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)
- [FileSystemTimeStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemTimeStorage.cs)
- [SpeedyTimeStorage.cs](file://src/SiliconLife.Fast/Storage/SpeedyTimeStorage.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

## Performance Considerations
- Frequency cache reduces repeated prompts and I/O:
  - O(n) scan over cached entries with early exit on first prefix match.
  - Expiration cleanup runs on insert; consider periodic background cleanup for very large caches.
- Persistence overhead:
  - FileSystemTimeStorage performs directory scans for queries; prefer narrower time ranges and use Search for keyword-based lookups.
  - SpeedyTimeStorage reduces disk footprint and may improve read/write throughput due to pack compression.
- Pagination and server-side filtering:
  - Use page size and precise date ranges in /api/audit/list to limit memory and CPU usage.
- Concurrency:
  - Both storage backends use locks; avoid excessive concurrent wide-range queries.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Missing persistence:
  - If AuditLogger is constructed without ITimeStorage, Query returns empty lists and persistence is skipped.
- Storage exceptions:
  - AuditLogger catches and logs errors during Write/Query; check application logs for warnings about persistence failures.
- Web UI shows no data:
  - Ensure AuditController can resolve AuditLogger from ServiceLocator and that ITimeStorage is configured.
- Slow queries:
  - Narrow date ranges, filter by permissionType/result/beingId, and prefer QueryLatest or level-based queries when appropriate.

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [AuditController.cs](file://src/SiliconLife.App/Web/Controllers/AuditController.cs)

## Conclusion
The system captures every permission decision with full context and persists it in a time-indexed store. A high-frequency cache optimizes repeated decisions while preserving auditability. Flexible storage backends support both simple filesystem layouts and compact pack formats. Web endpoints enable practical analysis, dashboards, and compliance reporting. Proper retention and privacy controls should be applied at the storage layer to meet operational and regulatory requirements.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Audit Log Format
- Key: "audit"
- Payload fields:
  - CallerId: GUID of the silicon being
  - PermissionType: enum value
  - Resource: string path or identifier
  - Result: Allowed | Denied | AskUser
  - Reason: human-readable explanation of the decision source
- Timestamp: second-level precision stored in hierarchical directories

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ITimeStorage.cs](file://src/SiliconLife.Core/Storage/ITimeStorage.cs)

### Example Analyses and Dashboards
- Security monitoring dashboard:
  - Real-time counts of ALLOW vs DENY vs ASK
  - Top denied resources and callers
  - Alerts on unusual spikes in ASK or DENY events
- Compliance reporting:
  - Export filtered audit entries by date range and permission type
  - Summarize decisions per being and per resource category
- Operational insights:
  - Correlate denied requests with tool/action categories
  - Track effectiveness of user-approved cache entries over time

[No sources needed since this section provides general guidance]

### Retention Policies and Data Privacy
- Retention:
  - Use DeleteRange to purge entries older than policy-defined windows.
  - Prefer monthly or daily rollups for long-term archival if needed.
- Privacy:
  - Avoid storing sensitive payloads in Resource or Reason unless necessary.
  - Restrict access to audit endpoints and ensure only authorized users can export data.
- Integrity:
  - Store immutable entries; do not overwrite existing timestamps.
  - Validate storage backend integrity and backups regularly.

[No sources needed since this section provides general guidance]
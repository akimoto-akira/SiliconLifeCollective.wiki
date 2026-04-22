# User Frequency Caching

<cite>
**Referenced Files in This Document**
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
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

## Introduction
This document explains the UserFrequencyCache system that implements rate limiting and usage monitoring for user permissions. It focuses on the caching mechanism, frequency tracking algorithms, and quota enforcement strategies. It also covers cache key generation, expiration policies, memory management, and integration with permission checking workflows. Practical guidance is included for configuring frequency limits, implementing custom caching strategies, and monitoring user activity patterns.

## Project Structure
The UserFrequencyCache resides in the security subsystem alongside the permission manager, global ACL, and permission callback interfaces. The web layer integrates with the permission system to collect user decisions and optionally cache them.

```mermaid
graph TB
subgraph "Security Core"
UFC["UserFrequencyCache<br/>Memory-only cache with prefix matching"]
PM["PermissionManager<br/>Permission orchestration"]
GACL["GlobalACL<br/>Shared ACL rules"]
IPCB["IPermissionCallback<br/>Domain-specific rules"]
IPAH["IPermissionAskHandler<br/>User prompt handler"]
end
subgraph "Web Layer"
PR["PermissionRequestController<br/>User consent UI and cache preferences"]
end
PM --> UFC
PM --> IPCB
PM --> GACL
PM --> IPAH
PR --> PM
```

**Diagram sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionRequestController.cs:19-200](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L200)

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionRequestController.cs:19-200](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L200)

## Core Components
- UserFrequencyCache: In-memory cache for high-frequency permission decisions with prefix-based matching and configurable expiration.
- PermissionManager: Orchestrates permission checks, prioritizing frequency cache hits, domain callbacks, and user/global controls.
- GlobalACL: Shared, persisted ACL with prefix matching rules.
- PermissionType and PermissionResult: Enumerations defining permission categories and outcomes.
- IPermissionCallback and IPermissionAskHandler: Extension points for domain rules and user prompts.

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

## Architecture Overview
The permission system follows a strict priority chain. UserFrequencyCache provides fast, memory-only decisions for frequent resources. If absent, domain-specific callbacks are consulted. If still unresolved, the system defers to the user (via IM) or falls back to GlobalACL for non-curator beings.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant GACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : PermissionResult?
PM->>PM : AuditLog(reason="Frequency cache")
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Decision
PM->>PM : AuditLog(reason="Callback")
PM-->>Caller : Allowed/Denied
else AskUser
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult{Allowed, AddToCache, CacheDuration}
PM->>UFC : Record(type, resource, result, AddToCache, CacheDuration)
PM->>PM : AuditLog(reason="User decision (curator)/Global ACL")
PM-->>Caller : Allowed/Denied
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

## Detailed Component Analysis

### UserFrequencyCache
- Purpose: High-frequency permission decision cache with memory-only storage and configurable expiration.
- Key behaviors:
  - Prefix-based matching: stores resource prefixes and matches incoming resources against them.
  - Expiration: per-entry expiration derived from default or custom durations.
  - Thread-safety: internal lock synchronizes all mutations and reads.
  - Cleanup: automatic removal of expired entries during writes and explicit cleanup.
- Cache key generation:
  - Composite key: (PermissionType, ResourcePrefix).
  - Matching: incoming resource must start with stored ResourcePrefix (case-insensitive).
- Expiration policy:
  - Default: one hour if unspecified.
  - Custom: per-entry override via Record’s customExpiration parameter.
- Memory management:
  - In-memory List<CachedPermission>.
  - Periodic cleanup removes expired entries.
  - No eviction on size thresholds; growth bounded by usage and expiration.

```mermaid
classDiagram
class UserFrequencyCache {
-CachedPermission[] _cache
-TimeSpan _expiration
-object _lock
+int Count
+UserFrequencyCache(expiration)
+void Record(permissionType, resource, result, addToCache, customExpiration)
+PermissionResult? Query(permissionType, resource)
+bool Remove(permissionType, resourcePrefix)
+void Clear()
+CachedPermission[] GetAll()
-void CleanExpired()
}
class CachedPermission {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+DateTime CreatedAt
+DateTime ExpiresAt
+bool IsExpired
}
UserFrequencyCache --> CachedPermission : "stores"
```

**Diagram sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

### PermissionManager Integration
- Priority chain:
  1) UserFrequencyCache.Query
  2) IPermissionCallback.Evaluate
  3) IPermissionAskHandler.AskUser (curator) or GlobalACL.Query (non-curator)
- Recording user decisions:
  - On AskUser, PermissionManager records the decision into UserFrequencyCache with user-selected cache preferences and duration.
- Audit logging:
  - Logs reason for each decision (e.g., “Frequency cache”, “Callback”, “User decision (curator)”, “Global ACL”).

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QueryCache["Query frequency cache"]
QueryCache --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| AuditCache["AuditLog(Frequency cache)"] --> ReturnCache["Return Allowed/Denied"]
CacheHit --> |No| Callback{"Callback present?"}
Callback --> |Yes| EvalCallback["Evaluate(domain rules)"]
EvalCallback --> CallbackDecision{"Allowed/Denied/AskUser"}
CallbackDecision --> |Allowed| AuditCallback["AuditLog(Callback)"] --> ReturnAllowed["Return Allowed"]
CallbackDecision --> |Denied| AuditCallback2["AuditLog(Callback)"] --> ReturnDenied["Return Denied"]
CallbackDecision --> |AskUser| Curator{"Is Curator?"}
Callback --> |No| Curator
Curator --> |Yes| AskUser["AskUser(IM)"]
AskUser --> Record["Record decision in frequency cache"]
Record --> AuditUser["AuditLog(User decision)"] --> ReturnUser["Return Allowed/Denied"]
Curator --> |No| GlobalACL["Query(Global ACL)"]
GlobalACL --> ACLHit{"ACL match?"}
ACLHit --> |Yes| AuditACL["AuditLog(Global ACL)"] --> ReturnACL["Return Allowed/Denied"]
ACLHit --> |No| DefaultDeny["Default deny"] --> ReturnDeny["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### GlobalACL and Domain Callbacks
- GlobalACL:
  - Prefix-matching rules applied in order; first match wins.
  - Optional persistence via IStorage.
- IPermissionCallback:
  - Provides domain-specific rules (e.g., network whitelists, file path safety).
- Together with UserFrequencyCache, they form a layered permission strategy:
  - Fastest: UserFrequencyCache for repeated decisions.
  - Next: Domain rules for specialized contexts.
  - Final fallback: Global rules or user prompts.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

### Web Integration for Cache Preferences
- The web controller renders a permission dialog allowing users to:
  - Approve or deny a request.
  - Optionally enable caching of the decision.
  - Select a cache duration (e.g., hours/days).
- The controller captures user choices and forwards them to the permission system, which records the decision into UserFrequencyCache accordingly.

**Section sources**
- [PermissionRequestController.cs:77-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L77-L165)

## Dependency Analysis
- UserFrequencyCache depends on:
  - PermissionType and PermissionResult for keys and outcomes.
  - Logger for tracing and cleanup messages.
- PermissionManager composes:
  - UserFrequencyCache, IPermissionCallback, IPermissionAskHandler, and GlobalACL.
- Web layer depends on PermissionManager to surface user prompts and capture cache preferences.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> IPCB["IPermissionCallback"]
PM --> IPAH["IPermissionAskHandler"]
PM --> GACL["GlobalACL"]
PR["PermissionRequestController"] --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionRequestController.cs:19-200](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L200)

**Section sources**
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionRequestController.cs:19-200](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L200)

## Performance Considerations
- Cache hit strategy:
  - Prefix-based matching reduces lookup cost compared to full-path comparisons.
  - Memory-only storage avoids disk/network latency.
- Concurrency:
  - Internal lock ensures thread-safe operations; consider minimizing contention by batching updates or reducing concurrent writes.
- Expiration:
  - Automatic cleanup keeps cache size manageable; tune default expiration to balance freshness and hit rate.
- Monitoring:
  - Use GetAll and Count to observe cache growth and hit rates.
  - Enable logging to track misses and cleanups.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Symptom: Frequent cache misses despite repeated requests
  - Verify resource paths use the intended prefixes; remember matching is prefix-based.
  - Confirm expiration is not too short for the workload.
- Symptom: Unexpected denials after cache appears populated
  - Check for expired entries; CleanExpired runs on writes but may be delayed.
  - Inspect permission type mismatches; cache keys are composite (type, prefix).
- Symptom: Memory growth over time
  - Ensure cleanup occurs; default behavior removes expired entries.
  - Consider shorter default expiration or periodic Clear() if needed.
- Symptom: Incorrect cache duration
  - Confirm user selections in the web UI and that addToCache is enabled when desired.

**Section sources**
- [UserFrequencyCache.cs:124-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L195)

## Conclusion
UserFrequencyCache provides a lightweight, memory-only mechanism to accelerate permission decisions for frequently accessed resources. Combined with PermissionManager’s priority chain, it enables responsive user experiences while preserving security through user prompts and global rules. Proper configuration of expiration and prefix strategies, along with monitoring, ensures optimal performance and reliability.
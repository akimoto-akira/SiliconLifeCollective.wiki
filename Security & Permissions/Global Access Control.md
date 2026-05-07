# Global Access Control

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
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
This document explains the Global Access Control (GlobalACL) system that centralizes permission enforcement across silicon beings. It covers the centralized architecture, user frequency caching, default permission callbacks, ACL decision-making, cache invalidation, and performance optimizations. It also documents integration points with permission enforcement factories, user prompts, and auditing, along with practical examples, security boundary management, and scalability considerations.

## Project Structure
The GlobalACL system spans several assemblies:
- Core security primitives and managers
- Default permission callback with platform-aware rules
- Web UI and CLI tools for managing ACL and evaluating permissions
- Stream factory enforcing file access permissions
- Audit logging for compliance and diagnostics

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
GA["GlobalACL"]
UFC["UserFrequencyCache"]
IPCB["IPermissionCallback"]
DPB["DefaultPermissionCallback"]
IPA["IPermissionAskHandler"]
IMH["IMPermissionAskHandler"]
PR["PermissionResult"]
PT["PermissionType"]
AL["AuditLogger"]
end
subgraph "Integration Points"
PSF["PermissionedStreamFactory"]
PTOL["PermissionTool"]
PC["PermissionController"]
end
PM --> UFC
PM --> GA
PM --> IPCB
PM --> IPA
IPCB --> DPB
IPA --> IMH
PSF --> PM
PTOL --> PM
PC --> GA
PM --> AL
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Core Components
- GlobalACL: Centralized, prefix-matching rule table persisted to storage. First-match-wins semantics with optional descriptions.
- UserFrequencyCache: High-frequency memory-only cache for user decisions with expiration and prefix-based lookup.
- PermissionManager: Orchestrates decision-making across frequency cache, domain-specific callbacks, and user prompts or global ACL fallback.
- DefaultPermissionCallback: Provides platform-aware rules for network, command-line, and file access.
- PermissionedStreamFactory: Enforces file access permissions before creating streams.
- PermissionTool and PermissionController: Management surfaces for evaluating permissions and manipulating ACL rules.
- AuditLogger: Persistent audit trail of decisions for compliance and diagnostics.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Architecture Overview
The system follows a layered, prioritized decision pipeline:
1. Frequency cache (memory-only, per-being)
2. Domain-specific callback (e.g., DefaultPermissionCallback)
3. Curator path: IM-based user prompt
4. Non-curator path: Global ACL rules
5. Default deny when no rule matches

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant IM as "IPermissionAskHandler"
participant GA as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : Allowed/Denied
PM-->>Caller : Decision
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Decision
else AskUser
alt Caller is Curator
PM->>IM : AskUser(callerId, type, resource)
IM-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, cachePref)
PM-->>Caller : Decision
else Not Curator
PM->>GA : Query(type, resource)
alt Match
GA-->>PM : Allowed/Denied
PM-->>Caller : Decision
else No match
PM-->>Caller : Deny (default)
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### GlobalACL
- Purpose: Centralized, shared ACL persisted to storage.
- Features:
  - Prefix-based matching (case-insensitive).
  - First-match-wins policy.
  - CRUD operations for rules with persistence.
  - Optional descriptions for auditability.
- Persistence: Writes/reads a typed array of rules keyed by a constant string.
- Concurrency: Lock-protected list mutation and access.

```mermaid
classDiagram
class GlobalACL {
-AclRule[] _rules
-IStorage _storage
-object _lock
+int RuleCount
+GlobalACL()
+GlobalACL(storage)
+PermissionResult? Query(permissionType, resource)
+void AddRule(rule)
+int RemoveRule(permissionType, resourcePrefix)
+AclRule[] GetAllRules()
-void SaveToStorage()
-void LoadFromStorage()
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### UserFrequencyCache
- Purpose: High-frequency user decisions cached in memory with expiration.
- Features:
  - Prefix-based lookup.
  - Expiration control per entry or default.
  - Opt-in recording (explicit user choice).
  - Cleanup of expired entries.
- Complexity:
  - Query: O(n) over cached entries.
  - Record: O(n) with update or insert; cleanup amortized.

```mermaid
classDiagram
class UserFrequencyCache {
-CachedPermission[] _cache
-TimeSpan _expiration
-object _lock
+int Count
+UserFrequencyCache(expiration?)
+void Record(permissionType, resource, result, addToCache, customExpiration?)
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
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### PermissionManager
- Purpose: Per-being permission orchestrator implementing the decision pipeline.
- Priority:
  1) Frequency cache
  2) Domain-specific callback
  3) Curator: IM ask handler
  4) Non-curator: Global ACL
  5) Default deny
- Additional APIs:
  - EvaluatePermission: read-only pre-evaluation without prompting.
  - AuditLog hook for persistence.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Q1["Query Frequency Cache"]
Q1 --> Hit{"Cache Hit?"}
Hit --> |Yes| ReturnCache["Return cached decision"]
Hit --> |No| Q2["Callback Evaluate"]
Q2 --> CBRes{"Allowed/Denied?"}
CBRes --> |Yes| ReturnCB["Return callback decision"]
CBRes --> |No| Curator{"Is Curator?"}
Curator --> |Yes| Ask["AskUser via IM"]
Ask --> Record["Record decision in cache"]
Record --> ReturnAsk["Return user decision"]
Curator --> |No| Q3["Query Global ACL"]
Q3 --> ACLRes{"Match?"}
ACLRes --> |Yes| ReturnACL["Return ACL decision"]
ACLRes --> |No| Deny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### DefaultPermissionCallback
- Purpose: Provides default rules for network, command-line, and file access.
- Network:
  - Loopback/private ranges, whitelisted domains, blacklisted domains, and ask-user categories.
- Command-line:
  - OS-aware allowlists/denylists for read-only/system commands.
- File access:
  - Dangerous extensions, assembly/data directories, user/public directories, OS-specific system directories.
- Returns: Allowed, Denied, or AskUser.

```mermaid
flowchart TD
E(["Evaluate"]) --> Net{"NetworkAccess?"}
Net --> |Yes| EvalNet["EvaluateNetwork"]
Net --> |No| Cmd{"CommandLine?"}
Cmd --> |Yes| EvalCmd["EvaluateCommandLine"]
Cmd --> |No| FSA{"FileAccess?"}
FSA --> |Yes| EvalFS["EvaluateFileAccess"]
FSA --> |No| Fallback["Other types -> AskUser or Allowed"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

**Section sources**
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### PermissionedStreamFactory
- Purpose: Enforce file access permissions before creating streams.
- Enforcement:
  - Validates path and permission before opening FileStream.
  - Wraps underlying stream in a PermissionedStream wrapper with endian and varint helpers.
- SafePath: Emulates System.IO.Path with integrated permission checks for safe path operations.

```mermaid
sequenceDiagram
participant Plugin as "Plugin"
participant PSF as "PermissionedStreamFactory"
participant PM as "PermissionManager"
participant FS as "FileStream"
Plugin->>PSF : CreateReadStream/WriteStream(path)
PSF->>PSF : Normalize path
PSF->>PM : CheckPermission(FileAccess, path)
alt Allowed
PM-->>PSF : Allowed
PSF->>FS : Open FileStream
FS-->>PSF : Stream
PSF-->>Plugin : PermissionedStream
else Denied
PM-->>PSF : Denied
PSF-->>Plugin : null
end
```

**Diagram sources**
- [PermissionedStreamFactory.cs:351-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L487)

**Section sources**
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

### PermissionTool and PermissionController
- PermissionTool:
  - Evaluates permissions for a given being and resource.
  - Manages ACL rules (list/add/remove).
- PermissionController:
  - Web UI endpoints to list and save permission callback code for a being.
  - Integrates with dynamic compilation and storage.

```mermaid
sequenceDiagram
participant User as "User/Admin"
participant PT as "PermissionTool"
participant PM as "PermissionManager"
participant GA as "GlobalACL"
User->>PT : Execute(action=query_permission/manage_acl)
alt query_permission
PT->>PM : EvaluatePermission(type, resource)
PM-->>PT : Allowed/Denied/AskUser
PT-->>User : Status + Guidance
else manage_acl
PT->>GA : AddRule/RemoveRule/ListRules
GA-->>PT : Result
PT-->>User : Confirmation
end
```

**Diagram sources**
- [PermissionTool.cs:98-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L375)
- [PermissionController.cs:105-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L282)

**Section sources**
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)

### AuditLogger
- Purpose: Persist and query audit logs of permission decisions.
- Persistence: Writes to time-indexed storage keyed by date/time.
- Query: Range-based retrieval for reporting and compliance.

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on GlobalACL, UserFrequencyCache, IPermissionCallback, and IPermissionAskHandler.
  - DefaultPermissionCallback implements IPermissionCallback.
  - IMPermissionAskHandler implements IPermissionAskHandler.
  - PermissionedStreamFactory depends on PermissionManager for enforcement.
  - PermissionTool and PermissionController depend on PermissionManager and GlobalACL respectively.
- Cohesion:
  - Each component encapsulates a single responsibility (decision, caching, persistence, enforcement).
- External dependencies:
  - Storage interfaces (IStorage, ITimeStorage) enable pluggable persistence.
  - IM provider enables user prompts.

```mermaid
graph LR
PM["PermissionManager"] --> GA["GlobalACL"]
PM --> UFC["UserFrequencyCache"]
PM --> IPCB["IPermissionCallback"]
PM --> IPA["IPermissionAskHandler"]
DPB["DefaultPermissionCallback"] --> IPCB
IMH["IMPermissionAskHandler"] --> IPA
PSF["PermissionedStreamFactory"] --> PM
PTOL["PermissionTool"] --> PM
PC["PermissionController"] --> GA
PM --> AL["AuditLogger"]
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [PermissionTool.cs:26-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L375)
- [PermissionController.cs:18-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L282)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Performance Considerations
- Frequency cache:
  - Reduces repeated user prompts and callback evaluations for hot paths.
  - Prefix-based lookup is O(n) over cached entries; consider indexing strategies if cache size grows large.
- GlobalACL:
  - Linear scan over rules; keep rule counts reasonable and order frequently used prefixes earlier.
  - Persistence overhead occurs on add/remove; batching updates can reduce IO churn.
- DefaultPermissionCallback:
  - Hash sets and simple string checks are efficient; avoid excessive regex.
- Stream factory:
  - Permission checks occur per stream creation; reuse streams when possible to minimize overhead.
- Concurrency:
  - Internal locks protect mutable state; contention may arise under heavy concurrent permission checks. Consider partitioning caches per-being or sharding rules.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denied unexpectedly:
  - Use PermissionTool to evaluate the permission and inspect cache and callback outcomes.
  - Verify GlobalACL rules for conflicting prefixes.
- User prompts not appearing:
  - Confirm the being is a curator and IM provider is configured.
  - Check AskUser decisions recorded in frequency cache.
- Stream creation fails:
  - PermissionedStreamFactory logs debug messages; ensure path normalization and permissions.
- Audit trail missing:
  - Ensure AuditLogger is constructed with time storage and persistence is enabled.

**Section sources**
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionedStreamFactory.cs:351-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L487)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Conclusion
The GlobalACL system provides a robust, layered permission model with centralized control, user-driven caching, and domain-specific callbacks. It integrates tightly with enforcement factories and user prompts, while maintaining auditability and extensibility. Proper configuration of ACL rules, callback customization, and cache tuning ensures both security and performance at scale.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### ACL Decision-Making Summary
- Decision order: Frequency cache → Callback → Curator IM → Global ACL → Default deny.
- Cache invalidation: Manual removal by prefix or automatic expiration; bulk clear supported.
- Persistence: GlobalACL persists rules; AuditLogger persists decisions.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:150-170](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L150-L170)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

### Examples

- Configure a GlobalACL rule:
  - Use PermissionTool to add a rule with permission type, resource prefix, and result.
  - Example parameters: action=manage_acl, acl_action=add_rule, permission_type=network, resource_prefix=https://api.example.com/, acl_result=allow, description="Allow API access".

- Evaluate a permission:
  - Use PermissionTool to query a being’s permission for a resource.
  - Example parameters: action=query_permission, permission_type=filesystem, resource=/home/user/document.txt.

- Enforce file access:
  - Use PermissionedStreamFactory to create streams only when permission checks pass.

- Manage permission callback code:
  - Use PermissionController endpoints to fetch and save custom callback code for a being.

**Section sources**
- [PermissionTool.cs:213-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L375)
- [PermissionController.cs:105-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L282)
- [PermissionedStreamFactory.cs:351-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L487)

### Scalability and Distributed Patterns
- Centralized GlobalACL:
  - Suitable for homogeneous environments; consider sharding rules by tenant/domain if scaling horizontally.
- Frequency cache:
  - Keep per-being caches local; avoid cross-being sharing to prevent contention.
- Persistence:
  - Use scalable IStorage/ITimeStorage backends; batch writes for ACL updates.
- IM prompts:
  - Distribute IM providers per region or availability zone; ensure idempotent prompt handling.
- Observability:
  - Leverage AuditLogger for centralized monitoring and alerting on repeated AskUser decisions.

[No sources needed since this section provides general guidance]
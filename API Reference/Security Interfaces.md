# Security Interfaces

<cite>
**Referenced Files in This Document**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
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

## Introduction
This document provides comprehensive API documentation for the security framework interfaces that govern permission evaluation, interactive prompts, and decision outcomes. It covers:
- IPermissionCallback for custom permission evaluation logic
- IPermissionAskHandler for interactive permission requests
- PermissionResult for decision outcomes
- PermissionType enumeration with categories and security implications
It also includes examples of implementing custom policies, handling prompts, auditing decisions, best practices, performance considerations, and integration with external authentication systems.

## Project Structure
The permission system is implemented across core and application layers:
- Core interfaces and types define the contract and data model
- Default implementations provide out-of-the-box rules and UI-based prompting
- Supporting components manage caching, access control lists, and audit logging

```mermaid
graph TB
subgraph "Core"
A["IPermissionCallback"]
B["IPermissionAskHandler"]
C["PermissionResult"]
D["PermissionType"]
E["PermissionManager"]
F["GlobalACL"]
G["UserFrequencyCache"]
H["AuditLogger"]
end
subgraph "Common"
I["DefaultPermissionCallback"]
end
subgraph "App"
J["IMPermissionAskHandler"]
end
K["IIMProvider"]
E --> A
E --> B
E --> F
E --> G
E --> H
I --> A
J --> B
J --> K
```

**Diagram sources**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)

## Core Components
- IPermissionCallback: Defines Evaluate(callerId, permissionType, resource) to return a three-state decision (Allowed, Denied, AskUser). Implementations encode domain-specific rules such as network whitelists or file path safety.
- IPermissionAskHandler: Defines AskUser(callerId, permissionType, resource) to prompt users when AskUser is returned. Returns an AskPermissionResult including whether to cache the decision and optional duration.
- PermissionResult: Three-state enum representing Allowed, Denied, AskUser.
- PermissionType: Enumerates categories including NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction. Each has distinct security implications (e.g., command execution can be destructive; network access may reach external services).
- PermissionManager: Orchestrates the permission chain: frequency cache → callback → curator branch (ask user) or non-curator branch (Global ACL). Provides CheckPermission(bool) and EvaluatePermission(PermissionResult) APIs.
- GlobalACL: Prefix-matching rule table shared across beings, persisted via IStorage. First match wins.
- UserFrequencyCache: Memory-only cache of recent user decisions with configurable expiration and prefix matching.
- AuditLogger: Persists and queries permission decisions for auditing.

**Section sources**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Architecture Overview
The permission verification flow prioritizes speed and safety:
1. Frequency Cache: Fast-path for high-frequency decisions
2. Callback: Domain-specific policy evaluation
3. Curator Branch: If AskUser, ask via IPermissionAskHandler
4. Non-Curator Branch: Query GlobalACL; default deny if no match

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache hit
Cache-->>PM : result
PM->>AUD : Log(result, reason="Frequency cache")
PM-->>Caller : bool
else No cache hit
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
CB-->>PM : result
PM->>AUD : Log(result, reason="Callback")
PM-->>Caller : bool
else Callback returns AskUser
alt IsCurator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult
PM->>Cache : Record(result, addCache?, duration?)
PM->>AUD : Log(result, reason="User decision (curator)")
PM-->>Caller : bool
else Not Curator
PM->>ACL : Query(type, resource)
alt ACL match
ACL-->>PM : result
PM->>AUD : Log(result, reason="Global ACL")
PM-->>Caller : bool
else No match
PM->>AUD : Log(Denied, reason="No matching rule, default deny")
PM-->>Caller : false
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Detailed Component Analysis

### IPermissionCallback
Purpose:
- Encapsulates domain-specific permission logic.
- Receives caller identity, permission category, and resource string.
- Returns one of three outcomes to drive the next step in the chain.

Key method:
- Evaluate(Guid callerId, PermissionType permissionType, string resource): PermissionResult

Implementation example:
- DefaultPermissionCallback implements built-in rules for network, command line, and file access, returning Allowed/Denied/AskUser based on heuristics and allow/deny lists.

Security implications:
- Keep Evaluate deterministic and fast.
- Avoid blocking operations; defer to AskUser for sensitive cases.
- Use strict allowlists where possible.

Best practices:
- Normalize inputs (lowercase host/path comparisons).
- Prefer exact matches for critical resources; use prefixes cautiously.
- Return AskUser for ambiguous or high-risk scenarios.

**Section sources**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)

#### Class Diagram: Callbacks and Handlers
```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class DefaultPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class IMPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class PermissionManager {
+CheckPermission(callerId, permissionType, resource) bool
+EvaluatePermission(callerId, permissionType, resource) PermissionResult
}
class GlobalACL {
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
}
class UserFrequencyCache {
+Query(permissionType, resource) PermissionResult?
+Record(permissionType, resource, result, addToCache, customExpiration) void
}
class AuditLogger {
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> IPermissionAskHandler : "uses"
PermissionManager --> GlobalACL : "uses"
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> AuditLogger : "uses"
DefaultPermissionCallback ..|> IPermissionCallback
IMPermissionAskHandler ..|> IPermissionAskHandler
```

**Diagram sources**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

### IPermissionAskHandler
Purpose:
- Presents permission prompts to users when AskUser is required.
- Returns AskPermissionResult indicating Allow/Deny and optional caching preferences.

Key method:
- AskUser(Guid callerId, PermissionType permissionType, string resource): AskPermissionResult

Implementation example:
- IMPermissionAskHandler generates random codes and delegates to IIMProvider.AskPermissionAsync to collect user response.

Integration notes:
- The handler should be thread-safe and avoid long-running work outside the provider.
- Ensure secure code generation and single-use semantics to prevent replay attacks.

**Section sources**
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)

### PermissionResult
Three-state outcome used throughout the permission pipeline:
- Allowed: Proceed immediately
- Denied: Block operation
- AskUser: Requires user confirmation

Usage:
- Returned by callbacks and cached decisions.
- Interpreted by PermissionManager to decide next steps.

**Section sources**
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)

### PermissionType
Categories and security implications:
- NetworkAccess: Outbound HTTP/HTTPS/API calls. Risk: exposure to untrusted endpoints. Mitigation: whitelist domains, block known malicious hosts.
- CommandLine: Shell/process execution. Risk: destructive commands. Mitigation: allow read-only/query commands by default; require AskUser for write/delete.
- FileAccess: File and directory operations. Risk: reading/writing sensitive files. Mitigation: restrict system directories; allow user/public folders; block dangerous extensions.
- Function: Custom function invocation. Risk: arbitrary code paths. Mitigation: explicit allowlist or AskUser.
- DataAccess: Database/storage queries. Risk: data exfiltration. Mitigation: scope connections and tables; prefer read-only where possible.
- ToolAction: Fine-grained action-level control within tools. Risk: misuse of tool capabilities. Mitigation: per-action allow/deny policies.

**Section sources**
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)

### PermissionManager
Responsibilities:
- Enforce the priority chain: frequency cache → callback → curator branch (ask user) or non-curator branch (Global ACL).
- Provide synchronous boolean API (CheckPermission) and pre-evaluation API (EvaluatePermission) that does not trigger prompts.
- Emit audit logs for all decisions.

Key methods:
- CheckPermission(Guid callerId, PermissionType permissionType, string resource): bool
- EvaluatePermission(Guid callerId, PermissionType permissionType, string resource): PermissionResult

Flow highlights:
- Frequency cache short-circuits frequent decisions.
- Callback can return AskUser to escalate to user interaction (curator only).
- Non-curators rely on GlobalACL; default deny if no rule matches.

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)

### GlobalACL
Role:
- Shared, persistent, prefix-matching rule table evaluated first-match-wins.
- Managed by the Silicon Curator; changes take effect immediately.

Key operations:
- Query(permissionType, resource): PermissionResult?
- AddRule(AclRule)
- RemoveRule(permissionType, resourcePrefix): int
- GetAllRules(): List<AclRule>

Design notes:
- Thread-safe with internal locking.
- Optional persistence via IStorage.

**Section sources**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)

### UserFrequencyCache
Role:
- In-memory cache of recent user decisions with configurable expiration and prefix matching.
- Supports opt-in caching from user prompts.

Key operations:
- Query(permissionType, resource): PermissionResult?
- Record(permissionType, resource, result, addToCache, customExpiration)
- Remove(permissionType, resourcePrefix): bool
- Clear()
- GetAll(): List<CachedPermission>

Performance:
- O(n) scan over entries; acceptable for typical sizes due to memory locality and infrequent updates.

**Section sources**
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)

### AuditLogger
Role:
- Records permission decisions with timestamp, caller, type, resource, result, and reason.
- Persists via ITimeStorage when available and exposes query API.

Key operations:
- Log(callerId, permissionType, resource, result, reason)
- Query(range): List<AuditEntry>

**Section sources**
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Dependency Analysis
High-level dependencies among security components:

```mermaid
graph LR
PM["PermissionManager"] --> IFB["IPermissionCallback"]
PM --> IAH["IPermissionAskHandler"]
PM --> ACL["GlobalACL"]
PM --> UFC["UserFrequencyCache"]
PM --> AUD["AuditLogger"]
DPC["DefaultPermissionCallback"] --> IFB
IMH["IMPermissionAskHandler"] --> IAH
IMH --> IIM["IIMProvider"]
```

**Diagram sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)

## Performance Considerations
- Prefer frequency cache hits for hot paths; keep entries concise and use appropriate expiration.
- Keep IPermissionCallback.Evaluate lightweight and non-blocking; avoid I/O or network calls inside Evaluate.
- Use precise allowlists and early exits in callbacks to minimize branching overhead.
- Limit GlobalACL rule count and order high-priority rules first for faster matching.
- Batch or coalesce repeated checks when feasible at higher layers.
- For AskUser flows, ensure timeouts are reasonable to avoid executor thread stalls.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unexpected denial:
  - Verify frequency cache state and expiration.
  - Inspect GlobalACL rules for conflicting entries.
  - Review callback logic for unintended denials.
- Prompts not appearing:
  - Confirm IPermissionAskHandler is registered and IIMProvider is configured.
  - Ensure the caller is a curator when user prompts are expected.
- Audit logs missing:
  - Validate AuditLogger registration and storage backend availability.
  - Check permissions and disk space for time-indexed storage.
- Slow permission checks:
  - Profile callback implementation for heavy operations.
  - Tune frequency cache expiration and consider pre-warming common decisions.

**Section sources**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)

## Conclusion
The security framework provides a robust, extensible permission system centered around clear interfaces and a well-defined evaluation pipeline. By implementing IPermissionCallback for domain rules, integrating IPermissionAskHandler for user interactions, and leveraging GlobalACL and frequency caching, you can achieve fine-grained control with strong security guarantees. Auditing and performance-oriented design ensure compliance and responsiveness.

[No sources needed since this section summarizes without analyzing specific files]
# Access Control Core

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [permission-system.md](file://docs/en/permission-system.md)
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
This document describes the Access Control Core component responsible for evaluating permissions for silicon beings. It focuses on the PermissionManager class architecture and its three-tier evaluation system:
- UserFrequencyCache: high-frequency user decisions (memory-only)
- IPermissionCallback: domain-specific callback rules
- GlobalACL: shared access control list for non-curator beings; curator beings prompt via IPermissionAskHandler

It also documents PermissionType categories, PermissionResult states, practical evaluation examples, custom callback implementation, and integration with the IM layer for secure operation.

## Project Structure
The Access Control Core resides in the SiliconLife.Core.Security namespace and integrates with IM and default implementations in SiliconLife.Default and SiliconLife.Common.

```mermaid
graph TB
subgraph "SiliconLife.Core.Security"
PM["PermissionManager"]
UFC["UserFrequencyCache"]
CB["IPermissionCallback"]
ACL["GlobalACL"]
PT["PermissionType"]
PR["PermissionResult"]
ASK["IPermissionAskHandler"]
end
subgraph "SiliconLife.Default.Security"
IM_ASK["IMPermissionAskHandler"]
end
subgraph "SiliconLife.Common.Security"
DPC["DefaultPermissionCallback"]
end
subgraph "SiliconLife.Core.IM"
IIM["IIMProvider<br/>AskPermissionResult"]
end
PM --> UFC
PM --> CB
PM --> ACL
PM --> ASK
ASK --> IM_ASK
IM_ASK --> IIM
CB --> DPC
PM --> PT
PM --> PR
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

**Section sources**
- [PermissionManager.cs:14-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L14-L92)
- [permission-system.md:1-30](file://docs/en/permission-system.md#L1-L30)

## Core Components
- PermissionManager: orchestrates permission evaluation across the three tiers and emits audit logs.
- UserFrequencyCache: memory-only cache for frequent user decisions with prefix matching and expiration.
- IPermissionCallback: pluggable interface for domain-specific rules (implemented by DefaultPermissionCallback).
- GlobalACL: shared, persisted rule table with prefix matching and ordered-first-match semantics.
- IPermissionAskHandler: prompts the user via IM when a decision is AskUser; IMPermissionAskHandler is the default implementation.
- PermissionType: enumerates permission categories (NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
- PermissionResult: three-state outcomes (Allowed, Denied, AskUser).
- AskPermissionResult: encapsulates user decision and optional cache preferences.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

## Architecture Overview
The PermissionManager implements a strict three-tier evaluation chain with clear branching for curators and non-curators.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant ACL as "GlobalACL"
participant ASK as "IPermissionAskHandler"
participant IM as "IIMProvider"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit cache
UFC-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else Miss cache
PM->>CB : Evaluate(callerId, type, resource)
alt CB != AskUser
CB-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else CB == AskUser or no callback
alt IsCurator
PM->>ASK : AskUser(callerId, type, resource)
ASK->>IM : AskPermissionAsync(...)
IM-->>ASK : AskPermissionResult
ASK-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, add, duration)
PM-->>Caller : Allowed/Denied
else Not Curator
PM->>ACL : Query(type, resource)
alt ACL matched
ACL-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else No ACL match
PM-->>Caller : Denied (default)
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

## Detailed Component Analysis

### PermissionManager
- Responsibilities:
  - Owns and exposes FrequencyCache and GlobalAcl for external management.
  - Manages a current IPermissionCallback (custom or default) and supports runtime replacement/reset.
  - Implements the three-tier evaluation chain and audit logging.
- Key methods:
  - CheckPermission: executes the full evaluation and returns a boolean decision.
  - EvaluatePermission: read-only pre-evaluation returning PermissionResult without prompting.
  - SetCustomCallback/ResetCallback: dynamic callback management for stealth channels.
- Decision logic:
  - Tier 1: UserFrequencyCache (prefix match).
  - Tier 2: IPermissionCallback (if present).
  - Tier 3: Curator vs non-curator branch; non-curator consults GlobalACL.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> Q1["Query UserFrequencyCache"]
Q1 --> Hit{"Cache Hit?"}
Hit --> |Yes| ReturnCache["Return Cached Decision"]
Hit --> |No| Q2["Invoke IPermissionCallback.Evaluate"]
Q2 --> CBRes{"Result != AskUser?"}
CBRes --> |Yes| ReturnCB["Return Callback Decision"]
CBRes --> |No| Branch{"Is Curator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record in UserFrequencyCache"]
Record --> ReturnAsk["Return User Decision"]
Branch --> |No| Q3["GlobalACL.Query"]
Q3 --> ACLHit{"ACL Match?"}
ACLHit --> |Yes| ReturnACL["Return ACL Decision"]
ACLHit --> |No| DefaultDeny["Default Deny"]
ReturnCache --> End(["Exit"])
ReturnCB --> End
ReturnAsk --> End
ReturnACL --> End
DefaultDeny --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L112)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [PermissionManager.cs:231-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L231-L235)

### UserFrequencyCache
- Purpose: memory-only cache for high-frequency user decisions with expiration.
- Behavior:
  - Stores CachedPermission entries keyed by (PermissionType, ResourcePrefix).
  - Query uses prefix matching; expired entries are ignored.
  - Record updates existing entries for the same (type, prefix) or adds a new one.
  - Supports removal by prefix, clearing, and retrieval of all entries.
- Complexity:
  - Query: O(n) over cached entries.
  - Record: O(n) with potential update or append.
  - Cleanup: periodic removal of expired entries.

```mermaid
classDiagram
class UserFrequencyCache {
+int Count
+Record(type, resource, result, addToCache, customExpiration)
+Query(type, resource) PermissionResult?
+Remove(type, prefix) bool
+Clear() void
+GetAll() CachedPermission[]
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
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [UserFrequencyCache.cs:175-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L175-L195)

### IPermissionCallback
- Purpose: pluggable interface for domain-specific permission logic.
- Contract: Evaluate returns PermissionResult.
- Default implementation: DefaultPermissionCallback covers network, command-line, and file access rules.

```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, type, resource) PermissionResult
}
class DefaultPermissionCallback {
+Evaluate(callerId, type, resource) PermissionResult
-EvaluateNetwork(resource) PermissionResult
-EvaluateCommandLine(callerId, resource) PermissionResult
-EvaluateFileAccess(callerId, resource) PermissionResult
}
IPermissionCallback <|.. DefaultPermissionCallback
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)

### GlobalACL
- Purpose: shared, persisted ACL with ordered-first-match semantics.
- Behavior:
  - Query scans rules in order; first matching (type, prefix) wins.
  - Supports adding/removing rules and persistence via IStorage.
- Complexity:
  - Query: O(m) over rules.
  - Add/Remove: O(m) plus persistence overhead.

```mermaid
classDiagram
class GlobalACL {
+int RuleCount
+Query(type, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(type, prefix) int
+GetAllRules() AclRule[]
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string? Description
}
GlobalACL --> AclRule : "ordered list"
```

**Diagram sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:19-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L19-L41)

**Section sources**
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)

### IPermissionAskHandler and IMIntegration
- Purpose: handle AskUser decisions when callback returns AskUser or no callback for non-curators.
- Default implementation: IMPermissionAskHandler generates allow/deny codes and delegates to IIMProvider.
- AskPermissionResult: carries Allowed flag and optional cache preferences.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant ASK as "IPermissionAskHandler"
participant IM as "IIMProvider"
PM->>ASK : AskUser(callerId, type, resource)
ASK->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>ASK : AskPermissionResult
ASK-->>PM : AskPermissionResult
PM->>PM : Convert to PermissionResult and record in cache
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

**Section sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

### PermissionType and PermissionResult
- PermissionType enumerates categories used by PermissionManager:
  - NetworkAccess
  - CommandLine
  - FileAccess
  - Function
  - DataAccess
- PermissionResult defines three outcomes:
  - Allowed
  - Denied
  - AskUser

```mermaid
classDiagram
class PermissionType {
<<enumeration>>
+NetworkAccess
+CommandLine
+FileAccess
+Function
+DataAccess
}
class PermissionResult {
<<enumeration>>
+Allowed
+Denied
+AskUser
}
```

**Diagram sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

## Dependency Analysis
- Cohesion: PermissionManager tightly couples the three evaluation tiers and delegates user prompts to IPermissionAskHandler.
- Coupling:
  - PermissionManager depends on UserFrequencyCache, IPermissionCallback, GlobalACL, and IPermissionAskHandler.
  - IPermissionAskHandler depends on IIMProvider for user interaction.
  - DefaultPermissionCallback implements IPermissionCallback with OS-aware rules.
- Persistence: GlobalACL persists rules via IStorage; UserFrequencyCache is memory-only.
- External integration: PermissionTool and PermissionController demonstrate programmatic evaluation and UI management.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> ACL["GlobalACL"]
PM --> ASK["IPermissionAskHandler"]
ASK --> IM["IIMProvider"]
CB --> DPC["DefaultPermissionCallback"]
PT["PermissionType"] --> PM
PR["PermissionResult"] --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)

## Performance Considerations
- UserFrequencyCache:
  - Query and Record are O(n) over cached entries; keep the number of distinct (type, prefix) pairs reasonable.
  - Automatic cleanup removes expired entries; consider tuning expiration to balance user convenience and memory usage.
- GlobalACL:
  - Query is O(m) over rules; maintain a concise, ordered rule set to minimize scanning cost.
- IPermissionCallback:
  - DefaultPermissionCallback performs string and IP checks; avoid expensive operations in hot paths.
- IPermissionAskHandler:
  - IM-based prompting introduces latency; ensure asynchronous IM providers and short user prompts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Unexpected denial:
  - Verify IsCurator status and GlobalACL rules.
  - Check UserFrequencyCache for stale or overly broad prefixes.
  - Inspect IPermissionCallback logic for misclassification.
- No user prompt:
  - Confirm IPermissionAskHandler is configured and AskUser is returned by callback or no callback.
  - Ensure the being is not a curator.
- PermissionTool behavior:
  - Use EvaluatePermission to pre-check without prompting; interpret AskUser as “requires confirmation”.
- Web UI management:
  - Use PermissionController to list and save GlobalACL rules and custom callbacks.

**Section sources**
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [permission-system.md:317-341](file://docs/en/permission-system.md#L317-L341)

## Conclusion
The Access Control Core provides a robust, layered permission model:
- Fast, memory-only caching for frequent decisions.
- Pluggable domain logic via IPermissionCallback.
- Shared, persistent rules via GlobalACL for non-curator beings.
- Secure, user-driven decisions for curators through IPermissionAskHandler integrated with IIMProvider.

This design balances security, flexibility, and usability for silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Permission evaluation without prompting:
  - Use EvaluatePermission to determine if a decision would be Allowed, Denied, or AskUser.
  - Example path: [PermissionTool.cs:172-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L172-L190)

- Custom callback implementation:
  - Implement IPermissionCallback and replace the default via PermissionManager.SetCustomCallback.
  - Example path: [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

- Integration with IM for secure operation:
  - IMPermissionAskHandler delegates to IIMProvider to prompt users and capture AskPermissionResult.
  - Example path: [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47), [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)

- Managing GlobalACL rules:
  - Use PermissionController to list and save rules for a specific silicon being.
  - Example path: [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)

**Section sources**
- [PermissionTool.cs:172-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L172-L190)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:82-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L82-L100)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
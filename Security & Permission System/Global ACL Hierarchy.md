# Global ACL Hierarchy

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [FileSystemStorage.cs](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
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
This document describes the Global ACL hierarchy system that provides centralized access control across all silicon beings. It explains the AclRule structure, the prefix-matching algorithm, rule evaluation order, and the first-match-wins logic. It also documents the GlobalACL class, including persistence mechanisms, storage integration, and rule management operations. Practical examples show how to create ACL rules, configure resource access patterns, and manage rule lifecycles. Finally, it covers performance characteristics, concurrency handling, and best practices for designing effective ACL hierarchies in multi-agent environments.

## Project Structure
The Global ACL system spans several core and default assemblies:
- Core Security: GlobalACL, PermissionManager, PermissionType, PermissionResult, IPermissionCallback, IPermissionAskHandler, UserFrequencyCache
- Default Security: DefaultPermissionCallback, IMPermissionAskHandler
- Storage Interfaces and Implementations: IStorage, FileSystemStorage
- Web Management: PermissionController
- Integration: SiliconBeingManager (manages beings and their PermissionManager instances)

```mermaid
graph TB
subgraph "Core Security"
GA["GlobalACL"]
PM["PermissionManager"]
PT["PermissionType"]
PR["PermissionResult"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
UFC["UserFrequencyCache"]
end
subgraph "Default Security"
DPC["DefaultPermissionCallback"]
IMPAH["IMPermissionAskHandler"]
end
subgraph "Storage"
IS["IStorage"]
FSS["FileSystemStorage"]
end
subgraph "Web"
PC["PermissionController"]
end
subgraph "Integration"
SBM["SiliconBeingManager"]
end
PM --> GA
PM --> IPCB
PM --> IPAH
PM --> UFC
GA --> IS
IS --> FSS
DPC --> PT
DPC --> PR
IMPAH --> IPAH
PC --> GA
SBM --> PM
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [PermissionController.cs:98-142](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L98-L142)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)
- [PermissionController.cs:98-142](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L98-L142)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

## Core Components
- AclRule: Defines a single ACL rule with permission type, resource prefix, and result outcome. It supports an optional description.
- GlobalACL: Centralized, prefix-matching rule table shared across all silicon beings. It persists to IStorage and supports adding/removing rules and enumerating all rules.
- PermissionManager: Per-being permission orchestrator that evaluates decisions using a three-tier priority chain: UserFrequencyCache, IPermissionCallback, and GlobalACL (with IM ask handler for curators).
- PermissionType: Enumerates supported permission categories (network access, command-line, file access, function invocation, data access).
- PermissionResult: Enumerates outcomes (Allowed, Denied, AskUser).
- IPermissionCallback: Domain-specific callback interface for evaluating permissions.
- IPermissionAskHandler: Interface for deferring decisions to users.
- UserFrequencyCache: High-frequency memory-only cache for user-decided permission patterns with prefix matching and expiration.
- DefaultPermissionCallback: Reference implementation covering network whitelists/blacklists, OS command restrictions, and file access controls.
- IMPermissionAskHandler: IM-based handler that generates random allow/deny codes and delegates to an IM provider.
- IStorage and FileSystemStorage: Storage abstraction and file-based persistence for ACL rules.

**Section sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

## Architecture Overview
The Global ACL system integrates tightly with silicon beings’ runtime and the broader permission framework. Each silicon being maintains its own PermissionManager, which consults:
1. UserFrequencyCache (memory-only, high-frequency decisions)
2. IPermissionCallback (domain-specific rules)
3. Curator path: IMPermissionAskHandler for user prompts
4. Non-curator path: GlobalACL for centralized rule evaluation

GlobalACL stores rules in IStorage (e.g., FileSystemStorage) and evaluates them using first-match-wins prefix matching.

```mermaid
sequenceDiagram
participant Being as "Silicon Being"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant Curator as "IMPermissionAskHandler"
participant ACL as "GlobalACL"
participant Store as "IStorage"
Being->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache hit
Cache-->>PM : PermissionResult?
PM-->>Being : Allowed/Denied
else Cache miss
PM->>Callback : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
Callback-->>PM : Decision
PM-->>Being : Allowed/Denied
else AskUser or no callback
PM->>Curator : AskUser(...) (if curator)
alt Curator path
Curator-->>PM : AskPermissionResult
PM->>Cache : Record(type, resource, result)
PM-->>Being : Allowed/Denied
else Non-curator path
PM->>ACL : Query(type, resource)
ACL->>Store : Read("acl/rules")
Store-->>ACL : List<AclRuleData>
ACL-->>PM : Allowed/Denied or null
alt Found
PM-->>Being : Allowed/Denied
else Not found
PM-->>Being : Denied (default)
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:33-33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33-L33)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IStorage.cs:27-27](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L27)

## Detailed Component Analysis

### AclRule and GlobalACL
- AclRule encapsulates:
  - PermissionType: the category of permission the rule targets
  - ResourcePrefix: case-insensitive prefix used for matching
  - Result: Allowed, Denied, or AskUser
  - Description: optional human-readable note
- GlobalACL:
  - Stores rules in a thread-safe list guarded by a private lock
  - Provides Query(permissionType, resource) with first-match-wins semantics
  - Persistence via IStorage using a fixed key for ACL rules
  - AddRule and RemoveRule operations update the in-memory list and persist immediately
  - GetAllRules returns a snapshot of current rules

```mermaid
classDiagram
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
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
class IStorage {
+Read~T~(key) T?
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
}
GlobalACL --> AclRule : "stores"
GlobalACL --> IStorage : "persists to"
```

**Diagram sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

**Section sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### Prefix-Matching Algorithm and Evaluation Order
- Prefix matching is case-insensitive and performed using StartsWith on the resource string against each rule’s ResourcePrefix.
- Evaluation order in PermissionManager:
  1. UserFrequencyCache: prefix match against high-frequency user decisions
  2. IPermissionCallback: domain-specific rules; if not AskUser, return immediately
  3. Curator path: IMPermissionAskHandler prompts user; decision recorded in cache if requested
  4. Non-curator path: GlobalACL.Query(prefix match); if none, default deny
- GlobalACL uses first-match-wins: the first rule whose PermissionType matches and whose ResourcePrefix is a prefix of the resource determines the outcome.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> CacheQ["UserFrequencyCache.Query(type, resource)"]
CacheQ --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| ReturnCache["Return cached result"]
CacheHit --> |No| Callback["IPermissionCallback.Evaluate(...)"]
Callback --> CBDecision{"Allowed/Denied?"}
CBDecision --> |Yes| ReturnCB["Return callback result"]
CBDecision --> |AskUser or no callback| Curator{"Is Curator?"}
Curator --> |Yes| AskUser["IMPermissionAskHandler.AskUser(...)"]
AskUser --> RecordCache["Record decision in UserFrequencyCache"]
RecordCache --> ReturnUser["Return user decision"]
Curator --> |No| ACLQ["GlobalACL.Query(type, resource)"]
ACLQ --> ACLFound{"Match found?"}
ACLFound --> |Yes| ReturnACL["Return ACL result"]
ACLFound --> |No| DefaultDeny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### DefaultPermissionCallback and IMPermissionAskHandler
- DefaultPermissionCallback provides comprehensive rules for:
  - NetworkAccess: whitelist/blacklist, private IP ranges, ask-user for trading/social domains
  - CommandLine: OS-aware allowlists/denylists for read-only/system queries
  - FileAccess: deny dangerous extensions, protect system directories, allow user home/public folders
- IMPermissionAskHandler generates random allow/deny codes and delegates to an IM provider for user prompts.

```mermaid
classDiagram
class DefaultPermissionCallback {
-string _appDataDirectory
+Evaluate(callerId, type, resource) PermissionResult
-EvaluateNetwork(resource) PermissionResult
-EvaluateCommandLine(callerId, resource) PermissionResult
-EvaluateFileAccess(callerId, resource) PermissionResult
}
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, type, resource) AskPermissionResult
}
DefaultPermissionCallback ..> PermissionType : "uses"
DefaultPermissionCallback ..> PermissionResult : "returns"
IMPermissionAskHandler ..|> IPermissionAskHandler
```

**Diagram sources**
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)

**Section sources**
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### Storage Integration and Persistence
- GlobalACL persists rules via IStorage.Write/Read using a fixed key for ACL rules.
- FileSystemStorage writes a single-line JSON record per key and ensures directory creation.
- Persistence occurs on every AddRule and RemoveRule operation, ensuring immediate durability.

```mermaid
sequenceDiagram
participant ACL as "GlobalACL"
participant Store as "IStorage"
participant FS as "FileSystemStorage"
ACL->>ACL : AddRule(rule)
ACL->>Store : Write("acl/rules", List<AclRuleData>)
Store-->>FS : Serialize and write file
ACL->>ACL : RemoveRule(type, prefix)
ACL->>Store : Write("acl/rules", List<AclRuleData>)
Store-->>FS : Overwrite file
ACL->>ACL : LoadFromStorage()
ACL->>Store : Read("acl/rules")
Store-->>ACL : List<AclRuleData>
```

**Diagram sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)
- [FileSystemStorage.cs:53-84](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L53-L84)

**Section sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)
- [FileSystemStorage.cs:24-120](file://src/SiliconLife.Default/Storage/FileSystemStorage.cs#L24-L120)

### Practical Examples and Lifecycle Management
- Creating ACL rules:
  - Instantiate AclRule with desired PermissionType, ResourcePrefix, and PermissionResult
  - Add via GlobalACL.AddRule; the rule is persisted immediately
- Configuring resource access patterns:
  - Use ResourcePrefix to target broad namespaces (e.g., URLs, file paths)
  - Prefer specific prefixes to avoid unintended broad allowances
- Managing rule lifecycles:
  - Enumerate with GlobalACL.GetAllRules
  - Remove by PermissionType and ResourcePrefix using RemoveRule
  - Web UI support via PermissionController for listing and saving rules

```mermaid
sequenceDiagram
participant Admin as "Admin"
participant PC as "PermissionController"
participant PM as "PermissionManager"
participant ACL as "GlobalACL"
Admin->>PC : GET /permission?beingId=...
PC->>PM : Get GlobalACL
PM-->>PC : GlobalACL
PC->>ACL : GetAllRules()
ACL-->>PC : List<AclRule>
PC-->>Admin : JSON rules
Admin->>PC : POST save rules
PC->>PM : Access GlobalACL
PC->>ACL : RemoveRule(...)
PC->>ACL : AddRule(...)
```

**Diagram sources**
- [PermissionController.cs:100-142](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L142)
- [PermissionManager.cs:54-55](file://src/SiliconLife.Core/Security/PermissionManager.cs#L54-L55)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

**Section sources**
- [PermissionController.cs:100-142](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L142)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

## Dependency Analysis
- GlobalACL depends on:
  - PermissionType and PermissionResult for rule semantics
  - IStorage for persistence
- PermissionManager depends on:
  - GlobalACL for centralized rules
  - IPermissionCallback for domain-specific rules
  - IPermissionAskHandler for user prompts (curators)
  - UserFrequencyCache for high-frequency decisions
- DefaultPermissionCallback depends on:
  - PermissionType and PermissionResult
  - OS detection and environment APIs for platform-aware rules
- IMPermissionAskHandler depends on:
  - IPermissionAskHandler contract and an IM provider

```mermaid
graph LR
PT["PermissionType"] --> GA["GlobalACL"]
PR["PermissionResult"] --> GA
IS["IStorage"] --> GA
GA --> PM["PermissionManager"]
IPCB["IPermissionCallback"] --> PM
IPAH["IPermissionAskHandler"] --> PM
UFC["UserFrequencyCache"] --> PM
DPC["DefaultPermissionCallback"] --> IPCB
IMPAH["IMPermissionAskHandler"] --> IPAH
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IStorage.cs:19-50](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L50)

## Performance Considerations
- Concurrency:
  - GlobalACL uses a private lock for all mutating operations (AddRule, RemoveRule, GetAllRules) and Query, ensuring thread safety during rule updates and lookups.
  - UserFrequencyCache similarly guards internal state with a lock and performs periodic cleanup of expired entries.
- Complexity:
  - Query is O(n) over the number of rules due to linear scan; first-match-wins short-circuits iteration.
  - AddRule and RemoveRule are O(n) for scanning and O(1) for list mutation; persistence is synchronous on each change.
- Persistence overhead:
  - Each rule change triggers a write to IStorage; consider batching or rate-limiting in high-churn scenarios.
- Caching:
  - UserFrequencyCache reduces repeated user prompts and redundant GlobalACL queries for frequent patterns.
- Recommendations:
  - Keep rule counts reasonable; group related prefixes and order rules from most specific to least specific to minimize scans.
  - Use UserFrequencyCache to reduce AskUser decisions for recurring patterns.
  - Persist only when necessary; avoid excessive churn in rule updates.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Rules not taking effect:
  - Verify GlobalACL initialization with IStorage and successful LoadFromStorage.
  - Confirm Query is called with the correct PermissionType and resource prefix casing (matching is case-insensitive).
- Persistence failures:
  - Check IStorage.Write exceptions and logs; ensure storage path exists and is writable.
- Unexpected AskUser results:
  - Inspect IPermissionCallback.Evaluate outcomes and precedence over GlobalACL.
  - Review UserFrequencyCache entries for conflicting cached decisions.
- Web UI issues:
  - Ensure PermissionController receives a valid beingId and retrieves the correct PermissionManager and GlobalACL.

**Section sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionController.cs:100-142](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L142)

## Conclusion
The Global ACL hierarchy offers a robust, centralized, and persistent access control mechanism across silicon beings. Its prefix-matching, first-match-wins evaluation, and layered decision pipeline integrate seamlessly with caching, callbacks, and user prompts. With careful rule design, appropriate storage choices, and attention to concurrency and performance, it enables secure and scalable multi-agent environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Types and Outcomes
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess
- PermissionResult: Allowed, Denied, AskUser

**Section sources**
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

### Best Practices for ACL Hierarchies
- Use specific ResourcePrefixes to avoid overly broad allowances.
- Place more specific rules earlier to leverage first-match-wins.
- Combine GlobalACL with IPermissionCallback for domain-specific policies.
- Leverage UserFrequencyCache to reduce user prompts for frequent actions.
- Persist rules via IStorage and monitor storage health and performance.

[No sources needed since this section provides general guidance]
# Access Control Lists

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs)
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
This document explains the Global Access Control List (ACL) system used to manage permissions for silicon beings in the project. It covers the AclRule data model, the GlobalACL implementation, rule evaluation logic, prefix-matching algorithm, rule persistence to storage, dynamic rule management, and integration with the broader permission pipeline. It also includes examples of creating ACL rules, managing rule lifecycles, querying permissions, serialization and storage integration, validation, performance considerations, and troubleshooting.

## Project Structure
The ACL system spans several core and application layers:
- Core Security: AclRule, GlobalACL, PermissionManager, PermissionResult, PermissionType, IPermissionCallback, IPermissionAskHandler, UserFrequencyCache
- Core Storage: IStorage interface for persistence
- Application Web: PermissionController and PermissionViewModel for UI-backed management and templated callback generation

```mermaid
graph TB
subgraph "Core Security"
ACL["GlobalACL"]
Rule["AclRule"]
PM["PermissionManager"]
Cache["UserFrequencyCache"]
PermRes["PermissionResult"]
PermType["PermissionType"]
ICB["IPermissionCallback"]
IAH["IPermissionAskHandler"]
end
subgraph "Core Storage"
Store["IStorage"]
end
subgraph "App Web"
Ctrl["PermissionController"]
VM["PermissionViewModel"]
end
PM --> ACL
PM --> Cache
PM --> ICB
PM --> IAH
ACL --> Store
Ctrl --> PM
VM --> ICB
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [PermissionController.cs:19-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L282)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L847)

**Section sources**
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IStorage.cs:1-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L1-L57)
- [PermissionController.cs:1-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L1-L282)
- [PermissionViewModel.cs:1-847](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L1-L847)

## Core Components
- AclRule: Defines a single ACL rule with permission type, resource prefix, result, and optional description.
- GlobalACL: Manages a list of AclRule instances, evaluates them using first-match-wins prefix matching, persists to storage, and supports dynamic add/remove.
- PermissionManager: Orchestrates permission checks across frequency cache, domain-specific callback, curator user prompts, and global ACL.
- UserFrequencyCache: High-frequency memory-only cache with prefix-based lookup and expiration.
- PermissionResult and PermissionType: Enumerations defining outcomes and permission categories.
- IPermissionCallback and IPermissionAskHandler: Extension points for domain-specific rules and user prompts.
- IStorage: Persistence abstraction for reading/writing rule arrays.

**Section sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)

## Architecture Overview
The permission pipeline prioritizes decisions:
1. UserFrequencyCache: fast prefix-match memory cache
2. IPermissionCallback: domain-specific rules
3. Curator path: IPermissionAskHandler prompts user
4. Non-curator path: GlobalACL prefix match
5. Default deny if no match

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Handler as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache hit
Cache-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else Cache miss
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else AskUser
alt IsCurator
PM->>Handler : AskUser(callerId, type, resource)
Handler-->>PM : Decision (+ cache opt)
PM-->>Caller : Allowed/Denied
else Not Curator
PM->>ACL : Query(type, resource)
alt ACL match
ACL-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else No match
PM-->>Caller : Denied (default)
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

### AclRule and Data Model
- AclRule encapsulates:
  - PermissionType: category of permission
  - ResourcePrefix: case-insensitive prefix for matching
  - Result: Allowed, Denied, or AskUser (via callback)
  - Description: optional human-readable note
- AclRuleData is the serializable form persisted to storage.

```mermaid
classDiagram
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
class AclRuleData {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
AclRule --> AclRuleData : "serialized/deserialized"
```

**Diagram sources**
- [GlobalACL.cs:20-49](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L49)

**Section sources**
- [GlobalACL.cs:20-49](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L49)

### GlobalACL Implementation and Evaluation
- Rule storage: in-memory list with optional persistence via IStorage.
- Persistence key: a fixed key for rule arrays.
- Evaluation:
  - Iterates rules in insertion order.
  - Matches by PermissionType and case-insensitive ResourcePrefix startswith.
  - First match wins; returns null if none match.
- Mutations:
  - AddRule: appends to list and persists immediately.
  - RemoveRule: removes all matching (type, prefix) pairs and persists.
  - GetAllRules: returns a copy of current rules.
- Thread-safety: internal lock around rule list mutations and reads.

```mermaid
flowchart TD
Start(["Query(permissionType, resource)"]) --> Lock["Acquire internal lock"]
Lock --> Loop["For each AclRule in order"]
Loop --> MatchType{"Rule.PermissionType == permissionType?"}
MatchType --> |No| Next["Next rule"]
MatchType --> |Yes| CheckPrefix{"resource.StartsWith(prefix, OrdCaseIns)}"}
CheckPrefix --> |No| Next
CheckPrefix --> |Yes| Log["Log match"] --> ReturnResult["Return rule.Result"]
Next --> Loop
Loop --> DoneNoMatch["No match found"]
DoneNoMatch --> Unlock["Release lock"]
Unlock --> ReturnNull["Return null"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### Rule Serialization and Storage Integration
- SaveToStorage: projects AclRule to AclRuleData and writes array to IStorage under the rules key.
- LoadFromStorage: reads array from IStorage and reconstructs AclRule list.
- IStorage contract:
  - Read<T>(key): returns array of items
  - Write<T>(key, data): writes serialized data
  - Exists(key), Delete(key), ListKeys(prefix): support for existence checks and listing

```mermaid
sequenceDiagram
participant ACL as "GlobalACL"
participant Store as "IStorage"
participant Data as "AclRuleData[]"
ACL->>ACL : SaveToStorage()
ACL->>Data : Map rules to AclRuleData[]
ACL->>Store : Write("acl/rules", AclRuleData[])
Store-->>ACL : OK
ACL->>ACL : LoadFromStorage()
ACL->>Store : Read<AclRuleData>("acl/rules")
Store-->>ACL : AclRuleData[] or null
ACL->>ACL : For each item -> new AclRule(...)
```

**Diagram sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [IStorage.cs:27-35](file://src/SiliconLife.Core/Storage/IStorage.cs#L27-L35)

**Section sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)

### Dynamic Rule Management via Web UI
- PermissionController exposes endpoints:
  - GET /api/permissions/list: returns current ACL rules as JSON
  - POST /api/permissions/save: compiles and saves a custom permission callback (not ACL rules), but demonstrates the pattern for dynamic rule management
- PermissionViewModel generates a default IPermissionCallback template tailored per silicon being, enabling domain-specific rules.

```mermaid
sequenceDiagram
participant Client as "Admin UI"
participant Ctrl as "PermissionController"
participant PM as "PermissionManager"
participant ACL as "GlobalACL"
Client->>Ctrl : GET /api/permissions/list?beingId=...
Ctrl->>PM : Resolve PermissionManager
PM->>ACL : GetAllRules()
ACL-->>PM : List<AclRule>
PM-->>Ctrl : List<AclRule>
Ctrl-->>Client : JSON[{type, prefix, result, desc}]
```

**Diagram sources**
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)
- [PermissionManager.cs:114-126](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L126)
- [GlobalACL.cs:152-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L152-L158)

**Section sources**
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)
- [PermissionViewModel.cs:25-41](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L25-L41)

### Permission Pipeline and First-Match-Wins Strategy
- PermissionManager.CheckPermission follows a strict priority:
  1) UserFrequencyCache: prefix match with expiration
  2) IPermissionCallback: domain rules; if not AskUser, return immediately
  3) Curator: prompt via IPermissionAskHandler; optionally cache user decision
  4) Non-curator: GlobalACL Query; if null, default deny
- EvaluatePermission is a read-only variant that avoids prompting.

```mermaid
flowchart TD
A["CheckPermission(callerId, type, resource)"] --> C1["Cache Query"]
C1 --> |Hit| R1["Return cache result"]
C1 --> |Miss| C2["Callback Evaluate"]
C2 --> |Allowed/Denied| R2["Return callback result"]
C2 --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| U["AskUser via IPermissionAskHandler"] --> R3["Return user decision"]
Curator --> |No| G["GlobalACL.Query"] --> |Match| R4["Return ACL result"]
Curator --> |No| G --> |No match| R5["Return Denied (default)"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### UserFrequencyCache (Prefix Matching and Expiration)
- Stores CachedPermission entries keyed by PermissionType and ResourcePrefix.
- Query uses case-insensitive prefix matching and ignores expired entries.
- Record updates existing entries for the same (type, prefix) pair; otherwise appends.
- Automatic cleanup of expired entries.

```mermaid
flowchart TD
QStart["Query(type, resource)"] --> Scan["Iterate cache entries"]
Scan --> Expired{"Entry expired?"}
Expired --> |Yes| Skip["Skip entry"] --> Scan
Expired --> |No| TypeMatch{"Same PermissionType?"}
TypeMatch --> |No| Scan
TypeMatch --> |Yes| PrefixMatch{"resource.StartsWith(prefix)?"}
PrefixMatch --> |Yes| Hit["Return entry.Result"]
PrefixMatch --> |No| Scan
Scan --> Miss["No match"]
```

**Diagram sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

## Dependency Analysis
- GlobalACL depends on:
  - IStorage for persistence
  - PermissionResult and PermissionType for evaluation semantics
  - Internal logging for audit
- PermissionManager depends on:
  - GlobalACL for global rules
  - UserFrequencyCache for high-frequency decisions
  - IPermissionCallback and IPermissionAskHandler for extension points
- UI layer depends on PermissionController and PermissionViewModel to manage and visualize rules and callbacks.

```mermaid
graph LR
Store["IStorage"] --> ACL["GlobalACL"]
PermRes["PermissionResult"] --> ACL
PermType["PermissionType"] --> ACL
ACL --> PM["PermissionManager"]
Cache["UserFrequencyCache"] --> PM
ICB["IPermissionCallback"] --> PM
IAH["IPermissionAskHandler"] --> PM
Ctrl["PermissionController"] --> PM
VM["PermissionViewModel"] --> ICB
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [PermissionController.cs:19-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L282)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L847)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IStorage.cs:19-57](file://src/SiliconLife.Core/Storage/IStorage.cs#L19-L57)
- [PermissionController.cs:19-282](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L282)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.App/Web/Models/PermissionViewModel.cs#L20-L847)

## Performance Considerations
- Rule evaluation cost:
  - GlobalACL: linear scan over rules; complexity O(n) per query. Keep rule counts reasonable and order high-probability rules earlier.
  - UserFrequencyCache: linear scan over cached entries; complexity O(m) per query. Use prefix matching to minimize m.
- Persistence overhead:
  - SaveToStorage occurs on every AddRule/RemoveRule mutation. Batch operations by minimizing frequent add/remove cycles.
- Concurrency:
  - Internal locks protect rule list mutations and reads. Keep critical sections small and avoid long-running work inside locked regions.
- Memory footprint:
  - AclRuleData is compact; consider pruning old or redundant rules periodically.
- Recommendation:
  - Prefer coarse-grained prefixes to reduce rule count.
  - Use UserFrequencyCache to offload repeated decisions for the same (type, prefix).

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No effect from ACL changes
  - Verify persistence: ensure IStorage is provided and accessible; confirm SaveToStorage and LoadFromStorage paths execute without exceptions.
  - Confirm rule ordering: first match wins; place more specific prefixes before general ones.
- Unexpected deny despite matching prefix
  - Check PermissionType mismatch; evaluation requires exact PermissionType match.
  - Inspect case sensitivity: prefix matching is case-insensitive; ensure resource casing is not masking a match.
- Frequent user prompts
  - If callback returns AskUser, PermissionManager falls back to GlobalACL or user prompt depending on curator status. Consider adjusting callback logic or adding GlobalACL rules to resolve deterministically.
- Performance degradation
  - Large rule sets slow down evaluation. Reduce rule count or refine prefixes.
  - Excessive cache misses indicate lack of UserFrequencyCache hits; enable caching for frequently accessed resources.

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

## Conclusion
The GlobalACL system provides a simple yet powerful first-match-wins, prefix-based access control mechanism integrated with a broader permission pipeline. Its design emphasizes clarity, persistence, and extensibility through callbacks and user prompts. By carefully ordering rules, leveraging the frequency cache, and using coarse-grained prefixes, administrators can achieve predictable and performant permission enforcement across silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### AclRule Lifecycle Examples
- Creating a rule:
  - Construct an AclRule with PermissionType, ResourcePrefix, and PermissionResult.
  - Add via GlobalACL.AddRule; the rule is appended and persisted immediately.
- Managing rules:
  - Remove via GlobalACL.RemoveRule(permissionType, resourcePrefix) to remove all matching entries; persistence updates automatically.
  - Retrieve all rules via GlobalACL.GetAllRules for inspection or export.
- Querying permissions:
  - Use PermissionManager.CheckPermission(callerId, permissionType, resource) to evaluate against cache, callback, curator prompt, and GlobalACL in order.

**Section sources**
- [GlobalACL.cs:119-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L158)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Rule Validation and Best Practices
- Validation:
  - Ensure ResourcePrefix is meaningful and not empty to avoid unintended broad matches.
  - Use distinct PermissionType values per intended scope (e.g., NetworkAccess vs. CommandLine).
- Ordering:
  - Place more specific prefixes before general ones to guarantee first-match-wins behavior.
- Persistence:
  - Confirm IStorage availability and integrity; monitor SaveToStorage/LoadFromStorage logs for failures.
- Maintenance:
  - Periodically review and prune redundant or outdated rules to maintain performance.

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
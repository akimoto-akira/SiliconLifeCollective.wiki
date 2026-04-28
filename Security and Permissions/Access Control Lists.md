# Access Control Lists

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [security.md](file://docs/en/security.md)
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
This document explains the global access control list (ACL) system that defines system-wide security policies and resource access rules. It covers the GlobalACL implementation, rule definition syntax, and policy evaluation mechanisms. It also documents permission types, resource patterns, policy configuration options, and how global policies relate to local permissions and system security boundaries. Practical examples demonstrate rule creation, policy management, and enforcement, along with maintenance, conflict resolution, and troubleshooting guidance.

## Project Structure
The ACL system spans several core security modules:
- Global ACL: a shared, persisted rule table evaluated by PermissionManager
- PermissionManager: orchestrates the five-level permission chain per silicon being
- PermissionType and PermissionResult: typed enums defining permission categories and outcomes
- IPermissionCallback and DefaultPermissionCallback: customizable domain-specific rules
- IPermissionAskHandler and IMPermissionAskHandler: user prompt mechanism for AskUser decisions
- UserFrequencyCache: per-being memory-only cache for frequent allow/deny decisions

```mermaid
graph TB
subgraph "Security Core"
GACL["GlobalACL"]
PM["PermissionManager"]
UCache["UserFrequencyCache"]
CB["IPermissionCallback<br/>DefaultPermissionCallback"]
ASK["IPermissionAskHandler<br/>IMPermissionAskHandler"]
PT["PermissionType"]
PR["PermissionResult"]
end
PM --> UCache
PM --> CB
PM --> GACL
PM --> ASK
PM --> PT
PM --> PR
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

## Core Components
- GlobalACL: Shared, persisted rule table supporting add/remove/list and prefix-match evaluation. Rules are ordered; first match wins. Persistence uses IStorage keyed by a constant key.
- PermissionManager: Per-being permission orchestrator implementing a five-level chain: curator bypass, frequency cache, callback, ask handler, and finally global ACL. Provides both blocking and non-blocking evaluation APIs.
- PermissionType: Enumerates supported permission categories (NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
- PermissionResult: Enumerates outcomes (Allowed, Denied, AskUser).
- IPermissionCallback: Interface for domain-specific rules; DefaultPermissionCallback provides comprehensive defaults for network, command-line, and file access.
- IPermissionAskHandler: Interface for prompting users when AskUser is returned; IMPermissionAskHandler implements a code-based prompt.
- UserFrequencyCache: Memory-only cache for frequent decisions, with prefix matching and expiration.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

## Architecture Overview
The system enforces a defense-in-depth model: all I/O must go through executors, which delegate to PermissionManager. PermissionManager evaluates decisions in priority order and logs outcomes.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant GACL as "GlobalACL"
participant Ask as "IPermissionAskHandler"
Tool->>Exec : "Request resource"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Allowed/Denied"
PM-->>Exec : "Allowed/Denied"
else "Cache miss"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "CB returns Allowed/Denied"
CB-->>PM : "Allowed/Denied"
PM-->>Exec : "Allowed/Denied"
else "CB returns AskUser"
PM->>Ask : "AskUser(callerId, type, resource)"
Ask-->>PM : "Decision (+ cache opt)"
PM->>Cache : "Record decision (optional)"
PM-->>Exec : "Allowed/Denied"
end
end
Note over PM,GACL : "If AskUser and not curator,<br/>GlobalACL is consulted during evaluation"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33)
- [IPermissionAskHandler.cs:31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### GlobalACL
- Purpose: Shared, persisted rule table for system-wide access control.
- Rule structure: AclRule with PermissionType, ResourcePrefix, PermissionResult, and optional Description.
- Evaluation: Prefix-match against resource; first match wins. Case-insensitive comparison.
- Persistence: Saves/loads list of AclRuleData via IStorage keyed by a constant key.
- Management: AddRule, RemoveRule (by permission type and prefix), GetAllRules, and internal save/load helpers.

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
class AclRuleData {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
GlobalACL --> AclRule : "manages"
GlobalACL --> AclRuleData : "persists"
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### PermissionManager
- Purpose: Per-being permission orchestrator implementing the five-level chain.
- Evaluation order:
  1) Curator bypass (always Allowed)
  2) UserFrequencyCache (prefix match)
  3) IPermissionCallback (domain-specific rules)
  4) Curator path: IPermissionAskHandler (IM prompt)
  5) Non-curator path: GlobalACL Query
  6) Default deny if no rule matches
- Additional API: EvaluatePermission returns Allowed/Denied/AskUser without invoking AskUser.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> IsCurator{"IsCurator?"}
IsCurator --> |Yes| Allow1["Allowed"]
IsCurator --> |No| FCache["UserFrequencyCache.Query"]
FCache --> FCHit{"Cache hit?"}
FCHit --> |Yes| ReturnFCache["Return cached result"]
FCHit --> |No| Callback["IPermissionCallback.Evaluate"]
Callback --> CBResult{"Allowed/Denied/AskUser"}
CBResult --> |Allowed| Allow2["Allowed"]
CBResult --> |Denied| Deny1["Denied"]
CBResult --> |AskUser| Branch{"Curator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> AskRes["Decision + optional cache"]
AskRes --> Allow3["Allowed"]
Branch --> |No| GQuery["GlobalACL.Query"]
GQuery --> GHit{"Rule match?"}
GHit --> |Yes| Allow4["Allowed"]
GHit --> |No| Deny2["Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### PermissionType and PermissionResult
- PermissionType enumerates supported categories for permission checks.
- PermissionResult enumerates outcomes used by the system.

**Section sources**
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

### IPermissionCallback and DefaultPermissionCallback
- IPermissionCallback defines the contract for domain-specific rules.
- DefaultPermissionCallback provides:
  - NetworkAccess: whitelist/blacklist, loopback/private IP handling, and AskUser for unlisted domains
  - CommandLine: OS-aware allow/deny lists and multi-command handling
  - FileAccess: extension restrictions, system directories, and per-being Temp allowance

```mermaid
classDiagram
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class DefaultPermissionCallback {
-string _appDataDirectory
+Evaluate(callerId, permissionType, resource) PermissionResult
-EvaluateNetwork(resource) PermissionResult
-EvaluateCommandLine(callerId, resource) PermissionResult
-EvaluateFileAccess(callerId, resource) PermissionResult
}
DefaultPermissionCallback ..|> IPermissionCallback
```

**Diagram sources**
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

**Section sources**
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### IPermissionAskHandler and IMPermissionAskHandler
- IPermissionAskHandler defines the user prompt interface.
- IMPermissionAskHandler generates random codes and defers to an IM provider for user input.

**Section sources**
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### UserFrequencyCache
- Purpose: Memory-only cache for frequent decisions with prefix matching and expiration.
- Features: Record with optional cache inclusion and custom expiration, Query with prefix match, Remove by prefix, Clear, GetAll, and automatic cleanup of expired entries.

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

## Dependency Analysis
- GlobalACL depends on PermissionType and PermissionResult for rule semantics and evaluation results.
- PermissionManager depends on GlobalACL, IPermissionCallback, IPermissionAskHandler, and UserFrequencyCache.
- DefaultPermissionCallback depends on PermissionType and PermissionResult and uses OS-specific heuristics.
- IMPermissionAskHandler depends on IIMProvider for user interaction.

```mermaid
graph LR
PM["PermissionManager"] --> GACL["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> ASK["IPermissionAskHandler"]
PM --> UCache["UserFrequencyCache"]
CB --> DPC["DefaultPermissionCallback"]
ASK --> IM["IMPermissionAskHandler"]
GACL --> PT["PermissionType"]
GACL --> PR["PermissionResult"]
PM --> PT
PM --> PR
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

## Performance Considerations
- GlobalACL evaluation is linear in the number of rules; keep rule counts reasonable and order rules by specificity to minimize comparisons.
- UserFrequencyCache reduces repeated prompts and accelerates common paths via prefix matching and expiration.
- PermissionManager’s evaluation short-circuits at each level; ensure callbacks are lightweight and avoid heavy IO.
- Persistence to IStorage occurs on add/remove; batch operations when adding/removing many rules to reduce IO overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unexpected denial:
  - Verify IsCurator status and bypass behavior
  - Check UserFrequencyCache for conflicting HighDeny entries
  - Inspect IPermissionCallback logic for AskUser decisions
  - Confirm GlobalACL rule precedence and matching
  - Review audit logs for decision source
- Rules not taking effect:
  - Ensure curator has modified GlobalACL and changes persisted
  - Confirm rule ordering and prefix specificity
- Frequent prompts despite user decisions:
  - Adjust UserFrequencyCache expiration and cache inclusion
  - Verify AskUser timeout and retry behavior
- Policy conflicts:
  - Use more specific prefixes to ensure earlier match wins
  - Prefer explicit Allowed over AskUser for frequently used resources
- Persistence failures:
  - Check IStorage availability and permissions
  - Review logs for warnings during save/load

**Section sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [security.md:140-158](file://docs/en/security.md#L140-L158)

## Conclusion
The global ACL system provides a robust, layered approach to access control. Global rules apply system-wide, while per-being caches and callbacks tailor behavior to individual needs. The five-level chain balances automation with user control, ensuring secure yet flexible operations across executors and tools.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Rule Definition Syntax and Examples
- Rule structure: AclRule with PermissionType, ResourcePrefix, PermissionResult, and optional Description.
- Resource pattern: Use a colon to separate type and action; examples include network targets, file paths, and command fragments.
- Example patterns:
  - Network: "https://api.example.com"
  - File: "C:\Users\Public"
  - Command: "dir "
- Precedence: First match wins; place more specific prefixes before general ones.

**Section sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [security.md:144-152](file://docs/en/security.md#L144-L152)

### Policy Configuration Options
- GlobalACL persistence: Controlled by passing an IStorage instance to the GlobalACL constructor.
- UserFrequencyCache:
  - Expiration: Configurable default expiration
  - Cache inclusion: Optional per decision
  - Prefix matching: Enables broad allowances for resource families
- Callback customization: Replace IPermissionCallback with a custom implementation for specialized environments.

**Section sources**
- [GlobalACL.cs:83-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L83-L88)
- [UserFrequencyCache.cs:77-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L77-L80)
- [IPermissionCallback.cs:33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33)

### Practical Examples
- Creating a rule:
  - Add an AclRule to GlobalACL with a specific PermissionType and ResourcePrefix
  - Persisted automatically if IStorage is configured
- Managing policies:
  - Use PermissionManager.EvaluatePermission to pre-check decisions without prompting
  - Use UserFrequencyCache to record frequent decisions and reduce prompts
- Enforcement:
  - Executors call PermissionManager.CheckPermission; results are Allowed/Denied
  - AskUser decisions are resolved via IPermissionAskHandler (curator) or GlobalACL (non-curator)

**Section sources**
- [GlobalACL.cs:119-127](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L127)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)
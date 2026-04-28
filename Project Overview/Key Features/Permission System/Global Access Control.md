# Global Access Control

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
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [PermissionViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs)
- [PermissionRequestViewModel.cs](file://src/SiliconLife.Default/Web/Models/PermissionRequestViewModel.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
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
This document describes the Global Access Control List (ACL) system that centralizes permission management across silicon beings. It covers the GlobalACL architecture, rule definition, and centralized permission evaluation. It explains the ACL query mechanism, rule matching algorithms, and inheritance patterns through layered decision-making. It also documents rule configuration formats, resource path matching, permission type filtering, examples of defining global policies, rule precedence, bulk permission management, integration with PermissionManager, and administration interfaces.

## Project Structure
The permission system spans several layers:
- Core security primitives (GlobalACL, PermissionManager, PermissionType, PermissionResult, IPermissionCallback, IPermissionAskHandler, UserFrequencyCache)
- Default policy implementation (DefaultPermissionCallback)
- IM-based user interaction (IMPermissionAskHandler)
- Web administration controllers and views (PermissionController, PermissionRequestController, PermissionViewModel, PermissionRequestViewModel)
- Tooling for testing and automation (PermissionTool)

```mermaid
graph TB
subgraph "Core Security"
GA["GlobalACL"]
PM["PermissionManager"]
UFC["UserFrequencyCache"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
PT["PermissionType"]
PR["PermissionResult"]
end
subgraph "Defaults"
DPC["DefaultPermissionCallback"]
IMPAH["IMPermissionAskHandler"]
end
subgraph "Web Admin"
PC["PermissionController"]
PRC["PermissionRequestController"]
PVM["PermissionViewModel"]
PRVM["PermissionRequestViewModel"]
end
subgraph "Tooling"
PTOL["PermissionTool"]
end
PM --> GA
PM --> UFC
PM --> IPCB
PM --> IPAH
IPAH --> IMPAH
PC --> PM
PRC --> PM
PTOL --> PM
DPC --> IPCB
```

**Diagram sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L20-L847)
- [PermissionRequestViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/PermissionRequestViewModel.cs#L16-L32)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L20-L847)
- [PermissionRequestViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/PermissionRequestViewModel.cs#L16-L32)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

## Core Components
- GlobalACL: Centralized, prefix-matching rule table persisted to storage. Provides ordered-first-match evaluation and CRUD operations for rules.
- PermissionManager: Per-being permission orchestrator implementing a three-tier decision pipeline: high-frequency user cache, domain-specific callback, and finally GlobalACL for non-curator beings.
- UserFrequencyCache: High-frequency memory-only cache for user decisions with configurable expiration and prefix-based lookup.
- DefaultPermissionCallback: Reference policy implementation covering network, command-line, and file access rules aligned with a specification.
- IPermissionCallback and IPermissionAskHandler: Extension points for custom policies and user prompts.
- PermissionType and PermissionResult: Enumerations defining permission categories and outcomes.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

## Architecture Overview
The permission system follows a layered, prioritized evaluation model:
1. High-frequency user cache: Immediate decision for repeated requests.
2. Domain-specific callback: Optional custom policy evaluation.
3. Curator vs non-curator:
   - Curator beings: Prompt user via IM ask handler.
   - Non-curator beings: Query GlobalACL; default deny if no match.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant GA as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Found in cache
UFC-->>PM : Allowed/Denied
PM-->>Caller : Decision
else Not cached
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Decision
else AskUser or no callback
alt Curator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : Allowed/Denied (+ cache opt)
PM-->>Caller : Decision
else Non-curator
PM->>GA : Query(type, resource)
alt Match found
GA-->>PM : Allowed/Denied
PM-->>Caller : Decision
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
- [IPermissionCallback.cs:33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33)
- [IPermissionAskHandler.cs:31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### GlobalACL
- Purpose: Centralized, shared ACL across all silicon beings.
- Rule model: AclRule with PermissionType, ResourcePrefix, PermissionResult, and optional Description.
- Matching: Case-insensitive prefix match; first match wins.
- Persistence: Optional via IStorage keyed by a constant; serializes to a list of AclRuleData.
- Operations: Query, AddRule, RemoveRule, GetAllRules.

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
- Purpose: Per-being permission coordinator implementing a strict precedence chain.
- Precedence:
  1) UserFrequencyCache (memory-only, high-frequency decisions)
  2) IPermissionCallback (domain-specific rules)
  3) Curator: IPermissionAskHandler (IM prompt)
  4) Non-curator: GlobalACL (centralized rules)
  5) Default deny if no match
- Methods: CheckPermission (boolean), EvaluatePermission (three-state), AuditLog hook.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> CacheQ["Query UserFrequencyCache"]
CacheQ --> CacheHit{"Cached?"}
CacheHit --> |Yes| ReturnCache["Return cached decision"]
CacheHit --> |No| CallbackQ["Invoke IPermissionCallback"]
CallbackQ --> CallbackResult{"Allowed/Denied?"}
CallbackResult --> |Yes| ReturnCallback["Return callback decision"]
CallbackResult --> |AskUser or None| Curator{"IsCurator?"}
Curator --> |Yes| AskUser["AskPermission via IPermissionAskHandler"]
AskUser --> RecordCache["Record decision in cache (opt)"]
RecordCache --> ReturnUser["Return user decision"]
Curator --> |No| ACLQ["Query GlobalACL"]
ACLQ --> ACLHit{"Match found?"}
ACLHit --> |Yes| ReturnACL["Return ACL decision"]
ACLHit --> |No| DefaultDeny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### UserFrequencyCache
- Purpose: High-frequency user decisions with expiration.
- Behavior: Prefix-based matching; supports update or append; automatic cleanup of expired entries.
- Expiration: Configurable default; optional per-entry override.

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### DefaultPermissionCallback
- Purpose: Reference policy implementation aligned with a specification.
- Coverage:
  - NetworkAccess: Host whitelist/blacklist, private IP ranges, ask-user cases.
  - CommandLine: Cross-platform allow/deny lists and multi-command composition.
  - FileAccess: Dangerous extensions, system directories, user/public directories, per-being Temp allowance.
- Fallback: AskUser for unspecified cases; Allowed for Function/DataAccess by default.

**Section sources**
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### IMPermissionAskHandler
- Purpose: IM-based user prompt integration.
- Mechanism: Generates random allow/deny codes and delegates to IIMProvider for user interaction.

**Section sources**
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### Web Administration Interfaces
- PermissionController: Lists and saves per-being permission callback code; integrates with dynamic compilation and security scanning.
- PermissionRequestController: Web UI for permission requests, polling, and user responses with cache preferences.
- PermissionViewModel: Generates default callback templates for customization.
- PermissionRequestViewModel: Data model for permission request listing.

```mermaid
sequenceDiagram
participant Admin as "Admin UI"
participant PC as "PermissionController"
participant DL as "DynamicBeingLoader"
participant PM as "PermissionManager"
participant BE as "BeingManager"
Admin->>PC : GET /api/permissions/list?beingId=...
PC->>PM : GlobalAcl.GetAllRules()
PM-->>PC : Rules[]
PC-->>Admin : JSON rules
Admin->>PC : POST /api/permissions/save {"code" : "..."}
PC->>DL : CompilePermissionCallback(code)
alt Compile OK
PC->>DL : SavePermissionCallback(beingId, code)
PC->>BE : ReplacePermissionCallback(beingId, type)
PC-->>Admin : Success
else Compile fail
PC-->>Admin : Error details
end
```

**Diagram sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionViewModel.cs:25-847](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L25-L847)

**Section sources**
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)
- [PermissionViewModel.cs:20-847](file://src/SiliconLife.Default/Web/Models/PermissionViewModel.cs#L20-L847)
- [PermissionRequestViewModel.cs:16-32](file://src/SiliconLife.Default/Web/Models/PermissionRequestViewModel.cs#L16-L32)

### PermissionTool
- Purpose: CLI/tooling to evaluate permissions and present clear guidance to AI agents.
- Features: Parses permission types, resolves resource paths, evaluates permission, and reports cache context and decision rationale.

**Section sources**
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on GlobalACL, UserFrequencyCache, IPermissionCallback, and IPermissionAskHandler.
  - GlobalACL depends on IStorage for persistence.
  - DefaultPermissionCallback implements IPermissionCallback.
  - IMPermissionAskHandler implements IPermissionAskHandler.
- Cohesion:
  - Each component encapsulates a single responsibility: ACL rules, caching, callbacks, user prompts, and web admin.
- External dependencies:
  - IStorage for persistence.
  - IIMProvider for user prompts (via IMPermissionAskHandler).
  - Dynamic compilation and security scanning for callback customization.

```mermaid
graph LR
PM["PermissionManager"] --> GA["GlobalACL"]
PM --> UFC["UserFrequencyCache"]
PM --> IPCB["IPermissionCallback"]
PM --> IPAH["IPermissionAskHandler"]
GA --> ST["IStorage"]
DPC["DefaultPermissionCallback"] --> IPCB
IMPAH["IMPermissionAskHandler"] --> IPAH
PC["PermissionController"] --> PM
PRC["PermissionRequestController"] --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionController.cs:18-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L275)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)

## Performance Considerations
- GlobalACL:
  - Linear scan over rules; first-match-wins. Keep rule ordering optimal and minimize total rules for performance.
  - Persistence overhead occurs on add/remove; batching operations reduces I/O.
- UserFrequencyCache:
  - Prefix-based lookup with linear scan over cached entries; expiration cleanup removes stale entries.
  - Prefer shorter ResourcePrefix to reduce overlap and improve hit rates.
- PermissionManager:
  - Early exit on cache hits; callback evaluation is fast; GlobalACL query is O(n) with n = number of rules.
- Web Admin:
  - Dynamic compilation and security scanning are CPU-intensive; avoid frequent recompilation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- ACL query returns null (default deny):
  - Verify rule ordering and prefixes; ensure the most specific rules appear earlier.
  - Confirm PermissionType matches the request.
- Persistence failures:
  - Check IStorage availability and permissions; review logs for warnings during save/load.
- Callback not applied:
  - Ensure successful compilation and security scan; confirm BeingManager.ReplacePermissionCallback was invoked.
- User prompts not appearing:
  - Verify IMPermissionAskHandler is configured and IPermissionAskHandler is set in PermissionManager.
- Cache not taking effect:
  - Confirm user opted-in and cache duration is set appropriately; expired entries are cleaned automatically.

**Section sources**
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:187-194](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L187-L194)

## Conclusion
The GlobalACL system provides a centralized, extensible, and auditable permission framework. Its layered evaluation ensures predictable precedence, while persistence and administration interfaces support operational management. Default policies and web tools streamline customization and governance, enabling safe and controlled AI-driven operations across silicon beings.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Rule Definition and Configuration Format
- Rule fields:
  - PermissionType: Enumerated category (e.g., NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
  - ResourcePrefix: Case-insensitive prefix used for matching.
  - Result: Allowed, Denied, or AskUser.
  - Description: Optional human-readable note.
- Persistence:
  - Serialized as a list of AclRuleData keyed under a constant storage key.
- Administration:
  - Web UI endpoints to list and save rules; backend compiles and validates custom callbacks.

**Section sources**
- [GlobalACL.cs:20-49](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L49)
- [GlobalACL.cs:160-180](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L180)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

### ACL Query Mechanism and Rule Matching
- Matching algorithm:
  - Case-insensitive prefix match against ResourcePrefix.
  - First match wins; no match returns null (default deny in PermissionManager).
- Precedence:
  - UserFrequencyCache → IPermissionCallback → Curator (IM) → Non-curator (GlobalACL) → Default deny.

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Examples and Best Practices
- Defining global policies:
  - Add allow rules for trusted domains or paths early to short-circuit evaluation.
  - Use deny rules for sensitive extensions or system directories.
- Rule precedence:
  - Place more specific prefixes before general ones.
- Bulk management:
  - Use web APIs to list and save rules; batch updates to reduce persistence overhead.
- Integration with PermissionManager:
  - For non-curator beings, GlobalACL governs decisions; curators rely on user prompts.
- Administration interfaces:
  - Use PermissionController to manage callbacks; PermissionRequestController to handle user prompts.

**Section sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionRequestController.cs:21-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L413)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
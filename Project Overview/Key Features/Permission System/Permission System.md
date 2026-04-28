# Permission System

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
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
10. [Appendices](#appendices)

## Introduction
This document explains the Permission System that governs access control for silicon beings in the SiliconLifeCollective. It covers the role-based access control architecture, the PermissionManager orchestration, and the GlobalACL implementation. It also documents the permission request workflow, IPermissionAskHandler callbacks, PermissionResult processing, the PermissionType enumeration, permission inheritance, and audit logging capabilities. Practical examples demonstrate permission configuration, request handling, and enforcement, along with integration points for silicon beings and system components.

## Project Structure
The Permission System spans several assemblies:
- Core security primitives and orchestrators live in SiliconLife.Core under Security.
- Default permission policies and IM-based user interaction live in SiliconLife.Common and SiliconLife.Default.
- Web controllers expose administrative UI and APIs for managing permissions and observing requests.

```mermaid
graph TB
subgraph "SiliconLife.Core"
PM["PermissionManager.cs"]
GA["GlobalACL.cs"]
IF["IPermissionCallback.cs"]
IH["IPermissionAskHandler.cs"]
PR["PermissionResult.cs"]
PT["PermissionType.cs"]
FC["UserFrequencyCache.cs"]
AL["AuditLogger.cs"]
end
subgraph "SiliconLife.Common"
DPC["DefaultPermissionCallback.cs"]
end
subgraph "SiliconLife.Default"
IMH["IMPermissionAskHandler.cs"]
PC["PermissionController.cs"]
PRC["PermissionRequestController.cs"]
end
PM --> GA
PM --> IF
PM --> IH
PM --> FC
PM --> AL
DPC -.implements.-> IF
IMH -.implements.-> IH
PC --> PM
PC --> GA
PRC --> IH
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [DefaultPermissionCallback.cs:25-44](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L44)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L26)
- [PermissionRequestController.cs:22-29](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L29)

**Section sources**
- [PermissionManager.cs:16-26](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L26)
- [GlobalACL.cs:51-56](file://src/SiliconLife.Core/Security/GlobalACL.cs#L51-L56)
- [DefaultPermissionCallback.cs:20-25](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L20-L25)
- [IMPermissionAskHandler.cs:18-24](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L18-L24)
- [PermissionController.cs:18-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L26)
- [PermissionRequestController.cs:21-29](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L29)

## Core Components
- PermissionManager: Orchestrates permission checks across frequency cache, domain-specific callback, and GlobalACL, with optional IM-based user prompts for curators.
- GlobalACL: Shared, prefix-matching rule table persisted to storage; first-match-wins policy.
- IPermissionCallback: Domain-specific policy hook for network/file/command rules.
- IPermissionAskHandler: IM-based user prompt handler for AskUser decisions.
- UserFrequencyCache: High-frequency memory cache for user-decided permission prefixes with expiration.
- AuditLogger: Persists permission decisions to time-indexed storage and prints console logs.
- DefaultPermissionCallback: Built-in policy covering network whitelists/blacklists, OS-specific command restrictions, and safe file access patterns.
- IMPermissionAskHandler: IM provider-backed handler that generates allow/deny codes and defers to IIMProvider.
- PermissionTool: Curator-only tool to evaluate permissions and manage ACL rules.
- PermissionController and PermissionRequestController: Web UI/API for editing custom permission callbacks and handling user permission prompts.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [UserFrequencyCache.cs:58-124](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L124)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionTool.cs:26-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L26-L113)
- [PermissionController.cs:19-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L98)
- [PermissionRequestController.cs:22-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L167)

## Architecture Overview
The Permission System follows a layered, prioritized decision pipeline:
1. Frequency cache: High-frequency user decisions (memory-only).
2. Domain-specific callback: Per-being compiled policy.
3. Curator path: IM-based user prompt via IPermissionAskHandler.
4. Non-curator path: GlobalACL lookup.
5. Default deny if no rule matches.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant PM as "PermissionManager"
participant FC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant IMH as "IPermissionAskHandler"
participant GA as "GlobalACL"
participant AL as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>FC : Query(type, resource)
alt Found in cache
FC-->>PM : Allowed/Denied
PM->>AL : AuditLog(reason="Frequency cache")
PM-->>Caller : Decision
else Not cached
PM->>CB : Evaluate(callerId, type, resource)
alt CB returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM->>AL : AuditLog(reason="Callback")
PM-->>Caller : Decision
else CB returns AskUser
alt Caller is Curator
PM->>IMH : AskUser(callerId, type, resource)
IMH-->>PM : AskPermissionResult
PM->>FC : Record(type, resource, result, cachePref)
PM->>AL : AuditLog(reason="User decision (curator)")
PM-->>Caller : Decision
else Not Curator
PM->>GA : Query(type, resource)
alt GA returns Allowed/Denied
GA-->>PM : Allowed/Denied
PM->>AL : AuditLog(reason="Global ACL")
PM-->>Caller : Decision
else No match
PM->>AL : AuditLog(reason="No matching rule, default deny")
PM-->>Caller : Denied
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### PermissionManager Orchestration
- Responsibilities:
  - Owns and exposes FrequencyCache, GlobalAcl, and AskHandler.
  - Supports replacing and resetting the IPermissionCallback for stealth channels.
  - Implements the priority chain: cache → callback → (curator: IM ask) → (non-curator: GlobalACL) → default deny.
  - Emits audit logs for each decision.
- Key methods:
  - CheckPermission: executes the full pipeline and returns a boolean decision.
  - EvaluatePermission: read-only pre-evaluation returning Allowed/Denied/AskUser.
  - SetCustomCallback/ResetCallback: runtime policy replacement.

```mermaid
classDiagram
class PermissionManager {
-owner : SiliconBeingBase
-frequencyCache : UserFrequencyCache
-globalAcl : GlobalACL
-callback : IPermissionCallback
-askHandler : IPermissionAskHandler
+OwnerId : Guid
+IsCurator : bool
+FrequencyCache : UserFrequencyCache
+GlobalAcl : GlobalACL
+SetCustomCallback(callback)
+ResetCallback()
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
#AuditLog(callerId, type, resource, result, reason)
}
class UserFrequencyCache {
+Query(type, resource) PermissionResult?
+Record(type, resource, result, addToCache, customExpiration)
+Remove(type, prefix) bool
+Clear()
+GetAll() CachedPermission[]
}
class GlobalACL {
+Query(type, resource) PermissionResult?
+AddRule(rule)
+RemoveRule(type, prefix) int
+GetAllRules() AclRule[]
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, type, resource) AskPermissionResult
}
class AuditLogger {
+Log(callerId, type, resource, result, reason)
+Query(range) AuditEntry[]
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "uses"
PermissionManager --> IPermissionCallback : "depends on"
PermissionManager --> IPermissionAskHandler : "depends on"
PermissionManager --> AuditLogger : "audits"
```

**Diagram sources**
- [PermissionManager.cs:27-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L112)
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)
- [GlobalACL.cs:56-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L158)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

**Section sources**
- [PermissionManager.cs:78-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

### GlobalACL Implementation
- Rule model: AclRule with PermissionType, ResourcePrefix (case-insensitive), and PermissionResult.
- Evaluation: Iterates rules in order; first prefix match wins. No match returns null.
- Persistence: Optional IStorage-backed serialization/deserialization keyed by "acl/rules".
- Management: AddRule, RemoveRule (by type+prefix), GetAllRules.

```mermaid
flowchart TD
Start(["Query(type, resource)"]) --> Iterate["Iterate rules in order"]
Iterate --> Match{"Matches resource prefix?"}
Match --> |Yes| ReturnResult["Return rule's result"]
Match --> |No| Next["Next rule"]
Next --> Iterate
Iterate --> Done{"End of list?"}
Done --> |Yes| ReturnNull["Return null (no match)"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [GlobalACL.cs:152-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L152-L158)

### PermissionType Enumeration and Inheritance
- PermissionType enumerates supported permission categories:
  - NetworkAccess
  - CommandLine
  - FileAccess
  - Function
  - DataAccess
- Inheritance pattern:
  - DefaultPermissionCallback evaluates per-type rules and falls back to AskUser for unhandled types.
  - PermissionManager routes AskUser to IM for curators or GlobalACL for non-curators.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [DefaultPermissionCallback.cs:65-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L65-L71)
- [PermissionManager.cs:116-121](file://src/SiliconLife.Core/Security/PermissionManager.cs#L116-L121)

### PermissionResult Processing
- PermissionResult is a three-state enum:
  - Allowed
  - Denied
  - AskUser
- PermissionManager interprets these outcomes to decide cache recording, IM prompting, or ACL lookup.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionManager.cs:141-145](file://src/SiliconLife.Core/Security/PermissionManager.cs#L141-L145)
- [PermissionManager.cs:156-160](file://src/SiliconLife.Core/Security/PermissionManager.cs#L156-L160)

### IPermissionAskHandler and IM Integration
- IPermissionAskHandler defines AskUser(callerId, type, resource) returning AskPermissionResult with Allowed, AddToCache, and CacheDuration.
- IMPermissionAskHandler generates random allow/deny codes and delegates to IIMProvider.AskPermissionAsync.
- IIMProvider encapsulates user interaction and emits AskPermissionResult asynchronously.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant IMH as "IMPermissionAskHandler"
participant IM as "IIMProvider"
participant User as "User"
PM->>IMH : AskUser(callerId, type, resource)
IMH->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>User : Present prompt
User-->>IM : Choose allow/deny (+ optional cache)
IM-->>IMH : AskPermissionResult
IMH-->>PM : AskPermissionResult
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)

**Section sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:35-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L35-L45)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)

### DefaultPermissionCallback Policies
- NetworkAccess:
  - Loopback/private IP ranges allowed; specific domains allowed; malicious/suspicious hosts denied; others AskUser.
- CommandLine:
  - OS-aware allow-lists for read-only/system queries; destructive commands denied; multi-command validation; AskUser otherwise.
- FileAccess:
  - Dangerous extensions denied; assembly/data directories restricted; user/public directories allowed; system directories denied; AskUser otherwise.
- Fallback:
  - Function/Data default to Allowed; others AskUser.

**Section sources**
- [DefaultPermissionCallback.cs:46-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L46-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

### UserFrequencyCache Behavior
- Stores CachedPermission entries with PermissionType, ResourcePrefix, Result, CreatedAt, and ExpiresAt.
- Query uses prefix matching; expired entries are ignored.
- Record updates existing entries for the same (type, prefix) pair; cleans expired entries after insertion.

**Section sources**
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [UserFrequencyCache.cs:144-194](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L144-L194)

### Audit Logging
- AuditLogger persists decisions to time-indexed storage and prints console entries.
- PermissionManager invokes AuditLogger with reason metadata ("Frequency cache", "Callback", "User decision (curator)", "Global ACL", "No matching rule, default deny").

**Section sources**
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [PermissionManager.cs:133-135](file://src/SiliconLife.Core/Security/PermissionManager.cs#L133-L135)
- [PermissionManager.cs:143-145](file://src/SiliconLife.Core/Security/PermissionManager.cs#L143-L145)
- [PermissionManager.cs:159-160](file://src/SiliconLife.Core/Security/PermissionManager.cs#L159-L160)
- [PermissionManager.cs:171-173](file://src/SiliconLife.Core/Security/PermissionManager.cs#L171-L173)
- [PermissionManager.cs:176-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L176-L177)

### Web UI and Tool Integration
- PermissionTool:
  - Provides query_permission and manage_acl actions.
  - Resolves resources (e.g., filesystem paths) and reports three-state results plus cache context.
- PermissionController:
  - Loads and saves per-being custom permission callback code via DynamicCompilationExecutor.
  - Lists GlobalACL rules for a given being.
- PermissionRequestController:
  - Renders user prompts, checks pending requests, and records user responses.

```mermaid
sequenceDiagram
participant Curator as "Curator"
participant PT as "PermissionTool"
participant SL as "ServiceLocator"
participant PM as "PermissionManager"
participant GA as "GlobalACL"
Curator->>PT : Execute(action=query_permission, params...)
PT->>SL : GetPermissionManager(beingId)
SL-->>PT : PermissionManager
PT->>PM : EvaluatePermission(callerId, type, resource)
PM-->>PT : Allowed/Denied/AskUser
PT->>PM : FrequencyCache.Query(type, resource)
PM-->>PT : Cached result or null
PT-->>Curator : Status + guidance
```

**Diagram sources**
- [PermissionTool.cs:98-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L209)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionRequestController.cs:121-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L167)

**Section sources**
- [PermissionTool.cs:98-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L209)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionRequestController.cs:121-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L167)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on GlobalACL, IPermissionCallback, IPermissionAskHandler, UserFrequencyCache, and AuditLogger.
  - DefaultPermissionCallback implements IPermissionCallback and encapsulates OS-specific rules.
  - IMPermissionAskHandler implements IPermissionAskHandler and depends on IIMProvider.
- Cohesion:
  - Each component has a focused responsibility: evaluation, persistence, prompting, caching, auditing.
- External integrations:
  - IStorage/ITimeStorage for persistence.
  - IIMProvider for user prompts.
  - DynamicCompilationExecutor for custom callback compilation and loading.

```mermaid
graph LR
PM["PermissionManager"] --> GA["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> FC["UserFrequencyCache"]
PM --> AU["AuditLogger"]
CB --> DPC["DefaultPermissionCallback"]
AH --> IMH["IMPermissionAskHandler"]
IMH --> IM["IIMProvider"]
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-44](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L44)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:16-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L45)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-44](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L44)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations for frequent resources.
- GlobalACL uses linear scan; rule ordering matters. Keep most-specific prefixes earlier to minimize iterations.
- AuditLogger writes to time-indexed storage; consider batching or rate-limiting in high-throughput scenarios.
- IM-based prompts introduce latency; ensure allow/deny codes are generated quickly and UI responsiveness is optimized.

## Troubleshooting Guide
- Permission always AskUser:
  - Verify IPermissionCallback.Evaluate returns Allowed/Denied for the resource; otherwise adjust rules or replace callback.
  - Confirm caller is not a curator; non-curators fall back to GlobalACL.
- Permission always Denied:
  - Check GlobalACL rules for stricter prefixes; remove or reorder conflicting rules.
  - Inspect DefaultPermissionCallback for OS-specific restrictions (e.g., system directories, dangerous extensions).
- No effect after adding ACL rule:
  - Ensure rule ordering places the intended rule before conflicting ones; first match wins.
  - Confirm persistence backend is available and rules were written successfully.
- User prompts not appearing:
  - Verify IPermissionAskHandler is configured and AskUser is returned by callback.
  - Check IM provider availability and ask handler wiring.
- Audit logs missing:
  - Confirm ITimeStorage is configured; AuditLogger writes only when storage is present.

**Section sources**
- [PermissionManager.cs:116-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L116-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Conclusion
The Permission System provides a robust, layered access control framework. It balances automation (frequency cache, domain-specific callback, GlobalACL) with user oversight (IM prompts) and comprehensive auditability. Administrators can tailor policies per silicon being and globally, while curators retain control over sensitive operations. The modular design enables easy extension and integration with system components.

## Appendices

### Practical Examples

- Example: Configure a GlobalACL rule to allow a specific domain
  - Use PermissionTool manage_acl with action=add_rule, specifying permission_type=network, resource_prefix=.example.com, acl_result=allow.
  - Verify with manage_acl list_rules.

- Example: Evaluate a filesystem operation for a silicon being
  - Use PermissionTool query_permission with action=query_permission, permission_type=file, resource=/home/user/document.txt.
  - Review result and cache info to determine if user confirmation is needed.

- Example: Replace a silicon being’s permission callback
  - Use PermissionController Save endpoint to compile and apply a custom callback; empty code removes the custom callback.

- Example: Handle a pending permission request
  - PermissionRequestController renders the prompt page; upon user selection, Respond endpoint records the decision and optional cache preferences.

**Section sources**
- [PermissionTool.cs:213-373](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L373)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionRequestController.cs:54-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L167)
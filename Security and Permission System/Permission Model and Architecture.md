# Permission Model and Architecture

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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

## Introduction
This document explains the permission model architecture, focusing on the multi-tiered evaluation chain: UserFrequencyCache → IPermissionCallback → GlobalACL → Default Deny, with a curator-aware branch that invokes an ask handler when needed. It details the three-state result system (Allowed, Denied, AskUser), how curator vs non-curator roles affect resolution, concrete request flows, callback implementations, and ask handler patterns. It also covers the PermissionType enumeration, resource-based access control, performance considerations for frequency caching, and security implications at each tier.

## Project Structure
The permission system is implemented across core and common modules, with application-specific ask handling:
- Core security primitives: PermissionManager, IPermissionCallback, GlobalACL, PermissionResult, PermissionType, UserFrequencyCache, IPermissionAskHandler, AuditLogger
- Default policy implementation: DefaultPermissionCallback
- Application-level ask handler: IMPermissionAskHandler
- Being identity and curator role: SiliconBeingBase

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
IFB["IPermissionCallback"]
ACL["GlobalACL"]
PR["PermissionResult"]
PT["PermissionType"]
UFC["UserFrequencyCache"]
IAH["IPermissionAskHandler"]
AUD["AuditLogger"]
end
subgraph "Common Policies"
DPC["DefaultPermissionCallback"]
end
subgraph "App Integration"
IMH["IMPermissionAskHandler"]
IIM["IIMProvider"]
end
subgraph "Identity"
SB["SiliconBeingBase"]
end
PM --> UFC
PM --> IFB
PM --> ACL
PM --> IAH
PM --> AUD
IFB --- DPC
IAH --- IMH
IMH --- IIM
PM --> SB
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [SiliconBeingBase.cs:220-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L220-L224)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [permission-system.md:1-216](file://docs/en/permission-system.md#L1-L216)

## Core Components
- PermissionManager orchestrates the evaluation chain and integrates auditing.
- IPermissionCallback defines domain-specific rules; DefaultPermissionCallback provides comprehensive defaults for network, command line, and file access.
- GlobalACL stores prefix-matching rules shared across beings.
- UserFrequencyCache caches high-frequency user decisions with expiration.
- IPermissionAskHandler abstracts user prompts; IMPermissionAskHandler uses the IM provider to collect allow/deny codes.
- PermissionResult and PermissionType define the decision space and operation categories.
- AuditLogger records all decisions with reason metadata.
- SiliconBeingBase exposes IsCurator used by PermissionManager to branch behavior.

Key responsibilities:
- Priority chain enforcement and branching based on curator status
- Three-state result propagation and caching
- Resource-based matching via prefix semantics
- Auditing every decision path

**Section sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [SiliconBeingBase.cs:220-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L220-L224)

## Architecture Overview
The permission evaluation follows a strict priority chain with a curator-aware branch:

```mermaid
flowchart TD
Start(["CheckPermission(callerId, type, resource)"]) --> Cache["Query UserFrequencyCache"]
Cache --> |Hit| ReturnCache["Return cached Allowed/Denied"]
Cache --> |Miss| Callback["Invoke IPermissionCallback.Evaluate()"]
Callback --> |Allowed/Denied| ReturnCB["Return result"]
Callback --> |AskUser or no callback| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser()"]
Ask --> Record["Record decision in cache if opted-in"]
Record --> ReturnAsk["Return user decision"]
Branch --> |No| ACL["GlobalACL.Query(type, resource)"]
ACL --> |Match| ReturnACL["Return matched result"]
ACL --> |No match| Deny["Default deny"]
ReturnCache --> End(["Exit"])
ReturnCB --> End
ReturnAsk --> End
ReturnACL --> End
Deny --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:29-33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L29-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:27-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L27-L31)

## Detailed Component Analysis

### PermissionManager
Orchestrates the evaluation pipeline:
- Checks UserFrequencyCache first for fast-path decisions
- Delegates to IPermissionCallback for domain-specific logic
- If AskUser or no callback:
  - Curator: calls IPermissionAskHandler to prompt the user
  - Non-curator: consults GlobalACL; otherwise denies by default
- Audits each decision with reason metadata

```mermaid
classDiagram
class PermissionManager {
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+bool CheckPermission(callerId, permissionType, resource) bool
+PermissionResult EvaluatePermission(callerId, permissionType, resource) PermissionResult
-void AuditLog(...)
}
class UserFrequencyCache {
+int Count
+PermissionResult? Query(permissionType, resource)
+void Record(permissionType, resource, result, addToCache, customExpiration)
}
class IPermissionCallback {
<<interface>>
+PermissionResult Evaluate(callerId, permissionType, resource)
}
class GlobalACL {
+int RuleCount
+PermissionResult? Query(permissionType, resource)
+void AddRule(rule)
+int RemoveRule(permissionType, resourcePrefix)
}
class IPermissionAskHandler {
<<interface>>
+AskPermissionResult AskUser(callerId, permissionType, resource)
}
class AuditLogger {
+void Log(callerId, permissionType, resource, result, reason)
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> IPermissionCallback : "delegates"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionAskHandler : "prompts"
PermissionManager --> AuditLogger : "audits"
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:58-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

**Section sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [PermissionManager.cs:189-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L189-L225)

### IPermissionCallback and DefaultPermissionCallback
- IPermissionCallback defines the contract for domain-specific rules returning Allowed, Denied, or AskUser.
- DefaultPermissionCallback implements comprehensive policies:
  - NetworkAccess: loopback and private IP allowances, explicit allow/deny lists, and AskUser fallback
  - CommandLine: cross-platform allow/deny sets for read-only vs destructive commands, with multi-command chaining support
  - FileAccess: dangerous extension denial, app data directory protection, per-being Temp allowance, user/public folder allowances, and OS-specific system path denials

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant CB as "DefaultPermissionCallback"
participant ACL as "GlobalACL"
participant AH as "IPermissionAskHandler"
Caller->>PM : CheckPermission(type, resource)
PM->>PM : Query UserFrequencyCache
alt Cache hit
PM-->>Caller : Allowed/Denied
else Cache miss
PM->>CB : Evaluate(type, resource)
alt Allowed/Denied
PM-->>Caller : Result
else AskUser or no callback
PM->>PM : IsCurator?
alt Curator
PM->>AH : AskUser(type, resource)
AH-->>PM : Allow/Deny (+cache options)
PM-->>Caller : Decision
else Non-curator
PM->>ACL : Query(type, resource)
alt Match
PM-->>Caller : Result
else No match
PM-->>Caller : Denied
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:27-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L27-L31)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)

### GlobalACL
- Stores AclRule entries with PermissionType, ResourcePrefix, and PermissionResult.
- First-match-wins prefix matching (case-insensitive).
- Optional persistence via IStorage.

```mermaid
flowchart TD
Q["Query(type, resource)"] --> Iterate["Iterate rules in order"]
Iterate --> Match{"type == rule.type<br/>and resource startsWith rule.prefix"}
Match --> |Yes| ReturnRule["Return rule.result"]
Match --> |No| Next["Next rule"]
Next --> Iterate
Iterate --> |End| Null["Return null (no match)"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)

**Section sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)

### UserFrequencyCache
- In-memory cache of CachedPermission entries keyed by PermissionType and ResourcePrefix.
- Supports configurable expiration and manual removal/clearing.
- Used to short-circuit frequent decisions and reduce UI prompts.

```mermaid
classDiagram
class UserFrequencyCache {
+int Count
+PermissionResult? Query(permissionType, resource)
+void Record(permissionType, resource, result, addToCache, customExpiration)
+bool Remove(permissionType, resourcePrefix)
+void Clear()
+CachedPermission[] GetAll()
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
- [UserFrequencyCache.cs:58-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L115)
- [UserFrequencyCache.cs:19-47](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L19-L47)

**Section sources**
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

### IPermissionAskHandler and IMPermissionAskHandler
- IPermissionAskHandler abstracts user prompting.
- IMPermissionAskHandler generates random allow/deny codes and delegates to IIMProvider to present the prompt and collect the response.
- The returned AskPermissionResult includes whether to cache the decision and optional duration.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant AH as "IMPermissionAskHandler"
participant IIM as "IIMProvider"
PM->>AH : AskUser(callerId, type, resource)
AH->>IIM : AskPermissionAsync(type, resource, allowCode, denyCode)
IIM-->>AH : AskPermissionResult(allowed, addToCache, cacheDuration)
AH-->>PM : AskPermissionResult
```

**Diagram sources**
- [IPermissionAskHandler.cs:27-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L27-L31)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)

**Section sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)

### PermissionResult and PermissionType
- PermissionResult: three-state outcome (Allowed, Denied, AskUser).
- PermissionType: categorizes operations such as NetworkAccess, CommandLine, FileAccess, Function, DataAccess, ToolAction.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)

### Curator vs Non-Curator Roles
- SiliconBeingBase.IsCurator determines whether a being has curator privileges.
- PermissionManager branches:
  - Curator: prompts user via IPermissionAskHandler
  - Non-curator: consults GlobalACL; otherwise denies by default

```mermaid
flowchart TD
C["IsCurator?"] --> |Yes| Prompt["Prompt user via AskHandler"]
C --> |No| ACLQ["Query GlobalACL"]
ACLQ --> |Match| AllowDeny["Return matched result"]
ACLQ --> |No match| Deny["Default deny"]
```

**Diagram sources**
- [SiliconBeingBase.cs:220-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L220-L224)
- [PermissionManager.cs:148-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L177)

**Section sources**
- [SiliconBeingBase.cs:220-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L220-L224)
- [PermissionManager.cs:148-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L177)

### Concrete Request Flows and Examples

#### Example 1: File Read (Non-Curator)
- Flow: Cache miss → Callback returns AskUser → Non-curator → GlobalACL matches allowed prefix → Allowed
- Outcome: Allowed without user prompt

#### Example 2: Code Execution (Curator)
- Flow: Cache miss → Callback returns AskUser → Curator → AskHandler prompts user → User allows → Decision recorded in cache if opted-in
- Outcome: Allowed after user confirmation

#### Example 3: Cached Denial
- Flow: Cache hit with Denied → Immediate Denied
- Outcome: Denied without further checks

These flows align with documented scenarios and the evaluation order.

**Section sources**
- [permission-system.md:366-402](file://docs/en/permission-system.md#L366-L402)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Resource-Based Access Control
- Resources are matched using prefix semantics against PermissionType and resource strings.
- GlobalACL supports adding/removing rules and persists them via IStorage.
- DefaultPermissionCallback applies resource-specific heuristics (e.g., URL host parsing, file path normalization, OS-specific paths).

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache for fast-path decisions
  - IPermissionCallback for policy evaluation
  - GlobalACL for non-curator fallback rules
  - IPermissionAskHandler for curator prompts
  - AuditLogger for decision logging
- DefaultPermissionCallback depends on OS detection and service locators for path resolution.
- IMPermissionAskHandler depends on IIMProvider for user interaction.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> IFB["IPermissionCallback"]
PM --> ACL["GlobalACL"]
PM --> IAH["IPermissionAskHandler"]
PM --> AUD["AuditLogger"]
IFB --- DPC["DefaultPermissionCallback"]
IAH --- IMH["IMPermissionAskHandler"]
IMH --- IIM["IIMProvider"]
PM --> SB["SiliconBeingBase"]
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [IIMProvider.cs:83-100](file://src/SiliconLife.Core/IM/IIMProvider.cs#L83-L100)
- [SiliconBeingBase.cs:220-224](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L220-L224)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)

## Performance Considerations
- UserFrequencyCache short-circuits repeated checks, reducing callback and UI overhead. Entries expire by default and can be customized per decision.
- GlobalACL uses first-match prefix matching; keep rules ordered with most specific prefixes earlier for faster hits.
- DefaultPermissionCallback performs string and path operations; avoid overly broad prefixes in callbacks to minimize work.
- AuditLogger writes to time-indexed storage only when configured; consider enabling it selectively in high-throughput environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Unexpected denial:
  - Verify IsCurator status and GlobalACL rules
  - Inspect frequency cache for HighDeny entries
  - Review callback logic for unintended AskUser/Denied outcomes
- Permissions not expiring:
  - Confirm cache expiration settings and system clock synchronization
- Audit logs missing:
  - Ensure AuditLogger is registered and storage backend is accessible

**Section sources**
- [permission-system.md:404-428](file://docs/en/permission-system.md#L404-L428)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Conclusion
The permission model enforces a clear, auditable, and extensible evaluation chain. It balances security and usability through:
- Fast-path caching for frequent decisions
- Domain-specific callbacks for nuanced policies
- Curator-driven user prompts for sensitive actions
- Global ACL for baseline control and default deny posture

Adhering to least privilege, leveraging time-limited permissions, and monitoring audit logs will maintain robust security while supporting productive AI workflows.
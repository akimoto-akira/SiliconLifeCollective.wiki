# Permission Result Processing

<cite>
**Referenced Files in This Document**
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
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

## Introduction
This document explains the PermissionResult enumeration and the end-to-end permission processing pipeline. It covers the three-state result model (Allowed, Denied, AskUser), how results propagate through the system, how they are aggregated from multiple sources, and how they convert into actionable outcomes. It also documents caching, performance characteristics, and best practices for high-throughput scenarios.

## Project Structure
The permission system spans core security abstractions and default implementations, plus web UI and controllers that surface user prompts and manage global ACL rules.

```mermaid
graph TB
subgraph "Core Security"
PR["PermissionResult<br/>enum"]
PT["PermissionType<br/>enum"]
PM["PermissionManager"]
CB["IPermissionCallback"]
GA["GlobalACL"]
UFC["UserFrequencyCache"]
IQ["IPermissionAskHandler"]
end
subgraph "Default Implementations"
DPC["DefaultPermissionCallback"]
IMH["IMPermissionAskHandler"]
end
subgraph "Web UI"
PRC["PermissionRequestController"]
PC["PermissionController"]
end
PR --> PM
PT --> PM
PM --> CB
PM --> GA
PM --> IQ
IQ --> IMH
CB --> DPC
PM --> UFC
PRC --> IQ
PC --> GA
```

**Diagram sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [UserFrequencyCache.cs:58-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L115)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)

**Section sources**
- [PermissionResult.cs:14-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L14-L31)
- [PermissionManager.cs:16-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L92)
- [IPermissionCallback.cs:14-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L14-L35)
- [IPermissionAskHandler.cs:14-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L14-L33)
- [UserFrequencyCache.cs:14-57](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L14-L57)
- [PermissionType.cs:14-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L14-L36)
- [GlobalACL.cs:14-56](file://src/SiliconLife.Core/Security/GlobalACL.cs#L14-L56)
- [DefaultPermissionCallback.cs:18-44](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L18-L44)
- [IMPermissionAskHandler.cs:18-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L18-L35)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionController.cs:16-41](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L41)

## Core Components
- PermissionResult: The three-state outcome of a permission evaluation.
- PermissionType: The category of permission being checked.
- PermissionManager: Orchestrates evaluation across caches, callbacks, and user prompts.
- IPermissionCallback: Domain-specific evaluator returning PermissionResult.
- GlobalACL: Shared, persisted rule table for prefix-based matching.
- UserFrequencyCache: High-frequency user-decided results with expiration.
- IPermissionAskHandler: Asks the user for decisions when the callback returns AskUser.
- DefaultPermissionCallback: Built-in rules for network, command, and file access.
- IMPermissionAskHandler: IM-based user prompt implementation.
- Web controllers: Surface permission dialogs and manage ACL rules.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionRequestController.cs:19-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L165)
- [PermissionController.cs:16-135](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16-L135)

## Architecture Overview
The PermissionManager evaluates permissions in a strict priority order and converts PermissionResult outcomes into a boolean decision for callers.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant IQ as "IPermissionAskHandler"
participant IMH as "IMPermissionAskHandler"
participant GA as "GlobalACL"
Caller->>PM : CheckPermission(callerId, permissionType, resource)
PM->>UFC : Query(permissionType, resource)
alt Found cached result
UFC-->>PM : PermissionResult?
PM->>PM : Convert to boolean
PM-->>Caller : Allowed/Denied
else No cached result
PM->>CB : Evaluate(callerId, permissionType, resource)
alt Callback returns Allowed/Denied
CB-->>PM : PermissionResult
PM->>PM : Convert to boolean
PM-->>Caller : Allowed/Denied
else Callback returns AskUser
alt Owner is Curator
PM->>IQ : AskUser(...)
IQ->>IMH : AskUser(...)
IMH-->>IQ : AskPermissionResult
IQ-->>PM : AskPermissionResult
PM->>UFC : Record(permissionType, resource, result, ...)
PM-->>Caller : Allowed/Denied
else Owner is Non-Curator
PM->>GA : Query(permissionType, resource)
alt Match found
GA-->>PM : PermissionResult
PM->>PM : Convert to boolean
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
- [IPermissionCallback.cs:33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33)
- [IPermissionAskHandler.cs:31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### PermissionResult Enumeration
- Allowed: Explicitly permits the operation.
- Denied: Explicitly rejects the operation.
- AskUser: Defer to the user for a decision.

These states are the atomic outcomes used throughout evaluation and conversion to boolean decisions.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### PermissionManager Evaluation Flow
- Priority 1: UserFrequencyCache (prefix match, memory-only, configurable expiration).
- Priority 2: IPermissionCallback (domain-specific rules).
- Priority 3: Branching
  - Curator: IPermissionAskHandler (IM prompt) -> record decision in cache if opted-in.
  - Non-Curator: GlobalACL -> default deny if no match.

The manager logs audit events and returns a boolean decision.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Q1["Query UserFrequencyCache"]
Q1 --> Cached{"Cached result?"}
Cached --> |Yes| Convert1["Convert to boolean"]
Convert1 --> End1(["Return Allowed/Denied"])
Cached --> |No| Q2["Callback.Evaluate(...)"]
Q2 --> Decision{"Allowed/Denied/AskUser"}
Decision --> |Allowed| Convert2["Convert to boolean"]
Convert2 --> End2(["Return Allowed"])
Decision --> |Denied| Convert3["Convert to boolean"]
Convert3 --> End3(["Return Denied"])
Decision --> |AskUser| Curator{"Owner is Curator?"}
Curator --> |Yes| Ask["IPermissionAskHandler.AskUser(...)"]
Ask --> Record["Record in UserFrequencyCache (opt-in)"]
Record --> Convert4["Convert to boolean"]
Convert4 --> End4(["Return Allowed/Denied"])
Curator --> |No| GQ["GlobalACL.Query(...)"]
GQ --> GM{"Match found?"}
GM --> |Yes| Convert5["Convert to boolean"]
Convert5 --> End5(["Return Allowed/Denied"])
GM --> |No| DefaultDeny["Default deny"]
DefaultDeny --> End6(["Return Denied"])
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)

### IPermissionCallback and DefaultPermissionCallback
- IPermissionCallback.Evaluate returns a PermissionResult used to short-circuit evaluation or trigger user prompts.
- DefaultPermissionCallback implements rules for:
  - NetworkAccess: whitelist/blacklist, private IP ranges, ask-user for others.
  - CommandLine: OS-aware allow/deny lists and multi-command aggregation.
  - FileAccess: extension bans, system directories, user directories, ask-user otherwise.
  - Other types default to Allowed or AskUser depending on type.

```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class DefaultPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
-EvaluateNetwork(resource) PermissionResult
-EvaluateCommandLine(callerId, resource) PermissionResult
-EvaluateFileAccess(callerId, resource) PermissionResult
}
IPermissionCallback <|.. DefaultPermissionCallback
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:44-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L666)

### IPermissionAskHandler and IMPermissionAskHandler
- IPermissionAskHandler.AskUser returns an AskPermissionResult containing Allowed, AddToCache, and CacheDuration.
- IMPermissionAskHandler generates random allow/deny codes and delegates to an IM provider to collect user input.

```mermaid
classDiagram
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class IMPermissionAskHandler {
-_imProvider
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
IPermissionAskHandler <|.. IMPermissionAskHandler
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)

### UserFrequencyCache
- Stores CachedPermission entries keyed by PermissionType and resource prefix.
- Supports prefix matching, expiration, and explicit removal.
- Records user decisions and optionally updates cache entries when asked by the ask handler.

```mermaid
classDiagram
class CachedPermission {
+PermissionType
+ResourcePrefix
+Result
+CreatedAt
+ExpiresAt
+IsExpired
}
class UserFrequencyCache {
-_cache : CachedPermission[]
-_expiration : TimeSpan
+Query(type, resource) PermissionResult?
+Record(type, resource, result, addToCache, customExpiration) void
+Remove(type, prefix) bool
+Clear() void
+GetAll() CachedPermission[]
}
UserFrequencyCache --> CachedPermission : "stores"
```

**Diagram sources**
- [UserFrequencyCache.cs:19-47](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L19-L47)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

### GlobalACL
- Maintains ordered AclRule entries with prefix matching.
- Persists rules to storage when constructed with an IStorage instance.
- Returns PermissionResult? for the first matching rule; null means no match.

```mermaid
classDiagram
class AclRule {
+PermissionType
+ResourcePrefix
+Result
+Description
}
class GlobalACL {
-_rules : AclRule[]
+Query(type, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(type, prefix) int
+GetAllRules() AclRule[]
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

### Web Integration: PermissionRequestController and PermissionController
- PermissionRequestController renders a permission dialog, collects user choice, and resolves a TaskCompletionSource to deliver AskPermissionResult to the ask handler.
- PermissionController manages ACL rule listing and saving custom permission callback code for a silicon being.

```mermaid
sequenceDiagram
participant Browser as "Browser"
participant PRC as "PermissionRequestController"
participant IMH as "IMPermissionAskHandler"
participant PM as "PermissionManager"
Browser->>PRC : GET /permission/request?userId=...&type=...&resource=...
PRC-->>Browser : HTML dialog with Allow/Deny buttons and cache options
Browser->>PRC : GET /permission/respond?userId=...&allowed=...&addToCache=...&cacheDuration=...
PRC-->>Browser : JSON {success : true}
Note over PRC,IMH : IMH.AskUser(...) receives allow/deny codes and waits for user input
IMH-->>PM : AskPermissionResult (Allowed, AddToCache, CacheDuration)
```

**Diagram sources**
- [PermissionRequestController.cs:52-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L52-L165)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionManager.cs:148-161](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L161)

**Section sources**
- [PermissionRequestController.cs:52-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L52-L165)
- [PermissionController.cs:100-135](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L100-L135)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache for fast-path decisions.
  - IPermissionCallback for domain-specific rules.
  - IPermissionAskHandler for AskUser outcomes.
  - GlobalACL for non-curator fallback.
- DefaultPermissionCallback implements IPermissionCallback and encapsulates rules for network, command, and file access.
- IMPermissionAskHandler implements IPermissionAskHandler and integrates with an IM provider.
- Web controllers depend on the ask handler and permission manager to present and process user decisions.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> IQ["IPermissionAskHandler"]
PM --> GA["GlobalACL"]
CB --> DPC["DefaultPermissionCallback"]
IQ --> IMH["IMPermissionAskHandler"]
PRC["PermissionRequestController"] --> IQ
PC["PermissionController"] --> GA
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25)
- [IMPermissionAskHandler.cs:24](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24)
- [PermissionRequestController.cs:19](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19)
- [PermissionController.cs:16](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25)
- [IMPermissionAskHandler.cs:24](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24)
- [PermissionRequestController.cs:19](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19)
- [PermissionController.cs:16](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L16)

## Performance Considerations
- Fast-path caching:
  - UserFrequencyCache reduces repeated user prompts for frequent resources. Use prefix matching to minimize overhead.
  - Expiration is configurable; tune for workload patterns.
- Evaluation order:
  - Cache lookup is O(n) over cached entries; keep the number of high-frequency entries reasonable.
  - Callback evaluation is deterministic and fast; avoid heavy I/O inside Evaluate.
- GlobalACL:
  - Ordered prefix matching; place most-specific prefixes earlier to reduce comparisons.
- Concurrency:
  - UserFrequencyCache and GlobalACL use locks around mutations; keep Evaluate lightweight to avoid contention.
- Web prompts:
  - Minimize prompt frequency by leveraging AskUser judiciously and caching user decisions when appropriate.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission always denied:
  - Verify UserFrequencyCache entries for the resource prefix and expiration.
  - Check IPermissionCallback.Evaluate logic for the PermissionType/resource combination.
  - For non-curators, confirm GlobalACL has a matching rule or falls back to deny.
- Permission always asks user:
  - Ensure IPermissionCallback returns Allowed/Denied for the target resource when possible.
  - Confirm ask handler is configured for curators.
- Web prompt not appearing:
  - Ensure the ask handler is wired and the owner is a curator.
  - Verify the web controller routes (/permission/request and /permission/respond) are reachable.
- ACL changes not taking effect:
  - Confirm persistence to storage is enabled and rules are saved/loaded correctly.
  - Check for exceptions during load/save and review logs.

**Section sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [DefaultPermissionCallback.cs:44-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L666)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [PermissionRequestController.cs:19-50](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L19-L50)
- [PermissionController.cs:137-271](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L271)

## Conclusion
PermissionResult provides a concise, composable model for permission outcomes. PermissionManager orchestrates evaluation across caches, callbacks, and user prompts, converting results into actionable booleans. DefaultPermissionCallback and GlobalACL offer robust, extensible rule sets, while UserFrequencyCache optimizes for high-throughput scenarios. Proper configuration of ask handlers and web controllers ensures smooth user experiences and secure defaults.
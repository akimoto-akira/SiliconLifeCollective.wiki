# Permission System

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [PermissionRequestQueue.cs](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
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
This document explains the Silicon Life Collective permission system. It covers the PermissionManager architecture, the permission callback chain, and the decision-making process across permission types. It also documents permission results, the callback interface system, permission caching, frequency limiting, user-based permission management, permission inheritance, default permissions, and permission override scenarios. Practical examples are provided via file references and diagrams mapped to the actual codebase.

## Project Structure
The permission system spans three layers:
- Core security abstractions and policies
- Default policy implementations
- Application integration for user prompts and web management

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
IF["IPermissionCallback"]
IR["IPermissionAskHandler"]
PR["PermissionResult"]
PT["PermissionType"]
UFC["UserFrequencyCache"]
ACL["GlobalACL"]
end
subgraph "Default Implementation"
DPC["DefaultPermissionCallback"]
end
subgraph "App Integration"
IMH["IMPermissionAskHandler"]
PRQ["PermissionRequestQueue"]
PC["PermissionController"]
PRC["PermissionRequestController"]
end
PM --> IF
PM --> IR
PM --> UFC
PM --> ACL
DPC --> IF
IMH --> IR
PC --> PM
PRC --> PRQ
PRQ --> IMH
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-87](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L87)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionRequestQueue.cs:38-54](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L38-L54)
- [PermissionController.cs:19-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L43)
- [PermissionRequestController.cs:23-53](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L23-L53)

**Section sources**
- [PermissionManager.cs:16-26](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L26)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:22-53](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L22-L53)

## Core Components
- PermissionManager: Central orchestrator for permission decisions, with priority chain: frequency cache → callback → user prompt (curator) or Global ACL (non-curator).
- PermissionType: Enumerates supported permission categories (network, command line, file access, function, data access, tool action).
- PermissionResult: Three-state decision outcomes (Allowed, Denied, AskUser).
- IPermissionCallback: Interface for domain-specific rules.
- DefaultPermissionCallback: Built-in rules for network, command line, and file access.
- UserFrequencyCache: High-frequency memory cache keyed by permission type and resource prefix with expiration.
- GlobalACL: Shared, persisted ACL rule table with prefix matching and persistence support.
- IPermissionAskHandler: Interface for prompting users for decisions.
- IMPermissionAskHandler: IM-based implementation delegating to IIMProvider.
- PermissionRequestQueue: Queue and lifecycle management for permission prompts with timeouts and concurrency control.
- Web controllers: Expose APIs to manage and apply custom permission callbacks and to render permission prompts.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-87](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L87)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionRequestQueue.cs:38-54](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L38-L54)
- [PermissionController.cs:19-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L43)
- [PermissionRequestController.cs:23-53](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L23-L53)

## Architecture Overview
The permission decision pipeline follows a strict priority order with caching and user escalation.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Curator as "Curator?"
participant IMH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>Cache : Query(type, resource)
alt Cache hit
Cache-->>PM : Allowed/Denied
PM-->>Caller : Decision
else Cache miss
PM->>CB : Evaluate(callerId, type, resource)
alt CB returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Decision
else AskUser
PM->>Curator : IsCurator?
alt Curator
PM->>IMH : AskUser(callerId, type, resource)
IMH-->>PM : AskPermissionResult
PM->>Cache : Record(type, resource, result, cachePref)
PM-->>Caller : Decision
else Non-curator
PM->>ACL : Query(type, resource)
alt ACL match
ACL-->>PM : Allowed/Denied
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
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### PermissionManager
- Responsibilities:
  - Owns a silicon being’s permission policy.
  - Maintains a user frequency cache, a global ACL, a custom callback, and an ask handler.
  - Provides two modes:
    - CheckPermission: returns a boolean decision and records user decisions in cache.
    - EvaluatePermission: returns Allowed/Denied/AskUser without prompting.
- Priority chain:
  1) UserFrequencyCache (memory-only, prefix match)
  2) IPermissionCallback (domain-specific rules)
  3) Curator path: IPermissionAskHandler (IM prompt) with cache recording
  4) Non-curator path: GlobalACL lookup
  5) Default deny if no rule matches
- Custom callback management:
  - SetCustomCallback: replace with a compiled, custom callback.
  - ResetCallback: revert to default callback.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Q1["Query UserFrequencyCache"]
Q1 --> Hit{"Cache hit?"}
Hit --> |Yes| ReturnCache["Return cached decision"]
Hit --> |No| Q2["Invoke IPermissionCallback.Evaluate"]
Q2 --> CBRes{"Allowed/Denied?"}
CBRes --> |Yes| ReturnCB["Return callback decision"]
CBRes --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| Ask["AskUser via IPermissionAskHandler"]
Ask --> Record["Record in UserFrequencyCache"]
Record --> ReturnUser["Return user decision"]
Curator --> |No| Q3["Query GlobalACL"]
Q3 --> ACLHit{"ACL match?"}
ACLHit --> |Yes| ReturnACL["Return ACL decision"]
ACLHit --> |No| DefaultDeny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:78-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L112)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

### Permission Types and Results
- PermissionType enumerates:
  - NetworkAccess
  - CommandLine
  - FileAccess
  - Function
  - DataAccess
  - ToolAction
- PermissionResult:
  - Allowed
  - Denied
  - AskUser

These define the scope and outcome semantics for all permission checks.

**Section sources**
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Callback Interface System
- IPermissionCallback:
  - Contract: Evaluate(callerId, type, resource) -> PermissionResult.
  - Purpose: Encapsulate domain-specific rules (e.g., network allowlists, file path safety).
- DefaultPermissionCallback:
  - Implements IPermissionCallback with built-in rules for:
    - NetworkAccess: whitelist/blacklist, loopback/private ranges, ask-user for others.
    - CommandLine: OS-aware allowlists/denylists for read-only/system queries.
    - FileAccess: deny dangerous extensions, protect app data directories, allow user/public folders, deny system paths.
    - Other types default to Allowed or AskUser depending on type.

```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, type, resource) PermissionResult
}
class DefaultPermissionCallback {
-string appDataDirectory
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
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

### Permission Caching and Frequency Limiting
- UserFrequencyCache:
  - Stores CachedPermission entries keyed by (PermissionType, ResourcePrefix).
  - Prefix-based matching during queries.
  - Optional user opt-in to cache; supports custom expiration.
  - Memory-only, cleaned periodically; exposes operations to record, query, remove, clear, enumerate.
- GlobalACL:
  - Persistent rule table with prefix matching; first-match-wins.
  - Rules stored via IStorage; supports add/remove/get-all.

```mermaid
flowchart TD
A["User Decision"] --> B["Record(type, resource, result, addToCache, customExpiration)"]
B --> C{"addToCache?"}
C --> |No| D["Skip caching"]
C --> |Yes| E["Insert/Update entry with expiration"]
E --> F["CleanExpired()"]
F --> G["Query(type, resource)"]
G --> H{"Prefix match?"}
H --> |Yes| I["Return cached result"]
H --> |No| J["Return null"]
```

**Diagram sources**
- [UserFrequencyCache.cs:91-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [UserFrequencyCache.cs:91-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L142)
- [GlobalACL.cs:56-87](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L87)
- [GlobalACL.cs:115-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L115-L158)

### User-Based Permission Management and Escalation
- IMPermissionAskHandler:
  - Generates two random 6-digit codes and delegates to IIMProvider.AskPermissionAsync.
- PermissionRequestQueue:
  - Manages pending permission requests with:
    - Enqueue/Dequeue, active request tracking, timeout handling (30 minutes), completion, cancellation, and UI notification.
    - Validates responses against active request and user identity.
- Web controllers:
  - PermissionController: renders permission callback editor and manages saving/loading custom callbacks.
  - PermissionRequestController: serves the permission prompt page, checks pending requests, and handles user responses.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant PRC as "PermissionRequestController"
participant PRQ as "PermissionRequestQueue"
participant IMH as "IMPermissionAskHandler"
participant IIM as "IIMProvider"
UI->>PRC : GET /permission/request?userId=...&type=...&resource=...
PRC->>PRQ : EnqueueRequestAsync(...)
PRQ->>IMH : AskUser(...)
IMH->>IIM : AskPermissionAsync(type, resource, allowCode, denyCode)
IIM-->>IMH : Task<AskPermissionResult>
IMH-->>PRQ : AskPermissionResult
PRQ-->>UI : Notify active request
UI->>PRC : POST /permission/respond?userId=...&allowed=...&addToCache=...&cacheDuration=...
PRC->>PRQ : HandlePermissionResponse(...)
PRQ-->>UI : Complete request and process next
```

**Diagram sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionRequestQueue.cs:77-158](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L77-L158)
- [PermissionRequestController.cs:55-185](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L55-L185)

**Section sources**
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionRequestQueue.cs:38-54](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L38-L54)
- [PermissionRequestQueue.cs:163-209](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L163-L209)
- [PermissionRequestQueue.cs:334-375](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L334-L375)
- [PermissionRequestController.cs:122-185](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L122-L185)

### Permission Decision-Making Examples
- NetworkAccess:
  - Loopback and private IP ranges allowed; ask-user for others; blacklist certain hosts.
- CommandLine:
  - OS-aware allowlists for read-only/system queries; deny destructive commands; multi-command evaluation aggregates results.
- FileAccess:
  - Deny dangerous extensions; protect app data directories; allow user/public folders; deny system paths.

**Section sources**
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)

### Permission Inheritance, Defaults, and Overrides
- Inheritance:
  - PermissionManager instances are owned by silicon beings; each has its own callback and ask handler.
- Default permissions:
  - DefaultPermissionCallback defines safe defaults for most types; ToolAction and Function/DataAccess default to Allowed unless overridden.
- Overrides:
  - Custom compiled callbacks can be set via PermissionManager.SetCustomCallback and later reset via ResetCallback.
  - Web UI allows loading/storing custom callback code and applying it to a being.

**Section sources**
- [PermissionManager.cs:78-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L112)
- [DefaultPermissionCallback.cs:64-70](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L64-L70)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on IPermissionCallback, IPermissionAskHandler, UserFrequencyCache, and GlobalACL.
  - DefaultPermissionCallback implements IPermissionCallback.
  - IMPermissionAskHandler implements IPermissionAskHandler and depends on IIMProvider.
  - PermissionRequestQueue coordinates UI and IM interactions.
- Cohesion:
  - Each component encapsulates a single responsibility: evaluation, caching, ACL, prompting, or web management.
- External integration:
  - Persistence via IStorage for GlobalACL rules.
  - Dynamic compilation and security scanning for custom callbacks.

```mermaid
graph LR
PM["PermissionManager"] --> IF["IPermissionCallback"]
PM --> IR["IPermissionAskHandler"]
PM --> UFC["UserFrequencyCache"]
PM --> ACL["GlobalACL"]
DPC["DefaultPermissionCallback"] --> IF
IMH["IMPermissionAskHandler"] --> IR
PRQ["PermissionRequestQueue"] --> IMH
PC["PermissionController"] --> PM
PRC["PermissionRequestController"] --> PRQ
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionRequestQueue.cs:38-54](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L38-L54)
- [PermissionController.cs:19-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L19-L43)
- [PermissionRequestController.cs:23-53](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L23-L53)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-87](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L87)

## Performance Considerations
- Frequency cache:
  - Reduces repeated user prompts for frequent decisions; prefix matching minimizes overhead.
- Evaluation short-circuit:
  - PermissionManager stops at first decision-producing stage (cache, callback, or ACL).
- Concurrency:
  - PermissionRequestQueue serializes prompts and uses timeouts to prevent backlog growth.
- Persistence:
  - GlobalACL persists rules; ensure efficient storage reads/writes to avoid UI latency.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denied unexpectedly:
  - Use EvaluatePermission to inspect the decision path without prompting.
  - Check UserFrequencyCache for stale entries and clear if needed.
  - Verify GlobalACL rules for conflicting prefixes.
- User prompt not appearing:
  - Confirm IPermissionAskHandler availability and IM integration.
  - Check PermissionRequestQueue status and timeouts.
- Custom callback not applied:
  - Validate compilation and security scan results.
  - Ensure the being’s PermissionManager has the custom callback set and not reset.

**Section sources**
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [UserFrequencyCache.cs:175-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L175-L182)
- [GlobalACL.cs:152-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L152-L158)
- [PermissionRequestQueue.cs:250-256](file://src/SiliconLife.App/IM/PermissionRequestQueue.cs#L250-L256)
- [PermissionController.cs:233-268](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L233-L268)

## Conclusion
The Silicon Life Collective permission system balances safety and usability through a layered design:
- Immediate caching for high-frequency decisions,
- Domain-specific callbacks for precise control,
- User escalation for ambiguous cases,
- Shared ACL for organizational defaults,
- Web-managed customization for advanced users.

This architecture enables robust permission enforcement, clear auditability, and flexible policy customization across diverse silicon beings.
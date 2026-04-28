# Permission Management

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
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
This document explains the permission management system that governs access to resources for silicon beings in Silicon Life Collective. It focuses on the PermissionManager class architecture, the three-tier decision hierarchy (UserFrequencyCache, IPermissionCallback, GlobalACL), permission types, callback and ask handlers, and the permission checking algorithm. It also covers caching, evaluation methods, practical configuration examples, custom callback implementation, permission request handling, and troubleshooting.

## Project Structure
The permission system spans core security abstractions, default implementations, web controllers for UI management, and a tool for administrative actions. The following diagram shows the primary components and their relationships.

```mermaid
graph TB
PM["PermissionManager<br/>Core orchestrator"]
UFC["UserFrequencyCache<br/>High-frequency cache"]
CB["IPermissionCallback<br/>Domain rules"]
GACL["GlobalACL<br/>Shared rules"]
ASK["IPermissionAskHandler<br/>User prompt"]
DEF_CB["DefaultPermissionCallback<br/>Default rules"]
IM_ASK["IMPermissionAskHandler<br/>IM-based prompt"]
PM --> UFC
PM --> CB
PM --> GACL
PM --> ASK
CB --> DEF_CB
ASK --> IM_ASK
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [PermissionManager.cs:16-26](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L26)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

## Core Components
- PermissionManager: Central orchestrator that evaluates permissions across three tiers and logs audit events.
- UserFrequencyCache: High-frequency memory cache for user-decided permission outcomes with prefix matching and expiration.
- IPermissionCallback: Pluggable interface for domain-specific rules (e.g., network, command, file access).
- GlobalACL: Shared, persisted rule table with prefix matching and persistence support.
- IPermissionAskHandler: Interface for prompting users when a decision is deferred.
- DefaultPermissionCallback: Built-in callback implementing safe defaults for network, command, and file access.
- IMPermissionAskHandler: IM-based implementation of IPermissionAskHandler that generates random allow/deny codes and defers to an IM provider.
- PermissionType and PermissionResult enums define the supported permission categories and outcomes.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

## Architecture Overview
The permission system enforces a strict three-tier decision hierarchy:
1. UserFrequencyCache: Fast, memory-only cache for frequent user decisions.
2. IPermissionCallback: Domain-specific rules (e.g., DefaultPermissionCallback).
3. Fallback:
   - Curator: IPermissionAskHandler prompts the user via IM.
   - Non-curator: GlobalACL is consulted; otherwise default deny.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant GACL as "GlobalACL"
participant ASK as "IPermissionAskHandler"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Cache hit
UFC-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else Cache miss
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else Callback returns AskUser
alt Caller is Curator
PM->>ASK : AskUser(callerId, type, resource)
ASK-->>PM : Decision (+ optional cache pref)
PM->>UFC : Record(type, resource, result, cache pref)
PM-->>Caller : Allowed/Denied
else Not Curator
PM->>GACL : Query(type, resource)
alt Match
GACL-->>PM : Allowed/Denied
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
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

## Detailed Component Analysis

### PermissionManager
- Responsibilities:
  - Owns and exposes FrequencyCache and GlobalAcl for external access.
  - Manages a current IPermissionCallback (custom or default) and supports swapping/resetting.
  - Implements the three-tier evaluation and auditing.
- Key methods:
  - CheckPermission: Full evaluation with user prompts and caching.
  - EvaluatePermission: Read-only pre-evaluation (no user prompts).
  - SetCustomCallback/ResetCallback: Dynamic callback management.
- Audit logging: Emits audit events via ServiceLocator’s AuditLogger.

```mermaid
classDiagram
class PermissionManager {
-owner : SiliconBeingBase
-frequencyCache : UserFrequencyCache
-globalAcl : GlobalACL
-callback : IPermissionCallback
-askHandler : IPermissionAskHandler
-defaultCallback : IPermissionCallback
+OwnerId : Guid
+IsCurator : bool
+FrequencyCache : UserFrequencyCache
+GlobalAcl : GlobalACL
+CustomCallback : IPermissionCallback
+AskHandler : IPermissionAskHandler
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
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "uses"
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> IPermissionAskHandler : "uses"
```

**Diagram sources**
- [PermissionManager.cs:27-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L112)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:78-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L112)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [PermissionManager.cs:231-235](file://src/SiliconLife.Core/Security/PermissionManager.cs#L231-L235)

### UserFrequencyCache
- Purpose: High-frequency, memory-only cache for user-decided permissions with prefix matching and expiration.
- Behavior:
  - Query: Prefix match against stored entries; ignores expired entries.
  - Record: Updates existing entry for the same (type, prefix) or adds a new one; cleans expired entries after insert.
  - Management: Remove, Clear, GetAll, and internal CleanExpired.
- Expiration: Configurable default; custom per-entry expiration supported.

```mermaid
flowchart TD
Start(["Query(type, resource)"]) --> Lock["Lock cache"]
Lock --> Iterate["Iterate entries"]
Iterate --> Expired{"Entry expired?"}
Expired --> |Yes| Next["Skip entry"]
Expired --> |No| Match{"Same type AND resource starts with prefix?"}
Match --> |Yes| ReturnHit["Return cached result"]
Match --> |No| Next
Next --> Iterate
Iterate --> Done["Unlock and return null if none"]
```

**Diagram sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [UserFrequencyCache.cs:175-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L175-L182)

### IPermissionCallback and DefaultPermissionCallback
- IPermissionCallback: Defines Evaluate(callerId, type, resource) returning Allowed, Denied, or AskUser.
- DefaultPermissionCallback:
  - NetworkAccess: Host whitelist/blacklist, private/public IP ranges, and special cases.
  - CommandLine: Cross-platform allowlists/denylists for read-only/system queries vs destructive commands.
  - FileAccess: Dangerous extensions, system directories, and per-being Temp allowance.
  - Defaults: Function and DataAccess allowed; others AskUser.

```mermaid
classDiagram
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class DefaultPermissionCallback {
-appDataDirectory : string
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
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

### GlobalACL
- Purpose: Shared, persisted rule table evaluated in order; first prefix match wins.
- Persistence: Optional via IStorage; rules saved/loaded under a fixed key.
- Operations: AddRule, RemoveRule, GetAllRules, Query.

```mermaid
flowchart TD
QStart(["Query(type, resource)"]) --> Lock["Lock rules"]
Lock --> Iterate["Iterate rules in order"]
Iterate --> Match{"Type matches AND resource starts with prefix?"}
Match --> |Yes| ReturnMatch["Return rule result"]
Match --> |No| Next["Next rule"]
Next --> Iterate
Iterate --> Done["Unlock and return null if none"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [GlobalACL.cs:152-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L152-L158)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)

### IPermissionAskHandler and IMPermissionAskHandler
- IPermissionAskHandler: Prompts the user when a decision is AskUser; returns AskPermissionResult with Allowed and optional cache preferences.
- IMPermissionAskHandler: Generates two random 6-digit codes and delegates to IIMProvider.AskPermissionAsync.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant ASK as "IPermissionAskHandler"
participant IM as "IIMProvider"
PM->>ASK : AskUser(callerId, type, resource)
ASK->>ASK : Generate allow/deny codes
ASK->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>ASK : AskPermissionResult
ASK-->>PM : AskPermissionResult
PM->>PM : Record in UserFrequencyCache (optional)
PM-->>PM : AuditLog
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)

**Section sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

### Permission Types and Results
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- PermissionResult: Allowed, Denied, AskUser.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Permission Checking Algorithm
- Tier 1: UserFrequencyCache.Query(type, resource)
- Tier 2: IPermissionCallback.Evaluate(...)
- Tier 3: If AskUser or no callback:
  - Curator: IPermissionAskHandler.AskUser(...) -> record cache if requested -> return decision
  - Non-curator: GlobalACL.Query(type, resource) -> default deny if no match

```mermaid
flowchart TD
A["CheckPermission(callerId, type, resource)"] --> B["Tier 1: FrequencyCache.Query"]
B --> |Hit| BH["Return cached result"]
B --> |Miss| C["Tier 2: Callback.Evaluate"]
C --> |Allowed/Denied| CD["Return decision"]
C --> |AskUser| D["Tier 3: Curator?"]
D --> |Yes| E["AskUser via IPermissionAskHandler"]
E --> F["Record in FrequencyCache (optional)"]
F --> G["Return decision"]
D --> |No| H["GlobalACL.Query"]
H --> |Match| HM["Return ACL result"]
H --> |No match| I["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)

### Permission Evaluation Methods
- CheckPermission: Executes full evaluation and may prompt the user.
- EvaluatePermission: Read-only pre-evaluation that avoids user prompts and returns Allowed, Denied, or AskUser.

**Section sources**
- [PermissionManager.cs:180-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L180-L225)

### Practical Examples

#### Example 1: Permission Configuration via Web UI
- Endpoint: PermissionController manages editing and saving a silicon being’s custom permission callback code.
- Workflow:
  - Load current callback source code for the being.
  - If empty, generate a default template.
  - Save endpoint compiles code (validation), persists it, and applies it to the running being.

```mermaid
sequenceDiagram
participant Admin as "Admin Browser"
participant PC as "PermissionController"
participant Loader as "DynamicBeingLoader"
participant PM as "PermissionManager"
Admin->>PC : GET /permissions?beingId=...
PC->>Loader : GetPermissionCallbackSourceCode(beingId)
Loader-->>PC : Source code or empty
PC-->>Admin : Render editor with code
Admin->>PC : POST /api/permissions/save { code }
PC->>Loader : CompilePermissionCallback(code)
alt Compilation success
PC->>Loader : SavePermissionCallback(beingId, dir, code)
PC->>PM : ReplacePermissionCallback(beingId, type)
PC-->>Admin : Success
else Compilation failure
PC-->>Admin : Error with details
end
```

**Diagram sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

**Section sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

#### Example 2: Custom Callback Implementation
- Implement IPermissionCallback.Evaluate to return Allowed, Denied, or AskUser based on callerId, type, and resource.
- Use PermissionManager.SetCustomCallback to inject during runtime (e.g., via stealth channel or admin tool).
- Use PermissionManager.ResetCallback to revert to default.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:99-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L99-L112)

#### Example 3: Permission Request Handling
- PermissionRequestController renders a user prompt page with allow/deny buttons and cache options.
- It checks for pending requests and records user responses via a TaskCompletionSource.

```mermaid
sequenceDiagram
participant AI as "AI/Being"
participant PM as "PermissionManager"
participant PR as "PermissionRequestController"
participant User as "User"
AI->>PM : CheckPermission(...)
alt Decision AskUser
PM->>PR : Prompt via IM ask handler
PR-->>User : Show allow/deny page
User->>PR : Submit response (allowed, addToCache, duration)
PR-->>PM : AskPermissionResult
PM->>PM : Record in FrequencyCache (optional)
PM-->>AI : Final decision
else Decision Allowed/Denied
PM-->>AI : Immediate decision
end
```

**Diagram sources**
- [PermissionRequestController.cs:54-119](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L119)
- [PermissionRequestController.cs:134-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L134-L167)

**Section sources**
- [PermissionRequestController.cs:54-119](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L119)
- [PermissionRequestController.cs:134-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L134-L167)

#### Example 4: Managing Global ACL Rules
- PermissionTool supports:
  - query_permission: Evaluate a permission for a being and show status and cache info.
  - manage_acl: list_rules, add_rule, remove_rule.

**Section sources**
- [PermissionTool.cs:98-113](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L98-L113)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-373](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L213-L373)

### Relationship Between Silicon Beings, Curators, and Permission Enforcement
- Each silicon being has its own PermissionManager instance.
- Curator status affects fallback behavior:
  - Curator: IPermissionAskHandler prompts the user via IM.
  - Non-curator: GlobalACL determines outcome; otherwise deny by default.
- DefaultPermissionCallback provides safe defaults for network, command, and file access.

**Section sources**
- [PermissionManager.cs:45-45](file://src/SiliconLife.Core/Security/PermissionManager.cs#L45-L45)
- [PermissionManager.cs:149-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L149-L177)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)

### Permission Inheritance and Default Behaviors
- PermissionManager instances are owned by silicon beings; there is no inheritance between beings.
- Default behaviors:
  - Function and DataAccess are allowed by default.
  - Other types default to AskUser unless overridden by callback or ACL.
  - GlobalACL defaults to deny when no rule matches.

**Section sources**
- [DefaultPermissionCallback.cs:65-70](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L65-L70)
- [PermissionManager.cs:175-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L175-L177)

## Dependency Analysis
The following diagram shows key dependencies among components.

```mermaid
graph TB
PM["PermissionManager"]
UFC["UserFrequencyCache"]
CB["IPermissionCallback"]
DEF["DefaultPermissionCallback"]
GACL["GlobalACL"]
ASK["IPermissionAskHandler"]
IM["IMPermissionAskHandler"]
PM --> UFC
PM --> CB
PM --> GACL
PM --> ASK
CB --> DEF
ASK --> IM
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

## Performance Considerations
- UserFrequencyCache:
  - Memory-only cache with O(n) lookup; keep prefix sets minimal and avoid overly broad prefixes.
  - Automatic cleanup of expired entries reduces memory footprint.
- DefaultPermissionCallback:
  - Uses hash sets for O(1) average-case lookups; ensure rule sets remain reasonable in size.
- GlobalACL:
  - First-match-wins; order rules from most specific to least specific to minimize iterations.
  - Persistence overhead occurs on add/remove; batch operations when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unexpected AskUser decisions:
  - Verify IPermissionCallback.Evaluate logic for the given type/resource.
  - Check UserFrequencyCache entries for conflicting cached results.
  - Confirm caller is curator; non-curators fall back to GlobalACL.
- Curator prompts not appearing:
  - Ensure IPermissionAskHandler is configured and accessible.
  - Verify IMPermissionAskHandler is wired to an IIMProvider.
- GlobalACL rules not taking effect:
  - Confirm rule order and prefix specificity.
  - Check persistence layer availability and storage errors.
- PermissionTool failures:
  - Validate being_id and parameters.
  - Inspect ACL actions and ensure correct permission_type/resource_prefix/acl_result values.

**Section sources**
- [PermissionManager.cs:149-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L149-L177)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-373](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L213-L373)

## Conclusion
The permission management system provides a robust, layered approach to access control for silicon beings. By combining high-frequency user decisions, pluggable domain rules, and shared global policies, it balances security, flexibility, and usability. Administrators can configure custom callbacks and ACL rules, while curators receive guided prompts for sensitive operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Types Reference
- NetworkAccess: Network requests and API calls.
- CommandLine: Shell commands and process execution.
- FileAccess: File system read/write/delete.
- Function: Invocation of custom functions.
- DataAccess: Database and storage queries.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)

### PermissionResult Reference
- Allowed: Explicitly permitted.
- Denied: Explicitly blocked.
- AskUser: Requires user confirmation.

**Section sources**
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
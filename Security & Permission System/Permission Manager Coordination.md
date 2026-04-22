# Permission Manager Coordination

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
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

## Introduction
This document explains how the PermissionManager coordinates permission requests and validations across the silicon being ecosystem. It details the manager’s role in orchestrating permission checks, coordinating with GlobalACL, handling permission callbacks, and integrating with ServiceLocator for dependency resolution. It also covers the overall permission workflow, including examples of permission request processing, result aggregation, error handling strategies, and consistency maintenance across security components.

## Project Structure
The permission system spans core security abstractions and default implementations:
- Core security abstractions define the interfaces and enums used by PermissionManager.
- Default implementations provide practical rules and user interaction handlers.
- ServiceLocator centralizes dependency resolution and per-being PermissionManager registration.

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
GACL["GlobalACL"]
IFB["IPermissionCallback"]
IFAH["IPermissionAskHandler"]
PR["PermissionResult"]
PT["PermissionType"]
UFC["UserFrequencyCache"]
end
subgraph "Default Implementations"
DPC["DefaultPermissionCallback"]
IMPAH["IMPermissionAskHandler"]
end
subgraph "Infrastructure"
SL["ServiceLocator"]
SBB["SiliconBeingBase"]
PTTool["PermissionTool"]
end
PM --> GACL
PM --> IFB
PM --> IFAH
PM --> UFC
PM --> SL
DPC --> PT
IMPAH --> IFAH
SL --> PM
SBB --> PM
PTTool --> SL
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [SiliconBeingBase.cs:94-97](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L94-L97)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionTool.cs:25-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L119)

**Section sources**
- [PermissionManager.cs:16-26](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L26)
- [ServiceLocator.cs:16-29](file://src/SiliconLife.Core/ServiceLocator.cs#L16-L29)

## Core Components
- PermissionManager: Orchestrates permission checks across three priority tiers: UserFrequencyCache, IPermissionCallback, and GlobalACL/IM ask handler. It logs audit events via ServiceLocator.
- GlobalACL: Shared, prefix-matching rule engine for network, command, and file access, persisted to storage.
- IPermissionCallback: Domain-specific callback interface for evaluating permission requests.
- IPermissionAskHandler: Interface for prompting users for decisions when callback returns AskUser.
- UserFrequencyCache: High-frequency memory-only cache for user-decided prefixes with expiration.
- ServiceLocator: Central registry for services and per-being PermissionManager instances.
- Default implementations: DefaultPermissionCallback and IMPermissionAskHandler provide practical rules and user interaction.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

## Architecture Overview
The PermissionManager follows a layered decision pipeline:
1. Frequency cache: fast-path for frequent user decisions.
2. Callback: domain-specific rules (e.g., network/file/command policies).
3. Curator vs non-curator:
   - Curator: IM ask handler for interactive user decisions.
   - Non-curator: GlobalACL evaluation with default deny if no rule matches.

```mermaid
sequenceDiagram
participant Caller as "Caller Being"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant IFAH as "IPermissionAskHandler"
participant GACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Cache hit
UFC-->>PM : Result
PM-->>Caller : Allowed/Denied
else Cache miss
PM->>CB : Evaluate(callerId, type, resource)
alt Callback Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else AskUser
alt Caller is Curator
PM->>IFAH : AskUser(callerId, type, resource)
IFAH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, cachePref)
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
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### PermissionManager
Responsibilities:
- Owns per-being PermissionManager instances and exposes owner identity and capabilities.
- Implements the decision pipeline with three-tier prioritization.
- Integrates with ServiceLocator for audit logging and manages custom callback lifecycle.

Key behaviors:
- Frequency cache lookup with prefix matching and expiration.
- Callback evaluation returning Allowed, Denied, or AskUser.
- Curator branch: uses IPermissionAskHandler to prompt user and optionally cache the decision.
- Non-curator branch: evaluates against GlobalACL with default deny.

```mermaid
classDiagram
class PermissionManager {
-SiliconBeingBase _owner
-UserFrequencyCache _frequencyCache
-GlobalACL _globalAcl
-IPermissionCallback _callback
-IPermissionAskHandler _askHandler
-IPermissionCallback _defaultCallback
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+IPermissionCallback CustomCallback
+IPermissionAskHandler AskHandler
+SetCustomCallback(callback)
+ResetCallback()
+CheckPermission(callerId, type, resource) bool
#AuditLog(callerId, type, resource, result, reason)
}
class UserFrequencyCache {
+int Count
+Record(type, resource, result, addToCache, customExpiration)
+Query(type, resource) PermissionResult?
+Remove(type, prefix) bool
+Clear()
+GetAll() List
}
class GlobalACL {
+int RuleCount
+Query(type, resource) PermissionResult?
+AddRule(rule)
+RemoveRule(type, prefix) int
+GetAllRules() List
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
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionCallback : "evaluates"
PermissionManager --> IPermissionAskHandler : "prompts"
```

**Diagram sources**
- [PermissionManager.cs:27-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L188)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:27-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L188)

### GlobalACL
Responsibilities:
- Maintains a list of ordered ACL rules with prefix matching.
- Supports persistence to storage and dynamic rule management.
- Provides first-match-wins evaluation for permission queries.

Operational details:
- Thread-safe rule list with lock protection.
- Persistence via IStorage keyed by a constant key.
- Query iterates rules in order and returns the first matching result.

```mermaid
flowchart TD
Start(["Query(type, resource)"]) --> Iterate["Iterate rules in order"]
Iterate --> Match{"Matches type and resource prefix?"}
Match --> |Yes| ReturnResult["Return rule result"]
Match --> |No| Next["Next rule"]
Next --> Iterate
Iterate --> NoMatch["No match found"]
NoMatch --> ReturnNull["Return null"]
```

**Diagram sources**
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

### UserFrequencyCache
Responsibilities:
- Stores high-frequency user decisions in memory with expiration.
- Supports prefix-based matching and explicit opt-in caching.

Operational details:
- Records decisions with optional custom expiration.
- Query matches resource prefix and ignores expired entries.
- Automatic cleanup of expired entries.

```mermaid
flowchart TD
Start(["Record(type, resource, result, addToCache, customExpiration)"]) --> CheckOptIn{"addToCache?"}
CheckOptIn --> |No| End(["Exit"])
CheckOptIn --> |Yes| CalcExp["Compute expiration"]
CalcExp --> FindEntry["Find existing entry for (type, prefix)"]
FindEntry --> Found{"Entry exists?"}
Found --> |Yes| Update["Update entry with new expiration"]
Found --> |No| Insert["Insert new entry"]
Update --> Cleanup["Clean expired entries"]
Insert --> Cleanup
Cleanup --> End
```

**Diagram sources**
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

**Section sources**
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

### ServiceLocator Integration
Responsibilities:
- Provides centralized access to core services and per-being PermissionManager instances.
- Enables audit logging integration via AuditLogger.
- Manages registration/unregistration of PermissionManager instances.

Integration points:
- PermissionManager logs audit events via ServiceLocator.Instance.AuditLogger.
- PermissionTool retrieves a being’s PermissionManager via ServiceLocator.Instance.GetPermissionManager.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant SL as "ServiceLocator"
participant AL as "AuditLogger"
PM->>SL : Get AuditLogger
SL-->>PM : AuditLogger
PM->>AL : Log(callerId, type, resource, result, reason)
```

**Diagram sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [ServiceLocator.cs:39-40](file://src/SiliconLife.Core/ServiceLocator.cs#L39-L40)

**Section sources**
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

### Default Implementations
- DefaultPermissionCallback: Provides practical rules for network, command line, and file access, returning Allowed, Denied, or AskUser based on heuristics and platform specifics.
- IMPermissionAskHandler: Generates random allow/deny codes and delegates user interaction to IIMProvider.

```mermaid
classDiagram
class DefaultPermissionCallback {
-string _appDataDirectory
+Evaluate(callerId, type, resource) PermissionResult
}
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, type, resource) AskPermissionResult
}
DefaultPermissionCallback ..> PermissionResult : "returns"
DefaultPermissionCallback ..> PermissionType : "uses"
IMPermissionAskHandler ..> IPermissionAskHandler : "implements"
```

**Diagram sources**
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

### PermissionTool (Administrative Workflow)
Responsibilities:
- Administrative tool for querying and managing permissions and ACL rules.
- Retrieves a target being’s PermissionManager via ServiceLocator and performs actions.

Operational highlights:
- Query permission status for a tool on a specific being.
- Manage ACL rules (list, add, remove) via ServiceLocator.GlobalAcl.

```mermaid
sequenceDiagram
participant Admin as "Curator/Admin"
participant PT as "PermissionTool"
participant SL as "ServiceLocator"
participant PM as "PermissionManager"
participant GACL as "GlobalACL"
Admin->>PT : Execute(action=query_permission, params)
PT->>SL : GetPermissionManager(beingId)
SL-->>PT : PermissionManager
PT-->>Admin : Permission status
Admin->>PT : Execute(action=manage_acl, params)
PT->>SL : Get GlobalAcl
SL-->>PT : GlobalACL
PT->>GACL : AddRule/RemoveRule/List
GACL-->>PT : Result
PT-->>Admin : Operation result
```

**Diagram sources**
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)
- [PermissionTool.cs:314-348](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L314-L348)
- [PermissionTool.cs:350-412](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L350-L412)
- [PermissionTool.cs:414-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L414-L456)

**Section sources**
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on GlobalACL, IPermissionCallback, IPermissionAskHandler, UserFrequencyCache, and ServiceLocator.
  - DefaultPermissionCallback depends on PermissionType and PermissionResult.
  - IMPermissionAskHandler depends on IIMProvider.
- Cohesion:
  - PermissionManager encapsulates the decision pipeline, promoting high cohesion around permission orchestration.
- External dependencies:
  - Persistence via IStorage for GlobalACL.
  - Audit logging via AuditLogger resolved from ServiceLocator.

```mermaid
graph TB
PM["PermissionManager"] --> GACL["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> IFAH["IPermissionAskHandler"]
PM --> UFC["UserFrequencyCache"]
PM --> SL["ServiceLocator"]
DPC["DefaultPermissionCallback"] --> PT["PermissionType"]
DPC --> PR["PermissionResult"]
IMPAH["IMPermissionAskHandler"] --> IFAH
PTTool["PermissionTool"] --> SL
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)

## Performance Considerations
- Frequency cache:
  - Reduces repeated user prompts and callback evaluations for frequent resources.
  - Prefix-based matching avoids full scans; expiration ensures memory hygiene.
- Callback evaluation:
  - DefaultPermissionCallback uses hash sets and early returns for efficient matching.
- GlobalACL:
  - Ordered rules with first-match-win minimize comparisons; thread-safe access uses locks.
- Audit logging:
  - Optional and delegated to AuditLogger via ServiceLocator to avoid tight coupling.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common scenarios and strategies:
- Permission always denied:
  - Verify GlobalACL rules for matching prefixes and results.
  - Confirm the being is not a curator; non-curators fall back to GlobalACL.
- Frequent prompts despite user decisions:
  - Ensure user opted to cache decisions and that cache expiration is appropriate.
  - Check UserFrequencyCache prefix matching and expiration.
- Unexpected AskUser results:
  - Review IPermissionCallback logic for the specific PermissionType and resource.
  - Validate platform-specific rules for command line and file access.
- Audit logging missing:
  - Confirm ServiceLocator.Instance.AuditLogger is registered.
  - Ensure PermissionManager.AuditLog is invoked during decision-making.

**Section sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L71)

## Conclusion
The PermissionManager serves as the central coordinator for permission checks across the silicon being ecosystem. By combining a high-frequency cache, domain-specific callbacks, and a shared GlobalACL with optional user prompts, it ensures consistent, secure, and auditable access control. ServiceLocator enables loose coupling and centralized dependency management, while administrative tools support ongoing policy management and auditing.
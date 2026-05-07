# Permission Management

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IMPermissionAskHandler.cs (Default)](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [IMPermissionAskHandler.cs (Fast)](file://src/SiliconLife.Fast/Security/IMPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs)
- [PermissionRequestViewModel.cs](file://src/SiliconLife.App/Web/Models/PermissionRequestViewModel.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [EnUS.cs](file://src/SiliconLife.Common/Localization/EnUS.cs)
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
This document explains the permission management system used by silicon beings in the application. It covers the PermissionManager architecture, permission types, decision outcomes, callback and ask-handler integrations, and the end-to-end workflow for permission checks and approvals. It also documents how to implement custom permission handlers, manage permission inheritance and delegation, and enforce security boundaries.

## Project Structure
The permission system spans several assemblies:
- Core security abstractions and runtime: PermissionManager, IPermissionCallback, IPermissionAskHandler, PermissionType, PermissionResult, UserFrequencyCache, GlobalACL
- Default implementations: DefaultPermissionCallback, IMPermissionAskHandler (two variants)
- Web UI and tooling: PermissionController, PermissionRequestController, PermissionRequestViewModel, PermissionTool
- Localization: EnUS.cs provides permission type labels and UI strings

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
IPC["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
PT["PermissionType"]
PR["PermissionResult"]
UFC["UserFrequencyCache"]
GA["GlobalACL"]
end
subgraph "Implementations"
DPC["DefaultPermissionCallback"]
IMPAH_D["IMPermissionAskHandler (Default)"]
IMPAH_F["IMPermissionAskHandler (Fast)"]
end
subgraph "Web/UI"
PC["PermissionController"]
PRQ["PermissionRequestController"]
PRVM["PermissionRequestViewModel"]
end
subgraph "Tooling"
PTl["PermissionTool"]
end
PM --> IPC
PM --> IPAH
PM --> UFC
PM --> GA
DPC --> PM
IMPAH_D --> IPAH
IMPAH_F --> IPAH
PC --> PM
PRQ --> PM
PTl --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs (Default):24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IMPermissionAskHandler.cs (Fast):24-47](file://src/SiliconLife.Fast/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:79-100](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L79-L100)
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)

**Section sources**
- [PermissionManager.cs:16-26](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L26)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)

## Core Components
- PermissionManager: Central orchestrator for permission decisions. Implements a three-tier evaluation pipeline with frequency cache, domain callback, and user ask handler or global ACL fallback.
- IPermissionCallback: Domain-specific policy evaluator returning Allowed, Denied, or AskUser.
- IPermissionAskHandler: Asks the user for approval when the callback defers to user.
- PermissionType: Enumerates supported permission categories (NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
- PermissionResult: Enumerates decision outcomes (Allowed, Denied, AskUser).
- UserFrequencyCache: High-frequency memory cache for user-decided prefixes with expiration.
- GlobalACL: Shared, persisted ACL rule table with prefix matching and persistence support.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

## Architecture Overview
The PermissionManager evaluates permissions in priority order:
1. Frequency cache: quickly return cached decisions for frequent resources.
2. Domain callback: apply domain-specific rules.
3. Curator vs non-curator:
   - Curator: ask user via IPermissionAskHandler.
   - Non-curator: consult GlobalACL for a matching rule.
4. Default deny if nothing matches.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Found in cache
UFC-->>PM : Allowed/Denied
PM-->>Caller : True/False
else Not cached
PM->>CB : Evaluate(callerId, type, resource)
alt CB returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : True/False
else CB returns AskUser
alt Caller is Curator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult{Allowed, AddToCache, CacheDuration}
PM->>UFC : Record(type, resource, Allowed/Denied, AddToCache, CacheDuration)
PM-->>Caller : True/False
else Not Curator
PM->>ACL : Query(type, resource)
alt ACL matches
ACL-->>PM : Allowed/Denied
PM-->>Caller : True/False
else No match
PM-->>Caller : False (default deny)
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
  - Owns owner identity and curator status.
  - Manages frequency cache, global ACL, optional callback, and ask handler.
  - Provides CheckPermission (boolean) and EvaluatePermission (three-state).
  - Emits audit logs via AuditLogger.
- Key behaviors:
  - CheckPermission follows the priority chain described above.
  - EvaluatePermission returns AskUser when a curator would need to confirm.
  - Supports replacing and resetting the callback for stealth scenarios.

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
+Record(type, resource, result, addToCache, duration)
+Remove(type, prefix) bool
+Clear()
+GetAll() List
}
class GlobalACL {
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
PermissionManager --> GlobalACL : "uses"
PermissionManager --> IPermissionCallback : "optional"
PermissionManager --> IPermissionAskHandler : "optional"
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [PermissionManager.cs:78-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L178)

### IPermissionCallback
- Purpose: Encapsulate domain-specific policies.
- Contract: Evaluate returns Allowed, Denied, or AskUser.
- Example implementation: DefaultPermissionCallback provides network, command, and file access rules.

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

### IPermissionAskHandler
- Purpose: Prompt the user for permission when the callback defers to user.
- Implementation: IMPermissionAskHandler generates allow/deny codes and delegates to IIMProvider.

```mermaid
classDiagram
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, type, resource) AskPermissionResult
}
class IMPermissionAskHandler_Default {
-imProvider : IIMProvider
+AskUser(callerId, type, resource) AskPermissionResult
}
class IMPermissionAskHandler_Fast {
-imProvider : IIMProvider
+AskUser(callerId, type, resource) AskPermissionResult
}
IPermissionAskHandler <|.. IMPermissionAskHandler_Default
IPermissionAskHandler <|.. IMPermissionAskHandler_Fast
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs (Default):24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [IMPermissionAskHandler.cs (Fast):24-47](file://src/SiliconLife.Fast/Security/IMPermissionAskHandler.cs#L24-L47)

**Section sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs (Default):41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IMPermissionAskHandler.cs (Fast):41-47](file://src/SiliconLife.Fast/Security/IMPermissionAskHandler.cs#L41-L47)

### Permission Types and Results
- PermissionType enumerates supported categories.
- PermissionResult defines Allowed, Denied, AskUser outcomes.

```mermaid
flowchart TD
Start(["Evaluate(resource)"]) --> Net{"Type == NetworkAccess?"}
Net --> |Yes| NetEval["EvaluateNetwork(resource)"]
Net --> |No| Cmd{"Type == CommandLine?"}
Cmd --> |Yes| CmdEval["EvaluateCommandLine(callerId, resource)"]
Cmd --> |No| FSEval["EvaluateFileAccess(callerId, resource)"]
NetEval --> Ret["Return Allowed/Denied/AskUser"]
CmdEval --> Ret
FSEval --> Ret
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)

### UserFrequencyCache
- Stores prefix-based decisions with expiration.
- Supports record, query, remove, clear, and enumeration.
- Integrates with PermissionManager to cache user decisions.

```mermaid
flowchart TD
QStart(["Query(type, resource)"]) --> Lock["Lock list"]
Lock --> Iterate["Iterate entries"]
Iterate --> Expired{"Entry expired?"}
Expired --> |Yes| Next["Skip"]
Expired --> |No| Match{"Same type AND resource starts with prefix?"}
Match --> |Yes| Hit["Return result"]
Match --> |No| Next
Next --> Iterate
Iterate --> Done["Unlock and return null"]
```

**Diagram sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### GlobalACL
- Persistent rule table with prefix matching.
- Supports adding/removing rules and enumerating all rules.
- Used by PermissionManager for non-curator fallback.

```mermaid
classDiagram
class GlobalACL {
-rules : AclRule[]
+Query(type, resource) PermissionResult?
+AddRule(rule)
+RemoveRule(type, prefix) int
+GetAllRules() List
}
class AclRule {
+PermissionType : PermissionType
+ResourcePrefix : string
+Result : PermissionResult
+Description : string?
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### Web UI and Tooling Integration
- PermissionController: Manages permission callback code editing and ACL listing/saving for a given silicon being.
- PermissionRequestController: Renders permission request UI with allow/deny buttons and cache preferences.
- PermissionTool: Provides CLI-style permission evaluation for AIs and developers.
- Localization: EnUS.cs supplies permission type names and UI labels.

```mermaid
sequenceDiagram
participant Dev as "Developer/AI"
participant PTl as "PermissionTool"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
Dev->>PTl : Call with beingId, type, resource
PTl->>PM : EvaluatePermission(beingId, type, resource)
PM->>UFC : Query(type, resource)
alt Cached
UFC-->>PM : Allowed/Denied
else Not cached
PM-->>PTl : Allowed/Denied or AskUser
end
PTl-->>Dev : Guidance message (ALLOWED/DENIED/ASK_USER)
```

**Diagram sources**
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)
- [PermissionRequestController.cs:79-100](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L79-L100)
- [PermissionRequestViewModel.cs:16-32](file://src/SiliconLife.App/Web/Models/PermissionRequestViewModel.cs#L16-L32)
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)
- [EnUS.cs:181-216](file://src/SiliconLife.Common/Localization/EnUS.cs#L181-L216)

## Dependency Analysis
- Coupling:
  - PermissionManager depends on IPermissionCallback, IPermissionAskHandler, UserFrequencyCache, and GlobalACL.
  - DefaultPermissionCallback depends on OS detection and file system resolution.
  - IMPermissionAskHandler depends on IIMProvider.
- Cohesion:
  - Each component encapsulates a single responsibility (evaluation, caching, ACL, ask handling).
- External dependencies:
  - IStorage for GlobalACL persistence.
  - IIMProvider for user interaction in ask handler.

```mermaid
graph LR
PM["PermissionManager"] --> IPC["IPermissionCallback"]
PM --> IPAH["IPermissionAskHandler"]
PM --> UFC["UserFrequencyCache"]
PM --> GA["GlobalACL"]
DPC["DefaultPermissionCallback"] --> PM
IMPAH["IMPermissionAskHandler"] --> IPAH
PC["PermissionController"] --> PM
PRQ["PermissionRequestController"] --> PM
PTl["PermissionTool"] --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs (Default):24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [PermissionController.cs:18-43](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:79-100](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L79-L100)
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations for frequent resources.
- Prefix-based matching in UserFrequencyCache and GlobalACL avoids linear scans over large datasets.
- EvaluatePermission provides a non-blocking way to pre-check decisions without prompting the user.
- Consider tuning cache expiration and rule ordering to minimize lookups.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denied unexpectedly:
  - Check UserFrequencyCache for stale entries and clear if needed.
  - Verify GlobalACL rules for conflicting prefixes.
  - Inspect IPermissionCallback logic for the specific resource.
- Curator cannot approve:
  - Ensure IPermissionAskHandler is configured and functional.
  - Confirm IM layer integration and IIMProvider availability.
- ACL changes not taking effect:
  - Verify persistence via IStorage and successful load/save routines.
- Permission evaluation returns AskUser:
  - Use EvaluatePermission to determine if user confirmation is needed.
  - Review callback logic and resource prefixing.

**Section sources**
- [UserFrequencyCache.cs:164-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L164-L182)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)

## Conclusion
The permission system balances automation and user control through a layered design. PermissionManager coordinates caching, domain policies, and user prompts, while GlobalACL provides shared, persistent controls. Developers can customize behavior via IPermissionCallback and integrate user approval via IPermissionAskHandler, ensuring strong security boundaries and flexible delegation patterns.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Request Workflow
- UI renders permission request with type, resource, allow/deny buttons, and cache preference.
- IMPermissionAskHandler generates codes and delegates to IIMProvider.
- Decision is recorded in UserFrequencyCache when requested.

```mermaid
sequenceDiagram
participant UI as "PermissionRequest UI"
participant AH as "IMPermissionAskHandler"
participant IM as "IIMProvider"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
UI->>AH : AskUser(callerId, type, resource)
AH->>IM : AskPermissionAsync(type, resource, allowCode, denyCode)
IM-->>AH : Decision{Allowed, AddToCache, CacheDuration}
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, Allowed/Denied, AddToCache, CacheDuration)
PM-->>UI : Final decision
```

**Diagram sources**
- [PermissionRequestController.cs:79-100](file://src/SiliconLife.App/Web/Controllers/PermissionRequestController.cs#L79-L100)
- [IMPermissionAskHandler.cs (Default):41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionManager.cs:152-161](file://src/SiliconLife.Core/Security/PermissionManager.cs#L152-L161)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)

### Permission Checking and Evaluation Examples
- Use PermissionTool to evaluate a permission request and receive guidance for AI.
- Use PermissionController to manage ACL rules and callback code for a silicon being.

**Section sources**
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)
- [PermissionController.cs:105-140](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L105-L140)
- [PermissionController.cs:142-280](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L142-L280)

### Custom Permission Handler Implementation
- Implement IPermissionCallback to define domain-specific rules.
- Replace or reset the callback via PermissionManager.SetCustomCallback and ResetCallback.
- Use PermissionController to compile and apply custom callback code.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:99-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L99-L112)
- [PermissionController.cs:233-268](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs#L233-L268)

### Permission Inheritance and Delegation Patterns
- Curator vs non-curator:
  - Curator: user approval via IPermissionAskHandler.
  - Non-curator: GlobalACL determines outcome.
- Delegation:
  - PermissionManager delegates to IPermissionCallback for domain logic.
  - Ask handler integrates with IM layer for user prompts.

**Section sources**
- [PermissionManager.cs:149-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L149-L177)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

### Security Boundary Enforcement
- Dangerous file extensions and system directories are blocked by DefaultPermissionCallback.
- Application data directory access is restricted except per-being Temp folder.
- Network rules include whitelists, blacklists, and private IP ranges.
- Command-line rules differentiate OS-specific safe/unsafe commands.

**Section sources**
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)
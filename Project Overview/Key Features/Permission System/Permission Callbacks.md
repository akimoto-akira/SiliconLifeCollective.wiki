# Permission Callbacks

<cite>
**Referenced Files in This Document**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [PermissionController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs)
- [PermissionRequestController.cs](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs)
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

## Introduction
This document explains the Permission Callback system used to evaluate domain-specific permission rules for silicon beings. It covers the IPermissionCallback interface, the PermissionManager evaluation pipeline, runtime callback customization, dynamic compilation support, and integration with user prompts and global ACLs. It also documents how to implement custom permission policies, chain callbacks, and change policies at runtime using SetCustomCallback and ResetCallback.

## Project Structure
The Permission Callback system spans several assemblies:
- Core security abstractions and managers live in the Core assembly.
- Default callback logic resides in the Common assembly.
- Web UI and controllers for editing and applying custom callbacks live in the Default assembly.
- Tools provide programmatic evaluation and guidance for AI agents.

```mermaid
graph TB
subgraph "Core"
IPC["IPermissionCallback.cs"]
PM["PermissionManager.cs"]
PT["PermissionType.cs"]
PR["PermissionResult.cs"]
IPAH["IPermissionAskHandler.cs"]
UFC["UserFrequencyCache.cs"]
GA["GlobalACL.cs"]
end
subgraph "Common"
DPC["DefaultPermissionCallback.cs"]
PTOL["PermissionTool.cs"]
end
subgraph "Default"
IMH["IMPermissionAskHandler.cs"]
PC["PermissionController.cs"]
PRC["PermissionRequestController.cs"]
end
IPC --> PM
PM --> DPC
PM --> UFC
PM --> GA
PM --> IPAH
IMH --> IPAH
PC --> PM
PRC --> IPAH
PTOL --> PM
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionController.cs:19-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L98)
- [PermissionRequestController.cs:22-52](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L52)
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)

**Section sources**
- [IPermissionCallback.cs:16-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L16-L34)
- [PermissionManager.cs:16-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L92)
- [DefaultPermissionCallback.cs:20-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L20-L71)
- [PermissionController.cs:18-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L98)

## Core Components
- IPermissionCallback: Defines the Evaluate method that takes callerId, permissionType, and resource, returning a PermissionResult.
- PermissionManager: Orchestrates permission evaluation using frequency cache, callback, user ask handler, and global ACL.
- PermissionType: Enumerates supported permission categories (NetworkAccess, CommandLine, FileAccess, Function, DataAccess).
- PermissionResult: Enumerates outcomes (Allowed, Denied, AskUser).
- IPermissionAskHandler: Handles user prompts when a callback returns AskUser.
- UserFrequencyCache: In-memory cache for frequent decisions with prefix matching and expiration.
- GlobalACL: Shared rule table with prefix matching and persistence.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

## Architecture Overview
The PermissionManager implements a layered evaluation pipeline:
1. Frequency cache lookup (high-frequency user decisions).
2. Domain-specific callback evaluation.
3. If callback returns AskUser or none exists:
   - Curator: user prompt via IPermissionAskHandler.
   - Non-curator: global ACL lookup.
4. Default deny if no rule matches.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Handler as "IPermissionAskHandler"
participant ACL as "GlobalACL"
Caller->>PM : CheckPermission(callerId, permissionType, resource)
PM->>Cache : Query(permissionType, resource)
alt Found in cache
Cache-->>PM : PermissionResult
PM-->>Caller : Allowed/Denied
else Not cached
PM->>CB : Evaluate(callerId, permissionType, resource)
alt Callback returns Allowed/Denied
CB-->>PM : Allowed/Denied
PM-->>Caller : Allowed/Denied
else AskUser or no callback
alt Caller is Curator
PM->>Handler : AskUser(callerId, permissionType, resource)
Handler-->>PM : AskPermissionResult
PM->>Cache : Record(permissionType, resource, result, ...)
PM-->>Caller : Allowed/Denied
else Non-curator
PM->>ACL : Query(permissionType, resource)
alt ACL matches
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
- [IPermissionCallback.cs:33-33](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L33-L33)
- [IPermissionAskHandler.cs:31-31](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L31-L31)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

## Detailed Component Analysis

### IPermissionCallback Interface
- Purpose: Provide domain-specific permission rules for a silicon being.
- Parameters:
  - callerId: GUID of the silicon being requesting access.
  - permissionType: Category of permission (e.g., NetworkAccess, CommandLine, FileAccess).
  - resource: Target resource (URL, file path, command).
- Returns: PermissionResult (Allowed, Denied, AskUser).
- Implementation pattern: Implement Evaluate to return a decision based on the callerId, permissionType, and resource.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

### PermissionManager Evaluation Pipeline
- Priority 1: UserFrequencyCache.Query.
- Priority 2: IPermissionCallback.Evaluate.
- Priority 3: If AskUser or no callback:
  - Curator: IPermissionAskHandler.AskUser → record to cache.
  - Non-curator: GlobalACL.Query → default deny if no match.
- Methods:
  - CheckPermission: returns boolean outcome.
  - EvaluatePermission: returns PermissionResult without prompting.
  - SetCustomCallback: replace callback with a custom compiled one.
  - ResetCallback: revert to default callback.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> QCache["Query Frequency Cache"]
QCache --> CacheHit{"Cached?"}
CacheHit --> |Yes| ReturnCache["Return cached Allowed/Denied"]
CacheHit --> |No| QCB["Callback Exists?"]
QCB --> |Yes| EvalCB["Evaluate(callerId, type, resource)"]
EvalCB --> CBResult{"Allowed/Denied?"}
CBResult --> |Allowed| Allow1["Allow"]
CBResult --> |Denied| Deny1["Deny"]
CBResult --> |AskUser| Next["Next Decision Path"]
QCB --> |No| Next
Next --> IsCurator{"Is Curator?"}
IsCurator --> |Yes| Ask["AskUser via IPermissionAskHandler"]
Ask --> Record["Record to Cache"]
Record --> Allow2["Allow"]
IsCurator --> |No| QACL["Query GlobalACL"]
QACL --> ACLHit{"ACL Match?"}
ACLHit --> |Yes| Allow3["Allow"]
ACLHit --> |No| Deny2["Deny (default)"]
ReturnCache --> End(["Exit"])
Allow1 --> End
Deny1 --> End
Allow2 --> End
Allow3 --> End
Deny2 --> End
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:127-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L225)

### DefaultPermissionCallback
- Provides comprehensive domain-specific rules:
  - NetworkAccess: whitelist/blacklist, IP ranges, host suffix/match rules, AskUser for unlisted domains.
  - CommandLine: cross-platform allow/deny lists for read-only/system commands.
  - FileAccess: extension restrictions, system directories, user/public directories, per-being Temp allowance.
  - Other types: default Allowed or AskUser.
- Designed to align with dpf.txt specification.

**Section sources**
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

### IMPermissionAskHandler
- Generates random allow/deny codes and delegates to IIMProvider.AskPermissionAsync.
- Returns AskPermissionResult including Allowed and cache preferences.

**Section sources**
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

### Web UI and Controllers for Custom Callbacks
- PermissionController:
  - Loads current callback code for a being.
  - Compiles and saves custom callback code.
  - Applies compiled callback via ReplacePermissionCallback and resets via ResetCallback.
- PermissionRequestController:
  - Renders permission request UI for curators.
  - Handles pending requests and user responses.

**Section sources**
- [PermissionController.cs:77-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L77-L98)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [PermissionRequestController.cs:54-119](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L119)
- [PermissionRequestController.cs:134-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L134-L167)

### Tools Integration
- PermissionTool:
  - Parses permission type strings to PermissionType.
  - Resolves filesystem/command resources.
  - Calls EvaluatePermission to determine Allowed/Denied/AskUser.
  - Provides guidance for AI agents based on the result.

**Section sources**
- [PermissionTool.cs:139-190](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L139-L190)

## Dependency Analysis
- PermissionManager depends on:
  - IPermissionCallback (optional).
  - UserFrequencyCache (always).
  - IPermissionAskHandler (optional).
  - GlobalACL (fallback).
- DefaultPermissionCallback implements IPermissionCallback and encapsulates rules.
- IMPermissionAskHandler implements IPermissionAskHandler and integrates with IM providers.
- Controllers depend on PermissionManager and ask handlers to apply and manage callbacks.

```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class PermissionManager {
-_callback : IPermissionCallback
-_frequencyCache : UserFrequencyCache
-_askHandler : IPermissionAskHandler
-_globalAcl : GlobalACL
+SetCustomCallback(callback)
+ResetCallback()
+CheckPermission(...)
+EvaluatePermission(...)
}
class DefaultPermissionCallback {
+Evaluate(...)
}
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class IMPermissionAskHandler {
+AskUser(...)
}
class UserFrequencyCache {
+Query(...)
+Record(...)
}
class GlobalACL {
+Query(...)
+AddRule(...)
+RemoveRule(...)
}
IPermissionCallback <|.. DefaultPermissionCallback
IPermissionAskHandler <|.. IMPermissionAskHandler
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> IPermissionAskHandler : "uses"
PermissionManager --> GlobalACL : "uses"
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)

**Section sources**
- [PermissionManager.cs:27-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L112)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

## Performance Considerations
- Frequency cache reduces repeated user prompts for frequent resources using prefix matching and expiration.
- Callback evaluation is centralized in PermissionManager to minimize branching overhead.
- GlobalACL uses ordered prefix matching; place most common rules earlier for efficiency.
- Avoid heavy computation in Evaluate; delegate to fast data structures (sets, hash sets) as seen in DefaultPermissionCallback.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denied unexpectedly:
  - Use EvaluatePermission to inspect the decision without prompting.
  - Check UserFrequencyCache for cached decisions.
  - Verify GlobalACL rules for prefix matches.
- AskUser keeps appearing:
  - Review callback rules for the specific resource.
  - Confirm the being is not a curator; non-curators fall back to GlobalACL.
- Custom callback not applied:
  - Ensure compilation succeeds and the compiled type is loaded.
  - Confirm SetCustomCallback was invoked and ResetCallback was not called afterward.
- User prompt not triggered:
  - Curators require IPermissionAskHandler; verify ask handler availability.
  - Ensure callback returns AskUser for the given resource.

**Section sources**
- [PermissionManager.cs:180-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L180-L225)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [PermissionController.cs:226-254](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L226-L254)

## Conclusion
The Permission Callback system provides a flexible, layered approach to evaluating silicon being permissions. By combining a high-frequency cache, domain-specific callbacks, curated user prompts, and a shared global ACL, it balances security, usability, and extensibility. Developers can implement custom policies via IPermissionCallback, dynamically compile and apply them, and manage runtime policy changes using SetCustomCallback and ResetCallback.
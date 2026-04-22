# Permission Callback Handlers

<cite>
**Referenced Files in This Document**
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IIMProvider.cs](file://src/SiliconLife.Core/IM/IIMProvider.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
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
This document explains the permission callback and ask handler interfaces that enable extensible permission processing. It covers:
- The IPermissionCallback interface for asynchronous permission responses
- The IPermissionAskHandler interface for permission request interception
- Implementation patterns via DefaultPermissionCallback and IMPermissionAskHandler
- Practical examples for building custom permission handlers
- Async permission workflows and integration with external permission systems
- Lifecycle management, error handling, and best practices for secure permission processing

## Project Structure
The permission system spans the core Security module and default implementations, with web controllers and tools supporting runtime customization and auditing.

```mermaid
graph TB
subgraph "Core Security"
IPC["IPermissionCallback.cs"]
IPAH["IPermissionAskHandler.cs"]
PM["PermissionManager.cs"]
PR["PermissionResult.cs"]
PT["PermissionType.cs"]
UFC["UserFrequencyCache.cs"]
GA["GlobalACL.cs"]
AL["AuditLogger.cs"]
IIM["IIMProvider.cs"]
end
subgraph "Default Implementations"
DPC["DefaultPermissionCallback.cs"]
IM_ASK["IMPermissionAskHandler.cs"]
end
subgraph "Web & Tools"
PC["PermissionController.cs"]
PRC["PermissionRequestController.cs"]
PTl["PermissionTool.cs"]
end
IPC --> PM
IPAH --> PM
PR --> PM
PT --> PM
UFC --> PM
GA --> PM
AL --> PM
IIM --> IM_ASK
DPC --> PM
IM_ASK --> PM
PC --> PM
PRC --> PM
PTl --> PM
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [IIMProvider.cs:16-86](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L86)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [PermissionController.cs:17-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L17-L273)
- [PermissionRequestController.cs:20-411](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L20-L411)
- [PermissionTool.cs:25-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L458)

**Section sources**
- [IPermissionCallback.cs:14-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L14-L35)
- [IPermissionAskHandler.cs:14-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L14-L33)
- [PermissionManager.cs:14-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L14-L190)
- [DefaultPermissionCallback.cs:18-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L18-L670)
- [IMPermissionAskHandler.cs:16-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L16-L49)
- [PermissionController.cs:14-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L14-L273)
- [PermissionRequestController.cs:17-411](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L17-L411)
- [PermissionTool.cs:18-458](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L18-L458)

## Core Components
- IPermissionCallback: Defines Evaluate(callerId, permissionType, resource) returning PermissionResult.
- IPermissionAskHandler: Defines AskUser(callerId, permissionType, resource) returning AskPermissionResult with Allow decision and optional cache preferences.
- PermissionManager: Orchestrates permission checks across frequency cache, callback, and ask handler, with GlobalACL fallback for non-curators.
- DefaultPermissionCallback: Provides default rules for network, command line, and file access.
- IMPermissionAskHandler: Delegates user prompts to IIMProvider and returns AskPermissionResult.
- UserFrequencyCache: In-memory cache for high-frequency decisions with prefix matching and expiration.
- GlobalACL: Shared, persisted ACL rule table with prefix matching and persistence support.
- AuditLogger: Records permission decisions to console and optionally to time-indexed storage.
- IIMProvider: Abstraction for IM channels to ask permission questions asynchronously.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DefaultPermissionCallback.cs:25-670](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L670)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [IIMProvider.cs:16-86](file://src/SiliconLife.Core/IM/IIMProvider.cs#L16-L86)

## Architecture Overview
The permission pipeline prioritizes fast decisions and safe defaults:
1. Frequency cache lookup (prefix match)
2. Domain-specific callback evaluation
3. AskUser path via ask handler for curators or GlobalACL for non-curators
4. Audit logging for all decisions

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, permissionType, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : PermissionResult
PM->>AUD : Log(timestamp, callerId, type, resource, result, "Frequency cache")
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Allowed/Denied
PM->>AUD : Log(..., "Callback")
PM-->>Caller : Allowed/Denied
else AskUser
alt Curator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, addToCache, duration)
PM->>AUD : Log(..., "User decision (curator)")
PM-->>Caller : Allowed/Denied
else Non-curator
PM->>ACL : Query(type, resource)
alt Match
ACL-->>PM : Allowed/Denied
PM->>AUD : Log(..., "Global ACL")
PM-->>Caller : Allowed/Denied
else No match
PM->>AUD : Log(..., "No matching rule, default deny")
PM-->>Caller : Denied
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
- [AuditLogger.cs:93-121](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L121)

## Detailed Component Analysis

### IPermissionCallback and IPermissionAskHandler
- IPermissionCallback.Evaluate drives domain-specific rules and returns Allowed, Denied, or AskUser.
- IPermissionAskHandler.AskUser produces AskPermissionResult with Allowed flag and cache preferences.

```mermaid
classDiagram
class IPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class DefaultPermissionCallback
class IMPermissionAskHandler
class AskPermissionResult {
+bool Allowed
+bool AddToCache
+TimeSpan CacheDuration
}
DefaultPermissionCallback ..|> IPermissionCallback
IMPermissionAskHandler ..|> IPermissionAskHandler
IMPermissionAskHandler --> AskPermissionResult : "returns"
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [IIMProvider.cs:69-86](file://src/SiliconLife.Core/IM/IIMProvider.cs#L69-L86)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IIMProvider.cs:36-86](file://src/SiliconLife.Core/IM/IIMProvider.cs#L36-L86)

### PermissionManager Decision Flow
- Priority 1: UserFrequencyCache (prefix match)
- Priority 2: IPermissionCallback (if present)
- Priority 3: Curator path via IPermissionAskHandler; non-curator path via GlobalACL
- Audit logging for all outcomes

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QF["Query UserFrequencyCache"]
QF --> Hit{"Cache Hit?"}
Hit --> |Yes| LogF["AuditLog: Frequency cache"] --> ReturnF["Return Allowed/Denied"]
Hit --> |No| QCB{"Has Callback?"}
QCB --> |Yes| Eval["Callback.Evaluate(...)"]
Eval --> Res{"Allowed/Denied/AskUser"}
Res --> |Allowed| LogC1["AuditLog: Callback"] --> Return1["Return Allowed"]
Res --> |Denied| LogC2["AuditLog: Callback"] --> Return2["Return Denied"]
Res --> |AskUser| Next["Next Step"]
QCB --> |No| Next
Next --> Curator{"Is Curator?"}
Curator --> |Yes| Ask["AskUser via IPermissionAskHandler"]
Ask --> Record["Record to UserFrequencyCache"]
Record --> LogU["AuditLog: User decision (curator)"] --> ReturnU["Return Allowed/Denied"]
Curator --> |No| QACL["Query GlobalACL"]
QACL --> ACLHit{"ACL Match?"}
ACLHit --> |Yes| LogA["AuditLog: Global ACL"] --> ReturnA["Return Allowed/Denied"]
ACLHit --> |No| LogD["AuditLog: No matching rule, default deny"] --> ReturnD["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:184-188](file://src/SiliconLife.Core/Security/AuditLogger.cs#L184-L188)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### DefaultPermissionCallback Implementation Patterns
- Network access: Host parsing, loopback/private ranges, blacklist/whitelist/end-with/exact/mixed-match rules, and AskUser fallback.
- Command line: OS-aware allowlists/denylists and multi-command splitting with combined results.
- File access: Dangerous extensions, assembly/data directories, user/public/system paths, and AskUser fallback.
- Fallback defaults: Function/DataAccess allowed; others AskUser.

```mermaid
flowchart TD
E(["Evaluate(type, resource)"]) --> Net{"NetworkAccess?"}
Net --> |Yes| EvalNet["EvaluateNetwork(host)"]
Net --> |No| Cmd{"CommandLine?"}
Cmd --> |Yes| EvalCmd["EvaluateCommandLine(cmd)"]
Cmd --> |No| Fsa{"FileAccess?"}
Fsa --> |Yes| EvalFsa["EvaluateFileAccess(path)"]
Fsa --> |No| Fallback["Function/DataAccess allowed<br/>Others AskUser"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L71)

**Section sources**
- [DefaultPermissionCallback.cs:44-666](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L666)

### IMPermissionAskHandler and AskPermissionResult
- Generates two random 6-digit codes and delegates to IIMProvider.AskPermissionAsync.
- Returns AskPermissionResult with Allowed, AddToCache, and optional CacheDuration.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant AH as "IMPermissionAskHandler"
participant IIM as "IIMProvider"
participant User as "User"
PM->>AH : AskUser(callerId, type, resource)
AH->>AH : Generate allowCode, denyCode
AH->>IIM : AskPermissionAsync(type, resource, allowCode, denyCode)
IIM-->>AH : AskPermissionResult
AH-->>PM : AskPermissionResult
PM->>PM : Record to UserFrequencyCache (optional)
```

**Diagram sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:45-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L45-L45)

**Section sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:36-86](file://src/SiliconLife.Core/IM/IIMProvider.cs#L36-L86)

### Permission Workflow Examples

#### Example: Creating a Custom Permission Handler
- Implement IPermissionCallback.Evaluate to return Allowed/Denied/AskUser based on your rules.
- Optionally implement IPermissionAskHandler to integrate with your IM layer.
- Replace or reset callbacks via PermissionManager.SetCustomCallback and ResetCallback.

Practical steps:
- Build a class implementing IPermissionCallback.
- Provide an IPermissionAskHandler for AskUser decisions.
- Use PermissionController to compile and apply custom callbacks at runtime.
- Use PermissionTool to manage ACL rules globally.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionController.cs:137-271](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L137-L271)
- [PermissionTool.cs:296-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L296-L456)

#### Example: Async Permission Workflows
- Curator beings trigger AskUser via IMPermissionAskHandler, which calls IIMProvider.AskPermissionAsync.
- The web PermissionRequestController manages pending requests and collects user responses.
- Responses are captured via TaskCompletionSource and fed back to PermissionManager.

```mermaid
sequenceDiagram
participant AI as "AI Tool/Being"
participant PM as "PermissionManager"
participant AH as "IMPermissionAskHandler"
participant IIM as "IIMProvider"
participant PR as "PermissionRequestController"
participant TCS as "TaskCompletionSource"
AI->>PM : CheckPermission(...)
PM->>AH : AskUser(...)
AH->>IIM : AskPermissionAsync(type, resource, allowCode, denyCode)
Note right of IIM : IM UI prompts user
PR->>PR : Serve /permission/request and collect response
PR->>TCS : SetResult(AskPermissionResult)
IIM-->>AH : AskPermissionResult
AH-->>PM : AskPermissionResult
PM->>PM : Record to UserFrequencyCache (optional)
PM-->>AI : Allowed/Denied
```

**Diagram sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [IIMProvider.cs:45-45](file://src/SiliconLife.Core/IM/IIMProvider.cs#L45-L45)
- [PermissionRequestController.cs:132-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L132-L165)

**Section sources**
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionRequestController.cs:119-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L119-L165)

#### Example: Integrating with External Permission Systems
- Use GlobalACL to define shared rules across beings.
- Persist rules via IStorage-backed GlobalACL.
- Combine with UserFrequencyCache to reduce repeated prompts for frequent resources.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### Best Practices for Secure Permission Processing
- Prefer explicit allowlists over broad denylists.
- Use AskUser judiciously for ambiguous or sensitive operations.
- Keep UserFrequencyCache durations reasonable; honor user’s AddToCache choice.
- Persist GlobalACL rules and maintain audit logs for compliance.
- Validate and sanitize resource inputs in custom callbacks.

[No sources needed since this section provides general guidance]

## Dependency Analysis
```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> GA["GlobalACL"]
PM --> AUD["AuditLogger"]
AH --> IIM["IIMProvider"]
DPC["DefaultPermissionCallback"] --> PM
IM_ASK["IMPermissionAskHandler"] --> AH
```

**Diagram sources**
- [PermissionManager.cs:33-35](file://src/SiliconLife.Core/Security/PermissionManager.cs#L33-L35)
- [UserFrequencyCache.cs:58-63](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L63)
- [GlobalACL.cs:56-62](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L62)
- [AuditLogger.cs:63-67](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L67)
- [IMPermissionAskHandler.cs:24-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L35)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L39)

**Section sources**
- [PermissionManager.cs:33-35](file://src/SiliconLife.Core/Security/PermissionManager.cs#L33-L35)
- [IMPermissionAskHandler.cs:24-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L35)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L39)

## Performance Considerations
- UserFrequencyCache reduces repeated prompts for frequent resources via prefix matching and expiration.
- GlobalACL uses ordered prefix matching; place most specific prefixes earlier for optimal performance.
- DefaultPermissionCallback leverages hash sets and early exits for efficient lookups.
- Avoid heavy synchronous work in IPermissionCallback; prefer fast checks and delegate complex logic to background tasks if needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Check UserFrequencyCache entries and remove stale entries if needed.
  - Verify GlobalACL rules and their order.
  - Review callback Evaluate logic for misclassification as AskUser.
- AskUser prompts keep appearing:
  - Confirm AddToCache preference and cache duration.
  - Adjust cache expiration or remove entries via management tools.
- IM ask handler not responding:
  - Ensure IIMProvider is configured and AskPermissionAsync is awaited properly.
  - Validate web endpoints for permission requests and responses.

**Section sources**
- [UserFrequencyCache.cs:146-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L146-L182)
- [GlobalACL.cs:115-158](file://src/SiliconLife.Core/Security/GlobalACL.cs#L115-L158)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L41-L47)
- [PermissionRequestController.cs:119-165](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L119-L165)

## Conclusion
The permission system provides a flexible, layered approach to access control:
- IPermissionCallback enables domain-specific rules.
- IPermissionAskHandler integrates user consent flows.
- PermissionManager coordinates cache, callback, and ACL policies.
- Default implementations offer robust starting points, while web tools and ACL support runtime customization and auditing.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### PermissionResult and PermissionType Reference
- PermissionResult: Allowed, Denied, AskUser
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess

**Section sources**
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
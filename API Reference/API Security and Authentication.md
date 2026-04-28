# API Security and Authentication

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [WebSecurity.cs](file://src/SiliconLife.Default/Web/WebSecurity.cs)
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
This document provides comprehensive API security documentation for Silicon Life Collective’s authentication and authorization mechanisms. It covers permission-based access control, role-based access control (RBAC) concepts, global access control lists (ACL), token/session handling, security middleware, and practical guidance for secure API client integration. It also includes diagrams, best practices, threat mitigations, audit logging requirements, CORS/CSRF considerations, input validation, and troubleshooting steps.

## Project Structure
Security-related components are primarily located under:
- src/SiliconLife.Core/Security: Core permission model, ACL, audit logging, and caching
- src/SiliconLife.Common/Security: Default permission callback rules
- src/SiliconLife.Default/Security: IM-based permission ask handler
- src/SiliconLife.Default/Web: Web security controls and controllers for permission management and user prompts

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
GACL["GlobalACL"]
UCache["UserFrequencyCache"]
IPCallback["IPermissionCallback"]
IAsk["IPermissionAskHandler"]
Audit["AuditLogger"]
end
subgraph "Defaults"
DPC["DefaultPermissionCallback"]
IMAsk["IMPermissionAskHandler"]
end
subgraph "Web Layer"
PermCtrl["PermissionController"]
PermReqCtrl["PermissionRequestController"]
WebSec["WebSecurity"]
end
PM --> GACL
PM --> UCache
PM --> IPCallback
PM --> IAsk
IAsk --> IMAsk
PM --> Audit
DPC --> IPCallback
PermCtrl --> PM
PermReqCtrl --> IAsk
WebSec -. "IP allow/deny" .- PermCtrl
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionController.cs:18-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:21-52](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L52)
- [WebSecurity.cs:34-46](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L46)

**Section sources**
- [PermissionManager.cs:14-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L14-L92)
- [GlobalACL.cs:51-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L51-L88)
- [UserFrequencyCache.cs:49-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L49-L80)
- [DefaultPermissionCallback.cs:20-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L20-L71)
- [IMPermissionAskHandler.cs:18-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L18-L48)
- [PermissionController.cs:18-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:21-52](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L52)
- [WebSecurity.cs:34-46](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L46)

## Core Components
- Permission types define the scope of checks (network access, command line, file access, function invocation, data access).
- Permission results represent explicit allow/deny or user-ask decisions.
- PermissionManager orchestrates decision-making across frequency cache, domain-specific callback, curator IM prompt, and global ACL.
- GlobalACL provides prefix-matching rules persisted to storage.
- UserFrequencyCache stores high-frequency user decisions in memory with expiration.
- DefaultPermissionCallback implements default rules for network, command line, and file access.
- IMPermissionAskHandler integrates with an IM provider to solicit user consent.
- AuditLogger persists permission decisions to time-indexed storage and prints console logs.
- WebSecurity provides IP allow/deny lists and mode selection (whitelist vs blacklist).
- PermissionController and PermissionRequestController expose web APIs for managing and responding to permission requests.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [GlobalACL.cs:90-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L90-L113)
- [UserFrequencyCache.cs:117-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L117-L142)
- [DefaultPermissionCallback.cs:41-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L41-L71)
- [IMPermissionAskHandler.cs:37-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L37-L47)
- [AuditLogger.cs:85-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L85-L122)
- [WebSecurity.cs:96-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L111)
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionRequestController.cs:121-132](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L132)

## Architecture Overview
The permission system follows a layered approach:
- Decision priority: user frequency cache → domain-specific callback → curator IM prompt → global ACL → default deny.
- Persistence: Global ACL rules and audit logs are persisted to storage.
- Web integration: Controllers expose endpoints to manage permission callback code and to handle user permission prompts.

```mermaid
sequenceDiagram
participant Client as "API Client"
participant Controller as "PermissionController"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant Ask as "IPermissionAskHandler"
participant IM as "IMPermissionAskHandler"
participant ACL as "GlobalACL"
participant Audit as "AuditLogger"
Client->>Controller : "POST /api/permissions/save"
Controller->>Controller : "Validate beingId, parse code"
Controller->>Controller : "Compile and save callback"
Controller-->>Client : "Apply result"
Client->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Result"
PM->>Audit : "Log(reason='Frequency cache')"
PM-->>Client : "Allowed/Denied"
else "Cache miss"
PM->>Callback : "Evaluate(type, resource)"
alt "Callback returns Allowed/Denied"
Callback-->>PM : "Result"
PM->>Audit : "Log(reason='Callback')"
PM-->>Client : "Allowed/Denied"
else "Callback AskUser"
PM->>Ask : "AskUser(type, resource)"
alt "Curator"
Ask->>IM : "AskPermissionAsync(type, resource, codes)"
IM-->>Ask : "AskPermissionResult"
Ask-->>PM : "AskPermissionResult"
PM->>Cache : "Record(type, resource, result, options)"
PM->>Audit : "Log(reason='User decision (curator)')"
PM-->>Client : "Allowed/Denied"
else "Non-curator"
PM->>ACL : "Query(type, resource)"
alt "ACL match"
ACL-->>PM : "Result"
PM->>Audit : "Log(reason='Global ACL')"
PM-->>Client : "Allowed/Denied"
else "No match"
PM->>Audit : "Log(reason='No matching rule, default deny')"
PM-->>Client : "Denied"
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [UserFrequencyCache.cs:117-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L117-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:37-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L37-L47)
- [GlobalACL.cs:90-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L90-L113)
- [AuditLogger.cs:85-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L85-L122)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

## Detailed Component Analysis

### Permission Manager and Decision Flow
- Priority-driven evaluation ensures fast decisions via cache, then deterministic callback rules, then user prompts for curators, and finally global ACL for non-curators.
- Audit logging records the reason for each decision.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QCache["Query UserFrequencyCache"]
QCache --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| LogCache["AuditLog 'Frequency cache'"] --> ReturnCache["Return cached result"]
CacheHit --> |No| QCallback["Callback.Evaluate?"]
QCallback --> CBResult{"Allowed/Denied?"}
CBResult --> |Yes| LogCB["AuditLog 'Callback'"] --> ReturnCB["Return result"]
CBResult --> |AskUser| Curator{"IsCurator?"}
Curator --> |Yes| AskUser["AskUser via IM"] --> RecordCache["Record in cache (optional)"] --> LogIM["AuditLog 'User decision (curator)'"] --> ReturnIM["Return user decision"]
Curator --> |No| QACL["GlobalACL.Query"]
QACL --> ACLMatch{"ACL match?"}
ACLMatch --> |Yes| LogACL["AuditLog 'Global ACL'"] --> ReturnACL["Return ACL result"]
ACLMatch --> |No| LogDeny["AuditLog 'No matching rule, default deny'"] --> ReturnDeny["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [UserFrequencyCache.cs:117-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L117-L142)
- [GlobalACL.cs:90-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L90-L113)
- [AuditLogger.cs:231-235](file://src/SiliconLife.Core/Security/AuditLogger.cs#L231-L235)

**Section sources**
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)
- [AuditLogger.cs:85-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L85-L122)

### Global Access Control List (ACL)
- Prefix-based matching with first-match-wins policy.
- Rules are persisted to storage and reloaded on initialization.
- Supports adding/removing rules and enumerating all rules.

```mermaid
classDiagram
class GlobalACL {
+int RuleCount
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
+GetAllRules() AclRule[]
}
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)

**Section sources**
- [GlobalACL.cs:90-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L90-L147)

### User Frequency Cache
- Stores recent user decisions with expiration.
- Uses prefix matching to accelerate repeated decisions on similar resources.
- Provides record, query, remove, clear, and enumeration capabilities.

```mermaid
classDiagram
class UserFrequencyCache {
+int Count
+Record(permissionType, resource, result, addToCache, customExpiration) void
+Query(permissionType, resource) PermissionResult?
+Remove(permissionType, resourcePrefix) bool
+Clear() void
+GetAll() CachedPermission[]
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
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [UserFrequencyCache.cs:19-47](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L19-L47)

**Section sources**
- [UserFrequencyCache.cs:82-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L82-L142)

### Default Permission Callback (Network, CLI, File)
- Implements default rules for:
  - Network access: loopback/private/public allowlists, contains/exact/denied patterns, ask-user for others.
  - Command line: OS-specific allow/deny sets and multi-command splitting.
  - File access: extension bans, assembly/data directory protections, user/system directories, and OS-specific system paths.
- Returns Allowed, Denied, or AskUser based on rule evaluation.

```mermaid
flowchart TD
Eval(["Evaluate(callerId, type, resource)"]) --> Net{"NetworkAccess?"}
Net --> |Yes| NetEval["EvaluateNetwork(host)"]
NetEval --> NetRes{"Allowed/Denied/AskUser"}
NetRes --> ReturnNet["Return"]
Eval --> Cmd{"CommandLine?"}
Cmd --> |Yes| CmdEval["EvaluateCommandLine(cmd)"]
CmdEval --> CmdRes{"Allowed/Denied/AskUser"}
CmdRes --> ReturnCmd["Return"]
Eval --> FSA{"FileAccess?"}
FSA --> |Yes| FsEval["EvaluateFileAccess(path)"]
FsEval --> FsRes{"Allowed/Denied/AskUser"}
FsRes --> ReturnFs["Return"]
Eval --> Other["Other types -> AskUser or Allowed"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:41-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L41-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

**Section sources**
- [DefaultPermissionCallback.cs:41-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L41-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

### IM-Based Permission Prompt Handler
- Generates random allow/deny codes and delegates to an IM provider to present a user prompt.
- Returns AskPermissionResult including cache preferences.

```mermaid
classDiagram
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
IMPermissionAskHandler ..|> IPermissionAskHandler
```

**Diagram sources**
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [IMPermissionAskHandler.cs:37-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L37-L47)

### Audit Logger
- Persists permission decisions to time-indexed storage and prints console logs.
- Supports querying audit entries within a time range.

```mermaid
classDiagram
class AuditLogger {
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
class AuditEntry {
+IncompleteDate Timestamp
+Guid CallerId
+PermissionType PermissionType
+string Resource
+PermissionResult Result
+string Reason
}
AuditLogger --> AuditEntry : "writes/logs"
```

**Diagram sources**
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)

**Section sources**
- [AuditLogger.cs:85-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L85-L162)

### Web Security Controls (IP Allow/Deny)
- Supports enabling/disabling, switching between whitelist/blacklist modes, and managing allowed/denied IP lists.
- Loads configuration from a dictionary.

```mermaid
flowchart TD
WS["WebSecurity"] --> Mode{"Blacklist mode?"}
WS --> AddAllow["AddAllowedIP(ip)"]
WS --> AddDeny["AddDeniedIP(ip)"]
WS --> ClearAllow["ClearAllowedIPs()"]
WS --> ClearDeny["ClearDeniedIPs()"]
WS --> Check["IsAllowed(ip)"]
Check --> Deny{"In Denied IPs?"}
Deny --> |Yes| ReturnFalse["Return false"]
Deny --> |No| ModeCheck{"Blacklist mode?"}
ModeCheck --> |Yes| ReturnTrue["Return true"]
ModeCheck --> |No| HasAllow{"Allowed IPs set?"}
HasAllow --> |No| ReturnTrue
HasAllow --> |Yes| InAllow{"In Allowed IPs?"}
InAllow --> |Yes| ReturnTrue
InAllow --> |No| ReturnFalse
```

**Diagram sources**
- [WebSecurity.cs:34-111](file://src/SiliconLife.Default/Web/WebSecurity.cs#L34-L111)
- [WebSecurity.cs:129-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L129-L162)

**Section sources**
- [WebSecurity.cs:96-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L162)

### Permission Management Web API
- PermissionController:
  - Lists and saves custom permission callback code for a silicon being.
  - Compiles, validates, persists, and applies custom callbacks with security scanning.
- PermissionRequestController:
  - Renders a user prompt page for permission requests.
  - Provides endpoints to check pending requests and to submit user responses (allow/deny, cache preferences).

```mermaid
sequenceDiagram
participant Client as "Client"
participant PC as "PermissionController"
participant Loader as "DynamicBeingLoader"
participant PM as "PermissionManager"
participant BE as "SiliconBeingManager"
Client->>PC : "GET /api/permissions/list?beingId=..."
PC->>PM : "Get GlobalAcl rules"
PC-->>Client : "JSON rules"
Client->>PC : "POST /api/permissions/save"
PC->>Loader : "CompilePermissionCallback(code)"
alt "Compilation fails"
PC-->>Client : "error details"
else "Compilation ok"
PC->>Loader : "SavePermissionCallback(beingId, code)"
alt "Security scan fails"
PC-->>Client : "security scan failed"
else "Save ok"
PC->>BE : "ReplacePermissionCallback(beingId, type)"
PC-->>Client : "success"
end
end
```

**Diagram sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

**Section sources**
- [PermissionController.cs:102-137](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L102-L137)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

```mermaid
sequenceDiagram
participant Client as "Client"
participant PR as "PermissionRequestController"
participant TCS as "TaskCompletionSource"
participant User as "User"
PR->>PR : "Index(userId, type, resource, codes)"
PR-->>Client : "Render prompt page"
Client->>PR : "CheckPending(userId)"
PR->>TCS : "Lookup pending"
PR-->>Client : "{pending : true/false}"
User->>PR : "Respond(allowed, addToCache, cacheDuration)"
PR->>TCS : "SetResult(AskPermissionResult)"
PR-->>Client : "{success : true}"
```

**Diagram sources**
- [PermissionRequestController.cs:54-119](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L119)
- [PermissionRequestController.cs:121-132](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L132)
- [PermissionRequestController.cs:134-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L134-L167)

**Section sources**
- [PermissionRequestController.cs:54-119](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L119)
- [PermissionRequestController.cs:121-132](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L121-L132)
- [PermissionRequestController.cs:134-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L134-L167)

## Dependency Analysis
- PermissionManager depends on:
  - GlobalACL for shared rules
  - UserFrequencyCache for high-frequency decisions
  - IPermissionCallback for domain-specific rules
  - IPermissionAskHandler for user prompts (via IMPermissionAskHandler)
  - AuditLogger for audit trail
- DefaultPermissionCallback implements IPermissionCallback and encapsulates network/CLI/file rules.
- PermissionController and PermissionRequestController depend on ServiceLocator to access PermissionManager, DynamicBeingLoader, and IM provider.

```mermaid
graph LR
PM["PermissionManager"] --> GACL["GlobalACL"]
PM --> UCache["UserFrequencyCache"]
PM --> DPC["DefaultPermissionCallback"]
PM --> IAsk["IPermissionAskHandler"]
IAsk --> IMAsk["IMPermissionAskHandler"]
PM --> Audit["AuditLogger"]
PermCtrl["PermissionController"] --> PM
PermReqCtrl["PermissionRequestController"] --> IAsk
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionController.cs:18-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:21-52](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L52)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionController.cs:18-43](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L18-L43)
- [PermissionRequestController.cs:21-52](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L21-L52)

## Performance Considerations
- UserFrequencyCache reduces repeated user prompts and callback evaluations for frequent resources by storing prefix-matched decisions with expiration.
- GlobalACL uses a simple ordered list with first-match-wins; keep commonly matched prefixes earlier to minimize traversal.
- DefaultPermissionCallback performs lightweight string operations and early returns to avoid heavy computation.
- AuditLogger writes to time-indexed storage asynchronously via exceptions guarded logging; consider batching for high-volume scenarios.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Check UserFrequencyCache for stale entries and clear if needed.
  - Verify GlobalACL rules for conflicting prefixes.
  - Review DefaultPermissionCallback rules for network/CLI/file restrictions.
- User prompt not appearing:
  - Confirm IPermissionAskHandler is configured and IMPermissionAskHandler is registered.
  - Ensure PermissionRequestController endpoints are reachable and user responded.
- Web API returns errors when saving permission callback:
  - Compilation failures indicate syntax or type errors; inspect returned error messages.
  - Security scan failure indicates unsafe constructs; revise code to comply with allowed patterns.
- IP allow/deny not working:
  - Verify WebSecurity mode (whitelist vs blacklist) and IP lists are loaded from configuration.

**Section sources**
- [UserFrequencyCache.cs:164-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L164-L182)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [DefaultPermissionCallback.cs:41-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L41-L71)
- [IMPermissionAskHandler.cs:37-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L37-L47)
- [PermissionController.cs:226-251](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L226-L251)
- [WebSecurity.cs:129-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L129-L162)

## Conclusion
Silicon Life Collective’s security model centers on a flexible, layered permission system with strong defaults, user-driven prompts, and persistent auditing. The design balances usability (with frequency caching and curated prompts) and safety (through strict callback rules and ACL). Web controllers enable safe customization of permission callbacks with compile-time validation and security scanning.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### RBAC and Role Modeling
- RBAC roles are modeled implicitly:
  - Curator status influences whether user prompts are routed via IM ask handler.
  - Non-curators fall back to GlobalACL rules.
- To implement explicit roles:
  - Extend PermissionManager to accept role claims and augment decision logic.
  - Introduce role-to-permission mappings in GlobalACL or a dedicated RoleManager.

[No sources needed since this section provides conceptual guidance]

### Token Management and Session Handling
- Session-based authentication and API key management are not implemented in the analyzed code. If needed:
  - Integrate a JWT middleware pipeline and enforce bearer tokens on protected routes.
  - Implement session stores with expiration and refresh tokens.
  - Enforce token scopes aligned with PermissionType categories.

[No sources needed since this section provides conceptual guidance]

### Security Middleware Implementation
- Enforce IP allow/deny using WebSecurity in front of controllers.
- Add rate limiting and request size limits at the web server level.
- Sanitize and validate all request inputs; reject malformed or suspicious payloads.

**Section sources**
- [WebSecurity.cs:96-162](file://src/SiliconLife.Default/Web/WebSecurity.cs#L96-L162)

### CORS Policies
- Configure cross-origin allowances per route or globally.
- Restrict origins to trusted domains and disallow wildcard origins for production.
- Align with token/session strategy (same-origin vs credentials).

[No sources needed since this section provides general guidance]

### CSRF Protection
- For browser-based clients, implement anti-CSRF tokens on state-changing endpoints.
- Prefer idempotent GET for read-only endpoints exposed via web UI.

[No sources needed since this section provides general guidance]

### Input Validation
- Validate and sanitize all inputs (paths, URLs, commands, user IDs).
- Reject unexpected protocols, malformed URIs, and suspicious shell constructs.
- Use allow-lists for permitted characters and patterns.

[No sources needed since this section provides general guidance]

### Practical Secure API Client Patterns
- Always pass caller identifiers and clearly scoped resources to CheckPermission/EvaluatePermission.
- Respect AskUser results by deferring execution until user confirmation.
- Cache user decisions only when explicitly requested and with appropriate TTL.
- Log client-side actions and forward audit logs to central storage.

[No sources needed since this section provides general guidance]
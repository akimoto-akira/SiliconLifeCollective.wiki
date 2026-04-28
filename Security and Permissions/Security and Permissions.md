# Security and Permissions

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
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
This document explains the security and permissions system that protects Silicon Life Collective installations. It covers role-based access control, permission request workflows, audit logging, dynamic code compilation security, user frequency caching, and global access control lists. It also documents permission types, callback handlers, and ask handler implementations, and provides practical examples for configuration, enforcement, and troubleshooting.

## Project Structure
The security subsystem spans several core namespaces and default implementations:
- Core security primitives: PermissionManager, PermissionType, PermissionResult, GlobalACL, UserFrequencyCache, AuditLogger, and interfaces IPermissionCallback and IPermissionAskHandler.
- Default implementations: DefaultPermissionCallback and IMPermissionAskHandler.
- Compilation security: SecurityScanner, DynamicCompilationExecutor, and DynamicBeingLoader.
- Web controllers and tools: PermissionController, PermissionRequestController, and PermissionTool.

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
ACL["GlobalACL"]
UFC["UserFrequencyCache"]
AL["AuditLogger"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
end
subgraph "Default Implementations"
DPC["DefaultPermissionCallback"]
IMPAH["IMPermissionAskHandler"]
end
subgraph "Compilation Security"
SS["SecurityScanner"]
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
end
subgraph "Web and Tools"
PC["PermissionController"]
PR["PermissionRequestController"]
PT["PermissionTool"]
end
PM --> ACL
PM --> UFC
PM --> IPCB
PM --> IPAH
DPC --> IPCB
IMPAH --> IPAH
DCE --> SS
DBL --> SS
PC --> DBL
PR --> IMPAH
PT --> PM
PT --> ACL
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L35)
- [SecurityScanner.cs:44-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L83)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [PermissionController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L26)
- [PermissionRequestController.cs:22-29](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L29)
- [PermissionTool.cs:27-41](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L27-L41)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L35)
- [SecurityScanner.cs:44-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L83)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [PermissionController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L26)
- [PermissionRequestController.cs:22-29](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L29)
- [PermissionTool.cs:27-41](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L27-L41)

## Core Components
- PermissionManager orchestrates permission checks with a three-tier priority: UserFrequencyCache, IPermissionCallback, and GlobalACL fallback. It supports a curated ask handler path for interactive decisions.
- PermissionType enumerates supported permission categories: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- PermissionResult defines three outcomes: Allowed, Denied, AskUser.
- GlobalACL maintains a prefix-matching rule table persisted to storage, supporting add/remove/list operations.
- UserFrequencyCache stores frequent user decisions with expiration and prefix matching for quick re-checks.
- AuditLogger persists and queries permission decisions with time-indexed storage and console output.
- IPermissionCallback and IPermissionAskHandler define extension points for domain-specific rules and user prompts.
- DefaultPermissionCallback provides a production-grade baseline for network, command, and file access policies.
- IMPermissionAskHandler integrates with the IM layer to present randomized allow/deny prompts to users.
- SecurityScanner statically inspects source code and validates referenced assemblies for safety.
- DynamicCompilationExecutor and DynamicBeingLoader enable controlled dynamic compilation with security scanning and encryption-backed persistence.

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)
- [GlobalACL.cs:56-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L147)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)

## Architecture Overview
The permission system follows a layered design:
- Decision pipeline: Frequency cache → Callback → Curator ask handler → Global ACL → default deny.
- Compilation safety: SecurityScanner precedes compilation; only allowed assemblies are referenced; encryption secures persisted code.
- Audit trail: All decisions are logged to time-indexed storage and console.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AL as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : PermissionResult
PM->>AL : Log(reason="Frequency cache")
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Allowed/Denied
PM->>AL : Log(reason="Callback")
PM-->>Caller : Allowed/Denied
else AskUser
CB-->>PM : AskUser
alt Caller is Curator
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result, cachePref)
PM->>AL : Log(reason="User decision (curator)")
PM-->>Caller : Allowed/Denied
else Not Curator
PM->>ACL : Query(type, resource)
alt Match
ACL-->>PM : Allowed/Denied
PM->>AL : Log(reason="Global ACL")
PM-->>Caller : Allowed/Denied
else No match
PM->>AL : Log(reason="No matching rule, default deny")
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

### PermissionManager
- Responsibilities:
  - Maintains owner identity and curator status.
  - Coordinates frequency cache, callback, and ACL.
  - Integrates with audit logging.
  - Supports replacing/resetting callbacks for stealth channels.
- Decision flow:
  - High-frequency decisions via UserFrequencyCache.
  - Domain-specific rules via IPermissionCallback.
  - Curator path via IPermissionAskHandler; non-curator path via GlobalACL.
  - Default deny when no rule matches.
- Evaluation vs. Check:
  - EvaluatePermission returns AskUser to signal upcoming user prompts without prompting.
  - CheckPermission executes the full decision pipeline and records audit logs.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> QCache["Query UserFrequencyCache"]
QCache --> CacheHit{"Cache Hit?"}
CacheHit --> |Yes| LogCache["AuditLog: Frequency cache"] --> ReturnCache["Return cached result"]
CacheHit --> |No| QCallback["Callback Evaluate"]
QCallback --> CBResult{"Allowed/Denied?"}
CBResult --> |Yes| LogCB["AuditLog: Callback"] --> ReturnCB["Return callback result"]
CBResult --> |No| IsCurator{"Is Curator?"}
IsCurator --> |Yes| AskUser["AskPermissionResult via IM"]
AskUser --> RecordCache["Record in UserFrequencyCache"]
RecordCache --> LogAsk["AuditLog: User decision (curator)"]
LogAsk --> ReturnAsk["Return user decision"]
IsCurator --> |No| QACL["Query GlobalACL"]
QACL --> ACLHit{"ACL Match?"}
ACLHit --> |Yes| LogACL["AuditLog: Global ACL"] --> ReturnACL["Return ACL result"]
ACLHit --> |No| LogDeny["AuditLog: No matching rule, default deny"] --> ReturnDeny["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:231-235](file://src/SiliconLife.Core/Security/AuditLogger.cs#L231-L235)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

### Permission Types and Results
- PermissionType: NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- PermissionResult: Allowed, Denied, AskUser.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Global Access Control List (ACL)
- Prefix-matching rule table with first-match-wins semantics.
- Supports adding/removing rules and listing all rules.
- Persisted via IStorage; loads on initialization.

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
+string? Description
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:56-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L147)

**Section sources**
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)

### User Frequency Cache
- Stores CachedPermission entries with expiration and prefix matching.
- Supports record, query, remove, clear, and enumerate operations.
- Used to accelerate repeated user decisions.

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
- [UserFrequencyCache.cs:58-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L182)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### Audit Logger
- Persists audit entries to time-indexed storage and prints to console.
- Provides query capability over time ranges.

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
AuditLogger --> AuditEntry : "writes/reads"
```

**Diagram sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### Permission Callback and Ask Handler
- IPermissionCallback: Domain-specific rules returning Allowed, Denied, or AskUser.
- IPermissionAskHandler: User prompt integration returning AskPermissionResult with cache preferences.
- DefaultPermissionCallback: Production-grade rules for network, command, and file access.
- IMPermissionAskHandler: IM-based prompt with randomized allow/deny codes.

```mermaid
classDiagram
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class IPermissionAskHandler {
<<interface>>
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class DefaultPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class IMPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
DefaultPermissionCallback ..|> IPermissionCallback
IMPermissionAskHandler ..|> IPermissionAskHandler
```

**Diagram sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L71)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L47)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### Security Scanner and Compilation
- SecurityScanner detects dangerous patterns and validates referenced assemblies.
- DynamicCompilationExecutor performs security scan and compilation, attaching security results.
- DynamicBeingLoader manages encrypted persistence and stealth channel compilation for permission callbacks.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant DBL as "DynamicBeingLoader"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant PM as "PermissionManager"
UI->>DBL : SavePermissionCallback(beingId, dir, source)
DBL->>SS : Scan(source)
alt Pass
DBL->>CC : Compile(source, filter)
CC-->>DBL : CompilationResult
DBL-->>UI : Saved and encrypted
DBL->>PM : ReplacePermissionCallback(beingId, type)
else Fail
DBL-->>UI : Security scan failed
end
```

**Diagram sources**
- [DynamicBeingLoader.cs:389-418](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L389-L418)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [PermissionManager.cs:99-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L99-L112)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

### Web Controllers and Tools
- PermissionController: Renders permission editor UI and saves custom permission callbacks for a being.
- PermissionRequestController: Presents user prompts for AskUser decisions and collects responses.
- PermissionTool: CLI-like tool for querying permissions and managing ACL rules.

```mermaid
sequenceDiagram
participant User as "User"
participant PC as "PermissionController"
participant DBL as "DynamicBeingLoader"
participant PR as "PermissionRequestController"
participant PM as "PermissionManager"
User->>PC : GET /permissions?beingId=...
PC->>DBL : GetPermissionCallbackSourceCode(...)
DBL-->>PC : Source code or empty
PC-->>User : Render editor
User->>PR : Open prompt page (allowCode, denyCode)
PR->>PM : CheckPermission(...) -> AskUser
User->>PR : Submit decision (allowed, addToCache, duration)
PR-->>User : Close window
```

**Diagram sources**
- [PermissionController.cs:45-98](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L45-L98)
- [PermissionRequestController.cs:54-167](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L54-L167)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionController.cs:19-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L275)
- [PermissionRequestController.cs:22-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L413)
- [PermissionTool.cs:27-375](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L27-L375)

## Dependency Analysis
- PermissionManager depends on UserFrequencyCache, GlobalACL, IPermissionCallback, and IPermissionAskHandler.
- DefaultPermissionCallback implements IPermissionCallback and encapsulates policy logic.
- IMPermissionAskHandler implements IPermissionAskHandler and delegates to IM providers.
- DynamicCompilationExecutor and DynamicBeingLoader depend on SecurityScanner and CompilationCore.
- Web controllers and tools depend on ServiceLocator for runtime services.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> ACL["GlobalACL"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
DPC["DefaultPermissionCallback"] --> CB
IMPAH["IMPermissionAskHandler"] --> AH
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DBL["DynamicBeingLoader"] --> SS
PC["PermissionController"] --> DBL
PR["PermissionRequestController"] --> IMPAH
PT["PermissionTool"] --> PM
PT --> ACL
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L39)
- [IMPermissionAskHandler.cs:24-35](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L35)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [PermissionController.cs:19-26](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L26)
- [PermissionRequestController.cs:22-29](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L29)
- [PermissionTool.cs:27-41](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L27-L41)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L25-L677)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [PermissionController.cs:19-275](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L19-L275)
- [PermissionRequestController.cs:22-413](file://src/SiliconLife.Default/Web/Controllers/PermissionRequestController.cs#L22-L413)
- [PermissionTool.cs:27-375](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L27-L375)

## Performance Considerations
- UserFrequencyCache reduces repeated user prompts and speeds up frequent checks via prefix matching and expiration.
- GlobalACL uses ordered prefix matching; place most specific prefixes earlier to minimize traversal.
- SecurityScanner runs before compilation; keep source concise and avoid unnecessary references to reduce overhead.
- AuditLogger writes to time-indexed storage; consider batching or retention policies for high-volume environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Use PermissionTool to evaluate permissions and inspect cache and ACL context.
  - Verify DefaultPermissionCallback rules for network, command, and file access.
- AskUser keeps appearing:
  - Check UserFrequencyCache entries and clear stale entries if needed.
  - Review GlobalACL rules for conflicting prefixes.
- Compilation failures for custom callbacks:
  - Confirm SecurityScanner passes; fix disallowed patterns or references.
  - Validate assembly references against allowed list.
- Audit trail not persisting:
  - Ensure ITimeStorage is configured; verify write permissions and storage availability.
- Web UI save errors:
  - Confirm DynamicBeingLoader availability and correct beingId.
  - Inspect localized error messages returned by PermissionController.

**Section sources**
- [PermissionTool.cs:115-209](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L115-L209)
- [DefaultPermissionCallback.cs:44-677](file://src/SiliconLife.Default/Security/DefaultPermissionCallback.cs#L44-L677)
- [UserFrequencyCache.cs:124-182](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L182)
- [GlobalACL.cs:97-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L147)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicBeingLoader.cs:389-418](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L389-L418)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)

## Conclusion
The Silicon Life Collective employs a robust, layered security model combining role-aware decision-making, user-driven prompts, persistent audit trails, and strict dynamic code compilation controls. By leveraging UserFrequencyCache, GlobalACL, and SecurityScanner, the system balances usability with strong safeguards. Administrators can manage permissions centrally, while curators handle interactive approvals, ensuring compliance and transparency across the platform.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Configure a Global ACL rule:
  - Use PermissionTool to add a rule allowing a specific network domain prefix.
  - Example parameters: action=manage_acl, acl_action=add_rule, permission_type=network, resource_prefix=example.com, acl_result=allow.
- Query a permission decision:
  - Use PermissionTool to evaluate a filesystem path or command for a target being.
  - Example parameters: action=query_permission, being_id=<GUID>, permission_type=filesystem, resource=/home/user/document.txt.
- Customize a permission callback:
  - Use PermissionController to edit and save a custom IPermissionCallback for a being.
  - The controller validates and encrypts the code, then applies it to the running being.
- Enforce dynamic code safety:
  - SecurityScanner rejects banned patterns and unauthorized assemblies; ensure custom code complies.
  - DynamicCompilationExecutor and DynamicBeingLoader integrate scanning and encryption during compilation and persistence.

**Section sources**
- [PermissionTool.cs:213-375](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L213-L375)
- [PermissionController.cs:139-273](file://src/SiliconLife.Default/Web/Controllers/PermissionController.cs#L139-L273)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [DynamicBeingLoader.cs:389-418](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L389-L418)

### Compliance and Best Practices
- Least privilege: Start with conservative GlobalACL rules and expand incrementally.
- Separation of duties: Use curators for sensitive operations; rely on automated callbacks for routine tasks.
- Transparency: Maintain audit logs for all decisions; periodically review and retain according to policy.
- Defense in depth: Combine SecurityScanner, restricted references, and encrypted persistence for dynamic code.
- User control: Enable user frequency cache for commonly accessed resources; allow users to set cache durations.

[No sources needed since this section provides general guidance]
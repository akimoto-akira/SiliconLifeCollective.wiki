# Security & Permissions

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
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
This document explains the security and permissions architecture for Silicon Life Collective. It covers the permission system design, the Global ACL, permission callback mechanisms, permission types, access control patterns, and security boundaries between silicon beings and system resources. It also documents the permission request workflow, approval processes, and audit logging, along with the security scanner for compiled code, token usage auditing, and frequency caching mechanisms. Best practices for secure silicon being development, sandboxing techniques, and threat mitigation strategies are included, with attention to dynamic compilation, code execution, and inter-agent communication.

## Project Structure
Security and permissions are implemented across several core modules:
- Security primitives: permission types, results, and interfaces
- Permission evaluation pipeline: manager, callback, frequency cache, and global ACL
- Auditing: permission decisions and token usage
- Execution boundary: executors and safe stream factory
- Compilation safety: static scanner for compiled code
- Default policy callback: network, command, and file access rules

```mermaid
graph TB
subgraph "Security Core"
PT["PermissionType"]
PR["PermissionResult"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
UFC["UserFrequencyCache"]
ACL["GlobalACL"]
PM["PermissionManager"]
AL["AuditLogger"]
end
subgraph "Execution Boundary"
PSF["PermissionedStreamFactory"]
EB["ExecutorBase"]
ER["ExecutorRequest"]
end
subgraph "Compilation Safety"
SS["SecurityScanner"]
end
subgraph "Audits"
TUAM["TokenUsageAuditManager"]
TAT["TokenAuditTool"]
end
PM --> UFC
PM --> IPCB
PM --> ACL
PM --> AL
PSF --> PM
EB --> ER
SS --> PM
TUAM --> AL
TAT --> TUAM
```

**Diagram sources**
- [PermissionManager.cs:16-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenAuditTool.cs:26-398](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L398)

**Section sources**
- [PermissionManager.cs:16-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L16-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenAuditTool.cs:26-398](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L398)

## Core Components
- Permission types define the categories of operations that can be requested: network access, command-line execution, file system access, function invocation, and data access.
- Permission results represent allowed, denied, or ask-user outcomes.
- The permission manager orchestrates evaluation via frequency cache, domain-specific callback, and global ACL, with optional user prompts for curators.
- The global ACL provides shared, persisted prefix-matching rules across silicon beings.
- The frequency cache stores user decisions for high-frequency resources to reduce repeated prompts.
- The default permission callback enforces network whitelists/blacklists, OS-specific command allowances, and file access restrictions.
- The permissioned stream factory and executors enforce a strict security boundary for IO operations.
- The security scanner statically validates compiled code against dangerous patterns and allowed assemblies.
- Audit logging captures permission decisions and token usage for compliance and monitoring.

**Section sources**
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Architecture Overview
The permission system follows a layered evaluation pipeline with strong separation of concerns:
- High-frequency user decisions are served from memory-only cache.
- Domain-specific callbacks evaluate policy deterministically.
- Curators receive user prompts via an ask handler; non-curators fall back to global ACL.
- Decisions are audited centrally for transparency and compliance.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant ACL as "GlobalACL"
participant AH as "IPermissionAskHandler"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : PermissionResult
PM->>AUD : Log(reason="Frequency cache")
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Allowed/Denied
PM->>AUD : Log(reason="Callback")
PM-->>Caller : Allowed/Denied
else AskUser
PM->>AH : AskUser(callerId, type, resource)
AH-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result)
PM->>AUD : Log(reason="User decision (curator)")
PM-->>Caller : Allowed/Denied
end
end
note over PM,ACL : Non-curator path falls back to GlobalACL
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### Permission Manager and Evaluation Pipeline
The PermissionManager coordinates permission checks with explicit priority:
- Frequency cache: memory-only, prefix-matching, expiration-aware.
- Domain-specific callback: deterministic policy evaluation.
- Curator path: user prompt via ask handler; optional cache recording.
- Non-curator path: global ACL lookup; default deny if no rule.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QCache["Query UserFrequencyCache"]
QCache --> CacheHit{"Cache Hit?"}
CacheHit --> |Yes| LogCache["AuditLog('Frequency cache')"] --> ReturnCache["Return Allowed/Denied"]
CacheHit --> |No| EvalCB["Evaluate IPermissionCallback"]
EvalCB --> CBResult{"Allowed/Denied/AskUser"}
CBResult --> |Allowed| LogCB["AuditLog('Callback')"] --> ReturnAllowed["Return Allowed"]
CBResult --> |Denied| LogCBDenied["AuditLog('Callback')"] --> ReturnDenied["Return Denied"]
CBResult --> |AskUser| IsCurator{"Is Curator?"}
IsCurator --> |Yes| AskUser["AskPermissionResult via IPermissionAskHandler"]
AskUser --> RecordCache["Record in UserFrequencyCache"]
RecordCache --> LogAsk["AuditLog('User decision (curator)')"]
LogAsk --> ReturnAsk["Return Allowed/Denied"]
IsCurator --> |No| QueryACL["GlobalACL.Query(type, resource)"]
QueryACL --> ACLResult{"Result?"}
ACLResult --> |Yes| LogACL["AuditLog('Global ACL')"] --> ReturnACL["Return Allowed/Denied"]
ACLResult --> |No| LogDefault["AuditLog('No matching rule, default deny')"] --> ReturnDefault["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:231-235](file://src/SiliconLife.Core/Security/AuditLogger.cs#L231-L235)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### Global ACL
The GlobalACL maintains a shared, persisted rule table keyed by permission type and resource prefix. Rules are evaluated in order; first match wins. Persistence is optional via IStorage.

```mermaid
classDiagram
class AclRule {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+string Description
}
class GlobalACL {
-AclRule[] _rules
-IStorage _storage
+int RuleCount
+Query(permissionType, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(permissionType, resourcePrefix) int
+GetAllRules() AclRule[]
-SaveToStorage() void
-LoadFromStorage() void
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### User Frequency Cache
The UserFrequencyCache stores high-frequency user decisions with expiration. It uses prefix matching for resource paths and cleans up expired entries automatically.

```mermaid
classDiagram
class CachedPermission {
+PermissionType PermissionType
+string ResourcePrefix
+PermissionResult Result
+DateTime CreatedAt
+DateTime ExpiresAt
+bool IsExpired
}
class UserFrequencyCache {
-CachedPermission[] _cache
-TimeSpan _expiration
+int Count
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
+Remove(type, resourcePrefix) bool
+Clear() void
+GetAll() CachedPermission[]
-CleanExpired() void
}
UserFrequencyCache --> CachedPermission : "stores"
```

**Diagram sources**
- [UserFrequencyCache.cs:19-47](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L19-L47)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### Default Permission Callback
The DefaultPermissionCallback provides baseline policies:
- Network: whitelist/blacklist, loopback/private ranges, ask-user for unlisted domains.
- Command-line: OS-specific allowlists/denylists; multi-command splitting.
- File access: dangerous extensions, system directories, user directories, per-being Temp allowance.

```mermaid
flowchart TD
StartCB(["Evaluate(callerId, type, resource)"]) --> Net{"NetworkAccess?"}
Net --> |Yes| NetEval["EvaluateNetwork(host)"]
NetEval --> NetRes{"Allowed/Denied/AskUser"}
NetRes --> ReturnNet["Return Decision"]
StartCB --> Cmd{"CommandLine?"}
Cmd --> |Yes| CmdEval["EvaluateCommandLine(cmd)"]
CmdEval --> CmdRes{"Allowed/Denied/AskUser"}
CmdRes --> ReturnCmd["Return Decision"]
StartCB --> FA{"FileAccess?"}
FA --> |Yes| FAEval["EvaluateFileAccess(path)"]
FAEval --> FARes{"Allowed/Denied/AskUser"}
FARes --> ReturnFA["Return Decision"]
StartCB --> Other["Other types -> AskUser or Allowed"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

**Section sources**
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### Permissioned Stream Factory and Executors
The PermissionedStreamFactory ensures all file IO goes through permission checks. It integrates with the permission manager for file access decisions. Executors provide a security boundary for network, command, and disk operations.

```mermaid
sequenceDiagram
participant Plugin as "Plugin"
participant PSF as "PermissionedStreamFactory"
participant PM as "PermissionManager"
participant FS as "FileStream"
Plugin->>PSF : CreateReadStream(path) / CreateWriteStream(path, append)
PSF->>PSF : Normalize path
PSF->>PM : CheckPermission(FileAccess, path)
alt Allowed
PM-->>PSF : Allowed
PSF->>FS : Open FileStream
PSF-->>Plugin : PermissionedStream
else Denied
PM-->>PSF : Denied
PSF-->>Plugin : null
end
```

**Diagram sources**
- [PermissionedStreamFactory.cs:351-429](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L429)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)

### Security Scanner for Compiled Code
The SecurityScanner performs static analysis on source code and referenced assemblies to detect dangerous patterns and disallow unauthorized references.

```mermaid
flowchart TD
StartScan(["Scan(sourceCode)"]) --> Iterate["Iterate banned patterns"]
Iterate --> Match{"Pattern matched?"}
Match --> |Yes| AddViolation["Add violation + severity"] --> NextPattern["Next pattern"]
Match --> |No| NextPattern
NextPattern --> DonePatterns{"Done?"}
DonePatterns --> |No| Iterate
DonePatterns --> |Yes| Assemblies["Validate referenced assemblies"]
Assemblies --> Allowed{"All allowed?"}
Allowed --> |Yes| Pass["Return Passed=true, violations=[], worstSeverity='none'"]
Allowed --> |No| Fail["Return Passed=false, violations with severities"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### Token Usage Audit
Token usage is tracked and queryable for billing, quotas, and auditing. The TokenUsageAuditManager persists records to time-indexed storage, and the TokenAuditTool provides CLI-like queries and summaries.

```mermaid
sequenceDiagram
participant Agent as "Agent"
participant TUAM as "TokenUsageAuditManager"
participant TS as "ITimeStorage"
Agent->>TUAM : Record(TokenUsageRecord)
TUAM->>TS : Write(storageKey, timestamp, data)
TS-->>TUAM : Ack
TUAM-->>Agent : Done
Agent->>TUAM : QuerySummary(Query)
TUAM->>TS : Query(storageKey, range)
TS-->>TUAM : Entries
TUAM-->>Agent : Summary
```

**Diagram sources**
- [TokenUsageAuditManager.cs:43-124](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L124)
- [TokenAuditTool.cs:96-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L246)

**Section sources**
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)
- [TokenAuditTool.cs:26-398](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L398)

## Dependency Analysis
The permission system exhibits low coupling and high cohesion:
- PermissionManager depends on UserFrequencyCache, IPermissionCallback, GlobalACL, and AuditLogger.
- DefaultPermissionCallback encapsulates policy logic without leaking into higher layers.
- PermissionedStreamFactory depends on PermissionManager for file access decisions.
- SecurityScanner is independent and can be invoked prior to dynamic compilation.
- TokenUsageAuditManager is orthogonal to permission decisions but shares the time storage infrastructure.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> ACL["GlobalACL"]
PM --> AUD["AuditLogger"]
PSF["PermissionedStreamFactory"] --> PM
SS["SecurityScanner"] -.-> PM
TUAM["TokenUsageAuditManager"] --> AUD
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [TokenUsageAuditManager.cs:28-187](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L187)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations for high-frequency resources.
- Global ACL uses linear scan over rules; keep rule counts reasonable and leverage prefix specificity to minimize comparisons.
- Audit logging is asynchronous via ServiceLocator injection; ensure persistent storage is configured appropriately.
- Executors use bounded queues and timeouts to prevent resource exhaustion.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Verify UserFrequencyCache entries for the resource prefix.
  - Check IPermissionCallback result and reason.
  - Review GlobalACL rules for overlapping prefixes.
- Curator cannot approve:
  - Confirm IPermissionAskHandler availability and localization.
  - Ensure AskPermissionResult.AddToCache is set if frequent reuse is desired.
- File IO fails:
  - Confirm path normalization and SafePath usage.
  - Verify DefaultPermissionCallback file access rules for the target directory.
- Dynamic compilation blocked:
  - Inspect SecurityScanner violations and allowed assembly list.
  - Ensure no forbidden patterns or unauthorized references.
- Token usage not recorded:
  - Verify ITimeStorage configuration and TokenUsageAuditManager initialization.
  - Check query ranges and filters.

**Section sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)
- [PermissionedStreamFactory.cs:351-429](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L429)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [TokenUsageAuditManager.cs:43-73](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L73)

## Conclusion
Silicon Life Collective’s security model centers on a layered permission pipeline, strong execution boundaries, and comprehensive auditing. The combination of user-driven frequency caching, domain-specific callbacks, and a shared global ACL enables flexible yet robust access control. The security scanner and executors mitigate risks from dynamic compilation and IO operations, while token usage auditing supports operational oversight and cost control.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Types and Results
- PermissionType enumerates supported operation categories.
- PermissionResult defines the tri-state outcome of permission checks.

**Section sources**
- [PermissionType.cs:19-36](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L36)
- [PermissionResult.cs:20-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L31)

### Interfaces and Contracts
- IPermissionCallback: domain-specific evaluation hook.
- IPermissionAskHandler: user prompt integration for AskUser decisions.
- AuditLogger: centralized permission decision logging.

**Section sources**
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
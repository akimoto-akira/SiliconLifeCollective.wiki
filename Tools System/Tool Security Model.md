# Tool Security Model

<cite>
**Referenced Files in This Document**
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [PermissionTool.cs](file://src/SiliconLife.Common/Tools/PermissionTool.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs)
- [security.md](file://docs/en/security.md)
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
This document describes the tool security model that protects the silicon beings ecosystem. It explains the permission callback system, permission ask handlers, and global ACL enforcement mechanisms. It also covers tool execution contexts, privilege escalation patterns, security boundary enforcement, the permission request workflow, approval processes, audit logging, security scanner integration, code encryption for tool execution, and secure communication patterns. Practical examples show how to implement custom permission handlers, configure security policies, and handle security violations. Finally, it addresses threat modeling, vulnerability assessment, and security monitoring strategies.

## Project Structure
The security model spans several layers:
- Core security abstractions and enforcement (PermissionManager, GlobalACL, AuditLogger, UserFrequencyCache)
- Domain-specific permission callbacks (DefaultPermissionCallback)
- User interaction for AskUser decisions (IMPermissionAskHandler)
- Tools for policy management (PermissionTool)
- Compilation-time and runtime security controls (SecurityScanner, CodeEncryption)
- Documentation and diagrams (security.md)

```mermaid
graph TB
subgraph "Core Security"
PM["PermissionManager"]
ACL["GlobalACL"]
UC["UserFrequencyCache"]
AL["AuditLogger"]
PT["PermissionType"]
PR["PermissionResult"]
end
subgraph "Callbacks and Handlers"
CB["IPermissionCallback<br/>DefaultPermissionCallback"]
AH["IPermissionAskHandler<br/>IMPermissionAskHandler"]
end
subgraph "Tools"
PTOL["PermissionTool"]
end
subgraph "Compilation Security"
SS["SecurityScanner"]
CE["CodeEncryption"]
end
PM --> CB
PM --> AH
PM --> ACL
PM --> UC
PM --> AL
PTOL --> ACL
PTOL --> PM
SS --> CE
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-91](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L91)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [PermissionTool.cs:27-42](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L42)
- [SecurityScanner.cs:44-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L83)
- [CodeEncryption.cs:24-41](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L41)

**Section sources**
- [security.md:1-345](file://docs/en/security.md#L1-L345)

## Core Components
- PermissionManager: Orchestrates permission checks with a three-tier priority (UserFrequencyCache, IPermissionCallback, AskUser via IPermissionAskHandler or GlobalACL for non-curators). Emits audit logs and supports temporary custom callbacks for dynamic compilation.
- GlobalACL: Shared, ordered prefix-matching rule table persisted to storage. Used when callback returns AskUser for non-curators.
- UserFrequencyCache: Per-being, memory-only cache of frequent user decisions (highly allowed or denied) with configurable expiration and prefix matching.
- IPermissionCallback and DefaultPermissionCallback: Pluggable domain-specific rules for network, command line, and file access.
- IPermissionAskHandler and IMPermissionAskHandler: User interaction mechanism for AskUser decisions, including code-based prompts for platforms without interactive UI.
- AuditLogger: Persists permission decisions to time-indexed storage with query capabilities.
- PermissionTool: Curator-only tool to query permissions and manage GlobalACL rules.
- SecurityScanner: Static analysis for dynamically compiled code; validates references and detects dangerous patterns.
- CodeEncryption: AES-256 encryption for storing custom code, keyed by silicon being GUID.

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)
- [GlobalACL.cs:56-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L147)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [PermissionTool.cs:27-96](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L96)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L108)

## Architecture Overview
The system enforces a layered defense-in-depth model:
- All I/O must go through executors.
- Executors enforce permission checks before execution.
- PermissionManager resolves Allowed/Denied/AskUser decisions.
- AskUser is handled by the IM layer for curators; non-curators fall back to GlobalACL.
- AuditLogger persists all decisions.
- Dynamic compilation is secured by compile-time reference control and runtime scanning, with encrypted storage.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Tool->>Exec : "Request resource"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Result"
PM->>AUD : "Log(reason='Frequency cache')"
PM-->>Exec : "Allowed/Denied"
else "No cache"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "Callback Allowed/Denied"
CB-->>PM : "Result"
PM->>AUD : "Log(reason='Callback')"
PM-->>Exec : "Allowed/Denied"
else "Callback AskUser"
PM->>AH : "AskUser(callerId, type, resource)"
AH-->>PM : "AskPermissionResult{Allowed, AddToCache}"
PM->>Cache : "Record(type, resource, result, AddToCache)"
PM->>AUD : "Log(reason='User decision (curator)')"
PM-->>Exec : "Allowed/Denied"
end
end
note over Exec,AUD : "Non-curator path uses GlobalACL if callback returns AskUser"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [security.md:49-137](file://docs/en/security.md#L49-L137)

## Detailed Component Analysis

### PermissionManager
- Responsibilities:
  - Enforce permission decision pipeline with priority tiers.
  - Support custom callbacks for dynamic compilation and revert to default.
  - Integrate with user ask handler for AskUser decisions (curators).
  - Query GlobalACL for non-curators when callback returns AskUser.
  - Emit audit logs with reasons.
- Privilege escalation pattern:
  - Curators bypass AskUser and are effectively Allowed unless overridden.
  - Custom callbacks can be set post-dynamic compilation and reset later.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> QCache["Query UserFrequencyCache"]
QCache --> CacheHit{"Cache hit?"}
CacheHit --> |Yes| LogCache["AuditLog('Frequency cache')"] --> ReturnCache["Return Allowed/Denied"]
CacheHit --> |No| QCallback["Callback.Evaluate(...)"]
QCallback --> CBResult{"Allowed/Denied/AskUser"}
CBResult --> |Allowed| LogCB["AuditLog('Callback')"] --> ReturnAllow["Return Allowed"]
CBResult --> |Denied| LogCBDenied["AuditLog('Callback')"] --> ReturnDeny["Return Denied"]
CBResult --> |AskUser| IsCurator{"IsCurator?"}
IsCurator --> |Yes| AskUser["AskPermissionResult via IPermissionAskHandler"]
AskUser --> RecordCache["Record decision in UserFrequencyCache"]
RecordCache --> LogAsk["AuditLog('User decision (curator)')"] --> ReturnAsk["Return Allowed/Denied"]
IsCurator --> |No| QACL["GlobalACL.Query(...)"]
QACL --> ACLHit{"ACL match?"}
ACLHit --> |Yes| LogACL["AuditLog('Global ACL')"] --> ReturnACL["Return Allowed/Denied"]
ACLHit --> |No| LogDefault["AuditLog('No matching rule, default deny')"] --> ReturnDefault["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:231-235](file://src/SiliconLife.Core/Security/AuditLogger.cs#L231-L235)

**Section sources**
- [PermissionManager.cs:27-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L178)

### DefaultPermissionCallback
- Provides domain-specific rules for:
  - NetworkAccess: Hostname allowlists/blacklists, private/public IP ranges, and special domains.
  - CommandLine: OS-specific allow/deny lists and multi-command splitting.
  - FileAccess: Dangerous extensions, system directories, user directories, and per-being Temp allowance.
- Fallback behavior: Function/Data access allowed; others AskUser.

```mermaid
flowchart TD
EStart(["Evaluate(callerId, type, resource)"])
EStart --> Net{"NetworkAccess?"}
Net --> |Yes| EvalNet["EvaluateNetwork(host)"]
EvalNet --> NetRes{"Allowed/Denied/AskUser"}
NetRes --> ReturnNet["Return"]
EStart --> Cmd{"CommandLine?"}
Cmd --> |Yes| EvalCmd["EvaluateCommandLine(cmd)"]
EvalCmd --> CmdRes{"Allowed/Denied/AskUser"}
CmdRes --> ReturnCmd["Return"]
EStart --> File{"FileAccess?"}
File --> |Yes| EvalFile["EvaluateFileAccess(path)"]
EvalFile --> FileRes{"Allowed/Denied/AskUser"}
FileRes --> ReturnFile["Return"]
EStart --> Other["Other types"]
Other --> Fallback["Allowed or AskUser"]
Fallback --> ReturnOther["Return"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-673](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L673)

**Section sources**
- [DefaultPermissionCallback.cs:25-677](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L677)

### GlobalACL
- Ordered prefix-matching rule table persisted to storage.
- Supports adding/removing rules and listing all rules.
- Query returns first match or null (default deny).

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
}
GlobalACL --> AclRule : "manages"
```

**Diagram sources**
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L147)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

### UserFrequencyCache
- Memory-only cache of user decisions with expiration.
- Prefix-based matching; updates overwrite existing entries for the same (type, prefix).
- Supports removal, clearing, and enumeration.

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
}
UserFrequencyCache --> CachedPermission : "stores"
```

**Diagram sources**
- [UserFrequencyCache.cs:19-47](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L19-L47)
- [UserFrequencyCache.cs:58-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L142)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### IPermissionAskHandler and IMPermissionAskHandler
- IPermissionAskHandler defines the contract for prompting users when permission is AskUser.
- IMPermissionAskHandler generates random 6-digit codes and delegates to an IM provider.

```mermaid
classDiagram
class IPermissionAskHandler {
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
class IMPermissionAskHandler {
-IIMProvider _imProvider
+AskUser(callerId, permissionType, resource) AskPermissionResult
}
IMPermissionAskHandler ..|> IPermissionAskHandler
```

**Diagram sources**
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L48)

**Section sources**
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [IMPermissionAskHandler.cs:24-49](file://src/SiliconLife.Default/Security/IMPermissionAskHandler.cs#L24-L49)

### AuditLogger
- Persists permission decisions to time-indexed storage with timestamped entries.
- Provides query by time range and informational logging.

```mermaid
classDiagram
class AuditEntry {
+IncompleteDate Timestamp
+Guid CallerId
+PermissionType PermissionType
+string Resource
+PermissionResult Result
+string Reason
}
class AuditLogger {
-ITimeStorage _timeStorage
+Log(callerId, permissionType, resource, result, reason) void
+Query(range) AuditEntry[]
}
AuditLogger --> AuditEntry : "writes/reads"
```

**Diagram sources**
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### PermissionTool
- Curator-only tool to:
  - Query permission status for a specific being and resource.
  - Manage GlobalACL rules (list/add/remove).
- Parses permission types and resource prefixes, interacts with PermissionManager and GlobalACL.

```mermaid
sequenceDiagram
participant Curator as "Curator"
participant PT as "PermissionTool"
participant PM as "PermissionManager"
participant ACL as "GlobalACL"
Curator->>PT : "action=query_permission/beign_id/permission_type/resource"
PT->>PM : "EvaluatePermission(...)"
PM-->>PT : "Allowed/Denied/AskUser"
PT-->>Curator : "Status + guidance"
Curator->>PT : "action=manage_acl/acl_action/params"
alt "list_rules"
PT->>ACL : "GetAllRules()"
ACL-->>PT : "Rules"
PT-->>Curator : "List"
else "add_rule"
PT->>ACL : "AddRule(AclRule)"
ACL-->>PT : "OK"
PT-->>Curator : "Success"
else "remove_rule"
PT->>ACL : "RemoveRule(type, prefix)"
ACL-->>PT : "Removed count"
PT-->>Curator : "Success"
end
```

**Diagram sources**
- [PermissionTool.cs:98-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L113)
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-373](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L373)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)

**Section sources**
- [PermissionTool.cs:27-375](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L27-L375)

### SecurityScanner and CodeEncryption
- SecurityScanner:
  - Detects dangerous patterns (direct IO, process invocation, reflection abuse, P/Invoke, unsafe code).
  - Validates referenced assemblies against an allowed whitelist.
- CodeEncryption:
  - AES-256-CBC encryption/decryption keyed by silicon being GUID using PBKDF2.
  - Stores salt and IV with ciphertext; supports string and byte operations.

```mermaid
flowchart TD
CompileStart(["Compile Source"]) --> RefCheck["ValidateReferences(allowed list)"]
RefCheck --> RefOk{"Allowed?"}
RefOk --> |No| Reject["Reject compilation"]
RefOk --> |Yes| Scan["Scan for dangerous patterns"]
Scan --> ScanOk{"Safe?"}
ScanOk --> |No| Reject2["Reject at runtime"]
ScanOk --> |Yes| Load["Load and run"]
Load --> Persist["Persist encrypted code (optional)"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache (memory-only cache)
  - IPermissionCallback (domain rules)
  - IPermissionAskHandler (AskUser for curators)
  - GlobalACL (AskUser for non-curators)
  - AuditLogger (logging)
- DefaultPermissionCallback depends on:
  - PermissionType and PermissionResult enums
  - OS-specific checks and path normalization
- PermissionTool depends on:
  - ServiceLocator to obtain PermissionManager and GlobalACL
  - PermissionManager.EvaluatePermission for pre-checks
- SecurityScanner and CodeEncryption are orthogonal to the permission pipeline but protect dynamic compilation and persisted code.

```mermaid
graph LR
PM["PermissionManager"] --> UC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> ACL["GlobalACL"]
PM --> AL["AuditLogger"]
PTOL["PermissionTool"] --> PM
PTOL --> ACL
SS["SecurityScanner"] -.-> CE["CodeEncryption"]
```

**Diagram sources**
- [PermissionManager.cs:30-35](file://src/SiliconLife.Core/Security/PermissionManager.cs#L30-L35)
- [PermissionTool.cs:159-163](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L159-L163)
- [SecurityScanner.cs:44-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L83)
- [CodeEncryption.cs:24-41](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L41)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionTool.cs:98-113](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L98-L113)

## Performance Considerations
- UserFrequencyCache reduces repeated prompts for frequently accessed resources; prefix matching avoids full scans.
- GlobalACL uses ordered list traversal; keep rule counts reasonable and leverage prefix specificity to minimize comparisons.
- PermissionManager’s priority chain short-circuits on cache hits and explicit callback results.
- Executors isolate I/O operations and enforce timeouts to avoid cascading delays.
- Encryption/decryption costs are amortized; avoid unnecessary re-encryption and reuse keys derived from GUIDs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission returns AskUser unexpectedly:
  - Verify UserFrequencyCache entries for the resource prefix.
  - Check IPermissionCallback rules for the resource.
  - Confirm caller is curator; non-curators rely on GlobalACL.
- Denied due to GlobalACL:
  - Use PermissionTool to list and adjust rules.
  - Ensure rule ordering favors intended outcomes.
- Audit logs missing:
  - Confirm AuditLogger persistence backend is configured.
  - Check query ranges and timestamps.
- Dynamic compilation rejected:
  - Review SecurityScanner violations and allowed assembly list.
  - Ensure code does not reference forbidden namespaces/types/methods.
- Decryption failures:
  - Verify correct GUID is used for key derivation.
  - Confirm encrypted data format includes salt and IV.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:119-147](file://src/SiliconLife.Core/Security/GlobalACL.cs#L119-L147)
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L129-L162)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

## Conclusion
The silicon beings ecosystem employs a robust, layered security model centered on executors, a private per-being PermissionManager, and shared GlobalACL. Domain-specific callbacks and user-driven frequency caching minimize friction while preserving safety. Dynamic compilation is secured through compile-time reference control and runtime scanning, with encrypted storage. Comprehensive audit logging enables monitoring and forensics. Together, these mechanisms enforce strong security boundaries, support privilege escalation for curators, and provide practical tools for policy management and incident response.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Types and Results
- PermissionType enumerates network, command line, file access, function invocation, and data access.
- PermissionResult indicates Allowed, Denied, or AskUser.

**Section sources**
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Implementing a Custom Permission Handler
Steps:
- Implement IPermissionCallback.Evaluate to return Allowed/Denied/AskUser based on resource and callerId.
- Optionally implement IPermissionAskHandler.AskUser for AskUser decisions.
- Instantiate PermissionManager with your callback and ask handler.
- Use PermissionManager.CheckPermission to gate tool execution.

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [PermissionManager.cs:78-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L78-L92)

### Configuring Security Policies
- Use PermissionTool to:
  - Query permission status for a being and resource.
  - List, add, or remove GlobalACL rules.
- Adjust UserFrequencyCache behavior by enabling user caching during AskUser prompts.

**Section sources**
- [PermissionTool.cs:115-209](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L115-L209)
- [PermissionTool.cs:213-373](file://src/SiliconLife.Common/Tools/PermissionTool.cs#L213-L373)
- [UserFrequencyCache.cs:86-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L86-L115)

### Handling Security Violations
- For dynamic compilation:
  - Review SecurityScanner violations and update allowed references.
  - Fall back to default implementation on rejection.
- For runtime operations:
  - Enforce executor timeouts and isolation.
  - Audit and alert on repeated Denied or AskUser outcomes.

**Section sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [PermissionManager.cs:114-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L114-L178)

### Threat Modeling and Monitoring
- Threats:
  - Unauthorized I/O via tools bypassing executors.
  - Privilege escalation by malicious curators.
  - Data exposure through insecure dynamic code storage.
  - Replay attacks in code-based prompts.
- Mitigations:
  - Enforce executors for all I/O.
  - Curator-only policy management and tool access.
  - AES-256 encryption for persisted code.
  - Random single-use codes for prompts.
- Monitoring:
  - Query AuditLogger for time ranges.
  - Track token usage anomalies via TokenUsageAuditManager.
  - Observe GlobalACL and frequency cache trends.

**Section sources**
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L129-L162)
- [security.md:298-307](file://docs/en/security.md#L298-L307)
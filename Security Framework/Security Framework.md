# Security Framework

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [security.md](file://docs/en/security.md)
- [permission-system.md](file://docs/en/permission-system.md)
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
This document describes the comprehensive security framework of Silicon Life Collective, focusing on the permission and access control system. It explains the Global Access Control List (GlobalACL), permission callback chains, and user frequency caching mechanisms. It also covers the permission manager architecture, permission types, decision-making processes, audit logging, security sandboxing, and safe execution patterns for plugins and tools. Forbidden operations are addressed with explicit restrictions for file I/O, network access, process execution, and reflection/interop security. The security scanner implementation, code encryption, and dynamic compilation safety measures are documented alongside security best practices, threat modeling, and incident response procedures.

## Project Structure
The security framework spans several core namespaces:
- Security: permission model, ACL, frequency cache, audit logging
- Executors: secure stream factory and safe path utilities
- Compilation: Roslyn-based compilation, security scanner, code encryption
- App: interactive permission ask handler via IM
- Docs: high-level security and permission system design

```mermaid
graph TB
subgraph "Security"
PM["PermissionManager"]
ACL["GlobalACL"]
Freq["UserFrequencyCache"]
Audit["AuditLogger"]
Callback["IPermissionCallback<br/>DefaultPermissionCallback"]
end
subgraph "Executors"
PSF["PermissionedStreamFactory"]
SafePath["SafePath"]
end
subgraph "Compilation"
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
DCE["DynamicCompilationExecutor"]
end
subgraph "App"
IM["IMPermissionAskHandler"]
end
PM --> Freq
PM --> Callback
PM --> ACL
PM --> IM
PM --> Audit
PSF --> PM
SafePath --> PM
DCE --> CC
DCE --> SS
DCE --> CE
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [GlobalACL.cs:56-88](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L88)
- [UserFrequencyCache.cs:58-80](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L80)
- [AuditLogger.cs:63-83](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L83)
- [DefaultPermissionCallback.cs:25-39](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L39)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [CompilationCore.cs:25-35](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L35)
- [SecurityScanner.cs:44-51](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L51)
- [CodeEncryption.cs:24-31](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L31)
- [DynamicCompilationExecutor.cs:56-73](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L73)

**Section sources**
- [security.md:1-200](file://docs/en/security.md#L1-L200)

## Core Components
- PermissionManager: per-being permission decision engine with three-tier evaluation and audit logging.
- IPermissionCallback and DefaultPermissionCallback: domain-specific permission rules for network, command-line, and file access.
- GlobalACL: shared, curated rule table persisted to storage.
- UserFrequencyCache: per-being, memory-only cache for high-frequency decisions.
- AuditLogger: persistent audit trail for all decisions.
- PermissionedStreamFactory and SafePath: secure file I/O and path utilities.
- IMPermissionAskHandler: interactive user prompt for AskUser decisions.
- CompilationCore, SecurityScanner, CodeEncryption, DynamicCompilationExecutor: secure dynamic compilation pipeline.

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L71)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [UserFrequencyCache.cs:58-103](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L103)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [DynamicCompilationExecutor.cs:56-80](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L80)

## Architecture Overview
The permission system follows a layered defense-in-depth model. All I/O operations must traverse executors, which enforce permission checks against the private PermissionManager of each silicon being. The PermissionManager evaluates decisions in priority order: frequency cache, callback, and finally curator vs. GlobalACL branching.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Cur as "Curator?"
participant ACL as "GlobalACL"
participant Audit as "AuditLogger"
Tool->>Exec : "Request resource"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "Allowed/Denied"
PM->>Audit : "Log decision"
PM-->>Exec : "Allowed/Denied"
else "No cache"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "CB returns Allowed/Denied"
CB-->>PM : "Result"
PM->>Audit : "Log decision"
PM-->>Exec : "Allowed/Denied"
else "CB returns AskUser"
PM->>Cur : "IsCurator?"
alt "Curator"
PM->>PM : "AskUser via IM"
PM->>Cache : "Record decision (opt-in)"
PM->>Audit : "Log decision"
PM-->>Exec : "Allowed/Denied"
else "Non-curator"
PM->>ACL : "Query(type, resource)"
alt "ACL match"
ACL-->>PM : "Allowed/Denied"
PM->>Audit : "Log decision"
PM-->>Exec : "Allowed/Denied"
else "No match"
PM->>Audit : "Log default deny"
PM-->>Exec : "Denied"
end
end
end
end
Exec-->>Tool : "Proceed or block"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IMPermissionAskHandler.cs:41-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L41-L47)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [security.md:49-95](file://docs/en/security.md#L49-L95)
- [permission-system.md:27-58](file://docs/en/permission-system.md#L27-L58)

## Detailed Component Analysis

### Permission Manager
- Responsibilities: orchestrates permission decisions, manages per-being state, logs audits, and coordinates AskUser flows.
- Evaluation order: frequency cache, callback, then curator vs. GlobalACL branching.
- Extensible: supports custom callbacks and ask handlers.

```mermaid
classDiagram
class PermissionManager {
-SiliconBeingBase _owner
-UserFrequencyCache _frequencyCache
-GlobalACL _globalAcl
-IPermissionCallback _callback
-IPermissionAskHandler _askHandler
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
+SetCustomCallback(callback) void
+ResetCallback() void
+OwnerId Guid
+IsCurator bool
}
class UserFrequencyCache {
-CachedPermission[] _cache
-TimeSpan _expiration
+Record(type, resource, result, addToCache, customExpiration) void
+Query(type, resource) PermissionResult?
}
class GlobalACL {
-AclRule[] _rules
+Query(type, resource) PermissionResult?
+AddRule(rule) void
+RemoveRule(type, prefix) int
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
+Query(range) AuditEntry[]
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> IPermissionCallback : "evaluates"
PermissionManager --> AuditLogger : "logs"
```

**Diagram sources**
- [PermissionManager.cs:27-120](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L120)
- [UserFrequencyCache.cs:58-103](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L103)
- [GlobalACL.cs:56-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L113)
- [AuditLogger.cs:63-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L122)

**Section sources**
- [PermissionManager.cs:127-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L225)

### Permission Types and Results
- PermissionType enumerates network, command-line, file access, function invocation, data access, and tool actions.
- PermissionResult supports Allowed, Denied, and AskUser outcomes.

**Section sources**
- [PermissionType.cs:19-38](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L38)
- [PermissionResult.cs:20-30](file://src/SiliconLife.Core/Security/PermissionResult.cs#L20-L30)

### Default Permission Callback
- Network: whitelist/blacklist, loopback/private IP ranges, ask-user for unknown domains.
- Command-line: OS-aware allowlists/denylists; multi-command splitting and evaluation.
- File access: deny dangerous extensions, protect system directories, allow user/public folders, and per-being Temp.

**Section sources**
- [DefaultPermissionCallback.cs:44-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L688)

### Global ACL
- Shared rule table persisted to storage, curated by Silicon Curator.
- Prefix-based matching; first match wins; supports adding/removing rules.

**Section sources**
- [GlobalACL.cs:56-142](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L142)

### User Frequency Cache
- Two lists: HighAllow and HighDeny; HighDeny takes precedence.
- Memory-only cache with configurable expiration; opt-in recording on AskUser resolution.

**Section sources**
- [UserFrequencyCache.cs:58-103](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L103)

### Audit Logging
- Persistent audit entries with timestamp, caller, type, resource, result, and reason.
- Optional time-indexed storage for querying and trend analysis.

**Section sources**
- [AuditLogger.cs:63-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L162)

### Secure File I/O and Path Utilities
- PermissionedStreamFactory: enforces permission checks before opening file streams.
- SafePath: emulates System.IO.Path with integrated permission checks for all path operations.

**Section sources**
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

### Interactive Permission Prompt
- IMPermissionAskHandler generates random allow/deny codes and defers to IIMProvider for user interaction.

**Section sources**
- [IMPermissionAskHandler.cs:24-47](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L47)

### Dynamic Compilation Security Pipeline
- CompilationCore: Roslyn-based in-memory compilation with minimal references.
- SecurityScanner: static pattern scanning and allowed assembly validation.
- CodeEncryption: AES-256-CBC with PBKDF2-derived keys for stored compiled code.
- DynamicCompilationExecutor: orchestrates compilation, security scanning, and optional encryption.

```mermaid
flowchart TD
Start(["Source Code"]) --> Scan["SecurityScanner.Scan(source)"]
Scan --> ScanOK{"Passed?"}
ScanOK --> |No| Reject["Reject compilation<br/>Report violations"]
ScanOK --> |Yes| RefCheck["ValidateReferences(references)"]
RefCheck --> RefOK{"All allowed?"}
RefOK --> |No| Reject
RefOK --> |Yes| Compile["CompilationCore.Compile(source)"]
Compile --> CompileOK{"Success?"}
CompileOK --> |No| Reject
CompileOK --> |Yes| Create["CreateInstance(type)"]
Create --> Encrypt["CodeEncryption.Encrypt(bytes, guid)"]
Encrypt --> Store["Persist encrypted code"]
Store --> Done(["Ready"])
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [DynamicCompilationExecutor.cs:56-80](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L80)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicCompilationExecutor.cs:56-80](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L80)

### Tool Execution Flow with Compilation and Security
- ExecuteCodeTool orchestrates compilation, reports security violations and compilation errors, instantiates the compiled type, and executes the Execute method.

**Section sources**
- [ExecuteCodeTool.cs:137-172](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L137-L172)

## Dependency Analysis
The security framework exhibits clear separation of concerns:
- PermissionManager depends on UserFrequencyCache, IPermissionCallback, GlobalACL, and AuditLogger.
- Executors depend on PermissionManager for decisions and PermissionedStreamFactory for I/O.
- Compilation subsystem depends on SecurityScanner and CodeEncryption to ensure safe dynamic code handling.

```mermaid
graph LR
PM["PermissionManager"] --> Freq["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> ACL["GlobalACL"]
PM --> Audit["AuditLogger"]
PSF["PermissionedStreamFactory"] --> PM
DCE["DynamicCompilationExecutor"] --> CC["CompilationCore"]
DCE --> SS["SecurityScanner"]
DCE --> CE["CodeEncryption"]
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [PermissionedStreamFactory.cs:341-386](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L386)
- [DynamicCompilationExecutor.cs:56-80](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L80)

**Section sources**
- [PermissionManager.cs:27-120](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L120)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations for high-frequency resources.
- Executing permission checks on independent threads prevents cross-executor blocking and enables per-executor resource limits.
- Static security scanning occurs during compilation to avoid runtime overhead.
- Encryption/decryption is performed on-demand for stored compiled code, minimizing I/O impact.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly:
  - Verify GlobalACL rules and user frequency cache entries.
  - Confirm DefaultPermissionCallback rules for the requested resource type.
- AskUser prompts appear frequently:
  - Review user cache preferences and expiration settings.
  - Adjust callback rules to increase Allowed outcomes for trusted resources.
- Compilation failures:
  - Inspect SecurityScanner violations and allowed assembly references.
  - Ensure source code complies with allowed patterns and references.
- Encrypted code load failures:
  - Confirm correct GUID and key derivation.
  - Validate stored data format and integrity.

**Section sources**
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

## Conclusion
Silicon Life Collective’s security framework employs a robust, layered approach centered on strict I/O enforcement via executors, a per-being permission manager, and curated global rules. The system balances automation with user control, ensures comprehensive auditability, and safeguards dynamic code execution through static analysis, restricted references, and encryption. These mechanisms collectively mitigate risks associated with file I/O, network access, process execution, and unsafe reflection/interop patterns.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Forbidden Operations and Controls
- File I/O restrictions:
  - All file operations must use PermissionedStreamFactory or SafePath.
  - Dangerous extensions (.pfx, .key, .bat, .sh, .reg) are blocked.
  - System directories and application data are protected; per-being Temp is allowed.
- Network access controls:
  - Network requests must use NetworkExecutor; direct HTTP/sockets are forbidden.
  - Host allowlists/blacklists and ask-user for unknown hosts.
- Process execution limitations:
  - Command-line execution must use CommandLineExecutor; multi-command evaluation applies.
  - OS-specific allowlists/denylists enforced.
- Reflection/interop security:
  - Static scanner bans dynamic assembly loading, reflection abuse, P/Invoke, and unsafe code.
  - Allowed assembly whitelist restricts references to safe libraries.

**Section sources**
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

### Security Best Practices
- Principle of least privilege: grant only necessary permissions; rely on AskUser sparingly.
- Curator oversight: maintain GlobalACL rules and monitor audit logs.
- Regular review: periodically audit callback rules and cache entries.
- Least privilege for dynamic code: minimize allowed assemblies and disallow unsafe patterns.

[No sources needed since this section provides general guidance]

### Threat Modeling and Incident Response
- Threats:
  - Unauthorized file access, network exfiltration, command injection, reflective attacks, and unsafe dynamic code.
- Mitigations:
  - Strict executors, static scanning, allowed assembly whitelist, and encryption.
- Response:
  - Immediately revoke offending GlobalACL rules, audit logs, and investigate affected beings.
  - Re-derive keys if compromise suspected and re-encrypt stored code.

**Section sources**
- [security.md:146-200](file://docs/en/security.md#L146-L200)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
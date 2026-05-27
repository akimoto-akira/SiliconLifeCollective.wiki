# Security Architecture

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [security.md](file://docs/en/security.md)
- [README.md](file://README.md)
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
This document presents the multi-layered security architecture of Silicon Life Collective. It explains how the system protects against untrusted dynamic code, unsafe plugin behaviors, and risky AI client interactions while maintaining usability and flexibility. The core pillars are:
- Global ACL for shared, prefix-based access rules
- PermissionManager orchestrating a layered decision pipeline
- UserFrequencyCache reducing repeated prompts
- AuditLogger capturing all decisions for compliance and forensics
- SecurityScanner performing static analysis on dynamic code
- Controlled dynamic compilation and loading with encryption and atomic replacement

These mechanisms collectively enforce strict policies, enable safe plugin development, and provide strong safeguards for AI interactions.

## Project Structure
Security-related components are primarily located under:
- src/SiliconLife.Core/Security: Access control and auditing
- src/SiliconLife.Core/Compilation: Dynamic compilation and security scanning
- src/SiliconLife.Common/Security: Default permission callback rules
- docs/en/security.md: High-level security guidance and policies

```mermaid
graph TB
subgraph "Security Core"
PM["PermissionManager"]
ACL["GlobalACL"]
UFC["UserFrequencyCache"]
AUD["AuditLogger"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
end
subgraph "Dynamic Compilation"
SCE["SecurityScanner"]
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
CC["CompilationCore"]
end
subgraph "Defaults"
DPC["DefaultPermissionCallback"]
end
PM --> UFC
PM --> IPCB
PM --> ACL
PM --> IPAH
DCE --> SCE
DCE --> CC
DBL --> CC
DPC --> PM
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CompilationCore.cs:25-33](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L33)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)

**Section sources**
- [security.md:146-174](file://docs/en/security.md#L146-L174)
- [README.md](file://README.md)

## Core Components
- GlobalACL: Shared, prefix-matching rule table persisted to storage. Supports ordered rule evaluation and management.
- PermissionManager: Orchestrates the permission decision pipeline across user frequency cache, domain-specific callback, curator IM handler, and Global ACL.
- UserFrequencyCache: Memory-only cache of frequent user decisions with expiration and prefix matching.
- AuditLogger: Persists permission decisions to time-indexed storage for audit queries.
- SecurityScanner: Static analysis of source code and assembly references to detect dangerous patterns.
- DynamicCompilationExecutor and DynamicBeingLoader: Controlled in-memory compilation with security scanning and encrypted persistence.
- DefaultPermissionCallback: Built-in rules for network, CLI, and file access.

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)

## Architecture Overview
The system enforces a layered permission model with deterministic precedence and comprehensive auditability. The permission decision flow is:

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Cur as "Curator IM Handler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>UFC : Query(type, resource)
alt Hit
UFC-->>PM : Result
PM->>AUD : AuditLog(reason="Frequency cache")
PM-->>Caller : Allowed/Denied
else Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
CB-->>PM : Result
PM->>AUD : AuditLog(reason="Callback")
PM-->>Caller : Allowed/Denied
else AskUser
PM->>Cur : AskUser(callerId, type, resource)
alt Curator
Cur-->>PM : AskPermissionResult
PM->>UFC : Record(type, resource, result)
PM->>AUD : AuditLog(reason="User decision (curator)")
PM-->>Caller : Allowed/Denied
else Non-curator
PM->>ACL : Query(type, resource)
alt Match
ACL-->>PM : Result
PM->>AUD : AuditLog(reason="Global ACL")
PM-->>Caller : Allowed/Denied
else No match
PM->>AUD : AuditLog(reason="No matching rule, default deny")
PM-->>Caller : Denied
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### GlobalACL
- Purpose: Shared, prefix-based access control persisted to storage.
- Behavior: Ordered evaluation; first match wins. Supports add/remove/list rules and persistence via IStorage.
- Implications: Centralized control for network/file/cli domains; immutable to non-curators; immediate effect.

```mermaid
classDiagram
class GlobalACL {
+int RuleCount
+GlobalACL()
+GlobalACL(storage)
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
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [security.md:146-164](file://docs/en/security.md#L146-L164)

### PermissionManager
- Purpose: Orchestrates permission decisions across multiple layers.
- Priority chain:
  1) UserFrequencyCache (memory-only, prefix match)
  2) IPermissionCallback (domain-specific rules)
  3) Curator path: IM ask handler → record decision in cache → audit
  4) Non-curator path: GlobalACL → default deny
- Additional capability: EvaluatePermission for read-only pre-checks without prompting.

```mermaid
flowchart TD
Start(["CheckPermission"]) --> Q1["Query UserFrequencyCache"]
Q1 --> Hit{"Cache hit?"}
Hit --> |Yes| Log1["AuditLog('Frequency cache')"] --> Return1["Return Allowed/Denied"]
Hit --> |No| Q2["Callback.Evaluate(...)"]
Q2 --> Ask{"Result == AskUser?"}
Ask --> |No| Log2["AuditLog('Callback')"] --> Return2["Return Allowed/Denied"]
Ask --> |Yes| Cur{"IsCurator?"}
Cur --> |Yes| AskUser["IPermissionAskHandler.AskUser(...)"]
AskUser --> Record["Record decision in UserFrequencyCache"]
Record --> Log3["AuditLog('User decision (curator)')"] --> Return3["Return Allowed/Denied"]
Cur --> |No| Q3["GlobalACL.Query(...)"]
Q3 --> Found{"Result found?"}
Found --> |Yes| Log4["AuditLog('Global ACL')"] --> Return4["Return Allowed/Denied"]
Found --> |No| Log5["AuditLog('No matching rule, default deny')"] --> Return5["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [security.md:167-174](file://docs/en/security.md#L167-L174)

### UserFrequencyCache
- Purpose: Reduce repeated prompts by caching frequent user decisions.
- Behavior: Stores CachedPermission entries with expiration; prefix-based lookup; automatic cleanup of expired entries.
- Impact: Improves UX and reduces friction for repeatable operations.

```mermaid
classDiagram
class UserFrequencyCache {
+int Count
+UserFrequencyCache(expiration?)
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
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

**Section sources**
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [security.md:167-174](file://docs/en/security.md#L167-L174)

### AuditLogger
- Purpose: Persist permission decisions to time-indexed storage for auditability.
- Behavior: Writes AuditEntryData keyed by timestamp; supports querying by time range; logs human-readable entries.

```mermaid
classDiagram
class AuditLogger {
+AuditLogger()
+AuditLogger(timeStorage)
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
AuditLogger --> AuditEntry : "persists"
```

**Diagram sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### DefaultPermissionCallback
- Purpose: Provide sensible defaults for network, CLI, and file access.
- Examples of covered areas:
  - Network: allow-list/block-list of hosts, private IP ranges, ask-user categories
  - CLI: OS-aware allow/deny lists for commands
  - File: deny dangerous extensions, protect system directories, allow user documents

```mermaid
flowchart TD
A["Evaluate(callerId, type, resource)"] --> Net{"NetworkAccess?"}
Net --> |Yes| EvalNet["EvaluateNetwork(resource)"]
Net --> |No| Cmd{"CommandLine?"}
Cmd --> |Yes| EvalCmd["EvaluateCommandLine(callerId, resource)"]
Cmd --> |No| File{"FileAccess?"}
File --> |Yes| EvalFile["EvaluateFileAccess(callerId, resource)"]
File --> |No| Fallback["Other types -> AskUser"]
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

**Section sources**
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)

### SecurityScanner
- Purpose: Static analysis of dynamic code and assembly references.
- Detection:
  - Banned patterns: direct IO, process invocation, network primitives, reflection abuse, unsafe code, P/Invoke, AppDomain/thread abort
  - Assembly reference validation: only allowed assemblies are accepted
- Outcome: Blocks compilation and loading attempts early.

```mermaid
flowchart TD
S["Scan(sourceCode)"] --> P["Match banned patterns"]
P --> Any{"Any violations?"}
Any --> |Yes| Fail["Return Passed=false, violations"]
Any --> |No| Ref["Validate referenced assemblies"]
Ref --> Allowed{"All allowed?"}
Allowed --> |No| Fail2["Return Passed=false, unauthorized list"]
Allowed --> |Yes| Ok["Return Passed=true"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [security.md:224-267](file://docs/en/security.md#L224-L267)

### Dynamic Compilation and Loading
- DynamicCompilationExecutor:
  - Pre-compilation security scan and reference validation
  - Delegates to CompilationCore for Roslyn compilation
  - Produces a CompilationResult with optional security result
- DynamicBeingLoader:
  - Loads, decrypts, compiles, and instantiates custom silicon beings
  - Validates references and persists encrypted code
  - Supports preview compilation and permission callback loading
- CompilationCore:
  - Low-level Roslyn compilation without security scanning
  - Used by both executor and loader

```mermaid
sequenceDiagram
participant UI as "Web UI / Curator"
participant DCE as "DynamicCompilationExecutor"
participant SCE as "SecurityScanner"
participant CC as "CompilationCore"
participant DBL as "DynamicBeingLoader"
UI->>DCE : Compile<TBase>(sourceCode, typeNameHint)
DCE->>SCE : Scan(sourceCode)
alt Pass
DCE->>SCE : ValidateReferences(names)
alt Valid
DCE->>CC : Compile(sourceCode, selector)
CC-->>DCE : CompilationResult
DCE-->>UI : CompilationResult
else Invalid
DCE-->>UI : Failure (unauthorized references)
end
else Fail
DCE-->>UI : Failure (security violations)
end
UI->>DBL : SaveBeingCode(beingId, storage, sourceCode)
DBL->>SCE : Scan(sourceCode)
alt Pass
DBL->>DBL : Encrypt and persist
DBL-->>UI : Success
else Fail
DBL-->>UI : Failure (blocked)
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:25-33](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L33)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CompilationCore.cs:25-33](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L33)
- [security.md:224-267](file://docs/en/security.md#L224-L267)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache (memory-only)
  - IPermissionCallback (domain-specific rules)
  - GlobalACL (shared rules)
  - IPermissionAskHandler (curator IM)
  - AuditLogger (audit trail)
- DynamicCompilationExecutor depends on:
  - SecurityScanner (pre-compilation checks)
  - CompilationCore (Roslyn compilation)
- DynamicBeingLoader depends on:
  - CompilationCore (no security scan)
  - SecurityScanner (validation before persistence)
  - CodeEncryption (AES-256, PBKDF2-derived keys)
  - BeingCodeFileManager (file persistence)

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> ACL["GlobalACL"]
PM --> AH["IPermissionAskHandler"]
PM --> AUD["AuditLogger"]
DCE["DynamicCompilationExecutor"] --> SCE["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> CC
DBL --> SCE
DBL --> ENC["CodeEncryption"]
DBL --> BCM["BeingCodeFileManager"]
```

**Diagram sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CompilationCore.cs:25-33](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L33)

**Section sources**
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)

## Performance Considerations
- UserFrequencyCache reduces repeated prompts and minimizes IM overhead for frequent operations.
- PermissionManager’s decision pipeline short-circuits on cache hits and explicit callback decisions.
- SecurityScanner runs before compilation to fail fast and avoid expensive Roslyn work.
- DynamicCompilationExecutor validates references early to prevent unnecessary compilation attempts.
- AuditLogger writes asynchronously via ITimeStorage to avoid blocking permission checks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Permission denied unexpectedly
  - Check UserFrequencyCache for stale entries; clear or adjust cache duration.
  - Verify IPermissionCallback rules for the requested resource.
  - Inspect GlobalACL for matching prefixes.
  - Review AuditLogger entries for reasons.
- Security scan failures
  - Review reported violations and adjust code to avoid banned patterns.
  - Ensure only allowed assemblies are referenced.
- Dynamic compilation errors
  - Validate assembly references against allowed list.
  - Confirm base type constraints (inherits from expected base).
  - Check encryption key derivation and persisted code integrity.
- Curator vs non-curator behavior
  - Curators receive IM prompts; non-curators are bound by GlobalACL.

**Section sources**
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)

## Conclusion
Silicon Life Collective’s security architecture balances strong protection with practical usability. The layered permission pipeline, combined with static analysis, encrypted persistence, and comprehensive auditing, ensures that dynamic code and plugin interactions remain safe. The system’s design encourages secure plugin development, provides clear enforcement boundaries, and offers robust audit trails for compliance and incident response.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Permission Configuration Examples
- Network allow-list: Permit specific domains and services.
- CLI allow-list: Allow read-only diagnostic commands per OS.
- File access: Permit user documents and disallow system directories.
- Global ACL rules: Define shared prefixes for network/file/cli domains.

**Section sources**
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [security.md:146-164](file://docs/en/security.md#L146-L164)

### Security Policy Enforcement
- Compile-time reference control: Only allowed assemblies are accepted.
- Runtime static analysis: Detects dangerous patterns post-compilation.
- Encrypted storage: AES-256 with PBKDF2-derived keys; atomic replacement.
- Inheritance constraints: Enforce base class requirements at compile/type level.

**Section sources**
- [security.md:224-267](file://docs/en/security.md#L224-L267)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)

### Threat Mitigation Strategies
- Multi-layer defense: Reference control + static analysis.
- Immutable shared controls: Global ACL managed by curators only.
- Reduced prompts: UserFrequencyCache for high-frequency decisions.
- Auditability: Time-indexed logs for forensics and compliance.
- Isolation: Separate channels for permission callbacks and beings.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### Secure Plugin Development and Deployment Guidance
- Avoid banned patterns: No direct IO, process invocation, network primitives, reflection abuse, unsafe code, P/Invoke.
- Use allowed APIs: Tools and executors for file, network, and CLI operations.
- Keep references minimal: Only allowed assemblies.
- Validate before saving: Use preview modes to test compilation and security scan.
- Manage permissions: Use permission callbacks for domain-specific rules; rely on Global ACL for shared controls.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:175-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L175-L232)
- [DynamicBeingLoader.cs:309-338](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L309-L338)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)
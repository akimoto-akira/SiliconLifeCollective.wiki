# Plugin Security Model

<cite>
**Referenced Files in This Document**
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [07-ForbiddenFileIO/Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork/Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [09-ForbiddenProcess/Plugin.cs](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [13-CapabilityNetwork/Plugin.cs](file://PluginDemo/13-CapabilityNetwork/Plugin.cs)
- [14-CapabilityFileIO/Plugin.cs](file://PluginDemo/14-CapabilityFileIO/Plugin.cs)
- [15-CapabilityProcess/Plugin.cs](file://PluginDemo/15-CapabilityProcess/Plugin.cs)
- [16-CapabilityAI/Plugin.cs](file://PluginDemo/16-CapabilityAI/Plugin.cs)
- [04-SafeSystemIO/Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction
This document explains the multi-layered security model for plugins, covering:
- Assembly isolation and static code scanning to detect forbidden operations
- Capability-based permissions that relax scan rules when explicitly declared
- Runtime permission checks with a priority chain (frequency cache, callback, user prompt or ACL)
- Audit logging for all permission decisions
- Examples from PluginDemo showing violations and correct patterns
- Sandboxing guidance, resource limits, and best practices for plugin developers

The goal is to help plugin authors write secure, auditable, and maintainable plugins while understanding how the host enforces boundaries.

## Project Structure
At a high level, security spans two phases:
- Build-time/static analysis: The scanner inspects plugin assemblies for dangerous patterns and disallowed references.
- Runtime enforcement: PermissionManager orchestrates access control using callbacks, user prompts, and global ACLs, with audit logging.

```mermaid
graph TB
subgraph "Static Security"
SS["SecurityScanner<br/>BannedPatterns + AllowedAssemblyNames"]
end
subgraph "Runtime Security"
PM["PermissionManager<br/>CheckPermission / EvaluatePermission"]
CB["IPermissionCallback<br/>Domain-specific rules"]
AH["IPermissionAskHandler<br/>User prompts"]
ACL["GlobalACL<br/>Prefix-matching rules"]
AUD["AuditLogger<br/>Time-indexed persistence"]
end
PL["PluginLoader / Host"] --> SS
SS --> PL
PL --> PM
PM --> CB
PM --> AH
PM --> ACL
PM --> AUD
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Core Components
- PermissionManager: Central runtime decision engine with a strict priority chain and audit logging.
- GlobalACL: Prefix-matching allow/deny rules persisted across sessions.
- IPermissionCallback: Domain-specific policy evaluator returning Allowed/Denied/AskUser.
- IPermissionAskHandler: User-facing prompt mechanism for AskUser decisions.
- AuditLogger: Time-indexed persistence and query of permission decisions.
- SecurityScanner: Static analyzer detecting forbidden patterns and validating assembly references.

Key behaviors:
- Frequency cache short-circuits repeated decisions.
- Curator vs non-curator branching determines whether to ask the user or consult GlobalACL.
- Default deny if no rule matches.

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Architecture Overview
The security model combines static and dynamic controls:

```mermaid
sequenceDiagram
participant Dev as "Plugin Developer"
participant Loader as "PluginLoader"
participant Scanner as "SecurityScanner"
participant PM as "PermissionManager"
participant CB as "IPermissionCallback"
participant AH as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Dev->>Loader : Build plugin with capabilities
Loader->>Scanner : Scan assembly (patterns + refs)
Scanner-->>Loader : Pass/Fail + violations
Loader-->>Dev : Reject if violations without capability exemptions
Note over Loader,PM : At runtime
PM->>PM : Check frequency cache
alt Cache hit
PM-->>PM : Return cached result
else No cache hit
PM->>CB : Evaluate(callerId, type, resource)
alt Callback returns Allow/Deny
PM-->>PM : Record audit and return
else Callback returns AskUser or no callback
alt IsCurator
PM->>AH : AskUser(...)
AH-->>PM : Decision (+ cache options)
PM-->>PM : Record audit and return
else Non-curator
PM->>ACL : Query(type, resource)
ACL-->>PM : Allow/Deny or null
PM-->>PM : Default deny if null; record audit
end
end
end
```

**Diagram sources**
- [SecurityScanner.cs:118-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L182)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### Permission Manager and Decision Flow
- Priority chain:
  1) Frequency cache (fast path)
  2) IPermissionCallback (domain rules)
  3) If AskUser or no callback:
     - Curator: IPermissionAskHandler (user prompt)
     - Non-curator: GlobalACL prefix match
  4) Default deny
- Evaluation-only mode: EvaluatePermission returns Allowed/Denied/AskUser without prompting.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> Cache["Query frequency cache"]
Cache --> Hit{"Cache hit?"}
Hit --> |Yes| AuditCache["AuditLog(cached)"] --> ReturnCache["Return cached result"]
Hit --> |No| EvalCB["Invoke IPermissionCallback.Evaluate"]
EvalCB --> CBResult{"Allowed/Denied?"}
CBResult --> |Yes| AuditCB["AuditLog(callback)"] --> ReturnCB["Return callback result"]
CBResult --> |No or AskUser| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> CachePref["Record to frequency cache (optional)"]
CachePref --> AuditAsk["AuditLog(user decision)"] --> ReturnAsk["Return user decision"]
Branch --> |No| ACLQ["GlobalACL.Query(type, resource)"]
ACLQ --> ACLRes{"Match found?"}
ACLRes --> |Yes| AuditACL["AuditLog(acl)"] --> ReturnACL["Return ACL result"]
ACLRes --> |No| Deny["Default deny"] --> AuditDeny["AuditLog(default deny)"] --> ReturnDeny["Return Denied"]
```

**Diagram sources**
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### Static Security Scanner
- Banned patterns include direct file IO, process invocation, network classes, reflection abuse, unsafe code, P/Invoke, and AppDomain/thread abort usage.
- Allowed assembly list restricts dynamically compiled code references.
- Scanning occurs before loading; violations cause rejection unless capability declarations exempt specific namespaces/types.

```mermaid
classDiagram
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(references) (bool, string[])
-BannedPatterns : (Regex,string,string)[]
+AllowedAssemblyNames : HashSet~string~
}
class SecurityScanResult {
+Passed : bool
+Violations : string[]
+WorstSeverity : string
}
SecurityScanner --> SecurityScanResult : "returns"
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### Capability-Based Permissions
Capabilities are declared on plugin classes to relax static scan rules for specific namespaces/types. They do not bypass runtime permission checks.

- Network: Exempts System.Net.* namespaces and per-type bans; still requires runtime permission checks for actual network calls.
- FileIO: Exempts System.IO namespace beyond built-in whitelisted types.
- Process: Exempts Process-related types under System.Diagnostics.
- AI: Does not exempt any namespace; enables IAIService injection by the host.

Examples:
- Forbidden patterns without capability: 07-ForbiddenFileIO, 08-ForbiddenNetwork, 09-ForbiddenProcess
- Proper declarations: 13-CapabilityNetwork, 14-CapabilityFileIO, 15-CapabilityProcess, 16-CapabilityAI
- Safe in-memory IO without capability: 04-SafeSystemIO

**Section sources**
- [07-ForbiddenFileIO/Plugin.cs:1-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L1-L200)
- [08-ForbiddenNetwork/Plugin.cs:1-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L1-L309)
- [09-ForbiddenProcess/Plugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)
- [13-CapabilityNetwork/Plugin.cs:1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [14-CapabilityFileIO/Plugin.cs:1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [15-CapabilityProcess/Plugin.cs:1-141](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L1-L141)
- [16-CapabilityAI/Plugin.cs:1-145](file://PluginDemo/16-CapabilityAI/Plugin.cs#L1-L145)
- [04-SafeSystemIO/Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)

### Controlled Entry Points and Executors
Plugins should prefer controlled entry points rather than direct system APIs:
- File IO: PermissionedStreamFactory (audited, validated paths, workspace boundary)
- Network: NetworkExecutor (permissioned, circuit breaker, timeouts, queueing)
- Process: CommandLineExecutor (command injection protection, timeouts, capture, audit)
- Data storage: SpeedyPack (structured, transactional, no capability needed)

These approaches reduce risk and improve observability.

[No sources needed since this section provides general guidance]

### Audit Logging
Every permission decision is logged with caller identity, permission type, resource, result, and reason. Entries can be persisted via time-indexed storage and queried by range.

```mermaid
classDiagram
class AuditEntry {
+Timestamp
+CallerId
+PermissionType
+Resource
+Result
+Reason
}
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
+Query(range) AuditEntry[]
}
AuditLogger --> AuditEntry : "creates"
```

**Diagram sources**
- [AuditLogger.cs:19-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L164)

**Section sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

## Dependency Analysis
Core dependencies among security components:

```mermaid
graph LR
PM["PermissionManager"] --> CB["IPermissionCallback"]
PM --> AH["IPermissionAskHandler"]
PM --> ACL["GlobalACL"]
PM --> AUD["AuditLogger"]
PM --> PT["PermissionType"]
SS["SecurityScanner"] --> PL["PluginLoader/Host"]
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [IPermissionAskHandler.cs:20-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L33)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

## Performance Considerations
- Frequency cache reduces repeated prompts and callback invocations for frequent decisions.
- GlobalACL uses first-match prefix evaluation; keep rules minimal and ordered for efficiency.
- Audit persistence may add overhead; ensure storage is reliable and queries are bounded by time ranges.
- Static scanning runs once at load time; avoid excessive custom patterns to keep startup predictable.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Plugin rejected at load time due to forbidden patterns:
  - Review SecurityScanner banned patterns and consider declaring appropriate capabilities with clear reasons.
  - Prefer controlled entry points (executors/factories) instead of direct system APIs.
- Unexpected AskUser prompts:
  - Implement IPermissionCallback to encode domain rules and reduce user friction.
  - For curator flows, ensure IPermissionAskHandler is configured.
- Missing audit entries:
  - Verify AuditLogger is initialized with ITimeStorage and that storage is available.
  - Inspect logs for persistence warnings.

**Section sources**
- [SecurityScanner.cs:118-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L182)
- [PermissionManager.cs:127-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L237)
- [AuditLogger.cs:93-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L164)

## Conclusion
The plugin security model combines strong static analysis with flexible runtime controls:
- Static scanning prevents dangerous code from loading unless explicitly justified via capabilities.
- Runtime checks enforce least privilege through callbacks, user prompts, and ACLs.
- Audit logging ensures full traceability of decisions.
By following the recommended controlled entry points and capability declarations, plugin developers can build safe, observable, and maintainable extensions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### A. Forbidden Operations Detection (Selected Patterns)
- Direct file IO: System.IO.File.*, System.IO.Directory.*, FileStream with path constructors
- Process execution: System.Diagnostics.Process*, ProcessStartInfo
- Network access: System.Net.Http.*, System.Net.Sockets.*, System.Net.WebClient, Dns, SmtpClient
- Reflection abuse: Assembly.LoadFrom/LoadFile, Activator.CreateInstance, BindingFlags.NonPublic/Instance
- Dangerous runtime ops: Environment.Exit, AppDomain, Thread.Abort
- Unsafe/P/Invoke: DllImport, unsafe blocks

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)

### B. Capability Declarations and Effects
- Capability.Network: Exempts System.Net.* namespaces and per-type bans; still requires runtime permission checks.
- Capability.FileIO: Exempts System.IO namespace beyond built-in allowed types.
- Capability.Process: Exempts Process-related types under System.Diagnostics.
- Capability.AI: Enables IAIService injection; does not exempt any namespace.

**Section sources**
- [13-CapabilityNetwork/Plugin.cs:1-151](file://PluginDemo/13-CapabilityNetwork/Plugin.cs#L1-L151)
- [14-CapabilityFileIO/Plugin.cs:1-156](file://PluginDemo/14-CapabilityFileIO/Plugin.cs#L1-L156)
- [15-CapabilityProcess/Plugin.cs:1-141](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L1-L141)
- [16-CapabilityAI/Plugin.cs:1-145](file://PluginDemo/16-CapabilityAI/Plugin.cs#L1-L145)

### C. Examples of Violations and Correct Approaches
- Forbidden file IO anti-patterns and alternatives:
  - See [07-ForbiddenFileIO/Plugin.cs:1-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L1-L200)
- Forbidden network anti-patterns and alternatives:
  - See [08-ForbiddenNetwork/Plugin.cs:1-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L1-L309)
- Forbidden process anti-patterns and alternatives:
  - See [09-ForbiddenProcess/Plugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)
- Safe in-memory IO without capability:
  - See [04-SafeSystemIO/Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)

**Section sources**
- [07-ForbiddenFileIO/Plugin.cs:1-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L1-L200)
- [08-ForbiddenNetwork/Plugin.cs:1-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L1-L309)
- [09-ForbiddenProcess/Plugin.cs:1-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L1-L232)
- [04-SafeSystemIO/Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)
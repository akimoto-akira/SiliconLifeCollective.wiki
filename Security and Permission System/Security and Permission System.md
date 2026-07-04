# Security and Permission System

<cite>
**Referenced Files in This Document**
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [IMPermissionAskHandler.cs](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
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
This document explains the security and permission system with a focus on:
- Multi-tiered permission model and evaluation order
- Capability-based access control via domain-specific callbacks
- Curator vs non-curator role distinctions
- Global ACL management and persistence
- Audit logging mechanisms
- Executor isolation, reflection restrictions, and code signing requirements
- Security best practices, vulnerability mitigation strategies, and compliance considerations

The system is designed to enforce least privilege for AI-initiated operations across network, file system, command-line execution, function invocation, data access, and tool actions. It provides a clear separation between policy (callbacks and ACLs), enforcement (permission manager), user interaction (ask handler), and auditability (audit logger).

## Project Structure
The security subsystem spans core abstractions, default implementations, application-level ask handling, and executor boundaries:
- Core security types and managers live under SiliconLife.Core/Security
- Application-specific ask handler lives under SiliconLife.App/Security
- Default capability-based callback implementation lives under SiliconLife.Common/Security
- Executors provide isolated execution boundaries for I/O and process operations

```mermaid
graph TB
subgraph "Core"
PM["PermissionManager"]
GACL["GlobalACL"]
UFC["UserFrequencyCache"]
AL["AuditLogger"]
PT["PermissionType"]
PR["PermissionResult"]
IPCB["IPermissionCallback"]
IPAH["IPermissionAskHandler"]
end
subgraph "App"
IMH["IMPermissionAskHandler"]
end
subgraph "Common"
DPC["DefaultPermissionCallback"]
end
subgraph "Executors"
EB["ExecutorBase"]
end
PM --> UFC
PM --> GACL
PM --> IPCB
PM --> IPAH
PM --> AL
IMH --> IPAH
DPC --> IPCB
EB --> PM
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

## Core Components
- PermissionManager orchestrates permission checks with a strict priority chain: frequency cache → domain callback → curator branch (user prompt or deny) → global ACL → default deny. It also exposes a read-only pre-evaluation method that does not trigger prompts.
- GlobalACL maintains prefix-matching rules per permission type, persisted to storage, with first-match semantics.
- UserFrequencyCache caches high-frequency user decisions with expiration and prefix matching.
- AuditLogger records all permission decisions with timestamps and reasons, optionally persisting to time-indexed storage.
- IPermissionCallback defines domain-specific rules (e.g., network allowlists, file path safety).
- IPermissionAskHandler abstracts user prompting; IMPermissionAskHandler integrates with the IM layer.
- PermissionType enumerates categories of protected operations; PermissionResult models three-state outcomes.

Key responsibilities:
- Policy definition: IPermissionCallback and GlobalACL
- Enforcement: PermissionManager
- User interaction: IPermissionAskHandler (IMPermissionAskHandler)
- Auditing: AuditLogger
- Execution boundary: ExecutorBase (and derived executors)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [PermissionType.cs:1-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L1-L39)
- [PermissionResult.cs:1-31](file://src/SiliconLife.Core/Security/PermissionResult.cs#L1-L31)

## Architecture Overview
The permission pipeline enforces least privilege through layered checks and isolates risky operations behind executors.

```mermaid
sequenceDiagram
participant Tool as "AI Tool"
participant Exec as "ExecutorBase"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Ask as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant Audit as "AuditLogger"
Tool->>Exec : "Execute(request)"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cache hit"
Cache-->>PM : "PermissionResult"
PM->>Audit : "Log(result, reason='Frequency cache')"
PM-->>Exec : "Allowed/Denied"
else "No cache hit"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "Callback returns Allowed/Denied"
CB-->>PM : "PermissionResult"
PM->>Audit : "Log(result, reason='Callback')"
PM-->>Exec : "Allowed/Denied"
else "Callback returns AskUser or no callback"
alt "Curator"
PM->>Ask : "AskUser(callerId, type, resource)"
Ask-->>PM : "Decision + cache options"
PM->>Cache : "Record(result, addToCache, duration)"
PM->>Audit : "Log(result, reason='User decision (curator)')"
PM-->>Exec : "Allowed/Denied"
else "Non-curator"
PM->>ACL : "Query(type, resource)"
alt "ACL match"
ACL-->>PM : "PermissionResult"
PM->>Audit : "Log(result, reason='Global ACL')"
PM-->>Exec : "Allowed/Denied"
else "No match"
PM->>Audit : "Log(Denied, reason='No matching rule, default deny')"
PM-->>Exec : "Denied"
end
end
end
end
Exec-->>Tool : "ExecutorResult"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Detailed Component Analysis

### Permission Manager
- Enforces multi-tiered evaluation order: frequency cache → callback → curator branch → global ACL → default deny.
- Provides CheckPermission for enforcement and EvaluatePermission for read-only pre-evaluation without triggering prompts.
- Integrates with AuditLogger for every decision and reason.
- Supports custom callbacks and ask handlers; supports resetting to defaults.

```mermaid
flowchart TD
Start(["CheckPermission Entry"]) --> FQ["Query Frequency Cache"]
FQ --> |Hit| LogF["AuditLog(reason='Frequency cache')"] --> ReturnF{"Result == Allowed?"}
ReturnF --> |Yes| Allow["Return true"]
ReturnF --> |No| Deny["Return false"]
FQ --> |Miss| CB["Invoke IPermissionCallback.Evaluate"]
CB --> |Allowed/Denied| LogC["AuditLog(reason='Callback')"] --> ReturnC{"Result == Allowed?"}
ReturnC --> |Yes| Allow
ReturnC --> |No| Deny
CB --> |AskUser or null| Branch{"IsCurator?"}
Branch --> |Yes| Ask["IPermissionAskHandler.AskUser"]
Ask --> Record["Record into Frequency Cache (optional)"]
Record --> LogU["AuditLog(reason='User decision (curator)')"] --> ReturnU{"Allowed?"}
ReturnU --> |Yes| Allow
ReturnU --> |No| Deny
Branch --> |No| ACL["GlobalACL.Query"]
ACL --> |Match| LogA["AuditLog(reason='Global ACL')"] --> ReturnA{"Result == Allowed?"}
ReturnA --> |Yes| Allow
ReturnA --> |No| Deny
ACL --> |No Match| LogD["AuditLog(reason='No matching rule, default deny')"] --> Deny
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [UserFrequencyCache.cs:91-115](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L91-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

### Global ACL Management
- Maintains ordered AclRule entries with prefix matching and first-match-wins semantics.
- Persists rules to IStorage and loads them at initialization.
- Exposes AddRule, RemoveRule, Query, and GetAllRules for management.

```mermaid
classDiagram
class GlobalACL {
-AclRule[] _rules
-IStorage? _storage
-object _lock
+int RuleCount
+PermissionResult? Query(PermissionType, string)
+void AddRule(AclRule)
+int RemoveRule(PermissionType, string)
+AclRule[] GetAllRules()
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
- [GlobalACL.cs:20-41](file://src/SiliconLife.Core/Security/GlobalACL.cs#L20-L41)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)

**Section sources**
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)

### Capability-Based Access Control (DefaultPermissionCallback)
- Implements domain-specific policies for NetworkAccess, CommandLine, and FileAccess.
- NetworkAccess uses allow/deny lists, private IP ranges, and special-case hosts.
- CommandLine splits chained commands and evaluates each part; allows safe query/read-only commands per OS and denies destructive ones.
- FileAccess blocks dangerous extensions, protects app data directory, allows per-being Temp directories, permits common user/public folders, and denies critical system paths.

```mermaid
flowchart TD
Start(["Evaluate(callerId, type, resource)"]) --> Type{"Type?"}
Type --> |NetworkAccess| Net["EvaluateNetwork(resource)"]
Type --> |CommandLine| Cmd["EvaluateCommandLine(callerId, resource)"]
Type --> |FileAccess| File["EvaluateFileAccess(callerId, resource)"]
Type --> |Function| Func["Allowed"]
Type --> |DataAccess| Data["Allowed"]
Type --> |Other| Ask["AskUser"]
Net --> NetRes{"Result"}
NetRes --> |Allowed| ReturnA["Return Allowed"]
NetRes --> |Denied| ReturnD["Return Denied"]
NetRes --> |AskUser| ReturnAU["Return AskUser"]
Cmd --> CmdRes{"Result"}
CmdRes --> |Allowed| ReturnA
CmdRes --> |Denied| ReturnD
CmdRes --> |AskUser| ReturnAU
File --> FileRes{"Result"}
FileRes --> |Allowed| ReturnA
FileRes --> |Denied| ReturnD
FileRes --> |AskUser| ReturnAU
```

**Diagram sources**
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)
- [DefaultPermissionCallback.cs:75-357](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L75-L357)
- [DefaultPermissionCallback.cs:361-516](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L361-L516)
- [DefaultPermissionCallback.cs:520-688](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L520-L688)

**Section sources**
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)

### Curator vs Non-Curator Roles
- Curator beings can trigger user prompts via IPermissionAskHandler when policy defers to users.
- Non-curator beings rely on GlobalACL rules; if no rule matches, access is denied by default.
- The PermissionManager computes IsCurator dynamically from the owning being.

```mermaid
flowchart TD
Start(["Branch after Callback/Cache"]) --> Curator{"IsCurator?"}
Curator --> |Yes| Prompt["IPermissionAskHandler.AskUser"]
Prompt --> Decision{"Allowed?"}
Decision --> |Yes| Allow["Allow"]
Decision --> |No| Deny["Deny"]
Curator --> |No| ACL["GlobalACL.Query"]
ACL --> |Match| ACLRes{"Allowed?"}
ACLRes --> |Yes| Allow
ACLRes --> |No| Deny
ACL --> |No Match| DefaultDeny["Deny (default)"]
```

**Diagram sources**
- [PermissionManager.cs:148-177](file://src/SiliconLife.Core/Security/PermissionManager.cs#L148-L177)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)

### IM-Based Permission Ask Handler
- Generates random allow/deny codes and delegates to the IM provider’s AskPermissionAsync.
- Returns a decision including optional caching preferences.

```mermaid
sequenceDiagram
participant PM as "PermissionManager"
participant IMH as "IMPermissionAskHandler"
participant IM as "IIMProvider"
PM->>IMH : "AskUser(callerId, type, resource)"
IMH->>IMH : "Generate allow/deny codes"
IMH->>IM : "AskPermissionAsync(type, resource, allowCode, denyCode)"
IM-->>IMH : "AskPermissionResult"
IMH-->>PM : "AskPermissionResult"
```

**Diagram sources**
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L48)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

**Section sources**
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)

### Audit Logging Mechanism
- Every permission decision is logged with caller ID, permission type, resource, result, and reason.
- Optional persistence to time-indexed storage enables querying by time range.
- Logs are also emitted to the central logger for visibility.

```mermaid
classDiagram
class AuditLogger {
-ITimeStorage? _timeStorage
+void Log(Guid, PermissionType, string, PermissionResult, string)
+AuditEntry[] Query(IncompleteDate?)
}
class AuditEntry {
+IncompleteDate Timestamp
+Guid CallerId
+PermissionType PermissionType
+string Resource
+PermissionResult Result
+string Reason
}
AuditLogger --> AuditEntry : "creates"
```

**Diagram sources**
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [AuditLogger.cs:19-48](file://src/SiliconLife.Core/Security/AuditLogger.cs#L19-L48)

**Section sources**
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)

### Executor Isolation and Safety Boundaries
- Executors encapsulate I/O and process operations behind a bounded queue and worker thread.
- They enforce timeouts and isolate failures to prevent cascading issues.
- All AI-initiated disk, network, and command-line operations must pass through executors, which integrate with the permission system before executing.

```mermaid
classDiagram
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+ExecutorResult Execute(ExecutorRequest, TimeSpan?)
+bool Enqueue(ExecutorRequest)
#ExecutorResult ExecuteCore(ExecutorRequest)
+void Start()
+void Stop()
+void Dispose()
}
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)

**Section sources**
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

## Dependency Analysis
- PermissionManager depends on:
  - UserFrequencyCache for fast-path decisions
  - IPermissionCallback for domain-specific policy
  - IPermissionAskHandler for user prompts (curators only)
  - GlobalACL for non-curator fallback rules
  - AuditLogger for auditing
- IMPermissionAskHandler depends on IIMProvider (not shown here) to present prompts and collect responses.
- DefaultPermissionCallback implements IPermissionCallback with extensive allow/deny logic for network, command line, and file access.

```mermaid
graph LR
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> IPCB["IPermissionCallback"]
PM --> IPAH["IPermissionAskHandler"]
PM --> GACL["GlobalACL"]
PM --> AL["AuditLogger"]
IMH["IMPermissionAskHandler"] --> IPAH
DPC["DefaultPermissionCallback"] --> IPCB
```

**Diagram sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [UserFrequencyCache.cs:1-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L1-L196)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [IPermissionAskHandler.cs:1-33](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L1-L33)
- [GlobalACL.cs:1-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L1-L202)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)

**Section sources**
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [DefaultPermissionCallback.cs:1-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L1-L692)
- [IMPermissionAskHandler.cs:1-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L1-L48)

## Performance Considerations
- Frequency cache reduces repeated user prompts and policy evaluations for high-frequency decisions; ensure appropriate expiration durations.
- GlobalACL uses simple prefix matching; keep rule sets concise and ordered for predictable performance.
- Executor queues and timeouts prevent resource exhaustion and long-running operations from blocking the system.
- Audit logging should be tuned to avoid excessive I/O overhead in high-throughput scenarios.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- If permissions unexpectedly require user confirmation:
  - Verify whether the caller is a curator and an ask handler is configured.
  - Inspect the frequency cache for expired or missing entries.
  - Review the domain callback rules for the specific permission type and resource.
  - Check GlobalACL rules for matching prefixes and results.
- To investigate denied operations:
  - Use the audit logger to retrieve entries by time range and inspect reasons.
  - Confirm executor timeouts and error messages.
- For persistent misbehavior:
  - Validate storage-backed GlobalACL and audit logs for corruption or load failures.
  - Ensure the default callback is correctly initialized with the expected app data directory.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L129-L162)
- [GlobalACL.cs:160-200](file://src/SiliconLife.Core/Security/GlobalACL.cs#L160-L200)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Conclusion
The security and permission system combines layered policy evaluation, capability-based controls, and robust auditing to enforce least privilege for AI-driven operations. Curator roles enable interactive approvals, while non-curators rely on explicit ACLs. Executors provide isolation and resilience. Together, these components form a comprehensive foundation for secure, auditable, and maintainable operation of AI tools.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Concrete Examples from the Codebase
- Permission request flow: See the sequence diagram mapping actual calls from PermissionManager through cache, callback, ask handler, ACL, and audit logger.
- Approval workflow: Curator prompts via IMPermissionAskHandler integrate with IIMProvider to collect user decisions and optionally cache them.
- Security policy enforcement: DefaultPermissionCallback demonstrates allow/deny/ask behavior for network, command line, and file access.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IMPermissionAskHandler.cs:24-48](file://src/SiliconLife.App/Security/IMPermissionAskHandler.cs#L24-L48)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

### Reflection Restrictions and P/Invoke
- Reflection and unsafe/P/Invoke are restricted in plugin contexts; native interop operates outside managed runtime controls and requires manual auditing and whitelisting.
- Recommended alternatives use controlled executors and capability flags rather than direct low-level access.

**Section sources**
- [PluginDemo\11-ForbiddenPInvoke\Plugin.cs:351-366](file://PluginDemo/11-ForbiddenPInvoke/Plugin.cs#L351-L366)
- [PluginDemo\15-CapabilityProcess\Plugin.cs:79-104](file://PluginDemo/15-CapabilityProcess/Plugin.cs#L79-L104)

### Code Signing Requirements
- Trusted assemblies may be whitelisted to bypass certain restrictions; untrusted plugins cannot perform privileged operations without proper trust and signing.

**Section sources**
- [PluginDemo\11-ForbiddenPInvoke\Plugin.cs:364-366](file://PluginDemo/11-ForbiddenPInvoke/Plugin.cs#L364-L366)

### Security Best Practices and Compliance
- Apply least privilege: grant minimal capabilities and scope resources narrowly.
- Prefer short-lived permissions and leverage caching only when explicitly opted-in.
- Monitor audit logs regularly for anomalies and escalation attempts.
- Implement domain-specific callbacks for complex policies (time-based, context-aware).
- Ensure executors enforce timeouts and isolation to mitigate denial-of-service risks.
- Maintain up-to-date allow/deny lists in callbacks and ACLs to address emerging threats.

[No sources needed since this section provides general guidance]
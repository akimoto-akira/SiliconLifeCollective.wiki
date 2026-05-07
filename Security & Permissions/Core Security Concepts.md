# Core Security Concepts

<cite>
**Referenced Files in This Document**
- [WebSecurity.cs](file://src/SiliconLife.App/Web/WebSecurity.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [PluginLoader.cs](file://src/SiliconLife.Core/Plugins/PluginLoader.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [TokenUsageAuditManager.cs](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs)
- [TokenAuditTool.cs](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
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
This document explains the core security concepts in Silicon Life Collective with a focus on sandboxing, code scanning, and token usage auditing. It details the security scanner implementation for compiled code, the audit logging and token usage tracking mechanisms, security boundaries between silicon beings and system resources, threat modeling approaches, and security validation workflows. Practical examples illustrate how these mechanisms work together to protect the system.

## Project Structure
Security-related capabilities are implemented across several modules:
- Compilation and sandboxing: dynamic compilation executor, security scanner, and plugin loader
- Permission and access control: permission manager, global ACL, user frequency cache, and audit logger
- Token usage auditing: audit manager and tool for administrators

```mermaid
graph TB
subgraph "Compilation & Sandboxing"
DCE["DynamicCompilationExecutor"]
SS["SecurityScanner"]
PL["PluginLoader"]
end
subgraph "Permissions & Auditing"
PM["PermissionManager"]
GACL["GlobalACL"]
UFC["UserFrequencyCache"]
AL["AuditLogger"]
end
subgraph "Token Usage"
TA["TokenUsageAuditManager"]
TAT["TokenAuditTool"]
end
DCE --> SS
PL --> SS
PM --> GACL
PM --> UFC
PM --> AL
TAT --> TA
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PluginLoader.cs:22-165](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L165)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PluginLoader.cs:22-165](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L165)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)

## Core Components
- DynamicCompilationExecutor: Orchestrates in-memory compilation with pre-compilation security scanning and reference validation.
- SecurityScanner: Detects dangerous patterns and validates referenced assemblies against a whitelist.
- PluginLoader: Enforces strict security scanning on plugin assemblies using metadata inspection and whitelisting.
- PermissionManager: Implements a layered permission model with frequency cache, domain callback, curator IM handler, and global ACL.
- GlobalACL: Persistent, prefix-matching ACL evaluated after callback results.
- UserFrequencyCache: Memory-only cache for frequent decisions with expiration.
- AuditLogger: Writes permission decisions to time-indexed storage and logs human-readable audit entries.
- TokenUsageAuditManager: Records and queries token usage for AI clients with aggregation support.
- TokenAuditTool: Administrator tool to query summaries and trends of token usage.

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PluginLoader.cs:22-165](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L165)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)

## Architecture Overview
The system enforces layered security:
- Compilation-time sandboxing prevents direct system access and enforces assembly whitelisting.
- Runtime permission checks evaluate decisions through callback, user prompt (curator), or global ACL.
- Audit trails capture permission decisions; token usage is tracked for AI clients.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant PM as "PermissionManager"
participant CB as "IPermissionCallback"
participant IM as "IPermissionAskHandler"
participant GACL as "GlobalACL"
participant AUD as "AuditLogger"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>PM : Query UserFrequencyCache
alt Cache Hit
PM-->>Caller : Allowed/Denied
PM->>AUD : Log(reason="Frequency cache")
else Cache Miss
PM->>CB : Evaluate(callerId, type, resource)
alt Allowed/Denied
PM-->>Caller : Decision
PM->>AUD : Log(reason="Callback")
else AskUser
alt Caller is Curator
PM->>IM : AskUser(callerId, type, resource)
IM-->>PM : Decision (+ cache pref)
PM->>PM : Record in UserFrequencyCache
PM-->>Caller : Decision
PM->>AUD : Log(reason="User decision (curator)")
else Non-curator
PM->>GACL : Query(type, resource)
alt Match
GACL-->>PM : Allowed/Denied
PM-->>Caller : Decision
PM->>AUD : Log(reason="Global ACL")
else No match
PM-->>Caller : Denied (default)
PM->>AUD : Log(reason="No matching rule, default deny")
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### Compilation and Sandboxing
- DynamicCompilationExecutor compiles C# code in-memory and runs SecurityScanner before delegating to CompilationCore. It validates referenced assemblies against a whitelist and rejects unauthorized references.
- SecurityScanner scans source code for banned patterns (direct IO, process invocation, network access, reflection abuse, unsafe code, AppDomain/thread abort, P/Invoke) and validates referenced assemblies.
- PluginLoader performs a comprehensive metadata-based scan of plugin assemblies, including TypeRef/ExportedType/MemberRef tables, unsafe markers, and IL string constants to detect forbidden namespaces, types, members, and reflection-based bypasses. It supports a trusted assembly whitelist and transitive exemptions.

```mermaid
flowchart TD
Start(["Compile Source"]) --> Scan["Run SecurityScanner.Scan(source)"]
Scan --> PassScan{"Passed?"}
PassScan --> |No| Reject["Reject Compilation<br/>Return SecurityScanResult"]
PassScan --> |Yes| RefCheck["ValidateReferences(names)"]
RefCheck --> ValidRefs{"All allowed?"}
ValidRefs --> |No| RejectRefs["Reject Compilation<br/>Unauthorized assemblies"]
ValidRefs --> |Yes| Compile["Delegate to CompilationCore"]
Compile --> Done(["Return CompilationResult"])
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PluginLoader.cs:447-521](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L447-L521)

### Permission and Access Control
- PermissionManager implements a five-tier evaluation chain: user frequency cache, domain-specific IPermissionCallback, curator user prompt via IPermissionAskHandler, non-curator GlobalACL, and default deny. It logs all decisions via AuditLogger.
- GlobalACL stores ordered prefix-matching rules in persistent storage and returns the first match or null.
- UserFrequencyCache stores recent decisions with expiration and supports prefix-based lookup to reduce repeated prompts.

```mermaid
classDiagram
class PermissionManager {
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
+OwnerId Guid
+IsCurator bool
+FrequencyCache UserFrequencyCache
+GlobalAcl GlobalACL
}
class UserFrequencyCache {
+Record(type, resource, result, addToCache, customExpiration)
+Query(type, resource) PermissionResult?
+Remove(type, resourcePrefix) bool
+GetAll() List
}
class GlobalACL {
+AddRule(rule)
+RemoveRule(type, prefix) int
+Query(type, resource) PermissionResult?
+GetAllRules() List
}
class AuditLogger {
+Log(callerId, type, resource, result, reason)
+Query(range) List
}
PermissionManager --> UserFrequencyCache : "uses"
PermissionManager --> GlobalACL : "queries"
PermissionManager --> AuditLogger : "logs"
```

**Diagram sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)

**Section sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [AuditLogger.cs:63-163](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L163)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)

### Token Usage Auditing
- TokenUsageAuditManager persists token usage records to time-indexed storage and supports querying and summarization by AI client type and silicon being.
- TokenAuditTool provides an administrator interface to fetch summaries and time-series trends, with filters for time range, being, and client type.

```mermaid
sequenceDiagram
participant Curator as "Silicon Curator"
participant Tool as "TokenAuditTool"
participant Audit as "TokenUsageAuditManager"
participant Store as "ITimeStorage"
Curator->>Tool : Execute(action="summary"|"trend", filters)
Tool->>Audit : QuerySummary(Query) / QueryRecords(Query)
Audit->>Store : Query/Write records
Store-->>Audit : TimeEntries
Audit-->>Tool : Aggregated results
Tool-->>Curator : Formatted report
```

**Diagram sources**
- [TokenAuditTool.cs:79-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L79-L246)
- [TokenUsageAuditManager.cs:75-185](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L185)

**Section sources**
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)

### Web Security Boundaries
- WebSecurity provides IP allow/deny controls with configurable mode (whitelist vs blacklist) and loads configuration from a dictionary. It also exposes WebCodeBrowser to introspect types annotated with WebCode/WebHidden attributes.

```mermaid
flowchart TD
Init["Load Config"] --> Mode["Set Blacklist Mode"]
Mode --> Allow["AddAllowedIP / ClearAllowedIPs"]
Mode --> Deny["AddDeniedIP / ClearDeniedIPs"]
Allow --> Check["IsAllowed(ip)"]
Deny --> Check
Check --> Result{"Allowed?"}
Result --> |Yes| Proceed["Proceed"]
Result --> |No| Block["Block Request"]
```

**Diagram sources**
- [WebSecurity.cs:131-164](file://src/SiliconLife.App/Web/WebSecurity.cs#L131-L164)
- [WebSecurity.cs:98-113](file://src/SiliconLife.App/Web/WebSecurity.cs#L98-L113)

**Section sources**
- [WebSecurity.cs:36-165](file://src/SiliconLife.App/Web/WebSecurity.cs#L36-L165)

## Dependency Analysis
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore to validate and compile code safely.
- PluginLoader independently validates plugin assemblies using metadata inspection and whitelists.
- PermissionManager coordinates with UserFrequencyCache, IPermissionCallback, IPermissionAskHandler, and GlobalACL, and logs via AuditLogger.
- TokenAuditTool depends on TokenUsageAuditManager for querying and summarizing token usage.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
PL["PluginLoader"] --> SS
PM["PermissionManager"] --> UFC["UserFrequencyCache"]
PM --> CB["IPermissionCallback"]
PM --> IM["IPermissionAskHandler"]
PM --> GACL["GlobalACL"]
PM --> AL["AuditLogger"]
TAT["TokenAuditTool"] --> TA["TokenUsageAuditManager"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [PluginLoader.cs:22-165](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L165)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)
- [TokenUsageAuditManager.cs:28-186](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L28-L186)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [PluginLoader.cs:22-165](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L22-L165)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [TokenAuditTool.cs:26-397](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L26-L397)

## Performance Considerations
- SecurityScanner uses compiled regular expressions for fast pattern matching and severity scoring.
- UserFrequencyCache reduces repeated prompts by storing decisions with expiration, minimizing permission evaluation overhead.
- GlobalACL iterates ordered rules; keep rule counts reasonable and leverage prefix specificity to minimize comparisons.
- TokenUsageAuditManager leverages time-indexed storage for efficient range queries and supports grouping/aggregation to limit payload sizes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Compilation failures due to security scan:
  - Review violations reported in the compilation result and adjust code to avoid banned patterns or unauthorized assembly references.
  - Verify referenced assemblies are in the allowed set.
- Permission denials:
  - Check UserFrequencyCache for cached decisions and clear if needed.
  - Confirm IPermissionCallback returns Allowed/Denied rather than AskUser for the given resource.
  - For non-curators, verify GlobalACL has a matching rule for the resource prefix.
  - Inspect AuditLogger output for reasons behind decisions.
- Token usage queries:
  - Ensure ITimeStorage is configured for TokenUsageAuditManager.
  - Use TokenAuditTool with appropriate time_range and filters to retrieve summaries and trends.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [TokenUsageAuditManager.cs:75-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L75-L118)
- [TokenAuditTool.cs:96-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L246)

## Conclusion
Silicon Life Collective employs layered security across compilation, runtime permissions, and auditing. Dynamic compilation and plugin loading enforce strict sandboxing via scanners and whitelists. The permission system balances automation with user control and global policy. Audit logging and token usage tracking provide transparency and governance for operational oversight.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Threat Modeling Approaches
- Compilation threats: direct IO, process invocation, network access, reflection abuse, unsafe code, AppDomain/thread abort, P/Invoke, environment tampering.
- Plugin threats: dynamic loading bypass, reflection-based type resolution, unsafe code markers, P/Invoke, forbidden namespaces/types/members, IL string-based reflection strings.
- Runtime threats: unauthorized resource access, excessive token usage, repeated prompting without cache.

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [PluginLoader.cs:213-381](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L213-L381)
- [security.md:314-345](file://docs/en/security.md#L314-L345)

### Security Validation Workflows
- Compilation validation:
  - Run SecurityScanner.Scan(source) and SecurityScanner.ValidateReferences(names).
  - Reject if violations exist; otherwise delegate to CompilationCore.
- Plugin validation:
  - Scan plugin DLL metadata (TypeRef, ExportedType, MemberRef, unsafe markers, IL strings).
  - Allow trusted assemblies immediately; otherwise enforce blacklist rules.
- Permission validation:
  - Check UserFrequencyCache → IPermissionCallback → Curator IM prompt → GlobalACL → default deny.
  - Log all decisions via AuditLogger.
- Token usage validation:
  - Persist records via TokenUsageAuditManager.
  - Query summaries/trends via TokenAuditTool.

**Section sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [PluginLoader.cs:447-521](file://src/SiliconLife.Core/Plugins/PluginLoader.cs#L447-L521)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)
- [TokenUsageAuditManager.cs:43-118](file://src/SiliconLife.Core/Audit/TokenUsageAuditManager.cs#L43-L118)
- [TokenAuditTool.cs:96-246](file://src/SiliconLife.Common/Tools/TokenAuditTool.cs#L96-L246)
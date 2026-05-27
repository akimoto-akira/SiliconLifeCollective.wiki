# Security & Safety

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [AuditLogger.cs](file://src/SiliconLife.Core/Security/AuditLogger.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [security.md](file://docs/en/security.md)
- [04-SafeSystemIO\Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
- [07-ForbiddenFileIO\Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork\Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [10-ForbiddenReflection\README.md](file://PluginDemo/10-ForbiddenReflection/README.md)
- [06-TrustedDependency\README.md](file://PluginDemo/06-TrustedDependency/README.md)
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
This document explains the security model for plugin development and execution, covering:
- Static and dynamic security scanning for plugin code
- AssemblyLoadContext isolation to prevent plugins from accessing host resources
- Permission callback chain and how plugins must request and receive permissions for sensitive operations
- Safe execution patterns for file I/O, network access, and process creation
- Audit logging and monitoring of plugin activities
- Best practices, common vulnerabilities to avoid, and testing strategies for security validation

## Project Structure
Security spans several subsystems:
- Compilation and security scanning for dynamic code
- Permission system with callback chain and audit logging
- Executors that act as security boundaries for I/O
- Plugin demos that illustrate safe and forbidden patterns

```mermaid
graph TB
subgraph "Compilation & Security"
SS["SecurityScanner.cs"]
end
subgraph "Permission System"
PM["PermissionManager.cs"]
IPC["IPermissionCallback.cs"]
AL["AuditLogger.cs"]
end
subgraph "Executors"
DE["DiskExecutor.cs"]
NE["NetworkExecutor.cs"]
CE["CommandLineExecutor.cs"]
end
subgraph "Plugin Demos"
D4["04-SafeSystemIO\Plugin.cs"]
D7["07-ForbiddenFileIO\Plugin.cs"]
D8["08-ForbiddenNetwork\Plugin.cs"]
R10["10-ForbiddenReflection\README.md"]
R06["06-TrustedDependency\README.md"]
end
SS --> PM
PM --> DE
PM --> NE
PM --> CE
PM --> AL
D4 --> DE
D7 --> DE
D8 --> NE
R10 --> SS
R06 --> SS
```

**Diagram sources**
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [PermissionManager.cs:1-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L1-L237)
- [IPermissionCallback.cs:1-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L1-L35)
- [AuditLogger.cs:1-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L1-L164)
- [DiskExecutor.cs:1-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L707)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [04-SafeSystemIO\Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)
- [07-ForbiddenFileIO\Plugin.cs:1-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L1-L200)
- [08-ForbiddenNetwork\Plugin.cs:1-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L1-L309)
- [10-ForbiddenReflection\README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)
- [06-TrustedDependency\README.md:77-113](file://PluginDemo/06-TrustedDependency/README.md#L77-L113)

**Section sources**
- [security.md:1-377](file://docs/en/security.md#L1-L377)

## Core Components
- SecurityScanner: Detects dangerous patterns and validates allowed assembly references for dynamically compiled code.
- PermissionManager: Enforces permission checks with a three-tier chain (frequency cache, callback, curator/global ACL).
- AuditLogger: Persists and queries permission audit entries.
- Executors: DiskExecutor, NetworkExecutor, CommandLineExecutor enforce timeouts, permission checks, and safe execution.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

## Architecture Overview
The system follows a layered defense:
- Compilation boundary: allowed references and static scanning
- Execution boundary: executors gate I/O and enforce permissions
- Permission chain: frequency cache → callback → curator/global ACL
- Audit trail: persistent logging of all decisions

```mermaid
sequenceDiagram
participant Tool as "Tool/Plugin"
participant Exec as "Executor (Disk/Net/CLI)"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant Cur as "IPermissionAskHandler"
participant ACL as "GlobalACL"
participant AUD as "AuditLogger"
Tool->>Exec : "Request(resource, params)"
Exec->>PM : "CheckPermission(callerId, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cached decision"
Cache-->>PM : "Allowed/Denied"
PM-->>Exec : "Result"
else "No cache"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "AskUser or no callback"
PM->>Cur : "AskUser(callerId, type, resource)"
Cur-->>PM : "Allowed/Denied (+cache?)"
else "Allowed/Denied"
CB-->>PM : "Result"
end
PM-->>Exec : "Result"
end
Exec->>AUD : "Log(callerId, type, resource, result, reason)"
Exec-->>Tool : "Success/Failure"
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

## Detailed Component Analysis

### Security Scanner (Compilation Boundary)
- Detects dangerous patterns (direct I/O, process invocation, reflection abuse, P/Invoke, unsafe code).
- Validates referenced assemblies against an allowed set.
- Produces a pass/fail result with violations and worst severity.

```mermaid
flowchart TD
Start(["Scan(source)"]) --> CheckPatterns["Check regex patterns<br/>for forbidden ops"]
CheckPatterns --> PatternsFound{"Violations found?"}
PatternsFound --> |Yes| RecordWarn["Record warning + worst severity"]
PatternsFound --> |No| Next["Continue"]
Next --> CheckRefs["Validate referenced assemblies"]
CheckRefs --> RefsFound{"Unauthorized refs?"}
RefsFound --> |Yes| RecordWarn
RefsFound --> |No| Pass["Return passed=true"]
RecordWarn --> Return["Return violations + worst severity"]
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### Permission Chain and Callback
- Priority: UserFrequencyCache → IPermissionCallback → (Curator asks user via IM) vs (Non-curator checks GlobalACL).
- IPermissionCallback provides domain-specific rules; default implementation included.
- AuditLogger records all decisions with reason.

```mermaid
classDiagram
class PermissionManager {
+Guid OwnerId
+bool IsCurator
+UserFrequencyCache FrequencyCache
+GlobalACL GlobalAcl
+IPermissionCallback CustomCallback
+IPermissionAskHandler AskHandler
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
+SetCustomCallback(callback) void
+ResetCallback() void
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, type, resource) PermissionResult
}
class AuditLogger {
+Log(callerId, type, resource, result, reason) void
+Query(range) AuditEntry[]
}
PermissionManager --> IPermissionCallback : "uses"
PermissionManager --> AuditLogger : "audits"
```

**Diagram sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [IPermissionCallback.cs:16-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L16-L35)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)

### Executors (Security Boundaries)
- DiskExecutor: permission-gated file operations with timeouts and encoding detection.
- NetworkExecutor: HTTP requests with timeouts, headers, and error handling.
- CommandLineExecutor: shell execution with separator detection and OS-specific shells.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Exec as "Executor"
participant PM as "PermissionManager"
participant Log as "AuditLogger"
Caller->>Exec : "Execute(request, timeout?)"
Exec->>PM : "CheckPermission(callerId, type, resource)"
alt "Denied"
PM-->>Exec : "false"
Exec->>Log : "Log(..., Denied, ...)"
Exec-->>Caller : "Failed(permission denied)"
else "Allowed"
PM-->>Exec : "true"
Exec->>Exec : "ExecuteCore(request)"
Exec->>Log : "Log(..., Allowed, ...)"
Exec-->>Caller : "Result"
end
```

**Diagram sources**
- [DiskExecutor.cs:32-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L707)
- [NetworkExecutor.cs:34-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L144)
- [CommandLineExecutor.cs:36-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L162)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:93-122](file://src/SiliconLife.Core/Security/AuditLogger.cs#L93-L122)

**Section sources**
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

### Plugin Security and Safe Execution Patterns
- PluginLoader performs multi-layer scanning (TypeRef, MemberRef, IL string) and rejects plugins with violations.
- Plugins must use executors or approved APIs; direct I/O/network/process is forbidden.
- Safe patterns:
  - Use PermissionedStreamFactory for file access
  - Use NetworkExecutor for network calls
  - Use CommandLineExecutor for shell commands
- Examples:
  - Safe System.IO types (in-memory) in 04-SafeSystemIO
  - Forbidden direct I/O in 07-ForbiddenFileIO
  - Forbidden network access in 08-ForbiddenNetwork
  - Reflection and P/Invoke restrictions in 10-ForbiddenReflection and 06-TrustedDependency

```mermaid
flowchart TD
A["Plugin loads"] --> B["PluginLoader scans"]
B --> C{"TypeRef/MemberRef OK?"}
C --> |No| Reject["Reject with violations"]
C --> |Yes| D["Trusted assemblies allowed?"]
D --> |No| Reject
D --> |Yes| E["Isolated AssemblyLoadContext"]
E --> F["Run with executors only"]
```

**Diagram sources**
- [10-ForbiddenReflection\README.md:158-171](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L171)
- [06-TrustedDependency\README.md:77-113](file://PluginDemo/06-TrustedDependency/README.md#L77-L113)
- [security.md:316-352](file://docs/en/security.md#L316-L352)

**Section sources**
- [04-SafeSystemIO\Plugin.cs:31-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L31-L118)
- [07-ForbiddenFileIO\Plugin.cs:42-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L42-L200)
- [08-ForbiddenNetwork\Plugin.cs:50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)
- [10-ForbiddenReflection\README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)
- [06-TrustedDependency\README.md:77-113](file://PluginDemo/06-TrustedDependency/README.md#L77-L113)
- [security.md:316-352](file://docs/en/security.md#L316-L352)

## Dependency Analysis
- PermissionManager depends on UserFrequencyCache, GlobalACL, optional IPermissionCallback, and IPermissionAskHandler.
- Executors depend on PermissionManager and log via AuditLogger.
- SecurityScanner is used during compilation to validate source and references.

```mermaid
graph LR
SS["SecurityScanner"] --> PM["PermissionManager"]
PM --> DE["DiskExecutor"]
PM --> NE["NetworkExecutor"]
PM --> CE["CommandLineExecutor"]
PM --> AL["AuditLogger"]
DE --> AL
NE --> AL
CE --> AL
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [AuditLogger.cs:63-164](file://src/SiliconLife.Core/Security/AuditLogger.cs#L63-L164)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)

## Performance Considerations
- Executors use independent scheduling threads and per-request timeouts to isolate failures and prevent cascading effects.
- DiskExecutor detects encoding heuristically; keep file sizes reasonable to avoid heavy I/O.
- NetworkExecutor and CommandLineExecutor enforce timeouts and output capture to bound resource usage.
- PermissionManager’s frequency cache reduces repeated user prompts and speeds up frequent decisions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Permission denials:
  - Check UserFrequencyCache for HighDeny/HighAllow
  - Review IPermissionCallback logic
  - Verify GlobalACL rules for non-curator beings
  - Confirm IsCurator status affects AskUser routing
- Audit logs:
  - Use AuditLogger.Query to inspect entries
  - Ensure ITimeStorage is available and writable
- Plugin loading failures:
  - Review PluginLoader scanning violations (TypeRef/MemberRef/IL strings)
  - Verify trusted assemblies whitelist and dependency placement
- Network/CLI failures:
  - Confirm timeouts and command separators
  - Validate resource paths and headers

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [AuditLogger.cs:129-162](file://src/SiliconLife.Core/Security/AuditLogger.cs#L129-L162)
- [10-ForbiddenReflection\README.md:158-171](file://PluginDemo/10-ForbiddenReflection/README.md#L158-L171)
- [06-TrustedDependency\README.md:77-113](file://PluginDemo/06-TrustedDependency/README.md#L77-L113)
- [NetworkExecutor.cs:123-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L144)
- [CommandLineExecutor.cs:155-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L162)

## Conclusion
The system enforces strong isolation and auditing across compilation, execution, and permission layers. Plugins must use approved executors and APIs, while the permission chain ensures user oversight and policy enforcement. Audit logging provides visibility for monitoring and incident response.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Safe Execution Patterns Checklist
- File I/O
  - Use PermissionedStreamFactory or SpeedyPack for structured storage
  - Avoid direct System.IO types that touch disk
- Network Access
  - Use NetworkExecutor for HTTP/HTTPS
  - Avoid HttpClient/WebClient/TcpClient/Socket directly
- Process Creation
  - Use CommandLineExecutor with validated commands
  - Avoid Process.Start with untrusted input
- Reflection and P/Invoke
  - Avoid Activator/Assembly.Load/Type.GetType
  - Avoid DllImport and unsafe code

**Section sources**
- [04-SafeSystemIO\Plugin.cs:31-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L31-L118)
- [07-ForbiddenFileIO\Plugin.cs:42-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L42-L200)
- [08-ForbiddenNetwork\Plugin.cs:50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)
- [10-ForbiddenReflection\README.md:115-179](file://PluginDemo/10-ForbiddenReflection/README.md#L115-L179)
- [06-TrustedDependency\README.md:77-113](file://PluginDemo/06-TrustedDependency/README.md#L77-L113)

### Security Best Practices
- Principle of least privilege: request minimal capabilities
- Prefer executors for all I/O
- Use audit logs to monitor unusual patterns
- Keep trusted assemblies lists small and audited
- Validate and sanitize all user-supplied commands and resources

[No sources needed since this section provides general guidance]
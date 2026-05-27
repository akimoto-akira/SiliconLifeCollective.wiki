# Forbidden Operations

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [Plugin.cs (ForbiddenFileIO)](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [Plugin.cs (ForbiddenNetwork)](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [Plugin.cs (ForbiddenProcess)](file://PluginDemo/09-ForbiddenProcess/Plugin.cs)
- [Plugin.cs (ForbiddenReflection)](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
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
This document explains the forbidden operations and security restrictions in Silicon Life Collective. It covers how file I/O, network access, process execution, and reflection/interop are controlled, how violations are detected and prevented, and how plugin examples demonstrate anti-patterns and safe alternatives. It also describes security scanning, runtime interception, exception handling, logging, and best practices for secure plugin development.

## Project Structure
The security model centers around:
- Executors as the only I/O boundary (DiskExecutor, NetworkExecutor, CommandLineExecutor)
- Permission enforcement via PermissionManager and Global ACL
- Static and dynamic security scanning for plugin code
- Safe stream factory for file I/O with permission checks
- Plugin demos that show forbidden operations and correct approaches

```mermaid
graph TB
subgraph "Plugin Demos"
FIO["ForbiddenFileIO Demo"]
NET["ForbiddenNetwork Demo"]
PROC["ForbiddenProcess Demo"]
REF["ForbiddenReflection Demo"]
end
subgraph "Core Security"
SS["SecurityScanner<br/>Static Analysis"]
PS["PermissionedStreamFactory<br/>Safe Streams"]
EX_DISK["DiskExecutor"]
EX_NET["NetworkExecutor"]
EX_CLI["CommandLineExecutor"]
SECDOC["Security Docs"]
end
FIO --> SS
NET --> SS
PROC --> SS
REF --> SS
FIO --> PS
PS --> EX_DISK
NET --> EX_NET
PROC --> EX_CLI
SS --- SECDOC
EX_DISK --- SECDOC
EX_NET --- SECDOC
EX_CLI --- SECDOC
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [Plugin.cs (ForbiddenFileIO):42-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L42-L200)
- [Plugin.cs (ForbiddenNetwork):50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)
- [Plugin.cs (ForbiddenProcess):47-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L47-L232)
- [Plugin.cs (ForbiddenReflection):49-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L49-L274)
- [security.md:1-377](file://docs/en/security.md#L1-L377)

**Section sources**
- [security.md:1-377](file://docs/en/security.md#L1-L377)

## Core Components
- Static Security Scanner: Detects forbidden patterns and disallowed assembly references in dynamically compiled code.
- Executors: Enforce permission checks, timeouts, and auditing for I/O operations.
- Permissioned Stream Factory: Provides audited file access with permission checks and safe binary/text helpers.
- Plugin Demos: Show forbidden operations and correct alternatives for file I/O, network, process, and reflection.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [Plugin.cs (ForbiddenFileIO):42-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L42-L200)
- [Plugin.cs (ForbiddenNetwork):50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)
- [Plugin.cs (ForbiddenProcess):47-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L47-L232)
- [Plugin.cs (ForbiddenReflection):49-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L49-L274)

## Architecture Overview
The system enforces a defense-in-depth model:
- Compile-time reference control blocks dangerous assemblies.
- Runtime static analysis scans for forbidden patterns.
- Executors gate I/O with permission checks, timeouts, and logging.
- Plugin demos illustrate violations and safe alternatives.

```mermaid
sequenceDiagram
participant Tool as "Tool"
participant Exec as "Executor"
participant Perm as "PermissionManager"
participant ACL as "Global ACL"
participant Log as "Audit Logger"
Tool->>Exec : "Request(resource)"
Exec->>Perm : "CheckPermission(type, resource, caller)"
Perm->>ACL : "Evaluate rules (if needed)"
ACL-->>Perm : "Allowed/Denied/AskUser"
alt AskUser
Perm-->>Exec : "AskUser"
Exec->>Tool : "Pause, wait for user decision"
Tool-->>Exec : "Decision"
end
Perm-->>Exec : "Allowed/Denied"
alt Allowed
Exec->>Log : "Record ALLOWED"
Exec-->>Tool : "Success"
else Denied
Exec->>Log : "Record DENIED"
Exec-->>Tool : "Failure"
end
```

**Diagram sources**
- [security.md:49-94](file://docs/en/security.md#L49-L94)

## Detailed Component Analysis

### Static Security Scanner
- Purpose: Detect forbidden patterns and disallow unsafe assembly references in dynamically compiled code.
- Forbidden patterns include direct file IO, process invocation, network access, reflection abuse, environment exit, AppDomain manipulation, thread abort, P/Invoke, unsafe code, and accessing non-public members via reflection.
- Allowed assemblies are explicitly whitelisted; any other reference is flagged as unauthorized.

```mermaid
flowchart TD
Start(["Scan Source"]) --> CheckPatterns["Check Regex Patterns"]
CheckPatterns --> Found{"Violations Found?"}
Found --> |Yes| Record["Record Violations<br/>Worst Severity"]
Found --> |No| CheckRefs["Validate Referenced Assemblies"]
CheckRefs --> RefsOK{"All Allowed?"}
RefsOK --> |Yes| Pass["Pass"]
RefsOK --> |No| Block["Block Compilation"]
Record --> End(["Result"])
Pass --> End
Block --> End
```

**Diagram sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### File I/O Restrictions and Safe Streams
- All file operations must go through DiskExecutor or PermissionedStreamFactory.
- PermissionedStreamFactory validates paths, enforces permission checks, and provides typed read/write helpers for binary and text data.
- DiskExecutor supports read, write, append, delete, list, create, existence checks, file info, and content/file search with safety heuristics.

```mermaid
sequenceDiagram
participant Plugin as "Plugin"
participant PSF as "PermissionedStreamFactory"
participant FS as "FileStream"
participant Perm as "PermissionManager"
participant Log as "Audit Logger"
Plugin->>PSF : "OpenRead/OpenWrite(path)"
PSF->>Perm : "CheckPermission(FileAccess, path)"
Perm-->>PSF : "Allowed/Denied"
alt Allowed
PSF->>FS : "Create FileStream"
PSF-->>Plugin : "PermissionedStream"
Plugin->>Log : "Record access"
else Denied
PSF-->>Plugin : "null"
end
```

**Diagram sources**
- [PermissionedStreamFactory.cs:351-429](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L351-L429)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)
- [DiskExecutor.cs:57-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L57-L83)

**Section sources**
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)

### Network Access Controls
- All outbound network requests must use NetworkExecutor.
- Permission checks, audit logging, timeouts, and request queuing are enforced.
- Plugin demos enumerate forbidden types and show correct usage via NetworkExecutor.

```mermaid
sequenceDiagram
participant Plugin as "Plugin"
participant NE as "NetworkExecutor"
participant Perm as "PermissionManager"
participant Net as "HTTP Client"
participant Log as "Audit Logger"
Plugin->>NE : "Execute(ExecutorRequest)"
NE->>Perm : "CheckPermission(NetworkAccess, url)"
Perm-->>NE : "Allowed/Denied/AskUser"
alt Allowed
NE->>Net : "Send request (timeout)"
Net-->>NE : "Response"
NE->>Log : "Record success/failure"
NE-->>Plugin : "Result"
else Denied
NE->>Log : "Record DENIED"
NE-->>Plugin : "Failure"
end
```

**Diagram sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)

**Section sources**
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [Plugin.cs (ForbiddenNetwork):50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)

### Process Execution Limitations
- Plugins cannot use System.Diagnostics.Process or ProcessStartInfo.
- Use CommandLineExecutor for safe command execution with injection protections, timeouts, and logging.

```mermaid
flowchart TD
Start(["Plugin Command"]) --> Parse["Parse Command"]
Parse --> CheckSep{"Dangerous Separator?"}
CheckSep --> |Yes| Deny["Reject (Injection Risk)"]
CheckSep --> |No| Spawn["Spawn OS Shell"]
Spawn --> Wait["Wait for Exit (Timeout)"]
Wait --> Exit{"Exit Code OK?"}
Exit --> |Yes| LogOK["Log Success"]
Exit --> |No| LogErr["Log Failure + Error"]
LogOK --> End(["Result"])
LogErr --> End
Deny --> End
```

**Diagram sources**
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)

**Section sources**
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [Plugin.cs (ForbiddenProcess):47-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L47-L232)

### Reflection and Interop Security
- Plugins cannot use Type.GetType, Activator.CreateInstance, Assembly.Load/LoadFile/LoadFrom, or Assembly.GetType with string names.
- Use ITypeRegistry and IObjectFactory for type discovery and controlled instantiation.
- Compile-time known types (typeof(X).Assembly) are safe.

```mermaid
classDiagram
class ITypeRegistry {
+FindType(name)
+FindSubtypesOf(baseType)
+FindImplementationsOf(interfaceType)
+RegisterFromAssembly(assembly, baseType)
}
class IObjectFactory {
+CreateInstance<T>()
+CreateInstance(type)
+RegisterAutoFactory(type)
}
class ForbiddenReflectionPlugin {
+OnLoad()
+OnStart()
}
ForbiddenReflectionPlugin --> ITypeRegistry : "discovers types"
ForbiddenReflectionPlugin --> IObjectFactory : "creates instances"
```

**Diagram sources**
- [Plugin.cs (ForbiddenReflection):49-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L49-L274)

**Section sources**
- [Plugin.cs (ForbiddenReflection):49-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L49-L274)

### Plugin Examples: Forbidden Operations and Prevention
- ForbiddenFileIO: Demonstrates banned System.IO APIs and correct PermissionedStreamFactory usage.
- ForbiddenNetwork: Lists banned network types and shows NetworkExecutor usage.
- ForbiddenProcess: Prohibits Process/ProcessStartInfo and recommends CommandLineExecutor.
- ForbiddenReflection: Blocks string-based reflection and suggests ITypeRegistry/IObjectFactory.

**Section sources**
- [Plugin.cs (ForbiddenFileIO):42-200](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L42-L200)
- [Plugin.cs (ForbiddenNetwork):50-309](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L50-L309)
- [Plugin.cs (ForbiddenProcess):47-232](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L47-L232)
- [Plugin.cs (ForbiddenReflection):49-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L49-L274)

## Dependency Analysis
- Executors depend on PermissionManager and ServiceLocator to enforce permissions.
- PermissionedStreamFactory depends on PermissionManager for path and access checks.
- SecurityScanner is independent but informs plugin loader policy.
- Plugin demos reference executors and factories to show correct usage.

```mermaid
graph LR
SS["SecurityScanner"] --> |Scans| Code["Plugin Code"]
PSF["PermissionedStreamFactory"] --> PM["PermissionManager"]
EX1["DiskExecutor"] --> PM
EX2["NetworkExecutor"] --> PM
EX3["CommandLineExecutor"] --> PM
DEMO1["ForbiddenFileIO Demo"] --> PSF
DEMO2["ForbiddenNetwork Demo"] --> EX2
DEMO3["ForbiddenProcess Demo"] --> EX3
DEMO4["ForbiddenReflection Demo"] --> TR["ITypeRegistry/IObjectFactory"]
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)
- [DiskExecutor.cs:700-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L700-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [Plugin.cs (ForbiddenFileIO):165-189](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L165-L189)
- [Plugin.cs (ForbiddenNetwork):258-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L258-L299)
- [Plugin.cs (ForbiddenProcess):187-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L187-L221)
- [Plugin.cs (ForbiddenReflection):219-263](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L219-L263)

**Section sources**
- [security.md:1-377](file://docs/en/security.md#L1-L377)

## Performance Considerations
- Executors isolate threads and maintain queues to avoid cross-executor contention.
- Timeouts prevent hangs; circuit breakers mitigate cascading failures.
- Permission caching reduces repeated prompts and accelerates decisions.
- Static scanning occurs at compile time to avoid runtime overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation blocked by SecurityScanner:
  - Remove forbidden patterns or use allowed APIs.
  - Review forbidden patterns and allowed assemblies lists.
- Permission denied:
  - Adjust Global ACL rules or update user frequency cache.
  - Ensure correct caller ID and resource path normalization.
- Timeout failures:
  - Increase executor timeout or simplify operation.
  - Check for resource exhaustion or slow external services.
- Audit logs:
  - Use the Log Controller to review ALLOWED/DENIED/ASK_USER decisions.
- Plugin loading rejection:
  - Avoid System.IO, System.Net.Http, System.Net.WebSockets, System.Net.Sockets, Microsoft.CodeAnalysis namespaces.
  - Use PermissionedStreamFactory, NetworkExecutor, or CommandLineExecutor.

**Section sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [security.md:289-301](file://docs/en/security.md#L289-L301)
- [security.md:316-351](file://docs/en/security.md#L316-L351)

## Conclusion
Silicon Life Collective secures plugin execution by enforcing strict I/O boundaries, permission checks, and layered static/dynamic scanning. Plugins must use executors and safe factories, and forbidden operations are prevented through compile-time and runtime controls. Following the examples and best practices ensures secure, auditable, and reliable plugin behavior.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Forbidden Operation Detection Algorithms
- Static pattern matching against forbidden regex patterns.
- Assembly reference validation against allowed set.
- IL scanning for MemberRef patterns (e.g., Type.GetType, Activator.CreateInstance, Assembly.Load*).

**Section sources**
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)

### Violation Logging and Automated Responses
- All permission decisions are logged persistently.
- AskUser triggers interactive prompts or random codes depending on platform.
- Frequency cache reduces repeated prompts; Global ACL applies global rules.

**Section sources**
- [security.md:289-301](file://docs/en/security.md#L289-L301)
- [security.md:195-222](file://docs/en/security.md#L195-L222)
- [security.md:167-192](file://docs/en/security.md#L167-L192)

### Secure Coding Practices and Workarounds
- Replace System.IO.File/Directory with PermissionedStreamFactory or DiskExecutor.
- Replace HttpClient/WebClient/HttpWebRequest with NetworkExecutor.
- Replace Process/ProcessStartInfo with CommandLineExecutor.
- Replace string-based reflection with ITypeRegistry/IObjectFactory.
- Prefer SpeedyPack for structured data storage.

**Section sources**
- [Plugin.cs (ForbiddenFileIO):165-189](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L165-L189)
- [Plugin.cs (ForbiddenNetwork):258-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L258-L299)
- [Plugin.cs (ForbiddenProcess):187-221](file://PluginDemo/09-ForbiddenProcess/Plugin.cs#L187-L221)
- [Plugin.cs (ForbiddenReflection):219-263](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L219-L263)
# Security Scanner

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DefaultPermissionCallback.cs](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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

## Introduction
This document explains the SecurityScanner component and its role in enforcing static security policies for dynamically compiled code. It covers:
- Static analysis patterns that detect dangerous constructs, API calls, and security violations
- Allowed and blocked assembly references
- Regex-based pattern matching and custom rule definitions
- Safe vs unsafe code examples and false positive handling strategies
- Performance considerations for large codebases
- Integration points with DynamicBeingLoader and permission callback validation

## Project Structure
The SecurityScanner is part of the compilation pipeline used to vet user-provided C# source before it is persisted or executed. The key components involved are:
- SecurityScanner: regex-based static analyzer and allowed assembly list validator
- DynamicBeingLoader: orchestrates decryption, scanning (on save), reference validation, and compilation
- CompilationCore: Roslyn-based compiler used after security checks pass
- CodeEncryption and BeingCodeFileManager: secure storage of custom code and permission callbacks
- Permission system: IPermissionCallback interface, default implementation, and runtime evaluation via PermissionManager

```mermaid
graph TB
subgraph "Static Security"
SS["SecurityScanner"]
end
subgraph "Dynamic Loading"
DBL["DynamicBeingLoader"]
CC["CompilationCore"]
CE["CodeEncryption"]
BCFM["BeingCodeFileManager"]
end
subgraph "Permissions"
IPCB["IPermissionCallback"]
DPCB["DefaultPermissionCallback"]
PM["PermissionManager"]
end
SS --> DBL
DBL --> CC
DBL --> CE
DBL --> BCFM
PM --> IPCB
PM --> DPCB
```

**Diagram sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Core Components
- SecurityScanner
  - Provides a static scan over source text using precompiled regular expressions
  - Enforces an allowlist of referenced assemblies
  - Produces a result object summarizing pass/fail, violations, and worst severity
- DynamicBeingLoader
  - Orchestrates loading, decrypting, validating, compiling, and persisting custom code and permission callbacks
  - Integrates SecurityScanner on save paths; uses CompilationCore directly for compile-time operations
- Permission System
  - IPermissionCallback defines the contract for domain-specific permission decisions
  - DefaultPermissionCallback implements network, command line, and file access rules
  - PermissionManager evaluates requests through frequency cache, callback, and ACL fallbacks

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Architecture Overview
The scanner sits at the boundary between user-provided code and the compilation/runtime pipeline. It ensures only safe code reaches persistence and execution.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DBL as "DynamicBeingLoader"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant CE as "CodeEncryption"
participant BCFM as "BeingCodeFileManager"
Dev->>DBL : SaveBeingCode(beingId, storage, sourceCode)
DBL->>SS : Scan(sourceCode)
SS-->>DBL : SecurityScanResult(Passed, Violations, WorstSeverity)
alt Passed
DBL->>CE : Encrypt(sourceCode, beingId)
DBL->>BCFM : SaveCode(storage, encryptedBytes)
DBL-->>Dev : true
else Failed
DBL-->>Dev : false
end
```

**Diagram sources**
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)

## Detailed Component Analysis

### SecurityScanner
Responsibilities:
- Pattern-based detection of dangerous constructs
- Assembly reference validation against an allowlist
- Severity tracking for the worst violation found

Key elements:
- BannedPatterns: array of (Regex, description, severity) covering direct IO, process invocation, network bypasses, reflection abuse, AppDomain/thread manipulation, P/Invoke, unsafe blocks, and non-public member access
- AllowedAssemblyNames: strict allowlist of assemblies permitted for dynamic code
- Scan(source): iterates banned patterns, collects violations, logs warnings, tracks worst severity
- ValidateReferences(references): normalizes names and checks against allowlist

```mermaid
classDiagram
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(referencedAssemblies) (bool, string[])
-BannedPatterns : (Regex,string,string)[]
-AllowedAssemblyNames : HashSet~string~
-GetSeverityLevel(severity) int
}
class SecurityScanResult {
+Passed : bool
+Violations : string[]
+WorstSeverity : string
}
SecurityScanner --> SecurityScanResult : "returns"
```

**Diagram sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [SecurityScanner.cs:21-38](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L21-L38)

Implementation notes:
- Patterns are compiled once for performance
- Severity mapping supports “critical”, “high”, “medium”
- Logging provides actionable context for each violation

False positives and tuning:
- If legitimate code triggers a ban, consider narrowing the regex scope or adding a targeted exception path in your own wrapper around SecurityScanner
- Prefer using executors/tools instead of direct APIs to avoid bans

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

### DynamicBeingLoader integration
Responsibilities:
- Decrypts stored code and permission callbacks
- Validates assembly references against SecurityScanner’s allowlist
- Compiles via CompilationCore without re-scanning (scan occurs on save)
- Persists encrypted code and permission callbacks

Integration points:
- SaveBeingCode: runs SecurityScanner.Scan before encryption and persistence
- LoadBeingType and LoadPermissionCallback: validate references and compile
- CompileBeing and CompilePermissionCallback: preview compilation paths

```mermaid
flowchart TD
Start([Save or Load]) --> CheckEncrypted["Check if encrypted code exists"]
CheckEncrypted --> |No| UseDefault["Use default type/callback"]
CheckEncrypted --> |Yes| Decrypt["Decrypt using GUID"]
Decrypt --> ValidateRefs["Validate references via SecurityScanner"]
ValidateRefs --> |Unauthorized| FailRefs["Fail with unauthorized list"]
ValidateRefs --> |OK| Compile["Compile via CompilationCore"]
Compile --> Success{"Compiled successfully?"}
Success --> |Yes| ReturnType["Return compiled type"]
Success --> |No| ReportErrors["Report compilation errors"]
```

**Diagram sources**
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [DynamicBeingLoader.cs:250-301](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L250-L301)
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)

### Permission Callback Validation and Runtime Evaluation
- IPermissionCallback defines Evaluate(callerId, permissionType, resource) returning Allowed, Denied, or AskUser
- DefaultPermissionCallback implements detailed rules for network, command line, and file access
- PermissionManager coordinates frequency cache, callback evaluation, and fallback to GlobalACL or user prompts

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant PM as "PermissionManager"
participant CB as "IPermissionCallback"
participant ACL as "GlobalACL"
participant AH as "IPermissionAskHandler"
Caller->>PM : CheckPermission(callerId, type, resource)
PM->>PM : Query frequency cache
alt Cached decision
PM-->>Caller : Allow/Deny based on cache
else No cache
PM->>CB : Evaluate(...)
alt Callback returns Allow/Deny
PM-->>Caller : Result
else Callback returns AskUser or no callback
alt Curator
PM->>AH : AskUser(...)
AH-->>PM : Decision (+ caching flags)
PM-->>Caller : Decision
else Non-curator
PM->>ACL : Query(...)
ACL-->>PM : Allow/Deny or null
PM-->>Caller : Final decision
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:44-71](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L44-L71)

**Section sources**
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DefaultPermissionCallback.cs:25-692](file://src/SiliconLife.Common/Security/DefaultPermissionCallback.cs#L25-L692)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

### Custom Rule Definitions and Examples
- Dangerous patterns include direct IO, process invocation, network bypasses, reflection abuse, AppDomain/thread manipulation, P/Invoke, unsafe blocks, and non-public member access
- Allowed assemblies restrict dynamic code to a curated set of core libraries and SiliconLife.Core

Safe vs unsafe patterns (descriptive):
- Unsafe: Direct file/directory access via System.IO.File/Directory, Process invocation, HttpWebRequest/WebClient usage, Assembly.LoadFrom/LoadFile, Environment.Exit, AppDomain usage, Thread.Abort, DllImport, unsafe blocks, BindingFlags.NonPublic/Instance
- Safe: Use provided executors and tools for IO/network/process; rely on allowed assemblies; avoid reflection into host internals

Examples from demo plugins (for guidance):
- ForbiddenFileIO demonstrates banned file operations and correct alternatives via PermissionedStreamFactory
- ForbiddenNetwork demonstrates banned network types and correct usage via NetworkExecutor

Note: These demos illustrate anti-patterns and recommended approaches; they do not contain executable forbidden calls.

**Section sources**
- [SecurityScanner.cs:52-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L111)
- [Program.cs:372-390](file://src/SiliconLife.Default/Program.cs#L372-L390)

## Dependency Analysis
- SecurityScanner depends on logging infrastructure and .NET Regex
- DynamicBeingLoader depends on SecurityScanner, CompilationCore, CodeEncryption, and BeingCodeFileManager
- PermissionManager depends on IPermissionCallback implementations and optional ask handler and global ACL

```mermaid
graph LR
SS["SecurityScanner"] --> Log["Logging"]
DBL["DynamicBeingLoader"] --> SS
DBL --> CC["CompilationCore"]
DBL --> CE["CodeEncryption"]
DBL --> BCFM["BeingCodeFileManager"]
PM["PermissionManager"] --> IPCB["IPermissionCallback"]
PM --> DPCB["DefaultPermissionCallback"]
```

**Diagram sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)

## Performance Considerations
- Precompiled Regex: BannedPatterns use RegexOptions.Compiled to reduce per-scan overhead
- Single-pass scan: Iterates patterns once and aggregates violations; worst severity tracked incrementally
- Reference validation: O(n) check against a HashSet for fast membership testing
- Large codebases:
  - Cache results when scanning identical inputs
  - Parallelize scans across independent files
  - Consider tokenization or AST-based checks for complex scenarios to reduce false positives
- Avoid unnecessary allocations by reusing buffers where possible in wrappers around SecurityScanner

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Unauthorized assembly references: Ensure all referenced assemblies are in AllowedAssemblyNames; remove external dependencies or request updates to the allowlist
- Security scan failures on save: Review violations reported by SecurityScanner; refactor to use executors/tools instead of banned APIs
- Permission callback load failures: Verify decrypted code compiles and implements IPermissionCallback; ensure references are allowed
- Unexpected AskUser behavior: Inspect DefaultPermissionCallback rules and adjust policy or implement a custom callback

Operational tips:
- Enable debug logging around SecurityScanner and DynamicBeingLoader to trace decisions
- For persistent permissions, leverage PermissionManager’s frequency cache to reduce repeated prompts

**Section sources**
- [DynamicBeingLoader.cs:166-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L192)
- [DynamicBeingLoader.cs:250-301](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L250-L301)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Conclusion
SecurityScanner enforces a robust, configurable static policy surface for dynamically compiled code. Combined with DynamicBeingLoader’s reference validation and secure storage, and the flexible permission callback system, it provides strong guarantees against unsafe constructs while allowing controlled extensibility. For large-scale environments, adopt caching and parallelization strategies to maintain performance, and continuously refine patterns to balance safety and developer productivity.
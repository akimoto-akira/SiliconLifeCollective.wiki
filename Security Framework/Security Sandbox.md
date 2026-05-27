# Security Sandbox

<cite>
**Referenced Files in This Document**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [security.md](file://docs/en/security.md)
- [07-ForbiddenFileIO\Plugin.cs](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs)
- [08-ForbiddenNetwork\Plugin.cs](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs)
- [10-ForbiddenReflection\Plugin.cs](file://PluginDemo/10-ForbiddenReflection/Plugin.cs)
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
This document explains the security sandbox implementation in Silicon Life Collective. It focuses on the SecurityScanner static analysis, layered compilation defenses, code encryption, dynamic compilation safety, assembly loading restrictions, and the PermissionedStreamFactory for secure I/O. It also covers permission enforcement, policy evaluation, and remediation procedures, with examples drawn from plugin demonstrations.

## Project Structure
The security sandbox spans several subsystems:
- Compilation pipeline with static security scanning and Roslyn-based compilation
- Encrypted storage for compiled code
- Permission system with frequency caching, callbacks, and global ACL
- Secure stream factory for controlled file I/O

```mermaid
graph TB
subgraph "Compilation"
SC["SecurityScanner"]
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
end
subgraph "Security Policy"
PM["PermissionManager"]
UFC["UserFrequencyCache"]
GA["GlobalACL"]
end
subgraph "Secure I/O"
PSF["PermissionedStreamFactory"]
PS["PermissionedStream"]
end
subgraph "Storage"
CE["CodeEncryption"]
end
SC --> DCE
DCE --> CC
PSF --> PS
PM --> GA
PM --> UFC
DCE --> CE
```

**Diagram sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [PermissionedStreamFactory.cs:23-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L487)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [PermissionedStreamFactory.cs:23-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L487)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

## Core Components
- SecurityScanner: Detects dangerous patterns and validates assembly references.
- DynamicCompilationExecutor: Orchestrates security scanning and delegates compilation to CompilationCore.
- CompilationCore: Low-level Roslyn compilation with strict reference control.
- CodeEncryption: AES-256 encryption/decryption for compiled code with PBKDF2-derived keys.
- PermissionedStreamFactory: Enforces permission checks and audit logging for file I/O.
- PermissionManager: Enforces layered permission policies with frequency cache, callback, and ACL.
- GlobalACL: Shared, persistent ACL rule table.
- UserFrequencyCache: High-frequency user decisions with expiration.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [PermissionedStreamFactory.cs:23-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L487)
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

## Architecture Overview
The sandbox enforces a layered defense:
- Compile-time reference control prevents dangerous assemblies from entering the pipeline.
- Runtime static analysis scans source for forbidden patterns.
- Permission system governs I/O, network, and reflection.
- Encrypted storage protects compiled artifacts.

```mermaid
sequenceDiagram
participant Dev as "Developer"
participant DCE as "DynamicCompilationExecutor"
participant SC as "SecurityScanner"
participant CC as "CompilationCore"
participant CE as "CodeEncryption"
Dev->>DCE : "Provide C# source"
DCE->>SC : "Scan(source)"
SC-->>DCE : "SecurityScanResult"
alt "Violations found"
DCE-->>Dev : "Compilation failed with violations"
else "Passed"
DCE->>CC : "Compile(source, filter, refs)"
CC-->>DCE : "CompilationResult(Type, Assembly)"
DCE-->>Dev : "Compiled Type + Assembly"
Dev->>CE : "Encrypt(Assembly bytes)"
CE-->>Dev : "Encrypted bytes"
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)

## Detailed Component Analysis

### SecurityScanner
- Purpose: Static detection of dangerous patterns and assembly reference validation.
- Patterns: Direct file I/O, process invocation, network access, reflection abuse, unsafe code, and host internals access.
- Reference control: Whitelisted assembly names enforced at compile-time.

```mermaid
flowchart TD
Start(["Scan(source)"]) --> CheckRefs["ValidateReferences(names)"]
CheckRefs --> RefsOK{"All allowed?"}
RefsOK --> |No| ReportUnauthorized["Report unauthorized refs"]
RefsOK --> |Yes| ScanPatterns["Scan for banned patterns"]
ScanPatterns --> Found{"Violations found?"}
Found --> |Yes| BuildResult["Build SecurityScanResult(Passed=false)"]
Found --> |No| BuildPass["Build SecurityScanResult(Passed=true)"]
ReportUnauthorized --> BuildResult
BuildResult --> End(["Return"])
BuildPass --> End
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### DynamicCompilationExecutor
- Orchestrates security scanning and compilation.
- Validates references against SecurityScanner’s whitelist.
- Delegates compilation to CompilationCore and returns a CompilationResult with attached SecurityScanResult.

```mermaid
classDiagram
class DynamicCompilationExecutor {
-CompilationCore _compilationCore
-string[] _allowedAssemblyPaths
+Compile<TBase>(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+CreateInstance(result) object?
}
class CompilationCore {
-MetadataReference[] _baseReferences
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(names) (bool, string[])
}
DynamicCompilationExecutor --> SecurityScanner : "uses"
DynamicCompilationExecutor --> CompilationCore : "delegates"
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### CodeEncryption
- AES-256-CBC with PBKDF2-derived key from the being’s GUID.
- Stores salt and IV with ciphertext; supports TryDecrypt/TryDecryptToString.

```mermaid
flowchart TD
A["Encrypt(plain, guid)"] --> B["DeriveKey(guid, salt?)"]
B --> C["AES-256-CBC encrypt"]
C --> D["Concatenate salt + IV + ciphertext"]
D --> E["Return encrypted bytes"]
X["TryDecrypt(bytes, guid)"] --> Y["Extract salt, iv, ciphertext"]
Y --> Z["DeriveKey(guid, salt)"]
Z --> AA["AES-256-CBC decrypt"]
AA --> BB{"Success?"}
BB --> |Yes| CC["Return decrypted bytes"]
BB --> |No| DD["Return false"]
```

**Diagram sources**
- [CodeEncryption.cs:70-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L159)

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

### PermissionedStreamFactory
- Enforces permission checks, audit logging, and path validation for file I/O.
- Provides read, write, and read-write PermissionedStream wrappers around FileStream.

```mermaid
classDiagram
class PermissionedStreamFactory {
+CreateReadStream(callerId, path) PermissionedStream?
+CreateWriteStream(callerId, path, append) PermissionedStream?
+CreateReadWriteStream(callerId, path) PermissionedStream?
-CheckPermission(callerId, path) bool
}
class PermissionedStream {
-Stream _innerStream
+Read/Write(...) methods
+Big/Little endian helpers
+ReadString/WriteString(...)
+ReadVarInt/WriteVarInt(...)
}
PermissionedStreamFactory --> PermissionedStream : "creates"
```

**Diagram sources**
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

**Section sources**
- [PermissionedStreamFactory.cs:23-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L487)

### PermissionManager, GlobalACL, UserFrequencyCache
- PermissionManager evaluates permissions in priority order: frequency cache, callback, curator ask handler, global ACL.
- GlobalACL stores rules persistently and matches by prefix.
- UserFrequencyCache caches frequent decisions with expiration.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant PM as "PermissionManager"
participant UFC as "UserFrequencyCache"
participant CB as "IPermissionCallback"
participant CUR as "Curator Ask Handler"
participant GA as "GlobalACL"
Caller->>PM : "CheckPermission(callerId, type, resource)"
PM->>UFC : "Query(type, resource)"
alt "Cache hit"
UFC-->>PM : "Result"
PM-->>Caller : "Allowed/Denied"
else "Cache miss"
PM->>CB : "Evaluate(callerId, type, resource)"
alt "Not AskUser"
CB-->>PM : "Allowed/Denied"
PM-->>Caller : "Allowed/Denied"
else "AskUser"
PM->>CUR : "AskUser(...)"
alt "Curator"
CUR-->>PM : "User decision"
PM->>UFC : "Record decision"
PM-->>Caller : "Allowed/Denied"
else "Non-curator"
PM->>GA : "Query(type, resource)"
alt "Match"
GA-->>PM : "Allowed/Denied"
PM-->>Caller : "Allowed/Denied"
else "No match"
PM-->>Caller : "Denied (default)"
end
end
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [PermissionManager.cs:27-237](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L237)
- [GlobalACL.cs:56-202](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L202)
- [UserFrequencyCache.cs:58-196](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L196)

### Plugin Demos: Forbidden Operations
- File I/O anti-patterns demonstrate banned System.IO types and correct alternatives using PermissionedStreamFactory.
- Network anti-patterns demonstrate banned network types and correct alternatives using NetworkExecutor.
- Reflection anti-patterns demonstrate banned reflection APIs and correct alternatives using ITypeRegistry/IObjectFactory.

**Section sources**
- [07-ForbiddenFileIO\Plugin.cs:75-190](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L75-L190)
- [08-ForbiddenNetwork\Plugin.cs:87-300](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L87-L300)
- [10-ForbiddenReflection\Plugin.cs:86-274](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L86-L274)

## Dependency Analysis
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore.
- CompilationCore depends on Roslyn and a curated set of metadata references.
- PermissionedStreamFactory depends on PermissionManager for permission checks.
- PermissionManager depends on UserFrequencyCache, GlobalACL, and optional ask handler.
- CodeEncryption is orthogonal to compilation but used for artifact storage.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SC["SecurityScanner"]
DCE --> CC["CompilationCore"]
CC --> Roslyn["Microsoft.CodeAnalysis"]
PSF["PermissionedStreamFactory"] --> PM["PermissionManager"]
PM --> UFC["UserFrequencyCache"]
PM --> GA["GlobalACL"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

**Section sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [PermissionedStreamFactory.cs:476-486](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L476-L486)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)

## Performance Considerations
- Static scanning uses compiled Regex patterns for fast pattern detection.
- CompilationCore emits optimized assemblies with unsafe code disallowed.
- PermissionManager prioritizes in-memory cache and minimal I/O to GlobalACL.
- PermissionedStreamFactory wraps FileStream to avoid redundant allocations and enforce sharing semantics.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Compilation fails with “Unauthorized assembly references”: Ensure code only references whitelisted assemblies enumerated by SecurityScanner.
- Security scan reports violations: Review reported patterns and refactor to use executors or safe APIs.
- Permission denied for file/network: Verify caller’s permission via PermissionManager.EvaluatePermission and adjust GlobalACL rules or user cache.
- Decryption failure: Confirm correct GUID and that encrypted bytes include proper salt/IV header.

**Section sources**
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [DynamicCompilationExecutor.cs:120-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L120-L128)
- [PermissionManager.cs:190-225](file://src/SiliconLife.Core/Security/PermissionManager.cs#L190-L225)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

## Conclusion
The Silicon Life Collective security sandbox combines compile-time reference control, runtime static analysis, strict permission enforcement, and encrypted artifact storage to isolate dynamic code execution. The PermissionedStreamFactory and executors provide safe I/O and network access, while layered policy evaluation ensures predictable and auditable decisions.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Scanning Workflows
- Pre-compilation: SecurityScanner.Scan detects forbidden patterns; ValidateReferences ensures only allowed assemblies are referenced.
- Post-compilation: CompilationCore emits an assembly; artifacts can be encrypted via CodeEncryption.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:131-155](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L131-L155)
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)

### Safe Execution Environment Patterns
- Use PermissionedStreamFactory for all file I/O; avoid direct System.IO types.
- Use NetworkExecutor for all network operations; avoid HttpClient/WebClient/sockets directly.
- Use ITypeRegistry/IObjectFactory for type discovery and instance creation; avoid reflection APIs.

**Section sources**
- [07-ForbiddenFileIO\Plugin.cs:165-189](file://PluginDemo/07-ForbiddenFileIO/Plugin.cs#L165-L189)
- [08-ForbiddenNetwork\Plugin.cs:259-299](file://PluginDemo/08-ForbiddenNetwork/Plugin.cs#L259-L299)
- [10-ForbiddenReflection\Plugin.cs:219-263](file://PluginDemo/10-ForbiddenReflection/Plugin.cs#L219-L263)

### Security Policy Enforcement and Remediation
- Remediation steps:
  - Replace direct I/O with PermissionedStreamFactory.
  - Replace direct network access with NetworkExecutor.
  - Replace reflection with ITypeRegistry/IObjectFactory.
  - Adjust GlobalACL rules or user cache entries as needed.
- Violation detection:
  - Compile-time: Unauthorized assembly references.
  - Runtime: SecurityScanner violations.
  - Operational: PermissionManager denials.

**Section sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [security.md:224-267](file://docs/en/security.md#L224-L267)
# Secure Compilation & Execution

<cite>
**Referenced Files in This Document**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the secure code compilation and execution system used to safely compile, validate, and run user-provided C# code for silicon beings. It covers the CompilationCore engine, the dynamic compilation executor, and the dynamic being loader. It also documents code encryption, compile-time and runtime security validations, sandboxing via restricted references, and runtime permission enforcement. The goal is to enable secure self-evolution of silicon beings while preventing untrusted code from accessing sensitive APIs or performing unsafe operations.

## Project Structure
The secure compilation system spans several core areas:
- Compilation: CompilationCore (Roslyn-based), DynamicCompilationExecutor (with security scanning), DynamicBeingLoader (on-disk encrypted code lifecycle), SecurityScanner (static pattern detection), CodeEncryption (AES-256 with PBKDF2).
- Runtime: CoreHost/CoreHostBuilder (service registration and startup), MainLoop (execution loop and watchdog), PermissionManager/GlobalACL (runtime permission enforcement).
- Executors: ExecutorBase (security boundary for disk/network/command operations).
- Application bootstrap: Program (initialization, hosting, and wiring of services).

```mermaid
graph TB
subgraph "Compilation"
CC["CompilationCore"]
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Runtime"
CH["CoreHost"]
CHB["CoreHostBuilder"]
ML["MainLoop"]
PM["PermissionManager"]
ACL["GlobalACL"]
end
subgraph "Executors"
EB["ExecutorBase"]
end
subgraph "App Bootstrap"
PRG["Program"]
end
PRG --> CHB
CHB --> CH
CH --> ML
CH --> PM
CH --> ACL
DCE --> CC
DBL --> CC
DCE --> SS
DBL --> SS
DBL --> CE
PM --> ACL
PM --> EB
```

**Diagram sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-431](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L431)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CoreHost.cs:22-168](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L168)
- [CoreHostBuilder.cs:21-191](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L21-L191)
- [MainLoop.cs:18-374](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L374)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [Program.cs:149-161](file://src/SiliconLife.Default/Program.cs#L149-L161)

**Section sources**
- [Program.cs:149-161](file://src/SiliconLife.Default/Program.cs#L149-L161)
- [CoreHostBuilder.cs:136-142](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L136-L142)
- [CoreHost.cs:92-96](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L92-L96)

## Core Components
- CompilationCore: Low-level Roslyn-based in-memory compilation with a curated set of metadata references. It compiles C# source into a dynamically linked library, loads it, and returns the first matching type according to a filter.
- DynamicCompilationExecutor: Adds compile-time security scanning and reference validation before delegating to CompilationCore. It supports compiling permission callbacks and normal silicon being types.
- DynamicBeingLoader: Manages encrypted code persistence and loading. It decrypts code, validates references, compiles in-memory, and replaces existing silicon being instances atomically. It also supports permission callback compilation and persistence.
- SecurityScanner: Static analysis that detects dangerous patterns and validates referenced assemblies against an allow-list.
- CodeEncryption: AES-256-CBC encryption/decryption using PBKDF2-derived keys keyed by the silicon being’s GUID.
- Runtime Permission Enforcement: PermissionManager consults a user frequency cache, a domain-specific IPermissionCallback, and GlobalACL to decide access. Executors enforce a security boundary for I/O and network operations.

**Section sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-431](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L431)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

## Architecture Overview
The system enforces layered security:
- Compile-time reference control: Only allowed assemblies are referenced, blocking dangerous APIs at the type level.
- Runtime static analysis: Even if compilation succeeds, code is scanned for prohibited patterns.
- Encrypted storage: Custom code is stored encrypted and decrypted only during load/compile.
- Permission gating: Runtime decisions are made via PermissionManager and GlobalACL, optionally deferring to the user.
- Execution boundary: All AI-initiated operations go through executors.

```mermaid
sequenceDiagram
participant UI as "Web UI"
participant Loader as "DynamicBeingLoader"
participant Scanner as "SecurityScanner"
participant Crypto as "CodeEncryption"
participant Core as "CompilationCore"
participant Host as "CoreHost/MainLoop"
UI->>Loader : "Save custom code (encrypted)"
Loader->>Scanner : "Scan(source)"
Scanner-->>Loader : "SecurityScanResult"
Loader->>Crypto : "Encrypt(source, GUID)"
Crypto-->>Loader : "Encrypted bytes"
Loader-->>UI : "Saved"
UI->>Loader : "Load custom code"
Loader->>Crypto : "Decrypt(bytes, GUID)"
Crypto-->>Loader : "Source code"
Loader->>Loader : "ValidateDefaultReferences()"
Loader->>Core : "Compile(source, filter)"
Core-->>Loader : "CompilationResult(Type, Assembly)"
Loader-->>Host : "Replace being instance"
```

**Diagram sources**
- [DynamicBeingLoader.cs:166-195](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L195)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CoreHost.cs:92-96](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L92-L96)
- [MainLoop.cs:266-268](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L266-L268)

## Detailed Component Analysis

### CompilationCore
CompilationCore encapsulates Roslyn compilation with a minimal, safe set of metadata references. It parses source code, builds a compilation with strict options, emits a DLL to memory, loads it, and selects a matching type via a filter. It intentionally omits unsafe features and restricts references to reduce attack surface.

```mermaid
classDiagram
class CompilationCore {
-ILogger _logger
-MetadataReference[] _baseReferences
+CompilationCore(additionalAssemblies)
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class CompilationResult {
+bool Success
+Type CompiledType
+string[] Errors
+SecurityScanResult SecurityResult
+Assembly GeneratedAssembly
}
CompilationCore --> CompilationResult : "produces"
```

**Diagram sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)

**Section sources**
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CompilationCore.cs:180-195](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L180-L195)

### DynamicCompilationExecutor
DynamicCompilationExecutor performs compile-time security checks and reference validation before delegating to CompilationCore. It supports:
- Compiling silicon being types with a base-type constraint.
- Compiling permission callbacks implementing IPermissionCallback.
- Attaching security scan results to compilation outcomes.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Exec as "DynamicCompilationExecutor"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
Caller->>Exec : "Compile<TBase>(source, hint)"
Exec->>Scanner : "Scan(source)"
Scanner-->>Exec : "SecurityScanResult"
alt "Scan failed"
Exec-->>Caller : "CompilationResult(failure)"
else "Scan passed"
Exec->>Exec : "ValidateReferences()"
Exec->>Core : "Compile(source, filter)"
Core-->>Exec : "CompilationResult"
Exec-->>Caller : "CompilationResult(success)"
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)

### DynamicBeingLoader
DynamicBeingLoader handles the full lifecycle of custom silicon being code:
- Persistence: Saves encrypted code to storage and permission callbacks separately.
- Loading: Decrypts, validates references, compiles in-memory, and replaces the being instance.
- Preview: Compiles without persistence for verification.
- Permission callback management: Independent channel for custom permission logic.

```mermaid
flowchart TD
Start(["Load Being Type"]) --> Read["Read encrypted code from storage"]
Read --> Decrypt{"Decrypt success?"}
Decrypt --> |No| Throw["Throw invalid operation"]
Decrypt --> |Yes| ValidateRefs["ValidateDefaultReferences()"]
ValidateRefs --> RefsOK{"References allowed?"}
RefsOK --> |No| Throw
RefsOK --> |Yes| Compile["Compile via CompilationCore"]
Compile --> CompileOK{"Success?"}
CompileOK --> |No| Throw
CompileOK --> Replace["Replace being instance"]
Replace --> Persist["Persist encrypted code"]
Persist --> End(["Done"])
```

**Diagram sources**
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [DynamicBeingLoader.cs:129-143](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L129-L143)
- [DynamicBeingLoader.cs:166-195](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L195)

**Section sources**
- [DynamicBeingLoader.cs:24-431](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L431)

### CodeEncryption
CodeEncryption provides AES-256-CBC encryption with PBKDF2 key derivation. Keys are derived from the silicon being’s GUID (uppercased) and a random salt, ensuring per-being encryption. The encrypted format includes salt, IV, and ciphertext.

```mermaid
flowchart TD
A["Encrypt(text, GUID)"] --> B["DeriveKey(GUID, salt)"]
B --> C["AES-256-CBC with IV"]
C --> D["Format: [Salt][IV][Ciphertext]"]
D --> E["Return encrypted bytes"]
subgraph "Decryption"
F["TryDecrypt(bytes, GUID)"] --> G["Re-derive key from salt"]
G --> H["Decrypt with AES-256-CBC"]
H --> I{"Valid?"}
I --> |Yes| J["Return plaintext bytes"]
I --> |No| K["Return false"]
end
```

**Diagram sources**
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

**Section sources**
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

### SecurityScanner
SecurityScanner performs static analysis to detect dangerous patterns and validates referenced assemblies against an allow-list. It defines banned regex patterns and an allowed assembly set.

```mermaid
flowchart TD
S["Scan(source)"] --> Loop["For each banned pattern"]
Loop --> Match{"Pattern matches?"}
Match --> |Yes| Violation["Record violation + severity"]
Match --> |No| Next["Next pattern"]
Violation --> Next
Next --> Done["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

### Runtime Permission Enforcement
PermissionManager evaluates permissions using:
- UserFrequencyCache (fast-path for frequent decisions),
- IPermissionCallback (domain-specific rules),
- GlobalACL (shared rules),
- IM ask handler (user prompts for curators).

```mermaid
sequenceDiagram
participant Being as "SiliconBeingBase"
participant PM as "PermissionManager"
participant Cache as "UserFrequencyCache"
participant Callback as "IPermissionCallback"
participant ACL as "GlobalACL"
participant Handler as "IPermissionAskHandler"
Being->>PM : "CheckPermission(caller, type, resource)"
PM->>Cache : "Query(type, resource)"
alt "Cached"
Cache-->>PM : "Result"
PM-->>Being : "Allowed/Denied"
else "Not cached"
PM->>Callback : "Evaluate(caller, type, resource)"
alt "Allowed/Denied"
Callback-->>PM : "Result"
PM-->>Being : "Allowed/Denied"
else "AskUser"
PM->>Handler : "AskUser(caller, type, resource)"
Handler-->>PM : "Decision"
PM-->>Being : "Allowed/Denied"
end
end
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)

**Section sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

### Executors and Sandboxing
Executors provide a security boundary for AI-initiated operations. All disk, network, and command-line actions must go through executors, which enforce timeouts and queue processing.

```mermaid
classDiagram
class ExecutorBase {
-BlockingCollection~ExecutorRequest~ _requestQueue
-Thread _workerThread
+TimeSpan DefaultTimeout
+bool IsRunning
+Execute(request, timeout) ExecutorResult
+Enqueue(request) bool
+Start() void
+Stop() void
#ExecuteCore(request) ExecutorResult
}
```

**Diagram sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

## Dependency Analysis
The system is composed of loosely coupled components with clear responsibilities:
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore.
- DynamicBeingLoader depends on SecurityScanner, CodeEncryption, and CompilationCore.
- CoreHost registers services and starts MainLoop, which ticks subsystems.
- PermissionManager depends on GlobalACL and optional ask handlers.
- Executors provide a boundary around potentially unsafe operations.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> SS
DBL --> CE["CodeEncryption"]
DBL --> CC
PM["PermissionManager"] --> ACL["GlobalACL"]
CH["CoreHost"] --> ML["MainLoop"]
CH --> PM
EB["ExecutorBase"] -.-> PM
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicBeingLoader.cs:30-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30-L42)
- [CoreHost.cs:92-96](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L92-L96)
- [PermissionManager.cs:27-92](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L92)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)

**Section sources**
- [CoreHostBuilder.cs:136-142](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L136-L142)
- [Program.cs:147-148](file://src/SiliconLife.Default/Program.cs#L147-L148)

## Performance Considerations
- CompilationCore emits to memory and uses Release optimization to minimize overhead.
- DynamicCompilationExecutor and DynamicBeingLoader avoid unnecessary disk I/O by validating references and scanning before compilation.
- MainLoop enforces timeouts and circuit breakers to protect the system from slow or stuck components.
- Executors process requests asynchronously with bounded queues and timeouts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Compilation failures: Inspect CompilationResult.Errors and logs; ensure source compiles and references allowed assemblies.
- Security scan failures: Review violations reported by SecurityScanner; adjust code to avoid banned patterns.
- Reference validation failures: Confirm referenced assemblies are in the allowed set; fix imports or remove unsafe references.
- Decryption failures: Verify GUID matches the being and storage is intact; corrupted or mismatched GUIDs cause decryption to fail.
- Permission denials: Check PermissionManager evaluation path and GlobalACL rules; confirm callback logic and user decisions.

**Section sources**
- [DynamicCompilationExecutor.cs:100-109](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L109)
- [DynamicBeingLoader.cs:113-119](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L113-L119)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Conclusion
The secure compilation and execution system combines compile-time reference control, runtime static analysis, encrypted storage, and robust permission enforcement to enable safe self-evolution of silicon beings. By isolating potentially dangerous operations behind executors and enforcing strict policies, the system minimizes risk while allowing flexible customization.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Compilation Pipeline and Security Validation Steps
- Pre-compilation:
  - Security scan for dangerous patterns.
  - Reference validation against allowed assembly names.
- Compilation:
  - Roslyn parse and emit to memory.
  - Type filtering and selection.
- Post-compilation:
  - Optional permission callback compilation.
  - Instance creation and lifecycle management.

**Section sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicBeingLoader.cs:205-234](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L205-L234)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

### Execution Environment Isolation
- Restricted references limit access to core libraries and disallow unsafe namespaces.
- Executors enforce a security boundary for I/O and network operations.
- Runtime permission checks gate access to resources.

**Section sources**
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)
- [ExecutorBase.cs:24-56](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L56)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Examples and Best Practices
- Secure code loading:
  - Use DynamicBeingLoader to persist encrypted code and replace being instances atomically.
  - Validate references before saving or loading.
- Dynamic assembly management:
  - Prefer in-memory compilation for preview; persist only after successful compilation and instance swap.
- Threat mitigation:
  - Keep SecurityScanner patterns up-to-date.
  - Limit allowed assemblies to the minimum required set.
  - Use permission callbacks to define domain-specific rules.

**Section sources**
- [DynamicBeingLoader.cs:166-195](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L166-L195)
- [DynamicBeingLoader.cs:205-234](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L205-L234)
- [security.md:218-261](file://docs/en/security.md#L218-L261)
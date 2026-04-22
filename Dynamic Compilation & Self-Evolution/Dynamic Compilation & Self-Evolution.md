# Dynamic Compilation & Self-Evolution

<cite>
**Referenced Files in This Document**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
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
This document explains the dynamic compilation and self-evolution system that allows silicon beings to generate, compile, validate, and safely replace their own implementations at runtime. It covers the DynamicCompilationExecutor architecture, the CompilationCore compilation engine, SecurityScanner validation, CodeEncryption mechanisms, DynamicBeingLoader functionality, and safe execution patterns. It also documents the evolution workflow, security implications, sandboxing measures, performance characteristics, and practical guidance for implementing self-modification, creating evolution scripts, and managing code versions.

## Project Structure
The dynamic evolution capability spans several modules:
- Compilation subsystem: DynamicCompilationExecutor, CompilationCore, SecurityScanner, CodeEncryption
- Runtime orchestration: MainLoop, SiliconBeingManager
- Lifecycle management: DynamicBeingLoader, SiliconBeingBase, ISiliconBeingFactory
- Tool integration: DynamicCompileTool
- Permission callback evolution: IPermissionCallback

```mermaid
graph TB
subgraph "Compilation"
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Runtime"
ML["MainLoop"]
SBM["SiliconBeingManager"]
end
subgraph "Lifecycle"
DBL["DynamicBeingLoader"]
SBB["SiliconBeingBase"]
ISBF["ISiliconBeingFactory"]
end
subgraph "Integration"
DCT["DynamicCompileTool"]
IPC["IPermissionCallback"]
end
DCT --> DBL
DBL --> CC
DCE --> SS
DCE --> CC
CC --> |"Roslyn"| DCE
DBL --> CE
SBM --> |"Replace"| SBB
ML --> SBM
SBM --> ISBF
DCE --> IPC
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [MainLoop.cs:18-47](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L47)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Core Components
- DynamicCompilationExecutor: Orchestrates compile-time security scanning, validates assembly references, delegates to CompilationCore, and instantiates compiled types. It supports both standard silicon being compilation and stealth permission callback compilation.
- CompilationCore: Low-level Roslyn-based in-memory compiler with strict reference whitelisting and release-optimized emission.
- SecurityScanner: Static pattern-based analyzer detecting dangerous constructs and validates referenced assemblies against an allow-list.
- CodeEncryption: AES-256-CBC encryption/decryption with PBKDF2 key derivation from the being’s GUID for secure persistent storage.
- DynamicBeingLoader: Full lifecycle manager for custom silicon beings: decrypt → validate references → compile → instantiate → persist encrypted. Also handles permission callback evolution.
- SiliconBeingManager: Runtime orchestrator enabling atomic instance replacement and state migration for self-evolution.
- DynamicCompileTool: User-facing tool exposing actions to compile, save, preview, activate, and clear custom code for a silicon being.

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

## Architecture Overview
The system enforces a layered security model:
- Compile-time reference control: restricts assemblies to a whitelist to prevent unsafe APIs at the type level.
- Runtime static analysis: detects dangerous patterns even after successful compilation.
- Encrypted persistence: code is stored encrypted on disk keyed by the being’s GUID.
- Atomic replacement: runtime swaps instances without downtime, rolling back on failure.

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Core as "CompilationCore"
participant Scanner as "SecurityScanner"
participant Crypto as "CodeEncryption"
participant Manager as "SiliconBeingManager"
User->>Tool : "save" or "self_replace" with code
Tool->>Loader : CompileBeing(code)
Loader->>Scanner : Scan(code)
Scanner-->>Loader : SecurityScanResult
Loader->>Core : Compile(code, typeFilter)
Core-->>Loader : CompilationResult
alt success
Tool->>Loader : SaveBeingCode(code)
Loader->>Crypto : Encrypt(code, GUID)
Crypto-->>Loader : encrypted bytes
Loader-->>Tool : success
opt self_replace
Tool->>Manager : ReplaceBeing(GUID, Type)
Manager-->>Tool : success/failure
end
else failure
Loader-->>Tool : errors
end
```

**Diagram sources**
- [DynamicCompileTool.cs:85-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L182)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

## Detailed Component Analysis

### DynamicCompilationExecutor
Responsibilities:
- Pre-compilation security scan and reference validation.
- Delegation to CompilationCore for in-memory compilation.
- Type discovery and instantiation of compiled types.
- Specialized path for IPermissionCallback stealth compilation.

Key behaviors:
- Validates assembly references against a curated allow-list before compilation.
- Uses SecurityScanner to detect dangerous patterns.
- Selects target type by inheritance from a base type or interface.
- Provides a static helper to instantiate compiled types.

```mermaid
classDiagram
class DynamicCompilationExecutor {
-ILogger _logger
-CompilationCore _compilationCore
-string[] _allowedAssemblyPaths
+Compile<TBase>(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+CreateInstance(result) object?
}
class CompilationCore {
-ILogger _logger
-MetadataReference[] _baseReferences
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class SecurityScanner {
<<static>>
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(names) (bool, string[])
}
class CodeEncryption {
<<static>>
+GuidToPassword(guid) string
+DeriveKey(guid, salt) (key, salt)
+Encrypt(bytes, guid) byte[]
+TryDecrypt(bytes, guid, out bytes) bool
}
class DynamicBeingLoader {
+LoadBeingType(beingId, dir) Type?
+SaveBeingCode(beingId, dir, code) bool
+CompileBeing(code, beingId) CompilationResult
+LoadPermissionCallback(beingId, dir) CompilationResult
}
class SiliconBeingManager {
+ReplaceBeing(beingId, newType) bool
}
DynamicCompilationExecutor --> CompilationCore : "delegates"
DynamicCompilationExecutor --> SecurityScanner : "scans"
DynamicCompilationExecutor --> CodeEncryption : "not used here"
DynamicCompilationExecutor --> SiliconBeingManager : "not used here"
DynamicBeingLoader --> CompilationCore : "delegates"
DynamicBeingLoader --> CodeEncryption : "encrypts"
DynamicBeingLoader --> SecurityScanner : "scans"
SiliconBeingManager --> SiliconBeingBase : "replaces"
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)

### CompilationCore
Responsibilities:
- Provides a minimal Roslyn compilation pipeline with a restricted reference set.
- Emits optimized assemblies to memory and loads them for type discovery.
- Enforces allow-listed references to prevent unsafe APIs.

Key behaviors:
- Builds a base reference list including core libraries and optional JSON/Regex/LINQ.
- Parses source with C# 13 language features.
- Emits a dynamically linked library with Release optimization and unsafe disabled.
- Discovers target types via a filter function.

```mermaid
flowchart TD
Start(["Compile Entry"]) --> Parse["Parse source with Roslyn"]
Parse --> BuildRefs["Build base + additional references"]
BuildRefs --> Emit["Emit assembly to memory"]
Emit --> Success{"Emit success?"}
Success --> |No| ReturnErrors["Return diagnostics as errors"]
Success --> |Yes| Load["Load assembly from memory"]
Load --> Filter["Apply type filter"]
Filter --> Found{"Target type found?"}
Found --> |No| NoType["Return 'no matching type'"]
Found --> |Yes| ReturnOk["Return CompilationResult with type"]
ReturnErrors --> End(["Exit"])
NoType --> End
ReturnOk --> End
```

**Diagram sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)

### SecurityScanner
Responsibilities:
- Detects dangerous patterns in source code using regular expressions.
- Validates referenced assemblies against an allow-list to prevent unsafe APIs.

Key behaviors:
- Maintains a banned-pattern list covering direct IO, process invocation, reflection abuse, P/Invoke, unsafe code, and environment termination.
- Defines an allowed assembly name set aligned with the reference whitelist.
- Returns a SecurityScanResult indicating pass/fail and worst severity.

```mermaid
flowchart TD
Start(["Scan Entry"]) --> Iterate["Iterate banned patterns"]
Iterate --> Match{"Pattern match?"}
Match --> |Yes| Record["Record violation + severity"]
Match --> |No| Next["Next pattern"]
Record --> Next
Next --> Done{"Done scanning?"}
Done --> |No| Iterate
Done --> |Yes| CheckRefs["Validate referenced assemblies"]
CheckRefs --> Return["Return SecurityScanResult"]
Return --> End(["Exit"])
```

**Diagram sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### CodeEncryption
Responsibilities:
- Encrypts and decrypts source code using AES-256-CBC with PBKDF2-derived keys.
- Uses the being’s GUID (uppercase) as the password for key derivation.

Key behaviors:
- Generates random salt and IV per encryption.
- Outputs a deterministic format: [salt][iv][ciphertext].
- Provides TryDecrypt/TryDecryptToString helpers with robust error handling.

```mermaid
flowchart TD
Start(["Encrypt Entry"]) --> Derive["Derive key from GUID + salt"]
Derive --> AES["AES-256-CBC setup"]
AES --> Encrypt["Encrypt plaintext"]
Encrypt --> Concat["Concatenate [salt][iv][ciphertext]"]
Concat --> Return(["Return encrypted bytes"])
Return --> End(["Exit"])
```

**Diagram sources**
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

### DynamicBeingLoader
Responsibilities:
- Full lifecycle management for custom silicon beings: decrypt → validate references → compile → instantiate → persist encrypted.
- Supports both standard being code and stealth permission callback code.
- Provides preview/compile-only modes for verification prior to persistence.

Key behaviors:
- Validates default references against the allow-list before compilation.
- Uses CodeEncryption for secure storage and retrieval.
- Compiles via CompilationCore without additional security scanning (trusted path).
- Offers helpers to preview saved code and delete saved code.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Loader as "DynamicBeingLoader"
participant Crypto as "CodeEncryption"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
Caller->>Loader : SaveBeingCode(beingId, dir, code)
Loader->>Scanner : Scan(code)
Scanner-->>Loader : SecurityScanResult
alt passed
Loader->>Crypto : Encrypt(code, GUID)
Crypto-->>Loader : encrypted bytes
Loader-->>Caller : success
else failed
Loader-->>Caller : failure
end
Caller->>Loader : LoadBeingType(beingId, dir)
Loader->>Crypto : TryDecryptToString(encrypted, GUID)
Crypto-->>Loader : plaintext or null
alt decrypted
Loader->>Loader : ValidateDefaultReferences()
Loader->>Core : Compile(source, filter)
Core-->>Loader : CompilationResult
alt success
Loader-->>Caller : Type
else failed
Loader-->>Caller : null/error
end
else failed
Loader-->>Caller : throws
end
```

**Diagram sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

### Evolution Workflow and Safe Execution Patterns
Atomic replacement ensures safety:
- Compile in memory and validate.
- Instantiate new type and migrate state from old to new.
- Swap registrations and persist encrypted code.
- Roll back on any failure.

```mermaid
sequenceDiagram
participant Manager as "SiliconBeingManager"
participant Old as "Old Instance"
participant New as "New Instance"
participant Runner as "Runner Registry"
Manager->>Old : Capture state
Manager->>New : Construct with state
Manager->>Runner : Remove old runner
Manager->>Runner : Add new runner
Manager-->>Manager : Persist encrypted code
Note over Manager : Atomic swap and rollback on failure
```

**Diagram sources**
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

**Section sources**
- [SiliconBeingManager.cs:305-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L305-L420)

### Permission Callback Evolution
- DynamicCompilationExecutor supports compiling IPermissionCallback implementations.
- SiliconBeingManager can replace a being’s permission callback with a compiled type.
- Stealth channel: compiled callbacks are injected without AI awareness.

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "DynamicCompileTool"
participant DCE as "DynamicCompilationExecutor"
participant Manager as "SiliconBeingManager"
participant PM as "PermissionManager"
User->>Tool : "compile" or "save" for IPermissionCallback
Tool->>DCE : CompilePermissionCallback(code)
DCE-->>Tool : CompilationResult(Type)
User->>Tool : "activate" or "self_replace"
Tool->>Manager : ReplacePermissionCallback(beingId, Type)
Manager->>PM : SetCustomCallback(callback)
PM-->>Manager : applied
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [DynamicCompilationExecutor.cs:175-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L175-L232)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Dependency Analysis
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore.
- DynamicBeingLoader depends on CodeEncryption, SecurityScanner, and CompilationCore.
- SiliconBeingManager depends on ISiliconBeingFactory and manages runtime instance replacement.
- DynamicCompileTool integrates UI/tooling with DynamicBeingLoader and SiliconBeingManager.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> CE["CodeEncryption"]
DBL --> SS
DBL --> CC
DCT["DynamicCompileTool"] --> DBL
DCT --> SBM["SiliconBeingManager"]
SBM --> ISBF["ISiliconBeingFactory"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L159)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)

## Performance Considerations
- CompilationCore emits Release-optimized assemblies to minimize runtime overhead.
- In-memory emission avoids disk I/O during preview/activation flows.
- MainLoop enforces timeouts and circuit breakers to protect the system from slow or stuck beings.
- Encryption/decryption occurs only on persistence and loading, not during runtime execution.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation fails with reference errors: Ensure code only references allowed assemblies validated by the system.
- Security scan failures: Review banned patterns and adjust code to avoid direct IO, reflection abuse, P/Invoke, unsafe blocks, or environment termination.
- Decryption failures: Verify the GUID matches the original owner; corrupted files will fail to decrypt.
- Instantiation failures: Confirm the compiled type inherits the required base type and has a compatible constructor signature.
- Permission callback not applied: Verify the compiled type implements the required interface and constructor signature.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [DynamicCompilationExecutor.cs:239-254](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L239-L254)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

## Conclusion
The dynamic compilation system provides a secure, auditable, and atomic pathway for silicon beings to evolve themselves. By combining compile-time reference control, runtime static analysis, encrypted persistence, and atomic instance replacement, it balances flexibility with safety. Developers can implement self-modification capabilities, create evolution scripts, and manage versions with confidence, knowing the system enforces strong sandboxing and rollback guarantees.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples and Best Practices
- Implementing self-modification:
  - Use DynamicCompileTool actions to compile, preview, save, and activate custom code.
  - Prefer incremental changes and compile-only previews before activation.
- Creating evolution scripts:
  - Keep scripts small and focused; leverage the allow-listed APIs.
  - Avoid reflection, unsafe code, and direct IO; use provided executors/tools instead.
- Managing code versions:
  - Store only the latest version; previous versions remain encrypted on disk.
  - Use preview flows to validate changes before replacing the active instance.

**Section sources**
- [DynamicCompileTool.cs:85-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L265)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)

### Security Best Practices
- Always run security scans before saving or activating code.
- Restrict references to the allow-list; avoid importing third-party assemblies.
- Use encrypted storage for sensitive code; never hardcode secrets in source.
- Validate constructor signatures for compiled types to prevent injection attacks.
- Monitor logs for warnings and errors during compilation and replacement.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
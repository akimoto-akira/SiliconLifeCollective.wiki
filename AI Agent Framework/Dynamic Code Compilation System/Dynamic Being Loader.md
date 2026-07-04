# Dynamic Being Loader

<cite>
**Referenced Files in This Document**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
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
This document explains the DynamicBeingLoader orchestrator and its complete lifecycle from encrypted code storage to runtime instantiation. It covers:
- Decryption using being-specific keys derived from GUIDs
- Security scanning for persistence-time validation
- Assembly reference validation against an allowlist
- In-memory compilation via Roslyn
- Type discovery for both silicon being implementations and permission callbacks
- Persistence, preview compilation, error recovery, and fallback mechanisms
- Integration with storage backends through IStorage

The loader supports two workflows:
- Silicon being code workflow (code.enc): load, decrypt, compile, discover a type inheriting SiliconBeingBase, and optionally replace the running instance
- Permission callback workflow (permission.enc): load, decrypt, compile, discover an implementation of IPermissionCallback, and inject it into the being’s PermissionManager

## Project Structure
The DynamicBeingLoader is part of the Compilation subsystem and integrates with SiliconBeing orchestration and Storage abstractions.

```mermaid
graph TB
subgraph "Compilation"
DBL["DynamicBeingLoader"]
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
DCE["DynamicCompilationExecutor"]
end
subgraph "SiliconBeing"
SBB["SiliconBeingBase"]
SBM["SiliconBeingManager"]
BCFM["BeingCodeFileManager"]
IPCB["IPermissionCallback"]
end
subgraph "Storage"
IST["IStorage"]
end
subgraph "Common"
DSF["DefaultSiliconBeingFactory"]
DCT["DynamicCompileTool"]
end
DBL --> CC
DBL --> SS
DBL --> CE
DBL --> IST
DBL --> BCFM
DBL --> SBB
DBL --> IPCB
DCE --> CC
DCE --> SS
SBM --> SBB
SBM --> IPCB
DSF --> IST
DCT --> DBL
DCT --> SBM
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

## Core Components
- DynamicBeingLoader: Orchestrates loading, decryption, validation, compilation, and type discovery for both being code and permission callbacks. Provides save/preview/delete helpers.
- CodeEncryption: AES-256-CBC encryption/decryption with PBKDF2 key derivation per being GUID; output format includes salt + IV + ciphertext.
- SecurityScanner: Static pattern-based security scan and assembly reference allowlist validation.
- CompilationCore: Low-level Roslyn compilation engine without security checks; returns a target type based on a filter function.
- DynamicCompilationExecutor: Higher-level executor that performs security scanning and reference validation before delegating to CompilationCore.
- BeingCodeFileManager: Utility for saving/loading encrypted code blobs via IStorage.
- IPermissionCallback: Interface for custom permission decisions.
- SiliconBeingBase: Base class for all beings; used as the target base type for dynamic being code.
- IStorage: Key-value storage abstraction used by loaders and managers.
- SiliconBeingManager: Runtime manager that can replace a running being with a compiled type or update its permission callback.
- DefaultSiliconBeingFactory: Creates and configures default beings and their storage.
- DynamicCompileTool: Tool exposing preview/activate flows that use DynamicBeingLoader and SiliconBeingManager.

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

## Architecture Overview
The loader composes multiple stages:
- Persistence path: source code -> security scan -> encrypt -> write to storage
- Load path: read encrypted blob -> decrypt with being GUID -> validate references -> compile -> discover type -> return or replace runtime instance
- Preview path: compile without persisting to verify correctness
- Permission callback path: independent channel for IPermissionCallback implementations

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Scan as "SecurityScanner"
participant Core as "CompilationCore"
participant Store as "IStorage"
participant Manager as "SiliconBeingManager"
Note over Client,Store : Silicon Being Code Lifecycle
Client->>Loader : SaveBeingCode(beingId, storage, source)
Loader->>Scan : Scan(source)
alt Passed
Loader->>Enc : Encrypt(source, beingId)
Loader->>Store : Write("code.enc", encrypted)
else Failed
Loader-->>Client : false (not saved)
end
Client->>Loader : LoadBeingType(beingId, storage)
Loader->>Store : Read("code.enc")
alt Found
Loader->>Enc : TryDecryptToString(encrypted, beingId)
Loader->>Scan : ValidateReferences(...)
Loader->>Core : Compile(source, filter=SiliconBeingBase subtype)
Core-->>Loader : CompilationResult
alt Success
Loader-->>Client : CompiledType
Client->>Manager : ReplaceBeing(beingId, CompiledType)
else Failure
Loader-->>Client : throw InvalidOperationException
end
else Not found
Loader-->>Client : null (use default)
end
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

## Detailed Component Analysis

### DynamicBeingLoader Orchestration
Responsibilities:
- Check presence of custom code or permission callback files
- Decrypt stored code using being-specific keys
- Validate assembly references against allowed list
- Compile via CompilationCore without additional scanning (for trusted persisted code)
- Discover target types:
  - For being code: first non-abstract type assignable from SiliconBeingBase
  - For permission callback: first non-abstract type implementing IPermissionCallback
- Provide preview compilation and persistence helpers
- Delete custom artifacts to revert to defaults

Key methods:
- HasCustomCode / HasCustomPermissionCallback: existence checks
- LoadBeingType: full load pipeline for being code
- CompileBeing: preview compilation for being code
- SaveBeingCode: scan -> encrypt -> persist
- LoadPermissionCallback: load and compile permission callback
- CompilePermissionCallback: preview compilation for permission callback
- GetPermissionCallbackSourceCode: read and decrypt for editing UI
- SavePermissionCallback: scan -> encrypt -> persist
- DeleteCustomCode / DeleteCustomPermissionCallback: cleanup

Error handling and fallback:
- Missing code returns null (default behavior)
- Decryption failures raise exceptions indicating corruption or wrong GUID
- Unauthorized references cause immediate failure
- Compilation errors are logged and surfaced to callers

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

#### Class Diagram: DynamicBeingLoader and Dependencies
```mermaid
classDiagram
class DynamicBeingLoader {
+HasCustomCode(storage) bool
+LoadBeingType(beingId, storage) Type?
+CompileBeing(sourceCode, beingId) CompilationResult
+SaveBeingCode(beingId, storage, sourceCode) bool
+HasCustomPermissionCallback(storage) bool
+LoadPermissionCallback(beingId, storage) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+GetPermissionCallbackSourceCode(beingId, storage) string
+SavePermissionCallback(beingId, storage, sourceCode) bool
+DeleteCustomCode(storage) bool
+DeleteCustomPermissionCallback(storage) bool
}
class CompilationCore {
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(referencedAssemblies) (bool, string[])
}
class CodeEncryption {
+Encrypt(plainText, guid) byte[]
+TryDecryptToString(encryptedBytes, guid, out text) bool
}
class IStorage {
<<interface>>
+Read~T~(key) T[]
+Write~T~(key, data) void
+Exists(key) bool
+Delete(key) void
+ListKeys(prefix) IEnumerable~string~
}
class BeingCodeFileManager {
+SaveCode(storage, encryptedCode) bool
+LoadCode(storage) byte[]?
+CodeExists(storage) bool
+DeleteCode(storage) bool
}
class SiliconBeingBase
class IPermissionCallback
DynamicBeingLoader --> CompilationCore : "uses"
DynamicBeingLoader --> SecurityScanner : "uses"
DynamicBeingLoader --> CodeEncryption : "uses"
DynamicBeingLoader --> IStorage : "reads/writes"
DynamicBeingLoader --> BeingCodeFileManager : "uses"
DynamicBeingLoader --> SiliconBeingBase : "type filter"
DynamicBeingLoader --> IPermissionCallback : "type filter"
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)

### Encryption and Being-Specific Keys
- Key derivation: PBKDF2 with salt and iterations; password is uppercase GUID string
- Output format: [Salt (16 bytes)] [IV (16 bytes)] [Ciphertext]
- Decryption uses same salt and IV to re-derive key from being GUID
- Errors during decryption indicate corrupted data or mismatched GUID

Use cases:
- Persisting code.enc and permission.enc safely per being
- Ensuring only the correct being can decrypt its own code

**Section sources**
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)

### Security Scanning and Assembly Reference Validation
- Pattern-based static analysis blocks dangerous constructs (direct IO, process invocation, reflection abuse, unsafe code, P/Invoke, etc.)
- Allowed assembly names enforced at compile time to prevent unauthorized dependencies
- Two modes:
  - Pre-save scanning for user-provided code
  - Reference validation for persisted code loads and previews

Integration points:
- SaveBeingCode and SavePermissionCallback call scanner before encryption/persistence
- LoadBeingType and CompilePermissionCallback validate references before compilation

**Section sources**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)

### Compilation and Type Discovery
- Uses Roslyn via CompilationCore with strict options (no unsafe, release optimization)
- Type discovery filters:
  - Being code: first non-abstract subclass of SiliconBeingBase
  - Permission callback: first non-abstract implementer of IPermissionCallback
- Returns CompilationResult with success flag, errors, optional generated assembly, and security result when applicable

Preview vs production:
- CompileBeing and CompilePermissionCallback perform preview-only compilation (no persistence)
- LoadBeingType and LoadPermissionCallback operate on persisted encrypted code

**Section sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)

### Silicon Being Code Workflow
End-to-end flow:
- Persistence:
  - Security scan -> encrypt with being GUID -> write code.enc
- Loading:
  - Read code.enc -> decrypt -> validate references -> compile -> discover type -> return
- Activation:
  - Caller may replace the running being with the new compiled type via SiliconBeingManager.ReplaceBeing
- Fallback:
  - If no custom code exists, loader returns null and the system uses the default being implementation

Example usage paths:
- Save and activate via tooling:
  - DynamicCompileTool reads saved code, compiles, and calls ReplaceBeing
- Manual preview:
  - Use CompileBeing to verify correctness before saving

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

#### Sequence: Activate Saved Being Code
```mermaid
sequenceDiagram
participant User as "User/Tool"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Core as "CompilationCore"
participant Manager as "SiliconBeingManager"
User->>Tool : Request to activate saved code
Tool->>Loader : CompileBeing(decryptedSavedCode, beingId)
Loader->>Enc : TryDecryptToString(code.enc, beingId)
Loader->>Core : Compile(source, filter=SiliconBeingBase subtype)
Core-->>Loader : CompilationResult
alt Success
Loader-->>Tool : CompiledType
Tool->>Manager : ReplaceBeing(beingId, CompiledType)
Manager-->>Tool : true/false
else Failure
Loader-->>Tool : CompilationResult(errors)
end
```

**Diagram sources**
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

### Permission Callback Workflow
Independent channel for customizing permission decisions:
- Persistence:
  - Security scan -> encrypt with being GUID -> write permission.enc
- Loading:
  - Read permission.enc -> decrypt -> validate references -> compile -> discover IPermissionCallback type
- Injection:
  - SiliconBeingManager.ReplacePermissionCallback instantiates the callback and sets it on the being’s PermissionManager
- Reset:
  - SiliconBeingManager.ResetPermissionCallback restores the system default

Notes:
- The loader does not perform security scanning for persisted permission callbacks; it assumes prior validation at save time
- Preview compilation is available to validate changes before saving

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)

#### Flowchart: Permission Callback Load and Inject
```mermaid
flowchart TD
Start(["Start"]) --> Read["Read permission.enc from storage"]
Read --> Exists{"Found?"}
Exists -- "No" --> ReturnFail["Return CompilationResult(failure, 'No file')"]
Exists -- "Yes" --> Decrypt["Decrypt with being GUID"]
Decrypt --> DecryptOK{"Success?"}
DecryptOK -- "No" --> ReturnDecErr["Return CompilationResult(failure, 'Decrypt failed')"]
DecryptOK -- "Yes" --> ValidateRefs["Validate assembly references"]
ValidateRefs --> RefsOK{"Allowed?"}
RefsOK -- "No" --> ReturnRefErr["Return CompilationResult(failure, 'Unauthorized refs')"]
RefsOK -- "Yes" --> Compile["Compile and find IPermissionCallback impl"]
Compile --> CompOK{"Success?"}
CompOK -- "No" --> ReturnCompErr["Return CompilationResult(failure, 'Errors')"]
CompOK -- "Yes" --> Inject["ReplacePermissionCallback(beingId, type)"]
Inject --> End(["Done"])
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

### Error Recovery and Fallback Mechanisms
- No custom code present: LoadBeingType returns null; system continues with default being
- Decryption failure: throws exception indicating corruption or wrong GUID; caller should fall back to default
- Unauthorized references: immediate failure; do not proceed to compilation
- Compilation failure: logs errors and returns/throws; caller should revert to default or prompt correction
- Deletion of custom artifacts: DeleteCustomCode/DeleteCustomPermissionCallback remove overrides so defaults apply

Operational guidance:
- Always handle null returns and exceptions gracefully
- Use preview compilation to catch issues before persistence
- After failures, consider calling ReplaceWithDefault to restore stability

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

### Integration with Storage Backends
- All persistence operations go through IStorage, enabling pluggable backends (e.g., filesystem, SpeedyPack)
- BeingCodeFileManager abstracts reading/writing code.enc; permission callback writes directly to permission.enc
- DefaultSiliconBeingFactory resolves per-being storage directories and wires up services

Best practices:
- Ensure storage backend supports binary writes for encrypted blobs
- Verify key uniqueness per being (GUID) to avoid cross-decryption

**Section sources**
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)

## Dependency Analysis
High-level relationships:
- DynamicBeingLoader depends on CodeEncryption, SecurityScanner, CompilationCore, and IStorage
- SiliconBeingManager consumes compiled types to replace running instances and inject permission callbacks
- DynamicCompilationExecutor provides a higher-level API that wraps SecurityScanner and CompilationCore
- DefaultSiliconBeingFactory creates beings and manages their storage and services

```mermaid
graph LR
DBL["DynamicBeingLoader"] --> CC["CompilationCore"]
DBL --> SS["SecurityScanner"]
DBL --> CE["CodeEncryption"]
DBL --> IST["IStorage"]
DBL --> BCFM["BeingCodeFileManager"]
DBL --> SBB["SiliconBeingBase"]
DBL --> IPCB["IPermissionCallback"]
DCE["DynamicCompilationExecutor"] --> CC
DCE --> SS
SBM["SiliconBeingManager"] --> SBB
SBM --> IPCB
DSF["DefaultSiliconBeingFactory"] --> IST
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IStorage.cs](file://src/SiliconLife.Core/Storage/IStorage.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)

## Performance Considerations
- Compilation is CPU-intensive; prefer caching results where appropriate and using preview mode sparingly
- Encryption/decryption involves PBKDF2; keep being IDs stable to avoid unnecessary re-encryption
- Avoid frequent reloads; batch updates and minimize hot-path recompilation
- Keep allowed assembly list minimal to reduce reference resolution overhead

## Troubleshooting Guide
Common issues and resolutions:
- Decryption fails:
  - Cause: corrupted code.enc or changed being GUID
  - Action: delete custom code to revert to default; ensure being ID remains consistent
- Unauthorized assembly references:
  - Cause: referenced assemblies not in allowed list
  - Action: adjust code to use allowed APIs or extend allowlist if necessary
- Compilation errors:
  - Cause: syntax/type errors or missing types
  - Action: use preview compilation to diagnose and fix; check error messages
- Permission callback not applied:
  - Cause: constructor mismatch or instantiation failure
  - Action: ensure IPermissionCallback implements required constructor; inspect logs for instantiation errors
- Reverting to default:
  - Use deletion helpers or ReplaceWithDefault to restore default behavior

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)

## Conclusion
DynamicBeingLoader provides a secure, extensible mechanism to evolve silicon beings at runtime. By combining being-specific encryption, static security scanning, strict assembly reference validation, and Roslyn-based compilation, it enables safe customization while preserving system stability. The dual workflows for being code and permission callbacks offer flexible control surfaces, and robust error handling ensures graceful fallbacks to defaults when needed.
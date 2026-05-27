# Evolution & Self-Modification

<cite>
**Referenced Files in This Document**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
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
This document explains how silicon beings in the system can evolve and self-modify safely. It covers the dynamic compilation pipeline, code encryption, security scanning, safe code replacement, and the underlying CompilationCore infrastructure. It also documents the self-evolution mechanism that allows agents to modify their own code, the permission and trust model for self-updates, and practical workflows for code modification, validation, and rollback.

## Project Structure
The evolution and self-modification capabilities are implemented across several modules:
- Compilation pipeline: DynamicCompilationExecutor, CompilationCore, SecurityScanner, CodeEncryption
- Runtime loader and replacement: DynamicBeingLoader, SiliconBeingManager
- Agent model and storage: SiliconBeingBase, BeingCodeFileManager
- Permission and trust model: IPermissionCallback, PermissionManager
- Practical tooling: DynamicCompileTool

```mermaid
graph TB
subgraph "Compilation Pipeline"
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Runtime Loader & Replacement"
DBL["DynamicBeingLoader"]
SBM["SiliconBeingManager"]
end
subgraph "Agent Model & Storage"
SBB["SiliconBeingBase"]
BCFM["BeingCodeFileManager"]
end
subgraph "Permission & Trust"
IPC["IPermissionCallback"]
PM["PermissionManager"]
end
subgraph "Tooling"
DCT["DynamicCompileTool"]
end
DCT --> DBL
DCT --> DCE
DCT --> CE
DCT --> BCFM
DCT --> SBM
DCE --> SS
DCE --> CC
DBL --> CC
DBL --> CE
DBL --> SS
SBM --> SBB
SBM --> PM
PM --> IPC
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-428](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L428)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [DynamicCompileTool.cs:22-323](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L323)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-428](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L428)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [DynamicCompileTool.cs:22-323](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L323)

## Core Components
- DynamicCompilationExecutor: Orchestrates security scanning and compilation for general-purpose dynamic code, returning a CompilationResult with the compiled type and attached security scan outcome.
- DynamicBeingLoader: Manages loading, compiling, and persisting custom code for silicon beings, including encrypted storage and permission callback handling.
- CompilationCore: Low-level Roslyn-based compiler that compiles C# in-memory without security scanning or permission checks; used internally by both executors.
- SecurityScanner: Static analysis that detects dangerous patterns and validates assembly references.
- CodeEncryption: AES-256 encryption/decryption for storing custom code, keyed by the being’s GUID.
- SiliconBeingManager: Replaces a being’s implementation atomically, migrating state and updating permission managers.
- PermissionManager and IPermissionCallback: Define the trust model and permission evaluation chain for self-updates and runtime operations.

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-428](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L428)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Architecture Overview
The system enforces a layered security model for self-evolution:
- Compile-time reference control: restricts allowed assemblies to prevent dangerous operations at the type level.
- Runtime static analysis: scans code for prohibited patterns even after successful compilation.
- Encrypted storage: code is stored encrypted with a key derived from the being’s GUID.
- Atomic replacement: new code is compiled in memory, validated, and swapped atomically with state migration.

```mermaid
sequenceDiagram
participant Agent as "Silicon Being"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Core as "CompilationCore"
participant Sec as "SecurityScanner"
participant Enc as "CodeEncryption"
participant Store as "IStorage"
participant Manager as "SiliconBeingManager"
Agent->>Tool : "action='save' with code"
Tool->>Loader : "CompileBeing(code)"
Loader->>Sec : "Scan(code)"
Sec-->>Loader : "SecurityScanResult"
Loader->>Core : "Compile(sourceCode, filter)"
Core-->>Loader : "CompilationResult"
Loader->>Enc : "Encrypt(code, beingId)"
Enc-->>Loader : "encrypted bytes"
Loader->>Store : "SaveCode(encrypted)"
Store-->>Loader : "success"
Loader-->>Tool : "CompilationResult"
Agent->>Tool : "action='self_replace' with code"
Tool->>Loader : "CompileBeing(code)"
Loader->>Enc : "Encrypt(code, beingId)"
Enc-->>Loader : "encrypted bytes"
Loader->>Store : "SaveCode(encrypted)"
Tool->>Manager : "ReplaceBeing(beingId, type)"
Manager-->>Tool : "success"
```

**Diagram sources**
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:202-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L202-L231)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

**Section sources**
- [security.md:224-267](file://docs/en/security.md#L224-L267)
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:202-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L202-L231)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

## Detailed Component Analysis

### DynamicCompilationExecutor
- Purpose: Compile C# code with security scanning and return a CompilationResult.
- Security scanning: Runs SecurityScanner.Scan before compilation; validates assembly references against an allowed set.
- Compilation: Delegates to CompilationCore and filters the compiled assembly to find a type matching a base type or interface.
- Permission callback compilation: Supports compiling IPermissionCallback implementations via a separate path with additional references.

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
DynamicCompilationExecutor --> CompilationCore : "delegates"
DynamicCompilationExecutor --> SecurityScanner : "scans"
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)

### DynamicBeingLoader
- Purpose: Manage custom code lifecycle for silicon beings: load, compile, persist, and compile permission callbacks.
- Encryption: Uses CodeEncryption to encrypt and decrypt code stored as “code.enc” and “permission.enc”.
- Reference validation: Validates assembly references against allowed lists before compilation.
- Persistence: Uses BeingCodeFileManager to save/load encrypted code to/from storage.
- Permission callback channel: Independent stealth channel for IPermissionCallback implementations.

```mermaid
flowchart TD
Start(["Load Being Type"]) --> ReadEnc["Read encrypted code from storage"]
ReadEnc --> Decrypt{"Decrypt success?"}
Decrypt --> |No| ThrowErr["Throw invalid operation"]
Decrypt --> |Yes| ValidateRefs["Validate default references"]
ValidateRefs --> |Invalid| ThrowErr2["Throw invalid operation"]
ValidateRefs --> |Valid| Compile["Compile via CompilationCore"]
Compile --> FoundType{"Matching type found?"}
FoundType --> |No| ThrowFail["Throw compilation failed"]
FoundType --> |Yes| ReturnOk["Return compiled type"]
```

**Diagram sources**
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)

**Section sources**
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [BeingCodeFileManager.cs:20-114](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L114)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)

### CompilationCore
- Purpose: Low-level Roslyn compiler that compiles C# in-memory without security scanning.
- References: Builds a base set of metadata references and adds additional ones as needed.
- Emit: Emits a dynamically linked library, loads it, and selects a matching type via a filter.

```mermaid
classDiagram
class CompilationCore {
-MetadataReference[] _baseReferences
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class CompilationResult {
+bool Success
+Type? CompiledType
+string[] Errors
+SecurityScanResult? SecurityResult
+Assembly? GeneratedAssembly
}
CompilationCore --> CompilationResult : "produces"
```

**Diagram sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:23-49](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L23-L49)

**Section sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

### SecurityScanner
- Purpose: Static analysis to detect dangerous patterns and validate assembly references.
- Patterns: Detects direct IO, process invocation, reflection abuse, unsafe code, and other risky constructs.
- Allowed assemblies: Maintains a whitelist of allowed assembly names.

```mermaid
flowchart TD
In(["Source Code"]) --> Scan["Scan for banned patterns"]
Scan --> Refs["Validate referenced assemblies"]
Refs --> Violations{"Violations found?"}
Violations --> |Yes| Deny["Return FAILED with violations"]
Violations --> |No| Allow["Return PASSED"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

### CodeEncryption
- Purpose: AES-256 encryption/decryption for stored code.
- Key derivation: PBKDF2 with a salt derived from the being’s GUID (uppercase).
- Storage format: [Salt][IV][Ciphertext].

```mermaid
flowchart TD
Plain(["Plain Text Code"]) --> Derive["Derive key from GUID (PBKDF2)"]
Derive --> Encrypt["AES-256-CBC encrypt"]
Encrypt --> Format["Format: [Salt][IV][Ciphertext]"]
Format --> Store["Persist to storage"]
Load(["Load encrypted bytes"]) --> Split["Split into Salt, IV, Cipher"]
Split --> Decrypt["AES-256-CBC decrypt with derived key"]
Decrypt --> Verify{"Decryption success?"}
Verify --> |Yes| Text["UTF-8 decode"]
Verify --> |No| Fail["Return failure"]
```

**Diagram sources**
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)

**Section sources**
- [CodeEncryption.cs:49-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L61)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)

### SiliconBeingManager
- Purpose: Replace a being’s implementation atomically, migrate state, and update permission managers.
- ReplaceBeing: Creates a new instance from a compiled type, migrates state, swaps registrations, and persists encrypted code.
- ReplaceWithDefault: Reverts to the default implementation when custom code is removed or fails.
- ReplacePermissionCallback: Applies a compiled IPermissionCallback stealth channel to the being’s PermissionManager.

```mermaid
sequenceDiagram
participant Manager as "SiliconBeingManager"
participant Old as "Old SiliconBeingBase"
participant New as "New SiliconBeingBase"
participant PM as "PermissionManager"
Manager->>Manager : "ReplaceBeing(beingId, newType)"
Manager->>New : "Activator.CreateInstance(newType)"
Manager->>Manager : "MigrateState(old, new)"
Manager->>Manager : "Swap registrations"
Manager->>PM : "Update PermissionManager registry"
Manager-->>Manager : "Success"
```

**Diagram sources**
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- [SiliconBeingManager.cs:594-639](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L594-L639)

**Section sources**
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)
- [SiliconBeingManager.cs:594-639](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L594-L639)

### Permission Model for Self-Updates
- IPermissionCallback: Domain-specific permission callback interface that can be compiled and injected at runtime.
- PermissionManager: Evaluates permission requests across frequency cache, callback, and global ACL; supports replacing/resetting callbacks.
- Stealth channel: DynamicCompilationExecutor compiles IPermissionCallback implementations and SiliconBeingManager applies them without user intervention.

```mermaid
classDiagram
class PermissionManager {
-SiliconBeingBase _owner
-UserFrequencyCache _frequencyCache
-GlobalACL _globalAcl
-IPermissionCallback? _callback
+SetCustomCallback(callback) void
+ResetCallback() void
+CheckPermission(callerId, type, resource) bool
+EvaluatePermission(callerId, type, resource) PermissionResult
}
class IPermissionCallback {
+Evaluate(callerId, permissionType, resource) PermissionResult
}
PermissionManager --> IPermissionCallback : "uses"
```

**Diagram sources**
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [PermissionManager.cs:99-112](file://src/SiliconLife.Core/Security/PermissionManager.cs#L99-L112)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

### Practical Self-Evolution Workflows
- Compile-only preview: Use DynamicCompileTool with action=compile to validate code without saving.
- Save and preview: action=save compiles and persists encrypted code; action=preview_saved displays the stored code.
- Activate saved code: action=activate loads, decrypts, compiles, and replaces the being with the saved code.
- Self-replace: action=self_replace compiles, saves, and immediately replaces the caller with the new code.
- Clear saved code: action=clear_saved removes persisted code.

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Store as "IStorage"
participant Manager as "SiliconBeingManager"
User->>Tool : "action='save' with code"
Tool->>Loader : "CompileBeing(code)"
Loader->>Enc : "Encrypt(code, beingId)"
Enc-->>Loader : "encrypted bytes"
Loader->>Store : "SaveCode(encrypted)"
User->>Tool : "action='self_replace' with code"
Tool->>Loader : "CompileBeing(code)"
Tool->>Enc : "Encrypt(code, beingId)"
Tool->>Store : "SaveCode(encrypted)"
Tool->>Manager : "ReplaceBeing(beingId, type)"
```

**Diagram sources**
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:202-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L202-L231)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

**Section sources**
- [DynamicCompileTool.cs:89-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L89-L208)

## Dependency Analysis
The following diagram shows key dependencies among the components involved in self-modification:

```mermaid
graph LR
DCT["DynamicCompileTool"] --> DBL["DynamicBeingLoader"]
DCT --> DCE["DynamicCompilationExecutor"]
DCT --> CE["CodeEncryption"]
DCT --> BCFM["BeingCodeFileManager"]
DCT --> SBM["SiliconBeingManager"]
DCE --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL --> CC
DBL --> CE
DBL --> SS
SBM --> SBB["SiliconBeingBase"]
SBM --> PM["PermissionManager"]
PM --> IPC["IPermissionCallback"]
```

**Diagram sources**
- [DynamicCompileTool.cs:22-323](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L323)
- [DynamicBeingLoader.cs:24-428](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L428)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [DynamicCompileTool.cs:22-323](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L323)
- [DynamicBeingLoader.cs:24-428](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L428)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Performance Considerations
- In-memory compilation: CompilationCore emits to memory streams; keep code sizes reasonable to minimize memory pressure.
- Reference resolution: Adding extra metadata references increases compilation time; limit additional references to what is strictly necessary.
- Security scanning: Static analysis is fast but can be skipped for trusted internal operations; use DynamicBeingLoader for runtime-only scenarios.
- Atomic replacement: State migration and swapping are lightweight; ensure the new type constructor is efficient to minimize downtime.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation failures: Inspect CompilationResult.Errors; fix syntax or missing references.
- Security scan failures: Review SecurityScanResult.Violations; adjust code to avoid banned patterns or references.
- Decryption failures: Confirm the being’s GUID has not changed; verify encrypted code integrity.
- Reference validation errors: Ensure code references only allowed assemblies; adjust references accordingly.
- Replacement failures: Verify the being is registered with SiliconBeingManager and the compiled type inherits SiliconBeingBase.

**Section sources**
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [DynamicBeingLoader.cs:145-153](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L145-L153)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [SiliconBeingManager.cs:400-404](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L400-L404)

## Conclusion
The system enables controlled self-evolution for silicon beings through a secure, layered pipeline. DynamicCompilationExecutor and DynamicBeingLoader provide robust validation and compilation, SecurityScanner enforces safety constraints, CodeEncryption protects stored code, and SiliconBeingManager ensures atomic replacement with state migration. The permission model and stealth channel for IPermissionCallback enable flexible trust policies while maintaining stability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Validation Processes
- Compile-time reference control: Enforced by SecurityScanner against an allowed assembly list.
- Runtime static analysis: Detects dangerous patterns and reports violations.
- Encrypted storage: AES-256 with PBKDF2-derived keys keyed by GUID.

**Section sources**
- [security.md:224-267](file://docs/en/security.md#L224-L267)
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)
- [CodeEncryption.cs:49-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L61)

### Rollback Mechanisms
- Default fallback: If custom code fails to compile or decrypt, the system falls back to default implementations.
- Permission callback rollback: ReplacePermissionCallback and ResetPermissionCallback allow switching back to default callbacks.
- Saved code removal: Clearing saved code reverts to default behavior until new code is saved and activated.

**Section sources**
- [DynamicBeingLoader.cs:113-119](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L113-L119)
- [SiliconBeingManager.cs:512-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L567)
- [DynamicCompileTool.cs:305-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L305-L321)
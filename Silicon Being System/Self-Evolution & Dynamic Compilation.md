# Self-Evolution & Dynamic Compilation

<cite>
**Referenced Files in This Document**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/SiliconBeing/PermissionManager.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [security.md](file://docs/en/security.md)
- [silicon-being-guide.md](file://docs/en/silicon-being-guide.md)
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
This document explains how Silicon Beings can self-evolve and dynamically compile new capabilities while maintaining strict security and safety. It documents the dynamic compilation pipeline, the evolution workflow, validation and safety mechanisms, and operational best practices. It also covers the stealth permission callback channel, encryption of custom code, and rollback strategies.

## Project Structure
The self-evolution and dynamic compilation features span several core areas:
- Compilation pipeline: CompilationCore (Roslyn engine), DynamicCompilationExecutor (security-aware executor), SecurityScanner (static analysis), CodeEncryption (on-disk protection).
- Evolution orchestration: DynamicBeingLoader (load/save/compile), SiliconBeingManager (atomic replacement), PermissionManager (domain-specific callbacks).
- User-facing tooling: DynamicCompileTool (Web UI/API integration).
- Base types: SiliconBeingBase (evolvable base), IPermissionCallback (callback contract).

```mermaid
graph TB
subgraph "Compilation Pipeline"
CC["CompilationCore"]
DCE["DynamicCompilationExecutor"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Evolution Orchestration"
DBL["DynamicBeingLoader"]
SBM["SiliconBeingManager"]
PM["PermissionManager"]
end
subgraph "User Interface"
DCT["DynamicCompileTool"]
end
subgraph "Base Types"
SBB["SiliconBeingBase"]
IPC["IPermissionCallback"]
end
DCT --> DBL
DBL --> CC
DCE --> SS
DBL --> CE
DBL --> PM
SBM --> SBB
SBM --> PM
PM --> IPC
```

**Diagram sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

## Core Components
- CompilationCore: Low-level Roslyn engine that compiles C# in-memory with a restricted reference set. It returns a matching type and optionally the generated assembly for later use.
- DynamicCompilationExecutor: Security-aware executor that scans code and validates references before delegating to CompilationCore. It supports compiling permission callback implementations separately.
- SecurityScanner: Static analyzer that detects dangerous patterns and validates referenced assemblies against an allowed whitelist.
- CodeEncryption: AES-256-CBC encryption/decryption keyed by the being’s GUID with PBKDF2-derived keys. Ensures custom code is securely stored on disk.
- DynamicBeingLoader: Orchestrates loading, compiling, and saving custom code. It validates references, decrypts code, compiles via CompilationCore, and persists encrypted code.
- SiliconBeingManager: Atomic replacement of a being’s implementation, state migration, and permission callback replacement/reset.
- PermissionManager: Per-being permission evaluation with a domain-specific callback and user frequency cache.
- DynamicCompileTool: User-facing tool that exposes actions like compile, save, self_replace, activate, preview_saved, and clear_saved.

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

## Architecture Overview
The self-evolution pipeline integrates user intent, security scanning, compilation, and safe activation.

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Core as "CompilationCore"
participant Manager as "SiliconBeingManager"
User->>Tool : "action=self_replace, code=..."
Tool->>Loader : "CompileBeing(code, beingId)"
Loader->>Core : "Compile(source, typeFilter)"
Core-->>Loader : "CompilationResult(Type, Assembly)"
Loader-->>Tool : "CompilationResult"
Tool->>Loader : "SaveBeingCode(beingId, dir, code)"
Tool->>Manager : "ReplaceBeing(beingId, CompiledType)"
Manager-->>Tool : "Success/Failure"
Tool-->>User : "Result"
```

**Diagram sources**
- [DynamicCompileTool.cs:142-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L142-L182)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

## Detailed Component Analysis

### CompilationCore
- Purpose: Minimal Roslyn engine that parses and compiles C# to an in-memory assembly with a curated reference set.
- Key behaviors:
  - Builds a base reference list including core libraries and JSON/Regex if available.
  - Parses source with C# 13 language version.
  - Emits a DLL with Release optimization and unsafe code disabled.
  - Filters compiled types using a caller-provided filter; returns errors if none match.
- Safety: No security scanning here; it is intentionally “dumb” to keep compilation fast and deterministic.

```mermaid
classDiagram
class CompilationCore {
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
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [DynamicCompilationExecutor.cs:23-49](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L23-L49)

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### DynamicCompilationExecutor
- Purpose: Security-aware wrapper around CompilationCore. It performs static analysis and reference validation before compilation.
- Key behaviors:
  - Scans source for dangerous patterns and validates referenced assemblies.
  - Compiles a type inheriting a specified base type (e.g., SiliconBeingBase).
  - Supports compiling IPermissionCallback implementations via a separate path.
  - Attaches security scan results to CompilationResult for auditing.
- Integration: Uses SecurityScanner for both pattern scanning and reference validation.

```mermaid
flowchart TD
Start(["Compile<TBase>(source, hint)"]) --> Scan["SecurityScanner.Scan(source)"]
Scan --> |Pass| Refs["ValidateReferences(names)"]
Scan --> |Fail| Deny["Return failed result"]
Refs --> |Invalid| Deny
Refs --> |Valid| Delegate["Delegate to CompilationCore.Compile(...)"]
Delegate --> Wrap["Attach SecurityResult to CompilationResult"]
Wrap --> End(["Return CompilationResult"])
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### SecurityScanner
- Purpose: Static analysis to detect dangerous patterns and enforce allowed assembly references.
- Key behaviors:
  - Banned patterns include direct IO, process invocation, reflection abuse, unsafe code, and more.
  - Allowed assembly names are maintained in a whitelist.
  - Returns SecurityScanResult with violations and worst severity.
- Validation: Validates referenced assemblies against the allowed set.

```mermaid
flowchart TD
A["Scan(source)"] --> Loop["For each banned pattern"]
Loop --> Match{"Pattern matches?"}
Match --> |Yes| Record["Record violation + severity"]
Match --> |No| Next["Next pattern"]
Record --> Next
Next --> DoneScan["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### CodeEncryption
- Purpose: Secure on-disk storage of custom code using AES-256-CBC with PBKDF2-derived keys.
- Key behaviors:
  - Key derived from the being’s GUID (uppercase) with configurable iterations.
  - Output format: [Salt][IV][Ciphertext].
  - Provides TryDecrypt/TryDecryptToString helpers with robust error handling.
- Usage: Used by DynamicBeingLoader to persist and load encrypted code.

```mermaid
flowchart TD
E["Encrypt(plain, guid)"] --> Derive["DeriveKey(guid, salt)"]
Derive --> AES["AES-CBC encrypt"]
AES --> Concat["Concatenate [Salt][IV][Cipher]"]
Concat --> OutE["Return encrypted bytes"]
D["TryDecrypt(bytes, guid)"] --> Split["Split into [Salt][IV][Cipher]"]
Split --> Verify["DeriveKey(guid, salt)"]
Verify --> Decrypt["AES-CBC decrypt"]
Decrypt --> Ok{"Success?"}
Ok --> |Yes| Return["Return plaintext bytes"]
Ok --> |No| Fail["Return false"]
```

**Diagram sources**
- [CodeEncryption.cs:70-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L96)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

### DynamicBeingLoader
- Purpose: Full lifecycle management for custom silicon beings: read encrypted code → decrypt → compile → instantiate → persist.
- Key behaviors:
  - Validates default references against allowed list.
  - Decrypts code using CodeEncryption and compiles via CompilationCore.
  - Supports preview compilation without persistence.
  - Manages permission callback code separately with its own file and encryption.
  - Provides helpers to delete saved code or permission callback.
- Safety: Uses CompilationCore directly (no security scan) because the code is trusted (already scanned before persistence).

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Loader as "DynamicBeingLoader"
participant Crypto as "CodeEncryption"
participant Core as "CompilationCore"
Caller->>Loader : "LoadBeingType(beingId, dir)"
Loader->>Crypto : "TryDecryptToString(code.enc, guid)"
Crypto-->>Loader : "source or fail"
Loader->>Core : "Compile(source, filter)"
Core-->>Loader : "CompilationResult(Type)"
Loader-->>Caller : "Type or throw"
```

**Diagram sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:118-159](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L159)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### SiliconBeingManager
- Purpose: Atomic replacement of a silicon being’s implementation and state migration.
- Key behaviors:
  - ReplaceBeing: compile new Type, create instance, migrate state, swap registration, update PermissionManager registry.
  - ReplaceWithDefault: revert to default factory-created instance with state migration.
  - ReplacePermissionCallback: inject a compiled IPermissionCallback into a being’s PermissionManager (stealth channel).
  - ResetPermissionCallback: revert to default callback.
  - MigrateState: copies AI client, soul content, tool manager, and constructs a new PermissionManager preserving ACL and callback.
- Safety: All steps are coordinated to ensure atomicity; failures keep the old instance active.

```mermaid
sequenceDiagram
participant Manager as "SiliconBeingManager"
participant Old as "Old SiliconBeingBase"
participant New as "New SiliconBeingBase"
participant PM as "PermissionManager"
Manager->>Manager : "ReplaceBeing(beingId, newType)"
Manager->>New : "Activator.CreateInstance(newType)"
Manager->>Manager : "MigrateState(Old, New)"
Manager->>PM : "RegisterPermissionManager(New)"
Manager-->>Manager : "Swap registration"
```

**Diagram sources**
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:512-531](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L531)

**Section sources**
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

### PermissionManager and IPermissionCallback
- Purpose: Per-being permission evaluation with a domain-specific callback and user frequency cache.
- Key behaviors:
  - Priority: UserFrequencyCache → IPermissionCallback → Curator AskUser via AskHandler → GlobalACL → default deny.
  - SetCustomCallback/ResetCallback: used by the stealth channel to inject or revert callbacks.
- Integration: DynamicCompilationExecutor can compile IPermissionCallback implementations; SiliconBeingManager applies them via ReplacePermissionCallback.

```mermaid
classDiagram
class PermissionManager {
+SetCustomCallback(callback)
+ResetCallback()
+CheckPermission(callerId, type, resource) bool
}
class IPermissionCallback {
+Evaluate(callerId, type, resource) PermissionResult
}
PermissionManager --> IPermissionCallback : "uses"
```

**Diagram sources**
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

**Section sources**
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

### DynamicCompileTool
- Purpose: Exposes dynamic compilation actions to users via Web UI or API.
- Actions:
  - compile: validate code without saving.
  - save: compile and save encrypted code.
  - self_replace: compile, save, and immediately replace the caller’s implementation.
  - activate: load and activate saved code.
  - preview_saved: view decrypted saved code.
  - clear_saved: delete saved code.
- Integration: Uses DynamicBeingLoader and SiliconBeingManager.

**Section sources**
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)

### Evolution Workflow and Safety Mechanisms
- Evolution cycle:
  1. Author code (e.g., via Web UI).
  2. action=compile to validate and preview.
  3. action=save to persist encrypted code.
  4. action=self_replace to compile, save, and atomically replace the implementation.
  5. If replacement fails, the old instance remains active.
- Safety:
  - Compile-time reference control: only allowed assemblies are referenced.
  - Runtime static analysis: dangerous patterns are detected post-compilation.
  - Encrypted storage: code is AES-256-CBC encrypted keyed by GUID.
  - Atomic replacement: state migration and registration swap occur only after successful compilation and instance creation.
  - Stealth permission callback channel: compiled callbacks are injected without AI visibility.

```mermaid
flowchart TD
A["Author code"] --> B["action=compile"]
B --> C{"Valid?"}
C --> |No| Fix["Fix code"]
Fix --> B
C --> |Yes| D["action=save"]
D --> E["action=self_replace"]
E --> F["Compile in-memory"]
F --> G["Create instance"]
G --> H["Migrate state"]
H --> I["Swap registration"]
I --> J["Persist encrypted code"]
J --> K["Success"]
```

**Diagram sources**
- [DynamicCompileTool.cs:85-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L182)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

**Section sources**
- [DynamicCompileTool.cs:18-265](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L265)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)

## Dependency Analysis
- CompilationCore depends on Microsoft.CodeAnalysis and a curated set of assemblies.
- DynamicCompilationExecutor depends on SecurityScanner and delegates to CompilationCore.
- DynamicBeingLoader depends on CodeEncryption and CompilationCore; it validates references via SecurityScanner.
- SiliconBeingManager depends on Activator and ServiceLocator to manage instances and PermissionManager registries.
- PermissionManager depends on IPermissionCallback and Global ACL; it can be replaced via stealth channel.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> CE["CodeEncryption"]
DBL --> CC
DBL --> SS
SBM["SiliconBeingManager"] --> SBB["SiliconBeingBase"]
SBM --> PM["PermissionManager"]
PM --> IPC["IPermissionCallback"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [SiliconBeingManager.cs:170-535](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L535)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [IPermissionCallback.cs:21-35](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L35)

## Performance Considerations
- In-memory compilation is fast; avoid frequent heavy recompilations in tight loops.
- Use preview compilation (action=compile) to validate changes before persistence.
- Keep custom code minimal and focused to reduce compilation time and potential errors.
- Circuit breaker and timeouts in SiliconBeingRunner protect the system from runaway beings.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation fails with errors: review errors returned by DynamicCompileTool and fix code; ensure references align with allowed assemblies.
- Security scan rejected: remove banned patterns and simplify references.
- Decryption fails: verify GUID hasn’t changed; corrupted code.enc will cause decryption to fail.
- Activation fails: ensure the compiled type inherits SiliconBeingBase and passes reference validation.
- Permission callback not applied: confirm the compiled callback implements IPermissionCallback and is injected via stealth channel.

**Section sources**
- [DynamicCompileTool.cs:85-108](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L85-L108)
- [DynamicBeingLoader.cs:115-121](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L115-L121)
- [DynamicBeingLoader.cs:147-155](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L147-L155)
- [Security.md:216-257](file://docs/en/security.md#L216-L257)

## Conclusion
Silicon Beings achieve safe self-evolution through a layered security model: compile-time reference control, runtime static analysis, encrypted storage, and atomic replacement. The DynamicCompilationExecutor and DynamicBeingLoader coordinate validation and persistence, while SiliconBeingManager ensures safe state migration. The stealth permission callback channel enables domain-specific policy evolution without exposing internal AI operations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples
- Implementing evolutionary patterns:
  - Extend SiliconBeingBase and override Tick to implement new behaviors.
  - Use action=compile to validate changes, then action=save and action=self_replace to deploy.
- Creating self-improving silicon beings:
  - Store evolving logic in custom code files; use Memory and TaskSystem to track improvements.
  - Apply domain-specific IPermissionCallback for fine-grained control.
- Managing evolution cycles:
  - Use preview compilation to test changes; maintain a rollback plan by keeping previous versions encrypted on disk.

**Section sources**
- [DynamicCompileTool.cs:142-182](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L142-L182)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [SiliconBeingBase.cs:19-169](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L169)
- [DefaultSiliconBeing.cs:165-251](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L165-L251)

### Security Considerations
- Self-compilation safeguards:
  - Allowed assembly references restrict dangerous APIs at compile time.
  - Static pattern scanning detects suspicious constructs post-compilation.
  - Encrypted code prevents tampering and unauthorized execution.
  - Atomic replacement ensures rollback to a working state on failure.
- Protection against malicious modifications:
  - Curator role and Global ACL provide centralized control.
  - PermissionManager’s callback and frequency cache reduce repeated risky prompts.
  - Stealth channel isolates permission callback updates from AI awareness.

**Section sources**
- [Security.md:216-257](file://docs/en/security.md#L216-L257)
- [Security.md:260-279](file://docs/en/security.md#L260-L279)
- [PermissionManager.cs:27-190](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L190)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)

### Best Practices
- Evolution design:
  - Keep changes incremental and test with preview compilation.
  - Define clear interfaces for permission callbacks and tool integrations.
- Rollback mechanisms:
  - Preserve previous versions; rely on encrypted storage and atomic replacement.
  - Use ReplaceWithDefault to revert to baseline implementations.
- Controlled experimentation:
  - Use Curator privileges judiciously; leverage Global ACL for broad restrictions.
  - Monitor token usage and permission decisions via audit tools.

**Section sources**
- [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)
- [security.md:296-305](file://docs/en/security.md#L296-L305)
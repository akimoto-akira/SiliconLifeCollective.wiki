# Dynamic Code Compilation System

<cite>
**Referenced Files in This Document**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [BeingCodeFileManager.cs](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
This document explains the dynamic code compilation system that enables silicon beings to modify their own behavior at runtime. The pipeline compiles C# source into an in-memory assembly, scans for dangerous patterns, encrypts persisted code, and safely replaces running instances while preserving state. It also supports a stealth channel for custom permission callbacks.

Key goals:
- Compile user-provided C# code safely and efficiently using Roslyn.
- Enforce security policies via static scanning and allowed assembly references.
- Persist encrypted code per being and decrypt only when needed.
- Replace running implementations without downtime by migrating state.

## Project Structure
The dynamic compilation subsystem is centered in SiliconLife.Core with tooling exposed through SiliconLife.Common.

```mermaid
graph TB
subgraph "Core"
CC["CompilationCore"]
DBL["DynamicBeingLoader"]
SCE["SecurityScanner"]
ENC["CodeEncryption"]
DCE["DynamicCompilationExecutor"]
BCFM["BeingCodeFileManager"]
SBM["SiliconBeingManager"]
SBB["SiliconBeingBase"]
IPCB["IPermissionCallback"]
end
subgraph "Common Tools"
DCT["DynamicCompileTool"]
end
DCT --> DBL
DBL --> CC
DBL --> SCE
DBL --> ENC
DBL --> BCFM
DBL --> SBM
DCE --> CC
DCE --> SCE
SBM --> SBB
SBM --> IPCB
```

**Diagram sources**
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)
- [BeingCodeFileManager.cs:1-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L1-L115)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)
- [BeingCodeFileManager.cs:1-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L1-L115)
- [SiliconBeingManager.cs:163-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L163-L642)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Core Components
- CompilationCore: Low-level Roslyn-based compiler providing in-memory compilation and type discovery.
- SecurityScanner: Static analysis for banned patterns and allowed assembly reference validation.
- CodeEncryption: AES-256-CBC encryption keyed by being GUID (PBKDF2).
- DynamicBeingLoader: Orchestrates loading, decrypting, compiling, and persisting being code; also manages permission callback code.
- DynamicCompilationExecutor: Higher-level executor with security scanning and type filtering for general dynamic code.
- BeingCodeFileManager: Storage helpers for encrypted code persistence.
- SiliconBeingManager: Runtime manager supporting hot-replace of being implementations and permission callbacks.
- DynamicCompileTool: Tool exposing compile/save/self_replace/activate/preview/clear actions to silicon beings.

**Section sources**
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [DynamicBeingLoader.cs:1-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L429)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [BeingCodeFileManager.cs:1-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L1-L115)
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)
- [DynamicCompileTool.cs:1-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L324)

## Architecture Overview
The system provides two primary flows:
- Being code lifecycle: save → encrypt → store → load → decrypt → compile → replace instance.
- Permission callback stealth channel: compile and inject IPermissionCallback implementation without AI visibility.

```mermaid
sequenceDiagram
participant Being as "Silicon Being"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Scan as "SecurityScanner"
participant Enc as "CodeEncryption"
participant Store as "BeingCodeFileManager"
participant Core as "CompilationCore"
participant Manager as "SiliconBeingManager"
Being->>Tool : action="save", code=...
Tool->>Loader : CompileBeing(code, beingId)
Loader->>Core : Compile(source, filter)
Core-->>Loader : CompilationResult(type, assembly)
Tool->>Enc : Encrypt(source, beingId)
Enc-->>Tool : bytes
Tool->>Store : SaveCode(storage, bytes)
Store-->>Tool : ok
Tool->>Manager : ReplaceBeing(beingId, type)
Manager-->>Tool : replaced
Tool-->>Being : success
```

**Diagram sources**
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:195-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L195-L231)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

## Detailed Component Analysis

### CompilationCore
Responsibilities:
- Build base metadata references (core libs, LINQ, JSON, Regex).
- Parse C# source with modern language version.
- Emit IL to memory and load assembly.
- Resolve target type via a provided filter.
- Provide helper to instantiate parameterless types.

Key behaviors:
- Disallows unsafe compilation.
- Returns structured result with errors and generated assembly.

Complexity:
- Parsing and emitting are O(n) in source size; typical overhead dominates due to reflection and assembly loading.

Optimization opportunities:
- Cache MetadataReference objects across compilations.
- Reuse compilation options where possible.

Error handling:
- Aggregates diagnostics and returns them in result.

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### SecurityScanner
Responsibilities:
- Detect dangerous patterns (direct IO, process invocation, network bypass, reflection abuse, P/Invoke, unsafe blocks).
- Validate referenced assemblies against an allowlist.

Design notes:
- Severity levels: critical/high/medium/none.
- AllowedAssemblyNames restricts which assemblies can be referenced.

Usage:
- Called before saving or executing code.
- Used to validate default references during loader operations.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### CodeEncryption
Responsibilities:
- Derive keys from being GUID using PBKDF2.
- Encrypt/decrypt strings and byte arrays with AES-256-CBC.
- Output format includes salt and IV prepended to ciphertext.

Security considerations:
- Salt randomization ensures unique ciphertexts.
- Key derivation uses many iterations for resistance.

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

### DynamicBeingLoader
Responsibilities:
- Manage full lifecycle of being code: detect, decrypt, validate references, compile, instantiate, and persist.
- Support preview compilation without saving.
- Manage custom permission callback code (separate file and flow).

Key methods:
- LoadBeingType: read encrypted code, decrypt, validate references, compile, return type.
- SaveBeingCode: scan, encrypt, persist.
- CompileBeing: preview compile with reference validation.
- LoadPermissionCallback / CompilePermissionCallback / SavePermissionCallback: stealth channel for permission logic.

Validation:
- Ensures only allowed assemblies are referenced.

Error handling:
- Throws on decryption failures; logs and returns structured results for previews.

**Section sources**
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)

### DynamicCompilationExecutor
Responsibilities:
- High-level API for compiling arbitrary code targeting a base type.
- Performs security scan and reference validation before delegating to CompilationCore.
- Provides CreateInstance helper.

Use cases:
- General-purpose dynamic code execution within policy constraints.

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

### BeingCodeFileManager
Responsibilities:
- Read/write/delete encrypted code blobs under a fixed key in being storage.

Behavior:
- Wraps storage calls with logging and error handling.

**Section sources**
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)

### SiliconBeingManager
Responsibilities:
- Orchestrate runtime replacement of being implementations.
- Migrate state from old to new instance.
- Inject compiled permission callback into existing PermissionManager.

Replacement flow:
- Validates target type inherits required base/interface.
- Instantiates via constructor overloads.
- Migrates writable properties except excluded ones.
- Updates registration and permission manager registry.

**Section sources**
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)

### DynamicCompileTool
Responsibilities:
- Expose actions: compile, save, self_replace, activate, preview_saved, clear_saved.
- Coordinate between loader, encryption, storage, and manager.

Typical flows:
- save: compile → encrypt → persist.
- self_replace: compile → encrypt → persist → replace.
- activate: load saved → decrypt → compile → replace.
- preview_saved: load saved → decrypt → show.

**Section sources**
- [DynamicCompileTool.cs:22-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L324)

### Interfaces and Base Types
- SiliconBeingBase: Base class for all beings; defines identity, services, and lifecycle hooks.
- IPermissionCallback: Interface for custom permission decisions.

These define the contracts used by the loader and manager for safe instantiation and injection.

**Section sources**
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Architecture Overview

```mermaid
classDiagram
class CompilationCore {
+Compile(sourceCode, typeFilter, additionalReferences)
+CreateInstance(result)
}
class SecurityScanner {
+Scan(sourceCode)
+ValidateReferences(names)
}
class CodeEncryption {
+Encrypt(text, guid)
+TryDecryptToString(bytes, guid, out text)
}
class DynamicBeingLoader {
+LoadBeingType(beingId, storage)
+SaveBeingCode(beingId, storage, sourceCode)
+CompileBeing(sourceCode, beingId)
+LoadPermissionCallback(...)
+CompilePermissionCallback(...)
+SavePermissionCallback(...)
}
class DynamicCompilationExecutor {
+Compile~TBase~(sourceCode, typeNameHint)
+CompilePermissionCallback(sourceCode)
}
class BeingCodeFileManager {
+SaveCode(storage, bytes)
+LoadCode(storage)
+DeleteCode(storage)
}
class SiliconBeingManager {
+ReplaceBeing(beingId, newType)
+ReplacePermissionCallback(beingId, callbackType)
}
class DynamicCompileTool {
+Execute(callerId, parameters)
}
class SiliconBeingBase
class IPermissionCallback
DynamicCompileTool --> DynamicBeingLoader : "uses"
DynamicBeingLoader --> CompilationCore : "compiles"
DynamicBeingLoader --> SecurityScanner : "scans"
DynamicBeingLoader --> CodeEncryption : "encrypts/decrypts"
DynamicBeingLoader --> BeingCodeFileManager : "persists"
DynamicBeingLoader --> SiliconBeingManager : "replaces"
DynamicCompilationExecutor --> CompilationCore : "delegates"
DynamicCompilationExecutor --> SecurityScanner : "scans"
SiliconBeingManager --> SiliconBeingBase : "instantiates/migrates"
SiliconBeingManager --> IPermissionCallback : "injects"
```

**Diagram sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [BeingCodeFileManager.cs:20-115](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L20-L115)
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)
- [DynamicCompileTool.cs:22-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L324)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Detailed Component Analysis

### Compilation Pipeline: Source to Runtime
End-to-end steps:
1. Input validation and security scanning.
2. Reference allowlist check.
3. In-memory compilation via Roslyn.
4. Type discovery based on interface/base contract.
5. Optional encryption/persistence.
6. Runtime instantiation and state migration.
7. Replacement in the manager’s registry.

```mermaid
flowchart TD
Start(["Start"]) --> Validate["Validate inputs"]
Validate --> Scan["SecurityScanner.Scan()"]
Scan --> Passed{"Passed?"}
Passed -- No --> FailScan["Return failure with violations"]
Passed -- Yes --> RefCheck["ValidateReferences()"]
RefCheck --> RefOk{"Allowed?"}
RefOk -- No --> FailRef["Return failure with unauthorized refs"]
RefOk -- Yes --> Compile["CompilationCore.Compile()"]
Compile --> CompileOk{"Success?"}
CompileOk -- No --> FailCompile["Return compilation errors"]
CompileOk -- Yes --> Persist{"Persist?"}
Persist -- Yes --> Encrypt["CodeEncryption.Encrypt()"]
Encrypt --> Save["BeingCodeFileManager.SaveCode()"]
Save --> Replace["SiliconBeingManager.ReplaceBeing()"]
Persist -- No --> Replace
Replace --> End(["Done"])
FailScan --> End
FailRef --> End
FailCompile --> End
```

**Diagram sources**
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:195-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L195-L231)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

### Security Scanning Process
- Pattern detection covers direct IO, process/network bypass, reflection abuse, P/Invoke, unsafe blocks, and non-public member access.
- Assembly reference allowlist prevents linking to unexpected libraries.
- Violations include severity and pattern details for diagnostics.

Operational guidance:
- Keep code within allowed APIs.
- Use executors/tools instead of direct system calls.
- Avoid reflection-heavy constructs.

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### Code Encryption and Safe Execution Environment
- Each being’s code is encrypted with a key derived from its GUID.
- Only the host can decrypt and compile; stored artifacts are opaque.
- Execution occurs in-process but constrained by scanner and reference allowlist.
- Unsafe compilation is disabled.

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [CompilationCore.cs:133-142](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L133-L142)

### Example Workflows for Silicon Beings

#### Self-Modification and Safe Replacement
Steps:
- Call compile to validate code.
- If valid, call save to persist encrypted code.
- Call self_replace to recompile and swap the running instance.
- Alternatively, use activate to reload previously saved code.

```mermaid
sequenceDiagram
participant Being as "Being"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Store as "BeingCodeFileManager"
participant Manager as "SiliconBeingManager"
Being->>Tool : action="compile", code=...
Tool->>Loader : CompileBeing(code, beingId)
Loader-->>Tool : CompilationResult
Tool-->>Being : success/failure
Being->>Tool : action="save", code=...
Tool->>Loader : CompileBeing(code, beingId)
Tool->>Enc : Encrypt(code, beingId)
Tool->>Store : SaveCode(storage, bytes)
Tool-->>Being : saved
Being->>Tool : action="self_replace", code=...
Tool->>Loader : CompileBeing(code, beingId)
Tool->>Enc : Encrypt(code, beingId)
Tool->>Store : SaveCode(storage, bytes)
Tool->>Manager : ReplaceBeing(beingId, type)
Manager-->>Tool : replaced
Tool-->>Being : replaced
```

**Diagram sources**
- [DynamicCompileTool.cs:89-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L89-L208)
- [DynamicBeingLoader.cs:195-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L195-L231)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [BeingCodeFileManager.cs:31-44](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L31-L44)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

#### Activating Saved Code
Steps:
- Ensure saved code exists.
- Decrypt and compile.
- Replace current instance.

```mermaid
sequenceDiagram
participant Being as "Being"
participant Tool as "DynamicCompileTool"
participant Store as "BeingCodeFileManager"
participant Enc as "CodeEncryption"
participant Loader as "DynamicBeingLoader"
participant Manager as "SiliconBeingManager"
Being->>Tool : action="activate"
Tool->>Store : LoadCode(storage)
Store-->>Tool : bytes?
Tool->>Enc : TryDecryptToString(bytes, beingId)
Enc-->>Tool : source?
Tool->>Loader : CompileBeing(source, beingId)
Loader-->>Tool : CompilationResult
Tool->>Manager : ReplaceBeing(beingId, type)
Manager-->>Tool : replaced
Tool-->>Being : activated
```

**Diagram sources**
- [DynamicCompileTool.cs:210-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L210-L266)
- [BeingCodeFileManager.cs:51-70](file://src/SiliconLife.Core/SiliconBeing/BeingCodeFileManager.cs#L51-L70)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [DynamicBeingLoader.cs:195-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L195-L231)
- [SiliconBeingManager.cs:398-458](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L458)

#### Stealth Channel: Custom Permission Callback
Steps:
- Compile IPermissionCallback implementation.
- Save encrypted callback.
- Replace callback in the being’s PermissionManager.

```mermaid
sequenceDiagram
participant Being as "Being"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Store as "IStorage"
participant Manager as "SiliconBeingManager"
Being->>Tool : action="save_permission_callback", code=...
Tool->>Loader : CompilePermissionCallback(code)
Loader-->>Tool : CompilationResult
Tool->>Enc : Encrypt(code, beingId)
Tool->>Store : Write("permission.enc", bytes)
Tool-->>Being : saved
Being->>Tool : action="activate_permission_callback"
Tool->>Loader : LoadPermissionCallback(beingId, storage)
Loader-->>Tool : CompilationResult
Tool->>Manager : ReplacePermissionCallback(beingId, type)
Manager-->>Tool : applied
Tool-->>Being : applied
```

**Diagram sources**
- [DynamicBeingLoader.cs:249-338](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L249-L338)
- [SiliconBeingManager.cs:512-567](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L567)

## Dependency Analysis

```mermaid
graph LR
DCT["DynamicCompileTool"] --> DBL["DynamicBeingLoader"]
DBL --> CC["CompilationCore"]
DBL --> SS["SecurityScanner"]
DBL --> CE["CodeEncryption"]
DBL --> BCFM["BeingCodeFileManager"]
DBL --> SBM["SiliconBeingManager"]
DCE["DynamicCompilationExecutor"] --> CC
DCE --> SS
SBM --> SBB["SiliconBeingBase"]
SBM --> IPCB["IPermissionCallback"]
```

**Diagram sources**
- [DynamicCompileTool.cs:22-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L324)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)
- [SiliconBeingBase.cs:54-314](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L54-L314)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [DynamicCompileTool.cs:22-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22-L324)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [SiliconBeingManager.cs:388-642](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L388-L642)

## Performance Considerations
- Compilation cost: Roslyn parsing and emit dominate; reuse shared references and avoid repeated heavy operations.
- Memory usage: Generated assemblies remain loaded; consider lifecycle management if many short-lived compilations occur.
- Encryption overhead: PBKDF2 iterations add CPU cost; acceptable for infrequent saves.
- Hot replacement: State migration uses reflection; keep property sets stable to minimize churn.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Security scan failures:
  - Remove direct IO/process/network calls; use provided tools/executors.
  - Avoid reflection patterns flagged by scanner.
- Unauthorized assembly references:
  - Limit imports to allowed assemblies; remove external dependencies.
- Compilation errors:
  - Fix syntax/type errors; ensure target type implements required base/interface.
- Decryption failures:
  - Verify being GUID has not changed; ensure correct storage backend.
- Replacement failures:
  - Ensure constructor compatibility; verify being is registered in manager.

Operational tips:
- Use compile action first to validate code before save.
- Use preview_saved to inspect stored code after activation.
- Clear saved code to revert to default implementation.

**Section sources**
- [DynamicCompileTool.cs:89-324](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L89-L324)
- [DynamicBeingLoader.cs:103-192](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L192)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [SiliconBeingManager.cs:398-503](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L398-L503)

## Conclusion
The dynamic compilation system provides a secure, extensible mechanism for silicon beings to evolve at runtime. By combining static security scanning, strict reference allowlists, per-being encryption, and safe hot-replacement with state migration, it balances flexibility with safety. The stealth permission callback channel further enhances adaptability without compromising oversight.

[No sources needed since this section summarizes without analyzing specific files]
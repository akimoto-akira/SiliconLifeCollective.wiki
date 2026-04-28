# Code Encryption

<cite>
**Referenced Files in This Document**
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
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
This document explains the CodeEncryption component and its role in protecting sensitive silicon being behaviors. It covers the encryption and decryption mechanisms, key derivation, secure storage practices, and the end-to-end workflow for compiled code. It also documents how encryption integrates with the security scanner, the compilation pipeline, and the runtime system that loads and executes custom behaviors.

## Project Structure
The encryption and compilation system spans several core modules:
- CodeEncryption: AES-256-CBC encryption/decryption with PBKDF2 key derivation.
- SecurityScanner: Static security analysis and allowed assembly validation.
- CompilationCore: Low-level Roslyn-based compilation without security scanning.
- DynamicCompilationExecutor: Orchestrates security scanning and compilation for user-provided behaviors.
- DynamicBeingLoader: Loads, decrypts, compiles, and persists custom silicon being behaviors and permission callbacks.
- SiliconBeingBase and SiliconBeingManager: Runtime model and lifecycle management for silicon beings.
- DefaultSiliconBeingFactory: Factory that creates and configures silicon beings, including storage directories.

```mermaid
graph TB
CE["CodeEncryption<br/>AES-256-CBC + PBKDF2"] --> DBL["DynamicBeingLoader<br/>Save/Load code.enc"]
SS["SecurityScanner<br/>Static scan + allowed refs"] --> DCE["DynamicCompilationExecutor<br/>Pre-compilation checks"]
CC["CompilationCore<br/>Roslyn compilation"] --> DCE
CC --> DBL
DCE --> |"Generates compiled type"| SBM["SiliconBeingManager<br/>Replace/Run behaviors"]
DBL --> |"Loads compiled type"| SBM
SBM --> |"Executes Tick"| SBB["SiliconBeingBase<br/>Runtime model"]
DSBF["DefaultSiliconBeingFactory<br/>Creates beings + dirs"] --> DBL
```

**Diagram sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

## Core Components
- CodeEncryption: Provides deterministic encryption/decryption using AES-256-CBC with PBKDF2-derived keys. Keys are derived from the silicon being’s GUID, ensuring per-being isolation. Output format stores salt and IV alongside ciphertext for safe persistence.
- SecurityScanner: Enforces static safety by detecting dangerous patterns and restricting allowed assemblies. Used before compilation to prevent unsafe code from entering the system.
- CompilationCore: Performs in-memory Roslyn compilation with a curated set of references. Used for both preview and production loading.
- DynamicCompilationExecutor: Integrates security scanning and compilation for user-provided behaviors, returning a CompilationResult with security metadata.
- DynamicBeingLoader: Manages the full lifecycle of custom behaviors: persisting encrypted code, decrypting at runtime, validating references, compiling, and instantiating types. Also supports encrypted permission callbacks.
- SiliconBeingBase and SiliconBeingManager: Define the runtime model and lifecycle for silicon beings, including replacing implementations with compiled types and managing timeouts and circuit breakers.
- DefaultSiliconBeingFactory: Creates silicon beings, sets up directories, and initializes subsystems like ToolManager, PermissionManager, Memory, TaskSystem, TimerSystem, and WorkNoteSystem.

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

## Architecture Overview
The system separates concerns across three layers:
- Protection layer: CodeEncryption and SecurityScanner protect code at rest and in transit.
- Compilation layer: DynamicCompilationExecutor and CompilationCore validate and compile code safely.
- Runtime layer: DynamicBeingLoader and SiliconBeingManager load, replace, and execute behaviors.

```mermaid
sequenceDiagram
participant UI as "User/Tool"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant FS as "File System"
participant DBL as "DynamicBeingLoader"
participant SBM as "SiliconBeingManager"
UI->>DCE : Submit source code
DCE->>SS : Scan(source)
SS-->>DCE : SecurityScanResult
DCE->>CC : Compile(source, filter)
CC-->>DCE : CompilationResult
DCE-->>UI : CompilationResult
UI->>FS : Save code.enc (encrypted)
DBL->>FS : Read code.enc
DBL->>DBL : Decrypt with CodeEncryption
DBL->>CC : Compile(decrypted source)
CC-->>DBL : CompilationResult
DBL-->>SBM : Replace behavior with compiled type
SBM-->>SBM : Execute Tick on compiled type
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

## Detailed Component Analysis

### CodeEncryption
- Algorithm: AES-256-CBC with PKCS7 padding.
- Key derivation: PBKDF2 using the GUID as the password and a random salt. Iteration count is tuned for security.
- Output format: [Salt: 16 bytes][IV: 16 bytes][Ciphertext].
- Operations:
  - DeriveKey: Generates a 256-bit key from GUID ± salt.
  - Encrypt: Produces encrypted bytes with embedded salt and IV.
  - TryDecrypt/TryDecryptToString: Attempts decryption using the GUID-derived key; returns success/failure and decrypted payload.

```mermaid
flowchart TD
Start(["Encrypt/Decrypt Entry"]) --> Mode{"Operation"}
Mode --> |Encrypt| GenSalt["Generate random salt"]
GenSalt --> Derive["PBKDF2 from GUID + salt"]
Derive --> AESInit["Initialize AES-256-CBC"]
AESInit --> Encrypt["Encrypt plaintext"]
Encrypt --> Compose["Compose: salt + IV + ciphertext"]
Compose --> End(["Return encrypted bytes"])
Mode --> |Decrypt| Parse["Parse: salt + IV + ciphertext"]
Parse --> Derive2["PBKDF2 from GUID + salt"]
Derive2 --> AESInit2["Initialize AES-256-CBC with IV"]
AESInit2 --> Decrypt["Decrypt ciphertext"]
Decrypt --> Verify{"Decryption OK?"}
Verify --> |Yes| ReturnBytes["Return decrypted bytes"]
Verify --> |No| Fail["Return failure"]
ReturnBytes --> End2(["Success"])
Fail --> End2
```

**Diagram sources**
- [CodeEncryption.cs:49-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L96)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

### SecurityScanner
- Purpose: Static safety gate before compilation.
- Pattern detection: Identifies dangerous constructs (direct IO, process invocation, reflection abuse, P/Invoke, unsafe code, etc.) and categorizes violations by severity.
- Allowed assemblies: Restricts references to a curated whitelist to prevent access to unsafe APIs.

```mermaid
flowchart TD
Start(["Scan(source)"]) --> Iterate["Iterate banned patterns"]
Iterate --> Match{"Pattern matched?"}
Match --> |Yes| Record["Record violation + severity"]
Match --> |No| Next["Next pattern"]
Record --> Next
Next --> DonePatterns["Done patterns"]
DonePatterns --> Assemblies["Validate referenced assemblies"]
Assemblies --> Allowed{"All allowed?"}
Allowed --> |Yes| Pass["Return Passed=true"]
Allowed --> |No| Fail["Return Passed=false + unauthorized list"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

### CompilationCore
- Role: Low-level compilation engine using Roslyn with a controlled set of references.
- Behavior: Parses source, builds metadata references, emits in-memory assembly, and finds the matching type via a filter.

```mermaid
classDiagram
class CompilationCore {
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
-_baseReferences : MetadataReference[]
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
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)

### DynamicCompilationExecutor
- Workflow: Runs SecurityScanner and allowed assembly validation, then delegates to CompilationCore.
- Outputs: CompilationResult enriched with SecurityScanResult for auditability.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
Client->>DCE : Compile<TBase>(sourceCode, typeNameHint?)
DCE->>SS : Scan(sourceCode)
SS-->>DCE : SecurityScanResult
alt Security passes
DCE->>SS : ValidateReferences(names)
SS-->>DCE : (valid, unauthorized)
alt References allowed
DCE->>CC : Compile(sourceCode, filter)
CC-->>DCE : CompilationResult
DCE-->>Client : CompilationResult
else References invalid
DCE-->>Client : CompilationResult(fail + unauthorized)
end
else Security fails
DCE-->>Client : CompilationResult(fail + violations)
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)

### DynamicBeingLoader
- Responsibilities:
  - Persist encrypted code to code.enc using CodeEncryption.
  - Load and decrypt code.enc, validate references, compile, and return the compiled type.
  - Support encrypted permission callbacks in permission.enc.
  - Provide preview/compile without persistence for verification.
- Integration points:
  - Uses CodeEncryption for encryption/decryption.
  - Uses SecurityScanner for pre-save validation.
  - Uses CompilationCore for compilation.

```mermaid
sequenceDiagram
participant Factory as "DefaultSiliconBeingFactory"
participant DBL as "DynamicBeingLoader"
participant FS as "File System"
participant CE as "CodeEncryption"
participant CC as "CompilationCore"
Factory->>DBL : SaveBeingCode(beingId, dir, source)
DBL->>CE : Encrypt(source, beingId)
CE-->>DBL : encrypted bytes
DBL->>FS : Write code.enc
Factory->>DBL : LoadBeingType(beingId, dir)
DBL->>FS : Read code.enc
DBL->>CE : TryDecryptToString(encrypted, beingId)
CE-->>DBL : decrypted source
DBL->>CC : Compile(decrypted source)
CC-->>DBL : CompilationResult
DBL-->>Factory : CompiledType
```

**Diagram sources**
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [DefaultSiliconBeingFactory.cs:74-89](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L89)

**Section sources**
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

### Runtime Integration (SiliconBeingBase, SiliconBeingManager, DefaultSiliconBeingFactory)
- SiliconBeingBase defines the runtime contract and tracks whether a being is using a custom compiled implementation.
- SiliconBeingManager orchestrates execution, applies compiled implementations via ReplaceBeing, and manages timeouts/circuit breakers.
- DefaultSiliconBeingFactory creates beings, sets up directories, and initializes subsystems; it also ensures the being’s data directory exists before saving encrypted code.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+bool IsCustomCompiled
+string? CustomTypeName
+void Tick(TimeSpan)
}
class SiliconBeingManager {
+bool ReplaceBeing(Guid, Type) bool
+void ReplaceWithDefault(Guid) void
+void ReplacePermissionCallback(Guid, Type) void
+void ResetPermissionCallback(Guid) void
}
class DefaultSiliconBeingFactory {
+SiliconBeingBase CreateBeing(Guid, string) SiliconBeingBase
+SiliconBeingBase? LoadBeing(string) SiliconBeingBase?
}
SiliconBeingManager --> SiliconBeingBase : "manages"
DefaultSiliconBeingFactory --> SiliconBeingBase : "creates"
```

**Diagram sources**
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:74-115](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L74-L115)

**Section sources**
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

## Dependency Analysis
- CodeEncryption depends on System.Security.Cryptography and uses deterministic key derivation from GUIDs.
- DynamicBeingLoader depends on CodeEncryption for persistence and runtime decryption.
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore to validate and compile code.
- CompilationCore depends on Roslyn and a curated set of references to avoid unsafe APIs.
- SiliconBeingManager depends on compiled types produced by DynamicBeingLoader or DynamicCompilationExecutor to replace default implementations.

```mermaid
graph LR
CE["CodeEncryption"] --> DBL["DynamicBeingLoader"]
SS["SecurityScanner"] --> DCE["DynamicCompilationExecutor"]
CC["CompilationCore"] --> DCE
CC --> DBL
DCE --> SBM["SiliconBeingManager"]
DBL --> SBM
DSBF["DefaultSiliconBeingFactory"] --> DBL
```

**Diagram sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SiliconBeingManager.cs:170-543](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L543)
- [DefaultSiliconBeingFactory.cs:24-275](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L275)

## Performance Considerations
- PBKDF2 iterations: The configured iteration count balances security and performance. Adjustments should consider device capabilities and threat model.
- AES-256-CBC: Efficient for typical behavior sizes; ensure buffers are managed carefully to avoid allocations during hot paths.
- Compilation: Roslyn compilation occurs off-hot-path (save/preview/initial load). Keep compilation results cached when feasible to reduce repeated work.
- I/O: Encrypted files are small; disk I/O is not a major bottleneck compared to compilation and decryption costs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Decryption failures:
  - Cause: Wrong GUID or corrupted data.
  - Resolution: Verify the being’s GUID matches the key used for encryption; check file integrity.
- Compilation failures:
  - Cause: Errors emitted by Roslyn or missing types.
  - Resolution: Inspect CompilationResult.Errors; fix compilation errors before retry.
- Unauthorized assembly references:
  - Cause: Code references assemblies outside the allowed list.
  - Resolution: Remove or refactor code to use allowed APIs; confirm references are whitelisted.
- Permission callback issues:
  - Cause: Incorrect constructor signature or runtime exceptions.
  - Resolution: Ensure the compiled type implements the required interface and has a compatible constructor; validate via preview compilation.

**Section sources**
- [DynamicBeingLoader.cs:115-121](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L115-L121)
- [DynamicCompilationExecutor.cs:100-129](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L129)
- [CompilationCore.cs:146-155](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L155)
- [SiliconBeingManager.cs:456-465](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L456-L465)

## Conclusion
The CodeEncryption component provides strong, per-being encryption for custom silicon being behaviors. Combined with SecurityScanner and CompilationCore, it establishes a layered defense: static safety, controlled compilation, and secure persistence/decryption. DynamicBeingLoader integrates encryption into the lifecycle, while SiliconBeingManager and DefaultSiliconBeingFactory ensure runtime correctness and proper directory management. Together, these components form a robust system for protecting and executing sensitive behaviors safely.
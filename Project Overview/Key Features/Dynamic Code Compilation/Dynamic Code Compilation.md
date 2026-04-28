# Dynamic Code Compilation

<cite>
**Referenced Files in This Document**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [LogManager.cs](file://src/SiliconLife.Core/Logging/LogManager.cs)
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
This document explains the Dynamic Code Compilation System that powers hot-swapping of AI behaviors for silicon beings. It covers the security scanning pipeline, code encryption for persisted custom behaviors, and the compilation architecture. It also documents the DynamicCompilationExecutor workflow, DynamicBeingLoader functionality, and CompilationCore internals. Practical examples show how to compile and update behaviors, handle errors, and integrate with the silicon beings runtime framework.

## Project Structure
The dynamic compilation system spans several modules:
- Compilation: Roslyn-based compilation, security scanning, and code encryption
- SiliconBeing: Base types and runtime managers for silicon beings
- Runtime: Host and main loop that orchestrate the system lifecycle
- Tools: User-facing tool to compile and hot-swap behaviors

```mermaid
graph TB
subgraph "Compilation"
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "SiliconBeing"
SBB["SiliconBeingBase"]
SBM["SiliconBeingManager"]
end
subgraph "Runtime"
CH["CoreHost"]
ML["MainLoop"]
end
subgraph "Tools"
DCT["DynamicCompileTool"]
end
DCT --> DBL
DCE --> SS
DCE --> CC
DBL --> SS
DBL --> CE
DBL --> CC
SBM --> DBL
CH --> ML
CH --> SBM
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [DynamicCompileTool.cs:20-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L266)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [DynamicCompileTool.cs:20-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L266)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

## Core Components
- DynamicCompilationExecutor: Orchestrates security scanning, validates references, and compiles via CompilationCore. It supports compiling generic base types and permission callbacks.
- DynamicBeingLoader: Manages persisted custom code for silicon beings. Handles encryption/decryption, compilation, and persistence. Provides preview and activation flows.
- CompilationCore: Low-level Roslyn compiler that emits in-memory assemblies and selects target types via a filter function.
- SecurityScanner: Static analysis of source code for dangerous patterns and allowed assembly reference validation.
- CodeEncryption: AES-256-CBC encryption/decryption keyed by silicon being GUID via PBKDF2.
- SiliconBeingBase and SiliconBeingManager: Defines the base behavior type and runtime replacement mechanism for hot-swapping.
- DynamicCompileTool: User-facing tool to compile, save, preview, and activate custom behaviors.
- CoreHost and MainLoop: Application lifecycle and runtime loop that hosts the system.

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [DynamicCompileTool.cs:20-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L266)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

## Architecture Overview
The system separates concerns:
- Security-first compilation for user-provided code via DynamicCompilationExecutor
- Persistence and hot-swap via DynamicBeingLoader
- Low-level compilation via CompilationCore
- Runtime integration via CoreHost and MainLoop

```mermaid
sequenceDiagram
participant User as "User"
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Scanner as "SecurityScanner"
participant Crypto as "CodeEncryption"
participant Core as "CompilationCore"
participant Manager as "SiliconBeingManager"
User->>Tool : "action=save | self_replace | activate"
Tool->>Loader : "CompileBeing(sourceCode, beingId)"
Loader->>Scanner : "Scan(sourceCode)"
Scanner-->>Loader : "SecurityScanResult"
Loader->>Core : "Compile(sourceCode, typeFilter)"
Core-->>Loader : "CompilationResult(CompiledType)"
alt "save"
Loader->>Crypto : "Encrypt(sourceCode, beingId)"
Loader-->>Tool : "Save result"
else "self_replace"
Loader-->>Tool : "CompilationResult"
Tool->>Manager : "ReplaceBeing(beingId, type)"
Manager-->>Tool : "Activation result"
else "activate"
Loader->>Crypto : "Decrypt(code.enc)"
Loader->>Core : "Compile(decrypted, typeFilter)"
Loader-->>Tool : "Type"
Tool->>Manager : "ReplaceBeing(beingId, type)"
end
```

**Diagram sources**
- [DynamicCompileTool.cs:66-225](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L225)
- [DynamicBeingLoader.cs:104-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L158)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CodeEncryption.cs:104-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L187)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)

## Detailed Component Analysis

### DynamicCompilationExecutor
Responsibilities:
- Pre-compilation security scan
- Reference validation against allowed assemblies
- Delegation to CompilationCore for Roslyn compilation
- Type selection via a filter function
- Optional permission callback compilation with dedicated references

Key behaviors:
- Validates presence of JSON and Regex libraries if available
- Builds a whitelist of allowed assembly names
- Emits detailed compilation errors and attaches security results

```mermaid
flowchart TD
Start(["Compile<TBase>(sourceCode, typeNameHint?)"]) --> Scan["SecurityScanner.Scan(sourceCode)"]
Scan --> Passed{"Passed?"}
Passed --> |No| Fail1["Return CompilationResult(false, violations)"]
Passed --> |Yes| Refs["ValidateReferences(referencedNames)"]
Refs --> RefsOK{"Refs OK?"}
RefsOK --> |No| Fail2["Return CompilationResult(false, unauthorized)"]
RefsOK --> |Yes| Delegate["CompilationCore.Compile(sourceCode, typeFilter)"]
Delegate --> Result{"Success?"}
Result --> |Yes| Attach["Attach SecurityResult and Assembly"]
Result --> |No| ReturnErr["Return CompilationResult with Errors"]
Attach --> End(["Return CompilationResult"])
ReturnErr --> End
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [SecurityScanner.cs:44-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L147)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)

### DynamicBeingLoader
Responsibilities:
- Persist and load custom silicon being code encrypted on disk
- Validate allowed references before compilation
- Compile to a type inheriting SiliconBeingBase or IPermissionCallback
- Provide preview, save, delete, and activation flows
- Support stealth permission callback channel

Key behaviors:
- Validates default references against allowed assembly names
- Encrypts/decrypts using GUID-derived keys
- Compiles without security scanning (trusted persisted code)
- Supports preview compilation for validation

```mermaid
sequenceDiagram
participant UI as "Web UI / Tool"
participant Loader as "DynamicBeingLoader"
participant Crypto as "CodeEncryption"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
UI->>Loader : "SaveBeingCode(beingId, dir, sourceCode)"
Loader->>Scanner : "Scan(sourceCode)"
Scanner-->>Loader : "Result"
alt "Rejected"
Loader-->>UI : "false"
else "Accepted"
Loader->>Crypto : "Encrypt(sourceCode, beingId)"
Loader-->>UI : "true"
end
UI->>Loader : "LoadBeingType(beingId, dir)"
Loader->>Crypto : "Decrypt(code.enc)"
Loader->>Loader : "ValidateDefaultReferences()"
Loader->>Core : "Compile(decrypted, typeFilter)"
Core-->>Loader : "CompilationResult"
Loader-->>UI : "Type or throws"
```

**Diagram sources**
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:104-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L158)
- [CodeEncryption.cs:104-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L187)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SecurityScanner.cs:89-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L172)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)

### CompilationCore
Responsibilities:
- Minimal compilation engine using Roslyn
- Builds a curated set of metadata references
- Emits in-memory assemblies and loads them
- Selects target types via a filter function

Key behaviors:
- Adds System.Runtime, System.Linq, System.Text.Json, and System.Text.RegularExpressions when available
- Compiles with Release optimization and disallows unsafe code
- Returns errors as diagnostic messages and attaches the generated assembly for inspection

```mermaid
classDiagram
class CompilationCore {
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
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [CompilationCore.cs:23-49](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L23-L49)

**Section sources**
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)

### SecurityScanner
Responsibilities:
- Detects dangerous patterns in source code (direct IO, process invocation, reflection abuse, P/Invoke, unsafe code)
- Maintains an allowed assembly whitelist for references
- Computes worst-severity violations

Key behaviors:
- Uses compiled Regex patterns for performance
- Returns violations with severity levels
- Validates referenced assemblies against allowed names

```mermaid
flowchart TD
A["Scan(sourceCode)"] --> Loop["For each BannedPattern"]
Loop --> Match{"Pattern matches?"}
Match --> |Yes| Add["Add violation + severity"]
Match --> |No| Next["Next pattern"]
Add --> Next
Next --> Done["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### CodeEncryption
Responsibilities:
- AES-256-CBC encryption/decryption for persisted code
- PBKDF2 key derivation from silicon being GUID
- Encrypted payload format: [Salt][IV][Ciphertext]

Key behaviors:
- Uses uppercase GUID string as password
- Generates random salt and IV per encryption
- Decrypts with verification and returns UTF-8 string

```mermaid
flowchart TD
Start(["Encrypt/Decrypt(source, guid)"]) --> Derive["DeriveKey(guid, salt?)"]
Derive --> AES["AES-256-CBC with IV"]
AES --> Format{"Encrypt or Decrypt"}
Format --> |Encrypt| Pack["Pack: [Salt][IV][Ciphertext]"]
Format --> |Decrypt| Verify["Verify key and decrypt"]
Pack --> End(["Return bytes"])
Verify --> End2(["Return string or null"])
```

**Diagram sources**
- [CodeEncryption.cs:49-96](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L96)
- [CodeEncryption.cs:118-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L187)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

### Relationship with Silicon Beings and Runtime
- SiliconBeingBase defines the base contract for behaviors and tracks whether a being is using a custom compiled implementation.
- SiliconBeingManager orchestrates runtime behavior and supports replacing a being’s implementation with a newly compiled type.
- CoreHost registers services and starts MainLoop, which ticks all registered objects including beings.
- DynamicCompileTool exposes actions to compile, save, preview, and activate custom behaviors for a silicon being.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant Loop as "MainLoop"
participant Manager as "SiliconBeingManager"
participant Being as "SiliconBeingBase"
participant Loader as "DynamicBeingLoader"
Host->>Loop : "Start()"
Loop->>Manager : "Tick(deltaTime)"
Manager->>Being : "Tick(deltaTime)"
Note over Being : "Behavior executes on schedule"
Host->>Loader : "ReplaceBeing(beingId, type) (hot-swap)"
Loader-->>Manager : "Updated type"
```

**Diagram sources**
- [CoreHost.cs:57-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L57-L125)
- [MainLoop.cs:250-308](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L250-L308)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [SiliconBeingBase.cs:146-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L146-L174)

**Section sources**
- [SiliconBeingBase.cs:19-174](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L174)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

## Dependency Analysis
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore
- DynamicBeingLoader depends on SecurityScanner, CodeEncryption, and CompilationCore
- CompilationCore depends on Roslyn and a curated set of metadata references
- DynamicCompileTool depends on DynamicBeingLoader and interacts with SiliconBeingManager
- Runtime components (CoreHost, MainLoop) depend on ServiceLocator and manage lifecycle

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> SS
DBL --> CE["CodeEncryption"]
DBL --> CC
DCT["DynamicCompileTool"] --> DBL
SBM["SiliconBeingManager"] --> DBL
CH["CoreHost"] --> ML["MainLoop"]
CH --> SBM
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:58-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L58-L83)
- [DynamicBeingLoader.cs:30-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30-L42)
- [CompilationCore.cs:28-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L28-L103)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [DynamicCompileTool.cs:20-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L266)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

**Section sources**
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [DynamicBeingLoader.cs:24-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L158)
- [CompilationCore.cs:25-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L173)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [DynamicCompileTool.cs:20-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L266)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [CoreHost.cs:22-125](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L125)
- [MainLoop.cs:18-48](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L48)

## Performance Considerations
- CompilationCore compiles with Release optimization and disallows unsafe code to balance performance and safety.
- SecurityScanner uses compiled Regex patterns for efficient matching.
- DynamicCompilationExecutor validates references early to fail fast and avoid unnecessary Roslyn work.
- Encryption/decryption operations are deterministic and use PBKDF2 with a fixed iteration count; consider caching derived keys if frequent re-encryption is required.
- Logging uses a central LogManager; configure global minimum levels to reduce overhead in production.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Security scan failures: Review violations reported by SecurityScanner and adjust code to avoid banned patterns or references.
- Unauthorized assembly references: Ensure code only references allowed assemblies; the validator reports unauthorized names.
- Compilation errors: Inspect CompilationResult.Errors for Roslyn diagnostics; fix syntax or missing references.
- Decryption failures: Confirm the correct GUID is used; encrypted payloads include salt and IV and must match the original encryption.
- Hot-swap failures: Verify the compiled type inherits the expected base type; use preview compilation before activation.

Operational tips:
- Use preview compilation to validate code before saving or activating.
- Keep logs enabled during development to capture detailed error traces.
- For permission callback hot-swap, use the stealth channel via DynamicBeingLoader and replace the callback in SiliconBeingManager.

**Section sources**
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [CompilationCore.cs:146-155](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L155)
- [CodeEncryption.cs:118-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L187)
- [DynamicBeingLoader.cs:104-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L158)
- [DynamicCompileTool.cs:87-110](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L87-L110)
- [LogManager.cs:37-48](file://src/SiliconLife.Core/Logging/LogManager.cs#L37-L48)

## Conclusion
The Dynamic Code Compilation System provides a secure, auditable, and flexible mechanism to hot-swap AI behaviors for silicon beings. By combining static security scanning, strict reference validation, robust encryption for persisted code, and a minimal Roslyn-based compilation core, it enables safe experimentation and continuous evolution of silicon being behaviors. The runtime integrates seamlessly through CoreHost and MainLoop, allowing seamless activation and updates.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Compile a new silicon being behavior (preview):
  - Use the tool action "compile" with the C# source code parameter.
  - The loader performs a preview compilation and returns success or detailed errors.

- Save and activate a new behavior:
  - Use action "save" to compile and persist the code (encrypted).
  - Use action "self_replace" to compile, save, and immediately replace the caller's implementation.
  - Use action "activate" to load and replace a previously saved behavior.

- Update an existing entity:
  - Compile and save the updated code.
  - Activate the saved code to hot-swap the behavior.

- Handle compilation errors:
  - Inspect CompilationResult.Errors for Roslyn diagnostics.
  - Fix syntax or reference issues and retry.

- Permission callback hot-swap (stealth channel):
  - Compile and save a custom IPermissionCallback implementation.
  - Load and replace the callback in the being’s PermissionManager.

**Section sources**
- [DynamicCompileTool.cs:66-225](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L225)
- [DynamicBeingLoader.cs:104-158](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L158)
- [SiliconBeingManager.cs:424-455](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L424-L455)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
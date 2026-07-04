# Compilation Core Engine

<cite>
**Referenced Files in This Document**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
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
This document explains the CompilationCore engine and its surrounding pipeline for dynamic C# compilation, assembly reference management, type discovery, and secure loading into memory without persistence. It covers:
- Roslyn-based compilation to IL and in-memory load
- Assembly reference configuration and validation
- Type discovery strategies for both being implementations and permission callbacks
- Security scanning and encryption for persisted code
- Integration with SiliconBeingBase and IPermissionCallback
- Concrete examples of configuration, error handling, and performance optimization

## Project Structure
The compilation subsystem is centered around a small set of focused components:
- CompilationCore: Low-level Roslyn compilation and in-memory load
- DynamicCompilationExecutor: High-level API with security scanning and reference validation
- DynamicBeingLoader: Lifecycle manager for custom being code and permission callbacks (decrypt, compile, instantiate)
- SecurityScanner: Static analysis and allowed assembly list enforcement
- CodeEncryption: AES-256 encryption tied to a being’s GUID for persistent storage
- Consumers: Tools and controllers that orchestrate compilation workflows

```mermaid
graph TB
subgraph "Compilation Core"
CC["CompilationCore"]
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Runtime Contracts"
SBB["SiliconBeingBase"]
IPCB["IPermissionCallback"]
PR["PermissionResult"]
end
subgraph "Consumers"
ECT["ExecuteCodeTool"]
DCT["DynamicCompileTool"]
PC["PermissionController"]
end
DCE --> CC
DBL --> CC
DCE --> SS
DBL --> SS
DBL --> CE
DCE --> SBB
DBL --> SBB
DBL --> IPCB
ECT --> DCE
DCT --> DBL
PC --> DBL
```

**Diagram sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)

**Section sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)

## Core Components
- CompilationCore
  - Builds a base set of metadata references (core runtime, collections, LINQ, JSON, regex).
  - Parses source using CSharpSyntaxTree with C# 13 language version.
  - Emits to MemoryStream and loads via Assembly.Load(byte[]), avoiding disk persistence.
  - Applies Release optimizations and disallows unsafe code.
  - Provides a static helper to create instances from results.

- DynamicCompilationExecutor
  - Adds pre-compilation security scanning and assembly reference validation.
  - Delegates actual compilation to CompilationCore.
  - Supports generic base-type targeting and optional type name hints.
  - Exposes a dedicated path for compiling IPermissionCallback implementations.

- DynamicBeingLoader
  - Manages encrypted custom being code and permission callback code.
  - Validates default references against an allowed list before compilation.
  - Loads types by inheritance/interface checks.
  - Persists code only after successful security scan and encryption.

- SecurityScanner
  - Scans source for dangerous patterns (IO, process, network, reflection abuse, P/Invoke, unsafe).
  - Enforces an allowlist of referenced assemblies.

- CodeEncryption
  - Derives AES-256 keys per being GUID using PBKDF2.
  - Encrypts/decrypts source code bytes or strings.

- Runtime contracts
  - SiliconBeingBase: Base class for all beings; compiled custom types must inherit this.
  - IPermissionCallback: Interface for domain-specific permission decisions.
  - PermissionResult: Three-state result used by permission callbacks.

**Section sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)

## Architecture Overview
The system separates concerns between low-level compilation and higher-level orchestration:
- Orchestration layer (tools/controllers) calls either DynamicCompilationExecutor or DynamicBeingLoader depending on use case.
- Both orchestrators perform security scanning and reference validation before delegating to CompilationCore.
- CompilationCore performs parsing, compilation, emission, and in-memory load.
- Type discovery uses filters based on inheritance or interface implementation.
- Persistence is handled separately and always preceded by security scanning and encryption.

```mermaid
sequenceDiagram
participant Caller as "Caller (Tool/Controller)"
participant Orchestrator as "DynamicCompilationExecutor / DynamicBeingLoader"
participant Scanner as "SecurityScanner"
participant Core as "CompilationCore"
participant Loader as "Assembly Load"
participant Finder as "Type Filter"
Caller->>Orchestrator : Compile(source, options)
Orchestrator->>Scanner : Scan(source)
Scanner-->>Orchestrator : SecurityScanResult
Orchestrator->>Orchestrator : ValidateReferences()
Orchestrator->>Core : Compile(source, filter, refs)
Core->>Core : ParseText(CSharp13)
Core->>Core : Emit(MemoryStream)
Core->>Loader : Assembly.Load(bytes)
Loader-->>Core : Assembly
Core->>Finder : Find matching type
Finder-->>Core : Type
Core-->>Orchestrator : CompilationResult
Orchestrator-->>Caller : Result (type, errors, security info)
```

**Diagram sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)

## Detailed Component Analysis

### CompilationCore
Responsibilities:
- Reference management: builds a curated set of MetadataReference entries for common libraries and adds any additional assemblies provided at construction time.
- Parsing: uses CSharpSyntaxTree with C# 13 language version.
- Compilation: creates a CSharpCompilation with Release optimizations and unsafe disabled.
- In-memory load: emits to MemoryStream and loads via Assembly.Load(byte[]).
- Type discovery: applies a caller-provided filter to select the target type.
- Instance creation: static helper to instantiate via parameterless constructor.

Key behaviors:
- If no matching type is found, returns a failure result but still exposes the generated assembly for diagnostics.
- Errors are collected from emit diagnostics and returned in the result.

```mermaid
classDiagram
class CompilationCore {
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
-_baseReferences : MetadataReference[]
}
class CompilationResult {
+bool Success
+Type CompiledType
+string[] Errors
+SecurityScanResult SecurityResult
+Assembly GeneratedAssembly
}
CompilationCore --> CompilationResult : "returns"
```

**Diagram sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)

**Section sources**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)

### DynamicCompilationExecutor
Responsibilities:
- Pre-flight security scanning and reference validation.
- Delegation to CompilationCore with a type filter tailored to a generic base type TBase or explicit type hint.
- Specialized method to compile IPermissionCallback implementations with additional references.

Error handling:
- Returns CompilationResult with aggregated security violations and compilation errors.
- Logs detailed messages for failures.

```mermaid
flowchart TD
Start(["Compile<TBase>(source, typeNameHint)"]) --> Scan["SecurityScanner.Scan(source)"]
Scan --> ScanOK{"Passed?"}
ScanOK -- No --> ReturnFail["Return CompilationResult(failed, violations)"]
ScanOK -- Yes --> Refs["ValidateReferences()"]
Refs --> RefsOK{"Valid?"}
RefsOK -- No --> ReturnRefFail["Return CompilationResult(failed, unauthorized refs)"]
RefsOK -- Yes --> Delegate["CompilationCore.Compile(...)"]
Delegate --> Result["Attach SecurityResult and return"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)

**Section sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)

### DynamicBeingLoader
Responsibilities:
- Manage lifecycle of custom being code and permission callbacks:
  - Read encrypted files, decrypt using CodeEncryption, validate references, compile, and discover types.
  - Persist encrypted code only after passing security scans.
- Type discovery:
  - Being code: find non-abstract type inheriting SiliconBeingBase.
  - Permission callback: find non-abstract type implementing IPermissionCallback.

Persistence flow:
- Save operations encrypt and write to storage.
- Load operations decrypt and compile in-memory.

```mermaid
sequenceDiagram
participant Tool as "DynamicCompileTool"
participant Loader as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Store as "IStorage"
participant Core as "CompilationCore"
Tool->>Loader : SaveBeingCode(beingId, storage, source)
Loader->>Loader : SecurityScanner.Scan(source)
alt Passed
Loader->>Enc : Encrypt(source, beingId)
Enc-->>Loader : bytes
Loader->>Store : Save(code.enc, bytes)
else Failed
Loader-->>Tool : Not saved
end
Tool->>Loader : CompileBeing(source, beingId)
Loader->>Loader : ValidateDefaultReferences()
Loader->>Core : Compile(source, filter(SiliconBeingBase))
Core-->>Loader : CompilationResult
Loader-->>Tool : Result
```

**Diagram sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

**Section sources**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)

### SecurityScanner
Responsibilities:
- Pattern-based static analysis to detect dangerous constructs.
- Maintain an allowlist of permitted assembly names.
- Provide utilities to validate referenced assemblies.

Integration points:
- Called by both DynamicCompilationExecutor and DynamicBeingLoader prior to compilation.
- Used by save flows to gate persistence.

**Section sources**
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)

### CodeEncryption
Responsibilities:
- Derive strong keys per being GUID using PBKDF2.
- Encrypt/decrypt source code bytes or strings with AES-256-CBC.
- Output format includes salt and IV for decryption.

Usage:
- Used by DynamicBeingLoader to persist and retrieve encrypted code.

**Section sources**
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)

### Runtime Contracts: SiliconBeingBase and IPermissionCallback
- SiliconBeingBase: All custom being implementations must inherit this base class. The loader discovers types by checking IsAssignableFrom.
- IPermissionCallback: Custom permission logic implemented by user code; discovered by checking IsAssignableFrom on the interface.
- PermissionResult: Defines Allowed, Denied, AskUser outcomes used by permission callbacks.

**Section sources**
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionResult.cs](file://src/SiliconLife.Core/Security/PermissionResult.cs)

## Dependency Analysis
High-level dependencies:
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore.
- DynamicBeingLoader depends on SecurityScanner, CodeEncryption, and CompilationCore.
- Consumers depend on orchestrators and runtime contracts.

```mermaid
graph LR
DCE["DynamicCompilationExecutor"] --> SS["SecurityScanner"]
DCE --> CC["CompilationCore"]
DBL["DynamicBeingLoader"] --> SS
DBL --> CE["CodeEncryption"]
DBL --> CC
ECT["ExecuteCodeTool"] --> DCE
DCT["DynamicCompileTool"] --> DBL
PC["PermissionController"] --> DBL
CC --> SBB["SiliconBeingBase"]
DBL --> IPCB["IPermissionCallback"]
```

**Diagram sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)

**Section sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [PermissionController.cs](file://src/SiliconLife.App/Web/Controllers/PermissionController.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)

## Performance Considerations
- Use Release optimization level during compilation to improve runtime performance of generated IL.
- Avoid unnecessary additional references; keep the reference set minimal to reduce compilation overhead.
- Prefer type name hints when known to avoid full assembly enumeration for type discovery.
- Reuse CompilationCore instances where possible to amortize reference setup costs.
- For repeated executions, consider caching compiled types if safe and appropriate for your scenario.
- Keep source size reasonable; large inputs increase parse/emit times.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Security scan failures
  - Symptom: Compilation aborted due to banned patterns or unauthorized references.
  - Action: Remove direct IO/process/network calls and replace with executors/tools; ensure referenced assemblies are in the allowed list.

- Unauthorized assembly references
  - Symptom: Error listing unauthorized assemblies.
  - Action: Limit imports to allowed assemblies; add missing allowed names only if necessary and justified.

- No matching type found
  - Symptom: Compilation succeeded but no type matched the filter.
  - Action: Ensure the compiled type inherits SiliconBeingBase or implements IPermissionCallback as required; verify type name hint.

- Decryption failures
  - Symptom: Cannot decrypt stored code.
  - Action: Verify the being GUID matches the one used during encryption; check storage integrity.

- Instance creation failures
  - Symptom: Activator.CreateInstance fails.
  - Action: Ensure the target type has a parameterless constructor and no unresolved dependencies.

Operational tips:
- Inspect CompilationResult.Errors and SecurityResult.Violations for precise diagnostics.
- Log warnings/errors emitted by orchestrators to pinpoint failures early.

**Section sources**
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)

## Conclusion
The CompilationCore engine provides a robust, secure, and efficient pathway for dynamic C# compilation and in-memory execution within the platform. By separating low-level compilation from high-level orchestration, enforcing strict security policies, and leveraging clear type discovery rules, it enables safe extensibility through custom silicon beings and permission callbacks while maintaining strong isolation and performance characteristics.
# Dynamic Being Loader

<cite>
**Referenced Files in This Document**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [CoreHostBuilder.cs](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [Program.cs](file://src/SiliconLife.Default/Program.cs)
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
This document explains the Dynamic Being Loader system that enables dynamic, secure, and runtime-replaceable silicon being implementations. It covers the loader architecture, dynamic assembly loading, and silicon being instantiation processes. It also documents the loading workflow, dependency resolution, runtime environment setup, configuration options, loading policies, and resource management strategies. Practical examples show how to load custom silicon beings, manage assembly dependencies, handle failures, optimize performance, and debug issues. Guidance is included for extending the loader, implementing custom loading strategies, and supporting concurrent loading scenarios.

## Project Structure
The Dynamic Being Loader resides in the Compilation layer and integrates with the runtime and silicon being lifecycle management. The key modules are:
- Loader and compilation pipeline: DynamicBeingLoader, DynamicCompilationExecutor, CompilationCore
- Security and encryption: SecurityScanner, CodeEncryption
- Runtime integration: CoreHost, CoreHostBuilder, ServiceLocator
- Silicon being lifecycle: SiliconBeingManager, SiliconBeingBase, Default implementations
- Factory and default being: ISiliconBeingFactory, DefaultSiliconBeing, DefaultSiliconBeingFactory
- Application bootstrap: Program

```mermaid
graph TB
subgraph "Compilation Layer"
DBL["DynamicBeingLoader"]
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SS["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Runtime Integration"
CH["CoreHost"]
CHB["CoreHostBuilder"]
SL["ServiceLocator"]
PM["SiliconBeingManager"]
end
subgraph "Silicon Being Layer"
SBB["SiliconBeingBase"]
DEF["DefaultSiliconBeing"]
DEF_F["DefaultSiliconBeingFactory"]
IF["ISiliconBeingFactory"]
end
subgraph "Bootstrap"
PRG["Program"]
end
PRG --> CHB
CHB --> CH
CH --> SL
SL --> DBL
SL --> PM
DCE --> SS
DCE --> CC
DBL --> SS
DBL --> CE
DBL --> CC
PM --> SBB
DEF_F --> IF
DEF --> SBB
```

**Diagram sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [CoreHostBuilder.cs:52-52](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L52-L52)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [DefaultSiliconBeingFactory.cs:22-264](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L264)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [Program.cs:96-108](file://src/SiliconLife.Default/Program.cs#L96-L108)

**Section sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [CoreHostBuilder.cs:52-52](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L52-L52)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [DefaultSiliconBeingFactory.cs:22-264](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L264)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)
- [Program.cs:96-108](file://src/SiliconLife.Default/Program.cs#L96-L108)

## Core Components
- DynamicBeingLoader: Orchestrates loading, compiling, and persisting custom silicon being code and permission callbacks. It reads encrypted code files, validates assembly references, compiles via CompilationCore, and instantiates types. It supports preview compilation and persistence of both code and permission callback.
- DynamicCompilationExecutor: Provides a higher-level compilation path with security scanning and reference validation prior to compilation. It delegates to CompilationCore and returns a CompilationResult with optional GeneratedAssembly for inspection.
- CompilationCore: Low-level Roslyn-based compiler that emits in-memory assemblies with controlled references and optimization settings. It finds the target type via a filter function and returns a CompilationResult.
- SecurityScanner: Enforces safe coding by scanning source code for dangerous patterns and validating referenced assemblies against an allowed whitelist.
- CodeEncryption: AES-256-CBC encryption/decryption for persisted code files, keyed by the silicon being’s GUID with PBKDF2-derived keys.
- SiliconBeingManager: Manages the lifecycle of silicon beings, including replacing a being with a compiled type, migrating state, and injecting custom permission callbacks.
- Runtime Integration: CoreHost and CoreHostBuilder register DynamicBeingLoader into ServiceLocator, making it available to the rest of the system. Program bootstraps the loader and applies custom code and callbacks to the curator on startup.

**Section sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [CoreHostBuilder.cs:52-52](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L52-L52)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [Program.cs:96-108](file://src/SiliconLife.Default/Program.cs#L96-L108)

## Architecture Overview
The loader architecture separates concerns across three layers:
- Security and policy enforcement: SecurityScanner validates source patterns and referenced assemblies.
- Compilation pipeline: DynamicCompilationExecutor performs security checks and delegates to CompilationCore; DynamicBeingLoader compiles directly without scanning for existing code.
- Runtime integration: CoreHost registers DynamicBeingLoader; Program applies custom code and callbacks to the curator; SiliconBeingManager replaces and migrates beings.

```mermaid
sequenceDiagram
participant App as "Program"
participant SL as "ServiceLocator"
participant DBL as "DynamicBeingLoader"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
participant PM as "SiliconBeingManager"
App->>SL : Register DynamicBeingLoader
App->>PM : RegisterBeing(curator)
App->>DBL : LoadPermissionCallback(curatorId, dir)
DBL->>SS : ValidateReferences(...)
DBL->>CC : Compile(source, filter)
CC-->>DBL : CompilationResult
DBL-->>App : CompilationResult
App->>PM : ReplacePermissionCallback(curatorId, type)
App->>DBL : LoadBeingType(curatorId, dir)
DBL->>SS : ValidateReferences(...)
DBL->>CC : Compile(source, filter)
CC-->>DBL : CompilationResult
DBL-->>App : Type?
App->>PM : ReplaceBeing(curatorId, type)
```

**Diagram sources**
- [Program.cs:252-293](file://src/SiliconLife.Default/Program.cs#L252-L293)
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

**Section sources**
- [Program.cs:252-293](file://src/SiliconLife.Default/Program.cs#L252-L293)
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

## Detailed Component Analysis

### DynamicBeingLoader
Responsibilities:
- Read and decrypt code.enc and permission.enc using CodeEncryption.
- Validate assembly references against SecurityScanner allowed lists.
- Compile using CompilationCore and locate the target type via a filter.
- Persist custom code and permission callbacks to encrypted files.
- Provide preview compilation and read permission callback source without compiling.

Key behaviors:
- Reference validation ensures only allowed assemblies are referenced.
- CompilationResult encapsulates success, type, errors, and optionally the generated assembly.
- Persistence uses AES-256-CBC with PBKDF2-derived keys keyed by GUID.

```mermaid
classDiagram
class DynamicBeingLoader {
-ILogger _logger
-const string CodeFileName
-const string PermissionCodeFileName
-CompilationCore _compilationCore
+HasCustomCode(beingDirectory) bool
+LoadBeingType(beingId, beingDirectory) Type?
+SaveBeingCode(beingId, beingDirectory, sourceCode) bool
+CompileBeing(sourceCode, beingId) CompilationResult
+HasCustomPermissionCallback(beingDirectory) bool
+LoadPermissionCallback(beingId, beingDirectory) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+GetPermissionCallbackSourceCode(beingId, beingDirectory) string
+SavePermissionCallback(beingId, beingDirectory, sourceCode) bool
+DeleteCustomCode(beingDirectory) bool
+DeleteCustomPermissionCallback(beingDirectory) bool
}
class CompilationCore {
-ILogger _logger
-MetadataReference[] _baseReferences
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object?
}
class SecurityScanner {
+Scan(sourceCode) SecurityScanResult
+ValidateReferences(referencedAssemblies) (bool, string[])
}
class CodeEncryption {
+Encrypt(text, guid) byte[]
+Encrypt(bytes, guid) byte[]
+TryDecrypt(bytes, guid, out bytes) bool
+TryDecryptToString(bytes, guid, out text) bool
}
DynamicBeingLoader --> CompilationCore : "uses"
DynamicBeingLoader --> SecurityScanner : "validates"
DynamicBeingLoader --> CodeEncryption : "encrypts/decrypts"
```

**Diagram sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

**Section sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [DynamicBeingLoader.cs:316-345](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L316-L345)
- [DynamicBeingLoader.cs:354-380](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L354-L380)
- [DynamicBeingLoader.cs:389-418](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L389-L418)
- [DynamicBeingLoader.cs:426-451](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L426-L451)

### DynamicCompilationExecutor
Responsibilities:
- Perform security scanning and reference validation before compilation.
- Delegate compilation to CompilationCore and return a CompilationResult.
- Support compiling permission callback implementations with additional references.

Key behaviors:
- Validates references against allowed assemblies.
- Attaches SecurityScanResult to CompilationResult for auditing.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant SS as "SecurityScanner"
participant CC as "CompilationCore"
Caller->>DCE : Compile<TBase>(sourceCode, typeNameHint?)
DCE->>SS : Scan(sourceCode)
SS-->>DCE : SecurityScanResult
alt Passed
DCE->>DCE : ValidateReferences(...)
DCE->>CC : Compile(sourceCode, filter, additionalRefs?)
CC-->>DCE : CompilationResult
DCE-->>Caller : CompilationResult
else Failed
DCE-->>Caller : CompilationResult(failed)
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)

### CompilationCore
Responsibilities:
- Parse and compile C# source code into an in-memory assembly using Roslyn.
- Manage base references and allow additional references.
- Emit optimized assemblies and load them for type discovery.

Key behaviors:
- Uses LanguageVersion CSharp13 and Release optimization.
- Emits a DynamicallyLinkedLibrary and loads it from memory.
- Filters target types via a provided function.

```mermaid
flowchart TD
Start(["Compile Entry"]) --> Parse["Parse source code"]
Parse --> CombineRefs["Combine base + additional references"]
CombineRefs --> Emit["Emit assembly to memory"]
Emit --> EmitSuccess{"Emit success?"}
EmitSuccess --> |No| ReturnErrors["Return errors"]
EmitSuccess --> |Yes| LoadAsm["Load assembly from memory"]
LoadAsm --> Filter["Apply type filter"]
Filter --> Found{"Target type found?"}
Found --> |No| ReturnNoType["Return 'no matching type'"]
Found --> |Yes| ReturnOk["Return success with type"]
```

**Diagram sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

### SecurityScanner
Responsibilities:
- Detect dangerous patterns in source code (direct IO, process invocation, reflection abuse, unsafe code, etc.).
- Validate referenced assemblies against an allowed whitelist.

Key behaviors:
- Maintains banned patterns with severity levels.
- Validates referenced assemblies and reports unauthorized ones.

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

### CodeEncryption
Responsibilities:
- Encrypt and decrypt persisted code using AES-256-CBC with PBKDF2-derived keys.
- Key derivation uses the being’s GUID as the password.

Key behaviors:
- Output format: [Salt][IV][Ciphertext].
- Provides TryDecrypt and TryDecryptToString helpers.

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

### SiliconBeingManager
Responsibilities:
- Replace a silicon being with a compiled type and migrate state.
- Inject custom permission callbacks and reset them.
- Execute beings with timeouts and circuit breaker protection.

Key behaviors:
- ReplaceBeing attempts to construct the new type with constructor overloads.
- MigrateState copies mutable properties and reuses PermissionManager with preserved callback.

**Section sources**
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)
- [SiliconBeingManager.cs:512-531](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L512-L531)

### Runtime Integration and Bootstrap
- CoreHost registers DynamicBeingLoader into ServiceLocator.
- Program constructs DynamicBeingLoader, sets it on CoreHostBuilder, and applies custom code and callbacks to the curator on startup.
- ServiceLocator provides centralized access to DynamicBeingLoader.

**Section sources**
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [CoreHostBuilder.cs:52-52](file://src/SiliconLife.Core/Runtime/CoreHostBuilder.cs#L52-L52)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [Program.cs:96-108](file://src/SiliconLife.Default/Program.cs#L96-L108)
- [Program.cs:252-293](file://src/SiliconLife.Default/Program.cs#L252-L293)

## Dependency Analysis
The loader depends on:
- CompilationCore for in-memory compilation.
- SecurityScanner for source and reference validation.
- CodeEncryption for secure persistence.
- ServiceLocator and CoreHost for runtime integration.
- SiliconBeingManager for replacing and migrating beings.

```mermaid
graph LR
DBL["DynamicBeingLoader"] --> CC["CompilationCore"]
DBL --> SS["SecurityScanner"]
DBL --> CE["CodeEncryption"]
DCE["DynamicCompilationExecutor"] --> SS
DCE --> CC
CH["CoreHost"] --> SL["ServiceLocator"]
SL --> DBL
PM["SiliconBeingManager"] --> SBB["SiliconBeingBase"]
DEF["DefaultSiliconBeing"] --> SBB
DEF_F["DefaultSiliconBeingFactory"] --> IF["ISiliconBeingFactory"]
```

**Diagram sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [DefaultSiliconBeingFactory.cs:22-264](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L264)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)

**Section sources**
- [DynamicBeingLoader.cs:24-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L42)
- [DynamicCompilationExecutor.cs:56-83](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L83)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [ServiceLocator.cs:50-52](file://src/SiliconLife.Core/ServiceLocator.cs#L50-L52)
- [SiliconBeingManager.cs:170-182](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L182)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [DefaultSiliconBeing.cs:24-505](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeing.cs#L24-L505)
- [DefaultSiliconBeingFactory.cs:22-264](file://src/SiliconLife.Default/SiliconBeing/DefaultSiliconBeingFactory.cs#L22-L264)
- [ISiliconBeingFactory.cs:19-35](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L35)

## Performance Considerations
- Compilation cost: CompilationCore emits optimized assemblies; avoid frequent recompilation by caching and incremental checks.
- Memory usage: In-memory emission and assembly loading occur per compilation; dispose or reuse assemblies judiciously.
- Concurrency: DynamicCompilationExecutor and DynamicBeingLoader operate independently; ensure thread-safe access to shared resources.
- Timeout and circuit breaker: SiliconBeingRunner enforces per-being execution timeouts and tripping after repeated timeouts.
- Reference validation: Limiting references reduces compilation overhead and improves safety.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation failures: Inspect CompilationResult.Errors and CompilationCore diagnostics. Ensure source compiles with allowed references.
- Unauthorized references: Review SecurityScanner allowed assembly names and ValidateReferences results.
- Decryption failures: Verify GUID correctness and persisted file integrity; use TryDecryptToString to diagnose.
- Permission callback injection: Confirm constructor availability and successful callback application via ReplacePermissionCallback.
- Being replacement: Ensure the compiled type inherits SiliconBeingBase and constructor compatibility.

**Section sources**
- [DynamicBeingLoader.cs:147-155](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L147-L155)
- [DynamicCompilationExecutor.cs:100-109](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L109)
- [CompilationCore.cs:146-155](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L155)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

## Conclusion
The Dynamic Being Loader provides a secure, extensible mechanism for loading and replacing silicon being implementations at runtime. By combining strong security checks, controlled compilation, and robust runtime integration, it enables customization while maintaining system stability. Following the guidelines herein will help you implement custom loading strategies, manage dependencies safely, and optimize performance and reliability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Loading a custom silicon being for a curator:
  - Check for custom code presence using HasCustomCode.
  - Load and compile the being type using LoadBeingType.
  - Replace the being with ReplaceBeing and migrate state automatically.

  **Section sources**
  - [DynamicBeingLoader.cs:90-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L90-L159)
  - [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)
  - [Program.cs:277-292](file://src/SiliconLife.Default/Program.cs#L277-L292)

- Managing assembly dependencies:
  - Validate references using ValidateDefaultReferences or ValidateReferences.
  - Ensure only allowed assemblies are referenced to pass security checks.

  **Section sources**
  - [DynamicBeingLoader.cs:50-83](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L50-L83)
  - [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)

- Handling loading failures:
  - Catch exceptions from LoadBeingType and fall back to default implementation.
  - Use ReplaceWithDefault to revert to the baseline being.

  **Section sources**
  - [DynamicBeingLoader.cs:115-121](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L115-L121)
  - [SiliconBeingManager.cs:383-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L383-L420)

- Persisting custom code and permission callbacks:
  - Save code using SaveBeingCode; it performs a security scan first.
  - Save permission callback using SavePermissionCallback with preview compilation support.

  **Section sources**
  - [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
  - [DynamicBeingLoader.cs:389-418](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L389-L418)

- Concurrent loading scenarios:
  - Use separate loader instances per request or guard shared resources.
  - Avoid simultaneous writes to the same being directory; coordinate persistence.

  [No sources needed since this section provides general guidance]

### Extending the Loader
- Implement custom loading strategies:
  - Extend DynamicCompilationExecutor to add domain-specific validations or additional references.
  - Introduce preview modes for testing before persistence.

- Debugging loading issues:
  - Enable detailed logs from DynamicBeingLoader and CompilationCore.
  - Inspect CompilationResult and SecurityScanResult for actionable feedback.

**Section sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
# Code Loader

<cite>
**Referenced Files in This Document**
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
- [ISiliconBeingFactory.cs](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs)
- [DefaultSiliconBeing.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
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
This document explains the DynamicBeingLoader component responsible for loading compiled assemblies and instantiating silicon being objects. It covers the assembly loading context, type resolution, object creation workflows, integration with the silicon beings system, memory management for loaded assemblies, and lifecycle management. It also provides examples for loading custom silicon being behaviors, handling assembly conflicts, and managing memory usage, along with the relationship to the compilation system and runtime framework.

## Project Structure
DynamicBeingLoader resides in the Compilation subsystem and collaborates with:
- CompilationCore for Roslyn-based in-memory compilation
- SecurityScanner for static analysis and reference validation
- CodeEncryption for secure persistence of custom code
- SiliconBeingBase and SiliconBeingManager for runtime integration
- ServiceLocator and CoreHost for service registration and lifecycle

```mermaid
graph TB
subgraph "Compilation"
Dbl["DynamicBeingLoader"]
CC["CompilationCore"]
SCE["SecurityScanner"]
CE["CodeEncryption"]
end
subgraph "Silicon Being Runtime"
SBB["SiliconBeingBase"]
SBM["SiliconBeingManager"]
IF["ISiliconBeingFactory"]
DSF["DefaultSiliconBeingFactory"]
DSB["DefaultSiliconBeing"]
IPC["IPermissionCallback"]
end
subgraph "Runtime Host"
SL["ServiceLocator"]
CH["CoreHost"]
end
Dbl --> CC
Dbl --> SCE
Dbl --> CE
Dbl --> SBB
Dbl --> SBM
Dbl --> IPC
SBM --> SBB
SBM --> IF
IF --> DSF
DSF --> DSB
SL --> Dbl
SL --> SBM
CH --> SL
```

**Diagram sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ISiliconBeingFactory.cs:19-36](file://src/SiliconLife.Core/SiliconBeing/ISiliconBeingFactory.cs#L19-L36)
- [DefaultSiliconBeingFactory.cs:24-276](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L24-L276)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)

## Core Components
- DynamicBeingLoader orchestrates:
  - Reading and decrypting custom code and permission callbacks
  - Validating allowed assembly references
  - Compiling with CompilationCore (Roslyn)
  - Returning compiled types and generated assemblies
  - Persisting encrypted code and callbacks
  - Deleting persisted artifacts
- CompilationCore performs in-memory compilation with Roslyn, emits assemblies, and loads them into the current AppDomain.
- SecurityScanner enforces safe references and detects dangerous patterns.
- CodeEncryption provides AES-256-CBC encryption/decryption keyed by the being’s GUID.
- SiliconBeingBase defines the base contract for all silicon beings.
- SiliconBeingManager executes beings on isolated threads with timeouts and circuit breakers, and supports replacing beings with compiled implementations.
- ServiceLocator and CoreHost integrate services and manage lifecycle.

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ServiceLocator.cs:20-159](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L159)
- [CoreHost.cs:22-152](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L152)

## Architecture Overview
DynamicBeingLoader sits between the silicon beings runtime and the compilation pipeline. It ensures that custom behaviors and permission callbacks are securely loaded, compiled, validated, and injected into the runtime.

```mermaid
sequenceDiagram
participant Host as "CoreHost"
participant SL as "ServiceLocator"
participant Dbl as "DynamicBeingLoader"
participant Sec as "SecurityScanner"
participant CC as "CompilationCore"
participant Enc as "CodeEncryption"
participant SBM as "SiliconBeingManager"
Host->>SL : Register services
SL-->>Dbl : Resolve DynamicBeingLoader
Dbl->>Enc : Decrypt code.enc
Dbl->>Sec : Validate references
Dbl->>CC : Compile with Roslyn
CC-->>Dbl : CompilationResult (Type, Assembly)
Dbl->>SBM : Replace being with compiled type
SBM-->>Host : Execution continues with new type
```

**Diagram sources**
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)
- [ServiceLocator.cs:51-52](file://src/SiliconLife.Core/ServiceLocator.cs#L51-L52)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [SiliconBeingManager.cs:315-375](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L375)

## Detailed Component Analysis

### DynamicBeingLoader: Loading and Instantiation Workflow
DynamicBeingLoader encapsulates the end-to-end process:
- Detect presence of custom code
- Decrypt code.enc using GUID-derived keys
- Validate allowed assembly references
- Compile with CompilationCore to produce an in-memory assembly
- Resolve the first matching type inheriting SiliconBeingBase
- Return the compiled type and optionally the generated assembly for later instantiation

```mermaid
flowchart TD
Start(["LoadBeingType"]) --> CheckFile["Check code.enc exists"]
CheckFile --> |No| ReturnNull["Return null (use default)"]
CheckFile --> |Yes| ReadEnc["Read encrypted code"]
ReadEnc --> Decrypt["Decrypt with GUID"]
Decrypt --> |Fail| ThrowDecrypt["Throw invalid operation"]
Decrypt --> ValidateRefs["Validate allowed references"]
ValidateRefs --> |Invalid| ThrowRefs["Throw invalid operation"]
ValidateRefs --> Compile["Compile with CompilationCore"]
Compile --> |Fail| ThrowCompile["Throw invalid operation"]
Compile --> FindType["Find first type inheriting SiliconBeingBase"]
FindType --> |Found| ReturnType["Return Type"]
FindType --> |Not found| WarnNoType["Warn and return null"]
```

**Diagram sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)

**Section sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

### Permission Callback Loading and Injection
DynamicBeingLoader supports a separate stealth channel for custom permission callbacks:
- Detect presence of permission.enc
- Decrypt and compile IPermissionCallback implementation
- Inject the compiled callback into the being’s PermissionManager

```mermaid
sequenceDiagram
participant Dbl as "DynamicBeingLoader"
participant Enc as "CodeEncryption"
participant Sec as "SecurityScanner"
participant CC as "CompilationCore"
participant SBM as "SiliconBeingManager"
Dbl->>Enc : Decrypt permission.enc
Dbl->>Sec : Validate references
Dbl->>CC : Compile IPermissionCallback
CC-->>Dbl : CompilationResult
Dbl->>SBM : ReplacePermissionCallback(type)
SBM-->>Dbl : Applied or warn
```

**Diagram sources**
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

**Section sources**
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [SiliconBeingManager.cs:429-486](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L429-L486)

### Assembly Loading Context and Type Resolution
- CompilationCore builds a baseline set of metadata references and emits a dynamically linked library in-memory.
- Assembly.Load is used to load the emitted assembly into the current AppDomain.
- DynamicBeingLoader scans the assembly’s types to find the first concrete type extending SiliconBeingBase.
- For permission callbacks, it finds the first type implementing IPermissionCallback.

```mermaid
classDiagram
class CompilationCore {
+Compile(sourceCode, typeFilter, additionalReferences) CompilationResult
+CreateInstance(result) object
}
class DynamicBeingLoader {
+LoadBeingType(beingId, beingDirectory) Type
+LoadPermissionCallback(beingId, beingDirectory) CompilationResult
}
class SiliconBeingBase
class IPermissionCallback
class Assembly
DynamicBeingLoader --> CompilationCore : "delegates compilation"
CompilationCore --> Assembly : "loads emitted assembly"
DynamicBeingLoader --> SiliconBeingBase : "finds derived type"
DynamicBeingLoader --> IPermissionCallback : "finds implementation"
```

**Diagram sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [DynamicBeingLoader.cs:132-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L132-L159)
- [DynamicBeingLoader.cs:284-297](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L284-L297)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

**Section sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [DynamicBeingLoader.cs:132-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L132-L159)
- [DynamicBeingLoader.cs:284-297](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L284-L297)

### Integration with the Silicon Beings System
- Factory and default implementation: DefaultSiliconBeingFactory creates beings with ToolManager, PermissionManager, and systems; DefaultSiliconBeing implements the base behavior.
- Runtime manager: SiliconBeingManager executes beings on isolated threads, applies timeouts/circuit breakers, and supports replacing beings with compiled types or reverting to defaults.
- Service integration: ServiceLocator registers DynamicBeingLoader and resolves it during runtime; CoreHost wires services and starts the runtime loop.

```mermaid
sequenceDiagram
participant DSF as "DefaultSiliconBeingFactory"
participant DSB as "DefaultSiliconBeing"
participant SBM as "SiliconBeingManager"
participant SL as "ServiceLocator"
participant Dbl as "DynamicBeingLoader"
DSF->>DSB : CreateAndConfigureBeing(...)
SBM->>DSB : Register runner and systems
SL-->>Dbl : Resolve DynamicBeingLoader
Dbl->>SBM : ReplaceBeing(...) or ReplaceWithDefault(...)
SBM-->>DSB : State migration and swap
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:122-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L122-L207)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [SiliconBeingManager.cs:315-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L420)
- [ServiceLocator.cs:51-52](file://src/SiliconLife.Core/ServiceLocator.cs#L51-L52)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)

**Section sources**
- [DefaultSiliconBeingFactory.cs:122-207](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeingFactory.cs#L122-L207)
- [DefaultSiliconBeing.cs:26-672](file://src/SiliconLife.Common/SiliconBeing/DefaultSiliconBeing.cs#L26-L672)
- [SiliconBeingManager.cs:315-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L420)
- [ServiceLocator.cs:51-52](file://src/SiliconLife.Core/ServiceLocator.cs#L51-L52)

### Memory Management and Lifecycle
- Assembly lifetime: CompilationCore emits and Assembly.Load loads the assembly into the current AppDomain. The caller retains the GeneratedAssembly reference for potential later disposal or lifecycle management.
- Circuit breaker and timeouts: SiliconBeingManager executes beings on temporary threads with configurable timeouts and tripping thresholds to prevent runaway code.
- Persistence: DynamicBeingLoader persists encrypted code and callbacks to the being’s directory; deletion removes artifacts to revert to defaults.

```mermaid
flowchart TD
Emit["CompilationCore emits assembly"] --> Load["Assembly.Load into AppDomain"]
Load --> HoldRef["Hold GeneratedAssembly reference"]
HoldRef --> Use["Instantiate via Activator"]
Use --> Run["Execute in SiliconBeingManager runner"]
Run --> Timeout{"Timeout/Circuit Breaker?"}
Timeout --> |Yes| Cleanup["Stop thread and cooldown"]
Timeout --> |No| Continue["Continue execution"]
Cleanup --> HoldRef
Continue --> HoldRef
```

**Diagram sources**
- [CompilationCore.cs:159-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L159-L173)
- [SiliconBeingManager.cs:47-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L163)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)

**Section sources**
- [CompilationCore.cs:159-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L159-L173)
- [SiliconBeingManager.cs:47-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L47-L163)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)

### Examples and Best Practices

- Loading a custom silicon being behavior
  - Place code.enc in the being’s directory and ensure the source compiles to a type deriving SiliconBeingBase.
  - Use LoadBeingType to decrypt, validate references, compile, and resolve the type.
  - Replace the being with ReplaceBeing to apply the compiled implementation.

- Handling assembly conflicts
  - ValidateDefaultReferences ensures only allowed assemblies are referenced; unauthorized references cause immediate failure.
  - SecurityScanner.ValidateReferences cross-checks referenced assembly names against an allowed set.

- Managing memory usage
  - Prefer CompileBeing for preview/verification without persistence to avoid long-lived assemblies.
  - Dispose of heavy resources in custom beings and rely on the runtime’s circuit breaker to protect the host.

- Custom permission callback
  - Save permission.enc to override default permission behavior; compile and inject via LoadPermissionCallback and ReplacePermissionCallback.
  - Use CompilePermissionCallback for validation prior to saving.

**Section sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [DynamicBeingLoader.cs:256-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L256-L308)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [SiliconBeingManager.cs:315-420](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L315-L420)

## Dependency Analysis
DynamicBeingLoader depends on:
- CompilationCore for Roslyn compilation and assembly emission
- SecurityScanner for reference validation and pattern scanning
- CodeEncryption for secure persistence and retrieval
- SiliconBeingBase and IPermissionCallback for type resolution
- ServiceLocator and CoreHost for service registration and lifecycle

```mermaid
graph LR
Dbl["DynamicBeingLoader"] --> CC["CompilationCore"]
Dbl --> SCE["SecurityScanner"]
Dbl --> CE["CodeEncryption"]
Dbl --> SBB["SiliconBeingBase"]
Dbl --> IPC["IPermissionCallback"]
Dbl --> SBM["SiliconBeingManager"]
SL["ServiceLocator"] --> Dbl
CH["CoreHost"] --> SL
```

**Diagram sources**
- [DynamicBeingLoader.cs:30-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30-L42)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ServiceLocator.cs:51-52](file://src/SiliconLife.Core/ServiceLocator.cs#L51-L52)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)

**Section sources**
- [DynamicBeingLoader.cs:30-42](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30-L42)
- [CompilationCore.cs:25-103](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L103)
- [SecurityScanner.cs:44-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L111)
- [CodeEncryption.cs:24-61](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L61)
- [SiliconBeingBase.cs:19-175](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L175)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [SiliconBeingManager.cs:170-544](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L544)
- [ServiceLocator.cs:51-52](file://src/SiliconLife.Core/ServiceLocator.cs#L51-L52)
- [CoreHost.cs:91-95](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L91-L95)

## Performance Considerations
- Compilation cost: Roslyn compilation occurs in-memory; avoid frequent recompilation by caching and validating with CompileBeing before saving.
- Reference validation overhead: ValidateDefaultReferences and SecurityScanner.ValidateReferences add minimal overhead but are essential for safety.
- Assembly loading: Assembly.Load is fast but increases AppDomain memory; unload assemblies only if you control the AppDomain (not applicable here).
- Execution isolation: SiliconBeingManager’s runner pattern prevents misbehaving code from blocking the host.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Decryption failures
  - Symptom: Failed to decrypt custom code for being X.
  - Cause: Corrupted file or GUID mismatch.
  - Action: Verify code.enc integrity and being GUID; regenerate if needed.

- Compilation failures
  - Symptom: Compilation failed with diagnostics.
  - Cause: Syntax errors, missing types, or disallowed references.
  - Action: Inspect errors list and fix source; ensure allowed references.

- Unauthorized assembly references
  - Symptom: Unauthorized assembly references detected.
  - Cause: Referencing assemblies outside the allowed set.
  - Action: Remove disallowed references or adjust allowed list.

- No matching type found
  - Symptom: No matching type found in compiled code.
  - Cause: Missing concrete class extending SiliconBeingBase.
  - Action: Define a concrete class inheriting SiliconBeingBase.

- Permission callback constructor issues
  - Symptom: Constructor threw or returned null.
  - Cause: Missing constructor(string) or failing initialization.
  - Action: Ensure constructor accepting app data directory exists and handles initialization safely.

**Section sources**
- [DynamicBeingLoader.cs:115-121](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L115-L121)
- [DynamicBeingLoader.cs:147-155](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L147-L155)
- [SecurityScanner.cs:154-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L154-L172)
- [SiliconBeingManager.cs:457-476](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L457-L476)

## Conclusion
DynamicBeingLoader provides a secure, robust pipeline for loading and instantiating custom silicon being behaviors and permission callbacks. By combining in-memory compilation, strict reference validation, and encrypted persistence, it integrates tightly with the silicon beings runtime while maintaining host stability through circuit breakers and timeouts. Proper use of preview compilation, allowed reference lists, and careful assembly lifecycle management ensures safe and efficient operation.
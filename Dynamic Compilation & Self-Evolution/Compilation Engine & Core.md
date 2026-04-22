# Compilation Engine & Core

<cite>
**Referenced Files in This Document**
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [SiliconLife.Core.csproj](file://src/SiliconLife.Core/SiliconLife.Core.csproj)
- [SiliconLife.Default.csproj](file://src/SiliconLife.Default/SiliconLife.Default.csproj)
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
This document explains the compilation engine and core compilation system used by the SiliconLife project. It focuses on the CompilationCore architecture, the Roslyn-based compilation pipeline, and the DynamicCompilationExecutor implementation. It also covers compilation workflows, syntax parsing, semantic analysis, code generation, configuration options, optimization settings, performance tuning, caching strategies, incremental compilation support, memory management, and guidelines for extending the system with custom compilation targets.

## Project Structure
The compilation system resides primarily in the SiliconLife.Core project under the Compilation namespace. It integrates with the broader system through:
- CompilationCore: Low-level Roslyn-based compilation without security scanning.
- DynamicCompilationExecutor: High-level executor that adds security scanning and permission checks.
- DynamicBeingLoader: Full lifecycle manager for silicon beings’ custom compiled code, including encryption, persistence, and loading.
- SecurityScanner: Static analysis of source code and allowed assembly references.
- CodeEncryption: AES-256 encryption/decryption for persisted code.
- Integration with SiliconBeingBase and IPermissionCallback for runtime behavior.

```mermaid
graph TB
subgraph "Compilation Core"
CC["CompilationCore"]
SEC["SecurityScanner"]
ENC["CodeEncryption"]
end
subgraph "Executors"
DCE["DynamicCompilationExecutor"]
DBL["DynamicBeingLoader"]
end
subgraph "Runtime Types"
SBB["SiliconBeingBase"]
IPCB["IPermissionCallback"]
end
subgraph "Integration"
DCT["DynamicCompileTool"]
COREPROJ["SiliconLife.Core.csproj"]
DEFPROJ["SiliconLife.Default.csproj"]
LOGM["LogManager"]
end
DCT --> DBL
DCE --> CC
DBL --> CC
DBL --> ENC
DCE --> SEC
DBL --> SEC
CC --> LOGM
DCE --> LOGM
DBL --> LOGM
SBB --> DBL
IPCB --> DCE
COREPROJ --> CC
DEFPROJ --> DCT
```

**Diagram sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DynamicCompileTool.cs:18-264](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L264)
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)
- [LogManager.cs:21-343](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L343)

**Section sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Core Components
- CompilationCore: Provides in-memory Roslyn compilation with configurable metadata references and emits a dynamically linked library. It parses C# source with CSharpSyntaxTree, builds CSharpCompilation with Release optimization and unsafe disabled, and loads the resulting assembly into memory.
- DynamicCompilationExecutor: Wraps CompilationCore with security scanning and reference validation. It compiles code targeting a base type (e.g., SiliconBeingBase) or a specific interface (e.g., IPermissionCallback).
- DynamicBeingLoader: Manages the full lifecycle of a silicon being’s custom code, including encryption, persistence, loading, and runtime replacement. It validates references and compiles without security scanning.
- SecurityScanner: Implements static analysis to detect dangerous patterns and validates referenced assemblies against an allowed whitelist.
- CodeEncryption: AES-256-CBC encryption/decryption using PBKDF2-derived keys from the being’s GUID.
- Integration points: SiliconBeingBase and IPermissionCallback define the runtime contracts for compiled types.

**Section sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Architecture Overview
The compilation system follows a layered design:
- Low-level compilation via CompilationCore using Roslyn.
- High-level orchestration via DynamicCompilationExecutor with security scanning and reference validation.
- Full lifecycle management via DynamicBeingLoader for silicon beings.
- Security enforcement through SecurityScanner.
- Persistence and confidentiality via CodeEncryption.
- Runtime integration with SiliconBeingBase and IPermissionCallback.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DCE as "DynamicCompilationExecutor"
participant SEC as "SecurityScanner"
participant CC as "CompilationCore"
participant RT as "Runtime Type"
Caller->>DCE : "Compile<TBase>(sourceCode, typeNameHint?)"
DCE->>SEC : "Scan(sourceCode)"
SEC-->>DCE : "SecurityScanResult"
DCE->>DCE : "ValidateReferences()"
alt "Security passes"
DCE->>CC : "Compile(sourceCode, typeFilter)"
CC-->>DCE : "CompilationResult"
DCE-->>Caller : "CompilationResult"
Caller->>RT : "CreateInstance(result)"
else "Security fails"
DCE-->>Caller : "CompilationResult with errors"
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

## Detailed Component Analysis

### CompilationCore
CompilationCore encapsulates the Roslyn compilation pipeline:
- Metadata references: Base references include mscorlib/System.Private.CoreLib, System.Console, System.Collections, System.Runtime, System.Linq, System.Text.Json, System.Text.RegularExpressions, and any additional assemblies provided at construction.
- Parsing: CSharpSyntaxTree.ParseText with LanguageVersion.CSharp13.
- Compilation: CSharpCompilation.Create with OutputKind.DynamicallyLinkedLibrary, OptimizationLevel.Release, AllowUnsafe(false).
- Emit and load: Emits to a MemoryStream and loads into memory.
- Type selection: Applies a typeFilter to locate the target type within the compiled assembly.
- Instance creation: Provides a helper to instantiate the compiled type via Activator.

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
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)
- [DynamicCompilationExecutor.cs:23-49](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L23-L49)

**Section sources**
- [CompilationCore.cs:25-196](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L196)

### DynamicCompilationExecutor
DynamicCompilationExecutor orchestrates secure compilation:
- Security scanning: Calls SecurityScanner.Scan before compilation.
- Reference validation: Validates referenced assemblies against an allowed set.
- Compilation: Delegates to CompilationCore.Compile with a type filter that selects a type inheriting from a specified base type or implementing a specific interface.
- Specialized compilation: CompilePermissionCallback compiles code implementing IPermissionCallback with additional references.
- Instance creation: Provides a helper to instantiate the compiled type.

```mermaid
sequenceDiagram
participant Client as "Client"
participant DCE as "DynamicCompilationExecutor"
participant SEC as "SecurityScanner"
participant CC as "CompilationCore"
Client->>DCE : "Compile<TBase>(sourceCode, typeNameHint?)"
DCE->>SEC : "Scan(sourceCode)"
SEC-->>DCE : "SecurityScanResult"
alt "Passed"
DCE->>DCE : "ValidateReferences()"
DCE->>CC : "Compile(..., typeFilter)"
CC-->>DCE : "CompilationResult"
DCE-->>Client : "CompilationResult"
else "Failed"
DCE-->>Client : "CompilationResult with violations"
end
```

**Diagram sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)

### DynamicBeingLoader
DynamicBeingLoader manages the lifecycle of a silicon being’s custom compiled code:
- Encryption/decryption: Uses CodeEncryption for storing and retrieving code.
- Reference validation: Validates default references against allowed assembly names.
- Compilation: Compiles code using CompilationCore without security scanning.
- Loading: Loads the compiled assembly and instantiates the type.
- Persistence: Saves code to disk and deletes saved code when requested.
- Permission callback: Supports compiling and loading a separate IPermissionCallback implementation.

```mermaid
flowchart TD
Start(["LoadBeingType(beingId, directory)"]) --> CheckFile["Check code.enc exists"]
CheckFile --> |No| ReturnNull["Return null (use default)"]
CheckFile --> |Yes| Decrypt["Decrypt with CodeEncryption"]
Decrypt --> |Fail| ThrowError["Throw InvalidOperationException"]
Decrypt --> ValidateRefs["ValidateDefaultReferences()"]
ValidateRefs --> |Invalid| ThrowError
ValidateRefs --> Compile["CompilationCore.Compile(...)"]
Compile --> |Fail| ThrowError
Compile --> ReturnType["Return compiled Type"]
```

**Diagram sources**
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-452](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L452)

### SecurityScanner
SecurityScanner performs static analysis:
- Banned patterns: Detects dangerous constructs like direct file IO, process invocation, reflection abuse, environment exit, AppDomain, thread abort, P/Invoke, unsafe code, and accessing non-public members via reflection.
- Allowed assemblies: Maintains a whitelist of assembly names that compiled code can reference.
- Validation: Validates referenced assemblies against the allowed set.

```mermaid
flowchart TD
Start(["Scan(sourceCode)"]) --> Iterate["Iterate banned patterns"]
Iterate --> Match{"Pattern matched?"}
Match --> |Yes| Record["Record violation<br/>and update worst severity"]
Match --> |No| Next["Next pattern"]
Record --> Next
Next --> Done["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [SecurityScanner.cs:44-181](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L181)

### CodeEncryption
CodeEncryption provides AES-256-CBC encryption/decryption:
- Key derivation: PBKDF2 with a random salt and a fixed iteration count.
- Encryption: Produces [Salt][IV][Ciphertext].
- Decryption: Recovers plaintext using the derived key and IV.
- GUID-based password: Uppercase GUID string serves as the password.

```mermaid
flowchart TD
Start(["Encrypt/Decrypt"]) --> Derive["DeriveKey(guid, salt?)"]
Derive --> AES["AES-256-CBC"]
AES --> Output["Encrypt: [Salt][IV][Ciphertext]<br/>Decrypt: plaintext bytes"]
```

**Diagram sources**
- [CodeEncryption.cs:49-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L186)

**Section sources**
- [CodeEncryption.cs:24-187](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L187)

### Integration with Runtime Types
- SiliconBeingBase: Abstract base class for silicon beings. Dynamic compilation can produce types that inherit from this base to replace default implementations.
- IPermissionCallback: Interface for domain-specific permission evaluation. DynamicCompilationExecutor.CompilePermissionCallback compiles code implementing this interface.

```mermaid
classDiagram
class SiliconBeingBase {
+Guid Id
+string Name
+bool IsCustomCompiled
+string? CustomTypeName
+abstract bool IsIdle
+abstract Tick(deltaTime)
}
class IPermissionCallback {
<<interface>>
+Evaluate(callerId, permissionType, resource) PermissionResult
}
class DynamicCompilationExecutor {
+Compile<TBase>(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
}
DynamicCompilationExecutor --> IPermissionCallback : "compiles"
SiliconBeingBase <|-- CustomBeing : "custom compiled"
```

**Diagram sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [DynamicCompilationExecutor.cs:93-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L232)

**Section sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)

## Dependency Analysis
- CompilationCore depends on Microsoft.CodeAnalysis.CSharp for parsing and compilation.
- DynamicCompilationExecutor depends on CompilationCore, SecurityScanner, and type constraints for base types and interfaces.
- DynamicBeingLoader depends on CompilationCore, CodeEncryption, and SecurityScanner for reference validation.
- Integration projects reference the core compilation libraries and Roslyn.

```mermaid
graph LR
CC["CompilationCore"] --> ROSLYN["Microsoft.CodeAnalysis.CSharp"]
DCE["DynamicCompilationExecutor"] --> CC
DCE --> SEC["SecurityScanner"]
DBL["DynamicBeingLoader"] --> CC
DBL --> SEC
DBL --> ENC["CodeEncryption"]
DCT["DynamicCompileTool"] --> DBL
COREPROJ["SiliconLife.Core.csproj"] --> ROSLYN
DEFPROJ["SiliconLife.Default.csproj"] --> DCT
```

**Diagram sources**
- [SiliconLife.Core.csproj:9-11](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L9-L11)
- [SiliconLife.Default.csproj:3-9](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L3-L9)
- [CompilationCore.cs:14-16](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L14-L16)
- [DynamicCompilationExecutor.cs:14-16](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L14-L16)
- [DynamicBeingLoader.cs:14](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L14)

**Section sources**
- [SiliconLife.Core.csproj:1-14](file://src/SiliconLife.Core/SiliconLife.Core.csproj#L1-L14)
- [SiliconLife.Default.csproj:1-19](file://src/SiliconLife.Default/SiliconLife.Default.csproj#L1-L19)

## Performance Considerations
- Optimization level: CompilationCore compiles with OptimizationLevel.Release, which improves runtime performance at the cost of debuggability.
- Unsafe code: CompilationCore disallows unsafe code, reducing risk but potentially limiting performance-critical scenarios.
- Memory usage: CompilationCore emits to a MemoryStream and loads the assembly into memory; ensure to dispose streams promptly and avoid retaining unnecessary references to assemblies.
- Reference assembly management: CompilationCore preloads reference assemblies (System.Runtime, System.Linq, System.Text.Json, System.Text.RegularExpressions) to reduce missing reference errors and improve reliability.
- Logging overhead: Logging is performed via LogManager; tune global minimum log level to reduce overhead in production environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Compilation failures: CompilationCore returns CompilationResult with Errors. Inspect diagnostics and fix syntax/type errors.
- No matching type: If the type filter does not find a suitable type, ensure the compiled code defines a concrete type inheriting from the expected base or implementing the expected interface.
- Security scan failures: Review SecurityScanResult.Violations to identify banned patterns and adjust code accordingly.
- Unauthorized assembly references: Validate referenced assemblies against SecurityScanner.AllowedAssemblyNames and remove or refactor code using disallowed assemblies.
- Decryption failures: Verify the GUID used for encryption/decryption matches the being’s GUID and that the encrypted file is intact.
- Permission callback compilation: Use DynamicCompilationExecutor.CompilePermissionCallback to compile and validate IPermissionCallback implementations.

**Section sources**
- [CompilationCore.cs:146-172](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L172)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [SecurityScanner.cs:118-172](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L172)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)

## Conclusion
The compilation engine combines Roslyn-based in-memory compilation with robust security scanning and reference validation. DynamicCompilationExecutor and DynamicBeingLoader provide complementary workflows: secure, policy-aware compilation for general use and lifecycle management for silicon beings’ custom code. The system emphasizes safety, modularity, and extensibility, enabling developers to compile and integrate custom targets while maintaining strict controls over allowed operations and references.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Compilation Workflows
- General compilation: DynamicCompilationExecutor.Compile<TBase> performs security scanning, reference validation, and delegates to CompilationCore.Compile.
- Permission callback compilation: DynamicCompilationExecutor.CompilePermissionCallback compiles IPermissionCallback implementations with additional references.
- Silicon being lifecycle: DynamicBeingLoader handles encryption, persistence, loading, and runtime replacement of custom compiled types.

**Section sources**
- [DynamicCompilationExecutor.cs:93-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L232)
- [DynamicBeingLoader.cs:104-308](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L308)

### Compilation Configuration Options
- Language version: CompilationCore uses LanguageVersion.CSharp13 for parsing.
- Output kind: DynamicallyLinkedLibrary for emitted assemblies.
- Optimization: Release optimization enabled.
- Unsafe code: Disallowed.
- Additional references: CompilationCore accepts extra MetadataReference instances; DynamicCompilationExecutor and DynamicBeingLoader add specific references as needed.

**Section sources**
- [CompilationCore.cs:122-141](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L122-L141)

### Incremental Compilation and Caching
- Current implementation: CompilationCore performs in-memory compilation and loads assemblies into memory without explicit caching or incremental compilation support.
- Recommendations: For frequent recompilations, consider caching compiled assemblies keyed by source hash and invalidating on changes. Integrate Roslyn’s incremental compilation APIs for improved performance in hot-reload scenarios.

[No sources needed since this section provides general guidance]

### Practical Examples
- Compiling a silicon being type: Use DynamicBeingLoader.CompileBeing to validate references and compile code targeting SiliconBeingBase.
- Compiling a permission callback: Use DynamicCompilationExecutor.CompilePermissionCallback to compile IPermissionCallback implementations.
- Handling errors: Inspect CompilationResult.Errors and SecurityScanResult.Violations to diagnose issues.

**Section sources**
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [DynamicCompilationExecutor.cs:182-232](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L182-L232)

### Extending the Compilation System
- Define a new base type: Extend SiliconBeingBase or implement a new interface contract.
- Add allowed assemblies: Extend SecurityScanner.AllowedAssemblyNames to permit additional references.
- Integrate with tools: Use DynamicCompileTool to expose compilation actions to users.
- Logging: Utilize LogManager.Instance.GetLogger<T>() for structured logging across components.

**Section sources**
- [SiliconBeingBase.cs:19-168](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L19-L168)
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)
- [DynamicCompileTool.cs:18-264](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L264)
- [LogManager.cs:21-343](file://src/SiliconLife.Core/Logging/LogManager.cs#L21-L343)
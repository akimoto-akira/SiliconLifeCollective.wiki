# Development Tools

<cite>
**Referenced Files in This Document**
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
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
This document explains the development and code execution tools that enable silicon beings to safely modify and extend system behavior at runtime. It focuses on two primary tools:
- ExecuteCodeTool: a curated, manager-only tool for compiling and executing C# scripts with security scanning and timeouts.
- DynamicCompileTool: a per-being tool for compiling, validating, saving, previewing, activating, and self-replacing silicon being behaviors.

It also documents the underlying compilation and security infrastructure, including sandboxing, code validation, encryption, and execution contexts. Guidance is provided for secure development practices, debugging, performance tuning, and deployment patterns for dynamic behavior updates.

## Project Structure
The development tools reside in the Common layer and integrate with the Core compilation and security subsystems. The Common tools expose JSON Schema-defined APIs consumable by AI agents, while the Core handles Roslyn-based compilation, security scanning, and persistence.

```mermaid
graph TB
subgraph "Common Layer"
ECT["ExecuteCodeTool.cs"]
DCT["DynamicCompileTool.cs"]
end
subgraph "Core Compilation"
DCE["DynamicCompilationExecutor.cs"]
DBL["DynamicBeingLoader.cs"]
CC["CompilationCore.cs"]
SS["SecurityScanner.cs"]
CE["CodeEncryption.cs"]
end
subgraph "Tool Infrastructure"
IT["ITool.cs"]
TM["ToolManager.cs"]
TR["ToolResult.cs"]
TC["ToolCall.cs"]
SM["SiliconManagerOnlyAttribute.cs"]
end
ECT --> DCE
DCT --> DBL
DCE --> CC
DBL --> CC
DCE --> SS
DBL --> SS
DBL --> CE
TM --> IT
TM --> TR
TM --> TC
ECT -. uses attribute .-> SM
```

**Diagram sources**
- [ExecuteCodeTool.cs:1-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L1-L220)
- [DynamicCompileTool.cs:1-267](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L267)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicBeingLoader.cs:1-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L453)
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)

**Section sources**
- [ExecuteCodeTool.cs:1-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L1-L220)
- [DynamicCompileTool.cs:1-267](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L1-L267)
- [DynamicCompilationExecutor.cs:1-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L1-L256)
- [DynamicBeingLoader.cs:1-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L1-L453)
- [CompilationCore.cs:1-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L1-L197)
- [SecurityScanner.cs:1-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L1-L182)
- [CodeEncryption.cs:1-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L1-L188)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)

## Core Components
- ExecuteCodeTool: Manager-only tool that compiles and executes C# scripts with security scanning and a configurable timeout. It wraps user-provided code into a class with an Execute method and invokes it reflectively.
- DynamicCompileTool: Per-being tool enabling compile, save, preview, activate, and self-replace workflows for silicon being behaviors. It persists encrypted code and supports runtime replacement via the silicon being manager.
- DynamicCompilationExecutor: Orchestrates security scanning, reference validation, and delegation to CompilationCore for Roslyn compilation. It supports specialized compilation for permission callbacks.
- DynamicBeingLoader: Manages loading, compiling, and persisting per-being custom code and permission callbacks. It validates references, decrypts code, compiles, and persists encrypted artifacts.
- CompilationCore: Low-level Roslyn-based compiler that emits in-memory assemblies and selects target types via filters. It provides safe reference assemblies and instance creation helpers.
- SecurityScanner: Static analysis engine detecting dangerous patterns and enforcing allowed assembly references. It produces pass/fail results with severity tracking.
- CodeEncryption: AES-256-CBC encryption/decryption for storing custom code securely, keyed by the silicon being’s GUID using PBKDF2.
- Tool infrastructure: ITool, ToolManager, ToolResult, ToolCall, and SiliconManagerOnlyAttribute define the tool contract, discovery, execution, and access control.

**Section sources**
- [ExecuteCodeTool.cs:27-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L220)
- [DynamicCompileTool.cs:20-267](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L267)
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

## Architecture Overview
The tools integrate with the silicon being runtime through a layered design:
- Tool layer: ITool implementations define capabilities and parameters.
- Execution layer: ToolManager discovers, validates, and executes tools.
- Compilation layer: DynamicCompilationExecutor and DynamicBeingLoader handle security scanning, reference validation, and Roslyn compilation.
- Persistence layer: CodeEncryption stores encrypted code and callbacks; DynamicBeingLoader manages file-based persistence.
- Runtime layer: Replace logic in DynamicCompileTool triggers silicon being manager to swap implementations.

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant TM as "ToolManager"
participant DCT as "DynamicCompileTool"
participant DBL as "DynamicBeingLoader"
participant CC as "CompilationCore"
participant FS as "File System"
AI->>TM : "dynamic_compile" with parameters
TM->>DCT : ExecuteTool("dynamic_compile", args)
DCT->>DBL : CompileBeing(sourceCode, callerId)
DBL->>CC : Compile(sourceCode, filter)
CC-->>DBL : CompilationResult
alt save or self_replace
DCT->>FS : Write encrypted code.enc
end
opt self_replace
DCT->>TM : ReplaceBeing(callerId, compiledType)
end
DCT-->>TM : ToolResult
TM-->>AI : Result
```

**Diagram sources**
- [ToolManager.cs:170-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L170-L214)
- [DynamicCompileTool.cs:66-184](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L184)
- [DynamicBeingLoader.cs:207-236](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L207-L236)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

## Detailed Component Analysis

### ExecuteCodeTool
Purpose:
- Compile and execute C# scripts with security scanning and a timeout.
- Restricted to Silicon Curators via [SiliconManagerOnly].

Key behaviors:
- Parameter schema defines action, code, and optional timeout.
- Wraps user code into a class with an Execute method and compiles it.
- Executes via reflection with a cancellation token and timeout.
- Aggregates security violations and compilation errors into a single failure message.

```mermaid
sequenceDiagram
participant Caller as "Caller (Curator)"
participant ECT as "ExecuteCodeTool"
participant DCE as "DynamicCompilationExecutor"
participant CC as "CompilationCore"
Caller->>ECT : Execute("run_script", {code, timeout})
ECT->>ECT : WrapCodeInClass(code)
ECT->>DCE : Compile<object>(wrappedCode, "ScriptExecutor")
DCE-->>ECT : CompilationResult
alt success
ECT->>CC : CreateInstance(result)
ECT->>Caller : Invoke Execute() with timeout
else failure
ECT-->>Caller : Failure with violations + errors
end
```

**Diagram sources**
- [ExecuteCodeTool.cs:81-201](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L81-L201)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:180-195](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L180-L195)

**Section sources**
- [ExecuteCodeTool.cs:27-220](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L220)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

### DynamicCompileTool
Purpose:
- Provide per-being dynamic compilation and behavior modification workflows.

Actions:
- compile: Validate code without saving.
- save: Compile and persist encrypted code.
- self_replace: Compile, save, and immediately replace the caller’s implementation.
- activate: Activate previously saved code.
- preview_saved: Decrypt and return saved code for review.
- clear_saved: Remove saved code.

```mermaid
flowchart TD
Start(["Action Received"]) --> Choose{"Action"}
Choose --> |compile| Compile["CompileBeing(sourceCode)"]
Choose --> |save| Save["CompileBeing -> SaveBeingCode"]
Choose --> |self_replace| SelfReplace["CompileBeing -> SaveBeingCode -> ReplaceBeing"]
Choose --> |activate| Activate["LoadBeingType -> ReplaceBeing"]
Choose --> |preview_saved| Preview["Read and decrypt code.enc"]
Choose --> |clear_saved| Clear["Delete code.enc"]
Compile --> CompileOK{"Success?"}
Save --> SaveOK{"Saved?"}
SelfReplace --> ReplaceOK{"Replaced?"}
Activate --> ActivateOK{"Loaded & Replaced?"}
Preview --> PreviewOK{"Decrypted?"}
Clear --> Done(["Done"])
CompileOK --> |Yes| OK1["Report type info"]
CompileOK --> |No| Err1["Report errors"]
SaveOK --> |Yes| OK2["Success"]
SaveOK --> |No| Err2["Security or IO error"]
ReplaceOK --> |Yes| OK3["Success"]
ReplaceOK --> |No| Err3["Not registered or replace failed"]
ActivateOK --> |Yes| OK4["Success"]
ActivateOK --> |No| Err4["Load failed or not registered"]
PreviewOK --> |Yes| OK5["Return code"]
PreviewOK --> |No| Err5["Decrypt failed"]
```

**Diagram sources**
- [DynamicCompileTool.cs:66-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L266)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:177-184](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L177-L184)
- [DynamicBeingLoader.cs:186-225](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L186-L225)
- [DynamicBeingLoader.cs:354-380](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L354-L380)
- [DynamicBeingLoader.cs:426-435](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L426-L435)

**Section sources**
- [DynamicCompileTool.cs:20-267](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L267)

### DynamicCompilationExecutor
Responsibilities:
- Security scanning prior to compilation.
- Reference validation against allowed assemblies.
- Delegation to CompilationCore for Roslyn compilation.
- Specialized compilation for IPermissionCallback.

```mermaid
classDiagram
class DynamicCompilationExecutor {
-ILogger _logger
-CompilationCore _compilationCore
-string[] _allowedAssemblyPaths
+Compile<TBase>(sourceCode, typeNameHint) CompilationResult
+CompilePermissionCallback(sourceCode) CompilationResult
+CreateInstance(result) object?
}
class CompilationCore {
-ILogger _logger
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
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

**Section sources**
- [DynamicCompilationExecutor.cs:56-256](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L256)

### DynamicBeingLoader
Responsibilities:
- Validate default references for allowed assemblies.
- Load and decrypt code.enc and permission.enc.
- Compile via CompilationCore (no security scan here).
- Persist encrypted code and callbacks.
- Support preview and activation flows.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant DBL as "DynamicBeingLoader"
participant CC as "CompilationCore"
participant FS as "File System"
participant CE as "CodeEncryption"
Caller->>DBL : SaveBeingCode(beingId, dir, sourceCode)
DBL->>CE : Encrypt(sourceCode, beingId)
DBL->>FS : Write code.enc
Caller->>DBL : LoadBeingType(beingId, dir)
DBL->>FS : Read code.enc
DBL->>CE : TryDecryptToString
DBL->>CC : Compile(sourceCode, filter)
CC-->>DBL : CompilationResult
DBL-->>Caller : Type or error
```

**Diagram sources**
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:104-159](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L104-L159)
- [CodeEncryption.cs:104-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L104-L108)
- [CodeEncryption.cs:168-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L168-L186)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)

**Section sources**
- [DynamicBeingLoader.cs:24-453](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L453)

### CompilationCore
Responsibilities:
- Build Roslyn compilation with safe reference assemblies.
- Emit in-memory assembly and load it.
- Select target type via a filter function.
- Provide instance creation helper.

```mermaid
flowchart TD
A["Parse source"] --> B["Build MetadataReferences"]
B --> C["Create CSharpCompilation"]
C --> D["Emit to MemoryStream"]
D --> E{"Emit success?"}
E --> |Yes| F["Load Assembly"]
F --> G["Apply typeFilter"]
G --> H["Return CompilationResult"]
E --> |No| I["Collect diagnostics"]
I --> H
```

**Diagram sources**
- [CompilationCore.cs:121-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L121-L173)

**Section sources**
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)

### SecurityScanner
Responsibilities:
- Detect dangerous patterns (direct IO, process invocation, reflection abuse, unsafe code, P/Invoke, environment exit, AppDomain, Thread.Abort).
- Enforce allowed assembly names whitelist.
- Track worst severity and produce violation list.

```mermaid
flowchart TD
S["Scan(sourceCode)"] --> P["Iterate banned patterns"]
P --> V{"Pattern matched?"}
V --> |Yes| L["Add violation + severity"]
V --> |No| N["Next pattern"]
L --> M["Update worst severity"]
N --> M
M --> R["Return SecurityScanResult"]
```

**Diagram sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)

### CodeEncryption
Responsibilities:
- AES-256-CBC encryption/decryption with PBKDF2-derived keys.
- Key derived from the silicon being’s GUID (uppercase) with salt and IV included in output.
- Provides TryDecrypt and TryDecryptToString helpers.

```mermaid
flowchart TD
K["DeriveKey(guid, salt?)"] --> E["Encrypt(plain, guid)"]
E --> O["Output: salt + IV + ciphertext"]
D["TryDecrypt(bytes, guid)"] --> U["Decrypt -> plaintext bytes"]
U --> T["TryDecryptToString -> UTF-8 string"]
```

**Diagram sources**
- [CodeEncryption.cs:49-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L108)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)

**Section sources**
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

### Tool Infrastructure
- ITool: Contract for tools, including name, description, localization, parameter schema, and execution.
- ToolManager: Discovers tools by reflection, registers them, and executes with parameter conversion and memory recording.
- ToolResult: Standardized success/failure messaging and optional data.
- ToolCall: Represents a tool call from AI responses.
- SiliconManagerOnlyAttribute: Restricts tools to Silicon Curators.

```mermaid
classDiagram
class ITool {
<<interface>>
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
-Dictionary~string, ITool~ _tools
+RegisterTool(tool) void
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, parameters, being) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class ToolResult {
+bool Success
+string Message
+object? Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
class ToolCall {
+string Id
+string Name
+Dictionary~string, object~ Arguments
}
class SiliconManagerOnlyAttribute
ToolManager --> ITool : "manages"
ToolManager --> ToolResult : "returns"
ToolManager --> ToolCall : "consumes"
ITool <|.. ExecuteCodeTool
ITool <|.. DynamicCompileTool
ExecuteCodeTool ..> SiliconManagerOnlyAttribute : "restricted"
```

**Diagram sources**
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

**Section sources**
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolManager.cs:24-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L362)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

## Dependency Analysis
- ExecuteCodeTool depends on DynamicCompilationExecutor and CompilationCore.
- DynamicCompileTool depends on DynamicBeingLoader, CompilationCore, and filesystem/persistence.
- DynamicCompilationExecutor and DynamicBeingLoader both depend on SecurityScanner and CompilationCore.
- ToolManager depends on ITool implementations and ToolResult.

```mermaid
graph LR
ECT["ExecuteCodeTool"] --> DCE["DynamicCompilationExecutor"]
DCT["DynamicCompileTool"] --> DBL["DynamicBeingLoader"]
DCE --> CC["CompilationCore"]
DBL --> CC
DCE --> SS["SecurityScanner"]
DBL --> SS
DBL --> CE["CodeEncryption"]
TM["ToolManager"] --> IT["ITool"]
TM --> TR["ToolResult"]
```

**Diagram sources**
- [ExecuteCodeTool.cs:30-35](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L30-L35)
- [DynamicCompileTool.cs:22](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22)
- [DynamicCompilationExecutor.cs:59](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L59)
- [DynamicBeingLoader.cs:30](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30)
- [CompilationCore.cs:28](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L28)
- [SecurityScanner.cs:46](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L46)
- [CodeEncryption.cs:26](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L26)
- [ToolManager.cs:27](file://src/SiliconLife.Core/Tools/ToolManager.cs#L27)
- [ITool.cs:20](file://src/SiliconLife.Core/Tools/ITool.cs#L20)
- [ToolResult.cs:19](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19)

**Section sources**
- [ExecuteCodeTool.cs:30-35](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L30-L35)
- [DynamicCompileTool.cs:22](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L22)
- [DynamicCompilationExecutor.cs:59](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L59)
- [DynamicBeingLoader.cs:30](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L30)
- [CompilationCore.cs:28](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L28)
- [SecurityScanner.cs:46](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L46)
- [CodeEncryption.cs:26](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L26)
- [ToolManager.cs:27](file://src/SiliconLife.Core/Tools/ToolManager.cs#L27)
- [ITool.cs:20](file://src/SiliconLife.Core/Tools/ITool.cs#L20)
- [ToolResult.cs:19](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19)

## Performance Considerations
- Compilation overhead: Roslyn compilation occurs per script or per being update. Batch operations and caching compiled assemblies can reduce repeated work.
- Reference assemblies: CompilationCore preloads safe references; avoid adding unnecessary references to minimize compilation time.
- Encryption/decryption: AES-256-CBC is efficient; ensure salt and IV are handled once per save operation.
- Timeout enforcement: ExecuteCodeTool applies a timeout to prevent runaway executions; tune per use case.
- Memory emissions: In-memory assembly emission is fast but consumes memory; dispose results appropriately and avoid retaining references longer than needed.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Security scan failures:
  - Review violations reported by SecurityScanner and adjust code to avoid banned patterns.
  - Ensure only allowed assemblies are referenced; reference validation rejects unauthorized assemblies.
- Compilation errors:
  - Inspect CompilationResult errors from CompilationCore; fix syntax/type errors.
  - Verify the compiled assembly contains a suitable type (e.g., Execute method for ExecuteCodeTool).
- Runtime errors:
  - TargetInvocationException indicates exceptions inside the compiled Execute method; wrap code defensively and log inner exceptions.
- Persistence failures:
  - Save operations may fail due to security scan rejection or filesystem errors; check logs and retry.
- Activation failures:
  - Ensure the being is registered and ReplaceBeing succeeds; verify loaded type is valid.

**Section sources**
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [CompilationCore.cs:146-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L173)
- [ExecuteCodeTool.cs:193-200](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L193-L200)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)
- [DynamicBeingLoader.cs:186-225](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L186-L225)

## Conclusion
The development tools provide a secure, auditable pathway for silicon beings to modify and extend behavior at runtime. ExecuteCodeTool offers a controlled environment for curated administrators, while DynamicCompileTool enables per-being customization with strong safeguards: security scanning, reference validation, encrypted persistence, and explicit activation steps. The underlying CompilationCore and SecurityScanner ensure predictable, repeatable compilation and safety boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Security Boundaries and Sandboxing
- Static scanning: Detects dangerous constructs and patterns before compilation.
- Assembly whitelisting: Limits references to a predefined set of safe assemblies.
- Encrypted storage: Prevents tampering and unauthorized inspection of custom code.
- Access control: ExecuteCodeTool is restricted to Silicon Curators via attribute-based gating.

**Section sources**
- [SecurityScanner.cs:89-111](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L89-L111)
- [CodeEncryption.cs:49-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L49-L108)
- [SiliconManagerOnlyAttribute.cs:16-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L24)

### Behavior Modification Workflows
- Developer writes C# code locally.
- Use DynamicCompileTool action=compile to validate without saving.
- Use action=save to persist encrypted code.
- Use action=self_replace to compile, save, and immediately replace the being.
- Use action=activate to apply previously saved code.
- Use action=preview_saved to review current code.
- Use action=clear_saved to remove saved code.

**Section sources**
- [DynamicCompileTool.cs:66-266](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L66-L266)

### Code Injection Patterns and Safety
- ExecuteCodeTool wraps user code into a class with an Execute method; avoid relying on external state leakage.
- DynamicCompileTool compiles per-being code; ensure types inherit from expected base types and avoid reflection misuse.
- SecurityScanner bans direct IO, process invocation, reflection abuse, unsafe code, P/Invoke, environment exit, AppDomain, and Thread.Abort.

**Section sources**
- [ExecuteCodeTool.cs:203-218](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L203-L218)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)
- [SecurityScanner.cs:52-83](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L52-L83)

### Development Best Practices
- Keep code minimal and focused; leverage allowed assemblies and APIs.
- Use tools and executors instead of direct IO, networking, or process invocation.
- Validate code with action=compile before saving.
- Use preview to inspect saved code before activation.
- Apply timeouts for execution to prevent hangs.

**Section sources**
- [DynamicCompileTool.cs:87-110](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L87-L110)
- [ExecuteCodeTool.cs:97-123](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L97-L123)

### Debugging Techniques
- Inspect ToolManager logs for tool execution outcomes.
- Review CompilationResult errors and SecurityScanResult violations.
- Use preview to confirm decrypted code content.
- Monitor logs around encryption/decryption and filesystem operations.

**Section sources**
- [ToolManager.cs:170-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L170-L214)
- [CompilationCore.cs:146-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L146-L173)
- [DynamicBeingLoader.cs:354-380](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L354-L380)

### Performance Optimization
- Minimize compilation frequency; reuse validated results.
- Limit additional references to what is necessary.
- Tune ExecuteCodeTool timeout based on workload.
- Avoid heavy allocations inside compiled Execute methods.

**Section sources**
- [CompilationCore.cs:134-141](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L134-L141)
- [ExecuteCodeTool.cs:176-191](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L176-L191)

### Testing Strategies
- Unit test compilation paths with CompilationCore and DynamicCompilationExecutor.
- Validate SecurityScanner detection of banned patterns.
- End-to-end tests for DynamicCompileTool actions (compile, save, activate, preview, clear).
- Integration tests for encryption/decryption and filesystem persistence.

**Section sources**
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)
- [DynamicBeingLoader.cs:168-197](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L168-L197)

### Deployment Patterns
- Use action=compile for CI-like validation.
- Use action=save for staged rollout.
- Use action=activate for production promotion.
- Use action=clear_saved for rollback.

**Section sources**
- [DynamicCompileTool.cs:186-225](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L186-L225)
# Custom Tool Development

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [HotReloadTool.cs](file://src/SiliconLife.Common/Tools/HotReloadTool.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [security.md](file://docs/en/security.md)
- [tools-reference.md](file://docs/de-DE/tools-reference.md)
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
This document explains how to develop custom tools that extend the capabilities of silicon beings. It covers the ITool interface, ToolDefinition creation patterns, tool registration, parameter validation, error handling, async operation patterns, security and permissions, sandboxing, and practical tutorials for common tool types. It also includes testing strategies, debugging techniques, performance optimization, dynamic compilation, hot reloading, and lifecycle management.

## Project Structure
The tool system spans several projects:
- Core abstractions and runtime: SiliconLife.Core
- Common tools: SiliconLife.Common
- Documentation: docs/<lang>/...

Key areas:
- Tools: ITool, ToolDefinition, ToolManager, ToolResult, SiliconManagerOnlyAttribute
- Security: PermissionManager
- Executors: ExecutorBase (security boundary)
- Compilation: DynamicCompilationExecutor
- Examples: DynamicCompileTool, HotReloadTool

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolMgr["ToolManager.cs"]
ToolRes["ToolResult.cs"]
AttrMgrOnly["SiliconManagerOnlyAttribute.cs"]
PermMgr["PermissionManager.cs"]
ExecBase["ExecutorBase.cs"]
DynExec["DynamicCompilationExecutor.cs"]
end
subgraph "Common"
DynTool["DynamicCompileTool.cs"]
HotTool["HotReloadTool.cs"]
end
DocsSec["security.md"]
DocsTools["tools-reference.md"]
DynTool --> ITool
HotTool --> ITool
ToolMgr --> ITool
ToolMgr --> ToolDef
ToolMgr --> ToolRes
ToolMgr --> AttrMgrOnly
DynExec --> ITool
DynExec --> ToolRes
PermMgr --> ExecBase
DynTool --> PermMgr
HotTool --> PermMgr
DocsSec -. references .-> PermMgr
DocsTools -. tutorial .-> ITool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-155](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L155)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [security.md:1-48](file://docs/en/security.md#L1-L48)
- [tools-reference.md:719-767](file://docs/de-DE/tools-reference.md#L719-L767)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:24-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L115)
- [DynamicCompileTool.cs:20-85](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L85)
- [HotReloadTool.cs:30-121](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L121)
- [security.md:1-48](file://docs/en/security.md#L1-L48)

## Core Components
- ITool: Defines the contract for tools invoked by silicon beings. It exposes Name, Description, localized display name, parameter schema (JSON Schema), and Execute with caller identity and parameters.
- ToolDefinition: A serializable descriptor of a tool’s metadata and parameter schema for AI function calling.
- ToolManager: Discovers, registers, and executes tools. It supports reflection-based scanning, filtering by SiliconManagerOnly, parameter conversion, and memory logging of executions.
- ToolResult: Standardized result container with Success flag, Message, and optional Data payload.
- SiliconManagerOnlyAttribute: Marks tools restricted to the Silicon Curator.
- PermissionManager: Enforces permission checks with prioritized evaluation (frequency cache, callback, curator ask handler, global ACL).
- ExecutorBase: Provides a security boundary for I/O operations with per-executor threads, queues, timeouts, and synchronous execution with timeout.
- DynamicCompilationExecutor: Compiles C# code with security scanning and Roslyn, returning a CompilationResult with optional assembly and type.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:24-321](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L321)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)

## Architecture Overview
The tool invocation pipeline integrates AI function calling, tool discovery, parameter validation, execution, and security enforcement.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant T as "ITool"
participant PM as "PermissionManager"
participant EX as "ExecutorBase"
participant RES as "ToolResult"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "List<ToolDefinition>"
AI->>TM : "ExecuteTool(name, params)"
TM->>TM : "ConvertParameters()"
TM->>T : "Execute(callerId, params)"
T->>PM : "CheckPermission(...)"
PM-->>T : "Allowed/Denied/AskUser"
alt Allowed
T->>EX : "Initiate I/O via executor"
EX-->>T : "ExecutorResult"
T-->>TM : "RES"
TM->>TM : "Record to memory"
TM-->>AI : "RES"
else AskUser
T->>PM : "AskUser via ask handler"
PM-->>T : "Final decision"
T-->>TM : "RES"
TM-->>AI : "RES"
else Denied
T-->>TM : "RES(Failed)"
TM-->>AI : "RES"
end
```

**Diagram sources**
- [ToolManager.cs:226-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L282)
- [ITool.cs:45-51](file://src/SiliconLife.Core/Tools/ITool.cs#L45-L51)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

**Section sources**
- [security.md:1-48](file://docs/en/security.md#L1-L48)
- [ToolManager.cs:226-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L282)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

## Detailed Component Analysis

### ITool Interface and Implementation Requirements
- Identity and metadata: Name and Description are required. Provide localized display names via GetDisplayName(Language).
- Parameter schema: GetParameterSchema must return a JSON Schema object with top-level type "object". Use enums for constrained values and mark required fields.
- Execution: Execute receives callerId and a strongly-typed Dictionary<string, object>. Validate parameters early and return ToolResult.Successful or ToolResult.Failed.

Best practices:
- Validate presence and types of parameters before proceeding.
- Normalize parameter values (trim, parse numbers, handle nulls).
- Keep Execute deterministic and free of side effects beyond what the tool intends.
- Prefer small, focused tools with clear single responsibilities.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [tools-reference.md:719-767](file://docs/de-DE/tools-reference.md#L719-L767)

### ToolDefinition Creation Patterns
- Construct ToolDefinition with Name, Description, and Parameters (JSON Schema).
- Parameters should enumerate all supported keys, types, and constraints.
- Use ToolManager.GetToolDefinitions to expose definitions to AI.

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:226-236](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L236)

### Registration and Discovery
- ToolManager.RegisterTool adds a pre-instantiated tool.
- ToolManager.ScanAssembly scans an assembly for ITool implementations with filtering by SiliconManagerOnly.
- ToolManager.ScanAllPluginAssemblies discovers tools across loaded plugins.
- Tools are stored by Name and retrieved by ExecuteTool.

Lifecycle tips:
- Register tools at startup or in a dedicated initialization phase.
- Use attributes to gate access (SiliconManagerOnly) for privileged tools.
- Periodically rescan assemblies if hot-swapping is desired.

**Section sources**
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolManager.cs:162-220](file://src/SiliconLife.Core/Tools/ToolManager.cs#L162-L220)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)

### Parameter Validation and Error Handling
- ToolManager.ConvertParameters ensures JsonElement values are converted to native types.
- Tools should validate parameters and return ToolResult.Failed with clear messages.
- ToolManager logs failures and records execution results to memory for traceability.

Patterns:
- Early-exit validation: check required keys and types.
- Graceful degradation: provide defaults where safe.
- Centralized error wrapping: catch exceptions and map to ToolResult.Failed.

**Section sources**
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ToolManager.cs:262-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L262-L282)

### Async Operations and Executors
- Executors provide a security boundary for I/O. They run on dedicated threads, queue requests, and enforce timeouts.
- Use ExecutorBase.Execute with a timeout to avoid blocking the tool execution thread.
- For long-running tasks, enqueue requests and handle completion asynchronously.

```mermaid
flowchart TD
Start(["Tool Execute"]) --> Validate["Validate and normalize parameters"]
Validate --> NeedIO{"Requires I/O?"}
NeedIO --> |No| Compute["Compute result"]
NeedIO --> |Yes| Enqueue["Enqueue to Executor"]
Enqueue --> Wait["Wait with timeout"]
Wait --> Allowed{"Allowed?"}
Allowed --> |No| Fail["Return Failed result"]
Allowed --> |Yes| Run["ExecuteCore(request)"]
Run --> Done["Return ExecutorResult"]
Compute --> Done
Done --> Wrap["Wrap as ToolResult"]
Wrap --> End(["Return to ToolManager"])
```

**Diagram sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:109-110](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L109-L110)

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

### Security, Permissions, and Sandboxing
- All I/O must go through executors. PermissionManager evaluates permissions with a strict priority chain: frequency cache, callback, curator ask handler, global ACL.
- Permission types include NetworkAccess, CommandLine, FileAccess, Function, DataAccess.
- Tools can query PermissionManager for a being to decide whether to proceed or prompt the user.

```mermaid
flowchart TD
A["Tool requests resource"] --> B["Executor receives request"]
B --> C{"Curator?"}
C --> |Yes| D["Ask user via ask handler"]
C --> |No| E["Check Global ACL"]
D --> F["Cache user decision"]
E --> G{"Allowed?"}
G --> |Yes| H["Proceed with I/O"]
G --> |No| I["Deny and audit"]
F --> J{"Allowed?"}
J --> |Yes| H
J --> |No| I
H --> K["Return success"]
I --> K
```

**Diagram sources**
- [security.md:1-48](file://docs/en/security.md#L1-L48)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [security.md:1-48](file://docs/en/security.md#L1-L48)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Dynamic Compilation and Hot Reloading
- DynamicCompileTool supports compile, save, self_replace, activate, preview_saved, and clear_saved actions. It leverages DynamicCompilationExecutor for Roslyn-based compilation and CodeEncryption for secure persistence.
- HotReloadTool compiles the Fast project and triggers an external HotReload.exe to restart the system, enabling a form of self-development.

```mermaid
sequenceDiagram
participant Caller as "Silicon Being"
participant DC as "DynamicCompileTool"
participant DCE as "DynamicCompilationExecutor"
participant FS as "Storage"
participant SM as "SiliconBeingManager"
Caller->>DC : "action=save(code)"
DC->>DCE : "Compile(code)"
DCE-->>DC : "CompilationResult"
DC->>FS : "Encrypt and save code"
DC-->>Caller : "Success message"
Caller->>DC : "action=self_replace(code)"
DC->>DCE : "Compile(code)"
DCE-->>DC : "CompilationResult"
DC->>FS : "Save encrypted code"
DC->>SM : "ReplaceBeing(callerId, type)"
SM-->>DC : "Replaced"
DC-->>Caller : "Success"
```

**Diagram sources**
- [DynamicCompileTool.cs:112-206](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L112-L206)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)

**Section sources**
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [HotReloadTool.cs:30-155](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L155)

### Tool Lifecycle Management
- Discovery: Scan assemblies and plugins at startup.
- Registration: Register instances or rely on reflection scanning.
- Execution: ToolManager.ExecuteTool handles parameter conversion, execution, and memory logging.
- Removal: There is no explicit removal API; manage lifecycle externally (e.g., by not registering tools or by replacing managers).

**Section sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

## Dependency Analysis
```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolManager {
+int ToolCount
+void RegisterTool(tool)
+int ScanAssembly(assembly)
+int ScanAssemblyAll(assembly)
+ToolDefinition[] GetToolDefinitions()
+ToolResult ExecuteTool(name, parameters, being)
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data)
+Failed(message)
}
class SiliconManagerOnlyAttribute
class PermissionManager {
+bool CheckPermission(callerId, type, resource)
+PermissionResult EvaluatePermission(callerId, type, resource)
}
class ExecutorBase {
+ExecutorResult Execute(request, timeout)
+bool Enqueue(request)
+void Start()
+void Stop()
}
class DynamicCompilationExecutor {
+CompilationResult Compile~TBase~(sourceCode, typeNameHint)
+CompilationResult CompilePermissionCallback(sourceCode)
}
ITool <|.. DynamicCompileTool
ITool <|.. HotReloadTool
ToolManager --> ITool : "registers and executes"
ToolManager --> ToolDefinition : "creates"
ToolManager --> ToolResult : "returns"
ToolManager --> SiliconManagerOnlyAttribute : "filters"
DynamicCompileTool --> DynamicCompilationExecutor : "uses"
DynamicCompilationExecutor --> ToolResult : "produces"
PermissionManager --> ExecutorBase : "enforces"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:24-321](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L321)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-155](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L155)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

**Section sources**
- [ToolManager.cs:24-321](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L321)
- [DynamicCompileTool.cs:20-322](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L322)
- [HotReloadTool.cs:30-155](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L30-L155)
- [DynamicCompilationExecutor.cs:56-255](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L255)
- [PermissionManager.cs:27-236](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L236)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

## Performance Considerations
- Parameter conversion: ToolManager.ConvertParameters recursively converts JsonElement values; keep parameter trees shallow and avoid excessively large payloads.
- Executor timeouts: Use ExecutorBase.Execute with appropriate timeouts to prevent stalls.
- Memory logging: ToolManager records execution results to memory; monitor memory growth for tools that log frequently.
- Compilation overhead: DynamicCompilationExecutor performs security scanning and Roslyn compilation; cache results where feasible and avoid frequent recompilation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
- Tool not found: ToolManager logs warnings when a tool name is missing; verify registration and spelling.
- Execution failures: ToolManager wraps exceptions and logs errors; inspect ToolResult.Message and logs.
- Permission denied: PermissionManager audits decisions; check frequency cache, callback, and global ACL.
- Timeout in executors: Increase DefaultTimeout or optimize the operation; ensure proper queue capacity and worker thread health.
- Dynamic compilation errors: Review CompilationResult.Errors and SecurityScanResult.Violations.

**Section sources**
- [ToolManager.cs:255-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L255-L282)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [DynamicCompilationExecutor.cs:100-128](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L100-L128)

## Conclusion
Custom tools integrate tightly with the silicon being runtime through ITool, ToolManager, and security enforcement. By following the patterns outlined here—clear parameter schemas, robust validation, executor-backed I/O, and disciplined permission checks—you can build powerful, safe, and maintainable tools. Use the provided examples as templates and leverage dynamic compilation and hot reloading for advanced scenarios.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Step-by-Step Tutorial: Building a Network Tool
- Define ITool members: Name, Description, GetDisplayName, GetParameterSchema.
- Implement Execute: validate parameters, construct a request, and enqueue via a NetworkExecutor.
- Handle results: wrap ExecutorResult into ToolResult and return.
- Register: place the tool in the appropriate tools folder and ensure ToolManager scans it.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ToolManager.cs:58-65](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L65)

### Step-by-Step Tutorial: Integrating an External API
- Use a NetworkExecutor to send requests.
- Validate and sanitize inputs; enforce PermissionType.NetworkAccess.
- Parse responses safely and map to ToolResult.Successful or ToolResult.Failed.
- Log outcomes and errors for observability.

**Section sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

### Step-by-Step Tutorial: Handling Complex Workflows
- Break workflows into small tools with single responsibilities.
- Use ToolManager to orchestrate tool sequences.
- Persist intermediate state in memory or storage as needed.
- Apply timeouts and retries at the executor level.

**Section sources**
- [ToolManager.cs:226-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L226-L282)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

### Testing Strategies and Debugging Techniques
- Unit test ITool Execute with representative parameters and simulate PermissionManager decisions.
- Mock ExecutorBase to isolate I/O concerns.
- Use ToolManager’s parameter conversion tests to ensure JsonElement handling.
- Enable logging and inspect ToolManager memory logs for execution traces.

**Section sources**
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### Dynamic Compilation and Hot Reloading
- Use DynamicCompilationExecutor to compile C# code with security scanning.
- Save and load encrypted code via BeingCodeFileManager and CodeEncryption.
- Trigger HotReloadTool to rebuild and restart the system.

**Section sources**
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [DynamicCompileTool.cs:112-206](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L112-L206)
- [HotReloadTool.cs:123-155](file://src/SiliconLife.Common/Tools/HotReloadTool.cs#L123-L155)
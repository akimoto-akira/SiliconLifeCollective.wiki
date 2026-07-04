# Network and System Tools

<cite>
**Referenced Files in This Document**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [DynamicCompilationExecutor.cs](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs)
- [CompilationCore.cs](file://src/SiliconLife.Core/Compilation/CompilationCore.cs)
- [SecurityScanner.cs](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs)
- [DynamicBeingLoader.cs](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs)
- [CodeEncryption.cs](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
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
This document provides comprehensive documentation for three core tools that enable network operations and dynamic code execution:
- NetworkTool: Makes HTTP requests via a secure executor pipeline with permission checks and timeouts.
- ExecuteCodeTool: Compiles and executes C# scripts with static security scanning, reference allowlisting, and timeout enforcement. Restricted to the Silicon Curator (administrator).
- DynamicCompileTool: Provides runtime compilation, encryption, persistence, activation, and self-replacement workflows for silicon beings’ custom code.

The document covers request/response handling, parameter schemas, error handling strategies, security restrictions, sandboxing mechanisms, and best practices for safe network and code operations.

## Project Structure
The tools are implemented as part of a tool framework where each tool implements a common interface and returns standardized results. Executors provide secure boundaries for system resources like network access. The compilation subsystem uses Roslyn-based in-memory compilation with pre-compilation security scanning and assembly reference validation.

```mermaid
graph TB
subgraph "Tools"
NT["NetworkTool"]
EC["ExecuteCodeTool"]
DC["DynamicCompileTool"]
end
subgraph "Executors"
NE["NetworkExecutor"]
end
subgraph "Compilation"
DCE["DynamicCompilationExecutor"]
CC["CompilationCore"]
SS["SecurityScanner"]
DBL["DynamicBeingLoader"]
CE["CodeEncryption"]
end
subgraph "Framework"
IT["ITool"]
TR["ToolResult"]
ER["ExecutorResult"]
EQ["ExecutorRequest"]
PMT["PermissionType"]
SMA["SiliconManagerOnlyAttribute"]
end
NT --> NE
EC --> DCE
DC --> DBL
DCE --> CC
DCE --> SS
DBL --> CC
DBL --> CE
NT --> EQ
NE --> ER
EC --> TR
DC --> TR
NT --> IT
EC --> IT
DC --> IT
NE --> PMT
EC --> SMA
```

**Diagram sources**
- [NetworkTool.cs:26-75](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L75)
- [ExecuteCodeTool.cs:27-81](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L81)
- [DynamicCompileTool.cs:20-66](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L66)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

**Section sources**
- [NetworkTool.cs:26-75](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L75)
- [ExecuteCodeTool.cs:27-81](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L81)
- [DynamicCompileTool.cs:20-66](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L66)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)

## Core Components
- ITool: Defines the contract for all tools including name, description, display name localization, parameter schema, and execution.
- ToolResult: Standardized result wrapper for tool executions indicating success/failure and message/data.
- ExecutorRequest/ExecutorResult: Unified models for executor operations and outcomes.
- NetworkExecutor: Secure HTTP client with permission checks and timeouts.
- DynamicCompilationExecutor: Orchestrates security scanning, reference validation, and Roslyn compilation.
- CompilationCore: Low-level Roslyn compilation engine with controlled references.
- SecurityScanner: Static analysis for dangerous patterns and allowed assembly list validation.
- DynamicBeingLoader: Lifecycle management for being code and permission callbacks, including encryption and storage helpers.
- CodeEncryption: AES-256-CBC encryption with PBKDF2 key derivation tied to being GUIDs.
- SiliconManagerOnlyAttribute: Restricts certain tools to the main administrator.

Key responsibilities:
- NetworkTool validates inputs and delegates to NetworkExecutor; truncates large responses.
- ExecuteCodeTool wraps user code into a class, compiles with security scanning, instantiates, and executes with timeout.
- DynamicCompileTool supports compile/save/self_replace/activate/preview/clear actions, integrating encryption and being manager replacement.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

## Architecture Overview
The architecture separates concerns across tools, executors, and compilation infrastructure:
- Tools implement ITool and return ToolResult.
- Network operations go through NetworkExecutor which enforces permissions and timeouts.
- Code execution goes through DynamicCompilationExecutor which performs static security scanning and reference allowlisting before invoking CompilationCore.
- Being code lifecycle is managed by DynamicBeingLoader with encryption and storage integration.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant Tool as "NetworkTool"
participant ExecReq as "ExecutorRequest"
participant NetExec as "NetworkExecutor"
participant Perm as "PermissionManager"
participant Resp as "ExecutorResult"
Client->>Tool : Execute(url, method, body, headers)
Tool->>Tool : Validate URL scheme and parameters
Tool->>ExecReq : Create request with callerId, url, method, params
Tool->>NetExec : Execute(request)
NetExec->>Perm : CheckPermission(NetworkAccess, resourcePath)
Perm-->>NetExec : Allow/Deny
alt Allowed
NetExec->>NetExec : Build HttpRequestMessage, set headers/body
NetExec->>NetExec : SendAsync with timeout
NetExec-->>Resp : Successful or Failed result
else Denied
NetExec-->>Resp : Permission denied
end
NetExec-->>Tool : ExecutorResult
Tool-->>Client : ToolResult.Successful/Failure
```

**Diagram sources**
- [NetworkTool.cs:77-124](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L124)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)

## Detailed Component Analysis

### NetworkTool
Purpose:
- Accepts HTTP GET/POST requests with optional JSON body and headers.
- Validates URL scheme and constructs an ExecutorRequest.
- Delegates to NetworkExecutor and truncates long responses.

Parameter schema:
- type: object
- properties:
  - url: string (required)
  - method: string enum ["GET", "POST"], default "GET"
  - body: string (JSON payload for POST)
  - headers: object (key-value pairs)

Error handling:
- Missing or invalid URL returns failure.
- Non-http(s) schemes rejected.
- Network errors and timeouts propagated via ToolResult.Failed.

Security:
- URL scheme enforced.
- Permissions checked by NetworkExecutor using PermissionType.NetworkAccess.

Best practices:
- Always specify explicit methods and headers.
- Keep bodies small; rely on server-side pagination if needed.
- Use HTTPS endpoints.

```mermaid
flowchart TD
Start(["Execute"]) --> ValidateURL["Validate 'url' present and http(s)"]
ValidateURL --> |Invalid| FailURL["Return Failed: missing/invalid URL"]
ValidateURL --> ParseParams["Parse method/body/headers"]
ParseParams --> BuildReq["Create ExecutorRequest"]
BuildReq --> CallExec["Call NetworkExecutor.Execute"]
CallExec --> Success{"Success?"}
Success --> |Yes| Truncate["Truncate response > 5000 chars"]
Truncate --> ReturnOK["Return Successful(output)"]
Success --> |No| ReturnErr["Return Failed(error)"]
```

**Diagram sources**
- [NetworkTool.cs:77-124](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L124)

**Section sources**
- [NetworkTool.cs:26-75](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L75)
- [NetworkTool.cs:77-124](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L77-L124)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)

### ExecuteCodeTool
Purpose:
- Executes C# scripts with security scanning and compilation.
- Restricted to the Silicon Curator via attribute.
- Wraps user code into a class with an Execute method, compiles, instantiates, and runs with timeout.

Parameter schema:
- type: object
- properties:
  - action: string enum ["run_script"] (required)
  - code: string (required)
  - timeout: integer seconds (default 30)

Execution flow:
- Validates action and code.
- Wraps code into ScriptExecutor class.
- Compiles via DynamicCompilationExecutor (security scan + reference validation).
- Instantiates via CompilationCore.CreateInstance.
- Invokes Execute method under timeout.

Error handling:
- Compilation failures include security violations and compiler errors.
- Runtime exceptions wrapped into ToolResult.Failed.
- Timeout yields failure message.

Security:
- Static pattern scanning forbids dangerous APIs (IO, process, reflection abuse, P/Invoke, unsafe).
- Assembly reference allowlist enforced.
- Administrator-only access.

Best practices:
- Keep scripts minimal and stateless.
- Avoid heavy loops; use timeouts appropriately.
- Prefer deterministic outputs.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ExecuteCodeTool"
participant DCE as "DynamicCompilationExecutor"
participant CC as "CompilationCore"
participant SS as "SecurityScanner"
participant RT as "Runtime"
Caller->>Tool : Execute(action=run_script, code, timeout)
Tool->>Tool : WrapCodeInClass()
Tool->>DCE : Compile<object>(wrappedCode, "ScriptExecutor")
DCE->>SS : Scan(sourceCode)
SS-->>DCE : SecurityScanResult
DCE->>CC : Compile(...)
CC-->>DCE : CompilationResult
DCE-->>Tool : CompilationResult
Tool->>CC : CreateInstance(result)
CC-->>Tool : instance
Tool->>RT : Invoke instance.Execute() with timeout
RT-->>Tool : output or exception
Tool-->>Caller : ToolResult.Successful/Failure
```

**Diagram sources**
- [ExecuteCodeTool.cs:83-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L83-L203)
- [DynamicCompilationExecutor.cs:93-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L93-L173)
- [CompilationCore.cs:113-173](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L113-L173)
- [SecurityScanner.cs:118-147](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L118-L147)

**Section sources**
- [ExecuteCodeTool.cs:27-81](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L81)
- [ExecuteCodeTool.cs:83-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L83-L203)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

### DynamicCompileTool
Purpose:
- Provides actions for compiling, saving, replacing, activating, previewing, and clearing saved code for a silicon being.
- Integrates encryption, storage, and being manager replacement.

Actions:
- compile: Validate and compile without saving.
- save: Compile, encrypt, and persist code.
- self_replace: Compile, encrypt, persist, and replace current being instance.
- activate: Load encrypted code, decrypt, compile, and replace.
- preview_saved: Decrypt and show stored code (truncated).
- clear_saved: Delete stored code.

Parameter schema:
- type: object
- properties:
  - action: string enum ["compile", "save", "self_replace", "activate", "preview_saved", "clear_saved"] (required)
  - code: string (required for compile/save/self_replace)

Security and persistence:
- Encryption uses AES-256-CBC with PBKDF2 derived from being GUID.
- Storage writes encrypted blobs per being.
- Replacement uses being manager to swap implementation.

Error handling:
- Compilation failures report errors.
- Encryption/decryption/storage failures reported clearly.
- Activation requires registered being and available storage.

Best practices:
- Use compile first to validate changes.
- Save only after review.
- Use self_replace carefully; ensure rollback strategy.

```mermaid
flowchart TD
A["Action received"] --> B{"Action?"}
B --> |compile| C["CompileBeing(code) -> result"]
B --> |save| D["CompileBeing(code) -> Encrypt -> SaveCode(storage)"]
B --> |self_replace| E["CompileBeing(code) -> Encrypt -> SaveCode(storage) -> ReplaceBeing(callerId, type)"]
B --> |activate| F["LoadCode(storage) -> Decrypt -> CompileBeing -> ReplaceBeing"]
B --> |preview_saved| G["LoadCode(storage) -> Decrypt -> Truncate -> Output"]
B --> |clear_saved| H["DeleteCode(storage)"]
C --> R["ToolResult.Successful/Failure"]
D --> R
E --> R
F --> R
G --> R
H --> R
```

**Diagram sources**
- [DynamicCompileTool.cs:68-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L68-L321)
- [DynamicBeingLoader.cs:202-231](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L202-L231)
- [CodeEncryption.cs:70-108](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L70-L108)

**Section sources**
- [DynamicCompileTool.cs:20-66](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L66)
- [DynamicCompileTool.cs:68-321](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L68-L321)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)

## Dependency Analysis
High-level dependencies:
- Tools depend on ITool and ToolResult.
- NetworkTool depends on NetworkExecutor and ExecutorRequest/ExecutorResult.
- ExecuteCodeTool depends on DynamicCompilationExecutor and CompilationCore.
- DynamicCompileTool depends on DynamicBeingLoader and CodeEncryption.
- DynamicCompilationExecutor depends on SecurityScanner and CompilationCore.
- NetworkExecutor depends on PermissionType for permission checks.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class ToolResult {
+bool Success
+string Message
+object Data
}
class NetworkTool
class ExecuteCodeTool
class DynamicCompileTool
class NetworkExecutor
class DynamicCompilationExecutor
class CompilationCore
class SecurityScanner
class DynamicBeingLoader
class CodeEncryption
class ExecutorRequest
class ExecutorResult
class PermissionType
class SiliconManagerOnlyAttribute
NetworkTool ..|> ITool
ExecuteCodeTool ..|> ITool
DynamicCompileTool ..|> ITool
NetworkTool --> NetworkExecutor : "uses"
NetworkTool --> ExecutorRequest : "creates"
NetworkExecutor --> ExecutorResult : "returns"
ExecuteCodeTool --> DynamicCompilationExecutor : "compiles"
DynamicCompilationExecutor --> CompilationCore : "delegates"
DynamicCompilationExecutor --> SecurityScanner : "scans"
DynamicCompileTool --> DynamicBeingLoader : "manages"
DynamicBeingLoader --> CodeEncryption : "encrypts/decrypts"
NetworkExecutor --> PermissionType : "checks"
ExecuteCodeTool ..> SiliconManagerOnlyAttribute : "restricted"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [NetworkTool.cs:26-75](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L75)
- [ExecuteCodeTool.cs:27-81](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L81)
- [DynamicCompileTool.cs:20-66](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L66)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [NetworkTool.cs:26-75](file://src/SiliconLife.Common/Tools/NetworkTool.cs#L26-L75)
- [ExecuteCodeTool.cs:27-81](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L81)
- [DynamicCompileTool.cs:20-66](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L20-L66)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [DynamicCompilationExecutor.cs:56-173](file://src/SiliconLife.Core/Compilation/DynamicCompilationExecutor.cs#L56-L173)
- [CompilationCore.cs:25-197](file://src/SiliconLife.Core/Compilation/CompilationCore.cs#L25-L197)
- [SecurityScanner.cs:44-182](file://src/SiliconLife.Core/Compilation/SecurityScanner.cs#L44-L182)
- [DynamicBeingLoader.cs:24-429](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L24-L429)
- [CodeEncryption.cs:24-188](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L24-L188)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [PermissionType.cs:19-39](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L39)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

## Performance Considerations
- Network requests: Default timeout applies; avoid large payloads and excessive concurrent calls. Response truncation prevents oversized outputs.
- Code execution: Timeouts prevent runaway scripts; keep logic lightweight and avoid blocking operations.
- Compilation: In-memory compilation is efficient but can be CPU-intensive; reuse compiled types when possible and limit frequent recompilations.
- Encryption: PBKDF2 iterations add overhead; cache decrypted source only within safe scopes and minimize repeated decrypts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- NetworkTool fails with permission denied: Ensure the caller has NetworkAccess permission for the target URL path.
- NetworkTool fails with timeout: Increase timeout at executor level or optimize remote service latency.
- ExecuteCodeTool reports security violations: Remove banned patterns (direct IO, Process, reflection abuse, P/Invoke, unsafe).
- ExecuteCodeTool compilation errors: Fix syntax/type errors; ensure required references are allowed.
- DynamicCompileTool save/activate fails: Verify storage availability and correct being ID used for encryption/decryption.
- Self_replace not applied: Confirm being is registered and manager is available.

Operational tips:
- Use compile action first to validate changes before saving.
- Inspect truncated previews for large code blocks.
- Log detailed messages from ToolResult for diagnostics.

**Section sources**
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)
- [ExecuteCodeTool.cs:127-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L127-L203)
- [DynamicCompileTool.cs:114-208](file://src/SiliconLife.Common/Tools/DynamicCompileTool.cs#L114-L208)
- [DynamicBeingLoader.cs:103-157](file://src/SiliconLife.Core/Compilation/DynamicBeingLoader.cs#L103-L157)
- [CodeEncryption.cs:118-186](file://src/SiliconLife.Core/Compilation/CodeEncryption.cs#L118-L186)

## Conclusion
These tools provide secure, controlled capabilities for network access and dynamic code execution:
- NetworkTool centralizes HTTP operations with permission checks and timeouts.
- ExecuteCodeTool enforces strict security scanning and reference allowlisting while allowing administrators to run vetted scripts safely.
- DynamicCompileTool enables safe evolution of silicon beings through encrypted, persisted, and replaceable code with robust error handling.

Adhering to the provided best practices ensures reliability, security, and maintainability across network and code execution workflows.
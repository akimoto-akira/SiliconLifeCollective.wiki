# Tool Security & Validation

<cite>
**Referenced Files in This Document**
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [PermissionManager.cs](file://src/SiliconLife.Core/Security/PermissionManager.cs)
- [IPermissionAskHandler.cs](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs)
- [IPermissionCallback.cs](file://src/SiliconLife.Core/Security/IPermissionCallback.cs)
- [PermissionType.cs](file://src/SiliconLife.Core/Security/PermissionType.cs)
- [GlobalACL.cs](file://src/SiliconLife.Core/Security/GlobalACL.cs)
- [UserFrequencyCache.cs](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs)
- [DynamicCompileTool.cs](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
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
This document explains the tool security and validation mechanisms in the project. It covers:
- How tools check caller permissions and enforce access controls
- The SiliconManagerOnly attribute and curator-only tool restrictions
- Parameter validation patterns, input sanitization, and security best practices for tool development
- Common security vulnerabilities in tool execution, rate limiting considerations, and audit logging for tool usage
- Examples of secure tool implementation patterns and threat mitigation strategies

## Project Structure
The security model spans two primary areas:
- Tool-level access control and discovery via ToolManager and the SiliconManagerOnly attribute
- Runtime permission enforcement via PermissionManager, GlobalACL, and UserFrequencyCache

```mermaid
graph TB
subgraph "Core Tools"
IT["ITool"]
TM["ToolManager"]
SMA["SiliconManagerOnlyAttribute"]
TD["ToolDefinition"]
end
subgraph "Security"
PM["PermissionManager"]
GACL["GlobalACL"]
UFC["UserFrequencyCache"]
IPA["IPermissionAskHandler"]
IPC["IPermissionCallback"]
PT["PermissionType"]
end
subgraph "Default Tools"
PTOL["PermissionTool"]
EXE["ExecuteCodeTool"]
DCT["DynamicCompileTool"]
NET["NetworkTool"]
DISK["DiskTool"]
end
IT --> TM
SMA --> TM
TM --> TD
PTOL --> PM
EXE --> PM
DCT --> PM
NET --> PM
DISK --> PM
PM --> GACL
PM --> UFC
PM --> IPA
PM --> IPC
PM --> PT
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [PermissionTool.cs:24-457](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L457)
- [ExecuteCodeTool.cs:25-477](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L477)
- [DynamicCompileTool.cs:18-264](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L264)
- [NetworkTool.cs:24-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L139)
- [DiskTool.cs:23-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L518)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

## Core Components
- ToolManager: Discovers and registers tools, supports curator-only vs. regular tool visibility, and executes tools by name.
- SiliconManagerOnlyAttribute: Marker attribute restricting tools to the Silicon Curator (administrator).
- PermissionManager: Central permission decision engine with three-tier evaluation: frequency cache, domain callback, and fallback rules.
- GlobalACL: Shared, persisted prefix-matching ACL rules applied to non-curators.
- UserFrequencyCache: High-frequency memory-only cache for user-decided permission outcomes.
- IPermissionCallback and IPermissionAskHandler: Extension points for domain-specific rules and user prompts.
- Tool interfaces and definitions: ITool contract, ToolDefinition for AI exposure, and parameter JSON schemas.

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

## Architecture Overview
The runtime permission flow integrates tool execution with the permission system. Tools declare capabilities via JSON schemas and attributes. Execution proceeds through ToolManager, which delegates to individual tool implementations. Tools that require elevated access are restricted to curators via the SiliconManagerOnly attribute. PermissionManager evaluates access using a prioritized chain and records audit logs.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TM as "ToolManager"
participant Tool as "ITool"
participant PM as "PermissionManager"
participant GACL as "GlobalACL"
participant UFC as "UserFrequencyCache"
Caller->>TM : "ExecuteTool(name, callerId, params)"
TM->>TM : "Lookup tool by name"
TM->>Tool : "Execute(callerId, params)"
Tool->>PM : "CheckPermission(callerId, type, resource)"
PM->>UFC : "Query(type, resource)"
alt "Cache hit"
UFC-->>PM : "Allowed/Denied"
else "Cache miss"
PM->>PM : "Evaluate callback (if present)"
alt "Callback says AskUser"
PM->>GACL : "Query(type, resource) (non-curator)"
alt "Non-curator"
GACL-->>PM : "Allowed/Denied"
else "Curator"
PM->>PM : "Prompt user (AskUser)"
end
else "Callback Allowed/Denied"
PM-->>Tool : "Allowed/Denied"
end
end
PM-->>Tool : "Allowed/Denied"
Tool-->>TM : "ToolResult"
TM-->>Caller : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

## Detailed Component Analysis

### SiliconManagerOnly Attribute and Curator-Only Tools
- Purpose: Restrict tools to the Silicon Curator (main administrator). Tools with this attribute are excluded from regular being scans and only visible to curators.
- Enforcement: ToolManager’s scanning logic filters types by the presence of the attribute depending on the manager mode (curator-only vs. regular).

```mermaid
classDiagram
class SiliconManagerOnlyAttribute {
<<attribute>>
}
class ToolManager {
-bool _curatorOnly
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
}
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
ToolManager --> ITool : "discovers/filter"
ITool ..> SiliconManagerOnlyAttribute : "optional attribute"
```

**Diagram sources**
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

**Section sources**
- [SiliconManagerOnlyAttribute.cs:16-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L16-L23)
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)

### Permission System Integration
- PermissionManager evaluates permissions using a three-tier chain:
  1) UserFrequencyCache: fast, memory-only cache for frequent decisions
  2) IPermissionCallback: domain-specific rules (e.g., network/file/command policies)
  3) Fallback: Curator asks user via IPermissionAskHandler; non-curator queries GlobalACL; default deny if no rule
- Audit logging is performed centrally via ServiceLocator’s AuditLogger.

```mermaid
flowchart TD
Start(["CheckPermission(callerId, type, resource)"]) --> FC["Query UserFrequencyCache"]
FC --> Hit{"Cache hit?"}
Hit --> |Yes| AllowDeny["Return Allowed/Denied"]
Hit --> |No| CB["Evaluate IPermissionCallback"]
CB --> Ask{"AskUser?"}
Ask --> |No| AllowDeny
Ask --> |Yes| Curator{"Is Curator?"}
Curator --> |Yes| AskUser["Ask user via IPermissionAskHandler"]
AskUser --> Record["Record decision in cache (opt-in)"]
Record --> AllowDeny
Curator --> |No| GACL["Query GlobalACL"]
GACL --> Found{"Rule found?"}
Found --> |Yes| AllowDeny
Found --> |No| Deny["Default deny"]
```

**Diagram sources**
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:97-113](file://src/SiliconLife.Core/Security/GlobalACL.cs#L97-L113)
- [UserFrequencyCache.cs:124-142](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L124-L142)

**Section sources**
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)

### Parameter Validation Patterns and Input Sanitization
- JSON Schema-driven parameter definitions: Tools declare parameter schemas via ITool.GetParameterSchema(), enabling structured validation and AI exposure.
- Explicit parameter checks: Tools validate required parameters and normalize values (e.g., lowercasing action strings).
- Input normalization and truncation: Tools sanitize outputs (e.g., truncating long network responses) to prevent excessive logging and UI bloat.
- Example patterns:
  - Required field checks and typed parsing (e.g., action enums)
  - URL scheme validation for network requests
  - Safe file operations with explicit path handling and bounded reads

```mermaid
flowchart TD
PStart(["Tool Execute(parameters)"]) --> CheckReq["Check required parameters"]
CheckReq --> ValidReq{"All required present?"}
ValidReq --> |No| Fail["Return ToolResult.Failed"]
ValidReq --> |Yes| Normalize["Normalize inputs (trim/lowercase)"]
Normalize --> Validate["Validate constraints (enums, formats)"]
Validate --> Valid{"Valid?"}
Valid --> |No| Fail
Valid --> |Yes| Process["Process action"]
Process --> Trunc["Truncate outputs if needed"]
Trunc --> Done(["Return ToolResult"])
```

**Diagram sources**
- [ITool.cs:40-52](file://src/SiliconLife.Core/Tools/ITool.cs#L40-L52)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [DiskTool.cs:114-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L327)

### Secure Tool Implementation Patterns
- Curator-only tools: Mark with SiliconManagerOnly and restrict via ToolManager scanning modes.
- Permission-aware actions: For tools performing privileged operations (e.g., dynamic compilation, code execution), integrate PermissionManager checks for relevant PermissionType categories.
- Controlled I/O: Use executors (NetworkExecutor, DiskExecutor) to centralize and constrain operations.
- Defensive output handling: Truncate long outputs and avoid echoing raw exceptions to callers.
- Example tools:
  - ExecuteCodeTool: Curator-only code execution with timeouts and interpreter availability checks.
  - DynamicCompileTool: Compile and save code with encryption and preview safeguards.
  - NetworkTool and DiskTool: Parameterized actions with strict validations and safe truncation.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Tool as "ExecuteCodeTool"
participant PM as "PermissionManager"
participant Proc as "Process (interpreter)"
Caller->>Tool : "Execute(action=run_script, language, code)"
Tool->>PM : "CheckPermission(callerId, CommandLine/NetworkAccess, resource)"
PM-->>Tool : "Allowed/Denied"
alt "Allowed"
Tool->>Proc : "Start interpreter with timeout"
Proc-->>Tool : "Output/Error, ExitCode"
Tool-->>Caller : "Truncated result"
else "Denied"
Tool-->>Caller : "Failed (access denied)"
end
```

**Diagram sources**
- [ExecuteCodeTool.cs:91-154](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L91-L154)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)

**Section sources**
- [ExecuteCodeTool.cs:25-477](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L477)
- [DynamicCompileTool.cs:18-264](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L264)
- [NetworkTool.cs:24-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L139)
- [DiskTool.cs:23-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L518)

### Audit Logging for Tool Usage
- PermissionManager performs centralized audit logging via ServiceLocator’s AuditLogger. Logs include callerId, permission type, resource, result, and reason for the decision.
- Tools should complement with ToolResult messages that include reasons for failures, aiding operators in diagnosing permission denials.

**Section sources**
- [PermissionManager.cs:184-188](file://src/SiliconLife.Core/Security/PermissionManager.cs#L184-L188)
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)

## Dependency Analysis
- ToolManager depends on ITool implementations and the SiliconManagerOnly attribute to control visibility.
- PermissionManager depends on GlobalACL, UserFrequencyCache, IPermissionCallback, and IPermissionAskHandler.
- Tools depend on executors (NetworkExecutor, DiskExecutor) and PermissionManager for privileged actions.
- Default tools demonstrate secure patterns: ExecuteCodeTool and DynamicCompileTool integrate permission checks and safe defaults; NetworkTool and DiskTool enforce parameter validation and output truncation.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
IT --> SMA["SiliconManagerOnlyAttribute"]
TM --> TD["ToolDefinition"]
PM["PermissionManager"] --> GACL["GlobalACL"]
PM --> UFC["UserFrequencyCache"]
PM --> IPA["IPermissionAskHandler"]
PM --> IPC["IPermissionCallback"]
PM --> PT["PermissionType"]
EXE["ExecuteCodeTool"] --> PM
DCT["DynamicCompileTool"] --> PM
NET["NetworkTool"] --> PM
DISK["DiskTool"] --> PM
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)
- [GlobalACL.cs:56-201](file://src/SiliconLife.Core/Security/GlobalACL.cs#L56-L201)
- [UserFrequencyCache.cs:58-195](file://src/SiliconLife.Core/Security/UserFrequencyCache.cs#L58-L195)
- [IPermissionAskHandler.cs:20-32](file://src/SiliconLife.Core/Security/IPermissionAskHandler.cs#L20-L32)
- [IPermissionCallback.cs:21-34](file://src/SiliconLife.Core/Security/IPermissionCallback.cs#L21-L34)
- [PermissionType.cs:19-35](file://src/SiliconLife.Core/Security/PermissionType.cs#L19-L35)
- [ExecuteCodeTool.cs:25-477](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L25-L477)
- [DynamicCompileTool.cs:18-264](file://src/SiliconLife.Default/Tools/DynamicCompileTool.cs#L18-L264)
- [NetworkTool.cs:24-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L139)
- [DiskTool.cs:23-518](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L518)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [PermissionManager.cs:27-189](file://src/SiliconLife.Core/Security/PermissionManager.cs#L27-L189)

## Performance Considerations
- Frequency cache reduces repeated user prompts and callback evaluations for frequent resources.
- Truncation of long outputs prevents memory pressure and excessive logging.
- Controlled timeouts for external processes mitigate resource exhaustion.
- Reflection-based scanning is efficient but should be limited to curated assemblies.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and mitigations:
- Tool not found: Verify tool registration and scanning mode. Curator-only tools are hidden from regular being scans.
- Permission denied: Check GlobalACL rules and UserFrequencyCache entries. Review PermissionManager decision logs.
- Excessive output: Truncate long responses in tools; adjust truncation thresholds as needed.
- Unsafe operations: Prefer executors (NetworkExecutor, DiskExecutor) and avoid direct OS calls outside of controlled contexts.

**Section sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [PermissionManager.cs:127-178](file://src/SiliconLife.Core/Security/PermissionManager.cs#L127-L178)
- [NetworkTool.cs:110-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L110-L120)
- [DiskTool.cs:315-327](file://src/SiliconLife.Default/Tools/DiskTool.cs#L315-L327)

## Conclusion
The project’s tool security model combines attribute-based access control, a robust permission evaluation chain, and executor-based constrained operations. By adopting the patterns demonstrated in default tools—strict parameter validation, output truncation, and permission-aware actions—you can build secure, auditable tools that integrate seamlessly with the broader permission framework.
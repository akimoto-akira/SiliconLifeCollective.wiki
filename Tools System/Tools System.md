# Tools System

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs)
- [HelpTool.cs](file://src/SiliconLife.Default/Tools/HelpTool.cs)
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
This document explains the tools system that enables silicon beings and administrators to extend capabilities through modular, secure tools. It covers the tool abstraction layer, tool management architecture, call processing, parameter validation, and result handling. It also documents built-in tools (system, disk, network, AI code execution, help, and others), permission gating, and integration patterns. Guidance is included for building new tools, invoking them safely, and troubleshooting common issues.

## Project Structure
The tools system spans two primary areas:
- Core abstractions and management in SiliconLife.Core/Tools
- Executable infrastructure in SiliconLife.Core/Executors
- Built-in tools in SiliconLife.Default/Tools

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool.cs"]
ToolManager["ToolManager.cs"]
ToolDefinition["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
ToolResult["ToolResult.cs"]
ManagerOnly["SiliconManagerOnlyAttribute.cs"]
end
subgraph "Executors"
ExecBase["ExecutorBase.cs"]
ExecReq["ExecutorRequest.cs"]
ExecRes["ExecutorResult.cs"]
Cmd["CommandLineExecutor.cs"]
Disk["DiskExecutor.cs"]
Net["NetworkExecutor.cs"]
end
subgraph "Built-in Tools"
Sys["SystemTool.cs"]
Dsk["DiskTool.cs"]
Ntw["NetworkTool.cs"]
ExecCode["ExecuteCodeTool.cs"]
HelpT["HelpTool.cs"]
end
ToolManager --> ITool
ToolManager --> ToolDefinition
ToolManager --> ToolResult
ToolManager --> ManagerOnly
ITool --> ExecBase
Sys --> Cmd
Dsk --> Disk
Ntw --> Net
ExecCode --> ExecBase
HelpT --> ExecBase
```

**Diagram sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolCall.cs:1-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L1-L36)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [CommandLineExecutor.cs:1-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L1-L162)
- [DiskExecutor.cs:1-412](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L1-L412)
- [NetworkExecutor.cs:1-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L1-L144)
- [SystemTool.cs:1-401](file://src/SiliconLife.Default/Tools/SystemTool.cs#L1-L401)
- [DiskTool.cs:1-593](file://src/SiliconLife.Default/Tools/DiskTool.cs#L1-L593)
- [NetworkTool.cs:1-142](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L1-L142)
- [ExecuteCodeTool.cs:1-220](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L1-L220)
- [HelpTool.cs:1-195](file://src/SiliconLife.Default/Tools/HelpTool.cs#L1-L195)

**Section sources**
- [ToolManager.cs:1-362](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L362)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ExecutorBase.cs:1-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L1-L166)

## Core Components
- Tool abstraction: ITool defines the contract for tools, including name, description, localized display name, JSON Schema parameter specification, and execution entry point.
- Tool manager: ToolManager registers tools, scans assemblies for implementations, exposes tool definitions for AI, validates and converts parameters, executes tools, records execution in memory, and handles failures.
- Tool call/result: ToolCall represents an AI-requested tool call; ToolResult encapsulates success/failure, messages, and optional structured data.
- Tool definition: ToolDefinition carries tool metadata and parameter schema for AI consumption.
- Manager-only attribute: SiliconManagerOnlyAttribute marks tools restricted to curators/administrators.

Key responsibilities:
- Parameter conversion: ToolManager converts System.Text.Json’s JsonElement values to native .NET types for tool execution.
- Execution logging and memory recording: ToolManager logs successes/failures and writes summaries to the silicon being’s memory.
- Permission gating: Executors enforce permissions via PermissionManager resolved through ServiceLocator.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

## Architecture Overview
The tools system is layered:
- Tool layer: ITool implementations define capabilities and parameters.
- Management layer: ToolManager orchestrates discovery, validation, execution, and memory recording.
- Execution layer: Executors (DiskExecutor, NetworkExecutor, CommandLineExecutor) provide secure, permission-gated, and timeout-controlled operations.
- AI integration: ToolManager produces ToolDefinition lists for AI; ToolCall carries AI-selected tool invocations.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "ExecutorBase"
participant PM as "PermissionManager"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "List<ToolDefinition>"
AI->>TM : "ExecuteTool(name, args, being)"
TM->>TM : "ConvertParameters(args)"
TM->>Tool : "Execute(callerId, convertedArgs)"
Tool->>Exec : "Execute(ExecutorRequest)"
Exec->>PM : "CheckPermission(...)"
PM-->>Exec : "Allowed?"
Exec-->>Tool : "ExecutorResult"
Tool-->>TM : "ToolResult"
TM->>TM : "RecordToolExecutionToMemory(being, result)"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ITool.cs:48-51](file://src/SiliconLife.Core/Tools/ITool.cs#L48-L51)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Detailed Component Analysis

### Tool Abstraction Layer
- ITool: Declares Name, Description, GetDisplayName(Language), GetParameterSchema(), and Execute(callerId, parameters).
- ToolDefinition: Immutable DTO for AI with Name, Description, Parameters (JSON Schema).
- ToolCall: AI-provided call with Id, Name, Arguments.
- ToolResult: Encapsulates Success, Message, Data; factory methods Successful/Failed.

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
class ToolCall {
+string Id
+string Name
+Dictionary~string,object~ Arguments
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data)
+Failed(message)
}
ITool <|.. SystemTool
ITool <|.. DiskTool
ITool <|.. NetworkTool
ITool <|.. ExecuteCodeTool
ITool <|.. HelpTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [SystemTool.cs:25-97](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L97)
- [DiskTool.cs:25-145](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L145)
- [NetworkTool.cs:26-122](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L26-L122)
- [ExecuteCodeTool.cs:28-95](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L95)
- [HelpTool.cs:16-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L16-L90)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

### Tool Management Architecture
- Registration and discovery: ToolManager.RegisterTool and ScanAssembly/ScanAssemblyAll discover ITool implementations, respecting SiliconManagerOnly filtering.
- Tool definitions: GetToolDefinitions builds ToolDefinition entries from registered tools.
- Execution: ExecuteTool resolves tool, converts parameters, executes, records memory, and returns ToolResult.
- Parameter conversion: Converts JsonElement values to native types, arrays/dictionaries recursively, and numbers to int/long/double as appropriate.
- Memory recording: On success/failure, summary is added to the silicon being’s memory.

```mermaid
flowchart TD
Start(["ExecuteTool(name, args, being)"]) --> Resolve["Resolve tool by name"]
Resolve --> Found{"Tool found?"}
Found --> |No| FailNotFound["Return Failed result"]
Found --> |Yes| Convert["ConvertParameters(args)"]
Convert --> CallTool["tool.Execute(callerId, convertedArgs)"]
CallTool --> Exec["ExecutorResult via Disk/Network/Command"]
Exec --> Result{"Success?"}
Result --> |Yes| RecordOK["RecordToolExecutionToMemory(being, name, result)"]
Result --> |No| RecordErr["RecordToolExecutionErrorToMemory(being, name, ex.Message)"]
RecordOK --> Return["Return ToolResult"]
RecordErr --> Return
```

**Diagram sources**
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ToolManager.cs:260-307](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L307)
- [ToolManager.cs:312-360](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L360)

**Section sources**
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ToolManager.cs:260-307](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L307)
- [ToolManager.cs:312-360](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L360)

### Call Processing Mechanisms
- AI-to-tool: AI sends ToolCall with Name and Arguments. ToolManager.ExecuteTool converts Arguments to native types and invokes ITool.Execute.
- Tool-to-executor: Tools that perform disk/network/command operations create ExecutorRequest and call corresponding static Executor methods.
- Permission enforcement: Executors check permissions via PermissionManager resolved from ServiceLocator before executing.
- Timeout control: Executors enforce timeouts; ToolManager logs and returns failures on timeouts or exceptions.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "DiskExecutor/NetworkExecutor/CommandLineExecutor"
participant PM as "PermissionManager"
AI->>TM : "ToolCall{Name, Arguments}"
TM->>TM : "ConvertParameters(arguments)"
TM->>Tool : "Execute(callerId, convertedArgs)"
Tool->>Exec : "Execute(ExecutorRequest)"
Exec->>PM : "CheckPermission(callerId, resource)"
PM-->>Exec : "true/false"
alt Allowed
Exec-->>Tool : "ExecutorResult"
else Denied
Exec-->>Tool : "ExecutorResult.Failed(permission denied)"
end
Tool-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

**Section sources**
- [ToolCall.cs:19-36](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L36)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

### Parameter Validation and Schema
- Tools declare JSON Schema via GetParameterSchema; ToolManager requires top-level type object and enforces required fields.
- ToolManager.ConvertParameters ensures values are native types, arrays/lists, and dictionaries; numbers are normalized to int/long/double.
- Built-in tools validate presence of required parameters (e.g., action, path, url) and apply domain-specific checks (e.g., URL scheme, wildcard patterns).

```mermaid
flowchart TD
A["GetParameterSchema()"] --> B["Top-level type=object"]
B --> C["Define properties and required[]"]
C --> D["ToolManager.ConvertParameters(args)"]
D --> E{"Native types ok?"}
E --> |No| F["Normalize JsonElement -> string/int/bool/etc."]
E --> |Yes| G["Proceed to tool.Execute(...)"]
```

**Diagram sources**
- [ITool.cs:42-43](file://src/SiliconLife.Core/Tools/ITool.cs#L42-L43)
- [ToolManager.cs:260-294](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L294)
- [SystemTool.cs:45-76](file://src/SiliconLife.Default/Tools/SystemTool.cs#L45-L76)
- [DiskTool.cs:43-119](file://src/SiliconLife.Default/Tools/DiskTool.cs#L43-L119)
- [NetworkTool.cs:42-73](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L42-L73)

**Section sources**
- [ITool.cs:42-43](file://src/SiliconLife.Core/Tools/ITool.cs#L42-L43)
- [ToolManager.cs:260-294](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L294)
- [SystemTool.cs:45-76](file://src/SiliconLife.Default/Tools/SystemTool.cs#L45-L76)
- [DiskTool.cs:43-119](file://src/SiliconLife.Default/Tools/DiskTool.cs#L43-L119)
- [NetworkTool.cs:42-73](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L42-L73)

### Result Handling
- ToolResult.Success indicates success; Message is user-visible; Data is optional structured payload.
- ToolManager records execution outcomes to silicon being’s memory for auditability.
- Executors return ExecutorResult with Success/Error/Output/StatusCode; ToolManager translates to ToolResult.

**Section sources**
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolManager.cs:312-360](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L360)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

### Built-in Tools Catalog

#### System Tools
- Purpose: Host OS/system queries, environment variables, process listing/searching, resource usage.
- Key features: Cross-platform commands, wildcard process matching, resource sampling, safe parameter validation.
- Example actions: list_processes, find_process, get_env, get_env_all, system_info, resource_usage.

**Section sources**
- [SystemTool.cs:25-97](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L97)
- [SystemTool.cs:99-200](file://src/SiliconLife.Default/Tools/SystemTool.cs#L99-L200)
- [SystemTool.cs:238-345](file://src/SiliconLife.Default/Tools/SystemTool.cs#L238-L345)

#### Disk Tools
- Purpose: File and directory operations, encoding-aware reads, line-based edits, search by name/content, drive enumeration.
- Key features: Permission gating, encoding detection heuristics, recursive search with access control, truncation for large outputs.

**Section sources**
- [DiskTool.cs:25-145](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L145)
- [DiskTool.cs:161-345](file://src/SiliconLife.Default/Tools/DiskTool.cs#L161-L345)
- [DiskTool.cs:347-592](file://src/SiliconLife.Default/Tools/DiskTool.cs#L347-L592)

#### Network Tools
- Purpose: HTTP GET/POST requests with optional body and headers.
- Key features: URL scheme validation, JSON body handling, header flattening, response truncation.

**Section sources**
- [NetworkTool.cs:26-122](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L26-L122)
- [NetworkTool.cs:124-141](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L124-L141)

#### AI Code Execution Tool
- Purpose: Compile and execute C# code scripts with security scanning and timeout.
- Access: Restricted to Silicon Curator via SiliconManagerOnly attribute.
- Safety: Wrapped in a class with an Execute method; compiled and executed with cancellation support.

**Section sources**
- [ExecuteCodeTool.cs:28-95](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L28-L95)
- [ExecuteCodeTool.cs:97-201](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L97-L201)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

#### Help Tool
- Purpose: Retrieve help documentation by listing topics, searching by keywords, or fetching a specific document.
- Integration: Uses localization and help topic registry.

**Section sources**
- [HelpTool.cs:16-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L16-L90)
- [HelpTool.cs:95-174](file://src/SiliconLife.Default/Tools/HelpTool.cs#L95-L174)

### Relationship Between Tools and Silicon Beings
- Each silicon being maintains its own ToolManager instance and memory.
- ToolManager.ExecuteTool optionally records execution outcomes to the being’s memory for later recall.
- Permission gating ensures tools operate within the being’s granted privileges.

**Section sources**
- [ToolManager.cs:312-360](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L360)

### Permission Requirements for Tool Execution
- Disk operations: PermissionType.FileAccess checked against the requested path.
- Network operations: PermissionType.NetworkAccess checked against the requested URL.
- Command-line operations: PermissionType.CommandLine checked against the command string.
- Code execution: SiliconManagerOnly restricts access to curators/administrators.

**Section sources**
- [DiskExecutor.cs:405-410](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L405-L410)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)
- [ExecuteCodeTool.cs:27-28](file://src/SiliconLife.Default/Tools/ExecuteCodeTool.cs#L27-L28)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)

### Tool Result Processing
- Tools return ToolResult.Successful or ToolResult.Failed with a message; optional Data payload.
- ToolManager translates exceptions into ToolResult.Failed and records errors to memory.
- Executors return ExecutorResult; ToolManager maps to ToolResult.

**Section sources**
- [ToolResult.cs:46-57](file://src/SiliconLife.Core/Tools/ToolResult.cs#L46-L57)
- [ToolManager.cs:205-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L205-L213)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)

## Dependency Analysis
- ToolManager depends on ITool implementations, ToolDefinition, ToolResult, and memory storage.
- Tools depend on Executors for disk/network/command operations.
- Executors depend on PermissionManager via ServiceLocator and enforce timeouts.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
IT --> EX["Executors"]
EX --> PM["PermissionManager"]
TM --> TD["ToolDefinition"]
TM --> TR["ToolResult"]
IT --> TD
IT --> TR
```

**Diagram sources**
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ITool.cs:48-51](file://src/SiliconLife.Core/Tools/ITool.cs#L48-L51)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

**Section sources**
- [ToolManager.cs:158-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L158-L214)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Performance Considerations
- Parameter conversion overhead: ToolManager.ConvertParameters traverses nested structures; keep schemas minimal and avoid excessively large argument trees.
- Executor timeouts: Defaults are applied; long-running operations should be designed with appropriate timeouts.
- Output truncation: Tools truncate large outputs to prevent memory pressure (e.g., DiskTool, NetworkTool).
- Memory recording: Recording to silicon being’s memory is lightweight but avoid excessive frequent writes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: ToolManager returns a failed result and logs a warning; verify tool name and registration.
- Parameter conversion errors: Ensure arguments conform to declared JSON Schema; ToolManager converts JsonElement values to native types.
- Permission denied: Executors return failed results; confirm the silicon being has appropriate permissions for the requested resource.
- Timeouts: Executors and ToolManager return failed results; reduce operation scope or increase timeouts cautiously.
- Large outputs: Some tools truncate output; adjust tool parameters or fetch smaller chunks.

**Section sources**
- [ToolManager.cs:187-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L187-L213)
- [ToolManager.cs:260-307](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L307)
- [DiskExecutor.cs:34-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L34-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Conclusion
The tools system provides a secure, extensible framework for silicon beings and administrators to augment capabilities. Through ITool abstractions, ToolManager orchestration, and permission-enforced executors, it balances flexibility with safety. Built-in tools demonstrate practical patterns for system, disk, network, code execution, and help retrieval. Following the best practices and troubleshooting guidance herein will help you build robust tools and integrate them effectively.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Examples

- Creating a new tool
  - Implement ITool with Name, Description, GetDisplayName, GetParameterSchema, and Execute.
  - Use ToolManager.RegisterTool or assembly scanning to register.
  - For privileged operations, mark with SiliconManagerOnly.

- Invoking a tool
  - Obtain ToolManager from the silicon being.
  - Call ExecuteTool with tool name, arguments, and the being instance.
  - Inspect ToolResult.Success and ToolResult.Message/Data.

- Integrating with executors
  - For disk/network/command operations, construct ExecutorRequest and call the appropriate static Executor method.
  - Respect permissions and timeouts enforced by executors.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:58-65](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L65)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [SiliconManagerOnlyAttribute.cs:20-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L24)
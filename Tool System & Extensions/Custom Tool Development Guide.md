# Custom Tool Development Guide

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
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
This guide explains how to build custom tools for the Silicon Life platform. Tools are the bridge between AI requests and system capabilities, enabling silicon beings to perform operations such as file manipulation, network requests, and system queries. The guide covers:
- Implementing the ITool interface
- Defining tool parameters using JSON Schema
- Writing execution logic with safety and validation
- Registering tools via ToolManager and assembly scanning
- Following best practices for security, performance, and maintainability
- Using executor pipelines for disk, network, and command-line operations

## Project Structure
The tooling framework is organized around a core interface and supporting infrastructure:
- Tools define capability contracts and parameter schemas
- ToolManager discovers and manages tools
- Executors provide secure, permission-checked execution for disk, network, and command-line operations
- Example tools demonstrate patterns for file operations, network requests, system queries, and calendar conversions

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool<br/>Interface"]
ToolManager["ToolManager<br/>Registration & Execution"]
ToolDefinition["ToolDefinition<br/>Schema Packaging"]
ToolResult["ToolResult<br/>Success/Failure"]
ToolCall["ToolCall<br/>AI Call Model"]
ManagerOnly["SiliconManagerOnlyAttribute<br/>Access Control"]
end
subgraph "Executors"
ExecBase["ExecutorBase<br/>Async Queue & Timeout"]
DiskExec["DiskExecutor<br/>File Ops"]
NetExec["NetworkExecutor<br/>HTTP"]
CmdExec["CommandLineExecutor<br/>CLI"]
end
subgraph "Example Tools"
DiskTool["DiskTool<br/>File Ops"]
NetTool["NetworkTool<br/>HTTP Requests"]
SysTool["SystemTool<br/>OS Info"]
CalTool["CalendarTool<br/>Multi-calendar"]
end
ITool --> ToolManager
ToolManager --> ToolDefinition
ToolManager --> ToolResult
ToolManager --> ManagerOnly
DiskTool --> DiskExec
NetTool --> NetExec
SysTool --> CmdExec
ExecBase --> DiskExec
ExecBase --> NetExec
ExecBase --> CmdExec
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [NetworkExecutor.cs:24-143](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L143)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)
- [DiskTool.cs:23-517](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L517)
- [NetworkTool.cs:24-139](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L139)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [CalendarTool.cs:23-367](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L367)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)

## Core Components
- ITool: Defines the contract for tools, including name, description, localized display name, parameter schema, and execution method.
- ToolManager: Discovers tools via reflection, registers them, exposes definitions for AI, and executes tools safely with logging and error handling.
- ToolDefinition: Encapsulates tool metadata and parameter schema for AI consumption.
- ToolResult: Standardized result type for tool outcomes, including success flag, message, and optional structured data.
- ToolCall: Represents an AI-specified tool call with id, name, and arguments.
- SiliconManagerOnlyAttribute: Restricts tool visibility to Silicon Curator roles.

Key responsibilities:
- Parameter validation and schema enforcement
- Secure execution via executors
- Access control and permission checks
- Logging and error reporting
- Thread-safe tool registry

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

## Architecture Overview
The tool system integrates AI requests with system operations through a strict pipeline:
- AI sends a ToolCall with arguments
- ToolManager resolves the tool and validates parameters against ToolDefinition
- Tool.Execute invokes the executor pipeline for the operation
- Executors enforce timeouts, permissions, and safety checks
- Results are returned as ToolResult

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant T as "ITool"
participant EX as "Executor Pipeline"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "ToolDefinition[]"
AI->>TM : "ExecuteTool(name, callerId, args)"
TM->>T : "Resolve tool by name"
T->>EX : "Execute(request)"
EX-->>T : "ExecutorResult"
T-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ITool.cs:51](file://src/SiliconLife.Core/Tools/ITool.cs#L51)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)

## Detailed Component Analysis

### Implementing ITool
Steps to implement a custom tool:
1. Define Name and Description
2. Implement GetDisplayName for localization
3. Build a JSON Schema in GetParameterSchema describing parameters
4. Implement Execute to validate inputs, call executors, and return ToolResult

Best practices:
- Keep Name unique and stable
- Use enums for constrained parameters
- Validate required parameters early
- Return ToolResult.Failed for invalid inputs
- Use executors for any external operations

Reference implementations:
- [DiskTool.cs:25-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L25-L326)
- [NetworkTool.cs:26-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L26-L120)
- [SystemTool.cs:25-95](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L95)
- [CalendarTool.cs:25-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L25-L130)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [DiskTool.cs:41-112](file://src/SiliconLife.Default/Tools/DiskTool.cs#L41-L112)
- [NetworkTool.cs:40-71](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L40-L71)
- [SystemTool.cs:43-74](file://src/SiliconLife.Default/Tools/SystemTool.cs#L43-L74)
- [CalendarTool.cs:44-89](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L44-L89)

### Tool Registration and Assembly Scanning
ToolManager supports:
- Manual registration via RegisterTool
- Reflection-based discovery via ScanAssembly and ScanAssemblyAll
- Access control filtering via SiliconManagerOnlyAttribute

Patterns:
- Use [SiliconManagerOnly] to restrict tools to curators
- Use ScanAssemblyAll for curator access to all tools
- Use ScanAssembly with curatorOnly to filter restricted tools

```mermaid
flowchart TD
Start(["ScanAssembly(assembly)"]) --> Types["Iterate types"]
Types --> Filter{"Implements ITool<br/>and is concrete?"}
Filter --> |No| NextType["Next type"]
Filter --> |Yes| AttrCheck{"Has SiliconManagerOnly?"}
AttrCheck --> |Yes & curatorOnly=false| NextType
AttrCheck --> |No & curatorOnly=true| NextType
AttrCheck --> |Passes| Instantiate["Activator.CreateInstance"]
Instantiate --> Register["RegisterTool(tool)"]
Register --> Count["count++"]
NextType --> Types
Count --> Done(["Return count"])
```

**Diagram sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)
- [ToolManager.cs:123-150](file://src/SiliconLife.Core/Tools/ToolManager.cs#L123-L150)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

**Section sources**
- [ToolManager.cs:74-150](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L150)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

### Executor Pipelines
Executors encapsulate external operations with:
- Timeout enforcement
- Permission checks
- Cross-platform compatibility
- Structured results

```mermaid
classDiagram
class ExecutorBase {
+TimeSpan DefaultTimeout
+bool IsRunning
+int QueueCount
+Execute(request, timeout) ExecutorResult
+Enqueue(request) bool
+Start() void
+Stop() void
+Dispose() void
-ExecuteCore(request) ExecutorResult
}
class DiskExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-CheckPermission(request) bool
}
class NetworkExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-CheckPermission(request) bool
}
class CommandLineExecutor {
+Execute(request, timeout) ExecutorResult
-ExecuteCore(request) ExecutorResult
-DetectDangerousSeparator(command) string?
-CheckPermission(request) bool
}
ExecutorBase <|-- DiskExecutor
ExecutorBase <|-- NetworkExecutor
ExecutorBase <|-- CommandLineExecutor
```

**Diagram sources**
- [ExecutorBase.cs:24-165](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L165)
- [DiskExecutor.cs:21-287](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L21-L287)
- [NetworkExecutor.cs:24-143](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L143)
- [CommandLineExecutor.cs:22-161](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L161)

#### Disk Operations (File System)
- Supported actions: read_file, write_file, append_file, delete_file, list_directory, create_directory, exists, get_file_info
- Permission enforced via PermissionManager
- Safe path normalization and directory creation on demand

```mermaid
flowchart TD
DStart(["DiskExecutor.Execute"]) --> Perm["CheckPermission(caller, FileAccess, path)"]
Perm --> |Denied| DFail["Return Failed"]
Perm --> |Allowed| Core["ExecuteCore(request)"]
Core --> Op{"Type switch"}
Op --> |read_file| Read["File.ReadAllText(path)"]
Op --> |write_file| Write["File.WriteAllText(path, content)"]
Op --> |append_file| Append["File.AppendAllText(path, content)"]
Op --> |delete_file| Delete["File.Delete or Directory.Delete(recursive)"]
Op --> |list_directory| List["Directory.GetDirectories/Files"]
Op --> |create_directory| Mkdir["Directory.CreateDirectory"]
Op --> |exists| Exists["File/Dir Exists"]
Op --> |get_file_info| Info["FileInfo/DirectoryInfo"]
Read --> DDone(["Return Successful/Failed"])
Write --> DDone
Append --> DDone
Delete --> DDone
List --> DDone
Mkdir --> DDone
Exists --> DDone
Info --> DDone
```

**Diagram sources**
- [DiskExecutor.cs:30-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L79)
- [DiskExecutor.cs:81-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L276)

**Section sources**
- [DiskExecutor.cs:30-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L79)
- [DiskExecutor.cs:81-276](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L81-L276)

#### Network Requests (HTTP)
- Methods: GET, POST (with JSON body)
- Optional headers support
- Timeout via HttpClient
- Permission enforced via PermissionManager

```mermaid
sequenceDiagram
participant Tool as "NetworkTool"
participant Exec as "NetworkExecutor"
participant Net as "HttpClient"
Tool->>Exec : "Execute(request, timeout)"
Exec->>Exec : "CheckPermission(caller, NetworkAccess, url)"
Exec->>Net : "Send(HttpRequestMessage)"
Net-->>Exec : "HttpResponseMessage"
Exec-->>Tool : "ExecutorResult"
```

**Diagram sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)

**Section sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)
- [NetworkExecutor.cs:34-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L118)

#### System Commands (CLI)
- Cross-platform command execution
- Safety: detects dangerous separators to prevent injection
- Captures stdout/stderr and exit codes
- Timeout enforced

```mermaid
flowchart TD
CStart(["CommandLineExecutor.Execute"]) --> Check["DetectDangerousSeparator(command)"]
Check --> |Found| CFail["Return Failed"]
Check --> |None| Spawn["Start Process (cmd/bash)"]
Spawn --> Run["WaitForExit(timeout)"]
Run --> |Timeout| Kill["Kill process"] --> CFail
Run --> |Exit| Out["Read stdout/stderr"]
Out --> Exit{"ExitCode == 0?"}
Exit --> |Yes| CSucc["Return Successful"]
Exit --> |No| CFail2["Return Failed with exit code"]
```

**Diagram sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)

**Section sources**
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)

### Tool Examples and Patterns

#### File Operations Tool (DiskTool)
Highlights:
- Centralized parameter validation and action routing
- Uses DiskExecutor for all disk operations
- Implements specialized actions (e.g., replace_text, replace_lines, search_files/content)
- Truncates long outputs for safety

```mermaid
flowchart TD
DS(["DiskTool.Execute"]) --> Action{"action?"}
Action --> |list_drives| Drives["List drives"]
Action --> |search_files| SF["Search files by keyword"]
Action --> |search_content| SC["Search content by keyword"]
Action --> |count_lines| CL["Read + Split + Length"]
Action --> |read_lines| RL["Read + Slice Lines"]
Action --> |replace_text| RT["Read -> Replace -> Write"]
Action --> |replace_lines| RLines["Read -> Overlay Lines -> Write"]
Action --> |clear_file| Clear["Write empty content"]
Action --> |other| Req["Build ExecutorRequest"] --> Exec["DiskExecutor.Execute"] --> Ret["Truncate if needed"]
```

**Diagram sources**
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)
- [DiskExecutor.cs:30-79](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L30-L79)

**Section sources**
- [DiskTool.cs:114-326](file://src/SiliconLife.Default/Tools/DiskTool.cs#L114-L326)

#### Network Request Tool (NetworkTool)
Highlights:
- Validates URL scheme (http/https)
- Supports GET/POST with JSON body
- Flattens headers dictionary to string values
- Truncates long responses

**Section sources**
- [NetworkTool.cs:73-120](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L73-L120)

#### System Information Tool (SystemTool)
Highlights:
- Cross-platform process listing and pattern matching
- Environment variable retrieval
- System info and resource usage (CPU/memory)
- Wildcard matching for process names

**Section sources**
- [SystemTool.cs:76-95](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L95)

#### Calendar Tool (CalendarTool)
Highlights:
- Registry of calendar systems
- Actions: now, format, add_days, diff, list_calendars, get_components, get_now_components, convert
- Localized calendar names and component definitions

**Section sources**
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)

## Dependency Analysis
- ToolManager depends on ITool implementations and uses reflection to discover and instantiate tools
- Tools depend on executors for external operations
- Executors depend on PermissionManager (via ServiceLocator) for access control
- ToolResult and ToolDefinition standardize communication between components

```mermaid
graph LR
ITool --> ToolManager
ToolManager --> ToolDefinition
ToolManager --> ToolResult
DiskTool --> DiskExecutor
NetworkTool --> NetworkExecutor
SystemTool --> CommandLineExecutor
DiskExecutor --> PermissionManager
NetworkExecutor --> PermissionManager
CommandLineExecutor --> PermissionManager
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [CommandLineExecutor.cs:155-160](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L155-L160)

## Performance Considerations
- Use timeouts consistently across executors to avoid hanging operations
- Avoid returning excessively large outputs; truncate or summarize where appropriate
- Prefer streaming or chunked reads for large files or network responses
- Minimize synchronous waits; leverage async patterns where possible
- Cache frequently accessed metadata (e.g., calendar registries) when safe
- Limit enumeration sizes (e.g., max results for searches)

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool name and registration via ToolManager.HasTool and ToolManager.GetToolNames
- Permission denied: Confirm caller’s PermissionManager allows the requested operation (FileAccess, NetworkAccess, CommandLine)
- Timeout failures: Increase timeout or optimize the underlying operation; check executor logs
- Invalid parameters: Ensure parameters conform to the tool’s JSON Schema; validate required fields early
- Dangerous command separators: CommandLineExecutor blocks multi-command sequences; sanitize inputs

Debugging tips:
- Enable logging for ToolManager and executors to trace execution paths
- Inspect ToolResult messages for actionable error details
- Use ToolManager.GetToolDefinitions to verify schema exposure to AI

**Section sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [DiskExecutor.cs:32-35](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L35)
- [NetworkExecutor.cs:36-39](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L36-L39)
- [CommandLineExecutor.cs:65-71](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L65-L71)

## Conclusion
By adhering to the ITool contract, leveraging executors for safe operations, and following the registration patterns outlined here, you can build robust, secure, and maintainable tools. Use the provided examples as templates, enforce parameter validation rigorously, and apply the best practices for performance, security, and debugging.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Step-by-Step: Creating a New Tool
1. Create a class implementing ITool
2. Define Name, Description, and GetDisplayName
3. Implement GetParameterSchema using JSON Schema
4. Implement Execute with:
   - Early validation of required parameters
   - Optional permission checks
   - Executor invocation for external operations
   - Proper ToolResult construction
5. Register the tool:
   - Manually: ToolManager.RegisterTool
   - Automatically: ToolManager.ScanAssembly(assembly) with [SiliconManagerOnly] if needed
6. Test:
   - Verify ToolManager.GetToolDefinitions
   - Execute via ToolManager.ExecuteTool
   - Inspect ToolResult and logs

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:57-64](file://src/SiliconLife.Core/Tools/ToolManager.cs#L57-L64)
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)

### Templates and Boilerplate Patterns
- Parameter validation and early returns
  - [DiskTool.cs:116-137](file://src/SiliconLife.Default/Tools/DiskTool.cs#L116-L137)
  - [NetworkTool.cs:75-87](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L75-L87)
- JSON Schema construction
  - [DiskTool.cs:41-112](file://src/SiliconLife.Default/Tools/DiskTool.cs#L41-L112)
  - [NetworkTool.cs:40-71](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L40-L71)
  - [SystemTool.cs:43-74](file://src/SiliconLife.Default/Tools/SystemTool.cs#L43-L74)
  - [CalendarTool.cs:44-89](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L44-L89)
- Executor invocation
  - [DiskTool.cs:311-313](file://src/SiliconLife.Default/Tools/DiskTool.cs#L311-L313)
  - [NetworkTool.cs:105-106](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L106)
  - [SystemTool.cs:111-112](file://src/SiliconLife.Default/Tools/SystemTool.cs#L111-L112)

### Security Checklist
- Validate and sanitize all inputs
- Enforce permissions via PermissionManager
- Use executors for all external operations
- Avoid command injection (CommandLineExecutor already detects separators)
- Limit output sizes to prevent log flooding
- Use timeouts to avoid hangs

**Section sources**
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)
- [DiskExecutor.cs:281-286](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L281-L286)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
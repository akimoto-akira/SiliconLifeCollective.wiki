# Tool Execution Patterns

<cite>
**Referenced Files in This Document**
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ExecutorBase.cs](file://src/SiliconLife.Core/Executors/ExecutorBase.cs)
- [ExecutorRequest.cs](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs)
- [ExecutorResult.cs](file://src/SiliconLife.Core/Executors/ExecutorResult.cs)
- [CommandLineExecutor.cs](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs)
- [DiskExecutor.cs](file://src/SiliconLife.Core/Executors/DiskExecutor.cs)
- [NetworkExecutor.cs](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs)
- [PermissionedStreamFactory.cs](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs)
- [ExecutorController.cs](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs)
- [MainLoop.cs](file://src/SiliconLife.Core/Runtime/MainLoop.cs)
- [CoreHost.cs](file://src/SiliconLife.Core/Runtime/CoreHost.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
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
This document explains the tool execution lifecycle and workflows in the system. It covers how AI-generated ToolCall requests are transformed into ToolResult outcomes, how executors integrate with the permission and security model, and how synchronous and asynchronous execution strategies are implemented. It also documents error handling, timeouts, resource cleanup, batching, tool chaining, conditional execution, performance monitoring, and security sandboxing.

## Project Structure
The tool execution pipeline spans three layers:
- Tool layer: ToolCall and ToolResult define the AI-to-tool contract; ITool and ToolManager orchestrate tool discovery, permission filtering, and invocation.
- Executor layer: ExecutorBase and specialized executors (Disk, Network, Command Line) encapsulate IO and external operations behind a unified request/result model with timeouts and permissions.
- Runtime and Web layer: MainLoop and CoreHost manage lifecycle and scheduling; ExecutorController exposes status.

```mermaid
graph TB
subgraph "Tool Layer"
TC["ToolCall"]
TR["ToolResult"]
IT["ITool"]
TM["ToolManager"]
end
subgraph "Executor Layer"
EB["ExecutorBase"]
ER["ExecutorRequest"]
ERes["ExecutorResult"]
DX["DiskExecutor"]
NX["NetworkExecutor"]
CX["CommandLineExecutor"]
PSF["PermissionedStreamFactory"]
end
subgraph "Runtime/Web Layer"
ML["MainLoop"]
CH["CoreHost"]
EC["ExecutorController"]
end
TC --> TM
IT --> TM
TM --> TR
TM --> ER
ER --> EB
EB --> DX
EB --> NX
EB --> CX
PSF --> DX
ML --> CH
EC --> ML
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [PermissionedStreamFactory.cs:23-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L779)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [ExecutorController.cs:18-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L18-L63)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [PermissionedStreamFactory.cs:23-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L779)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [ExecutorController.cs:18-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L18-L63)

## Core Components
- ToolCall: AI’s request to invoke a tool, carrying a unique id, tool name, and arguments.
- ToolResult: Tool execution outcome with success flag, message, and optional structured data.
- ITool: Contract for tool implementations, including name, description, localization, JSON schema, and Execute method.
- ToolManager: Discovers and registers tools, filters by scenarios and permissions, validates actions, and records execution history.
- ExecutorBase: Abstract base for executors with queueing, timeouts, and background processing.
- ExecutorRequest/ExecutorResult: Unified request/result model for executors.
- DiskExecutor/NetworkExecutor/CommandLineExecutor: Specialized executors enforcing permissions and timeouts.
- PermissionedStreamFactory: Secure file stream creation with permission checks.
- MainLoop/CoreHost: Runtime lifecycle and scheduling.
- ExecutorController: Web endpoint for executor status.

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)
- [DiskExecutor.cs:23-707](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L23-L707)
- [NetworkExecutor.cs:24-144](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L24-L144)
- [CommandLineExecutor.cs:22-162](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L22-L162)
- [PermissionedStreamFactory.cs:23-779](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L779)
- [MainLoop.cs:18-399](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L18-L399)
- [CoreHost.cs:22-192](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L22-L192)
- [ExecutorController.cs:18-63](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L18-L63)

## Architecture Overview
The tool execution lifecycle integrates AI-driven ToolCall with ToolManager and specialized executors. Executions are permission-gated and timeout-controlled, with optional asynchronous queuing.

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "ExecutorBase"
participant DX as "DiskExecutor"
participant NX as "NetworkExecutor"
participant CX as "CommandLineExecutor"
AI->>TM : "ToolCall(id, name, args)"
TM->>TM : "Validate permissions/scenarios"
TM->>Tool : "Execute(callerId, params)"
Tool->>Exec : "Create ExecutorRequest(...)"
Exec->>DX : "Execute(request) [optional]"
Exec->>NX : "Execute(request) [optional]"
Exec->>CX : "Execute(request) [optional]"
DX-->>Exec : "ExecutorResult"
NX-->>Exec : "ExecutorResult"
CX-->>Exec : "ExecutorResult"
Exec-->>Tool : "ExecutorResult"
Tool-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ITool.cs:50-51](file://src/SiliconLife.Core/Tools/ITool.cs#L50-L51)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)

## Detailed Component Analysis

### Tool Call and Result Model
- ToolCall carries id, tool name, and arguments. It is produced by AI and consumed by ToolManager.
- ToolResult encapsulates success, message, and optional structured data. Tools return ToolResult; ToolManager records execution to memory.

```mermaid
classDiagram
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
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
ToolCall --> ToolManager : "consumed by"
ITool --> ToolManager : "registered by"
ToolManager --> ToolResult : "produces"
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### ToolManager Orchestration
- Discovers tools via reflection and plugin assemblies, registering instances and metadata.
- Filters tool definitions by scenario flags and per-being action permissions.
- Validates action permissions at runtime and records execution outcomes to memory.

```mermaid
flowchart TD
Start(["ToolManager.ExecuteTool"]) --> Lookup["Lookup tool by name"]
Lookup --> Found{"Tool found?"}
Found --> |No| FailNotFound["Return ToolResult.Failed('not found')"]
Found --> |Yes| Convert["Convert parameters to native types"]
Convert --> CheckAction["Check action permissions (merged global+project)"]
CheckAction --> Allowed{"Action allowed?"}
Allowed --> |No| FailDenied["Return ToolResult.Failed('denied')"]
Allowed --> |Yes| Invoke["tool.Execute(callerId, params)"]
Invoke --> Record["Record to memory (success/failure)"]
Record --> Done(["Return ToolResult"])
FailNotFound --> Done
FailDenied --> Done
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

**Section sources**
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:466-478](file://src/SiliconLife.Core/Tools/ToolManager.cs#L466-L478)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### ExecutorBase and Request/Result Model
- ExecutorBase provides a unified Execute method with timeout and a background queue for asynchronous processing.
- ExecutorRequest models the operation with caller identity, resource path, type, and parameters.
- ExecutorResult captures success, output/error, and exit code.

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
#ExecuteCore(request) ExecutorResult
}
class ExecutorRequest {
+Guid CallerId
+string ResourcePath
+string Type
+Dictionary~string,object~ Parameters
}
class ExecutorResult {
+bool Success
+string Output
+string Error
+int ExitCode
+Successful(output, exitCode)
+Failed(error, exitCode)
}
ExecutorBase --> ExecutorRequest : "consumes"
ExecutorBase --> ExecutorResult : "produces"
```

**Diagram sources**
- [ExecutorBase.cs:24-166](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L24-L166)
- [ExecutorRequest.cs:20-50](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L20-L50)
- [ExecutorResult.cs:19-65](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L19-L65)

**Section sources**
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:93-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L103)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)
- [ExecutorRequest.cs:42-48](file://src/SiliconLife.Core/Executors/ExecutorRequest.cs#L42-L48)
- [ExecutorResult.cs:52-63](file://src/SiliconLife.Core/Executors/ExecutorResult.cs#L52-L63)

### DiskExecutor
- Enforces file access permissions via PermissionManager.
- Supports read, write, append, delete, list, create, existence, file info, and search operations.
- Implements timeout control and encoding detection for reads.

```mermaid
flowchart TD
DStart(["DiskExecutor.Execute"]) --> Perm["CheckPermission(callerId, path)"]
Perm --> PermOK{"Allowed?"}
PermOK --> |No| DFail["Return ExecutorResult.Failed('denied')"]
PermOK --> |Yes| Type["Switch on request.Type"]
Type --> Read["read_file"]
Type --> Write["write_file"]
Type --> Append["append_file"]
Type --> Delete["delete_file"]
Type --> List["list_directory"]
Type --> Create["create_directory"]
Type --> Exists["exists"]
Type --> Info["get_file_info"]
Type --> SearchC["search_content"]
Type --> SearchF["search_files"]
Read --> Encode["DetectEncoding(path, params)"]
Encode --> DDone(["Return ExecutorResult.Successful(...)"])
Write --> DDone
Append --> DDone
Delete --> DDone
List --> DDone
Create --> DDone
Exists --> DDone
Info --> DDone
SearchC --> DDone
SearchF --> DDone
DFail --> DEnd(["Exit"])
DDone --> DEnd
```

**Diagram sources**
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [DiskExecutor.cs:57-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L57-L83)
- [DiskExecutor.cs:85-104](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L85-L104)
- [DiskExecutor.cs:110-192](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L110-L192)

**Section sources**
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [DiskExecutor.cs:57-83](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L57-L83)
- [DiskExecutor.cs:106-192](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L106-L192)
- [DiskExecutor.cs:404-515](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L404-L515)
- [DiskExecutor.cs:517-605](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L517-L605)
- [DiskExecutor.cs:607-695](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L607-L695)

### NetworkExecutor
- Enforces network access permissions via PermissionManager.
- Sends HTTP requests with method, body, and headers; handles timeouts and error mapping.

```mermaid
sequenceDiagram
participant TM as "ToolManager"
participant NX as "NetworkExecutor"
participant PM as "PermissionManager"
participant HTTP as "HttpClient"
TM->>NX : "Execute(request, timeout)"
NX->>PM : "CheckPermission(callerId, url)"
PM-->>NX : "Allowed?"
alt Denied
NX-->>TM : "ExecutorResult.Failed('denied')"
else Allowed
NX->>HTTP : "SendAsync(HttpRequestMessage)"
HTTP-->>NX : "HttpResponseMessage"
NX-->>TM : "ExecutorResult.Successful(...) or Failed(...)"
end
```

**Diagram sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)

**Section sources**
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [NetworkExecutor.cs:59-118](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L59-L118)

### CommandLineExecutor
- Enforces command safety by detecting dangerous separators and denies multi-command execution.
- Executes commands with platform-specific shells and captures output/error with timeout.

```mermaid
flowchart TD
CStart(["CommandLineExecutor.Execute"]) --> CheckSep["DetectDangerousSeparator(command)"]
CheckSep --> SepFound{"Separator found?"}
SepFound --> |Yes| CFail["Return ExecutorResult.Failed('contains dangerous separator')"]
SepFound --> |No| Platform{"OS is Windows?"}
Platform --> |Yes| Cmd["cmd.exe /c ..."]
Platform --> |No| Bash["/bin/bash -c \"...\""]
Cmd --> Run["Process.Start() + WaitForExit()"]
Bash --> Run
Run --> Exit{"ExitCode == 0?"}
Exit --> |Yes| CSuccess["Return ExecutorResult.Successful(output)"]
Exit --> |No| CErr["Return ExecutorResult.Failed(error)"]
CFail --> CEnd(["Exit"])
CSuccess --> CEnd
CErr --> CEnd
```

**Diagram sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

**Section sources**
- [CommandLineExecutor.cs:36-54](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L36-L54)
- [CommandLineExecutor.cs:56-133](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L56-L133)
- [CommandLineExecutor.cs:138-150](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L138-L150)

### PermissionedStreamFactory and Security Sandboxing
- PermissionedStream wraps underlying streams and adds endian-aware read/write helpers and string/varint helpers.
- PermissionedStreamFactory enforces file access permissions for read/write/read-write streams and ensures paths are resolved safely.

```mermaid
classDiagram
class PermissionedStream {
+ReadBigEndianInt16() short
+ReadBigEndianInt32() int
+ReadLittleEndianInt32() int
+WriteBigEndian(...)
+WriteLittleEndian(...)
+ReadString(length) string
+WriteString(value, fixedLength)
+ReadVarInt() ulong
+WriteVarInt(value)
}
class PermissionedStreamFactory {
+CreateReadStream(callerId, path) PermissionedStream?
+CreateWriteStream(callerId, path, append) PermissionedStream?
+CreateReadWriteStream(callerId, path) PermissionedStream?
}
PermissionedStreamFactory --> PermissionedStream : "creates with permission checks"
```

**Diagram sources**
- [PermissionedStreamFactory.cs:23-332](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L332)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

**Section sources**
- [PermissionedStreamFactory.cs:23-332](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L23-L332)
- [PermissionedStreamFactory.cs:341-487](file://src/SiliconLife.Core/Executors/PermissionedStreamFactory.cs#L341-L487)

### Runtime Lifecycle and Status Exposure
- CoreHost registers services and starts MainLoop, managing graceful startup/shutdown.
- MainLoop runs periodic ticks with watchdog and circuit-breaker protections.
- ExecutorController exposes a simple status endpoint for executors.

```mermaid
sequenceDiagram
participant CH as "CoreHost"
participant SL as "ServiceLocator"
participant ML as "MainLoop"
participant EC as "ExecutorController"
CH->>SL : "Register services"
CH->>ML : "Start()"
EC->>EC : "GET /api/executors/status"
EC-->>EC : "Return status array"
```

**Diagram sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [ExecutorController.cs:51-61](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L51-L61)

**Section sources**
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [ExecutorController.cs:51-61](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L51-L61)

### Example Tools: ExecuteCodeTool and DatabaseTool
- ExecuteCodeTool: Curator-only tool that compiles and executes C# code with security scanning and timeout control.
- DatabaseTool: Curator-only tool with schema-driven actions (query/manage/list_connections) and safety checks against destructive SQL.

```mermaid
classDiagram
class ExecuteCodeTool {
+Name
+Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
class DatabaseTool {
+Name
+Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary
+Execute(callerId, parameters) ToolResult
}
```

**Diagram sources**
- [ExecuteCodeTool.cs:30-222](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L30-L222)
- [DatabaseTool.cs:30-387](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L30-L387)

**Section sources**
- [ExecuteCodeTool.cs:83-125](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L83-L125)
- [ExecuteCodeTool.cs:127-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L127-L203)
- [DatabaseTool.cs:111-127](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L111-L127)
- [DatabaseTool.cs:129-172](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L129-L172)
- [DatabaseTool.cs:174-211](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L174-L211)
- [DatabaseTool.cs:313-349](file://src/SiliconLife.Common/Tools/DatabaseTool.cs#L313-L349)

## Dependency Analysis
- ToolManager depends on ITool implementations and permission configuration to filter actions and scenarios.
- Executors depend on PermissionManager via ServiceLocator for access control.
- MainLoop coordinates runtime stability and schedules periodic work.
- ExecutorController provides a lightweight web interface for executor status.

```mermaid
graph TB
TM["ToolManager"] --> IT["ITool implementations"]
TM --> PM["PermissionManager (via ServiceLocator)"]
IT --> Exec["Executors (Disk/Network/Command)"]
Exec --> PM
ML["MainLoop"] --> CH["CoreHost"]
EC["ExecutorController"] --> ML
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [DiskExecutor.cs:699-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L699-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ExecutorController.cs:51-61](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L51-L61)

**Section sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [DiskExecutor.cs:699-705](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L699-L705)
- [NetworkExecutor.cs:123-128](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L123-L128)
- [MainLoop.cs:127-178](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L127-L178)
- [CoreHost.cs:58-159](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L58-L159)
- [ExecutorController.cs:51-61](file://src/SiliconLife.App/Web/Controllers/ExecutorController.cs#L51-L61)

## Performance Considerations
- Timeouts: Executors enforce per-operation timeouts; ToolManager and executors wrap operations in Task-based waits with timeout handling.
- Asynchronous execution: ExecutorBase queues requests and processes them on a background thread, preventing blocking the calling thread.
- Circuit breaker: MainLoop applies circuit-breaker logic to tick objects to protect the system from slow or failing components.
- Resource cleanup: Executors dispose underlying resources and streams; ToolManager records execution outcomes to memory for auditability.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and recovery strategies:
- Permission denials: Verify caller permissions via PermissionManager; ensure path or URL is permitted.
- Timeouts: Increase timeout values or reduce workload; check executor logs for slow operations.
- Dangerous command detection: Remove multi-command constructs and unsafe separators in command strings.
- Encoding issues: Specify encoding explicitly for file reads; DiskExecutor auto-detects encodings with fallbacks.
- Action permission filtering: Confirm ToolActionPermissionConfig allows the invoked action; ToolManager filters action enums accordingly.

**Section sources**
- [DiskExecutor.cs:32-55](file://src/SiliconLife.Core/Executors/DiskExecutor.cs#L32-L55)
- [NetworkExecutor.cs:34-57](file://src/SiliconLife.Core/Executors/NetworkExecutor.cs#L34-L57)
- [CommandLineExecutor.cs:65-71](file://src/SiliconLife.Core/Executors/CommandLineExecutor.cs#L65-L71)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)

## Conclusion
The tool execution pipeline provides a secure, permission-gated, and timeout-controlled mechanism for AI-driven operations. ToolManager orchestrates tool invocation with action-level permissions and scenario filtering, while executors encapsulate IO and external operations behind a unified request/result model. Asynchronous execution and runtime safeguards ensure reliability, and security sandboxing protects system boundaries.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Synchronous vs Asynchronous Execution Strategies
- Synchronous: ToolManager invokes ITool.Execute directly; executors use Task.Run with Wait(timeout) to enforce deadlines.
- Asynchronous: ExecutorBase.Enqueue queues requests; a background thread processes them, returning ExecutorResult when complete.

**Section sources**
- [ToolManager.cs:574-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L574-L592)
- [ExecutorBase.cs:64-86](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L64-L86)
- [ExecutorBase.cs:93-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L103)
- [ExecutorBase.cs:115-137](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L115-L137)

### Batch Processing Patterns
- ToolManager supports retrieving tool definitions for multiple tools and filtering by permissions, enabling batch-aware AI prompts.
- Executors support queueing via ExecutorBase; callers can enqueue multiple requests and process results asynchronously.

**Section sources**
- [ToolManager.cs:262-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L262-L289)
- [ToolManager.cs:366-408](file://src/SiliconLife.Core/Tools/ToolManager.cs#L366-L408)
- [ExecutorBase.cs:93-103](file://src/SiliconLife.Core/Executors/ExecutorBase.cs#L93-L103)

### Tool Chaining and Conditional Execution
- Tool chaining: Results from one tool can inform subsequent ToolCalls; ToolManager supports multiple invocations per session.
- Conditional execution: ToolManager filters actions based on ToolActionPermissionConfig; tools can implement conditional logic internally.

**Section sources**
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:466-478](file://src/SiliconLife.Core/Tools/ToolManager.cs#L466-L478)

### Performance Monitoring
- MainLoop tracks tick execution times and applies circuit-breaker logic; use this to monitor executor responsiveness and system health.

**Section sources**
- [MainLoop.cs:283-341](file://src/SiliconLife.Core/Runtime/MainLoop.cs#L283-L341)
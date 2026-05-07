# Core Tool Architecture

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [HelpTool.cs](file://src/SiliconLife.Default/Tools/HelpTool.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
- [SiliconBeingManager.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs)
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
This document explains the Core Tool Architecture that powers silicon beings’ capabilities. It covers the ITool interface contract, ToolDefinition structure, ToolManager registration and discovery system, tool lifecycle and execution patterns, ToolCall and ToolResult abstractions, parameter serialization, result handling, metadata, dependency injection, context propagation, isolation, resource management, and performance considerations. Practical examples demonstrate registration, invocation, and error handling strategies.

## Project Structure
The tool architecture spans three primary areas:
- Core contracts and runtime: ITool, ToolDefinition, ToolCall, ToolResult, ToolManager, and auxiliary attributes
- Example tools: domain-specific tools demonstrating parameter schemas, execution logic, and integration patterns
- Being and runtime: silicon being lifecycle, dependency injection via ServiceLocator, and hosting via CoreHost

```mermaid
graph TB
subgraph "Core Contracts"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
ToolResult["ToolResult.cs"]
AttrMgrOnly["SiliconManagerOnlyAttribute.cs"]
end
subgraph "Runtime"
TM["ToolManager.cs"]
SL["ServiceLocator.cs"]
Host["CoreHost.cs"]
end
subgraph "Example Tools"
CalTool["CalendarTool.cs"]
ChatTool["ChatTool.cs"]
HelpTool["HelpTool.cs"]
end
subgraph "Silicon Being"
SB["SiliconBeingBase.cs"]
SBMgr["SiliconBeingManager.cs"]
end
ITool --> TM
ToolDef --> TM
ToolCall --> TM
ToolResult --> TM
AttrMgrOnly --> TM
TM --> SL
Host --> SL
SB --> TM
SBMgr --> SL
CalTool --> ITool
ChatTool --> ITool
HelpTool --> ITool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [ServiceLocator.cs:96-107](file://src/SiliconLife.Core/ServiceLocator.cs#L96-L107)
- [CoreHost.cs:65-121](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L65-L121)
- [CalendarTool.cs:26-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L133)
- [ChatTool.cs:25-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L131)
- [HelpTool.cs:16-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L16-L90)
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)
- [SiliconBeingManager.cs:170-187](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L187)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)

## Core Components
- ITool: Defines the tool contract with name, description, localized display name, JSON Schema parameter specification, and Execute method.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema used in AI prompts.
- ToolManager: Central registry and orchestrator for tool discovery, registration, parameter conversion, execution, and memory logging.
- ToolCall: Represents a tool invocation parsed from AI responses with id, name, and arguments.
- ToolResult: Encapsulates execution outcome with success flag, message, and optional structured data.
- SiliconManagerOnlyAttribute: Access control marker for tools restricted to the Silicon Curator.

Key responsibilities:
- Discovery: Reflection-based scanning of assemblies and plugins for ITool implementations.
- Registration: Manual registration and automatic instantiation of tools.
- Execution: Parameter normalization, caller identity propagation, error handling, and memory recording.
- Metadata: ToolDefinition generation for AI function calling.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

## Architecture Overview
The tool architecture integrates tightly with silicon being lifecycle and dependency injection:
- Each silicon being holds its own ToolManager instance.
- Tools implement ITool and optionally use ServiceLocator for cross-cutting services.
- CoreHost registers global services into ServiceLocator, enabling tools to resolve dependencies.
- ToolManager records successful and failed executions into the being’s memory for auditability.

```mermaid
sequenceDiagram
participant AI as "AI"
participant Being as "SiliconBeingBase"
participant TM as "ToolManager"
participant Tool as "ITool"
participant SL as "ServiceLocator"
AI->>Being : "ToolCall(id, name, args)"
Being->>TM : "ExecuteTool(name, args, being)"
TM->>TM : "Lookup tool by name"
TM->>Tool : "Execute(callerId, convertedArgs)"
Tool->>SL : "Resolve services (optional)"
Tool-->>TM : "ToolResult"
TM->>Being : "Record execution to Memory"
TM-->>Being : "ToolResult"
Being-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)
- [ServiceLocator.cs:96-107](file://src/SiliconLife.Core/ServiceLocator.cs#L96-L107)

## Detailed Component Analysis

### ITool Contract and ToolDefinition
- ITool exposes:
  - Name and Description for identification and documentation
  - GetDisplayName for localization-aware presentation
  - GetParameterSchema returning a JSON Schema describing parameters
  - Execute with caller identity and normalized parameters
- ToolDefinition mirrors ITool metadata for AI function lists.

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
ITool <|.. CalendarTool
ITool <|.. ChatTool
ITool <|.. HelpTool
ToolDefinition ..> ITool : "metadata"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [CalendarTool.cs:26-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L133)
- [ChatTool.cs:25-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L131)
- [HelpTool.cs:16-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L16-L90)

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

### ToolManager: Discovery, Registration, and Execution
- Thread-safe registry keyed by tool name
- Assembly scanning filters by ITool, non-abstract, parameterless constructor, and optional SiliconManagerOnly gating
- Parameter conversion from System.Text.Json’s JsonElement to native .NET types
- Execution orchestration with caller identity propagation and memory logging
- Tool discovery across plugin assemblies via ServiceLocator and PluginLoader

```mermaid
flowchart TD
Start(["ScanAssembly(assembly)"]) --> Types["Enumerate types"]
Types --> Filter{"Implements ITool<br/>and is concrete?"}
Filter --> |No| NextType["Next type"]
Filter --> |Yes| AttrCheck{"SiliconManagerOnly gating"}
AttrCheck --> |Mismatch| NextType
AttrCheck --> |Match| Instantiate["Activator.CreateInstance"]
Instantiate --> Register["RegisterTool(tool)"]
Register --> Count["count++"]
NextType --> Types
Count --> Done(["Return count"])
```

**Diagram sources**
- [ToolManager.cs:75-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L75-L115)

**Section sources**
- [ToolManager.cs:58-115](file://src/SiliconLife.Core/Tools/ToolManager.cs#L58-L115)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)

### ToolCall and ToolResult Abstractions
- ToolCall: carries id, name, and arguments parsed from AI responses
- ToolResult: standardized success/failure reporting with message and optional structured data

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
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### Tool Metadata, Parameter Serialization, and Result Handling
- Tools define JSON Schema parameter schemas for AI function calling
- ToolManager converts JsonElement values to native types to satisfy tool expectations
- Results are recorded to the being’s memory for auditability

```mermaid
flowchart TD
ParamsIn["AI-provided params (Dictionary<string, object>)"] --> Normalize["ConvertParameters()<br/>JsonElement -> native types"]
Normalize --> Exec["tool.Execute(callerId, params)"]
Exec --> Result["ToolResult"]
Result --> Memory["RecordToolExecutionToMemory()"]
Memory --> Return(["Return to caller"])
```

**Diagram sources**
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ToolManager.cs:380-428](file://src/SiliconLife.Core/Tools/ToolManager.cs#L380-L428)

**Section sources**
- [ToolManager.cs:328-375](file://src/SiliconLife.Core/Tools/ToolManager.cs#L328-L375)
- [ToolManager.cs:380-428](file://src/SiliconLife.Core/Tools/ToolManager.cs#L380-L428)

### Example Tools: Registration, Invocation Patterns, and Error Handling
- CalendarTool: demonstrates multi-calendar support, action routing, and robust error messaging
- ChatTool: integrates with ChatSystem and IMManager via ServiceLocator, supports single/group chat, and handles read acknowledgments
- HelpTool: showcases localization-aware display names and help topic retrieval

Registration patterns:
- Manual: ToolManager.RegisterTool(...)
- Automatic: ToolManager.ScanAssembly(...) or ScanAllPluginAssemblies(...)

Invocation patterns:
- ToolManager.ExecuteTool(name, args, being)
- ToolCall-based orchestration from AI responses

Error handling strategies:
- Validation of required parameters
- Graceful error messages via ToolResult.Failed
- Centralized exception catching and logging

**Section sources**
- [CalendarTool.cs:47-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L47-L133)
- [ChatTool.cs:43-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L43-L131)
- [HelpTool.cs:32-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L32-L90)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

### Dependency Injection and Context Propagation
- ServiceLocator centralizes service registration and resolution
- CoreHost registers global services (e.g., ChatSystem, IMManager, SiliconBeingManager) into ServiceLocator
- Tools may resolve services (e.g., ChatSystem) via ServiceLocator.Instance.GetService<T>()

Context propagation:
- Caller identity passed as callerId to tool Execute
- ToolManager optionally records execution to the being’s Memory

**Section sources**
- [ServiceLocator.cs:96-107](file://src/SiliconLife.Core/ServiceLocator.cs#L96-L107)
- [CoreHost.cs:65-121](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L65-L121)
- [ToolManager.cs:245-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L282)

### Tool Isolation, Resource Management, and Performance
- Per-being ToolManager ensures isolation of tool instances and metadata
- Thread-bound execution model via SiliconBeingRunner enforces timeouts and circuit breakers
- ToolManager’s internal lock protects concurrent access to the registry
- Parameter conversion avoids type mismatches and reduces tool-side parsing overhead

**Section sources**
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)
- [SiliconBeingManager.cs:23-163](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L23-L163)
- [ToolManager.cs:27-29](file://src/SiliconLife.Core/Tools/ToolManager.cs#L27-L29)

## Dependency Analysis
The following diagram maps key dependencies among core components:

```mermaid
graph LR
TM["ToolManager"] --> ITool["ITool"]
TM --> SL["ServiceLocator"]
TM --> TL["ILogger"]
TM --> TE["ToolExecution Memory Recording"]
SB["SiliconBeingBase"] --> TM
SBMgr["SiliconBeingManager"] --> SB
Host["CoreHost"] --> SL
CalTool["CalendarTool"] --> ITool
ChatTool["ChatTool"] --> ITool
HelpTool["HelpTool"] --> ITool
```

**Diagram sources**
- [ToolManager.cs:26-27](file://src/SiliconLife.Core/Tools/ToolManager.cs#L26-L27)
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)
- [SiliconBeingManager.cs:170-187](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L170-L187)
- [CoreHost.cs:65-121](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L65-L121)
- [CalendarTool.cs:26-133](file://src/SiliconLife.Common/Tools/CalendarTool.cs#L26-L133)
- [ChatTool.cs:25-131](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L131)
- [HelpTool.cs:16-90](file://src/SiliconLife.Default/Tools/HelpTool.cs#L16-L90)

**Section sources**
- [ToolManager.cs:26-27](file://src/SiliconLife.Core/Tools/ToolManager.cs#L26-L27)
- [SiliconBeingBase.cs:120-129](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L120-L129)
- [CoreHost.cs:65-121](file://src/SiliconLife.Core/Runtime/CoreHost.cs#L65-L121)

## Performance Considerations
- Prefer lightweight parameter schemas to minimize AI payload sizes
- Use ToolManager.ScanAssemblyAll judiciously; scanning many plugin assemblies can be expensive
- Keep tool execution logic synchronous and bounded; delegate heavy work to background services
- Utilize ToolManager’s built-in parameter conversion to avoid repeated parsing in tools
- Monitor tool execution latency and failures via ToolManager logs and being memory entries

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool name and registration; check ToolManager.HasTool and GetToolNames
- Parameter type errors: Ensure parameters conform to the tool’s JSON Schema; rely on ToolManager.ConvertParameters
- Access control: Curator-only tools require a curator ToolManager instance; use appropriate scanning mode
- Service resolution failures: Confirm services are registered in ServiceLocator before tool execution
- Execution timeouts: Review silicon being runner timeouts and circuit breaker behavior

**Section sources**
- [ToolManager.cs:255-282](file://src/SiliconLife.Core/Tools/ToolManager.cs#L255-L282)
- [ToolManager.cs:380-428](file://src/SiliconLife.Core/Tools/ToolManager.cs#L380-L428)
- [SiliconBeingManager.cs:138-162](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingManager.cs#L138-L162)

## Conclusion
The Core Tool Architecture provides a robust, extensible framework for silicon beings to discover, register, and execute tools safely and efficiently. Through ITool contracts, ToolManager orchestration, and ServiceLocator-driven dependency injection, tools integrate seamlessly with the broader runtime while maintaining isolation and performance. The standardized ToolCall and ToolResult abstractions, combined with metadata-driven discovery and memory logging, enable reliable AI-assisted automation and auditing.
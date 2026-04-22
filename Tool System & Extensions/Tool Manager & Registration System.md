# Tool Manager & Registration System

<cite>
**Referenced Files in This Document**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CuratorTool.cs](file://src/SiliconLife.Default/Tools/CuratorTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [DefaultSiliconBeingFactory.cs](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs)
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
This document explains the Tool Manager and tool registration system used by silicon beings in the SiliconLifeCollective framework. It covers the reflection-based assembly scanning mechanism, tool discovery patterns, registration workflows, and the distinction between curator-only and standard tool registration modes. It also documents the tool lifecycle from discovery to execution, including thread-safety mechanisms, and provides practical examples for manual registration, assembly scanning, and tool enumeration. Finally, it addresses performance considerations for large assemblies, error handling during instantiation, and debugging techniques for tool discovery issues.

## Project Structure
The tool system spans two primary areas:
- Core abstractions and manager: located under src/SiliconLife.Core/Tools
- Default tool implementations and integration: located under src/SiliconLife.Default/Tools and related integration points

Key files:
- ToolManager.cs: central orchestrator for tool discovery, registration, and execution
- ITool.cs: contract that all tools must implement
- SiliconManagerOnlyAttribute.cs: attribute marking tools restricted to curators
- ToolDefinition.cs, ToolCall.cs, ToolResult.cs: supporting data models
- DefaultSiliconBeingFactory.cs: integrates ToolManager creation and assembly scanning during silicon being initialization
- Example tools: CuratorTool.cs, SystemTool.cs, DiskTool.cs

```mermaid
graph TB
subgraph "Core"
TM["ToolManager.cs"]
IT["ITool.cs"]
SMA["SiliconManagerOnlyAttribute.cs"]
TDef["ToolDefinition.cs"]
TCall["ToolCall.cs"]
TResult["ToolResult.cs"]
end
subgraph "Default Implementation"
DFactory["DefaultSiliconBeingFactory.cs"]
CTool["CuratorTool.cs"]
SysTool["SystemTool.cs"]
DskTool["DiskTool.cs"]
end
DFactory --> TM
TM --> IT
TM --> SMA
TM --> TDef
TM --> TResult
DFactory --> CTool
DFactory --> SysTool
DFactory --> DskTool
```

**Diagram sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [DefaultSiliconBeingFactory.cs:115-195](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L115-L195)
- [CuratorTool.cs:24-259](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L259)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [DiskTool.cs:23-334](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L334)

**Section sources**
- [ToolManager.cs:14-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L14-L242)
- [DefaultSiliconBeingFactory.cs:115-195](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L115-L195)

## Core Components
- ToolManager: central component that discovers, registers, enumerates, and executes tools. It supports both standard and curator-only registration modes and ensures thread-safe access to the internal tool registry.
- ITool: the interface that defines tool capabilities: identity, localization, parameter schema, and execution.
- SiliconManagerOnlyAttribute: opt-in attribute that restricts tools to curators.
- ToolDefinition: lightweight DTO for exposing tool metadata to AI systems.
- ToolCall: represents a single tool invocation request from AI.
- ToolResult: standardized result container for tool execution outcomes.

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Architecture Overview
The ToolManager participates in silicon being initialization. The DefaultSiliconBeingFactory determines whether a being is a curator and constructs a ToolManager accordingly. Curators receive access to all tools (including curator-only), while normal beings receive only non-curator tools. The ToolManager then scans the default assembly to discover and instantiate tools that match the being's access level.

```mermaid
sequenceDiagram
participant Factory as "DefaultSiliconBeingFactory"
participant Being as "Silicon Being"
participant TM as "ToolManager"
participant ASM as "Default Assembly"
participant Tools as "ITool Implementations"
Factory->>Being : "Create and configure silicon being"
Factory->>TM : "new ToolManager(curatorOnly : isCurator)"
alt "Curator"
Factory->>TM : "ScanAssemblyAll(ASM)"
TM->>ASM : "Enumerate types"
TM->>Tools : "Instantiate ITool (all)"
TM-->>Factory : "Registered tools"
else "Normal being"
Factory->>TM : "ScanAssembly(ASM)"
TM->>ASM : "Enumerate types"
TM->>Tools : "Instantiate ITool (non-curator-only)"
TM-->>Factory : "Registered tools"
end
Factory->>Being : "Assign ToolManager"
```

**Diagram sources**
- [DefaultSiliconBeingFactory.cs:149-160](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L149-L160)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)

## Detailed Component Analysis

### ToolManager: Reflection-Based Discovery and Registration
- Thread safety: All public operations synchronize on an internal lock object to protect the internal dictionary of tools.
- Tool discovery:
  - Scans a given assembly for types assignable to ITool, excluding abstract classes and interfaces.
  - Filters by curator-only mode: when enabled, only tools with the SiliconManagerOnly attribute are registered; otherwise, only non-curator-only tools are registered.
  - Instantiates eligible types using parameterless constructors and registers them by tool name.
- Registration modes:
  - Standard: ScanAssembly filters by curator-only attribute.
  - Curator-all: ScanAssemblyAll registers all ITool implementations regardless of the attribute.
- Enumeration and execution:
  - GetToolDefinitions produces ToolDefinition entries for AI consumption.
  - ExecuteTool retrieves a tool by name, logs execution, and wraps exceptions into ToolResult.
  - Utility getters: GetTool, HasTool, GetToolNames, ToolCount.

```mermaid
flowchart TD
Start(["ScanAssembly Entry"]) --> Enumerate["Enumerate Types in Assembly"]
Enumerate --> FilterAssignable{"Assignable to ITool<br/>and not abstract/interface?"}
FilterAssignable --> |No| NextType["Skip Type"]
FilterAssignable --> |Yes| CheckAttr["Has SiliconManagerOnlyAttribute?"]
CheckAttr --> ModeCheck{"curatorOnly flag"}
ModeCheck --> |true| CuratorFilter{"Has attribute?"}
ModeCheck --> |false| NonCuratorFilter{"Has attribute?"}
CuratorFilter --> |No| NextType
CuratorFilter --> |Yes| Instantiate["Instantiate via Activator"]
NonCuratorFilter --> |No| Instantiate
NonCuratorFilter --> |Yes| NextType
Instantiate --> TryRegister{"Instantiation success?"}
TryRegister --> |Yes| Register["RegisterTool(tool)"]
TryRegister --> |No| LogWarn["Log warning and continue"]
Register --> CountInc["Increment count"]
LogWarn --> NextType
NextType --> DoneCheck{"More types?"}
DoneCheck --> |Yes| Enumerate
DoneCheck --> |No| ReturnCount["Return count"]
```

**Diagram sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

### Tool Lifecycle: From Discovery to Execution
- Discovery: Assembly scanning identifies candidate types and instantiates them.
- Registration: Tools are stored in a dictionary keyed by tool name.
- Enumeration: Tool definitions are produced for AI requests.
- Execution: Tools are retrieved by name and executed with caller identity and parameters; results are normalized into ToolResult.

```mermaid
sequenceDiagram
participant AI as "AI System"
participant TM as "ToolManager"
participant Tool as "ITool"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "List<ToolDefinition>"
AI->>TM : "ExecuteTool(name, callerId, params)"
TM->>TM : "Lookup tool by name"
alt "Tool found"
TM->>Tool : "Execute(callerId, parameters)"
Tool-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
else "Tool not found"
TM-->>AI : "Failed result"
end
```

**Diagram sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### Curator-Only vs Standard Registration Modes
- Curator-only mode (curatorOnly = true):
  - ToolManager scans and registers only tools marked with SiliconManagerOnly.
  - Used for curators who need access to administrative tools.
- Standard mode (curatorOnly = false):
  - ToolManager scans and registers only tools not marked with SiliconManagerOnly.
  - Used for regular silicon beings who should not have access to curator-only tools.
- Factory integration:
  - DefaultSiliconBeingFactory passes the appropriate flag based on whether the being is the curator.
  - Curators use ScanAssemblyAll to gain access to all tools.

```mermaid
classDiagram
class ToolManager {
-bool _curatorOnly
+ToolManager(curatorOnly)
+ScanAssembly(Assembly) int
+ScanAssemblyAll(Assembly) int
+RegisterTool(ITool) void
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
}
class SiliconManagerOnlyAttribute {
<<sealed>>
}
class DefaultSiliconBeingFactory {
+CreateAndConfigureBeing(...) SiliconBeingBase
}
ToolManager --> SiliconManagerOnlyAttribute : "filters by attribute"
DefaultSiliconBeingFactory --> ToolManager : "constructs with curatorOnly"
```

**Diagram sources**
- [ToolManager.cs:48-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L48-L51)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [DefaultSiliconBeingFactory.cs:151-159](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L151-L159)

**Section sources**
- [ToolManager.cs:48-51](file://src/SiliconLife.Core/Tools/ToolManager.cs#L48-L51)
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [DefaultSiliconBeingFactory.cs:151-159](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L151-L159)

### Example Workflows

#### Manual Registration
- Register a pre-instantiated tool by calling RegisterTool. This bypasses assembly scanning and is useful for testing or dynamic tool construction.

**Section sources**
- [ToolManager.cs:57-64](file://src/SiliconLife.Core/Tools/ToolManager.cs#L57-L64)

#### Assembly Scanning
- Standard registration: Call ScanAssembly on an assembly containing ITool implementations. Only non-curator-only tools are instantiated and registered.
- Curator-all registration: Call ScanAssemblyAll to instantiate and register all ITool implementations regardless of the SiliconManagerOnly attribute.

**Section sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)
- [ToolManager.cs:123-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L123-L151)

#### Tool Enumeration
- GetToolDefinitions: Produces a list of ToolDefinition objects for AI consumption.
- GetToolNames: Returns the names of all currently registered tools.
- HasTool and GetTool: Check existence and retrieve a specific tool instance.

**Section sources**
- [ToolManager.cs:157-167](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L167)
- [ToolManager.cs:235-241](file://src/SiliconLife.Core/Tools/ToolManager.cs#L235-L241)
- [ToolManager.cs:209-216](file://src/SiliconLife.Core/Tools/ToolManager.cs#L209-L216)

### Example Tools and Their Patterns
- CuratorTool: Demonstrates a curator-only tool with a comprehensive parameter schema and multiple execution paths. It uses service locators and managers to perform operations and records memory events for the caller.
- SystemTool: A standard tool that queries system information and uses executors to gather data.
- DiskTool: A standard tool that performs file and directory operations via executors and includes robust parameter validation and error handling.

These examples illustrate:
- Implementing ITool: Name, Description, GetDisplayName, GetParameterSchema, Execute.
- Parameter schema: JSON schema describing actions and parameters.
- Execution logic: Action dispatching, parameter validation, and executor-based operations.
- Result handling: Returning ToolResult.Successful or ToolResult.Failed consistently.

**Section sources**
- [CuratorTool.cs:24-259](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L259)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [DiskTool.cs:23-334](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L334)

## Dependency Analysis
- ToolManager depends on:
  - ITool: the tool contract
  - SiliconManagerOnlyAttribute: for filtering during scanning
  - ToolDefinition and ToolResult: for enumeration and execution results
  - System.Reflection: for assembly scanning and instantiation
  - Logging infrastructure: for warnings, info, debug, and error messages
- Integration points:
  - DefaultSiliconBeingFactory constructs ToolManager instances and triggers assembly scanning during silicon being creation.
  - Tools depend on service locators and managers (e.g., factories, storage, executors) to perform their operations.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
TM --> SMA["SiliconManagerOnlyAttribute"]
TM --> TDef["ToolDefinition"]
TM --> TResult["ToolResult"]
TM --> ASM["Assembly (reflection)"]
DFactory["DefaultSiliconBeingFactory"] --> TM
CTool["CuratorTool"] --> IT
SysTool["SystemTool"] --> IT
DskTool["DiskTool"] --> IT
```

**Diagram sources**
- [ToolManager.cs:14-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L14-L242)
- [DefaultSiliconBeingFactory.cs:149-160](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L149-L160)
- [CuratorTool.cs:24-259](file://src/SiliconLife.Default/Tools/CuratorTool.cs#L24-L259)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [DiskTool.cs:23-334](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L334)

**Section sources**
- [ToolManager.cs:14-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L14-L242)
- [DefaultSiliconBeingFactory.cs:149-160](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L149-L160)

## Performance Considerations
- Assembly scanning cost:
  - Scanning large assemblies can be expensive due to reflection overhead. Consider limiting scanned assemblies to only those containing tools.
  - Cache tool instances and avoid repeated scanning if the assembly content is static.
- Instantiation overhead:
  - Parameterless constructor requirement simplifies activation but still incurs reflection costs. Minimize unnecessary instantiation attempts.
- Concurrency:
  - ToolManager synchronizes all operations with a dedicated lock. While this ensures thread safety, it can become a bottleneck under heavy concurrent load. Consider partitioning tools by namespace or category if needed.
- Logging:
  - Excessive logging during scanning can impact performance. Adjust log levels appropriately in production environments.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found during execution:
  - Verify the tool name matches the tool’s Name property.
  - Confirm the being is in the correct registration mode (curator-only vs standard).
- Instantiation failures:
  - Tools must have a parameterless constructor and be non-abstract. Exceptions during instantiation are logged as warnings; fix constructor or type shape.
- Curator-only access problems:
  - Ensure the being is configured as a curator so that ScanAssemblyAll is used, or that the tool is not marked with SiliconManagerOnly if it should be available to normal beings.
- Execution errors:
  - Tool execution exceptions are caught and wrapped into ToolResult.Failed with a descriptive message. Inspect logs for the underlying exception details.

Debugging techniques:
- Enable debug logging for ToolManager to observe registration and execution events.
- Enumerate tools using GetToolNames or GetToolDefinitions to confirm discovery.
- Manually register a test tool via RegisterTool to validate execution paths outside of scanning.

**Section sources**
- [ToolManager.cs:106-109](file://src/SiliconLife.Core/Tools/ToolManager.cs#L106-L109)
- [ToolManager.cs:197-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L197-L201)
- [DefaultSiliconBeingFactory.cs:151-159](file://src/SiliconLife.Default/DefaultSiliconBeingFactory.cs#L151-L159)

## Conclusion
The ToolManager provides a robust, reflection-driven mechanism for discovering, registering, and executing tools tailored to silicon beings. Its dual registration modes align with the curator and standard access patterns, ensuring secure and flexible tool availability. With built-in thread-safety, standardized execution results, and clear integration points, the system supports scalable tool ecosystems. Proper assembly scoping, logging controls, and careful tool design help maintain performance and reliability in production scenarios.
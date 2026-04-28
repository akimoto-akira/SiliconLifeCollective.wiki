# Tool Architecture

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [SiliconBeingBase.cs](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs)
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
This document describes the tool architecture that powers the tools system in the SiliconLifeCollective platform. It explains the ITool interface contract, the tool definition and discovery mechanisms, the ToolManager’s lifecycle and invocation orchestration, and the ToolCall and ToolResult models. It also covers parameter parsing, validation workflows, error handling, and integration with the silicon being execution environment. Practical examples illustrate how to implement tools, register them, and integrate them into the runtime.

## Project Structure
The tool system spans the core library and default tool implementations:
- Core contracts and infrastructure live under src/SiliconLife.Core/Tools
- Example tool implementations live under src/SiliconLife.Default/Tools
- Integration with silicon beings occurs via the silicon being base class

```mermaid
graph TB
subgraph "Core Tools"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
ToolResult["ToolResult.cs"]
Attr["SiliconManagerOnlyAttribute.cs"]
TM["ToolManager.cs"]
end
subgraph "Default Tools"
CalTool["CalendarTool.cs"]
SysTool["SystemTool.cs"]
end
subgraph "Integration"
SB["SiliconBeingBase.cs"]
end
ITool --> ToolDef
ITool --> ToolResult
ITool --> ToolCall
TM --> ITool
TM --> Attr
CalTool --> ITool
SysTool --> ITool
SB --> TM
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [CalendarTool.cs:26-133](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L133)
- [SystemTool.cs:25-96](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L96)
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:24-52](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L52)
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)

## Core Components
- ITool: Defines the tool contract for name, description, localized display name, JSON Schema parameter specification, and execution.
- ToolDefinition: Encapsulates tool metadata and parameter schema for AI function declarations.
- ToolCall: Represents an AI-requested tool call with arguments.
- ToolResult: Standardized result model with success flag, message, and optional structured data.
- ToolManager: Discovers, registers, validates, and executes tools; records execution outcomes to memory.
- SiliconManagerOnlyAttribute: Controls access to tools restricted to curators.

Key responsibilities:
- Parameter validation: Tools define JSON Schema parameter schemas; ToolManager converts JSON values to native types before invoking tools.
- Execution orchestration: ToolManager resolves tools by name, converts parameters, invokes Execute, and records outcomes.
- Access control: ToolManager scans assemblies with or without curator-only filters.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)

## Architecture Overview
The tool architecture centers on a contract-driven design:
- Tools implement ITool and declare a JSON Schema describing parameters.
- ToolManager discovers tools via reflection, registers them, and exposes definitions for AI.
- On invocation, ToolManager converts parameters from JSON values to native types, executes the tool, and records outcomes to the silicon being’s memory.

```mermaid
sequenceDiagram
participant AI as "AI"
participant SB as "SiliconBeingBase"
participant TM as "ToolManager"
participant IT as "ITool"
participant TR as "ToolResult"
AI->>SB : "ToolCall{Name, Arguments}"
SB->>TM : "ExecuteTool(name, arguments, being)"
TM->>TM : "ConvertParameters(arguments)"
TM->>IT : "Execute(callerId, convertedParams)"
IT-->>TM : "ToolResult"
TM->>SB : "RecordToolExecutionToMemory(being, name, result)"
TM-->>SB : "ToolResult"
SB-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)
- [ITool.cs:48-51](file://src/SiliconLife.Core/Tools/ITool.cs#L48-L51)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)

## Detailed Component Analysis

### ITool Interface Contract
- Name: Unique tool identifier used as the function name in AI requests.
- Description: Human-readable description for AI function listings.
- GetDisplayName(language): Localized display name retrieval.
- GetParameterSchema(): Returns a JSON Schema describing parameters; top-level type must be object.
- Execute(callerId, parameters): Executes the tool with validated parameters; returns ToolResult.

Validation and conversion:
- ToolManager converts System.Text.Json’s Dictionary<string, object> with JsonElement values into native .NET types prior to invoking Execute.

Access control:
- Tools annotated with SiliconManagerOnlyAttribute are restricted to curator-only ToolManager instances.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:260-307](file://src/SiliconLife.Core/Tools/ToolManager.cs#L260-L307)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)

### ToolDefinition Model
- Purpose: Encapsulates tool metadata for AI function definitions.
- Properties: Name, Description, Parameters (JSON Schema).
- Construction: Built from ITool.Name, ITool.Description, and ITool.GetParameterSchema().

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

### ToolCall Model
- Purpose: Represents an AI-requested tool call.
- Properties: Id, Name, Arguments (Dictionary<string, object>).

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

### ToolResult Model
- Purpose: Standardized result representation.
- Properties: Success (bool), Message (string), Data (object?).
- Factories: Successful(message, data?) and Failed(message).

**Section sources**
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

### ToolManager: Discovery, Registration, Invocation, and Recording
Responsibilities:
- RegisterTool(tool): Adds a tool instance keyed by Name.
- ScanAssembly(assembly): Reflection-based discovery; respects SiliconManagerOnlyAttribute filtering.
- ScanAssemblyAll(assembly): Discovery without attribute filtering (curator access).
- GetToolDefinitions(): Produces ToolDefinition list for AI.
- ExecuteTool(name, parameters, being?): Resolves tool, converts parameters, invokes Execute, records outcomes to memory.
- GetTool(name), HasTool(name), GetToolNames(): Lookup and enumeration helpers.

Parameter conversion:
- Converts JsonElement values to native types (string, int, long, double, bool, null, arrays, objects), with numeric preference ordering.

Memory recording:
- On success: brief summary recorded to being.Memory.
- On failure: error recorded to being.Memory.

Thread safety:
- Internal dictionary guarded by a private lock object; all public APIs that mutate or read the registry acquire the lock.

**Section sources**
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)

### Tool Implementation Examples

#### CalendarTool
- Implements ITool with a JSON Schema defining actions and parameters.
- Actions include listing calendars, formatting dates, adding days, computing differences, retrieving components, converting between calendars.
- Validates presence of required parameters and handles unknown calendars.

```mermaid
flowchart TD
Start(["Execute Entry"]) --> CheckAction["Read 'action' parameter"]
CheckAction --> ActionKnown{"Known action?"}
ActionKnown --> |list_calendars| List["Build registry and list calendars"]
ActionKnown --> |convert| Convert["Resolve calendars and date; compute conversion"]
ActionKnown --> |now/format/add_days/diff/get_components/get_now_components| ResolveCal["Resolve calendar by ID"]
ResolveCal --> Dispatch{"Dispatch by action"}
Dispatch --> Now["Return current date/time"]
Dispatch --> Format["Localize and format date"]
Dispatch --> AddDays["Compute date +/- days"]
Dispatch --> Diff["Compute difference between dates"]
Dispatch --> GetComponents["List calendar components"]
Dispatch --> GetNowComponents["List current components"]
ActionKnown --> |No| Fail["Return failure"]
List --> End(["Return ToolResult"])
Convert --> End
Now --> End
Format --> End
AddDays --> End
Diff --> End
GetComponents --> End
GetNowComponents --> End
Fail --> End
```

**Diagram sources**
- [CalendarTool.cs:94-133](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L94-L133)

**Section sources**
- [CalendarTool.cs:26-133](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L133)

#### SystemTool
- Implements ITool with a JSON Schema defining actions for process listing, process search with wildcards, environment variable queries, system info, and resource usage.
- Uses CommandLineExecutor for process queries and OS-specific resource sampling.

```mermaid
sequenceDiagram
participant TM as "ToolManager"
participant ST as "SystemTool"
participant CL as "CommandLineExecutor"
TM->>ST : "Execute(callerId, parameters)"
alt "list_processes"
ST->>CL : "Execute(ExecutorRequest, timeout)"
CL-->>ST : "ExecutorResult"
ST-->>TM : "ToolResult"
else "find_process"
ST->>CL : "Execute(ExecutorRequest, timeout)"
CL-->>ST : "ExecutorResult"
ST-->>TM : "ToolResult"
else "get_env / get_env_all / system_info / resource_usage"
ST-->>TM : "ToolResult"
end
```

**Diagram sources**
- [SystemTool.cs:78-96](file://src/SiliconLife.Default/Tools/SystemTool.cs#L78-L96)
- [ToolManager.cs:177-214](file://src/SiliconLife.Core/Tools/ToolManager.cs#L177-L214)

**Section sources**
- [SystemTool.cs:25-96](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L96)

### Integration with Silicon Being Environment
- Each silicon being holds its own ToolManager instance via SiliconBeingBase.ToolManager.
- ToolManager.ExecuteTool optionally accepts a silicon being; on completion, it records execution outcomes to the being’s memory.

**Section sources**
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)
- [ToolManager.cs:194-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L194-L213)

## Dependency Analysis
High-level dependencies:
- ToolManager depends on ITool, ToolDefinition, ToolResult, and attribute filtering.
- Tool implementations depend on ITool and may use executors or system APIs.
- SiliconBeingBase composes ToolManager for per-being tool access.

```mermaid
graph LR
ITool["ITool.cs"] --> ToolManager["ToolManager.cs"]
ToolDefinition["ToolDefinition.cs"] --> ToolManager
ToolResult["ToolResult.cs"] --> ToolManager
Attr["SiliconManagerOnlyAttribute.cs"] --> ToolManager
CalendarTool["CalendarTool.cs"] --> ITool
SystemTool["SystemTool.cs"] --> ITool
SiliconBeingBase["SiliconBeingBase.cs"] --> ToolManager
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [CalendarTool.cs:26-133](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L26-L133)
- [SystemTool.cs:25-96](file://src/SiliconLife.Default/Tools/SystemTool.cs#L25-L96)
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)

**Section sources**
- [ToolManager.cs:24-361](file://src/SiliconLife.Core/Tools/ToolManager.cs#L24-L361)
- [SiliconBeingBase.cs:88-91](file://src/SiliconLife.Core/SiliconBeing/SiliconBeingBase.cs#L88-L91)

## Performance Considerations
- Parameter conversion cost: Converting nested JsonElement structures to native types is linear in the size of the argument tree. Keep parameter schemas concise and avoid excessively deep nesting.
- Reflection overhead: Assembly scanning iterates all types; cache or reuse ToolManager instances to minimize repeated scanning.
- Memory recording: Brief summaries are written to memory; ensure messages are trimmed to avoid excessive allocations.
- Threading: ToolManager uses a lock for registry operations; keep ExecuteTool short and deterministic to reduce contention.
- Executions: Tools that invoke external processes or IO should bound timeouts and handle cancellation to prevent stalls.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: ToolManager logs warnings and returns a failed ToolResult. Verify tool name and registration.
- Parameter conversion failures: Ensure parameters conform to the declared JSON Schema; ToolManager converts JsonElement values to native types.
- Execution exceptions: ToolManager catches exceptions, logs errors, and returns a failed ToolResult; inspect logs for details.
- Access control: Curator-only tools require a ToolManager configured for curator-only mode; otherwise they are not registered during scanning.
- Memory recording failures: ToolManager logs warnings if memory recording fails; check memory subsystem health.

**Section sources**
- [ToolManager.cs:187-213](file://src/SiliconLife.Core/Tools/ToolManager.cs#L187-L213)
- [ToolManager.cs:312-359](file://src/SiliconLife.Core/Tools/ToolManager.cs#L312-L359)

## Conclusion
The tool architecture provides a robust, extensible framework for integrating capabilities into the silicon being execution environment. By adhering to the ITool contract, declaring precise JSON Schema parameter definitions, and leveraging ToolManager for discovery, validation, and execution, developers can build powerful, secure, and maintainable tools. The design emphasizes clear separation of concerns, thread-safe operations, and seamless integration with silicon being memory and permissions.
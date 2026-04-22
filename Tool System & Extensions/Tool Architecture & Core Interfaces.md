# Tool Architecture & Core Interfaces

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [LogTool.cs](file://src/SiliconLife.Default/Tools/LogTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [LocalizationManager.cs](file://src/SiliconLife.Core/Localization/LocalizationManager.cs)
- [ServiceLocator.cs](file://src/SiliconLife.Core/ServiceLocator.cs)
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
This document explains the tool architecture and core interfaces used by silicon beings to invoke capabilities exposed to AI. It covers the ITool contract, tool discovery and registration, access control via attributes, and the execution model. It also documents the ToolDefinition, ToolCall, and ToolResult models, along with lifecycle, thread-safety, and performance considerations. Concrete examples are referenced from built-in tools to illustrate parameter validation, error handling, and execution patterns.

## Project Structure
The tool system spans two assemblies:
- SiliconLife.Core: Defines the core contracts and infrastructure (ITool, ToolManager, ToolDefinition, ToolCall, ToolResult, access control attribute).
- SiliconLife.Default: Provides concrete tool implementations (CalendarTool, LogTool, PermissionTool, SystemTool, TaskTool, TimerTool, and others).

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
ToolDef["ToolDefinition.cs"]
ToolCall["ToolCall.cs"]
ToolResult["ToolResult.cs"]
Attr["SiliconManagerOnlyAttribute.cs"]
TM["ToolManager.cs"]
end
subgraph "Default"
Cal["CalendarTool.cs"]
Log["LogTool.cs"]
Perm["PermissionTool.cs"]
Sys["SystemTool.cs"]
Task["TaskTool.cs"]
Timer["TimerTool.cs"]
end
subgraph "Shared Services"
Lang["Language.cs"]
LocMgr["LocalizationManager.cs"]
SvcLoc["ServiceLocator.cs"]
end
Cal --> ITool
Log --> ITool
Perm --> ITool
Sys --> ITool
Task --> ITool
Timer --> ITool
TM --> ITool
TM --> Attr
TM --> Lang
TM --> LocMgr
Cal --> SvcLoc
Log --> SvcLoc
Perm --> SvcLoc
Sys --> SvcLoc
Task --> SvcLoc
Timer --> SvcLoc
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [LogTool.cs:23-298](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L298)
- [PermissionTool.cs:25-457](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L457)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [TaskTool.cs:22-200](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L200)
- [TimerTool.cs:22-200](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L200)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [LocalizationManager.cs:19-131](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L19-L131)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

## Core Components
- ITool: The core interface that defines a tool’s identity, localization, parameter schema, and execution contract.
- ToolDefinition: A transport-friendly description of a tool for AI function calling.
- ToolCall: Represents a single tool invocation request from an AI response.
- ToolResult: Encapsulates execution outcome, success flag, message, and optional structured data.
- SiliconManagerOnlyAttribute: An opt-in access control marker for tools restricted to the Silicon Curator.
- ToolManager: Discovers, registers, and executes tools; manages visibility based on access control.

Key responsibilities:
- ITool: Exposes Name, Description, localized display name, parameter schema, and Execute(callerId, parameters) returning ToolResult.
- ToolDefinition: Bundles Name, Description, and Parameters (JSON Schema) for AI function declarations.
- ToolCall: Carries Id, Name, and Arguments for AI-to-tool invocation.
- ToolResult: Standardized success/failure reporting with optional structured payload.
- ToolManager: Reflection-based discovery, registration, filtering by access control, and execution orchestration.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

## Architecture Overview
The tool architecture centers on a contract-driven design:
- Tools implement ITool and are registered with ToolManager.
- ToolManager exposes ToolDefinition entries for AI function lists and executes tools by name.
- Access control is enforced via SiliconManagerOnlyAttribute and ToolManager scanning modes.
- Tools may depend on shared services via ServiceLocator (e.g., permission systems, being managers).

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Svc as "ServiceLocator"
AI->>TM : "GetToolDefinitions()"
TM-->>AI : "List<ToolDefinition>"
AI->>TM : "ExecuteTool(name, callerId, args)"
TM->>TM : "Lookup tool by name"
TM->>Tool : "Execute(callerId, parameters)"
Tool->>Svc : "Resolve services (optional)"
Tool-->>TM : "ToolResult"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:157-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L202)
- [ITool.cs:50-51](file://src/SiliconLife.Core/Tools/ITool.cs#L50-L51)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

## Detailed Component Analysis

### ITool Contract
- Identity and metadata:
  - Name: Unique tool name used as function name in AI requests.
  - Description: Human-readable description.
  - GetDisplayName(language): Localized display name via LocalizationManager.
- Parameter schema:
  - GetParameterSchema(): Returns a JSON Schema describing parameters; top-level type must be object.
- Execution:
  - Execute(callerId, parameters): Returns ToolResult. Caller must validate parameters and handle errors gracefully.

Implementation patterns shown in examples:
- CalendarTool: Comprehensive parameter schema with enums and required fields; robust parameter parsing and action dispatch.
- LogTool: Validates action presence and parses optional filters; returns structured messages.
- PermissionTool: Uses SiliconManagerOnly attribute and checks curator status; demonstrates ACL rule management.
- SystemTool: Executes external commands via executors and returns structured results.
- TaskTool and TimerTool: Resolve owning silicon being and delegate to subsystems.

Error handling patterns:
- Early exit on missing required parameters.
- Type conversion checks with fallback failure messages.
- Try/catch around execution to produce ToolResult.Failed on exceptions.

Thread-safety:
- ToolManager uses a lock around dictionary access for registration, lookup, and enumeration.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [CalendarTool.cs:44-89](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L44-L89)
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)
- [LogTool.cs:40-107](file://src/SiliconLife.Default/Tools/LogTool.cs#L40-L107)
- [LogTool.cs:109-126](file://src/SiliconLife.Default/Tools/LogTool.cs#L109-L126)
- [PermissionTool.cs:42-100](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L42-L100)
- [PermissionTool.cs:102-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L102-L119)
- [SystemTool.cs:43-74](file://src/SiliconLife.Default/Tools/SystemTool.cs#L43-L74)
- [SystemTool.cs:76-95](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L95)
- [TaskTool.cs:44-96](file://src/SiliconLife.Default/Tools/TaskTool.cs#L44-L96)
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TimerTool.cs:44-101](file://src/SiliconLife.Default/Tools/TimerTool.cs#L44-L101)
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)

### ToolDefinition Model
- Purpose: Describe a tool for AI function calling.
- Fields:
  - Name: Function name.
  - Description: Tool description.
  - Parameters: JSON Schema describing tool parameters.

Usage:
- ToolManager.GetToolDefinitions() converts ITool instances to ToolDefinition objects using Name, Description, and GetParameterSchema().

**Section sources**
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolManager.cs:157-167](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L167)

### ToolCall Data Model
- Purpose: Represent a single tool invocation from an AI response.
- Fields:
  - Id: Unique call identifier.
  - Name: Tool name to invoke.
  - Arguments: Tool-specific parameters.

Usage:
- AI produces ToolCall entries; ToolManager.ExecuteTool resolves and invokes the named tool with Arguments.

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)

### ToolResult Format
- Purpose: Standardize tool execution outcomes.
- Fields:
  - Success: Boolean indicating success.
  - Message: Human-readable result or error message.
  - Data: Optional structured data payload.
- Factories:
  - Successful(message, data?): Create success result.
  - Failed(message): Create failure result.

Usage:
- Tools return ToolResult from Execute(...).
- ToolManager.ExecuteTool wraps exceptions into ToolResult.Failed.

**Section sources**
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:191-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L191-L201)

### Access Control: SiliconManagerOnlyAttribute
- Purpose: Restrict tool availability to the Silicon Curator (main administrator).
- Behavior:
  - Tools decorated with [SiliconManagerOnly] are discoverable only when ToolManager scans in curator-only mode.
  - PermissionTool itself is curated-only and demonstrates ACL rule management.

Discovery and filtering:
- ToolManager.ScanAssembly(...) respects the attribute and only registers eligible tools.
- ToolManager.ScanAssemblyAll(...) registers all ITool implementations regardless of attribute.

**Section sources**
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)
- [ToolManager.cs:123-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L123-L151)
- [PermissionTool.cs:24-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L119)

### Tool Discovery Mechanism
- Reflection-based scanning:
  - ToolManager.ScanAssembly(Assembly) enumerates types assignable to ITool, filters abstract/interface types, instantiates concrete types with parameterless constructors, and registers them.
- Registration:
  - ToolManager.RegisterTool(ITool) stores tools by Name in a thread-safe manner.
- Definition exposure:
  - ToolManager.GetToolDefinitions() builds ToolDefinition entries from registered tools.

```mermaid
flowchart TD
Start(["Scan Assembly"]) --> EnumTypes["Enumerate Types"]
EnumTypes --> FilterAssign["Assignable to ITool?"]
FilterAssign --> |No| NextType["Next Type"]
FilterAssign --> |Yes| FilterAbstract["Abstract/Interface?"]
FilterAbstract --> |Yes| NextType
FilterAbstract --> |No| CheckAttr["Has SiliconManagerOnly?"]
CheckAttr --> CuratorMode{"Curator-only Mode?"}
CuratorMode --> |Yes & No| NextType
CuratorMode --> |No & Yes| NextType
CuratorMode --> |Pass| Instantiate["Activator CreateInstance"]
Instantiate --> Register["RegisterTool"]
Register --> CountInc["Increment Count"]
CountInc --> NextType
NextType --> Done(["Return Count"])
```

**Diagram sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)

**Section sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)
- [ToolManager.cs:123-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L123-L151)

### Tool Lifecycle Management
- Registration:
  - Manual: ToolManager.RegisterTool(ITool).
  - Automatic: ToolManager.ScanAssembly(...) discovers and registers tools.
- Execution:
  - ToolManager.ExecuteTool(name, callerId, parameters) performs lookup and invokes ITool.Execute.
- Enumeration:
  - ToolManager.GetToolDefinitions(), GetToolNames(), HasTool(name), GetTool(name).

Thread-safety:
- ToolManager uses a private lock object to guard internal dictionary operations (registration, lookup, enumeration).

Performance considerations:
- Reflection cost: Assembly scanning occurs during initialization; subsequent lookups are O(1) dictionary operations.
- Serialization: ToolDefinition.Parameters is a Dictionary<string, object> JSON Schema; keep schemas concise.
- Logging: ToolManager logs warnings and errors; consider minimizing excessive logging in hot paths.

**Section sources**
- [ToolManager.cs:57-64](file://src/SiliconLife.Core/Tools/ToolManager.cs#L57-L64)
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ToolManager.cs:209-241](file://src/SiliconLife.Core/Tools/ToolManager.cs#L209-L241)

### Example Implementations and Patterns

#### CalendarTool
- Demonstrates:
  - Comprehensive JSON Schema with enums and required fields.
  - Robust parameter parsing and action routing.
  - Error handling with ToolResult.Failed for invalid inputs or unknown actions.
- Validation patterns:
  - Required "action" parameter.
  - Optional "calendar" defaults to a sensible value.
  - Type checks and conversion with clear error messages.

**Section sources**
- [CalendarTool.cs:44-89](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L44-L89)
- [CalendarTool.cs:91-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L91-L130)

#### LogTool
- Demonstrates:
  - Optional filters (since, until, action_filter, max_count).
  - Placeholder responses with guidance for future implementation.
- Validation patterns:
  - Missing action -> ToolResult.Failed.
  - Optional parameters parsed with defaults.

**Section sources**
- [LogTool.cs:40-107](file://src/SiliconLife.Default/Tools/LogTool.cs#L40-L107)
- [LogTool.cs:109-126](file://src/SiliconLife.Default/Tools/LogTool.cs#L109-L126)

#### PermissionTool
- Demonstrates:
  - SiliconManagerOnly attribute usage.
  - ACL rule listing, adding, and removing.
  - Curator-only access enforcement and status reporting.
- Validation patterns:
  - Required parameters per action.
  - GUID parsing and error messaging.
  - Exception handling with ToolResult.Failed.

**Section sources**
- [PermissionTool.cs:24-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L24-L119)
- [PermissionTool.cs:121-196](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L121-L196)
- [PermissionTool.cs:296-457](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L296-L457)

#### SystemTool
- Demonstrates:
  - External command execution via executors.
  - Cross-platform logic (Windows vs Unix).
  - Structured output formatting.
- Validation patterns:
  - Required "action" parameter.
  - Optional "limit" and "pattern" with defaults.

**Section sources**
- [SystemTool.cs:43-74](file://src/SiliconLife.Default/Tools/SystemTool.cs#L43-L74)
- [SystemTool.cs:76-95](file://src/SiliconLife.Default/Tools/SystemTool.cs#L76-L95)

#### TaskTool and TimerTool
- Demonstrates:
  - Resolution of owning silicon being via ServiceLocator.
  - Delegation to subsystems (TaskSystem, TimerSystem).
  - Structured result messages and optional memory recording.

**Section sources**
- [TaskTool.cs:98-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L98-L134)
- [TimerTool.cs:103-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L103-L139)

## Dependency Analysis
- ITool consumers:
  - ToolManager depends on ITool for execution and discovery.
  - ToolCall carries Name and Arguments for ToolManager.ExecuteTool.
  - ToolResult is produced by ITool and consumed by ToolManager and callers.
- Access control:
  - ToolManager uses reflection to detect SiliconManagerOnlyAttribute.
  - PermissionTool enforces curator-only access and manages ACL rules.
- Localization:
  - ITool.GetDisplayName(language) uses LocalizationManager and Language.
- Service dependencies:
  - Tools may resolve services via ServiceLocator (e.g., permission managers, being managers).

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
class SiliconManagerOnlyAttribute
class ToolManager {
+int ToolCount
+void RegisterTool(tool)
+int ScanAssembly(assembly)
+int ScanAssemblyAll(assembly)
+ToolDefinition[] GetToolDefinitions()
+ToolResult ExecuteTool(name, callerId, parameters)
+ITool? GetTool(name)
+bool HasTool(name)
+string[] GetToolNames()
}
ITool <|.. CalendarTool
ITool <|.. LogTool
ITool <|.. PermissionTool
ITool <|.. SystemTool
ITool <|.. TaskTool
ITool <|.. TimerTool
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "builds"
ToolManager --> ToolResult : "returns"
ToolManager --> SiliconManagerOnlyAttribute : "filters"
ToolCall --> ITool : "invokes"
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:20-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L20-L23)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [LogTool.cs:23-298](file://src/SiliconLife.Default/Tools/LogTool.cs#L23-L298)
- [PermissionTool.cs:25-457](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L457)
- [SystemTool.cs:23-398](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L398)
- [TaskTool.cs:22-200](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L200)
- [TimerTool.cs:22-200](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L200)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [LocalizationManager.cs:68-83](file://src/SiliconLife.Core/Localization/LocalizationManager.cs#L68-L83)
- [Language.cs:19-110](file://src/SiliconLife.Core/Localization/Language.cs#L19-L110)
- [ServiceLocator.cs:20-146](file://src/SiliconLife.Core/ServiceLocator.cs#L20-L146)

## Performance Considerations
- Reflection scanning:
  - Perform assembly scanning once during initialization; avoid repeated scans.
  - Keep tool constructors parameterless to prevent instantiation failures.
- Dictionary operations:
  - ToolManager uses a lock around dictionary access; minimize contention by avoiding frequent re-registration.
- Parameter validation:
  - Validate early and fail fast to reduce unnecessary work inside tools.
- Logging:
  - ToolManager logs warnings and errors; tune logging levels in production to reduce overhead.
- Execution:
  - For tools invoking external processes (e.g., SystemTool), bound execution time and capture output efficiently.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found:
  - Symptom: ToolManager.ExecuteTool returns failure with “not found”.
  - Causes: Tool not registered or wrong name.
  - Resolution: Verify ToolManager.RegisterTool or ToolManager.ScanAssembly; confirm Name matches ToolCall.Name.
- Missing required parameters:
  - Symptom: ToolResult.Failed indicating missing parameter.
  - Causes: AI did not supply required fields.
  - Resolution: Enhance ToolDefinition.Parameters with required fields; improve prompt to include required values.
- Invalid or unsupported action:
  - Symptom: ToolResult.Failed with “unknown action”.
  - Resolution: Align ToolCall.Arguments["action"] with ToolDefinition.Parameters enums.
- Curator-only tool access denied:
  - Symptom: PermissionTool reports denial for curator-only tools.
  - Resolution: Use ToolManager.ScanAssemblyAll for curator beings or adjust tool attribute and scanning mode.
- Execution errors:
  - Symptom: ToolResult.Failed with exception details.
  - Resolution: Wrap tool Execute(...) in try/catch; return ToolResult.Failed with sanitized messages.

**Section sources**
- [ToolManager.cs:184-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L201)
- [CalendarTool.cs:93-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L93-L130)
- [LogTool.cs:111-126](file://src/SiliconLife.Default/Tools/LogTool.cs#L111-L126)
- [PermissionTool.cs:168-196](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L168-L196)
- [SystemTool.cs:111-116](file://src/SiliconLife.Default/Tools/SystemTool.cs#L111-L116)

## Conclusion
The tool architecture provides a clean, extensible contract for silicon beings to expose capabilities to AI. ITool defines a minimal yet powerful interface, ToolManager orchestrates discovery and execution, and ToolResult ensures consistent outcomes. Access control via SiliconManagerOnlyAttribute and ToolManager scanning modes enables flexible permissioning. Built-in tools demonstrate robust parameter validation, error handling, and integration with shared services, offering patterns for implementing new tools efficiently and safely.
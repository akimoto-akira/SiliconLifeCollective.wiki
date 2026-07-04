# Custom Tool Development Guide

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [MemoryTool.cs](file://src/SiliconLife.Common/Tools/MemoryTool.cs)
- [PluginDemo 01-MinimalPlugin Plugin.cs](file://PluginDemo/01-MinimalPlugin/Plugin.cs)
- [PluginDemo 04-SafeSystemIO Plugin.cs](file://PluginDemo/04-SafeSystemIO/Plugin.cs)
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
This guide explains how to develop custom tools for the platform by implementing the ITool interface, defining parameter schemas using JSON Schema, and formatting results with ToolResult. It also documents tool attributes such as ToolActionAttribute for action-level permissions and ToolScenarioAttribute for scenario filtering. The guide includes best practices for parameter validation, error handling, asynchronous operations, integration with external systems, testing strategies, debugging techniques, and performance optimization considerations. Examples are drawn from the PluginDemo projects and built-in tools.

## Project Structure
The tooling framework is centered in the Core project under Tools, with example implementations in Common/Tools and demonstration plugins under PluginDemo. Key areas:
- Interface and result types: ITool, ToolResult, ToolDefinition
- Manager and runtime: ToolManager (registration, scanning, execution, permission checks)
- Attributes: ToolActionAttribute, ToolScenarioAttribute, ChatOnlyAttribute, SiliconManagerOnlyAttribute
- Example tools: SystemTool, MemoryTool
- Demo plugins: MinimalPlugin, SafeSystemIO

```mermaid
graph TB
subgraph "Core"
ITool["ITool"]
ToolResult["ToolResult"]
ToolDef["ToolDefinition"]
TM["ToolManager"]
TAA["ToolActionAttribute"]
TSA["ToolScenarioAttribute"]
COA["ChatOnlyAttribute"]
SMOA["SiliconManagerOnlyAttribute"]
end
subgraph "Common Tools"
SysTool["SystemTool"]
MemTool["MemoryTool"]
end
subgraph "PluginDemo"
MinPlugin["MinimalPlugin"]
SafeIO["SafeSystemIO Plugin"]
end
SysTool --> ITool
MemTool --> ITool
TM --> ITool
TM --> ToolDef
TM --> TAA
TM --> TSA
TM --> COA
TM --> SMOA
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ToolActionAttribute.cs:1-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L1-L49)
- [ToolScenarioAttribute.cs:1-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L1-L38)
- [ChatOnlyAttribute.cs:1-20](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L1-L20)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [MemoryTool.cs:1-241](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L1-L241)
- [PluginDemo 01-MinimalPlugin Plugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [PluginDemo 04-SafeSystemIO Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [MemoryTool.cs:1-241](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L1-L241)
- [PluginDemo 01-MinimalPlugin Plugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [PluginDemo 04-SafeSystemIO Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)

## Core Components
- ITool: Defines Name, Description, GetDisplayName, GetParameterSchema, and Execute. Parameter schema must be a JSON Schema object with top-level type "object".
- ToolResult: Represents success or failure with message and optional structured data.
- ToolDefinition: Serializable description used when exposing tools to AI requests.
- ToolManager: Registers tools, scans assemblies, filters by scenarios and actions, converts parameters, enforces permissions, executes tools, and records outcomes.
- Attributes:
  - ToolActionAttribute: Declares allowed actions for a tool; used to filter enum values and enforce runtime permissions.
  - ToolScenarioAttribute: Filters tools by scenario flags (Chat, Task, Timer, MemoryCompression, Project).
  - ChatOnlyAttribute: Marks a tool as chat-only.
  - SiliconManagerOnlyAttribute: Restricts tool availability to curator beings.

Best practices:
- Always return ToolResult.Successful or ToolResult.Failed from Execute.
- Validate required parameters early and return clear messages.
- Use JSON Schema to describe parameters precisely; include enums where applicable.
- Apply ToolActionAttribute to enable fine-grained permissions.
- Use ToolScenarioAttribute to limit tool visibility to relevant contexts.

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ToolActionAttribute.cs:1-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L1-L49)
- [ToolScenarioAttribute.cs:1-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L1-L38)
- [ChatOnlyAttribute.cs:1-20](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L1-L20)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)

## Architecture Overview
The lifecycle of a tool call:
- Registration: ToolManager registers tools via reflection or manual registration, capturing attributes and metadata.
- Definition exposure: ToolManager builds ToolDefinition lists, optionally filtered by scenario and action permissions.
- Execution: ToolManager.ExecuteTool resolves the tool, performs action-level permission checks, converts parameters, invokes ITool.Execute, and returns ToolResult.

```mermaid
sequenceDiagram
participant Client as "Caller"
participant TM as "ToolManager"
participant Tool as "ITool Implementation"
participant Perm as "Permissions"
Client->>TM : "GetToolDefinitions(scenario, beingId, permissions)"
TM->>Perm : "Filter actions based on config"
Perm-->>TM : "Filtered action enums"
TM-->>Client : "List of ToolDefinition"
Client->>TM : "ExecuteTool(name, parameters, being, projectId)"
TM->>TM : "ConvertParameters(JsonElement -> native)"
TM->>Perm : "IsActionAllowed(toolName, action, effectivePermissions)"
Perm-->>TM : "Allow/Deny"
alt Allowed
TM->>Tool : "Execute(callerId, parameters)"
Tool-->>TM : "ToolResult"
TM-->>Client : "ToolResult"
else Denied
TM-->>Client : "ToolResult.Failed(denied)"
end
```

**Diagram sources**
- [ToolManager.cs:241-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L241-L593)
- [ToolActionPermissionConfig.cs:1-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L1-L111)
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)

## Detailed Component Analysis

### Implementing ITool Step-by-Step
- Create a class that implements ITool.
- Provide Name and Description.
- Implement GetDisplayName to support localization.
- Implement GetParameterSchema returning a JSON Schema object with top-level type "object", properties, and required fields.
- Implement Execute to validate parameters, perform work, and return ToolResult.

Example patterns:
- Action-based dispatch using an "action" string parameter with an enum in the schema.
- Optional parameters with defaults and validation.
- Returning structured data in ToolResult.Data when appropriate.

**Section sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [SystemTool.cs:25-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L99)
- [MemoryTool.cs:23-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L134)

### Parameter Schema with JSON Schema
- Top-level must be an object with "type": "object".
- Define "properties" describing each parameter with type, description, and constraints (e.g., enum).
- List required fields in "required".
- For action-based tools, define an "action" property with an enum matching declared actions.

Examples:
- SystemTool defines multiple actions and parameters like pattern and limit.
- MemoryTool defines actions add/recent/query/stats with corresponding parameters.

**Section sources**
- [SystemTool.cs:47-78](file://src/SiliconLife.Common/Tools/SystemTool.cs#L47-L78)
- [MemoryTool.cs:48-104](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L48-L104)

### Result Formatting with ToolResult
- Use ToolResult.Successful(message, data?) for successful outcomes.
- Use ToolResult.Failed(message) for errors.
- Keep messages concise and informative; use Data for structured outputs when needed.

**Section sources**
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [SystemTool.cs:101-170](file://src/SiliconLife.Common/Tools/SystemTool.cs#L101-L170)
- [MemoryTool.cs:136-223](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L136-L223)

### Tool Attributes: Permissions and Scenarios
- ToolActionAttribute: Declare actions supported by the tool. ToolManager uses this to filter action enums and enforce runtime permissions.
- ToolScenarioAttribute: Filter tools by scenario flags (Chat, Task, Timer, MemoryCompression, Project).
- ChatOnlyAttribute: Limit tool usage to chat context.
- SiliconManagerOnlyAttribute: Restrict tool to curator beings.

Usage examples:
- SystemTool declares actions and scenarios.
- MemoryTool declares actions and applies All scenarios.

**Section sources**
- [ToolActionAttribute.cs:1-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L1-L49)
- [ToolScenarioAttribute.cs:1-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L1-L38)
- [ChatOnlyAttribute.cs:1-20](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L1-L20)
- [SiliconManagerOnlyAttribute.cs:1-24](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L1-L24)
- [SystemTool.cs:25-27](file://src/SiliconLife.Common/Tools/SystemTool.cs#L25-L27)
- [MemoryTool.cs:23-25](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L23-L25)

### Permission Filtering and Enforcement
- ToolActionPermissionConfig stores disabled actions per tool for a being.
- ToolManager.GetToolDefinitions filters action enums based on permissions.
- ToolManager.ExecuteTool merges global and project-level permissions and validates action allowance at runtime.

```mermaid
flowchart TD
Start(["Start"]) --> LoadCfg["Load ToolActionPermissionConfig"]
LoadCfg --> CheckDisabled{"Any disabled actions?"}
CheckDisabled --> |No| ReturnAll["Return full action enum"]
CheckDisabled --> |Yes| FilterEnum["Filter 'action' enum by disabled set"]
FilterEnum --> AllDisabled{"All actions disabled?"}
AllDisabled --> |Yes| SkipTool["Skip tool definition"]
AllDisabled --> |No| ReturnFiltered["Return filtered action enum"]
ReturnAll --> End(["End"])
ReturnFiltered --> End
SkipTool --> End
```

**Diagram sources**
- [ToolManager.cs:321-463](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L463)
- [ToolActionPermissionConfig.cs:1-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L1-L111)

**Section sources**
- [ToolManager.cs:321-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L593)
- [ToolActionPermissionConfig.cs:1-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L1-L111)

### Integration with External Systems
- SystemTool demonstrates invoking system commands via CommandLineExecutor and parsing output safely.
- MemoryTool integrates with being memory services through ServiceLocator.

Best practices:
- Use executors or service abstractions rather than direct OS calls.
- Handle cross-platform differences gracefully.
- Limit output size and provide pagination hints.

**Section sources**
- [SystemTool.cs:101-170](file://src/SiliconLife.Common/Tools/SystemTool.cs#L101-L170)
- [MemoryTool.cs:225-236](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L225-L236)

### Asynchronous Operations
- While ITool.Execute is synchronous, long-running tasks should:
  - Offload work to background processes or executors.
  - Return promptly with status updates if possible.
  - Avoid blocking the caller thread.

Note: Ensure any async work does not block the main loop; consider task queues or executor pipelines.

[No sources needed since this section provides general guidance]

### Error Handling Strategies
- Validate all inputs early and return ToolResult.Failed with descriptive messages.
- Catch exceptions within tool logic and convert to failed results.
- Log errors centrally via ToolManager’s logging.

**Section sources**
- [SystemTool.cs:80-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L80-L99)
- [MemoryTool.cs:119-134](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L119-L134)
- [ToolManager.cs:574-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L574-L593)

### Testing Strategies
- Unit test tool schemas: ensure required fields and enums match declared actions.
- Mock external dependencies (executors, services) to isolate tool logic.
- Test permission filtering: verify action enums are filtered correctly for different configs.
- Simulate failures: invalid parameters, missing resources, and network timeouts.

[No sources needed since this section provides general guidance]

### Debugging Techniques
- Enable debug logs around tool registration and execution.
- Inspect ToolDefinition outputs to confirm schema correctness.
- Verify ToolActionAttribute declarations align with schema enums.
- Use ToolManager.GetDeclaredActions and GetAllDeclaredActions to audit permissions.

**Section sources**
- [ToolManager.cs:486-504](file://src/SiliconLife.Core/Tools/ToolManager.cs#L486-L504)

### Performance Optimization Considerations
- Keep parameter conversion efficient; avoid deep cloning unless necessary.
- Cache tool definitions when feasible and refresh only on changes.
- Limit output sizes and use streaming where possible.
- Prefer lightweight executors and batch operations.

**Section sources**
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)

## Dependency Analysis
Relationships between core components:
- ToolManager depends on ITool implementations and attributes to manage discovery and execution.
- ToolActionAttribute and ToolScenarioAttribute influence ToolManager behavior.
- Built-in tools implement ITool and demonstrate attribute usage.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary~string, object~
+Execute(callerId, parameters) ToolResult
}
class ToolResult {
+bool Success
+string Message
+object Data
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string, object~ Parameters
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+GetToolDefinitions(...)
+ExecuteTool(name, parameters, being, projectId) ToolResult
+IsActionAllowed(toolName, actionName, permissions) bool
}
class ToolActionAttribute {
+string[] Actions
}
class ToolScenarioAttribute {
+ToolScenarioFlag Scenarios
}
class SystemTool
class MemoryTool
SystemTool ..|> ITool
MemoryTool ..|> ITool
ToolManager --> ITool : "uses"
ToolManager --> ToolDefinition : "creates"
ToolManager --> ToolActionAttribute : "reads"
ToolManager --> ToolScenarioAttribute : "reads"
```

**Diagram sources**
- [ITool.cs:1-53](file://src/SiliconLife.Core/Tools/ITool.cs#L1-L53)
- [ToolResult.cs:1-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L1-L59)
- [ToolDefinition.cs:1-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L1-L47)
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [ToolActionAttribute.cs:1-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L1-L49)
- [ToolScenarioAttribute.cs:1-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L1-L38)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [MemoryTool.cs:1-241](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L1-L241)

**Section sources**
- [ToolManager.cs:1-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L1-L741)
- [SystemTool.cs:1-403](file://src/SiliconLife.Common/Tools/SystemTool.cs#L1-L403)
- [MemoryTool.cs:1-241](file://src/SiliconLife.Common/Tools/MemoryTool.cs#L1-L241)

## Performance Considerations
- Parameter conversion overhead: ToolManager recursively converts JsonElement values to native types; keep payloads small.
- Logging volume: Excessive debug logs can impact throughput; use targeted logging levels.
- Output sizing: Large outputs should be truncated or paginated to reduce serialization costs.
- Executor usage: Prefer bounded-time executors and avoid blocking calls.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid parameter schema: Ensure top-level type is "object" and required fields are listed.
- Action mismatch: Confirm ToolActionAttribute actions match schema enum values.
- Permission denied: Verify ToolActionPermissionConfig and effective permissions for the being/project.
- Execution errors: Inspect ToolResult.Failed messages and logs; validate input parameters.

Diagnostic steps:
- Call GetToolDefinitions with scenario and permissions to inspect filtered schemas.
- Use IsActionAllowed to check specific action allowances.
- Review ToolManager logs for registration and execution details.

**Section sources**
- [ToolManager.cs:241-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L241-L593)
- [ToolActionPermissionConfig.cs:1-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L1-L111)

## Conclusion
Developing custom tools involves implementing ITool with precise JSON Schema parameters, returning well-formed ToolResult instances, and leveraging attributes for permissions and scenario filtering. Follow best practices for validation, error handling, and performance. Use the provided examples as templates for robust, secure, and maintainable tool implementations.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example References
- Minimal plugin structure and lifecycle: see PluginDemo 01-MinimalPlugin.
- Safe in-memory IO patterns: see PluginDemo 04-SafeSystemIO.

**Section sources**
- [PluginDemo 01-MinimalPlugin Plugin.cs:1-70](file://PluginDemo/01-MinimalPlugin/Plugin.cs#L1-L70)
- [PluginDemo 04-SafeSystemIO Plugin.cs:1-118](file://PluginDemo/04-SafeSystemIO/Plugin.cs#L1-L118)
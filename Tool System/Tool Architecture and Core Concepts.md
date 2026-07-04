# Tool Architecture and Core Concepts

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains the tool architecture and core concepts for invoking capabilities from AI agents. It covers the ITool interface design, ToolManager orchestration, reflection-based discovery, ToolDefinition structure, parameter validation via JSON Schema, result formatting with ToolResult, error handling patterns, metadata and localization through GetDisplayName, and integration with the permission system (including action-level filtering). Concrete examples demonstrate how tools are discovered, registered, and invoked by silicon beings.

## Project Structure
The tooling subsystem is centered in the Core project under Tools, with concrete tool implementations provided in Common. The following diagram maps key files to their roles:

```mermaid
graph TB
subgraph "Core"
A["ITool.cs"]
B["ToolManager.cs"]
C["ToolDefinition.cs"]
D["ToolResult.cs"]
E["ToolCall.cs"]
F["ToolActionAttribute.cs"]
G["ToolScenarioAttribute.cs"]
H["ChatOnlyAttribute.cs"]
I["SiliconManagerOnlyAttribute.cs"]
J["ToolActionPermissionConfig.cs"]
K["ToolActionPermissionHelper.cs"]
L["Language.cs"]
end
subgraph "Common Tools"
X["ChatTool.cs"]
Y["DiskTool.cs"]
end
A --> B
B --> C
B --> D
B --> E
B --> F
B --> G
B --> H
B --> I
B --> J
B --> K
A --> L
X --> A
Y --> A
X --> L
Y --> L
```

**Diagram sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

## Core Components
- ITool: Defines the contract for all tools, including Name, Description, localized display name, JSON Schema for parameters, and Execute method.
- ToolManager: Orchestrates discovery, registration, definition generation, permission-aware filtering, and execution of tools.
- ToolDefinition: Lightweight descriptor used when exposing tool schemas to AI requests.
- ToolResult: Standardized success/failure envelope for tool outputs.
- ToolCall: Represents a tool call payload from AI responses.
- Attributes: ToolActionAttribute, ToolScenarioAttribute, ChatOnlyAttribute, SiliconManagerOnlyAttribute control behavior and permissions.
- Permission model: ToolActionPermissionConfig and ToolActionPermissionHelper manage per-being and project-scoped action restrictions.
- Localization: Language enum and GetDisplayName support localized UI names.

Key responsibilities:
- Reflection-based scanning and instantiation of ITool implementations.
- Building and filtering ToolDefinition lists based on scenario and permissions.
- Parameter conversion from JSON elements to native types before invocation.
- Action-level permission checks at runtime using merged global and project permissions.
- Error handling and memory recording of tool executions.

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)

## Architecture Overview
The lifecycle spans discovery, registration, schema exposure, permission filtering, execution, and result handling.

```mermaid
sequenceDiagram
participant Host as "Host"
participant TM as "ToolManager"
participant PL as "PluginLoader"
participant T as "ITool Implementation"
participant Perm as "ToolActionPermissionHelper"
participant Mem as "Being Memory"
Host->>TM : ScanAssembly / ScanAllPluginAssemblies()
TM->>PL : Resolve loaded plugin assemblies
TM->>TM : Reflection over types implementing ITool
TM->>T : Activator.CreateInstance(type)
TM->>TM : RegisterTool(tool)
Note over TM : Extract attributes<br/>ToolScenario, ToolAction, ChatOnly, SiliconManagerOnly
Host->>TM : GetToolDefinitions(scenario, beingId, permissions)
TM->>Perm : GetEffectivePermissions(being, projectId)
TM->>T : GetParameterSchema()
TM->>TM : FilterActionEnum(schema, actions, permissions)
TM-->>Host : List<ToolDefinition>
Host->>TM : ExecuteTool(name, params, being, projectId)
TM->>Perm : GetEffectivePermissions(being, projectId)
TM->>TM : ConvertParameters(params)
TM->>T : Execute(callerId, convertedParams)
T-->>TM : ToolResult
TM->>Mem : RecordToolExecutionToMemory(...)
TM-->>Host : ToolResult
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

## Detailed Component Analysis

### ITool Interface Design
- Purpose: Define a uniform contract for discoverable, executable tools.
- Key members:
  - Name: Unique identifier used as function name in AI requests.
  - Description: Human-readable description for AI context.
  - GetDisplayName(Language): Localized display name for UI or logs.
  - GetParameterSchema(): Returns a JSON Schema describing parameters; top-level must be an object.
  - Execute(Guid callerId, Dictionary<string, object> parameters): Executes the tool logic and returns ToolResult.

Implementation notes:
- Tools should return structured ToolResult.Successful or ToolResult.Failed messages.
- Parameter schemas drive AI argument generation and validation expectations.

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)

### ToolManager Orchestration
Responsibilities:
- Registration: RegisterTool adds tool instances and extracts attribute metadata (scenario flags, declared actions, chat-only flag).
- Discovery:
  - ScanAssembly: Reflects over a single assembly for ITool implementations, honoring curator-only filtering.
  - ScanAssemblyAll: Discovers all ITool implementations regardless of curator-only marking.
  - ScanAllPluginAssemblies / ScanAllPluginAssembliesAll: Uses ServiceLocator to find PluginLoader and scans each plugin’s assembly.
- Definition generation:
  - GetToolDefinitions variants produce ToolDefinition lists filtered by scenario and/or required names.
  - Permission-aware variants filter the “action” enum in schemas based on ToolActionPermissionConfig.
- Execution:
  - ExecuteTool resolves the tool, merges effective permissions (global + project), converts parameters, validates action permissions, invokes ITool.Execute, records execution to memory, and handles exceptions.

Key behaviors:
- Curator-only filtering via SiliconManagerOnlyAttribute during scanning.
- Action-level filtering via ToolActionAttribute and ToolActionPermissionConfig.
- Parameter conversion from JsonElement to native .NET types to avoid type mismatches.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Reflection-Based Discovery Mechanisms
- Type selection: Non-abstract, non-interface types assignable to ITool.
- Instantiation: Activator.CreateInstance with parameterless constructor requirement.
- Filtering:
  - If curatorOnly=true, only types marked with SiliconManagerOnlyAttribute are included.
  - If curatorOnly=false, only types without SiliconManagerOnlyAttribute are included.
- Logging: Warnings for failed instantiations; info logs for counts.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)

### ToolDefinition Structure
- Fields: Name, Description, Parameters (JSON Schema dictionary).
- Usage: Returned by ToolManager.GetToolDefinitions to describe available functions to AI clients.

**Section sources**
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Parameter Validation Using JSON Schema
- Schemas are dictionaries representing JSON Schema objects with type=object and properties.
- Tools define required fields and enums (e.g., action values).
- ToolManager converts incoming parameters from JsonElement to native types before calling ITool.Execute.
- Tools perform additional runtime validation and return ToolResult.Failed with descriptive messages when inputs are invalid.

Example patterns:
- Enum constraints for action and chat_type.
- Required fields enforced both in schema and in tool logic.

**Section sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Result Formatting with ToolResult
- Success path: ToolResult.Successful(message, data?)
- Failure path: ToolResult.Failed(message)
- ToolManager wraps execution results and records them to memory for traceability.

**Section sources**
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Error Handling Patterns
- Missing tool: Returns ToolResult.Failed with clear message.
- Action denied: Returns ToolResult.Failed indicating not allowed for the being.
- Exceptions: Caught, logged, recorded to memory, and returned as ToolResult.Failed with sanitized message.
- Memory recording: Adds concise entries for successful runs and errors.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Tool Metadata and Scenarios
- ToolScenarioAttribute: Declares scenarios (Chat, Task, Timer, MemoryCompression, Project) to scope availability.
- ChatOnlyAttribute: Marks tools restricted to chat contexts.
- SiliconManagerOnlyAttribute: Restricts tools to curator-only beings during discovery.

**Section sources**
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Permission System Integration
- ToolActionAttribute: Declares allowed action names for a tool.
- ToolActionPermissionConfig: Blacklist-style configuration mapping tool names to disabled actions.
- ToolActionPermissionHelper: Merges global and project-level configs into effective permissions.
- ToolManager:
  - Filters “action” enum in schemas based on disabled actions.
  - Skips tools entirely if all declared actions are disabled for a being.
  - Validates action at runtime using effective permissions.

```mermaid
flowchart TD
Start(["GetToolDefinitions(scenario, beingId, permissions)"]) --> LoadSchema["Load tool schema"]
LoadSchema --> HasActions{"Has ToolActionAttribute?"}
HasActions -- No --> Include["Include tool as-is"]
HasActions -- Yes --> Disabled["Compute disabled actions"]
Disabled --> AllDisabled{"All declared actions disabled?"}
AllDisabled -- Yes --> Skip["Skip tool definition"]
AllDisabled -- No --> FilterEnum["Filter 'action' enum in schema"]
FilterEnum --> Include
Include --> End(["Return definitions"])
Skip --> End
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Localization Support via GetDisplayName
- Tools implement GetDisplayName(Language) to provide localized names.
- Typical pattern: Use LocalizationManager to resolve a DefaultLocalizationBase and delegate to its GetToolDisplayName(Name).
- Language enum provides supported locales.

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

### Concrete Examples: Discovery, Registration, Invocation

#### Example 1: Discover and register tools from a plugin assembly
- Call ToolManager.ScanAllPluginAssemblies() to scan all loaded plugins.
- Internally, ToolManager uses ServiceLocator to obtain PluginLoader and iterates plugin assemblies.
- For each ITool implementation found, it instantiates and registers the tool, capturing attributes.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

#### Example 2: Build tool definitions for an AI request
- Call ToolManager.GetToolDefinitions(scenario, beingId, permissions) to get filtered definitions.
- ToolManager builds ToolDefinition objects from ITool.Name, Description, and GetParameterSchema().
- If ToolActionAttribute is present, the “action” enum is filtered based on ToolActionPermissionConfig.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)

#### Example 3: Invoke a tool by an AI agent
- AI sends a ToolCall with Name and Arguments.
- Host calls ToolManager.ExecuteTool(name, arguments, being, projectId).
- ToolManager:
  - Resolves the tool instance.
  - Computes effective permissions (global + project).
  - Converts parameters from JsonElement to native types.
  - Validates action permissions and denies if necessary.
  - Invokes ITool.Execute and records execution to memory.
  - Returns ToolResult.

**Section sources**
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

#### Example 4: Implementing a new tool
- Create a class implementing ITool.
- Add attributes:
  - [ToolScenario(...)] to declare applicable scenarios.
  - [ToolAction(...)] to enumerate allowed actions.
  - Optionally [ChatOnly] or [SiliconManagerOnly].
- Implement:
  - Name and Description.
  - GetDisplayName(Language) using LocalizationManager.
  - GetParameterSchema() returning a JSON Schema object with properties and required fields.
  - Execute(Guid, Dictionary<string, object>) performing validation and returning ToolResult.

Concrete references:
- ChatTool demonstrates send/mark_read actions, chat_type validation, and localized display name.
- DiskTool demonstrates many file operations, text-file checks, and executor usage.

**Section sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)

## Dependency Analysis
High-level dependencies among core components:

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary~string,object~
+Execute(callerId, parameters) ToolResult
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+ScanAllPluginAssemblies() int
+ScanAllPluginAssembliesAll() int
+GetToolDefinitions(...) ToolDefinition[]
+ExecuteTool(name, parameters, being, projectId) ToolResult
}
class ToolDefinition {
+string Name
+string Description
+Dictionary~string,object~ Parameters
}
class ToolResult {
+bool Success
+string Message
+object Data
}
class ToolActionAttribute {
+string[] Actions
}
class ToolScenarioAttribute {
+ToolScenarioFlag Scenarios
}
class ChatOnlyAttribute
class SiliconManagerOnlyAttribute
class ToolActionPermissionConfig {
+Dictionary~string,HashSet~string~~ DisabledActions
+IsActionAllowed(toolName, actionName) bool
+DisableAction(toolName, actionName) void
+EnableAction(toolName, actionName) void
}
class ToolActionPermissionHelper {
+MergePermissions(global, project) ToolActionPermissionConfig
+GetEffectivePermissions(being, projectId) ToolActionPermissionConfig
}
class Language
ITool <|.. ChatTool
ITool <|.. DiskTool
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "creates"
ToolManager --> ToolActionPermissionHelper : "uses"
ToolManager --> ToolActionPermissionConfig : "filters"
ToolManager --> ToolActionAttribute : "reads"
ToolManager --> ToolScenarioAttribute : "reads"
ToolManager --> ChatOnlyAttribute : "reads"
ToolManager --> SiliconManagerOnlyAttribute : "reads"
ITool --> Language : "localization"
```

**Diagram sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [Language.cs](file://src/SiliconLife.Core/Localization/Language.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)

## Performance Considerations
- Reflection overhead: Discovery occurs once per host startup or plugin load; cache results where possible.
- Schema building: GetToolDefinitions may iterate all tools; consider caching definitions per scenario and permission set.
- Parameter conversion: Recursive conversion from JsonElement can be costly for large payloads; ensure minimal unnecessary nesting.
- Permission merging: MergePermissions computes unions; reuse effective permissions across multiple tool calls within the same context.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure the tool is registered and the name matches exactly. Check logs for warnings about missing tools.
- Action denied: Verify ToolActionAttribute declarations and ToolActionPermissionConfig. Confirm that effective permissions allow the requested action.
- Invalid parameters: Validate against the tool’s JSON Schema. Ensure required fields are present and enums match declared values.
- Type mismatch errors: ToolManager converts JsonElement to native types; confirm that your schema aligns with expected types (strings, integers, booleans, arrays, objects).
- Curator-only tools: If a tool is marked SiliconManagerOnlyAttribute, it will only appear for curator beings.

Relevant code paths:
- Tool resolution and logging: ToolManager.ExecuteTool
- Action filtering and skipping: ToolManager.FilterActionEnum and related methods
- Permission merging: ToolActionPermissionHelper.MergePermissions and GetEffectivePermissions

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)

## Conclusion
The tool system provides a robust, extensible framework for exposing capabilities to AI agents. Through ITool, ToolManager, and rich attribute-driven metadata, tools are easily discoverable, configurable, and secure. JSON Schema-based parameter descriptions enable precise AI interactions, while ToolResult standardizes outcomes. The permission system ensures fine-grained control over actions, with effective permissions computed from global and project scopes. Following the patterns demonstrated by ChatTool and DiskTool will help you build reliable, localized, and well-performing tools.
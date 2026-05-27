# Tool Registration & Management

<cite>
**Referenced Files in This Document**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ITypeRegistry.cs](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs)
- [TypeRegistry.cs](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs)
- [IObjectFactory.cs](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs)
- [ObjectFactory.cs](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs)
- [Plugin.cs](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs)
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
This document explains how tools are registered and managed within plugins, focusing on:
- The TypeRegistry pattern for controlled type discovery and registration
- The RegisterTool method and tool metadata specification
- ObjectFactory usage for creating tool instances with dependency injection
- Tool definition schemas, parameter validation, and return value handling
- ToolActionAttribute and ToolScenarioAttribute for categorization and permission mapping
- Examples of registering custom tools, handling execution permissions, and integrating with the ToolManager system
- Tool lifecycle management and cleanup procedures

## Project Structure
The tool system spans core interfaces and implementations, plugin integration points, and demo plugins that illustrate usage patterns:
- Core tool abstractions and manager: ITool, ToolManager, ToolDefinition, ToolResult
- Permission and categorization attributes: ToolActionAttribute, ToolScenarioAttribute
- Plugin integration: ITypeRegistry, TypeRegistry, IObjectFactory, ObjectFactory
- Demo plugin showcasing TypeRegistry usage

```mermaid
graph TB
subgraph "Core Tools"
IT["ITool"]
TM["ToolManager"]
TD["ToolDefinition"]
TR["ToolResult"]
TA["ToolActionAttribute"]
TS["ToolScenarioAttribute"]
TP["ToolActionPermissionConfig"]
end
subgraph "Plugin Integration"
IR["ITypeRegistry"]
R["TypeRegistry"]
IOF["IObjectFactory"]
OF["ObjectFactory"]
end
subgraph "Demo Plugin"
PL["TypeRegistryUsagePlugin"]
end
IT --> TM
TD --> TM
TR --> TM
TA --> TM
TS --> TM
TP --> TM
IR --> R
IOF --> OF
PL --> IR
PL --> R
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [ToolScenarioAttribute.cs:16-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L38)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)

## Core Components
- ITool defines the contract for tools: identity (Name, Description), localization (GetDisplayName), parameter schema (GetParameterSchema), and execution (Execute).
- ToolManager orchestrates tool discovery, registration, permission filtering, execution, and memory logging.
- ToolDefinition encapsulates tool metadata and JSON Schema parameters for AI consumption.
- ToolResult standardizes success/failure messaging and optional structured data.
- ToolActionAttribute and ToolScenarioAttribute annotate tools for action-level permissions and scenario visibility.
- ToolActionPermissionConfig stores per-being disabled actions per tool and exposes helpers to query allowance.
- ITypeRegistry and TypeRegistry provide a controlled, thread-safe mechanism for plugins to register and discover types.
- IObjectFactory and ObjectFactory provide a controlled, thread-safe mechanism for plugins to register and invoke factory delegates to create instances.

**Section sources**
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [ToolScenarioAttribute.cs:16-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L38)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

## Architecture Overview
The tool system integrates plugin-controlled type discovery and instantiation with a central ToolManager that:
- Discovers tools via reflection or explicit registration
- Applies scenario and action-level permission filters
- Validates runtime permissions before execution
- Normalizes parameter types from JSON to native types
- Records execution outcomes to the being’s memory

```mermaid
sequenceDiagram
participant Host as "Host"
participant Plugin as "Plugin"
participant Registry as "ITypeRegistry/TypeRegistry"
participant Factory as "IObjectFactory/ObjectFactory"
participant Manager as "ToolManager"
participant Tool as "ITool"
Host->>Plugin : Initialize
Plugin->>Registry : RegisterType(...) / RegisterFromAssembly(...)
Plugin->>Factory : RegisterFactory(...) / RegisterAutoFactory(...)
Host->>Manager : ScanAssembly(...) or ScanAllPluginAssemblies(...)
Manager->>Manager : RegisterTool(tool)
Host->>Manager : ExecuteTool(name, parameters, being, projectId)
Manager->>Manager : Permission checks (scenario + action)
Manager->>Tool : Execute(callerId, convertedParams)
Tool-->>Manager : ToolResult
Manager->>Manager : Record to memory
Manager-->>Host : ToolResult
```

**Diagram sources**
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

## Detailed Component Analysis

### ToolManager: Discovery, Registration, Permissions, Execution
Key responsibilities:
- RegisterTool: Adds tool instances, captures ToolScenarioAttribute and ToolActionAttribute metadata, and tracks chat-only tools.
- ScanAssembly and ScanAssemblyAll: Reflection-based discovery of ITool implementations with curator-only filtering.
- GetToolDefinitions: Produces tool definitions with optional scenario filtering and action enum filtering based on ToolActionPermissionConfig.
- ExecuteTool: Validates tool existence, performs runtime permission checks (including merged project-level permissions), converts parameters, executes the tool, records outcomes, and returns ToolResult.
- Parameter conversion: Converts System.Text.Json JsonElement values to native .NET types for tool consumption.
- Memory logging: Records successful and failed executions to the being’s memory.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+ScanAllPluginAssemblies() int
+ScanAllPluginAssembliesAll() int
+GetToolDefinitions() ToolDefinition[]
+GetToolDefinitions(requiredToolNames) ToolDefinition[]
+GetToolDefinitions(scenario) ToolDefinition[]
+GetToolDefinitions(scenario, beingId, permissions) ToolDefinition[]
+GetToolDefinitions(requiredToolNames, beingId, permissions) ToolDefinition[]
+IsActionAllowed(toolName, actionName, permissions) bool
+GetDeclaredActions(toolName) string[]
+GetAllDeclaredActions() Dictionary~string,string[]~
+IsChatOnlyTool(toolName) bool
+ExecuteTool(name, parameters, being, projectId) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
}
class ITool {
+string Name
+string Description
+GetDisplayName(language) string
+GetParameterSchema() Dictionary~string,object~
+Execute(callerId, parameters) ToolResult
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
+Successful(message, data) ToolResult
+Failed(message) ToolResult
}
ToolManager --> ITool : "registers and executes"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "returns"
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITool.cs:20-53](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L53)
- [ToolDefinition.cs:20-47](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L47)
- [ToolResult.cs:19-59](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L59)

**Section sources**
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### TypeRegistry Pattern: Controlled Type Discovery
- ITypeRegistry provides a controlled surface for type registration and lookup, replacing unsafe AppDomain scanning.
- TypeRegistry implements thread-safe registration and lookup, including support for generic type names.
- Plugins register types in IPlugin.OnLoad and later discover them via ITypeRegistry.FindSubtypesOf or FindImplementationsOf.

```mermaid
classDiagram
class ITypeRegistry {
+RegisterType(type)
+RegisterTypes(types)
+RegisterFromAssembly(assembly, baseType)
+FindType(fullName) Type
+FindSubtypesOf(baseType) IEnumerable~Type~
+FindImplementationsOf(interfaceType) IEnumerable~Type~
}
class TypeRegistry {
-Dictionary~string,Type~ _typesByName
-Type[] _allTypes
+RegisterType(type)
+RegisterTypes(types)
+RegisterFromAssembly(assembly, baseType)
+FindType(fullName) Type
+FindSubtypesOf(baseType) IEnumerable~Type~
+FindImplementationsOf(interfaceType) IEnumerable~Type~
}
ITypeRegistry <|.. TypeRegistry
```

**Diagram sources**
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)

**Section sources**
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)

### ObjectFactory: Controlled Instance Creation
- IObjectFactory provides a controlled surface for creating instances, preventing arbitrary Activator.CreateInstance usage.
- ObjectFactory registers factory delegates (manual or auto-derived) and creates instances safely, with fallbacks and logging.

```mermaid
classDiagram
class IObjectFactory {
+RegisterFactory(type, factory)
+RegisterFactory~T~(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args) object
+CreateInstance~T~(args) T
+IsRegistered(type) bool
}
class ObjectFactory {
-Dictionary~Type,Func~object[],object~~ _factories
+RegisterFactory(type, factory)
+RegisterFactory~T~(factory)
+RegisterAutoFactory(type)
+RegisterAutoFactoryFromAssembly(assembly, baseType)
+CreateInstance(type, args) object
+CreateInstance~T~(args) T
+IsRegistered(type) bool
}
IObjectFactory <|.. ObjectFactory
```

**Diagram sources**
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

**Section sources**
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

### Tool Metadata, Schemas, and Validation
- ITool.GetParameterSchema must return a JSON Schema with top-level "type": "object". ToolManager uses this schema to:
  - Filter action enums based on ToolActionPermissionConfig
  - Validate action values at runtime
  - Normalize parameters from JSON to native types
- ToolActionAttribute declares the set of supported actions for a tool; ToolManager filters schemas and enforces runtime checks.
- ToolScenarioAttribute declares the scenarios where a tool is applicable; ToolManager filters definitions by scenario flags.

```mermaid
flowchart TD
Start(["GetToolDefinitions"]) --> FilterByScenario["Filter by ToolScenarioFlag"]
FilterByScenario --> HasActions{"Tool has ToolActionAttribute?"}
HasActions --> |No| ReturnDefs["Return definitions with original schema"]
HasActions --> |Yes| FilterEnum["Filter 'action' enum by ToolActionPermissionConfig"]
FilterEnum --> AllDisabled{"All declared actions disabled?"}
AllDisabled --> |Yes| SkipTool["Skip tool (no visible actions)"]
AllDisabled --> |No| ReturnFiltered["Return definitions with filtered schema"]
ReturnDefs --> End(["Done"])
SkipTool --> End
ReturnFiltered --> End
```

**Diagram sources**
- [ToolManager.cs:291-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L291-L355)
- [ToolManager.cs:417-463](file://src/SiliconLife.Core/Tools/ToolManager.cs#L417-L463)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [ToolScenarioAttribute.cs:16-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L38)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)

**Section sources**
- [ITool.cs:39-43](file://src/SiliconLife.Core/Tools/ITool.cs#L39-L43)
- [ToolManager.cs:291-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L291-L355)
- [ToolManager.cs:417-463](file://src/SiliconLife.Core/Tools/ToolManager.cs#L417-L463)
- [ToolActionAttribute.cs:30-49](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L49)
- [ToolScenarioAttribute.cs:16-38](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L38)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)

### Tool Execution Permissions and Enforcement
- ToolActionPermissionConfig stores disabled actions per tool and exposes IsActionAllowed/IsActionDisabled helpers.
- ToolManager merges global and project-level permissions at runtime and:
  - Skips tools whose declared actions are all disabled
  - Denies invocation of disallowed actions
- Chat-only tools are tracked separately and can be filtered or treated specially by consumers.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant Perm as "ToolActionPermissionConfig"
participant Tool as "ITool"
Caller->>TM : ExecuteTool(name, parameters, being, projectId)
TM->>TM : Resolve effective permissions (global + project)
TM->>Perm : GetRestrictedToolNames()
TM->>TM : Check if all declared actions disabled
alt All actions disabled
TM-->>Caller : Failed result
else Action allowed
TM->>Tool : Execute(callerId, convertedParams)
Tool-->>TM : ToolResult
TM-->>Caller : ToolResult
end
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)

**Section sources**
- [ToolActionPermissionConfig.cs:27-111](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L111)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### Tool Lifecycle Management and Cleanup
- Registration: Tools are registered via RegisterTool or discovered via ScanAssembly/ScanAllPluginAssemblies.
- Execution: ToolManager handles parameter conversion, permission checks, execution, and memory logging.
- Cleanup: There is no explicit tool disposal hook in the current design. Plugins should manage any external resources within tool implementations. Memory recording occurs after execution.

**Section sources**
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

## Dependency Analysis
- ToolManager depends on ITool, ToolDefinition, ToolResult, ToolActionAttribute, ToolScenarioAttribute, and ToolActionPermissionConfig.
- TypeRegistry and ObjectFactory are consumed by plugins to register types and create instances safely.
- Demo plugin illustrates TypeRegistry usage for discovering tool subtypes.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
TM --> TD["ToolDefinition"]
TM --> TR["ToolResult"]
TM --> TA["ToolActionAttribute"]
TM --> TS["ToolScenarioAttribute"]
TM --> TP["ToolActionPermissionConfig"]
IR["ITypeRegistry"] --> R["TypeRegistry"]
IOF["IObjectFactory"] --> OF["ObjectFactory"]
PL["TypeRegistryUsagePlugin"] --> IR
PL --> R
```

**Diagram sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)

**Section sources**
- [ToolManager.cs:25-741](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L741)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)
- [Plugin.cs:52-107](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L52-L107)

## Performance Considerations
- Reflection-based scanning is O(N) over types in assemblies; consider caching and limiting scans to necessary assemblies.
- Parameter conversion avoids unnecessary allocations by cloning only the schema when filtering action enums.
- Thread-safety is ensured via locks around shared dictionaries; keep critical sections small and avoid heavy work inside locked regions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure RegisterTool or ScanAssembly was called and the tool name matches exactly.
- All actions disabled: Verify ToolActionPermissionConfig does not disable all declared actions for the tool.
- Permission denials: Confirm effective permissions (global + project) allow the requested action.
- Parameter type mismatches: Ensure tool schemas define correct types; ToolManager converts JsonElement values to native types.
- Memory recording failures: ToolManager logs warnings if memory recording fails; check memory provider availability.

**Section sources**
- [ToolManager.cs:537-541](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L541)
- [ToolManager.cs:554-571](file://src/SiliconLife.Core/Tools/ToolManager.cs#L554-L571)
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:714-717](file://src/SiliconLife.Core/Tools/ToolManager.cs#L714-L717)
- [ToolManager.cs:735-738](file://src/SiliconLife.Core/Tools/ToolManager.cs#L735-L738)

## Conclusion
The tool system provides a robust, secure, and extensible framework for plugin-driven tool registration and execution. By combining controlled type discovery (TypeRegistry), safe instance creation (ObjectFactory), and centralized tool management (ToolManager), it supports:
- Clear tool metadata and schemas
- Scenario-aware visibility and action-level permissions
- Safe, audited execution with memory logging
- Extensible patterns for custom tools and integrations

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Example: Registering Custom Tools Using TypeRegistry
- Implement tool types that derive from a common base (e.g., DemoTool).
- In OnLoad, obtain ITypeRegistry from ServiceLocator and register tool types.
- Optionally use RegisterFromAssembly to register all subtypes at once.
- In OnStart, query registered subtypes via FindSubtypesOf.

**Section sources**
- [Plugin.cs:69-96](file://PluginDemo/02-TypeRegistryUsage/Plugin.cs#L69-L96)
- [ITypeRegistry.cs:24-69](file://src/SiliconLife.Core/Plugins/ITypeRegistry.cs#L24-L69)
- [TypeRegistry.cs:21-133](file://src/SiliconLife.Core/Plugins/TypeRegistry.cs#L21-L133)

### Example: Creating Tool Instances with ObjectFactory
- In OnLoad, register factory delegates for tool types via RegisterFactory or RegisterAutoFactory.
- Use CreateInstance to construct tool instances with dependency injection.

**Section sources**
- [IObjectFactory.cs:25-86](file://src/SiliconLife.Core/Plugins/IObjectFactory.cs#L25-L86)
- [ObjectFactory.cs:22-151](file://src/SiliconLife.Core/Plugins/ObjectFactory.cs#L22-L151)

### Integrating with ToolManager
- After registering tools (via TypeRegistry/ObjectFactory), call ToolManager.ScanAssembly or ScanAllPluginAssemblies to discover and register tool instances.
- Use ToolManager.GetToolDefinitions to expose tools to AI with filtered schemas.
- Use ToolManager.ExecuteTool to run tools with runtime permission checks.

**Section sources**
- [ToolManager.cs:94-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L134)
- [ToolManager.cs:245-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
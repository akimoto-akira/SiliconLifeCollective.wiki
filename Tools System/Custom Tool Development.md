# Custom Tool Development

<cite>
**Referenced Files in This Document**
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
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [ProjectTool.cs](file://src/SiliconLife.Common/Tools/ProjectTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Common/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Common/Tools/TimerTool.cs)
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
This document explains how to develop custom tools for the Silicon Life ecosystem. It covers implementing the ITool interface, designing parameter schemas using JSON Schema, enforcing tool action attributes, handling execution logic, registering and deploying tools, validating parameters, formatting results, localizing tool names, optimizing performance, and applying security best practices.

## Project Structure
The tool framework resides in the core library and is consumed by common tool implementations. The key pieces are:
- Core interfaces and managers: ITool, ToolManager, ToolDefinition, ToolResult
- Attributes for tool behavior: ToolActionAttribute, ToolScenarioAttribute, ChatOnlyAttribute, SiliconManagerOnlyAttribute
- Permission model: ToolActionPermissionConfig, ToolActionPermissionHelper
- Example tools demonstrating patterns: ChatTool, DiskTool, SystemTool, ProjectTool, TaskTool, TimerTool

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TR["ToolResult.cs"]
TA["ToolActionAttribute.cs"]
TSA["ToolScenarioAttribute.cs"]
COA["ChatOnlyAttribute.cs"]
SMA["SiliconManagerOnlyAttribute.cs"]
TAPC["ToolActionPermissionConfig.cs"]
TAPH["ToolActionPermissionHelper.cs"]
end
subgraph "Common Tools"
CT["ChatTool.cs"]
DT["DiskTool.cs"]
ST["SystemTool.cs"]
PT["ProjectTool.cs"]
TT["TaskTool.cs"]
TiT["TimerTool.cs"]
end
ITool --> TM
TD --> TM
TR --> TM
TA --> TM
TSA --> TM
COA --> TM
SMA --> TM
TAPC --> TM
TAPH --> TM
CT --> ITool
DT --> ITool
ST --> ITool
PT --> ITool
TT --> ITool
TiT --> ITool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:31-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L31-L48)
- [ToolScenarioAttribute.cs:17-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L17-L37)
- [ChatOnlyAttribute.cs:17-19](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L17-L19)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolActionPermissionConfig.cs:27-110](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L110)
- [ToolActionPermissionHelper.cs:25-91](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L91)
- [ChatTool.cs:28-234](file://src/SiliconLife.Common/Tools/ChatTool.cs#L28-L234)
- [DiskTool.cs:27-479](file://src/SiliconLife.Common/Tools/DiskTool.cs#L27-L479)
- [SystemTool.cs:27-402](file://src/SiliconLife.Common/Tools/SystemTool.cs#L27-L402)
- [ProjectTool.cs:28-548](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L28-L548)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)

## Core Components
- ITool: Defines the contract for tools: Name, Description, GetDisplayName, GetParameterSchema, Execute.
- ToolManager: Central registry and orchestrator for tools. Handles registration, discovery, permission filtering, execution, and memory logging.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema.
- ToolResult: Standardized result container with Success, Message, and optional Data payload.
- Attributes: ToolActionAttribute, ToolScenarioAttribute, ChatOnlyAttribute, SiliconManagerOnlyAttribute.
- Permission Model: ToolActionPermissionConfig and ToolActionPermissionHelper for action-level controls.

Key responsibilities:
- Parameter schema generation using JSON Schema (top-level type: object).
- Action-level permission enforcement via ToolActionAttribute and ToolActionPermissionConfig.
- Scenario-aware tool exposure via ToolScenarioAttribute.
- Execution safety: parameter conversion, validation, and error wrapping.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:31-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L31-L48)
- [ToolScenarioAttribute.cs:17-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L17-L37)
- [ChatOnlyAttribute.cs:17-19](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L17-L19)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolActionPermissionConfig.cs:27-110](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L110)
- [ToolActionPermissionHelper.cs:25-91](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L91)

## Architecture Overview
The tool system is built around a reflection-driven discovery and permission-aware orchestration layer.

```mermaid
sequenceDiagram
participant Caller as "Caller (Silicon Being)"
participant TM as "ToolManager"
participant Tool as "ITool Implementation"
participant Perm as "ToolActionPermissionHelper"
Caller->>TM : ExecuteTool(name, parameters, being, projectId?)
TM->>TM : ConvertParameters(parameters)
alt ToolActionAttribute present and being has permissions
TM->>Perm : GetEffectivePermissions(being, projectId)
Perm-->>TM : merged config
TM->>TM : IsActionAllowed(name, action, effective)
end
TM->>Tool : Execute(callerId, convertedParams)
Tool-->>TM : ToolResult
TM->>TM : RecordToolExecutionToMemory(being, name, result)
TM-->>Caller : ToolResult
```

**Diagram sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolActionPermissionHelper.cs:76-90](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L76-L90)

## Detailed Component Analysis

### Implementing ITool
- Name: Unique tool identifier used as function name in AI requests.
- Description: Human-readable summary for tool discovery.
- GetDisplayName(language): Localized display name via localization manager.
- GetParameterSchema(): JSON Schema describing parameters. Top-level type must be "object".
- Execute(callerId, parameters): Core logic with validation, service invocation, and ToolResult construction.

Validation patterns observed in examples:
- Required parameter checks and typed parsing.
- Enum-based action selection with fallback defaults.
- Specialized validations per action (e.g., GUID parsing, file type checks).

Result formatting:
- Use ToolResult.Successful(message, data?) for success.
- Use ToolResult.Failed(message) for errors.
- Truncate large outputs where appropriate.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [DiskTool.cs:128-383](file://src/SiliconLife.Common/Tools/DiskTool.cs#L128-L383)
- [SystemTool.cs:80-99](file://src/SiliconLife.Common/Tools/SystemTool.cs#L80-L99)

### Tool Parameter Schemas (JSON Schema)
- Top-level type: object.
- Properties: Define parameter names, types, enums, and descriptions.
- Required: List of mandatory parameter names.
- Enums: Restrict action parameters to declared values.
- Nested objects: Use additionalProperties for dynamic condition maps (e.g., calendar_conditions).

Examples:
- ChatTool: action enum includes "send", "mark_read"; required fields include action, chat_type, target_id.
- DiskTool: action enum includes multiple file operations; optional parameters for content, paths, search criteria.
- SystemTool: action enum includes process and environment queries; optional filters like limit and pattern.
- ProjectTool: action enum includes project lifecycle operations; requires curator privileges.
- TaskTool: action enum includes task CRUD and workflow actions; supports status filters.
- TimerTool: action enum includes timer lifecycle; calendar_conditions define triggers.

**Section sources**
- [ChatTool.cs:46-78](file://src/SiliconLife.Common/Tools/ChatTool.cs#L46-L78)
- [DiskTool.cs:45-126](file://src/SiliconLife.Common/Tools/DiskTool.cs#L45-L126)
- [SystemTool.cs:47-78](file://src/SiliconLife.Common/Tools/SystemTool.cs#L47-L78)
- [ProjectTool.cs:54-105](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L54-L105)
- [TaskTool.cs:49-101](file://src/SiliconLife.Common/Tools/TaskTool.cs#L49-L101)
- [TimerTool.cs:49-106](file://src/SiliconLife.Common/Tools/TimerTool.cs#L49-L106)

### Tool Action Attributes
- ToolActionAttribute(actions[]): Declares permitted actions for a tool. Enables:
  - Schema-level filtering of action enums based on per-being permissions.
  - Runtime action validation during execution.
- ToolScenarioAttribute(scenarios): Flags scenarios (Chat, Task, Timer, MemoryCompression, Project) where a tool is applicable.
- ChatOnlyAttribute: Restricts tool availability to chat scenarios.
- SiliconManagerOnlyAttribute: Restricts tool availability to curators.

Behavior in ToolManager:
- Registers declared actions and scenarios.
- Filters action enums in GetToolDefinitions when permissions are provided.
- Validates action allowance in ExecuteTool using effective permissions.

**Section sources**
- [ToolActionAttribute.cs:31-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L31-L48)
- [ToolScenarioAttribute.cs:17-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L17-L37)
- [ChatOnlyAttribute.cs:17-19](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L17-L19)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)

### Tool Execution Logic
- Parameter conversion: ToolManager.ConvertParameters converts JsonElement values to native types.
- Permission merging: ToolActionPermissionHelper.MergePermissions unions global and project-level restrictions.
- Execution: ToolManager.ExecuteTool validates tool existence, applies action-level checks, executes, records memory events, and wraps exceptions.

```mermaid
flowchart TD
Start(["ExecuteTool"]) --> Convert["ConvertParameters"]
Convert --> CheckActions{"ToolActionAttribute present<br/>and being has permissions?"}
CheckActions --> |No| RunExec["Run tool.Execute(...)"]
CheckActions --> |Yes| Merge["MergePermissions(global, project)"]
Merge --> Allowed{"IsActionAllowed(name, action, merged)?"}
Allowed --> |No| Deny["Return Failed: action not allowed"]
Allowed --> |Yes| RunExec
RunExec --> Record["RecordToolExecutionToMemory"]
Record --> Done(["Return ToolResult"])
```

**Diagram sources**
- [ToolManager.cs:639-686](file://src/SiliconLife.Core/Tools/ToolManager.cs#L639-L686)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolActionPermissionHelper.cs:34-67](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L34-L67)

**Section sources**
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolActionPermissionHelper.cs:76-90](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L76-L90)

### Tool Registration, Testing, and Deployment
Registration:
- Manual: ToolManager.RegisterTool(instance).
- Reflection: ToolManager.ScanAssembly(assembly) or ScanAllPluginAssemblies().
- Curator-only filtering: constructor flag or ScanAssemblyAll variants.

Testing:
- Unit test each tool’s Execute method with representative parameters.
- Validate schema via GetParameterSchema and compare against ToolDefinition generation.
- Test permission filtering by simulating ToolActionPermissionConfig and verifying filtered enums.

Deployment:
- Package tools in assemblies discoverable by ToolManager.ScanAssembly or plugin loaders.
- Ensure localization resources are available for GetDisplayName.
- Apply attributes consistently for scenario and permission control.

**Section sources**
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)
- [ToolManager.cs:181-239](file://src/SiliconLife.Core/Tools/ToolManager.cs#L181-L239)

### Examples of Different Tool Types
- Communication: ChatTool supports send and mark_read actions with chat-type routing.
- File Operations: DiskTool supports read, write, list, search, and text manipulation actions.
- System Information: SystemTool queries processes, environment variables, and resource usage.
- Project Management: ProjectTool manages project lifecycle and role assignments (curator-only).
- Task Management: TaskTool handles task creation, status transitions, dependencies, and statistics.
- Timer Management: TimerTool schedules one-shot and recurring timers with calendar-based conditions.

**Section sources**
- [ChatTool.cs:28-234](file://src/SiliconLife.Common/Tools/ChatTool.cs#L28-L234)
- [DiskTool.cs:27-479](file://src/SiliconLife.Common/Tools/DiskTool.cs#L27-L479)
- [SystemTool.cs:27-402](file://src/SiliconLife.Common/Tools/SystemTool.cs#L27-L402)
- [ProjectTool.cs:28-548](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L28-L548)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)

### Parameter Validation Patterns
- Required fields: Check presence and non-empty values.
- Typed parsing: Validate and parse integers, booleans, GUIDs.
- Enum constraints: Restrict action parameters to declared values.
- Domain-specific checks: File type verification, path existence, calendar condition validity.

**Section sources**
- [ChatTool.cs:88-117](file://src/SiliconLife.Common/Tools/ChatTool.cs#L88-L117)
- [DiskTool.cs:130-154](file://src/SiliconLife.Common/Tools/DiskTool.cs#L130-L154)
- [SystemTool.cs:101-170](file://src/SiliconLife.Common/Tools/SystemTool.cs#L101-L170)
- [ProjectTool.cs:108-162](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L108-L162)
- [TaskTool.cs:103-140](file://src/SiliconLife.Common/Tools/TaskTool.cs#L103-L140)
- [TimerTool.cs:108-144](file://src/SiliconLife.Common/Tools/TimerTool.cs#L108-L144)

### Error Handling Strategies
- Fail fast: Validate inputs early and return ToolResult.Failed with clear messages.
- Exception wrapping: ToolManager catches exceptions during Execute and logs failures.
- Memory logging: Successful and failed executions are recorded to the being’s memory.

**Section sources**
- [ToolManager.cs:584-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L584-L592)
- [ToolManager.cs:691-739](file://src/SiliconLife.Core/Tools/ToolManager.cs#L691-L739)

### Result Formatting
- Success: Use ToolResult.Successful with concise messages and optional structured data.
- Failure: Use ToolResult.Failed with actionable error messages.
- Large outputs: Truncate or summarize to prevent excessive payloads.

**Section sources**
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [DiskTool.cs:374-379](file://src/SiliconLife.Common/Tools/DiskTool.cs#L374-L379)

### Tool Localization
- Implement GetDisplayName(language) using LocalizationManager and DefaultLocalizationBase.
- Ensure localization resources are available for the tool’s Name.

**Section sources**
- [ChatTool.cs:38-44](file://src/SiliconLife.Common/Tools/ChatTool.cs#L38-L44)
- [DiskTool.cs:37-43](file://src/SiliconLife.Common/Tools/DiskTool.cs#L37-L43)
- [SystemTool.cs:39-45](file://src/SiliconLife.Common/Tools/SystemTool.cs#L39-L45)
- [ProjectTool.cs:45-51](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L45-L51)
- [TaskTool.cs:41-47](file://src/SiliconLife.Common/Tools/TaskTool.cs#L41-L47)
- [TimerTool.cs:41-47](file://src/SiliconLife.Common/Tools/TimerTool.cs#L41-L47)

## Dependency Analysis
- ToolManager depends on ITool implementations, attributes, permission model, and service locators.
- Tools depend on service locators and executors (e.g., DiskExecutor, CommandLineExecutor).
- Permission filtering depends on ToolActionPermissionConfig and ToolActionPermissionHelper.

```mermaid
classDiagram
class ITool {
+string Name
+string Description
+string GetDisplayName(language)
+Dictionary~string,object~ GetParameterSchema()
+ToolResult Execute(callerId, parameters)
}
class ToolManager {
+RegisterTool(tool)
+ScanAssembly(assembly)
+GetToolDefinitions()
+ExecuteTool(name, parameters, being, projectId)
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
class ToolActionAttribute
class ToolScenarioAttribute
class ChatOnlyAttribute
class SiliconManagerOnlyAttribute
class ToolActionPermissionConfig
class ToolActionPermissionHelper
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "builds"
ToolManager --> ToolResult : "returns"
ToolManager --> ToolActionPermissionConfig : "uses"
ToolManager --> ToolActionPermissionHelper : "uses"
ITool <|.. ChatTool
ITool <|.. DiskTool
ITool <|.. SystemTool
ITool <|.. ProjectTool
ITool <|.. TaskTool
ITool <|.. TimerTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:31-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L31-L48)
- [ToolScenarioAttribute.cs:17-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L17-L37)
- [ChatOnlyAttribute.cs:17-19](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L17-L19)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolActionPermissionConfig.cs:27-110](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L110)
- [ToolActionPermissionHelper.cs:25-91](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L91)
- [ChatTool.cs:28-234](file://src/SiliconLife.Common/Tools/ChatTool.cs#L28-L234)
- [DiskTool.cs:27-479](file://src/SiliconLife.Common/Tools/DiskTool.cs#L27-L479)
- [SystemTool.cs:27-402](file://src/SiliconLife.Common/Tools/SystemTool.cs#L27-L402)
- [ProjectTool.cs:28-548](file://src/SiliconLife.Common/Tools/ProjectTool.cs#L28-L548)
- [TaskTool.cs:26-459](file://src/SiliconLife.Common/Tools/TaskTool.cs#L26-L459)
- [TimerTool.cs:27-443](file://src/SiliconLife.Common/Tools/TimerTool.cs#L27-L443)

**Section sources**
- [ToolManager.cs:25-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L84)

## Performance Considerations
- Parameter conversion: ToolManager.ConvertParameters recursively converts JsonElement to native types; keep schemas minimal and avoid deeply nested structures.
- Output truncation: Tools like DiskTool truncate large outputs to reduce payload sizes.
- Memory logging: Recording tool execution to memory is lightweight but avoid excessive writes.
- Permission filtering: Filtering enums is O(n) over declared actions; keep action lists reasonable.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: ToolManager returns a failed ToolResult when a tool name is missing.
- Action not allowed: When all declared actions are disabled for a tool, ToolManager skips the tool or denies the action depending on context.
- Parameter errors: Validate required fields and types early; return clear failure messages.
- Execution exceptions: ToolManager catches exceptions and logs them; wrap failures with ToolResult.Failed.

**Section sources**
- [ToolManager.cs:537-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L592)

## Conclusion
By adhering to the ITool contract, using JSON Schema for parameter definitions, leveraging attributes for behavior control, and employing the permission model, developers can build robust, secure, and maintainable tools. The ToolManager provides a consistent execution pipeline with permission-aware filtering, memory logging, and standardized result handling.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Step-by-Step: Creating a New Tool
1. Implement ITool:
   - Provide Name, Description, GetDisplayName(language).
   - Implement GetParameterSchema with top-level type "object" and required properties.
   - Implement Execute with parameter validation and ToolResult construction.
2. Add attributes:
   - [ToolAction] for action-level permissions.
   - [ToolScenario] to control visibility across scenarios.
   - [ChatOnly] or [SiliconManagerOnly] as needed.
3. Register:
   - Use ToolManager.RegisterTool or rely on reflection-based scanning.
4. Test:
   - Validate schema generation and execution paths.
   - Verify permission filtering behavior.
5. Deploy:
   - Package and load via ToolManager.ScanAssembly or plugin system.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolActionAttribute.cs:31-48](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L31-L48)
- [ToolScenarioAttribute.cs:17-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L17-L37)
- [ChatOnlyAttribute.cs:17-19](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs#L17-L19)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [ToolManager.cs:62-84](file://src/SiliconLife.Core/Tools/ToolManager.cs#L62-L84)
- [ToolManager.cs:94-171](file://src/SiliconLife.Core/Tools/ToolManager.cs#L94-L171)

### Security Best Practices
- Principle of least privilege: Use ToolActionAttribute and ToolActionPermissionConfig to restrict actions.
- Validate inputs rigorously: Check types, lengths, formats, and ranges.
- Avoid exposing privileged tools: Use SiliconManagerOnly for administrative functions.
- Sanitize outputs: Truncate or redact sensitive information.
- Fail securely: Return generic failure messages to callers while logging detailed errors internally.

**Section sources**
- [ToolActionPermissionConfig.cs:27-110](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs#L27-L110)
- [ToolActionPermissionHelper.cs:25-91](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs#L25-L91)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [DiskTool.cs:374-379](file://src/SiliconLife.Common/Tools/DiskTool.cs#L374-L379)
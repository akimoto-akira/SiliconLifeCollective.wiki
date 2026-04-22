# Tool System & Extensions

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [CalendarTool.cs](file://src/SiliconLife.Default/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Default/Tools/ChatTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Default/Tools/ConfigTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Default/Tools/DiskTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Default/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Default/Tools/SystemTool.cs)
- [TaskTool.cs](file://src/SiliconLife.Default/Tools/TaskTool.cs)
- [TimerTool.cs](file://src/SiliconLife.Default/Tools/TimerTool.cs)
- [PermissionTool.cs](file://src/SiliconLife.Default/Tools/PermissionTool.cs)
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
This document explains the Tool System and Extension Framework used by silicon beings to discover, validate, and execute tools. It covers the ToolManager architecture, the ITool interface, ToolDefinition patterns, and the ToolCall/ToolResult data structures. It also documents built-in tools (CalendarTool, ChatTool, ConfigTool, DiskTool, NetworkTool, SystemTool, TaskTool, TimerTool, PermissionTool), security validation via the SiliconManagerOnly attribute, permission handling, error handling, and performance optimization. Finally, it provides templates, best practices, integration patterns, and debugging techniques for developing custom tools.

## Project Structure
The tool system is split into:
- Core abstractions and runtime in SiliconLife.Core/Tools
- Built-in tools in SiliconLife.Default/Tools

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TC["ToolCall.cs"]
TR["ToolResult.cs"]
SMO["SiliconManagerOnlyAttribute.cs"]
end
subgraph "Default Tools"
Cal["CalendarTool.cs"]
Chat["ChatTool.cs"]
Cfg["ConfigTool.cs"]
Dsk["DiskTool.cs"]
Net["NetworkTool.cs"]
Sys["SystemTool.cs"]
Tsk["TaskTool.cs"]
Tim["TimerTool.cs"]
Perm["PermissionTool.cs"]
end
ITool --> TM
TD --> TM
SMO --> TM
Cal --> ITool
Chat --> ITool
Cfg --> ITool
Dsk --> ITool
Net --> ITool
Sys --> ITool
Tsk --> ITool
Tim --> ITool
Perm --> ITool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [ChatTool.cs:23-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L114)
- [ConfigTool.cs:25-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L96)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L119)
- [SystemTool.cs:23-94](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L94)
- [TaskTool.cs:22-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L134)
- [TimerTool.cs:22-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L139)
- [PermissionTool.cs:25-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L119)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:16-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L16-L242)
- [ToolDefinition.cs:14-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L14-L46)
- [ToolCall.cs:14-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L14-L35)
- [ToolResult.cs:14-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L14-L58)
- [SiliconManagerOnlyAttribute.cs:14-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L14-L23)

## Core Components
- ITool: Defines the contract for all tools, including name, description, localized display name, parameter schema (JSON Schema), and Execute method returning ToolResult.
- ToolManager: Central registry and orchestrator for tools. Supports registration, reflection-based discovery, filtering by SiliconManagerOnly, definition export, execution, and lookup.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema used in AI function definitions.
- ToolCall: Represents a single tool invocation from an AI response with id, name, and arguments.
- ToolResult: Encapsulates execution outcome with success flag, message, and optional structured data.
- SiliconManagerOnlyAttribute: Marker attribute controlling access to tools for the Silicon Curator.

Key behaviors:
- Parameter validation is performed via JSON Schema from GetParameterSchema and explicit checks in Execute methods.
- Execution is logged and wrapped with robust error handling returning ToolResult.Failed on exceptions.
- Access control is enforced by ToolManager scanning and the SiliconManagerOnly attribute.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

## Architecture Overview
The tool system follows a plugin-like architecture:
- Tools implement ITool and are registered statically or discovered via reflection.
- ToolManager exposes GetToolDefinitions for AI, and ExecuteTool for invocation.
- Built-in tools integrate with executors (DiskExecutor, NetworkExecutor, CommandLineExecutor) or subsystems (ChatSystem, TaskSystem, TimerSystem, PermissionManager).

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
-Dictionary~string,ITool~ _tools
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAssemblyAll(assembly) int
+GetToolDefinitions() ToolDefinition[]
+ExecuteTool(name, callerId, parameters) ToolResult
+GetTool(name) ITool
+HasTool(name) bool
+GetToolNames() string[]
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
ITool <|.. CalendarTool
ITool <|.. ChatTool
ITool <|.. ConfigTool
ITool <|.. DiskTool
ITool <|.. NetworkTool
ITool <|.. SystemTool
ITool <|.. TaskTool
ITool <|.. TimerTool
ITool <|.. PermissionTool
ToolManager --> ITool : "registers/dispatches"
ToolManager --> ToolDefinition : "builds"
ToolCall --> ToolManager : "invoked by"
ToolResult --> ToolManager : "returned by"
SiliconManagerOnlyAttribute <.. ConfigTool
SiliconManagerOnlyAttribute <.. PermissionTool
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [ChatTool.cs:23-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L114)
- [ConfigTool.cs:25-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L96)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L119)
- [SystemTool.cs:23-94](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L94)
- [TaskTool.cs:22-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L134)
- [TimerTool.cs:22-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L139)
- [PermissionTool.cs:25-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L119)

## Detailed Component Analysis

### ToolManager
Responsibilities:
- Thread-safe registry keyed by tool name
- Reflection-based discovery filtering by SiliconManagerOnly
- Export of ToolDefinition for AI function specs
- Execution orchestration with logging and error wrapping

Discovery and filtering:
- ScanAssembly scans types assignable to ITool, instantiates non-abstract ones, and respects SiliconManagerOnly when curatorOnly is true.
- ScanAssemblyAll ignores the attribute and registers everything.

Execution:
- ExecuteTool looks up tool, logs, invokes Execute, and wraps exceptions into ToolResult.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant TM as "ToolManager"
participant Tool as "ITool"
Caller->>TM : ExecuteTool(name, callerId, parameters)
TM->>TM : lookup tool
alt tool not found
TM-->>Caller : ToolResult.Failed
else tool found
TM->>Tool : Execute(callerId, parameters)
Tool-->>TM : ToolResult
TM-->>Caller : ToolResult
end
```

**Diagram sources**
- [ToolManager.cs:176-202](file://src/SiliconLife.Core/Tools/ToolManager.cs#L176-L202)
- [ITool.cs:51-51](file://src/SiliconLife.Core/Tools/ITool.cs#L51-L51)

**Section sources**
- [ToolManager.cs:23-242](file://src/SiliconLife.Core/Tools/ToolManager.cs#L23-L242)

### ITool and ToolDefinition Patterns
- ITool defines the tool contract with JSON Schema parameter validation and Execute returning ToolResult.
- ToolDefinition encapsulates Name, Description, and Parameters (JSON Schema) for AI function definitions.

Best practices:
- Keep parameter schema top-level object with explicit properties and required fields.
- Use enums for constrained values and clear descriptions.
- Validate presence and types of required parameters in Execute.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)

### ToolCall and ToolResult
- ToolCall carries id, name, and arguments extracted from AI responses.
- ToolResult standardizes success/failure messaging and optional structured data.

Processing:
- ToolManager.ExecuteTool logs and converts exceptions to ToolResult.Failed.
- Built-in tools return ToolResult.Successful or ToolResult.Failed after validation and execution.

**Section sources**
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolManager.cs:191-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L191-L201)

### Built-in Tools

#### CalendarTool
Capabilities:
- Date/time retrieval, formatting, arithmetic, difference calculation, component extraction, conversion between calendars, and listing supported calendars.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Uses JSON Schema with action enum and optional calendar identifiers.
- Validates presence of required parameters and handles unknown actions gracefully.

**Section sources**
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [CalendarTool.cs:138-178](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L138-L178)

#### ChatTool
Capabilities:
- Send messages to other silicon beings or users via ChatSystem and push via IMManager.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Requires target_id and message; validates GUID; constructs ChatMessage and persists it.

**Section sources**
- [ChatTool.cs:23-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L114)

#### ConfigTool
Capabilities:
- Read configuration fields, groups, and enum values.

Security and access:
- Marked with SiliconManagerOnly; accessible only to the Silicon Curator.

Validation and execution:
- Uses reflection to enumerate properties respecting ConfigIgnore and ConfigGroup attributes.
- Supports get_all, get_group, get_field, get_enum_values.

**Section sources**
- [ConfigTool.cs:25-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L96)
- [ConfigTool.cs:206-244](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L206-L244)

#### DiskTool
Capabilities:
- File and directory operations via DiskExecutor: read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info, count_lines, read_lines, clear_file, replace_lines, replace_text, replace_text_all, list_drives.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Validates action and path; performs targeted validations for replace_text vs replace_text_all; truncates long outputs.

**Section sources**
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [DiskTool.cs:295-333](file://src/SiliconLife.Default/Tools/DiskTool.cs#L295-L333)

#### NetworkTool
Capabilities:
- HTTP GET/POST via NetworkExecutor.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Validates URL scheme; flattens headers to string dictionary; truncates long responses.

**Section sources**
- [NetworkTool.cs:24-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L119)
- [NetworkTool.cs:122-138](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L122-L138)

#### SystemTool
Capabilities:
- Host OS process listing, process search with wildcards, environment variables, system info, and resource usage.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Uses platform-specific commands; limits output counts; implements wildcard matching.

**Section sources**
- [SystemTool.cs:23-94](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L94)
- [SystemTool.cs:97-198](file://src/SiliconLife.Default/Tools/SystemTool.cs#L97-L198)

#### TaskTool
Capabilities:
- Task lifecycle management: create, list, get, complete, fail, cancel, delete, update_priority, add_dependency, stats.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Validates GUIDs and statuses; records memory events; enforces constraints (e.g., pending-only updates).

**Section sources**
- [TaskTool.cs:22-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L134)
- [TaskTool.cs:157-367](file://src/SiliconLife.Default/Tools/TaskTool.cs#L157-L367)

#### TimerTool
Capabilities:
- One-shot and recurring timers with calendar-based scheduling; list, get, pause, resume, cancel, delete, stats, tick.

Security and access:
- No SiliconManagerOnly attribute; accessible to all silicon beings.

Validation and execution:
- Parses calendar conditions; human-readable descriptions; integrates with TimerSystem.

**Section sources**
- [TimerTool.cs:22-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L139)
- [TimerTool.cs:358-428](file://src/SiliconLife.Default/Tools/TimerTool.cs#L358-L428)

#### PermissionTool
Capabilities:
- Query permission status, grant/revoke permission requests, and manage Global ACL rules.

Security and access:
- Marked with SiliconManagerOnly; accessible only to the Silicon Curator.

Validation and execution:
- Cannot directly grant tool access (controlled by attribute and ToolManager scanning); focuses on ACL management and audit guidance.

**Section sources**
- [PermissionTool.cs:25-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L119)
- [PermissionTool.cs:296-456](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L296-L456)

### Conceptual Overview
```mermaid
flowchart TD
Start(["AI Function Call"]) --> Parse["Parse ToolCall<br/>id, name, arguments"]
Parse --> Lookup["ToolManager.GetTool(name)"]
Lookup --> Found{"Tool Found?"}
Found --> |No| Fail["Return ToolResult.Failed"]
Found --> |Yes| Validate["Validate Parameters<br/>JSON Schema + Explicit Checks"]
Validate --> Valid{"Valid?"}
Valid --> |No| Fail
Valid --> |Yes| Exec["Tool.Execute(callerId, validatedParameters)"]
Exec --> Result{"Success?"}
Result --> |No| WrapErr["Wrap Exception -> ToolResult.Failed"]
Result --> |Yes| Return["Return ToolResult.Successful"]
```

[No sources needed since this diagram shows conceptual workflow, not actual code structure]

## Dependency Analysis
- ToolManager depends on ITool implementations and uses reflection to discover and instantiate tools.
- Built-in tools depend on subsystems (ChatSystem, TaskSystem, TimerSystem, PermissionManager) and executors (DiskExecutor, NetworkExecutor, CommandLineExecutor).
- SiliconManagerOnly controls access during discovery and runtime permission checks.

```mermaid
graph LR
TM["ToolManager"] --> IT["ITool"]
IT --> Cal["CalendarTool"]
IT --> Chat["ChatTool"]
IT --> Cfg["ConfigTool"]
IT --> Dsk["DiskTool"]
IT --> Net["NetworkTool"]
IT --> Sys["SystemTool"]
IT --> Tsk["TaskTool"]
IT --> Tim["TimerTool"]
IT --> Perm["PermissionTool"]
Cfg -.-> SMO["SiliconManagerOnly"]
Perm -.-> SMO
```

**Diagram sources**
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [CalendarTool.cs:23-130](file://src/SiliconLife.Default/Tools/CalendarTool.cs#L23-L130)
- [ChatTool.cs:23-114](file://src/SiliconLife.Default/Tools/ChatTool.cs#L23-L114)
- [ConfigTool.cs:25-96](file://src/SiliconLife.Default/Tools/ConfigTool.cs#L25-L96)
- [DiskTool.cs:23-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L23-L293)
- [NetworkTool.cs:24-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L24-L119)
- [SystemTool.cs:23-94](file://src/SiliconLife.Default/Tools/SystemTool.cs#L23-L94)
- [TaskTool.cs:22-134](file://src/SiliconLife.Default/Tools/TaskTool.cs#L22-L134)
- [TimerTool.cs:22-139](file://src/SiliconLife.Default/Tools/TimerTool.cs#L22-L139)
- [PermissionTool.cs:25-119](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L25-L119)

**Section sources**
- [ToolManager.cs:74-151](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L151)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)

## Performance Considerations
- Reflection-based discovery: Prefer registering tools explicitly in production environments to avoid reflection overhead.
- Output truncation: DiskTool and NetworkTool truncate long outputs to prevent excessive memory usage.
- Resource sampling: SystemTool samples CPU/memory with bounded waits to minimize overhead.
- Concurrency: ToolManager uses a lock around registry operations; keep Execute short and non-blocking for responsiveness.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Verify tool name matches ITool.Name and that ToolManager.RegisterTool or ScanAssembly was called.
- Parameter validation failures: Ensure arguments conform to GetParameterSchema and required fields are present.
- Exceptions in Execute: ToolManager wraps exceptions into ToolResult.Failed; inspect logs for underlying causes.
- Access denied to curator-only tools: Confirm the being’s identity and the SiliconManagerOnly attribute on the tool.
- ACL misconfiguration: Use PermissionTool manage_acl to review and adjust Global ACL rules.

**Section sources**
- [ToolManager.cs:184-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L184-L201)
- [PermissionTool.cs:314-348](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L314-L348)

## Conclusion
The Tool System provides a robust, extensible framework for silicon beings to discover, validate, and execute capabilities. With JSON Schema-based parameter validation, standardized ToolResult handling, and curated built-in tools, developers can build secure, observable extensions. The SiliconManagerOnly attribute and PermissionTool enable strong access control, while ToolManager’s discovery and execution patterns support scalable integration.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Creating a Custom Tool: Step-by-Step
1. Define a class implementing ITool with Name, Description, GetDisplayName, GetParameterSchema, and Execute.
2. In Execute:
   - Validate required parameters and types.
   - Perform the operation and return ToolResult.Successful(message, data) or ToolResult.Failed(message).
3. Register the tool:
   - Option A: Instantiate and call ToolManager.RegisterTool(tool).
   - Option B: Place the tool in an assembly and call ToolManager.ScanAssembly(assembly). For curator-only tools, mark with [SiliconManagerOnly].
4. Integrate with subsystems or executors as needed (e.g., DiskExecutor, NetworkExecutor, ChatSystem).
5. Test:
   - Use ToolManager.GetToolDefinitions to verify AI function spec.
   - Invoke via ToolManager.ExecuteTool and observe ToolResult.

Best practices:
- Keep parameter schemas minimal and descriptive.
- Use enums for constrained values.
- Log meaningful messages and avoid leaking sensitive data.
- Prefer explicit validation over relying solely on JSON Schema.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:57-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L57-L114)
- [ToolResult.cs:46-57](file://src/SiliconLife.Core/Tools/ToolResult.cs#L46-L57)

### Security Validation and Permissions
- Access control:
  - Tools marked with [SiliconManagerOnly] are excluded from non-curator ToolManager scans.
  - PermissionTool can list and manage Global ACL rules for network, command, and filesystem permissions.
- Runtime checks:
  - ToolManager does not enforce SiliconManagerOnly during Execute; access is controlled at discovery time.
  - PermissionTool’s query_permission action reports whether a tool is curator-only and whether the caller is the curator.

**Section sources**
- [ToolManager.cs:74-114](file://src/SiliconLife.Core/Tools/ToolManager.cs#L74-L114)
- [SiliconManagerOnlyAttribute.cs:21-23](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs#L21-L23)
- [PermissionTool.cs:121-196](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L121-L196)

### Integration Patterns
- AI function definitions:
  - Use ToolManager.GetToolDefinitions to produce ToolDefinition entries for AI.
- Real-time updates:
  - Some tools (e.g., ChatTool) push updates via IMManager for immediate UI feedback.
- Executor pipelines:
  - DiskTool, NetworkTool, and SystemTool delegate to executors for safe host/system operations.

**Section sources**
- [ToolManager.cs:157-167](file://src/SiliconLife.Core/Tools/ToolManager.cs#L157-L167)
- [ChatTool.cs:99-106](file://src/SiliconLife.Default/Tools/ChatTool.cs#L99-L106)
- [DiskTool.cs:278-293](file://src/SiliconLife.Default/Tools/DiskTool.cs#L278-L293)
- [NetworkTool.cs:105-119](file://src/SiliconLife.Default/Tools/NetworkTool.cs#L105-L119)
- [SystemTool.cs:111-112](file://src/SiliconLife.Default/Tools/SystemTool.cs#L111-L112)

### Debugging Techniques
- Enable logging in ToolManager to track registration, discovery, and execution events.
- Inspect ToolResult.Success and ToolResult.Message for actionable diagnostics.
- Validate parameter schemas and required fields before invoking Execute.
- For permission issues, use PermissionTool manage_acl to review and adjust rules.

**Section sources**
- [ToolManager.cs:63-63](file://src/SiliconLife.Core/Tools/ToolManager.cs#L63-L63)
- [ToolManager.cs:190-201](file://src/SiliconLife.Core/Tools/ToolManager.cs#L190-L201)
- [PermissionTool.cs:314-348](file://src/SiliconLife.Default/Tools/PermissionTool.cs#L314-L348)
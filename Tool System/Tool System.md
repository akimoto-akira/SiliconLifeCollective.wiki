# Tool System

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
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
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
This document explains the tool system architecture used by Silicon Life to expose capabilities to AI agents (silicon beings). It covers:
- The ITool interface and how tools are discovered via reflection
- The ToolManager orchestration for registration, filtering, permissioning, and execution
- Built-in tools such as CalendarTool, ChatTool, DatabaseTool, NetworkTool, and SystemTool
- Custom tool development patterns, parameter validation, and result formatting
- Permissions, scenario filtering, and action-level security controls
- Composition patterns and integration with AI agents

## Project Structure
The tool system is implemented primarily in the Core project and extended by Common tools:
- Core defines the tool contract, metadata attributes, discovery, and orchestration
- Common provides built-in tools that implement the contract

```mermaid
graph TB
subgraph "Core"
A["ITool.cs"]
B["ToolManager.cs"]
C["ToolDefinition.cs"]
D["ToolResult.cs"]
E["ToolActionAttribute.cs"]
F["ToolScenarioAttribute.cs"]
G["ChatOnlyAttribute.cs"]
H["SiliconManagerOnlyAttribute.cs"]
I["ToolActionPermissionConfig.cs"]
J["ToolActionPermissionHelper.cs"]
end
subgraph "Common Tools"
K["CalendarTool.cs"]
L["ChatTool.cs"]
M["DatabaseTool.cs"]
N["NetworkTool.cs"]
O["SystemTool.cs"]
end
A --> B
E --> B
F --> B
G --> B
H --> B
I --> B
J --> B
C --> B
D --> B
K --> A
L --> A
M --> A
N --> A
O --> A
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
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

**Section sources**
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
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

## Core Components
- ITool: Defines the contract for all tools, including name, description, localized display name, JSON Schema parameters, and execution.
- ToolManager: Orchestrates discovery, registration, filtering by scenarios and permissions, and execution. Supports reflection-based scanning and plugin assembly scanning.
- ToolDefinition: Describes a tool’s name, description, and parameter schema for AI requests.
- ToolResult: Standardized success/failure result returned by tools.
- Attributes:
  - ToolActionAttribute: Declares allowed actions within a tool; enables action-level permission control.
  - ToolScenarioAttribute: Declares which scenarios (chat, task, timer, memory compression, project) can use the tool.
  - ChatOnlyAttribute: Marks tools available only in chat context.
  - SiliconManagerOnlyAttribute: Restricts tools to the Silicon Curator (administrator).
- Permission helpers:
  - ToolActionPermissionConfig: Blacklist-style configuration of disabled actions per tool.
  - ToolActionPermissionHelper: Merges global and project-level permissions into effective permissions.

Key responsibilities:
- Reflection-based discovery scans assemblies for types implementing ITool, instantiates them, and registers metadata.
- Scenario filtering exposes only relevant tools to different contexts (e.g., chat vs task).
- Action-level filtering removes disabled actions from schemas and enforces runtime checks.
- Parameter conversion ensures JSON elements are converted to native .NET types before invocation.
- Execution records outcomes to the caller’s memory for traceability.

**Section sources**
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

## Architecture Overview
The tool system integrates with AI agents through structured tool definitions and secure execution paths.

```mermaid
sequenceDiagram
participant Agent as "AI Agent"
participant TM as "ToolManager"
participant Tool as "ITool Implementation"
participant Perm as "Permission Helpers"
participant Mem as "Being Memory"
Agent->>TM : GetToolDefinitions(scenario, beingId, permissions)
TM->>Perm : GetEffectivePermissions(being, projectId)
Perm-->>TM : Effective ToolActionPermissionConfig
TM->>Tool : GetParameterSchema()
TM-->>Agent : Filtered ToolDefinition list
Agent->>TM : ExecuteTool(name, parameters, being, projectId)
TM->>Perm : GetEffectivePermissions(being, projectId)
TM->>TM : ConvertParameters(parameters)
TM->>Tool : Execute(callerId, parameters)
Tool-->>TM : ToolResult
TM->>Mem : RecordToolExecutionToMemory(...)
TM-->>Agent : ToolResult
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

## Detailed Component Analysis

### ITool Interface and Metadata
- ITool exposes Name, Description, GetDisplayName(Language), GetParameterSchema(), and Execute(Guid, Dictionary<string, object>).
- ToolDefinition packages Name, Description, and Parameters for AI requests.
- ToolResult encapsulates Success, Message, and optional Data.

Implementation notes:
- Parameter schema must be a JSON Schema object with top-level type "object".
- Localized display names integrate with localization services.

**Section sources**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

### ToolManager Orchestration
Responsibilities:
- Registration: RegisterTool stores tool instances and extracts attribute metadata (scenario flags, declared actions, chat-only).
- Discovery: ScanAssembly and ScanAllPluginAssemblies reflectively discover ITool implementations, respecting SiliconManagerOnlyAttribute based on curator mode.
- Definitions: GetToolDefinitions supports filtering by scenario and action permissions; returns filtered schemas.
- Execution: ExecuteTool performs parameter conversion, merges effective permissions, validates action access, invokes tool.Execute, and records results to memory.

Key behaviors:
- Action-level filtering: If all declared actions are disabled for a tool under effective permissions, the tool is omitted from definitions and denied at runtime.
- Parameter conversion: Recursively converts JsonElement values to native .NET types.
- Memory recording: Adds concise entries for successful or failed executions.

```mermaid
classDiagram
class ToolManager {
+int ToolCount
+RegisterTool(tool)
+ScanAssembly(assembly) int
+ScanAllPluginAssemblies() int
+GetToolDefinitions() ToolDefinition[]
+GetToolDefinitions(scenario) ToolDefinition[]
+GetToolDefinitions(scenario, beingId, permissions) ToolDefinition[]
+ExecuteTool(name, parameters, being, projectId) ToolResult
+IsActionAllowed(toolName, actionName, permissions) bool
+GetDeclaredActions(toolName) string[]?
+GetAllDeclaredActions() Dictionary~string,string[]~
+IsChatOnlyTool(toolName) bool
}
class ITool {
<<interface>>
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
}
ToolManager --> ITool : "manages"
ToolManager --> ToolDefinition : "produces"
ToolManager --> ToolResult : "returns"
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Permissions and Security Controls
- ToolActionAttribute declares allowed actions; ToolManager uses this to filter enums and enforce runtime checks.
- ToolActionPermissionConfig maintains a blacklist of disabled actions per tool.
- ToolActionPermissionHelper merges global and project-level restrictions into effective permissions.
- SiliconManagerOnlyAttribute restricts tools to the Curator during discovery.
- ChatOnlyAttribute marks chat-only tools; ToolManager tracks these for context-aware exposure.

```mermaid
flowchart TD
Start(["Start"]) --> LoadGlobal["Load Global ToolActionPermissionConfig"]
LoadGlobal --> HasProject{"Project ID provided?"}
HasProject --> |No| UseGlobal["Use Global Config"]
HasProject --> |Yes| LoadProject["Load Project ToolActionPermissionConfig"]
LoadProject --> Merge["Merge Global ∪ Project"]
UseGlobal --> CheckAllDisabled["Check if all declared actions disabled"]
Merge --> CheckAllDisabled
CheckAllDisabled --> |Yes| DenyTool["Deny tool entirely"]
CheckAllDisabled --> |No| FilterEnum["Filter 'action' enum in schema"]
FilterEnum --> RuntimeCheck["Runtime check action against effective config"]
RuntimeCheck --> Allow["Allow execution"]
RuntimeCheck --> DenyAction["Deny specific action"]
```

**Diagram sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Built-in Tools

#### CalendarTool
Capabilities:
- Actions: now, format, add_days, diff, list_calendars, get_components, get_now_components, convert
- Supports multiple calendar systems via registry; dynamic component listing and conversion between calendars
- Parameter schema includes action, calendar, calendar2, date, date2, days

Security and scenario:
- Declares all scenarios; no manager-only restriction

Validation and formatting:
- Validates required action and calendar identifiers
- Returns human-readable localized outputs and ISO formats

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)

#### ChatTool
Capabilities:
- Actions: send, mark_read
- Sends messages to single beings or groups; marks pending messages as read without replying
- Integrates with ChatSystem and IMManager for persistence and real-time delivery

Security and scenario:
- Marked as ChatOnly and limited to Chat scenario

Validation and formatting:
- Requires chat_type and target_id; validates GUID format
- Provides clear error messages for missing or invalid parameters

**Section sources**
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)

#### DatabaseTool
Capabilities:
- Actions: query, manage, list_connections
- Query SQL with parameterization and row limits; manage operations include create_table, insert, update, delete
- Placeholder responses indicate future database connectivity

Security and scenario:
- Restricted to Silicon Manager only; supports Chat, Task, Timer scenarios
- Dangerous SQL detection blocks destructive operations; delete requires WHERE clause

Validation and formatting:
- Masks sensitive connection string parts in outputs
- Enforces required parameters per operation

**Section sources**
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)

#### NetworkTool
Capabilities:
- Actions: GET, POST
- Makes HTTP requests via NetworkExecutor; supports body and headers
- Truncates long responses for safety

Security and scenario:
- Allows Chat, Task, Timer scenarios
- Validates URL scheme (http/https)

Validation and formatting:
- Converts nested header objects to flat string dictionaries
- Returns truncated output when exceeding length thresholds

**Section sources**
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

#### SystemTool
Capabilities:
- Actions: list_processes, find_process, get_env, get_env_all, system_info, resource_usage
- Queries OS processes, environment variables, and host resource usage across Windows and Unix

Security and scenario:
- Allowed in Chat, Task, Timer scenarios
- Uses CommandLineExecutor for process listing and resource sampling

Validation and formatting:
- Wildcard matching for process search
- Limits output sizes for readability

**Section sources**
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

### Custom Tool Development Patterns
Patterns demonstrated by built-in tools:
- Implement ITool with Name, Description, GetDisplayName, GetParameterSchema, and Execute
- Declare ToolActionAttribute to enumerate supported actions for fine-grained permissions
- Optionally declare ToolScenarioAttribute to limit availability to specific contexts
- Validate required parameters and return ToolResult.Successful or ToolResult.Failed
- Integrate with ServiceLocator for cross-cutting services (e.g., ChatSystem, IMManager)

Example references:
- Parameter schema construction and action enumeration: [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs), [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs), [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs), [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- Action-level permission enforcement: [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- Result formatting and truncation: [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

**Section sources**
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)

### Integration with AI Agents
- AI agents receive ToolDefinition lists filtered by scenario and permissions
- Agents call ExecuteTool with validated parameters; ToolManager converts JSON elements and enforces action-level permissions
- Results are standardized via ToolResult and optionally recorded to agent memory for traceability

```mermaid
sequenceDiagram
participant AI as "AI Agent"
participant TM as "ToolManager"
participant DBT as "DatabaseTool"
participant NET as "NetworkTool"
AI->>TM : GetToolDefinitions(Chat | Task | Timer, beingId, permissions)
TM-->>AI : Filtered definitions (actions enumerated)
AI->>TM : ExecuteTool("database", {action : "query", ...}, being, projectId)
TM->>DBT : Execute(callerId, parameters)
DBT-->>TM : ToolResult
TM-->>AI : ToolResult
AI->>TM : ExecuteTool("network", {url : "https : //...", method : "GET"}, being, projectId)
TM->>NET : Execute(callerId, parameters)
NET-->>TM : ToolResult
TM-->>AI : ToolResult
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)

## Dependency Analysis
- ToolManager depends on:
  - ITool implementations for functionality
  - Attributes for metadata extraction
  - Permission helpers for effective permission computation
  - Logging and service locator for cross-cutting concerns
- Built-in tools depend on:
  - Core interfaces and attributes
  - External subsystems via ServiceLocator (e.g., ChatSystem, IMManager)
  - Executors for network and command-line operations

```mermaid
graph LR
TM["ToolManager.cs"] --> IT["ITool.cs"]
TM --> TA["ToolActionAttribute.cs"]
TM --> TS["ToolScenarioAttribute.cs"]
TM --> COA["ChatOnlyAttribute.cs"]
TM --> SMOA["SiliconManagerOnlyAttribute.cs"]
TM --> TAPC["ToolActionPermissionConfig.cs"]
TM --> TAPH["ToolActionPermissionHelper.cs"]
TM --> TD["ToolDefinition.cs"]
TM --> TR["ToolResult.cs"]
CT["CalendarTool.cs"] --> IT
CHAT["ChatTool.cs"] --> IT
DBT["DatabaseTool.cs"] --> IT
NET["NetworkTool.cs"] --> IT
SYS["SystemTool.cs"] --> IT
```

**Diagram sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [CalendarTool.cs](file://src/SiliconLife.Common/Tools/CalendarTool.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)
- [NetworkTool.cs](file://src/SiliconLife.Common/Tools/NetworkTool.cs)
- [SystemTool.cs](file://src/SiliconLife.Common/Tools/SystemTool.cs)

## Performance Considerations
- Reflection-based discovery occurs at startup; cache results where possible to avoid repeated scanning.
- Parameter conversion recursively traverses JSON structures; keep payloads small and well-structured.
- NetworkTool truncates large responses to prevent excessive memory usage.
- SystemTool limits process listings and environment variable outputs to reduce overhead.
- DatabaseTool placeholder responses avoid heavy operations until actual connectivity is implemented.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: Ensure the tool is registered and visible in the current scenario; verify SiliconManagerOnlyAttribute and curator mode.
- Action denied: Check ToolActionAttribute declarations and effective permissions (global and project-level); confirm the action is not disabled.
- Missing parameters: Validate required fields in the tool’s parameter schema; ensure JSON types are correctly specified.
- Invalid target IDs: For ChatTool, validate GUID format for target_id.
- Dangerous SQL blocked: DatabaseTool rejects destructive operations; adjust queries accordingly.

**Section sources**
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [DatabaseTool.cs](file://src/SiliconLife.Common/Tools/DatabaseTool.cs)

## Conclusion
The tool system provides a robust, extensible framework for exposing capabilities to AI agents. Through reflection-based discovery, scenario filtering, and action-level permissions, it balances flexibility with security. Built-in tools demonstrate best practices for parameter validation, result formatting, and integration with core services. Custom tools can follow established patterns to seamlessly extend the platform while maintaining consistent security and usability.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Attribute Reference
- ToolActionAttribute: Declares allowed actions for a tool; enables permission filtering and runtime checks.
- ToolScenarioAttribute: Declares applicable scenarios for a tool.
- ChatOnlyAttribute: Marks tools available only in chat context.
- SiliconManagerOnlyAttribute: Restricts tools to the Curator during discovery.

**Section sources**
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/ChatOnlyAttribute.cs)
- [SiliconManagerOnlyAttribute.cs](file://src/SiliconLife.Core/Tools/SiliconManagerOnlyAttribute.cs)

### Appendix B: Permission Model Summary
- Blacklist approach: DisabledActions map holds denied actions per tool.
- Merge rule: EffectiveDisabled = GlobalDisabled ∪ ProjectDisabled.
- All actions disabled: Tool is hidden from definitions and denied at runtime.

**Section sources**
- [ToolActionPermissionConfig.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionConfig.cs)
- [ToolActionPermissionHelper.cs](file://src/SiliconLife.Core/Tools/ToolActionPermissionHelper.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
# Tools System

<cite>
**Referenced Files in This Document**
- [ITool.cs](file://src/SiliconLife.Core/Tools/ITool.cs)
- [ToolManager.cs](file://src/SiliconLife.Core/Tools/ToolManager.cs)
- [ToolDefinition.cs](file://src/SiliconLife.Core/Tools/ToolDefinition.cs)
- [ToolCall.cs](file://src/SiliconLife.Core/Tools/ToolCall.cs)
- [ToolResult.cs](file://src/SiliconLife.Core/Tools/ToolResult.cs)
- [ToolActionAttribute.cs](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs)
- [ToolScenarioAttribute.cs](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs)
- [ChatTool.cs](file://src/SiliconLife.Common/Tools/ChatTool.cs)
- [ConfigTool.cs](file://src/SiliconLife.Common/Tools/ConfigTool.cs)
- [DiskTool.cs](file://src/SiliconLife.Common/Tools/DiskTool.cs)
- [ExecuteCodeTool.cs](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs)
- [KnowledgeTool.cs](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs)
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
The Tools System enables silicon beings to invoke capabilities exposed as tools. Tools are represented by the ITool interface and are managed centrally by ToolManager. Tool definitions are emitted as JSON Schema-compatible parameter specifications for AI consumption. Execution is permission-aware, supports scenario-based visibility, and records outcomes to the being’s memory for auditability.

## Project Structure
The Tools System spans three layers:
- Core abstractions and orchestration live in SiliconLife.Core/Tools
- Built-in tools live in SiliconLife.Common/Tools
- Registration and discovery are integrated with ServiceLocator and ToolManager

```mermaid
graph TB
subgraph "Core"
ITool["ITool.cs"]
TM["ToolManager.cs"]
TD["ToolDefinition.cs"]
TC["ToolCall.cs"]
TR["ToolResult.cs"]
TAA["ToolActionAttribute.cs"]
TSA["ToolScenarioAttribute.cs"]
end
subgraph "Built-in Tools"
CT["ChatTool.cs"]
CFG["ConfigTool.cs"]
DT["DiskTool.cs"]
ECT["ExecuteCodeTool.cs"]
KT["KnowledgeTool.cs"]
end
subgraph "Integration"
SL["ServiceLocator.cs"]
end
ITool --> TM
TD --> TM
TAA --> TM
TSA --> TM
CT --> TM
CFG --> TM
DT --> TM
ECT --> TM
KT --> TM
SL --> TM
```

**Diagram sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)
- [ChatTool.cs:25-27](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L27)
- [ConfigTool.cs:26-28](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L28)
- [DiskTool.cs:25-26](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L26)
- [ExecuteCodeTool.cs:27-29](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L29)
- [KnowledgeTool.cs:25-26](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L25-L26)
- [ServiceLocator.cs:160-189](file://src/SiliconLife.Core/ServiceLocator.cs#L160-L189)

**Section sources**
- [ITool.cs:14-52](file://src/SiliconLife.Core/Tools/ITool.cs#L14-L52)
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)
- [ServiceLocator.cs:160-189](file://src/SiliconLife.Core/ServiceLocator.cs#L160-L189)

## Core Components
- ITool: Defines the contract for tools, including name, description, localized display name, parameter schema, and execution.
- ToolManager: Central registry and orchestrator for tools. Handles discovery, permission filtering, execution, and memory logging.
- ToolDefinition: Lightweight DTO for tool metadata and parameter schema.
- ToolCall: Represents a single tool invocation from an AI response.
- ToolResult: Standardized result container for success/failure, messages, and structured data.
- ToolActionAttribute: Declares allowable actions for a tool to support granular permission filtering.
- ToolScenarioAttribute: Flags tools with applicable scenarios (chat, task, timer, memory compression, project).

Key responsibilities:
- Discovery: Reflection-based scanning of assemblies for ITool implementations.
- Permission filtering: Action-level filtering of tool schemas and runtime enforcement.
- Execution: Parameter conversion, validation, execution, and memory recording.
- Safety: Centralized parameter normalization and truncation for large outputs.

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolDefinition.cs:20-46](file://src/SiliconLife.Core/Tools/ToolDefinition.cs#L20-L46)
- [ToolCall.cs:19-35](file://src/SiliconLife.Core/Tools/ToolCall.cs#L19-L35)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)

## Architecture Overview
The Tools System follows a layered design:
- Abstraction: ITool defines the capability surface.
- Orchestration: ToolManager discovers, filters, and executes tools.
- Execution Pipeline: Tools delegate to executors or services (e.g., DiskTool to DiskExecutor).
- Integration: ServiceLocator supplies runtime services (e.g., ChatSystem, IKnowledgeNetwork).

```mermaid
sequenceDiagram
participant AI as "AI"
participant TM as "ToolManager"
participant Tool as "ITool"
participant Exec as "Executors/Services"
AI->>TM : "GetToolDefinitions(scenario, beingId, permissions)"
TM->>TM : "Filter action enums and scenarios"
TM-->>AI : "ToolDefinition[] (JSON Schema)"
AI->>TM : "ExecuteTool(name, parameters, being, projectId)"
TM->>TM : "Convert parameters to native types"
TM->>TM : "Check action permissions (merged global+project)"
TM->>Tool : "Execute(callerId, convertedParams)"
Tool->>Exec : "Delegate to underlying service"
Exec-->>Tool : "Result"
Tool-->>TM : "ToolResult"
TM->>TM : "Record execution to memory"
TM-->>AI : "ToolResult"
```

**Diagram sources**
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

**Section sources**
- [ToolManager.cs:245-289](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L289)
- [ToolManager.cs:321-355](file://src/SiliconLife.Core/Tools/ToolManager.cs#L321-L355)
- [ToolManager.cs:527-593](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L593)
- [ToolResult.cs:19-58](file://src/SiliconLife.Core/Tools/ToolResult.cs#L19-L58)

## Detailed Component Analysis

### ITool Interface
- Purpose: Define a tool’s identity, localization, parameter schema, and execution contract.
- Execution: Receives callerId and a Dictionary of parameters; returns ToolResult.
- Parameter schema: Top-level object schema describing action enums and required fields.

Implementation pattern:
- Provide Name and Description
- Localize display name via GetDisplayName
- Build a JSON Schema describing parameters and required fields
- Implement Execute with validation and delegation

**Section sources**
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

### ToolManager
- Registration:
  - RegisterTool adds an ITool and captures scenario flags, declared actions, and chat-only markers.
  - ScanAssembly scans a single assembly; ScanAllPluginAssemblies scans all loaded plugins.
  - ScanAssemblyAll and ScanAllPluginAssembliesAll bypass manager-only filtering for curators.
- Definition retrieval:
  - GetToolDefinitions returns tool metadata with parameter schemas.
  - Overloads filter by scenario, specific tool names, and per-being action permissions.
- Execution:
  - ExecuteTool validates presence, converts parameters, enforces action permissions (including merged global+project), delegates to tool, records memory, and wraps exceptions.
- Permission filtering:
  - FilterActionEnum removes disabled actions from the “action” enum in the schema.
  - IsActionAllowed checks effective permissions at runtime.
- Memory logging:
  - Records successes and failures to the being’s memory for auditability.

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
+ExecuteTool(name, parameters, being, projectId) ToolResult
+IsActionAllowed(toolName, actionName, permissions) bool
+GetDeclaredActions(toolName) string[]
+GetAllDeclaredActions() Dictionary~string,string[]~
+IsChatOnlyTool(toolName) bool
+GetTool(name) ITool?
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
ToolManager --> ITool : "manages"
```

**Diagram sources**
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolManager.cs:245-504](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L504)
- [ToolManager.cs:527-740](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L740)
- [ITool.cs:20-52](file://src/SiliconLife.Core/Tools/ITool.cs#L20-L52)

**Section sources**
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolManager.cs:245-504](file://src/SiliconLife.Core/Tools/ToolManager.cs#L245-L504)
- [ToolManager.cs:527-740](file://src/SiliconLife.Core/Tools/ToolManager.cs#L527-L740)

### ToolActionAttribute and ToolScenarioAttribute
- ToolActionAttribute: Declares allowable actions for a tool; enables per-being action permission filtering and runtime enforcement.
- ToolScenarioAttribute: Flags tools with applicable scenarios; influences definition filtering by scenario.

```mermaid
classDiagram
class ToolActionAttribute {
+string[] Actions
}
class ToolScenarioAttribute {
+ToolScenarioFlag Scenarios
}
class ToolScenarioFlag {
}
ToolActionAttribute <.. ToolManager : "reads"
ToolScenarioAttribute <.. ToolManager : "reads"
ToolScenarioFlag <.. ToolScenarioAttribute
```

**Diagram sources**
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)

**Section sources**
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)

### Built-in Tools

#### ChatTool
- Purpose: Inter-beings messaging and acknowledgment.
- Actions: send, mark_read
- Scenarios: Chat
- Attributes: ToolAction, ToolScenario(Chat), ChatOnly
- Execution:
  - Validates chat_type and target_id
  - For send: persists message and pushes via IMManager
  - For mark_read: marks pending messages as read

```mermaid
flowchart TD
Start(["Execute ChatTool"]) --> CheckAction["Read 'action'"]
CheckAction --> |send| Send["Validate 'message' and 'chat_type'/'target_id'"]
Send --> Persist["Persist message via ChatSystem"]
Persist --> Notify["Notify via IMManager"]
Notify --> Done(["Success"])
CheckAction --> |mark_read| Mark["Find pending messages from target"]
Mark --> MarkDone["Mark messages as read"]
MarkDone --> Done
```

**Diagram sources**
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [ChatTool.cs:139-188](file://src/SiliconLife.Common/Tools/ChatTool.cs#L139-L188)
- [ChatTool.cs:194-233](file://src/SiliconLife.Common/Tools/ChatTool.cs#L194-L233)

**Section sources**
- [ChatTool.cs:25-27](file://src/SiliconLife.Common/Tools/ChatTool.cs#L25-L27)
- [ChatTool.cs:80-134](file://src/SiliconLife.Common/Tools/ChatTool.cs#L80-L134)
- [ChatTool.cs:139-188](file://src/SiliconLife.Common/Tools/ChatTool.cs#L139-L188)
- [ChatTool.cs:194-233](file://src/SiliconLife.Common/Tools/ChatTool.cs#L194-L233)

#### ConfigTool
- Purpose: Curator-only configuration reader.
- Actions: get_all, get_group, get_field, get_enum_values
- Scenarios: Chat, Task, Timer
- Attributes: ToolAction, SiliconManagerOnly, ToolScenario
- Execution:
  - Reflects over Config.Instance.Data to enumerate groups and fields
  - Respects [ConfigIgnore] and returns formatted output

**Section sources**
- [ConfigTool.cs:26-28](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L26-L28)
- [ConfigTool.cs:81-100](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L81-L100)
- [ConfigTool.cs:102-206](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L102-L206)

#### DiskTool
- Purpose: File and directory operations via DiskExecutor.
- Actions: read_file, write_file, list_directory, delete_file, create_directory, exists, get_file_info, count_lines, read_lines, clear_file, replace_lines, replace_text, replace_text_all, list_drives, search_files, search_content
- Scenarios: Chat, Task, Timer
- Attributes: ToolAction, ToolScenario
- Execution:
  - Validates required parameters and file types
  - Delegates to DiskExecutor for IO operations
  - Truncates long outputs for safety

**Section sources**
- [DiskTool.cs:25-26](file://src/SiliconLife.Common/Tools/DiskTool.cs#L25-L26)
- [DiskTool.cs:128-383](file://src/SiliconLife.Common/Tools/DiskTool.cs#L128-L383)
- [DiskTool.cs:385-423](file://src/SiliconLife.Common/Tools/DiskTool.cs#L385-L423)
- [DiskTool.cs:425-472](file://src/SiliconLife.Common/Tools/DiskTool.cs#L425-L472)

#### ExecuteCodeTool
- Purpose: Compile and execute C# code with security scanning (curator-only).
- Actions: run_script
- Scenarios: Chat, Task, Timer
- Attributes: ToolAction, SiliconManagerOnly, ToolScenario
- Execution:
  - Wraps user code into a class with an Execute method
  - Compiles via DynamicCompilationExecutor and SecurityScanner
  - Executes with timeout and returns output or errors

**Section sources**
- [ExecuteCodeTool.cs:27-29](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L27-L29)
- [ExecuteCodeTool.cs:83-97](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L83-L97)
- [ExecuteCodeTool.cs:99-203](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L99-L203)

#### KnowledgeTool
- Purpose: Knowledge graph operations (triples, queries, updates, validations).
- Actions: add, query, update, delete, search, get_path, get_neighbors, get_degree, degree_distribution, traverse, has_cycle, validate, stats
- Scenarios: Chat, Task, Timer
- Attributes: ToolAction, ToolScenario
- Execution:
  - Uses ServiceLocator to obtain IKnowledgeNetwork
  - Provides rich parameterization for graph operations
  - Returns structured results with counts and metadata

**Section sources**
- [KnowledgeTool.cs:25-26](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L25-L26)
- [KnowledgeTool.cs:193-232](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L193-L232)
- [KnowledgeTool.cs:237-272](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L237-L272)
- [KnowledgeTool.cs:277-302](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L277-L302)

### Additional Built-in Tools (Overview)
The repository includes additional built-in tools such as DatabaseTool, LogTool, MemoryTool, NetworkTool, PermissionTool, ProjectTool, TaskTool, TimerTool, WorkNoteTool, and others. They follow the same ITool contract and are discoverable via ToolManager assembly scanning. Their parameter schemas and execution patterns mirror the documented tools above.

[No sources needed since this section provides an overview without analyzing specific files]

## Dependency Analysis
- ToolManager depends on:
  - ITool implementations for execution
  - ToolActionAttribute and ToolScenarioAttribute for filtering
  - ServiceLocator for runtime services (e.g., ChatSystem, IKnowledgeNetwork)
  - Executors/services for delegated operations (e.g., DiskExecutor)
- Built-in tools depend on:
  - ServiceLocator for runtime services
  - Executors for IO and computation
  - Core abstractions for logging and configuration

```mermaid
graph LR
TM["ToolManager.cs"] --> ITool["ITool.cs"]
TM --> TAA["ToolActionAttribute.cs"]
TM --> TSA["ToolScenarioAttribute.cs"]
TM --> SL["ServiceLocator.cs"]
CT["ChatTool.cs"] --> SL
CFG["ConfigTool.cs"] --> SL
DT["DiskTool.cs"] --> SL
ECT["ExecuteCodeTool.cs"] --> SL
KT["KnowledgeTool.cs"] --> SL
```

**Diagram sources**
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ToolActionAttribute.cs:30-47](file://src/SiliconLife.Core/Tools/ToolActionAttribute.cs#L30-L47)
- [ToolScenarioAttribute.cs:16-37](file://src/SiliconLife.Core/Tools/ToolScenarioAttribute.cs#L16-L37)
- [ServiceLocator.cs:160-189](file://src/SiliconLife.Core/ServiceLocator.cs#L160-L189)
- [ChatTool.cs:82-86](file://src/SiliconLife.Common/Tools/ChatTool.cs#L82-L86)
- [ConfigTool.cs:86-88](file://src/SiliconLife.Common/Tools/ConfigTool.cs#L86-L88)
- [DiskTool.cs:175-184](file://src/SiliconLife.Common/Tools/DiskTool.cs#L175-L184)
- [ExecuteCodeTool.cs:165-176](file://src/SiliconLife.Common/Tools/ExecuteCodeTool.cs#L165-L176)
- [KnowledgeTool.cs:48-53](file://src/SiliconLife.Common/Tools/KnowledgeTool.cs#L48-L53)

**Section sources**
- [ToolManager.cs:25-134](file://src/SiliconLife.Core/Tools/ToolManager.cs#L25-L134)
- [ServiceLocator.cs:160-189](file://src/SiliconLife.Core/ServiceLocator.cs#L160-L189)

## Performance Considerations
- Parameter conversion: ToolManager converts JsonElement values to native types to avoid serialization overhead during tool execution.
- Output truncation: DiskTool truncates long file contents to prevent excessive memory usage and response sizes.
- Timeout control: ExecuteCodeTool enforces a configurable timeout to bound execution time.
- Memory logging: Recording tool executions to memory is lightweight but should be considered in high-throughput scenarios.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Tool not found: ToolManager logs warnings when a tool name is missing; verify registration and spelling.
- Action denied: If all declared actions are disabled for a being, ToolManager denies execution; adjust ToolActionPermissionConfig.
- Invalid parameters: Tools validate required fields and types; ensure parameters match the tool’s JSON Schema.
- Execution failures: ToolManager catches exceptions and records errors to memory; inspect ToolResult messages and logs.

**Section sources**
- [ToolManager.cs:537-541](file://src/SiliconLife.Core/Tools/ToolManager.cs#L537-L541)
- [ToolManager.cs:554-569](file://src/SiliconLife.Core/Tools/ToolManager.cs#L554-L569)
- [ToolManager.cs:584-592](file://src/SiliconLife.Core/Tools/ToolManager.cs#L584-L592)

## Conclusion
The Tools System offers a robust, extensible framework for silicon beings to interact with capabilities safely and efficiently. Through ITool, ToolManager, and attribute-driven permissioning, it balances flexibility with security, enabling scenario-aware tool exposure and granular action controls. Built-in tools demonstrate practical patterns for IO, configuration, code execution, and knowledge graph operations, while the architecture supports easy extension with custom tools.